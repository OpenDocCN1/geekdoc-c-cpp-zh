These structures also include some useful static fields. For example, Int32.MaxValue is the maximum value that an int can hold, and Int32.MinValue is the minimum value that you can store in an int.

The following table shows the primitive types in C# and their equivalent types in .NET. Notice that the string and object types are classes (reference types) rather than structures.

| Keyword | Type equivalent | Class or structure |
|---|---|---|
| bool | System.Boolean | Structure |
| byte | System.Byte | Structure |
| decimal | System.Decimal | Structure |
| double | System.Double | Structure |
| float | System.Single | Structure |
| int | System.Int32 | Structure |
| long | System.Int64 | Structure |
| object | System.Object | Class |
| sbyte | System.SByte | Structure |
| short | System.Int16 | Structure |
| string | System.String | Class |
| uint | System.UInt32 | Structure |
| ulong | System.UInt64 | Structure |
| ushort | System.UInt16 | Structure |

# Declaring a structure

To declare your own structure type, you use the struct keyword followed by the name of the type and then enclose the body of the structure between opening and closing braces. Syntactically, the process is similar to declaring a class. For example, here is a structure named Time that contains three public int fields named hours, minutes, and seconds:

```
struct Time
{
    public int hours, minutes, seconds;
}
```

As with classes, making the fields of a structure public is not advisable in most cases; there’s no way to control the values held in public fields. For example, anyone could set the value of minutes or