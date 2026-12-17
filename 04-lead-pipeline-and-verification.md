# 04 — Lead pipeline and verification

## 1. Intent

Every inbound item is a lead until policy says otherwise. Verification is a sequence of gates that **fail closed**. The model is one gate among several, and it is not the gate that assigns `verified`.

## 2. Pipeline

```mermaid
flowchart TD
    fetch[Fetch or manual entry] --> store[Store immutable artifact]
    store --> parse[Parse document]
    parse --> lead[Create lead and signal class]
    lead --> fp{Exact duplicate?}
    fp -->|yes| dup[State duplicate]
    fp -->|no| queue[Queue investigation]
    queue --> inv[Isolated investigation]
    inv --> schema[Schema and citation lint]
    schema -->|fail| dead[Dead letter replay]
    schema -->|pass| corr[Corroboration and contradiction pass]
    corr --> policy[Policy engine]
    policy --> auto[Narrow auto-accept]
    policy --> human[Human queue]
    auto --> ledger[Append assertions]
    human --> ledger
    ledger --> project[Rebuild projections]
    project --> watch[Watch for superseding sources]
    watch -->|material new artifact| queue
```

## 3. Lead states

`received`, `normalized`, `duplicate`, `queued`, `investigating`, `proposal_ready`, `in_review`, `accepted`, `rejected`, `deferred`, `reopened`.

| State | Meaning |
|---|---|
| duplicate | Same content hash or accepted fingerprint. Points at the surviving lead. |
| deferred | Not worth a 32B run yet (pure syndication of a lead already investigated). |
| rejected | Proposal produced nothing acceptable, or the item is out of scope (not an incident). The artifact remains. |
| reopened | A new artifact materially touches an accepted incident. A new investigation attempt starts. The old assertions stay until superseded. |

Transitions are written to `audit_event`. Workers do not update state without that row.

## 4. Gate details

### G0 — Retain first

Store bytes before judging them, except the hard refusals in doc 11 (malware samples, obvious bulk victim PII). Refusal still writes an audit row explaining the drop, without the bytes.

### G1 — Parse

HTML to text, PDF to text. Record `parser_version`. If parse fails, the lead exists, investigation is not started, and the item sits in a parse-repair queue. We do not OCR random images in v1 unless an operator opts in per artifact.

### G2 — Signal class and scope

Rules first, model second.

Rules examples:

- Host is on the attacker-claim list → `attacker_claim`
- Host is SEC EDGAR, a state AG breach portal, HHS OCR, ICO → `official_primary`
- Connector is “news roundup” → `journalistic`

The model may suggest a class. It cannot override a rule hit. Disagreement goes to the proposal as a note, not as a changed class.

Scope rejection, as `rejected` with a reason code, for items that are clearly:

- a patch Tuesday roundup with no incident
- a product marketing post
- a vulnerability write-up with no victim incident (those can still create or refresh `catalog.vulnerability`, via a different workflow, `EnrichVulnerability`, which does not create an incident)

### G3 — Dedup before spend

Order:

1. Exact content hash → duplicate, no model call.
2. Canonical URL + near-same publish day + same source → duplicate.
3. Syndication rule (known reprint domains, or high text overlap with an existing artifact in the same independence family) → `deferred` lead linked to the parent, no model call.
4. Soft match (similar title, same org string, occurrence window overlap) → still investigate, but the dossier is told the candidate incident ids via `search_published`, and the proposal must choose `new`, `update_candidate`, or `unrelated`. Choosing `update_candidate` does not merge. It files a suggested link for the applier.

Embedding similarity never auto-merges.

### G4 — Isolated investigation

Specified in doc 05. Output is one proposal bundle.

### G5 — Lint, no mercy

The bundle is rejected from the happy path if any of these are true:

- JSON schema invalid after one repair turn
- An assertion of `origin_kind = source_extraction` lacks a span that is an exact substring of the cited document chunk
- A span’s quote is not found in the document text
- A measurement number appears that is not in the quote (string match on the normalized number)
- A predicate is unregistered and was not parked on `extension.unregistered`
- `epistemic_status` in the proposal is anything but `candidate` (the model does not get to verify)
- The bundle introduces a person entity
- The bundle sets actor strength to `confirmed` or `assessed_by_platform` (assessment is the correlation engine or a human, not the extractor)

Failures are replayable after a prompt or schema fix. They are not hand-edited in the bundle JSON.

### G6 — Entity resolution

The applier suggests matches:

- Organization: normalized name + geography hint against aliases. Ambiguous → queue `Q-entity`.
- Product: alias table and CPE. “Exchange” alone is ambiguous → must resolve to a catalog product or remain `product_unspecified` with a low-quality flag. Aggregates of unspecified products are excluded from product rankings and counted in “unspecified.”
- CVE ids: regex plus check-digit style existence check against the catalog. Invented CVE ids are dropped, not created.

A wrong merge is worse than a duplicate org. Auto-merge only when the alias is unique and previously human-confirmed, or the legal name matches exactly and the geography does not conflict.

### G7 — Independence, corroboration, contradiction

This pass is deterministic code over the ledger, not an agent.

**Independence group assignment**

- Start with the artifact.
- If a syndication rule or near-duplicate detector says this document derives from artifact R, join R’s group.
- Near-duplicate: shingle resemblance above a high threshold **and** shared distinctive entities. Threshold is tuned on a labeled set. When unsure, leave them independent and let a human merge groups. False independence is the dangerous direction, so the default threshold is conservative: prefer under-counting corroboration.

**Corroboration**

For a predicate on a subject, if two `analyst_visible` assertions affirm the same normalized object and their evidence is in different independence groups, status may become `corroborated`.

Same object means:

- measurements: same metric code, compatible qualifier and overlapping value (exact 2000000 corroborates exact 2000000; it does not corroborate 4000000; “at least 1e6” does not upgrade an exact figure)
- relationships: same product and same relationship enum
- existence: both affirm that this org had an incident in overlapping time windows

**Contradiction**

Opposite polarity or incompatible values across groups set both assertions to `disputed` if they were otherwise acceptable, and open `Q-contradiction`. The public page prefers the higher source class; if classes tie, it shows the dispute rather than picking a winner.

A victim’s own later correction is **supersession**, not a dispute, when the same source revises itself.

### G8 — Publish policy

Policy is a versioned ruleset. Illustrative v1, to be encoded as data:

**Analyst-visible if** lint passed and a human or a narrow auto rule accepted the assertion.

**Public if** all of:

- analyst-visible
- source license allows public citation
- no suppressed entity
- track-specific rule below

| Track | Minimum to show publicly |
|---|---|
| Existence | One `official_primary` source, **or** two independent journalistic/researcher sources. A lone `attacker_claim` or lone `hearsay` is analyst-only. |
| Technical | The technical fact is in a public source and is either in the victim/vendor/government document or corroborated. Model-filled CVEs are not public. |
| Impact | The number and qualifier are in a public source quote. Ransom **paid** stays analyst-only unless a victim or a court record states it. |
| Attribution | Public only at strength `claimed_by_source` or `confirmed`, and the claim itself is public. `claimed_by_source` is rendered as allegation language. Platform assessment is analyst-only until a later policy version explicitly allows a labeled inference panel. v1 does **not** allow that panel publicly. |

**Auto-accept (no human) is limited to**

- Marking a lead duplicate by content hash
- Attaching an additional public citation to an assertion that already matches exactly
- Refreshing catalog CVE metadata that is not incident-linked
- Rejecting out-of-scope items when **rules** (not the model) matched

Everything else waits for a human until the gold-set gates in doc 05 have been green for a sustained window, and even then auto-accept expands one predicate at a time.

### G9 — Humans and queues

| Queue | Item |
|---|---|
| Q-new-victim | First time this organization would be named |
| Q-existence | Anything that would create or upgrade event existence |
| Q-technical | First exploited-relationship or CVE-exploited claim on an incident |
| Q-impact | Any measurement |
| Q-actor | Any actor link |
| Q-entity | Ambiguous org or product resolution |
| Q-contradiction | Disputed values |
| Q-merge | Suggested incident merge or split |
| Q-retraction | Source published a correction or takedown |

The console shows the quote, the surrounding paragraph, the proposed structured object, the source class, and the other independent sources. It does not show a model confidence dial as the primary control. Actions: accept, edit-and-accept (the edit is a **new** decision that records the diff; it does not mutate the bundle), reject, defer, request reinvestigation.

Edit-and-accept is how an analyst corrects a product resolution or a qualifier. The original proposal remains.

### G10 — Projection and reinvestigation triggers

Reopen when a new artifact:

- is not a syndication duplicate, and
- mentions a published incident’s victim (resolved entity) inside a configured time window, or
- is a later fetch of the same canonical URL with a changed content hash

Do not reopen on every homepage scrape. The connector emits a lead only when the content hash changes or a new item id appears.

## 5. Incident identity

Creating a public incident mints `incident` entity + slug when the first public existence assertion is accepted.

Updating adds assertions.

Merging:

- `review_decision` type merge
- loser `merged_into` winner
- projections move
- loser slug redirects
- undo is a compensating decision

Splitting is the inverse, used when one name hid two events. Assertions are re-pointed by decision, not by silent edit.

## 6. Language the applier is allowed to cause

The projector’s sentence templates are the only public wording for facts. Forbidden in templates: “hacked by,” “proved,” “certainly,” “massive,” “sophisticated,” “nation-state” (unless a public source’s allegation is being quoted as an allegation).

Allowed patterns:

- “{Org} reported a cybersecurity incident in a disclosure dated {day}.”
- “{Source} reported that {product} {version} was affected. This has not been independently confirmed.”
- “A ransomware group’s leak site alleged {org} was a victim. CyberAttacks.live has not verified this allegation.”
- “{N} is an approximate figure as stated by {source}. A later notice revised it to {M}.”

## 7. Dedup is not verification

A lead can be a perfect duplicate and still describe something false. Dedup only saves work. It never increases epistemic status.

## 8. Timers that keep the pipeline honest

| Timer | Effect |
|---|---|
| Investigation wall clock 20 minutes | Fail and retry once, then dead-letter |
| Review queue age | Visible on the internal health board. No auto-accept because a queue is old |
| Source not fetched for 3× its expected cadence | Connector health alarm. Does not invent incidents |
| Contradiction older than 14 days unresolved | Incident page keeps the dispute banner. Age does not resolve truth |

## 9. What analysts are accountable for

The system records who accepted a victim-naming assertion. That is intentional. A public error has an author and a policy version, so it can be corrected and studied. The product does not offer an anonymous “the AI said so.”
