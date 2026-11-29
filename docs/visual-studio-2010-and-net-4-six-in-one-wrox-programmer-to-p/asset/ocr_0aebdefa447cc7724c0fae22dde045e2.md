Here is an example of extending `System.Int32` with a new static member to check a number for primeness, reusing the `IsPrime` function you defined earlier:

```
type System.Int32 with
    static member IsPrime n = IsPrime n
```

You define type augmentations the same way you would add members to any of your types. The only difference is that the type being augmented is followed with the `with` keyword.

You should add type augmentations to a separate module that you can open whenever the augmentations are needed.

# Computation Expressions

Computation expressions (or F# workflows) are an important part of F# programming, and they underpin many useful formalisms such as sequence expressions, or asynchronous computations. Computation expressions are the F# way to express what's called *monads*, a term that originates from advanced mathematics, used for representing computations as a chain of operations. Monads are used extensively in various functional programming languages, most notably in Haskell.

The general syntax for computation expressions is strikingly simple:

```
builder { computation-expression }
```

Here, `builder` is any computation expression builder object, a special object that implements certain well-defined members that the various constructs in `computation-expression` are de-sugared into by the compiler. Table 25-12 summarizes the constructs, giving a subset of the F# language and some enhancements such as `let!` and `use!`, that you can use in computation expressions.

# TABLE 25-12: Constructs in Computation Expressions

| CONSTRUCT | UNDERLYING REPRESENTATION |
| :--- | :--- |
| `()` | `b.Zero()` |
| `let pat = expr in cexpr` | `b.Let(expr, (fun pat -> [cexpr]))` |
| `let! pat = expr in cexpr` | `b.Bind(expr, (fun pat -> [cexpr]))` |
| `use pat = expr in cexpr` | `b.Using(expr, (fun pat -> [cexpr]))` |
| `use! pat = expr in cexpr` | `b.Bind(expr, (fun x -> b.Using(x, (fun pat -> [cexpr]))))` |
| `do expr in cexpr` | `b.Let(expr, (fun () -> [cexpr]))` |
| `do! expr in cexpr` | `b.Bind(expr, (fun () -> [cexpr]))` |
| `if expr then cexpr` | `if expr then [cexpr] else b.Zero()` |
| `if expr then cexpr1 else cexpr2` | `If expr then [cexpr1] else [cexpr2]` |