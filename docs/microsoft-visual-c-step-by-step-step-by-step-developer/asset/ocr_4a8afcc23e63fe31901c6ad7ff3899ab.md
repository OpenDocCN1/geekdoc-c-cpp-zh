seconds to a value greater than 60. A better idea is to make the fields private and provide your structure with constructors and methods to initialize and manipulate these fields, as shown in this example:

```
struct Time
{
    private int hours, minutes, seconds;
    ...
    public Time(int hh, int mm, int ss)
    {
        this.hours = hh % 24;
        this.minutes = mm % 60;
        this.seconds = ss % 60;
    }
}

public int Hours()
{
    return this.hours;
}
}
```

**Note** By default, you cannot use many of the common operators on your own structure types. For example, you cannot use the equality operator (==) or the inequality operator (!=) to compare structure type variables. However, you can use the built-in Equals() method exposed by all structures to compare structure type variables. You can also explicitly declare and implement operators for your own structure types. The syntax for doing this is covered in Chapter 21, “Querying in-memory data by using query expressions.”

When you copy a value type variable, you get two copies of the value. In contrast, when you copy a reference type variable, you get two references to the same object. In summary, use structures for small data values for which it’s just as or nearly as efficient to copy the value as it would be to copy an address. Use classes for more complex data that is too big to copy efficiently.

**Tip** Use structures to implement simple concepts whose main feature is their value rather than the functionality they provide.

# Understanding differences between structures and classes

A structure and a class are syntactically similar, but they have a few important differences. Let’s look at some of these variations:

+   You can’t declare a default constructor (a constructor with no parameters) for a structure. The following example would compile if Time were a class, but because Time is a structure, it does not:

```
struct Time
{
    public Time() { ... } // compile-time error
    ...
}
```