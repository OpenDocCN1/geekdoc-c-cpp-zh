# **Java**

A high-level, all-purpose programming language similar to C#. Like C#, it also runs on a virtual machine. (Chapter 1.)

# **JIT Compiler**

See *Just-in-Time Compiler*.

# **Just-in-Time Compiler**

The process of converting IL code to executable code right before it is first needed. The CLR uses Just-in-Time compiling (JIT compiling) as it runs C# code. (Chapter 44.)

# **Keyword**

A special reserved word in a programming language. (Chapter 3.)

# **Lambda Expression**

An anonymous method that is written with a simplified syntax to make it easy to create. Lambda expressions are powerful when used where a delegate is required. If a lambda expression becomes complicated, it is usually better to pull it out into a normal method. (Chapter 37.)

# **Language Integrated Query**

A part of the C# language that allows you to perform queries on collections within your program. These queries involve taking a set of data and then filtering, combining, transforming, grouping, and ordering it to produce the desired result set. Often called LINQ (pronounced "link"). LINQ can be done with a special query syntax or with simple method calls. (Chapter 38.)

# **Left Associativity**

See *Operator Associativity*.

# **LINQ**

See *Language Integrated Query*.

# **Literal**

A direct representation of a value in source code. For example, in the line `int x = 3;`, the 3 is an integer literal. The built-in types generally can all be created with a literal, rather than by use of the **new** keyword. (Chapter 6.)

# **Local Function**

A function that is contained directly in another function or method. It is given a name, parameters, and return type, but is only accessible from within the function that contains it. (Chapter 28.)

# **Local Variable**

A variable that is created inside of a method, and is only accessible within that method. Some local variables may have scope smaller than the entire method. A local variable that is declared inside of a **loop**, **if** statement, or other block will only have block scope, and cannot be used outside of that block. (Chapter 15.)

# **Loop**

To repeat something multiple times. C# has a variety of loops, including the **for**, **while**, **do-while**, and **foreach** loops. (Chapter 12.)

# **Managed Memory**

Rather than requiring you to allocate and deallocate or free memory on the heap, the CLR keeps track of this for you, freeing you to concentrate on other things. Memory that is no longer used is cleaned up by the garbage collector. The CLR also rearranges memory to optimize space. (Chapter 16.)

# **Member**

Anything that can belong to a type, including instance variables, methods, delegates, and events. (Chapter 17.)

# **Memory Barrier**

A hardware instruction that indicates that pending memory reads or writes must complete before passing the memory barrier. Memory barriers are important when multiple threads access the same data in a way that isn't otherwise thread-safe (for example a lock). Access to a specific piece of data can be protected with a memory barrier by using the **volatile** keyword on the variable. (Chapter 43.)

# **Method**

A type of function that is a member of a type (a class, struct, etc.) Nearly all functions in C# are methods, with the exception of nested functions, and the two terms are largely interchangeable. (Chapter 15.)

# **Method Body**

See *method implementation*.

# **Method Call**

Going from one method into another. When a method is called, data may be sent to the method by passing them in as parameters to the method. When a method call is finishing, information may be sent back or "returned" from the method. A method may call itself (Recursion). Method calls are kept track of on the stack. As a new method is called, a new frame is placed on the stack. As the flow of execution returns from a method call, the top frame, representing the current method is removed, returning execution back to the calling method. (Chapter 15.)