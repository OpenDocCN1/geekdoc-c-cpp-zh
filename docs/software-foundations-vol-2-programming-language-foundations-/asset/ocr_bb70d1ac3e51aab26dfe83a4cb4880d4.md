```
Ltac splits_tactic N :=
  match N with
  | O => fail
  | S O => idtac
  | S ?N' => split; [| splits_tactic N']
  end.
```

```
Ltac unfold_goal_until_conjunction :=
  match goal with
  | _ => idtac
    progress (unfolds); unfold_goal_until_conjunction
  end.
```

```
Ltac get_term_conjunction_arity T :=
  match T with
  | _ _ _ _ _ _ _ _ => constr:(8)
  | _ _ _ _ _ _ _ => constr:(7)
  | _ _ _ _ _ _ => constr:(6)
  | _ _ _ _ _ => constr:(5)
  | _ _ _ _ => constr:(4)
  | _ _ _ => constr:(3)
  | _ _ => constr:(2)
  | _ => ?T'
    get_term_conjunction_arity T'
    let P := get_head T in
    let T' := eval unfold P in T in
    match T' with
    | T => fail 1
    | _ => get_term_conjunction_arity T'
    end
  end.
(* --TODO: warning this can loop... *)
```

```
Ltac get_goal_conjunction_arity :=
  match goal with ?T => get_term_conjunction_arity T end.
```

splits applies to a goal of the form (T1 .. TN) and destruct it into N subgoals T1 .. TN.

If the goal is not a conjunction, then it unfolds the head definition.

```
Tactic Notation "splits" :=
  unfold_goal_until_conjunction;
  let N := get_goal_conjunction_arity in
  splits_tactic N.
```

splits N is similar to splits, except that it will unfold as many definitions as necessary to obtain an N-ary conjunction.

```
Tactic Notation "splits" constr(N) :=
  let N := number_to_nat N in
  splits_tactic N.
```

# N-ary Conjunctions Deconstruction

Underlying implementation of destructs.

```
Ltac destructs_conjunction_tactic N T :=
  match N with
```