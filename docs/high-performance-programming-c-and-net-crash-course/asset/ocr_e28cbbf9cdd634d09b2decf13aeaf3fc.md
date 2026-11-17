In this example, `ImmutableHashSet<int>` ensures thread safety by returning a new immutable set when adding or modifying elements.

**3. Concurrent Collections:** .NET provides concurrent collection types in the `System.Collections.Concurrent` namespace, such as `ConcurrentDictionary`, `ConcurrentQueue`, and `ConcurrentBag`, which are designed for thread-safe operations without explicit locking.

```
```csharp
public class ConcurrentCounter

{
    private readonly ConcurrentDictionary<string, int> counts = new ConcurrentDictionary<string, int>();

    public void Increment(string key)

    {
        counts.AddOrUpdate(key, 1, (_, oldValue) => oldValue + 1);

    }

    public int GetCount(string key)
```
```