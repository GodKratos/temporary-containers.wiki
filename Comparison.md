### Private Windows

If you open “Private Windows” in Firefox, all tabs that you open within Private Windows (even multiple ones)  use the same underlying container and accept first-party and third-party cookies. So if you do your browsing within Private Windows, it can easily be tracked between sites while the windows are open. A way to test that is, just login to a site in one Private Window, open another tab in a new Private Window and open the same site again — you’ll see that you’re still logged in. Of course, if you then close the windows, the container storage is cleared.

### Disabled third-party cookies, maybe even with [First Party Isolation](https://www.ghacks.net/2017/11/22/how-to-enable-first-party-isolation-in-firefox/)

All first-party data will remain on your disk. If you for example open a link to an item on a shopping site in one tab and a little bit later open a link to another item on the same shopping site in another tab — then it’s clear to the site that you saw both items because of cookies/storage. If you're interested in a deep-dive into comparison with FPI or even want to participate in the discussion, then <a href="https://github.com/ghacksuserjs/ghacks-user.js/issues/395" target="_blank">you can here</a>.

### [Cookies AutoDelete](https://addons.mozilla.org/firefox/addon/cookie-autodelete/) to automatically remove cookies and localStorage

The same as with "Private Windows" and “Disabled third-party cookies” applies as long as the cookie storage isn’t cleared — which depends on which settings you have in CAD and defaults to manually clicking "Clean". Also with localStorage support enabled you make fingerprinting easier, [because CAD needs to set a cookie for the domains you visit](https://github.com/Cookie-AutoDelete/Cookie-AutoDelete/wiki/Documentation#enable-localstorage-support) and CAD can’t clear indexebDB storage or CacheStorage at all (because of Firefox API limitations). If you want to see it yourself try filling your indexedDB and localStorage with 5kb [on this site](https://demo.agektmr.com/storage/). Now close the tab (and click Clean depending on your settings), open the site again and you’ll see that the indexedDB storage is still there. It’s still pretty useful to use Cookies AutoDelete: it can keep your permanent container clean from unwanted Cookies. Make sure to activate the Container Support — and instead of activating localStorage support I’d recommend using Temporary Containers.

### Different profiles or even Virtual Machines

The same as with "Private Windows" and “Disabled third-party cookies” applies. However, different profiles / VMs of course greatly increase security because storage-wise everything is totally separated and thus also stronger isolated. But that doesn't apply to per Tab or per Domain basis.

So, whether you use First-Party Isolation, Cookie Cleaners, different Profiles or VMs - Containers can give you an easy to handle layer of isolation, privacy and security on top. That being said, please keep in mind that none of that makes you untrackable, because of [Browser fingerprinting](Browser-fingerprinting).