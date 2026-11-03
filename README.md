<div align="center">

<img src="src-tauri/icons/128x128.png" width="104" alt="MoonHunt logo" />

# MoonHunt

**A fast, lightweight download manager for the desktop.**

Multi-connection downloads, torrents, and media — in a small native app built with Tauri.

[![Release](https://img.shields.io/github/v/release/2sulraw/MoonHunt-DownloadManager?style=flat-square&color=4FC3F7)](https://github.com/2sulraw/MoonHunt-DownloadManager/releases)
[![Downloads](https://img.shields.io/github/downloads/2sulraw/MoonHunt-DownloadManager/total?style=flat-square&color=4FC3F7)](https://github.com/2sulraw/MoonHunt-DownloadManager/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-4FC3F7?style=flat-square)](https://github.com/2sulraw/MoonHunt-DownloadManager/releases)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](LICENSE)

[Features](#features) · [Install](#install) · [Extension](#browser-extension) · [Development](#development) · [Architecture](#architecture)

</div>

<img src="screenshots/screenshot.png" width="100%" alt="MoonHunt download manager showing an active download" />

<div align="center">
<sub>The Downloads view — dark theme, live speed, connection count, and per-file actions.</sub>
</div>

---

## Why MoonHunt

Most download managers are either a browser feature, an Electron app that eats a gigabyte,
or a command-line tool with a UI bolted on. MoonHunt is a native Tauri app that drives
**aria2** for throughput and **yt-dlp** for media, wrapped in a UI that stays out of the way.

It is small, it starts fast, and it keeps working while you do something else.

> **Early build:** MoonHunt is at `0.0.x`. Bugs happen — please
> [open an issue](https://github.com/2sulraw/MoonHunt-DownloadManager/issues) with what you
> were downloading and what went wrong.

## Features

| | Feature | What it does |
|---|---|---|
| ⚡ | **Multi-connection downloads** | Splits HTTP/FTP downloads across connections via aria2, with live speed, ETA, and per-file controls |
| 🧲 | **Torrents** | Add and manage `.torrent` downloads through the same queue |
| 🎬 | **Media downloads** | yt-dlp integration with format selection, JS-runtime solving, and optional FFmpeg merging |
| 🧩 | **Browser extension** | One-click handoff from Chrome/Firefox through a local bridge |
| 🗓️ | **Scheduling** | Queue downloads for later with a built-in date/time picker |
| 🗂️ | **Categories** | Group downloads and keep the queue organized |
| 📋 | **Clipboard capture** | Detects copied links and offers to add them |
| ✅ | **Hash verification** | Check finished files against a known hash |
| 🌐 | **Proxy support** | HTTP and SOCKS5 proxies with a live health check |
| 🔌 | **Addons** | Install community addons from a zip, folder, or URL |
| 🎨 | **Themes** | Polished dark and light modes, both contrast-tuned |
| 🌍 | **9 languages** | English, Farsi, French, Spanish, Portuguese, Russian, Japanese, Chinese, Arabic |
| 🪶 | **Low footprint** | Native shell, bundled aria2, SQLite history — no Electron |
| 🔄 | **In-app updater** | Checks GitHub releases and installs the right package |

## Install

Grab the latest installer from **[Releases](https://github.com/2sulraw/MoonHunt-DownloadManager/releases)**.
**aria2 is bundled** — there is nothing else to install.

### Windows

- `.exe` (NSIS installer) or `.msi`

### Linux

- `.deb` for Debian / Ubuntu / Mint / Pop!_OS
- `.rpm` for Fedora / RHEL / openSUSE
- `.AppImage` for any distribution

### Arch Linux

```bash
git clone https://github.com/2sulraw/MoonHunt-DownloadManager.git
cd MoonHunt-DownloadManager
makepkg -si
```

This installs `moonhunt` to `/usr/bin`. Launch it from your app menu or run `moonhunt`.

### AppImage

```bash
sudo pacman -S fuse2        # Arch; install libfuse2 on Debian/Ubuntu
chmod +x moonhunt_*.AppImage
./moonhunt_*.AppImage
```

The in-app updater picks the correct package for your system on the next release.

## Browser extension

The companion extension lives at
**[MoonHunt-Extension](https://github.com/2sulraw/MoonHunt-Extension)**.

- **Firefox:** install from [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/moonhunt-download-manager/)
- **Chromium:** load the unpacked build from the extension repo

It talks to MoonHunt over a local bridge, so links go straight into the queue.

## Development

### Prerequisites

- [Node.js](https://nodejs.org/) 18+
- [Rust](https://www.rust-lang.org/tools/install)
- [Tauri 2 prerequisites](https://v2.tauri.app/start/prerequisites/)

**Windows:** WebView2 ships with Windows 10/11.

**Linux** — install the Tauri packages for your distro:

| Distro | Packages |
|---|---|
| Arch / Manjaro | `webkit2gtk-4.1 libsoup3 gtk3 libappindicator-gtk3 librsvg patchelf base-devel` |
| Debian / Ubuntu / Mint / Pop | `libwebkit2gtk-4.1-dev libsoup-3.0-dev libgtk-3-dev libappindicator3-dev librsvg2-dev patchelf build-essential` |
| Fedora / RHEL / CentOS | `webkit2gtk4.1 libsoup3 gtk3 libappindicator-gtk3 librsvg2 patchelf gcc make` |
| openSUSE | `webkit2gtk4.1-devel libsoup-3_0-devel gtk3-devel libappindicator-gtk3-devel librsvg2-devel patchelf` |
| Void Linux | `webkit2gtk-4.1 libsoup3 gtk+3 libappindicator librsvg patchelf base-devel` |

`./build-linux.sh` auto-detects your distro and installs everything for you.

### Run

```bash
npm install
npm run tauri dev
```

### Test

```bash
npm test        # vitest
```

### Build

```bash
npm run tauri build
```

Installers land in `src-tauri/target/release/bundle/`. The build bundles `aria2c` as a
Tauri sidecar from `src-tauri/binaries/`.

## Architecture

```mermaid
flowchart LR
    subgraph Frontend
        UI[Vue 3 + Naive UI]
    end

    subgraph Backend
        IPC[Tauri IPC]
        Core[Rust core]
        DB[(SQLite)]
        Aria2[aria2 RPC]
        YT[yt-dlp]
    end

    Ext[Browser extension] --> Bridge[Local bridge]

    UI <--> IPC
    IPC <--> Core
    Core <--> DB
    Core <--> Aria2
    Core <--> YT
    Bridge <--> Core
```

```
src/                  Vue 3 frontend (views, components, composables, i18n)
src-tauri/src/
├── aria2/            aria2 RPC client + process lifecycle
├── db/               SQLite persistence
├── extension/        HTTP bridge for the browser extension
├── ytdlp/            yt-dlp integration
├── addon.rs          addon runtime
├── update.rs         GitHub-releases update check + installer
└── ...
public/               tutorials and static assets
```

## License

[GPL-3.0](LICENSE) © 2sulraw
