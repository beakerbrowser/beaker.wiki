The [WebExtensions API](https://developer.mozilla.org/en-US/Add-ons/WebExtensions) is the Web's solution to integrate apps with the browser and OS. It has enabled adblockers, password managers, and productivity plugins. However, WebExtensions have two key downsides:

 1. **WebExtensions are not browsable.** They must be installed manually or through vendor stores (ie addons.mozilla.org).
 2. **WebExtensions rely on page-injection.** Most extensions add behaviors to Websites by injecting 'content scripts' into pages.

In Beaker, we want Web applications to work without remote hosts. We call this the ["Thick Web Applications"](https://beakerbrowser.com/docs/inside-beaker/thick-applications.html) model.

This page will explore a proposal to use a subset of the [WebExtensions API](https://developer.mozilla.org/en-US/Add-ons/WebExtensions) in Beaker as the basis of the Thick Web model.

## Motivation

To provide useful Thick Web applications which can integrate with the browsing experience, developers need contextual UIs ([#484](https://github.com/beakerbrowser/beaker/issues/484), [#485](https://github.com/beakerbrowser/beaker/issues/485)), intent-based action hooks, and advanced APIs (eg a TCP interface for an IRC client). Many of these behaviors are currently covered by the [WebExtensions API](https://developer.mozilla.org/en-US/Add-ons/WebExtensions), making it a good basis for these tasks.

However, the page-injection model of WebExtensions is brittle and high-risk. 'brittle' because the injections operate on the DOM directly, rather than a public interface. 'high-risk' because the injections are given access to the memory-space of the application they're accessing.

We believe that page-injection to modify behaviors is unnecessary [when it's possible to fork websites](https://beakerbrowser.com/docs/using-beaker/forking-sites.html). Therefore, we would remove [content scripts](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Content_scripts).

We also believe that, [by hosting ThickApps over a protocol that verifies content integrity](https://beakerbrowser.com/docs/tutorials/publish-software-securely.html), we make it possible for security-reviews to occur on the open Web, making the vendor store unnecessary.

## Compared to WebExtensions

**Similarities**

- Thick Apps will base its dat.json manifest format on the [WebExtension manifest](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/manifest.json)
- Thick Apps will support [background scripts](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/manifest.json/background)
- Thick Apps will support a subset of the [WebExtension APIs](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API)

**Differences**

- Thick Apps are hosted over the [Dat protocol](https://beakerbrowser.com/docs/inside-beaker/dat-files-protocol.html) (`dat://`)
- Thick Apps will add more APIs designed to access the local device's resources
- Thick Apps will not support [content scripts](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Content_scripts)
- Thick Apps do not require [Web-accessible resources](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/manifest.json/web_accessible_resources) due to the dat:// hosting

## Can page-injection be replaced?

> We believe that page-injection to modify behaviors is unnecessary [when it's possible to fork websites](https://beakerbrowser.com/docs/using-beaker/forking-sites.html).

The theory here is, if you want to modify the application behavior, you can do so by either A) forking the site and making your own version, or B) providing an extension via a well-defined interface.

However, there are two things that page-injection support obviously: multiple extensions at once (so long as nobody breaks anybody else) and extensions across multiple sites (adblockers, password managers). Our wager is that page-injection is not the long-term solution to a rich Web platform, and that these issues are more solvable without injections.