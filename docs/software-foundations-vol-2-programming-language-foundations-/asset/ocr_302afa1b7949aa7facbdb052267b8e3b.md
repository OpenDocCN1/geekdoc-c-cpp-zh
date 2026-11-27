# Equiv: Program Equivalence

```
cequiv
(SKIP;; c)
c.
Proof.
(* WORKED IN CLASS *)
intros c st st'.
split; intros H.
- (* -> *)
inversion H; subst.
inversion H2; subst.
assumption.
- (* <- *)
apply E_Seq with st.
apply E_Skip.
assumption.
Qed.
```

# Exercise: 2 stars, standard (skip_right)

Prove that adding a SKIP after a command results in an equivalent program

```
Theorem skip_right : c,
cequiv
(c ;; SKIP)
c.
Proof.
(* FILL IN HERE *) Admitted.
```

Similarly, here is a simple transformation that optimizes TEST commands:

```
Theorem TEST_true_simple : c1 c2,
cequiv
(TEST true THEN c1 ELSE c2 FI)
c1.
```

Of course, no (human) programmer would write a conditional whose guard is literally true. But they might write one whose guard is equivalent to true: Theorem: If b is equivalent to BTrue, then TEST b THEN c1 ELSE c2 FI is equivalent to c1.

# Proof:

+   - (-) We must show, for all st and st', that if st = [ TEST b THEN c1 ELSE c2 FI ] st' then st = [ c1 ] st'.
+   - Proceed by cases on the rules that could possibly have been used to show st = [ TEST b THEN c1 ELSE c2 FI ] st', namely E_IfTrue and E_IfFalse.
+   - o Suppose the final rule in the derivation of st = [ TEST b THEN c1 ELSE c2 FI ] st' was E_IfTrue. We then have, by the premises of E_IfTrue, that st = [ c1 ] st'. This is exactly what we set out to prove.