language for programmatically defining special-purpose tactics. It looks through the current proof state for a hypothesis H (the first match) of type Prop (the second match) such that performing inversion on H (followed by a recursive invocation of the same tactic, if its argument n is greater than one) completely solves the current goal. If no such hypothesis exists, it fails.

We will usually want to call solve_by_inverts with argument 1 (especially as larger arguments can lead to very slow proof checking), so we define solve_by_invert as a shorthand for this case.

```
Ltac solve_by_invert :=
  solve_by_inverts 1.
```

Let's see how a proof of the previous theorem can be simplified using this tactic...

```
Module SimpleArith3.
Import SimpleArith1.

Theorem step_deterministic_alt: deterministic step.
Proof.
intros x y1 y2 Hy1 Hy2.
generalize dependent y2.
induction Hy1; intros y2 Hy2;
  inversion Hy2; subst; try solve_by_invert.
- (* ST_PlusConstConst *) reflexivity.
- (* ST_Plus1 *)
  apply IHHy1 in H2. rewrite H2. reflexivity.
- (* ST_Plus2 *)
  apply IHHy1 in H2. rewrite H2. reflexivity.
Qed.

End SimpleArith3.
```

# Values

Next, it will be useful to slightly reformulate the definition of single-step reduction by stating it in terms of “values.”

It can be useful to think of the --> relation as defining an abstract machine:

+   - At any moment, the state of the machine is a term.
+   - A step of the machine is an atomic unit of computation — here, a single "add" operation.
+   - The halting states of the machine are ones where there is no more computation to be done.

We can then execute a term t as follows:

+   - Take t as the starting state of the machine.
+   - Repeatedly use the --> relation to find a sequence of machine states, starting with t, where each state steps to the next.
+   - When no more reduction is possible, "read out" the final state of the machine as the result