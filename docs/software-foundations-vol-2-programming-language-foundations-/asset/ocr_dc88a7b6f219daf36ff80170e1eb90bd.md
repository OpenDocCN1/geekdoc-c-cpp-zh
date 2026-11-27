```
| rnil : tm
| rcons : string -> tm -> tm -> tm.
```

# Well-Formedness

The syntax of terms and types is a bit too loose, in the sense that it admits things like a record type whose final "tail" is Top or some arrow type rather than Nil. To avoid such cases, it is useful to assume that all the record types and terms that we see will obey some simple well-formedness conditions.

An interesting technical question is whether the basic properties of the system -- progress and preservation -- remain true if we drop these conditions. I believe they do, and I would encourage motivated readers to try to check this by dropping the conditions from the definitions of typing and subtyping and adjusting the proofs in the rest of the chapter accordingly. This is not a trivial exercise (or I'd have done it!), but it should not involve changing the basic structure of the proofs. If someone does do it, please let me know. ---BCP 5/16.

```
Inductive record_ty : ty -> Prop :=
| RTnil :
  record_ty RNil
| RTcons : i T1 T2,
  record_ty (RCons i T1 T2).
```

```
Inductive record_tm : tm -> Prop :=
| rtnil :
  record_tm rnil
| rtcons : i t1 t2,
  record_tm (rcons i t1 t2).
```

```
Inductive well_formed_ty : ty -> Prop :=
| wfTop :
  well_formed_ty Top
| wfBase : i,
  well_formed_ty (Base i)
| wfArrow : T1 T2,
  well_formed_ty T1 ->
  well_formed_ty T2 ->
  well_formed_ty (Arrow T1 T2)
| wfrNil :
  well_formed_ty RNil
| wfrCons : i T1 T2,
  well_formed_ty T1 ->
  well_formed_ty T2 ->
  record_ty T2 ->
  well_formed_ty (RCons i T1 T2).
```

Hint Constructors record_ty record_tm well_formed_ty.