
## Operators

Tables 25-6, 25-7, and 25-8 summarize selected function, bitwise arithmetic, and logical operators.

### TABLE 25-6: Function Operators

| OPERATOR | EXAMPLE | TYPE | DESCRIPTION |
| :--- | :--- | :--- | :--- |
| `|>` | `a |> f` | `'A -> ('A -> 'B) -> 'B` | Applies `f` to `a`. |
| `>>` | `(f >> g) a` | `('A -> 'B) -> ('B -> 'C) -> 'A -> 'C` | Applies `f` to `a`, then `g` to the result. Equivalent to `g (f (a))`. |
| `<<` | `(f << g) a` | `('A -> 'B) -> ('C -> 'A) -> 'C -> 'B` | Applies `g` to `a`, then `f` to the result. Equivalent to `f (g (a))`. |

### TABLE 25-7: Bitwise Arithmetic Operators

| OPERATOR | EXAMPLE | RESULT | DESCRIPTION |
| :--- | :--- | :--- | :--- |
| `&&&` | `0b001 &&& 0b111` | `0b001` | Bitwise AND |
| `|||` | `0b001 ||| 0b111` | `0b111` | Bitwise OR |
| `^^^` | `0b001 ^^^ 0b111` | `0b110` | Bitwise EXCLUSIVE OR |
| `~~~` | `~~~0x100` | `0xFFFFFEFF` | Bitwise negation |
| `<<<` | `0b001 <<< 2` | `0b100` | Left shift |
| `>>>` | `0b100 >>> 2` | `0b001` | Right shift |

Logical operators implement the usual shortcut logic, in `a && b` and `a || b`, `b` is not evaluated if `a` is false and `true`, respectively.

### TABLE 25-8: Boolean Operators

| OPERATOR | EXAMPLE | RESULT | DESCRIPTION |
| :--- | :--- | :--- | :--- |
| `&&` | `true && false` | `false` | Logical AND |
| `||` | `true || false` | `true` | Logical "OR" |
| `not` | `not true` | `false` | Logical negation |

Relational operators are standard, but do note the `<>` operator. Table 25-9 summarizes relational operators.

### TABLE 25-9: Relational Operators

| OPERATOR | EXAMPLE | RESULT | DESCRIPTION |
|---|---|---|---|
| `>` | `1 > 0` | `true` | Greater than |
| `>=` | `1 >= 1` | `true` | Greater or equal |
| `<` | `2 < 1` | `false` | Less than |
| `<=` | `2 <= 0` | `false` | Less or equal |
| `=` | `2 = 2` | `true` | Equal |
| `<>` | `2 <> 2` | `false` | Not equal |

## Conditionals

Conditionals are expressions that are guarded by a Boolean condition, and, depending on this condition, evaluate one of their two branches. Unlike in C#, F# conditionals are not statements (that is, they do return values).

```
let a =
    if x > 100 then
        2
    elif x > 0 then
        1
    else
        0
```

As a consequence, all branches of a conditional must return a value of the same type. So, the following will yield a compile-time error:

```
let a =
    if x > 100 then
        2
    elif x > 0 then
        1
```

## Loops

F# provides various imperative looping constructs that will look familiar, although you rarely use them in functional code:

```
for i = 1 to 100 do
    printfn "%d" i
```

```
for (i, j) in [ (1, 2); (2, 3); (3, 4); (4, 5) ] do
    printfn "pair-%d-%d" i j
```

```
while someCondition do
    printfn "inside"
    ...
```

Here are these same code pieces using a more functional style:

```
[1 .. 100]
|> Seq.iter (printfn "%d")
```

```
[1,2; 2,3; 3,4; 4,5 ]
|> List.iter (fun (i, j) ->
    printfn "pair-%d-%d" i j)
```

```
let rec loop () =
    if someCondition then
        printfn "inside"
        ...
    loop ()
```

The first two are a straightforward rewriting using pipelining and the higher-order functions for iteration. The third is an often-used technique to turn a block of code into a local recursive function, especially using an extra accumulator argument that collects a result through the iteration.

## Reference Cells

Reference cells are a type-safe way to maintain “links” to values. These links can later be updated to point to other values, effectively giving you a way to model imperative-style variables. You can create a new reference cell using the ref function as follows:

```
let counter = ref 0
```

This creates a reference cell, which is a core F# type called ref, and the ref function essentially translates any type ’T to ’T ref.

You can retrieve the value of a reference cell by invoking the ! function on it, and you can update a reference cell via the := operator:

```
counter := !counter + 1
```

Both reference cells and the mutable bindings you saw earlier can be passed to .NET functions that have out parameters, or expect referenced arguments.

## Core Functions — Formatted Printing

Opened by default, the Microsoft.FSharp.Core.ExtraTopLevelOperators module contains a number of commonly used functions (such as print, printfn, sprintf, and other formatted printing functions). In addition to the standard String.Format members, these are the most common ways to format objects. In particular, note the %A format specifier that you can use to print any value in a reasonably robust way.

The standard library is a collection of core functions that are part of every F# programmer’s tool set, and this short chapter can’t do justice to describing them in detail. Luckily, documentation is available at your fingertips in Visual Studio, where exploring the various namespaces is a breeze.

## Converting Literals and Values

You saw most of the numeric types and sample literals in Table 25-2. These types have a corresponding set of conversion functions defined in Microsoft.FSharp.Core.Operators, each having the same name as the type name, to convert between various numeric formats. This conversion may result in a loss of precision or overflow. Consider the case when there is no loss of precision — converting a 32-bit float value to a 64-bit one:

```
> System.Single.MaxValue;;
val it : float32 = 3.40282347e+38f
> float System.Single.MaxValue;;
val it : float = 3.402823466e+38
>
```

Underflow is unchecked:

```
> sbyte -129;;
val it : sbyte = 127
```

And so is overflowing:

```
> int16 System.Int32.MaxValue;;
val it : int16 = -1s
```

These conversion functions have alternatives in the Microsoft.FSharp.Core.Operators.Checked module that raise an exception if there is an over or underflow in the conversion:

```
> Microsoft.FSharp.Core.Operators.Checked.int16 System.Int32.MinValue;;
System.OverflowException: Arithmetic operation resulted in an overflow.
at <StartupCode$FSI_0070>.$FSI_0070.main@()
Stopped due to error
```

Numeric literals can also be converted to other numeric types using the System.Convert class provided in the .NET framework. Note, however, that this conversion may fail in certain cases as documented for the various members of this class.

## Values and F# Types

Fundamentally, every value in your F# code will be compiled to .NET objects, making it easy to interoperate F# code with other .NET languages. However, the following are some of the multiple forms of types in the language that you should be aware of, and it is important to understand how these types will appear from a non-F# project:

- Tuples
- Discriminated unions (algebraic data types)
- Options
- Records
- Lists
- Arrays

## Class Types, Objects, and Object Expressions

You define class types by defining various *members* for them. Members can be *properties* or *methods*, similar to other .NET languages. Consider the following definition:

```
type Car(name: string, year: int) =
    member this.Name = name
    member this.Year = year
```

This defines a new class type called `Car` that has one constructor taking two arguments, and exposes those via two properties. Properties behave like method calls, except that they don't take arguments. This means that calling the same property multiple times will evaluate the body of the property every time. This is important to remember if you have state manipulation (for example, logging) in your property definitions. Also, note that all members are assumed to be public unless you otherwise specify by prefixing them with the appropriate access modifier.

```
member internal this.Year = year
```

## Inheritance

You can inherit from an existing type by adding the `inherit` clause. If you need to access the base instance, you can use the `base` keyword.

```
type BMW(model: string, year: int) =
    inherit Car("BMW", year)
    member this.Model = model
```

Inheritance is a less frequently used concept in F# programming. One of the many reasons is that inheritance is not a composable abstraction because it makes objects more complex and only conceivable up to a certain level, whereas functional programming aims to use simple (but powerful) composable building blocks such as higher-order functions.

## Interfaces

An alternative to implementation inheritance is using interfaces to define traits that can be supported without having to share a common object ancestry. Interfaces are abstract types, in the sense that they contain a “skeleton” or signature of a class type:

```
type ICar =
    abstract Name : string
    abstract Year : int
```

Note that interfaces can only describe instance member requirements, without having to name the instance itself in the signature. Also, they can't contain constructors or take arguments. Interfaces can also be inherited to create a *hierarchy of interface types*:

```
type ICarModel =
    inherit ICar
    abstract Model : string
```
