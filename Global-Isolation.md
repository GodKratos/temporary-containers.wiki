Configurations in `Global Isolation` apply to all Tabs unless overwritten by a specific `Per Domain Isolation` configuration.

## Navigating in Tabs should open new Temporary Containers

**`Always:`** Every Navigation in the active Tab will reopen in new Temporary Containers. ([There are exceptions](https://github.com/stoically/temporary-containers/wiki/Isolation-Notes#navigating-always-isolation-exception))

**`If the Navigation Target Domain does not exactly match the active Tabs Domain (Subdomains also get isolated):`** Will reopen Tabs in new Temporary Containers if the active Tab tries to navigate to a URL whose Domain does not exactly match the active Tabs Domain. Subdomains do not match exactly and hence get also isolated.

**`If the Navigation Target Domain does not match the active Tabs Domain (Subdomains won't get isolated):`** Will reopen Tabs in new Temporary Containers if the active Tab tries to navigate to a URL whose Domain does not match the active Tabs Domain. All Subdomains also match and hence won't get isolated.


## Mouse Clicks on Links should open new Temporary Containers

`Middle Mouse`, `Ctrl/Cmd+Left Mouse`, `Left Mouse`  

**`Always:`** Every clicked Link in the active Tab will reopen in new Temporary Containers.

**`If the clicked Link Domain does not exactly match the active Tabs Domain (Subdomains also get isolated):`** Will reopen clicked Links in new Temporary Containers if the clicked Link is a URL whose Domain does not exactly match the active Tabs Domain. Subdomains do not match exactly and hence get also isolated.

**`If the clicked Link Domain does not match the active Tabs Domain (Subdomains won't get isolated):`** Will reopen clicked Links in new Temporary Containers if the clicked Link is a URL whose Domain does not match the active Tabs Domain. All Subdomains also match and hence won't get isolated.


## Notes

#### Navigating Always Isolation Exception

Some Websites (like e.g. GitHub in Repos) don't actually trigger a request (navigation) in the active Tab which could be canceled and reopened. Instead they use XHR or fetch to get new content, inject it into the website and then change the URL using window.location or pushState. In this case canceling the request and reopening in it a new Temporary Container is not possible.