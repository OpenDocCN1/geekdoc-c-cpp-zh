```
{
    }
}
```

```
. Visual Basic
Imports System
Imports System.Collections.Generic
Imports Asm = Wrox.ProCSharp.Assemblies
Namespace Wrox.ProCSharp.Languages
End Namespace
// F#
namespace Wrox.ProCSharp.Languages
open System
open System.Collections.Generic
```

# DEFINING TYPES

.NET differentiates between reference types and value types. With C#, reference types are defined with classes, and value types with structs. In addition to reference and value types, this section also shows you how to define an interface (a reference type) and an enumeration (a value type).

# Reference Types

To declare a reference type, C# and Visual Basic use the class keyword. In C++/CLI, a class and a struct are nearly the same; you don't have the separation between a reference type and a value type as you do with C# and Visual Basic. C++/CLI has a ref keyword to define a managed class. You can create a reference type by defining ref class or ref struct.

Both with C# and C++/CLI the class is surrounded by curly brackets. With C++/CLI, don't forget the semicolon at the end of the class declaration. Visual Basic uses the End Class statement at the end of the class. F# creates classes and all other types with the type keyword followed by the name of the type and the optional as identifier, which defines the name of the instance identifier:

```
// C#
public class MyClass
{
}
```

```
// C++/CLI
public ref class MyClass
{
};
public ref struct MyClass2
{
};
```

```
' Visual Basic
Public Class MyClass2
End Class
```

```
// F# signature file
type MyClass() as this =
// ... members of the class
```

When using a reference type, a variable needs to be declared, and the object must be allocated on the managed heap. When declaring a handle to a reference type, C++/CLI defines the handle operator ^, which is somewhat similar to the C++ pointer *. The gcnew operator allocates the memory on the managed heap. With C++/CLI,