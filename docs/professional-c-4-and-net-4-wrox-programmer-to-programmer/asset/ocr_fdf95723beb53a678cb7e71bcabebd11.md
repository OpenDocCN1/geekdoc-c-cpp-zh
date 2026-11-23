Because the class `StaticDemo<T>` is used with both a `string` type and an `int` type, two sets of static fields exist:

```
StaticDemo<string>.x = 4;
StaticDemo<int>.x = 5;
Console.WriteLine(StaticDemo<string>.x); // writes 4
```

# GENERIC INTERFACES

Using generics, you can define interfaces that define methods with generic parameters. In the linked list sample, you've already implemented the interface `IEnumerable<T>`, which defines a `GetEnumerator()` method to return `IEnumerator<T>`. .NET offers a lot of generic interfaces for different scenarios; examples include `IComparable<T>`, `ICollection<T>`, and `IEnumerable<T>`. Often older, non-generic versions of the same interface exist; for example, .NET 1.0 had an `IComparable` interface which was based on objects. `IComparable<T>` is based on a generic type:

```
public interface IComparable<T>
{
    int CompareTo(T other);
}
```

The older, non-generic `IComparable` interface requires an object with the `CompareTo()` method. This requires a cast to specific types, such as to the `Person` class for using the `LastName` property:

```
public class Person : IComparable
{
    public int CompareTo(object obj)
    {
        Person other = obj as Person;
        return this.lastName.CompareTo(other.LastName);
    }
}
```

When implementing the generic version, it is no longer necessary to cast the object to a `Person`:

```
public class Person : IComparable<Person>
{
    public int CompareTo(Person other)
    {
        return this.LastName.CompareTo(other.LastName);
    }
}//...
```

# Covariance and Contra-variance

Previous to .NET 4, generic interfaces were invariant. .NET 4 adds an important extension for generic interfaces and generic delegates with covariance and contra-variance. Covariance and contra-variance are about the conversion of types with argument and return types. For example, can you pass a `Rectangle` to a method that requests a `Shape`? Let's get into examples to see the advantages of these extensions.

With .NET, parameter types are covariant. Assume you have the classes `Shape` and `Rectangle`, and `Rectangle` derives from the `Shape` base class. The `Display()` method is declared to accept an object of the `Shape` type as its parameter:

```
public void Display(Shape o) { }
```

Now you can pass any object that derives from the `Shape` base class. Because `Rectangle` derives from `Shape`, a `Rectangle` fulfills all the requirements of a `Shape` and the compiler accepts this method call: