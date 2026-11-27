```
1 1 1 1
split; intros Hce.
- (* -> *)
remember (WHILE b1 DO c1 END)%imp as cwhile
eqn:Heqwhile.
induction Hce; inversion Heqcwhile; subst.
+ (* E_WhileFalse *)
apply E_WhileFalse. rewrite <- Hble. apply H.
+ (* E_WhileTrue *)
apply E_WhileTrue with (st' := st').
* (* show loop runs *) rewrite <- Hble. apply H.
* (* body execution *)
apply (Hce st st'). apply Hce1.
* (* subsequent loop execution *)
apply IHHe2. reflexivity.
- (* <-> *)
remember (WHILE b1' DO c1' END)%imp as c'while
eqn:Heqc'while.
induction Hce; inversion Heqc'while; subst.
+ (* E_WhileFalse *)
apply E_WhileFalse. rewrite <- Hble. apply H.
+ (* E_WhileTrue *)
apply E_WhileTrue with (st' := st').
* (* show loop runs *) rewrite <- Hble. apply H.
* (* body execution *)
apply (Hce st st'). apply Hce1.
* (* subsequent loop execution *)
apply IHHe2. reflexivity. Qed.
```

# Exercise: 3 stars, standard, optional (CSeq_congruence)

```
Theorem CSeq_congruence : c1 c1' c2 c2',
cequiv c1 c1' -> cequiv c2 c2' ->
cequiv (c1;;c2) (c1';;c2').
```

# Exercise: 3 stars, standard (CIf congruence)

```
Theorem CIf_congruence : b b' c1 c1' c2 c2',
bequiv b b' -> cequiv c1 c1' -> cequiv c2 c2' ->
cequiv (TEST b THEN c1 ELSE c2 FI)
(TEST b' THEN c1' ELSE c2' FI).
Proof.
(* FILL IN HERE *) Admitted.
```

For example, here are two equivalent programs and a proof of their equivalence...

```
Example congruence_example:
cequiv
(* Program 1: *)
```