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
Ltac intro_subst_hyp ::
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

# Tactics to Work with Proof Irrelevance