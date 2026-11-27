
## Reduction:

```
ti ==> ti'
(ST_Rcd)
{i1=v1, ..., im=vm, in=tn, ...} ==> {i1=v1, ..., im=vm, in=tn', ...}

t1 ==> t1'
t1.i ==> t1'.i (ST_Proj1)

{..., i=vi, ...}.i ==> vi (ST_ProjRcd)
```

## Typing:

```
Gamma t1 : T1 ... Gamma tn : Tn (T_Rcd)
Gamma {i1=t1, ..., in=tn} : {i1:T1, ..., in:Tn}

Gamma t : (..., i:Ti, ...) (T_Proj)
Gamma t.i : Ti
```

## Formalizing Records

Module STLCExtendedRecords.

## Syntax and Operational Semantics

The most obvious way to formalize the syntax of record types would be this:

```
Module FirstTry.
Definition alist (X : Type) := list (string * X).
Inductive ty : Type :=
| Base : string -> ty
| Arrow : ty -> ty -> ty
| TRcd : (alist ty) -> ty.
```

Unfortunately, we encounter here a limitation in Coq; this type does not automatically give us the induction principle we expect: the induction hypothesis in the TRcd case doesn't give us any information about the ty elements of the list, making it useless for the proofs we want to do.

```
(* Check ty_ind.
====>
ty_ind :
forall P : ty -> Prop,
(forall i : id, P (Base i)) ->
(forall t : ty, P t -> forall t0 : ty, P t0
-> P (Arrow t t0)) ->
(forall a : alist ty, P (TRcd a)) ->   (* ??? *)
forall t : ty, P t
*)
End FirstTry.
```

It is possible to get a better induction principle out of Coq, but the details of how this is done are not very pretty, and the principle we obtain is not as intuitive to use as the ones Coq generates automatically for simple Inductive definitions.

Fortunately, there is a different way of formalizing records that is, in some ways, even simpler and more natural: instead of using the standard Coq list type, we can essentially incorporate its constructors ("nil" and "cons") in the syntax of our types.

```
Inductive ty : Type :=
| Base : string -> ty
| Arrow : ty -> ty -> ty
| RNil : ty
| RCons : string -> ty -> ty -> ty.
```

Similarly, at the level of terms, we have constructors trnil, for the empty record, and rcons, which adds a single field to the front of a list of fields.

```
Inductive tm : Type :=
| var : string -> tm
| app : tm -> tm -> tm
| abs : string -> ty -> tm -> tm
(* records *)
| rproj : tm -> string -> tm
| trnil : tm
| rcons : string -> tm -> tm -> tm.
```

Some examples...

```
Open Scope string_scope.

Notation a := "a".
Notation f := "f".
Notation g := "g".
Notation l := "l".
Notation A := "A".
Notation A := (Base "A").
Notation B := (Base "B").
Notation k := "k".
Notation i₁ := "i₁".
Notation i₂ := "i₂".

{ i₁ : A }

(* Check (RCons i₁ A RNil). *)

{ i₁ : A→B, i₂ : A }

(* Check (RCons i₁ (Arrow A B)
(RCons i₂ A RNil)). *)
```

## Well-Formedness

One issue with generalizing the abstract syntax for records from lists to the nil/cons presentation is that it introduces the possibility of writing strange types like this...

```
Definition weird_type := RCons X A B.
```

where the "tail" of a record type is not actually a record type!

We'll structure our typing judgement so that no ill-formed types like weird_type are ever assigned to terms. To support this, we define predicates record_ty and record_tm, which identify record types and terms, and well_formed_ty which rules out the ill-formed types.

First, a type is a record type if it is built with just RNil and RCons at the outermost level.

```
Inductive record_ty : ty -> Prop :=
| RTnil :
record_ty RNil
| RTcons : i T1 T2,
record_ty (RCons i T1 T2).
```

With this, we can define well-formed types.

```
Inductive well_formed_ty : ty -> Prop :=
| wfBase : i,
well_formed_ty (Base i)
| wfArrow : T1 T2,
well_formed_ty T1 ->
well_formed_ty T2 ->
well_formed_ty (Arrow T1 T2)
| wfRNil :
well_formed_ty RNil
| wfRCons : i T1 T2,
well_formed_ty T1 ->
well_formed_ty T2 ->
record_ty T2 ->
well_formed_ty (RCons i T1 T2).
```

Hint Constructors record_ty well_formed_ty.

Note that record_ty is not recursive — it just checks the outermost constructor. The well_formed_ty property, on the other hand, verifies that the whole type is well formed in the sense that the tail of every record (the second argument to RCons) is a record.

Of course, we should also be concerned about ill-formed terms, not just types; but typechecking can rule those out without the help of an extra well_formed_tm definition because it already examines the structure of terms. All we need is an analog of record_ty saying that a term is a record term if it is built with trnil and rcons.

```
Inductive record_tm : tm -> Prop :=
| rtnil :
record_tm trnil
| rtcons : i t1 t2,
record_tm (rcons i t1 t2).
Hint Constructors record_tm.
```

## Substitution

Substitution extends easily.

```
Fixpoint subst (x:string) (s:tm) (t:tm) : tm :=
match t with
| var y if eqb_string x y then s else t
| abs y T t1 => abs y T (if eqb_string x y then t1 else (subst x s t1))
| app t1 t2 => app (subst x s t1) (subst x s t2)
| rproj t1 i => rproj (subst x s t1) i
| trnil => trnil
| rcons i t1 tr1 => rcons i (subst x s t1) (subst x s tr1)
end.
```

```
Notation "'[' x '::=' s ']' t" := (subst x s t) (at level 20).
```

## Reduction

A record is a value if all of its fields are.

```
Inductive value : tm -> Prop :=
| v_abs : x T11 t12,
value (abs x T11 t12)
| v_rnil : value trnil,
| v_rcons : i v1 vr,
value v1 ->
value vr ->
value (rcons i v1 vr).
```

Hint Constructors value.

To define reduction, we'll need a utility function for extracting one field from record term:

```
Fixpoint tlookup (i:string) (tr:tm) : option tm :=
match tr with
| rcons i' t tr' => if eqb_string i i' then Some t else tlookup i tr'
| _ => None
end.
```

The step function uses this term-level lookup function in the projection rule.

```
Reserved Notation "t1 '-->' t2" (at level 40).
```

```
Inductive step : tm -> tm -> Prop :=
| ST_AppAbs : x T t v ,
value v2 ->
(app (abs x T11 t12) v2) --> ([x:=v2]t12)
| ST_App1 : t1 t1' t2,
t1 --> t1' ->
(app t1 t2) --> (app t1' t2)
| ST_App2 : v1 t2 t2',
value v1 ->
t2 --> t2' ->
(app v1 t2) --> (app v1 t2')
| ST_Proj1 : t1 t1' i,
t1 --> t1' ->
(rproj t1 i) --> (rproj t1' i)
| ST_ProjRcd : tr i vi,
value tr ->
Lookup i tr = Some vi ->
(rproj tr i) --> vi
| ST_RcdHead : i t1 t1' tr2,
t1 --> t1' ->
(rcons i t1 tr2) --> (rcons i t1' tr2)
| ST_RcdTail : i v1 tr2 tr2',
value v1 ->
tr2 --> tr2' ->
(rcons i v1 tr2) --> (rcons i v1 tr2')
where "t1 '-->' t2" := (step t1 t2).
Notation multistep := (multi step).
Notation "t1 '-->*' t2" := (multistep t1 t2) (at level 40).
Hint Constructors step.
```

## Typing

Next we define the typing rules. These are nearly direct transcriptions of the inference rules shown above: the only significant difference is the use of well_formed_ty. In the informal presentation we used a grammar that only allowed well-formed record types, so we didn't have to add a separate check.

One sanity condition that we'd like to maintain is that, whenever has_type Gamma t T holds, will also be the case that well_formed_ty T, so that has_type never assigns ill-formed types to terms. In fact, we prove this theorem below. However, we don't want to clutter the definition of has_type with unneccesary uses of well_formed_ty. Instead, we place well_formed_ty checks only where needed: where an inductive call to has_type won't already be checking the well-formedness of a type. For example, we check well_formed_ty T in the T_Var case, because there is no inductive has_type call that would enforce this. Similarly, in the T_Abs case, we require a proof of well_formed_ty T11 because the inductive call to has_type only guarantees that T12 is well-formed.

```
Fixpoint Lookup (i:string) (Tr:ty) : option ty :=
  match Tr with
  | RCons i' T Tr' =>
    if eqb_string i i' then Some T else Lookup i Tr'
  | _ => None
  end.
```

```
Definition context := partial_map ty.
```

```
Reserved Notation "Gamma '|- t ' T" (at level 40).
```

```
Inductive has_type : context -> tm -> ty -> Prop :=
  | T_Var : Gamma x T,
    Gamma x = Some T ->
    well_formed_ty T ->
    Gamma |- (var x) T
  | T_Abs : Gamma x T11 T12 t12,
    well_formed_ty T11 ->
    (update Gamma x T11) |- t12 T12 ->
    Gamma |- (abs x T11 t12) (Arrow T11 T12)
  | T_App : T1 T2 Gamma t1 t2,
    Gamma |- t1 (Arrow T1 T2) ->
    Gamma |- t2 T1 ->
    Gamma |- (app t1 t2) T2
  (* records: *)
  | T_Proj : Gamma i t Ti Tr,
    Gamma |- t Tr ->
    Lookup i Tr = Some Ti ->
    Gamma |- (rproj t i) Ti
  | T_RNil : Gamma,
    Gamma |- trnil RNil
  | T_RCons : Gamma i t tr Tr,
    Gamma |- t T ->
    Gamma |- tr Tr ->
    record_ty Tr ->
    record_tm tr ->
    Gamma |- (rcons i t tr) (RCons i T Tr)
```

```
where "Gamma '|- t ' T" := (has_type Gamma t T).
```

```
Hint Constructors has_type.
```

## Examples

## Exercise: 2 stars, standard (examples)

Finish the proofs below. Feel free to use Coq's automation features in this proof. However, if you are not confident about how the type system works, you may want to carry out the proofs first using the basic features (apply instead of eapply, in particular) and then perhaps compress it
