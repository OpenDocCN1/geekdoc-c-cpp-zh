
The class UserPreferences is declared with the static modifier; thus, it cannot be instantiated and can only contain static members. The static constructor initializes the BackColor property depending on the day of the week (code file StaticConstructorSample/UserPreferences.cs):

```
public static class UserPreferences
{
    public static Color BackColor { get; }
    static UserPreferences()
    {
        DateTime now = DateTime.Now;
        if (now.DayOfWeek == DayOfWeek.Saturday
            || now.DayOfWeek == DayOfWeek.Sunday)
        {
            BackColor = Color.Green;
        }
        else
        {
            BackColor = Color.Red;
        }
    }
}
```

This code makes use of the System.DateTime struct that is supplied with the .NET Framework. DateTime implements a static property Now that returns the current time. DayOfWeek is an instance property of DateTime that returns an enum value of type DayOfWeek.

Color is defined as an enum type and contains a few colors. The enum types are explained in detail later in the section Enums (code file StaticConstructorSample/Color.cs):

```
public enum Color
{
    White,
    Red,
    Green,
    Blue,
    Black
}
```

The Main method just invokes the Console.WriteLine method and writes the user preferences back color to the console (code file StaticConstructorSample/Program.cs):

```
class Program
{
    static void Main()
    {
        Console.WriteLine(
            $"User-preferences: BackColor is: {UserPreferences.BackColor}");
    }
}
```

Compiling and running the preceding code results in the following output:

User-preferences: BackColor is: Color Red

Of course, if the code is executed during the weekend, your color preference would be Green.

## STRUCTS

So far, you have seen how classes offer a great way to encapsulate objects in your program. You have also seen how they are stored on the heap in a way that gives you much more flexibility in data lifetime but with a slight cost in performance. This performance cost is small thanks to the optimizations of managed heaps. However, in some situations all you really need is a small data structure. In those cases, a class provides more functionality than you need, and for best performance you probably want to use a struct. Consider the following example using a reference type:

```
public class Dimensions
{
    public Dimensions(double length, double width)
    {
        Length = length;
        Width = width;
    }
    public double Length { get; }
    public double Width { get; }
}
```

This code defines a class called Dimensions, which simply stores the length and width of an item. Suppose you're writing a furniture-arranging program that enables users to experiment with rearranging their furniture on the computer, and you want to store the dimensions of each item of furniture. All you have are two numbers, which you'll find convenient to treat as a pair rather than individually. There is no need for a lot of methods, or for you to be able to inherit from the class, and you certainly don't want to have the .NET runtime go to the trouble of bringing in the heap, with all the performance implications, just to store two doubles.

As mentioned earlier in this chapter, the only thing you need to change in the code to define a type as a struct instead of a class is to replace the keyword class with struct:

```
public struct Dimensions
{
    public Dimensions(double length, double width)
    {
        Length = length;
        Width = width;
    }
    public double Length { get; }
    public double Width { get; }
}
```

Defining functions for structs is also exactly the same as defining them for classes. You've already seen a constructor with the Dimensions struct. The following code demonstrates adding the property Diagonal to invoke the Sqrt method of the Math class (code file StructsSample/Dimension.cs):

```
public struct Dimensions
{
    public double Length { get; }
    public double Width { get; }
    public Dimensions(double length, double width)
    {
        Length = length;
        Width = width;
    }
    public double Diagonal => Math.Sqrt(Length * Length + Width * Width);
}
```

Structs are value types, not reference types. This means they are stored either in the stack or inline (if they are part of another object that is stored on the heap) and have the same lifetime restrictions as the simple data types:

- Structs do not support inheritance.
- There are some differences in the way constructors work for structs. If you do not supply a default constructor, the compiler automatically creates one and initializes the members to its default values.
- With a struct, you can specify how the fields are to be laid out in memory (this is examined in Chapter 16, which covers attributes).

Because structs are really intended to group data items together, you'll sometimes find that most or all of their fields are declared as public. Strictly speaking, this is contrary to the guidelines for writing .NET code—according to Microsoft, fields (other than `const` fields) should always be private and wrapped by public properties. However, for simple structs, many developers consider public fields to be acceptable programming practice.

> NOTE Behind the scenes, the `int` type (`System.Int32`) is a struct with a public field. The new type `System.ValueType` is a struct that contains one or more public fields. `ValueTuple` is discussed in detail in Chapter 13, “Functional Programming with C#.”

The following sections look at some of these differences between structs and classes in more detail.

### Structs Are Value Types

Although structs are value types, you can often treat them syntactically in the same way as classes. For example, with the definition of the `Dimensions` class in the previous section, you could write this:

```
var point = new Dimensions();
point.Length = 3;
point.Width = 6;
```

Note that because structs are value types, the `new` operator does not work in the same way as it does for classes and other reference types. Instead of allocating memory on the heap, the `new` operator simply calls the appropriate constructor, according to the parameters passed to it, initializing all fields. Indeed, for structs it is perfectly legal to write this:

```
Dimensions point;
point.Length = 3;
point.Width = 6;
```

If `Dimensions` were a class, this would produce a compilation error, because `point` would contain an uninitialized reference—an address that points nowhere, so you could not start setting values to its fields. For a struct, however, the variable declaration actually allocates space on the stack for the entire struct, so it’s really to assign values to it. The following code, however, would cause a compilation error, with the compiler complaining that you are using an uninitialized variable:

```
Dimensions point;
double a = point.Length;
```

Structs follow the same rule as any other data type: Everything must be initialized before use. A struct is considered fully initialized either when the `new` operator has been called against it or when values have been individually assigned to all its fields. Also, of course, a struct defined as a member field of a class is initialized by being zeroed out automatically when the containing object is initialized.

The fact that structs are value types affects performance, though depending on how you use your struct, this can be good or bad. On the positive side, allocating memory for structs is very fast because this takes place inline or on the stack. The same is true when they go out of scope. Structs are cleaned up quickly and don’t need to wait on garbage collection. On the negative side, whenever you pass a struct as a parameter or assign a struct to another struct (as in `a = b`, where `a` and `b` are structs), the full contents of the struct are copied, whereas for a class only the reference is copied. This results in a performance loss that varies according to the size of the struct, emphasizing the fact that structs are really intended for small data structures.

Note, however, that when passing a struct as a parameter to a method, you can avoid this performance loss by passing it as a `ref` parameter—in this case, only the address in memory of the struct will be passed in, which is just as fast as passing in a class. If you do this, though, be aware that it means the called method can, in principle, change the value of the struct. This is shown later in this chapter in the section “Passing Parameters by Value and by Reference.”
