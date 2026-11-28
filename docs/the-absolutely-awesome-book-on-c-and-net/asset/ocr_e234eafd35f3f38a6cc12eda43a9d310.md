```
```csharp
object IEnumerator.Current => Current;
public bool MoveNext()
{
    index++;
    return index < array.Length;
}
```
```

In this implementation, the Current property returns the default value for the type when the enumerator is positioned before the first item or after the last item. This is not required by the interface specification as the value is not defined in such cases and the Current property should not even be accessed from consuming code.

There are two more methods that need to be implemented:

```
```csharp
public void Reset()
{
    index = -1;
}
public void Dispose()
{ }
```
```

The Reset method resets the position back to the beginning. However, it's not required to be implemented and should not be relied upon in the consuming code. The method could simply throw a NotSupportedException when invoked.

The Dispose method is empty in my case because the class isn't handling any unmanaged resources. Otherwise I would need to do all the cleanup inside it (e.g. close connection to a database). You can read more about implementing the Dispose method correctly in Chapter 30: "What's special about the IDisposable interface?".

With all this code in place, a method returning an IEnumerable can now simply create a new instance of the ArrayWrapper<T> class:

```
```csharp
public static IEnumerable<T> GetArrayWrapper<T>(T[] array) => new ArrayWrapper<T>(array);
```
```

Fortunately, you usually won't need to implement the IEnumerable and IEnumerator interfaces to return an IEnumerable. You can avoid writing all of that code by taking advantage of support for iterators in C#. By using the yield return keywords,