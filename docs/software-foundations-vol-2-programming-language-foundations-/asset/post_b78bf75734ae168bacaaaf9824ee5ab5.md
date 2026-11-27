
Require Coq.Numbers.BinNums Coq.ZArith.BinInt.

```coq
Definition ltac_int_to_nat (x:BinInt.Z) : nat :=
match x with
| BinInt.Z0 => 0%nat
| BinInt.Zpos p => BinPos.nat_of_P p
| BinInt.Zneg p => 0%nat
end.
```

```coq
Ltac number_to_nat N :=
match type of N with
| nat => constr:(N)
| BinInt.Z => let N' := constr:(ltac_int_to_nat N) in eval compute in N'
end.
```

ltac_pattern E at K is the same as pattern E at K except that K is a Coq number (nat or Z) rather than a Ltac integer. Syntax ltac_pattern E as K in H is also available.

```coq
Tactic Notation "ltac_pattern" constr(E) "at" constr(K) :=
match number_to_nat K with
| 1 => pattern E at 1
| 2 => pattern E at 2
| 3 => pattern E at 3
| 4 => pattern E at 4
| 5 => pattern E at 5
| 6 => pattern E at 6
| 7 => pattern E at 7
| 8 => pattern E at 8
| _ => fail "ltac_pattern: arity not supported"
end.
```

```coq
Tactic Notation "ltac_pattern" constr(E) "at" constr(K) "in" hyp(H) :=
match number_to_nat K with
| 1 => pattern E at 1 in H
| 2 => pattern E at 2 in H
| 3 => pattern E at 3 in H
| 4 => pattern E at 4 in H
| 5 => pattern E at 5 in H
| 6 => pattern E at 6 in H
| 7 => pattern E at 7 in H
| 8 => pattern E at 8 in H
| _ => fail "ltac_pattern: arity not supported"
end.
```

ltac_set (x := E) at K is the same as set (x := E) at K except that K is a Coq number (nat or Z) rather than a Ltac integer.

```coq
Tactic Notation "ltac_set" "(" ident(X) ":=" constr(E) ")" "at" constr(K) :=
match number_to_nat K with
| 1%nat => set (X := E) at 1
| 2%nat => set (X := E) at 2
| 3%nat => set (X := E) at 3
| 4%nat => set (X := E) at 4
| 5%nat => set (X := E) at 5
| 6%nat => set (X := E) at 6
| 7%nat => set (X := E) at 7
| 8%nat => set (X := E) at 8
| 9%nat => set (X := E) at 9
| 10%nat => set (X := E) at 10
| 11%nat => set (X := E) at 11
| 12%nat => set (X := E) at 12
| 13%nat => set (X := E) at 13
| _ => fail "ltac_set: arity not supported"
end.
```

## Testing Tactics

show tac executes a tactic tac that produces a result, and then display its result.

```coq
Tactic Notation "show" tactic(tac) :=
let R := tac in pose R.
```

dup N produces N copies of the current goal. It is useful for building examples on which to illustrate behaviour of tactics. dup is short for dup 2.

```coq
Lemma dup_lemma : P -> P -> P.
Proof using. auto. Qed.
```

```coq
Ltac dup_tactic N :=
match number_to_nat N with
| 0 => idtac
| S 0 => idtac
| S ?N' => apply dup_lemma; [ | dup_tactic N' ]
end.
```

```coq
Tactic Notation "dup" constr(N) :=
dup_tactic N.
Tactic Notation "dup" :=
dup 2.
```

## Testing evars and non-evars

is_not_evar E succeeds only if E is not an evar; it fails otherwise. It thus implements the negation of is_evar

```coq
Ltac is_not_evar E :=
first [ is_evar E; fail 1
| idtac ].
```

is_evar_as_bool E evaluates to true if E is an evar and to false otherwise.

```coq
Ltac is_evar_as_bool E :=
constr:(ltac:(first
[ is_evar E; exact true
| exact false ])).
```

## Check No Evar in Goal

```coq
Ltac check_noevar M :=
first [ has_evar M; fail 2 | idtac ].
```

```coq
Ltac check_noevar_hyp H :=
let T := type of H in check_noevar T.
```

```coq
Ltac check_noevar_goal :=
match goal with ?G => check_noevar G end.
```

## Helper Function for Introducing Evar

with_evar T (fun M tac) creates a new evar that can be used in the tactic tac under the name M.

```coq
Ltac with_evar_base T cont :=
let x := fresh "TEMP" in evar (x:T); cont x; subst x.
```

```coq
Tactic Notation "with_evar" constr(T) tactic(cont) :=
with_evar_base T cont.
```

## Tagging of Hypotheses

get_last_hyp tt is a function that returns the last hypothesis at the bottom of the context. It is useful to obtain the default name associated with the hypothesis, e.g. intro; let H := get_last_hyp tt in let H' := fresh "P" H in ...

```coq
Ltac get_last_hyp tt :=
match goal with
| H: _ |- _ => constr:(H)
end.
```

## More Tagging of Hypotheses

ltac_tag_subst is a specific marker for hypotheses which is used to tag hypotheses that are equalities to be substituted.

```coq
Definition ltac_tag_subst (A:Type) (x:A) := x.
```

ltac_to_generalize is a specific marker for hypotheses to be generalized.

```coq
Definition ltac_to_generalize (A:Type) (x:A) := x.
```

```coq
Ltac gen_to_generalize :=
repeat match goal with
| H: ltac_to_generalize _ _ => generalize H; clear H
end.
```

```coq
Ltac mark_to_generalize H :=
let T := type of H in
change T with (ltac_to_generalize T) in H.
```

## Deconstructing Terms

get_head E is a tactic that returns the head constant of the term E, ie, when applied to a term of the form P x1 ... xN it returns P. If E is not an application, it returns E. Warning: the tactic seems to loop in some cases when the goal is a product and one uses the result of this function.

```coq
Ltac get_head E :=
match E with
| ?P _ => constr:(P)
| _ => constr:(E)
end.
```

get_fun_arg E is a tactic that decomposes an application term E, ie, when applied to a term of the form X1 ... XN it returns a pair made of X1 ... X (N-1) and XN.

```coq
Ltac get_fun_arg E :=
match E with
| ?X1 ?X2 ?X3 ?X4 ?X5 ?X6 ?X7 ?X => constr:((X1 X2 X3 X4 X5 X6 X7, X))
| ?X1 ?X2 ?X3 ?X4 ?X5 ?X6 ?X => constr:((X1 X2 X3 X4 X5 X6, X))
| ?X1 ?X2 ?X3 ?X4 ?X5 ?X => constr:((X1 X2 X3 X4 X5, X))
| ?X1 ?X2 ?X3 ?X4 ?X => constr:((X1 X2 X3 X4, X))
| ?X1 ?X2 ?X3 ?X => constr:((X1 X2 X3, X))
| ?X1 ?X2 ?X => constr:((X1 X2, X))
| ?X1 ?X => constr:((X1, X))
end.
```

## Action at Occurrence and Action Not at Occurrence

ltac_action_at K of E do Tac isolates the K-th occurrence of E in the goal, setting it in the form P E for some named pattern P, then calls tactic Tac, and finally unfolds P. Syntax ltac_action_at K of E in H do Tac is also available.

```coq
Tactic Notation "ltac_action_at" constr(K) "of" constr(E) "do"
tactic(Tac) :=
let p := fresh "TEMP" in ltac_pattern E at K;
match goal with ?P _ => set (p:=P) end;
Tac; unfold p; clear p.
```

```coq
Tactic Notation "ltac_action_at" constr(K) "of" constr(E) "in" hyp(H)
"do" tactic(Tac) :=
let p := fresh "TEMP" in ltac_pattern E at K in H;
match type of H with ?P _ => set (p:=P) in H end;
Tac; unfold p in H; clear p.
```

protects E do Tac temporarily assigns a name to the expression E so that the execution of tactic Tac will not modify E. This is useful for instance to restrict the action of simpl.

```coq
Tactic Notation "protects" constr(E) "do" tactic(Tac) :=
(* let x := fresh "TEMP" in sets_eq x: E; T; subst x. *)
let x := fresh "TEMP" in let H := fresh "TEMP" in
set (X := E) in *; assert (H : X = E) by reflexivity;
clearbody X; Tac; subst x.

Tactic Notation "protects" constr(E) "do" tactic(Tac) "/" :=
protects E do Tac.
```

## An Alias for eq

eq' is an alias for eq to be used for equalities in inductive definitions, so that they don't get mixed with equalities generated by inversion.

```coq
Definition eq' := @eq.
```

```coq
Hint Unfold eq'.
```

```coq
Notation "x '=' y" := (@eq' _ x y)
(at level 70, y at next level).
```

## Common Tactics for Simplifying Goals Like intuition

```coq
Ltac jauto_set_hyps :=
repeat match goal with
| H: ?T _ =>
  match T with
  | _ => destruct H
  | a, _ => destruct H
  | _ => generalize H; clear H
  end
end.
```

```coq
Ltac jauto_set_goal :=
repeat match goal with
| a, _ => esplit
| _ => split
end.
```

```coq
Ltac jauto_set :=
intros; jauto_set_hyps;
intros; jauto_set_goal;
unfold not in *.
```

## Backward and Forward Chaining

### Application

```coq
Ltac old_refine f :=
  refine f. (* ; shelve_unifiable. *)
```

rapply is a tactic similar to eapply except that it is based on the refine tactics, and thus is strictly more powerful (at least in theory). In short, it is able to perform on-the-fly conversions when required for arguments to match, and it is able to instantiate existentials when required.

```coq
Tactic Notation "rapply" constr(t) :=
  first
  [ eexact (@t)
  | old_refine (@t)
  | old_refine (@t _)
  | old_refine (@t _ _)
  | old_refine (@t _ _ _)
  | old_refine (@t _ _ _ _)
  | old_refine (@t _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _ _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _ _ _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _ _ _ _ _ _ _ _ _)
  ].
```

The tactics applys_N T, where N is a natural number, provides a more efficient way of using applys T. It avoids trying out all possible arities, by specifying explicitly the arity of function T.

```coq
Tactic Notation "rapply_0" constr(t) :=
  old_refine (@t).
Tactic Notation "rapply_1" constr(t) :=
  old_refine (@t _).
Tactic Notation "rapply_2" constr(t) :=
  old_refine (@t _ _).
Tactic Notation "rapply_3" constr(t) :=
  old_refine (@t _ _ _).
Tactic Notation "rapply_4" constr(t) :=
  old_refine (@t _ _ _ _).
Tactic Notation "rapply_5" constr(t) :=
  old_refine (@t _ _ _ _ _).
Tactic Notation "rapply_6" constr(t) :=
  old_refine (@t _ _ _ _ _ _).
Tactic Notation "rapply_7" constr(t) :=
  old_refine (@t _ _ _ _ _ _ _).
```
