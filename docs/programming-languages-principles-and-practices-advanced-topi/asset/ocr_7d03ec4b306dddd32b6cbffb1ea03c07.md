12.35 The text mentions that in the presence of nondeterminism it is not true that wp(C,P or Q) = wp(C,P) or wp(C,Q). Let C be the following guarded if, in which either statement might be executed:

```
if
    true => x := x + 1
    true => x := x - 1
fi
```

+   12.36 Show that wp(C, (x > 0) or (x < 0)) is not equal to wp(C, x > 0) or wp(C, x < 0).

+   12.37 The rule for reducing parentheses in operational semantics was written as the axiom "( V ' ) => V, where V stands for a numeric value. Why is it wrong to write the more general rule "( E ' ) => E, where E can be any expression?

+   12.38 In Section 12.2 we wrote three reduction rules for if statements, but only two for while-statements.
+   (a) Rewrite the rules for if-statements as only two rules.
+   (b) Can one write three rules for the while-statement? Why?

+   12.39 Using the skip statement (Exercise 12.18), write a single reduction rule for the operational semantics of the while statement.

+   12.40 Is it possible to express the evaluation order of expressions in denotational semantics? Explain.

+   12.41 In operational semantics, an environment must be given before an abstract machine can perform any reductions. Thus, one (extremely abstract) view of operational semantics is as a function Φ: Program × Environment → Environment. In this sense, denotational semantics can be viewed as a Curried version (see Section 12.4.3) of operational semantics. Explain what is meant by this statement.

+   12.42 Complete the Prolog program sketched in Section 12.2.5 implementing the operational semantics for expressions in the sample language.

+   12.43 Extend the Prolog program of the previous exercise to include the full sample language.

+   12.44 Complete the Haskell program sketched in Section 12.3.7 implementing the operational semantics for expressions in the sample language.

+   12.45 Extend the Haskell program of the previous exercise to include the full sample language.

# Notes and References

Formal semantic methods are studied in greater depth in Winskel [1993], Reynolds [1998], Gunter [1992], and Mitchell [1996]. A different operational method is the Vienna definition language, which is surveyed in Wegner [1972]. An outgrowth of VDL is the Vienna development method, or VDM, which is denotational in approach. A description of this method appears in Harry [1997], which includes a description of a related method, called Z.