# Exercise: 1 star, standard, optional (test_multistep_3)

```
Lemma test_multistep_3:
  P (C 0) (C 3)
-->*
  P (C 0) (C 3).
Proof.
(* FILL IN HERE *) Admitted.
```

# Exercise: 2 stars, standard (test_multistep_4)

```
Lemma test_multistep_4:
  P
  (C 0)
  ((P (C 2)
  (P (C 0) (C 3))))
-->*
  P
  (C 0)
  (C (2 + (0 + 3))).
Proof.
(* FILL IN HERE *) Admitted.
```

# Normal Forms Again

If t reduces to t' in zero or more steps and t' is a normal form, we say that "t' is a normal form of t."

```
Definition step_normal_form := normal_form step.
Definition normal_form_of (t t' : tm) :=
  (t -->* t' step_normal_form t').
```

We have already seen that, for our language, single-step reduction is deterministic — i.e., a given term can take a single step in at most one way. It follows from this that, if t can reach a normal form, then this normal form is unique. In other words, we can actually pronounce normal_form t t' as "t' is the normal form of t."

# Exercise: 3 stars, standard, optional (normal_forms_unique)

```
Theorem normal_forms_unique:
  deterministic normal_form_of.
Proof.
(* We recommend using this initial setup as-is! *)
unfold deterministic. unfold normal_form_of.
intros x Y1 Y2 P1 P2.
inversion P1 as [P11 P12]; clear P1.
```