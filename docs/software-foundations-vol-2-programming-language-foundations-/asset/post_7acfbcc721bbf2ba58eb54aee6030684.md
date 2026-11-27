
below hypothesis H.

```
Tactic Notation "substs" "below" "body" constr(M) :=
  substs_below M.
```

substs below H applies subst on all equalities that appear in the context below the hypothesis named H. Note that the current implementation is technically incorrect since it will confuse different hypotheses with the same body.

```
Tactic Notation "substs" "below" hyp(H) :=
  match type of H with ?M => substs below body M end.
```

subst_hyp H substitutes the equality contained in the first hypothesis from the context.

```
Ltac intro_subst_hyp := fail. (* definition further on *)
```

subst_hyp H substitutes the equality contained in H.

```
Ltac subst_hyp_base H :=
  match type of H with
  | (?_ -> ?_) = (?_ -> ?_) => injection H; clear H; do 4
    intro_subst_hyp
  | (?_ -> ?_) = (?_ -> ?_) => injection H; clear H; do 4
    intro_subst_hyp
  | (?_ -> ?_) = (?_ -> ?_) => injection H; clear H; do 3 intro_subst_hyp
  | (?_ -> ?_) = (?_ -> ?_) => injection H; clear H; do 2 intro_subst_hyp
  | ?x = ?x => clear H
  | ?x = ?y => first [ subst x | subst y ]
  end.
```

```
Tactic Notation "subst_hyp" hyp(H) := subst_hyp_base H.
```

```
Ltac intro_subst_hyp :=
  let H := fresh "TEMP" in intros H; subst_hyp H.
```

intro_subst is a shorthand for intro H; subst_hyp H: it introduces and substitutes the equality at the head of the current goal.

```
Tactic Notation "intro_subst" :=
  let H := fresh "TEMP" in intros H; subst_hyp H.
```

subst_local substitutes all local definition from the context

```
Ltac subst_local :=
  repeat match goal with H:=_ => _ => subst H end.
```

subst_eq E takes an equality x = t and replace x with t everywhere in the goal

```
Ltac subst_eq_base E :=
  let H := fresh "TEMP" in lets H: E; subst_hyp H.
```

```
Tactic Notation "subst_eq" constr(E) :=
  subst_eq_base E.
```

## Tactics to Work with Proof Irrelevance

```
Require Import Proofirrelevance.
```

pi_rewrite E replaces E of type Prop with a fresh unification variable, and is thus a practical way to exploit proof irrelevance, without writing explicitly rewrite (proof_irrelevance E E'). Particularly useful when E' is a big expression.

```
Ltac pi_rewrite_base E rewrite_tac :=
  let E' := fresh "TEMP" in let T := type of E in evar (E':T);
  rewrite_tac (@proof_irrelevance _ E E'); subst E'.
```

```
Tactic Notation "pi_rewrite" constr(E) :=
  pi_rewrite_base E ltac:(fun X => rewrite X).
```

```
Tactic Notation "pi_rewrite" constr(E) "in" hyp(H) :=
  pi_rewrite_base E ltac:(fun X => rewrite X in H).
```

## Proving Equalities

Note: current implementation only supports up to arity 5

fequal is a variation on f_equal which has a better behaviour on equalities between n-ary tuples.

```
Ltac fequal_base :=
  let go := f_equal; [ fequal_base | ] in
  match goal with
  | (_, _, _) = (_, _, _) => go
  | (_, _, _, _) = (_, _, _, _) => go
  | (_, _, _, _, _) = (_, _, _, _, _) => go
  | (_, _, _, _, _, _) = (_, _, _, _, _, _) => go
  | _ => f_equal
end.
```

```
Tactic Notation "fequal" :=
  fequal_base.
```

fequals is the same as fequal except that it tries and solve all trivial subgoals, using reflexivity and congruence (as well as the proof-irrelevance principle). fequals applies to goals of the form f x1 .. xN = f y1 .. yN and produces some subgoals of the form xi = yi.

```
Ltac fequal_post :=
  first [ reflexivity | congruence | apply proof_irrelevance | idtac ].
```

```
Tactic Notation "fequals" :=
  fequal; fequal_post.
```

fequals_rec calls fequals recursively. It is equivalent to repeat (progress fequals).

```
Tactic Notation "fequals_rec" :=
  repeat (progress fequals).
```

## Inversion

### Basic Inversion

invert keep H is same to inversion H except that it puts all the facts obtained in the goal. The keyword keep means that the hypothesis H should not be removed.

```
Tactic Notation "invert" "keep" hyp(H) :=
pose ltac_mark; inversion H; gen_until_mark.
```

invert keep H as X1 .. XN is the same as inversion H as ... except that only hypotheses which are not variable need to be named explicitly, in a similar fashion as intro is used to name only hypotheses.

```
Tactic Notation "invert" "keep" hyp(H) "as" simple_intropattern(I1) :=
invert keep H; intro I1.
Tactic Notation "invert" "keep" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) :=
invert keep H; intro I1 I2.
Tactic Notation "invert" "keep" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3) :=
invert keep H; intro I1 I2 I3.
```

invert H is same to inversion H except that it puts all the facts obtained in the goal and clears hypothesis H. In other words, it is equivalent to invert keep H; clear H.

```
Tactic Notation "invert" hyp(H) :=
invert keep H; clear H.
```

invert H as X1 .. XN is the same as invert keep H as X1 .. XN but it also clears hypothesis H.

```
Tactic Notation "invert_tactic" hyp(H) tactic(tac) :=
let H' := fresh "TEMP" in rename H into H'; tac H'; clear H'.
Tactic Notation "invert" hyp(H) "as" simple_intropattern(I1) :=
invert_tactic H (fun H => invert keep H as I1).
Tactic Notation "invert" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) :=
invert_tactic H (fun H => invert keep H as I1 I2).
Tactic Notation "invert" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3) :=
invert_tactic H (fun H => invert keep H as I1 I2 I3).
```

### Inversion with Substitution

Our inversion tactics is able to get rid of dependent equalities generated by inversion, using proof irrelevance.

```
(* --
we do not import Eqdep because it imports nasty hints automatically
From TLC Require Import Eqdep. *)
```

```
Axiom inj_pair2 :
(* is in fact derivable from the axioms in LibAxiom.v *)
(U : Type) (P : U -> Type) (p : U) (x y : P p),
existT P p x = existT P p y -> x = y.
(* Proof using. apply Eqdep.EqdepTheory.inj_pair2. Qed. *)
```

```
Ltac inverts_tactic H i1 i2 i3 i4 i5 i6 :=
let rec go i1 i2 i3 i4 i5 i6 :=
match goal with
| (ltac_mark _) intros _
| (?x = ?y -> _) let H := fresh "TEMP" in intro H;
first [ subst x | subst y ];
go i1 i2 i3 i4 i5 i6
| (existT ?P ?Px = existT ?P ?Py ?y -> _)
let H := fresh "TEMP" in intro H;
generalize (@inj_pair2 _ P p x y H);
clear H; go i1 i2 i3 i4 i5 i6
| (?P -> ?Q) i1; go i2 i3 i4 i5 i6 ltac:(intro)
| (_, _) intro; go i1 i2 i3 i4 i5 i6
end in
generalize ltac_mark; invert keep H; go i1 i2 i3 i4 i5 i6;
unfold eq' in *.
```

inverts keep H is same to invert keep H except that it applies subst to all the equalities generated by the inversion.

```
Tactic Notation "inverts" "keep" hyp(H) :=
inverts_tactic H ltac:(intro) ltac:(intro) ltac:(intro)
ltac:(intro) ltac:(intro) ltac:(intro).
```

inverts keep H as X1 .. XN is the same as invert keep H as X1 .. XN except that it applies subst to all the equalities generated by the inversion

```
Tactic Notation "inverts" "keep" hyp(H) "as" simple_intropattern(I1)
:=
inverts_tactic H ltac:(intros I1)
ltac:(intro) ltac:(intro) ltac:(intro) ltac:(intro) ltac:(intro).
```

```
Tactic Notation "inverts" "keep" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) :=
inverts_tactic H ltac:(intros I1) ltac:(intros I2)
ltac:(intro) ltac:(intro) ltac:(intro) ltac:(intro).
```

```
Tactic Notation "inverts" "keep" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3) :=
inverts_tactic H ltac:(intros I1) ltac:(intros I2) ltac:(intros I3)
ltac:(intro) ltac:(intro) ltac:(intro) ltac:(intro).
```

## LibTactics: A Collection of Handy General-Purpose Tactics

```
Tactic Notation "inverts" "keep" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4) :=
inverts_tactic H ltac:(intros I1) ltac:(intros I2) ltac:(intros I3)
ltac:(intros I4) ltac:(intro) ltac:(intro).
Tactic Notation "inverts" "keep" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4)
simple_intropattern(I5) :=
inverts_tactic H ltac:(intros I1) ltac:(intros I2) ltac:(intros I3)
ltac:(intros I4) ltac:(intros I5) ltac:(intro).
Tactic Notation "inverts" "keep" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4)
simple_intropattern(I5) simple_intropattern(I6) :=
inverts_tactic H ltac:(intros I1) ltac:(intros I2) ltac:(intros I3)
ltac:(intros I4) ltac:(intros I5) ltac:(intros I6).
```

inverts H is same to inverts keep H except that it clears hypothesis H.

```
Tactic Notation "inverts" hyp(H) :=
inverts keep H; try clear H.
```

inverts H as X1 .. XN is the same as inverts keep H as X1 .. XN but it also clears the hypothesis H.

```
Tactic Notation "inverts_tactic" hyp(H) tactic(tac) :=
  let H' := fresh "TEMP" in rename H into H'; tac H'; clear H'.
Tactic Notation "inverts" hyp(H) "as" simple_intropattern(I1) :=
  invert_tactic H (fun H => inverts keep H as I1).
Tactic Notation "inverts" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) :=
  invert_tactic H (fun H => inverts keep H as I1 I2).
Tactic Notation "inverts" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3) :=
  invert_tactic H (fun H => inverts keep H as I1 I2 I3).
Tactic Notation "inverts" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4) :=
  invert_tactic H (fun H => inverts keep H as I1 I2 I3 I4).
Tactic Notation "inverts" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4)
simple_intropattern(I5) :=
  invert_tactic H (fun H => inverts keep H as I1 I2 I3 I4 I5).
Tactic Notation "inverts" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4)
simple_intropattern(I5) simple_intropattern(I6) :=
  invert_tactic H (fun H => inverts keep H as I1 I2 I3 I4 I5 I6).
```
