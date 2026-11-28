set the pace and direction, with Mono following behind, attempting to keep up while adding a few unique capabilities.

With many flavors of .NET floating around, the .NET world began to feel fragmented. To bring everything back into alignment, .NET Core was born. .NET Core is a Microsoft-supported, open-source flavor of .NET that runs on all major operating systems. It has quickly become the preferred flavor of .NET. Aside from some older programs that are hard to port, almost all new development happens in this world.

In November of 2020, an update of .NET Core was released, simply called .NET. The “Core” moniker is gone, and the flavor of .NET formerly known as .NET Core is now simply .NET to make it clear that this is the future of the .NET world.

The older .NET Framework and Mono versions still exist and can be used when needed, but this book assumes you’re using .NET 6 or newer.

# THE COMPONENTS OF .NET

.NET is a vast software framework. It is made of three layers, each built on the one below it, with your program atop it all:

+   1. **Common Infrastructure.** The foundation, which includes the Common Language Runtime (the runtime your program executes within), CIL (.NET’s intermediate language), and the SDK (the development tools used to build .NET programs).

+   2. **Base Class Library.** A library of reusable code that solves everyday problems.

+   3. **App Models.** These are libraries, frameworks, and deployment models for building specific application types, like websites, desktop apps, mobile apps, and games.

We’ll discuss each in turn.

# COMMON INFRASTRUCTURE

.NET’s common infrastructure is what everything else builds on. It is a collection of software programs and tools. We will discuss the most important ones below.

# Common Intermediate Language

Perhaps the most foundational element of .NET is the Common Intermediate Language (CIL) that we saw in Level 49. It is a definition of a virtual instruction set. It unites each of the .NET languages and plays a vital role in ensuring they evolve fast enough to stay productive and relevant. You can think of CIL as an advanced, object-oriented assembly language shared by all .NET languages, including C#, Visual Basic, and F#.

# The Common Language Runtime

The beating heart of .NET is its runtime: the Common Language Runtime, or the CLR. The CLR is the virtual machine and runtime of .NET. A runtime is additional code that runs with or around your program’s code and fulfills the promises made by the language itself.

A runtime is compiled code that allows the language to do what the language designers promised it would do. One example is that you expect your program will begin running in its main method. The runtime makes sure that this is where things start.