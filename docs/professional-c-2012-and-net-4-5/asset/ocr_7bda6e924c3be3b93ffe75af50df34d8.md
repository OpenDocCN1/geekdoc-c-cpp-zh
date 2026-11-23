```
{
   Length = length;
   Width = width;
}
public double Diagonal
{
   get
   {
      return Math.Sqrt(Length * Length + Width * Width);
   }
}
}
```

Structs are value types, not reference types. This means they are stored either in the stack or inline (if they are part of another object that is stored on the heap) and have the same lifetime restrictions as the simple data types:

+   > Structs do not support inheritance.

+   > There are some differences in the way constructors work for structs. In particular, the compiler always supplies a default no-parameter constructor, which you are not permitted to replace.

+   > With a struct, you can specify how the fields are to be laid out in memory (this is examined in Chapter 15, “Reflection,” which covers attributes).

Because structs are really intended to group data items together, you’ll sometimes find that most or all of their fields are declared as public. Strictly speaking, this is contrary to the guidelines for writing .NET code—according to Microsoft, fields (other than `const` fields) should always be private and wrapped by public properties. However, for simple structs, many developers consider public fields to be acceptable programming practice.

The following sections look at some of these differences between structs and classes in more detail.

# Structs Are Value Types

Although structs are value types, you can often treat them syntactically in the same way as classes. For example, with the definition of the `Dimensions` class in the previous section, you could write this:

```
Dimensions point = new Dimensions();
point.Length = 3;
point.Width = 6;
```

Note that because structs are value types, the new operator does not work in the same way as it does for classes and other reference types. Instead of allocating memory on the heap, the new operator simply calls the appropriate constructor, according to the parameters passed to it, initializing all fields. Indeed, for structs it is perfectly legal to write this:

```
Dimensions point;
point.Length = 3;
point.Width = 6;
```

If Dimensions were a class, this would produce a compilation error, because `point` would contain an uninitialized reference—an address that points nowhere, so you could not start setting values to its fields. For a struct, however, a variable declaration actually allocates space on the stack for the entire struct, so it’s ready to assign values to. The following code, however, would cause a compilation error, with the compiler complaining that you are using an uninitialized variable:

```
Dimensions point;
Double D = point.Length;
```

Structs follow the same rule as any other data type—everything must be initialized before use. A struct is considered fully initialized either when the `new` operator has been called against it or when values have