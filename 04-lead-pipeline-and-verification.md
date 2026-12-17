# 04 — Lead pipeline and verification

## 1. Intent

Every inbound item is a lead until policy says otherwise. Verification is a sequence of gates that **fail closed**.

Truth is the stored document, its source class, and deterministic policy. Parsers and human reviewers propose. Neither publishes, and neither assigns `verified`. The policy applier does, and only when these rules say so.

## 2. Pipeline

```mermaid
flowchart TD
    fetch[Fetch or manual entry] --> store[Store immutable artifact]
    store --> parse[Parse to ledger.document]
    parse -->|fail| repair[Parse repair queue]
    parse -->|ok| class[Lead and signal class by rules]
    class --> hash{Exact content hash?}
    hash -->|yes| dup[State duplicate]
    hash -->|no| url{Canonical URL same source near-same day?}
    url -->|yes| dup
    url -->|no| syn{Syndication or high text overlap?}
    syn -->|yes| def[Deferred lead no coding]
    syn -->|no| hint[Attach soft-match public ids if any]
    hint --> tier{Structured Tier A?}
    tier -->|yes| parser[Parser emits one bundle]
    tier -->|no| human[Coding queue human writes bundle]
    parser --> lint[Citation lint]
    human --> lint
    lint -->|fail| dead[Dead letter replayable]
    lint -->|pass| corr[Corroboration and contradiction]
    corr --> policy[Policy engine]
    policy --> auto[Narrow auto-accept]
    policy --> queues[Human review queues]
    auto --> ledger[Append assertions]
    queues --> ledger
    ledger --> project[Rebuild projections]
    project --> watch[Watch for superseding sources]
    watch -->|material new artifact| class
```

## 3. Lead states

`received`, `normalized`, `duplicate`, `queued`, `investigating`, `proposal_ready`, `in_review`, `accepted`, `rejected`, `deferred`, `reopened`.

| State | Meaning |
|---|---|
| duplicate | Same content hash, or canonical URL with the same source on a near-same day. Points at the surviving lead. |
| investigating | A coding attempt is running. Parser or human. Not a separate research system. |
| deferred | Syndication, or high text overlap with a parent already retained. Linked to the parent. No coding. |
| rejected | Nothing acceptable was proposed, or the item is out of scope (not an incident). The artifact remains. |
| reopened | A new artifact materially touches an accepted incident. A new coding attempt starts. The old assertions stay until superseded. |

Transitions are written to `audit_event`. Workers do not update state without that row.

## 4. Gate details

### G0 — Retain first

Store bytes before judging them, except the hard refusals in [11-trust-safety-and-operations.md](11-trust-safety-and-operations.md) (malware samples, obvious bulk victim PII). Refusal still writes an audit row explaining the drop, without the bytes.

Manual entry is the same gate. Pasting a lead does not write assertions.

### G1 — Parse

HTML to text, PDF to text. Insert `ledger.document`. A re-parse inserts a new row; it does not overwrite. Record `parser_version`.

If parse fails, the lead may exist so the artifact is not dropped, coding is not started, and the item sits in a parse-repair queue.

Do not OCR random images in v1 unless an operator opts in per artifact. “HHS/OCR” in this spec is the HHS Office for Civil Rights breach portal, not optical character recognition.

### G2 — Signal class and scope

Signal class is assigned by versioned rules only. Nothing may override a rule hit. There is no second pass that reads the prose and suggests a class.

Normative hits:

- Host is on the attacker-claim list → `attacker_claim`
- Host is SEC EDGAR, a state AG breach portal, HHS Office for Civil Rights, or ICO → `official_primary`
- Connector is a news connector → `journalistic`

Further classes (`vendor_primary`, `researcher`, `hearsay`, `telemetry`) are assigned only by the same kind of host-list or connector-identity rule, reviewed with the source registry in [10-sources-and-ingestion.md](10-sources-and-ingestion.md). If no rule matches, the lead is not coded and is not given a guessed class. A reviewer may not stamp a class that contradicts a rule that did match. Adding a rule is a registry change in git.

An `official_primary` lead still does not verify every sentence in the document. A victim notice can support what it states, not a CVE or product the document does not name.

Scope rejection, as `rejected` with a reason code, when a **rule** matches an item that is clearly:

- a patch Tuesday roundup with no incident
- a product marketing post
- a vulnerability write-up with no victim incident (those can still create or refresh `catalog.vulnerability`, via a different workflow, `EnrichVulnerability`, which does not create an incident)

`attacker_claim` and `hearsay` leads that are not duplicates or deferred are still coded, so the console can record that the item was seen and not published. They do not jump ahead of `official_primary`. Their assertions rarely clear public policy.

### G3 — Dedup before any human time

Order:

1. Exact content hash → `duplicate`, no coding. Points at the surviving lead.
2. Canonical URL + same source + near-same day → `duplicate`, no coding.
3. Syndication or high text overlap with a parent → `deferred` lead linked to the parent, no coding. Syndication includes known reprint domains and high text overlap with an existing artifact in the same independence family. Overlap is shingle resemblance, not an embedding. Embedding similarity does not exist.
4. Soft match (similar title, same org string, occurrence window overlap) → the lead still queues, with candidate public ids attached as a hint. The hint is not an auto-merge. A bundle `dedup.relation` of `update_candidate` files a suggested link for the applier. It does not merge.

A fingerprint collision that is not rule 1 or rule 2 is not a silent drop and not a merge. The lead stays in the queue under rule 4 when the soft-match fields hit, and otherwise stays queued without a hint.

Dedup never increases epistemic status. See section 7.

### G4 — Coding

Specified in [05-coding-and-citation.md](05-coding-and-citation.md). Output is one proposal bundle. Neither coder publishes.

**Structured Tier A.** Portal rows, CSVs, stable 8-K header fields, and HHS Office for Civil Rights breach-portal rows. A versioned deterministic parser emits one proposal bundle.

- `coder_kind = parser`
- `coder_id = parser:{name}:{version}`

The parser emits only from fields its schema maps. Narrative exhibits, victim notices, IR blogs, journalism, and non-tabular advisories are not Tier A. A parser must not be aimed at them to “understand” the text. Stable 8-K fields are the structured header (item, filer, filing date, exhibit pointers). The exhibit’s prose is a separate document and waits for a human if it is in scope.

**Prose.** Victim notices, IR blogs, journalism, and non-tabular advisories. No automatic bundle. The lead waits in the coding queue. The reviewer writes the bundle.

- `coder_kind = human`
- `coder_id` is the authenticated reviewer id

Do not ask a human to retype a clean CSV that a parser already emitted. The human accepts or edits that bundle.

A coding attempt’s workflow id is stored on `ledger.coding`. Retries resume the same attempt. They do not start a second attempt unless the first attempt’s status is `failed` or `cancelled`. A second attempt is an explicit new row. Unique `(lead_id, attempt)`.

### G5 — Lint, no mercy

Normative function and fixtures: [05-coding-and-citation.md](05-coding-and-citation.md). The bundle leaves the happy path when any of these are true:

- JSON schema invalid → reject the bundle
- A factual assertion lacks a quote that is an exact substring of the cited document → reject the bundle
- A measurement number is not in the quote → reject the bundle
- The quote contains “at least”, “more than”, “over”, or “approximately” and the qualifier is `exact` → reject the bundle
- The bundle sets `epistemic_status` to anything but `candidate` → reject the bundle
- The bundle introduces a person entity → reject the bundle
- The bundle sets actor strength to `confirmed` or `assessed_by_platform` → reject the bundle. Those strengths are later human commands, and policy checks the command.
- A predicate is unregistered and was not parked on `extension.unregistered` → reject the bundle
- A CVE id fails the catalog existence check, or is not in the quote → drop that assertion. Do not invent a CVE. Do not insert a catalog row to make the bundle true.

Failures are replayable after a parser or schema fix. They are not hand-edited in the bundle JSON. Parser failures dead-letter. A human failure is a `failed` attempt; the reviewer writes a new attempt.

### G6 — Entity resolution

The applier suggests matches:

- Organization: normalized name + geography hint against aliases. Ambiguous → queue `Q-entity`. “Exchange” alone stays `product_unspecified`. It is not resolved to the popular product.
- Product: alias table and CPE, including the reviewed lexicon in [06-software-network-and-configuration.md](06-software-network-and-configuration.md). “Exchange” alone is ambiguous → must resolve to a catalog product or remain `product_unspecified` with a low-quality flag. Aggregates of unspecified products are excluded from product rankings and counted in “unspecified.”
- CVE ids: the id must appear in the quote, then a catalog existence check. Invented CVE ids are dropped, not created. See G5.

A wrong merge is worse than a duplicate org. Auto-merge organizations only when the alias is unique and previously human-confirmed, or the legal name matches exactly and the geography does not conflict.

### G7 — Independence, corroboration, contradiction

This pass is deterministic code over the ledger. It is not a coder.

**Independence group assignment**

- Start with the artifact.
- If a syndication rule or near-duplicate detector says this document derives from artifact R, join R’s group.
- Near-duplicate: shingle resemblance above a high threshold **and** shared distinctive entities. Threshold is tuned on a labeled set. When unsure, leave them independent and let a human merge groups. False independence is the dangerous direction, so the default threshold is conservative: prefer under-counting corroboration.

There is no embedding in this test.

**Corroboration**

For a predicate on a subject, if two `analyst_visible` assertions affirm the same normalized object and their evidence is in different independence groups, status may become `corroborated`.

Same object means:

- measurements: same metric code, compatible qualifier and overlapping value (exact 2000000 corroborates exact 2000000; it does not corroborate 4000000; “at least 1e6” does not upgrade an exact figure)
- relationships: same product and same relationship enum
- existence: both affirm that this org had an incident in overlapping time windows

Reprints do not corroborate. A second member of the same independence group is not a second witness.

**Contradiction**

Opposite polarity or incompatible values across groups set both assertions to `disputed` if they were otherwise acceptable, and open `Q-contradiction`. The public page prefers the higher source class; if classes tie, it shows the dispute rather than picking a winner.

A victim’s own later correction is **supersession**, not a dispute, when the same source revises itself.

### G8 — Publish policy

Policy is a versioned ruleset. Illustrative v1, to be encoded as data.

**Analyst-visible if** lint passed and a human or a narrow auto rule accepted the assertion.

**Public if** all of:

- analyst-visible
- source license allows public citation
- no suppressed entity
- track-specific rule below

| Track | Minimum to show publicly |
|---|---|
| Existence | One `official_primary` source, **or** two independent `journalistic` or `researcher` sources. A lone `attacker_claim` or lone `hearsay` is analyst-only. |
| Technical | The technical fact is in a public source and is either in the victim, vendor, or government document or corroborated. No filled-in CVEs. A CVE id that was not in the cited quote is not public and is not created. |
| Impact | The number and the qualifier are in a public source quote. Ransom **paid** stays analyst-only unless a victim or a court record states it. |
| Attribution | Public only at strength `claimed_by_source` or `confirmed`, and the claim itself is public. `claimed_by_source` is rendered as allegation language unless the strength is `confirmed`. Platform assessment is analyst-only. v1 has no public inference panel. |

A victim or regulator statement supports what that document states. It does not verify a guess added later. Strength values a coding bundle may carry are only those the quote supports (`claimed_by_source`, `claimed_by_actor`). `confirmed` and `assessed_by_platform` are not bundle fields. A later human command may set them only when policy allows, including the rejection of `confirmed` from a leak site. Wording and who may create each strength: [07-correlation-and-attribution.md](07-correlation-and-attribution.md).

**Auto-accept (no human) is only**

- Marking a lead duplicate by content hash
- Attaching an additional public citation to an assertion that already matches exactly
- Refreshing catalog CVE metadata that is not incident-linked
- Rejecting out-of-scope items when a **rule** matched

The canonical-URL duplicate and the syndication deferral are G3 state changes. They are not assertion accepts. They also do not wait on a human.

No other predicate auto-accepts. No auto-accept because a queue is old.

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

Coding priority when humans are the scarce resource, not a license to drop the tail:

1. `official_primary` new items
2. `researcher` and `journalistic` that are not syndication
3. `attacker_claim`
4. `hearsay`

The console shows the quote, the surrounding paragraph, the proposed structured object, the source class, and the other independent sources. It does not show a confidence dial. There is no number to hide: assertions have no confidence column. See [03-data-model.md](03-data-model.md).

Actions: accept, edit-and-accept, reject, defer, request re-code.

Edit-and-accept writes a new decision. It does not mutate the bundle. The applier writes assertions from the edited command. The original proposal remains. This is how a reviewer corrects a product resolution or a qualifier.

Request re-code appends `ledger.review_decision` with `decision = request_reinvestigation` and starts a new `ledger.coding` attempt. It does not edit the failed or previous bundle. The new attempt must cite the document it actually read. It must not treat the previous decision as a quote.

The reviewer is accountable. The system records who accepted a victim-naming assertion.

### G10 — Projection and reopen triggers

Reopen when a new artifact:

- is not a syndication duplicate, and
- mentions a published incident’s victim (resolved entity) inside a configured time window, or
- is a later fetch of the same canonical URL with a changed content hash

Do not reopen on every homepage scrape. The connector emits a lead only when the content hash changes or a new item id appears.

A reopen starts a new coding attempt. Old assertions stay until superseded.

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

A noun lint fails the render if a template would name a victim, product, actor, or CVE that is not in the accepted assertions. Do not best-effort the sentence. See [11-trust-safety-and-operations.md](11-trust-safety-and-operations.md).

## 7. Dedup is not verification

A lead can be a perfect duplicate and still describe something false. Dedup only saves work. It never increases epistemic status.

## 8. Timers that keep the pipeline honest

| Timer | Effect |
|---|---|
| Parser attempt exceeds its retry budget | Fail closed. Status `failed`. Dead-letter. Replay is a new attempt. The bundle is not hand-edited. |
| Review queue age | Visible on the internal health board. No auto-accept because a queue is old. |
| Source not fetched for 3× its expected cadence | Connector health alarm. Does not invent incidents. |
| Contradiction older than 14 days unresolved | Incident page keeps the dispute banner. Age does not resolve truth. |

Human coding has no wall-clock that accepts or rejects a lead.

## 9. What reviewers are accountable for

The system records who accepted a victim-naming assertion. That is intentional. A public error has an author and a policy version, so it can be corrected and studied. The product does not offer an unnamed automatic author for a prose judgment.
