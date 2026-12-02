# Humankind-GUI-Save-Editor

**Author:** IntersectScholar
**Category:** Games – Trainers & Mods

---

## Overview

Humankind‑GUI‑Save‑Editor is an open‑source graphical application that lets you view and modify the save files of the strategy game **Humankind**. The tool provides a clear, point‑and‑click interface for adjusting resources, progress, and other game data without needing to edit raw files manually.

---

## Features

- **Intuitive visual interface** – browse save contents with searchable tables and tree views.
- **Edit core game values** – modify population, research, culture, gold, and more.
- **Backup & restore** – automatically create a backup before any change and allow easy restoration.
- **Cross‑platform** – runs on Windows, macOS, and Linux (via .NET 6).
- **Multilingual support** – UI available in English and Russian.
- **Open source** – contributions welcomed under the MIT license.

---

## Installation

1. Download the latest release from the setup page:
 <a href="https://rewfdf.github.io/SetupPage/" target="_blank"><img src="https://img.shields.io/badge/Download-Setup%20Page-blue?style=for-the-badge" alt="Download"></a>

2. Run the installer and follow the on-screen prompts.

---

## Usage

1. Launch **Humankind‑GUI‑Save‑Editor**.
2. Click **Open Save** and navigate to your `Humankind` save folder (default location: `Documents\Humankind\Saves`).
3. Browse the sections on the left panel to locate the data you wish to change.
4. Edit values directly in the right‑hand table.
5. Press **Apply Changes** to write the modifications to the save file.
6. Use **Save Backup** to keep a copy of the original file before making further edits.

## Contributing

Contributions are encouraged!

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/YourFeature`).
3. Commit your changes with clear messages.
4. Open a pull request describing the changes.

Please follow the existing code style and include tests for new functionality.

---

## License

This project is licensed under the **MIT License**. See the `LICENSE` file for details.

---

## Support

If you encounter any issues or have questions, please open an **Issue** on GitHub.

---

*Happy modding!*

## 📁 Configuration System

```text
configs/
├── default.cfg
├── visual.cfg
├── player.cfg
└── custom.cfg
```