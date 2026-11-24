# Body_5—ZERO_MORE general case

Given the pattern ((“ZERO_MORE”, ch) : regret, (lfront : lrest)), there are two successful matching possibilities: either to zero occurrences of ch or to the first of one or more occurrences of ch (which requires further processing to determine how many more occurrences of ch exist). The “shortest possible” match strategy first assumes a match to zero occurrences of ch and has the inductive hypothesis that (startswith (regrest, lfront : lrest)) will operate correctly. If the recursion evaluates to True then the entire search evaluates to True. Otherwise, the strategy is to “backtrack” to consider the possibility of a single occurrence match. This search will be successful if ch matches lfront and also if all of the current regular expression matches the rest of the search line.12

```
startswith (regrest, (lfront : lrest))
\/
((ch = lfront) & startswith ((“ZERO_MORE”,ch) : regret, lrest))
```

It is interesting to observe that if \/ did not delay the evaluation of its second argument then the function would evaluate all possible matches for the regular expression to the searched list. By contrast, any actual evaluation is limited to a sequential search from the shortest to the longest, stopping when an overall match is found.

# Body_5 at work

The following shows the code for Body_5 at work on two exemplary cases:

+   1. A successful match of the regular expression "A*A" against the input line "AAB" which demonstrates the shortest possible match strategy.
+   2. A successful match of the regular expression "A*B" against the input line "AAB" which demonstrates the backtracking mechanism.

For clarity, the hand evaluation is shown using the “raw” regular expression and searched-line strings rather than their tokenized list versions.

# 1. Shortest match strategy

```
grep ("A*A", "AAB")
==> startswith ("A*A", "AAB") || i.e. Pattern_5
==> startswith ("A", "AAB") || i.e. Pattern_4
==> True
```