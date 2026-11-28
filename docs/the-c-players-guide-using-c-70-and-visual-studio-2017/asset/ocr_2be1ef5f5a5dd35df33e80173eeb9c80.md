to the code. Types and type members can be given an access modifier, which specifies what accessibility level it has. The private accessibility level is the most restrictive, and means the code can only be used within the type defining it. protected can be used within the type defining it and any derived types, internal indicates it can be used anywhere within the assembly that defines it, and public indicates it can be used by anyone who has access to the code. Additionally, the combination of protected internal can be used to indicate that it can be used within the defining type, a derived type, or within the same assembly. (Chapters 18 and 22.)

# Accessibility Modifier

See Accessibility Level.

# Anonymous Method

A special type of method where no name is ever supplied for it. Instead, a delegate is used, and the method body is supplied inline. Because of their nature, anonymous methods cannot be reused in multiple locations. Lambda expressions largely supersede anonymous methods and should usually be used instead. (Chapter 37.)

# Anonymous Type

A type (specifically a class) that does not have a formal type name and is created by using the new keyword with a list of properties. E.g., new { A = 1, B = 2 }. The properties of an anonymous type are read-only. (Chapter 19.)

# App Model

A component of the .NET Platform that allows you to easily create a specific type of application. This primarily consists of a library of reusable code for creating applications of that type, but also contains additional infrastructure such as a deployment model or a security model. (Chapter 44.)

# Argument

See parameter.

# Array

A collection of multiple values of the same type, placed together in a list-like structure. (Chapter 13.)

# ASP.NET

An app model for building web-based applications using the .NET Framework or .NET Core stacks. This book does not cover ASP.NET in depth. (Chapter 44.)

# Assembly

Represents a single block of redistributable code, used for deployment, security, and versioning. An assembly comes in two forms: a process assembly, in the form of an EXE file, and a library assembly, in the form of a DLL. An EXE file

contains a starting point for an application, while a DLL contains reusable code without a specified starting point. See also project and solution. (Chapter 44.)

# Assembly Language

A very low level programming language where each instruction corresponds directly to an equivalent instruction in machine or binary code. Assembly languages can be thought of as a human readable form of binary. (Chapter 44.)

# Assignment

The process of placing a value in a specific variable. (Chapter 5.)

# Associativity

See Operator Associativity.

# Asynchronous Programming

The process of taking a potentially long running task and pulling it out of the main flow of execution, having it run on a separate thread at its own pace. This relies heavily on threading. (Chapters 39 and 40.)

# Attribute

A feature of C# that allows you to give additional meta information about a type or member. This information can be used by the compiler, other tools that analyze or process the code, or at run-time. You can create custom attributes by creating a new type derived from the

# Attribute

Attributes are applied to a type or member by using the name and optional parameters for the attribute in square brackets immediately above the type or member's declaration. (Chapter 43.)

# Base Class

In inheritance, a base class is the one that is being derived from. The members of the base class are included in the derived type. A base class is also frequently called a superclass or parent class. A class can be a base class, and a derived class simultaneously. See also inheritance, derived class, and sealed class. (Chapter 22.)

# Base Class Library

The .NET Standard Library implementation that is a part of the .NET Framework. It is the most expansive and most widely use implementation of the Standard Library (Chapter 44.)

# BCL

See Base Class Library.