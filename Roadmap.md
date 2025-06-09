# Konserve Roadmap

This page outlines planned features, improvements, and areas of development for Konserve.

---

## Core Goals

- Keep Konserve **simple**, **portable**, and **user-friendly**
- Avoid unnecessary dependencies or complexity
- Ensure backups can always be restored even without Konserve

---

## Planned Features

### Backup

- [ ] Optional compression (gzip or zstd) toggle
- [ ] Include file size summary before starting backup

### Restore

- [ ] Restore conflict resolution (overwrite/skip/rename options)
- [ ] Show estimated total size of restore selection

### Templates

- [ ] Autoload templates on launch

### UI/UX

- [ ] New icon
- [ ] Settings window where user can enable compression set autoload template etc

### Technical

- [ ] Cross-platform support (macOS/Linux) "fingers crossed i have motivation for this"
- [ ] Plugin support for custom backup logic (e.g. browser profiles, game configs)
- [ ] Built-in updater (check for new GitHub releases)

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

---
