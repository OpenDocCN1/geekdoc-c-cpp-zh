# N-ary Existentials

```
(* Underlying implementation of . *)
Ltac get_term_existential_arity T :=
  match T with
  | x1 x2 x3 x4 x5 x6 x7 x8 _ constr:(8)
  | x1 x2 x3 x4 x5 x6 x7 _ constr:(7)
  | x1 x2 x3 x4 x5 x6 _ constr:(6)
  | x1 x2 x3 x4 x5 _ constr:(5)
  | x1 x2 x3 x4 _ constr:(4)
  | x1 x2 x3 _ constr:(3)
  | x1 x2 _ constr:(2)
  | x1 _ constr:(1)
  | _ ?T' get_term_existential_arity T'
  | let P := get_head T in
    let T' := eval unfold P in T in
      match T' with
      | T fail 1
      | _ get_term_existential_arity T'
      end
  end.
```

```
Ltac get_goal_existential_arity :=
  match goal with ?T get_term_existential_arity T end.
```

$T_1 \dots TN$ is a shorthand for $T_1; \dots ; TN$. It is intended to prove goals of the form exist X1 .. XN, P. If an argument provided is __ (double underscore), then an evar is introduced. T1 .. TN __ is equivalent to T1 .. TN __ __ __ with as many __ as possible.

```
Tactic Notation "exists_original" constr(T1) :=
  T1.
Tactic Notation "exists" constr(T1) :=
  match T1 with
  | ltac_wild esplit
  | ltac_wilds repeat esplit
  | _ T1
  end.
Tactic Notation "exists" constr(T1) constr(T2) :=
  T1; T2.
Tactic Notation "exists" constr(T1) constr(T2) constr(T3) :=
  T1; T2; T3.
Tactic Notation "exists" constr(T1) constr(T2) constr(T3) constr(T4)
:=
  T1; T2; T3; T4.
```