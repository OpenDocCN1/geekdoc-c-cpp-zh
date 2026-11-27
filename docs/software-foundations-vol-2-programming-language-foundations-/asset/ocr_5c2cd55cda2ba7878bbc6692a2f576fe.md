```
Tactic Notation "exists" constr(T1) constr(T2) constr(T3) constr(T4)
constr (T5) :=
T1; T2; T3; T4; T5.
```

```
Tactic Notation "exists" constr(T1) constr(T2) constr(T3) constr(T4)
constr (T5) constr (T6) :=
T1; T2; T3; T4; T5; T6.
```

For compatibility with Coq syntax,
T1, .., TN is also provided.

```
Tactic Notation "exists" constr(T1) "," constr(T2) :=
T1 T2.
```

```
Tactic Notation "exists" constr(T1) "," constr(T2) "," constr(T3) :=
T1 T2 T3.
```

```
Tactic Notation "exists" constr(T1) "," constr(T2) "," constr(T3) ","
constr (T4) :=
T1 T2 T3 T4.
```

```
Tactic Notation "exists" constr(T1) "," constr(T2) "," constr(T3) ","
constr (T4) ","
constr (T5) :=
T1 T2 T3 T4 T5.
```

```
Tactic Notation "exists" constr(T1) "," constr(T2) "," constr(T3) ","
constr (T4) "," 
constr (T5) "," constr(T6) :=
T1 T2 T3 T4 T5 T6.
```

(* The tactic exists__ N is short for __ ... __
with N double-underscores. The tactic is equivalent
to calling exists__ N, where the value of N is obtained
by counting the number of existentials syntactically present
at the head of the goal. The behaviour of differs
from that of __ is the case where the goal is a
definition which yields an existential only after unfolding. *)

```
Tactic Notation "exists__" constr(N) :=
let rec aux N :=
match N with
| 0 => idtac
| S ?N' => esplit; aux N'
end in
let N := number_to_nat N in aux N.
```

```
(* --TODO: deprecated *)
```

```
Tactic Notation "exists__" :=
let N := get_goal_existential_arity in
exists__ N.
```

```
(* --TODO: does not seem to work *)
```

```
Tactic Notation "exists" :=
exists__.
```

```
(* --TODO: exists_all is the new syntax for exists__ *)
```

```
Tactic Notation "exists all" := exists .
```