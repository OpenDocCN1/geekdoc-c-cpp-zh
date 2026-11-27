# # Hiding Hypotheses

```
(* Implementation *)

Definition ltsac_something (P:Type) (e:P) := e.

Notation "'Something'" :=
  (@ltsac_something _ _).

Lemma ltsac_something_eq : (e:Type),
  e = (@ltsac_something _ e).
Proof using. auto. Qed.

Lemma ltsac_something_hide : (e:Type),
  e - (@ltsac_something _ e).
Proof using. auto. Qed.

Lemma ltsac_something_show : (e:Type),
  (@ltsac_something _ e) -> e.
Proof using. auto. Qed.
```

hide_def x and show_def x can be used to hide/show the body of the definition x.

```
Tactic Notation "hide_def" hyp(x) :=
  let x' := constr:(x) in
  let T := eval unfold x in x' in
  change T with (@ltsac_something _ T) in x.

Tactic Notation "show_def" hyp(x) :=
  let x' := constr:(x) in
  let U := eval unfold x in x' in
  change U with @ltsac_something _ ?T
```

show_def unfolds Something in the goal

```
Tactic Notation "show_def" :=
  unfold ltsac_something.

Tactic Notation "show_def" "in" hyp(H) :=
  unfold ltsac_something in H.

Tactic Notation "show_def" "in" "*" :=
  unfold ltsac_something in *.
```

hide_defs and show_defs applies to all definitions

```
Tactic Notation "hide_defs" :=
  repeat match goal with H := ? _ _
  | @ltsac_something _ _ fail 1
  | _ change T with (@ltsac_something _ T) in H
  end.

Tactic Notation "show_defs" :=
  repeat match goal with H := (@ltsac_something _ ?T) _
  change (@ltsac_something _ T) with T in H end.
```