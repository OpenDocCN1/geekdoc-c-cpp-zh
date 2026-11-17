```
}
else
{
string data = await FetchDataFromDatabaseAsync(key); // Fetch data from database
cache.Set(key, data, TimeSpan.FromMinutes(10)); // Cache data for 10 minutes
return data;
}
}
...
```

In this example, the `MemoryCache` class is used for in-memory caching of data retrieved from the database. Cached data is stored with an expiration time to ensure freshness and avoid stale data.

# **Minimizing Round-Trips:**