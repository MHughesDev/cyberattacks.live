# 14 — Worked example

**This example is fictional.** Example Municipal Water, the notice text, the outlet, the hash, and the CVE use are invented so the spec can show the pipeline without alleging that any real organization was breached.

## 1. The documents

### Document P — primary (signal class `official_primary`)

Fetched from `https://example-municipal-water.example/notices/2026-02-02` on 2026-02-02.

> Example Municipal Water is notifying customers of a cybersecurity incident. We detected unauthorized activity on January 6, 2026. The activity began on or about January 4, 2026. An outside party disrupted operations and accessed customer billing records. We believe at least 12,000 customers were affected. A remote-access VPN appliance was involved. We have notified the state attorney general. Operations were restored on January 9, 2026.

### Document R — reprint (journalism)

A news article on 2026-02-02 that quotes the notice and adds no new facts. Near-duplicate detector assigns it to P’s independence group.

### Document L — leak site listing, three days earlier (not fetched automatically)

An analyst pastes a citation-only lead: group “Blue Heron” listed “Example Municipal Water” on 2026-01-30. No sample files were pasted. Signal class `attacker_claim`.

### Document P2 — correction, 2026-02-20

> We are updating our February 2 notice. Further review indicates at least 18,400 customers were affected. The appliance involved was a Northwind SSL-VPN 6400, version 9.1.4. We have no evidence of encryption malware.

## 2. What intake does

| Artifact | Lead | Investigation |
|---|---|---|
| P | `official_primary`, state `queued` | Yes, once the harness exists. In Phase 1 a deterministic or human coding is allowed. |
| R | `deferred` as syndication of P | No model call |
| L | `attacker_claim`, analyst queue, not public | Optional later. It must not be merged into existence automatically. |
| P2 | new lead, fingerprint links to the incident created from P | Reinvestigation |

Exact content hash of a second fetch of P does nothing.

## 3. Assertions accepted from P

Reviewer accepts the following. Each has a span inside P. Status reflects a **single** primary source: existence can be `verified` because the victim stated it. Technical detail stays partial.

| Predicate | Object (compressed) | Track | Status |
|---|---|---|---|
| `party.victim_org` | Example Municipal Water | existence | verified |
| `event.existence` | cybersecurity incident | existence | verified |
| `event.occurrence_window` | 2026-01-04 to 2026-01-06, precision window | existence | verified |
| `event.detection_time` | 2026-01-06, precision day | existence | verified |
| `event.disclosure_time` | 2026-02-02, precision day | existence | verified |
| `event.operation_status` | disrupted, then restored 2026-01-09 | existence | verified |
| `response.regulator_notified` | state attorney general, unnamed state | existence | verified |
| `data_class.involved` | billing records, role `at_risk` or `stolen` only if the verb “accessed” is coded conservatively as `accessed` | technical | verified for “accessed,” not upgraded to “stolen” beyond the verb |
| `impact.measurement` | see below | impact | verified |
| `system.relationship` | product **unset**, class remote access, relationship `affected` | technical | verified that an appliance was involved; **not** `exploited`, because no weakness is described |

The word “involved” does not license `exploited`. The coder uses `affected`. `exposure` stays `unknown` even though VPN appliances are often internet-facing. The notice did not say.

Measurement row:

```text
metric_code   persons_affected
qualifier     at_least
value_min     12000
unit          persons
scope         customers
epistemic     verified
```

Not created:

- any `actor.link`
- any CVE
- `ransom_demand_usd`
- malware
- a point estimate 12000 with qualifier `exact`
- dwell time: detection day is known, occurrence start is “on or about,” precision is not clean enough, so the derived dwell rule does not fire

## 4. What the reprint does

R joins P’s independence group. If the model, in shadow, extracts the same 12,000 figure from R, corroboration code sees one independence group and does **not** move status. The public source list shows the notice as primary and “1 reprint,” collapsed.

## 5. What the leak-site paste does

Analyst-only assertions:

```text
predicate   actor.link
strength    claimed_by_actor
modality    allegation
actor       Blue Heron
epistemic   analyst_visible
```

```text
predicate   event.existence
modality    allegation
```

Public projector drops both. The public page in v1 does not say Blue Heron. An analyst opening the console sees the allegation timeline point on 2026-01-30.

If a careless coder tries to set strength `confirmed` from the leak site, policy rejects the command.

## 6. Public page after P

Title: **Example Municipal Water — disclosed 2026-02-02**

Status strip:

| Track | Shown |
|---|---|
| Existence | Verified (victim notice) |
| Technical | Partial |
| Impact | Verified figure, lower bound |
| Attribution | None |

Systems table:

| Product | Version | Relationship | Deployment | Exposure |
|---|---|---|---|---|
| Remote-access VPN appliance (vendor unnamed) | unknown | affected | unknown | unknown |

Impact: “At least 12,000 customers (victim notice, 2026-02-02).”

Unknowns, rendered on purpose:

- Vendor and version of the VPN appliance
- Whether a vulnerability was exploited
- Who was responsible
- Whether records were exfiltrated beyond “accessed”

Overview charts: this incident counts as one disclosure on 2026-02-02. It does **not** increment any named product’s exploited series. It may increment a “remote access, vendor unspecified” bucket that is excluded from named product rankings.

People-affected card: contributes 12000 to the **lower bound** only.

## 7. The correction P2

New assertions supersede rather than update:

- Measurement `at_least 18400` supersedes `at_least 12000`. Both rows remain. Public page shows 18400 current and 12000 struck through with the date.
- Deployment is refined, not contradicted: product `Northwind SSL-VPN 6400`, version `9.1.4`, relationship still `affected` unless the text supports more. It does not. Still no CVE. Still `exposure = unknown` unless we illicitly infer it.
- New assertion polarity `denies` on `malware.used` for encryption malware, status verified **for that denial**, because the victim stated “no evidence of encryption malware.” That is not a proof that no malware existed. Template wording: “The victim reported it had no evidence of encryption malware.” The ransomware chart does not count this incident.

`search_published` during the P2 investigation returns the existing incident id. Disposition `update_candidate`. Merge suggestion is easy (same org, same window) and a reviewer confirms. No second public slug.

Aggregates rebuild. The lower-bound sum moves by +6400 relative to the old current figure. A revision marker exists for 2026-02-20.

## 8. A bad extraction the linter must catch

The model proposes:

```text
metric persons_affected qualifier exact value 12000
```

because it dropped “at least.” Lint or the measurement-number check can be extended: if the quote contains “at least” and the qualifier is `exact`, fail the bundle. This fixture belongs in the gold set.

The model proposes `CVE-2024-99999` because that CVE is common on Northwind appliances in its weights. The quote in P does not contain the CVE. Citation lint rejects the assertion. It may appear only as an uncertainty: “Notice does not name a CVE.” Uncertainties do not become public facts.

The model proposes actor `Blue Heron` on the investigation of P, having seen it in `search_published` or in weights. P’s text does not name the group. Rejected. `search_published` in v1 does not even return analyst-only actor links. The published projection has no actor. The path is closed.

## 9. A later correlation fixture, still fictional

A second fictional victim’s public vendor report contains SHA-256 `ab12…` labeled as a payload, and Example Municipal Water’s **later** public IR memo (not in the original notice) contains the same hash. The rule runner creates `shared_observable`, specificity `high`, status `proposed`, analyst-only.

The card says the incidents share a payload hash. It does not say Blue Heron did both. A reviewer can support the hypothesis. v1 public pages stay silent. If someday the public panel is enabled, the template in doc 07 is the only wording.

If the shared indicator had been `1.1.1.1`, the stop list would drop it and no hypothesis would be created.

## 10. Traceability check

For the public sentence “At least 18,400 customers”:

```text
sentence
  → measurement m2
    → assertion a2 (impact.measurement)
      → evidence span quoting P2
        → document parse of artifact P2
          → content hash in the bucket
      → supersedes assertion a1 quoting P
review_decision by reviewer R at time t, policy_version recorded
```

If any arrow is missing, the sentence does not ship. That is the whole product, compressed into one notice.
