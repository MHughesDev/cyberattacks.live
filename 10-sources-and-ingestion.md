# 10 — Sources and ingestion

## 1. Connector contract

A connector is a small program with one job: notice new or changed items at a source and store artifacts.

Every connector declares in code, reviewed like policy:

| Field | Example |
|---|---|
| `source_slug` | `sec-edgar-8k` |
| `source_class` | `regulator_filing` |
| `schedule` | `15m` |
| `license` | `public_citation` |
| `identity_strategy` | how a stable item id is formed |
| `change_detection` | item id, content hash, or both |
| `allow_fetch_hosts` | hostnames `fetch_url` may use for this family |
| `pii_expectation` | `low`, `medium`, `high` |
| `robots` | honor, or `licensed_exemption` with a note |

Connectors do not call the model and do not write assertions.

Output of a successful poll: zero or more artifacts, each with fetch metadata, plus an intake message. Failure: a structured error on the connector health table. Three consecutive failures raise an alarm. The public site does not display “source X is down” in v1 (it leaks operational detail and confuses users); the analyst health board does.

## 2. Source tiers

Tier is an engineering priority, not a truth ranking. Truth ranking is source class plus the specific document.

### Tier A — build these before the public site means anything

These create or update incidents with relatively clean primary language.

| Source | Class | Notes |
|---|---|---|
| US SEC EDGAR 8-K items that are cyber disclosures (Item 1.05 and predecessor material-incident language) | `regulator_filing` | Filing time is disclosure time, not occurrence. Exhibits may be the real text. |
| US state attorney-general breach notification portals that are public | `regulator_filing` | Heterogeneous HTML. One connector framework, per-state adapters. Start with a handful of stable portals, not all 50 on day one. |
| HHS OCR breach portal | `regulator_filing` | Health sector. Counts here are notices, with their own definitions of “affected.” Preserve their scope wording. |
| CISA alerts and FBI/CISA joint advisories | `government_advisory` | Often describe campaigns or vulnerabilities, not one victim. `EnrichVulnerability` and sometimes an incident if victims are named. Do not mint an incident per advisory by default. |
| Vendor incident and PSIRT posts that describe **active exploitation or a named event** | `vendor_advisory` | A routine CVE patch note is catalog enrichment, not an incident. The connector should tag `item_kind = patch_note \| exploitation \| incident` using rules (title patterns, “we are aware of exploitation”) and let intake route them. |
| Victim status pages and IR notices, discovered from links inside Tier A items and from a manual watchlist | `victim_disclosure` | Highest value per page. |

### Tier B — journalism and research, after primary handling works

| Source | Class | Notes |
|---|---|---|
| A short allowlist of specialist outlets | `journalism` | Store the article. Prefer linked primary documents. The article alone can support `reported`, not `verified`. |
| Lab reports (PDF) | `researcher` | Rich in techniques and hashes. Hashes enter as observables. Attribution sentences stay `claimed_by_source`. |

Do not add a general “Google News cyber” connector. It maximizes syndication bugs and minimizes primary text.

### Tier C — allegations and weak signals

| Source | Class | Notes |
|---|---|---|
| Ransomware leak-site monitors | `attacker_claim` | High operational and legal care (doc 11). Signal class forced. Public existence bar not met by these alone. |
| Social accounts, tips | `hearsay` | Manual or a very small allowlist. Never auto-public. |

Leak-site ingestion, if built, pulls **listings** (group, victim name as alleged, first seen, URL). It does not pull “proof packs,” file trees of stolen data, or images of IDs. If a connector cannot reliably separate listing from dump, it does not ship.

### Reference catalogs (no incident implied)

| Source | Produces |
|---|---|
| NVD or another CVE feed | `catalog.vulnerability`, CPE matches, dates. Stored as catalog snapshots with retrieval time because NVD changes. |
| CISA Known Exploited Vulnerabilities catalog | A flag on the CVE, dated, sourced. Not an incident. |
| MITRE ATT&CK STIX | Technique catalog pin. We pin a release. We do not float with MITRE silently; a pin bump is a reviewed diff because technique ids get deprecated. |
| CPE dictionary / vendor alias seeds | Product alias candidates. A human or a strict rule promotes them into `catalog.product`. Do not import the entire CPE dictionary as our product list uncritically; it is noisy. Seed the products that actually appear in incidents, then grow. |

## 3. Licensed enrichment (internal)

Not day one. Interface is specified so we do not block the schema.

| Provider class | Use | Storage |
|---|---|---|
| Internet scan census (Shodan, Censys, or similar) | Exposure context for a deployment an analyst is reviewing | `internal_only` observations |
| Passive DNS, certificate transparency | Observable timeline | `internal_only` unless the fact is already in a public report |
| Malware hash reputation | Label a hash already in a report | The label is reference data. It does not assert the hash was used in an incident that did not mention it |
| Commercial CTI feeds | Leads | Treated as `researcher` or as contracted class, often `internal_only` republication |

The harness does not call these. An enrichment workflow, `AttachContext`, runs on analyst request or on a rule after an incident is public, and writes analyst-only assertions. That keeps license violations and prompt-injection-via-scan-banners out of the extractor.

## 4. Normalization

Shared library, used by connectors after fetch:

- Canonical URL: strip tracking parameters, lowercase host, keep meaningful path
- Time zones: if the source states a date only, store a date and `precision = day`, do not invent UTC midnight as an instant without the precision flag
- Hashes: lowercase hex, length determines type
- Domains: lowercase, punycode stored, unicode stored for display
- Money: integer minor units plus currency. Do not float USD.
- Org names: whitespace collapse only. Legal resolution is not the connector’s job.

## 5. Dedup across sources

Same event will arrive as an 8-K, a journalist rewrite, and a leak-site post days earlier.

- The leak-site lead may exist first as an allegation, analyst-only.
- The 8-K later creates or upgrades **existence** with a primary source.
- The journalist article joins the independence group of the 8-K if it is a rewrite, or stands as a separate group if it adds named technical facts from its own reporting.
- The correlation/entity layer suggests they are one incident. A human confirms if the suggestion is not exact (same victim legal name + overlapping window + no conflicting event type).

The earlier allegation is not deleted when the 8-K arrives. Its assertions remain, modality `allegation`, and the incident page prefers the primary disclosure for existence. The timeline can show “alleged on leak site at t0 (unverified at the time); disclosed by victim at t1.” That history is analytically useful and is public only if both the allegation policy allows and the wording stays allegation. v1 public policy does not show the leak-site line. Analysts see it. This is a conscious trade: less complete public timelines, fewer named victims whose only source is a criminal.

## 6. Historical backfill

Phase 1 includes a bounded backfill, not an infinite scrape.

- Order: Tier A sources, most recent five years, then older if the source is stable.
- Rate limits: polite by default, and slow enough that a backfill cannot starve the live pollers (separate queue).
- Each backfill item is still a lead. There is no “bulk import straight into incidents” path. The harness or, for extremely templated portals, a **source-specific deterministic parser** may create the proposal.

Deterministic parsers are encouraged for portals with stable fields (OCR spreadsheet rows, some AG CSV dumps). They emit the same bundle schema as the model, with `origin` recorded as `rule` on the investigation (`model_id = parser:{name}:{version}`). They still pass policy and queues. A parser bug then has a version, and replaying it is a migration, not a mystery.

Use the model where the text is prose. Use parsers where the text is a table. Do not use the model to “read” a clean CSV.

## 7. Robots, terms, and identity

- Honor robots.txt for journalism and general sites.
- Government portals that publish data for reuse are fetched on their posted schedule and identification (a descriptive User-Agent with a contact URL).
- Do not evade paywalls. If we do not have rights, we store the bibliographic reference an analyst pasted (title, URL, date) as an artifact of type `citation_only` with no full text. Assertions from memory of a paywalled article are not accepted; the analyst must paste the supporting quote, which is stored as a manual artifact with origin `manual` and a note that redistribution may be `link_only`. Public pages then show the quote only if license allows, otherwise “a licensed source supports this” is **not** good enough for a public fact. No public fact without a public citation. Analyst-only facts can rest on `internal_only` text.

## 8. Change detection

- Poll ETags and item ids where they exist.
- Re-fetch victim notices on a decaying schedule (daily, then weekly, then monthly) because corrections are common in the first weeks.
- Stop the decaying refetch after 180 days unless the incident is on a watchlist.
- Content hash unchanged → no lead.

## 9. Health metrics per connector

`last_success_at`, `last_error`, `items_stored_24h`, `duplicates_24h`, `parse_failures_24h`, `median_fetch_ms`, `oldest_unprocessed_lead_age`.

A connector that stores items the parser always fails is red, even if HTTP 200s look fine.

## 10. Source registry governance

Adding a source is a pull request that includes:

- the connector declaration
- a sample fixture (sanitized)
- expected signal class
- license judgment
- whether a deterministic parser or the harness will propose bundles
- a note on personal data expected in the payload

The registry in the database is updated from that PR on deploy. Analysts do not paste random RSS URLs into production without that review. They can paste a single URL as a manual lead; that does not create a standing connector.
