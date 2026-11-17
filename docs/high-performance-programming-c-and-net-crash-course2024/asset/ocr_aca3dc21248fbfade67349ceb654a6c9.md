```
{
    lock (lockObject)
    {
        return count;
    }
}
```

...

In the example above, the `lock` statement is used to synchronize access to the `count` field, ensuring that only one thread can modify or read the count at a time.

+   2. Immutable Data Structures: Immutable data structures are inherently thread-safe because they cannot be modified after creation. In .NET, immutable types such as `string`, `DateTime`, and `ImmutableArray` provide thread safety guarantees.

...
csharp