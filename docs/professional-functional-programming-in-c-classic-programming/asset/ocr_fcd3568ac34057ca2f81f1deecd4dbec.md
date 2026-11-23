disallow, variance at compile time. Microsoft has gone to the effort of adding these keywords to many standard .NET interfaces, like IEnumerable<T>:

```
public interface IEnumerable<out T> : IEnumerable {
 ...
}
```

For this interface, the data flow of type T objects is clear: they can only ever be retrieved from methods supported by this interface, not passed into them. As a result, it is possible to construct an example similar to the List<T> attempt described previously, but using IEnumerable<T>:

```
IEnumerable<object> objectSequence = new List<object>();
IEnumerable<string> stringSequence = new List<string>();
objectSequence = stringSequence;
```

This code is acceptable to the C# compiler since version 4.0 because IEnumerable<T> is covariant due to the out specifier on the type parameter T.

When working with generic types, it is important to be aware of variance and the way the compiler is applying various kinds of trickery in order to make your code work the way you expect it to. There’s more to know about variance than is covered in this chapter, but this shall suffice to make all further code understandable.

# SUMMARY

Generics are today an important tool in the C# language, and they are widely used in the .NET Framework to construct flexible general purpose APIs. It is important for any C# programmer to have a good understanding of the caller side of generic APIs, although most programmers may never have the requirement of creating their own generic APIs. Familiarity with generic syntax is important for your understanding of code examples in upcoming chapters. Many of these use extensive lists of generic parameters — hopefully this chapter helps make such code less intimidating.