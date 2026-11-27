
## LibTactics: A Collection of Handy General-Purpose Tactics

```
Tactic Notation "forwards" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) constr(A3) :=
  forwards I: (>> E0 A1 A2 A3).
```

```
Tactic Notation "forwards" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) :=
  forwards I: (>> E0 A1 A2 A3 A4).
```

```
Tactic Notation "forwards" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
  forwards I: (>> E0 A1 A2 A3 A4 A5).
```

forwards_nounfold I: E is like forwards I: E but does not unfold the head constant of E if there is no visible quantification or hypothesis in E. It is meant to be used mainly by tactics.

```
Tactic Notation "forwards_nounfold" simple_intropattern(I) ":"
  constr(Ei) :=
  let args := list_boxer_of Ei in
  let args := (eval simpl in (args ++ ((boxer __):nil))) in
  build_app args ltac:(fun R lets_base I R).
```

forwards_nounfold_then E ltac:(fun K ..) is like forwards E but it provides the resulting term to a continuation, under the name K.

```
Ltac forwards_nounfold_then Ei cont :=
  let args := list_boxer_of Ei in
  let args := (eval simpl in (args ++ ((boxer __):nil))) in
  build_app args cont.
```

applys (>> E0 E1 .. EN) instantiates lemma E0 on the arguments Ei (which may be wildcards __), and apply the resulting term to the current goal, using the tactic applys defined earlier on. applys E0 E1 E2 .. EN is also available.

```
Ltac applys_build Ei :=
  let args := list_boxer_of Ei in
  let args := args_unfold_head_if_not_product_but_params args in
  build_app args ltac:(fun R
  first [ apply R | eapply R | rapply R ]).
```

```
Ltac applys_base E :=
  match type of E with
  | list Boxer applys_build E
  | _ first [ apply R | apply applys_build E ]
  end; fast_rm_inside E.
```

```
Tactic Notation "applys" constr(E) :=
  applys_base E.
```

```
Tactic Notation "applys" constr(E0) constr(A1) :=
  applys (>> E0 A1).
```

```
Tactic Notation "applys" constr(E0) constr(A1) constr(A2) :=
  applys (>> E0 A1 A2).
```

```
Tactic Notation "applys" constr(E0) constr(A1) constr(A2) constr(A3)
:=
  applys (>> E0 A1 A2 A3).
```

```
Tactic Notation "applys" constr(E0) constr(A1) constr(A2) constr(A3)
constr(A4) :=
  applys (>> E0 A1 A2 A3 A4).
```

```
Tactic Notation "applys" constr(E0) constr(A1) constr(A2) constr(A3)
constr(A4) constr(A5) :=
  applys (>> E0 A1 A2 A3 A4 A5).
```

fapplys (>> E0 E1 .. EN) instantiates lemma E0 on the arguments Ei and on the argument __ meaning that all evars should be explicitly instantiated, and apply the resulting term to the current goal. fapplys E0 E1 E2 .. EN is also available.

```
Ltac fapplys_build Ei :=
  let args := list_boxer_of Ei in
  let args := (eval simpl in (args ++ ((boxer __):nil))) in
  let args := args_unfold_head_if_not_product_but_params args in
  build_app args ltac:(fun R apply R).
```

```
Tactic Notation "fapplys" constr(E0) := (* -- todo: use the tactic for that*)
  match type of E0 with
  | list Boxer fapplys_build E0
  | _ fapplys_build (>> E0)
  end.
```

```
Tactic Notation "fapplys" constr(E0) constr(A1) :=
  fapplys (>> E0 A1).
```

```
Tactic Notation "fapplys" constr(E0) constr(A1) constr(A2) :=
  fapplys (>> E0 A1 A2).
```

```
Tactic Notation "fapplys" constr(E0) constr(A1) constr(A2) constr(A3) :=
  fapplys (>> E0 A1 A2 A3).
```

```
Tactic Notation "fapplys" constr(E0) constr(A1) constr(A2) constr(A3)
constr(A4) :=
  fapplys (>> E0 A1 A2 A3 A4).
```

```
Tactic Notation "fapplys" constr(E0) constr(A1) constr(A2) constr(A3)
constr(A4) constr(A5) :=
  fapplys (>> E0 A1 A2 A3 A4 A5).
```

specializes H (>> E1 E2 .. EN) will instantiate hypothesis H on the arguments Ei (which may be wildcards __). If the last argument EN is __ (triple-underscore), then all arguments of H get instantiated.

```
Ltac specializes_build H Ei :=
  let H' := fresh "TEMP" in rename H into H';
  let args := list_boxer_of Ei in
  let args := (constr:((boxer H'):args) in
  let args := args_unfold_head_if_not_product args in
  build_app args ltac:(fun R lets H: R);
  clear H'.
```

```
Ltac specializes_base H Ei :=
  specialize_build H Ei; fast_rm_inside Ei.
```

```
Tactic Notation "specialize" hyp(H) :=
specialize_base H (____).
```

```
Tactic Notation "specialize" hyp(H) constr(A) :=
specialize_base H A.
```

```
Tactic Notation "specialize" hyp(H) constr(A1) constr(A2) :=
specialize H (>> A1 A2).
```

```
Tactic Notation "specialize" hyp(H) constr(A1) constr(A2) constr(A3) :=
specialize H (>> A1 A2 A3).
```

```
Tactic Notation "specialize" hyp(H) constr(A1) constr(A2) constr(A3) constr(A4) :=
specialize H (>> A1 A2 A3 A4).
```

```
Tactic Notation "specialize" hyp(H) constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
specialize H (>> A1 A2 A3 A4 A5).
```

specialize_vars H is equivalent to specialize H __ ... __ with as many double underscore as the number of dependent arguments visible from the type of H. Note that no unfolding is currently being performed (this behavior might change in the future). The current implementation is restricted to the case where H is an existing hypothesis - TODO: generalize.

```
Ltac specialize_vars_base H :=
match type of H with
| ?P -> ?Q => fail 1
| _:_ => specialize H __
end.
```

```
Ltac specialize_vars_base H :=
repeat (specialize_vars_base H).
```

```
Tactic Notation "specialize_var" hyp(H) :=
specialize_vars_base H.
```

```
Tactic Notation "specialize_var" hyp(H) :=
specialize_vars_base H.
```

## Experimental Tactics for Application

fapply is a version of apply based on forwards.

```
Tactic Notation "fapply" constr(E) :=
let H := fresh "TEMP" in forwards H: E;
first [ apply H | eapply H | rapply H | hnf; apply H
[ hnf; eapply H | applys H ].
(* --TODO: is applys redundant with rapply ? *)
```

sapply stands for "super apply". It tries apply,eapply,applys and fapply, and also tries to head-normalize the goal first.

```
Tactic Notation "sapply" constr(H) :=
first [ apply H | eapply H | rapply H | applys H
| hnf; apply H | hnf; eapply H | hnf; applys H |
| fapply H ].
```

## Adding Assumptions

lets_simpl H: E is the same as lets H: E except that it calls simpl on the hypothesis H.

lets_simpl: E is also provided.

```
Tactic Notation "lets_simpl" ident(H) ":" constr(E) :=
lets H: E; try simpl in H.
```

```
Tactic Notation "lets_simpl" ":" constr(T) :=
let H := fresh "TEMP" in lets_simpl H: T.
```

lets_hnf H: E is the same as lets H: E except that it calls hnf to set the definition in head normal form. lets_hnf: E is also provided.

```
Tactic Notation "lets_hnf" ident(H) ":" constr(E) :=
lets H: E; hnf in H.
```

```
Tactic Notation "lets_hnf" ":" constr(T) :=
let H := fresh "TEMP" in lets_hnf H: T.
```

puts X: E is a synonym for pose (X := E). Alternative syntax is puts: E.

```
Tactic Notation "puts" ident(X) ":" constr(E) :=
pose (X := E).
```

```
Tactic Notation "puts" ":" constr(E) :=
let X := fresh "X" in pose (X := E).
```

## Application of Tautologies

logic E, where E is a fact, is equivalent to assert H:E; [tauto | eapply H; clear H]. It is useful for instance to prove a conjunction [A B] by showing first [A] and then [A -> B], through the command [logic (forall A B, A -> (A -> B) -> A B)].

```
Ltac logic_base E cont :=
assert (H:E); [ cont tt | eapply H; clear H ].
```

```
Tactic Notation "logic" constr(E) :=
logic_base E ltac:(fun _ tauto).
```

## Application Modulo Equalities

The tactic equates replaces a goal of the form P x y z with a goal of the form P x ?a z and a subgoal ?a = y. The introduction of the evar ?a makes it possible to apply lemmas that would not apply to the original goal, for example a lemma of the form `nm, P n m, because x and y might be equal but not convertible.

Usage is equates i1 ... ik, where the indices are the positions of the arguments to be replaced by evars, counting from the right-hand side. If 0 is given as argument, then the entire
