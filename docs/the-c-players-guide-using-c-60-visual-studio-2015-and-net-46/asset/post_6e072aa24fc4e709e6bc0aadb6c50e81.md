
## C++

A powerful all-purpose programming language that C# is largely based on. C++ is generally compiled to executable code, and is not run on a virtual machine, with the exception of Visual C++, which is a variation designed for the .NET Framework. (Chapter 40.)

## Casting

See Typecasting.

## CIL

See Common Intermediate Language.

## Class

One of several categories of types that exist in the C# language that can be custom designed. A class defines a set of related data that belongs to a single type or category of objects in the real world, or representation of a concept in the domain model, along with the methods that are used to interact with or modify that data. A class is a blueprint for objects or instances of the class, defining what they store and what they can do. All classes are reference types. See also struct, type, and object. (Chapter 17.)

## CLR

See Common Language Runtime.

## Code Window

The main window, usually in the center of the screen, which allows you to edit code. The window can show multiple code files tabbed together. Any hidden window can be opened up through the View menu, or the View > Other Windows menu. (Chapter 41.)

## Command Line Arguments

When a program is started, arguments may be provided on the command line of a program, which are passed into the program's main method where it can use them. These parameters are command line arguments. (Chapter 39.)

## Comment

Additional text placed within source code that is designed to be read by any humans that are working with the code. The C# compiler ignores comments entirely. (Chapter 4.)

## Common Intermediate Language

A special high-level, object-oriented form of assembly code that the CLR is able to execute. It includes instructions for things like type conversion, exceptions, and method calls. (Chapter 40.)

## Common Language Runtime

A virtual machine that any .NET language including C# is built to run on. The Common Language Runtime, often called the CLR, converts CIL code that the C# compiler created into binary instructions for the computer to run on the fly. (Chapter 40.)

## Compile-Time Constant

See Constant.

## Compiler

A special program that turns source code into executable machine code. (Chapters 1 and 40.)

## Compound Assignment Operator

An operator that combines a normal math operation with assignment, as in x += 3. (Chapter 7.)

## Conditional Operators

The operators && (and operator) and || (or operator), which are used to perform checks for multiple conditions. (Chapter 10.)

## Constant

A special type of variable that, once set, cannot be modified. Constants come in two variations. Compile-time constants are created when the program is compiled, using the const keyword. These are treated as global constants and cannot be changed without recompiling your program. Run-time constants, created with the readonly keyword, are variables that cannot be modified once assigned to. However, they can be assigned while the program is running. For instance, a type may have read-only instance variables, allowing instances of the type to be created with different values, but forcing the variables to be immutable. Run-time constants are preferred to compile-time constants, unless it is guaranteed that the value will never need to change. (Chapter 39.)

## Constructor

A special type of method that initializes an instance of a type. The role of a constructor is to ensure that the new instance will be initialized to a valid state. Like a method, a constructor's definition may include any number of parameters. A constructor must have the same name as the type, and does not have a return type. A type may define multiple constructors. When creating a new instance of a type, a constructor is called, along with the new keyword. If a type does not explicitly include a constructor, the C# compiler will automatically generate a default parameterless constructor. (Chapters 17 and 18.)

## Critical Section

A block of code that should not be accessed by more than one thread at once. Critical sections are usually blocked off with a mutex to prevent multiple simultaneous thread access. (Chapter 37.)

## Curly Braces

The symbols { and }, used to mark blocks of code. (Chapter 3.)

## Debug

The process of working through your code to find and fix problems with the code. (Chapter 44.)

## Declaration

The process of creating something, specifying the important information about it. This is typically used to refer to variable declaration, but it is also applied to methods and type definitions. (Chapter 5.)

## Decrementing

Subtracting 1 from a variable. See also Incrementing. (Chapter 9.)

## Delegate

A way to treat methods like objects. A delegate definition identifies a return type and a list of parameter types. A delegate is created in a way that is similar to declaring a variable, and can be assigned "values" that are the names of methods that match the return type and parameter list of the delegate. The delegate can then be called, which will execute whatever method is currently assigned to the delegate and return the result. (Chapter 30.)

## Derived Class

In inheritance, the derived class extends or adds on to another class (the base class). All members of the base class, including instance variables, methods, and events may also exist in the derived class. Additional new members may also be added in a derived class. In the case of multiple levels of inheritance (not to be confused with multiple inheritance) a class may act as both a base class and a derived class. A derived class is also sometimes called a subclass. See also base class and inheritance. (Chapter 21.)

## Divide and Conquer

The process of taking a large, complicated task and breaking it down into more manageable, smaller pieces. (Chapter 15.)

## Division by Zero

An attempt to use a value of 0 on the bottom of a division operation. From a math standpoint, it is meaningless and isn't allowed. In programming, it often results in your program crashing. (Chapter 9.)

## DLL

A specific type of assembly that contains no specific entry point but rather a collection of code that can be reused by other applications. See also assembly and EXE. (Chapter 42.)

## Enum

See Enumeration.

## Error List

A window in Visual Studio, usually located near the bottom, which displays a list of compiler errors and warnings. Any hidden window can be opened up through the View menu, or the View > Other Windows menu. (Chapter 41.)

## EXE

A specific type of assembly that contains an entry point which can be started and run by the .NET Framework. See also assembly and DLL. (Chapter 40.)

## Enumeration

A specific listing of the possible values something can take. In C#, enumerations are used to represent a type of data where there is a known, specific, finite set of options to choose from. (Chapter 14.)

## Event

A mechanism, built on delegates, which allow one part of the code to notify others that something specific has occurred. Event handlers are methods which match a particular delegate and they can be attached or removed from the event, allowing it to start or stop receiving notifications from the event. (Chapter 31.)

## Exception

An object that encapsulates an error that occurred while executing code. The object is "thrown" or passed up the call stack to the calling method until it is either handled ("caught") or is thrown from the Main method, causing the program to crash. (Chapter 29.)

## Explicit

A term frequently used to mean something must be formally stated or written out. The opposite of "implicit." (Chapter 9.)

## Extension Method

A special type of static method that appears to be a part of a class but is actually defined outside of it. This allows you to create additional methods for types that are sealed or that you do not have access to the source code for. Extension methods are essentially syntactic sugar, because when the code using the extension method is compiled, it will be rewritten to call the static method. (Chapter 34.)

## FCL

See Framework Class Library.

## Field

See instance variable.
