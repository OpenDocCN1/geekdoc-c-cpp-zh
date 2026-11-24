wp(t := x, wp(x := y, wp(y := t := x, y = X))) =
wp(t := x, wp(x := y, t = X)) = wp(t := x, t = x) = (x = X)

by the rule of substitution for assignments. Thus,

wp(t := x; x := y; y := t, x = Y and y = X) = (y = Y and x = X)

The second step is to show that P -> wp(C,Q). But in this case P actually equals the weakest precondition, since P = (x = X and y = Y). Since P = wp(C,Q), clearly also P -> wp(C,Q). The proof of correctness is complete.

# 2. We claim that the following program is correct:

```
{n > 0}
i := n;
sum := 0;
while i do
  sum := sum + i;
  i := i - 1
od
{sum = 1 + 2 + ... + n}
```

The problem now is that our semantics for while-statements are too difficult to use to prove correctness. To show that a while-statement is correct, we really do not need to derive completely its weakest precondition wp(while ... , Q), but only an approximation, that is, some assertion W such that W -> wp(while ... , Q). Then if we can show that P -> W, we have also shown the correctness of {P} while ... {Q}, since P -> W and W -> wp(while ... , Q) imply that P -> wp(while ... , Q).

We do this in the following way. Given the loop while E do L od, suppose we find an assertion W such that the following three conditions are true:

+   (a) W and (E > 0) -> wp(L,W)
+   (b) W and (E <= 0) -> Q
+   (c) P -> W

Then if we know that the loop while E do L od terminates, we must have W -> wp(while E do L od, Q). This is because every time the loop executes, W continues to be true, by condition (a), and when the loop terminates, condition (b) says Q must be true. Finally, condition (c) implies that W is the required approximation for wp(while ... , Q).

An assertion W satisfying condition (a) is said to be a loop invariant for the loop while E do L od, since a repetition of the loop leaves W true. In general, loops have many invariants W, and to prove the correctness of a loop, it sometimes takes a little skill to find an appropriate W, namely, one that also satisfies conditions (b) and (c).

In the case of our example program, however, a loop invariant is not too difficult to find:

W = (sum = (i + 1) + ... + n and i >= 0)