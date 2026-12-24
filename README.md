# crx_5mfr (FiveM First Response) v1.0.0

<img width="1344" height="756" alt="5MFR_Banner" src="https://github.com/user-attachments/assets/991879ad-e8dc-448d-8f6c-fcf4755b0fbd" />

**`crx_5mfr`** is a comprehensive, multiplayer **Law Enforcement First Response Framework** built natively for FiveM. Designed from the ground up to rival **LSPDFR**, **Emergency Response Simulator (ERS)**, and **FivePD**, `crx_5mfr` delivers synchronized AI callouts, intelligent traffic stops, persistent ped dialogue, forensic field tests, high-speed pursuits, third-eye suspect interactions, AI police/SWAT/military/EMS/fire backup, prisoner transport, coroner body recovery, a self-contained NPC booking & jailing system, multi-language support, and a persistent **Officer Career Leaderboard**—all running natively on **OneSync Infinity**.

---

## 🚨 Why crx_5mfr?

<img width="1024" height="1024" alt="5MFR_Logo" src="https://github.com/user-attachments/assets/96b07674-7c18-46fa-bd28-dbd2b1b88ea2" />

Unlike single-player mods or bloated multi-script setups that desync in multiplayer, **`crx_5mfr`** is built with **auto-detected native bridges** across **QBox (`qbx_core`)**, **QBCore (`qb-core`)**, and **ESX (`es_extended`)**. Every AI suspect, vehicle, traffic stop, dialogue answer, forensic test, pursuit, and callout scene is networked cleanly across connected officers so you can patrol solo or back up fellow deputies without external dispatch or prison dependencies.

- **Universal Framework & Target Support**: Auto-detects **QBox (`qbx_core`)**, **QBCore (`qb-core`)**, **ESX (`es_extended`)**, or **Standalone**, alongside **`ox_target`**, **`qb-target`**, **`q-target`**, and a built-in `[E]` zone fallback.
- **Native Dispatch, MDT & Notification Integrations**: Plug-and-play support for **`ps-dispatch`**, **`cd_dispatch`**, and **`qs-dispatch`** (with automatic `ox_lib` fallback), automatic citation & booking report logging to **`ps-mdt`**, **`wasabi_mdt`**, **`ND_MDT`**, **`lb-tablet`**, and **`tk_mdt`**, and multi-notification support for **`ox_lib`**, **`qb-core`**, **`wasabi_notify`**, **`okokNotify`**, and **`t-notify`**.
- **Target-First Immersion**: Natural third-eye interactions with pulled-over drivers, stopped pedestrians, stranded motorists, cuffed suspects, booking desks, AI backup officers, wall-mounted explosive devices, and deceased NPCs.
- **Self-Contained Custody, Backup, EMS & Fire Loops**: Includes its own **LiveScan NPC Booking & Jailing** stations, **AI Police / SWAT / Military Backup**, **AI Prisoner Transport**, **AI EMS Paramedic Healing & CPR**, **Coroner Ambulance Body Recovery**, and **LSFD Fire Engine Support**.
- **Multi-Language Ready (`locales/`)**: Ships with built-in translations for **English (`en`)**, **Spanish (`es`)**, **French (`fr`)**, **German (`de`)**, **Portuguese (`pt`)**, and **Italian (`it`)**.

---

## ✨ Complete Feature Breakdown

### 💬 Persistent Ped Dialogue, Residency Checks & Forensic Field Tests
- **Interactive Questioning Menus**: Third-eye stopped pedestrians, traffic stop drivers, stranded motorists, witnesses, or callout suspects to open `ox_lib` dialogue menus tailored to the active scenario.
- **Locked-In Answers & Multiplayer Sync**: Once you ask a suspect a question or run a test, their answer/result stays permanent and syncs to every officer on scene—never rerolling or changing mid-stop.
- **Los Santos Citizenship / Residency Verification**: Check whether a pedestrian or driver is a registered citizen of Los Santos or undocumented—discovering an undocumented ped automatically promotes your active status to a **`10-29I` Undocumented Residency** callout so other units can attach.
- **Roadside Forensic Testing & Searches**:
  - Administer **Breathalyzer (BAC)** tests, **Oral Narcotics Swabs**, and **Gunshot Residue (GSR)** tests.
  - Conduct **Pat-Down / Frisk** searches on pedestrians and request **Vehicle Search Consent** from drivers (or search without consent once handcuffed).
  - Issue **Preset Penal Code Citations** or write **Custom Fines** on the spot.

### 🛑 Intelligent Traffic Stops, Traffic Control & Pursuits
- **Realistic Shoulder Pullovers & Lead-Me Mode**: Pull behind any AI vehicle and press **`Left Shift`** to initiate a traffic stop. Motorists pull over to the right shoulder, or press **`[E]`** in your cruiser to activate **Lead-Me Follow Mode** so they follow you to a safer location.
- **50-Meter Perimeter Traffic Control (`/stoptraffic`)**: Toggle halting all civilian traffic within a **50-meter radius** around your position with a live red radius circle displayed on your map and minimap.
- **Gunpoint Surrender & Tackling**: Hold a firearm or stun gun on a suspect for 5–10 seconds to force them onto their knees in surrender, or sprint and press **`Left Alt`** to tackle fleeing suspects.
- **Auto-Promoted Pursuit Callouts**: Whenever a traffic stop escalates into a pursuit, your status automatically converts into an active **`10-80` Pursuit Callout** so other officers can attach via `[Y]`, their dispatch respond button, or `/activecalls`.

### 📋 22 Dynamic AI Callouts & Multi-Unit Dispatch (`/5mfr`)
- **10-31D Narcotics Distribution Taco Van**: Intercept an armed dealer in a Taco Van, neutralize him, and deliver the van to MRPD while surviving a 3-car (1 SUV + 2 sedans) SMG cartel ambush.
- **10-15T High-Risk Prisoner Transport**: Take custody of a pre-cuffed inmate from an officer at the rear of MRPD and transport him safely to Bolingbroke Penitentiary while surviving a 2-car (4 SMG gunmen each) ambush once 50m away from the station.
- **10-32B Bomb Squad Site**: Fight past 7 AR-armed guards and disarm 3 wall-mounted explosive devices via Third-Eye skill checks (3 attempts each) before the 3-minute countdown triggers a massive detonation.
- **10-13CI Protect Confidential Informant**: Rescue an armored, machine-pistol-armed CI taking cover from 8 gang members.
- **10-50B Motorist Assist — Broken-Down Vehicle**: Assist a stranded motorist on the shoulder, question them about what happened, and dispatch a flatbed tow truck to clear the car (followed by a taxi pickup 1 minute later).
- **10-29I Undocumented Residency Report**: Locate, question, and detain undocumented individuals walking in the area.
- **Plus 16 Classic Patrol & Tactical Calls**: Warrant for Arrest (`10-29`), High-Speed Pursuit (`10-80`), Officer Requesting Traffic Stop Backup (`10-11B`), 24/7 Store Robbery (`10-31A`), Disorderly Conduct (`10-15`), Police Impersonator (`10-35`), Homicide (`10-31M`), Car Crash Road-Rage Brawl (`10-50`), Domestic Disturbance (`10-16`), Arsonist (`10-70`), Grand Theft Auto (`10-60`), House Robbery (`10-31B`), Armored Stockade Robbery (`10-90`), 10-13 Police Shootout (`10-13`), 4v4 Gang Shootout (`10-71`), DUI Driver (`10-55`), and Narcotics Driver (`10-55D`).

### 🚓 AI Police, SWAT, Military, EMS & Fire Backup
- **County-Matched AI Police (`/backup`)**: Dispatches LSPD in Los Santos County or LSSD in Blaine County (plus `/backup swat` & `/backup military`). Units respond Code 3, exit on foot to follow/defend you, use less-lethal Tasers/nightsticks unless fired upon with guns, and stand down immediately once a suspect is cuffed.
- **AI EMS Paramedic & Coroner Support (`/backup ems`)**: Dispatches an ambulance with paramedics who treat injured players and NPC cops, perform CPR on downed peds (reviving non-fatal injuries), and automatically dispatch a Coroner transport unit for fatal wounds.
- **LSFD Fire Engine Support (`/backup fire`)**: Dispatches an LSFD fire engine with firefighters who extinguish active fires and burning vehicles within 45m before clearing the scene.
- **Smart AI Prisoner Transport**: Third-eye any cuffed suspect to call prisoner transport—nearby backup units within 45m convert automatically and transport up to **2 cuffed suspects within 20m**.

### 🔒 Built-In LiveScan NPC Booking & Jailing System
- **5 Station Booking Desks**: Process cuffed NPCs at MRPD, Davis Sheriff, Alta PD, Sandy Shores Sheriff, or Paleto Bay Sheriff.
- **Fingerprinting & Penal Code**: Scan fingerprints, review saved BAC/Drug/GSR lab results, stack preset or custom charges, add arrest notes, and jail the suspect for payouts, MDT report logging, and career stats.

### 🏆 Officer Career Leaderboard (`/leaderboard`)
- **Live Server-Wide Rankings**: Type `/leaderboard` anytime to open an `ox_lib` leaderboard showcasing top officers ranked by career points.
- **Persistent MySQL Career Stats (`oxmysql`)**: Tracks **Callouts Completed**, **Arrests Made**, **Pursuits Ended**, **Citations Issued**, and **Traffic Stops** per character across restarts.

---

## 📦 Dependencies & Supported Integrations

### Required
- **OneSync Infinity** *(enabled in `txAdmin` / `server.cfg`)*
- **[`oxmysql`](https://github.com/overextended/oxmysql)** *(persistent `/leaderboard` career tracking)*
- **[`ox_lib`](https://github.com/overextended/ox)** *(context menus, skill checks, dialogs, textUI & keybinds)*

### Supported Frameworks *(Auto-Detected)*
- **[`qbx_core`](https://github.com/Qbox-project/qbx_core)** *(QBox)*
- **[`qb-core`](https://github.com/qbcore-fivem/qb-core)** *(QBCore)*
- **[`es_extended`](https://github.com/mitlight/es_extended)** *(ESX)*
- **Standalone**

### Supported Target, Dispatch, MDT & Notification Scripts *(Optional / Auto-Detected)*
- **Target Systems**: `ox_target`, `qb-target`, `q-target`, or built-in `[E]` fallback
- **Dispatch Systems**: Built-in / `ox_lib` (`'none'`), `ps-dispatch`, `cd_dispatch`, `qs-dispatch`
- **MDT / Tablets**: `ps-mdt`, `wasabi_mdt`, `ND_MDT`, `lb-tablet`, `tk_mdt`
- **Notifications**: `ox_lib`, `qb-core` / `qbx_core`, `wasabi_notify`, `okokNotify`, `t-notify`

---

## 🛠️ Installation

See **`installation.txt`** for full step-by-step instructions:

1. Place **`crx_5mfr`** inside your server's `resources` directory.
2. Import `sql/crx_5mfr_stats.sql` into your database *(also auto-created on startup via `oxmysql`)*.
3. Open `config.lua` and configure `Config.Locale`, `Config.Framework`, `Config.Target`, `Config.Notify`, `Config.Dispatch`, `Config.MDT`, and `Config.PoliceJobs`.
4. Add `crx_5mfr` to your `server.cfg` after its dependencies:

```cfg
ensure oxmysql
ensure qb-core      # (or qbx_core / es_extended)
ensure ox_lib
ensure ox_target    # (or qb-target / q-target)
ensure crx_5mfr
```

---

## ⌨️ Commands & Controls

| Action | Key / Command | Who Can Use It | Description |
| :--- | :--- | :--- | :--- |
| **Main Police Menu** | `/5mfr` | On-Duty Police | Opens the main Dispatch, Callout Catalog, Backup, Traffic Control & Career Menu. |
| **Officer Leaderboard** | `/leaderboard` | On-Duty Police | Opens the `ox_lib` career leaderboard and your personal patrol stats. |
| **Request Callout** | `/requestcallout` | On-Duty Police | Immediately dispatches a weighted random AI callout (with fallback). |
| **Accept / Ignore Call** | `Y` / `N` Keys | On-Duty Police | Accept or decline incoming callouts and backup/mutual-aid requests (also works via dispatch respond button). |
| **Active Callout Info** | `/callinfo` | On-Duty Police | View current callout location, briefing, objective, and payout. |
| **Browse Active Calls** | `/activecalls` | On-Duty Police | View all active callouts across departments and attach to assist. |
| **View Callout Units** | `/callunits` | On-Duty Police | View character names of all officers attached to your current callout. |
| **Request Mutual Aid** | `/aidcallout` | On-Duty Police | Broadcast an optional backup request to all other LEO departments. |
| **Detach From Call** | `/detachcall` | On-Duty Police | Detach yourself from your current callout while leaving it active for others. |
| **End / Clear Callout** | `END` Key / `/stopcallout` | On-Duty Police | Cancels and cleans up your entire active callout scene. |
| **Mute Callouts** | `/togglecallouts` | On-Duty Police | Toggle automatic incoming callout offers on or off. |
| **Request AI Backup** | `/backup [normal/swat/military/ems/fire]` | On-Duty Police | Dispatches Patrol (2), SWAT (4), Military (4), EMS Paramedic Ambulance, or LSFD Fire Engine. |
| **Dismiss AI Backup** | `/dismissbackup` | On-Duty Police | Dismisses all active AI police backup units on scene. |
| **Stop Traffic (50m)** | `/stoptraffic` | On-Duty Police | Toggles halting all civilian traffic within a 50-meter radius with a map radius circle. |
| **Initiate Traffic Stop** | `Left Shift` *(in cruiser)* | On-Duty Police | Signals the AI vehicle ahead of your cruiser to pull over to the right shoulder. |
| **Lead-Me Follow Mode** | `E` *(during traffic stop)* | On-Duty Police | Commands the stopped driver to follow your cruiser or halt in place. |
| **Tackle Suspect** | `Left Alt` *(while sprinting)* | On-Duty Police | Tackles a fleeing suspect to the ground. |
| **Stop Escorting** | `Backspace` / `ESC` | On-Duty Police | Releases escort grip while keeping the suspect handcuffed in place. |
| **Third-Eye Interactions** | `ox_target` / `qb-target` / `q-target` | On-Duty Police | Question drivers/peds, check residency, run BAC/Drug/GSR tests, search, cuff, call transport/EMS/tow, disarm bombs, and book suspects. |

---

## 🧩 Developer Exports & Custom Callout Packs

See **`callouts/tutorial.lua`** and **`callouts/5mfr_custom_callout_example.lua`** for complete beginner guides and multi-callout pack templates:

### Client Exports
```lua
exports['crx_5mfr']:IsAuthorizedLEO()
exports['crx_5mfr']:IsCalloutActive()
exports['crx_5mfr']:GetActiveCallout()
exports['crx_5mfr']:IsPursuitActive()
exports['crx_5mfr']:StartCalloutById('store_robbery')
exports['crx_5mfr']:RegisterCallout({
    id = 'custom_disturbance',
    title = 'Armed Disturbance',
    code = '10-15',
    description = 'Reports of an armed disturbance in progress.',
    reward = 650,
    suspects = { min = 1, max = 2 },
    weapons = { `WEAPON_PISTOL` },
    armedChance = 75
})
```

### Server Exports & Events
```lua
exports['crx_5mfr']:GetActiveCallouts()
exports['crx_5mfr']:GetOfficerStats(identifier)
exports['crx_5mfr']:AddOfficerStat(src, 'arrests_made', 1)

-- Fires whenever a citation or station booking is logged:
AddEventHandler('crx_5mfr:server:OnRecordLogged', function(src, recordData) end)
```

---

## 🗂️ Project Structure

```text
crx_5mfr/
├── fxmanifest.lua                       # Resource manifest & dependencies
├── config.lua                           # Framework, target, notify, dispatch, MDT, jobs, stations & callouts
├── dialogue.lua                         # Dynamic driver, pedestrian, witness & callout dialogue pools
├── installation.txt                     # Server owner setup & job configuration guide
├── README.md                            # Full documentation & developer API reference
├── locales/                             # Multi-language translation files (en, es, fr, de, pt, it)
├── sql/                                 # Database schema (crx_5mfr_stats.sql)
├── client/                              # Framework bridge, targets, forensics, traffic stops, backup, EMS & fire
├── server/                              # OneSync callout registry, payouts, MDT hooks & oxmysql leaderboard
└── callouts/                            # Core callout engine, custom pack examples & beginner tutorial.lua
```

---

## 📄 License

Created by **I_AM_FULLYCRX / fullcrxstiano_7**. All rights reserved. Free to use on FiveM servers; do not re-upload, claim as your own, or resell without permission.
