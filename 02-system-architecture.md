# 02 — System architecture

## 1. Shape

One system of record. Several rebuildable projections. Investigations run as durable workflows beside the public site, so a failing connector cannot take the site down.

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

    subgraph work [Investigation plane]
        intake[Lead intake and dedup]
        temporal[Workflow engine]
        harness[Research harness]
        model[Local model server about 32B]
        tools[Allowlisted tools]
        proposals[Proposal store]
    end

    subgraph truth [System of record]
        ledger[Claim ledger PostgreSQL]
        policy[Publish policy engine]
        review[Human review]
    end

    subgraph read [Read plane]
        analystProj[Analyst projections]
        publicProj[Public projections]
        metrics[Metric snapshots]
        search[OpenSearch projection]
        api[Read API]
        web[Web application]
    end

    connectors --> blob
    manual --> blob
    blob --> meta
    meta --> intake
    intake --> temporal
    temporal --> harness
    harness --> model
    harness --> tools
    tools --> blob
    harness --> proposals
    proposals --> review
    review --> policy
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

The public web process has no credentials to the proposal store, the workflow engine, or the model server. It reads the public projection role only.

## 2. Component responsibilities

| Component | Responsibility | Must not |
|---|---|---|
| Connectors | Fetch a source on a schedule, write bytes + fetch metadata | Parse truth, create incidents, call the model |
| Artifact store | Immutable objects, content-addressed, retention lock | Store malware payloads or victim PII dumps |
| Lead intake | Build a lead, fingerprint, classify signal class, queue or mark duplicate | Merge incidents on embedding similarity alone |
| Workflow engine | One workflow per investigation, retries, timeouts, human signals | Hold canonical facts |
| Research harness | Assemble dossier, run the model loop, validate the proposal bundle | Write the ledger |
| Local model server | OpenAI-compatible completion for a pinned weight revision | Tools, network, or ledger access of its own |
| Proposal store | Immutable model output + tool trace | Be queried by the public API |
| Review console | Analyst decisions on queues | Edit raw artifacts |
| Policy engine | Deterministic accept / quarantine / public / analyst-only | Call the model |
| Ledger | Assertions, entities, decisions, supersession | Serve ad hoc dashboard scans on hot path |
| Projector | Rebuild incident, deployment, measurement, search, and metric tables from the ledger | Invent facts during projection |
| Read API | Query projections, enforce public vs analyst auth | Recompute epistemic status ad hoc |
| Web app | Public site and analyst UI | Direct database writes |

## 3. Recommended technology

Chosen for correctness and operability at the scale of millions of source records, not for trend.

| Concern | Choice | Why |
|---|---|---|
| System of record | PostgreSQL 16+ | Constraints, transactions, bitemporal queries, row-level security, JSON for extensible fact values |
| Vector retrieval inside a dossier | pgvector on document chunks | One less database. Retrieval is per investigation, not global magic ranking |
| Search projection | OpenSearch | Exact indicator lookup, full text, faceted filters. Rebuildable from the ledger |
| Artifact bytes | S3-compatible object storage with immutability (Azure Blob is the intended host) | Content hashes, retention, cheap volume |
| Workflows | Temporal | Investigations are long, retriable, and must not double-apply. Human approval is a signal, not a row someone forgets |
| Cache, locks, rate limits | Redis | Not the queue of record. Losing Redis must not lose leads |
| Model runtime | vLLM or equivalent, OpenAI-compatible HTTP, pinned model revision | Swap weights without rewriting the harness |
| Harness language | Python | Same runtime as connectors and projectors |
| Public and analyst UI | Next.js + TypeScript | One web app, two route groups, separate auth |
| Read and write API | FastAPI | Typed handlers next to the workers. Public and internal apps can be separate processes sharing code |
| Analytics | PostgreSQL materialized views + a versioned metric compiler in code | Definitions stay in reviewable source, numbers stay in the database |
| Telemetry | OpenTelemetry to the host’s monitor (Azure Monitor if hosted on Azure) | Traces per investigation id |
| IaC | Terraform | Cloud-portable modules. GPU pool separate from the web tier |

### Explicitly deferred

| Tempting piece | When it earns its place |
|---|---|
| Graph database | When multi-hop correlation queries are too slow or too awkward in SQL **and** the edge semantics in [07-correlation-and-attribution.md](07-correlation-and-attribution.md) have been stable for a quarter. Until then, edges live in Postgres. |
| Kafka or Redpanda | When connector volume or replay needs a log. Day one, connectors write artifacts and insert an intake row in one transaction-shaped outbox. |
| Microservice per entity | Not planned. Deploys: `web`, `api-public`, `api-analyst`, `projector`, `worker-ingest`, `worker-harness`, `model`. That is enough. |
| Celery as the investigation queue | Rejected. A lost or double-run task is a data-integrity bug in this product. |
| Spreadsheets as a store | Export format only. |

Azure is the intended host (Blob, PostgreSQL Flexible Server or equivalent, Container Apps or AKS, a dedicated GPU VM or GPU node pool for the model, Azure Monitor). The application talks to storage through interfaces (`ArtifactStore`, `ModelClient`, `SearchIndex`) so the core is not Azure-SDK-shaped.

## 4. Trust boundaries

```mermaid
flowchart LR
    internet[Internet and leak sites]
    dmz[Ingest workers]
    gpu[Model subnet no inbound from users]
    ledgerZone[Ledger and proposal stores]
    public[Public API and web]

    internet --> dmz
    dmz --> ledgerZone
    dmz --> gpu
    gpu --> dmz
    ledgerZone --> public
```

- Ingest workers may egress to allowlisted source hosts. They may not egress to the public API credential scope.
- The model subnet accepts connections only from harness workers. The model process has **no** general egress. Tools run in the harness, not in the model process. This prevents a prompt injection inside a fetched article from turning the model into an open proxy.
- Public API database role: `SELECT` on public projection schemas only.
- Analyst API role: `SELECT` on analyst projections and proposals; writes go through reviewed commands, not arbitrary SQL from the UI.
- Ledger writes: only the policy applier service account.

## 5. Write path

1. Connector stores bytes, inserts `artifact` + outbox row.
2. Intake creates `lead` or marks duplicate.
3. Temporal starts `InvestigateLead(lead_id)`.
4. Harness writes `investigation` + `proposal_bundle`.
5. Policy engine and, where required, a human decision append `review_decision` and `assertion` rows.
6. Projector refreshes affected projections and search documents.
7. Web reads projections.

No step updates a previous assertion in place. Supersession writes a new assertion and sets `superseded_by` on the old one inside the same transaction as the decision record.

## 6. Read path

Dashboard and incident pages hit projections and metric snapshots.

A “why does the page say this?” panel hits a small lineage table: projection row → assertion ids → evidence spans → artifact ids. That lookup is indexed and cached. It does not scan the ledger.

OpenSearch answers free text and exact observable queries (`sha256:…`, domain, CVE id). Results are ids. The API hydrates them from Postgres so a stale index cannot invent a status the ledger does not have. If the index and ledger disagree, the API serves the ledger and emits a drift metric.

## 7. Consistency and rebuild

Projections are functions:

```text
public_incident = project(ledger, publish_policy_version, now)
```

Requirements:

- A full rebuild from ledger + artifacts must be possible in staging.
- Projectors are idempotent.
- Search documents include `ledger_version` (a monotonic changefeed position).
- Metric snapshots store `policy_version`, `metric_def_version`, `built_at`, and the filter (time axis, confirmation tracks).

Schema changes that alter meaning bump `schema_version` on proposal bundles and projections. Old bundles remain readable. The harness refuses to emit a bundle the applier does not know.

## 8. Failure behavior

| Failure | Behavior |
|---|---|
| Source site down | Connector retries with backoff. Public site unchanged. Lead lag visible on the internal health board. |
| Model server down | Workflows wait. No partial promotion. |
| Model returns invalid JSON | One repair turn, then investigation fails closed and lands in a dead-letter queue for replay. |
| Prompt injection inside a source page telling the model to mark a victim verified | Ignored by construction: the model cannot set epistemic status to verified. Policy does. |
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
| Investigations | one primary per non-duplicate lead |

PostgreSQL is sufficient at the low end of these ranges if projections carry the read load and observables are not full-text-scanned in SQL. OpenSearch exists so we never “just add LIKE” for hashes and domains. If incident count stays in the low hundreds of thousands, that is a coverage fact to display, not a reason to shard.

## 10. Environments

| Env | Data | Model |
|---|---|---|
| Local dev | Synthetic fixtures only. No live leak-site pulls on laptops. | Small model or recorded harness cassettes |
| Staging | Copy of artifacts if license allows, otherwise fixtures + gold set | Same 32B revision as prod, lower concurrency |
| Prod | Live | Pinned 32B revision |

The gold evaluation set runs in CI against cassettes and, nightly, against the real model. A model revision that fails the gate in [05-ai-research-harness.md](05-ai-research-harness.md) cannot be pinned in prod.

## 11. Repository layout (when code starts)

Suggested, not sacred:

```text
apps/web
apps/api
services/ingest
services/harness
services/policy
services/projector
packages/schemas        # JSON schemas for bundles, predicates, metrics
packages/taxonomy       # ATT&CK pin, metric registry, config-fact registry
db/migrations
eval/gold
```

Predicate registry and publish policy live in git and are loaded into the database on deploy, so a policy change is a reviewed diff.
