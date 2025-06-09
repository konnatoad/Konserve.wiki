# Restoration Logic

This page explains how Konserve restores files from a `.tar` backup archive using the internal `restore_backup()` function.

---

## Fingerprint Verification

1. Konserve opens the `.tar` file and looks for `fingerprint.txt`.
2. It checks for a valid fingerprint line.
3. Parses UUID-to-path mappings in the format:

```
<UUID>: <original path>
```

If the fingerprint is missing or invalid, the restore is aborted.

---

## Path Mapping

- `fingerprint.txt` tells Konserve how to map UUIDs in the archive back to original file/folder paths.
- For each UUID or UUID.extension found in the archive, Konserve maps it to a real destination path.
- Paths are adjusted using `adjust_path()` to account for current usernames or environment differences (e.g., restoring from one PC to another).

---

## Selection Logic

If the user selects specific files/folders to restore:

- All selected paths are canonicalized (`\` → `/`)
- Konserve checks:
  - UUIDs of files/folders that match the selected names
  - Nested files inside those folders
- The list of matching archive paths is stored in `to_extract`.

If nothing is selected, everything is extracted.

---

## File Counting and Progress

Before restoring:
- Konserve counts total extractable files to track progress.
- Files are filtered according to `to_extract` (if applicable).

Progress is updated with every successfully extracted file.

---

## Extracting Files

For each entry in the archive:

- Skips `fingerprint.txt`
- If entry path matches something in `to_extract`:
  - Resolves target path based on UUID
  - Creates directories as needed
  - Unpacks the file or folder using `tar::Entry::unpack`

Restoration handles two types:
- `uuid/relative/path/to/file` for folder-based backups
- `uuid.ext` for single file entries

---

## Example Mapping

For this entry:
```
9f1c1234.../settings.json
```

With fingerprint:
```
9f1c1234...: C:\Users\tom\AppData\Roaming\example
```

The restored file will go to:
```
C:\Users\CURRENT_USER\AppData\Roaming\example\settings.json
```

---

## Safety Notes

- Konserve uses `create_dir_all()` to make sure folders exist before unpacking
- Unpacks only files selected by the user (if any)
- All paths are corrected for current system via `adjust_path()`

---

## Completion

When finished:
- Status is updated to `✅ Restore complete.`
- Progress bar is filled
- All matched files are written to their correct locations

---

Next: [Developer Setup](./Developer-Setup)
