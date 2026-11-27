```
Theorem multi_R : (X : Type) (R : relation X) (x y : X),
R x y -> (multi R) x y.
```

Third, multi R is transitive.

```
Theorem multi_trans :
(X : Type) (R : relation X) (x y z : X),
multi R x y ->
multi R y z ->
multi R x z.
```

In particular, for the multi step relation on terms, if t1 -->* t2 and t2 -->* t3, then t1 -->* t3.

# Examples

Here's a specific instance of the multi step relation:

```
Lemma test_multistep_1:
P
(P (C 0) (C 3))
(P (C 2) (C 4))
-->*
C ((0 + 3) + (2 + 4)).
```

Here's an alternate proof of the same fact that uses eapply to avoid explicitly constructing all the intermediate terms.

```
Lemma test_multistep_1':
P
(P (C 0) (C 3))
(P (C 2) (C 4))
-->*
C ((0 + 3) + (2 + 4)).
Proof.
apply multi_step. { apply ST_Plus1. apply ST_PlusConstConst. }
apply multi_step. { apply ST_Plus2. apply v_const.
apply ST_PlusConstConst. }
apply multi_step. { apply ST_PlusConstConst. }
apply multi_refl.
Qed.
```

# Exercise: 1 star, standard, optional (test multistep 2)

```
Lemma test_multistep_2:
C 3 -->* C 3.
Proof.
(* FILL IN HERE *) Admitted.
```