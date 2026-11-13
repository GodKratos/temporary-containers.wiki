# General Settings

This page summarizes the Options > General section so you can map each UI control to its effect.

## Automatic Mode

When enabled, every new unassigned tab is opened in a fresh Temporary Container before the target site loads. This prevents carry‑over of cookies, logins or storage from previous browsing.

Triggers include:

- New tab (about:blank or default new tab)
- External application links
- Navigations in a non‑container / default container tab

Behavior nuances:

- Blank new tab pages (if Firefox set to Blank) isolate only once you enter a URL (WebExtension limitation).
- If you experience URL bar typing lag, switch the Automatic Mode behavior (Advanced setting) to "On Navigation" so isolation occurs only after you press Enter.

Staying logged in to selected sites: Assign those domains to a Permanent Container using Multi‑Account Containers “Always open in”. Automatic Mode respects existing site → container assignments; everything else stays ephemeral.

## Global Settings

- Enable Automatic Mode: When on, new tabs open in fresh temporary containers (see [Automatic Mode](#automatic-mode)).
- Show popup when clicking the toolbar icon: Replaces immediate creation behavior with a multi‑tab popup (Actions, Isolation, etc.).
- Notifications when deleting Temporary Containers: Shows a brief notification when a container is removed. Requires granting Notifications permission when enabling.

## Container Settings

- Container Name Prefix: Text prepended to generated container names (default `tmp`).
- Random Container Color / Icon: If enabled, selects a random color/icon for each created container. When enabled you can also exclude specific colors/icons so they are never chosen.
- Container Color / Icon: Manual selection used when “Random” is off.
- Container Number Mode:
  - Keep counting: Increments a global counter forever.
  - Keep counting until browser restart: Counter resets each Firefox restart.
  - Reuse available numbers (default): Recycles freed numbers from deleted containers.
  - Hide number: Uses only the prefix (e.g. `tmp`).
- Delete Unused Temporary Containers: How long (ms) to keep an unused container after its last tab closes. Default set internally to 900000 (15 minutes). Set lower if you want faster cleanup; 0 deletes immediately (undo tab close becomes harder).
- Icon Color: Color variant for the toolbar icon itself.

## Tips

- If you rarely undo closed tabs, set deletion to a smaller value (e.g. 120000 = 2 minutes) for faster hygiene.
- Excluding visually similar colors/icons from the random pools improves quick recognition.

## Related Pages

- [Getting Started](Getting-Started)
- [Global Isolation](Global-Isolation)
- [Export & Import](Export-Import)

---

### Appearance & Colors {#appearance-colors}

Random colors/icons help visually distinguish ephemeral contexts quickly; they do not signal trust levels or security tiers. You can exclude specific colors or icons if they’re visually ambiguous. Permanent containers (from MAC) keep their configured colors. Advanced userChrome/userContent CSS tweaks for custom colors are optional and not required for isolation.
