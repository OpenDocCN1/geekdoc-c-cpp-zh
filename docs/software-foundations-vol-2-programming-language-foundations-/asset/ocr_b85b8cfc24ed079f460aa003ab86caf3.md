```
specialize_build H Ei; fast_rm_inside Ei.
```

```
Tactic Notation "specialize" hyp(H) :=
specialize_base H (____).
```

```
Tactic Notation "specialize" hyp(H) constr(A) :=
specialize_base H A.
```

```
Tactic Notation "specialize" hyp(H) constr(A1) constr(A2) :=
specialize H (>> A1 A2).
```

```
Tactic Notation "specialize" hyp(H) constr(A1) constr(A2) constr(A3) :=
specialize H (>> A1 A2 A3).
```

```
Tactic Notation "specialize" hyp(H) constr(A1) constr(A2) constr(A3) constr(A4) :=
specialize H (>> A1 A2 A3 A4).
```

```
Tactic Notation "specialize" hyp(H) constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
specialize H (>> A1 A2 A3 A4 A5).
```

specialize_vars H is equivalent to specialize H __ ... __ with as many double underscore as the number of dependent arguments visible from the type of H. Note that no unfolding is currently being performed (this behavior might change in the future). The current implementation is restricted to the case where H is an existing hypothesis — TODO: generalize.

```
Ltac specialize_vars_base H :=
match type of H with
| ?P -> ?Q fail 1
| _:_ => specialize H __
end.
```

```
Ltac specialize_vars_base H :=
repeat (specialize_vars_base H).
```

```
Tactic Notation "specialize_var" hyp(H) :=
specialize_vars_base H.
```

```
Tactic Notation "specialize_var" hyp(H) :=
specialize_vars_base H.
```

# Experimental Tactics for Application

fapply is a version of apply based on forwards.

```
Tactic Notation "fapply" constr(E) :=
let H := fresh "TEMP" in forwards H: E;
first [ apply H | eapply H | rapply H | hnf; apply H
[ hnf; eapply H | applys H ].
(* --TODO: is applys redundant with rapply ? *)
```

sapply stands for "super apply". It tries apply,eapply,applys and fapply, and also tries to head-normalize the goal first.

```
Tactic Notation "sapply" constr(H) :=
first [ apply H | eapply H | rapply H | applys H
```