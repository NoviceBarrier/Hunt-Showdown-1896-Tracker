# Hunt-Showdown-1896-Tracker

**Author:** NoviceBarrier

**Domain:** gaming-utilities

## Overview

Hunt‑Showdown‑1896‑Tracker is an open‑source companion for *Hunt: Showdown* that records in‑game events and visualizes player statistics. It runs alongside the game, collects data such as kills, deaths, team performance, and presents the information in a clean overlay. The project is intended for players who want deeper insight into their matches without modifying the game files.

## Features

- **Real‑time event logging** – captures kills, deaths, assists, and round outcomes as they happen.
- **Statistical dashboard** – shows aggregated data (K/D ratio, win rate, average damage, etc.) for the current session and historical runs.
- **Overlay display** – optional on‑screen panel that can be positioned, resized, and styled to match personal preferences.
- **Export & import** – save session data to JSON files and reload them for later analysis.
- **Configurable hotkeys** – assign custom keys for toggling the overlay, resetting stats, and exporting data.
- **Lightweight & non‑intrusive** – runs in the background with minimal impact on game performance.

## Installation

1. Download the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Extract the archive to a folder of your choice.

3. Run `HuntShowdownTracker.exe`. The first launch will create a configuration file (`config.json`) in the same directory.

## Usage

1. Launch *Hunt: Showdown* as usual.
2. Start the tracker before entering a match.
3. The overlay will appear (if enabled) showing live statistics.
4. Use the configured hotkeys to hide/show the overlay, reset the counters, or export the current data to a JSON file.

### Export Example

Press `Ctrl+E` → a file named `session_YYYYMMDD_HHMMSS.json` appears in the `logs` folder. Open it with any JSON viewer or import it back into the tracker for comparative analysis.

## Contributing

Contributions are welcome! If you’d like to add new features, fix bugs, or improve documentation, please:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/YourFeature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the changes and why they are useful.

Please follow the existing code style and include tests for any new logic.

## License

This project is licensed under the **MIT License** – see the `LICENSE` file for details.

---

*Enjoy deeper insight into your hunts!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```