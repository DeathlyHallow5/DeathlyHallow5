<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img src="assets/header-dark.svg" width="100%" alt="Dmitry, Web Penetration Tester">
</picture>

<p align="center">
  <img src="https://img.shields.io/badge/focus-web%20app%20pentesting-ffb347?style=flat-square&labelColor=1d1913" alt="Web app pentesting">
  <img src="https://img.shields.io/badge/focus-attack%20surface%20recon-ffb347?style=flat-square&labelColor=1d1913" alt="Attack surface recon">
  <img src="https://img.shields.io/badge/builds-security%20tooling-e8893a?style=flat-square&labelColor=1d1913" alt="Security tooling">
  <img src="https://img.shields.io/badge/Rust-f4e8d6?style=flat-square&logo=rust&logoColor=1d1913" alt="Rust">
  <img src="https://img.shields.io/badge/TypeScript-f4e8d6?style=flat-square&logo=typescript&logoColor=1d1913" alt="TypeScript">
  <img src="https://img.shields.io/badge/Python-f4e8d6?style=flat-square&logo=python&logoColor=1d1913" alt="Python">
  <img src="https://img.shields.io/badge/Linux-f4e8d6?style=flat-square&logo=linux&logoColor=1d1913" alt="Linux">
</p>

<img src="assets/terminal.svg" width="100%" alt="whoami: web penetration tester. Focus: recon and attack surface, access control, auth and sessions, injection, misconfiguration.">

I test web applications and write the tools I wish I had while doing it. When a scanner can't answer
*"what changed since last week?"* or *"is this host even in scope?"*, I build one that can:
scope-locked, rate-limited, with evidence attached to every finding.

<img src="assets/divider.svg" width="100%" alt="">

## 🛡️ Security tooling

### [Attack Surface Intelligence](https://github.com/DeathlyHallow5/hacknation) &nbsp;<sub>HackNation 2026 · team project</sub>

<a href="https://github.com/DeathlyHallow5/hacknation"><img src="https://raw.githubusercontent.com/DeathlyHallow5/hacknation/HEAD/docs/screenshots/overview.webp" width="100%" alt="Attack Surface Intelligence: dashboard with an address-space map and changes since the last scan"></a>

Scheduled scanning of large networks with **change detection**: which hosts appeared, disappeared or
changed version since the previous run, and which findings an analyst has already triaged.

- **Scope-locked scanner in Rust.** A pre-flight check refuses anything outside the allowed ranges, and the request rate stays within a fixed budget.
- **A /18 in about 7 minutes**: ~16k addresses at 1 000 req/s. Pre-flight went from 158 s to 6 s.
- **Fingerprints and custom signatures**: admin panels, exposed services, outdated versions. Each finding comes with its evidence and a confidence score.
- **Scan diff, triage statuses, DefectDojo export**, and 7 end-to-end check suites.

#### Project previews

<p>
  <a href="https://github.com/DeathlyHallow5/hacknation#интерфейс"><img src="https://raw.githubusercontent.com/DeathlyHallow5/hacknation/main/docs/screenshots/demo.gif" width="49%" alt="Attack Surface Intelligence demo: dashboard, asset inventory and network changes"></a>
  <a href="https://github.com/DeathlyHallow5/SWOT#preview"><img src="https://raw.githubusercontent.com/DeathlyHallow5/SWOT/main/docs/screenshots/demo.gif" width="49%" alt="SWOT demo: dashboard, scan history and saved findings"></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Rust-1d1913?style=flat-square&logo=rust" alt="Rust">
  <img src="https://img.shields.io/badge/Next.js-1d1913?style=flat-square&logo=nextdotjs" alt="Next.js">
  <img src="https://img.shields.io/badge/PostgreSQL-1d1913?style=flat-square&logo=postgresql" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Docker-1d1913?style=flat-square&logo=docker" alt="Docker">
</p>

### [SWOT](https://github.com/DeathlyHallow5/SWOT) &nbsp;<sub>Smart Website OSINT Tool · rewrite in progress</sub>

<table><tr>
<td width="55%"><a href="https://github.com/DeathlyHallow5/SWOT"><img src="https://raw.githubusercontent.com/DeathlyHallow5/SWOT/HEAD/docs/screenshots/overview.webp" alt="SWOT workspace overview"></a></td>
<td>

OSINT and recon for a single website: subdomains, real IP behind a CDN, admin panels, leaks,
technologies, subdomain takeover candidates.

I'm currently rewriting it as **one Rust binary** with a native scanner engine, an
**attack-surface graph**, scan diffs, HTML/PDF reports and optional API sources
(Shodan, Censys, VirusTotal, SecurityTrails).

</td></tr></table>

<img src="assets/divider.svg" width="100%" alt="">

## 🧰 Other things I've built

| | Project | What it is | Tech |
|:-:|---|---|---|
| 🟠 | **[Amber](https://github.com/DeathlyHallow5/amber-rice)** | A complete Hyprland desktop for Arch: launcher, Alt+Tab with live previews, control panel, notifications, shader wallpapers, lock and login screens. Nine native programs and an installer you can roll back. | Rust · GTK4 · Lua |
| 🛰️ | **[DroneApp](https://github.com/DeathlyHallow5/DroneApp)** | 3D drone positioning from four ESP32-S3 cameras: MQTT detections, C++ triangulation, live Three.js view. | C++ · MQTT · Three.js |
| 🔥 | **[ascii-requiem](https://github.com/DeathlyHallow5/ascii-requiem)** | Procedural ASCII animations, ~21 000 characters per frame with no sprites, all vectorized numpy. | Python · numpy |
| 🚧 | **[PoE Campaign Overlay](https://github.com/DeathlyHallow5/poe-campaign-overlay)** | Game overlay that follows your campaign progress by tailing the game log, with no memory reading. | Rust · Tauri · TS |
| 🚧 | **[ClipStudio](https://github.com/DeathlyHallow5/ClipStudio)** | Long video → vertical clips: picks the best moments, adds Whisper word-by-word subtitles, schedules uploads. | Python · FFmpeg |

<p>
  <img src="https://raw.githubusercontent.com/DeathlyHallow5/amber-rice/HEAD/docs/screenshots/alttab.gif" width="49%" alt="Amber: Alt+Tab with live previews">
  <img src="https://raw.githubusercontent.com/DeathlyHallow5/ascii-requiem/HEAD/media/phoenix.gif" width="49%" alt="ascii-requiem: phoenix">
</p>

<img src="assets/divider.svg" width="100%" alt="">

## 📊 By the numbers

| | |
|---|---|
| **~16k addresses / 7 min** | hacknation scan of a /18 at 1 000 req/s |
| **158 s → 6 s** | hacknation pre-flight scope check after the rewrite |
| **19.5k lines of Rust** | Amber: 8 crates, 9 desktop programs |
| **19 scanners · 38 tests** | SWOT before the Rust rewrite |
| **3 languages** | docs in English, Russian and Polish |

## 🧭 Timeline

```text
2026-06  DroneApp           ── camera triangulation, MQTT, C++
2026-10  SWOT               ── took over an OSINT tool, rebuilt it on FastAPI + Next.js
2026-11  HackNation 2026    ── Attack Surface Intelligence: Rust scanner + analyst dashboard
2026-12  Amber              ── a whole desktop environment in Rust/GTK4, open-sourced
2026-12  SWOT → Rust        ── single-binary recon tool with an attack-surface graph  (now)
```

<img src="assets/divider.svg" width="100%" alt="">

<p align="center"><sub>Everything here is tested only on my own labs or with written permission. Contact details are in my CV.</sub></p>
