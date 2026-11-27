# Typing Relation

Gamma x = T
-----------
Gamma x T
(T_Var)

(x > T11 ; Gamma) t12 T12
---------------------------
Gamma \x:T11.t12 T11->T12
(T_Abs)

Gamma t1 T11->T12
Gamma t2 T11
-------------
Gamma t1 t2 T12
(T_App)

Gamma tru Bool
(T_Tru)

Gamma fls Bool
(T_Fls)

Gamma t1 Bool Gamma t2 T Gamma t3 T
-----------------------------------
Gamma test t1 then t2 else t3 T
(T_Test)

We can read the three-place relation Gamma t T as: "under the assumptions in Gamma, the term t has the type T."

```
Reserved Notation "Gamma ',' t ',' T" (at level 40).

Inductive has_type : context -> tm -> ty -> Prop :=
  | T_Var : Gamma x T,
    Gamma x = Some T -
    Gamma var x T
  | T_Abs : Gamma x T11 t12 T12,
    (x > T11 ; Gamma) t12 T12 ->
    Gamma abs x T11 t12 Arrow T11 T12
  | T_App : T11 T12 Gamma t1 t2,
    Gamma t1 Arrow T11 T12 ->
    Gamma t2 T11 ->
    Gamma app t1 t2 T12
  | T_Tru : Gamma,
    Gamma tru Bool
  | T_Fls : Gamma,
    Gamma fls Bool
  | T_Test : Gamma t1 t2 t3 T Gamma,
    Gamma t1 Bool ->
    Gamma t2 T ->
    Gamma t3 T ->
    Gamma test t1 t2 t3 T

where "Gamma ',' t ',' T" := (has_type Gamma t T).
```