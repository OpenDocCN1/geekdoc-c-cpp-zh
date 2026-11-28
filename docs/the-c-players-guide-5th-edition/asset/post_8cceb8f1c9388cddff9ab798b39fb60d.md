
## Procedure

See method.

## Program Order

The order that statements are written in the source code. In C#, it is assumed that these instructions will execute from top to bottom, though the compiler and hardware may make optimizations that change the order, so long as the effect is the same. See also out-of-order execution and volatile field. (Level 47.)

## Project

A collection of source code, resource files, and configuration compiled together into the same assembly (DLL or EXE). See also solution and assembly. (Levels 3 and 48.)

## Property

A member that provides field-like access while still allowing the class to use information hiding to protect its data from direct access. (Level 20.)

## Protected

See accessibility level.

## Query Expression

A type of expression that allows you to make queries on a collection to manipulate, filter, combine, and reorder the results. Query expressions are a fundamental part of LINQ. (Level 42.)

## Query Syntax

One of the two flavors of LINQ (contrasted with method call syntax) that uses keywords and clauses to perform queries against data sets. (Level 42.)

## Record

A compact way to define data-centric classes (or structs). (Level 29.)

## Rectangular Array

See multi-dimensional array.

## Recursion

A method that calls itself. To avoid running out of memory, care must be taken to ensure progress towards a base case is being made. See also iteration. (Level 13.)

## Refactor

Changing source code in a way that doesn't change the software's external behavior to improve other qualities of the code, such as readability and maintainability. (Level 23.)

## Reference

A unique identifier for an object on the heap, used to find an object located here. (Level 14.)

## Reference Semantics

When two things are considered equal only if they are the same object in memory. Contrasts with value semantics. (Level 14.)

## Reference Type

One of two main categories of types where the data for the variable lives somewhere on the heap and variables contain a reference used to retrieve the data on the heap. Classes are all reference types, as are strings, objects, and arrays. See also value type and reference. (Level 14.)

## Reflection

The ability of a program to inspect code (types and their members) as the program runs. (Level 47.)

## Relational Operators

Operators that determine a relationship between two values, such as equality (==), inequality (!=), or less than or greater than relationships. (Level 9.)

## Requirements Gathering

The process of determining what should be built. (Level 23.)

## Return

The process of going from one method back to the one that called it. Also used to refer to providing a result (a return value) as a part of returning. (Level 13.)

## Return Type

The data type of the value returned by a method or void to indicate no return value. (Level 13.)

## Right Associativity

See operator associativity.

## Roundoff Error

When an operation results in loss of information with floating-point types because the value was too small to be represented. (Level 7.)

## Run-Time Constant

See constant.

## Runtime

Code provided by the language and compiler that performs the job that the programming language promised to do in C#'s name. It is also called the Common Language Runtime. (Level 49.) Also used to describe something that happens as the program is running.

## Scheduler

A component of the operating system that decides when threads should run. (Level 43.)

## Scientific Notation

The representation of very large or small numbers by expressing them as a number between 1 and 10, multiplied by a power of ten. E.g., 1.3 x 10^10. In C# code, this is usually expressed through E Notation. (Level 6.)

## Scope

The part of the code in which a named code element (variable, method, class, etc.) can refer to. (Level 9.)

## Sealed Class

A class that prohibits other classes from using it as a base class. (Level 25.)

## Self-Contained Deployment

A packaged version of the software which includes a copy of the runtime of the target machine so that the runtime does not need to be installed separately. (Level 51.)

## Signed Type

A numeric type that includes a + or – sign. (Level 6.)

## Software Design

See object-oriented design.

## Solution

A collection of one or more related projects that work together to form a complete product. See also project and Solution Explorer. (Levels 3 and 48.)

## Solution Explorer

A window in Visual Studio that outlines the overall structure of the code you are working on. (Bonus Level A.)

## Source Code

Human-readable instructions for the computer that will ultimately be turned into something the computer can execute. (Levels 1 and 49.)

## Square Brackets

The symbols [ and ], used for array indexing. (Level 12.)

## Stack

A section of memory where data is allocated based on method calls and their local variables and parameters. Memory is allocated by adding a frame when a method is called and cleaned up automatically when it returns. See also heap and value type. (Level 14.)

## Stack Allocation

The placement of an array's memory on the stack instead of the heap. This can only be done in an unsafe context and only with local array variables. (Level 46.)

## Stack Frame

A section of memory on the stack that holds the local variables and parameters of a single method, along with metadata that allows it to remember where to return to. (Level 14.)

## Stack Trace

A representation of all of the frames on the stack that indicates the current state of execution within a program. (Level 35.)

## Standard Library

The collection of code that is available for all programs written in a particular language. C#'s standard library is also called the Base Class Library. (Level 50.)

## Statement

A single step in a program. C# programs are formed from many statements placed one after the next. (Level 3.)

## Static

Not belonging to a specific instance, but the type as a whole. Many member types can be static, including methods, fields, properties, and constructors. (Level 21.)

## Static Type Checking

When the compiler checks that objects placed into variables match the types and ensures the existence of methods, properties, and operators used in code. (Level 45.)

## String

Text. A sequence of characters. Represented by the `string` type. (Level 6.)

## Struct

A custom-made value type, with many (but not all) of the same features as a class. (Level 28.)

## Subclass

See derived class.

## Superclass

See base class.

## Subroutine

See method.

## Switch

A language construct where one branch of many is chosen based on conditions supplied for each branch. (Level 10.)

## Synchronous Programming

Code where each operation runs to completion before moving to the next. The usual type of code. Contrast with asynchronous programming. (Level 44.)

## Task

One of several types that represents an asynchronous chunk of work that happens behind the scenes. C# has powerful language features that let you construct asynchronous code out of tasks without making the code much harder to understand. (Level 44.)

## Ternary Operator

An operator that works on three operands. C# only has one ternary operator, which is the conditional operator. (Level 9.)

## Thread

A component of a process that can execute instructions. All programs use at least one thread, while some use many. (Level 43.)

## Thread Pool

A collection of threads, automatically managed by the runtime, which runs most tasks. (Level 44.)

## Thread Safety

Ensuring that parts of code that should not be accessed simultaneously by multiple threads (critical sections) are not accessible by multiple threads. (Level 43.)

## Top-Level Statement

Statements that exist outside of other classes and methods that form the main method. (Levels 3 and 33.)

## Tuple

A simple data structure that stores a set of related values of different types as a single unit. (Level 17.)

## Type

A category of values or objects that defines what data it can represent and what you can do with it. Defining classes, structs, records, enumerations, interfaces, and delegates all define new types. (Levels 6 and 14.)

## Type Inference

The C# compiler's ability to figure out the type being used in certain situations, allowing you to leave off the type (or use the var type). (Level 6.)

## Type Safety

The compiler and runtime's ability to ensure that there is no way for one type to be mistaken for another. This plays a critical role in generics. (Level 6.)

## Typecasting

Converting from one type to another using the conversion operator: int x = (int)3.4; (Level 7.)

## Unary Operator

An operator that works with only a single value, such as the negation operator (the – sign in the value –3). (Level 7.)

## Unboxing

See boxing.

## Unchecked Context

A section of code wherein mathematical overflow will wrap around instead of throwing an exception. An unchecked context is the default. (Level 47.)

## Underlying Type

The type that an enumeration is based on. (Level 16.)

## Universal Windows Platform

The newest native desktop app model. Abbreviated UWP. (Level 50.)

## Unmanaged Code

Code that does not have automatic memory management, and where the programmer must know when to allocate and deallocate memory. C# can work with code written in an unmanaged language (such as C or C++) but must use unsafe code. Contrast with managed code. (Level 46.)

## Unpacking

See deconstruction.

## Unsafe Code

Stepping outside the bounds of how the runtime manages memory for you, giving you tools for direct management and manipulation of memory. Primarily used for working with unmanaged code. (Level 46.)

## Unsafe Context

A region of code wherein unsafe code can be used. (Level 46.)

## Unsigned Type

A type that does not include a + or – sign (generally assumed to be positive). (Level 6.)
