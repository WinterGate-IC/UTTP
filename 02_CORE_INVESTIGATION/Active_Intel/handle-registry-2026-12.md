# Handle Registry — 2026-12

**Archive:** WinterGate-IC/UTTP
**Classification:** Public OSINT Documentation
**Type:** Living index — updated on new disclosures
**Last Updated:** 2026-12-08
**Source of Record:** `UTTP/02_CORE_INVESTIGATION/Historical/11th Street/WIC-UTTP-IR-2026-12-08_Handles_and_Internal_Fractures.md`

---

## Purpose

This is a **living registry**, not a historical record. It indexes handles, aliases, contact vectors, and operator identifications as they become known, and points back to the immutable historical documents that first recorded them.

When a handle is suspended, renamed, or abandoned, this registry is updated. The historical entry it references is **never** edited.

---

## Status Legend

| Code | Meaning |
|---|---|
| `ACTIVE` | Posting as of last verification |
| `DORMANT` | No activity observed in 30+ days |
| `SUSPENDED` | Account confirmed removed by platform |
| `RENAMED` | Account exists under a new handle |
| `UNKNOWN` | Status not verified |
| `SELF-ID` | Identity established by the account's own public statements |

---

## Core Handle Registry

| Handle | Display Name | Affiliation | Role | Status | First Recorded |
|---|---|---|---|---|---|
| `@UTTParchive` | UTTP Manager Heel Boss AgentJT | UTTP | Management layer | `ACTIVE` | 2026-12-08 |
| `@UTTPOFFICERCG` | UTTP OFFICER CG | UTTP | Officer persona | `ACTIVE` | 2026-11-13 |
| `@UTTPNewsCenter` | UTUBETROLLPOLICE KREEKISTRASH | UTTP | News / promo | `ACTIVE` | 2026-10-12 |
| `@PaperPoliceDept` | FESTIVE Paper County Police Department | UTTP | Authority cosplay | `UNKNOWN` | 2026-12-08 |
| `@OfficerStomf83` | Officer Kit | UTTP | Officer persona | `UNKNOWN` | 2026-12-08 |
| `@PhonkGQD` | Captain Phonk | 11th Street | Phonk faction lead | `UNKNOWN` | 2026-12-08 |
| `@Phonkest` | Unhinged Ultra-Reactionaryan Trvecel | 11th Street | Phonk faction | `UNKNOWN` | 2026-12-08 |
| `@SHIEEEEEETMAYNE` | TOMAS IS SISSIFIED | Former DPOS | Self-ID "kos" | `ACTIVE` | 2026-12-07 |
| `@leheckinphonk` | le heck | Former DPOS / 11th St | Self-ID "kos" | `ACTIVE` | 2026-12-06 |
| `@sexyrabbihindu` | Boi | 11th Street / DPOS | Claimant | `ACTIVE` | 2026-12-06 |
| `@tomaslost` | tomasLOST | DPOS | Subject of allegations | `UNKNOWN` | 2026-12-08 |
| `@DEATH_TO_TOMAS` | Tomas Lee Cooper | Anti-Tomas | Dedicated opposition | `UNKNOWN` | 2026-11-27 |
| `@Nifgertvdm` | Nifger | Shock / burner | — | `UNKNOWN` | 2026-12-08 |
| `@SAAARIAMRDBN` | (obfuscated) | Shock / burner | — | `UNKNOWN` | 2026-12-08 |
| `@VideoGameCan` | SuperBased12 | Ideological | Not UTTP-branded | `UNKNOWN` | 2026-11-15 |
| `@yaroslav23902` | GasMask | Ideological | Not UTTP-branded | `UNKNOWN` | 2026-11-15 |
| `@BlickyLeakz` | (unresolved) | Intermediary | Reply-chain participant | `UNKNOWN` | 2026-11-13 |
| `@sucks_preston` | (addressed as "rudro") | Unknown | Referenced by UTTP mgmt | `UNKNOWN` | 2026-11-30 |

---

## Named Operators (Claimed)

These names appear in public posts. They are **recorded as claims**. This archive does not confirm or deny identity.

| Name | Claimed Role | Claimed By | Confidence |
|---|---|---|---|
| "kuo" | Long-running operator of 11th Street | `@leheckinphonk`, `@UTTParchive` (indirectly) | `UNVERIFIED` |
| "Ordzi" | UTTP news/promo account operator | `@UTTPNewsCenter` (self-ID) | `SELF-ID` |
| "kos" | Former DPOS member | `@SHIEEEEEETMAYNE`, `@leheckinphonk` | `SELF-ID` |
| "Nathaniel" | WIC operator | `@UTTParchive`, `@SHIEEEEEETMAYNE` | `CLAIMED` |
| "rudro" | Unknown | `@UTTParchive` (address) | `CLAIMED` |
| "tomas" | DPOS-associated | Multiple accounts | `CONTESTED` |
| "AgentJT" | UTTP management | `@UTTParchive` (display name) | `SELF-ID` |

---

## Alias Chains

| Handle | Disclosed Aliases | Source |
|---|---|---|
| `@SHIEEEEEETMAYNE` | "kos", "sanguinius", "barbatos" | Self-disclosed 2026-12-07 |
| `@leheckinphonk` | "kos" | Self-disclosed 2026-12-06 |
| `@UTTPNewsCenter` | "Ordzi" | Self-disclosed 2026-10-12 |

**Note:** Two separate accounts (`@SHIEEEEEETMAYNE` and `@leheckinphonk`) both claim the alias "kos." This is an unresolved contradiction and is flagged for review.

---

## Contact Vectors Disclosed

These were voluntarily posted in public.

| Vector | Type | Disclosed By | Date |
|---|---|---|---|
| `discord.gg/utube` | Discord server invite | `@UTTPOFFICERCG` | 2026-11-13 |
| `razoisagreatname` | Discord handle | `@SHIEEEEEETMAYNE` | 2026-12-07 |

---

## Structural Notes

- **UTTP** presents a three-tier command structure: management → officer → authority-cosplay, with a news/promo layer alongside.
- **11th Street** is identified as a separate faction with its own lead ("kuo"). It is publicly feuding with UTTP and DPOS.
- **DPOS** is a third faction, described by defectors as internally disliked ("kuo always hated tomas").
- The network is **in open internal conflict** as of 2026-12-08. Defections and accusations are being posted publicly by members against each other.

---

## Cross-References

| Document | Path |
|---|---|
| Dec 8 handle disclosure + fractures | `Historical/11th Street/WIC-UTTP-IR-2026-12-08_Handles_and_Internal_Fractures.md` |
| Prior UTTP archive entries | `Historical/2026/` |
| DPOS / 11th Street entries | `Historical/11th Street/` |

---

## Update Protocol

1. New handles are added with `UNKNOWN` status and a first-recorded date.
2. Status is verified on a rolling basis; `ACTIVE` requires observed posting within 30 days.
3. Renamed handles are logged as `RENAMED` with the new handle in a sub-row — the old handle is never deleted.
4. Suspended handles remain listed. Deletion would erase the record.
5. Any new historical event generates a new immutable report in `Historical/`, and this registry adds a cross-reference.

---

## Caveats

- Statuses reflect observed public activity, not confirmed account ownership.
- Named operators are recorded as claims and remain `UNVERIFIED` unless self-disclosed.
- The "kos" alias is claimed by two accounts; this contradiction is unresolved.
- Handles may reappear under new names; the registry tracks forward but does not predict.

---

*Registry is living. Historical documents are immutable. When they disagree, the historical document is the source of record.*
