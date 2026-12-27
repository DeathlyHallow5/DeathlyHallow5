<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img src="assets/header-dark.svg" width="100%" alt="Dmytro, Web Penetration Tester">
</picture>

<p align="center">
  <img src="https://img.shields.io/badge/cert-CEPT-ffb347?style=flat-square&labelColor=1d1913" alt="CEPT">
  <img src="https://img.shields.io/badge/cert-CMWAPT-ffb347?style=flat-square&labelColor=1d1913" alt="CMWAPT">
  <img src="https://img.shields.io/badge/HackNation%202026-Top%205%20finalist-e8893a?style=flat-square&labelColor=1d1913" alt="HackNation 2026 Top 5 finalist">
  <img src="https://img.shields.io/badge/focus-web%20apps%20%C2%B7%20LLM%20%C2%B7%20ASM-f4e8d6?style=flat-square&labelColor=1d1913" alt="Focus: web apps, LLM security, attack surface">
</p>

<img src="assets/terminal.svg" width="100%" alt="whoami: web penetration tester, CEPT, CMWAPT. Focus: web apps (OWASP Top 10), adversarial AI and LLM testing, attack surface management and OSINT, reporting.">

I test web applications and LLM-powered apps, and I build the security tooling I use: the goal is always
to turn messy recon into clear findings with evidence and a fix. When a scanner can't answer *"what changed since last week?"* or *"is this host even in scope?"*,
I build one that can: scope-locked, rate-limited, with evidence attached to every finding.

<img src="assets/divider.svg" width="100%" alt="">

## 🛡️ Security tooling

### [Attack Surface Intelligence](https://github.com/DeathlyHallow5/hacknation) &nbsp;<sub>HackNation 2026 · Top 5 finalist · team project</sub>

<a href="https://github.com/DeathlyHallow5/hacknation"><img src="https://raw.githubusercontent.com/DeathlyHallow5/hacknation/HEAD/docs/screenshots/demo.gif" width="100%" alt="Attack Surface Intelligence demo: dashboard, asset inventory and network changes"></a>

Scheduled scanning of large networks with **change detection**: which hosts appeared, disappeared or
changed version since the previous run, and which findings an analyst has already triaged.

- **Scope-locked scanner in Rust.** A pre-flight check refuses anything outside the allowed ranges, and the request rate stays within a fixed budget.
- **A /18 in about 7 minutes**: ~16k addresses at 1 000 req/s. Pre-flight went from 158 s to 6 s.
- **Fingerprints and custom signatures**: admin panels, exposed services, outdated versions. Each finding comes with its evidence and a confidence score.
- **Scan diff, triage statuses, DefectDojo export**, and 7 end-to-end check suites.

<p>
  <img src="https://img.shields.io/badge/Rust-1d1913?style=flat-square&logo=rust" alt="Rust">
  <img src="https://img.shields.io/badge/Next.js-1d1913?style=flat-square&logo=nextdotjs" alt="Next.js">
  <img src="https://img.shields.io/badge/PostgreSQL-1d1913?style=flat-square&logo=postgresql" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Docker-1d1913?style=flat-square&logo=docker" alt="Docker">
</p>

### [Adrenaline](https://github.com/DeathlyHallow5/adrenaline) &nbsp;<sub>attack-surface and vulnerability scanner · 1.0 alpha</sub>

<table><tr>
<td width="55%"><a href="https://github.com/DeathlyHallow5/adrenaline"><img src="assets/adrenaline-dashboard.gif" alt="Adrenaline dashboard with demo data: overview and findings of an authenticated scan"></a></td>
<td>

A single-binary scanner for websites and APIs, written from scratch in Rust after I took
over the SWOT OSINT tool. Subdomains, DNS and TLS checks, security headers, exposed files,
signatures for admin panels and debug endpoints, **known vulnerabilities of detected
versions** from local OSV records.

- **Authenticated crawl** with headers bound to one origin; secrets never reach snapshots, the database or reports.
- **Scan diff and finding history** with stable rule ids: new, resolved or *not rechecked*, never a false "fixed".
- **SARIF 2.1.0** (schema-validated) and **CycloneDX 1.6 with VEX** from manual triage; an HMAC-signed webhook for new findings.
- Embedded Next.js dashboard in en/ru/pl, HTML reports, Docker image, CI coverage gate.

</td></tr></table>

<p>
  <img src="https://img.shields.io/badge/Rust-1d1913?style=flat-square&logo=rust" alt="Rust">
  <img src="https://img.shields.io/badge/axum%20%C2%B7%20SQLite-1d1913?style=flat-square" alt="axum · SQLite">
  <img src="https://img.shields.io/badge/Next.js-1d1913?style=flat-square&logo=nextdotjs" alt="Next.js">
  <img src="https://img.shields.io/badge/SARIF%20%C2%B7%20CycloneDX-1d1913?style=flat-square" alt="SARIF · CycloneDX">
  <img src="https://img.shields.io/badge/Docker-1d1913?style=flat-square&logo=docker" alt="Docker">
</p>

<img src="assets/divider.svg" width="100%" alt="">

## 🛠️ Other things I've built

### [Serotonin](https://github.com/DeathlyHallow5/serotonin) &nbsp;<sub>interview assistant for Windows · 0.7 · sibling of Adrenaline</sub>

<table><tr>
<td width="55%"><a href="https://github.com/DeathlyHallow5/serotonin"><img src="https://raw.githubusercontent.com/DeathlyHallow5/serotonin/HEAD/docs/screenshots/en/practice.gif" alt="Serotonin: a practice interview with invented data"></a></td>
<td>

Prepares you for a job interview and helps during a call. A fork of [Copilot by Magerko](https://github.com/Magerko/copilot) (MIT):
the live answers come from the original, and I built the preparation and review around them.

- **Practice interview** from the job description and your CV, with follow-up questions and a review.
- **Cards from weak answers**, progress between interviews, a web pentesting profile.
- **Speech stays on the computer** (whisper.cpp); answers from a local model or your own API key.
- Interface in five languages, and an installer with checksum-verified updates.

</td></tr></table>

<p>
  <img src="https://img.shields.io/badge/Electron-1d1913?style=flat-square&logo=electron" alt="Electron">
  <img src="https://img.shields.io/badge/TypeScript-1d1913?style=flat-square&logo=typescript" alt="TypeScript">
  <img src="https://img.shields.io/badge/React-1d1913?style=flat-square&logo=react" alt="React">
  <img src="https://img.shields.io/badge/SQLite-1d1913?style=flat-square&logo=sqlite" alt="SQLite">
  <img src="https://img.shields.io/badge/whisper.cpp-1d1913?style=flat-square" alt="whisper.cpp">
</p>

### More projects

| | Project | What it is | Tech |
|:-:|---|---|---|
| 🟠 | **[Amber](https://github.com/DeathlyHallow5/amber-rice)** | A complete Hyprland desktop for Arch: launcher, Alt+Tab with live previews, control panel, notifications, shader wallpapers, lock and login screens. Nine native programs and an installer you can roll back. | Rust · GTK4 · Lua |
| 🛰️ | **[DroneApp](https://github.com/DeathlyHallow5/DroneApp)** | 3D drone positioning from four ESP32-S3 cameras: MQTT detections, C++ triangulation, live Three.js view. | C++ · MQTT · Three.js |
| 🔥 | **[ascii-requiem](https://github.com/DeathlyHallow5/ascii-requiem)** | Interactive ASCII studies, including a moonlit lotus pond, a lantern moth and a neon galaxy. | Python · NumPy · Pygame |
| 🚧 | **[PoE Campaign Overlay](https://github.com/DeathlyHallow5/poe-campaign-overlay)** | Game overlay that follows your campaign progress by tailing the game log, with no memory reading. | Rust · Tauri · TS |
| 🚧 | **[ClipStudio](https://github.com/DeathlyHallow5/ClipStudio)** | Long video → vertical clips: picks the best moments, adds Whisper word-by-word subtitles, schedules uploads. | Python · FFmpeg |

<p>
  <img src="https://raw.githubusercontent.com/DeathlyHallow5/amber-rice/HEAD/docs/screenshots/alttab.gif" width="49%" alt="Amber: Alt+Tab with live previews">
  <a href="https://github.com/DeathlyHallow5/ascii-requiem"><img src="https://raw.githubusercontent.com/DeathlyHallow5/ascii-requiem/main/media/lotus.gif" width="49%" alt="ASCII Requiem: a stone skips across a moonlit lotus pond"></a>
</p>

<img src="assets/divider.svg" width="100%" alt="">

## 🧰 Toolbox

| | |
|---|---|
| **Offensive** | <img src="https://img.shields.io/badge/Burp%20Suite-1d1913?style=flat-square&logo=burpsuite" alt="Burp Suite"> <img src="https://img.shields.io/badge/OWASP%20ZAP-1d1913?style=flat-square" alt="OWASP ZAP"> <img src="https://img.shields.io/badge/nmap-1d1913?style=flat-square" alt="nmap"> <img src="https://img.shields.io/badge/wafw00f-1d1913?style=flat-square" alt="wafw00f"> <img src="https://img.shields.io/badge/Collaborator%20%2F%20interactsh-1d1913?style=flat-square" alt="Collaborator / interactsh"> |
| **ProjectDiscovery** | <img src="https://img.shields.io/badge/Nuclei-1d1913?style=flat-square" alt="Nuclei"> <img src="https://img.shields.io/badge/Subfinder-1d1913?style=flat-square" alt="Subfinder"> <img src="https://img.shields.io/badge/httpx-1d1913?style=flat-square" alt="httpx"> <img src="https://img.shields.io/badge/Katana-1d1913?style=flat-square" alt="Katana"> <img src="https://img.shields.io/badge/Naabu-1d1913?style=flat-square" alt="Naabu"> <img src="https://img.shields.io/badge/dnsx-1d1913?style=flat-square" alt="dnsx"> <img src="https://img.shields.io/badge/tlsx-1d1913?style=flat-square" alt="tlsx"> |
| **Reporting** | <img src="https://img.shields.io/badge/DefectDojo-1d1913?style=flat-square" alt="DefectDojo"> &nbsp;Findings with evidence, risk and remediation guidance |
| **Practice** | <img src="https://img.shields.io/badge/Hack%20The%20Box-1d1913?style=flat-square&logo=hackthebox" alt="Hack The Box"> reversing and crypto challenges |
| **Build** | <img src="https://img.shields.io/badge/Rust-1d1913?style=flat-square&logo=rust" alt="Rust"> <img src="https://img.shields.io/badge/TypeScript-1d1913?style=flat-square&logo=typescript" alt="TypeScript"> <img src="https://img.shields.io/badge/Next.js-1d1913?style=flat-square&logo=nextdotjs" alt="Next.js"> <img src="https://img.shields.io/badge/React-1d1913?style=flat-square&logo=react" alt="React"> <img src="https://img.shields.io/badge/Python-1d1913?style=flat-square&logo=python" alt="Python"> <img src="https://img.shields.io/badge/FastAPI-1d1913?style=flat-square&logo=fastapi" alt="FastAPI"> <img src="https://img.shields.io/badge/GTK4-1d1913?style=flat-square" alt="GTK4"> |
| **Data & infra** | <img src="https://img.shields.io/badge/PostgreSQL-1d1913?style=flat-square&logo=postgresql" alt="PostgreSQL"> <img src="https://img.shields.io/badge/SQLite-1d1913?style=flat-square&logo=sqlite" alt="SQLite"> <img src="https://img.shields.io/badge/REST%20·%20SSE-1d1913?style=flat-square" alt="REST · SSE"> <img src="https://img.shields.io/badge/Docker-1d1913?style=flat-square&logo=docker" alt="Docker"> <img src="https://img.shields.io/badge/Arch%20Linux-1d1913?style=flat-square&logo=archlinux" alt="Arch Linux"> <img src="https://img.shields.io/badge/Bash-1d1913?style=flat-square&logo=gnubash" alt="Bash"> |
| **Languages** | Ukrainian, Russian (native) · Polish (C1) · English (B2) |

<img src="assets/divider.svg" width="100%" alt="">

## 📊 By the numbers

| | |
|---|---|
| **~16k addresses / 7 min** | hacknation scan of a /18 at 1 000 req/s |
| **158 s → 6 s** | hacknation pre-flight scope check after the rewrite |
| **19.5k lines of Rust** | Amber: 8 crates, 9 desktop programs |
| **16 modules · 87 tests** | Adrenaline: 81 Rust tests and 6 end-to-end fixture scenarios |
| **2 certifications** | CEPT · CMWAPT |
| **Top 5** | HackNation 2026 finalists |

## 🧭 Timeline

```text
2026-06  DroneApp           ── camera triangulation, MQTT, C++
2026-10  SWOT               ── took over an OSINT tool, rebuilt it on FastAPI + Next.js
2026-11  HackNation 2026    ── Top 5 finalist: Attack Surface Intelligence, Rust scanner + dashboard
2026-12  Amber              ── a whole desktop environment in Rust/GTK4, open-sourced
2026-12  Adrenaline         ── SWOT rewritten in Rust and renamed: OSV correlation, auth crawl, SARIF/CycloneDX  (now)
2026-12  Serotonin          ── interview assistant: practice, review, local speech recognition (fork of Copilot)
```

<img src="assets/divider.svg" width="100%" alt="">

<p align="center"><sub>Everything here is tested only on my own labs or with written permission. Contact details are in my CV.</sub></p>
