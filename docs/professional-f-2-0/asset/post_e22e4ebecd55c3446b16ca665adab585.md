
however, the F# compiler finally reveals (through a warning) the idiomatic manner in which F# wants EntryPoint to be used: on a module-level function:

```
type App() =
    member public __.Main(args) =
        System.Console.WriteLine("Hello world!")
        0
```

```
[<EntryPoint>]
let Main(args) =
    let app = new App()
    app.Main(args)
```

Alternatively, the method in App could be static, although the common .NET idiom holds that having a singleton App object instance can be a useful place to hold singleton data and settings.

Note that the F# compiler will enforce that the method marked with EntryPoint takes an argument (a string array representing the command-line arguments passed to the application) and implicitly returns int (the “exit code” of the application).

Of course, as with all .NET applications, the command-line arguments can always be retrieved via the System.Environment method GetCommandLineArgs(), and the exit code can be set before termination via the System.Environment.ExitCode property, or the System.Environment.Exit() method call, so an explicit EntryPoint is not necessary.

## Obsolete

The System.Obsolete attribute, when defined on a type, method, namespace, module, or other F# element, can generate a warning when code (whether F# or otherwise) uses that element:

```
open System

type ObsoleteExperiment() =
    [<Obsolete>]
    member __.TestMethod() =
        System.Console.WriteLine("Don't use this!")
```

```
let e = new ObsoleteExperiment()
e.TestMethod()
```

When compiled, the call to TestMethod() generates a warning from the F# compiler: “This construct is deprecated.” Because this is a BCL-level attribute, more importantly, other compilers (such as the C# or Visual Basic compilers) also honor the attribute and emit similar or identical warnings.

If the author of the deprecated functionality wants, a message can also be communicated to the client indicating why this particular construct should not be used:

```
type ObsoleteExperiment() =
    [<Obsolete("This method really just sucks")>]
    member e.AnotherMethod() =
        null.ToString()
```

This message then appear in the compiler warning, right after the standard “This construct is deprecated” text.

As might be expected, this attribute should be used only during code refactoring to indicate to clients that this construct may eventually be dropped (and will break client code when it does). Practically speaking, Obsolete has one other interesting side effect: Obsolete-annotated methods do not appear in the Visual Studio IntelliSense drop-down list as an attempt to minimize its use in new or refactored client code.

## Conditional

The System.Diagnostics.Conditional attribute marks code as conditionally compiled, depending on whether a compiler-defined string (typically "DEBUG", the compiler-defined string indicating a Debug build) is specified as "on" during compilation. If said string is not present during compile, then the call to the Conditional-annotated method simply does not happen.

For example, consider this class:

```
open System
open System.Diagnostics
type ConditionalDemo(data : string, count : int) =
    [<Conditional("DEBUG")>]
    member c.DumpInternals() =
        Console.WriteLine("(data: {0}, count: {1})",
            data, count)
    override c.ToString() =
        String.Format("ConditionalDemo()")
```

The DumpInternals method will actually be executed only during debug builds, because the method call compilation will happen only on the condition that the "DEBUG" string is passed as a compiler flag:

```
let cd = new ConditionalDemo("password*", 5)
Console.WriteLine(cd.ToString())
cd.DumpInternals()
```

Thus, the final preceding line (the call to DumpInternals) will appear only in Debug builds.

This attribute is intended to save .NET developers from having to bracket debug or diagnostic code with #if/#endif tokens to keep it out of Release builds.

## ParamArray

The System.ParamArray attribute, when defined on the last argument in a list of method (or function) arguments, tells the .NET environment to treat this as a variable-arguments method:

```
open System
type ParamArrayExperiment () =
    member e.TestMethod( [<ParamArray>] args : obj array ) =
        for o in args do
            System.Console.WriteLine(o.ToString())
```

```
let e = new ParamArrayExperiment ()
e.TestMethod("one", 2, 3.0)
e.TestMethod("This is just one argument")
e.TestMethod() // No arguments, empty array
```

The ParamArray attribute must appear on the last parameter in the argument list, and any parameters prior to the ParamArray argument must still be present when called for the method call to compile correctly.

F# also allows application of this attribute on the parameters passed to a function, as well:

```
let varargsFunction([<ParamArray>] args : obj array) =
    for o in args do
        System.Console.WriteLine(o.ToString())
```

However, just because we can put the attribute on the function doesn’t mean F# allows functions to be called using a variable-argument style:

```
varargsFunction("one", 2, 3.0)
// error: This expression was expected to have type obj array
// but here has type 'a * 'b * 'c
```

The problem here is that syntactically, F# wants to see the comma-separated list as a tuple type instance that forms a single argument passed to the function, rather than collecting them into an array for passing. As a result, idiomatically, ParamArray will be used only on methods of classes.

> Note that other .NET languages that call into the function may treat it as a variable-arguments array, depending on the details of the language; see Chapter 18 for more details.

## Struct, Class, AbstractClass, Interface, Literal, and Measure

These attributes are F#-specific and are used to describe how the F# type should be mapped to the underlying CLR (in the case of Struct, Class, AbstractClass or Interface), how the F# type should be compiled (in the case of Literal), or how the F# type should be viewed with respect to other F# types (in the case of Measure).

Struct is described in Chapter 7, Class and AbstractClass in Chapter 8, and Interface in Chapter 9. Literal and Measure are described in Chapter 3.

## Assembly Attributes

The various Assembly attributes are used to configure the assembly-level manifest metadata that F# will emit into the compiled assembly during compilation. These are the same attributes that the Visual Studio compiler generates for Visual C# and Visual Basic projects from the Properties page, but given F#’s recent newcomer status to the Visual Studio family, F# developers looking to set these values should assume they have to do so “by hand,” by specifying these attributes with the assembly prefix in one .fs file in the project. For example, to mark an assembly as version 1.0.0.0, owned by Neward and Associates, an .fs file should include:

```
open System.Reflection

[<assembly:AssemblyVersion("1.0.0.0")>]
[<assembly:AssemblyCopyright("© 2010 Neward & Associates")>]
do
()
```

Note that to “attach” the attribute to something not at a type or function level, the F# compiler requires all assembly-level attributes to be attached to a do block declared at the top-level of the file. In general, it’s most often going to be easiest to put these attributes into the same file that contains the program’s entry point, if one is specified.

These attributes (AssemblyFileVersion, AssemblyDescription, AssemblyTitle, AssemblyCopyright, AssemblyTrademark, AssemblyCompany, AssemblyKeyFile, and so on) are described in more detail in the MSDN documentation in the System.Reflection namespace — aside from the F# syntax, they are exactly identical to examples described in C# or Visual Basic.

## DefaultMember

This attribute, when used on a type, indicates the default member for that type, which is often used in other .NET languages as a shorthand way of accessing an indexer property.

## Serializable, NonSerialized

The Serializable attribute is used to mark a type as being eligible for serialization, a process by which an object instance can be reduced to a stream of bytes, then brought back into existence from that same stream of bytes, and contains the same field data as it contained at the time of serialization. The NonSerialized attribute is used to mark a field as being exempt from this serialization process in a Serializable-marked type.

For more details on Serializable and NonSerialized, see the MSDN documentation and the namespace System.Runtime.Serialization.

## AutoOpen

This is an F#-only attribute applicable at the assembly level. When used, it takes a string as a parameter, indicating a namespace or module name. When this assembly is referenced, the namespace or module specified in this attribute is automatically opened, as if the F# programmer had typed open <namespace> in the script or source file referencing the assembly.

It has no meaning outside of F#.

## Other Attributes

The .NET BCL is chock-full of other attributes used in a variety of tech-specific settings, such as the custom attributes used in Windows Communication Foundation (WCF) code to indicate communication bindings for services and clients. Use of these attributes follows the same patterns as the previous attributes, and deeper coverage of those attributes accompanies the appropriate text in Part IV, “Applications.”
