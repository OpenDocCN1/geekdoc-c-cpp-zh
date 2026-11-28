methods and call them. Reflection allows you to sidestep many of the rules that the C# language provides (such as no external access to private variables or methods) though performance is slower. (Chapter 39.)

# ## Relational Operators

Operators that determine a relationship between two values, such as equality (==), inequality (!=), or less than or greater than relationships. (Chapter 10.)

# ## Return

The process of going from one method back to the one that called it. It is also used to describe the process of giving back a value to the method that called it, upon reaching the end of the method. In this sense, it is said to “return a value” from the method. (Chapter 15.)

# ## Run-Time Constant

See Constant.

# ## Scope

The part of the code in which a member (especially variables) or type is accessible. The largest scope for variables is class or file scope, and it is accessible anywhere within the type. Instance variables or class variables have class scope. Method scope is smaller. Anything with method scope is accessible from within the method that it is used in, but not outside of the method. Parameters and most local variables have method scope. The smallest scope is block scope, which is for variables that are declared within a code block such as a for loop. Variables in block scope or method scope may have the same name as something in class scope, which causes name hiding. (Chapter 18.)

# ## Sealed Class

A class that cannot be used as a base class for another class. This is done by adding the sealed keyword to the class definition. (Chapter 21.)

# ## Signed Type

A numeric type that includes a + or - sign. (Chapter 6.)

# ## Silverlight

A framework for making rich Internet applications using the .NET Framework, similar to Adobe Flash. This book does not cover Silverlight in depth. (Chapter 47.)

# ## Solution

In Visual Studio, a solution represents a collection of related projects, and keeps track of how they reference each other and other external assemblies. See also project, assembly, and Solution Explorer. (Chapter 41.)

# ## Solution Explorer

A window in Visual Studio, which outlines the overall structure of the code that you are working on. At the top level is the solution you are currently working on. Inside of that, any projects included in the solution are listed, and inside of that are any files that the project uses, including source code files, resource files, and configuration files. Any hidden window can be opened up through the View menu, or the View > Other Windows menu. (Chapter 41.)

# ## Source Code

Human-readable instructions that will ultimately be turned into something the computer can execute. (Chapters 1 and 40.)

# ## Square Brackets

The symbols [ and ], used for array indexing. (Chapter 13.)

# ## Stack

One of two main parts of a program’s memory. The stack is a collection of frames, which represent individual method calls and that method’s local variables and parameters. The stack is structured and is managed by adding frames when a new method is called, and removing frames when returning from a method. See also heap and struct. (Chapter 16.)

# ## Static

A keyword that is applied to members of a type to indicate that they belong to the class as a whole, rather than any single instance. A static member is shared between all instances of the class, and do not need an instance to be used. A type may define a single, parameterless static constructor, which is executed just before the first time the class is used. This static constructor provides initialization logic for the type. If a type is static, all of its members must be static as well. (Chapter 18.)

# ## String

A sequence of characters. In programming, you can usually think of strings as words or text. (Chapter 6.)

# ## Struct

A custom-made type, assembled from other types, including methods and other members. A struct is a value type, while a class is a reference type. Structs should be immutable in most cases. (Chapter 20.)

# ## Subclass

See derived class.

# ## Superclass

See base class.