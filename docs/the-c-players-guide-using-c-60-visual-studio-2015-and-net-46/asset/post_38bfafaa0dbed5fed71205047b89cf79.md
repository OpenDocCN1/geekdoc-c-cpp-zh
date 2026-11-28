
```
.method private hidebysig static void Main(string[] args) cil managed
{
  .entrypoint
  // Code size       13 (0xd)
  .maxstack  2
  .locals init ([0] int32 x,
               [1] int32 y)
  IL_0000:  ldc.i4.2
  IL_0001:  stloc.0
  IL_0002:  ldc.i4.2
  IL_0003:  stloc.1
  IL_0004:  ldloc.0
  IL_0005:  ldloc.1
  IL_0006:  add
  IL_0007:  call       void [mscorlib]System.Console::WriteLine(int32)
  IL_000c:  ret
} // end of method Program::Main
```

Microsoft has a tool that allows you to take any compiled program and open it up and see the IL it contains. This tool is called the IL Disassembler (ildasm.exe) and is installed with Visual Studio.

IL is independent of any particular hardware, operating system, or architecture, which is its primary purpose. IL is the language that the CLR knows and uses as its input, compiling it to actual, machine-dependent executable code as it is running it. It is called “Common” because any language that wants to use the .NET Framework can simply provide a compiler that generates IL. This includes C#, VB.NET, and Visual C++ (a version of C++ designed for the CLR).

## Advantages of the CLR

Using a virtual machine like the CLR provides you with a lot of interesting advantages. For instance, as you write code, you’ll very rarely need to worry about the differences in hardware architectures or operating systems. The CLR takes care of all of those details for you.

The fact that compilers for any given language emit IL code instead of machine code means that if you’re making a compiler for a language, you don’t need to worry about hardware and architectures. You just need to know enough about the language you’re compiling to turn it into the appropriate IL.

## Memory Management

One big thing that the CLR does for you is memory management. C# and other .NET languages do not require you allocate memory for your objects, nor do you have to clean it up when you’re done (in most cases). The CLR will manage what memory is used, and what isn’t, and move things around to keep things organized. Memory management is like having a personal assistant whose job is to take care of these things for you, freeing you up to work on the interesting parts of your program.

I should point out, as I’ve done several times throughout this book, that there are a few times where you go beyond the bounds of the CLR’s managed memory, and when you do, you’ll need to take extra care to clean things up correctly yourself. (See the sections named Unsafe Code and Using Statements and the IDisposable Interface in Chapter 39 for more information about this.)

## Security

Because C# code is running on a virtual machine, it has a high level of control over what code can access the hard drive, the network, and other hardware. And because it is running inside a virtual machine, a program can't gain access to the memory of other programs. This prevents code from doing a whole slew of dangerous, virus-like behaviors.

## Multiple Languages

The .NET Framework supports a wide variety of different languages, including C#, Visual Basic .NET, C++ (Visual C++), F#, Python (IronPython), Ruby (IronRuby), and many more. Each of these use their own compiler to generate IL, which is then executed by the same CLR.

Interestingly, the side benefit of this is that code written in one language can be used by code written in any of the other languages. This also applies to the BCL and FCL, the massive class library that C# has available for use. Any of these languages can take advantage of this library, along with any other code you write. This also means that you can choose the language that is best suited for the task at hand, which is a very powerful proposition.

## The Drawbacks of Virtual Machines

Virtual machines are great inventions, but they don't come without a few strings attached. In many cases, the advantages outweigh the problems, but it is still important to understand these tradeoffs, when it comes time to pick a language to use.

## Performance

The primary drawback of a virtual machine like the CLR is performance. Code running on a virtual machine is generally considered to be somewhat slower than code running without one.

But this isn't as bad as it seems.

For starters, in many applications, speed isn't an issue. Think about a GUI application, like a word processor or a web browser. Computers are fast enough that despite everything that these programs do, the vast majority of the time, the computer is sitting there waiting for the user to press the next key, or click the next button. The holdup is the user, not the computer. If you're in this kind of a situation, running on a virtual machine is not going to hurt anything.

Additionally, it is entirely possible that code running on a virtual machine is actually faster. This may seem kind of strange at first, knowing the overhead that the virtual machine needs, but it is possible.

Without a virtual machine, the compiler makes the final decision about what machine instructions are actually going to be used. That happens on the developer's machine.

With a virtual machine, the final compilation step happens within the virtual machine. It knows a lot more about the computer it is running on than the compiler does. It can choose the instructions that make the most sense at the time the program begins running, rather than long in advance on a completely different computer. These optimizations by the JIT compiler and the CLR can make up enough ground to mostly offset the cost of running on a virtual machine in the first place.

Finally, when performance is a critical issue, C# has the ability to inter-operate with unmanaged code as needed. There's some overhead to this of course, and covering this in-depth is beyond what we can cover here, but it can be done. So if you have a section of code where performance is a critical issue, you can write that code with unmanaged C++ or something else.

## Bad for Low-Level Coding

Since virtual machines need to run on top of an existing physical machine and operating system (the "host" operating system) there are some things that just don't work inside of a virtual machine. You can't really write an operating system with C#, nor can you make device drivers with it. The CLR itself couldn't have been written in C# either. These things are just too low level. If this is what you're trying to do, you'll need to pick something that doesn't use a virtual machine. C++ is by far the most popular choice for things like this. (Though I'll be honest with you, after working in C# for so long, it makes me a little queasy to work with C++. It's just not nearly as pretty, elegant, or fun.)

On the other hand, if you're doing anything else—web development, application development, etc.—using C# and the CLR is an excellent choice.

## Your Code is More Visible

Sometimes, people are concerned that with C# and the .NET Framework, your code will be accessible by others. To be clear, this is true to some extent. No one will have access to your C# source code, but they will have your EXE file, containing IL code. It is essentially a high-level version of assembly, so this is more information than raw bits and bytes of binary instructions, but by no means is it easy to just sit down and figure out what's going on.

If you're concerned about this, you can always apply a code obfuscator to your IL before making it available to the world. A code obfuscator will go through and rename variables, methods, classes, and the like, making it even tougher for someone to reverse engineer your software.

On the other hand, (a) most people won't care, (b) most people won't even know where to begin, and (c) the ones who both care and have the know-how, won't be stopped by you choosing a strictly compiled language like C or C++.

If you're writing code to launch nuclear missiles or something else where it is absolutely critical that no one discovers how your code works, don't use C# or any .NET language. (Though note that in those cases, there's far more to consider than just using a non-.NET language.)

## The BCL and FCL Class Libraries

In addition to the CLR, the .NET Framework also includes a very large collection of previously built code and types. This collection is absolutely massive, and contains more than the “standard library” of most languages, including C++. The standard libraries in Java are similar in size. This large collection is called the Base Class Library, or BCL.

The BCL contains all of the built-in types, arrays, exceptions, math libraries, basic File I/O, security, collections, reflection, networking, string manipulation, threading, and more. While not a perfect guide, a general rule is that any namespace that start with System is a part of the BCL.

Beyond the BCL, there are many more classes that Microsoft ships with the .NET Framework. In general, these additional things cover broad functional areas, such as database access or graphical user interfaces (Windows Forms or WPF). This entire collection, including the BCL, is called the Framework Class Library, or FCL. In casual discussion, sometimes people use FCL and BCL interchangeably, which isn't strictly correct, but it is perhaps good enough for most things.

In this book, we looked at some of the most common parts of the BCL, but no book can cover all of it. If you are about to do something that you think others have done before, it's worth a quick web search to see if something in the BCL or FCL already does it, because there probably is.
