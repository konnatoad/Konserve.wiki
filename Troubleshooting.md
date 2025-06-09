# Troubleshooting

This page lists common issues you might encounter while using or developing Konserve, along with potential solutions.

---

## General

### Backup is stuck or not completing
- Check the terminal/log output for any error messages
- Ensure you have read access to all selected paths
- Make sure output destination is writable
- Avoid selecting massive folders (e.g., Steam library) unless intended

---

### Restore fails with "Invalid backup fingerprint."
- The `fingerprint.txt` may be missing or corrupt
- Ensure the `.tar` archive was created using Konserve
- Do not modify contents of the archive manually

---

### Nothing is being restored
- Double-check that you selected folders or files from the restore tree
- Verify the original paths exist or were correctly mapped
- Ensure you are not restoring from a template backup with missing paths

---

## Development

### "Cannot find include_bytes! path"
- Make sure `assets/icon.png` exists
- The `load_icon_image()` function uses a relative path from `assets/`

---

### Changes to template are not saving
- Ensure you clicked **"Save Template"**
- Verify the file has a `.json` extension and is not read-only
- Check the terminal for `serde_json` parse or write errors

---

### File or folder not restoring to the right place
- Konserve uses `adjust_path()` to resolve user-dependent directories
- Paths like `C:\Users\oldname\...` will map to the current user's profile
- You can inspect `fingerprint.txt` manually to confirm mappings

---

### "Permission denied" or "access denied" errors
- Run Konserve as Administrator if you're backing up/restoring system-level folders
- Ensure no antivirus or file lock is interfering with file access

---

### Debug logs not appearing
- Run Konserve from a terminal to view `println!()` output
- If you're using `#![windows_subsystem = "windows"]`, **comment it out** during development to allow terminal output:
  ```rust
  // #![windows_subsystem = "windows"]
  ```
- GUI apps on Windows with this attribute will suppress console output

---

## Still having issues?

- Open an issue on the GitHub repository with:
  - What you were trying to do
  - The operating system version
  - Steps to reproduce the issue
  - Any error output or logs

---

Next: [Changelog](./Changelog)
