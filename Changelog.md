# Changelog

This page tracks all major changes and versions of Konserve using GitHub-native commit linking.

---

## [v0.1.6] - 2025-07-30  
[`dd65464`](https://github.com/konnatoad/Konserve/commit/dd65464)

### Major Changes
- **Project renamed:** from **KafkaBackup** to **Konserve**

### Added
- **Settings persistence:** Introduced `KonserveConfig` with save/load support  
- **New Settings options (all WIP):**
  - Compression toggle & level selection
  - Conflict resolution mode (Prompt / Overwrite / Skip / Rename)
  - Verbose logging
  - Automatic updates on startup
  - File size summary

### Changed
- Refactored helpers and restore logic with clearer comments and section dividers  
- Reorganized `backup.rs` and `restore.rs` for better maintainability  
- Improved readability in `main.rs` with logical UI section markers  
- Whitespace cleanup across UI code

### Version
- Bumped version to **v0.1.6**

---

## [v0.1.5b] - 2025-06-10  
[`edf9475`](https://github.com/konnatoad/Konserve/commit/edf9475e1db7a8f380e774170cd4ea043af0e358)

### Changed
- Progress UI now displays "Backing up..." or "Restoring..." using `.enumerate()`
- Cleaned up progress bar logic and replaced `.and_then(|x| Ok(...))` with `.map(...)` (Clippy fix)

---

## [v0.1.5] - 2025-06-08  
[`582879e`](https://github.com/konnatoad/Konserve/commit/582879e556ac45c9e1342aea2f9c434b5251e51e)

### Added
- `Progress` struct for live tracking during backup/restore
- Spinner during "Opening archive…" phase
- Rewritten `build_human_tree()` with fully checked default nodes
- Fingerprint stamping at build time for restore validation

### Improved
- Async restore prep to prevent UI freezes
- Gated debug output behind `RUST_LOG=debug`
- Clippy cleanup and improved error formatting

---

## [v0.1.4c] - 2025-06-07  
[`6dc4c29`](https://github.com/konnatoad/Konserve/commit/6dc4c293f4806c545cf0343384cc46f39ced373b)

### Fixed
- `.env` loading and fingerprint parsing improvements

---

## [v0.1.4b] - 2025-04-26  
[`f5ebfa0`](https://github.com/konnatoad/Konserve/commit/f5ebfa04cbd0920ed20cf1ef81038befa1eda08e)

### Improved
- Tar entries use UUID-based paths to avoid collisions
- Correctly sets file metadata and checksums
- Cleaner code structure and imports

---

## [v0.1.4] - 2025-04-19  
[`23f6903`](https://github.com/konnatoad/Konserve/commit/23f6903c5c7a2d6783b839fd5190f060ee4fe6bb)

### Major Changes
- Switched to `.tar` archive format from `.zip`
- Added UUID mapping for each top-level folder
- Improved fingerprint mapping and traceability

---

## [v0.1.3] - 2025-04-12  
[`bea2e9c`](https://github.com/konnatoad/Konserve/commit/bea2e9cc22acabf57fea3a94901b3bcb16c8f2bb)

### Added
- File selection tree for restore
- Switched to reading archive contents instead of fingerprint-only parsing

---

## [v0.1.2.1] - 2025-03-26  
[`0889d8b`](https://github.com/konnatoad/Konserve/commit/0889d8baf90617fdcab9754094191beed72ee943)

### Fixed
- Template editor alignment
- Path adjustment logic

---

## [v0.1.2] - 2025-03-26  
[`ee84c83`](https://github.com/konnatoad/Konserve/commit/ee84c835365cc3172af263abd2ceb2a65c463949)

### Added
- Template editing UI

---

## [v0.1.1] - 2025-03-24  
[`268aca1`](https://github.com/konnatoad/Konserve/commit/268aca1431de41fbdd79c1974d65767f647cf95e)

### Added
- Template support and path correction

---

## [v0.1.0] - 2025-03-23  
[`e450c7a`](https://github.com/konnatoad/Konserve/commit/e450c7a4ea6b90851134617d542fbfe4f20564f6)

### Initial Release
- Backup/restore with `fingerprint.txt`
- GUI via `eframe`
- Basic path mapping with UUIDs

