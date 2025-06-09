# Welcome to the Konserve Wiki

This wiki provides technical documentation, usage guides, and developer notes for **Konserve**, a portable backup and restore tool for Windows.

If you're looking for the high-level project overview, please refer to the [README](../blob/master/README.md).

---

## Table of Contents

- [Using Konserve](./Using-Konserve)
- [Templates](./Templates)
- [Backup Format](./Backup-Format)
- [Restoration Logic](./Restoration-Logic)
- [Developer Setup](./Developer-Setup)
- [Troubleshooting](./Troubleshooting)
- [Changelog](./Changelog)
- [Roadmap](./Roadmap)

---

## What is Konserve?

Konserve is a backup utility that:

- Saves files and folders to `.tar` archives
- Stores original paths in a `fingerprint.txt` file
- Allows full or partial restoration on any machine
- Works without installation (fully portable)

Konserve is designed for quick backups during clean installs or system migrations, and supports minimal technical overhead.

