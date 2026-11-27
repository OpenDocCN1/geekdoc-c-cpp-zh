```
(x ::= x)
SKIP.
Proof.
intros.
split; intros intro H; inversion H; subst.
- (* -> *)
rewrite E_update_same.
apply E_Skip.
- (* <- *)
assert (Hx : st' = [ x ::= x ] (x !-> st' x ; st')).
{ apply E_Ass. reflexivity. }
rewrite E_update_same in Hx.
apply Hx.
Qed.
```

# Exercise: 2 stars, standard, recommended (assign_aequiv)

```
Theorem assign_aequiv : (x : string) e,
aequiv x e ->
cequiv SKIP (x ::= e).
Proof.
(* FILL IN HERE *) Admitted.
```

# Exercise: 2 stars, standard (equiv_classes).

Given the following programs, group together those that are equivalent in Imp. Your answer should be given as a list of lists, where each sub-list represents a group of equivalent programs. For example, if you think programs (a) through (h) are all equivalent to each other, but not to (i), your answer should look like this:

```
[ [ prog_a; prog_b; prog_c; prog_d; prog_e; prog_f; prog_g; prog_h
] ;;
[ prog_i ]
```

Write down your answer below in the definition of equiv_classes.

```
Definition prog_a : com :=
(WHILE ~(X <= 0) DO
X ::= X + 1
END)%imp.
```

```
Definition prog_b : com :=
(TEST X = 0 THEN
X ::= X + 1;;
Y ::= 1
ELSE
Y ::= 0
FI;;
X ::= X - Y;;
Y ::= 0)%imp.
```

```
Definition prog_c : com :=
```