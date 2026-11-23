the `IEnumerator` interface. The interface `IEnumerator` then is used by the `foreach` statement to iterate through the collection.

> The `GetEnumerator()` method is defined with the interface `IEnumerable`. The `foreach` statement doesn't really need this interface implemented in the collection class. It's enough to have a method with the name `GetEnumerator()` that returns an object implementing the `IEnumerator` interface.

# IEnumerator Interface

![](bbox=[0.68, 0.25, 0.93, 0.46])

The `foreach` statement uses the methods and properties of the `IEnumerator` interface to iterate all elements in a collection. For this, `IEnumerator` defines the property `Current` to return the element where the cursor is positioned, and the method `MoveNext()` to move to the next element of the collection. `MoveNext()` returns true if there's an element, and false if no more elements are available.

The generic version of this interface `IEnumerator<T>` derives from the interface `IDisposable` and thus defines a `Dispose()` method to clean up resources allocated by the enumerator.

FIGURE 6-7

> The `IEnumerator` interface also defines the `Reset()` method for COM interoperability. Many .NET enumerators implement this by throwing an exception of type `NotSupportedException`.

# foreach Statement

The C# `foreach` statement is not resolved to a `foreach` statement in the IL code. Instead, the C# compiler converts the `foreach` statement to methods and properties of the `IEnumerator` interface. Here's a simple `foreach` statement to iterate all elements in the `persons` array and to display them person by person:

```
foreach (var p in persons)
{
    Console.WriteLine(p);
}
```

The `foreach` statement is resolved to the following code segment. First, the `GetEnumerator()` method is invoked to get an enumerator for the array. Inside a while loop — as long as `MoveNext()` returns true — the elements of the array are accessed using the `Current` property:

```
IEnumerator<Person> enumerator = persons.GetEnumerator();
while (enumerator.MoveNext())
{
    Person p = enumerator.Current;
    Console.WriteLine(p);
}
```