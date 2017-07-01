*This spec is a work in progress.*

The [Dat protocol](https://beakerbrowser.com/docs/inside-beaker/dat-files-protocol.html) introduces a new opportunity to remove the Web's dependency on services. To do so, we need to create new APIs, interfaces, and execution models for the Web application.

This spec explores a new "installable" Web application, and how we can replace services using a richer runtime environment.

**Key concepts:**

 - Dat sites possess manifest files, located at `/dat.json`.
 - Dat sites may request special APIs in the manifest. Doing so requires an installation flow.
 - The runtime environment will be expanded to support more powerful local behaviors, such as access to the filesystem, browser UI hooks, TCP/UDP sockets, and the peer-to-peer network.


## Background

With the [Dat protocol](https://beakerbrowser.com/docs/inside-beaker/dat-files-protocol.html), we substitute hosting services with a peer-to-peer network. This changes how websites are addressed: instead of using an IP address, the browser accepts a cryptographic ID, and then queries the network for any available hosts. The "host" is therefore interchangeable.

With no host attached to the address of websites, we can stop thinking of an app as a thin client. Instead, we can treat the HTML/JS/CSS bundle as a complete application. There is no backend; only the local computer and its APIs.



## The application model

### Dat archives

Dat archives are a bundle of files. They encode a full file listing, as well as a history of changes to the archive. Downloaders can scroll through the contents and version history, and then download individual files on-demand.

### Manifest file

At `/dat.json`, a Dat archive encodes the standard manifest file. This manifest defines standard metadata such as name and description, and also outlines any special capabilities which the application requires.

The manifest file format is still in development, but is currently [documented here](https://beakerbrowser.com/docs/apis/manifest.html). Future versions will be based on the [Web Extensions Manifest](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/manifest.json) and the [Web App Manifest](https://developer.mozilla.org/en-US/docs/Web/Manifest).

### Installation

Like HTTP/S, Dat sites can load instantly and work as simple sites and apps.

However, some Dat sites may want to use APIs and behaviors which require permission from the user. For instance, an application may want to be added to a menu, manage the user's files, or handle Web intents.

To handle these use cases, we use an "install process." The installer shows the user how the application will modify their system, and gives them an opportunity to confirm or deny the update.

Upon confirmation, the website is added to the installed applications, and is configured into the browser. Any behaviors which the application has requested, such as background scripts or intent handling, will be executed.

#### On "nag" screens

We should be careful to avoid nagging users about installation. Experience has shown that application developers will use every opportunity to escalate their presence to a user. See, for example, [the mobile app install nag banners](https://blog.branch.io/wp-content/uploads/2017/01/AppBannerExample.png) which users universally hate, but which sites continue to foist upon users.

To solve this problem, we need to consider two angles: the ideal flow, and the potentials for abuse. If a page can generate banners or prompts at will, for instance, then they are certain to abuse it. (Banners are extremely naggy anyway.)

Some countermeasures to consider: 

 1) never uses popups or banners,
 2) require a user action (click) to spawn the install screens, and
 3) try to mimic flows that users don't mind, such as the registration/sign-in flow of existing web apps.

### Updates which require changes

Sometimes applications need to change their configuration in the system. For instance, they may need to request additional permissions to system APIs.

If an update doesn't change their configuration, then the update happens automatically, in the background.

However, if a config or permission change is required, the user will be prompted to accept the update and its changes. (Declining is an option.)


## Replacing services

### New APIs

Beaker adds a set of new APIs which give safe access to the device's resources. (At time of writing, only DatArchive is implemented.) Examples include 

 1) the network data structures, such as [DatArchive](https://beakerbrowser.com/docs/apis/dat.html), DatFeed, and DatTable, 
 2) browser hooks, such as Web Intents, [background scripts](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/manifest.json/background), and UI elements (see [browser_action](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/manifest.json/browser_action) and [page_action](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/manifest.json/page_action)), and
 3) low level APIs, such as TCPSocket and UDPSocket

Some APIs are automatically available, and some others require permissions. (To avoid doing harm to the HTTPS ecosystem, these APIs are only available from websites served over Dat.)

### Filesystem access

Beaker uses sandboxed folders on the parent operating-system to create a virtual filesystem. Disk usage is constrained by a quotas system.

Applications may access the virtual filesystem using the [DatArchive](https://beakerbrowser.com/docs/apis/dat.html) API, and are expected to prefer the local device over remote services, when possible.

### Peer-to-peer networking

The Dat protocol enables networked filesharing within Beaker's filesystem. In addition to this, Beaker will expose multiple other peer-to-peer networking tools, such as distributed log structures (DatFeed), key-value databases (DatTable), and data channels (using WebRTC).

The peer-to-peer network provides an alternative solution to services. Whenever possible, applications should connect to users' devices directly.

Office software is an area that could benefit greatly from peer-to-peer networking, because no data-aggregation is needed, and privacy is a positive value to users.

### Service discovery

Though Beaker shifts the focus away from service-based architectures, it is still likely that services will be needed. It is important in this case to provide the same level of indirection which cryptographic IDs give to peer-to-peer websites; applications should never hardcode a hostname, if possible.

In this case, indirection is provided through configuration via the [PSA Service Discovery Protocol](https://github.com/beakerbrowser/beaker/wiki/PSA-Web-Service-Discovery-Protocol). Applications query the browser for services which the user has previously "installed."

In some cases, the browser may provide APIs which wrap around the service interactions. For instance, the installed Public Peer service, e.g., [Hashbase](https://hashbase.io), might be automatically integrated into a `archives.uploadTo()` API.

### Web Intents

Web Intents ([spec](https://github.com/beakerbrowser/beaker/wiki/Intent-Scheme)) are a mechanism for composing interactions between applications. They require prior registration, which occurs in the installation process.


## Security model

### Single-origin policy

Dat applications mimic the single-origin policy of http/s sites. All permissions are granted on the basis of origin, which is determined by the cryptographic ID of the site.

If a site has a DNS shortname, the shortname will be resolved to the cryptographic ID. This means that changing the DNS mapping requires an update prompt by all end-users. The update prompt does not need to be *scary*; it can be similar to the update prompts used when a new capability is requested by an app (see "Updates which require changes," above).

### Application delivery

Dat is a secure delivery network. All updates are signed, and all files are referenced by a cryptographic hash. The network uses [a flattened merkle tree to ensure auditable uniform distribution](https://beakerbrowser.com/2017/06/19/cryptographically-secure-change-feeds.html), similar to the system employed by Certificate Transparency.

### Content Security Policies

By default, a Dat application is not allowed to access HTTP/S services. It cannot embed assets from HTTP/S, or use Ajax to contact an HTTP/S service. All access to the network must be specially requested of the user.

A Dat application *can* access the Dat network. It can embed assets from other Dat archives, and it can read other Dat archives using Ajax or the Web APIs. Writing permission must be granted specially.

A deeper discussion of this topic lives [at this wiki page](https://github.com/beakerbrowser/beaker/wiki/Is-Dat-%22Secure-P2P%3F%22#dat-network-csp).

## History

Installable Web Applications share a history with many other technologies:

 - Chrome Apps, which provided installable desktop applications on top of Chrome's runtime
 - Electron, which packages HTML/JS/CSS apps with Chromium to act as independent desktop applications
 - Web Extensions, which provide APIs for hooking into the browser and potentially act as applications
 - Progressive Web Apps, which enables Web applications to install offline behaviors
 - Firefox OS, which was an attempt to out-Android Android using the Web platform

Here are some key differentiators to help you distinguish this spec from the others:

 - (Compared to Chrome Apps and Firefox OS) This spec delivers applications using an ownerless peer-to-peer network. Therefore, there's no reliance on a vendor's Webstore or delivery service.
 - (Compared to Web Extensions) This spec does not allow as many changes to the browser as Web Extensions allow. The goal is to run more powerful Web applications, not to modify the browser.
 - (Compared to Electron) This spec runs applications on a common browser runtime, unlike Electron, which bundles the runtime with each application. That said, we <3 Electron, because that's what we're built on.
 - (Compared to Progressive Web Apps) PWAs are designed to handle what happens when the hosting service isn't available. By contrast, this spec assumes there isn't a hosting service.


## Experimental concepts

### Removing the need for installation: stricter sandboxes

Web and mobile platforms have trained users to be concerned about sharing information with their applications, because of the risk that apps will steal their data. 

There's probably no user that is happy to share their contacts with Uber, for instance. (Sorry Uber. It's the truth.)

This problem exists because the platforms are not creating a safe enough environment. Uber may have some really great reasons for accessing the contact list - helping friends coordinate their rides, for instance - but because there's no guarantee that Uber *can't* steal the user's contacts, then users have to assume *they will* steal the data. (Again, apologies to Uber.)

When users are scared to do something, then the Web loses some of its vibrancy.

Ideally, it would be possible to create a special-case execution model which is completely constrained to the local device, and which protects dangerous mutations, but which gives the application free access to the user's data.

Ideally, such an environment would never have a interface that resembles a "permissions request." Permission would instead be granted through flows that involve trusted interfaces.

For example: an application might have full access to read the user's contacts, but no ability to change them. If, however, a change is required, it could use a Web Intent flow to direct the user to the central contact-management app, with a prompt to affect a change. After completion, the user would return to the previous page.

### Looking to the future: alternative application models

As has been often said, the GUI was a boon to end-users, but it required developers to pay a heavy price. Building GUI applications is a tedious task.

To create simpler, more productive programming environments, we can create more constrained application models. An example of this is the [Web Terminal](https://github.com/beakerbrowser/beaker/wiki/WebTerm) spec, which makes it simple to create command-line styles of applications.

As we progress the browser environment, we should look for additional ways to create useful constrained environments, and therefore enable new and simpler programming models.