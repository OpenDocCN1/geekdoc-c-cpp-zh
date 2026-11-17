# - Caching for Data Retrieval:

```
'''csharp
// Example 5: Caching Data for Performance
public string GetCachedData(string key)
{
    if (cache.TryGetValue(key, out string cachedData))
    {
        return cachedData; // Return cached data
    }
    else
    {
        string data = FetchDataFromSource(key); // Fetch data from source
        cache[key] = data; // Cache the data
```