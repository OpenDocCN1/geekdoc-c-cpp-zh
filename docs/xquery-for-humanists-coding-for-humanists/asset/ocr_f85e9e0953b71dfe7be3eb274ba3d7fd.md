Here's a practical example:

```
xquery version "3.1";
```

```
("PLEASE", "DO", "NOT", "SHOUT") ! fn:lower-case(.)
```

If you try out this example, you'll see that it produces a new sequence that is identical in every way to the original sequence, but with words in lower case, rather than upper case. In this expression, the period (.) represents the current item in the sequence, so we use it as the argument for the fn:lower-case() function.

| Item (.) | Result |
|---|---|
| "PLEASE" | "please" |
| "DO" | "do" |
| "NOT" | "not" |
| "SHOUT" | "shout" |

We can use the simple map operator to produce an equivalent program in XQuery to our half-dozen egg example above. Note how succinct the example below looks in comparison to our previous approach (which used the FLWOR expression).

```
(1 to 6) ! (. || " eggs")
```

There's a lot happening in this one line, so it might help to unpack it a little. This program generates a sequence from 1 to 6 and, for each number in that sequence, concatenates the string value of the number with the phrase " eggs". Here's how we might imagine an XQuery interpreter performing those steps:

+   - First, it resolves the sub-expression (1 to 6) into a sequence: (1, 2, 3, 4, 5, 6).
+   - Next, it applies the simple map operator, which substitutes the