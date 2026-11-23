You should assign onversionchange after every successful opening of a database.

When you are calling setVersion(), it's also important to assign an onblocked event handler to the request. This event handler executes when another tab has the database open while you're trying to update the version. In that case, you may want to inform the user to close all other tabs before attempting to retry setVersion(). For example:

```
var request = database.setVersion("2.0");
request.onblocked = function() {
    alert("Please close all other tabs and try again.*");
};

request.onsuccess = function() {
    //handle success, continue on
};
```

Remember, onversionchange will have been called in the other tab(s) as well.

By always assigning these event handlers, you will ensure your web application will be able to better handle concurrency issues related to IndexedDB.

# Limits and Restrictions

Many of the restrictions on IndexedDB are exactly the same as those for Web Storage. First, IndexedDB databases are tied to the origin (protocol, domain, and port) of the page, so the information cannot be shared across domains. This means there is a completely separate data store for www.wrox.com as for p2p.wrox.com.

Second, there is a limit to the amount of data that can be stored per origin. The current limit in Firefox 4+ is 50MB per origin while Chrome has a limit of 5MB. Firefox for mobile has a limit of 5MB and will ask the user for permission to store more than that if the quota is exceeded.

Firefox imposes an extra limitation that local files cannot access IndexedDB databases at all. Chrome doesn't have this restriction. When running the examples from this book locally, be sure to use Chrome.

# SUMMARY

Offline web applications and client-side data storage are a big part of the Web's future. Browsers now have the ability to detect when a user has gone offline and fire events in JavaScript so that your application can respond. The application cache allows you to specify which files should be made available offline. A JavaScript API is available for determining what the application cache state is and how it may be changing.

This chapter also covered the following aspects of client-side storage:

+   - Traditionally, such storage was limited to using cookies, small pieces of information that could be set from the client or server and transmitted along with every request.

+   - JavaScript provides access to cookies through document.cookie.