```
Theorem multistep_eval' : t v,
normal_form_of t v -> n, v = C n t ==> n.
Proof.
(* FILL IN HERE *) admit.
Admitted.
```

If we try to combine the two proofs into a single one, we will likely fail, because of a limitation of the induction tactic. Indeed, this tactic loses information when applied to a property whose arguments are not reduced to variables, such as t -->* (C n). You will thus need to use the more powerful tactic called dependent induction. (This tactic is available only after importing the Program library, as we did above.)

Exercise: prove the lemma multistep_eval without invoking the lemma multistep_eval_ind, that is, inlining the proof by induction involved in multistep_eval_ind, using the tactic dependent induction instead of induction. The solution fits on 6 lines.

```
Theorem multistep_eval' : t v,
normal_form_of t v -> n, v = C n t ==> n.
Proof.
(* FILL IN HERE *) admit.
Admitted.
```

End Semantics.

# Preservation for STLCRef

```
From Coq Require Import omega.Omega.
From PLF Require Import References.
Import STLCRef.
Require Import Program.
Module PreservationProgressReferences.
Hint Resolve store_weakening extends_refl.
```

The proof of preservation for STLCRef can be found in chapter References. The optimized proof script is more than twice shorter. The following material explains how to build the optimized proof script. The resulting optimized proof script for the preservation theorem appears afterwards.

```
Theorem preservation : ST t t' T st st',
has_type empty ST t T ->
store_well_typed ST st ->
t / st --> t' / st' ->
ST',
(extends ST' ST
has_type empty ST' t' T
store_well_typed ST' st').
Proof.
(* old: Proof. with eauto using store_weakening, extends_refl.
new: Proof., and the two lemmas are registered as hints
before the proof of the lemma, possibly inside a section in
order to restrict the scope of the hints. *)
```