We have already mentioned string and primitive types as immutable types in the .NET framework. However, there is also a selection of immutable collection types available.

Technically, they are not really a part of the .NET framework, since they are distributed out-of-band as a stand-alone NuGet package (System.Collections.Immutable). On the other hand, they are an integral part of .NET Core, the new open-source cross-platform .NET runtime. You can read more about them in Chapter 48 – "How are immutable collections different from other collections?"

A much better-known functional API in the .NET framework is LINQ (the entire section VI of the book is dedicated to it). Although it is not commonly advertised as being functional, it manifests many previously introduced functional properties.

If we take a closer look at LINQ extension methods, it quickly becomes obvious that almost all of them are declarative in nature: they allow us to specify what we want to achieve, not how:

```
```csharp
var result = persons
    .Where(p => p.FirstName == "John")
    .Select(p => p.LastName)
    .OrderBy(s => s.ToLower())
    .ToList();
```
```

The above query returns an ordered list of last names of people named John. Instead of providing a detailed sequence of operations to perform, we only described the desired result. The available extension methods are also easy to compose using the chaining syntax.

Although LINQ functions are not necessarily acting on immutable types, they are still pure functions, unless made impure by passing mutating functions as arguments. They are implemented to act on collections of type IEnumerable which is a read-only interface. They don't modify the items in the collection. Their result only depends on the input arguments and they don't create any global side effects, as long as the functions passed as arguments are also pure. In the example above, neither the persons collection, nor any of the items in it will be modified.

Many LINQ functions are higher-order functions: they accept other functions as arguments. In the sample code above, lambda expressions are passed in as function arguments, but they could easily be defined elsewhere and passed in instead of created inline: