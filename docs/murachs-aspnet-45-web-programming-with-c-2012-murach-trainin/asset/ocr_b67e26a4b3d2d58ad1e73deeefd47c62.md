# Application concepts

+   - An ASP.NET *application* is the collection of pages, code, and other files within a single directory on a web server. In most cases, an ASP.NET application corresponds to a single Visual Studio web project.

+   - An application begins when the first user requests a page that's a part of the application. Then, ASP.NET initializes the application before it processes the request for the page.

+   - As part of its initialization, ASP.NET creates an *application object* from the HttpApplicationState class, an *application state object* from the HttpApplicationState class, and a *cache object* from the Cache class. These objects exist for the duration of the application, and items stored in application state or cache are available to all users of the application.

+   - Once an application has started, it doesn't normally end until the web server is shut down. However, if you rebuild the application or edit the web.config file, the application will be restarted the next time a user requests a page that's part of the application.

# Cache concepts

+   - Items stored in the cache object don't necessarily stay in server memory until the application ends. They can be set with an expiration date, and they can be *scavenged* by the server to recover memory when memory is low.

+   - Because of the way caching works, you can store larger amounts of data in the cache. However, you'll always need to check whether the data is still there before using it.

+   - The cache object is typically used to store data that changes infrequently, such as a list of states or countries. Storing data like this in cache improves performance by reducing the number of times you need to retrieve it from the database or other data store.

+   - Caching in ASP.NET can be done declaratively with output caching, and cache items can be removed automatically via dependencies, but that's beyond the scope of this book. Caching can also be used by data source server controls.

# Application state concepts

+   - Items stored in the application state object stay in server memory until they are specifically removed, or until the application ends. Because this can stress the server, application state should be used sparingly.

+   - Application state is most appropriate for storing small items of data that change as an application executes, such as how many users have requested the application.

+   - To make sure the application object is not accessed by more than one user at a time, it should be locked while updating and unlocked when the update is completed.