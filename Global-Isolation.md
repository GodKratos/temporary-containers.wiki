Isolation lets you configure cases where navigating in tabs or mouse clicks on links should open new Temporary Containers instead of just navigating to the target domain, hence isolating the origin domain.

> Prefer using [Automatic Mode](General-Settings#automatic-mode) first. Automatic Mode opens every new unassigned tab in a fresh Temporary Container before the first page loads, which already covers the core isolation goal for most users. With Automatic Mode enabled, many people can leave the Global Isolation "Navigation" and "Mouse Click" settings at their defaults unless they need extra re-isolation when moving between different domains inside the *same* tab session.

## Navigation

### Target Domain

#### Never
No isolation applies.

#### Different from Tab Domain & Subdomains
Will reopen Tabs in new Temporary Containers if the active Tab tries to navigate to a URL whose Domain does not match the active Tabs Domain. All Subdomains also match and hence won't get isolated.

#### Different from Tab Domain
Will reopen Tabs in new Temporary Containers if the active Tab tries to navigate to a URL whose Domain does not exactly match the active Tabs Domain. Subdomains do not match exactly and hence get also isolated.

#### Always
Every Navigation in the active Tab will reopen in new Temporary Containers.

### Notes
- [Not every website navigation is actually a browser navigation which can get isolated](Isolation-Notes#navigating-in-tabs-isolation-exceptions)
- Navigating in tabs also covers mouse clicks (since it's a navigation), so you might not need to configure mouse clicks, unless you want a more strict configuration for a specific mouse click. Navigating in tabs is also more reliable, so you should prefer that if possible.

## Mouse Click

`Middle Mouse`, `Ctrl/Cmd+Left Mouse` and `Left Mouse`

#### Never
No isolation applies.

#### Different from Tab Domain & Subdomains
Will reopen clicked Links in new Temporary Containers if the clicked Link is a URL whose Domain does not match the active Tabs Domain. All Subdomains also match and hence won't get isolated.

#### Different from Tab Domain
Will reopen clicked Links in new Temporary Containers if the clicked Link is a URL whose Domain does not exactly match the active Tabs Domain. Subdomains do not match exactly and hence get also isolated.

#### Always
Every clicked Link in the active Tab will reopen in new Temporary Containers.


### Notes
- [Not all Mouse Clicks can get catched](Isolation-Notes#mouse-clicks-exception).

## Exclude Permanent Containers

Permanent containers added here are excluded from Isolation.

## Exclude Target Domains

[Domain Patterns](https://github.com/stoically/temporary-containers/wiki/Per-Domain-Isolation#domain-pattern) added here are excluded from Isolation.

---

### General Notes
- `Navigation` and `Mouse Click` in `Global Isolation` apply to all Tabs unless overwritten by a specific [`Per Domain Isolation`](Per-Domain-Isolation) configuration. `Exclude Permanent Containers` and `Exclude Target Domains` can't get overwritten.