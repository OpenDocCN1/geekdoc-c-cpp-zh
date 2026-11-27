+   If t is an application t_1 t_2, the result follows straightforwardly from the definition of substitution and the induction hypotheses.

+   The remaining cases are similar to the application case.

Technical note: This proof is a rare case where an induction on terms, rather than typing derivations, yields a simpler argument. The reason for this is that the assumption x :>Uj Gamma |- t T is not completely generic, in the sense that one of the "slots" in the typing relation — namely the context — is not just a variable, and this means that Coq's native induction tactic does not give us the induction hypothesis that we want. It is possible to work around this, but the needed generalization is a little tricky. The term t, on the other hand, is completely generic.

![](bbox=[0.16, 0.25, 0.18, 0.26])

# Main Theorem

We now have the tools we need to prove preservation: if a closed term t has type T and takes a step to t', then t' is also a closed term with type T. In other words, the small-step reduction relation preserves types.

```
Theorem preservation : t t' T,
empty |- t T ->
t --> t' ->
empty |- t' T.
```

Proof: By induction on the derivation of |- t T.

+   We can immediately rule out T_Var, T_Abs, T_Tru, and T_Fls as final rules in the derivation, since in each of these cases t cannot take a step.

+   If the last rule in the derivation is T_App, then t = t1 t2, and there are subderivations showing that |- t1 T11->T and |- t2 T11 plus two induction hypotheses: (1) t1 --> t1' implies |- t1' T11->T and (2) t2 --> t2' implies |- t2' T11. There are now three subcases to consider, one for each rule that could be used to show that t1 t2 takes a step to t'.

+   If t1 t2 takes a step by ST_App1, with t1 stepping to t1', then, by the first IH, t1' has the same type as t1 (|- t1 T11->T), and hence by T_App t1' t2 has type T.

+   The ST_App2 case is similar, using the second IH.

+   If t1 t2 takes a step by ST_AppAbs, then t1 = \x:T11.t12 and t1 t2 steps to [x:=t2]t12; the desired result now follows from the substitution lemma.

+   If the last rule in the derivation is T_Test, then t = test t1 then t2 else t3, with t1 Bool, t2 T, and t3 T, and with three induction hypotheses: (1) t1 --> t1' implies t1' Bool, (2) t2 --> t2' implies t2' T, and (3) t3 --> t3'