# Actions Popup

The popup (enable under General: “Show popup when clicking the toolbar icon”) provides quick container operations for the current tab.

## Buttons
- Reopen Tab in a new Temporary Container: Closes the current tab and reopens its URL in a fresh temporary container.
- Convert Temporary Container to Permanent: Turns the current temporary container into a permanent one (keeps data beyond cleanup logic).
- Convert Permanent Container to Temporary: Reopens the current permanent container tab into a temporary container and discards linkage to the permanent container.

A button is disabled when the action is not applicable (e.g. converting a non‑temporary tab to permanent, or when the URL is not an http/https page).

## When to Use
- Reopen: You opened a sensitive site in the default or wrong container.
- Convert to Permanent: You decided a site should keep state/login long term.
- Convert to Temporary: You accidentally opened a site in a permanent container but want a one‑off isolated view.

## Related
- [General Settings](General-Settings)
- [Global Isolation](Global-Isolation)
