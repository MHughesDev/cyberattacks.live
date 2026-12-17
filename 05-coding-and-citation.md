# 05 — Coding and citation

## 1. Role

Two coders propose facts for one lead at a time: deterministic parsers and human reviewers. They emit the same bundle schema. Neither publishes. The policy applier in [04-lead-pipeline-and-verification.md](04-lead-pipeline-and-verification.md) is the only writer of ledger assertions.

Truth is the stored document, its source class, and deterministic policy. If a fact is not in the cited document, it is not an assertion. A parser may list it under `uncertainties` only when a rule explicitly marks that field unknown. A human may list it under `uncertainties`. Uncertainties are not facts and are not public.

```mermaid
sequenceDiagram
    participant W as Workflow
    participant C as Coder
    participant L as Citation lint
    participant P as Proposal store
    participant A as Policy applier

    W->>C: start(lead_id, attempt)
    alt structured Tier A
        C->>C: parser rules on structured fields
    else prose
        C->>C: reviewer writes the bundle
    end
    C->>L: bundle plus cited documents
    alt lint rejects
        L-->>W: status failed, bundle immutable
    else lint passes
        L->>P: insert immutable bundle
        P->>A: signal applier
    end
```

The workflow id is stored on `ledger.coding`. Retries resume that attempt. A new attempt is a new row, and only after the previous attempt is `failed` or `cancelled`, or a reviewer requests re-code.

## 2. When to use which

| Document | Coder | Rule |
|---|---|---|
| Portal rows, CSVs, stable 8-K header fields, HHS Office for Civil Rights breach-portal rows | Parser | One versioned parser emits one bundle. `coder_id = parser:{name}:{version}`. |
| Victim notices, IR blogs, journalism, non-tabular advisories, 8-K exhibit prose | Human | No automatic bundle. The lead waits in the coding queue. The reviewer writes the bundle. |

Do not use a parser to “understand” journalism. Do not use a human to retype a clean CSV that a parser already emitted. The human accepts or edits.

A parser copies an identifier (CVE id, ATT&CK id, product name) only when that identifier is a structured field of the source schema, or a reviewed lexicon row in [06-software-network-and-configuration.md](06-software-network-and-configuration.md) maps that field. The lexicon does not authorize picking a product the field left ambiguous. “Exchange” alone stays `product_unspecified`.

A parser applies no judgment about what a narrative “means.”

Inputs a coder may use for this lead:

- This lead’s artifacts and the `ledger.document` rows parsed from them
- Catalog reference rows (CVE, CPE, ATT&CK, product aliases, the lexicon)
- Candidate public ids already attached by dedup: titles, ids, disclosure dates, victim names, and existence status only

Those public ids are a hint for `dedup`. They are not quotes and not evidence for a new fact.

A coder may not use:

- Another lead’s proposal bundle
- Analyst-only assertions as if they were text in this document
- A web search or any fetch started by the coder
- A previous reviewer’s edit, unless this document’s own quote supports the same words

On re-code, a new fact still needs a span in the document this attempt read. A prior accept is not a citation. That stops a bad edit from being laundered into the next attempt.

Enrichment connectors and `EnrichVulnerability` stay in [10-sources-and-ingestion.md](10-sources-and-ingestion.md). They are not called from a coding attempt.

## 3. Bundle schema

Conceptual JSON. The repo’s JSON Schema is normative when code exists; this is the contract. `schema_version` for this shape is `2026.1`.

```json
{
  "schema_version": "2026.1",
  "lead_id": "01J…",
  "disposition": "incident_proposal",
  "dedup": {
    "relation": "new",
    "candidate_public_ids": []
  },
  "entities": [
    {
      "local_id": "e1",
      "type": "organization",
      "name": "Example Municipal Water",
      "aliases": [],
      "geo_hint": "US-MO",
      "ambiguity": "low"
    }
  ],
  "assertions": [
    {
      "local_id": "a1",
      "predicate": "event.existence",
      "polarity": "affirms",
      "subject_local_id": "e1",
      "track": "existence",
      "modality": "stated",
      "epistemic_status": "candidate",
      "object": { "event_kind": "ransomware_claimed_by_source" },
      "time": {
        "valid_from": "2026-01-04",
        "valid_to": "2026-01-06",
        "precision": "window"
      },
      "evidence": [
        { "document_id": "doc_…", "start_char": 120, "end_char": 188, "quote": "…" }
      ]
    }
  ],
  "measurements": [
    {
      "local_id": "m1",
      "metric_code": "persons_affected",
      "qualifier": "at_least",
      "value_min": 12000,
      "unit": "persons",
      "scope": "customers",
      "evidence": [{ "document_id": "doc_…", "start_char": 400, "end_char": 470, "quote": "…" }]
    }
  ],
  "uncertainties": [
    "The notice names 'VPN appliance' but not the vendor."
  ],
  "follow_ups": [
    { "kind": "url_in_document", "url": "https://example.gov/notice" }
  ]
}
```

`disposition` is one of `incident_proposal`, `catalog_only`, `out_of_scope`, `insufficient_document`.

`dedup.relation` is one of `new`, `update_candidate`, `unrelated`. `candidate_public_ids` are the hint from intake, not a merge. `update_candidate` files a suggested link. It does not merge.

`uncertainties` are strings. A parser writes one only for a field its rules explicitly mark unknown (for example a portal row whose product column is empty). A human writes them for gaps they will not turn into assertions. They are not promoted.

`follow_ups` are URLs already present in the document. `kind` is `url_in_document`. They are for a human to open as a new lead. The coding attempt does not fetch them. An agent does not fetch them. A human who wants the page creates a new lead through ingest.

The bundle has no `origin_kind`, no confidence, and no model field. Extra fields fail schema lint.

Modality values a bundle may set on an assertion: `stated` or `allegation`. Not `inference`.

Actor strength values a bundle may set, and only when the quote says so: `claimed_by_source` or `claimed_by_actor`. See [07-correlation-and-attribution.md](07-correlation-and-attribution.md).

## 4. What the applier writes that the bundle must not

The applier sets `origin_kind` from the coding row. There is no model value.

| `coder_kind` | `origin_kind` on resulting assertions |
|---|---|
| `parser` | `rule` |
| `human` | `human` |

Correlation assertions are not produced here. Their `origin_kind` is `correlation`, and [07-correlation-and-attribution.md](07-correlation-and-attribution.md) specifies them.

When the lead’s signal class is `attacker_claim`, the applier forces `modality = allegation` on assertions from that bundle, whatever the bundle said. The coder does not get to upgrade a leak-site sentence to `stated`.

The applier is what moves `epistemic_status` off `candidate`. A bundle that already says `verified`, `public_reported`, `corroborated`, or any other status is rejected before the applier runs.

`confirmed` and `assessed_by_platform` are not applied from a bundle. A later human command may request them. Policy checks that command, including rejecting `confirmed` when the support is an attacker claim. v1 does not publish a platform assessment.

## 5. Citation lint

`lint_bundle(bundle, documents_by_id, catalog) -> reject(reasons) | accept(bundle')`.

`bundle'` may have dropped CVE assertions. It is otherwise the input. The function does not rewrite quotes, numbers, or statuses. Callers persist the attempt as `failed` on reject and do not edit the JSON.

Checks, in order. The first reject stops the function.

1. **Schema.** The body does not validate against `schema_version` → reject. Unknown `schema_version` → reject. Any field naming a model, a prompt, a temperature, a confidence score, or `origin_kind` → reject.
2. **Person.** Any entity whose `type` is `person` or `identity` → reject. A responder is an organization, or it is not proposed.
3. **Status.** Any assertion or measurement whose `epistemic_status` is present and is not `candidate` → reject. The schema requires `candidate` on assertions.
4. **Actor strength.** Any assertion object whose strength is `confirmed` or `assessed_by_platform` → reject.
5. **Predicate.** A predicate that is not in the registry and is not `extension.unregistered` → reject. `extension.unregistered` may carry a suggested name. It is not summed.
6. **Quote.** Every assertion and every measurement is factual and needs at least one evidence item. The `quote` must be an exact substring of the cited `ledger.document.text` (byte-for-byte on the stored text, not a normalized paraphrase). If `start_char` and `end_char` are present, `text[start_char:end_char]` must equal `quote`. Otherwise → reject.
7. **Measurement number.** Take each numeric value the measurement relies on (`value_numeric`, `value_min`, `value_max`, whichever the qualifier requires; see [03-data-model.md](03-data-model.md)). Extract numeric tokens from the quote (optional sign, digits with optional comma grouping, optional decimal). Strip commas. The value’s canonical digit string, without grouping separators, must **equal** one of those tokens. Substring overlap is not enough: `12000` matches `12,000` and does not match `120000` or `1200`. If no token equals the value → reject.
8. **False exactness.** If the qualifier is `exact` and the quote contains, case-insensitively, the phrase “at least”, “more than”, or “approximately”, or the whole word “over” → reject.
9. **CVE.** For each assertion that names a CVE id: if that id is not an exact substring of the quote, drop the assertion. If the id is in the quote but fails the catalog existence check, drop the assertion. Do not insert `catalog.vulnerability`. Do not replace the id with a “close” id. If the drop removes the only content of an `incident_proposal`, the remainder continues; policy does not invent an incident to fill the hole. A human may describe the gap in `uncertainties`. A parser may do that only when a rule says the structured record has no CVE field.

Disposition `out_of_scope` is valid only when a scope rule in doc 04 matched, or a human is submitting that disposition for review. A parser must not emit `out_of_scope` because the text “seemed” like marketing. Auto-accept of that rejection still requires the rule match.

### Fixtures

These are unit fixtures for `lint_bundle`. They are not a gold set.

**Hedge word, must reject the bundle.** Quote text:

```text
We believe at least 12,000 customers were affected.
```

Measurement: `metric_code = persons_affected`, `qualifier = exact`, `value_numeric = 12000`, evidence quote the sentence above. Result: reject. The number token matches; the qualifier does not.

The same quote with `qualifier = at_least` and `value_min = 12000` passes this check.

**CVE not in the quote, must not yield a CVE assertion.** Document text is the notice in [14-worked-example.md](14-worked-example.md) (document P), which names no CVE. An assertion of `CVE-2024-99999` is dropped. No catalog row is created. The id may appear only if a human put a non-factual uncertainty such as “Notice does not name a CVE.” That string is not an assertion.

**Actor not in the document, must reject.** An `actor.link` whose quote does not contain the actor name is a failed quote check. Naming “Blue Heron” against document P fails because P does not say it.

## 6. Coding record

DDL lives in [03-data-model.md](03-data-model.md). The column names of `ledger.coding` are exactly:

| Column | Meaning |
|---|---|
| `id` | ULID primary key |
| `lead_id` | The lead this attempt codes |
| `attempt` | Integer, starts at 1 |
| `workflow_id` | Durable workflow id |
| `coder_kind` | `parser` or `human` |
| `coder_id` | `parser:{name}:{version}`, or the reviewer id |
| `schema_version` | Bundle schema the attempt was required to emit |
| `input_hash` | Hash of the ordered document `text_hash` values this attempt was allowed to read. For a parser, the parser version is included in the preimage. |
| `status` | `running`, `proposal_ready`, `failed`, or `cancelled` |
| `started_at` | Start time |
| `finished_at` | End time, null while `running` |
| `error` | Lint or parser error, null on `proposal_ready` |

Unique `(lead_id, attempt)`.

`proposal_ready` means lint accepted and `ledger.proposal_bundle` holds the immutable body, keyed by `coding_id`. The applier has not necessarily applied it yet. `failed` means lint or the parser rejected the attempt. `cancelled` means a human stopped it. None of these statuses publish an incident.

## 7. Human console contract

One coding view. No other pane.

| Side | Shows |
|---|---|
| Left | The lead document, with evidence spans highlighted when a bundle exists. The surrounding paragraph of each quote is visible. |
| Right | The structured bundle. For Tier A this is the parser bundle. For prose this is the bundle the reviewer is writing. |

Also on the view, and nowhere else as a substitute: source class, candidate public ids from dedup, and other independent sources already on the incident if one exists.

Actions, and only these:

| Action | Effect |
|---|---|
| accept | New decision. Applier may write assertions from this bundle, still subject to policy. |
| edit-and-accept | New decision that records the diff. Applier writes from the edited command. The stored bundle is not mutated. |
| reject | New decision. No assertions from this bundle. Artifact remains. |
| defer | New decision. Lead left for later. Not an accept. |
| request re-code | New decision (`request_reinvestigation`) and a new coding attempt. |

The console does not show a model name, a prompt, a temperature, a token count, a tool trace, or a confidence dial. It does not offer a control that sets `verified` or any other epistemic status. Status is policy output, displayed after the applier runs, not a form field.

The reviewer who accepts a victim-naming assertion is the author of that decision.

## 8. What we will not add

- An autonomous researcher that keeps fetching until a lead looks finished. `follow_ups` wait for a human to open a new lead.
- Multi-agent debate. A second coder agreeing with the first is not corroboration. Corroboration is two independent documents, in [04-lead-pipeline-and-verification.md](04-lead-pipeline-and-verification.md).
- A shared memory file that coders update. The ledger is the only store of what was accepted.
- Web search, or any other open-ended lookup, inside a coding attempt.
- A model-written public summary. Projector templates are the only public wording. The forbidden words in doc 04 stay forbidden.

A future span extractor is not designed and not a phase, and it is not in this build.
