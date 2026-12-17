# 12 — Delivery roadmap

## 1. How to use this roadmap

Each phase has an outcome, a slice of the spec to implement, and a reason not to start the next phase early. Dates are not promised. Order is.

The team can be small. The order assumes one or two engineers who would rather have a trustworthy ledger than a pretty map.

## 2. Phase 0 — Ledger skeleton

**Outcome:** a database that can represent one hand-entered incident the way doc 03 requires, and rebuild a projection from scratch.

Build:

- PostgreSQL schemas `ledger`, `catalog`, `proj_analyst`, `proj_public`
- Artifact store interface and local or cloud bucket
- Registries loaded from files: predicates, metric codes, config keys, a dozen products
- Applier that accepts a hand-entered bundle JSON and writes assertions with evidence constraints
- Projector for incident, deployment, measurement
- One fixture test, the fictional example in doc 14: projection matches expected statuses and the people-affected figure stays `at_least`

No web UI, no scrapers, no model.

**Exit:** delete projections, rebuild, test still passes. Supersede the headcount in the fixture; the old value remains queryable.

## 3. Phase 1 — Intake of primary sources

**Outcome:** Tier A connectors store artifacts and open leads. Deterministic parsers emit bundles for stable tables. Humans code prose and accept or reject in a minimal console.

Build:

- Connector contract, two or three Tier A sources, not twenty
- Parsers for stable tables, human coding for prose, same bundle schema (`origin = rule` or `origin = human`)
- Dedup by content hash and canonical URL
- Independence groups for exact reprints
- Minimal review console
- Queues `Q-new-victim`, `Q-existence`, `Q-impact`
- Audit log and the two-role split at least in the data model
- Policy version checks on review commands
- Reinvestigation when a later fetch of the same canonical URL changes content hash

The other queues in doc 04 (`Q-technical`, `Q-actor`, `Q-entity`, `Q-contradiction`, `Q-merge`, `Q-retraction`) are the same console. Add them as those predicates show up. They are not a separate phase.

Entity alias confirmation (doc 04) lives in this console. Growing the product catalog from observed aliases is Phase 3.

Auto-accept stays the narrow list in doc 04: content-hash duplicates, an additional citation to an assertion that already matches exactly, catalog CVE metadata that is not incident-linked, and out-of-scope rejection when a rule matched. These phases do not widen it.

Do not build: the public site, a leak-site crawler, OpenSearch if SQL fixtures are still small. Add OpenSearch when indicator or full-text search is actually needed, not before the first thousand artifacts if it slows the phase.

**Exit:** a week of real filings can be processed, every public-eligible fact has a quote, and a reprint does not corroborate.

## 4. Phase 2 — Public read surface

**Outcome:** a stranger can open the site and not be misled.

Build:

- Next.js public pages: overview, incident, product, about-these-numbers
- Public API GETs from doc 09, with filter echo
- Template renderer and noun lint
- Default filter and summing compiler for incident counts, product relationship splits, and one bound-aware impact metric
- RSS of new public incidents
- Correction form stored as a lead

Do not build: accounts for the public, alerts, risk scores.

**Exit:** any sentence lands on a quote. The fictional fixture and a handful of real accepted incidents render. Chart footers match the query. A sampled week of public assertions has zero uncited facts and zero syndication-as-corroboration.

## 5. Phase 3 — Targeting depth

**Outcome:** the systems pages answer the operator question.

Build:

- Product catalog growth from observed aliases, curated
- CVE catalog refresh and KEV flag as catalog facts
- ATT&CK pin
- Config-fact registry in the UI
- Coverage numbers on every product chart
- Deterministic refusal to treat unknown MFA as a value

**Exit:** a mentioned CVE cannot increment the exploited count. For the top products in the corpus, a user can see relationship split, version coverage, and exploited-versus-mentioned weaknesses.

## 6. Phase 4 — Correlation, analyst-only

**Outcome:** high-specificity shared observables surface as hypotheses.

Build:

- Rule runner, stop list, role matrix
- Hypothesis console
- Rejection stickiness

Do not build: a public inference panel, a graph database, embedding clusters of incidents, platform attributions.

**Exit:** a planted fixture with a shared rare hash produces one `high` hypothesis, and a shared `8.8.8.8` produces none.

## 7. Phase 5 — Continuous operation

**Outcome:** the system is boring to run and useful to watch.

Build:

- Decaying refetch of victim notices
- Alert subscriptions on projection changes (email or webhook)
- API keys and higher rate limits
- Dataset export with qualifier columns and footer
- Connector health paging as in doc 11
- Optional licensed enrichment in the analyst console, still `internal_only`

**Exit:** a failed source does not take the public site down. An alert never fires from an unaccepted lead.

## 8. Staffing shape

Not a large org chart. Responsibilities that must not be the same unreviewed moment:

- Person A accepts a new public victim
- Person B is the other identity on that decision when the publisher role is enforced
- Someone owns the source-license list and the parser fixtures

Those can be the same two humans with distinct accounts. Two identities are required on a new public victim.

## 9. Suggested first milestone demo

One path, end to end, on real public data plus the fictional regression fixture:

1. Ingest one regulator filing and one reprint.
2. Parser or human creates assertions; reprint does not corroborate.
3. Public page shows disclosure date, occurrence window, one system with unknown version, one `at_least` measurement.
4. A second filing revises the number; the page shows both.

If that demo is solid, the product is real. Everything else is coverage and speed.

## 10. What not to parallelize early

Do not parallelize the site, the graph, and an agent framework. There is no agent framework.

Do not backfill ten years before the projection and the correction path work on ten incidents.

The scarce resource is trusted structured history. Spend engineering on that.
