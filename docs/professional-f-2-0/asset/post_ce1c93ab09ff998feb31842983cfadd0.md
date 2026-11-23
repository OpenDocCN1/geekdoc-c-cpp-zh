
This defines two types, one formally named Examples.Person, and the other formally named MoreExamples.Student. Nesting of namespaces is not allowed in F#; to create a “nested” namespace, such as Examples.Cool, the full “nested” name must be given in the namespace declaration.

Note that F# will not permit any code before the first namespace declaration in an F# file, so general F# coding idiom will have the first line denote the namespace used, or else no namespace is used throughout the file.

## MODULES

Modules come to F# from its functional roots, through its inheritance of the OCaml programming language. Traditionally, functional languages have needed a way to partition functions away from other potentially similarly named functions but haven’t wanted to “lose” that name-container prefix the way .NET developers have casually tossed aside namespaces. For example, add could mean one of many different things, which List.add clarified.

Further complicating the F# story is that, as previously mentioned, namespaces in the CLR are essentially an abstraction of the languages on top of the platform and not something the CLR recognizes as a formal construct. Thus, the functional style of a namespace “owning” top-level functions could prove to be problematic particularly when interoperating with other .NET languages. As a result, F# chose to incorporate another mechanism, the module, which on the surface of things seems to clash directly with namespaces. However, modules and namespaces have significantly different behavior and serve different purposes.

## Referencing a Module

To use a module, F# reuses the open keyword again to much the same effect — opening a module makes the functions and types declared inside that module available without requiring the fully qualified name. At this level, there is little difference between a namespace and a module, and most F# programmers will not even know the difference when using them.

## Defining a Module

Defining a module is relatively straightforward, just as the namespace is: The module keyword followed by a legitimate identifier name begins a module definition, and that module declaration is in scope until it is replaced by a new one:

```
module Examples
module Examples =
    open System

type Person(fn : string, ln : string, a : int) =
    member this.FirstName = fn
    member this.LastName = ln
    member this.Age = a
    override this.ToString() =
        String.Format("{0} {1} is {2} years old.",
        this.FirstName, this.LastName, this.Age)
module MoreExamples =
    type Student() =
        override this.ToString() = "Student"
```

Code snippet Packaging.fs

However, something subtle and slightly different is happening here: the first `module` declaration is establishing an overall container for all subsequent declarations, so the formal name of the `Person` type in the preceding example will be `Examples.Person`. This is refactored because every subsequent module declaration is a kind of `type` definition inside the "top-level" declaration, as evidenced because the second declaration requires an `=` and its contents must be indented, just as a type definition requires.

The F# compiler automatically assigns a default module/namespace name to every given F# source file, defining it to be as the source file itself (minus the extension). However, this rule applies only in single-file F# applications or scripts; multi-file applications or libraries must have a first-line `namespace` or `module` declaration, so it's good habit to provide one even when unnecessary.

Note that namespaces can (and frequently will) contain modules, like so:

![](img/1a8325e3442402ea66a50047eacf6e46_195_0.png)

```
namespace Packaging
module Examples =
    open System
    type Person(fn : string, ln : string, a : int) =
        member this.FirstName = fn
        member this.LastName = ln
        member this.Age = a
        override this.ToString() =
            String.Format("{0} {1} is {2} years old.",
            this.FirstName, this.LastName, this.Age)
module MoreExamples =
    type Student() =
        override this.ToString() = "Student"
```

Code snippet Packaging.fs

Much of the F# library is written in this style.

Where modules and namespaces differ wildly is in their definition and, more strikingly, in their contents: Whereas a namespace can only have types defined within it, a module can have types and/or functions and/or values (see Chapter 13) defined within it:

```
module Packaging

open System

module FunctionalExample =
    let doSomething() =
        Console.WriteLine("I did something!")
    let aValue = 5
```

The object-oriented mindset might see the F# module as a file-sized class that automatically contains all the top-level-declared elements within it, and that would not be far off the mark — at the IL level, absent any other module or namespace declarations, the module is compiled as a class, the module-level functions as static methods, and the module-level values as properties.

This, then, raises the ugly question of whether the F# developer should prefer modules or types with static members, and no clear answer presents itself. In general, it seems that popular opinion falls on the side of how the code will be used — if the code will be used from other F# programs, a module is preferred (as is the case for much of the F# library), but if the code is intended for consumption by other .NET languages, then classes-with-static-members is likely to be a better approach to take. In particular, if the goal is to create the moral equivalent to the static class from C# 2.0, then the F# module is the right thing to use.

## SUMMARY

F#'s support for both namespaces and modules is a new wrinkle in the traditional "name game" around types. In general, the F# developer can find the best mileage to be that of using namespaces to declare the "high-level" names (such as the company name), and modules to group closely related functions and values together in a construct that offers similar — but not exact — kinds of capability as a class.

## Custom Attributes

## WHAT'S IN THIS CHAPTER?

- Understanding attribute syntax in F#
- Defining new custom attributes
- Applying custom attributes

Custom attributes form a core part of the .NET platform, and as a fully fledged, card-carrying member of the Microsoft family of languages, F# uses and supports custom attributes just as easily and as much as C# or Visual Basic do.

## USING CUSTOM ATTRIBUTES

F#, like most .NET languages, uses a variety of BCL-defined attributes to help describe how code should be compiled and consumed not only by other programs written in F#, but also by other .NET programs written in other languages.

Like custom attributes defined in other languages, a custom attribute can appear just about anywhere F# defines a linguistic atom, so custom attributes can appear (among other places) on fields, method, or types, in a manner highly reminiscent of the C# and Visual Basic custom attribute syntax combined, using both square brackets and angle brackets:

```
open System

[<Serializable>]
type Person(FirstName : string, LastName : string, Age : int) =
    override p.ToString() =
        String.Format("Person: {0} {1} {2}",
            FirstName, LastName, Age)
```

As could probably be inferred, this defines a class, Person, that has the BCL-defined `Serializable` attribute annotated on it, indicating that this class can be serialized using the standard BCL serialization classes and methods.

If the attribute defines or requires additional information (such as the optional message to be displayed when compiling against a deprecated method or class annotated with the `Obsolete` attribute), those parameters are passed either in order or as name-value pairs, depending on how the attribute is defined. More details on the differences between in order parameters and name-value pair parameters is given in the “Creating and Consuming” section.

However, because F# offers a few additional syntactical elements that neither C# nor Visual Basic offer, such as module-level functions and bindings (see Part III, “Functional Programming,” for more details on functions, and Chapter 11 for more details on modules), F# also permits custom attributes to be defined at the function level:

```
[<EntryPoint>]
let Main args =
// ...
```

As is described in more detail in Chapter 18, this defines the custom attribute on a static element (property or method) defined by that name-value binding and can later be discovered, often either via Reflection or via some other form of metadata consumer (such as the unmanaged metadata COM interfaces that many of the Visual Studio tools use). In this particular case, as described next, the `EntryPoint` attribute tells the F# compiler where the entry point in this application is defined, instead of simply assuming the last file to be compiled in this assembly as the entry point.

Following is a list of custom attributes defined by the .NET environment and/or the F# language, and the effects that attribute has during compilation and/or execution.

## EntryPoint

This attribute is defined by the F# language to help the programmer define the entry point (the first line of code) to be executed in the program; it has no effect in F# Class Library projects.

Normally, without this attribute, F# compiles the last module (file) in the project to be the entry point and the sequence of module-level definitions to be the lines of code to be executed; this is what allows F# to write one-liner programs like:

```
Console.WriteLine("Hello world!")
```

as full-fledged .NET applications. However, in certain cases, F# developers may want (or need) to take a more C#-ish or Visual Basic-ish approach to the entry point of the application and define the entry point as a member method of a class:

```
type App() =
    [<EntryPoint>]
    member this.Main(args) =
        System.Console.WriteLine("Hello world!")
        0
```

Although this will compile, at runtime an exception will be thrown, claiming that the method annotated with EntryPoint must be static. When a static method annotated with EntryPoint is defined,
