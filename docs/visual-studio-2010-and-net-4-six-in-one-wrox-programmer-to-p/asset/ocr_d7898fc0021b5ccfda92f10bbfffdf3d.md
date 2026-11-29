```
| UnOp (op, e) ->
    op (Eval env e)
| BinOp (op, e1, e2) ->
    op (Eval env e1) (Eval env e2)
```

You can play with the evaluator in F# Interactive a bit just to double-check that it works correctly:

```
> let env = ["*", 1.0] |> Map.of_list;;
val env : Map<string,float>

> Eval env num;;
val it : float = -0.5403023059
> Math.Cos (1.0 + Math.PI);;
val it : float = -0.5403023059
>
```

# Using Options

Option values are a generalization of the concept of “nullables” — that is, to represent a value of some type `T` is given or not. One key difference from the `Nullable<'T>` .NET type is that `F#` options can be used with any arbitrary type, and not just value types. As you may expect, options can be implemented as discriminated unions. In fact, this is how it’s done in the `F#` standard library:

```
type Option<'T> =
    | Some of 'T
    | None
```

You will also find a type alias (simply to define it as a lowercase type name) to this type in the standard library, and, in fact, this is the type you will be seeing in most `F#` code:

```
type 'T option = Option<'T>
```

Option values play an important role in making `F#` programming safe. One of the drawbacks of imperative languages is that they rely heavily on `null`s to represent that some computation can’t proceed, or that the result is undefined. In fact, there are plenty of examples of standard .NET library functions returning nulls in certain situations.

Consider the following `F#` function:

```
let FileExtension fname =
    if fname |> String.IsNullOrEmpty |> not then
        fname.LastIndexOf('.')
        |> function
        | n when n < 1 ->
            idx
        | idx ->
            |> fname.Substring
            |> Some
    else
    None
```