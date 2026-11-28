
Of course, that's why I've included the Try It Out! chapter (Chapter 46), to give you some interesting problems to work through while testing your knowledge of various aspects of programming.

The programs you choose to work on do not need to be limited to the basics of C# that we've discussed in this book. If you want to try tackling something that also uses WPF, ASP.NET, universal apps, or game development, go for it. There's no better way to learn to program than by programming.

## Where Do I Go to Get Help?

The best part about making software is that you're creating something that has never been done before. It is as much a creative process as it is mathematical or analytical. You're not just manufacturing the exact same thing over and over again. As such, you're going to run into problems that have never been encountered before. You're bound to run into trouble sooner or later, and so before we part ways, I want to point out to you a few meaningful things you can do to solve your problems when they come up.

First, obviously, a Google search will go a very long way. That's always a great place to start.

Second, make sure you fully understand what the code you are working with is doing. If you're having trouble with a particular class that someone else created (like the List class, for instance) and a method isn't doing what you thought it should, take the time to make sure you understand every piece that you're working with. I've learned over the years, that if you're running into a problem with code you don't quite understand, you're not likely to figure the whole problem out until you've figured out how to use all of the individual pieces that are in play. Learn what each parameter in a method does. Learn what exceptions it might throw. Figure out what all of its properties do. Once you truly understand the things you're working on, usually the problem solves itself.

Along those lines, the Microsoft Developer Network (MSDN) has tons of details about every type that the .NET Framework has, with plenty of examples of how to use them. It's a great resource if you're trying to learn how a specific type works. (http://msdn.microsoft.com/library/)

I probably don't need to say this, but if you're stuck, and you've got team members that might know the answer, it is always a good idea to talk to them.

If you don't have team members who can answer the question, Stack Overflow is one of the best sites out there for programming Q&A. (http://stackoverflow.com/) Stack Overflow covers everything from the basics up to some very specific, very detailed questions, and you're likely to get good, intelligent responses from people. Just be sure to do a Google search to make sure the answer isn't obvious, and search on the site as well, to make sure the question hasn't already been asked. (Because it probably has.)

## Parting Words

You've learned the basics of C#, and ready to take the world by storm. There's so much that you can do with your new knowledge of C#. It truly is an exciting time!

From one programmer to another, I want to wish you the best of luck with the amazing software that you will create!

## Glossary

**.NET Framework**
The framework that C# is built for and utilizes, consisting of a virtual machine called the Common Language Runtime and a massive library of reusable code called the Framework Class Library. (Chapters 1 and 40.)

**.Abstract Class**
A class that you cannot create instances of. Instead, you can only create instances of derived classes. The abstract class is allowed to define any number of members, both concrete (implemented) and abstract (unimplemented). Derived classes must provide an implementation for any abstract members defined by the abstract base class before you can create instances of the type. (Chapter 22.)

**.Abstract Method**
A method declaration that does not provide an implementation or body. Abstract methods can only be defined in abstract classes. Derived classes that are not abstract must provide an implementation of the method. (Chapter 22.)

**.Accessibility Level**
Types and members are given different levels that they can be accessed from, ranging from being available to anyone who has access to the code, down to only being accessible from within the type they are defined in. More restrictive accessibility levels make something less vulnerable to tampering, while less restrictive levels allow more people to utilize the code to get things done. It is important to point out that this is a mechanism provided by the C# language and the .NET Framework to make programmer's lives easier, but it is not a way to prevent hacking, as there are still ways to get access to the code. Types and type members can be given an access modifier, which specifies what accessibility level it has. The private accessibility level is the most restrictive, and means the code can only be used within the type defining it. protected can be used when defining the type and it and any derived types. internal indicates that any code within the same assembly—that is, anyone that defines it, and public indicates it can be used by anyone who has access to the code. Additionally, the combination of protected internal can be used to indicate that it can be used within the defining type, a derived type, or within the same assembly. (Chapters 18 and 21.)

**.Accessibility Modifier**
See Accessibility Level.

**.Anonymous Method**
A special type of method where no name is ever supplied for it. Instead, a delegate is used, and the method body is supplied inline. Because of their nature, anonymous methods cannot be reused in multiple locations. Lambda expressions largely supersede anonymous methods and should usually be used instead. (Chapter 35.)

**.Argument**
See parameter.

**.Array**
A collection of multiple values of the same type, placed together in a list-like structure. (Chapter 13.)

**ASP.NET**
A framework for building web-based applications using the .NET Framework. This book does not cover ASP.NET in depth. (Chapter 47.)

**Assembly**
Represents a single block of redistributable code, used for deployment, security, and versioning. An assembly comes in two forms: a process assembly, in the form of an EXE file, and a library assembly, in the form of a DLL file. An EXE file contains a starting point for an application, while a DLL contains reusable code without a specified starting point. See also project and solution. (Chapter 40.)

**Assembly Language**
A very low level programming language where each instruction corresponds directly to an equivalent instruction in machine or binary code. Assembly languages can be thought of as a human readable form of binary. (Chapter 40.)

**Assignment**
The process of placing a value in a specific variable. (Chapter 5.)

**Asynchronous Programming**
The process of taking a potentially long running task and pulling it out of the main flow of execution, having it run on a separate thread at its own pace. This relies heavily on threading. (Chapters 37 and 38.)

**Attribute**
A feature of C# that allows you to give additional meta information about a type or member. This information can be used by the compiler, other tools that analyze or process the code, or at run-time. You can create custom attributes by creating a new type derived from the Attribute class. Attributes are applied to a type or member by using the name and optional parameters for the attribute in square brackets immediately above the type or member's declaration. (Chapter 39.)

**Base Class**
In inheritance, a base class is the one that is being derived from. The members of the base class are included in the derived type. A base class is also frequently called a superclass or a parent class. A class can be a base class, and a derived class simultaneously. See also inheritance, derived class, and sealed class. (Chapter 21.)

**Base Class Library**
The central library of code that nearly all C# programs will utilize, including the built-in types, arrays, exceptions, threading, and file I/O. (Chapter 40.)

**BCL**
See Base Class Library.

**Binary Code**
The executable instructions that computers work with to do things. All programs are built out of binary code. (Chapters 1 and 40.)

**Binary Instructions**
See Binary Code.

**Binary Operator**
An operator that works on two operands or values. Many of the most common operators are binary, such as addition and subtraction. (Chapter 7.)

**Bit Field**
The practice of storing a collection of logical (Boolean) values together in another type (such as int or byte) where each bit represents a single logical value. Enumerations can also be used as a bit field by applying the Flags attribute. When working with a bit field, the bitwise operators can be used to modify the individual logical values contained in the bit field. (Chapter 39.)

**Bitwise Operator**
One of several operators that operate on the individual bits of a value, as opposed to treating the bits as a single value with semantic meaning. Bitwise operators include bitwise logical operators, which perform operations like and, or, not, and xor (exclusive or) on two bits in the same location of two different values. It also includes bit shift operators, which slide the bits of a value to the left or right. In C#, the extra spots are filled with the value 0. (Chapter 39.)

**Boolean**
Pertaining to truth values. In programming, a Boolean value can only take on the value of true or false. Boolean types are a fundamental part of decision making in programming. (Chapter 6.)

**Built-In Type**
One of a handful of types that the C# compiler knows a lot about, and provides special shortcuts for to make working with them easier. These types have their own keywords, such as int, string, or bool. (Chapter 6.)

**Breakpoint**
While debugging, a line of code may be marked with a breakpoint, and when the program reaches that point, the program will pause and switch back to the Visual Studio debugger, allowing you to take a look at the current state of the program. (Chapter 44.)
