## Isolation Notes

#### Navigating Always Isolation Exception

Some Websites (like e.g. GitHub in Repos) don't actually trigger a request (navigation) in the active Tab which could be canceled and reopened. Instead they use XHR or fetch to get new content, inject it into the website and then change the URL using window.location or pushState. In this case canceling the request and reopening in it a new Temporary Container is not possible.