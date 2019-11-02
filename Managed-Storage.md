Preferences from the managed storage overwrite local preferences when the Add-on initializes. To add managed storage, create a file called `{c607c8df-14a7-4f28-894f-29e8722976af}.json` in one of the [supported locations](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Native_manifests#Manifest_location) in the [needed format](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Native_manifests#Managed_storage_manifests). The `data` key must contain a full preferences export.

Example:

`~/.mozilla/managed-storage/{c607c8df-14a7-4f28-894f-29e8722976af}.json`

with content

```json
{
  "name": "{c607c8df-14a7-4f28-894f-29e8722976af}",
  "description": "ignored",
  "type": "storage",
  "data":
  {
    "version": "1.4beta1",
    "date": 1572695327640,
    "preferences": {
      "automaticMode": {
        "active": true,
        "newTab": "created"
      },
      ...<rest of the export>...
    }
  }
}
```

