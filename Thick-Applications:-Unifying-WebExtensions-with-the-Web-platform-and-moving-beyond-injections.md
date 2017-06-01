The [WebExtensions API](https://developer.mozilla.org/en-US/Add-ons/WebExtensions) is the Web's solution to integrate apps with the browser and OS. It has enabled adblockers, password managers, and productivity plugins. However, WebExtensions have two key downsides:

 1. **WebExtensions are not browsable.** They must be installed manually or through vendor stores (ie addons.mozilla.org).
 2. **WebExtensions rely on page-injection.** Most extensions add behaviors to Websites by injecting 'content scripts' into pages.

In Beaker, we want Web applications to work without remote hosts. We call this the ["Thick Web Applications"](https://beakerbrowser.com/docs/inside-beaker/thick-applications.html) model. This page will explore a proposal to use a subset of the [WebExtensions API](https://developer.mozilla.org/en-US/Add-ons/WebExtensions) in Beaker to accomplish this goal.

## Compared to WebExtensions

**Similarities**

- ThickApps will base its dat.json manifest format on the [WebExtension manifest](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/manifest.json)
- ThickApps will support [background scripts](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/manifest.json/background)
- ThickApps will support a subset of the [WebExtension APIs](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API)

**Differences**

- ThickApps are hosted over the [Dat protocol](https://beakerbrowser.com/docs/inside-beaker/dat-files-protocol.html) (`dat://`)
- ThickApps will not support [content scripts](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Content_scripts)
- ThickApps do not require [Web-accessible resources](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/manifest.json/web_accessible_resources) due to the dat:// hosting
- ThickApps will not be able to [intercept HTTP](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Intercept_HTTP_requests) or generally hook into browser behavior
- ThickApps will not be able to [modify webpages](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Modify_a_web_page) which are not their own