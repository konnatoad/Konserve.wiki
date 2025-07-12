# Konserve Documentation

This wiki provides technical documentation and usage guides for **Konserve**, a Rust-based backup and restore tool with a GUI built using `eframe`.

Konserve creates portable `.tar` archives of selected folders and files and supports full or partial restoration on any Windows system.

---

## Table of Contents

- [Using Konserve](./Using-Konserve)
- [Settings](./Settings)
- [Templates](./Templates)
- [Backup Format](./Backup-Format)
- [Restoration Logic](./Restoration-Logic)
- [Developer Setup](./Developer-Setup)
- [Troubleshooting](./Troubleshooting)
- [Changelog](./Changelog)
- [Roadmap](./Roadmap)

---

## Quick Overview

- Select files/folders using the GUI
- Backups are saved as `.tar` archives with UUID mapping
- `fingerprint.txt` maps original paths to UUIDs
- Restores support partial selection using a collapsible folder tree
- Templates can be saved, loaded, and edited
- Logs are printed via `println!()` (only visible if console output is enabled)

---

Refer to the pages above for in-depth documentation.
