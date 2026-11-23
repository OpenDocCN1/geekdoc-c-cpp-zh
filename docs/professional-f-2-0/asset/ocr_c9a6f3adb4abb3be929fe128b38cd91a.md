```
let (|Contains|) archStr (inStr : string) =
    inStr.Contains archStr
let isSafeHtml inputData =
    match inputData with
    | Contains "<script>" true -> false
    | Contains "<object>" true -> false
    | Contains "<embed>" true -> false
    | Contains "<applet>" true -> false
    | _ -> true
```

Viewed this way, it may not seem like the active pattern is saving much time or space, but the logical equivalent, when written out, would be a series of nested “if” or pattern-match statements, testing each possibility one-by-one before finally resolving to some result.

The parameters to the Contains pattern function don’t seem to match precisely against the use inside the pattern-match itself. This is because the first parameter (srchStr in the Contains() example) is coming from the match clause (<script>), and the second parameter (inStr) from the value being matched against (inputData). Regardless of the number of parameters to the active recognizer (the term the F# language uses for the Contains() function), the last parameter in the function definition is always the value being matched. The true at the end of the match clause is the actual test — if the Contains() call returns true, it matches against the value in the test (the literal “true”), and thus the match clause succeeds.

# Partial Case

The partial-case active pattern is, in many ways, a variant of the single-case active pattern, in that it allows for matches that may or may not always match successfully; in other words, it enables a “partitioning” of the input space into one or more possible variations. To understand what that means, let’s return to the previous input-validation scenario. Much of the input validation itself would be made easier if we could incorporate a regular expression into the mix — in other words, if we could “partition out” the input into either something that matched a given regex or not. To do so, we can write a partial-case active pattern — again using the “banana clips” notation — to define it:

```
let inputData = "This is some <script>alert()</script> data"
let (|Contains|_) pat inStr =
    let results =
        System.Text.RegularExpressions.Regex.Matches(inStr, pat))
    if results.Count > 0
    then Some [ for m in results -> m.Value ]
    else None
```

```
let matchStuff inputData =
    match inputData with
    | Contains "http://*/*" -> *Contains urls*
    | Contains "^[^@]+\\.[^@]+\\..*" -> *Contains emails*
    | Contains "<script>" -> *Found script*
    | Contains "<object>" -> *Found object*
    | _ -> Didn't find what we were looking for*
System.Console.WriteLine(matchStuff inputData)
```