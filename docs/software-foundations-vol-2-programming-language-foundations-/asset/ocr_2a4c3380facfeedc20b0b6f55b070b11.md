```
Tactic Notation "destruct_if" :=
  let Eq := fresh "C" in destruct_if as Eq Eq.
Tactic Notation "destruct_if" "in" hyp(H) :=
  let Eq := fresh "C" in destruct_if in H as Eq Eq.
```

BROKEN since v8.5beta2. TODO: cleanup.

destruct_head_match performs a case analysis on the argument of the head pattern matching when the goal has the form match ?E with ... or match ?E with ... = _ or _ = match ?E with .... Due to the limits of Ltac, this tactic will not fail if a match does not occur. Instead, it might perform a case analysis on an unspecified subterm from the goal.

Warning: experimental.

```
Ltac find_head_match T :=
  match T with context [?E]
  match T with
  | E fail 1
  | _ constr:(E)
  end.
end
```

```
Ltac destruct_head_match_core cont :=
  match goal with
  | ?T1 = ?T2 first [ let E := find_head_match T1 in cont E
                      | let E := find_head_match T2 in cont E ]
  | ?T1   let E := find_head_match T1 in cont E
  end;
destruct_if_post.
```

```
Tactic Notation "destruct_head_match" "as" simple_intropattern(I) :=
  destruct_head_match_core ltac:(fun E => destruct E as I).
```

```
Tactic Notation "destruct_head_match" :=
  destruct_head_match_core ltac:(fun E => destruct E).
```

(**--provided for compatibility with remember *)

cases' E is similar to case_eq E except that it generates the equality in the context and not in the goal. The syntax cases' E as H allows specifying the name H of that hypothesis.

```
Tactic Notation "cases'" constr(E) "as" ident(H) :=
  let X := fresh "TEMP" in
  set (X := E) in *; def_to_eq X H E;
  destruct X.
```

```
Tactic Notation "cases'" constr(E) :=
  let x := fresh "Eq" in cases' E as H.
```

cases_if' is similar to cases' if except that it generates the symmetric equality.

```
Ltac cases_if_on' E Eq :=
  match type of E with
  | {_}+{_}   destruct E as [Eq|Eq]; try subst_hyp Eq
  | _         let X := fresh "TEMP" in
              sets_eq X Eq: E;
              destruct X
```