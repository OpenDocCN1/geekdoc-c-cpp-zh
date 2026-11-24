

```
hostId="879796007"
size="1007"
leadHost="true"
account="MyLaptop\\Dino"
cacheHostName="AppFabricCachingService"
name="My_Laptop"
cachePort="22233" />
</hosts>
</dataCache>
</configuration>
```

Each server can have one or multiple caches of data. A data cache is simply a logical way of grouping data. Each enabled server has one default data cache (which is unnamed), but you are allowed to create your own. Data caches can be individually configured.

Each data cache is optionally made of regions. A region is a logical way of grouping data within a given data cache. Each region is defined programmatically on a given server and, unlike data caches, they do not span multiple servers. Finally, you have cached objects. A cached object is simply the data you store either directly in the data cache or in a region. Figure 18-5 provides an illustration.

![](img/d5885b58b7e505fdf2c39c12f41dce6f_772_0.png)

FIGURE 18-5 Data caches and regions.

In Figure 18-5, you see that named and unnamed caches can span multiple servers, whereas optional regions are specific to just one server and are usually created via Windows PowerShell. As a developer, you are not interested in the location of a region; you only need to know whether it exists and what data it contains. In this way, you can provide more information to ACS and make it return data more quickly.

> Note To be precise, in ACS an unnamed cache is not really unnamed. It is just named in a default way and must still be explicitly created via the administration console of Windows PowerShell. The "unnamed" cache gets the name of "default". The only difference between this and a regular named cache is that you can gain access to it using an additional shortcut method on the cache factory object—GetDefaultCache.

## Client-Side Configuration of Caching Services

To use ACS in your ASP.NET pages, you need to configure the Web server environment first. This requires adding a section to the application's web.config file. Here's a snippet:

```
<dataCacheClient>
    <localCache isEnabled="false" />
    <hosts>
      <host name="Server01" cachePort="22233" />
      ...
    </hosts>
</dataCacheClient>
```

Obviously, you must first have available a bunch of AppFabric assemblies on the Web server so that you can safely declare the new dataCacheClient section in the configuration. For some reason, the ACS assemblies don't show up in the Microsoft Visual Studio list of available assemblies and you have to catch them yourself in the folds of the %System%\AppFabric directory. You need to pick up two assemblies: Microsoft.ApplicationServer.Caching.Core and Microsoft.ApplicationServer.Caching.Client.

```
<configuration>
  <configSections>
    <section name="dataCacheClient"
      type="Microsoft.ApplicationServer.Caching.DataCacheClientSection,
      Microsoft.ApplicationServer.Caching.Core"
      allowLocation="true"
      allowDefinition="Everywhere" />
  </configSections>
  ...
</configuration>
```

The dataCacheClient section specifies the desired deployment type, the list of hosts that provide cache data, and any optional settings regarding the local cache.

An ACS client can connect to all listed hosts. The ACS infrastructure tracks the placement of cached objects across all hosts and routes your client straight to the right host when a request for a particular cached object is made.

Important Note that some old documentation and literature still refer to this feature as one of two possible deployment strategies: routing and simple. In the final version of ACS, the simple deployment mode is no longer supported. The drawback is that the same state documentation and literature suggests you add a deployment attribute to the dataCacheClient section, which will cause a runtime configuration exception as the code attempts to gain access to the cache factory.

If you enable the local cache, any retrieved objects are saved in a local cache within the ACS client, thus forming an additional layer of virtual memory. The local cache takes precedence over data in the cluster. Note that ACS performs no automatic checks on data in the cluster to detect possible recent changes that occurred for the objects in the local cache. In other words, by using the local cache you trade speed of data retrieval for data accuracy.

Note To install AppFabric Caching Services on a machine intended to serve as a cache cluster, you also need to have IIS 7 Manager for Remote Administration enabled on that machine.

## Programming Caching Services

Let's look at some sample code. The entry point in ACS is the cache factory object. The factory, then, will gain you access to any data cache available in the system. The simplest way to get a factory is shown here:

```
var factory = new DataCacheFactory();
```

The factory needs to consume some information to be successfully instantiated. You can provide configuration settings as a constructor parameter or let the class figure it out itself from the configuration file. Here's the fluent code you can use to initialize the factory without using the web.config file:

```
var servers = new List<DataCacheServerEndpoint>(1)
{
    new DataCacheServerEndpoint("Server01", 22233)
};
var configuration = new DataCacheFactoryConfiguration
{
    Servers = servers,
    LocalCacheProperties = new DataCacheLocalCacheProperties()
};
var factory = new DataCacheFactory(Configuration);
```

The next steps are straightforward. First, you get a data cache and then you start reading and writing data to it. A data cache must be created administratively using the Windows PowerShell console. Here's the command you need to create a named cache. (As mentioned, you use the name default to create the default unnamed cache.)

```
New-Cache -cachename yourCache
```

In this way, you get a named cache with the same default settings as the default unnamed cache. Of course, you can express additional parameters on the command line. For example, the following line creates a cache with no eviction policy enabled:

```
New-Cache -cachename yourCache -eviction:none
```

To get command line information, you can type the following:

```
New-Cache -?
```

If the requested cache is not available, the constructor of `DataCacheFactory` just throws an exception:

```
var factory = new DataCacheFactory();
var dinoCache = factory.GetCache("Dino");
var defaultCache = factory.GetDefaultCache();
```

From this point on, you can use the object returned by `GetCache` and `GetDefaultCache` in much the same way you would use the native `Cache` object of ASP.NET. With just a little difference, you now can access information stored across a (expansible) cluster of servers:

```
dinoCache[key] = value;
```

Of course, you might want to call the factory and get cache objects only once in the application, preferably at startup. Unlike to the ASP.NET `Cache`, you don't have dependencies, but you do have regions, search capabilities, and a rich event model (through which you can simulate some of the ASP.NET cache dependencies).

> Note Interestingly, after you install AppFabric Caching Services, you also have a new (and free) out-of-process session provider that uses caching services to store your session data. You might want to check out the documentation to find out more details.

## Other Solutions

As a matter of fact, most distributed applications today need distributed caching and just can't afford the native ASP.NET `Cache` object. AppFabric Caching Services is a solution that addresses many scenarios, but overall it is not feature-complete yet from the perspective of a realistic distributed cache. What other solutions are available?

## Memcached

Memcached (http://memcached.org) is a popular, open-source distributed cache widely used by some popular social networks. Facebook is the most illustrious example. Technically speaking, Memcached can be hosted on a number of platforms, including Windows. Memcached, however, was originally created for Unix-based machines. For this reason, it's often associated with PHP and, in general, with the LAMP stack (where LAMP stands for Linux, Apache, MySQL, and PHP/Python/Perl).

Memcached runs as a background service on a variety of servers and communicates with the outside world through a configured port (usually port 11211). Client applications employ ad hoc libraries to contact a Memcached-equipped server and read or write data. A client can connect to any available servers; servers, on the other hand, are isolated from one another. The server stores data in memory and applies an eviction policy when it runs short of RAM.

A .NET library that can be used to talk to a Memcached installation (regardless of the host environment) can be found at http://sourceforge.net/projects/memcacheddotnet.

Note It is Memcache or Memcached? Both names seem to be frequently used to mean the same product. The product name is Memcache, but because on Unix it runs as a daemon, the program file has been named with a trailing “d” just to stay consistent with Unix naming conventions for daemons. It soon became common to use Memcached to refer to either the product or the executable. A subtler question is, how should you pronounce that? Should it be like the past form of “to cache” or like it would be in a Unix environment—that is, memcache-dee? In the end, it’s up to you!

## SharedCache

Written in C# and entirely based on .NET managed code, SharedCache (sharedcache.com) is another open-source distributed and replicated cache for use in server farms. SharedCache supports three deployment scenarios: a partitioned cache, a replicated cache, and a single instance.

With a partitioned cache, the entire data set is split across the active servers that form the cluster of cache server machines. With a replicated cache, each cache server contains the entire data set. In this case, the runtime infrastructure is responsible for keeping data over the servers in sync. Finally, the single instance mode entails you having a single cache server but host it out of process with respect to the client Web application. Moving from one configuration to another doesn’t require code refactoring; it’s simply a matter of configuration.

## Commercial Solutions

With good products available for free or under open-source licenses, why should you ever consider commercial solutions, then? The answer is simple: commercial solutions offer more advanced features, capabilities and, especially, support. At their core, both commercial and free solutions provide a fast and scalable caching layer; the difference is in the extras that are provided. If you’re OK with the core features you get from ACS or the community edition of
