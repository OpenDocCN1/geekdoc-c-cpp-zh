followed immediately by a type parameter list. Defining a generic class:

```
```csharp
public class NamedContainer<T>
{
    public NamedContainer(T item, string
        name)
    {
        Item = item;
        Name = name;
    }

    public T Item { get; }
    public string Name { get; }
}
```
```

Inside the body of the class, we can use the type parameter T anywhere you would normally see a type name. In this case, we have used it as the type of a constructor argument and also the Item property. We could define fields of type T too.

The class in the example above defines, like any generic type, not a complete type. A generic type declaration is not constrained, meaning that type parameters must be filled in to produce a complete type. When type arguments are supplied, the result is sometimes called a constructed type.

You can use a constructed generic type anywhere you would use a normal type. For example, you can use them as the types for method parameters and return values, fields, or properties. You can even use one as a type argument for another generic type.