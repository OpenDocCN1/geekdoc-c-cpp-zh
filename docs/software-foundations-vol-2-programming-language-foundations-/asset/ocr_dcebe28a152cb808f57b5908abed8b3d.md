```
(* FILL IN HERE *)
```

+   • Preservation

```
(* FILL IN HERE *)
```

```
(* Do not modify the following line: *)
```

```
Definition manual_grade_for_stlc_variation1 : option (nat*string) :=
None.
```

# Exercise: 2 stars, standard (stlc_variation2)

Suppose instead that we add a new term foo with the following reduction rules:

```
(\x:A. x) --> foo   (ST_Ffoo1)
foo --> tru        (ST_Ffoo2)
```

Which of the following properties of the STLC remain true in the presence of this rule? For each one, write either "remains true" or else "becomes false." If a property becomes false, give a counterexample.

+   • Determinism of step

```
(* FILL IN HERE *)
```

+   • Progress

```
(* FILL IN HERE *)
```

+   • Preservation

```
(* FILL IN HERE *)
```

```
(* Do not modify the following line: *)
```

```
Definition manual_grade_for_stlc_variation2 : option (nat*string) :=
None.
```

# Exercise: 2 stars, standard (stlc_variation3)

Suppose instead that we remove the rule ST_App1 from the step relation. Which of the following properties of the STLC remain true in the presence of this rule? For each one, write either "remains true" or else "becomes false." If a property becomes false, give a counterexample.

+   • Determinism of step

```
(* FILL IN HERE *)
```

+   • Progress

```
(* FILL IN HERE *)
```

+   • Preservation

```
(* FILL IN HERE *)
```