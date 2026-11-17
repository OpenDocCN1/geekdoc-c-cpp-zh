```
await _distributedCache.SetStringAsync(key, data, new DistributedCacheEntryOptions
{
    AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10) // Cache data for 10 minutes
utes
});
return data;
}
}
...
```

+   3. Output Caching: Caching entire rendered pages or HTTP responses at the output level to avoid processing and rendering for subsequent requests with the same parameters.

```
...
csharp
// Example of output caching in ASP.NET Core
[ResponseCache(Duration = 60)] // Cache response for 60 seconds
```