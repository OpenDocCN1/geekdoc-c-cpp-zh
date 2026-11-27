
## RECORDSUB

## SUBTYPING WITH RECORDS

In this chapter, we combine two significant extensions of the pure STLC — records (from chapter Records) and subtyping (from chapter Sub) — and explore their interactions. Most of the concepts have already been discussed in those chapters, so the presentation here is somewhat terse. We just comment where things are nonstandard.

```coq
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Strings.String.
From PLF Require Import Maps.
From PLF Require Import Smallstep.
From PLF Require Import MoreStlc.
```

## Core Definitions

### Syntax

```coq
Inductive ty : Type :=
  (* proper types *)
  | Top : ty
  | Base : string -> ty
  | Arrow : ty -> ty -> ty
  (* record types *)
  | RNil : ty
  | RCons : string -> ty -> ty -> ty.

Inductive tm : Type :=
  (* proper terms *)
  | var : string -> tm
  | app : tm -> tm -> tm
  | abs : string -> ty -> tm -> tm
  | rproj : tm -> string -> tm
  (* record terms *)
  | rnil : tm
  | rcons : string -> tm -> tm -> tm.
```

### Well-Formedness

The syntax of terms and types is a bit too loose, in the sense that it admits things like a record type whose final "tail" is Top or some arrow type rather than Nil. To avoid such cases, it is useful to assume that all the record types and terms that we see will obey some simple well-formedness conditions.

An interesting technical question is whether the basic properties of the system -- progress and preservation -- remain true if we drop these conditions. I believe they do, and I would encourage motivated readers to try to check this by dropping the conditions from the definitions of typing and subtyping and adjusting the proofs in the rest of the chapter accordingly. This is not a trivial exercise (or I'd have done it!), but it should not involve changing the basic structure of the proofs. If someone does do it, please let me know. ---BCP 5/16.

```coq
Inductive record_ty : ty -> Prop :=
| RTnil :
  record_ty RNil
| RTcons : i T1 T2,
  record_ty (RCons i T1 T2).
```

```coq
Inductive record_tm : tm -> Prop :=
| rtnil :
  record_tm rnil
| rtcons : i t1 t2,
  record_tm (rcons i t1 t2).
```

```coq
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

## Substitution

Substitution and reduction are as before.

```coq
Fixpoint subst (x:string) (s:tm) (t:tm) : tm :=
  match t with
  | var y => if eqb_string x y then s else t
  | abs y T t1 => abs y T (if eqb_string x y then t1
                             else (subst x s t1))
  | app t1 t2 => app (subst x s t1) (subst x s t2)
  | rproj t1 i => rproj (subst x s t1) i
  | rnil => rnil
  | rcons i t1 tr2 => rcons i (subst x s t1) (subst x s tr2)
  end.
```

Notation "'[' x ':= s ']' t" := (subst x s t) (at level 20).

## Reduction

```coq
Inductive value : tm -> Prop :=
| v_abs : x T t,
  value (abs x T t)
| v_rnil : value rnil
| v_rcons : v v vr,
  value v ->
  value vr ->
  value (rcons i v vr).
```

Hint Constructors value.

```coq
Fixpoint Tlookup (i:string) (Tr:ty) : option ty :=
  match Tr with
  | RCons i' T Tr' =>
    if eqb_string i i' then Some T else Tlookup i Tr'
  | _ => None
  end.
```

```coq
Fixpoint tlookup (i:string) (tr:tm) : option tm :=
  match tr with
  | rcons i' t tr' =>
    if eqb_string i i' then Some t else tlookup i tr'
  | _ => None
  end.
```

Reserved Notation "t1 '-->' t2" (at level 40).

Inductive step : tm -> tm -> Prop :=
```coq
| ST_AppAbs : x T t12 v2,
  value v2 ->
  (app (abs x T t12) v2) --> [x:=v2]t12
| ST_App1 : t1 t1' t2,
  t1 --> t1' ->
  (app t1 t2) --> (app t1' t2)
| ST_App2 : v1 T2 t2',
  value v1 ->
  t2 --> t2' ->
  (app v1 t2') --> (app v1 t2')
| ST_Proj1 : tr tr' i,
  tr --> tr' ->
  (rproj tr i) --> (rproj tr' i)
| ST_ProjRcd : tr i vi,
  value tr ->
  tlookup i tr = Some vi ->
  (rproj tr i) --> vi
| ST_Rcd_Head : i t1 t1' tr2,
  t1 --> t1' ->
  (rcons i t1 tr2) --> (rcons i t1' tr2)
| ST_Rcd_Tail : i v1 tr2 tr2',
  value v1 ->
  tr2 --> tr2' ->
  (rcons i v1 tr2) --> (rcons i v1 tr2')
where "t1 --> t2" := (step t1 t2).
```

Hint Constructors step.

## Subtyping

Now we come to the interesting part, where the features we've added start to interact. We begin by defining the subtyping relation and developing some of its important technical properties.

### Definition

The definition of subtyping is essentially just what we sketched in the discussion of record subtyping in chapter Sub, but we need to add well-formedness side conditions to some of the rules. Also, we replace the "n-ary" width, depth, and permutation subtyping rules by binary rules that deal with just the first field.

```coq
Reserved Notation "T '<:' U" (at level 40).
Inductive subtype : ty -> ty -> Prop :=
(* Subtyping between proper types *)
| S_Refl : T,
  well_formed_ty T ->
  T <: T
| S_Trans : S U T,
  S <: U ->
  U <: T ->
  S <: T
| S_Top : S,
  well_formed_ty S →
  S <: Top
| S_Arrow : S1 S2 T1 T2,
  T1 <: S1 →
  S2 <: T2 →
  Arrow S1 S2 <: Arrow T1 T2
(* Subtyping between record types *)
| S_RcdWidth : i T1 T2,
  well_formed_ty (RCons i T1 T2) →
  RCons i T1 T2 <: RNil
| S_RcdDepth : i S1 T1 Sr2 Tr2,
  S1 <: T1 →
  Sr2 <: Tr2 →
  record_ty Sr2 →
  record_ty Tr2 →
  RCons i S1 Sr2 <: RCons i T1 Tr2
| S_RcdPerm : i1 i2 T1 T2 Tr3,
  well_formed_ty (RCons i1 T1 (RCons i2 T2 Tr3)) →
  i1 ≠ i2 →
  RCons i1 T1 (RCons i2 T2 Tr3)
  <: RCons i2 T2 (RCons i1 T1 Tr3)
```

where "T <:' U" := (subtype T U).

Hint Constructors subtype.

### Examples

```coq
Module Examples.
Open Scope string_scope.

Notation x := "x".
Notation y := "y".
Notation z := "z".
Notation j := "j".
Notation k := "k".
Notation i := "i".
Notation A := (Base "A").
Notation B := (Base "B").
Notation C := (Base "C").

Definition TRcd_j :=
  (RCons j (Arrow B B) RNil). (* (j:B→B) *)

Definition TRcd_kj :=
  RCons k A (TRcd_j). (* (k:C→C,j:B→B) *)

Example subtyping_example_0 :
  subtype (Arrow C TRcd_kj)
    (Arrow C RNil).
```

```coq
(* C->[k:A=>A,j:B=>B] <: C->[C->] {*} *)
Proof.
apply S_Arrow.
apply S_Refl. auto.
unfold TRcd_kj, TRcd_j. apply S_RcdWidth; auto.
Qed.
```

The following facts are mostly easy to prove in Coq. To get full benefit, make sure you also understand how to prove them on paper!

#### Exercise: 2 stars, standard (subtyping_example_1)

```coq
Example subtyping_example_1 :
  subtype TRcd_kj TRcd_j.
(* [k:A=>A,j:B=>B] <: [j:B=>B] {*} *)
Proof with eauto.
(* FILL IN HERE *) Admitted.
```

#### Exercise: 1 star, standard (subtyping_example_2)

```coq
Example subtyping_example_2 :
  subtype (Arrow Top TRcd_kj)
          (Arrow (Arrow C C) TRcd_j).
(* Top->[k:A=>A,j:B=>B] <: (C->C)->[j:B=>B] {*} *)
Proof with eauto.
(* FILL IN HERE *) Admitted.
```

#### Exercise: 1 star, standard (subtyping_example_3)

```coq
Example subtyping_example_3 :
  subtype (Arrow Rnil (RCons j A Rnil))
          (Arrow (RCons k B Rnil) Rnil).
(* [ ]->[j:A] <: [k:B]->[ ] {*} *)
Proof with eauto.
(* FILL IN HERE *) Admitted.
```

#### Exercise: 2 stars, standard (subtyping_example_4)

```coq
Example subtyping_example_4 :
  subtype (RCons x A (RCons y B (RCons z Rnil)))
          (RCons z C (RCons y B (RCons x A Rnil))).
(* [x:A,y:B,z:C] <: [z:C,y:B,x:A] {*} *)
Proof with eauto.
(* FILL IN HERE *) Admitted.
```

End Examples.

## Properties of Subtyping

### Well-Formedness

To get started proving things about subtyping, we need a couple of technical lemmas that intuitively (1) allow us to extract the well-formedness assumptions embedded in subtyping derivations and (2) record the fact that fields of well-formed record types are themselves well-formed types.

```coq
Lemma subtype__wf : S T,
  subtype S T ->
  well_formed_ty T -> well_formed_ty S.
```

```coq
Lemma wf_rcd_lookup : i T Ti,
  well_formed_ty T ->
  Tlookup i T = Some Ti ->
  well_formed_ty Ti.
```

### Field Lookup

The record matching lemmas get a little more complicated in the presence of subtyping, for two reasons. First, record types no longer necessarily describe the exact structure of the corresponding terms. And second, reasoning by induction on typing derivations becomes harder in general, because typing is no longer syntax directed.

```coq
Lemma rcd_types_match : S i Ti,
  subtype S T ->
  Tlookup i T = Some Ti ->
  forall Si, Tlookup i S = Some Si -> subtype Si Ti.
```

#### Exercise: 3 stars, standard (rcd_types_match_informal)

Write a careful informal proof of the rcd_types_match lemma.

```coq
(* FILL IN HERE *)
```

```coq
(* Do not modify the following line: *)
Definition manual_grade_for_rcd_types_match_informal : option
  (nat*string) := None.
```

### Inversion Lemmas
