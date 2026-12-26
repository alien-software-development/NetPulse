<p align="center">
  <img src="docs/assets/netpulse-banner.png" alt="NetPulse — Pro Real-Time Windows Taskbar Speed Meter & Bandwidth Monitor" width="100%" />
</p>

<h1 align="center">NetPulse — Pro Live Internet Speed Meter</h1>

<p align="center">
  A sleek, DU Meter-inspired real-time internet speed monitor for the Windows 10 &amp; Windows 11 taskbar.<br />
  <strong>64-bit &amp; 32-bit Offline Installers</strong> • <strong>Embedded SQLite DB</strong> • <strong>Daily / Monthly / Yearly History</strong> • <strong>Built-In Auto-Updater</strong>
</p>

<p align="center">
  <a href="https://github.com/alien-software-development/NetPulse/releases/latest"><img src="https://img.shields.io/github/v/release/alien-software-development/NetPulse?style=flat-square&color=00E5B0&label=Latest%20Release" alt="Latest Release" /></a>
  <a href="https://github.com/alien-software-development/NetPulse/releases/latest"><img src="https://img.shields.io/github/downloads/alien-software-development/NetPulse/total?style=flat-square&color=FF9F43&label=Downloads" alt="Downloads" /></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64%20%26%20x86)-0078D6?style=flat-square" alt="Windows x64 and x86" />
  <img src="https://img.shields.io/badge/Installer-100%25%20Offline-00E5B0?style=flat-square" alt="100% Offline" />
  <img src="https://img.shields.io/badge/Database-SQLite%20Embedded-161B22?style=flat-square" alt="SQLite Embedded" />
</p>

<p align="center">
  <a href="https://github.com/alien-software-development/NetPulse/releases/download/v1.3.1/NetPulse-Setup-v1.3.1-x64.exe"><strong>⬇ Download Setup x64 (v1.3.1)</strong></a>
  &nbsp;•&nbsp;
  <a href="https://github.com/alien-software-development/NetPulse/releases/download/v1.3.1/NetPulse-Setup-v1.3.1-x86.exe"><strong>⬇ Download Setup x86 (v1.3.1)</strong></a>
  &nbsp;•&nbsp;
  <a href="https://github.com/alien-software-development/NetPulse/releases/latest"><strong>🚀 Latest Release Page</strong></a>
</p>

---

## Direct Download Links (Latest Release — `v1.3.1`)

All packages are **100% self-contained & offline** — zero .NET runtime download or internet connection needed during installation.

| Edition | Architecture | File Name | Size | Direct Download Link (Path) |
| :--- | :---: | :--- | :---: | :--- |
| **Setup Installer (Recommended)** | **64-bit (x64)** | `NetPulse-Setup-v1.3.1-x64.exe` | `71.7 MB` | [releases/download/v1.3.1/NetPulse-Setup-v1.3.1-x64.exe](https://github.com/alien-software-development/NetPulse/releases/download/v1.3.1/NetPulse-Setup-v1.3.1-x64.exe) |
| **Setup Installer** | **32-bit (x86)** | `NetPulse-Setup-v1.3.1-x86.exe` | `66.6 MB` | [releases/download/v1.3.1/NetPulse-Setup-v1.3.1-x86.exe](https://github.com/alien-software-development/NetPulse/releases/download/v1.3.1/NetPulse-Setup-v1.3.1-x86.exe) |
| **Portable Standalone ZIP** | **64-bit (x64)** | `NetPulse-win-x64.zip` | `71.6 MB` | [releases/download/v1.3.1/NetPulse-win-x64.zip](https://github.com/alien-software-development/NetPulse/releases/download/v1.3.1/NetPulse-win-x64.zip) |
| **Portable Standalone ZIP** | **32-bit (x86)** | `NetPulse-win-x86.zip` | `66.6 MB` | [releases/download/v1.3.1/NetPulse-win-x86.zip](https://github.com/alien-software-development/NetPulse/releases/download/v1.3.1/NetPulse-win-x86.zip) |
| **Always Latest Release Page** | All | `releases/latest` | — | [github.com/alien-software-development/NetPulse/releases/latest](https://github.com/alien-software-development/NetPulse/releases/latest) |

### File Integrity Checksums (SHA-256)

```text
92ef3ea12ce7919ca4525e9dc6904e9b6fd6f023c955c7dc94d5371ce2c8a6c1  NetPulse-Setup-v1.3.1-x64.exe
07bfa07fe7f5681b56ba3b2bea2de0ace8fb1c4b2551d39fe007d1a4b9554611  NetPulse-Setup-v1.3.1-x86.exe
191179ba8233c8d7b389615ca9153bfa7691d468eee92f0de6820e92e2c15a4e  NetPulse-win-x64.zip
243bcd66ee3a540f66833126042285156f4a7c8dba6f490ea261c56e609e1cd2  NetPulse-win-x86.zip
```

### Quick PowerShell Download (Portable Edition)

```powershell
# 64-bit Windows (recommended)
Invoke-WebRequest -Uri "https://github.com/alien-software-development/NetPulse/releases/download/v1.3.1/NetPulse-win-x64.zip" -OutFile "NetPulse-win-x64.zip"
Expand-Archive -Path "NetPulse-win-x64.zip" -DestinationPath "$env:LOCALAPPDATA\NetPulseApp" -Force
Start-Process "$env:LOCALAPPDATA\NetPulseApp\NetPulse.exe"
```

---

## Key Features

- **Live Taskbar Speed Bar (`▼ Download` / `▲ Upload`):**
  - Docks cleanly beside the Windows system tray and adapts automatically to **Small Taskbars** (compact single-line or tight two-line), **Normal Taskbars**, **Top / Left / Right taskbars**, and **Per-Monitor DPI scaling**.
  - Matches Windows **Dark & Light** themes automatically and hides smoothly during fullscreen games or videos.
- **Toggleable Taskbar Sparkline Graph:**
  - Show or hide the live waveform inside the taskbar bar in one click from the Dashboard, taskbar right-click menu, or tray icon menu.
- **Live Flyout Dashboard & Floating Mini-Graph:**
  - 60-second dual-area real-time throughput graph with auto-scaling, peak speeds, link-speed badge, and **Session / Today / Month / Year** usage cards.
  - Optional draggable **Floating Mini-Graph** desklet.
- **Data Usage History (Daily / Monthly / Yearly):**
  - Interactive dual-bar chart, `7D` / `30D` / `90D` / `All` filters, search box, peak/average KPI cards, proportional share bars, **CSV Export**, and **Copy Summary**.
  - Powered by a custom slim **Pro ScrollBar** throughout the UI.
- **Embedded SQLite Local Database:**
  - Fast, reliable offline storage in `%LocalAppData%\NetPulse\netpulse.db` (zero external database setup). Automatically migrates existing `usage.json` history on upgrade.
- **Monthly Data Quota Alerts:**
  - Optional configurable GB monthly limit with Windows tray notification when reached.
- **Offline `.alien` License Activation:**
  - Copy your PC's Machine ID, request an official Free 1-Year or Pro `.alien` license from Alien Software Development, and import it offline to activate immediately.
- **Automatic GitHub Updates (Architecture-Aware):**
  - Checks automatically on startup and periodically, picks the exact matching `x64` or `x86` package, shows a live download progress bar, and updates cleanly while keeping your history and settings safe.
- **Zero-Admin Auto-Start on Reboot:**
  - Starts quietly in the taskbar on Windows login without Administrator prompts.

---

## Installation Guide

### Option A — Offline Setup Installer (Recommended)
1. Download **`NetPulse-Setup-v1.3.1-x64.exe`** (64-bit Windows) or **`NetPulse-Setup-v1.3.1-x86.exe`** (32-bit Windows).
2. Run the installer offline — guided setup adds Desktop & Start Menu shortcuts, optional Auto-Start, and clean uninstall via Windows **Add or Remove Programs**.

### Option B — Portable Offline ZIP
1. Download **`NetPulse-win-x64.zip`** or **`NetPulse-win-x86.zip`**.
2. Extract to a permanent folder (e.g. `C:\Tools\NetPulse\`) and run **`NetPulse.exe`**.

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (**64-bit x64** or **32-bit x86**)
- **Runtime / Database:** All included offline (`.NET 10` runtime + embedded `SQLite`)
- **Permissions:** Standard user (no Administrator privileges required)

---

## FAQ

**Windows SmartScreen showed a prompt?**
Verify the SHA-256 checksum above, then click **More info → Run anyway**.

**How do I activate a `.alien` license?**
Open **NetPulse → License (.alien)**, copy your **Machine ID**, request a license via WhatsApp or our website, then click **Import `.alien` License...** to activate offline.

**Does NetPulse work completely offline?**
Yes. Both the installer and all core features (speed meter, SQLite history, CSV export, `.alien` activation, quota alerts) work 100% offline. Internet is only used when checking GitHub for updates.

**Does NetPulse inject DLLs into `explorer.exe`?**
No. NetPulse uses safe Win32 taskbar geometry docking with zero Explorer hooks.

---

## Developer & Support

- **Developer / Publisher:** Alien Software Development
- **Website:** [https://aliensoftwaredevelopment.com](https://aliensoftwaredevelopment.com)
- **WhatsApp:** [+8801710978997](https://wa.me/8801710978997)
- **GitHub:** [https://github.com/alien-software-development](https://github.com/alien-software-development)
- **Latest Releases:** [https://github.com/alien-software-development/NetPulse/releases/latest](https://github.com/alien-software-development/NetPulse/releases/latest)
