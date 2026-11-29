
successful with Turbo Pascal and Delphi at Borland. At that time, Microsoft had already worked on something that later became the Common Language Run-time (CLR). Hejlsberg’s team also put a lot of energy into getting rid of the common flaws found in major programming languages. Recognizing those flaws helped considerably in establishing the CLR, and also drove the development of the C# programming language.

Today, the name C# (pronounced as “C sharp”) is used without any questions about what “#” really means in the name, because today’s developers are used to languages ending with “sharp” (for example, J# or F#). The name of the programming language was inspired from the musical notation where a “sharp” indicates that the note should be made a half step higher in pitch. This kind of inspiration is not unique — just think of the C++ programming language, where “++” implies “something more than C.” The “#” in the name simply means “++” in two rows — in other words, “(C++)++”, suggesting to some that C# is superior to C++.

## Design Goals

The developers of C# got a lot of inspiration from C++ and Java in regard to both popular language features and flaws. The original design goal was to create a simple and modern general-purpose programming language that leveraged the object-oriented paradigms. The designers also wanted to create a language that was a first-class citizen in developing software components suitable for deployment in distributed environments. Less obvious was the fact that the team aimed C# to be suitable for writing applications for both hosted and embedded systems, independently of whether a large and sophisticated operating system was used or a very small one with dedicated functions.

Learning from the common flaws of major programming languages, the team focused on creating a language that provided support for software engineering principles such as strong types, array bounds checking, detection of attempts to use uninitialized variables, and automatic garbage collection.

## Short History

The history and evolution of C# cannot be uncoupled from the .NET Framework. Their origins have the same root, and their co-evolution is still inspired by the same forces moving the technology toward future trends.

The predecessor of the .NET Framework was called Common Object Run-time (COR). Traces of it can still be found, for example, in the name of the Microsoft Common Object Run-time Library (mscorlib.dll). At that time, the class library of COR was written in a managed code compiler called Simple Managed C. The team formed by Anders Hejlsberg started to develop the new language, and it wore the name Cool, which stood for “C-like Object Oriented Language.” This name was so overloaded that Microsoft did not keep it because of trademark reasons, and renamed it to C#. By the time, .NET was announced at PDC 2000, the class libraries were ported to C#.

According to the design goals, Microsoft decided to start the submission of the C# language specification as well as the Common Language Infrastructure (CLI) specification to the European Computer Manufacturers Association (ECMA). This submission was also co-sponsored by Hewlett-Packard and Intel Corporation. About 16 months later, the process resulted in the ECMA-334 standard (December 2001). Microsoft also started the standardization at International Organization for Standardization (ISO), with C# becoming an ISO standard in 2003 with the moniker ISO/IEC 23270:2003.

In January 2002, the big leap reached the developer community. Visual Studio .NET (also known as VS 2002) was released with C# 1.0 (and Visual Basic .NET). The C# 1.0 compiler was the part of the .NET SDK, and Visual Studio included “only” the developer’s workbench for the language. Although the .NET framework had been fixed and polished in 2003 and also a new Visual Studio version (VS 2003) had been released in April 2003, the C# language it used was the C# 1.0 specification.

The next roaring success of the language was C# 2.0 with its most appreciated feature: generics. In later interviews, Hejlsberg said the team had this feature on its list from the beginning, but there had simply not been enough time to implement it in .NET 1.0 or 1.1.

The implementation of generics was very important from the C# language point of view. It was not only a feature that enabled better code reusability, but also an important part in the move toward the functional programming paradigm. This new language version was released with Visual Studio 2005 in October 2005.

The related ECMA and ISO standards were also updated according to the new C# 2.0 features.

Released with Visual Studio 2008, C# 3.0 made another huge leap with the introduction of Language Integrated Query (LINQ) and query expressions. LINQ itself is a .NET Framework component that adds native data querying capabilities to .NET languages. Query expressions represent a new form of data query syntax that resembles the SQL language. With LINQ involved in C#, the language took a new programming paradigm shift from the imperative approach to the direction of declarative and functional programming. Parallel with the query expressions, the language included small (but significant) “syntactic sugar” features primarily intended to make the bed for LINQ, but these features individually were also very useful.

Microsoft has not submitted C# 3.0 for standardization. The most current versions of the standards for the C# programming language are ISO/IEC 23270:2006 and ECMA-334 4th edition.

The newest version of the language is version 4.0, released with Visual Studio 2010. The step from C# 3.0 to 4.0 signals that it really has become a multi-paradigm programming language. This new version introduces such new features as support for dynamic types, which introduces a great way to interoperate with dynamic languages. C# now has named and optional parameters that, among other things, allow using COM object hierarchies from C# with the same ease as in Visual Basic and scripts.

What will be in C# 5.0? Right now, there is no official information from Microsoft about what the language team is working on. But, because a new Visual Studio release is scheduled for every two years, you can be sure that the team is definitely working on new and exciting features to be encapsulated into C#.

## Implementations

Because the C# language is standardized, Microsoft Visual C# is not the only implementation, although it is the most used. There are other implementations that generally integrate the C# language compiler, together with the CLI, which is also standardized. Following is a brief list of well-known C# and CLI implementations:

- Mono project — This is considered by some to be the best non-Microsoft implementation of an Open Source C# compiler, as well as a complete implementation of the CLI with the required framework libraries as they appear in the ECMA specification. Mono was led by Ximian for a long time; as of this writing, it is now led by Novell.

- DotGNU — A part of the GNU Project by Free Software Foundation, this also provides an Open Source C# compiler and CLI with framework libraries as required by the ECMA specification. However, this implementation is not yet complete.

- Shared Source Common Language Infrastructure — This Microsoft project is licensed for education and research only (formerly known as Rotor). This is a shared source implementation of a C# compiler and a subset of required framework libraries, according to the ECMA CLI specification.

## C# 1.0

This section provides a brief overview features included with this version of the programming language. Rather than teaching you C#, this discussion assumes that you have experience with this language — or at least with any other .NET language.

From its first version, C# has been the programming language that most directly reflects the underlying CLI by design, and this trait has not changed over time. Most of the intrinsic types in C# correspond to value types implemented by the CLI framework.

## Type System

C# has a unified type system that is the Common Type System in the .NET Framework. Each type has a root ancestor, namely System.Object. This type system separates data types into two categories:

- Value types — These are plain aggregations of data, and their instances do not have either referential identity or referential comparison semantics at all. Operations on value types are carried out with the actual data within the instances.

- Reference types — These have the notion of referential identity. Each instance of a reference type is inherently distinct from every other instance, even if the data within both instances is the same.

Both type categories can be extended by user-defined types. The value behind a value type instance can be converted into a value of a corresponding reference type by the _boxing operation_ that is implicit in the C# language. The previously boxed value of a reference type can be converted into an instance of a value type with the unboxing operation. However, this requires an explicit type cast. The type system allows full type reflection and discovery.

There are no global variables or global functions in C#. All methods and data members must be declared within types. The following “Hello, World” example mirrors this fact:
