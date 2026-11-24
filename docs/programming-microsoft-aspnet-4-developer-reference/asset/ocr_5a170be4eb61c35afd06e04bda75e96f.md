benefit in this case is that you release a lot of the worker process memory while gaining the chance to store much larger amounts of data on disk.

A much more enticing scenario, however, is using a distributed cache instead of a server-bound cache to store the output of pages. AppFabric Caching Services, as well as many of the commercial solutions I mentioned earlier in the chapter, offer an ASP.NET-compatible output cache provider that you roll in your application in lieu of the default one. Here's how you change the output cache provider. It is as simple as editing a section of the web.config file:

```
<caching>
<outputCache defaultProvider="AspNetInternalProvider">
    <providers>
        <add name="FileCache"
             type="Samples.YourCacheProvider, Samples" />
    </providers>
</outputCache>
</caching>
```

A custom output cache provider is a class that inherits from System.Web.Caching.OutputCacheProvider which, in turn, inherits from ProviderBase. The class consists of four abstract methods, as shown here:

```
public abstract Object Add(String key, Object entry, DateTime utcExpiry);
public abstract Object Get(String key);
public abstract void Remove(String key);
public abstract void Set(String key, Object entry, DateTime utcExpiry);
```

In ASP.NET 4, the mechanism of output caching has been made open, but no additional providers are provided as part of the framework. At the following URL, however, you can find the source code of the AppFabric Caching Services output provider written by one of the Microsoft ASP.NET architects: http://aspnet.codeplex.com/releases/view/46576.

# ## Summary

The ability to store in-memory chunks of frequently accessed data becomes a winning factor in the building of scalable Web applications that handle significant volumes of data. Caching, however, is a double-edged sword, and if it's abused or misused, it can easily morph into an insidious weakness. This typically happens when the quantity of memory-held information grows uncontrolled and beyond a reasonable threshold. Aside from the performance repercussions, the theoretical possibility that the data stored in the cache can grow uncontrolled also opens up security concerns. A denial-of-service (DoS) attack, in fact, might succeed in flooding the Web server's memory with useless data if the caching subsystem is not well designed.