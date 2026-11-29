```
let PrintString = function
  | Empty ->
    printfn "empty or whitespace*"
  | Null ->
    printfn "null"
  | Int i ->
    printfn "number:%d" i
  | Float f ->
    printfn "float:%f" f
  | String s ->
    printfn "other string:%s" s
```

Often, though, the difference between the various value “groups” is not so clear-cut, and you can either not categorize the entire value space at once (because you may not know about all the possible cases), or you don’t care to.

Consider the following partial active patterns, reusing the functions you defined earlier:

```
let (|Integer|_|) = tryParseInt
let (|Float|_|) = tryParseFloat
```

Here, the key difference from the previous complete active patterns is that there is only one case, with the “partial” nature being reflected in the “catch-all” wildcard case — and you will get a compiler error if you try to define a partial active pattern with more than one. This was a deliberate choice from the language designers, and you can think of partial active patterns as a means to define “traits” or “characterizations” that only apply to a particular set of values in the input type (and, for these, the partial active pattern recognizer returns a Some option value), leaving every other value “unmatched” (for those returning None).

In this example, tryParseInt and tryParseFloat have the following signature:

```
val tryParseInt : (string -> int option)
val tryParseFloat : (string -> float option)
```

Essentially, both take a string and return an option value of the appropriate type. Thus, you can use them as partial active patterns. Note how you can simply bind these functions to the partial active patterns without having to explicitly name the input parameter (the value to match against), making it obvious that these functions behave exactly like partial active patterns.

As you would expect, when matching with partial active patterns you always need a “catch-all” case:

```
match GetSomeNumber() with
| Integer i ->
  printfn "Is an integer:%d" i
| Float f ->
  printfn "Is a float:%f" f
| _ ->
  printfn "Unknown"
```

Finally, it is important to understand that you can apply both partial and complete active patterns in the same match expression, but the compiler will warn you if not all complete active pattern cases are covered. While normally an active pattern is executed only once for a given match expression,