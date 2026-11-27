Fortunately, it turns out that we *can* define R using a Fixpoint:

```
Fixpoint R (T:ty) (t:tm) {struct T} : Prop :=
  has_type empty t T  halts t
with
  | Bool   True
  | Arrow T1 T2   ( s, R T1 s -> R T2 (app t s) )
(* ... edit the next line when dealing with products *)
  Prod T1 T2   False (* FILL IN HERE *)
end).
```

As immediate consequences of this definition, we have that every element of every set R_T halts in a value and is closed with type t :

```
Lemma R_hhalts : {T} {t}, R T t -> halts t.
```

```
Lemma R_typable_empty : {T} {t}, R T t -> has_type empty t T.
```

Now we proceed to show the main result, which is that every well-typed term of type T is an element of R_T. Together with R_hhalts, that will show that every well-typed term halts in a value.

# # Membership in R_T Is Invariant Under Reduction

We start with a preliminary lemma that shows a kind of strong preservation property, namely that membership in R_T is *invariant* under reduction. We will need this property in both directions, i.e., both to show that a term in R_T stays in R_T when it takes a forward step, and to show that any term that ends up in R_T after a step have been in R_T to begin with.

First of all, an easy preliminary lemma. Note that in the forward direction the proof depends on the fact that our language is deterministic. This lemma might still be true for nondeterministic languages, but the proof would be harder!

```
Lemma step_preserves_halting : t t', (t --> t') -> (halts t <-> halts t').
```

Now the main lemma, which comes in two parts, one for each direction. Each proceeds by induction on the structure of the type T. In fact, this is where we make fundamental use of the structure of types.

One requirement for staying in R_T is to stay in type T. In the forward direction, we get this from ordinary type Preservation.

```
Lemma step_preserves_R : T t t', (t --> t') -> R T t -> R T t'.
```

The generalization to multiple steps is trivial: