*This wiki is a work in progress.*

With the [Dat protocol](https://beakerbrowser.com/docs/inside-beaker/dat-files-protocol.html), we substitute hosting services with a peer-to-peer network. This changes how websites are addressed: instead of using an IP address, the browser accepts a cryptographic ID, and then queries the network for any available hosts. The "host" is therefore interchangeable.

With no host attached to the address of websites, we have a unique opportunity to expand on the applications model of the Web. Instead of considering the HTML/JS/CSS assets as the frontend to a host service, we can treat that bundle as a complete application. There is no backend; only the local computer and its APIs.

In this wiki, we informally explore how the browser can structure the experience of peer-to-peer applications for users, and how it can provide a replacement for the services-based architecture. Accomplishing this will require adding new capabilities which enable more local computation and which compose interactions between the user's apps. 


## The application model

### Dat archives

Dat archives are a bundle of files. They encode a full file-listing, as well as a history of changes to the archive. Downloaders can scroll through the contents and version history, and then download individual files on-demand.

### Manifest file

At `/dat.json`, a Dat archive encodes the standard manifest file. This manifest defines standard metadata such as name and description, and also outlines any special capabilities which the application requires.

The manifest file format is still in development, but is currently [documented here](https://beakerbrowser.com/docs/apis/manifest.html). Future versions will be based on the [Web Extensions Manifest](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/manifest.json) and the [Web App Manifest](https://developer.mozilla.org/en-US/docs/Web/Manifest).

### Installation

Loading a website over the Dat network is as simple as it is over HTTPS. However, some APIs and behaviors require permission from the user. For instance, an application may want to be added to a menu, manage the user's files, or handle Web intents.

To handle these use cases, we use an "install process." The installer shows the user how the application will modify their system, and gives them an opportunity to confirm or deny the update.

Upon confirmation, the website is added to the installed applications, and is configured into the browser. Any behaviors which the application has requested, such as background scripts or intent handling, will be executed.

### Updates which require changes

Sometimes applications need to change their configuration in the system. For instance, they may need to request additional permissions to system APIs.

If an update doesn't change their configuration, then the update happens automatically, in the background.

However, if a config or permission change is required, the user will be prompted to accept the update and its changes. (Declining is an option.)


## Replacing services

### New APIs

Beaker adds a set of new APIs which give safe access to the device's resources. Some APIs are automatically available, and some others require permissions.

To avoid doing harm to the HTTPS ecosystem, these APIs are only available from websites served by Dat.

### Filesystem access

Beaker uses sandboxed folders on the parent operating-system to create a virtual filesystem. Disk usage is constrained by a quotas system.

Applications may access the virtual filesystem using new APIs, and are expected to prefer the local device over remote services, when possible.

### Peer-to-peer networking

The Dat protocol enables networked file-sharing within Beaker's filesystem. In addition to this, Beaker will expose multiple other peer-to-peer networking tools, such as distributed log structures, key-value databases, and data channels.

The peer-to-peer network provides an alternative solution to services. Whenever possible, applications should connect to users' devices directly.

Office software is an area that could benefit greatly from peer-to-peer networking, because no data-aggregation is needed, and privacy has a big impact to users.


## Security model

### Single-origin policy

Dat applications mimic the single-origin policy of http/s sites. All permissions are granted on the basis of origin, which is determined by the crytpographic ID of the site.

### Application delivery

Dat is a [secure delivery network](https://beakerbrowser.com/2017/06/19/cryptographically-secure-change-feeds.html). All updates are signed, and all files are referenced by a cryptographic hash.

### Content Security Policies

By default, a Dat application is not allowed to access the http/s services. It cannot embed assets from http/s, or use Ajax to contact an http/s service. All access to the network must be specially requested of the user.

A Dat application *can* access the dat network. It can embed assets from other dats, and it can read other Dats using Ajax or the Web APIs. Writing permission must be granted specially.

A deeper discussion of this topic lives [at this wiki page](https://github.com/beakerbrowser/beaker/wiki/Is-Dat-%22Secure-P2P%3F%22#dat-network-csp).


## History

Installable Web Applications have a history with many other technologies:

 - Chrome Apps, which provided installable desktop applications on top of Chrome's runtime
 - Electron, which packages HTML/JS/CSS apps with Chromium to act as independent desktop applications
 - Web Extensions, which provide APIs for hooking into the browser and potentially act as applications
 - Progressive Web Apps, which enables Web applications to install offline behaviors
 - Firefox OS, which was an attempt to out-Android Android using the Web platform

Here are some key differentiators to help you distinguish this wiki from the others:

 - (Compared to Chrome Apps and Firefox OS) This wiki delivers applications using an ownerless peer-to-peer network. Therefore, there's no reliance on a vendor's Webstore or delivery service.
 - (Compared to Web Extensions) This wiki does not allow as many changes to the browser as Web Extensions allow. The goal is to run more powerful Web applications, not to modify the browser.
 - (Compared to Electron) This wiki runs applications on a common browser runtime, unlike Electron, which bundles the runtime with each application. That said, we <3 Electron, because that's what we're built on.
 - (Compared to Progressive Web Apps) PWAs are designed to handle what happens when the hosting service isn't available. By contrast, this wiki assumes there isn't a hosting service.


## Experimental concepts

### Strict network sandboxing

Web and mobile platforms have trained users to be concerned about sharing information with their applications, because of the risk that apps will steal their data. 

There's probably no user that is happy to share their contacts with Uber, for instance. (Sorry Uber. It's the truth.)

This problem exists because the platforms are not creating a safe enough environment. Uber may have some really great reasons for accessing the contact list - helping friends coordinate their rides, for instance - but because there's no guarantee that Uber *can't* steal the user's contacts, then users have to assume *they will* steal the data. (Again, apologies to Uber.)

When users are scared to do something, then the Web loses some of its vibrancy. We need an environment where users feel safe to take risks, and try something new, or innovation will simply stall. Ideally, such an environment would never have a interface that resembles a "permissions request."

(Permission should be implicitly granted through trusted interfaces.)

