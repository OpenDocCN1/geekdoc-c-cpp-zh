given point in time. Once a variable is created, its name and type cannot be modified, though its value can be. Variables come in a number of different varieties, including local variables, instance variables, parameters, and static class variables. (Chapter 5.)

# Virtual Machine

A special piece of software that can run executable code. The CLR is the virtual machine that .NET uses. Virtual machines usually provide controlled hardware access to the software that they are running and perform a number of useful features for the code that it runs, including a security model and memory management. Virtual machines are also usually responsible for the task of JIT compiling code to machine code at run-time. (Chapter 44.)

# Virtual Method

If a method is virtual, derived classes are allowed to override the method and provide a new definition for it. To mark a method as virtual, the virtual keyword should be added to it. See also abstract method and overriding. (Chapter 23.)

# Visual Basic.NET

A programming language that is very different from C# in syntax, but has almost a 1-to-1 correspondence in keywords and features, because both were designed for .NET. (Chapter 44.)

# Visual C++

See C++.

# Visual Studio

Microsoft's IDE, designed for making programs in C# and other programming languages. (Chapters 2 and 45.) The latest version of Visual Studio is Visual Studio 2017.

# Visual Studio 2017 Community Edition

A member of the Visual Studio 2017 family that is free and has identical features to Professional. It allows commercial development as long as you have no more than 5 developers, you don't have more than 250 computers, and your company doesn't gross more than $1,000,000 in revenue. There are additional exceptions that allow you to use this free, including for educational use and open source use. This is the version that most new C# developers will start with.

# Visual Studio 2017 Professional

A member of the Visual Studio family that has identical features to 2017 Community, but comes at cost. If you have more than 5 Visual Studio users in your company, you have more than 250 computers in the company, or the company has gross revenue in excess of $1,000,000, then the company will have to find the money to pay for this.

# Volatile Field

An instance variable that has been protected with memory barriers by using the **volatile** keyword. This is used to ensure that data accessed by multiple threads, but not protected by some other thread-safe mechanism will be accessed in a way that won't have any unintended consequences from out-of-order execution at the hardware level. (Chapter 43.)

# Windows Forms

An older app model designed for creating GUI applications. This app model has largely been replaced by Windows Presentation Foundation. (Chapters 44 and 51.)

# Windows Presentation Foundation

An app model designed for creating GUI applications. It is a part of the .NET Framework stack. This is frequently abbreviated WPF. This is generally preferred to Windows Forms. (Chapters 44 and 51.)

# Xamarin

A .NET Platform stack designed primarily for mobile development (specifically iOS and Android). (Chapter 44.)

# XML Documentation Comment

A special type of comment, placed immediately above a type or member of a type to define what it does and how it is used. These comments are started by using three forward slashes (///). The format can include certain XML tags. XML documentation comments are used by automated tools to generate documentation that can be displayed on websites for anyone else who uses your code. It is also used by Visual Studio to create IntelliSense for your code. (Chapter 15.)