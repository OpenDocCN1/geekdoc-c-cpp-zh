# 2. Backtracking mechanism

```
grep ("A*B", "AAB")
==> startswith ("A*B", "AAB")   || i.e. Pattern_5
==> startswith ("B", "AAB")     || i.e. Pattern_4
==> False
\/
(
"A" == "A"
&
startswith ("A*B", "AB")        || i.e. Pattern_5
==> startswith ("B", "AB")      || i.e. Pattern_4
==> False
\/
(
"A" == "A"
&
startswith ("A*B", "B")         || i.e. Pattern_5
==> startswith ("B", "B")       || i.e. Pattern_4
==> True
)
==> True
)
==> True
```

# Body_3—ZERO_MORE at end of line

This leaves the case for Body_3, which can be considered as a successful zero-occurrence match. One of the parameters of recursion has reached termination (or was [] to start with), but the other still needs further processing to handle regular expressions of the form A*B* (which can successfully match an empty search list). The inductive hypothesis is the same as for Body_5: the inductive step is therefore to recurse using the rest of the regular expression—the evaluation will either converge towards an empty regular expression and succeed or a ONCE match-type will be found in the regular expression and the overall search will fail. The code is:

```
startswith (("ZERO_MORE", ch) : regres, [])
= startswith (regres, [])
```