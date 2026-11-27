
and a sequence of natural numbers as arguments.

```
Lemma demo_applys_eq_3 : (P:nat->nat->Prop) x1 x2 y1 y2,
P (big_expression_using x2) (big_expression_using y2) ->
P (big_expression_using x1) (big_expression_using y1).
Proof.
introv H. applys_eq H 1 2.
(* produces two subgoals:
big_expression_using x1 = big_expression_using x2
big_expression_using y1 = big_expression_using y2 *)
Abort.
End EqualityExamples.
```

## Some Convenient Shorthands

This section of the tutorial introduces a few tactics that help make proof scripts shorter and more readable:

- unfolds (without argument) for unfolding the head definition,
- false for replacing the goal with False,
- gen as a shorthand for dependent generalize,
- admits for naming an admitted fact,
- admit_rewrite for rewriting using an admitted equality,
- admit_goal to set up a proof by induction by skipping the justification that some order decreases,
- sort for re-ordering the proof context by moving all propositions at the bottom.

## The Tactic unfolds

```
Module UnfoldsExample.
Import Hoare.
```

The tactic unfolds (without any argument) unfolds the head constant of the goal. This tactic saves the need to name the constant explicitly.

```
Lemma bexp_eval_true : b st,
beval st b = true ->
(bassn b) st.
Proof.
intros b st Hbe. dup.
(* The old proof: *)
unfold bassn. assumption.
(* The new proof: *)
unfolds. assumption.
Qed.
```

Remark: contrary to the tactic hnf, which may unfold several constants, unfolds performs only a single step of unfolding.

Remark: the tactic unfolds in H can be used to unfold the head definition of the hypothesis H.

```
End UnfoldsExample.
```

## The Tactics false and tryfalse

The tactic false can be used to replace any goal with False. In short, it is a shorthand for exfalso. Moreover, false proves the goal if it contains an absurd assumption, such as False or 0 = S n, or if it contains contradictory assumptions, such as x = true and x = false.

```
Lemma demo_false : n,
S n = 1 →
n = 0.
Proof.
intros. destruct n. reflexivity. false.
Qed.
```

The tactic false can be given an argument: false H replace the goals with False and then applies H.

```
Lemma demo_false_arg :
( n, n < 0 → False) →
3 < 0 →
4 < 0.
Proof.
intros H L. false H. apply L.
Qed.
```

The tactic tryfalse is a shorthand for try solve [false]: it tries to find a contradiction in the goal. The tactic tryfalse is generally called after a case analysis.

```
Lemma demo_tryfalse : n,
S n = 1 →
n = 0.
Proof.
intros. destruct n; tryfalse. reflexivity.
Qed.
```

## The Tactic gen

The tactic gen is a shorthand for generalize dependent that accepts several arguments at once. An invocation of this tactic takes the form gen x y z.

```
Module GenExample.
Import Stlc.
Import STLC.
```

```
Lemma substitution_preserves_typing : Gamma x U v t S,
has_type (update Gamma x U) t S →
has_type empty v U →
has_type Gamma ({x=v} t) S.
Proof.
dup.
(* The old proof: *)
intros Gamma x U v t S Htypt Htypv.
generalize dependent S. generalize dependent Gamma.
induction t; intros; simpl.
admit. admit. admit. admit. admit. admit.
(* The new proof: *)
introv Htypt Htypv. gen S Gamma.
induction t; intros; simpl.
admit. admit. admit. admit. admit. admit.
Abort.
End GenExample.
```

## The Tactics admits, admit_rewrite and admit_goal

Temporarily admitting a given subgoal is very useful when constructing proofs. Several tactics are provided as useful wrappers around the builtin admit tactic.

```
Module SkipExample.
Import Stlc.
Import STLC.
```

The tactic admits H: P adds the hypothesis H: P to the context, without checking whether the proposition P is true. It is useful for exploiting a fact and postponing its proof. Note: admits H: P is simply a shorthand for assert (H:P). admit.

```
Theorem demo_admits : True.
Proof.
admits H: ( n m : nat, (0 + n) * m = n * m).
Abort.
```

The tactic admit_rewrite (E1 = E2) replaces E1 with E2 in the goal, without checking that E1 is actually equal to E2.

```
Theorem mult_plus_0 : n m : nat,
(n + 0) * m = n * m.
Proof.
dup 3.
(* The old proof: *)
intros n m.
assert (H: n + 0 = n). admit. rewrite -> H. clear H.
reflexivity.
(* The new proof: *)
intros n m.
admit_rewrite (n + 0 = n).
reflexivity.
```

(* Remark: admit_rewrite can be given a lemma statement as argument,
like asserts_rewrite. For example: *)
```
intros n m.
admit_rewrite ( a, a + 0 = a).
reflexivity.
Admitted.
```

The tactic admit_goal adds the current goal as hypothesis. This cheat is useful to set up the structure of a proof by induction without having to worry about the induction hypothesis being applied only to smaller arguments. Using skip_goal, one can construct a proof in two steps: first, check that the main arguments go through without wasting time on fixing the details of the induction hypotheses; then, focus on fixing the invocations of the induction hypothesis.

```
Theorem ceval_deterministic: c st st1 st2,
  st =[ c ] st1 ->
  st =[ c ] st2 ->
  st1 = st2.
Proof.
(* The tactic admit_goal creates an hypothesis called IH
   asserting that the statement of ceval_deterministic is true. *)
admit_goal.
(* Of course, if we call assumption here, then the goal is solved
   right away, but the point is to do the proof and use IH
   only at the places where we need an induction hypothesis. *)
introv E1 E2. gen st2.
(induction E1); introv E2; inverts E2 as.
- (* E_Skip *) reflexivity.
- (* E_Ass *) *)
  subst n.
  reflexivity.
- (* E_Seq *)
  intros st3 Red1 Red2.
  assert (st' = st3) as EQ1.
  { (* Proof of assertion *) ...
    subst st3.
    (* was: apply IHE1_2. assumption.] *)
    (* new: *) eapply IH. eapply E1_2. apply Red2.
  (* The other cases are similar. *)
Abort.
End SkipExample.
```

## The Tactic sort

```
Module SortExamples.
  Import Imp.
```

The tactic sort reorganizes the proof context by placing all the variables at the top and all the hypotheses at the bottom, thereby making the proof context more readable.

```
Theorem ceval_deterministic: c st st1 st2,
st =[ c ] st1 ->
st =[ c ] st2 ->
st1 = st2.
Proof.
intros c st st1 st2 E1 E2.
generalize dependent st2.
(induction E1); intros st2 E2; invt E2.
admit. admit. (* Skipping some trivial cases *)
sort. (* Observe how the context is reorganized *)
Abort.
End SortExamples.
```

## Tactics for Advanced Lemma Instantiation

This last section describes a mechanism for instantiating a lemma by providing some of its arguments and leaving other implicit. Variables whose instantiation is not provided are turned into existential variables, and facts whose instantiation is not provided are turned into subgoals.

Remark: this instantiation mechanism goes far beyond the abilities of the "Implicit Arguments" mechanism. The point of the instantiation mechanism described in this section is that you will no longer need to spend time figuring out how many underscore symbols you need to write.

In this section, we'll use a useful feature of Coq for decomposing conjunctions and existentials. In short, a tactic like intros or destruct can be provided with a pattern (H1 & H2 & H3 & H4 & H5), which is a shorthand for [H1 [H2 [H3 [H4 H5]]]]. For example, destruct (H ___ Htypt) as [T [Hctx Hsub]]. can be rewritten in the form destruct (H ___ Htypt) as (T & Hctx & Hsub).

## Working of lets

When we have a lemma (or an assumption) that we want to exploit, we often need to explicitly provide arguments to this lemma, writing something like: destruct (typing_inversion_var ___ Htypt) as (T & Hctx & Hsub). The need to write several times the "underscore" symbol is tedious. Not only we need to figure out how many of them to write down, but it also makes the proof scripts look pretty ugly. With the tactic lets, one can simply write: lets (T & Hctx & Hsub): typing_inversion_var Htypt.

In short, this tactic lets allows to specialize a lemma on a bunch of variables and hypotheses. The syntax is lets I : E0 E1 .. EN, for building an hypothesis named I by applying the fact E0 to the arguments E1 to EN. Not all the arguments need to be provided, however the arguments that are provided need to be provided in the correct order. The tactic relies on a first-match algorithm based on types in order to figure out how to instantiate the lemma with the
