<p align="center"><img src="assets/icon.png" width="112" alt="Deskito Flow icon"></p>

<h1 align="center">Deskito Flow</h1>

<p align="center"><strong>An offline project planner with Gantt, WBS and Kanban that opens and saves project XML files.</strong><br>
<em>Relax, we've got this.</em></p>

<p align="center">
<a href="https://github.com/deskitoapp/flow/releases/latest"><img alt="Latest Windows release" src="https://img.shields.io/github/v/release/deskitoapp/flow?label=windows&color=F26B3A"></a>
<img alt="Android and Windows" src="https://img.shields.io/badge/platforms-Android%20%7C%20Windows-444">
<img alt="Works offline" src="https://img.shields.io/badge/works-offline-2e7d32">
<img alt="No account" src="https://img.shields.io/badge/account-not%20needed-2e7d32">
<img alt="Free for personal use" src="https://img.shields.io/badge/personal%20use-free-1565c0">
</p>

<p align="center">
<a href="#download"><b>Download</b></a> ·
<a href="#features">Features</a> ·
<a href="docs/guides/README.md">Guides</a> ·
<a href="docs/faq.md">FAQ</a> ·
<a href="docs/privacy-and-permissions.md">Privacy</a> ·
<a href="https://www.deskito.app/en/flow">Website</a>
</p>

<p align="center"><img src="assets/feature-graphic-1024x500.png" width="760" alt="Deskito Flow"></p>

Deskito Flow plans projects on your phone or PC without an account or a subscription. One plan updates six views (Gantt, WBS, Kanban, Today, Calendar and Overview), and project XML (MSPDI) files are read and written non-destructively, so they stay compatible with desktop planning tools. Start simple and switch on scheduling, resources, baselines and earned value only when you need them.

## At a glance

| Topic | Details |
| :--- | :--- |
| **Platforms** | Android (Google Play) · Windows 10/11 x64 (portable ZIP) |
| **Account** | Not needed. No sign-up, no ads, no tracking, no analytics. |
| **Network** | None. The Android app has no internet permission. |
| **Your data** | On the device, in open formats (project XML, `.flow.json`, CSV, ICS, HTML). |
| **Languages** | English and Italian |
| **Price** | Free for personal and educational use |

## Who it's for

- Project managers who receive project XML files and need to read or update them anywhere
- Contractors and trades planning jobs and renovations
- Software and office teams that want a light Gantt and Kanban
- Students learning critical path and earned value

## Download

| Platform | Get it |
| :--- | :--- |
| **Windows 10/11 (x64)** | [**Portable ZIP**](https://github.com/deskitoapp/flow/releases/latest/download/DeskitoFlow-windows-x64-portable.zip) — unzip anywhere and run `DeskitoFlow.Mobile.exe`. No installer, no administrator rights. |
| **winget** | `winget install Deskito.Flow` — available once the package is approved in the winget catalog. |
| **Android** | [Get it on Google Play](https://play.google.com/store/apps/details?id=com.DataChasky.DeskitoFlow) |

All versions, release notes and `SHA256SUMS`: [Releases](https://github.com/deskitoapp/flow/releases). **Updating:** run the new installer over the old one, or replace the portable folder; your data lives in your user profile and is kept. **First launch:** the Windows build is not code-signed yet, so Windows may show an "unknown publisher" warning; compare the file's SHA-256 with `SHA256SUMS` on the release page.

<p align="center">
<img src="assets/01-home.png" width="190" alt="Deskito Flow on Android: home">
<img src="assets/02-gantt.png" width="190" alt="Deskito Flow on Android: gantt">
<img src="assets/03-kanban.png" width="190" alt="Deskito Flow on Android: kanban">
<img src="assets/04-flags.png" width="190" alt="Deskito Flow on Android: flags">
</p>

<a id="features"></a>

## Features

### Six views of one plan

- Gantt: drag bars, zoom by day, week or month, link dependencies, see the critical path.
- WBS list with phases, sub-tasks and milestones.
- Kanban board synced with the timeline dates.
- Today, monthly Calendar and a one-page executive Overview.

### Simple first, powerful when needed

- 3 presets (Essential, Planning, Full) or 20 individual switches.
- Scheduling with FS, SS, FF and SF links, lag and lead, cycle detection and 8 constraint types (ASAP, ALAP, MSO, MFO, SNET, SNLT, FNET, FNLT).
- Working calendars with holidays.
- People and budgets: assignments, overload detection, resource levelling, hours and costs.
- Up to 11 baselines (0–10), critical path and earned value (EVM).
- Paste a bulleted list to create tasks; starter templates; undo and redo.

### Open files

- Project XML (MSPDI) read and written non-destructively: fields hidden in the interface are preserved.
- Native `.flow.json`, CSV, `.ics` calendars and printable HTML reports.

## How your data moves

```mermaid
flowchart LR
  you(["You"]) --> app["Deskito Flow<br/>on your phone or PC"]
  app --> files[("Files on your device<br/>PDF · exports · backups")]
  app -.-x|"no network permission"| net(("Internet"))
```

The Android app has no internet permission. Files are opened and saved where you choose.

## Technical details

| Item | Specification |
| :--- | :--- |
| **Formats** | Project XML (MSPDI) read/write, `.flow.json`, CSV, ICS, HTML |
| **Dependencies** | FS, SS, FF, SF with lag/lead |
| **Constraints** | ASAP, ALAP, MSO, MFO, SNET, SNLT, FNET, FNLT |
| **Tracking** | Critical path, 11 baselines, earned value |

## On Windows

- The same planner on a larger screen: ideal for building the plan, then following it on the phone.
- Portable build: unzip and run, no installer and no administrator rights.
- Data folder: `%LOCALAPPDATA%\…\Data\projects (the app's own data folder in your user profile)`. Back it up to keep your work; it is not removed when you update or uninstall.

## Guides

- [Free Gantt chart maker without sign-up: plan a project in two minutes](docs/guides/en/free-gantt-chart-maker-without-sign-up-plan.md)
- [How to open and edit a project XML file for free in your browser](docs/guides/en/open-edit-project-xml-file-for-free-in.md)
- [How to switch one local project between Gantt, Kanban board, Calendar and Today view](docs/guides/en/switch-one-local-project-between-gantt-kanban-board.md)
- [How to track project hours, budget and baseline comparison cleanly without complex sheets](docs/guides/en/track-project-hours-budget-baseline-comparison-cleanly-without.md)

More languages: [docs/guides](docs/guides/README.md)

## Frequently asked questions

<details><summary><b>Can I open a project XML file on my phone?</b></summary>

Yes. Deskito Flow reads and writes project XML (MSPDI) files and keeps fields it does not show, so the file stays compatible with desktop planning tools.

</details>

<details><summary><b>Does it calculate the critical path?</b></summary>

Yes. Turn on scheduling and the Gantt highlights critical tasks, with FS, SS, FF and SF dependencies, lag and lead.

</details>

<details><summary><b>Is it too complex for a small project?</b></summary>

No. Start with the Essential preset; advanced features stay hidden until you switch them on.

</details>

<details><summary><b>Can I track progress against a baseline?</b></summary>

Yes, with up to 11 baselines and earned value metrics.

</details>

<details><summary><b>Can I manage resources and costs?</b></summary>

Yes. Assign people, detect overloads, level resources and track hours and costs.

</details>

All 16 answers: [docs/faq.md](docs/faq.md)

**This page in other languages:** [de-DE](docs/i18n/README.de-DE.md) · [es-ES](docs/i18n/README.es-ES.md) · [fr-FR](docs/i18n/README.fr-FR.md) · [id](docs/i18n/README.id.md) · [it-IT](docs/i18n/README.it-IT.md) · [nl-NL](docs/i18n/README.nl-NL.md) · [pl-PL](docs/i18n/README.pl-PL.md) · [pt-BR](docs/i18n/README.pt-BR.md) · [tr-TR](docs/i18n/README.tr-TR.md)

## License and support

- Free for personal and educational use. Business use: see the [terms](https://www.deskito.app/en/terms) or write to [licenze@deskito.app](mailto:licenze@deskito.app).
- Privacy policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy) · details for this app: [privacy and permissions](docs/privacy-and-permissions.md).
- Questions and feedback: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
- Source code is not public. This repository hosts the Windows releases, documentation and changelog.

## More Deskito apps

| App | What it does |
| :--- | :--- |
| [Deskito Factory](https://github.com/deskitoapp/factory) | Read machine and PLC tags from your phone — no heavy vendor suites. |
| [Deskito Notes](https://github.com/deskitoapp/notes) | Do the inspection and hand over the PDF report before leaving. |
| [Deskito Print](https://github.com/deskitoapp/print) | Print labels, barcodes and packing forms right from the warehouse. |
| [Deskito Diff](https://github.com/deskitoapp/diff) | Return to the exact spot and see what changed between two photos. |
| [Deskito Space](https://github.com/deskitoapp/space) | Walk through a room and get a 2D floor plan and a 360° tour in one file. |
| [Deskito Measure](https://github.com/deskitoapp/measure) | Count and measure parts in seconds from a single photo. |
| [Deskito Send](https://github.com/deskitoapp/send) | Move files and notes between phone and PC — no cables, no cloud. |
| [Deskito Pulse](https://github.com/deskitoapp/pulse) | Hear if a machine is unhealthy with your phone — before it breaks. |
| [Deskito Meeting](https://github.com/deskitoapp/meeting) | Real-time meeting minutes, offline and without recording. Nothing leaves the device. |
| [Deskito MQTT](https://github.com/deskitoapp/mqtt) | Local MQTT broker, live topic inspector, bridge and IoT dashboards offline. |
| [Deskito Expenses](https://github.com/deskitoapp/expenses) | Offline expense reports: receipts, mileage and trips ready in PDF and XLSX. |
| [Deskito Net](https://github.com/deskitoapp/net) | Your network explained on a live map: devices, open ports and checks offline. |

<p align="center"><sub>Deskito Flow is part of <a href="https://www.deskito.app/en">Deskito</a>: simple apps for field and office work that run on your device, with no account and no cloud.</sub></p>
