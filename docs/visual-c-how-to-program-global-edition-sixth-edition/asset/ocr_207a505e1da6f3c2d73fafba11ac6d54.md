# Functional Programming

With functional programming, you specify what you want to accomplish in a task, but not how to accomplish it. For example, with Microsoft's LINQ—which we introduce in Chapter 9, then use in many later chapters—you can say, “Here’s a collection of numbers, give me the sum of its elements.” You do not need to specify the mechanics of walking through the elements and adding them into a running total one at a time—LINQ handles all that for you. Functional programming speeds application development and reduces errors. We take a deeper look at functional programming in Chapter 21.

# 1.8.5 An International Standard

C# has been standardized through ECMA International:

```
http://www.ecma-international.org
```

This enables other implementations of the language besides Microsoft’s Visual C#. At the time of this writing, the C# standard document—ECMA-334—was still being updated for C# 6. For information on ECMA-334, visit

```
http://www.ecma-international.org/publications/standards/Ecma-334.htm
```

Visit the Microsoft download center to find the latest version of Microsoft’s C# 6 specification, other documentation and software downloads.

# 1.8.6 C# on Non-Windows Platforms

Though C# was originally developed by Microsoft for the Windows platform, the language can be used on other platforms via the Mono Project and .NET Core—both are managed by the .NET Foundation

```
http://www.dotnetfoundation.org/
```

For more information, see the Before You Begin section after the Preface.

# 1.8.7 Internet and Web Programming

Today’s apps can be written with the aim of communicating among the world’s computers. As you’ll see, this is the focus of Microsoft’s .NET strategy. In online chapters, you’ll build web-based apps with C# and Microsoft’s ASP.NET technology.

# 1.8.8 Asynchronous Programming with async and await

In most programming today, each task in a program must finish executing before the next task can begin. This is called synchronous programming and is the style we use for most of this book. C# also allows asynchronous programming in which multiple tasks can be performed at the same time. Asynchronous programming can help you make your apps more responsive to user interactions, such as mouse clicks and keystrokes, among many other uses.

Asynchronous programming in early versions of Visual C# was difficult and error prone. C#’s async and await capabilities simplify asynchronous programming by enabling the compiler to hide much of the associated complexity from the developer. In Chapter 23, we provide an introduction to asynchronous programming with async and await.