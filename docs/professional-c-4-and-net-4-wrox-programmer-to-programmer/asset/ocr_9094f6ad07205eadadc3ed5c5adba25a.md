C++/CLI is an extension to C++ that is an ECMA standard (ECMA 372). The big advantage of C++/CLI is the ability to mix native code with managed code. You can extend existing native C++ applications and add .NET functionality, and you can add .NET classes to native libraries so that they can be used from other .NET languages such as C#. It is also possible to write completely managed applications with C++/CLI.

F# is a new language within Visual Studio that offers special support for functional programming. It works well with .NET because it supports traditional object-oriented programming as well. To give you some information what functional programming with F# means: Functions can be used as values. This makes it easy to compose functions from multiple functions, and do function pipelining where functions are chained after each other.

This chapter shows you how to convert .NET applications from one language to another. If you see sample code with Visual Basic or C++/CLI, you can easily map this to C#, and the other way around. Don’t assume you can learn F# or C++/CLI with this comparison because it mainly gives information about how the C# ideas map to the other languages, but not to the core concepts and ideas of the other languages.

> For this chapter, I assume that you know C# and have read the first few chapters of this book. It is not necessary to know Visual Basic, C++/CLI, and F#.

# NAMESPACES

.NET types are organized into namespaces. The syntax for defining and using namespaces is quite different between the four languages.

To import namespaces, C# uses the using keyword. C++/CLI is fully based on the C++ syntax with the using namespace statement. Visual Basic defines the Imports keyword, F# defines the open keyword, to import namespaces.

With C# and Visual Basic, you can define an alias to classes or other namespaces. With C++/CLI, an alias can reference other namespaces, but not classes. C++ requires the namespace keyword to define an alias — the same keyword is used to define a namespace. Visual Basic uses the Imports keyword again.

For defining namespaces, all four languages use the namespace keyword, but there’s still a difference. With C++/CLI, you can’t define hierarchical namespaces with one namespace statement; instead the namespaces must be nested. There’s one important difference with the project settings: defining a namespace in the project settings of C# defines a default namespace that shows up in the code of all new items that you add to the project. With Visual Basic project settings, you define the root namespace that is used by all items in the project. Namespaces declared in the source code define only the sub-namespace inside the root namespace:

```
// C#
using System;
using System.Collections.Generic;
using Asm = Wrox.ProCSharp.Assemblies;
namespace Wrox.ProCSharp.Languages
{
}
```

```
// C++/CLI
using namespace System;
using namespace System::Collections::Generic;
namespace Asm = Wrox::ProCSharp::Assemblies;
namespace Wrox
{
namespace ProcSharp
{
namespace Languages
}
```