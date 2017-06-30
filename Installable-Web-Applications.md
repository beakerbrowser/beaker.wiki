*This wiki is a work in progress.*

With the [Dat protocol](https://beakerbrowser.com/docs/inside-beaker/dat-files-protocol.html), we substitute hosting services with a peer-to-peer network. This changes how websites are addressed: instead of using an IP address, the browser accepts a cryptographic ID, and then queries the network for any available hosts. The "host" is therefore interchangeable.

With no host attached to the address of websites, we have a unique opportunity to expand on the applications model of the Web. Instead of considering the HTML/JS/CSS assets as the frontend to a host service, we can treat that bundle as a complete application. There is no backend; only the local computer and its APIs.

In this wiki, we explore how the browser can structure the experience of peer-to-peer applications for users, and how it can provide a replacement for the services-based architecture.


## The application model

### Dat Archives

TODO

### Manifest file

TODO

### Installation

TODO


## The user experience

### Installed applications

TODO

### Launchers and "plumbers"

TODO

### Installation screens

TODO


## Replacing services

### New APIs

TODO

### Filesystem access

TODO

### Peer-to-peer networking

TODO

### Browser hooks

TODO

### Web Intents

TODO

### Configuration

TODO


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