# Existentials and conjunctions in hypotheses

unpack or unpack H destructs conjunctions and existentials in all or one hypothesis.

```
Ltac unpack_core :=
  repeat match goal with
  | H: _ -- _ destruct H
  | H: (varname: _) -- _ =>
    (* kludge to preserve the name of the quantified variable *)
    let name := fresh varname in
    destruct H as [name ?]
  end.
```

```
Ltac unpack_hypothesis H :=
  try match type of H with
  | _ =>
    let h1 := fresh "TEMP" in
    let h2 := fresh "TEMP" in
    destruct H as [ h1 h2 ];
    unpack_hypothesis h1;
    unpack_hypothesis h2
  | (varname: _) , _ =>
    (* kludge to preserve the name of the quantified variable *)
    let name := fresh varname in
    let body := fresh "TEMP" in
    destruct H as [name body];
    unpack_hypothesis body
  end.
```

```
Tactic Notation "unpack" :=
  unpack_core.
Tactic Notation "unpack" constr(H) :=
  unpack_hypothesis H.
```

# Tactics to Prove Typeclass Instances

typeclass is an automation tactic specialized for finding typeclass instances.

```
Tactic Notation "typeclass" :=
  let go _ := eauto with typeclass_instances in
  solve [ go tt | constructor; go tt ].
```

solve_typeclass is a simpler version of typeclass, to use in hint tactics for resolving instances

```
Tactic Notation "solve_typeclass" :=
  solve [ eauto with typeclass_instances ].
```