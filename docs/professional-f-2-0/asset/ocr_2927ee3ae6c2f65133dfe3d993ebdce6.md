Although certainly an acceptable style of programming, using enumerated types in F# pale in comparison to discriminated union types, and as a result, enumerated types are usually relegated to those situations where F# needs to interoperate against the remainder of the .NET framework.

In general, F# developers will not write many of these “old-school” enumerated types except for scenarios where the F# code needs to be easily accessible from other .NET languages; for most purposes, the discriminated union, described next, is vastly more powerful and flexible.

# DISCRIMINATED UNION TYPES

Discriminated unions are a particular kind of type whose possible values are limited to a bound set of possible values, similar to how an enumerated type works in C# or Visual Basic, but with some greatly enhanced functionality. Unlike an enumerated type in C# or Visual Basic, a discriminated union can define not only a bound set of values, but a set of types, as well, as acceptable values.

Consider, for example, the notion of “color.” Color values can be seen in a variety of different formats: red/green/blue (RGB) triplet colors, cyan/yellow/magenta/black (CMYK) quadruplet values, one of sixteen possible basic colors (red, blue, dark red, dark blue, and so on), and so on. Trying to capture all these different possibilities is difficult in C#, because each of the different kinds of representations must be modeled as a separate class, all inheriting from a base Color class whose only purpose is to act as a placeholder for the various derived types.

In F#, however, such a type naturally falls within the discriminated union’s capabilities. To begin with, it’s fairly easy to capture the idea of a Color being one of several predefined values:

```
type Color =
    | Black
    | White
    | Cyan
    | Gray
    | Green
    | Magenta
    | DarkBlue
    | Red
    | White
    | Yellow
```

And as might not be expected, it’s relatively easy to use, particularly because the F# type inferencer can be a bit more sure about how discriminated union values are used, compared to enumerated types:

```
let c = Black
System.Console.WriteLine(c)
```

Unfortunately, this produces rather disappointing output (CompositeComplexTypes+Color, assuming this code is compiled from “CompositeComplexTypes.fs” and not run from the interactive window or FSI.exe), so it’s fortunate that the discriminated union works more nicely with pattern-matching than the enumerated type does:

```
let message =
    match c with
    | Black -> "Black"
    | _ -> "Not black"
System.Console.WriteLine(message)
```