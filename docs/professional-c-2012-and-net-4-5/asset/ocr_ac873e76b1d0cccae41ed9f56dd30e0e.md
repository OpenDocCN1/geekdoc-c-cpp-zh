# # WINDOWS RUNTIME COMPONENTS

Although you have seen that there are differences between the Windows Runtime and .NET in terms of types, many of them map easily. For example, the `string` directly maps to a `string`. The differences are extremely important if you create Windows Runtime components with .NET. Visual Studio offers a Windows Runtime Component template with the application templates. Using this, you can create a component that is available for other languages using the Windows classes, such as C++ and JavaScript. This differs from the Portable Class Library template where you create assemblies with .NET variants, such as applications using the full .NET Framework, Silverlight, or Windows Runtime with C#.

When creating Windows Runtime components, the public classes offered must be sealed. Only sealed types are supported—with the exception of UI components, for which sealing is not strict. The following sections take a closer look at both the automatic mappings and the sometimes not so automatic mappings.

# ## Collections

The Windows Runtime defines collection interfaces that automatically map to .NET collection interfaces as shown in the following table:

| WINDOWS RUNTIME | .NET |
|---|---|
| Iterable<T> | IEnumerable<T> |
| Iterator<T> | IEnumerator<T> |
| IVector<T> | IList<T> |
| IVectorView<T> | IReadOnlyList<T> |
| IMap<K, V> | IDictionary<K, V> |
| IMapView<K, V> | IReadOnlyDictionary<K, V> |

When creating a Windows Runtime component, you need to return an interface, such as `IList<string>` shown in the following code snippet. Returning `List<string>` directly is not possible. `IList<string>` automatically maps to `IVector<T>`. Similarly, you can use `IList<T>` as a parameter with methods.

```
```csharp
public IList<string> GetStringList()
{
    return new List<string> { "one", "two" };
}
```
```

# ## Streams

Streams differ from collections. The foundation for working with Windows Runtime streams are, of course, interfaces. The `Windows.Storage.Streams` namespace also offers concrete stream classes such as `FileInputStream`, `FileOutputStream`, and `RandomAccessStream`, and reader and writer classes using streams such as `DataReader` and `DataWriter`. All these classes are based on the interfaces. .NET doesn’t use interfaces for streams. Public signatures of Windows Runtime components always require interfaces for streams such as `InputStream`, `IOutputStream`, and `IRandomAccessStream`. Mapping these interfaces to .NET types and vice versa is done with extension methods defined within the `WindowsRuntimeStreamExtensions` class. As shown in the following code snippet, `AsStreamForRead` creates a `Stream` object from an `IInputStream`:

```
```csharp
public void StreamSample(InputStream inputStream)
{
    var reader = new StreamReader(inputStream.AsStreamForRead());
    //...
}
```
```