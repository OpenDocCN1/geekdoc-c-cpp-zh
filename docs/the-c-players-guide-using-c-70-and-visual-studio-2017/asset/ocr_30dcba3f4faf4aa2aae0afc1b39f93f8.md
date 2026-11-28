# Reference

A unique identifier for an object on the heap, used to find an object that is located there. This is similar to a pointer, used in other languages, which is a memory address pointing to the object in question. However, a reference is managed, and the actual object may be moved around in memory without affecting the reference. (Chapter 16.)

# Reference Semantics

When something has reference semantics, the identity of the object is considered to be the object, rather than the data it contains. When assigned from one variable to another, passed to a method, or returned from a method, while the reference is copied, it results in a reference to the same object or data. This means both variables are ultimately referencing the same data, and making changes to one will affect the other. In C# all reference types have reference semantics. See also _reference type_ and _value semantics_. (Chapter 16.)

# Reference Type

One of the two main categories of types in C#. Reference types are stored on the heap. A variable that stores a reference type will actually contain a reference to the object's data. Reference types have reference semantics, and as they are passed into a method or returned from a method, a copy of the reference is made. The copy still points to the same object. Modifying the object inside of the method will affect the object that was passed in. Classes are all reference types, as are the **string** and **object** types, as well as arrays. See also _value type_, _pointer type_, and _reference_. (Chapter 16.)

# Reflection

The ability of a program to programmatically inspect types and their members. This includes the ability to discover the types that exist in an assembly and the ability to locate methods and call them. Reflection allows you to sidestep many of the rules that the C# language provides (such as no external access to private variables or methods) though performance is slower. (Chapter 43.)

# Relational Operators

Operators that determine a relationship between two values, such as equality (==), inequality (!=), or less than or greater than relationships. (Chapter 10.)

# Return

The process of going from one method back to the one that called it. It is also used to describe the process of giving back a value to the method that called it, upon reaching the end of the method. In this sense, it is said to "return a value" from the method. (Chapter 15.)

# Right Associativity

See _Operator Associativity_.

# Run-Time Constant

See Constant.

# Scientific Notation

The representation of very large or very small numbers by expressing them as a "normal" number between 1 and 10, multiplied by a power of ten. E.g., "1.3 x 10^-1". In C# code, this is usually expressed through E Notation. (Chapter 6.)

# Scope

The part of the code in which a member (especially a variable) or type is accessible. The largest scope for variables is class or file scope, and it is accessible anywhere within the type. Instance variables or class variables have class scope. Method scope is smaller. Anything with method scope is accessible from within the method that it is used in, but not outside of the method. Parameters and most local variables have method scope. The smallest scope is block scope, which is for variables that are declared within a code block such as a **for** loop. Variables in block scope or method scope may have the same name as something in class scope, which causes name hiding. (Chapter 18.)

# Sealed Class

A class that cannot be used as a base class for another class. This is done by adding the **sealed** keyword to the class definition. (Chapter 22.)

# Signed Type

A numeric type that includes a + or - sign. (Chapter 6.)

# Solution

In Visual Studio, a solution represents a collection of related projects, and keeps track of how they reference each other and other external assemblies. See also _project_, _assembly_, and Solution Explorer. (Chapter 45.)

# Solution Explorer

A window in Visual Studio that outlines the overall structure of the code that you are working on. At the top level is the solution you are currently working on. Inside of that, any projects included in the solution are listed, and inside of that are any files that the project uses, including source code files, resource files, and configuration files. Any hidden window can be opened up through the View menu, or the **View > Other Windows** menu. (Chapter 45.)