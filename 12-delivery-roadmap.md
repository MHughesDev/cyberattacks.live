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
- Applier that accepts a hand-written proposal bundle JSON and writes assertions with evidence constraints
- Projector for incident, deployment, measurement
- One fixture incident (the fictional example in doc 14) as an automated test: projection matches expected statuses and the people-affected figure stays `at_least`

Do not build: web UI, model, scrapers.

**Exit:** delete projections, rebuild, test still passes. Supersede the headcount in the fixture, old value remains queryable.

## 3. Phase 1 — Intake of primary sources

**Outcome:** Tier A connectors store artifacts and open leads. Templated portals get deterministic parsers that emit bundles. Humans accept or reject in a minimal console (even a very plain one).

Build:

- Connector contract, two or three Tier A sources, not twenty
- Dedup by content hash and canonical URL
- Independence groups for exact reprints
- Review queues `Q-new-victim`, `Q-existence`, `Q-impact`
- Audit log and the two-role split at least in the data model

Do not build: public site, leak-site crawler, OpenSearch if SQL fixtures are still small. Add OpenSearch when indicator or full-text search is actually needed, not before the first thousand artifacts if it slows the phase.

**Exit:** a week of real filings can be processed, every public-eligible fact has a quote, and a reprint does not increase corroboration.

## 4. Phase 2 — Public read surface

**Outcome:** a stranger can open the site and not be misled.

Build:

- Next.js public pages: overview, incident, product, about-these-numbers
- Public API GETs from doc 09 with filter echo
- Template renderer + noun lint
- Default filter and summing compiler for incident counts, product relationship splits, and one bound-aware impact metric
- RSS of new public incidents
- Correction form stored as a lead

Do not build: accounts for the public, alerts, risk scores.

**Exit:** the fictional fixture and a handful of real accepted incidents render. A reviewer can point at any sentence and land on a quote. Chart footers match the query.

## 5. Phase 3 — Harness in shadow

**Outcome:** the local 32B investigates real leads without touching the public projection.

Build:

- Model server on a GPU box, pinned revision
- Temporal workflow `InvestigateLead`
- Tools in doc 05, especially citation lint
- Gold set of 50, including injection and ambiguity cases
- Trace storage
- Analyst view of bundle vs what the human decided

Do not build: auto-accept, multi-agent debate, web search tool.

**Exit:** eval gates from doc 05 run nightly. Shadow bundles exist for new Tier A prose. A human can still process the queue without reading the model output, so the model is not on the critical path.

## 6. Phase 4 — Policy tightens, harness can propose for real

**Outcome:** reviewers work from proposals. Auto-accept remains the narrow list in doc 04.

Build:

- Policy version checks on commands
- Queues for technical, actor, contradiction, merge
- Reinvestigation on changed content hashes
- Entity alias workflow
- Expand gold set toward 200 from disagreements

**Exit:** citation exactness gate green on the pinned model. A sampled audit of a week of public assertions finds zero uncited facts and zero syndication-as-corroboration. Only then consider widening auto-accept, one predicate at a time, starting with “additional citation to an identical existing assertion,” which should already be on.

## 7. Phase 5 — Targeting depth

**Outcome:** the systems pages answer the operator question.

Build:

- Product catalog growth from observed aliases, curated
- CVE catalog refresh and KEV flag as catalog facts
- ATT&CK pin
- Config-fact registry in the UI
- Coverage numbers on every product chart
- Deterministic refusal to treat unknown MFA as a value

**Exit:** for the top products in the corpus, a user can see relationship split, version coverage, and exploited-vs-mentioned weaknesses. A test asserts a “mentioned CVE” cannot increment the exploited count.

## 8. Phase 6 — Correlation, analyst-only

**Outcome:** high-specificity shared observables surface as hypotheses.

Build:

- Rule runner, stop list, role matrix
- Hypothesis console
- Rejection stickiness

Do not build: public inference panel, graph database, embedding clusters of incidents, platform attributions.

**Exit:** a planted fixture with a shared rare hash produces one `high` hypothesis, and a shared `8.8.8.8` produces none.

## 9. Phase 7 — Continuous operation and external users

**Outcome:** the system is boring to run and useful to watch.

Build:

- Decaying refetch of victim notices
- Alert subscriptions on projection changes (email or webhook)
- API keys and higher rate limits
- Dataset export with qualifier columns and footer
- Connector health paging as in doc 11
- Optional licensed enrichment in the analyst console, still `internal_only`

**Exit:** a failed source does not affect public availability; a GPU outage only grows workflow backlog; an alert never fires from an unaccepted lead.

## 10. Staffing shape

Not a large org chart. Responsibilities that must not be the same unreviewed moment:

- Person A accepts a new public victim
- Person B is the other identity on that decision when the publisher role is enforced
- Someone owns the source-license list
- Someone owns the gold set and can block a model pin

Those can be the same two humans with distinct accounts.

## 11. Suggested first milestone demo

One path, end to end, on real public data plus the fictional regression fixture:

1. Ingest one regulator filing and one reprint.
2. Parser or human creates assertions; reprint does not corroborate.
3. Public page shows disclosure date, occurrence window, one system with unknown version, one `at_least` measurement.
4. A second filing revises the number; the page shows both.
5. Shadow harness produces a bundle for the same filing; the diff against the human coding is visible; nothing auto-publishes.

If that demo is solid, the product is real. Everything else is coverage and speed.

## 12. What not to parallelize early

- Do not build the marketing site, the graph, and the agent framework in parallel with the ledger.
- Do not backfill ten years before the projection and the correction path work on ten incidents.
- Do not tune a 32B prompt before the citation linter exists. The linter teaches the prompt what to do.

The scarce resource is trusted structured history. Spend engineering on that.
