# Galileo Wiki

![Galileo logo](https://raw.githubusercontent.com/gordtulloch/Galileo/main/assets/images/logo.png)

**Galileo** is a cross-platform astrophotography imaging application for Windows, macOS, Linux and Raspberry Pi, built on [INDI](https://indilib.org/) and [ASCOM Alpaca](https://ascom-standards.org/AlpacaDeveloper/). It supports a mix of INDI and Alpaca devices, multiple piers per observatory, and multiple optical tubes and cameras per mount.

> Galileo is **pre-alpha**. It runs today, but some screens are still placeholders. The [README](https://github.com/gordtulloch/Galileo#status) lists what is built.

**Installing:** download the installer for your system (Windows `.exe`, macOS `.dmg`, Linux/Raspberry Pi `.AppImage`) from the [Releases page](https://github.com/gordtulloch/Galileo/releases). See [01. Installation](01.-Installation#install-galileo) for details and the install-from-source alternative.

## Articles

### Setup

| Article | What it covers |
|---|---|
| [01. Installation](01.-Installation) | What you need, installing and starting Galileo, installing an INDI server on macOS, Linux and Raspberry Pi, and bridging Windows ASCOM/COM drivers onto the network as Alpaca devices using ASCOM Remote. |
| [02. Getting Started](02.-Getting-Started) | A tour of the window, creating your Observatory and Pier, connecting equipment, and taking your first exposure. |
| [03. Setting up Equipment](03.-Setting-up-Equipment) | Camera, mount, filter wheel, focuser, rotator, optics, switches, flat panel, weather, dome and safety monitor. |

New here? Start with Installation, then Getting Started.

> **Help is built in.** This wiki is the overview; Galileo itself explains every control. Click the **?** beside a screen's title, press **F1**, or hover any control. See [Built-in Help](14.-Built-in-Help).

### User Manual

| Article | What it covers |
|---|---|
| [None](04.-Using-the-Star-Atlas) | Live planetarium view, finding and selecting objects, horizon overlay and its settings, mount reticle. |
| [05. Planning Functions](05.-Planning-Functions) | What's Up Tonight rankings, the deep-sky catalog, session authoring with blocks, the multi-night schedule calendar, and per-session quality history, plus the multi-Pier Dashboard. |
| [06. Imaging](06.-Imaging) | Live capture and preview, capture settings, histogram, live stacking, the Flats Assistant, and saving to the Library. |
| [None](07.-Using-the-Focus-Screen) | Automated autofocus, the HFR V-curve, manual focuser control, and the autofocus defaults. |
| [08. Guiding with PHD2](08.-Guiding-with-PHD2) | Connecting to PHD2, guide graph, drift and calibration plots, dithering. |
| [None](09.-Using-Plate-Solving) | Capture-and-solve, load-and-solve, sync and slew-to-target actions, ASTAP setup and solver settings. |
| [None](10.-The-Galileo-Image-Library) | Library folders and settings, image catalog, sessions, mappings, duplicate detection, object merging, and cloud backup. |
| [14. Built-in Help](14.-Built-in-Help) | The **?** button, F1, point-and-click help and hover text — detailed help for every control, offline, plus how to ask the community and report a problem. |
| [None](17.-Using-NodeConnect) | The NodeConnect plugin: keep the equipment and settings of several Galileo computers in step with a Master, send images to it, undo a sync; Connect Link and notifications. |
| [None](18.-Using-WebConnect) | The WebConnect plugin (early build): watch and operate the observatory from any web browser, approved on the Master; outreach events. |
| [19. Using MobileConnect for iOS and Android](19.-Using-MobileConnect-for-IOS-and-Android) | The MobileConnect apps (in design): operate the observatory from a tablet or phone; pairing, roles and outreach. |

### Appendices

| Article | What it covers |
|---|---|
| [Appendix A. Plugin Developers Guide](A.-Plugin-Developers-Guide) | Registering a device backend, session block, or UI panel (Science, Equipment, or a top-level section) and a dockable pane; the `PluginContext` surface (settings, site location); the first-party plugins as worked examples. |
| [Appendix B. Plugins Documentation](B.-Plugins-Documentation) | Installing and managing plugins, and the documentation for the VSTarget and AllSkyCam plugins. |
| [Appendix B1. Science — Variable Stars](B1.-Science-Variable-Stars) | AAVSO variable-star planning, aperture photometry, and submitting observations. |
| [Appendix B2. AllSkyCam](B2.-AllSkyCam) | The AllSkyCam plugin: the latest image and an animation from an indi-allsky all-sky camera, with an optional docked pane. |
| [Appendix B3. Skyshot Solver](B3.-Skyshot-Solver) | The Skyshot plugin: an optional blind plate solver, with its star index downloaded from Options. |
| [Appendix B4. INDI Server](B4.-INDI-Server) | The INDI Server plugin: install and run an INDI server on the Linux or macOS computer Galileo is on. |
| [Appendix B5. Tetra3 Solver](B5.-Tetra3-Solver) | The tetra3 plugin: ESA's offline solver, with star databases built for your optics. |
| [Appendix B6. Astrometry.net Solver](B6.-Astrometry.net-Solver) | The astrometry.net plugin: a local solve-field and the nova.astrometry.net web service. |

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

