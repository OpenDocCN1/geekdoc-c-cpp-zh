# LibTactics: A Collection of Handy General-Purpose Tactics

```
simple_intropattern (I4) :=
inverts_tactic H ltac:(intros I1) ltac:(intros I2) ltac:(intros I3)
ltac:(intros I4) ltac:(intro) ltac:(intro).
Tactic Notation "inverts" "keep" hyp (H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern (I4)
simple_intropattern (I5) :=
inverts_tactic H ltac:(intros I1) ltac:(intros I2) ltac:(intros I3)
ltac:(intros I4) ltac:(intros I5) ltac:(intro).
Tactic Notation "inverts" "keep" hyp (H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern (I4)
simple_intropattern (I5) simple_intropattern(I6) :=
inverts_tactic H ltac:(intros I1) ltac:(intros I2) ltac:(intros I3)
ltac:(intros I4) ltac:(intros I5) ltac:(intros I6).
```

inverts H is same to inverts keep H except that it clears hypothesis H.

```
Tactic Notation "inverts" hyp (H) :=
inverts keep H; try clear H.
```

inverts H as X1 .. XN is the same as inverts keep H as X1 .. XN but it also clears the hypothesis H.

```
Tactic Notation "inverts_tactic" hyp (H) tactic (tac) :=
  let H' := fresh "TEMP" in rename H into H'; tac H'; clear H'.
Tactic Notation "inverts" hyp (H) "as" simple_intropattern(I1) :=
  invert_tactic H (fun H inverts keep H as I1).
Tactic Notation "inverts" hyp (H) "as" simple_intropattern(I1)
simple_intropattern(I2) :=
  invert_tactic H (fun H inverts keep H as I1 I2).
Tactic Notation "inverts" hyp (H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3) :=
  invert_tactic H (fun H inverts keep H as I1 I2 I3).
Tactic Notation "inverts" hyp (H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4) :=
  invert_tactic H (fun H inverts keep H as I1 I2 I3 I4).
Tactic Notation "inverts" hyp (H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4)
simple_intropattern(I5) :=
  invert_tactic H (fun H inverts keep H as I1 I2 I3 I4 I5).
Tactic Notation "inverts" hyp (H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4)
simple_intropattern(I5) simple_intropattern(I6) :=
  invert_tactic H (fun H inverts keep H as I1 I2 I3 I4 I5 I6).
```