# ## .NET

The ecosystem that C# is a part of. It encompasses the .NET SDK, the compiler, the Common Language Runtime, Common Intermediate Language, the Base Class Library, and app models for building specific types of applications. (Levels 1 and 50.)

# ## .NET Core

The original name for the current cutting-edge .NET implementation. After .NET Core 3.1, this became simply .NET. (Level 50.)

# ## .NET Framework

The original implementation of .NET that worked only on Windows. This flavor of .NET is still used, but most new development happens on the more modern .NET implementation. (Level 50.)

# ## .NET Multi-platform App UI

The evolution of Xamarin Forms and an upcoming cross-platform UI framework for mobile and desktop apps.

# ## 0-based Indexing

A scheme where indexes for an array or other collection type start with item number 0 instead of 1. C# uses this for almost everything.

# ## Abstract Class

A class that you cannot create instances of; you can only create instances of classes derived from it. Only abstract classes can contain abstract members. (Level 28.)

# ## Abstract Method

A method declaration that does not provide an implementation or body. Abstract methods can only be defined in abstract classes. Derived classes that are not abstract must provide an implementation of the method. (Level 26.)

# ## Abstraction

The object-oriented concept where if a class keeps its inner workings private, those internal workings won't matter to the outside world. It also allows those inner workings to change without affecting the rest of the program. (Level 19.)

# ## Accessibility Level

Types and their members indicate how broadly accessible or visible they are. The compiler will ensure that other code uses it in a compliant fashion. Making something more hidden generally means that it can be used later without significantly affecting the rest of the program. Making something less hidden allows it to be used in more places. The **private** accessibility level means something can only be used within the type it is defined in. The **public** accessibility level means it can be used anywhere and is intended for general reuse. The **internal** accessibility level means that it can only be used in the class level indicated that it can be used in the class it is defined in or derived classes. The **internal** accessibility level indicates that it can be used in the assembly it is defined in, but not another. The **protected** accessibility level means that it can only be used in the class it is defined in or derived classes. The **protected internal** accessibility level can be used by derived classes or the assembly it is defined in. (Levels 19, 25, and 47.)

# ## Accessibility Modifier

See accessibility level.

# ## Ahead-of-Time Compilation

C# code is compiled to CIL instructions by the C# compiler and then turned into machine code by binary instructions as the program runs ahead of the JIT compiler. Ahead-of-time compilation removes the JIT compilation work to the same time as the main C# compiler. This makes the code operating