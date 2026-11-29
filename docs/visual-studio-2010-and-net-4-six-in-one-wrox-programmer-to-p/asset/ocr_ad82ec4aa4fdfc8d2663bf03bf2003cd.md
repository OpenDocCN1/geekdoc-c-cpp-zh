Multiple inheritance is not supported by the language. A class can have only one base class, but is allowed to implement any number of interfaces. This was a design decision to avoid complication, avoid dependency hell, and simplify architectural requirements throughout the CTS.

# Memory Management

The language has the `New` operator to allocate type instances from memory. However, it does not have any statement, function, or operator to explicitly free the allocated managed memory. Instead, it is automatically garbage-collected. `Garbage collection` addresses memory leaks by freeing the programmer of the responsibility for releasing memory that is no longer needed. It is a non-deterministic mechanism.

Visual Basic does not allow directly using `pointers`. However, reference types physically use pointers as their implementation, and you can use them only for referencing the objects behind them. No pointer arithmetic is available.

Visual Basic programs can still store and compare pointers through the `System.IntPtr` type (which provides interoperability between managed and unmanaged code), but objects and values behind `IntPtr` instances cannot be dereferenced.

# Visual Basic 2005 (8.0)

.NET 2.0 brought great changes into the CTS. The feature of `generic types` that really had been missing from the previous versions was added to the framework, and the Visual Basic language also implemented this feature. Most changes in Visual Basic 2005 were related to generic types.

However, in addition to generic types, there were several other great features added to the language in response to the community feedback and experiences, including the following:

+   > Partial types
+   > Nullable types
+   > Documentation comments
+   > Operator declarations
+   > New unsigned and signed integer types
+   > Using construct

Let's dive into some detail for these features.

# Generic Types

`Generic types` allow you to define type-safe data structures, without committing to actual data types. This results in higher-quality code, because you can reuse data processing algorithms without duplicating type-specific code.

There is a similar concept in C++, called `templates`, but while templates in C++ are supported by a compiler, .NET generic types are implemented at the Common Language Run-time (CLR) level. Although there are entire books dedicated to generics, this section provides a brief overview without deeper explanation.