# CyberAttacks.live

System specification for a verification-first cyber incident intelligence platform.

This bundle is the product and technical spec. It is not an implementation, a scrape of existing feeds, or a claim that any real organization was attacked. The worked example in [14-worked-example.md](14-worked-example.md) is fictional on purpose.

**Status (2026-12-17).** This revision removes the research harness. The build starts at the ledger and Tier A parsers. There is no model in the system to be built.

## What this is

CyberAttacks.live is a system that:

1. Accepts **leads** (official disclosures, journalistic reports, attacker claims, tips, hearsay).
2. Preserves the raw source unchanged, as an immutable artifact. Connectors do not write assertions.
3. Assigns signal class by rule. Structured Tier A sources are parsed by versioned deterministic parsers. Prose is coded by a human reviewer looking at the document. Coding of one lead does not read another lead’s draft notes.
4. Promotes only **cited, policy-checked claims** into a ledger. Humans accept. Deterministic policy assigns epistemic status.
5. Projects those claims into incidents, software-targeting records, metrics, and a public site. Public factual sentences are templates.

It does **not** show “every cyberattack happening live.” Most attacks are never detected or never disclosed. The product shows **publicly observed and reported cyber activity**. It keeps four clocks — occurrence, detection, disclosure, and recorded. The default dashboard axis is disclosure. “Live” means collection is continuous, not that events are contemporaneous.

## How to read the spec

| Doc | Read it for |
|---|---|
| [01-vision-and-principles.md](01-vision-and-principles.md) | Purpose, users, epistemic rules, what we refuse to imply |
| [02-system-architecture.md](02-system-architecture.md) | Components, trust boundaries, why this shape |
| [03-data-model.md](03-data-model.md) | Ledger, entities, time, identifiers. The schema to build |
| [04-lead-pipeline-and-verification.md](04-lead-pipeline-and-verification.md) | States, gates, corroboration, publish policy |
| [05-coding-and-citation.md](05-coding-and-citation.md) | Deterministic parsers, human coding of prose, citation lint, proposal bundles |
| [06-software-network-and-configuration.md](06-software-network-and-configuration.md) | What was targeted, exploited, affected, or merely exposed |
| [07-correlation-and-attribution.md](07-correlation-and-attribution.md) | Links between incidents without fake certainty |
| [08-metrics-and-dashboard.md](08-metrics-and-dashboard.md) | Metric definitions, summing rules, dashboard |
| [09-product-surfaces-and-api.md](09-product-surfaces-and-api.md) | Public site, analyst console, API |
| [10-sources-and-ingestion.md](10-sources-and-ingestion.md) | Source classes, connectors, licensing posture |
| [11-trust-safety-and-operations.md](11-trust-safety-and-operations.md) | Harm, PII, leak sites, security of the platform |
| [12-delivery-roadmap.md](12-delivery-roadmap.md) | Build order |
| [13-decisions-and-non-goals.md](13-decisions-and-non-goals.md) | Choices made, alternatives rejected |
| [14-worked-example.md](14-worked-example.md) | One fictional lead, end to end |

Doc 05 is [05-coding-and-citation.md](05-coding-and-citation.md). There is no `05-ai-research-harness.md`.

## Write path

Connectors store immutable artifacts and do not write assertions. Rules assign signal class. Structured Tier A sources (filings, portal rows, spreadsheets) are read by versioned deterministic parsers that emit proposal bundles (origin rule). Prose is coded by a human reviewer looking at the document. A citation linter rejects any factual assertion whose quote is not an exact substring, and rejects any bundle that tries to set epistemic status. Deterministic policy assigns reported / corroborated / verified. Humans accept. Projectors rebuild public pages from templates.

Auto-accept does not replace that path. It stays the narrow list in [13-decisions-and-non-goals.md](13-decisions-and-non-goals.md) (D18): hash duplicate, identical extra citation, non-incident catalog refresh, and rule-based out-of-scope. Those cases do not create a new factual claim and do not set epistemic status.

## System of record

The system of record is an append-only **claim ledger** in PostgreSQL, not a mutable “incidents” table and not a graph database. Incidents are projections. Raw documents live in immutable object storage. Evidence quotes are exact substrings of those artifacts. A deterministic publish policy decides what analysts can see and what the public can see. Dashboards read rebuildable projections. OpenSearch is deferred until needed; if built, it is a projection of the ledger and can be rebuilt, never a source of truth. A graph database is deferred. Redis is cache, locks, and rate limits only. Temporal, or an equivalent durable workflow engine, runs the connector outbox, parser jobs, projection rebuilds, and human-review timeouts. It is not a model loop. Celery is rejected. Spreadsheets are exports only. The application stack is FastAPI and Next.js. The intended host is Azure, with no GPU tier. Analyst and public projections exist from the first migration. Software, version, deployment, and configuration are modeled separately so “Exchange was involved” cannot be confused with “Exchange Server 2019 CU14, hybrid, legacy auth enabled, internet-facing, exploited.”

## Status vocabulary used everywhere

These words are reserved. Do not paraphrase them in the UI.

| Term | Meaning |
|---|---|
| Lead | An inbound item that might describe an incident. Not an incident. |
| Artifact | Immutable bytes we fetched or were given. |
| Assertion | One atomic claim, with evidence, time, and epistemic status. |
| Reported | A source said it. We have not established it beyond that source. |
| Corroborated | At least two **independent** sources affirm it. Syndication does not count. |
| Verified | A primary party in a position to know (victim, regulator, vendor IR, government IR) has confirmed this specific fact, and our policy grade accepts that class of source for this predicate. |
| Inferred | The platform produced it (correlation). Never displayed as reported fact. |
| Allegation | Claim by an interested non-victim source, especially an attacker leak site. |
| Retracted | Withdrawn by the source or superseded by a correction we accept. |

Confirmation is tracked on **four separate tracks**. An incident can be officially disclosed while the actor, the CVE, and the headcount remain alleged or unknown:

1. Event existence
2. Technical narrative (systems, vulns, techniques)
3. Impact measurements
4. Attribution

## Launch posture

Build **one ledger** and **two projections** from the first migration:

- **Analyst projection** — leads, review, inferences, disputes.
- **Public projection** — only what publish policy allows. Public factual sentences are templates traceable to assertion IDs.

Operate analyst-private until the publish policy is in force. Then open the public projection. Do not bolt a public/private split on later.

## Out of scope for this bundle

Application code, infrastructure-as-code, and sample data files. Those should be written against this spec, not instead of it. This revision does not specify a model, a research harness, prompt text, or an evaluation gold set.
