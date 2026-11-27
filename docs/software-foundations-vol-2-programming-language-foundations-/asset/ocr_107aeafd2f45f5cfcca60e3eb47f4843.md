goal.

```
Tactic Notation "intros_all" :=
repeat intro.
```

intros_hnf introduces an hypothesis and sets in head normal form

```
Tactic Notation "intro_hnf" :=
intro; match goal with H: _ _ hnf in H end.
```

# Introduction using  and ==>>

> (* I_1 .. IN is the same as intros I_1 .. IN *)

```
Ltac ltac_intros_post := idtac.
```

```
Tactic Notation " " :=
intros I_1.
Tactic Notation " " simple_intropattern (I_1) :=
intros I_1.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
:=
intros I_1 I_2.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) :=
intros I_1 I_2 I_3.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) simple_intropattern (I_4) :=
intros I_1 I_2 I_3 I_4.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) simple_intropattern (I_4)
simple_intropattern (I_5) :=
intros I_1 I_2 I_3 I_4 I_5.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) simple_intropattern (I_4)
simple_intropattern (I_5)
simple_intropattern (I_6) :=
intros I_1 I_2 I_3 I_4 I_5 I_6.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) simple_intropattern (I_4)
simple_intropattern (I_5)
simple_intropattern (I_6) simple_intropattern (I_7) :=
intros I_1 I_2 I_3 I_4 I_5 I_6 I_7.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) simple_intropattern (I_4)
simple_intropattern (I_5)
simple_intropattern (I_6) simple_intropattern (I_7)
simple_intropattern (I_8) :=
```