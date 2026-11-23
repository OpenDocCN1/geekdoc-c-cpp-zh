
```
{
    // work with the account
}
```

> **NOTE** Adding the variable declaration to the `is` operator is a new feature of C# 7. This is part of the pattern matching functionality that is discussed in detail in Chapter 13, “Functional Programming with C#.”

Instead of having bad surprises by exceptions based on casts, conversions within the class hierarchy work well with the `is` and `as` operators.

## SUMMARY

This chapter described how to code inheritance in C#. The chapter described how C# offers rich support for both multiple interface and single implementation inheritance and explained that C# provides a number of useful syntactical constructs designed to assist in making code more robust. These include the override keyword, which indicates when a function should override a base function; the new keyword, which indicates when a function hides a base function; and rigid rules for constructors initializers that are designed to ensure that constructors are designed to interoperate in a robust manner.

The next chapter continues with an important C# language construct: generics.

## Generics

## WHAT'S IN THIS CHAPTER?

- An overview of generics
- Creating generic classes
- Features of generic classes
- Generic interfaces
- Generic structs
- Generic methods

## WROX.COM CODE DOWNLOADS FOR THIS CHAPTER

The Wrox.com code downloads for this chapter are found at www.wrox.com on the Download Code tab. The source code is also available at https://github.com/ProfessionalCSharp/ProfessionalCSharp7 in the directory Generics.

The code for this chapter is divided into the following major examples:

- Linked List Objects
- Linked List Sample
- Document Manager
- Variance
- Generic Methods
- Specialization

## GENERICS OVERVIEW

Generics are an important concept of not only C# but also .NET. Generics are more than a part of the C# programming language; they are deeply integrated with the IL (Intermediate Language) code in the assemblies. With generics, you can create classes and methods that are independent of contained types. Instead of writing a number of methods or classes with the same functionality for different types, you can create just one method or class.

Another option to reduce the amount of code is using the `object` class. However, passing using types derived from the `object` class is not type safe. Generic classes make use of generic types that are replaced with specific types as needed. This allows for type safety: The compiler complains if a specific type is not supported with the generic class.

Generics are not limited to classes; in this chapter, you also see generics with interfaces and methods. You can find generics with delegates in Chapter 8, “Delegates, Lambdas, and Events.”

Generics are not specific only to C#, similar concepts exist with other languages. For example, C++ templates have some similarity to generics. However, there’s a big difference between C++ templates and .NET generics. With C++ templates, the source code of the template is required when a template is instantiated with a specific type. The C++ compiler generates separate binary code for each type that is an instance of a specific template. Unlike C++ templates, generics are not only a construct of the C# language but are defined with the Common Language Runtime (CLR). This makes it possible to instantiate generics with a specific type in Visual Basic even though the generic class was defined with C#.

The following sections explore the advantages and disadvantages of generics, particularly in regard to the following:

- Performance
- Type safety
- Binary code reuse
- Code bloat
- Naming guidelines

### Performance

One of the big advantages of generics is performance. In Chapter 10, “Collections,” you see non-generic and generic collection classes from the namespaces `System.Collections` and `System.Collections.Generic`. Using value types with non-generic collection classes results in boxing and unboxing when the value type is converted to a reference type, and vice versa.

> **NOTE** Boxing and unboxing are discussed in Chapter 6, “Operators and Casts.” Here is just a short refresher about these terms.

Value types are stored on the stack, whereas reference types are stored on the heap. C# classes are reference types; structs are value types. .NET makes it easy to convert value types to reference types, so you can use a value type everywhere an object (which is a reference type) is needed. For example, an int can be assigned to an object. The conversion from a value type to a reference type is known as _boxing_. Boxing occurs automatically if a method requires an object as a parameter, and a value type is passed. In the other direction, a boxed value type can be converted to a value type by using unboxing. With unboxing, the cast operator is required.

The following example shows that the `ArrayList` class from the namespace `System.Collections` stores objects. The `Add` method is defined to require an object as a parameter, so an integer is boxed. When the values from an `ArrayList` are read, unboxing occurs when the object is converted to an integer. This may be obvious with the cast operator that is used to assign the first element of the `ArrayList` collection to the variable `i1`, but it also happens inside the `foreach` statement where the variable `i2` of type `int` is accessed:

```csharp
var list = new ArrayList();
list.Add(44); // boxing – convert a value type to a reference type
int i1 = (int)list[0]; // unboxing – convert a reference type to
// a value type
foreach (int i2 in list)
{
 Console.WriteLine(i2); // unboxing
}
```

Boxing and unboxing are easy to use but have a big performance impact, especially when iterating through many items.

Instead of using objects, the List<T> class from the namespace System.Collections.Generic enables you to define the type when it is used. In the example here, the generic type of the List<T> class is defined as int, so the int type is used inside the class that is generated dynamically from the Just-In-Time (JIT) compiler. Boxing and unboxing no longer happen:

```
var list = new List<int>();
 list.Add(44); // no boxing - value types are stored in the List<int>
 int i1 = list[0]; // no unboxing, no cast needed
 foreach (int i2 in list)
 {
 Console.WriteLine(i2);
 }
```

### Type Safety

Another feature of generics is type safety. As with the ArrayList class, if objects are used, any type can be added to this collection. The following example shows adding an integer, a string, and an object of type MyClass to the collection of type ArrayList:

```
var list = new ArrayList();
 list.Add(44);
 list.Add("mystring");
 list.Add(new MyClass());
```

If this collection is iterated using the following foreach statement, which iterates using integer elements, the compiler accepts this code. However, because not all elements in the collection can be cast to an int, a runtime exception will occur:

```
foreach (int i in list)
 {
 Console.WriteLine(i);
 }
```

Errors should be detected as early as possible. With the generic class List<T>, the generic type T defines what types are allowed. With a definition of List<int>, only integer types can be added to the collection. The compiler doesn't compile this code because the Add method has invalid arguments:

```
var list = new List<int>();
 list.Add(44);
 list.Add("mystring"); // compile time error
 list.Add(new MyClass()); // compile time error
```

### Binary Code Reuse

Generics enable better binary code reuse. A generic class can be defined once and can be instantiated with many different types. Unlike C++ templates, it is not necessary to access the source code.

For example, here the List<T> class from the namespace System.Collections.Generic is instantiated with an int, a string, and a MyClass type:

```
var list = new List<int>();
 var list2 = new List<string>();
 var stringList = new List<string>();
 stringList.Add("mystring");
 var myClassList = new List<MyClass>();
 myClassList.Add(new MyClass());
```

Generic types can be defined in one language and used from any other .NET language.
