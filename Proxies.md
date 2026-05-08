# Proxy Assignment

Temporary Containers Plus can automatically assign a proxy to each new temporary container. Each container then routes all its traffic through that proxy for its entire lifetime, keeping browsing sessions isolated at both the container and network level.

## How It Works

When a new temporary container is created, the extension assigns one proxy from your configured list (randomly or sequentially, depending on your chosen mode). Every request made from that container is routed through the assigned proxy via Firefox's built-in proxy API. The proxy assignment is stored with the container and persists until the container is deleted.

The active proxy for the current tab is shown as a tooltip on the toolbar icon. You can also enable the address bar icon in the Proxies settings to see it there.

## Requirements

- The **"Access browser proxy settings"** optional permission must be granted. You will be prompted to grant it the first time you enable the feature.
- Proxies must be reachable from your network.

> **Security note:** Proxy credentials are stored locally in plain text in extension storage. Only configure proxies you trust.

## Enabling the Feature

1. Open the extension **Options** (right-click the toolbar icon > Manage Extension > Preferences).
2. Go to the **Proxies** section.
3. Read and accept the security notice by ticking the checkbox. Firefox will prompt you to grant the proxy permission.
4. Once enabled, the rest of the Proxies settings become active.

## Assignment Modes

| Mode           | Behaviour                                                                |
| -------------- | ------------------------------------------------------------------------ |
| **Disabled**   | Proxies are configured but not automatically assigned to new containers. |
| **Random**     | Each new container is assigned a random enabled proxy from your list.    |
| **Sequential** | Proxies are assigned in list order, cycling back to the top.             |

Change the mode with the **Assignment Mode** dropdown. Existing containers keep whichever proxy they were assigned at creation.

## Adding Proxies Manually

Use the **Add Proxy** form:

| Field        | Notes                                                                         |
| ------------ | ----------------------------------------------------------------------------- |
| **Protocol** | `HTTP`, `HTTPS`, `SOCKS4`, or `SOCKS5`                                        |
| **Host**     | Hostname or IP address of the proxy server                                    |
| **Port**     | Port number (1–65535)                                                         |
| **Username** | Optional — leave blank for unauthenticated proxies                            |
| **Password** | Optional                                                                      |
| **Label**    | Optional friendly name shown in the proxy list (e.g. `US East` or `Work VPN`) |

Click **Add Proxy** to save. The proxy appears in the **Configured Proxies** list immediately.

## Importing a Proxy List

For bulk setup, click **Import from File** or **Paste Proxies**.

### Plain Text Format

One proxy per line. Supported formats:

```
# Lines starting with # are ignored

# host:port only (protocol defaults to HTTP)
192.168.1.1:8080

# protocol://host:port
https://proxy.example.com:8080

# protocol://username:password@host:port
socks5://alice:secret@proxy.example.com:1080
```

`socks` is treated as `socks5`.

### CSV Format

Comma- or semicolon-separated. An optional header row is detected automatically if it contains the words `host`, `protocol`, or `port`. Without a header row, columns are assumed to be in the order: `protocol, host, port, username, password, label`.

```csv
protocol,host,port,username,password,label
https,proxy1.example.com,8080,alice,secret,US East
socks5,proxy2.example.com,1080,,,EU West
```

### File Import

Click **Import from File** and select a `.txt` or `.csv` file. All recognised entries are added to the existing list (duplicates are not removed automatically).

## Managing the Proxy List

The **Configured Proxies** table shows all entries. For each proxy you can:

- **Enable / disable** using the checkbox. Disabled proxies are skipped during assignment but stay in the list.
- **Edit** — opens the entry in the form above so you can change any field.
- **Remove** — permanently deletes the entry.
- **Remove All** — clears the entire list (there is no undo).

Proxies already assigned to open containers continue to be used by those containers even if disabled or removed — the assignment is stored in the container and only takes effect for new containers.

## Protocol Notes

### HTTP and HTTPS Proxies

Credentials are sent as a `Proxy-Authorization: Basic …` header. If the proxy issues a 407 authentication challenge (for example after an idle timeout), the extension automatically supplies credentials without showing a browser login dialog.

### SOCKS4

No authentication. DNS resolution is done by the proxy (`proxyDNS: true`).

### SOCKS5

Username and password are negotiated at the TCP level during the SOCKS5 handshake. DNS resolution is done by the proxy.

## Troubleshooting

**Proxy not being used / requests going direct**

- Check that the proxy is enabled in the list.
- Check that the assignment mode is not set to **Disabled**.
- Containers that existed before proxy assignment was enabled will not have a proxy assigned. Open a new tab to get a fresh container.

**Proxy auth dialog still appearing**

- Confirm the username and password in the proxy entry are correct.
- If the dialog appears on the _first_ connection, the credentials may be wrong.

**"Unable to find the proxy server" error**

- The proxy host or port may be incorrect, or the proxy server is offline.
- Refreshing the page will retry through the same proxy.

**Need more detail?**
Enable debug logging (Advanced Settings > Debug Logging) and check the browser console for `[proxy]` log lines. See [Debug Log](Debug-Log) for instructions.
