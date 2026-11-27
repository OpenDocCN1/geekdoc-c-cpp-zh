```
Bool <: T.

Lemma typing_inversion_if : Gamma t1 t2 t3 T,
Gamma (test t1 t2 t3) T ~
Gamma t1 Bool
Gamma t2 T
Gamma t3 T.

Lemma typing_inversion_unit : Gamma T,
Gamma unit T ~
Unit <: T.
```

The inversion lemmas for typing and for subtyping between arrow types can be packaged up as a useful “combination lemma” telling us exactly what we’ll actually require below.

```
Lemma abs_arrow : x S1 s2 T1 T2,
empty (abs x S1 s2) (Arrow T1 T2) ~
T1 <: S1
(x > S1 ; empty) s2 T2.
```

# Context Invariance

The context invariance lemma follows the same pattern as in the pure STLC.

```
Inductive appears_free_in : string -> tm -> Prop :=
| afi_var : x,
appears_free_in x (var x)
| afi_appl : x t1 t2,
appears_free_in x t1 -> appears_free_in x (app t1 t2)
| afi_app2 : x t1 t2,
appears_free_in x t2 -> appears_free_in x (app t1 t2)
| afi_abs : x y T11 t12,
y # x ->
appears_free_in x t12 ->
appears_free_in x (abs y T11 t12)
| afi_test1 : x t1 t2 t3,
appears_free_in x t1 ~
appears_free_in x (test t1 t2 t3)
| afi_test2 : x t1 t2 t3,
appears_free_in x t2 ~
appears_free_in x (test t1 t2 t3)
| afi_test3 : x t1 t2 t3,
appears_free_in x t3 ~
appears_free_in x (test t1 t2 t3)
```