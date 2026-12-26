<p align="center">
  <img src="docs/assets/netpulse-banner.png" alt="NetPulse — Pro Real-Time Windows Taskbar Speed Meter & Bandwidth Monitor" width="100%" />
</p>

<h1 align="center">NetPulse — Pro Live Internet Speed Meter</h1>

<p align="center">
  A sleek, DU Meter-inspired real-time internet speed monitor for the Windows 10 &amp; Windows 11 taskbar.<br />
  <strong>Standalone Installer &amp; Portable Edition</strong> • <strong>Zero Prerequisites</strong> • <strong>Auto-Starts on Reboot</strong> • <strong>Built-In Auto-Updater</strong>
</p>

<p align="center">
  <a href="https://github.com/alien-software-development/NetPulse/releases/latest"><img src="https://img.shields.io/github/v/release/alien-software-development/NetPulse?style=flat-square&color=00E5B0&label=Latest%20Release" alt="Latest Release" /></a>
  <a href="https://github.com/alien-software-development/NetPulse/releases/latest"><img src="https://img.shields.io/github/downloads/alien-software-development/NetPulse/total?style=flat-square&color=FF9F43&label=Downloads" alt="Downloads" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20x64-0078D6?style=flat-square" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Publisher-Alien%20Software%20Development-161B22?style=flat-square" alt="Alien Software Development" />
</p>

<p align="center">
  <a href="https://github.com/alien-software-development/NetPulse/releases/download/v1.2.0/NetPulse-Setup-v1.2.0.exe"><strong>⬇ Download Setup Installer (v1.2.0)</strong></a>
  &nbsp;•&nbsp;
  <a href="https://github.com/alien-software-development/NetPulse/releases/download/v1.2.0/NetPulse-win-x64.zip"><strong>📦 Download Portable ZIP (v1.2.0)</strong></a>
  &nbsp;•&nbsp;
  <a href="https://github.com/alien-software-development/NetPulse/releases/latest"><strong>🚀 Latest Release Page</strong></a>
</p>

---

## Direct Download Links (Latest Published Release — `v1.2.0`)

Both editions are **100% standalone** — no .NET runtime installation required.

| Package | File Name | Size | Direct Download Path |
| :--- | :--- | :---: | :--- |
| **Windows Setup Installer (Recommended)** | `NetPulse-Setup-v1.2.0.exe` | `70.5 MB` | [https://github.com/alien-software-development/NetPulse/releases/download/v1.2.0/NetPulse-Setup-v1.2.0.exe](https://github.com/alien-software-development/NetPulse/releases/download/v1.2.0/NetPulse-Setup-v1.2.0.exe) |
| **Portable Standalone Archive** | `NetPulse-win-x64.zip` | `70.5 MB` | [https://github.com/alien-software-development/NetPulse/releases/download/v1.2.0/NetPulse-win-x64.zip](https://github.com/alien-software-development/NetPulse/releases/download/v1.2.0/NetPulse-win-x64.zip) |
| **All Releases / Always Latest** | `releases/latest` | — | [https://github.com/alien-software-development/NetPulse/releases/latest](https://github.com/alien-software-development/NetPulse/releases/latest) |

### File Integrity Checksums (SHA-256)

```text
NetPulse-Setup-v1.2.0.exe  228090e6187b9d91f826208ed70b21da52bba0810b696bd0aa5cd1afcd804bc4
NetPulse-win-x64.zip       97e262ed55c4c29d0ac9a556d25ea49928c5b21af489d01371e3689ee83f5569
```

### Quick PowerShell Download (Portable Edition)

```powershell
Invoke-WebRequest -Uri "https://github.com/alien-software-development/NetPulse/releases/download/v1.2.0/NetPulse-win-x64.zip" -OutFile "NetPulse-win-x64.zip"
Expand-Archive -Path "NetPulse-win-x64.zip" -DestinationPath "$env:LOCALAPPDATA\NetPulseApp" -Force
Start-Process "$env:LOCALAPPDATA\NetPulseApp\NetPulse.exe"
```

---

## Features

### Included in Published `v1.2.0`
- **Live Taskbar Speed Bar (`▼ Download` / `▲ Upload`):**
  - Docks cleanly next to the Windows system tray and automatically adapts to **Small Taskbars** (compact single-line or tight two-line), **Normal Taskbars**, **Top / Left / Right taskbars**, and **Per-Monitor DPI scaling**.
  - Matches Windows **Dark & Light** taskbar themes automatically and hides smoothly during fullscreen games or videos.
- **Toggleable Taskbar Sparkline Graph:**
  - Show or hide the live waveform directly inside the taskbar speed bar with one click from the Flyout Dashboard, taskbar right-click menu, or tray menu.
- **Live Flyout Dashboard & Floating DU Meter Mini-Graph:**
  - 60-second dual-area real-time throughput graph with automatic scaling, peak speeds, and active adapter link-speed indicator.
  - Persistent **Session**, **Today**, and **This Month** bandwidth usage totals.
  - Optional draggable **Floating Mini-Graph** widget.
- **Zero-Admin Auto-Start on Reboot:**
  - Registers quietly under `HKCU` Run so it launches automatically every time Windows boots.
- **Built-In GitHub Auto-Updater:**
  - Automatically checks GitHub Releases for new versions and updates in place with one click.

### Coming in `v1.3.0`
- **Data Usage History Window (Daily / Monthly / Yearly):** Interactive dual-bar chart, range filters (`7D`, `30D`, `90D`, `All`), search box, peak/average KPI cards, and **CSV Export**.
- **Pro Slim ScrollBar & Monthly Data Quota Alerts:** Custom rounded emerald scrollbar and configurable GB quota notifications.
- **Free 1-Year `.alien` License Module:** Generate, export, and import signed HMAC-SHA256 `.alien` license files with remaining-days tracking.
- **Mandatory Automatic Update Dialog:** Automatically detects and downloads new GitHub releases with live progress bar and seamless restart.

---

## Installation Guide

### Option A — Setup Installer (Recommended)
1. Download **[`NetPulse-Setup-v1.2.0.exe`](https://github.com/alien-software-development/NetPulse/releases/download/v1.2.0/NetPulse-Setup-v1.2.0.exe)**.
2. Run the installer and follow the guided steps (Desktop shortcut, Start Menu shortcut, optional Auto-Start on Windows boot).
3. Launch **NetPulse** — uninstall cleanly anytime from Windows **Add or Remove Programs**.

### Option B — Portable Standalone
1. Download **[`NetPulse-win-x64.zip`](https://github.com/alien-software-development/NetPulse/releases/download/v1.2.0/NetPulse-win-x64.zip)**.
2. Extract to a permanent folder (e.g. `C:\Tools\NetPulse\`).
3. Run **`NetPulse.exe`**.

---

## System Requirements

- **OS:** Windows 10 (x64) or Windows 11 (x64)
- **Runtime:** None required (self-contained package)
- **Permissions:** Standard user (zero Administrator privileges needed)

---

## FAQ

**Windows SmartScreen showed a warning?**
Because the installer is newly published without an expensive EV code-signing certificate yet, Windows SmartScreen may ask before running. Click **More info → Run anyway** after verifying the SHA-256 checksum above.

**Does NetPulse inject DLLs into `explorer.exe`?**
No. NetPulse uses safe, zero-hook Win32 taskbar geometry docking so it never crashes or slows down Windows Explorer.

**How do automatic updates work?**
NetPulse checks `alien-software-development/NetPulse` GitHub Releases, downloads the latest `NetPulse-win-x64.zip`, replaces the app files cleanly, and restarts while preserving all your settings and usage history.

---

## Developer & Support

- **Developer / Publisher:** Alien Software Development
- **Website:** [https://aliensoftwaredevelopment.com](https://aliensoftwaredevelopment.com)
- **WhatsApp:** [+8801710978997](https://wa.me/8801710978997)
- **GitHub:** [https://github.com/alien-software-development](https://github.com/alien-software-development)
- **Latest Releases:** [https://github.com/alien-software-development/NetPulse/releases/latest](https://github.com/alien-software-development/NetPulse/releases/latest)
