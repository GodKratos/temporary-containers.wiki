# Enable Debug Log

Debug logging records detailed extension activity in the browser console — useful when reporting an issue or investigating unexpected behaviour.

## Enabling Debug Logging

1. Open the extension **Options** (right-click the toolbar icon → Manage Extension → Preferences).
2. Go to **Advanced Settings**.
3. Under **Debug Logging**, click **Enable Debug Logging**.
4. The button turns red and its label changes to **Disable Debug Logging** to confirm it is active.

## Viewing the Console

Once logging is enabled, open the extension's developer console to see the output:

1. Open a new tab and navigate to `about:debugging#/runtime/this-firefox`
2. Scroll down to **Temporary Containers Plus** and click **Inspect**.
3. In the Developer Tools window that opens, select the **Console** tab.

You will see log entries as you browse. Reproduce the issue you want to investigate, then collect the output.

## Exporting a Log File

1. In the Console, right click in the console window and select **Save all Messages to File** to save the console content to a text file.
2. Attach the file to your GitHub issue by dragging it into the comment text box: https://github.com/GodKratos/temporary-containers/issues

> **Privacy note:** If you have configured proxies, the log will include proxy server details (host, port, protocol, and username) for each proxied request. Proxy passwords are not logged.

## Disabling Debug Logging

Go back to **Options → Advanced Settings → Debug Logging** and click **Disable Debug Logging**.
