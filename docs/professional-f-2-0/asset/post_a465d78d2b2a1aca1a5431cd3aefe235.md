
Consider this function which simply returns the minimum of two arguments:

```
> let min arg1 arg2 = if arg1 < arg2 then arg1 else arg2;;
```

```
val min : 'a -> 'a -> 'a when 'a : comparison
```

Here the type inference engine saw that arg1 and arg2 were compared with the less-than operator inside of the min function and so inferred that the arguments to min must have the same restrictions as the arguments to less-than. That is, they both must be the same type and have the comparison constraint. The less-than operator could just as well be another function. In that case the argument types would be inferred based on the signature of that other function.

There are a few important caveats to this. The first is that numerical operators are resolved to int if not observed being used in another context. For example, if you define a simple add function without any context you might expect it to generalize to all of the potential inputs of the plus operator. This is not the case; instead it will take and return integers by default.

```
> let add a b = a + b;;
```

```
val add : int -> int -> int
```

If you give the compiler an external context for this function, it will resolve the arguments in terms of that context.

```
> let add a b = a + b
add 2.0 3.0;;
```

```
val add : float -> float -> float
```

However, as the function signature has now been solidified to take two floats and returns another, if you now attempt to use this function with the int type, it will fail.

```
> add 2 3;;
add 2 3;;
^^^^^
C:\Users\Rick\AppData\Local\Temp\stdin(6,5): error FS0001: This expression
was expected to have type
float
but here has type
int
```

Of course, this is less than ideal. Why should you need to write a specific version of our add function for each basic data type? Thankfully, you don't. There is a solution to this problem: the inline keyword and statically resolved type parameters.

## The inline Keyword

Much like in other languages supporting this keyword, when a function is defined with inline the resulting function is injected directly into the locations from which it is called at compile-time. In older languages this was done for the sake of execution speed. In a tight loop, function calls can have significant overhead.

However, with modern processors this has become much less of an issue. These days our processors are often sitting idle, starved for information. The cost of a function call is usually a small drop in the overall bucket. Also, modern compilers are much better at optimization and will often do automatic inlining when appropriate. For these reasons the C# and VB.NET languages opted to not include this feature.

In F#, inline is mainly used for its effect on type inference. An inlined function supports much more robust type inference as it is not bound to the rules of the CLR as tightly. It can infer arguments in terms of statically resolved type parameters.

So, whereas in the previous section we saw that our add function was being automatically restricted to only accept a single type of input parameter, if we define the same function as inline it can now accept either.

```
> let inline add a b = a + b;;

val inline add :
   ^a -> ^b -> ^c
   when (^a or ^b) : (static member ( + ) : ^a * ^b -> ^c)

> add 2.0 3.0;;
val it : float = 5.0

> add 2 3;;
val it : int = 5
```

In this case the compiler is generalizing on the plus operator even though it is not generic. As long as the passed arguments support a plus operator that takes the other type, it will resolve correctly. The only caveat is that this type of inference can only happen at compile-time. Functions defined as inline will not be usable from other .NET languages.

## Type Annotations

It is sometimes necessary to explicitly describe your type parameters in F#. Most often type inference works incorrectly due to a bug elsewhere in your program. However, occasionally the compiler cannot determine the type of your parameter for you or will infer a type you don't expect. Whatever the case may be, understanding type annotations is essential to writing F# effectively.

Basic type annotation syntax is simple; you just wrap the argument in parentheses, add a colon after the argument name and express the type after it.

```
> let plusOne (x: int) = x + 1;;
```

```
val plusOne : int -> int
```

In this example we are annotating x but the return type is still inferred. To annotate the return type, place a colon after the argument list and follow it with the to-be-returned type.

```
> let plusOne x : int = x + 1;;
```

```
val plusOne : int -> int
```

The return type, as well as each argument, may or may not be annotated individually.

```
> let plus x (y: double) = x + y;;
```

```
val plus : double -> double -> double
```

It is often necessary to only annotate one argument to ensure type inference works correctly or to find that pesky bug causing your program to fail compilation. It ends up working quite a lot like dominos. When one type is correctly identified, many others fall into place as well. Once the types around it are resolved, incorrect code will stand out like a sore thumb.

## Generics and Type Constraints

F#'s type system isn't limited to just basic types. It supports the full range of generics and type constraints as other .NET languages. In fact, its type system can infer most of these automatically.

For example if you were to write a function that compares two arguments with the `equals` operator, the arguments automatically generalize to a generic type with the `equality` comparison constraint.

```
> let areEqual arg1 arg2 =
    arg1 = arg2;;

val areEqual : 'a -> 'a -> bool when 'a : equality
```

However, it is also possible to explicitly mandate these constraints when making type annotations. This can be done through application of the `when` keyword.

```
> let areEqual<'a when 'a : equality> (arg1: 'a) (arg2: 'a) =
    arg1 = arg2;;

val areEqual : 'a -> 'a -> bool when 'a : equality
```

In some cases you may want to have multiple constraints on a type. To do this, separate each constraint with the `and` keyword.

```
> let isNull<'a when 'a : equality and 'a : null> (arg: 'a) =
    arg = null;;

val isNull : 'a -> bool when 'a : equality and 'a : null
```

A list of commonly used generic type constraints follows.

| CONSTRAINT | EXAMPLE |
| :--- | :--- |
| Type (or Parent) | <'a when 'a : Object> |
| Nullable | <'a when 'a : null> |
| New() | <'a when 'a : ( new: unit -> 'a )> |
| Value Type | <'a when 'a : struct> |
| Reference Type | <'a when 'a : not struct> |
| Comparison | <'a when 'a : comparison> |
| Equality | <'a when 'a : equality> |

## Statically Resolved Type Parameters

As mentioned in the previous section on the `inline` keyword, F# also supports a much richer set of compile-time-only type constraints. To use them you must trade in generic type parameters for something called statically resolved type parameters. Parameters defined in this way are only available to `F#` functions marked as `inline`.

One particularly useful example is the member restriction type constraint. This constraint allows you to generalize a type on methods, properties, and even operators.

```
type PresentFromTheGods (isGood) =
    member x.IsGood : bool = isGood

let inline IsItGood< ^a when ^a : (member IsGood : bool) > (container: ^a) =
    let isgood = (^a : (member IsGood : bool ) container)
    isgood
```

In this example the `IsItGood` function may take any object that has a gettable `IsGood` property that returns a `bool`. When passed an argument of a type defined by the member restriction statically resolved type parameter, some special syntax must be used to extract the value of that member. Here the value of the container's `IsGood` member is extracted into the `isgood` variable and then returned.

```
> IsItGood (new PresentFromTheGods(true));;
val it : bool = true
```

At compile time inline code will be generated in place of the function call. This allows for shared code that is fast and has liberal constraints.

However, as you can see from this example, statically resolved type parameters have syntax that is quite esoteric. In most cases it's best to stick with a combination of inline inference and CLR supported type constraints. This way, you can be sure that they will hold at runtime and that your functions will be available when calling F# assemblies from other languages.

## PARTIAL APPLICATION

In this example only one of add's two arguments is passed in. After the value 1 is applied, the `x` argument is fixed to 1. The result of this is a new function which adds one to any integer passed in.

Partial application is the passing in of only some arguments to a function. This allows the arguments to be stored within the function and passed around implicitly with it. The remaining arguments can be then applied later when they are available or when you want the function to be executed.

```
> let add x y = x + y
let addOne = add 1;;

val add : int -> int -> int
val addOne : (int -> int)

> addOne 5;;
val it : int = 6
```
