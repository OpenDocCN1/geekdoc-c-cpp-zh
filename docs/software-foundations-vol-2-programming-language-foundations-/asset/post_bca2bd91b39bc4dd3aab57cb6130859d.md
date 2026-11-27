
{{ True }} X ::= 3 {{ X = 3 }}

does not. This triple is valid, but it is not an instance of hoare_asgn because True and (X = 3) [X -> 3] are not syntactically equal assertions. However, they are logically equivalent, so if one triple is valid, then the other must certainly be as well. We can capture this observation with the following rule:

```
{{P'}} c {{Q}}
P =>> P'
---------------- (hoare_consequence_pre_equiv)
{{P}} c {{Q}}
```

Taking this line of thought a bit further, we can see that strengthening the precondition or weakening the postcondition of a valid triple always produces another valid triple. This observation is captured by two Rules of Consequence.

```
{{P'}} c {{Q}}
P =>> P'
---------------- (hoare_consequence_pre)
{{P}} c {{Q}}
```

```
{{P}} c {{Q}}
Q =>> Q'
---------------- (hoare_consequence_post)
{{P}} c {{Q'}}
```

Here are the formal versions:

```
Theorem hoare_consequence_pre : (P P' Q : Assertion) c,
{{P'}} c {{Q}} ->
P =>> P' ->
{{P}} c {{Q}}.
```

```
Theorem hoare_consequence_post : (P Q Q' : Assertion) c,
{{P}} c {{Q}} ->
Q' =>> Q ->
{{P}} c {{Q'}}.
```

For example, we can use the first consequence rule like this:

```
{{ True }} =>>
{{ 1 = 1 }}
X ::= 1
{{ X = 1 }}
```

Or, formally...

```
Example hoare_asgn_example1 :
(fun st _ => True) X ::= 1 (fun st _ => st X = 1).
Proof.
(* WORKED IN CLASS *)
apply hoare_consequence_pre
with (P' := (fun st _ st X = 1) [X -> 1]).
apply hoare_asgn.
intros st H. unfold assn_sub, t_update. simpl. reflexivity.
Qed.
```

We can also use it to prove the example mentioned earlier.

```
(( X < 4 ) ) =>>
(( ( X < 5 ) [X -> X + 1] ))
X ::= X + 1
(( X < 5 ))
```

Or, formally ...

```
Example assn_sub_example2 :
((fun st => st X < 4 ))
X ::= X + 1
((fun st => st X < 5 )).
Proof.
(* WORKED IN CLASS *)
apply hoare_consequence_pre
with (P' := (fun st => st X < 5) [X -> X + 1]).
apply hoare_asgn.
intros st H. unfold assn_sub, t_update. simpl. omega.
Qed.
```

Finally, for convenience in proofs, here is a combined rule of consequence that allows us to vary both the precondition and the postcondition in one go.

```
{{P'}} c {{Q'}}
P =>> P'
Q' =>> Q
{{P}} c {{Q}} (hoare_consequence)
```

```
Theorem hoare_consequence : (P P' Q Q' : Assertion) c,
{{P'}} c {{Q'}} ->
P =>> P' ->
Q' =>> Q ->
{{P}} c {{Q}}.
```

## Digression: The eapply Tactic

This is a good moment to take another look at the eapply tactic, which we introduced briefly in the Auto chapter of Logical Foundations.

We had to write "with (P' := ...)" explicitly in the proof of hoare_asgn_example1 and hoare_consequence above, to make sure that all of the metavariables in the premises to the hoare_consequence_pre rule would be set to specific values. (Since P' doesn't appear in the conclusion of hoare_consequence_pre, the process of unifying the conclusion with the current goal doesn't constrain P' to a specific assertion.)

This is annoying, both because the assertion is a bit long and also because, in hoare_asgn_example1, the very next thing we are going to do -- applying the hoare_asgn rule -- will tell us exactly what it should be! We can use eapply instead of apply to tell Coq,

essentially, "Be patient: The missing part is going to be filled in later in the proof."

```
Example hoare_asgn_example1' :
  ((fun st => True) ⊢
   X ::= 1
   ⊢ (fun st => st X = 1)).
Proof.
  apply hoare_consequence_pre.
  apply hoare_asgn.
  intros st H. reflexivity. Qed.
```

In general, the eapply H tactic works just like apply H except that, instead of failing if unifying the goal with the conclusion of H does not determine how to instantiate all of the variables appearing in the premises of H, eapply H will replace these variables with existential variables (written ??nat), which function as placeholders for expressions that will be determined (by further unification) later in the proof.

In order for Qed to succeed, all existential variables need to be determined by the end of the proof. Otherwise Coq will (rightly) refuse to accept the proof. Remember that the Coq tactics build proof objects, and proof objects containing existential variables are not complete.

```
Lemma silly1 :
  (P : nat → nat → Prop) (Q : nat → Prop),
  ( x y : nat, P x y →
  Q 42.
Proof.
  intros P Q HP HQ. apply HQ. apply HP.
```

Coq gives a warning after apply HP. ("All the remaining goals are on the shelf," means that we've finished all our top-level proof obligations but along the way we've put some aside to be done later, and we have not finished those.) Trying to close the proof with Qed gives an error.

```
Abort .
```

An additional constraint is that existential variables cannot be instantiated with terms containing ordinary variables that did not exist at the time the existential variable was created. (The reason for this technical restriction is that allowing such instantiation would lead to inconsistency of Coq's logic.)

```
Lemma silly2 :
  (P : nat → nat → Prop) (Q : nat → Prop),
  (exists y, P 42 y) ->
  (forall x y : nat, P x y → Q x) ->
  Q 42.
Proof.
  intros P Q HP HQ. apply HQ. destruct HP as [y HP'].
```

Doing apply HP' above fails with the following error:

```
Error: Impossible to unify "?175" with "y".
```

In this case there is an easy fix: doing destruct HP before doing apply HQ.

```
Abort .
```

```
Lemma silly2_fixed :
  (P : nat -> nat -> Prop) (Q : nat -> Prop),
  (exists y, P 42 y) ->
  (forall x y : nat, P x y -> Q x) ->
  Q 42.
Proof.
  intros P Q HP HQ. destruct HP as [y HP']. apply HQ. apply HP'.
Qed.
```

The apply HP' in the last step unifies the existential variable in the goal with the variable y.

Note that the assumption tactic doesn't work in this case, since it cannot handle existential variables. However, Coq also provides an eassumption tactic that solves the goal if one of the premises matches the goal up to instantiations of existential variables. We can use it instead of apply HP' if we like.

```
Lemma silly2_assumption : (P : nat -> nat -> Prop) (Q : nat -> Prop),
  (exists y, P 42 y) ->
  (forall x y : nat, P x y -> Q x) ->
  Q 42.
Proof.
  intros P Q HP HQ. destruct HP as [y HP']. eapply HQ. assumption.
Qed.
```

## Exercise: 2 stars, standard (hoare_asgn_examples_2).

Translate these informal Hoare triples...

```
{{ X + 1 <= 5 }} X ::= X + 1 {{ X <= 5 }}
{{ 0 <= 3 /\ 3 <= 5 }} X ::= 3 {{ 0 <= X /\ X <= 5 }}
```

...into formal statements (name them assn_sub_ex1' and assn_sub_ex2') and use hoare_asgn and hoare_consequence_pre to prove them.

```
(* FILL IN HERE *)
(* Do not modify the following line: *)
Definition manual_grade_for_hoare_asgn_examples_2 : option
(nat*string) := None.
```

## Skip

Since SKIP doesn't change the state, it preserves any assertion P:

```
{{ P }} SKIP {{ P }}               (hoare_skip)
```

```
Theorem hoare_skip : P,
  {{P}} SKIP {{P}}.
```

## Sequencing

More interestingly, if the command c1 takes any state where P holds to a state where Q holds, and if c2 takes any state where Q holds to one where R holds, then doing c1 followed by c2 will take any state where P holds to one where R holds:

{{ P }} c1 {{ Q }}
{{ Q }} c2 {{ R }}
------------------- (hoare_seq)
{{ P }} c1;;c2 {{ R }}

```
Theorem hoare_seq : P Q R c1 c2,
{{Q}} c2 {{R}} ->
{{P}} c1 {{Q}} ->
{{P}} c1;;c2 {{R}}.
```

Note that, in the formal rule hoare_seq, the premises are given in backwards order (c2 before c1). This matches the natural flow of information in many of the situations where we'll use the rule, since the natural way to construct a Hoare-logic proof is to begin at the end of the program (with the final postcondition) and push postconditions backwards through commands until we reach the beginning.

Informally, a nice way of displaying a proof using the sequencing rule is as a "decorated program" where the intermediate assertion Q is written between c1 and c2:

```
{{ a = n }}
X ::= a;;
{{ X = n }} <-- decoration for Q
SKIP
{{ X = n }}
```

Here's an example of a program involving both assignment and sequencing.

```
Example hoare_asgn_example3 : a n,
{{fun st => aeval st a = n}}
X ::= a;; SKIP
{{fun st => st X = n}}.
Proof.
intros a n. eapply hoare_seq.
- (* right part of seq *)
  apply hoare_skip.
- (* left part of seq *)
  eapply hoare_consequence_pre. apply hoare_asgn.
  intros st H. subst. reflexivity.
Qed.
```

We typically use hoare_seq in conjunction with hoare_consequence_pre and the eapply tactic, as in this example.
