```
apply multi_refl.
Qed.
```

The proof repeatedly applies multi_step until the term reaches a normal form. Fortunately The sub-proofs for the intermediate steps are simple enough that auto, with appropriate hints, can solve them.

```
Hint Constructors step value.
Example step_example' :
(P (C 3) (P (C 3) (C 4)))
-->* (C 10).
Proof.
apply multi_step. auto. simpl.
apply multi_step. auto. simpl.
apply multi_refl.
Qed.
```

The following custom Tactic Notation definition captures this pattern. In addition, before each step, we print out the current goal, so that we can follow how the term is being reduced.

```
Tactic Notation "?xgoal" :=
match goal with ?x idtac x end.
```

```
Tactic Notation "normalize" :=
repeat (print_goal; apply multi_step ;
[(eauto 10; fail) | (instantiate; simpl)]);
apply multi_refl.
```

```
Example step_example'' :
(P (C 3) (P (C 3) (C 4)))
-->* (C 10).
Proof.
normalize.
(* The print_goal in the normalize tactic shows
a trace of how the expression reduced...
(P (C 3) (P (C 3) (C 4))) -->* C 10
(P (C 3) (C 7)) -->* C 10
(C 10 -->* C 10
*)
Qed.
```

The normalize tactic also provides a simple way to calculate the normal form of a term, by starting with a goal with an existentially bound variable.

```
Example step_example''' : e',
(P (C 3) (P (C 3) (C 4)))
-->* e'.
Proof.
apply ex_intro. normalize.
(* This time, the trace is:
(P (C 3) (P (C 3) (C 4))) -->* ?e')
(P (C 3) (C 7)) -->* ?e')
(C 10 -->* ?e')
where ?e' is the variable \`\`guessed'' by apply. *)
Qed.
```