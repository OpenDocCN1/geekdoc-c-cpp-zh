# Common members of the HttpApplicationState and Cache classes

| Indexer | Description |
|---|---|
| [name] | The value of the item with the specified name. If you set the value of an item that doesn't exist, that item is created. |
| Property | Description |
| Count | The number of items in the collection. |
| Method | Description |
| Add(name, value) | Adds an item to the collection. |
| Remove(name) | Removes the item with the specified name from the collection. |

# The Insert method of the Cache class

| Method | Description |
|---|---|
| Insert(name, value, dependency, absolute, sliding) | Adds an item to the cache collection with a CacheDependency object (which can be null) and either an absolute expiration (like 20 minutes from now) or a sliding expiration (like 20 minutes from last access). Use the System.Web.Caching.Cache enumeration for the expiration. |

# Common methods of the HttpApplicationState class

| Method | Description |
|---|---|
| Clear() | Removes all items from the application state collection. |
| Lock() | Locks the application state collection so only the current user can access it. |
| Unlock() | Unlocks the application state collection so other users can access it. |

# Two statements that add items to application state and cache

```
Application.Add("ClickCount", 0);
Cache.Add("states", states);
```

# Two statements that retrieve an item from application state and cache

```
int applicationCount = Convert.ToInt32(Application["ClickCount"]);
List<string> states = (List<string>)Cache["states"];
```

# Two statements that retrieve an item from a non-page class

```
int applicationCount =
Convert.ToInt32(HttpContext.Current.Application["ClickCount"]);
List<string> states = (List<string>)HttpContext.Current.Cache["states"];
```

# A statement that adds an item to cache with an absolute expiration time

```
Cache.Insert("states", states, null, DateTime.Now.AddMinutes(20),
System.Web.Caching.Cache.NoSlidingExpiration);
```