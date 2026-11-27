# # Substitution Lemma

First, we need an easy extension of the standard substitution lemma, along with the same machinery about context invariance that we used in the proof of the substitution lemma for the STLC.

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
| afi_succ : x t1,
appears_free_in x t1 ->
appears_free_in x (succ t1)
| afi_pred : x t1,
appears_free_in x t1 ->
appears_free_in x (pred t1)
| afi_mult1 : x t1 t2,
appears_free_in x t1 ->
appears_free_in x (mult t1 t2)
| afi_mult2 : x t1 t2,
appears_free_in x t2 ->
appears_free_in x (mult t1 t2)
| afi_if0_1 : x t1 t2 t3,
appears_free_in x t1 ->
appears_free_in x (test0 t1 t2 t3)
| afi_if0_2 : x t1 t2 t3,
appears_free_in x t2 ->
appears_free_in x (test0 t1 t2 t3)
| afi_if0_3 : x t1 t2 t3,
appears_free_in x t3 ->
appears_free_in x (test0 t1 t2 t3)
| afi_ref : x t1,
appears_free_in x t1 -> appears_free_in x (ref t1)
| afi_deref : x t1,
appears_free_in x t1 -> appears_free_in x (deref t1)
| afi_assign1 : x t1 t2,
appears_free_in x t1 -> appears_free_in x (assign t1 t2)
| afi_assign2 : x t1 t2,
appears_free_in x t2 -> appears_free_in x (assign t1 t2).
```