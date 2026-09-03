# Enterprise Managed Storage Configuration

Temporary Containers Plus includes comprehensive managed storage support for enterprise environments. Administrators can configure and lock extension settings through Firefox Enterprise Policies, providing centralized management across organizations.

## Key Features

- **Policy-based configuration management** - Configure settings through Firefox Enterprise Policy
- **Setting locking** - Prevent users from modifying critical security settings
- **Centralized deployment** - Deploy consistent configurations across organizations
- **Real-time policy updates** - Changes apply without extension restart
- **Cross-platform support** - Windows Group Policy, macOS profiles, and Linux policies

> **⚠️ IMPORTANT WARNING**
>
> **No Setting Validation**: The extension currently does not validate managed storage configurations. Invalid setting names, incorrect data types, or malformed values in your policy configuration will cause runtime errors and may prevent the extension from functioning properly.
>
> **Always verify your configuration** by testing in a development environment first and checking the browser console for errors after deployment.

## Quick Start

For detailed configuration instructions, templates, and enterprise deployment guides, see the **[Enterprise Documentation](https://github.com/GodKratos/temporary-containers/tree/main/docs/enterprise)** in the main repository:

- **[Complete Setup Guide](https://github.com/GodKratos/temporary-containers/blob/main/docs/enterprise/MANAGED_STORAGE.md)** - Step-by-step configuration for all platforms
- **[Configuration Schema](https://github.com/GodKratos/temporary-containers/blob/main/docs/enterprise/managed-storage-schema.json)** - Complete schema reference
- **[Example Configurations](https://github.com/GodKratos/temporary-containers/blob/main/docs/enterprise/managed-storage-example.json)** - Working configuration examples
- **[Policy Templates](https://github.com/GodKratos/temporary-containers/tree/main/docs/enterprise/policy-templates)** - Pre-built security configurations

## Basic Configuration Example

Modern managed storage configuration uses Firefox Enterprise Policy with the new extension ID:

### Windows Group Policy

```json
{
  "policies": {
    "3rdparty": {
      "Extensions": {
        "{1ea2fa75-677e-4702-b06a-50fc7d06fe7e}": {
          "version": "1.0.0",
          "policy_name": "Corporate Security Policy",
          "suppress_first_run_page": true,
          "locked_settings": ["automaticMode.active", "deletesHistory.active"],
          "preferences": {
            "automaticMode": {
              "active": true,
              "newTab": "created"
            },
            "container": {
              "namePrefix": "corp-tmp",
              "color": "blue",
              "removal": 300000
            },
            "deletesHistory": {
              "active": true,
              "automaticMode": "automatic"
            }
          }
        }
      }
    }
  }
}
```

## Keyboard Shortcut Configuration

The `commands` key lets you override or clear the extension's keyboard shortcuts centrally, without requiring per-machine changes via `about:addons`.

| Command name                              | Default shortcut |
| ----------------------------------------- | ---------------- |
| `new_temporary_container_tab`             | Alt+C            |
| `new_same_container_tab`                  | Alt+X            |
| `new_no_container_tab`                    | Alt+N            |
| `new_no_container_window_tab`             | Alt+Shift+N      |
| `new_temporary_container_tab_current_url` | Alt+O            |
| `new_no_history_tab`                      | Alt+P            |
| `toggle_isolation`                        | Alt+I            |

Set a command's value to a shortcut string to assign it, an empty string `""` to clear it entirely (no shortcut), or `null` to reset it to its manifest default.

```json
{
  "commands": {
    "new_temporary_container_tab": "Alt+Shift+C",
    "new_no_container_tab": "",
    "new_same_container_tab": null
  }
}
```

Shortcut strings must follow Firefox's key combination format: one or more modifiers (`Ctrl`, `Alt`, `Shift`, `MacCtrl`, `Command`, `Meta`) plus a key (letter, digit, or `F1`–`F12`). See [Firefox keyboard shortcut documentation](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/manifest.json/commands#shortcut_values) for the full syntax.

### Linux/macOS Configuration

For Linux, place the configuration in `/etc/firefox/policies/policies.json`. For macOS, use a configuration profile with the same structure.

## Advanced Configuration

For complex enterprise deployments requiring custom security policies, refer to the complete enterprise documentation which includes additional templates and configuration options for specific organizational requirements.

### Suppressing the First-Run Settings Page

By default, the extension opens the settings page automatically on first install. In managed deployments where the addon or its policy is redeployed at Firefox startup, this can cause the settings page to appear on every boot. Set `"suppress_first_run_page": true` at the top level of your policy to prevent this.

## Support

For enterprise support, configuration assistance, and additional templates, please refer to the [Enterprise Documentation](https://github.com/GodKratos/temporary-containers/tree/main/docs/enterprise) or contact the maintainers with your specific requirements.
