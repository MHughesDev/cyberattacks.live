# CyberAttacks.live

System specification for a verification-first cyber incident intelligence platform.

This bundle is the product and technical spec. It is not an implementation, a scrape of existing feeds, or a claim that any real organization was attacked. The worked example in [14-worked-example.md](14-worked-example.md) is fictional on purpose.

## What this is

CyberAttacks.live is a system that:

1. Accepts **leads** (official disclosures, journalistic reports, attacker claims, tips, hearsay).
2. Preserves the raw source unchanged.
3. Investigates **each lead in isolation** with a local AI research harness.
4. Promotes only **cited, policy-checked claims** into a ledger.
5. Projects those claims into incidents, software-targeting records, metrics, and a public site.

It does **not** show “every cyberattack happening live.” Most attacks are never detected or never disclosed. The product shows **publicly observed and reported cyber activity**, and it always separates **when something happened** from **when it was published**.

## How to read the spec

| Doc | Read it for |
|---|---|
| [01-vision-and-principles.md](01-vision-and-principles.md) | Purpose, users, epistemic rules, what we refuse to imply |
| [02-system-architecture.md](02-system-architecture.md) | Components, trust boundaries, why this shape |
| [03-data-model.md](03-data-model.md) | Ledger, entities, time, identifiers. The schema to build |
| [04-lead-pipeline-and-verification.md](04-lead-pipeline-and-verification.md) | States, gates, corroboration, publish policy |
| [05-ai-research-harness.md](05-ai-research-harness.md) | Local 32B investigator, tools, isolation, eval gates |
| [06-software-network-and-configuration.md](06-software-network-and-configuration.md) | What was targeted, exploited, affected, or merely exposed |
| [07-correlation-and-attribution.md](07-correlation-and-attribution.md) | Links between incidents without fake certainty |
| [08-metrics-and-dashboard.md](08-metrics-and-dashboard.md) | Metric definitions, summing rules, dashboard |
| [09-product-surfaces-and-api.md](09-product-surfaces-and-api.md) | Public site, analyst console, API |
| [10-sources-and-ingestion.md](10-sources-and-ingestion.md) | Source classes, connectors, licensing posture |
| [11-trust-safety-and-operations.md](11-trust-safety-and-operations.md) | Harm, PII, leak sites, security of the platform |
| [12-delivery-roadmap.md](12-delivery-roadmap.md) | Build order |
| [13-decisions-and-non-goals.md](13-decisions-and-non-goals.md) | Choices made, alternatives rejected |
| [14-worked-example.md](14-worked-example.md) | One fictional lead, end to end |

## Design in one paragraph

The system of record is an append-only **claim ledger** in PostgreSQL, not a mutable “incidents” table and not a graph database. Raw documents live in immutable object storage. A workflow engine runs one isolated investigation per lead against a local ~32B model that is allowed to **extract** from a dossier, not to **recall** facts from its weights. A deterministic publish policy decides what analysts can see and what the public can see. Dashboards read rebuildable projections. Search (OpenSearch) and any future graph engine are projections of the ledger, never sources of truth. Software, version, deployment, and configuration are modeled separately so “Exchange was involved” cannot be confused with “Exchange Server 2019 CU14, hybrid, legacy auth enabled, internet-facing, exploited.”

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
| Inferred | The platform produced it (correlation or model). Never displayed as reported fact. |
| Allegation | Claim by an interested non-victim source, especially an attacker leak site. |
| Retracted | Withdrawn by the source or superseded by a correction we accept. |

Confirmation is tracked on **four separate tracks**. An incident can be officially disclosed while the actor, the CVE, and the headcount remain alleged or unknown:

1. Event existence
2. Technical narrative (systems, vulns, techniques)
3. Impact measurements
4. Attribution

## Launch posture

Build **one ledger** and **two projections** from the first migration:

- **Analyst projection** — leads, investigations, inferences, disputes.
- **Public projection** — only what publish policy allows.

Operate analyst-private until the policy gates and evaluation suite are real. Then open the public projection. Do not bolt a public/private split on later.

## Out of scope for this bundle

Application code, infrastructure-as-code, prompt text dumps, and sample data files. Those should be written against this spec, not instead of it.
