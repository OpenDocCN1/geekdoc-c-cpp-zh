```
Ltac cases_if_on_tactic E Eq :=
cases_if_on_tactic_core E Eq; tryfalse; case_if_post Eq.
```

```
Tactic Notation "cases_if_on" constr(E) "as" simple_intropattern(EQ) :=
cases_if_on_tactic E Eq.
```

```
Tactic Notation "cases_if" "as" simple_intropattern(EQ) :=
match goal with
| context [if ?B then _ else _] cases_if_on B as Eq
| K: context [if ?B then _ else _] _ cases_if_on B as Eq
end.
```

```
Tactic Notation "cases_if" "in" hyp(H) "as" simple_intropattern(EQ) :=
match type of H with context [if ?B then _ else _]
cases_if_on B as Eq end.
```

```
Tactic Notation "cases_if" :=
let Eq := fresh "C" in cases_if as Eq.
```

```
Tactic Notation "cases_if" "in" hyp(H) :=
let Eq := fresh "C" in cases_if in H as Eq.
```

case_ifs is like repeat case_if

```
Ltac case_ifs_core :=
repeat case_if.
```

```
Tactic Notation "case_ifs" :=
case_ifs_core.
```

destruct_if looks for a pattern of the form if ?B then ?E_1 else ?E_2 in the goal, and
perform a case analysis on B by calling destruct B. It looks in the goal first, and otherwise in
the first hypothesis that contains an if statement.

```
Ltac destruct_if_post := tryfalse.
```

```
Tactic Notation "destruct_if"
"as" simple_intropattern(EQ1) simple_intropattern(EQ2) :=
match goal with
| context [if ?B then _ else _] destruct B as [EQ1|EQ2]
| K: context [if ?B then _ else _] _ destruct B as [EQ1|EQ2]
end;
destruct_if_post.
```

```
Tactic Notation "destruct_if" "in" hyp(H)
"as" simple_intropattern(EQ1) simple_intropattern(EQ2) :=
match type of H with context [if ?B then _ else _]
destruct B as [EQ1|EQ2] end;
destruct_if_post.
```

```
Tactic Notation "destruct_if" "as" simple_intropattern(EQ) :=
destruct_if as Eq Eq.
```

```
Tactic Notation "destruct_if" "in" hyp(H) "as" simple_intropattern(EQ)
:
destruct_if in H as Eq Eq.
```