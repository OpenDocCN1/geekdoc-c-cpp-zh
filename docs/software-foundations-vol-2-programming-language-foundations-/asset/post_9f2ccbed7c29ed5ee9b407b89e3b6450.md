
## Decidable Equality

decides_equality is the same as decide equality except that it is able to unfold definitions at head of the current goal.

```coq
Ltac decides_equality_tactic :=
  first [ decide equality | progress (unfolds); decides_equality_tactic
  ].
```

```coq
Tactic Notation "decides_equality" :=
  decides_equality_tactic.
```

## Equivalence

iff H can be used to prove an equivalence P <-> Q and name H the hypothesis obtained in each case. The syntaxes iff and iff H1 H2 are also available to specify zero or two names. The tactic iff <- H swaps the two subgoals, i.e. produces (Q -> P) as first subgoal.

```coq
Lemma iff_intro_swap : (P Q : Prop),
  (Q -> P) -> (P -> Q) -> (P <-> Q).
Proof using. intuition. Qed.
```

```coq
Tactic Notation "iff" simple_intropattern(H1) simple_intropattern(H2)
:=
  split; [ intros H1 | intros H2 ].
```

```coq
Tactic Notation "iff" simple_intropattern(H) :=
  iff H H.
```

```coq
Tactic Notation "iff" :=
  let H := fresh "H" in iff H.
```

```coq
Tactic Notation "iff" "<-" simple_intropattern(H1)
  simple_intropattern(H2) :=
  apply iff_intro_swap; [ intros H1 | intros H2 ].
```

```coq
Tactic Notation "iff" "<-" simple_intropattern(H) :=
  iff <- H H.
```

```coq
Tactic Notation "iff" "<-" :=
  let H := fresh "H" in iff <- H.
```

## N-ary Conjunctions and Disjunctions

### N-ary Conjunctions Splitting in Goals

Underlying implementation of splits.

```coq
Ltac splits_tactic N :=
  match N with
  | O => fail
  | S O => idtac
  | S ?N' => split; [| splits_tactic N']
  end.
```

```coq
Ltac unfold_goal_until_conjunction :=
  match goal with
  | _ => progress (unfolds); unfold_goal_until_conjunction
  end.
```

```coq
Ltac get_term_conjunction_arity T :=
  match T with
  | _ _ _ _ _ _ _ _ => constr:(8)
  | _ _ _ _ _ _ _ => constr:(7)
  | _ _ _ _ _ _ => constr:(6)
  | _ _ _ _ _ => constr:(5)
  | _ _ _ _ => constr:(4)
  | _ _ _ => constr:(3)
  | _ _ => constr:(2)
  | _ ?T' =>
    let P := get_head T in
    let T' := eval unfold P in T in
    match T' with
    | T => fail 1
    | _ => get_term_conjunction_arity T'
    end
  end.
(* --TODO: warning this can loop... *)
```

```coq
Ltac get_goal_conjunction_arity :=
  match goal with ?T => get_term_conjunction_arity T end.
```

splits applies to a goal of the form (T1 .. TN) and destruct it into N subgoals T1 .. TN.

If the goal is not a conjunction, then it unfolds the head definition.

```coq
Tactic Notation "splits" :=
  unfold_goal_until_conjunction;
  let N := get_goal_conjunction_arity in
  splits_tactic N.
```

splits N is similar to splits, except that it will unfold as many definitions as necessary to obtain an N-ary conjunction.

```coq
Tactic Notation "splits" constr(N) :=
  let N := number_to_nat N in
  splits_tactic N.
```

## N-ary Conjunctions Deconstruction

Underlying implementation of destructs.

```coq
Ltac destructs_conjunction_tactic N T :=
  match N with
  | 2 => destruct T as [? ?]
  | 3 => destruct T as [? [? ?]]
  | 4 => destruct T as [? [? ? ?]]
  | 5 => destruct T as [? [? [? ? ?]]]
  | 6 => destruct T as [? [? [? [? [? ?]]]]]
  | 7 => destruct T as [? [? [? [? [? [? ?]]]]]]
  end.
```

destructs T allows destructing a term T which is a N-ary conjunction. It is equivalent to destruct T as (H1 .. HN), except that it does not require to manually specify N different names.

```coq
Tactic Notation "destructs" constr(T) :=
  let TT := type of T in
  let N := get_term_conjunction_arity TT in
  destructs_conjunction_tactic N T.
```

destructs N T is equivalent to destruct T as (H1 .. HN), except that it does not require to manually specify N different names. Remark that it is not restricted to N-ary conjunctions.

```coq
Tactic Notation "destructs" constr(N) constr(T) :=
  let N := number_to_nat N in
  destructs_conjunction_tactic N T.
```

## Proving goals which are N-ary disjunctions

### Understanding implementation of branch.

```coq
Ltac branch_tactic K N :=
  match constr:((K,N)) with
  | (_,0) => fail 1
  | (0,_) => fail 1
  | (1,1) => idtac
  | (1,_) => idtac
  | (_,1) => fail 1
  | (S ?K', S ?N') => right; branch_tactic K' N'
  end.
```

```coq
Ltac unfold_goal_until_disjunction :=
  match goal with
  | _ => progress (unfolds); unfold_goal_until_disjunction
  end.
```

```coq
Ltac get_term_disjunction_arity T :=
  match T with
  | _ _ _ _ _ _ _ => constr:(8)
  | _ _ _ _ _ _ => constr:(7)
  | _ _ _ _ _ => constr:(6)
  | _ _ _ _ => constr:(5)
  | _ _ _ => constr:(4)
  | _ _ => constr:(3)
  | _ => constr:(2)
  | _ ?T' => get_term_disjunction_arity T'
  | _ =>
    let P := get_head T in
    let T' := eval unfold P in T in
    match T' with
    | T => fail 1
    | _ => get_term_disjunction_arity T'
    end
  end.
```

```coq
Ltac get_goal_disjunction_arity :=
  match goal with ?T => get_term_disjunction_arity T end.
```

branch N applies to a goal of the form P_1 ... PK ... PN and leaves the goal PK. It is only able to unfold the head definition (if there is one), but for more complex unfolding one should use the tactic branch K of N.

```coq
Tactic Notation "branch" constr(K) :=
  let K := number_to_nat K in
  unfold_goal_until_disjunction;
  let N := get_goal_disjunction_arity in
  branch_tactic K N.
```

branch K of N is similar to branch K except that the arity of the disjunction N is given manually, and so this version of the tactic is able to unfold definitions. In other words, applies to a goal of the form P_1 ... PK ... PN and leaves the goal PK.

```coq
Tactic Notation "branch" constr(K) "of" constr(N) :=
  let N := number_to_nat N in
  let K := number_to_nat K in
  branch_tactic K N.
```

## N-ary Disjunction Deconstruction

### Underlying implementation of branches.

```coq
Ltac destructs_disjunction_tactic N T :=
  match N with
  | 2 => destruct T as [? | ?]
  | 3 => destruct T as [? | [? | [? | ?]]]
  | 4 => destruct T as [? | [? | [? | ?]]]
  | 5 => destruct T as [? | [? | [? | [? | [? | ?]]]]]
  end.
```

branches T allows destructing a term T which is a N-ary disjunction. It is equivalent to destruct T as [ H_1 .. | H_N ] , and produces N subgoals corresponding to the N possible cases.

```coq
Tactic Notation "branches" constr(T) :=
  let TT := type of T in
  let N := get_term_disjunction_arity TT in
  destructs_disjunction_tactic N T.
```

branches N T is the same as branches T except that the arity is forced to N. This version is useful to unfold definitions on the fly.

```coq
Tactic Notation "branches" constr(N) constr(T) :=
  let N := number_to_nat N in
  destructs_disjunction_tactic N T.
```

branches automatically finds a hypothesis h that is a disjunction and destructs it.

```coq
Tactic Notation "branches" :=
  match goal with h: _ _ _ => branches h end.
```

## N-ary Existentials

```coq
(* Underlying implementation of . *)
Ltac get_term_existential_arity T :=
  match T with
  | x1 x2 x3 x4 x5 x6 x7 x8 _ => constr:(8)
  | x1 x2 x3 x4 x5 x6 x7 _ => constr:(7)
  | x1 x2 x3 x4 x5 x6 _ => constr:(6)
  | x1 x2 x3 x4 x5 _ => constr:(5)
  | x1 x2 x3 x4 _ => constr:(4)
  | x1 x2 x3 _ => constr:(3)
  | x1 x2 _ => constr:(2)
  | x1 _ => constr:(1)
  | _ ?T' => get_term_existential_arity T'
  | _ =>
    let P := get_head T in
    let T' := eval unfold P in T in
    match T' with
    | T => fail 1
    | _ => get_term_existential_arity T'
    end
  end.
```

```coq
Ltac get_goal_existential_arity :=
  match goal with ?T => get_term_existential_arity T end.
```

$T_1 \dots TN$ is a shorthand for $T_1; \dots ; TN$. It is intended to prove goals of the form exist X1 .. XN, P. If an argument provided is __ (double underscore), then an evar is introduced. T1 .. TN __ is equivalent to T1 .. TN __ __ __ with as many __ as possible.

```coq
Tactic Notation "exists_original" constr(T1) :=
  T1.
Tactic Notation "exists" constr(T1) :=
  match T1 with
  | ltac_wild => esplit
  | ltac_wilds => repeat esplit
  | _ => T1
  end.
Tactic Notation "exists" constr(T1) constr(T2) :=
  T1; T2.
Tactic Notation "exists" constr(T1) constr(T2) constr(T3) :=
  T1; T2; T3.
Tactic Notation "exists" constr(T1) constr(T2) constr(T3) constr(T4)
:=
  T1; T2; T3; T4.
