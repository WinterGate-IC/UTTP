# UTTP — ACTIVE INVESTIGATION

> ⚠️ **OFFICIAL MISSION UPDATE: OPERATIONAL COLLAPSE ACHIEVED**
> 
> **STATUS:** OFFENSIVE OPERATIONS CONCLUDED. PASSIVE OBSERVATION ONLY.
> **DATE OF UPDATE:** 2026-12-01
> **AUTHORITY:** WinterGate Intelligence Collective (WIC) — Operations Division
> 
> **EXECUTIVE NOTICE:** 
> The full deployment of Phase 2 was not required. The partial release of Phase 2 assets and the overwhelming weight of the Phase 1 archive was more than sufficient to push UTTP over the edge. The network is fractured, leadership is in disarray, and the group is operationally ineffective. 
> 
> Effective immediately, WIC is concluding active offensive operations against UTTP. We are transitioning to a passive observation posture. The archive remains public and permanent.
> 
> **⚠️ DIRECT NOTICE TO UTTP:** 
> Consider this your final warning. You have been mapped. Your identities, aliases, and tactics are permanently archived. We have proven we can find you, document you, and dismantle you. We are stopping our active offensive because you are no longer worth the kinetic effort. Do not mistake our withdrawal for weakness. We are still here. We are still watching. **If you return, if you attempt to rebuild, if you target innocent people under the UTTP banner again, you will not be met with archives and documentation. You will be met with direct force from WIC.** There will be no warning shots. There will be no Phase 1. There will only be the immediate, total dismantling of whatever remains of you. Consider yourselves watched.

**WinterGate Intelligence Collective**
**Status: ACTIVE (OBSERVATION PERIOD)** - **2026-09-17** (Original Investigation Start)
**Status Update: NEUTRALIZED (OFFENSIVE CONCLUDED)** - **2026-12-01**
**Archive organization:** v3 — **2026-11-19**
**Public release:** **6 GB** — see `01_ARCHIVE_RELEASE/`

> **Start here:** [`00_READ_FIRST/START_HERE.md`](00_READ_FIRST/START_HERE.md)
> **Accuracy first:** [`00_READ_FIRST/CLAIM_LEDGER.md`](00_READ_FIRST/CLAIM_LEDGER.md)
> **What changed:** [`00_READ_FIRST/CHANGELOG.md`](00_READ_FIRST/CHANGELOG.md)

**Confidence note:** this archive contains WIC analysis, community documentation,
donated leads, and independent sources. They are not the same kind of evidence.
UTTP itself is not a designated terrorist entity in the sources reviewed; Canada
designated **764** (2025) and New Zealand designated **O9A/ONA** (2025-12-07).
New Zealand's O9A statement of case lists 764 as an O9A **nexion**, but nexions are
operationally independent; this is not a command relationship. Read the claim
ledger before repeating an allegation as fact.

---

> THIS ARCHIVE IS NOT FOR EVER, THIS ARCHIVE EXPIRES WHEN UTTP EXPIRES FOR EVER

---

# 📢 UTTP ARCHIVE — 6 GB RELEASED

The 6 GB public release of the UTTP evidence archive is live.

**6 GB public archive.** The older “10 GB total / 4 GB remaining” wording is superseded; see the claim ledger.

**Download**:
- https://mega.nz/file/L84gDCZZ#WLPuLSFsPJenbGwJHoxk-yOgtIoCKm0__XtT-RJYZXw

`Compiled from OSINT and donated documentation. Public record only. No unauthorized access. No doxxing.`

```
⚠️ CONTENT NOTICE — ADULT / NSFW MATERIAL

This archive may contain material that is not suitable for all audiences.

WHAT TO EXPECT:
- Adult content
- Graphic or disturbing imagery
- Harassment and abuse material
- Extremist propaganda and symbolism
- Language and content of a hostile nature

The material is published as evidence. It was not created by us. It is preserved because documenting it serves a legitimate purpose.

BY ACCESSING THIS ARCHIVE YOU ACKNOWLEDGE:
- You are of legal age in your jurisdiction
- You understand the material may be disturbing
- You are accessing it for research, journalistic, or documentation purposes

If you are not prepared for this material, do not open the archive.

If you are a minor, do not access this archive.

Support resources if you encounter content involving the exploitation of minors:
- NCMEC CyberTipline: https://www.cybertip.org
- FBI IC3: https://www.ic3.gov
- Haven Watch Foundation: https://www.havenwatchfoundation.org

— WIC
```

---

## NOTICE

This repository documents an active investigation into UTTP (Utube Troll Police) and its affiliated networks, offshoots, and parent entities.

This is not a call to action. This is not a target list. This is a public, ethically-sourced intelligence archive built from Open Source Intelligence (OSINT) and donated documentation.

Content is public-interest OSINT or donated material; legality and reuse are jurisdiction-dependent.

---

## PURPOSE

WIC assesses UTTP as a decentralised harassment network that has operated across YouTube, Discord, X, and other platforms for years. It has documented/lead links to offshoot groups, aligned networks, and parent entities; the strength of each link varies and is tracked in the claim ledger.

This archive exists to:

- Document the structure of the network and its hierarchy
- Preserve evidence in a permanent, publicly accessible location
- Provide a factual record that can support law enforcement, platform Trust & Safety teams, and independent researchers
- Expose affiliations between UTTP and other extremist or criminal networks

The goal is accountability through documentation. Nothing more.

---

## VERIFICATION ENGINE — OMINIS-OSINT INTEGRATION

The WIC intelligence system now fully integrates **Ominis-OSINT**, the MIT-licensed OSINT tool built by **AnonCatalyst, founder of the WinterGate Intelligence Collective**:

- Ominis-OSINT: <https://github.com/AnonCatalyst/Ominis-OSINT>
- WIC integration: [`18_ENTITY_MONITORING/ominis_validate.py`](18_ENTITY_MONITORING/ominis_validate.py)

The purpose is accuracy. A URL returning HTTP 200 is **not** treated as a valid entity link. It is only a signal to read the page. Ominis page-inspection methods are used to confirm that a finding is actually linked to the entity and to confirm it in more than one way.

### How findings are confirmed

Each candidate is checked against multiple, independent page signals. A published domain must pass at least one **strong** signal, not merely an HTTP response or a name match:

| Signal | What it checks | Strength |
| --- | --- | --- |
| **Page metadata** | The page title, Open Graph title, or description names the entity handle at a word boundary. | Strong |
| **Canonical URL** | The page’s canonical URL or `og:url` points to the entity handle. | Strong |
| **Redirect** | The requested URL redirects to a profile path containing the entity handle instead of a not-found page. | Strong |
| **Structured data** | JSON-LD or structured profile fields contain the exact entity handle. | Strong |
| **Embedded JSON** | Inline JSON fields such as `username`, `handle`, `login`, `screen_name`, `uniqueId`, `vanityChannelUrl`, `canonicalBaseUrl`, or `alternateName` contain the exact handle. | Strong |
| **JSON-LD** | JSON-LD `name`, `alternateName`, `identifier`, `sameAs`, `author`, `publisher`, `url`, or `mainEntityOfPage` contains the handle. | Strong |
| **Microdata** | `itemprop` fields or visible microdata values for name, author, URL, or sameAs contain the handle. | Strong |
| **Author metadata** | `meta author`, `article:author`, `profile:username`, `twitter:creator`, `twitter:site`, or similar author fields contain the handle. | Strong |
| **Author links** | `rel="author"` or `rel="me"` links point to a path containing the handle. | Strong |
| **JavaScript state** | `__NEXT_DATA__`, `__INITIAL_STATE__`, `__APOLLO_STATE__`, or similar state blocks contain the handle. | Strong |
| **JSON API response** | A JSON response contains the handle in an object key, author field, or profile value. | Strong |
| **Entity user activity** | Posts, author fields, profile links, or embedded author JSON on the page reference usernames containing entity-related tokens. | Strong — confirmed handle linkage |
| **Visible body text** | The handle appears in visible profile content, not a footer mention. | Medium — never sufficient alone |
| **Entity relationship terms** | Page text contains entity-specific phrases (for example, “degeneracy police order state,” “order of nine angles,” or “utube troll police”). | Context signal |
| **Exact-token URL/path** | The entity handle appears as a whole token in the URL path or query. | Pre-filter only |
| **HTTP 2xx** | The page is reachable. | Reachability only |
| **Negative / gate signals** | Parked domains, suspended accounts, soft-404 pages, login walls, and search pages do not confirm a link. | Rejection |

### Publication rule

A domain is published only when:

1. the page is reachable;
2. Ominis confirms the entity handle through a **strong** page signal; and
3. the result is stored with its validation basis, for example `ominis-verified (canonical+metadata+json)`.

A verified domain is treated as **either owned by the entity or a domain/platform the entity operates in**. Validation confirms entity handle linkage, not legal ownership. Owned and operated-in domains are both valid intelligence targets.

Signals are recorded individually and weighted. Multiple independent strong signals increase the accuracy score. A single strong signal can publish a domain, but the archive preserves exactly which signals matched so the evidence can be audited.

Body-only matches, no-match pages, errors, and token-only URL matches remain **unverified**. They are moved to the internal `domain_validation_queue.csv` and are **not** published in the domain register, per-entity domain folders, `domains.json`, or the Explore tab. User-provided links are published only after explicit user verification.

### Continuous automated validation

Validation is part of the normal intelligence pipeline, not a manual step:

- Runs automatically on each pipeline pass in small batches (default **40 URLs per pass**).
- Uses concurrency and timeouts to stay polite to public pages.
- Caches results for **7 days** and rechecks stale entries.
- Normalizes every result to a validation basis, signal, HTTP status, and confirmation state.
- Gives equal validation attention to entities with fewer confirmed domains first.

This means a confirmed finding is not just “found once.” It is a page-level trace confirmed by metadata, canonical links, redirects, structured data, embedded JSON, or visible page evidence — and the archive records which method confirmed it.


### Accuracy types and levels

Each verified domain now carries an accuracy score and accuracy type, not just a binary confirmed flag. The score combines:

| Type | What it measures | Contribution |
| --- | --- | --- |
| **Linkage** | Strength and overlap of page signals connecting the entity handle to the domain. | 55% |
| **Corroboration** | Repeat observations, independent sources, and additional handle URLs on the same domain. | 20% |
| **Stability** | Reachable page, canonical URL, redirect behavior, and repeat observation. | 15% |
| **Specificity** | Whether the domain is unique/entity-named or a generic platform profile. | 10% |

Levels are `Corroborated` (85–100), `Confirmed` (72–84), `Linkage-confirmed` (55–71), `Provisional` (45–54), and `User-verified` (explicit user confirmation). Accuracy measures entity handle linkage, not legal ownership. Occurrence counts now reflect exact URL appearances across OSINT, StyxNet profiles, discovered sources, and raw StyxNet exports, and `alternate_urls` preserves additional profile URLs on the same domain.

---

## ARCHIVE NAVIGATION

| Folder | What it contains |
| --- | --- |
| [`00_READ_FIRST/`](00_READ_FIRST/) | Start here, claim ledger, timeline, entity map, data dictionary, manifest. |
| [`01_ARCHIVE_RELEASE/`](01_ARCHIVE_RELEASE/) | 6 GB release notice and download pointer. |
| [`02_CORE_INVESTIGATION/`](02_CORE_INVESTIGATION/) | Historical dossiers, tactics, observations, structured General List v2 and expanded members/groups listings, defenders. |
| [`03_AFFILIATIONS/`](03_AFFILIATIONS/) | Documented/lead affiliations and adjacent networks. |
| [`04_OFFSHOOTS/`](04_OFFSHOOTS/) | DPOS, 11th Street, and successor/splinter material; includes the DPOS deep dive. |
| [`05_PARENT_ENTITIES/`](05_PARENT_ENTITIES/) | Legacy context, including the 09A Cult archive label. |
| [`06_COMMUNITY_NOTES/`](06_COMMUNITY_NOTES/) | Endorsements, petitions, community context. |
| [`07_DONATED_DOCUMENTS/`](07_DONATED_DOCUMENTS/) | Donated notes, links, and supplementary intelligence. |
| [`08_DTAD_2025/`](08_DTAD_2025/) | DTAD 2025 server/user exports. |
| [`09_STYXNET_REPORTS/`](09_STYXNET_REPORTS/) | StyxNet exports, recon reports, and the 2026-11-19 validation layer. |
| [`10_SOURCES/`](10_SOURCES/) | Source indexes and law-enforcement/academic maps. |
| [`11_RESEARCH_EXPANSION/`](11_RESEARCH_EXPANSION/) | 2026 landscape expansion, source ledger, FPE correction, verification queue. |
| [`12_TRACKING/`](12_TRACKING/) | Group-level UTTP tracking board, register, methods, collection plan, INBOX for new notes. |
| [`13_UTTP_764_OVERLAP/`](13_UTTP_764_OVERLAP/) | UTTP/764 profiles, tactic-overlap analysis, and the arm/infiltration/merger assessment. |
| [`14_O9A_764_TRACE/`](14_O9A_764_TRACE/) | Sourced 764→O9A trace, O9A profile, designations, evidence limits, timeline. |
| [`15_VALIDATED_CLAIMS/`](15_VALIDATED_CLAIMS/) | Claims that survived source review, with confidence labels. |
| [`16_VALIDATED_FALSE_CLAIMS/`](16_VALIDATED_FALSE_CLAIMS/) | Quarantined false/superseded claims and approved replacements. |
| [`17_CURRENT_STATE_PACKAGE/`](17_CURRENT_STATE_PACKAGE/) | Short current-state assessment and platform/authority handoff package. |
| [`18_ENTITY_MONITORING/`](18_ENTITY_MONITORING/) | All monitored entities, tracking links, validation, passive OSINT, and automated pipeline. |
| [`19_ENTITY_INTEL_PUBLISH/`](19_ENTITY_INTEL_PUBLISH/) | GitHub mirror: one organized folder per entity, updated periodically. |
| [`22_ENTITY_DOMAINS/`](22_ENTITY_DOMAINS/) | Verified domains by entity, confirmed through Ominis page-level validation. Unverified leads remain internal and are not published. |

No original file was deleted in the 2026-11-19 pass. See
[`00_READ_FIRST/PATH_MAP.md`](00_READ_FIRST/PATH_MAP.md) for old → new paths and
[`00_READ_FIRST/MANIFEST.csv`](00_READ_FIRST/MANIFEST.csv) for file hashes.

---

## DOCUMENTATION STANDARDS

Every entry in this archive is held to the following standards:

- **Verifiable claims only** — every assertion must have a linked, publicly accessible source
- **No unverified accusations** — allegations are labeled "alleged" unless corroborated by evidence or acknowledgment
- **No new private individuals** — this pass adds group-level analysis; historical captures may contain public-facing handles/IDs and are not an invitation to contact or expose anyone
- **Evidence with timestamps** — screenshots include capture dates and archived links where possible
- **Separation of verified and unverified** — clear distinction between "Verified" and "Alleged" sections
- **No doxing** — no home addresses, employers, family details, or private identifiers

If a claim cannot meet these standards, it does not belong in this archive.

---

## SCOPE

The investigation covers:

- UTTP core identity and history
- Known offshoots and successor groups
- Affiliated networks and aligned actors
- Parent entities and ideological predecessors
- Donated documentation from independent sources
- Historical records and timeline reconstruction

The scope is intentionally narrow. This is not a general-purpose repository for unrelated groups.

---

## EVIDENCE HANDLING

All sources undergo manual review by WIC staff before publication.

Restricted content, where it exists, is subject to WIC's data handling policy. Public content is intended to be:

- Open source or donated with provenance
- Lawfully obtainable
- Relevant to the investigation
- Free of *newly added* private identifiers

Historical captures may contain public-facing handles or IDs. Their presence is not consent to contact, expose, or target anyone.

WIC does not intentionally host illegal content or publish hacked material. No newly added private data is exposed; historical captures may contain public-facing identifiers.

---

## REPORTING CRIMINAL ACTIVITY

If you have evidence of criminal activity — including exploitation of minors, extortion, or threats of violence — report it to the appropriate authorities. This repository is not a substitute for law enforcement.

**Recommended reporting channels:**

- **NCMEC CyberTipline** — https://www.cybertip.org
- **FBI IC3** — https://www.ic3.gov
- **Haven Watch Foundation** — https://www.havenwatchfoundation.org ``Havenwatch Foundation converts scattered reports of online child exploitation into clear, evidence-based reporting pathways that support lawful intervention.``
- **Platform Trust & Safety teams** — YouTube, Discord, X, and others maintain abuse reporting systems
- **Local law enforcement** — where the activity is jurisdictionally relevant

WIC supports the work of law enforcement. This archive exists to make their job easier, not to replace it.

---

## ACCURACY AND SOURCE SEPARATION

- **WIC analysis** is labelled as WIC analysis.
- **Community documentation** (wikis, directories, donated notes) is a lead, not
  a court finding.
- **Independent sources** (government, law enforcement, academic, journalism) are
  linked in `11_RESEARCH_EXPANSION/SOURCE_LEDGER_2026.md`.
- **Allegations** are labelled `alleged`/single-source where not corroborated.
- **Outdated wording** (including “10 GB total / 4 GB remaining” and “UTTP is a
  terrorist entity”) is corrected in `00_READ_FIRST/CLAIM_LEDGER.md`; old files
  are preserved for provenance, not reprinted as current fact.
- **No private data is added by this archive pass.** Historical identifiers in
  old captures are not an invitation to contact or expose anyone.

---

## CONTRIBUTIONS

Donated documentation is accepted on a case-by-case basis. Submissions must meet the documentation standards above. Sources are reviewed manually before any content is published.

Contributors are not asked to take risks. No one is asked to infiltrate, entrap, or engage with targets. This is an intelligence archive, not an infiltration operation.

---

## LEGAL

To the best of WIC's knowledge, content in this repository is:

- Open Source Intelligence (OSINT), donated documentation, or WIC analysis
- Publicly accessible or donated with provenance at the time of collection
- Documented for research, journalistic, and accountability purposes

Some material is graphic or NSFW; read the content warning. “Legal” is jurisdiction-dependent; do not assume reuse is permitted.

WIC does not intentionally publish material obtained through unauthorised access, hacking, or breach of confidentiality. If you believe a file is present in error, open an issue for review.

WIC does not publish unverified claims against private individuals. Any individual who believes content in this archive is inaccurate may contact WIC directly for review.

---

## MISSION STATEMENT

UTTP has operated with impunity for years because no one with the tools, discipline, and legal standing has systematically documented their network. This archive changes that.

The hunt is documented. The evidence is preserved. The record is public.

**Accountability is not a threat. It is a consequence.**

---

*WinterGate Intelligence Collective*
*J1L — Justice, Intelligence, Love*
*The First Truth serves no master.*
