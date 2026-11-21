Most intrinsic data types are value types. All the data types listed in Table 2-1 are value types except for `string` and `object`, which are reference types. In addition to the intrinsic types, the C# programming language provides one more way to create a value type and that is by using the `struct` keyword. The `struct` keyword is used to create user-defined types that consist of a group of related fields as follows:

```
```csharp
public struct Point
{
    public double X, Y;
}
```
```

The `struct` can contain most of the elements that a class can contain, such as constructors, methods, properties, and so on. Unlike a class, a `struct` cannot inherit from another class or struct. Variables based on structs are value types as opposed to variables based on classes, which are reference types. Whenever you have a need for simple structured data that will be used often, structs might be a good option. But if you need to define behavior for the type by adding events and method, you should create a class.

TAKE NOTE Structs are mostly used to create simple types. If you find yourself creating a very complex struct, you should consider using a class instead.

Reference types and value types behave differently when allocating and accessing memory.

# COPY VALUE AND REFERENCE TYPES

GET READY. To understand how the copying of a variable works for a value type and a reference type, perform the following steps:

+   1. Add a new # Console Application project to the Lesson02 solution. Name the project as ValueReference.

+   2. Replace the code in the Program file with the following code:

```
```csharp
using System;
namespace ValueReference
{
    class Rectangle
    {
        public double Length { get; set; }
        public double Width { get; set; }
    }

    struct Point
    {
        public double X, Y;
    }

    class Program
    {
        static void Main(string[] args)
        {
            // Copying value type
            Point p1 = new Point();
            p1.X = 10.0;
            p1.Y = 20.0;
            Point p2 = p1;
            p2.X = 100.0;
            Console.WriteLine("p1.X = {0}", p1.X);
```
```