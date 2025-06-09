# Using Konserve

This guide walks through how to use Konserve for creating backups and restoring them on another machine or user account.

---

## Launching Konserve

After downloading or building the binary, simply run the executable.

No installation is required. Konserve is fully portable.

---

## Creating a Backup

1. **Open Konserve**
2. Click the **"Add Folders"** or **"Add Files"** button to select what you want to back up.
3. (Optional) Click **"Save Template"** to store this selection for future use.
4. Choose a backup location using the **"Select Backup Directory"** button.
5. Press **"Create Backup"**

Konserve will create a `.tar` archive containing the selected files/folders and a `fingerprint.txt` for path mapping.

**Example output:**
```
backup_2025-06-10_12-00-00.tar
```

---

## Restoring a Backup

1. Open Konserve
2. Click **"Restore Backup"**
3. Select the `.tar` archive created earlier
4. A folder tree will appear showing the original structure
5. Check/uncheck the folders and files you want to restore
6. Click **"Restore selected"**

Konserve will automatically:
- Restore files to their original paths (or equivalent paths on the current user account)
- Adjust paths if restoring to a different Windows username

---

## Selective Restore Example

You can restore just one folder from a backup:

- Choose backup archive
- Uncheck everything else in the restore tree
- Check only the folder you want
- Confirm restore

---

## Tips

- Always restore from a verified `.tar` archive created by Konserve
- Templates are helpful for recurring backup tasks
- Backups are plain `.tar` files; they can be opened with 7-Zip or other archive tools if needed
- Backups adapt to different usernames automatically when restoring

---

Next: [Templates](./Templates)
