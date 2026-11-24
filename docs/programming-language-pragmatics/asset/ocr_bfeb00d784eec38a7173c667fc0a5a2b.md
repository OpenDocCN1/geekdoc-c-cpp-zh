# EXAMPLE 11.46
Run-time pattern matching

pattern and the value have the same type (i.e., could be unified), but the success of the match cannot be determined until run time. If 1 is of type int list, for example, then an attempt to “deconstruct” 1 into its head and tail may or may not succeed, depending on 1’s value:

```
let head :: rest = 1 in ...
```

If 1 is [], the attempted match will raise a Match_failure exception.

By default, the OCaml compiler will issue a compile-time warning for any pattern match whose options are not exhaustive—i.e., whose structure does not include all the possibilities inherent in the type of the candidate expression, and whose execution might therefore lead to a run-time exception. The compiler will also issue a warning if the pattern in a later arm of a multi-way match is completely covered by one in an earlier arm (implying that the latter will never be chosen).

A completely covered arm is probably an error, but harmless, in the sense that it will never result in a dynamic semantic error. Nonexhaustive cases may be intentional, if the programmer can predict that the pattern will always work at run time. The append function of Example 11.29 could have been written

# EXAMPLE 11.47
Coverage of patterns

```
let rec append l1 l2 =
if l1 = [] then l2
else let h::t = l1 in h :: append t l2;;
```

This version of the code is likely to elicit a warning: the compiler will fail to realize that the let construct in the else clause will be elaborated only if l1 is nonempty. (This example looks easy enough to figure out, but the general case is undecidable, and there is little point in providing special code to recognize easy cases.) Probably the best way to write the code is to use a two-way match instead of the if ... then ... else:

```
let rec append l1 l2 =
match l1 with
| [] -> l2
| h::t -> h :: append t l2;;
```

Unlike either of the previous versions, this allows the compiler to verify that the matching is exhaustive.

In imperative languages, subroutines that need to produce more than one value often do so via modification of reference or result parameters. Functional languages, which need to avoid such side effects, must instead arrange to return multiple values from a function. In OCaml, these are easily composed into, and extracted from, a tuple. Consider, for example, a statistics routine that returns the mean and standard deviation of the values in a list:

# EXAMPLE 11.48
Pattern matching against a tuple returned from a function