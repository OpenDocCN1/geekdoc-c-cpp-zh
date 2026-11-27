```
intros I1 I2 I3 I4 I5 I6 I7 I8.
Tactic Notation " " simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5)
simple_intropattern (I6) simple_intropattern (I7)
simple_intropattern (I8)
simple_intropattern (I9) :=
intros I1 I2 I3 I4 I5 I6 I7 I8 I9.
Tactic Notation " " simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5)
simple_intropattern (I6) simple_intropattern (I7)
simple_intropattern (I8)
simple_intropattern (I9) simple_intropattern (I10) :=
intros I1 I2 I3 I4 I5 I6 I7 I8 I9 I10.
```

(* ==> first introduces all non-dependent variables,
then behaves as intros. It unfolds the head of the goal using hnf
if there are not head visible quantifiers.

Remark: instances of Inhab are treated as non-dependent and
are introduced automatically. *)

(* NOTE: this tactic is later redefined for supporting Inhab *)

```
Ltac intro_nondeps_aux_special_intro G :=
fail.
```

```
Ltac intro_nondeps_aux is_already_hnf :=
match goal with
| (?P -> ?Q) idtac
| ?G _ _ intro_nondeps_aux_special_intro G;
intro; intro_nondeps_aux true
| ( _,_) intros ?; intro_nondeps_aux true
| _
match is_already_hnf with
| true idtac
| false hnf; intro_nondeps_aux true
end
end.
```

```
Ltac intro_nondeps tt := intro_nondeps_aux false.
```

```
Tactic Notation "=>" :=
intro_nondeps tt.
Tactic Notation "=>" simple_intropattern (I1) :=
=>; intros I1.
```

```
Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
:=
=>; intros I1 I2.
```

```
Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) :=
=>; intros I1 I2 I3.
```