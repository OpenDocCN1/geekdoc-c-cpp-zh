```
value v2 ->
(app (abs x T11 t12) v2) --> ([x:=v2]t12)
| ST_App1 : t1 t1' t2,
  t1 --> t1' -->
  (app t1 t2) --> (app t1' t2)
| ST_App2 : v1 t2 t2',
  value v1 ->
  t2 --> t2' -->
  (app v1 t2) --> (app v1 t2')
| ST_Proj1 : t1 t1' i,
  t1 --> t1' -->
  (rproj t1 i) --> (rproj t1' i)
| ST_ProjRcd : tr i vi,
  value tr -->
  lookup i tr = Some vi -->
  (rproj tr i) --> vi
| ST_RcdHead : i t1 t1' tr2,
  t1 --> t1' -->
  (rcons i t1 tr2) --> (rcons i t1' tr2)
| ST_RcdTail : i v1 tr2 tr2',
  value v1 -->
  tr2 --> tr2' -->
  (rcons i v1 tr2) --> (rcons i v1 tr2')
where "t1 '-->' t2" := (step t1 t2).
Notation multistep := (multi step).
Notation "t1 '-->*' t2" := (multistep t1 t2) (at level 40).
Hint Constructors step.
```

# ## Typing

Next we define the typing rules. These are nearly direct transcriptions of the inference rules shown above: the only significant difference is the use of well_formed_ty. In the informal presentation we used a grammar that only allowed well-formed record types, so we didn't have to add a separate check.

One sanity condition that we'd like to maintain is that, whenever has_type Gamma t T holds, will also be the case that well_formed_ty T, so that has_type never assigns ill-formed types to terms. In fact, we prove this theorem below. However, we don't want to clutter the definition of has_type with unneccesary uses of well_formed_ty. Instead, we place well_formed_ty checks only where needed: where an inductive call to has_type won't already be checking the well-formedness of a type. For example, we check well_formed_ty T in the T_Var case, because there is no inductive has_type call that would enforce this. Similarly, in the T_Abs case, we require a proof of well_formed_ty T11 because the