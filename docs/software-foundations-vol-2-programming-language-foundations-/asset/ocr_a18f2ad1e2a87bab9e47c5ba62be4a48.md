```
Inductive tm : Type :=
  | var : string -> tm
  | app : tm -> tm -> tm
  | abs : string -> ty -> tm -> tm
  | tru : tm
  | fls : tm
  | test : tm -> tm -> tm -> tm
  | unit : tm
.

```

# Substitution

The definition of substitution remains exactly the same as for the pure STLC.

```
Fixpoint subst (x:string) (s:tm) (t:tm) : tm :=
  match t with
  | var y =>
    if eqb_string x y then s else t
  | abs y T t1 =>
    abs y T (if eqb_string x y then t1 else (subst x s t1))
  | app t1 t2 =>
    app (subst x s t1) (subst x s t2)
  | tru =>
    tru
  | fls =>
    fls
  | test t1 t2 t3 =>
    test (subst x s t1) (subst x s t2) (subst x s t3)
  | unit =>
    unit
end.

```

Notation "'[! x ':= s ']' t" := (subst x s t) (at level 20).

# Reduction

Likewise the definitions of the value property and the step relation.

```
Inductive value : tm -> Prop :=
  | v_abs : x T t,
    value (abs x T t)
  | v_true :
    value tru
  | v_false :
    value fls
  | v_unit :
    value unit
.

```

Hint Constructors value.

Reserved Notation "t1 '-->' t2" (at level 40).