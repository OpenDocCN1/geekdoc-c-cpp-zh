```
let message = match p.FirstName with
    | Rachel -> "Howdy, Rachel!"
    | _ -> "Howdy, whoever you are!"
System.Console.WriteLine("We got (0)", message)
```

Now the warning goes away, and the pattern-match behaves as expected.

> Notice that in order for the language to recognize the Literal as an actual literal, it must be uppercased; leaving the Literal identifier written as "rachel" will still fire the warning.

# Tuple Patterns

Technically, we've already seen tuple matching; in the constant patterns section, we showed the following:

![](bbox=[0.09, 0.42, 0.18, 0.48])

```
let x = (new System.Random()).Next(2)
let y = (new System.Random()).Next(2)
let quadrant = match x, y with
    | 0, 0 -> "(0,0)"
    | 0, 1 -> "(0,1)"
    | 0, 2 -> "(0,2)"
    | 1, 0 -> "(1,0)"
    | 1, 1 -> "(1,1)"
    | 1, 2 -> "(1,2)"
    | 2, 0 -> "(2,0)"
    | 2, 1 -> "(2,1)"
    | 2, 2 -> "(2,2)"
System.Console.WriteLine("We got (0)", message)
```

Code snippet PatternMatching.fs

What we didn't say at the time is that the F# language considers the x, y pair to be a tuple. F# allows tuples to be used both in the match value and the criteria, as the preceding code demonstrates. Tuple-based pattern-matching combined with named patterns is one of the most common ways to extract the values out of a tuple:

```
let t = ("Aaron", "Bricksom", 35)
let message = match t with
    | (first, last, age) ->
        "Howdy, " + first + " " + last +
        ", I'm glad to hear you're " +
        age.ToString() + "!"
System.Console.WriteLine("We got (0)", message)
```

Tuples and pattern-matching work well together, so much so that it should be assumed that wherever tuples are used, pattern-matching will be used to extract and manipulate the data from inside the tuple.