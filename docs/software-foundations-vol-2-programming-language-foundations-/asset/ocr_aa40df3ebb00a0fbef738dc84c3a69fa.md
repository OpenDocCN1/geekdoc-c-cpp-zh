Proof sketch: We must show that if x steps to both y1 and y2, then y1 and y2 are equal.

Consider the final rules used in the derivations of step x y1 and step x y2.

+   - If both are ST_PlusConstConst, the result is immediate.
+   - It cannot happen that one is ST_PlusConstConst and the other is ST_Plus1 or ST_Plus2, since this would imply that x has the form P t1 t2 where both t1 and t2 are constants (by ST_PlusConstConst) and one of t1 or t2 has the form P _.
+   - Similarly, it cannot happen that one is ST_Plus1 and the other is ST_Plus2, since this would imply that x has the form P t1 t2 where t1 both has the form P t11 t12 and is a value (hence x has the form C n).
+   - The cases when both derivations end with ST_Plus1 or ST_Plus2 follow by the induction hypothesis.

Most of this proof is the same as the one above. But to get maximum benefit from the exercise you should try to write your formal version from scratch and just use the earlier one if you get stuck.

```
Theorem step_deterministic :
deterministic step.
Proof.
(* FILL IN HERE *) Admitted.
```

# Strong Progress and Normal Forms

The definition of single-step reduction for our toy language is fairly simple, but for a larger language it would be easy to forget one of the rules and accidentally create a situation where some term cannot take a step even though it has not been completely reduced to a value. The following theorem shows that we did not, in fact, make such a mistake here.

> Theorem (Strong Progress): If t is a term, then either t is a value or else there exists a term t' such that t --> t'.

Proof: By induction on t.

+   - Suppose t = C n. Then t is a value.
+   - Suppose t = P t1 t2, where (by the IH) t1 either is a value or can step to some t1', and where t2 is either a value or can step to some t2'. We must show P t1 t2 is either a value or steps to some t'.
+     - If t1 and t2 are both values, then t can take a step, by ST_PlusConstConst.
+     - If t1 is a value and t2 can take a step, then so can t, by ST_Plus2.
+     - If t1 can take a step, then so can t, by ST_Plus1.

Or, formally: