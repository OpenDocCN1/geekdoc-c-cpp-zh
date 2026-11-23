
## SUMMARY

Functions in JavaScript are quite powerful, because they are first-class objects. Using closures and function context switching, you can use functions in a number of powerful ways. For example:

- It's possible to create scope-safe constructors, ensuring that a constructor called without the `new` operator will not change the wrong context object.
- You can use lazy loading functions by delaying any code forking until the first time that the function is called.
- Function binding allows you to create functions that are always run in a specific context, and function currying allows you to create functions that have some of their arguments already filled in.
- Combining binding and currying gives you a way to execute any function, in any context, and with any arguments.

ECMAScript 5 allows you to create tamper-proof objects in a number of different ways:

- Nonextensible objects don't allow new properties or methods to be added to the object.
- Sealed objects are nonextensible and also don't allow existing properties and methods to be deleted.
- Frozen objects are sealed and also don't allow the overwriting of object members.

Timers can be created in JavaScript using `setTimeout()` or `setInterval()` as follows:

- Timer code is placed into a holding area until the interval has been reached, at which point the code is added to the JavaScript process queue to be executed the next time the JavaScript process is idle.
- Every time a piece of code executes completely, there is a brief amount of idle time to allow other browser processes to complete.
- This behavior means that timers can be used to split up long-running scripts into smaller chunks that can be executed at a later time. Doing so helps the web application to be more responsive to user interaction.

The observer pattern is used quite often in JavaScript in the form of events. Although events are used frequently with the DOM, they can also be used in your own code by implementing custom events. Using custom events helps to decouple different parts of code from one another, allowing easier maintenance and reducing the chances of introducing an error by changing what seems to be isolated code.

Drag and drop is a popular user-interface paradigm for both desktop and web applications, allowing users to easily rearrange or configure things in an intuitive way. This type of functionality can be created in JavaScript using mouse events and some simple calculations. Combining drag-and-drop behavior with custom events creates a reusable framework that can be applied in many different ways.

## Offline Applications and Client-Side Storage

### WHAT'S IN THIS CHAPTER?

- Setting up offline detection
- Using the offline cache
- Storing data in the browser

One of HTML5's focus areas is enabling offline web applications. An _offline_ web application still works even when there is no Internet connection available to the device. This focus is based on the desire of web application developers to better compete with traditional client applications that may be used so long as the device has power.

For web applications, creating an offline experience requires several steps. The first step is to ensure that the application knows whether an Internet connection is available or not in order to perform the correct operation. Then, the application still needs to have access to a subset of resources (images, JavaScript, CSS, and so on) in order to continue working properly. The last piece is a local data storage area that can be written to and read from regardless of Internet availability. HTML5 and other associated JavaScript APIs make offline applications a reality.

### OFFLINE DETECTION

Since the first step for offline applications is to know whether or not the device is offline, HTML5 defines a `navigator.onLine` property that is `true` when an Internet connection is available or `false` when it's not. The idea is that the browser should be aware if the network is available or not and return an appropriate indicator. In practice, `navigator.onLine` is a bit quirky across browsers:

- Internet Explorer 6+ and Safari 5+ correctly detect that the network connection has been lost and switch `navigator.onLine` to `false`.
- Firefox 3+ and Opera 10.6+ support navigator.onLine, but you must manually set the browser to work in offline mode via the File > Work Offline menu item.
- Chrome through version 11 permanently has navigator.onLine set to true. There is an open bug to fix this.

Given these compatibility issues, navigator.onLine cannot be used as the sole determinant for network connectivity. Even so, it is useful in case errors do occur during requests. You can check the status as follows:

```
if (navigator.onLine) {
  //work as usual
}
else {
  //perform offline behavior
}
```

OnLineExample01.htm

Along with navigator.onLine, HTML5 defines two events to better track when the network is available or not: online and offline. Each event is fired as the network status changes from online to offline or vice versa, respectively. These events fire on the window object:

```
EventUtil.addHandler(window, "online", function() {
  alert("Online!");
});

EventUtil.addHandler(window, "offline", function() {
  alert("Offline!");
});
```

OnlineEventsExample01.htm

For determining if an application is offline, it’s best to start by looking at navigator.onLine to get the initial state when the page is loaded. After that, it’s best to use the events to determine when network connectivity changes. The navigator.onLine property also changes as the events fire, but you would need to manually poll for changes to this property to detect a network change.

Offline detection is supported in Internet Explorer 6+ (navigator.onLine only), Firefox 3, Safari 4, Opera 10.6, Chrome, Safari for iOS 3.2, and WebKit for Android.

### APPLICATION CACHE

The HTML5 application cache, or appcache for short, is designed specifically for use with offline web applications. The appcache is a cache area separate from the normal browser cache. You specify what should be stored in the page’s appcache by providing a manifest file listing the resources to download and cache. Here’s a simple manifest file:

```
CACHE MANIFEST
#Comment

file.js
file.css
```

In its simplest form, a manifest file lists out the resources to be downloaded so that they are available offline.

> There are a lot of options for setting up this file, and these are beyond the scope of this book. Please see http://html5doctor.com/go-offline-with-application-cache/ for a full description of the options.

The manifest file is associated with a page by specifying its path in the manifest attribute of `<html>`, for example:

```
<html manifest="/offline.manifest">
```

This code indicates that `/offline.manifest` contains the manifest file. The file must be served with a content type of `text/cache-manifest` to be used.

While the appcache is primarily a way for designated resources to be cached for offline use, it does have a JavaScript API that allows you to determine what the appcache is doing. The primary object for this is applicationCache. This object has one property, status, which indicates the current status of the appcache as one of the following constants:

- 0 for uncached, meaning that there is no appcache associated with the page.
- 1 for idle, meaning the appcache is not being updated.
- 2 for checking, meaning the appcache manifest file is being downloaded and checked for updates.
- 3 for downloading, meaning the appcache is downloading resources specified in the manifest file.
- 4 for update ready, meaning that the appcache was updated with new resources and all resources are downloaded and may be put into use via `swapCache()`.
- 5 for obsolete, meaning the appcache manifest file is no longer available and so the appcache is no longer valid for the page.

There are also a large number of events associated with the appcache to indicate when its status has changed. The events are:

- `checking` — Fires when the browser begins looking for an update to the appcache.
- `error` — Fires if there's an error at any point in the checking or downloading sequence.
- `noupdate` — Fires after checking if the appcache manifest hasn't changed.
- `downloading` — Fires when the appcache resources begin downloading.
- `progress` — Fires repeatedly as files are being downloaded into the appcache.
- `updateready` — Fires when a new version of the page's appcache has been downloaded and is ready for use with `swapCache()`.
- `cached` — Fires when the appcache is complete and ready for use.
