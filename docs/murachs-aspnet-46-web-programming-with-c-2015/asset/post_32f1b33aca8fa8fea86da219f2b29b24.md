
## Application concepts

- An ASP.NET *application* is the collection of pages, code, and other files within a single directory on a web server. In most cases, an ASP.NET application corresponds to a single Visual Studio web project.

- An application begins when the first user requests a page that’s a part of the application. Then, ASP.NET initializes the application before it processes the request for the page.

- As part of its initialization, ASP.NET creates an *application object* from the HttpApplication class, an *application state object* from the HttpApplicationState class, and a *cache object* from the Cache class. These objects exist for the duration of the application, and items stored in application state or cache are available to all users of the application.

- Once an application has started, it doesn’t normally end until the web server is shut down. However, if you rebuild the application or edit the Web.config file, the application will be restarted the next time a user requests a page that’s part of the application.

## Cache concepts

- Items stored in the cache object don’t necessarily stay in server memory until the application ends. They can be set with an expiration date, and they can be *scavenged* by the server to recover memory when memory is low.

- Because of the way caching works, you can store larger amounts of data in the cache. However, you’ll always need to check whether the data is still there before using it.

- The cache object is typically used to store data that changes infrequently, such as a list of states or countries. Storing data like this in cache improves performance by reducing the number of times you need to retrieve it from the database or other data store.

- Caching in ASP.NET can be done declaratively with output caching, and cache items can be removed automatically via dependencies, but that’s beyond the scope of this book. Caching can also be used by data source server controls.

## Application state concepts

- Items stored in the application state object stay in server memory until they are specifically removed, or until the application ends. Because this can stress the server, application state should be used sparingly.

- Application state is most appropriate for storing small items of data that change as an application executes, such as how many users have requested the application.

- To make sure the application object is not accessed by more than one user at a time, it should be locked while updating and unlocked when the update is completed.

## How to work with application state and cache data

Figure 8-7 presents the details for working with application state and cache data. The first table in this figure shows the members that are common to both classes, while the second and third tables show some methods specific to the Cache and HttpApplicationState classes.

As you can see from the examples below the tables, the techniques you use to add items to and retrieve items from application state and cache are similar to the techniques you use to work with items in session state. The main difference is that you use the Application or Cache property of the page to access the objects from a code-behind file, and you use the Application or Cache property of the HttpContext object for the current request to access the objects from a class other than a code-behind file.

However, if you want to set an expiration for an item you're adding to the cache, you'll need to use the Insert method of the Cache object. The Insert method is an overloaded method, but the one you'll most commonly use to set an expiration is shown in the second table in this figure. There are five parameters for this method.

The first and second parameters are the name and value of the object to be stored, just like with the Add method. The third parameter is a CacheDependency object. While not illustrated here, cache dependencies allow you to automatically remove an item from the cache when something it is associated with changes. For example, if your cached item is associated with an item in a database, the cached item can be removed when the item in the database changes. Most of the time, though, you'll enter a value of null for this parameter.

The fourth and fifth parameters determine the expiration time for the cached item. The fourth parameter sets an absolute expiration, such as 20 minutes from now, while the fifth parameter sets a sliding expiration, such as 20 minutes from the last time the item was accessed. If you try to set a value for both of these parameters, you'll get an error. Rather, you must set only one, and then use the System.Web.Caching.Cache enumeration to set a value of NoAbsoluteExpiration or NoSlidingExpiration for the other, as shown in the last example in this figure.

## Common members of the HttpApplicationState and Cache classes

| Indexer | Description |
|---|---|
| [name] | The value of the item with the specified name. If you set the value of an item that doesn't exist, that item is created. |
| Property | Description |
| Count | The number of items in the collection. |
| Method | Description |
| Add(name, value) | Adds an item to the collection. |
| Remove(name) | Removes the item with the specified name from the collection. |

## The Insert method of the Cache class

| Method | Description |
|---|---|
| Insert(name, value, dependency, absolute, sliding) | Adds an item to the cache collection with a CacheDependency object (which can be null) and either an absolute expiration (like 20 minutes from now) or a sliding expiration (like 20 minutes from last usage). Use the System.Web.Caching.Cache enumeration for the expiration. |

## Common methods of the HttpApplicationState class

| Method | Description |
|---|---|
| Clear() | Removes all items from the application state collection. |
| Lock() | Locks the application state collection so only the current user can access it. |
| Unlock() | Unlocks the application state collection so other users can access it. |

## Two statements that add items to application state and cache

```
Application.Add("ClickCount", 0);
Cache.Add("states", states);
```

## Two statements that retrieve an item from application state and cache

```
int applicationCount = Convert.ToInt32(Application["ClickCount"]);
List<string> states = (List<string>)Cache["states"];
```

## Two statements that retrieve an item from a non-page class

```
int applicationCount =
Convert.ToInt32(HttpContext.Current.Application["ClickCount"]);
List<string> states = (List<string>)HttpContext.Current.Cache["states"];
```

## A statement that adds an item to cache with an absolute expiration time

```
Cache.Insert("states", states, null, DateTime.Now.AddMinutes(20),
System.Web.Caching.Cache.NoSlidingExpiration);
```

## How to work with application events

Besides providing storage, the application object also raises several events that you can use to run code at various points in the life of an application, such as when it starts, when it ends, or when an error occurs. One of the uses of these events is to initialize the values of application state items, as shown in figure 8-8. To work with these events, you first add a Global.asax file to the project using one of the techniques described in this figure.

When you first add this file, it will contain declarations for one or more event handlers depending on which technique you use to add it. Then, you can add code to any of these event handlers, and you can add additional event handlers. This figure summarizes the four events you're most likely to use.

The example in this figure shows how you can initialize and update a session state item named HitCount that keeps track of the number of times a new session is started for an application. In this example, the Application_Start event handler retrieves the current hit count number from a database and adds an application state item named HitCount to the application state object. Similarly, the Application_End event handler saves the HitCount item to the database so it will be accurate when it's retrieved the next time the application starts. Although the HalloweenDB class that includes the methods that are used to retrieve and update the count isn't shown here, all you need to know is that the GetHitCount method retrieves the current hit count from the database as an integer value, and the UpdateHitCount method saves the integer value to the database.

The updating of the HitCount item takes place in the Session_Start event handler, which is raised whenever a new user session begins. Note that the code that updates the HitCount item uses the Lock and Unlock methods of the Application object.

When you're working with application state data, you'll want to lock the application state collection when you modify any of its data. To minimize the length of time the application state object is locked, you should do as little processing as possible between the Lock and Unlock methods.

If you don't lock the application state collection while the count is updated, two or more users could access the count at the same time. To illustrate why that's a problem, let's assume that three users access the count item at the same time when its value is 11. Then, when each of those users increment the count it becomes 12, and that's the value that each user stores in the application state collection. In this case, though, the correct count should be 14.
