```
var success = concurrentDictionary.TryGetValue(newKey, out var
resource);
if (!success)
{
    lock (syncObject)
    {
        // was the resource created by another thread after the check
        // outside of lock?
        if (!concurrentDictionary.TryGetValue(newKey, out resource))
        {
            resource = ExpensiveResource.Create(newKey);
            concurrentDictionary.TryAdd(newKey, resource);
        }
    }
}
```

It is important to always thoroughly read the documentation for all concurrent collection classes to be aware of such implementation details.