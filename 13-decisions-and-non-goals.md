# 13 — Decisions and non-goals

This file records the choices that shaped the spec, including departures from the earlier sketch (Next.js + FastAPI + Postgres + OpenSearch + Celery + Redis + graph-later + Excel). Where the sketch was right, it stays.

## 1. Decisions

| # | Decision | Instead of | Reason |
|---|---|---|---|
| D1 | Claim ledger is the system of record. Incidents are projections. | A mutable `incidents` table as truth | Revisions, disputes, and rebuilds are normal, not edge cases |
| D2 | Four confirmation tracks: existence, technical, impact, attribution | One status per incident | A disclosed event can still have an unknown CVE and an alleged actor |
| D3 | Leads are the ingress object. One isolated investigation each. | Agents that share a memory of “what we’re seeing” | Shared memory fabricates corroboration |
| D4 | Local ~32B model extracts from a dossier with spans. It does not publish and does not use parametric memory as evidence | A cloud agent that “researches the web” and writes incidents | Licensing, privacy, hallucination, and audit |
| D5 | Temporal (or an equivalent durable workflow engine) runs investigations | Celery + Redis as the queue of record | Lost and double jobs corrupt a ledger |
| D6 | Redis remains for cache, locks, and rate limits | Using Redis as truth | Acceptable to lose |
| D7 | OpenSearch is a rebuildable projection | Search engine as a system of record | Drift must lose to Postgres |
| D8 | Graph database deferred. Correlation edges live in Postgres | Neo4j in phase 1 | Edge semantics will change; two stores will diverge |
| D9 | Spreadsheets are exports only | Excel as the working database | Already the right instinct in the sketch |
| D10 | Public and analyst projections exist from the first migration. Public launch waits for policy. | Private app now, “we’ll clean it up to go public” | The cleanup is the product |
| D11 | v1 does not publicly show leak-site-only victims or platform attribution | A more complete-looking map | False victim statements and false attribution cost more than missing rows |
| D12 | Software is catalog + deployment + relationship enum + config facts | A text column `software` | The actual question is version, exposure, and exploited vs mentioned |
| D13 | Unknown is stored and coverage is displayed. No imputation. | Fill gaps with the model for nicer charts | Invented MFA rates will be quoted |
| D14 | Measurements have qualifiers. Mixed qualifiers do not become a point total. | `records_lost int` | Sources speak in bounds |
| D15 | Three public clocks: occurrence, detection, disclosure. Default axis is disclosure. | A single `date` | “Live” otherwise becomes a lie |
| D16 | Syndication collapses to one independence group | Article count as confidence | Reprints are not evidence |
| D17 | Deterministic parsers for tables; model for prose | Model reads CSV | Parsers are testable |
| D18 | Narrow auto-accept until eval gates are green, then widen per predicate | Auto-publish when the model is “confident” | Confidence is not calibrated on day one |
| D19 | Azure is the intended host, behind storage and model interfaces | Multi-cloud abstraction theater, or deep Azure lock-in in the domain code | One cloud is enough; the GPU and the ledger should still be movable |
| D20 | FastAPI and Next.js remain the application stack | A different web framework for taste | The sketch was fine here. Do not spend the design on it |
| D21 | No public risk score | A number executives can paste | It would overclaim and harm named organizations |
| D22 | No malware bodies, no stolen-data samples | “Complete evidence locker” | Harm and legal exposure |
| D23 | Campaigns and public correlation copy wait | Shipping the “relationship detected” banner in v1 | The banner is the right feature, on supported hypotheses, after the rules exist. The schema is ready now |
| D24 | Fictional worked example only in this spec | Using a real local organization as the sample | The spec itself must not allege a breach |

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
- Let the model mark its own homework as verified
- Use article velocity as a verification signal
- Rank geographies on tiny counts
- Maintain two truths (a spreadsheet and a database)

## 4. Open items that are intentionally not decided

These do not block Phase 0.

| Item | Lean | Needs |
|---|---|---|
| Exact 32B weight file | A current Apache- or similarly licensed instruct model in the 32B class, chosen at pin time | Eval gate, not a brand preference |
| Which three Tier A portals are first | One federal filing feed, one breach-notice portal with stable structure, one vendor PSIRT | A half-day source spike on HTML stability |
| Whether public read API is anonymous at launch | Yes, heavily cached and rate-limited, no bulk export | Launch review |
| When leak-site listing collection is automated | Not before public v1 | Sandbox design and legal review |
| When the public “technical relationship” panel turns on | After Phase 6 has been analyst-only long enough to see false pairs | Policy version bump |
| Second human on every new victim vs sampled audit | Two identities before public launch | Staffing reality |
| Hosted Postgres vendor details | Azure flexible server or equivalent | Cost at backup and storage size |

## 5. Success, in one test

Take a document that says a utility “believes at least 12,000 customers” were affected, that operations were disrupted, and that a VPN appliance was involved but unnamed. The public incident should show:

- existence according to the source class
- `persons_affected` qualifier `at_least`, value 12000, scope customers
- a deployment with product unresolved or class `remote_access`, relationship only as strong as the verb in the notice, version unknown, exposure unknown unless stated
- no actor
- no CVE
- a coverage reality that is mostly unknown
- a citation on every one of those statements

If a future implementation fills any of those unknowns to look finished, it is out of spec.
