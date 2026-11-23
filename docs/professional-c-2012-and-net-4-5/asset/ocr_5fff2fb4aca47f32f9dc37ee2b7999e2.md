```
absoluteExpiration: Cache.NoAbsoluteExpiration,
slidingExpiration: TimeSpan.FromMinutes(30),
priority: CacheItemPriority.Normal, OnRemoveCallback: null);
}
```

The Add method of the Cache class enables flexible control of the cache object added. The first and second parameters define the key and the value of the object.

# Cache Dependency

The third parameter is of type CacheDependency. The dependency can define when the cache object is invalidated. Besides passing a CacheDependency, any type that derives from the class CacheDependency can be added, such as SqlCacheDependency and AggregateCacheDependency. With such a dependency, it is possible to load the content of a file to the cache and create a dependency on the file—when the file changes, the cache object is invalidated.

# Time

The fourth and fifth parameter define when the cache should be invalidated. With the absoluteExpiration parameter, a dateTime can be specified that indicates an absolute time when the cache should be invalidated. The slidingExpiration parameter allows a TimeSpan. Only one of these two values can be set. If slidingExpiration is used, the absolute time must be set to Cache.NoAbsoluteExpiration. Conversely, if the absoluteExpiration is used, the TimeSpan must be set to Cache.NoSlidingExpiration.

# Priority

Another parameter enables you to specify the priority of an object. When there's not enough memory available for the web application, the ASP.NET runtime removes cache objects. Cache objects with a lower priority are removed before objects with a higher priority. The priority is defined with an enumeration of type CacheItemPriority. The values are Low, BelowNormal, Normal, AboveNormal, High, and NotRemovable.

# Callback Method

With the last parameter, a callback method of type CacheItemRemovedCallback can be defined. This method is invoked when the cache item is removed. The reason for removing the cache item is found in the CacheItemRemovedReason enumeration. DependencyChanged, Expired, Removed, and Underused are the possible values. With the callback handler you can decide—for example, if the cache consists of file content loaded—to reload the cache if the dependency changed. Of course, the cache item shouldn't be recreated immediately if the reason for removing the cache item is low memory.

# Profiles

If you've ever done any shopping online, then you are familiar with websites whose shopping-cart functionality fails to hold the selected items during the session. This creates a very bad user experience. When users take a break during their online shopping and a timeout occurs, they should not lose the items already selected. Otherwise, users must waste time retracing their steps and filling their baskets again. Companies who design their site this way can expect to lose sales. Instead, shopping cart items should be put into a database. ASP.NET profiles make this an easy task.

# Profile Provider

The Profile API is based on a provider model. Providers are used with many features of ASP.NET—for example, you've already seen providers for session state. A provider derives from the base class ProviderBase in the namespace System.Configuration. Provider. Profile providers derive from the base class ProfileProvider, which itself derives from SettingsProvider. The one profile provider that is included with the .NET Framework is SqlProfileProvider. This provider stores profile information in the SQL Server database. The default provider is configured with machine.config and uses the SQL Server database defined with the connection string LocalSqlServer, as shown: