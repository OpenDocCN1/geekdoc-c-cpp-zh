```
like asserts_rewrite. For example: *)
intros n m.
admit_rewrite ( a, a + 0 = a).
reflexivity.
Admitted.
```

The tactic admit_goal adds the current goal as hypothesis. This cheat is useful to set up the structure of a proof by induction without having to worry about the induction hypothesis being applied only to smaller arguments. Using skip_goal, one can construct a proof in two steps: first, check that the main arguments go through without waisting time on fixing the details of the induction hypotheses; then, focus on fixing the invokations of the induction hypothesis.

```
Theorem ceval_deterministic: c st st1 st2,
  st =[ c ] st1 ->
  st =[ c ] st2 ->
  st1 = st2.
Proof.
(* The tactic admit_goal creates an hypothesis called IH
   asserting that the statment of ceval_deterministic is true. *)
admit_goal.
(* Of course, if we call assumption here, then the goal is solved
   right away, but the point is to do the proof and use IH
   only at the places where we need an induction hypothesis. *)
introv E1 E2. gen st2.
(induction E1); introv E2; inverts E2 as.
- (* E_Skip *) reflexivity.
- (* E_Ass *) *)
  subst n.
  reflexivity.
- (* E_Seq *)
  intros st3 Red1 Red2.
  assert (st' = st3) as EQ1.
  { (* Proof of assertion *) ...
    subst st3.
    (* was: apply IHE1_2. assumption.] *)
    (* new: *) eapply IH. eapply E1_2. apply Red2.
  (* The other cases are similar. *)
Abort.
End SkipExample.
```

# The Tactic sort

```
Module SortExamples.
  Import Imp.
```

The tactic sort reorganizes the proof context by placing all the variables at the top and all the hypotheses at the bottom, thereby making the proof context more readable.

```
Theorem ceval_deterministic: c st st st ,
```