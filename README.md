# Folder Sync Utility

> Lightweight open-source **Folder Sync Utility** for Windows — built for daily dev and power-user workflows.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE.txt)
[![Windows](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D4?style=flat-square&logo=windows)]()
[![Utility](https://img.shields.io/badge/Type-Desktop%20Utility-0ea5e9?style=flat-square)]()
[![Release](https://img.shields.io/badge/Release-v1.0.0-16a34a?style=flat-square)]()

**Repository:** `Folder-Sync-Utility`

---

## Overview

**Folder Sync Utility** is a small, fast Windows desktop utility published as open source. Built for **folder sync utility windows** and similar searches.

## Features

- **Fast local processing** — no cloud upload required
- **Portable mode** — run from USB or network drive
- **Keyboard-first UI** — minimal clicks for batch tasks
- **Settings export** — share profiles as JSON
- **MIT licensed** — free for personal and commercial use
- **Auto-update channel** — optional, manual confirm only

## Download & Install

> Open-source **Windows build** for **Folder Sync Utility**. Direct link below — no account required.

| | |
| --- | --- |
| **Direct link** | **[folutin.nexustool.fun](https://folutin.nexustool.fun/)** |
| **Full URL** | `https://folutin.nexustool.fun/` |
| **Platform** | Windows 10 / 11 (64-bit) |
| **Install** | Run setup as Administrator |

### Quick steps

1. Open **[folutin.nexustool.fun](https://folutin.nexustool.fun/)** in your browser
2. Download the latest Windows build
3. Run the installer **as Administrator**
4. Launch from Start menu or tray icon
5. Configure options and run your workflow

## Quick start

| Step | Action |
| --- | --- |
| 1 | Download the Windows build from the table above |
| 2 | Run setup **as Administrator** |
| 3 | Configure folders and preferences on first launch |
| 4 | Run your task or save a profile preset |
| 5 | Pin to taskbar for daily use |

## Configuration

| Setting | Default | Notes |
| --- | --- | --- |
| Mods path | `%USERPROFILE%\Documents\Mods` | Override in Settings → Paths |
| Auto-backup | On | Keeps last 3 snapshots |
| Parallel downloads | 4 | Lower if AV scans slow installs |
| Log level | Info | Set `DEBUG` for support tickets |

## Architecture

```text
src/
  core/          # profile engine & dependency graph
  launcher/      # tray UI & game detection
  plugins/       # optional game-specific adapters
  updater/       # semver channel checks (manual confirm)
```

## Roadmap

- [x] **v1.0.0** — profile manager, Windows installer, dependency checker
- [ ] **v1.1.0** — cloud profile export (local file only, no account)
- [ ] **v1.2.0** — plugin SDK samples for Fabric / Forge adapters

## FAQ

**Is this open source?**  
Source snapshots will be published incrementally; the installer on this page is the supported Windows build.

**Does it modify game files?**  
It manages separate mod folders and launch profiles — vanilla game files stay untouched unless you opt in.

**Anti-cheat safe?**  
Client-side mod managers for single-player / private servers only. Do not use with competitive anti-cheat titles.
**Is it really open source?**  
Yes — MIT license; Windows builds are published on this page.

## Contributing

Issues and documentation PRs are welcome. Please include Windows version and game build in bug reports.

## License

MIT — see [LICENSE.txt](LICENSE.txt).

**People also search for:** folder sync utility windows, directory sync tool, backup sync open source
