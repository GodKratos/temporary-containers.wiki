# History Deletion Containers

Special temporary containers that delete visited URLs from global browser history when they are removed. Enable under Advanced > "Deletes History Temporary Containers" after acknowledging the warning.

## Enabling
1. Open Options > Advanced Settings > Deletes History.
2. Read the warning carefully. Grant the History permission when prompted.
3. After enabling, the option section becomes active.

## Key Options
- Automatically create: Replace normal temporary containers with history‑deleting ones globally (not recommended unless you fully accept history loss).
- Context Menu entries: Adds right‑click link/bookmark entries for opening directly in a history deletion container.
- Container Removal: Immediate or 15‑minute delayed removal (delay helps Undo Closed Tab).
- Isolation Overrides: Configure when isolation events should prefer history deletion containers over standard temporary containers.
- Mouse Click Modes: Force specific click types to spawn history deletion containers instead of regular ones.

## Shortcut
- Alt+P opens a new History Deletion Temporary Container tab (after feature is enabled).

## Important Behavior
- Deletion is per full URL string; visiting different article paths on the same domain won’t remove other paths unless identical.
- Deleting affects the entire browser history entry for that URL, not just within the container (Firefox limitation until container‑scoped history exists).
 
## Risks & Side Effects
Using these containers has irreversible global effects on your browsing history:
- Any URL you load in a history deletion container is removed from global Firefox history – even if you previously visited it outside the container earlier in the day.
- If you revisit the exact same URL later in a normal or permanent container it won’t appear in history suggestions because the entry was deleted.
- Bulk research (opening many result pages) can silently wipe useful history you expected to keep elsewhere.
- Undo Closed Tab only restores the tab – it does NOT restore already deleted history entries.
- Sync’d history removal propagates to other Firefox instances if you use Firefox Sync.

Mitigation tips:
- Use these containers surgically (single tab / single site tasks) instead of for general browsing.
- Prefer standard temporary containers + clearing history manually if you only need occasional cleanup.
- Disable the feature before general multi‑tab sessions to avoid accidental wide history loss.

## When to Use
- Highly sensitive one‑off browsing (finance, medical, research topics) where no record should persist.

## When NOT to Use
- Routine browsing (you’ll lose useful history and site suggestions).

## Related
- [Keyboard Shortcuts](Keyboard-Shortcuts)
- [Statistics](Statistics)
- [Privacy](Privacy)
