```
public void ReturnObject(T obj)
{
    pool.Enqueue(obj); // Return object to the pool
}
}
...
```

Usage of object pooling can reduce the overhead of object creation and destruction, especially for objects with costly initialization processes.

+   • **Avoid Large Object Allocations:** Be mindful of allocating large objects frequently, as they can lead to memory fragmentation and impact garbage collection performance. Consider alternatives such as memory pooling or splitting large objects into smaller chunks.

```
...`csharp
// Example 2: Avoiding Large Object Allocations
public void AllocateLargeObject()
```