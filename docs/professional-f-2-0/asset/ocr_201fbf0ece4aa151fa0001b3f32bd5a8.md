Note that the `not` is not a general "reverse" of the type constraint but is a formal part of the reference type constraint. That is, we cannot write "not null" to create a "not-nullable" type constraint.

# ## Other Constraints

Other constraint types (enumeration type constraints, delegate constraints, and unmanaged constraints) are available, but are marked by the F# documentation as Not Intended for Common Use. The explicit member constraint is also labeled as such, but its use has shown up enough in F# code and samples that knowing how to read it is a good idea, even if it’s not recommended for casual use.

# ## STATICALLY RESOLVED TYPE PARAMETERS

In certain cases, the F# compiler can eliminate the generic type parameter entirely and simply replace the type parameter with the actual type at compile time. These kinds of type parameters are indicated with the caret symbol (`^`) instead of the single-quote character when declaring the type parameter, and they are most commonly used with the type constraints listed in the previous section. In particular, they are used frequently within the F# library and for that reason should at least be readable by F# developers.

As the name implies, the major difference between statically resolved type parameters and "regular" type parameters is that statically resolved type parameters are replaced at compile time (much as C++ template parameters are), rather than used at runtime to instantiate the generic type, as "classic" .NET generics are. As a result, there are a few differences between "regular" generics and statically resolved type parameter generics.

For starters, statically resolved type parameters cannot be used on types — only methods and functions (described in Part III, "Functional Programming") can have statically resolved type parameters. So, for example, it is possible to write a generic function that does some odd or highly specialized math:

```
```fsharp
let inline ( +# ) ( x : ^a ) ( y : ^a ) =
    x + * y

let result = 1 +# 2
System.Console.WriteLine("result = {0}", result)
```
```

In addition, as the preceding example demonstrates, statically resolved type parameters can be used on inline functions, where "regular" generic parameters cannot. (Functions and inline functions are described more in Chapter 13.)

Because statically resolved type parameters are compile-time resolved, they allow for an additional generic constraint type.

# ## Explicit Member Constraint

An explicit member constraint tells the compiler to ensure that a given member is present on the type, such as a method or property:

```
```fsharp
type MustBeDoItable<'a when 'a : (member DoIt : unit -> unit)>() =
    class
    end
```
```