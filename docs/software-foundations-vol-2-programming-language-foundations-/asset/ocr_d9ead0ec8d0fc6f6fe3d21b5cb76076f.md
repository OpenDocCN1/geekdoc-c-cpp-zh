```
app idBB (app idBB idB) -->* idB.
Proof. normalize. Qed.
```

```
Lemma step_example3' :
app (app idBB notB) tru -->* fls.
Proof. normalize. Qed.
```

```
Lemma step_example4' :
app idBB (app notB tru) -->* fls.
Proof. normalize. Qed.
```

# Exercise: 2 stars, standard (step_example5)

Try to do this one both with and without normalize.

```
Lemma step_example5 :
app (app idBBBB idBB) idB
-->* idB.
Proof.
(* FILL IN HERE *) Admitted.
```

```
Lemma step_example5_with_normalize :
app (app idBBBB idBB) idB
-->* idB.
Proof.
(* FILL IN HERE *) Admitted.
```

# Typing

Next we consider the typing relation of the STLC.

# Contexts

Question: What is the type of the term "x y"?
Answer: It depends on the types of x and y!
I.e., in order to assign a type to a term, we need to know what assumptions we should make about the types of its free variables.
This leads us to a three-place typing judgment, informally written Gamma t |- T, where Gamma is a "typing context" — a mapping from variables to their types.
Following the usual notation for partial maps, we write (X > T11, Gamma) for "update the partial function Gamma so that it maps x to T."
Definition context := partial_map ty.