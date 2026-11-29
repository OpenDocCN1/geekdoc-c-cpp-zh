F# modules are translated to .NET classes, with the values exposed as static members and types as nested types. Modules can also contain sub-modules, which are simply translated to nested inner classes.

From those namespaces that are contained by the library references available to your project or your F# Interactive session, you can “open” any given namespace or module, making its contents available without having to qualify them with the parent namespace or module, by using the open keyword:

```
> open System.Xml;;
> let xdoc2 = new XmlDocument();;
val xdoc2 : XmlDocument
```

As shown in Table 25-1, there are a number of namespaces and modules opened by default in your F# projects.

| NAMESPACE OR MODULE | TYPE | DESCRIPTION |
|---|---|---|
| Microsoft.FSharp | Namespace | Parent namespace for all F#-related content. |
| Microsoft.FSharp.Core | Namespace | Contains the core F# constructs, including basic types such as tuples. |
| Microsoft.FSharp.Core.Operators | Module | Contains the core F# built-in operators and functions. |
| Microsoft.FSharp.Collections | Namespace | Contains the core F# collections, including support for sets, maps, lists, and arrays. |
| Microsoft.FSharp.Control | Namespace | Contains F# primitives for asynchronous and lazy programming. |
| Microsoft.FSharp.Core.ExtraTopLevelOperators | Module | Contains aliases for the top-level operators and functions, including pretty printing and common types. |

It is a good practice to always use a namespace declaration in the top of your source files, and nest modules underneath as you see fit:

```
namespace Your.Namespace
module FirstModule =
open System.Xml
```