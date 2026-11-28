# Q43. How does the compiler handle the IEnumerable<T> interface?

The generic IEnumerable<T> interface provides a unified way for iterating over a collection of items. It is implemented by all the built-in collections in the Base Class Library.

The interface contains only a single method GetEnumerator which returns an instance of the IEnumerator<T> interface. The members of this interface can then be used to implement the iteration:

```
using (var enumerator = collection.GetEnumerator())
{
    while (enumerator.MoveNext())
    {
        var item = enumerator.Current;
        // process item
    }
}
```

As you can see, only two members of the IEnumerable<T> interface are explicitly used in the code: