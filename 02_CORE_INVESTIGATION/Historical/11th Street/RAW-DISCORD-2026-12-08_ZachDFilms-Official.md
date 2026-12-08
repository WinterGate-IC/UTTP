# RAW INTEL — DISCORD SERVER ACQUISITION (ZACHDFILMS OFFICIAL)

**Archive:** WinterGate-IC/UTTP
**Path:** `UTTP/02_CORE_INVESTIGATION/Historical/11th Street/RAW-DISCORD-2026-12-08_ZachDFilms-Official.md`
**Classification:** Public OSINT Documentation — RAW CAPTURE
**Date Captured:** 2026-12-08
**Source:** Openly accessible channels within the server
**Status:** Raw intel — not yet fully analyzed

---

## 0. CAPTURE NOTES

- All content below was visible to any member of the server.
- Screenshots were preserved of the channels cited.
- Server ID and member user IDs are public identifiers available to any server member.
- No private channels, DMs, or non-member data were accessed.
- Content is reproduced as-is, including typos and encoding artifacts.
- This is a **raw** document. Analysis is preliminary.

---

## 1. SERVER IDENTIFICATION

| Field | Value |
|---|---|
| **Server Name** | ZachDFilms Official |
| **Server ID** | `1574647409617670146` |
| **Observed Purpose** | UTTP coordination, officer verification, channel promotion |
| **Primary Coordination Channel** | `#general` (UTTP General Kqlls) |
| **Notable Bots** | `U-TRON 1 #5326` — ID `1574076862861414580` |

---

## 2. MEMBER REGISTRY (AS OBSERVED)

| Display Name | Username | User ID | Notes |
|---|---|---|---|
| UTTP General Kqlls | (not captured) | `3432454542534434325435431` | Malformed/placeholder ID — verify |
| Evita Amenzi | `grimsbyspammer` | `1575814934128762973` | Linked to Klasky Csupo / Robosplaat cluster |
| ThyGreatestEpikface2026 | `spawnmaxxin` | `1575814934128762973` | **Duplicate UID with above — flag** |
| UTubeMoralityPolice | `thanksteamforever` | `1577730496065044505` | UTTP-branded handle |
| biwis | `lilifub` | `1574841966498414764` | — |
| Higgyfarms Summertime | `clickteamfusionslut` | `1466503909609705472` | Clickteam fusion cluster |
| Lolbabz | `tungtvngsahur67` | `1575965059195211801` | — |
| ROOSTERZ | `roosterzilla` | `1571362868815724615` | — |
| StrongCsupoAlly2011 | `headlesssplaat` | `1571362868815724615` | **Duplicate UID — flag** |
| droxylite | `detaintrolls` | `1577733319884406897` | — |
| Asnyras | `archerp_eak869` | (not captured) | — |
| Assnura | `tpdrefuge` | `1576947211303002188` | — |
| AZRAHELL | `fagcord88` | (not captured) | Also associated `voidfarms.st`, USER ЁЯЦдЁЯТв |
| sparkling_wolf_46853 | (not captured) | (not captured) | Promotes `@officerkqlls` YouTube |
| UTTP Captain Peter Knetter | (not captured) | (not captured) | Officer persona — UTTP command layer |
| DetectiveBanBan | (not captured) | (not captured) | Frequent poster |
| RevengeOfBanbanHD | (not captured) | (not captured) | "Zack's Paradise" greeter |
| OfficerOfRadQueer | (not captured) | (not captured) | Posted server rules |
| Keemstar | (not captured) | (not captured) | Impersonation of public figure |
| Unverified | (tag reference) | (not captured) | `@™Unverified™` — repeatedly tagged |

**Standalone UIDs with no associated display name:**
- `1574144743259250758`
- `1567866772592398338`
- `1561115684962836657` (appears twice — possible duplicate)

---

## 3. ANOMALIES FLAGGED FOR REVIEW

| Anomaly | Detail |
|---|---|
| **Duplicate UID** | `1575814934128762973` attributed to both Evita Amenzi and ThyGreatestEpikface2026 |
| **Duplicate UID** | `1571362868815724615` attributed to both ROOSTERZ and StrongCsupoAlly2011 |
| **Malformed UID** | `3432454542534434325435431` exceeds valid Discord snowflake length — transcription error |
| **Duplicate UID (unassigned)** | `1561115684962836657` appears in two separate entries |
| **Orphan UIDs** | Three UIDs captured without matching display names |

**Interpretation:** Either the capture contains transcription artifacts, or the same accounts are operating under multiple display names. Both possibilities are notable. The latter would indicate identity cycling within the server.

---

## 4. CRITICAL FINDING — UTTP VERIFICATION INSTRUCTIONS

**Channel:** `#general`
**Author:** `UTTP General Kqlls`
**Timestamp:** 11/25/26, 6:11 PM

This is the single most significant artifact in the capture. It documents the network's **recruitment and account-creation pipeline.**

### Reproduced Text

```
UTUBETROLLPOLICE VERIFICATION INSTRUCTIONS

FIRST CREATE A OFFICER USING TEMPLATES BELOW. BE CREATIVE, DO NOT COPY
THE SAME THING PEOPLE HAVE ALREADY MADE MANY TIMES.

AFTER THIS https://www.youtube.com/channel_switcher GO TO THIS PAGE
(ONLY ON BROWSER IF ON MOBILE) AND TAP "CREATE A CHANNEL" AND CREATE A
CHANNEL USING THAT EXACT PAGE. AFTER MAKING AS MANY ACCOUNTS AS POSSIBLE
GO TO https://myaccount.google.com/brandaccounts (MAKE SURE YOU ARE ON
THE RIGHT ACCOUNT), CLICK ON THE ACCOUNTS YOU MADE, GO TO "MANAGE
PERMISSIONS" AND SET chormanelena710@gmail.com AS OWNER. (NOT MANAGER
OWNER ALWAYS SET OWNER) (IF YOU DO NOT SEE THIS BUTTON IT MEANS YOU ARE
DOING THIS WRONG. YOU MUST CREATE A NEW CHANNEL USING
youtube.com/channel_switcher.) SET MY EMAIL (chormanelena710@gmail.com)
AS "OWNER" (NOT MANAGER), CLICK INVITE AND CLICK DONE. IF IT DOES NOT
LET YOU VERIFY YOURSELF THEN LOG IN YOUR ACCOUNT ON YOUR PHONE AND IT
SHOULD WORK (YOU CAN ONLY OPEN myaccount.google.com/brandaccounts
ON A BROWSER, IF YOU DO THIS WITH A TEMP NUMBER OR GIVE IT TO ME
THROUGH STUDIO YOU ARE DOING THIS WRONG
```

### Analysis

**This is a documented mass-account-farming operation.**

| Element | Significance |
|---|---|
| **"Create as many accounts as possible"** | Explicit instruction to scale account creation |
| **`youtube.com/channel_switcher` requirement** | Specific technical path to create Brand Accounts tied to a parent Google account |
| **`myaccount.google.com/brandaccounts`** | Google's Brand Account management console — used to grant control |
| **Set `chormanelena710@gmail.com` as OWNER** | **Central control point.** All created channels are transferred to one email |
| **"NOT MANAGER OWNER ALWAYS SET OWNER"** | Deliberate, repeated insistence — ownership grants full control, deletion rights, and transfer ability |
| **"Use a browser, not a temp number"** | Instruction designed to avoid identity verification and phone-number tracing |
| **"Templates below"** | Implies standardized officer persona templates exist |

**Why this matters:**

1. **Consolidated control.** One Gmail address (`chormanelena710@gmail.com`) is the designated owner of every channel produced by this pipeline. That email is a **single point of control** for a distributed network of YouTube accounts.

2. **Attribution vector.** Unlike the burner accounts themselves, the owner email is a persistent identifier. It is the strongest attribution lead in the entire capture.

3. **Platform violation.** Mass creation of Brand Accounts and transferring ownership to a single external email is a clear violation of YouTube/Google Terms of Service and is directly relevant to platform abuse reporting.

4. **Scale indicator.** The instruction to create "as many accounts as possible" confirms the network is designed for volume, not individual operation.

**RECOMMENDATION:** The Gmail address should be included in any platform abuse report submitted to Google/YouTube. It is the control node for the officer-account pipeline.

---

## 5. TEXT CAPTURES — CHRONOLOGICAL

### 11/24/26, 1:56 AM — `RevengeOfBanbanHD`
> "Welcome Everyone To Zack's Paradise.. Enjoy Your Stay…"

### 11/25/26, 6:11 PM — `UTTP General Kqlls`
> UTTP verification instructions (see Section 4)

### 11/28/26, 12:08 AM — `DetectiveBanBan`
> "WHAT DO YOU GUYS THINK DID I TAKE A MASSIVE L ON THIS OR WAS IT A BIG W? @™Unverified™"
> [Image]
> "ITS GONNA GAIN VALUE"

### 11/29/26, 11:08 PM — `DetectiveBanBan`
> "WHO WANTS TO PLAY DANDYS WORLD WITH ME IM VERY GOOD AT THE GAME AND I CAN GET TO FLOOR 1000 IN ONE SITTING @™Unverified™"
> [Image]

### 12/2/26, 1:25 PM — `DetectiveBanBan`
> "ALMOST ONE YEAR AGO MY ROBLOX ACCOUNT GOT BANNED I LOST HEADLESS KORBLOX AND ALL MY BRAINROTS IN SAB.. HOPEFULLY I DONT GET BANNED AGAIN!! @™Unverified™"
> [Image]

### 12/4/26, 8:28 PM — `UTTP General Kqlls`
> "@everyone"
> [Image]

### 12/6/26, 6:19 PM — `UTTP Captain Peter Knetter`
> "@everyone KEEP IT GOING"

### Yesterday, 11:02 AM — `sparkling_wolf_46853`
> "@everyone SUCRIBES MY CHANNELS MY OTHER ONE GET REMOVE😭😢 https://youtube.com/@officerkqlls"
> [YouTube embed: "UTTP General Kqlls [OFFICIAL]"]

### 12:04 AM — `OfficerOfRadQueer`
> "Ok Rule 1 No Being Npc
> 2 rule no beg for image perm
> 3 rule no disrespecting me"

### 1:12 AM — `DetectiveBanBan`
> "📍Dhaka, Bangladesh"

### 9:36 AM — `Keemstar`
> "@everyone etika deserved it"

---

## 6. OBSERVATIONS ON CONTENT

### 6.1 Officer Persona System Is Active
Multiple accounts operate under "officer" branding: `UTTP General Kqlls`, `UTTP Captain Peter Knetter`, `OfficerOfRadQueer`, `UTubeMoralityPolice`. The verification instructions confirm this is a **structured persona system**, not organic naming.

### 6.2 The @everyone Ping Pattern
`UTTP General Kqlls`, `UTTP Captain Peter Knetter`, `sparkling_wolf_46853`, and `Keemstar` all used `@everyone` to broadcast. This is command-layer behavior — only trusted accounts broadcast to the whole server.

### 6.3 Geolocation Disclosure
`DetectiveBanBan` posted "📍Dhaka, Bangladesh" — a self-disclosed location indicator. Recorded as posted; not verified.

### 6.4 Platform Enforcement Pressure
`sparkling_wolf_46853`: *"MY OTHER ONE GET REMOVE"* — an account removal was observed by a member. This corroborates that platform enforcement is having an effect on the network.

### 6.5 Impersonation of Public Figures
A member operating as `Keemstar` (a real internet personality) posted "@everyone etika deserved it" — referencing the late streamer Etika. This is both impersonation and deliberate provocation.

### 6.6 Internal Rule-Setting
`OfficerOfRadQueer` posted server rules, indicating that authority within the server is asserted by individual "officers" rather than a formal structure. Rule 3 — "no disrespecting me" — is persona-centric, not network-centric.

### 6.7 Age Signal
`DetectiveBanBan` references Roblox account bans, "brainrots," and Dandy's World — content strongly associated with younger users. This is relevant context for any safeguarding assessment.

---

## 7. EXTERNAL INFRASTRUCTURE REFERENCED

| Indicator | Type | Source |
|---|---|---|
| `chormanelena710@gmail.com` | **Google account — OWNER of network channels** | `UTTP General Kqlls` |
| `youtube.com/@officerkqlls` | YouTube channel | `sparkling_wolf_46853` |
| `voidfarms.st` | Domain | `AZRAHELL` |
| `U-TRON 1 #5326` | Discord bot, ID `1574076862861414580` | Server member list |
| `youtube.com/channel_switcher` | Tool referenced in method | `UTTP General Kqlls` |
| `myaccount.google.com/brandaccounts` | Tool referenced in method | `UTTP General Kqlls` |

---

## 8. ACTION ITEMS

| # | Action | Priority |
|---|---|---|
| 1 | Add all captured UIDs to the handle registry with first-recorded date 2026-12-08 | High |
| 2 | Verify duplicate UIDs — confirm transcription error vs. identity cycling | High |
| 3 | Resolve three orphan UIDs to display names | Medium |
| 4 | Preserve `chormanelena710@gmail.com` as primary attribution lead for platform abuse reporting | **Critical** |
| 5 | Submit abuse report to Google/YouTube citing mass Brand Account creation and ownership transfer | High |
| 6 | Cross-reference captured UIDs against existing archive entries (UTTP, 11th Street, DPOS) | High |
| 7 | Log `voidfarms.st` for domain reconnaissance | Medium |
| 8 | Log `U-TRON 1` bot ID for infrastructure mapping | Medium |
| 9 | Correlate `UTTP Captain Peter Knetter` and `UTTP General Kqlls` with command-layer entries in the Dec 8 incident report | High |

---

## 9. CAVEATS

- Display names and usernames are as displayed at capture time and may have changed.
- User IDs are transcribed from the capture and may contain errors — the malformed entry confirms transcription risk.
- No content from private channels, DMs, or restricted areas is included.
- The Gmail address is recorded as it appeared in a public server channel. It is documented, not contacted.
- Allegations and claims by members are recorded as posted, not verified.
- This is a raw capture. Analytical conclusions are preliminary and should be revisited.

---

*Raw capture preserved. Cross-reference against `WIC-UTTP-IR-2026-12-08_Handles_and_Internal_Fractures.md` and merge into the handle registry on review.*
