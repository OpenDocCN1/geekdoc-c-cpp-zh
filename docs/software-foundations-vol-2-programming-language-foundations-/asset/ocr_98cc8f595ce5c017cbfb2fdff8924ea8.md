# # RECORDSUB

# ## SUBTYPING WITH RECORDS

In this chapter, we combine two significant extensions of the pure STLC — records (from chapter Records) and subtyping (from chapter Sub) — and explore their interactions. Most of the concepts have already been discussed in those chapters, so the presentation here is somewhat terse. We just comment where things are nonstandard.

```
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Strings.String.
From PLF Require Import Maps.
From PLF Require Import Smallstep.
From PLF Require Import MoreStlc.
```

# ## Core Definitions

# ### Syntax

```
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
```