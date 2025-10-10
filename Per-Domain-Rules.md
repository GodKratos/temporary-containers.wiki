# Per-Domain Rules

Override global isolation behavior for specific domain patterns.

## Domain Pattern
Matches the active tab’s domain. Formats:
- Exact: `example.com`, `www.example.com`
- Wildcard: `*.example.com` (does NOT match `example.com` itself)
- Advanced: `/^https?:\\/\\/example\\.com/foo/` (Regex between /slashes/ matches full URL)

## Always Open In Temporary Container
- Enabled: Any navigation into a matching domain (from non‑matching page or new tab) forces a new temporary container unless disabled by the two checkboxes.
- Disable if navigating from a Permanent Container: Skip rule when origin tab is permanent.
- Disable if navigating from a Temporary Container: Skip rule when origin tab already isolated.

## Navigation Action (URL Navigation)
How to treat navigation inside a tab already on (or moving toward) the domain:
- Use Global: Defer to Global Isolation setting.
- Never / Different from Domain / Different incl. Subdomains / Always (see Global Isolation for semantics).

## Mouse Click Actions
Middle / Ctrl+Left / Left each can override global rule individually with: Use Global, Never, Different from..., Always.

Prefer leaving clicks on “Use Global” unless a specific site needs stricter or looser behavior.

## Excluded Target Domains
Domain patterns that should not trigger isolation when clicked or navigated FROM this rule’s domain.

## Editing & Removing
Use Edit to modify; Remove deletes the rule. The Add button becomes “Save Changes” when editing.

## Best Practices
- Start with minimal rules—add only where global behavior is insufficient.
- Use wildcard + exact pair if you need both base and subdomains covered.
- Avoid broad regex unless absolutely necessary.

## Related
- [Global Isolation](Global-Isolation)
- [Isolation Notes](Isolation-Notes)
- [Getting Started](Getting-Started)
