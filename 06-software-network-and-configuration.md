# 06 — Software, network, and configuration

## 1. Why this is its own model

“What was attacked” is the question operators actually bring. A headline cannot answer it. The data model has to represent, without collapsing them:

- the **catalog product** (what the vendor ships)
- the **version or range**
- the **deployment** in this incident (how this organization ran it)
- the **relationship** of that deployment to the incident
- the **configuration facts** that made the attack possible or limited it
- the **network exposure** as observed or as disclosed
- the **weakness** (CVE, misconfiguration class, stolen credential, unknown)
- the **technique** used to reach or abuse it

If any of those are unknown, the record says unknown and the charts show coverage. The system must not backfill “probably internet-facing” because similar incidents were.

## 2. Relationship enum

Stored on the deployment, backed by an assertion.

| Value | Use when the evidence says | Do not use when |
|---|---|---|
| `exploited` | A weakness in this system was used in the incident | The product was only in a list of “technologies we run” |
| `affected` | The system or the data it held was impacted, but exploitation of a weakness in it is not shown | You mean the company, not the system, was affected |
| `targeted` | Intent toward this system is described, outcome unclear | You are guessing the obvious entry point |
| `exposed` | It was reachable or vulnerable. No incident-link beyond exposure | You want the word to mean “attacked” |
| `present` | In the environment, not implicated | You need a bucket for leftovers you actually suspect |
| `unknown` | A product was named and the verb is unclear | You have a clear verb |

Public product rankings default to `exploited` + `affected` + `targeted`, and they **display the split**. A second ranking, visually quieter, shows `exposed` and is captioned “exposure reports, not confirmed compromises.”

`present` does not enter rankings.

## 3. Catalog

### 3.1 Product class

`application`, `operating_system`, `firmware`, `cloud_service`, `identity_provider`, `network_appliance`, `remote_access`, `email`, `endpoint_security`, `backup`, `ot_ics`, `library`, `protocol`, `data_store`, `other`.

Class is used for filters (“remote access products”). It is not an attack claim.

### 3.2 Names

Canonical name plus aliases: marketing name, former name, CPE strings, common misspellings. “Microsoft 365” and “Office 365” are aliases only if we decide they are the same catalog row; child services (Exchange Online, SharePoint Online, Entra ID) are **separate products** with a `part_of` link. Search for “Exchange” returns the family and forces a choice in the UI rather than silently summing Server and Online.

### 3.3 Versions

A version row is either a point (`2019 CU14`) or a range (“before 14.1.2”). Sources speak both ways; do not explode a range into fake point releases.

`scheme` tells sort order. If we cannot sort it, `scheme = raw` and it still displays, but it is excluded from “fixed after version X” analytics.

CPE is an attribute, not the identity. Many incident-relevant products have broken or missing CPE. Our product id is internal and stable.

### 3.4 Components

Optional child of product: “Outlook Web App,” “Autodiscover,” “GlobalProtect portal.” Used when the source is that specific. Otherwise leave the component null rather than guessing.

## 4. Deployment

One row per (incident, product, relationship) unless the source clearly describes two different instances (prod vs DR, two business units). Splitting requires evidence. Combining two products into one deployment is forbidden.

| Field | Allowed values | Notes |
|---|---|---|
| `deployment_model` | `on_prem`, `iaas`, `saas`, `hybrid`, `endpoint`, `ot`, `unknown` | SaaS means the vendor runs it. IaaS means the victim runs it on a cloud VM. Do not call both “cloud.” |
| `exposure` | `internet`, `partner`, `internal`, `unknown` | `internet` requires the source to say exposed, reachable from the internet, or to name a published remote-access portal used in the intrusion. A CVE with a CVSS attack vector of Network is **not** enough. |
| `environment` | `prod`, `nonprod`, `unknown` | |

Vendor cloud region, tenant id, and internal hostnames are configuration facts with `public_default = suppress` unless the victim published them.

## 5. Configuration facts

Each fact is one assertion. The registry defines the key and the JSON Schema of the value. v1 keys:

| Key | Value sketch | Why it exists |
|---|---|---|
| `auth_mode` | `local`, `sso`, `hybrid`, `unknown` plus protocol notes | Identity path is often the story |
| `mfa` | `enforced`, `partial`, `not_enabled`, `bypassed`, `unknown` | “MFA was on” and “MFA was bypassed” are different |
| `legacy_protocol` | list of `{protocol, state}` e.g. basic auth, SMBv1, Telnet | Named protocols only |
| `patch_level` | vendor patch id or date, `behind`, `current`, `unknown` | Prefer the id |
| `internet_service` | list of `{port, protocol, purpose}` only if disclosed | Exposure detail |
| `remote_access` | product cross-link + whether it was the entry | Connects VPN appliance to the incident |
| `segmentation` | `segmented`, `flat`, `unknown`, short quote | OT and ransomware blast radius |
| `logging` | `centralized`, `local_only`, `gaps_reported`, `unknown` | Often why dwell is unknown |
| `edr` | `deployed`, `partial`, `absent`, `bypassed`, `unknown` | Do not treat “had EDR” as “detected” |
| `privilege_path` | short controlled enum: `stolen_creds`, `vuln_rce`, `misconfig`, `valid_account`, `phishing`, `unknown` | Initial access at the system grain |
| `backup_posture` | `offline_copies`, `online_only`, `impacted`, `unknown` | Ransomware outcome |
| `encryption_at_rest` | `yes`, `no`, `partial`, `unknown` | Data-at-rest is not data-in-use |
| `data_resident` | list of data_class ids | What this system held, if stated |

Adding a key is a registry change with a schema, a description, and a summing/coverage note. Free-text “config notes” are allowed as `config_note` with `not_aggregatable = true`. They show on the incident page and never in a chart.

### 5.1 Misconfiguration is a weakness

Not everything is a CVE. `catalog.weakness` includes:

- a CVE id, or
- a CWE id, or
- a platform code: `misconfig.exposed_admin`, `misconfig.default_credential`, `misconfig.legacy_auth`, `cred.valid_account`, `cred.phished`, `supply_chain.update`, `unknown`

`weakness.exploited` points at one of these. “CVE mentioned in the advisory background” uses `weakness.present_not_shown_exploited` or is omitted. The product page must not list it under “exploited.”

## 6. Network data

We will not pretend to run a global scan fabric.

Network facts enter only as:

1. **Disclosed** in a source (rare, valuable), stored as `internet_service` or `exposure`.
2. **Licensed telemetry** (Censys, Shodan, GreyNoise, passive DNS, certificate transparency) attached as observations with `license = internal_only` unless the contract allows display.

A licensed observation of an open port **before** an incident can be linked as context:

```text
observation.exposure_context
  subject: deployment or org
  modality: inference or stated, depending on provider
  time: first_seen, last_seen
  public: false in v1
```

It must not flip `exposure` to `internet` on the public deployment row. It may appear in the analyst console as “external scan data shows…, license-restricted.” Conflating a scan with a victim’s disclosure is how this product would become reckless.

Certificate and DNS facts follow the same rule. They are observables or context, not proof of compromise.

Victim IP addresses, internal RFC1918 addresses, and raw netflow are out of the public projection. Hashes of malware **files** may be public if they come from a vendor report; the file bytes are never stored (doc 11).

## 7. How an incident page should read technically

Order:

1. Existence and timeline
2. Systems table: product, version, relationship, deployment model, exposure, each cell either a value or “unknown”
3. Configuration facts that are known, each with a citation chip
4. Weaknesses exploited vs mentioned
5. Techniques
6. Malware and observables, roles labeled
7. What remains unknown (from the investigation’s `uncertainties`, edited by an analyst if needed)

The unknowns section is part of the product. Hiding it makes the rest look more complete than it is.

## 8. Product page

For a catalog product:

- Incident counts split by relationship, time axis explicit
- Version histogram among incidents where version is known, plus “version unknown” count
- Top configuration keys and the share of incidents for which that key is known
- Weaknesses exploited in those incidents
- Sectors and deployment models
- A standing caption: counts are disclosed incidents in our corpus, not a measure of how often the product is attacked in the wild, and not a measure of installed base. We do not have a denominator of deployments worldwide. Do not show a “risk rate” that divides by an imaginary install base.

Comparison across products is allowed as counts of **reported incidents**, never as “more vulnerable” without a denominator.

## 9. CVE page

- Catalog description, dates, known exploited catalog flag (CISA KEV) as **catalog facts**, each with source and retrieved date
- Incidents with `weakness.exploited` = this CVE
- Separately, incidents where the vulnerable product was affected but the CVE was not shown to be the weakness used
- KEV status does not attach the CVE to an incident. It answers “is this CVE known to be used somewhere,” not “was it used here.”

## 10. Aggregation grain

The finest default grain for metrics:

```text
incident × deployment × config_fact × weakness × technique
```

Most facts are null at that grain. The metric compiler groups only on dimensions the user selected and reports:

```text
rows_in_slice
rows_where_dimension_known
coverage = known / rows_in_slice
```

Example: “Share of exploited VPN incidents with MFA = not_enabled.”

- Numerator: deployments in slice with fact `mfa = not_enabled`
- Denominator for the share: deployments in slice where `mfa` is known
- Beside it, always: “MFA status known for 22 of 140 incidents in this slice”

Using the 140 as the denominator would treat unknown as “MFA was fine.” That bug is forbidden by the compiler, not left to chart authors.

## 11. Mapping from messy language

A small, reviewed lexicon proposes mappings, and the model may use it only as a hint inside `lookup_product`. Examples of traps the lexicon must encode:

| Source says | Correct handling |
|---|---|
| “Microsoft Exchange” | Ambiguous across Server vs Online. Do not pick. |
| “the cloud” | `deployment_model` unknown, not `saas` |
| “unpatched” | `patch_level = behind` only if they mean this system; still unknown which patch |
| “zero-day” | Not a CVE id. Record the claim as a qualitative weakness note; link a CVE only if named |
| “APT” | Not an actor id |
| “nation-state” | Attribution allegation only if the source is alleging it about this incident |
| “millions of records” | qualifier `approximate` or qualitative, not `5000000` |
| “encrypted the network” | `event.operation_status` possibly disrupted; do not create a product named Network |

The lexicon is data. Adding a row is a review, because a bad synonym pollutes every future extraction.

## 12. Supply chain

A supplier incident and a customer incident are two incidents unless the evidence is about the same event. The link type `supply_chain.downstream` (doc 07) connects them. The customer’s deployment may name the supplier’s product or update mechanism (`weakness` code `supply_chain.update`). Do not copy the supplier’s affected-product list onto every customer automatically.
