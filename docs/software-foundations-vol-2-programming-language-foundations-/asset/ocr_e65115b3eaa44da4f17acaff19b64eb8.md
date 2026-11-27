```
```coq
| 1 constr:(equates_1)
| 2 constr:(equates_2)
| 3 constr:(equates_3)
| 4 constr:(equates_4)
| 5 constr:(equates_5)
| 6 constr:(equates_6)
end.
```
```

```
```coq
Ltac equates_one n :=
  let L := equates_lemma n in
  apply L.
```
```

```
```coq
Ltac equates_several E cont :=
  let all_pos := match type of E with
    | List.list Boxer constr::(E) =>
      constr::((boxer E)::nil)
  end in
  let rec go pos :=
    match pos with
    | nil cont tt =>
    | (boxer ?n)::?pos' => equates_one n; [ instantiate; go pos' | ]
  end in
  go all_pos.
```
```

```
```coq
Tactic Notation "equates" constr(E) :=
  equates_several E ltac:(fun _ idtac).
Tactic Notation "equates" constr(n1) constr(n2) :=
  equates (>> n1 n2).
Tactic Notation "equates" constr(n1) constr(n2) constr(n3) :=
  equates (>> n1 n2 n3).
Tactic Notation "equates" constr(n1) constr(n2) constr(n3) constr(n4)
:=
  equates (>> n1 n2 n3 n4).
```
```

applies_eq H i1 .. iK is the same as equates i1 .. iK followed by apply H on the first subgoal.

```
```coq
Tactic Notation "applys_eq" constr(H) constr(E) :=
  equates_several E ltac:(fun _ sapply H).
Tactic Notation "applys_eq" constr(H) constr(n1) constr(n2) :=
  applys_eq H (>> n1 n2).
Tactic Notation "applys_eq" constr(H) constr(n1) constr(n2)
constr(n3) :=
  applys_eq H (>> n1 n2 n3).
Tactic Notation "applys_eq" constr(H) constr(n1) constr(n2)
constr(n3) constr(n4) :=
  applys_eq H (>> n1 n2 n3 n4).
```
```

# Absurd Goals

false_goal replaces any goal by the goal False. Contrary to the tactic false (below), it