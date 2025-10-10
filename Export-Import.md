# Export & Import

Backup or migrate your configuration via file or Firefox Sync. Found under the Export/Import section in Options.

## Export to File
1. Click “Export to File”.
2. Grant the Downloads permission if prompted.
3. A JSON file named like `temporary-containers-settings-<timestamp>.json` is saved.

Permanent container specific references are stripped to avoid mismatched environments during import.

## Export to Firefox Sync
Stores a single export blob in extension sync storage (overwrites previous). Useful for keeping multiple Firefox profiles aligned.

## Import from File
1. Click “Import from File”.
2. Select a previously exported JSON.
3. Preferences overwrite existing ones. Permissions (notifications, history, bookmarks) must be re-enabled manually if needed.

## Import from Firefox Sync
Reads the stored export; you must confirm overwrite.

## Wipe Firefox Sync Export
Removes the stored export state. Local preferences unaffected.

## Good Practices
- Export after major configuration changes.
- Keep a versioned copy if maintaining different privacy profiles.
- Before filing issues, consider attaching (redacted) export to help reproduce problems.

## Related
- [General Settings](General-Settings)
- [Per-Domain Rules](Per-Domain-Rules)
