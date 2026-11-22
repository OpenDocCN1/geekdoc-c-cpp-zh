
that pointer casting in Objective-C and C++ have very different semantics. When you cast a pointer to one object type to another in Objective-C, no code is generated. The cast is just a hint to the compiler's type checker. In C++, however, a pointer cast performs some pointer arithmetic so that code that is passed the cast pointer can find the vtable at the correct location. This means that you can cast any object type to any other object type in Objective-C, whereas in C++ you need to use a special kind of cast.

This distinction is very important. In Objective-C, the only thing that affects the method lookup is the type of the object. In C++ and other Simula-family languages, the lookup is also affected by what the compiler thinks the type of the object is.

## A Tale of Two Type Systems

One of the things that can confuse people coming to Objective-C is that it has two type systems. This makes sense if you consider the original implementation as a preprocessor. The Objective-C preprocessor would perform StrongTalk-like type checking and then the C compiler would perform C type checking.

1. StrongTalk is a dialect of Smalltalk that adds optional static type checking. The team that created the language later went to work on Java. It's worth noting that, although StrongTalk was one of the fastest Smalltalk implementations, the compiler did not use static type information for optimization.

C has a structural type system. Type equivalence for primitive types is based on whether two types have the same representation. Complex types are never regarded as equivalent.

Objective-C adds an algebraic type system. The type of an object is defined by its signature: the messages that it claims it will respond to. You can implicitly cast an Objective-C object to its superclass, because it is guaranteed to respond to all of the messages that the superclass understands.

You can explicitly cast objects to other types. You could, for example, cast a dictionary object to an array object. As long as you then only send messages that are understood by both dictionaries and arrays, this will work.

## C Is Objective-C

One of the most important features of Objective-C is that it is a pure superset of C. You can think of C as a domain-specific language embedded in Objective-C for low-level tasks and a subset of Smalltalk as a domain-specific language embedded in Objective-C for high-level tasks.

There is nothing wrong with solving a problem using pure C. One of the mistakes that a lot of people make when learning Objective-C is to assume that they must stop using C. For a lot of things, the C solution is the correct one.

Note: Objective-C also has a sister language, Objective-C++, which has the same relationship to C++ that Objective-C has to C. Objective-C++ is a pure superset of C++ and allows you to call C++ code from Objective-C objects, and vice versa. Because they have very different object models, you cannot subclass an Objective-C class with C++, or the converse; however, you can use pointers to Objective-C objects as fields in C++ objects and pointers to C++ objects as instance variables in Objective-C objects.

You can see this in the Cocoa frameworks. Not everything is an object. If you ask for a range of characters in a string, you will use an NSRange structure. This is a C structure—not an Objective-C object—containing a location and a length. Points, rectangles, and several other things are represented in a similar way. If these were objects, then they would use more memory, make manipulating them slower, and not really gain any flexibility.

The Ingalls test for object orientation says that you should be able to create a new kind of integer and use this in positioning a window on the screen. Objective-C fails this test, but it's not a very useful example in the real world, because most of the time designing new kinds of integers would break a lot of things that expect integers to have the standard behavior.

2. Named after Dan Ingalls, one of the designers of Smalltalk, who proposed it.

In Objective-C, you don't have to use the dynamic behavior, such as late binding and polymorphism, in cases where it isn't useful.

## The Language and the Library

It's difficult with very dynamic languages to draw the line between the language and the library. In Smalltalk, there is no equivalent of an if statement in the language. The standard library defines True and False singleton classes, which respond to -ifTrue: messages taking a closure as an argument. All complex flow control structures, such as loops or enumeration, are implemented in terms of this.

Objective-C inherits flow control from C, but all of the dynamic behavior is supplied by the runtime library. This is different from C or C++. You can compile a freestanding C or C++ that doesn't call any functions in libc or libstdc++. Every Objective-C program that isn't a pure C program, however, must link against libobjc to work.

This library traditionally provides three classes: a simple root class, a class for constant strings, and a class for protocols. The first of these provides functionality including object allocation that is part of the language in C++, Java, and similar environments. The other two are classes that may be generated by the compiler.

Most of the time, you will not use any of these classes. Almost all Objective-C code written in the last decade or two uses an implementation of the OpenStep Foundation framework. OpenStep was a specification jointly worked out by NeXT and Sun to provide a modern object-oriented framework for cross-platform application development. NeXT implemented it on their OPENSTEP operating system and on Windows NT, whereas Sun shipped an implementation for Solaris. A little bit later, the GNU project shipped a third implementation: GNUstep.

OpenStep defined two frameworks: the Foundation Kit and Application Kit, typically shortened to Foundation and AppKit. The Foundation Kit provides the core functionality that developers need for all applications, such as collection classes, run loops, notification delivery, OS abstraction, and so on. The Application Kit is built on top of this and provides extra support for building graphical applications.

Sun's implementation didn't see much development after the initial release. Apple bought NeXT a few years later and renamed the OpenStep environment Yellow Box, shipping it as a developer environment both in Rhapsody and on Windows. With the release of OS X, it was renamed yet again, this time to Cocoa.

The GNUstep project is still actively developed, but now tracks Apple's enhancements to the OpenStep specification, as well as the core specification. This means that the Foundation framework is usable pretty much anywhere, although some of the newest classes and methods are missing with the GNUstep implementation. You can think of the Foundation framework as the Objective-C standard library. It provides a lot of features that are required for nontrivial programs. Several of the Objective-C 2 features are designed specifically to work with Foundation. You can use them without Foundation, but only if you implement something equivalent.

## The History of Objective-C

The term "object oriented" was coined by Alan Kay in the 1960s, and Smalltalk was the language that he and others created to demonstrate this style of programming. Smalltalk was developed during the 1970s, with the most widespread version being released in 1980. Smalltalk, however, was very slow. To run it properly, you needed a powerful computer such as the Xerox Alto, with 512KB of RAM and ideally at least a 2MHz processor. Brad Cox liked the idea of Smalltalk, but wanted a language that he could use on computers that people could afford. His idea was to marry Smalltalk, a high-level language encouraging encapsulation, loose coupling, and code reuse, with C. C was right at the other end of the spectrum, with little by way of encapsulation, no dynamic dispatch, but with one big advantage: It was fast.

C was based heavily on the PDP-11 instruction set. A very naive C compiler could produce quite fast code. This is true even today. Compilers such as LLVM, XLC, and ICC put a lot of effort into optimization, but PCC, which does almost none, still produces reasonably fast code.

Brad Cox and Tom Love set up StepStone in 1986, selling a product based on Brad's earlier Object Oriented Precompiler. This product, Objective-C, was a preprocessor and a small Objective-C runtime library. The preprocessor generated C code that you could compile with your platform's C compiler. As recently as 2010, I came across a company still using the StepStone compiler in a commercial product.

In 1988, NeXT bought a license to StepStone's code and bought the Objective-C trademark outright. NeXT then rewrote the preprocessor as a front end to the GNU Compiler Collection (GCC). After some legal wrangling, the Free Software Foundation forced them to release this code, but they kept the runtime library private. The GNU project then wrote a replacement for the runtime library, but made some changes. One was that selectors in the GNU runtime had a type associated with them. On NeXT
