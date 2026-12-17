# 02 — System architecture

## 1. Shape

One system of record. Several rebuildable projections. Coding runs as durable workflows beside the public site, so a failing connector cannot take the site down.

Truth is the stored document, its source class, and deterministic policy. The rules are in [04-lead-pipeline-and-verification.md](04-lead-pipeline-and-verification.md) and [05-coding-and-citation.md](05-coding-and-citation.md).

```mermaid
flowchart TB
    subgraph ingest [Ingestion]
        connectors[Source connectors]
        manual[Analyst manual lead]
    end

    subgraph retain [Immutable retention]
        blob[Artifact object store]
        meta[Artifact index in Postgres]
    end

    subgraph code [Coding plane]
        intake[Lead intake and dedup]
        temporal[Workflow engine]
        parsers[Parsers]
        review[Human review queue]
        proposals[Proposal store]
    end

    subgraph truth [Ledger and policy]
        ledger[Claim ledger PostgreSQL]
        policy[Publish policy engine]
    end

    subgraph read [Read plane]
        analystProj[Analyst projections]
        publicProj[Public projections]
        metrics[Metric snapshots]
        search[Search projection]
        api[Read API]
        web[Web application]
    end

    connectors --> blob
    manual --> blob
    blob --> meta
    meta --> intake
    intake --> temporal
    temporal --> parsers
    temporal --> review
    parsers --> proposals
    review --> proposals
    proposals --> policy
    policy --> ledger
    ledger --> analystProj
    ledger --> publicProj
    publicProj --> metrics
    publicProj --> search
    analystProj --> api
    publicProj --> api
    search --> api
    api --> web
```

The public web process has no credentials to the proposal store or the workflow engine. It reads the public projection role only.

## 2. Component responsibilities

| Component | Responsibility | Must not |
|---|---|---|
| Connectors | Fetch a source on a schedule, or accept a manual entry. Write bytes and `ledger.artifact`. | Write assertions, create incidents, or assign signal class by reading prose |
| Artifact store | Immutable objects, content-addressed, retention lock | Store malware payloads or victim PII dumps |
| Lead intake | Build a lead, fingerprint, assign signal class by rule, queue, defer, or mark duplicate | Merge incidents. Embedding similarity does not exist. |
| Workflow engine | One durable workflow per coding attempt. Retries, timeouts, human signals. | Hold canonical facts. Run a model loop. |
| Parsers | Emit one proposal bundle from a structured document. `coder_kind = parser`. | Write the ledger directly. Code prose. Follow instructions in a page. |
| Human review queue | Hold prose leads until a reviewer writes a bundle, and hold policy queues until a human command. | Skip citation lint or publish policy |
| Review console | Show the quote, the surrounding paragraph, the proposed object, the source class, and the other independent sources. Record commands. | Edit raw artifacts. Offer a confidence dial or a verified toggle that skips policy. |
| Proposal store | Immutable parser or human bundles, one per coding attempt | Be queried by the public API. Be hand-edited. Hold model output. |
| Policy engine | Deterministic accept, quarantine, public, or analyst-only. Apply supersession. | Invent a status the rules do not allow. Treat a bundle as already verified. |
| Ledger | Assertions, entities, decisions, supersession | Serve ad hoc dashboard scans on the hot path |
| Projector | Rebuild incident, deployment, measurement, search, and metric tables from the ledger. Public sentences come only from templates. | Invent facts during projection |
| Read API | Query projections. Enforce public vs analyst auth. | Recompute epistemic status ad hoc |
| Web app | Public site and analyst UI | Direct database writes |

## 3. Recommended technology

Chosen for correctness and operability at the scale of millions of source records, not for trend.

| Concern | Choice | Why |
|---|---|---|
| System of record | PostgreSQL 16+ | Constraints, transactions, bitemporal queries, row-level security, JSON for extensible fact values |
| Search projection | OpenSearch, added when exact indicator search is needed | Exact indicator lookup, full text, faceted filters. Rebuildable from the ledger. Do not substitute `LIKE` on hashes and domains. |
| Artifact bytes | S3-compatible object storage with immutability (Azure Blob is the intended host) | Content hashes, retention, cheap volume |
| Workflows | Temporal | Coding attempts and ingest jobs are durable and must not double-apply. Human approval is a signal, not a row someone forgets. Temporal is not a model loop. |
| Cache, locks, rate limits | Redis | Not the queue of record and not a source of truth. Losing Redis must not lose leads. |
| Workers | Python | Same runtime as connectors, parsers, and projectors |
| Public and analyst UI | Next.js + TypeScript | One web app, two route groups, separate auth |
| Read and write API | FastAPI | Typed handlers next to the workers. Public and internal apps can be separate processes sharing code. |
| Analytics | PostgreSQL materialized views + a versioned metric compiler in code | Definitions stay in reviewable source, numbers stay in the database |
| Telemetry | OpenTelemetry to the host’s monitor (Azure Monitor if hosted on Azure) | Traces per coding-attempt id and lead id |
| IaC | Terraform | Cloud-portable modules. Ingest workers are separate from the web tier. No GPU pool. |

### Explicitly deferred

| Tempting piece | When it earns its place |
|---|---|
| OpenSearch before there is a search workload | SQL on projections is enough while fixtures and the first filings fit. Add OpenSearch when exact indicator or full-text search is actually needed. |
| Graph database | When multi-hop correlation queries are too slow or too awkward in SQL **and** the edge semantics in [07-correlation-and-attribution.md](07-correlation-and-attribution.md) have been stable for a quarter. Until then, edges live in Postgres. |
| Kafka or Redpanda | When connector volume or replay needs a log. Day one, connectors write artifacts and insert an intake row in one transaction-shaped outbox. |
| Microservice per entity | Not planned. Deploys: `web`, `api-public`, `api-analyst`, `projector`, `worker-ingest`, `worker-parse`. That is enough. |
| Celery as the job queue | Rejected. A lost or double-run task is a data-integrity bug in this product. |
| Spreadsheets as a store | Export format only. |
| Vector retrieval or embeddings | Not in this build. Dedup, independence, and search do not use them. |
| A model runtime | Not in this build. See [05-coding-and-citation.md](05-coding-and-citation.md). |

`worker-parse` runs parse and parser activities. The policy applier is `services/policy`, executed as its own workflow activity with the ledger-writer role. Parser code does not write the ledger.

Azure is the intended host (Blob, PostgreSQL Flexible Server or equivalent, Container Apps or AKS, Azure Monitor). The application talks to storage through interfaces (`ArtifactStore`, `SearchIndex`) so the core is not Azure-SDK-shaped.

## 4. Trust boundaries

```mermaid
flowchart LR
    internet[Internet and allowlisted source hosts]
    dmz[Ingest workers]
    ledgerZone[Ledger and proposal stores]
    public[Public API and web]

    internet --> dmz
    dmz --> ledgerZone
    ledgerZone --> public
```

- Ingest workers may egress to allowlisted source hosts. They may not egress to the public API credential scope.
- There is no model subnet and no model process.
- Resolve DNS in the ingest worker. Deny link-local and metadata addresses. Deny redirects that leave the allowlist. Cap redirects at 3.
- Documents are data. A fetched page is not a set of instructions to the pipeline.
- Public API database role: `SELECT` on public projection schemas only.
- Analyst API role: `SELECT` on analyst projections, proposals, and coding rows. Writes go through reviewed commands, not arbitrary SQL from the UI.
- Ledger writes: only the policy applier service account.
- Service identities are distinct per deployable. No shared god key.

## 5. Write path

1. A connector or a manual entry stores bytes and inserts `ledger.artifact` plus an outbox row. Connectors never write assertions.
2. Parse inserts `ledger.document`. Each parse is a new row and records `parser_version`. HTML and PDF become text. Parse failure goes to the repair queue. No coding.
3. Intake creates a lead and assigns signal class by rules only. Nothing overrides a rule hit.
4. Dedup runs before any human time. See [04-lead-pipeline-and-verification.md](04-lead-pipeline-and-verification.md).
5. Structured Tier A: a parser emits one proposal bundle (`coder_kind = parser`). Prose: the lead waits on the coding queue until a reviewer writes the bundle (`coder_kind = human`).
6. Citation lint fails closed. The bundle’s epistemic status stays `candidate`.
7. Entity resolution, corroboration, contradiction, and publish policy are deterministic code over the ledger. Where policy requires a human, the console records a command.
8. Edit-and-accept appends a new decision. It does not mutate the bundle. Only the policy applier appends assertions.
9. No step updates a previous assertion in place. Supersession writes a new assertion and sets `superseded_by` on the old one inside the same transaction as the decision record.
10. The projector refreshes affected projections and, when the search index exists, search documents. Public wording comes only from projector templates.
11. The web reads projections.

## 6. Read path

Dashboard and incident pages hit projections and metric snapshots.

A “why does the page say this?” panel hits a small lineage table: projection row → assertion ids → evidence spans → artifact ids. That lookup is indexed and cached. It does not scan the ledger.

When the search projection is deployed, OpenSearch answers free text and exact observable queries (`sha256:…`, domain, CVE id). Results are ids. The API hydrates them from Postgres so a stale index cannot invent a status the ledger does not have. If the index and ledger disagree, the API serves the ledger and emits a drift metric. Until that index exists, the API serves Postgres projections and still does not answer indicator lookup with `LIKE`.

## 7. Consistency and rebuild

Projections are functions:

```text
public_incident = project(ledger, publish_policy_version, now)
```

Requirements:

- A full rebuild from ledger + artifacts must be possible in staging from fixtures. Production artifacts do not leave production to make that possible.
- Projectors are idempotent.
- Search documents include `ledger_version` (a monotonic changefeed position) once the index exists.
- Metric snapshots store `policy_version`, `metric_def_version`, `built_at`, and the filter (time axis, confirmation tracks).

Schema changes that alter meaning bump `schema_version` on proposal bundles and projections. Old bundles remain readable. The applier rejects a bundle whose `schema_version` it does not know. Parsers and the console must not emit one.

## 8. Failure behavior

| Failure | Behavior |
|---|---|
| Source site down | Connector retries with backoff. Public site unchanged. Lead lag visible on the internal health board. |
| Parse fails | The artifact remains. The item sits in the parse-repair queue. Coding does not start. |
| Parser or human bundle fails schema or citation lint | The coding attempt is `failed` and dead-lettered. Replayable after a parser or schema fix, as a new attempt. The bundle JSON is not hand-edited. |
| A page tells the pipeline to mark a victim verified | Documents are data. A page cannot instruct the pipeline to mark a victim verified, because parsers do not follow instructions and policy sets status. Human reviewers are trained by the console, which does not offer a verified toggle that skips policy. |
| Projector crash mid-refresh | Refresh is per-incident transactional. Stale page remains until retry. Lineage either matches the page or the page is not switched. |
| Duplicate connector delivery | Artifact content hash dedups storage. Lead fingerprint dedups work. |
| Analyst rejects a published claim later | New decision, assertion superseded or status set to retracted, projections rebuild. Public page shows retraction. |

## 9. Scale assumptions the design must survive

These are planning numbers, not promises.

| Object | Year-3 order of magnitude |
|---|---|
| Artifacts | 1e6 to 1e7 |
| Leads | similar to artifacts, many duplicates |
| Assertions | 1e7 to 1e8 |
| Incidents in the public projection | 1e5 to 1e6 historical, if coverage is broad |
| Observables | 1e7, mostly from technical reports, many not incident-linked |
| Coding attempts | one primary attempt per non-duplicate, non-deferred lead, plus explicit later attempts |

PostgreSQL is sufficient at the low end of these ranges if projections carry the read load and observables are not full-text-scanned in SQL. OpenSearch exists in the design so we never “just add LIKE” for hashes and domains. If incident count stays in the low hundreds of thousands, that is a coverage fact to display, not a reason to shard.

## 10. Environments

| Env | Data |
|---|---|
| Local dev | Synthetic fixtures only. No live source pulls. Production artifacts do not go to laptops. |
| Staging | Fixtures only. No production artifacts. |
| Prod | Live sources and live artifacts. Artifacts stay in prod. |

Citation-lint fixtures from [05-coding-and-citation.md](05-coding-and-citation.md) run in CI. They are synthetic. They are not a standing copy of production text.

## 11. Repository layout (when code starts)

```text
apps/web
apps/api
services/ingest
services/parsers
services/policy
services/projector
packages/schemas        # JSON schemas for bundles, predicates, metrics
packages/taxonomy       # ATT&CK pin, metric registry, config-fact registry
db/migrations
```

Predicate registry and publish policy live in git and are loaded into the database on deploy, so a policy change is a reviewed diff.
