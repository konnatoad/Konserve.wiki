# Konserve Roadmap

This page outlines planned features, improvements, and areas of development for Konserve.

---

## Getting ready for v0.2.0

The **v0.2.0 release** is the next major milestone for Konserve.  
This version focuses on adding real compression support and expanding platform compatibility.

### What v0.2.0 Will Bring

- **`.tar.gz` compression**  
  Selectable compression levels (`Fast`, `Normal`, `Maximum`).

- **Improved Linux support**  
  Ensure backups and restores work smoothly on Linux systems, including path adjustments and file dialog stability.

- **General polish**  
  Stability improvements and minor UI refinements.

### v0.2.0 Checklist

- [ ] **Implement .tar.gz compression**
  - [ ] Write compression logic
  - [ ] Integrate with `backup.rs`
  - [ ] Add UI toggle for compression level

- [ ] **Improve Linux support**
  - [ ] Fix path adjustments for Linux home directories
  - [ ] Test restore logic on Linux

- [ ] **General polish**
  - [x] Add proper error messages for backup/restore failures
  - [x] Review UI spacing and labels for clarity
  - [x] Ensure GUI file pickers work reliably

- [ ] **Docs**
  - [x] Add crate-level documentation (using `cargo doc`)
  - [x] Document core modules (`backup`, `restore`, `helpers`)
  - [x] Ensure public structs, enums, and functions are documented

---

## Core Goals

- Keep Konserve **simple**, **portable**, and **user-friendly**
- Avoid unnecessary dependencies or complexity
- Ensure backups can always be restored even without Konserve

---

## Planned Features

### Backup

- [ ] Optional compression (.tar.gz) with selectable levels
- [ ] File size summary — show total size before backup
- [x] Default backup location (persistence)
- [x] Backup name modes (timestamp or fixed custom name)

### Restore

- [x] Conflict resolution (Prompt, Overwrite, Skip, Rename)
- [ ] Show estimated total size of restore selection

### Templates

- [ ] Autoload last used template at startup

### Logging / Updates

- [x] Verbose logging (debug output to file)
- [x] Crash logging (errors and panics logged to `konserve-crash.log`)
- [ ] Check for updates at startup

---

## UI/UX

- [x] Settings tab
  - [x] Default backup location selector
  - [x] Backup name mode (timestamp / fixed name)
  - [x] Conflict resolution mode (Prompt, Overwrite, Skip, Rename)
  - [x] Save to exe directory toggle
  - [x] Enable verbose logging
  - [ ] File size summary toggle *(WIP — UI only)*
  - [ ] Check for updates on startup *(WIP — UI only)*
  - [ ] Autoload last used template *(WIP — UI only)*

---

## Technical

- [ ] Cross-platform support (macOS/Linux)
- [ ] Plugin support for custom backup logic (e.g. browser profiles, game configs)
- [ ] Built-in updater (check for new GitHub releases)
- [x] Optimized release binary size
- [x] Config support with auto load on startup
- [x] App conflict detection (detects locked apps before backup)

---

## Stretch Goals

- Built-in validator to check integrity of a backup archive

---

## Recently Completed

- [x] Conflict resolution on restore (Prompt, Overwrite, Skip, Rename)
- [x] App conflict detection — prompt to close or skip locked apps before backup
- [x] Crash logging and panic hook
- [x] Verbose debug logging to file
- [x] Status bar consistency fixes
- [x] Backup name modes (timestamp / fixed name with overwrite prompt)
- [x] Path auto-adjustment for user profile changes
- [x] UUID mapping with fingerprint
- [x] Tree-view UI for restore selection
- [x] Template system for reusable backup sets
- [x] Progress bar and loading spinner
