# 01 — Vision and principles

## 1. Problem

Public cyber incident information is fragmented, copied, and casually over-claimed.

- A victim files a notice. Dozens of articles repeat it. Aggregators count those articles as separate incidents or as mutual confirmation.
- A ransomware leak site names a victim. That is an allegation by a criminal, not a forensic finding. It is still useful if labeled honestly.
- A story says “Microsoft Exchange.” Readers cannot tell whether that means Exchange Online, Exchange Server, a specific build, a misconfiguration, or a CVE that was merely mentioned in a background paragraph.
- Impact numbers move. “About 2 million” becomes “at least 4.1 million” six weeks later. Spreadsheets overwrite the first number.
- Technical overlap (same malware family, same CVE) gets narrated as “same group” with no evidence grade.

Analysts, journalists, insurers, and operators need a system that keeps those distinctions intact and still answers ordinary questions quickly: what happened, to whom, against which systems, on what evidence, and how sure are we.

## 2. Product statement

CyberAttacks.live is a continuously updated intelligence platform that collects leads about cyber incidents, investigates them, and publishes a searchable, source-linked record of **what was reported, what was verified, and what the platform infers**.

The distinctive feature is an **evidence-based connection layer**: incidents, software deployments, vulnerabilities, infrastructure, and actors are linked only through typed evidence, with the residual uncertainty stated in the product.

The second distinctive feature is a **targeting model**: every incident can be broken down to product, version range, deployment model, exposure, and configuration facts, each fact tied to an assertion. Metrics can be sliced on that grain without pretending unknown configuration is known.

## 3. Users

| User | Job to be done | What they must not be misled about |
|---|---|---|
| Security analyst | Triage whether a report matches their environment (product, version, exposure, technique) | A mentioned CVE is not an exploited CVE |
| IR / detection engineer | Pull techniques, malware, and observables with context | An observable’s role (phish infra vs C2 vs victim asset) |
| Journalist | Reconstruct a timeline with primary documents | Reprint count is not corroboration |
| Researcher | Study historical patterns | Coverage bias (we see disclosures, not all attacks) |
| IT / risk lead | Watch a sector, region, or product | HQ geography is not always where the system sat |
| Insurer / quant | Trend frequencies and severities | “At least N” cannot be summed into a fake total |
| Government / CI watcher | Regional and sector picture | Attacker claims are not government confirmation |

Monetization is not a phase-1 concern. Likely later products, only after the data is trusted: saved monitors and alerts, API access, dataset exports, organization watchlists. The free public projection is the credibility engine. If it overclaims, nothing else matters.

## 4. Non-goals

- A global sensor network, packet telescope, or “attacks this second” map.
- A vulnerability scanner or exposure census (Shodan-class data may be a licensed enrichment later; it is not the core).
- An exploit, proof-of-concept, or malware distribution service.
- Automatic public attribution of incidents to named humans or to companies’ employees.
- A claim of completeness. The absence of a record is not evidence of absence.
- A social feed. Virality is not a verification signal.

## 5. Principles

### P1. Three layers never collapse

| Layer | Definition | Example label in UI |
|---|---|---|
| Reported | A source asserted it | “Reported by …” |
| Verified | Policy-grade primary confirmation of **this** fact | “Confirmed by victim notice” |
| Inferred | Our correlation engine or model produced it | “Platform inference” |

A model confidence score does not move a claim from reported to verified.

### P2. Assertions are the atoms

Incidents, dashboards, and actor pages are **projections** of assertions. Correcting a number supersedes an assertion; it does not destroy history. Any public sentence on the site must be traceable to assertion IDs.

### P3. Investigate leads, not “the news”

The ingress object is a lead. One lead, one investigation, one frozen dossier. Investigations cannot read each other’s drafts. That prevents circular corroboration (“the other agent also thought it was BlackSuit, so we both are more confident”).

### P4. Independence is a property of evidence

Forty articles derived from one BleepingComputer post are one independence group. Corroboration requires distinct groups. Primary documents outrank commentary that cites them.

### P5. Unknown is a value

Missing version, missing sector, missing headcount stay unknown. They are not imputed by the model for display. Every aggregate that depends on a sparsely populated field shows **coverage**: “version known in 31% of incidents in this slice.”

### P6. Four-way system relationship

For a product in an incident, the allowed relationships are exactly:

- **targeted** — evidence the operator intended this system
- **exploited** — evidence a weakness in this system was used
- **affected** — evidence this system or its data was impacted (encrypted, wiped, stolen from, taken down)
- **exposed** — evidence it was reachable or vulnerable. This is **not** an attack
- **present** — it was in the environment and not implicated
- **unknown**

These are not synonyms. Metrics must filter on them.

### P7. Four clocks, never one

| Clock | Question |
|---|---|
| Occurrence | When did the adversary operate? Often a window, often low precision. |
| Detection | When did the victim or a third party notice? |
| Disclosure | When was it made public or filed? |
| Recorded | When did **we** store it? |

Default dashboard time axis is **disclosure**. Occurrence is a toggle, never a silent substitution. “Live” in the brand means the **collection** is continuous, not that the events are contemporaneous.

### P8. Attacker statements are allegations

A leak-site post can create a lead. It can support an assertion of modality `allegation`. It cannot, alone, verify event existence, scope, or attribution.

### P9. The model extracts. It does not remember.

The local model may only assert a world fact that appears in the dossier, with a character span, or it must tag the item `ungrounded`. Ungrounded factual claims are quarantined. Parametric memory may suggest **where to look next**, never what to publish.

### P10. Attribution is a link with a strength, or it is absent

There is no `incident.actor` column. There are links:

- claimed by the actor
- claimed by a source
- assessed by the platform (inference)
- confirmed (rare; policy-grade)

Technical overlap does not create an attribution link.

### P11. Reversible structure

Merging two incidents, aliasing two organizations, or superseding a measurement is a recorded decision that can be undone. Projections rebuild. The ledger is append-only.

### P12. Do no casual harm

Naming a private organization as compromised can cause real damage. Public copy uses the weakest verb the evidence supports. Individuals are not named unless they are a public official speaking in role or a publicly charged defendant, and even then the default is role not person. Stolen data samples are not stored. See [11-trust-safety-and-operations.md](11-trust-safety-and-operations.md).

### P13. Definitions are versioned

Metric codes, assertion predicates, configuration keys, and publish policy are versioned data. A chart footer names the definition version. Changing a definition does not rewrite old rendered exports; it versions them.

## 6. What “good” feels like in the product

A visitor searches a product name and sees incidents split by exploited vs merely mentioned, versions where known, and a coverage percentage.

A visitor opens an incident and sees a timeline of claims, each with a quote and a URL, a banner if the actor is only alleged, and impact figures shown as bounds when the sources used bounds.

An analyst opens the same incident and additionally sees rejected leads, contradicted assertions, the model’s uncertainties, and correlation hypotheses that are **not** on the public page.

A later primary document changes the headcount. The public page shows the new figure, the old figure, and the date of revision. The trend chart does not silently jump without a revision marker.

## 7. Success criteria

These are product tests, not vanity traffic targets.

| Criterion | Target before public launch |
|---|---|
| Every public factual sentence maps to assertion IDs | 100% |
| Public assertions without a stored evidence span | 0 |
| Syndication counted as a second independent source | 0 cases on audit set |
| Ungrounded model numbers reaching the public projection | 0 |
| Incident merges reversible | 100% |
| Dashboard totals of people-affected that add “at least” into a point estimate | 0 |
| Gold-set extraction: cited-span precision | ≥ 0.95 before any auto-publish |
| Gold-set: uncited factual claim rate | 0 before any auto-publish |

Traffic, alert subscriptions, and revenue are trailing indicators. They are not the acceptance test for the data.
