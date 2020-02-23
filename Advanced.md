## Deleting History

There's a feature that lets you open special Temporary Containers that automatically delete their History. It needs to be explicitly enabled in the options under "Advanced". It comes with a warning since Firefox doesn't support that feature fully [yet](https://bugzilla.mozilla.org/show_bug.cgi?id=1283320): Every Full Website URL that you visit (including path) will get completely removed from history, since it's not possible to get only the History for one Container yet. Make sure to read the warning and explanation carefully before using that feature.

## Cookies

Sometimes you might want to set and send a specific cookie even when browsing in a Temporary Container. The advanced Cookies feature lets you configure on which websites cookies should be set. Setting cookies can make you easier fingerprintable. Especially when they contain user/session-specific data. Avoid setting cookies if you can.

## Scripts

**Never add scripts from untrusted sources!** Sometimes you might want to execute scripts when browsing in a Temporary Container, to e.g. modify localStorage. The advanced Scripts feature lets you configure on which websites scripts should be executed. Executing scripts can make you easier fingerprintable. Avoid executing scripts if you can.

