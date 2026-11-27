```
| test t then t else t
| zro
| scc t
| prd t
| iszro t
```

And here it is formally:

```
Inductive tm : Type :=
  | tru : tm
  | fls : tm
  | test : tm -> tm -> tm -> tm
  | zro : tm
  | scc : tm -> tm
  | prd : tm -> tm
  | iszro : tm -> tm.
```

Values are tru, fls, and numeric values...

```
Inductive bvalue : tm -> Prop :=
  | bv_tru : bvalue tru
  | bv_fls : bvalue fls.
```

```
Inductive nvalue : tm -> Prop :=
  | nv_zro : nvalue zro
  | nv_scc : t, nvalue t -> nvalue (scc t).
```

```
Definition value (t : tm) := bvalue t  nvalue t.
```

```
Hint Constructors bvalue nvalue.
Hint Unfold value.
Hint Unfold update.
```

# Operational Semantics

Here is the single-step relation, first informally...

```
test tru then t1 else t2 --> t1       (ST_TestTru)

test fls then t1 else t2 --> t2       (ST_TestFlS)

       t1 --> t1'
test t1 then t2 else t3 --> test t1' then t2 else t3   (ST_Test)

       t1 --> t1'
scc t1 --> scc t1'                   (ST_Scc)

       prd zro --> zro                      (ST_PrdZro)

numeric value v
```