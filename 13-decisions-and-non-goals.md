# 13 — Decisions and non-goals

This file records the choices that shaped the spec, including departures from the earlier sketch (Next.js + FastAPI + Postgres + OpenSearch + Celery + Redis + graph-later + Excel). Where the sketch was right, it stays.

Revision 2026-12-17 removes the research harness. Truth is the source document, its source class, and a deterministic policy. There is no model in the system to be built.

## 1. Decisions

| # | Decision | Instead of | Reason |
|---|---|---|---|
| D1 | Claim ledger is the system of record. Incidents are projections. | A mutable `incidents` table as truth | Revisions, disputes, and rebuilds are normal, not edge cases |
| D2 | Four confirmation tracks: existence, technical, impact, attribution | One status per incident | A disclosed event can still have an unknown CVE and an alleged actor |
| D3 | Leads are the ingress object. One lead is coded in isolation. Coding of one lead does not read another lead’s draft notes. | A shared memory of “what we’re seeing,” or reading another lead’s draft notes | Shared memory fabricates corroboration. Isolation still matters. |
| D4 | Parsers for tables, humans for prose, policy for status. No local model in v1. | A local ~32B model that extracts from a dossier, or a cloud agent that researches the web and writes incidents | Truth is the source document, its source class, and a deterministic policy. A model is not a component. |
| D5 | Temporal (or an equivalent durable workflow engine) runs the connector outbox, parser jobs, projection rebuilds, and human-review timeouts. | Celery + Redis as the queue of record, or a workflow that runs model investigations | Lost and double jobs corrupt a ledger. This is not a model loop. |
| D6 | Redis remains for cache, locks, and rate limits | Using Redis as truth | Acceptable to lose |
| D7 | OpenSearch is deferred until needed. When it exists, it is a rebuildable projection. | Search engine as a system of record | Drift must lose to Postgres |
| D8 | Graph database deferred. Correlation edges live in Postgres | Neo4j in phase 1 | Edge semantics will change; two stores will diverge |
| D9 | Spreadsheets are exports only | Excel as the working database | Already the right instinct in the sketch |
| D10 | Public and analyst projections exist from the first migration. Public launch waits for policy. | Private app now, “we’ll clean it up to go public” | The cleanup is the product |
| D11 | v1 does not publicly show leak-site-only victims or platform attribution | A more complete-looking map | False victim statements and false attribution cost more than missing rows |
| D12 | Software is catalog + deployment + relationship enum + config facts | A text column `software` | The actual question is version, exposure, and exploited vs mentioned |
| D13 | Unknown is stored and coverage is displayed. No imputation. | Fill gaps with the model for nicer charts | Invented MFA rates will be quoted |
| D14 | Measurements have qualifiers. Mixed qualifiers do not become a point total. | `records_lost int` | Sources speak in bounds |
| D15 | Four clocks: occurrence, detection, disclosure, recorded. The public dashboard axes are occurrence, detection, and disclosure. Default axis is disclosure. Recorded is not substituted for the others. | A single `date` | “Live” otherwise becomes a lie. “Live” means collection is continuous, not that events are contemporaneous. |
| D16 | Syndication collapses to one independence group | Article count as confidence | Reprints are not evidence |
| D17 | Deterministic parsers for structured sources (filings, portal rows, spreadsheets). Humans for prose. | A model reading tables or prose | Parsers are versioned and testable. A reviewer codes prose while looking at the document. |
| D18 | Auto-accept stays the narrow list: hash duplicate, identical extra citation, non-incident catalog refresh, rule-based out-of-scope. It does not widen because a model improved. | Auto-publish on model confidence, or widening auto-accept after an eval gate | Those four cases do not create a new factual claim and do not set epistemic status. Policy assigns status. Humans accept everything else. |
| D19 | Azure is the intended host, behind a storage interface. No GPU tier. | A GPU pool, multi-cloud abstraction theater, or deep Azure lock-in in the domain code | One cloud is enough. There is no model to host. The ledger should still be movable. |
| D20 | FastAPI and Next.js remain the application stack | A different web framework for taste | The sketch was fine here. Do not spend the design on it |
| D21 | No public risk score | A number executives can paste | It would overclaim and harm named organizations |
| D22 | No malware bodies, no stolen-data samples | “Complete evidence locker” | Harm and legal exposure |
| D23 | Campaigns and public correlation copy wait | Shipping the “relationship detected” banner in v1 | The banner is the right feature, on supported hypotheses, after the rules exist. The schema is ready now |
| D24 | Fictional worked example only in this spec | Using a real local organization as the sample | The spec itself must not allege a breach |
| D25 | No extractor model in the build. A span extractor is not a phase of this spec. | Shipping a model that pulls spans, with or without tools, as implementation detail | Coding is parsers and human reviewers. See open items. This decision does not design an extractor. |

## 2. Kept from the original sketch

- Separate reported, verified, and inferred.
- PostgreSQL first.
- Ingestion isolated from the public site.
- MITRE ATT&CK, CVE/KEV, and victim-centric incidents in one model.
- Phased delivery: data, then website, then technical depth, then correlation, then continuous monitoring.
- Do not monetize before the record is something people should trust.
- The product is not “every attack live.” It is the latest publicly observed and reported activity, with occurrence and publication separated.

## 3. Non-goals, restated as refusals

The system will not:

- Claim sensor coverage it does not have
- Treat attacker bragging as confirmation
- Treat a CVE’s existence as exploitation in a named incident
- Treat a scan of an open port as a compromise
- Infer missing configuration to complete a chart
- Attribute incidents to a person
- Ship exploit code or stolen data
- Let a parser, a reviewer, or a proposal bundle assign epistemic status
- Use a model to extract, remember, narrate, or assign status
- Use article velocity as a verification signal
- Rank geographies on tiny counts
- Maintain two truths (a spreadsheet and a database)

## 4. Open items that are intentionally not decided

These do not block Phase 0. None of them adds a model to the build.

| Item | Lean | Needs |
|---|---|---|
| Which three Tier A portals are first | One federal filing feed, one breach-notice portal with stable structure, one vendor PSIRT | A half-day source spike on HTML stability |
| Whether public read API is anonymous at launch | Yes, heavily cached and rate-limited, no bulk export | Launch review |
| When leak-site listing collection is automated | Not before public v1 | Sandbox design and legal review |
| When the public “technical relationship” panel turns on | After Phase 4 has been analyst-only long enough to see false pairs | Policy version bump |
| Second human on every new victim vs sampled audit | Two identities before public launch | Staffing reality |
| Hosted Postgres vendor details | Azure flexible server or equivalent | Cost at backup and storage size |
| Whether prose volume later justifies a substring extractor | Not in this build. Not a phase. | Only if review-queue age later proves prose volume is the bottleneck. Even then it is not adopted here: it would require a new decision. The only shape that may be considered is a single no-tool substring extractor. It cannot set epistemic status, browse, or publish. This spec does not design it. |

## 5. Success, in one test

Take a document that says a utility “believes at least 12,000 customers” were affected, that operations were disrupted, and that a VPN appliance was involved but unnamed. The public incident should show:

- existence according to the source class
- `persons_affected` qualifier `at_least`, value 12000, scope customers
- a deployment with product unresolved or class `remote_access`, relationship only as strong as the verb in the notice, version unknown, exposure unknown unless stated
- no actor
- no CVE
- a coverage reality that is mostly unknown
- a citation on every one of those statements

If a future implementation fills any of those unknowns to look finished, it is out of spec. A model filling those unknowns in is the same failure. Unknown stays unknown. There is no model path.
