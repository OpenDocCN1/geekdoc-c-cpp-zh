# How to use application state and caching

In contrast to session state, which stores data for a single user session, application state and caching let you store data that is shared by all users of an application. In the topics that follow, you'll learn how to use application state and caching.

# How application state and caching work

Figure 8-6 presents the concepts you need for working with application state and caching. To start, an application is made up of all the pages, code, and other files that are located under a single directory in an IIS web server.

The first time a user requests a page that resides in an application's directory, ASP.NET initializes the application. During that process, ASP.NET creates an application object from the HttpApplicationState class, an application state object from the HttpApplicationState class, and a cache object from the Cache class. You can use the application state object or the cache object to store data in server memory that can be accessed by any page that's part of the application.

These objects exist until the application ends, which normally doesn't happen until IIS shuts down. However, the application is also restarted each time you rebuild the application or edit the application's web.config file.

So which application-level storage should you use? Generally, you'll want to use the cache object, because it's more flexible. This is because you can set expiration dates for items stored in the cache, and because the server is allowed to scavenge the cache when memory is running low. Because of this, you can store just about anything you want in the cache without worrying about negatively affecting the server, as long as you remember that the items may not be there when you come back for them. So, always check for null values in your code before trying to use something you've retrieved from cache.

Caching is typically used to store application-specific data that changes infrequently. For example, you might use the cache to store discount terms and tax rates for an ordering system, or a list of the 50 states. Although you could retrieve this type of information from a database each time it's needed, it can be retrieved more quickly from cache. As a result, using cached data can improve your application's performance.

In contrast, items stored in application state stay in memory until they are specifically removed or until the application ends. This can have a negative effect on a server's performance if a lot of data is stored. For this reason, it's best to use application state for small items of data, such as keeping track of the users that are logged on to an application that provides a chat room or a forum.