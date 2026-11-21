
## Options for storing session state data and tracking session IDs

By default, ASP.NET stores session state data in server memory and tracks user sessions using cookies. However, as figure 8-5 shows, ASP.NET actually provides four options for storing session state data and two options for tracking session IDs. Although you typically use the default options, you should be familiar with the other options in case you ever need them.

The default for storing session state data is in-process mode. With this mode, session state data is stored in server memory within the same process that your ASP.NET application runs. This is the most efficient way to store session state data, but it only works for applications that are hosted on a single web server.

If your application has so many users that a single web server can’t carry the load, you can deploy the application on two or more servers. When you do that, you need to store session state data in a location that can be accessed by all of the servers. To do that, you can use either the State Server mode or the SQL Server mode that are described in the first table in this figure.

The last option for storing session state data is custom mode. With this mode, you create your own session state store provider that saves and retrieves session state data. You might use this option, for example, if you want to save session state data in an Oracle database instead of Microsoft SQL Server.

Fortunately, the programming requirements for all four session state modes are identical. So you can change an application from one mode to another without changing any of the application’s code, with one caveat. If you haven’t made your custom objects serializable when working in in-process mode, you’ll need to do so when you move to state server or SQL server mode.

By default, ASP.NET maintains session state by sending the session ID for a user session to the browser as a cookie. Then, the cookie is returned to the server with the next request so the server can associate the browser with the session. This is called cookie-based session tracking, and this is the most reliable and secure way to track sessions.

If a browser doesn’t support cookies, however, session state won’t work unless you switch to cookieless session tracking. Cookieless session tracking works by adding the session ID to the URL that’s used to request the ASP.NET page. Unfortunately, because the URL is visible to the user and isn’t encrypted, the use of cookieless session tracking creates a security risk.

Ideally, then, you should use cookie-based session tracking when cookies are supported and cookieless session tracking when they’re not. As you can see in the third table and the coding example, ASP.NET lets you do that by modifying the system.web element in the web.config file. In this example, the mode attribute indicates that in-process mode should be used. The cookieless attribute indicates that cookies should be used if they’re supported, and URLs should be used if they’re not. And the timeout attribute increases the time that the session will be maintained without activity to 30 minutes.

If you use a mode other than in-process mode, you’re probably going to be in a large shop. In that case, you should be able to get help from the server manager when it’s time to set the attributes in the web.config file.

### Four modes for storing session state data

| Mode | Description |
|---|---|
| In-process | Stores the data in IIS server memory in the same process as the application. This is the default, but it's only suitable when a single server is used for the application. |
| State Server | Stores the data in server memory under the control of the ASP.NET state service. This service can be accessed by other IIS servers, so it can be used when an application is hosted on a web farm. |
| SQL Server | Stores the data in a SQL Server database. This mode is used for applications that require more than one IIS server. This mode is slower than In-process mode and State Server mode, but it's the most reliable. |
| Custom | Lets you write your own session state store provider class for session state data. |

### Two options for tracking session IDs

| Option | Description |
|---|---|
| Cookie-based | Uses cookies. |
| Cookieless | The session ID is encoded as part of the URL. |

### Attributes of the session state element in the web.config file

| Attribute | Values |
|---|---|
| Mode | Off, InProc (the default), StateServer, SQLServer, or Custom. |
| Cookieless | Use Cookies (the default). AutoDetect uses cookies if they're supported and a query string if they're not. UseUri uses a query string. |
| Timeout | The minutes (20 is the default) that a session should be maintained without any user activity. |
| StateConnectionString | The server name or IP address and port number (always 42424) of the server that runs the ASP.NET state service. |
| SqlConnectionString | A connection string for the instance of SQL Server that contains the database that's used to store the session state data. |
| AllowCustomSqlDatabase | A Boolean value that determines if the SqlConnectionString can specify the name of the database to store state information. |

### A sessionState element in the web.config file that uses in-process mode

```
<system.web>
<sessionState mode="InProc" cookieless="AutoDetect" timeout="30" />
</system.web>
```

### Description

- The programming requirements for all four session state modes are the same, but the State Server and SQL Server modes require objects in session state to be serializable. To make an item serializable, add a Serializable attribute to its class declaration.

## How to use application state and caching

In contrast to session state, which stores data for a single user session, application state and caching let you store data that is shared by all users of an application. In the topics that follow, you'll learn how to use application state and caching.

### How application state and caching work

Figure 8-6 presents the concepts you need for working with application state and caching. To start, an application is made up of all the pages, code, and other files that are located under a single directory in an IIS web server.

The first time a user requests a page that resides in an application's directory, ASP.NET initializes the application. During that process, ASP.NET creates an application object from the HttpApplicationState class, an application state object from the HttpApplicationState class, and a cache object from the Cache class. You can use the application state object or the cache object to store data in server memory that can be accessed by any page that's part of the application.

These objects exist until the application ends, which normally doesn't happen until IIS shuts down. However, the application is also restarted each time you rebuild the application or edit the application's web.config file.

So which application-level storage should you use? Generally, you'll want to use the cache object, because it's more flexible. This is because you can set expiration dates for items stored in the cache, and because the server is allowed to scavenge the cache when memory is running low. Because of this, you can store just about anything you want in the cache without worrying about negatively affecting the server, as long as you remember that the items may not be there when you come back for them. So, always check for null values in your code before trying to use something you've retrieved from cache.

Caching is typically used to store application-specific data that changes infrequently. For example, you might use the cache to store discount terms and tax rates for an ordering system, or a list of the 50 states. Although you could retrieve this type of information from a database each time it's needed, it can be retrieved more quickly from cache. As a result, using cached data can improve your application's performance.

In contrast, items stored in application state stay in memory until they are specifically removed or until the application ends. This can have a negative effect on a server's performance if a lot of data is stored. For this reason, it's best to use application state for small items of data, such as keeping track of the users that are logged on to an application that provides a chat room or a forum.
