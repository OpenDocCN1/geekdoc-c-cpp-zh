# 5.5 Recursion principles

all solutions of X1 and Y1 in some model of BSP(A) are also solutions of X2 and Y2 and vice versa. In other words, the two recursive specifications specify precisely the same processes.

**Example 5.57 (Guardedness anomaly)** Consider again recursive specifications of Example 5.5.6. In order to obtain that all solutions of X1 and Y1 are also solutions of X2 and Y2 in some given model of BSP(A), it suffices to show that the recursive equations from E2 with the occurrences of X2 and Y2 replaced by X1 and Y1, respectively, are derivable from the process theory (BSP + E1)(A) (Theorem 5.3.4). This is easily achieved as follows:

```
(BSP + E1)(A) |- X1 = a.X1
```

and

```
(BSP + E1)(A) |- Y1 = a.X1 = X1.
```

Similarly, the fact that all solutions of X2 and Y2 are solutions of X1 and Y1, can be seen as follows:

```
(BSP + E2)(A) |- X2 = a.X2
```

and

```
(BSP + E2)(A) |- Y2 = X2 = a.X2.
```

But this means that X1 and Y1 determine unique processes if and only if X2 and Y2 determine unique processes, showing that the notion of guardedness introduced in Definition 5.5.5 (Guardedness, part 1) is not suitable for the intended purpose.

The reason for the anomaly observed in the above example is that the definition of guardedness is a purely syntactical one. It does not take into account that syntactically different process terms can be semantically equivalent. In the following definition, a notion of guardedness is defined that also includes E2 of the above example as a guarded recursive specification; the definition builds upon the notion "completely guarded" as defined in Definition 5.5.5 (Guardedness, part 1).

**Definition 5.5.8 (Guardedness, part 2)** Let s be a BSPrec(A)-term. Term s is guarded if and only if there exists a BSPrec(A)-term t that is completely guarded and derivably equal to s, i.e., BSPrec(A) |- s = t. A recursive specification E is guarded if only if it can be rewritten into a completely guarded recursive specification F, i.e., there exists a completely guarded recursive specification F with Vr(E) = Vr(F) and for all X = t ∈ F, (BSP + E)(A) |- X = t.