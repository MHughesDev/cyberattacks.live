# 11 — Trust, safety, and operations

## 1. Why this doc is operational, not a slogan

The product names organizations in connection with security failures. A wrong row is a false statement about a breach. The architecture in docs 03–05 is the main control. This doc is the rest: harm, personal data, abuse of the system, and running it without becoming the next incident report.

## 2. Publication harm controls

| Risk | Control |
|---|---|
| Naming a victim from a rumor | Public existence requires the doc 04 bar. Lone hearsay never clears it. |
| Naming a victim from a leak site only | Analyst-only in v1. |
| Overstating a CVE as exploited | Separate predicates. Templates cannot say “exploited” unless the relationship is `exploited`. |
| Stale number | Supersession chain visible. |
| Attribution smear | No public platform assessments in v1. Source claims quoted as claims. |
| Tiny-number leaderboard | No rankings below the small-count cutoff (doc 08). |
| Model prose adds a victim or a product | Noun lint against the accepted assertion set. Fail the render, do not “best effort” the sentence. |

Corrections: a public incident page has a visible correction when a material assertion is superseded or retracted. Material means existence, victim identity, a measurement shown publicly, an exploited relationship, or an attribution sentence. Fix the record; do not only tweak the database.

Takedown and error reports: a form stores a lead of origin `correction_request`. It does not unpublish automatically. It opens a queue with a response-time target (two business days for “you named the wrong organization”). If the reporter is right, supersede. If we are unsure, the dispute banner is the honest interim state.

## 3. Personal data

Incident intelligence attracts data that is not ours to keep.

**Do not store**

- Malware payloads, macro documents, or exploit proof-of-concept code. Store hashes and, if needed, a family name from a trusted write-up.
- Archives, samples, or screenshots of stolen victim data (IDs, medical files, customer spreadsheets). If a fetch unexpectedly returns this, the worker deletes the object, stores a tombstone (`fetch_status = dropped_sensitive`, byte length, hash, reason), and alerts. The hash lets us recognize a repeat without keeping the body.
- Credentials, session cookies, or “combo lists.”
- Precise locations of private individuals.

**Minimize**

- Employee names in IR reports: the public projection uses roles (“the IR firm,” “a spokesperson”) unless the person is speaking as a named public official and the name is needed to cite the statement. The ledger may keep the name in the quote because the quote must be exact; the public template does not have to repeat it. Quotes displayed publicly are shortened to the smallest span that supports the assertion.
- Email addresses and phone numbers inside quotes: the public renderer masks them if the assertion does not depend on the address. The full quote remains in the ledger for analysts.

**Manual leads** pasted by analysts are scanned with the same drop rules before they hit the artifact bucket.

This is a product rule, not only a privacy-policy paragraph. Tests in CI should include a fixture “leak page with an SSN-like string” and assert the fetcher drops it.

## 4. Leak sites specifically

Fetching criminal sites has legal, malware, and operational risk.

v1 recommendation: **do not crawl leak sites from production in the first public release.** Analysts may paste a listing (group name, alleged victim, URL, timestamp) as a manual citation-only lead. That gives the pipeline a path for allegations without an automated scraper.

If automated collection is added later, it is a separate network segment, a browser or fetch sandbox with no credentials to our cloud, no JavaScript from the leak site in our admin network, and the listing-only parser. It is not “just another connector” on the same worker that fetches CISA.

## 5. Security of the platform

| Topic | Requirement |
|---|---|
| Admin access | SSO, phishing-resistant MFA, short analyst sessions |
| Service identities | Distinct per component in doc 02. No shared god key. |
| Public app | No secret in the browser except a public API rate token if used. |
| Model host | No inbound from the internet. No outbound except to the harness. Weights and logs on encrypted disks. |
| Tool SSRF | Enforced in the harness (doc 05). |
| Prompt injection | Documents are data. Policy, not the model, publishes. Injection fixtures are in the eval gate. |
| Dependencies | Pinned. The web tier stays patchable without retraining anything. |
| Artifact bucket | Private, immutable retention, encryption at rest, access logs. |
| Backups | Ledger and decision log backed up. Test restore. Backups inherit the same access control, including sensitive tombstones. |
| Vulnerability disclosure | A security contact on the about page before public launch. |
| Logging | No full source documents in app logs. Log ids and hashes. |
| Multi-tenant future | Not now. Do not leave a `customer_id` hole that is always null and unchecked. When alerts are multi-tenant, row-level security is designed then, not guessed now. |

The ironic failure mode is a public CTI site leaking its own analyst notes or its copy of a stolen-data sample. The public database role is the structural fix; the drop rules are the other.

## 6. Abuse of the public site

- Rate limits and caching on search (hash searches are easy to turn into a dictionary UI).
- No endpoint that returns “all victims, unpaginated.”
- Hash lookup returns an observable only if it is already tied to a public incident or a public report we ingested. It is not a private malware multiscanner.
- Monitoring for scraping is fine. Legal action theater is not a feature.

## 7. Roles

| Role | Can |
|---|---|
| `viewer_analyst` | Read analyst projections and traces |
| `reviewer` | Submit review commands |
| `publisher` | Same as reviewer in v1. Split later if a second set of eyes is required for first-time victim naming. Spec recommendation: require `publisher` distinct from `reviewer` for `Q-new-victim` before public launch, even if the team is one person wearing both hats on different days. The audit log should show two identities for a brand-new public victim. |
| `source_admin` | Deploy connector config via the normal release process, not via a live admin textbox |
| `break_glass` | Suppression of an artifact that should not have been stored. Two-person, audited, rare |

## 8. Retention

| Data | Retention |
|---|---|
| Public assertions and public artifacts we have rights to keep | Indefinite. This is the historical record. |
| Proposal traces | 18 months, then delete message bodies, keep hashes, model revision, and lint outcome so eval stats remain interpretable |
| Dropped sensitive tombstones | Hashes and reasons 18 months |
| Analyst accounts and audit | Audit indefinite |
| Raw licensed enrichment | Per contract, default 90 days |

Deletion of traces does not delete accepted assertions or their quotes.

## 9. Observability

Dashboards for operators, separate from the product dashboard:

- Connector health (doc 10)
- Workflow backlog and dead letters
- Model latency, token throughput, GPU memory
- Lint failures by rule
- Policy decisions by reason code
- Projector lag
- Search drift
- 5xx on the public API
- Disk on the artifact bucket

Page someone for: public API down, projector lag above a threshold (public pages stale), dead-letter growth, artifact drop-sensitive spike, authentication anomalies on the analyst app.

Do not page someone because a source site is down for an hour. That is a ticket.

## 10. Environments and data handling

- Production artifacts do not get copied to laptops.
- Staging uses fixtures and the gold set. A sanitized prod sample is allowed only through a reviewed export that runs the same PII droppers.
- The gold set is checked into a private repo if it contains real public articles we have rights to store, not into a public GitHub mirror with leak-site dumps.

## 11. Legal posture (product, not advice)

This spec is not legal advice. Before public launch, a lawyer should review: database rights for each Tier B source, fair-use or quotation practice for short evidence spans, defamation exposure on victim naming, and leak-site handling.

The engineering commitments that make that review easier are already in the design: short quotes, source URLs, no stolen-data samples, allegation labels, correction path, and no public claims without a public source.

## 12. Ethical line on dual use

We publish defensive context: what was hit, on what evidence, which versions and misconfigurations were named. We do not publish exploitation steps, shell commands, or trade secrets extracted from incidents. A technique id from ATT&CK is in scope. A working exploit is not.

If a source document contains a PoC, the stored public quote is the sentence that supports the structured claim (“the actor exploited CVE-… in the VPN portal”), not the PoC itself. The parser can be told to drop fenced code blocks from **public** quotes. Analysts who need the original still have the artifact under access control, unless the artifact itself was a malware sample, in which case we never stored it.
