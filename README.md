<p align="center"><img src="Nihilon-512.png" width="128" alt="Nihilon logo"></p>

<h1 align="center">Nihilon</h1>

<p align="center">
  <strong>A lightweight, beautifully crafted web browser for Windows.</strong><br>
  Designed and developed in Italy 🇮🇹
</p>

<p align="center">
  <a href="https://github.com/Oblivion0687/Nihilon/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Oblivion0687/Nihilon?label=latest&color=7c4dff"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078d4">
  <img alt="Architecture" src="https://img.shields.io/badge/arch-x64-555">
  <img alt="Engine" src="https://img.shields.io/badge/engine-WebView2%20(Chromium)-2ea44f">
  <a href="https://github.com/Oblivion0687/Nihilon/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/Oblivion0687/Nihilon/total?color=555"></a>
</p>

---

## About

**Nihilon** is an independent desktop browser for Windows 10 and 11, built with .NET and WPF on top of
Microsoft's WebView2 engine, the same Chromium-based engine that powers Microsoft Edge.

It aims to combine a polished, highly customizable interface with a small memory footprint.

Nihilon is designed and developed in Italy by an independent Italian developer.

> **Language:** the user interface is available in **English** and **Italian** (since version 0.11.0). New installations start in the language of Windows; you can change it any time in *Settings › General › Language*.

## Features

**Look and feel**
- Themes, a custom accent color, smooth animations and mods that restyle the whole browser
- A start page with animated backgrounds, your own images or videos, a clock, top sites and weather
- A background history: switch back to any of your last 12 backgrounds in one click
- Custom interface sounds, including your own audio files

**Performance**
- Inactive tabs are paused or unloaded automatically to save memory
- A configurable memory limit, and a built-in task manager (`Shift+Esc`)
- Optional hardware acceleration toggle

**Browsing**
- Extensions from the Chrome Web Store and Microsoft Edge Add-ons
- Split view, tab groups, saved sessions and reader mode
- Private windows (`Ctrl+Shift+N`), with per-extension private mode permission
- Address bar suggestions with inline autocompletion
- Per-site zoom and a full download manager
- Import from Opera GX, Opera, Brave, Chrome, Edge and Firefox (bookmarks, tabs and extensions)

**Built in**
- A sidebar with messaging apps and a music player, which can be detached as a floating mini player
- Automatic, digitally signed updates
- Can be set as the default browser for links and for `.html` and `.pdf` files
- An optional Claude panel (requires [Claude Code](https://claude.com/claude-code) and your own subscription)

## Privacy

Your browsing data (history, bookmarks, open tabs and settings) is stored locally on your PC.
Nihilon does not require an account.

## Installation

1. Download the latest `Nihilon-Setup-<version>.exe` from the
   [**Releases**](https://github.com/Oblivion0687/Nihilon/releases/latest) page.
2. Run the installer. No administrator rights are required.
3. The installer is not code-signed, so Windows SmartScreen may show
   *"Windows protected your PC"*. Click **More info** › **Run anyway**.

**Requirements:** Windows 10 (version 1809 or later) or Windows 11, 64-bit.
The WebView2 Runtime is already included in Windows 11. On Windows 10, the installer guides you to
Microsoft's download page if it is missing.

### Updates

Nihilon updates itself. It downloads new versions in the background and installs them when you close
the browser. Every update is digitally signed, and Nihilon only installs updates that carry a valid Nihilon
signature. You can choose to be asked first, or turn updates off, in **Settings › About**.

### Verifying your download

Each release lists the SHA-256 checksum of its installer. To check it, run this in PowerShell:

```powershell
Get-FileHash .\Nihilon-Setup-<version>.exe -Algorithm SHA256
```

The result must match the checksum shown on the release page.

### Uninstalling

Open **Windows Settings › Apps › Installed apps**, find **Nihilon** and choose **Uninstall**.
The uninstaller asks whether to delete your personal data too.

## Release assets

| File | Purpose |
|---|---|
| `Nihilon-Setup-<version>.exe` | The installer. This is the only file you need to download. |
| `aggiornamento.json`, `aggiornamento.json.sig` | Update manifest and its signature, used by the built-in updater. |

## License

Nihilon is free to download and use, but it is **not open source**. Copyright © 2026 Oblivion0687, all rights reserved.
Decompiling, modifying, redistributing or selling Nihilon is not allowed: please share the link to this page instead
of the installer. See [LICENSE](LICENSE) for the full terms.

Nihilon includes third-party components (.NET, Microsoft WebView2 SDK, SQLite, Mozilla Readability) that keep their own
licenses: they are listed in `THIRD-PARTY-NOTICES.txt` and in the `licenses` folder installed with Nihilon.

---

<p align="center">
  Made with care in Italy 🇮🇹<br>
  <sub>Nihilon is an independent project and is not affiliated with Opera, Microsoft, Google or Anthropic.
  All trademarks belong to their respective owners.</sub>
</p>
