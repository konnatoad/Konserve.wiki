# Settings

The **Settings** tab in Konserve lets you customize the app’s backup and restore behavior for a streamlined experience.
**Some settings are marked as WIP (Work In Progress)**—these options appear in the interface but do not yet affect backup/restore behavior.
See the [Roadmap](./Roadmap) for up-to-date implementation status.

---

## Available Settings

### Default Backup Location  **(WIP)**

Choose a folder to use as the default destination for new backups.
*Currently UI-only does not yet save or use your selection for backups.*

---

### Enable Compression (.tar.gz) **(WIP)**

Toggle whether new backups are compressed using gzip.
When enabled, backups are stored as `.tar.gz` files for reduced disk usage.

*Note: Compression may slow down the backup process.*

---

### Compression Level **(WIP)**

Select the desired compression level for new backups:

- **Fastest**: Quick backups, larger files
- **Balanced**: Moderate speed and size
- **Maximum**: Smallest files, slowest backup

*Note: Compression level selection is UI-only until logic is fully implemented. See the Roadmap for status.*

---

### File Size Summary  **(WIP)**

Show (or hide) an estimated total size of your selection before backup starts.
*Currently UI-only actual file size calculation is planned but not yet active.*

---

### Conflict Resolution Mode  **(WIP)**

Choose how Konserve handles existing files when restoring:

- **Prompt**: Ask each time a conflict is found
- **Overwrite**: Always overwrite existing files
- **Skip**: Never overwrite, skip files that already exist
- **Rename**: Restore and rename files to avoid conflict

*Currently UI-only logic for handling conflicts is in development.*

---

### Autoload Last Used Template  **(WIP)**

Enable to have Konserve automatically load the most recently used template at startup.
*Currently UI-only autoload functionality is planned.*

---

### Enable Verbose Logging  **(WIP)**

Turn on detailed debug output for troubleshooting or support.
*Currently UI-only actual verbose logging is not yet implemented.*

---

### Check for Updates at Startup  **(WIP)**

Automatically check for new Konserve versions when the app starts.
*Currently UI-only update checking logic is not yet active.*

---

## Notes

- **Settings marked as WIP are not functional yet.**
  They may be enabled/disabled in the UI, but do not yet affect backup or restore operations.
- See the [Roadmap](./Roadmap) for details on UI vs. logic implementation status.
- Settings are stored per-user and persist between sessions (once implemented).

---

## Related

- [Using Konserve](./Using-Konserve)
- [Templates](./Templates)
- [Roadmap](./Roadmap)
