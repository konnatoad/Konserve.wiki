# Changelog

This page tracks all major changes and versions of Konserve.

## [v0.1.13] - 2026-xx-xx TBA

### Added

- TBA

### Fixed

- TBA

---

## [v0.1.12] - 2026-07-22

### Added

- Conflict resolution prompt now offers 'overwrite all' etc. one choice can apply to every remaining conflict in a restore instead of prompting per file.

### Fixed

- Restoring a folder no longer treat directories as conflict. dirs are created directly instead of triggering resolution prompts or renamed into empty decoy folders.
- Restore progress bar now reflects real progress.
- Fixed glyph in the backup name preview that failed to render.

### Performance

- Archive scans now seek past skipped file content instead of reading and discarding it. faster restore and partial restores on large backups.

---

## [v0.1.11] - 2026-07-01

### Added

- Dropping a file/folder onto the dropzone now fills the path field directly
- Dropzone highlights while hovering a dragged file/folder
- Template saving/loading now reads and writes next to the exe instead of appdata
- App conflict scan now only prompts for apps actually locking the backup path, using restart manager lock detection

### Fixed

- Settings save failures now show an error instead of failing silently
- File dialogs default to the exe root
- Relaunch no longer hangs on `relaunch_rx`, and only relaunches apps that were actually killed
- Deduplicated sub-processes in app conflict detection
- Replaced `wmic` process killing with PowerShell, with a relaunch prompt afterward
- Crash log is only created on first write instead of at startup

### Changed

- Config saving moved from appdata to exe root
- Restart/relaunch status routed through a poison-safe `set_status` helper; relaunch failures now surface to the user
- Backup no longer panics on a `strip_prefix` mismatch; fingerprint unwrap made safe
- Crash dump output split from the crash log
- Locked file metadata reads are now skipped instead of failing
- `eframe` bumped to 0.35.0; dependencies and `Cargo.lock` now tracked for reproducible CI builds

### Performance

- Reduced allocations, repaint rate, and tar I/O calls during restore

---

## [v0.1.10] - 2026-06-25

### Added

- **Conflict resolution on restore** — fully implemented Prompt, Overwrite, Skip, and Rename modes
- **App conflict detection** — detects apps that may lock files before backup (Discord, Steam, OBS, Spotify, Zen Browser); offers to close them or skip locked files
- **Crash logging** — errors and panics are written to `konserve-crash.log` next to the exe; always on, no toggle required
- **Verbose logging** — debug output now fully functional, writes timestamped entries to `konserve.log`

### Fixed

- Status bar now clears correctly when cancelling restore, switching tabs, or completing an archive open
- Restore editor Cancel button now resets all state cleanly

### Changed

- Release binary size optimized (`opt-level = "z"`, `lto = true`, `codegen-units = 1`, `panic = "abort"`)
- Dependencies bumped to latest compatible versions

---

## [v0.1.9] - 2026-06-22

### Fixed

- Window no longer touches screen edges (added margin)
- Restore folder selection now restores all files when a top-level folder is selected
- Warning shown when restoring untrusted archives
- Resolved all Clippy warnings

### Performance

- Eliminated redundant archive passes and O(n×m) path matching during restore

---

## [v0.1.8] - 2026-06-10

### Added

- Timestamp format dropdown with 18 presets for backup naming
- Fixed backup name mode — use a custom name with overwrite confirmation

### Fixed

- Default backup location layout
- Allow switching back from fixed name to timestamp mode

---

## [v0.1.6] - 2025-07-30  

[`dd65464`](https://github.com/konnatoad/Konserve/commit/dd65464)

### Major Changes

- **Project renamed:** from **KafkaBackup** to **Konserve**

### Added

- **Settings persistence:** Introduced `KonserveConfig` with save/load support
- **New Settings options:**
  - Conflict resolution mode (Prompt / Overwrite / Skip / Rename)
  - Verbose logging
  - Automatic updates on startup *(WIP)*
  - File size summary *(WIP)*

### Changed

- Refactored helpers and restore logic
- Reorganized `backup.rs` and `restore.rs` for better maintainability
- Improved readability in `main.rs`

---

## [v0.1.5b] - 2025-06-10  

[`edf9475`](https://github.com/konnatoad/Konserve/commit/edf9475e1db7a8f380e774170cd4ea043af0e358)

### Changed

- Progress UI now displays "Backing up..." or "Restoring..."
- Cleaned up progress bar logic (Clippy fixes)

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
