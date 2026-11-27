```
but Coq doesn't always choose nice variable names. We can rename entries in the context with
the rename tactic: rename a into a1 will change a to a1 in the current goal and context.)

remember (fold_constants_aexp a1) as a1' eqn:Heqa1'.
remember (fold_constants_aexp a2) as a2' eqn:Heqa2'.
replace (aeval st a1) with (aeval st a1') by
  (subst a1'; rewrite <- fold_constants_aexp_sound; reflexivity).
replace (aeval st a2) with (aeval st a2') by
  (subst a2'; rewrite <- fold_constants_aexp_sound; reflexivity).
destruct a1'; destruct a2'; try reflexivity.

(* The only interesting case is when both a1 and a2
   become constants after folding *)
simpl. destruct (n =? n0); reflexivity.

- (* Ble *)
(* FILL IN HERE *) admit.

- (* BNot *)
simpl. remember (fold_constants_bexp b) as b' eqn:Heqb'.
rewrite IHb.
destruct b'; reflexivity.

- (* BAnd *)
simpl.
remember (fold_constants_bexp b1) as b1' eqn:Heqb1'.
remember (fold_constants_bexp b2) as b2' eqn:Heqb2'.
rewrite IHb1. rewrite IHb2.
destruct b1'; destruct b2'; reflexivity.

(* FILL IN HERE *) Admitted.
```

# Exercise: 3 stars, standard (fold_constants_com_sound)

Complete the WHILE case of the following proof.

```
Theorem fold_constants_com_sound :
  forall c,
  ctrans_sound fold_constants_com_sound c.
Proof.
  unfold ctrans_sound. intros c.
  induction c; simpl.
  - (* SKIP *) apply refl_cequiv.
    (* ::= *)
    apply CAss_congruence.
    apply fold_constants_aexp_sound.
  - (* ; *)
    apply CSeq_congruence; assumption.
  - (* TEST *)
    assert (equiv b (fold_constants_bexp b)). {
      apply fold_constants_bexp_sound. }
    destruct (fold_constants_bexp b) eqn:Heqb;
    try (apply CIf_congruence; assumption).
    (* (If the optimization doesn't eliminate the if, then the
       result is easy to prove from the IH and
       fold_constants_bexp_sound.) *)
    + (* b always true *)
      apply trans_cequiv with c1; try assumption.
      apply TEST_true; assumption.
```