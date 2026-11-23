
In the Main() method the DocumentManager<T> class is instantiated with the type Document that implements the required interface IDocument. Then new documents are added and displayed, and one of the documents is retrieved:

```csharp
static void Main()
{
    var dm = new DocumentManager<Document>();
    dm.AddDocument(new Document("Title A", "Sample A"));
    dm.AddDocument(new Document("Title B", "Sample B"));
    dm.DisplayAllDocuments();

    if (dm.IsDocumentAvailable)
    {
        Document d = dm.GetDocument();
        Console.WriteLine(d.Content);
    }
}
```

The DocumentManager now works with any class that implements the interface IDocument.

In the sample application, you've seen an interface constraint. Generics support several constraint types, indicated in the following table.

| CONSTRAINT | DESCRIPTION |
| :--- | :--- |
| where T: struct | With a struct constraint, type T must be a value type. |
| where T: class | The class constraint indicates that type T must be a reference type. |
| where T: IFoo | specifies that type T is required to implement interface IFoo. |
| where T: Foo | specifies that type T is required to derive from base class Foo. |
| where T: new() | is a constructor constraint and specifies that type T must have a default constructor. |
| where T1: T2 | With constraints it is also possible to specify that type T1 derives from a generic type T2. This constraint is known as naked type constraint. |

> Constructor constraints can only be defined for the default constructor. It is not possible to define a constructor constraint for other constructors.

With a generic type, you can also combine multiple constraints. The constraint where T: IFoo, new() with the MyClass<T> declaration specifies that type T implements the interface IFoo and has a default constructor:

```csharp
public class MyClass<T>
    where T: IFoo, new()
{
    //...
}
```

> One important restriction of the where clause with C# is that it isn't possible to define operators that must be implemented by the generic type. Operators cannot be defined in interfaces. With the where clause, it is only possible to define base classes, interfaces, and the default constructor.

## Inheritance

The `LinkedList<T>` class created earlier implements the interface `IEnumerable<T>`:

```csharp
public class LinkedList<T>: IEnumerable<T>
{
    //...
}
```

A generic type can implement a generic interface. The same is possible by deriving from a class. A generic class can be derived from a generic base class:

```csharp
public class Base<T>
{
}

public class Derived<T>: Base<T>
{
}
```

The requirement is that the generic types of the interface must be repeated, or the type of the base class must be specified, as in this case:

```csharp
public class Base<T>
{
}

public class Derived<T>: Base<string>
{
}
```

This way, the derived class can be a generic or non-generic class. For example, you can define an abstract generic base class that is implemented with a concrete type in the derived class. This allows you to do specialization for specific types:

```csharp
public abstract class Calc<T>
{
    public abstract T Add(T x, T y);
    public abstract T Sub(T x, T y);
}

public class IntCalc: Calc<int>
{
    public override int Add(int x, int y)
    {
        return x + y;
    }

    public override int Sub(int x, int y)
    {
        return x - y;
    }
}
```

## Static Members

Static members of generic classes require special attention. Static members of a generic class are only shared with one instantiation of the class. Let's have a look at one example, where the class `StaticDemo<T>` contains the static field `x`:

```csharp
public class StaticDemo<T>
{
    public static int x;
}
```

Because the class `StaticDemo<T>` is used with both a `string` type and an `int` type, two sets of static fields exist:

```csharp
StaticDemo<string>.x = 4;
StaticDemo<int>.x = 5;
Console.WriteLine(StaticDemo<string>.x); // writes 4
```

## Generic Interfaces

Using generics, you can define interfaces that define methods with generic parameters. In the linked list sample, you've already implemented the interface `IEnumerable<T>`, which defines a `GetEnumerator()` method to return `IEnumerator<T>`. .NET offers a lot of generic interfaces for different scenarios; examples include `IComparable<T>`, `ICollection<T>`, and `IEnumerable<T>`. Often older, non-generic versions of the same interface exist; for example, .NET 1.0 had an `IComparable` interface which was based on objects. `IComparable<T>` is based on a generic type:

```csharp
public interface IComparable<T>
{
    int CompareTo(T other);
}
```

The older, non-generic `IComparable` interface requires an object with the `CompareTo()` method. This requires a cast to specific types, such as to the `Person` class for using the `LastName` property:

```csharp
public class Person : IComparable
{
    public int CompareTo(object obj)
    {
        Person other = obj as Person;
        return this.LastName.CompareTo(other.LastName);
    }
}
```

When implementing the generic version, it is no longer necessary to cast the object to a `Person`:

```csharp
public class Person : IComparable<Person>
{
    public int CompareTo(Person other)
    {
        return this.LastName.CompareTo(other.LastName);
    }
}
```

## Covariance and Contra-variance

Previous to .NET 4, generic interfaces were invariant. .NET 4 adds an important extension for generic interfaces and generic delegates with covariance and contra-variance. Covariance and contra-variance are about the conversion of types with argument and return types. For example, can you pass a `Rectangle` to a method that requests a `Shape`? Let's get into examples to see the advantages of these extensions.

With .NET, parameter types are covariant. Assume you have the classes `Shape` and `Rectangle`, and `Rectangle` derives from the `Shape` base class. The `Display()` method is declared to accept an object of the `Shape` type as its parameter:

```csharp
public void Display(Shape o) { }
```

Now you can pass any object that derives from the `Shape` base class. Because `Rectangle` derives from `Shape`, a `Rectangle` fulfills all the requirements of a `Shape` and the compiler accepts this method call:

```csharp
Rectangle r = new Rectangle { Width = 5, Height = 2.5 };
Display(r);
```

Return types of methods are contra-variant. When a method returns a Shape it is not possible to assign it to a Rectangle because a Shape is not necessarily always a Rectangle. The opposite is possible. If a method returns a Rectangle as the GetRectangle() method,

```csharp
public Rectangle GetRectangle();
```

the result can be assigned to a Shape.

```csharp
Shape a = GetRectangle();
```

Before version 4 of the .NET Framework, this behavior was not possible with generics. With C# 4, the language is extended to support covariance and contra-variance with generic interfaces and generic delegates.

Let's start by defining a Shape base class and a Rectangle class:

```csharp
public class Shape
{
    public double width { get; set; }
    public double height { get; set; }

    public override string ToString()
    {
        return String.Format("Width: {0}, Height: {1}", Width, Height);
    }
}
```

code snippet Variance/Shape.cs

```csharp
public class Rectangle: Shape
{
}
```

code snippet Variance/Rectangle.cs

## Covariance with Generic Interfaces

A generic interface is covariant if the generic type is annotated with the out keyword. This also means that type T is allowed only with return types. The interface IIndex is covariant with type T and returns this type from a read-only indexer:

```csharp
public interface IIndex<out T>
{
    T this[int index] { get; }
    int Count { get; }
}
```

code snippet Variance/IIndex.cs

> If a read-write indexer is used with the IIndex interface, the generic type T is passed to the method and also retrieved from the method. This is not possible with covariance — the generic type must be defined as invariant. Defining the type as invariant is done without out and in annotations.
