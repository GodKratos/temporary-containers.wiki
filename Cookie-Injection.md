# Cookie Injection

Configure specific cookies to be set for domains inside temporary containers. Found under Advanced > Cookie Injection.

## Purpose
Provide required authentication or preference cookies so a site functions without logging in manually each time—while still isolating other browsing to temporary containers.

## Risks
- Increases fingerprinting surface (predictable or unique values).
- Potentially re‑links isolated sessions if you reuse identifying cookies.

Prefer using site logins in permanent containers (with MAC) when ongoing state is expected. Use cookie injection for minimal, non‑unique preference values where possible.

## Adding a Cookie
1. Domain Pattern: `example.com` or `*.example.com` (wildcards don’t match the base domain; add both if needed).
2. Name & Value: Required.
3. URL: A fully qualified URL the cookie is valid for (scheme + domain).
4. Expand “Advanced Options” only if you need explicit attributes (path, SameSite, secure, etc.). Leave blank to let Firefox apply defaults.
5. Click “Add Cookie”.

Cookies are grouped per domain pattern. Edit or remove entries inline.

## Editing
Click “Edit” next to a cookie, adjust fields, then save. Domain pattern is locked to avoid misclassification (remove & re‑add to change pattern).

## Best Practices
- Avoid session tokens unless absolutely necessary.
- Prefer setting only what differs from default attributes.
- Review periodically and remove unused patterns.

## Related
- [Script Injection](Script-Injection)
- [History Deletion Containers](History-Deletion)
- [Per‑Domain Rules](Per-Domain-Rules)
