# Galileo Wiki

![Galileo logo](https://raw.githubusercontent.com/gordtulloch/Galileo/main/assets/images/logo.png)

**Galileo** is a cross-platform astrophotography imaging application for Windows, macOS, Linux and Raspberry Pi, built on [INDI](https://indilib.org/) and [ASCOM Alpaca](https://ascom-standards.org/AlpacaDeveloper/). It supports a mix of INDI and Alpaca devices, multiple piers per observatory, and multiple optical tubes and cameras per mount.

> Galileo is **pre-alpha**. It runs today, but some screens are still placeholders. The [README](https://github.com/gordtulloch/Galileo#status) lists what is built.

**Installing:** download the installer for your system (Windows `.exe`, macOS `.dmg`, Linux/Raspberry Pi `.AppImage`) from the [Releases page](https://github.com/gordtulloch/Galileo/releases). See the [Getting Started Guide](01.-Getting-Started-Guide#install-galileo) for details and the install-from-source alternative.

## Articles

### Setup

| Article | What it covers |
|---|---|
| [01. Getting Started Guide](01.-Getting-Started-Guide) | Installing Galileo, creating your Observatory and Pier, connecting equipment, and taking your first exposure. |
| [02. Installing INDI](02.-Installing-INDI) | Installing an INDI server on macOS, Linux, and Raspberry Pi. |
| [03. Installing an ASCOM Alpaca Bridge](03.-Installing-an-ASCOM-Alpaca-Bridge) | Bridging Windows ASCOM/COM drivers onto the network as Alpaca devices using ASCOM Remote. |

New here? Start with the Getting Started Guide.

> **Help is built in.** This wiki is the overview; Galileo itself explains every control. Click the **?** beside a screen's title, press **F1**, or hover any control. See [Built-in Help](14.-Built-in-Help).

### User Manual

| Article | What it covers |
|---|---|
| [04. Star Atlas](04.-Star-Atlas) | Live planetarium view, finding and selecting objects, horizon overlay, mount reticle. |
| [05. Planning](05.-Planning) | What's Up Tonight rankings, the deep-sky catalog, session authoring with blocks, the multi-night schedule calendar, and per-session quality history, plus the multi-Pier Dashboard. |
| [06. Imaging](06.-Imaging) | Live capture and preview, capture settings, histogram, live stacking, the Flats Assistant, and saving to the Library. |
| [07. Focus](07.-Focus) | Automated autofocus, the HFR V-curve, and manual focuser control. |
| [08. Guiding](08.-Guiding) | Connecting to PHD2, guide graph, drift and calibration plots, dithering. |
| [09. Plate Solving](09.-Plate-Solving) | Capture-and-solve, load-and-solve, sync and slew-to-target actions, ASTAP setup. |
| [10. Library](10.-Library) | Image catalog, sessions, mappings, duplicate detection, object merging, and cloud backup. |
| [11. Equipment](11.-Equipment) | Camera, mount, filter wheel, focuser, rotator, optics, switches, flat panel, weather, dome and safety monitor. |
| [12. Science — Variable Stars](12.-Science-Variable-Stars) | AAVSO variable-star planning, aperture photometry, and submitting observations. |
| [14. Built-in Help](14.-Built-in-Help) | The **?** button, F1, point-and-click help and hover text — detailed help for every control, offline, plus how to ask the community and report a problem. |
| [15. Options](15.-Options) | The settings pages: horizon, planning, imaging, focus and solver defaults, Library, plugins. |
| [16. AllSkyCam](16.-AllSkyCam) | The AllSkyCam plugin: the latest image and an animation from an indi-allsky all-sky camera, with an optional docked pane. |
| [17. NodeConnect](17.-NodeConnect) | The NodeConnect plugin: keep the equipment and settings of several Galileo computers in step with a Master, send images to it, undo a sync. |

### Developer Guide

| Article | What it covers |
|---|---|
| [13. Plugin Developers Guide](13.-Plugin-Developers-Guide) | Registering a device backend, session block, or UI panel (Science, Equipment, or a top-level section) and a dockable pane; the `PluginContext` surface (settings, site location); the first-party plugins as worked examples. |

## Elsewhere in the project

| Resource | What it is |
|---|---|
| [README](https://github.com/gordtulloch/Galileo#readme) | Project overview, current status, screenshots and planned capabilities. |
| [Design documents](https://github.com/gordtulloch/Galileo/tree/main/docs) | Scope (PSD), requirements (SRS), architecture (SDD) and traceability (RTM). |
| [Changelog](https://github.com/gordtulloch/Galileo/blob/main/CHANGELOG.md) | What has changed, newest first. |
| [Contributing](https://github.com/gordtulloch/Galileo/blob/main/CONTRIBUTING.md) | Development setup, test conventions and the Contributor License Agreement. |
| [Discord](https://discord.gg/cnTuRwejd) | Community support: ask questions and get help from other users. |
| [Issues](https://github.com/gordtulloch/Galileo/issues) | Report a bug or request a feature. |

## License

Galileo is licensed under [GPL-3.0-or-later](https://github.com/gordtulloch/Galileo/blob/main/LICENSE). Copyright (C) 2025-2026 Gord Tulloch.

