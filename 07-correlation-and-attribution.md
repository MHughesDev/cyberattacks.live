# 07 — Correlation and attribution

## 1. Purpose

Individual reports miss shared infrastructure, shared tooling, and repeated weaknesses. The platform may propose those links. It must show **what is shared, which evidence supports the share, and what the share does not prove**.

Correlation is a different workflow from lead investigation. It runs **after** assertions exist. It does not write or revise those assertions. That separation is what keeps two leads from “confirming” each other by gossip.

## 2. Objects

### 2.1 `ledger.correlation_hypothesis`

```text
id
type                  -- see catalog below
status                -- proposed, supported, rejected, inconclusive
specificity           -- low, moderate, high
created_by            -- rule, human only
policy_version
does_not_imply_attribution   -- constant true unless type is actor.link promotion
valid_from
valid_to null
```

### 2.2 `ledger.correlation_member`

```text
hypothesis_id
member_type           -- incident, observable, deployment, malware, actor
member_id
role                  -- endpoint_a, endpoint_b, evidence
```

### 2.3 `ledger.correlation_evidence`

```text
hypothesis_id
assertion_id
note
```

A hypothesis with zero evidence assertions cannot leave `proposed`, and `proposed` is analyst-only.

Public v1 shows **no** correlation hypotheses. The data model and the analyst UI exist so we do not have to migrate later. Public display of a hypothesis requires a later policy version and a template that includes the sentence: “This is a platform inference, not a confirmation that the same operator was responsible.”

## 3. Hypothesis types

| Type | Fires when | Specificity guide | Attribution implication |
|---|---|---|---|
| `shared_observable` | Same normalized observable id in two incidents with a role other than `unknown` | Unique C2 domain or file hash: high. Popular packer hash or 8.8.8.8: reject. Shared cloud IP: low and usually reject | None |
| `shared_malware_family` | Same malware entity, both `malware.used` verified or corroborated | Low by itself. Families are wide | None |
| `shared_exploit` | Same `weakness.exploited` CVE | Low by itself. Mass exploitation is common | None |
| `shared_tooling_and_observable` | Malware or tool **and** a high-specificity observable | High | Still none automatically |
| `shared_victim_supplier` | A source states a downstream effect, or a human files it | Moderate | None |
| `temporal_cluster` | Same sector + same technique + a tight disclosure window | Low. This is a lead for a human, not a public insight | None |
| `campaign_candidate` | Human promotes a set of supported hypotheses | Whatever the human defends | None until an actor link exists |
| `actor_alias` | A source states two names are the same group | n/a | Does not attach the actor to an incident by itself |

Rules that create `shared_observable` must consult a **stop list**: public DNS resolvers, CDN ranges we maintain, empty hashes, hashes of known-benign or wildly common libraries, sinkhole anycast, file names like `update.exe`. The stop list is versioned data.

Specificity is a rule output:

- High: observable is globally rare in our corpus and not on the stop list, roles are compatible (both `c2`, or hash both `payload`)
- Moderate: rare domain but short observation window overlap unclear
- Low: family, CVE, or sector-time cluster

Only `high` can move from `proposed` to `supported` by rule. `moderate` needs a human. `low` stays a queue suggestion and expires to `inconclusive` after 90 days if untouched.

## 4. Compatible roles

Two incidents “sharing an IP” is not evidence if one role is `victim_owned` and the other is `c2`. Role compatibility matrix is code. Unknown role does not match anything.

Time overlap: the observable’s `first_seen`/`last_seen` windows should overlap or sit within a configured gap (default 30 days) before a rule auto-proposes. A human may override by filing evidence.

## 5. What the analyst sees

A hypothesis card:

- Type and specificity
- The two (or more) incidents
- The shared entities
- Quotes via the underlying assertions
- “Alternative explanations” from a small fixed set the reviewer must tick one of: `same_operator`, `shared_tooling_public`, `mass_exploitation`, `sinkhole_or_shared_infra`, `coincidence`, `insufficient`
- Actions: support, reject, inconclusive

`same_operator` ticked by a human still does **not** write `actor.link` at strength `confirmed`. It may write an inference assertion `actor.link` strength `assessed_by_platform` only if an actor entity is already justified. v1 recommendation: ticking `same_operator` only marks the hypothesis supported and leaves attribution empty, until we have a calibration story for assessments. False actor links are harder to undo socially than missing ones.

## 6. Attribution links, restated as policy

A reviewer or a parser may record `claimed_by_actor` or `claimed_by_source` only when the document text says it. `confirmed` and `assessed_by_platform` remain human-only. Policy rejects `confirmed` from a leak site.

| Strength | Who may create it | Public wording |
|---|---|---|
| `claimed_by_actor` | Reviewer or parser, only when the document text says the group claimed responsibility. Modality `allegation`. | “The group’s site claimed responsibility. Unverified.” |
| `claimed_by_source` | Reviewer or parser, only when the document text attributes the incident. Modality `stated` or `allegation` matching the source. | “{Source} attributed the incident to {name}. This is the source’s claim.” |
| `assessed_by_platform` | Human only, v1, and analyst-only | Not shown publicly in v1 |
| `confirmed` | Human only, and only with a primary source that is specifically in the business of that confirmation (government indictment, victim statement naming the actor, vendor IR report with that scope). Not a leak site. | “{Source} identified {name}.” |

Conflicting attributions stay side by side with `disputed`. We do not average them.

Named humans: out of public attribution entirely in v1. Actor entities are group names. An indictment names defendants; we link the court record as a source and still avoid a person entity on the public incident page, using the case name.

## 7. Graph later, edges now

Every supported hypothesis is already an edge list: typed, evidenced, directed or undirected as the type requires, with `valid_from`. A future graph projection can load `correlation_hypothesis` where status = `supported`. Building Neo4j now would duplicate this table and create a second place for status to drift.

Queries v1 must answer in SQL:

- All incidents sharing a given observable, with roles
- All hypotheses touching an incident
- All high-specificity supported links in a time range (analyst)
- Observables that appear in more than N incidents (stop-list mining)

Those are ordinary indexes on member ids.

## 8. Clustering jobs

A nightly rule runner:

1. Loads new observables and new `malware.used` assertions since last watermark.
2. Applies stop list and role matrix.
3. Inserts `proposed` hypotheses for pairs that do not already have a hypothesis of the same type and members.
4. Does not update a `rejected` hypothesis back to `proposed` unless the evidence assertion ids changed. Rejection sticks.

Pairwise explosion is bounded: only observables that hit between 2 and 20 incidents are candidates. Above 20, the observable is a candidate for the stop list (it is common) and is not auto-paired. An analyst can still pin it.

No unsupervised embedding clusters of incidents in v1. It will group “healthcare ransomware” into a fake campaign. If we experiment, the output is a private notebook, not a ledger write.

## 9. User-facing explanation, when policy eventually allows it

Template, not free text:

> Potential technical relationship.
> Incidents {A} and {B} both include observable {value} ({type}) in role {role}.
> Evidence: {quotes and sources}.
> Specificity: {high}. This does not establish that the same operator conducted both incidents.
> Status: {supported}. Not an attribution.

The words “potential technical relationship detected” from the early vision match this template. They do not ship until the hypothesis is `supported` and a public policy version turns the panel on. Until then the sentence exists only in the analyst console.

## 10. Feedback into metrics

Dashboard slices such as “incidents in cluster X” are illegal on the public dashboard in v1 because clusters are inferences. Public metrics group on reported dimensions: sector, geo role, product, technique, weakness, time. They do not group on “campaign” until campaigns are a published, sourced object rather than a hypothesis.
