Notice that the indexer accesses values of type TValue by using a key of type TKey. To create and use a dictionary called directory containing Person values identified by string keys, you could use the following code:

```
struct Person
{
    ...
}

...

Dictionary<string, Person> directory = new Dictionary<string, Person>();
Person john = new Person();
directory["John"] = john;
...

Person author = directory["John"];
```

As with the generic Queue class, the compiler detects attempts to store values other than Person structures in the directory, as well as ensures that the key is always a string value. For more information about the Dictionary class, you should read the Visual Studio 2010 documentation.

> Note You can also define generic structures and interfaces by using the same type-parameter syntax as generic classes.

# Generics vs. Generalized Classes

It is important to be aware that a generic class that uses type parameters is different from a generalized class designed to take parameters that can be cast to different types. For example, the System.Collections.Queue class is a generalized class. There is a single implementation of this class, and its methods take object parameters and return object types. You can use this class with ints, strings, and many other types, but in each case, you are using instances of the same class and you have to cast the data you are using to and from the object type.

Compare this with the System.Collections.Generic.Queue<T> class. Each time you use this class with a type parameter (such as Queue<int> or Queue<string>), you actually cause the compiler to generate an entirely new class that happens to have functionality defined by the generic class. What this means is that Queue<int> is a completely different type from Queue<string>, but they both happen to have the same behavior. You can think of a generic class as one that defines a template that is then used by the compiler to generate new type-specific classes on demand. The type-specific versions of a generic class (Queue<int>, Queue<string>, and so on) are referred to as constructed types, and you should treat them as distinctly different types (albeit ones that have a similar set of methods and properties).