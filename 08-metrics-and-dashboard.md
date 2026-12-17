# 08 — Metrics and dashboard

## 1. Principle

A number on the dashboard is a query with a version, a filter, a time axis, and a coverage statement. If those cannot be rendered in a footer, the number does not ship.

Metrics are computed from projections, which are computed from assertions. They are not typed into a spreadsheet and they are not taken from model prose.

## 2. Two families

| Family | Question | Grain |
|---|---|---|
| Corpus metrics | What is in our published record? | Incidents, deployments, assertions |
| Impact metrics | What harm did sources report? | Measurements |

Corpus metrics answer “how many disclosed incidents named this product.” They are not attack-rate metrics. We do not observe the world; we observe disclosures and allegations that survived policy.

Impact metrics answer “what quantities did sources state.” They obey qualifiers. They are not our estimate of harm unless a specific metric is explicitly a platform estimate, and v1 has **no** platform-estimated impact metrics.

## 3. Time axes

Every time series declares one:

| Axis | Timestamp used | Default? |
|---|---|---|
| Disclosure | `disclosure_at` | Yes |
| Occurrence | `occurrence_start` if precision is day or finer; else bucket by the precision and show the bucket, do not plot as a point on the 1st | No |
| Recorded | `recorded_at` | Internal health only |

An incident with unknown occurrence is **omitted** from occurrence-axis charts and counted in “occurrence date unknown: N.” It is not dropped from disclosure charts.

Changing the axis is a control on the page, not a different silent definition.

## 4. Inclusion filters

Default public filter, named `public_default_v1`:

- Projection: public
- Existence status in `reported`, `corroborated`, `verified`
- Not `retracted`
- Attacker-claim-only incidents are **excluded** because they never reach public existence (doc 04). If policy later allows an “alleged” public layer, it is a separate filter `public_alleged_v1` and cannot be mixed into the default totals.

The UI shows the filter name in plain language: “Official disclosures and corroborated public reports. Alleged-only leak-site listings are not in these totals.”

Analyst dashboards may add `include_allegations` as an explicit toggle that restyles the whole page (different header color, watermark “INCLUDES UNVERIFIED ALLEGATIONS”).

## 5. Summing policy

This is normative. The compiler implements it. Chart code does not reimplement it.

### 5.1 Counts of incidents

Countable. An incident is one, regardless of how many articles or systems. Systems are a different metric.

### 5.2 Measurements

Given a set of current (non-superseded) measurements of one `metric_code`:

| Qualifier | Contributes to |
|---|---|
| exact | point sum and both bounds |
| approximate | approximate bucket only, not the exact sum |
| at_least | lower bound only |
| at_most | upper bound only |
| range | lower bound gets min, upper bound gets max |
| qualitative | count of qualitative reports, no magnitude |
| unknown | coverage gap, no magnitude |

Display rules:

- If every included measurement is `exact`, a point total may be shown.
- Otherwise the UI shows a **lower bound**, an **upper bound** if one exists, and the count of excluded qualitative/unknown rows.
- Upper bound is omitted, not treated as infinity, when any row is `at_least` or `approximate` without a max. The label reads “lower bound only; sources did not give ceilings.”
- Never show a single rounded integer titled “records stolen” composed of mixed qualifiers.
- Do not average medians of dwell time with means in the same card. Duration metrics display median and IQR, and only over rows where the metric is known. State N.

Superseded measurements are excluded from current totals and included in revision history.

### 5.3 Double counting

- One incident, many deployments: incident counts once in incident charts; product charts count deployments, and the caption says “deployments” or “incidents naming this product,” chosen per chart and held consistent.
- Parent company and subsidiary: if both are victims in one event, that is one incident with one primary victim unless a split decision says otherwise. Do not sum persons_affected across parent and child if the source gave both a subsidiary figure and a consolidated figure. The measurement carries `scope`. Consolidated and subsidiary scopes are not added. The compiler refuses to sum differing scopes; it facets by scope instead.
- Persons and records are different metric codes. They are never added.

## 6. Metric registry (v1)

| Code | Meaning | Summing class | Public default |
|---|---|---|---|
| `persons_affected` | Individuals the source says were affected | bound_only unless all exact | show |
| `records_exposed` | Records, not people | bound_only unless all exact | show |
| `systems_affected_count` | Systems the source counted | bound_only unless all exact | show |
| `sites_affected` | Locations | bound_only unless all exact | show |
| `downtime_hours` | Operational downtime | median, not sum, across incidents; sum only inside one incident | show |
| `dwell_time_days` | From occurrence start to detection, only if both instants known at day precision | median | show |
| `time_to_disclose_days` | Detection to disclosure, same precision rule | median | show |
| `ransom_demand_usd` | Stated demand | bound_only | show only if a public source states it; still not a “cost of crime” total |
| `ransom_paid_usd` | Stated payment | bound_only | suppress |
| `recovery_cost_usd` | Stated costs | bound_only | show if sourced; do not add to ransom to make “total cost” |
| `regulatory_fine_usd` | An actual penalty, not a threat | exact_summable if exact | show |
| `data_classes` | Categorical set | not a sum | show |
| `operation_status` | Categorical | counts of categories | show |
| `safety_impact` | Categorical | counts; unknown separated | show |

`dwell_time_days` is **derived** by the projector only when both endpoint assertions exist at sufficient precision. It is marked `origin_kind = rule`. If either endpoint is a month-precision window, dwell is unknown, not the difference of the firsts of the months.

## 7. Dashboard information architecture

Public navigation:

1. **Overview**
2. **Incidents**
3. **Systems** (products, weaknesses, techniques)
4. **Sectors and places**
5. **Incident detail**
6. **Product detail**
7. **Weakness detail**
8. **Organization detail**

Analyst adds:

9. **Pipeline**
10. **Review queues**
11. **Hypotheses**
12. **Data quality**

### 7.1 Overview

Cards, each with footer (filter, axis, definition version, N):

- Incidents disclosed in the selected window
- Share by existence status (reported / corroborated / verified)
- Incidents with at least one `exploited` deployment vs incidents where the entry vector is unknown
- Median time-to-disclose where known, plus coverage
- Retracted or materially revised in the window

Charts:

- Weekly disclosure counts, stacked by existence status
- Sector bar (primary sector), with an “unknown sector” bar that cannot be hidden
- Geography by the selected geo role

Not on the overview: a world map of bouncing attack arcs, a single “cyber risk index,” a live ticker that implies sensor coverage.

### 7.2 Systems

- Products by count of incidents with relationship in the selected set. Default set: exploited, affected, targeted. Stacked bar or small multiples for the relationship split.
- Coverage caption for version and for exposure
- Techniques (ATT&CK) with unknown bucket
- Weaknesses exploited, CVE and non-CVE
- A control: “minimum existence status”

The page must be usable for the question: “Are disclosed incidents this quarter naming on-prem SSL VPN appliances, and do we know versions?” That means filters combine: product class = `remote_access` or `network_appliance`, deployment model = `on_prem`, time axis, relationship.

### 7.3 Sectors and places

- CI sector and NAICS, separately. Do not collapse them.
- US state view uses `geo_role` selector. Default `affected_population` if the metric is people, else `headquarters`, with the role printed.
- A state page lists incidents, not a severity score. Small counts get a small-number warning (“3 incidents. Do not rank states on this.”). Suppress ranking tables when any row has count < 5, or show counts without ordinal rank. Ranking 1st vs 2nd on tiny integers is how the press misreads the site. We will not pre-build the misreading.

### 7.4 Incident detail

Specified across docs 04 and 06. Metric block:

- Current measurements with qualifiers and citations
- Prior measurements struck through, with recorded dates
- Derived durations only if the rule fired, else “not enough date precision”

### 7.5 Data quality (analyst, and a short public version)

Public “About these numbers” page, always one click from a chart:

- What we ingest (source classes)
- What we exclude (allegations-only, in v1)
- Syndication is not corroboration
- Occurrence vs disclosure
- Unknown is omitted, not zero
- Corpus ≠ universe of attacks
- How to report an error

Analyst quality board:

- Leads by state and age
- Auto vs human accept counts
- Lint failure reasons
- Gold-set latest scores and pinned model revision
- Contradiction queue age
- Percent of public incidents with: primary source, version known, exploited weakness known, measurement present
- Independence-group overrides by humans (watch for systematic mistakes)
- Projector lag and search drift

## 8. Definitions the UI must show in plain text

Ship these captions rather than inventing shorter ones that lie.

**Incident count.** “Each incident is one event in our public record under the current filter. Multiple news articles about the same event are not extra incidents.”

**Product count.** “Incidents in the filter that name this product with the selected relationship. Version coverage is shown separately. This is not the number of compromised servers.”

**People affected, lower bound.** “Sum of source figures that can support a lower bound. Approximate and qualitative reports are not converted into integers. This is not an estimate of unreported victims.”

**Time to disclose.** “Median days from stated detection date to stated disclosure date, among incidents where both dates are known to the day. Coverage: {known} of {total}.”

## 9. Materialized computation

- Incremental projector updates per incident on ledger change.
- Nightly job rebuilds metric snapshots for the standard windows (7, 30, 90, 365, all) and standard filters, and stores the footer metadata.
- A user-built filter that is not precomputed may run live if the query plan stays within a budget; otherwise it is submitted as a short job. The API returns the definition echo either way so the UI cannot desync the caption from the query.
- Exports (CSV) include the footer as a preamble and the qualifier columns. An export of people-affected without qualifier is a bug.

## 10. Revision behavior

When a measurement is superseded, snapshots for past windows are **rebuilt** so historical charts show the corrected current belief, and a “revisions applied” series is available so a line does not move without explanation. The incident page always retains the chain.

We do not freeze public mistakes in the aggregate forever, and we do not hide that the aggregate moved.

## 11. Alerts (later phase, schema now)

An alert is a saved filter plus a comparison: new incident enters the filter, new exploited CVE on a watched product, measurement revision on a watched org. Alert text uses the same templates as the site. Alerts fire from projection changes, not from raw leads, so a hearsay lead cannot page a customer.

v1 stores the saved-filter structure but does not need to send email. Do not design a second metric language for alerts.

## 12. Forbidden metrics

| Forbidden | Reason |
|---|---|
| “Attacks today” as a live counter | We do not have that sensor |
| Risk score 0–100 for an organization | False precision, reputational harm |
| “Likelihood this actor was responsible” as a public percent | Uncalibrated |
| Sum of ransom paid across incidents | Suppressed inputs, bad incentives, often alleged |
| Product vulnerability rate using incident count over assumed market share | Invented denominator |
| Mean people-affected | Skew and mixed qualifiers |
| Corroboration = article count | Syndication bug |

If a stakeholder asks for a risk score, the answer in-product is the evidence and the slices, not a dial.
