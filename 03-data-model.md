# 03 — Data model

## 1. Modeling stance

Store claims and decisions. Derive incidents.

A row in an `incident` table is a **projection** with a stable id, convenient for queries and URLs. It is not the place a fact is born. If the projection is dropped and rebuilt, the public record does not change meaning.

Three identifier layers:

| Layer | Form | Shown publicly? |
|---|---|---|
| Internal id | ULID | No |
| Entity id | ULID, stable across merges via `merged_into` redirect | No |
| Public id | short slug or `inc_` + crockford, minted only when an incident is cleared for the public projection | Yes |

Merging entity A into B inserts a redirect. External URLs of A 301 to B if both were public. Assertions keep their original subject id plus a resolution table so history is not rewritten.

## 2. Time

Every assertion has:

| Column | Meaning |
|---|---|
| `valid_from`, `valid_to` | When the fact was true in the world. Open-ended allowed. Precision stored separately. |
| `asserted_at` | When the source claimed it (publication or filing time). |
| `recorded_at` | When we committed it. System time. |
| `precision` | `instant`, `day`, `month`, `quarter`, `year`, `window`, `unknown` |

Do not coerce “sometime in March 2024” into `2024-03-01T00:00:00Z` without `precision = month`.

Occurrences are windows. A point estimate of occurrence is allowed only if a source states one, and the precision follows the source.

## 3. Logical model

```mermaid
erDiagram
    SOURCE ||--o{ ARTIFACT : emits
    ARTIFACT ||--o{ DOCUMENT : parsed_as
    ARTIFACT ||--o{ LEAD : opens
    LEAD ||--o{ INVESTIGATION : investigated_by
    INVESTIGATION ||--|| PROPOSAL_BUNDLE : produces
    PROPOSAL_BUNDLE ||--o{ ASSERTION : may_become
    ASSERTION ||--o{ EVIDENCE_SPAN : cites
    EVIDENCE_SPAN }o--|| DOCUMENT : quotes
    ASSERTION }o--o| ENTITY : subject
    ASSERTION }o--o| ENTITY : object
    ENTITY ||--o{ ENTITY_ALIAS : aka
    ENTITY ||--o| INCIDENT_PROJECTION : projects
    INCIDENT_PROJECTION ||--o{ DEPLOYMENT : involves
    DEPLOYMENT }o--|| PRODUCT : instance_of
    DEPLOYMENT ||--o{ CONFIG_FACT : configured
    INCIDENT_PROJECTION ||--o{ MEASUREMENT : quantified
    ASSERTION ||--o{ CORRELATION_EDGE : supports
```

## 4. Reference registries

Registries are versioned documents loaded from git. They are small, reviewed, and not model-extensible at runtime. If the model needs a new predicate, the proposal stores it as `predicate = extension.unregistered` plus a suggested name, and review either maps it or files a registry change. The model cannot invent a metric and have it summed.

### 4.1 Source classes

`victim_disclosure`, `regulator_filing`, `government_advisory`, `vendor_advisory`, `journalism`, `researcher_report`, `social`, `attacker_claim`, `telemetry_licensed`, `internal_note`, `court_record`.

Each source row also has:

- `reliability_prior` in \[0, 1\], a prior only, never a substitute for evidence on a claim
- `license`: `public_citation`, `internal_only`, `link_only`, `forbidden`
- `independence_policy`: how children of this source inherit the parent’s independence group (wire reprints inherit)
- `retraction_watch`: URL or method

### 4.2 Assertion predicates

Namespaced. Initial set:

**Event**

- `event.existence`
- `event.occurrence_window`
- `event.detection_time`
- `event.disclosure_time`
- `event.operation_status` — disrupted, degraded, recovered, unknown
- `event.retraction`

**Parties**

- `party.victim_org`
- `party.sector` — NAICS plus CI sector when applicable
- `party.geography` — and a `geo_role`: `headquarters`, `affected_population`, `system_location`, `filing_jurisdiction`
- `party.vendor_of_affected_system`
- `party.responder` — IR firm, if stated by victim or firm

**Technical**

- `system.relationship` — object carries the four-way enum plus product reference
- `system.version`
- `system.deployment_model`
- `system.exposure`
- `system.configuration`
- `weakness.exploited` — CVE or non-CVE weakness id
- `weakness.present_not_shown_exploited`
- `technique.used` — ATT&CK id
- `malware.used`
- `observable.seen` — plus role enum
- `data_class.involved` — plus role: `stolen`, `encrypted`, `leaked_publicly`, `at_risk`, `unknown`

**Impact**

- `impact.measurement` — points at the measurement record
- `impact.ransom_demanded`
- `impact.ransom_paid`
- `impact.safety` — `none`, `near_miss`, `injury`, `environmental`, `unknown`. Default unknown. Never inferred from sector.

**Attribution**

- `actor.link` — strength enum lives on the assertion object, not in the predicate name

**Response**

- `response.regulator_notified`
- `response.individuals_notified`
- `response.systems_remediated`

Modality is **not** encoded in the predicate. It is a column: `affirms` or `denies`, plus `epistemic_status`.

### 4.3 Epistemic status

`candidate`, `analyst_visible`, `public_reported`, `corroborated`, `verified`, `disputed`, `retracted`, `superseded`, `quarantined`.

`candidate` exists only inside a proposal until the applier runs. The public role cannot select it.

### 4.4 Signal class on a lead (ingress prior)

This is a property of the **lead**, not of the resulting incident.

| Signal class | Meaning |
|---|---|
| `official_primary` | Victim, regulator, or government IR document |
| `vendor_primary` | Vendor advisory that actually describes exploitation or an incident, not merely a patch |
| `journalistic` | Newsroom |
| `researcher` | Lab report, conference paper, reputable blog with technical artifacts |
| `attacker_claim` | Leak site, extortion note, brag |
| `hearsay` | Social post, tip, “sources say,” unsourced roundup |
| `telemetry` | Licensed sensor hit. Describes exposure or scanning, not a victim incident unless tied |

An `official_primary` lead still does not auto-verify every sentence in the document. A victim notice verifies what it states, not the CVE a journalist later guesses.

### 4.5 Metric codes

See [08-metrics-and-dashboard.md](08-metrics-and-dashboard.md). The registry row includes `unit`, `summing_class` (`exact_summable`, `bound_only`, `categorical`, `not_summable`), and `public_default` (`show`, `suppress`).

`ransom_paid` is `suppress` by default even when a source alleges it.

### 4.6 Configuration fact keys

See [06-software-network-and-configuration.md](06-software-network-and-configuration.md). Keys are an open registry with JSON Schema values. Unknown keys do not enter aggregates.

## 5. Physical tables

Names below are the ledger schema `ledger.*`. Projections live in `proj_analyst.*` and `proj_public.*`.

### 5.1 `ledger.source`

```text
id                  ulid pk
slug                text unique
name                text
source_class        text
homepage_url        text
reliability_prior   numeric(3,2)
license             text
independence_policy text
terms_note          text
active              boolean
created_at          timestamptz
```

### 5.2 `ledger.artifact`

```text
id               ulid pk
source_id        ulid fk
retrieved_at     timestamptz
request_url      text
canonical_url    text
content_hash     text        -- sha256 of stored bytes
storage_uri      text
byte_length      bigint
mime             text
http_status      int
language         text null
published_at     timestamptz null   -- as stated; nullable
published_precision text
fetch_status     text        -- stored, gone, login_wall, robots_blocked, too_large
```

Unique `(source_id, content_hash)`. URL uniqueness is **not** assumed; pages change.

The object store key is the content hash. Postgres holds metadata only.

### 5.3 `ledger.document`

A parse of an artifact. Re-parsing inserts a new document; it does not overwrite.

```text
id              ulid pk
artifact_id     ulid fk
parser_version  text
title           text
text            text
text_hash       text
language        text
created_at      timestamptz
```

`ledger.document_chunk` for retrieval: `document_id`, `ordinal`, `start_char`, `end_char`, `text`, `embedding vector`.

Embeddings are an implementation detail of the harness. They are never evidence.

### 5.4 `ledger.lead`

```text
id                    ulid pk
artifact_id           ulid fk null
origin                text     -- connector, manual, tip, reinvest
signal_class          text
state                 text
fingerprint           text
duplicate_of_lead_id  ulid null
priority              int
title_hint            text
received_at           timestamptz
notes                 text null
```

`fingerprint` is a **candidate** key: normalized URL, or hash of canonical title + day + source. Collision sends the new lead to duplicate review, not to silent drop, unless the content hash matches exactly.

### 5.5 `ledger.investigation`

```text
id                 ulid pk
lead_id            ulid fk
attempt            int
workflow_id        text
model_id           text          -- e.g. qwen2.5-32b-instruct
model_revision     text          -- weight hash or image digest
prompt_version     text          -- git sha of the prompt package
schema_version     text
temperature        numeric       -- required 0 in v1
dossier_hash       text          -- hash of ordered input chunk ids
status             text          -- running, proposal_ready, failed, cancelled
tool_call_count    int
token_input        int
token_output       int
started_at         timestamptz
finished_at        timestamptz null
error              text null
```

Unique `(lead_id, attempt)`.

### 5.6 `ledger.proposal_bundle`

```text
id                 ulid pk
investigation_id   ulid fk unique
schema_version     text
body               jsonb         -- validated
body_hash          text
created_at         timestamptz
```

`body` contains proposed entities, assertions, measurements, uncertainties, and suggested follow-up lookups. It is immutable. The applier never “fixes” it in place; a human or a replay writes a decision that cites it.

### 5.7 `ledger.entity`

```text
id              ulid pk
entity_type     text
canonical_name  text
status          text     -- provisional, active, merged, suppressed
merged_into     ulid null
created_at      timestamptz
```

Entity types:

`organization`, `facility`, `product`, `product_version`, `component`, `vulnerability`, `weakness`, `technique`, `malware`, `observable`, `threat_actor`, `campaign`, `incident`, `sector`, `geography`, `data_class`, `identity` (rare).

Persons are `identity` and default `suppressed` from public projection. Prefer `party.responder` stated as an organization.

### 5.8 `ledger.entity_alias`

```text
id            ulid pk
entity_id     ulid fk
alias         text
alias_type    text    -- legal, dba, former, ticker, cpe, synonym, misspelling
source_id     ulid null
valid_from    date null
valid_to      date null
```

### 5.9 `ledger.assertion`

```text
id                   ulid pk
predicate            text
subject_entity_id    ulid null
polarity             text          -- affirms, denies
epistemic_status     text
origin_kind          text          -- source_extraction, human, rule, correlation, model_ungrounded
modality             text          -- stated, allegation, inference
confidence           numeric(3,2) null
valid_from           timestamptz null
valid_to             timestamptz null
time_precision       text
asserted_at          timestamptz null
recorded_at          timestamptz
proposal_id          ulid null
supersedes           ulid null
superseded_by        ulid null
object               jsonb
track                text          -- existence, technical, impact, attribution
```

`confidence` is optional and must not be displayed as a single incident “truth percent.” It is for ranking review queues after calibration exists. Until the eval program calibrates it, the UI hides the number and shows status enums only.

`object` is schema-validated per predicate. Examples:

```json
{
  "predicate": "system.relationship",
  "object": {
    "incident_id": "…",
    "product_id": "…",
    "relationship": "exploited",
    "version_id": "…",
    "deployment_id": "…"
  }
}
```

```json
{
  "predicate": "actor.link",
  "object": {
    "incident_id": "…",
    "actor_id": "…",
    "strength": "claimed_by_source",
    "claiming_source_id": "…"
  }
}
```

### 5.10 `ledger.evidence_span`

```text
id              ulid pk
assertion_id    ulid fk
document_id     ulid fk
start_char      int
end_char        int
quote           text
role            text     -- primary, supporting, contradicting
independence_group_id ulid
```

The quote is a copy of the slice at insert time so later parser changes do not break the citation. `start_char` still points at the document version used.

Every assertion with `origin_kind = source_extraction` must have at least one evidence span. The database enforces this with a deferred constraint triggered by the applier (proposals may be checked in application code before insert).

### 5.11 `ledger.independence_group`

```text
id            ulid pk
root_artifact_id ulid
method        text    -- exact_hash, canonical_url, syndication_rule, manual
note          text
```

### 5.12 `ledger.review_decision`

```text
id              ulid pk
subject_type    text    -- bundle, assertion, merge, alias, publication
subject_id      ulid
decision        text    -- accept, reject, quarantine, request_reinvestigation, merge, split
reason_code     text
reviewer_type   text    -- human, policy
reviewer_id     text
policy_version  text
notes           text
created_at      timestamptz
```

### 5.13 `ledger.entity_link` (resolution only)

Used for “same organization” decisions. Not for threat correlation. Correlation has its own table so a merge is not confused with a campaign hypothesis.

```text
id            ulid pk
type          text     -- same_as
from_id       ulid
to_id         ulid
decision_id   ulid
created_at    timestamptz
```

## 6. Projection tables

These may be truncated and rebuilt.

### 6.1 `proj_public.incident`

```text
id
public_slug
title
existence_status       -- reported, corroborated, verified, disputed, retracted
technical_status       -- unknown, partial, corroborated, verified
impact_status
attribution_status     -- none, alleged, assessed, confirmed
occurrence_start
occurrence_end
occurrence_precision
detection_at
disclosure_at
victim_org_id
victim_name
hq_geo_id
primary_sector_id
summary                -- template-rendered from assertions, not free model prose
last_material_at
policy_version
built_at
```

`summary` is generated by a **template** over accepted assertions (“{org} disclosed an incident on {date}. Operations were {status}.”). A model narrative, if shown at all, is stored separately, labeled “generated overview,” and cannot introduce nouns that are not in the accepted assertion set. A lint check enforces that.

### 6.2 `proj_public.incident_lineage`

`(incident_id, assertion_id, role)` so the UI can open citations.

### 6.3 Deployment, measurement, product, actor link

Public copies of the analyst projections with rows dropped when:

- the supporting assertion is not publicly allowed, or
- the source license is `internal_only`, or
- the row would name a suppressed entity.

Internal-only evidence can still **support** a public status internally while the public page cites only the public source. If there is no public source, the fact does not appear publicly. Analysts still see it.

### 6.4 `proj_*.measurement`

```text
id
incident_id
metric_code
qualifier          -- exact, approximate, at_least, at_most, range, qualitative, unknown
value_numeric      numeric null
value_min          numeric null
value_max          numeric null
value_text         text null
unit               text
scope              text
data_class_id      ulid null
epistemic_status   text
valid_from
recorded_at
supersedes         ulid null
assertion_id
```

Rules for qualifiers:

| Qualifier | Required fields |
|---|---|
| exact | `value_numeric` |
| approximate | `value_numeric` |
| at_least | `value_min` |
| at_most | `value_max` |
| range | `value_min` and `value_max` |
| qualitative | `value_text` |
| unknown | none |

A later revision inserts a new measurement and points `supersedes` at the old. Both remain. The projection’s “current” view picks the non-superseded one. The incident page shows the chain.

## 7. Software catalog vs deployment

The catalog is reference data. A deployment is **this victim’s instance** in **this incident**.

```text
catalog.vendor (id, name, aliases)
catalog.product (
  id, vendor_id, name,
  product_class,          -- application, os, firmware, cloud_service,
                          -- identity, network_appliance, ot, library, protocol
  cpe_vendor, cpe_product
)
catalog.version (
  id, product_id,
  scheme,                 -- semver, build, kb, cpe, raw
  raw_label,
  sort_key,
  start_inclusive, end_inclusive   -- for ranges; point versions have equal ends
)

proj_*.deployment (
  id,
  incident_id,
  product_id,
  version_id null,
  relationship,           -- targeted, exploited, affected, exposed, present, unknown
  deployment_model,       -- on_prem, iaas, saas, hybrid, endpoint, ot, unknown
  exposure,               -- internet, partner, internal, unknown
  environment,            -- prod, nonprod, unknown
  assertion_id
)

proj_*.config_fact (
  id,
  deployment_id,
  fact_key,
  fact_value jsonb,
  epistemic_status,
  assertion_id
)
```

Catalog rows are global. Deployments are not reused across incidents. If two incidents involve the same tenant, that is a correlation question, not a shared deployment row, unless a human asserts it is the same system **and** that fact is useful. Default: do not assume it.

CVE records live in `catalog.vulnerability` keyed by CVE id, refreshed from NVD-class sources, with our own supersession when NVD is later corrected. A CVE page joining to incidents uses assertions of `weakness.exploited` or `weakness.present_not_shown_exploited`, never a fuzzy text match alone.

## 8. Observables

```text
catalog.observable (
  id,
  obs_type,          -- ipv4, ipv6, domain, url, email, md5, sha1, sha256,
                     -- btc, cert_sha256, ja3, mutex, other
  value_normalized,
  unique (obs_type, value_normalized)
)

ledger assertion predicate observable.seen object:
  observable_id, incident_id,
  role,              -- phishing, delivery, c2, exfil, staging, victim_owned,
                     -- payment, unknown
  first_seen, last_seen
```

Defanging is a display concern. Storage is normalized (lowercase host, canonical hash).

Victim-owned IP addresses are `role = victim_owned` and **public projection drops them** unless the victim published them. Internal hostnames are dropped publicly by default.

## 9. Organizations, sectors, places

Organizations carry:

- legal name, aliases, former names
- optional parent organization (assertion-backed, dated)
- HQ geography
- sectors: many-to-many, because conglomerates exist. One `primary` flag for rollups, assertion-backed.

Sector taxonomy:

- NAICS code when known
- A fixed critical-infrastructure set aligned to CISA sectors for the CI dashboard
- `unknown` rather than a guessed NAICS from the model

Geography is a dimension table (country, and admin1 for countries we support, starting with US states). Every geo assertion has `geo_role`. The map widget defaults to `affected_population` if present, else `headquarters`, and the caption says which.

## 10. Threat actors

Actors are entities with aliases (`UNC####`, marketing names, vendor names). We do **not** unify “Scattered Spider” and a vendor’s synonym automatically. A `same_as` link between actor entities requires a decision record citing a source that asserts the synonym. Until then they are separate, and the UI may show “also referred to as” only when the link exists.

## 11. Campaigns

A campaign is an entity created only by an explicit decision. Correlation hypotheses do not mint campaigns. Promoting a cluster of hypotheses to a campaign is a human action and starts as analyst-only.

## 12. Audit

`ledger.audit_event` is append-only:

```text
id, at, actor, action, subject_type, subject_id, payload jsonb
```

Database permissions: no `UPDATE` or `DELETE` for the application role on `assertion`, `evidence_span`, `proposal_bundle`, `artifact`, `audit_event`. Corrections are new rows. Operational mistakes (PII stored despite policy) use a break-glass **suppression** flag plus a tombstone, not a silent delete, and the artifact object is deleted from storage under a recorded legal hold process. See doc 11.

## 13. Row-level security

| Role | Can read |
|---|---|
| `public_api` | `proj_public.*` |
| `analyst_api` | `proj_public.*`, `proj_analyst.*`, `ledger.proposal_bundle`, `ledger.investigation` |
| `applier` | insert ledger facts |
| `projector` | read ledger, write proj_* |
| `ingest` | insert artifacts and leads |

The analyst UI never receives the `applier` connection string.

## 14. Indexing notes

- Assertion by `(subject_entity_id, predicate)` and by `epistemic_status`
- GIN on `object` jsonb for predicate-specific generated columns (`incident_id`, `product_id`) extracted into real columns by the applier for the hot predicates. Do not rely on jsonb scans for dashboard filters.
- Measurement by `(metric_code, incident_id)`
- Observable unique normalized value
- Document chunk ivfflat or hnsw on embedding, partitioned by investigation if size requires. Chunks can be dropped after the investigation is accepted; the quotes live in `evidence_span`. Recommendation: keep chunks for open investigations and 90 days after, then drop embeddings, keep text.

## 15. What is deliberately not a column on incident

| Rejected column | Why |
|---|---|
| `actor` | Collapses the attribution track |
| `cve` | Many, and presence ≠ exploitation |
| `records_lost` | Measurement with qualifier and history |
| `country` | Ambiguous geo role |
| `software` | Deployment grain is the real model |
| `confidence_percent` | Invites false precision |
| `summary` authored once by an LLM into the ledger | Becomes an untraceable fact |

## 16. Identifier stability guarantee

Once a `public_slug` is minted, it is not recycled. If the incident is retracted, the URL remains and renders the retraction. If two public incidents merge, the loser slug redirects forever.
