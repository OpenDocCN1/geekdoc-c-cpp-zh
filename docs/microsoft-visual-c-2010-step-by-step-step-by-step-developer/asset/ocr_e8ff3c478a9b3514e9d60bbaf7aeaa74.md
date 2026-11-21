# Declaring a Structure

To declare your own structure type, you use the `struct` keyword followed by the name of the type, followed by the body of the structure between opening and closing braces. For example, here is a structure named `Time` that contains three `public int` fields named `hours`, `minutes`, and `seconds`:

```
struct Time
{
    public int hours, minutes, seconds;
}
```

As with classes, making the fields of a structure `public` is not advisable in most cases; there is no way to control the values held in `public` fields. For example, anyone could set the value of `minutes` or `seconds` to a value greater than 60. A better idea is to make the fields `private` and provide your structure with constructors and methods to initialize and manipulate these fields, as shown in this example:

```
struct Time
{
    public Time(int hh, int mm, int ss)
    {
        hours = hh % 24;
        minutes = mm % 60;
        seconds = ss % 60;
    }

    public int Hours()
    {
        return hours;
    }
    ...
    private int hours, minutes, seconds;
}
```

> **Note** By default, you cannot use many of the common operators on your own structure types. For example, you cannot use operators such as the equality operator (`==`) and the inequality operator (`!=`) on your own structure type variables. However, you can explicitly declare and implement operators for your own structure types. The syntax for doing this is covered in Chapter 21, “Operator Overloading.”

Use structures to implement simple concepts whose main feature is their value. When you copy a value type variable, you get two copies of the value. In contrast, when you copy a reference type variable, you get two references to the same object. In summary, use structures for small data values where it’s just as or nearly as efficient to copy the value as it would be to copy an address. Use classes for more complex data that is too big to copy efficiently.