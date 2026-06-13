# Konserve Roadmap

This page outlines planned features, improvements, and areas of development for Konserve.

---

## Getting ready for v0.2.0 bump

The **v0.2.0 release** is the first major milestone for Konserve.  
This version focuses on adding real compression support and expanding platform compatibility.

### What v0.2.0 Will Bring

- **Zig-based `.tar.gz` compression**  
  Real compression support written in Zig, with selectable levels (`Fast`, `Normal`, `Maximum`).

- **Improved Linux support**  
  Ensure backups and restores work smoothly on Linux systems, including path adjustments and file dialog stability.

- **General polish**  
  Stability improvements and minor UI refinements.

### v0.2.0 Checklist

- [ ] **Implement .tar.gz compression in Zig**
  - [ ] Write compression logic in `main.zig`
  - [ ] Expose via `konserve_compress` FFI
  - [ ] Integrate with Rust `backup.rs`
  - [ ] Add UI toggle for compression level

- [ ] **Improve Linux support**
  - [ ] Fix path adjustments for Linux home directories
  - [ ] Test restore logic on Linux

- [ ] **General polish**
  - [ ] Add proper error messages for backup/restore failures
  - [ ] Review UI spacing and labels for clarity
  - [ ] Ensure GUI file pickers work reliably

- [ ] **Docs**
  - [ ] Add crate-level documentation (using `cargo doc`)
  - [ ] Document core modules (`backup`, `restore`, `helpers`)
  - [ ] Ensure public structs, enums, and functions are documented

---

## Core Goals

- Keep Konserve **simple**, **portable**, and **user-friendly**
- Avoid unnecessary dependencies or complexity
- Ensure backups can always be restored even without Konserve

---

## Planned Features

### Backup

- [ ] Optional compression logic for different compression levels (.tar.gz)
- [ ] File size summary calculation & display logic (show/hide file size before backup)
- [ ] Default backup location (persistence)

### Restore

- [ ] Restore conflict resolution logic (handle Prompt, Overwrite, Skip, Rename on conflict)
- [ ] Show estimated total size of restore selection logic (calculate and display)

### Templates

- [ ] Autoload last used template at startup logic (load template automatically)

### Logging / Updates

- [x] Enable verbose logging (debug output)
- [ ] Check for updates at startup

---

> **Note:** UI/UX checkboxes below only mean the interface/control exists,
> not that the feature works yet! See above for logic implementation status.

### UI/UX

> This section tracks interface elements only.

- [ ] New icon
- [x] Settings tab.
  - [x] Move template editing here
  - [X] Default backup location selector
  - [x] Enable compression (.tar.gz)
  - [x] Compression level (`Fastest`, `Balanced`, `Maximum`)
  - [x] File size summary toggle
  - [x] Conflict resolution mode (`Prompt`, `Overwrite`, `Skip`, `Rename`)
  - [ ] Autoload last used template
  - [x] Enable verbose logging (debug output)
  - [x] Check for updates at startup

### Technical

- [ ] Cross-platform support (macOS/Linux) "fingers crossed i have motivation for this"
- [ ] Plugin support for custom backup logic (e.g. browser profiles, game configs)
- [ ] Built-in updater (check for new GitHub releases)
- [ ] Optimize backup/restore performance
- [x] Add config support with auto load on startup

---

## Stretch Goals

- Built-in validator to check integrity of a backup archive

---

## Recently Completed

- [x] Path auto-adjustment for user profile changes
- [x] UUID mapping with fingerprint
- [x] Tree-view UI for restore selection
- [x] Template system for reusable backup sets
- [x] Simple progression bar / loading spinner
- [x] Lots more that i cba list here (:
