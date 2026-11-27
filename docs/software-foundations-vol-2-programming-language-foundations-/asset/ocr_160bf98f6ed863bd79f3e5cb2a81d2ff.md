Suppose instead that we add the following new rule to the typing relation:

```
Gamma   t1   Bool
Gamma   t2   Bool
-----------
Gamma   t1 t2   Bool   (T_FunnyApp)
```

Which of the following properties of the STLC remain true in the presence of this rule? For each one, write either "remains true" or else "becomes false." If a property becomes false, give a counterexample.

+   - Determinism of step
+     (* FILL IN HERE *)
+   - Progress
+     (* FILL IN HERE *)
+   - Preservation
+     (* FILL IN HERE *)

# Exercise: 2 stars, standard, optional (stlc_variation7)

Suppose we add the following new rule to the typing relation of the STLC:

```
\x:Bool.t   Bool   (T_FunnyAbs)
```

Which of the following properties of the STLC remain true in the presence of this rule? For each one, write either "remains true" or else "becomes false." If a property becomes false, give a counterexample.

+   - Determinism of step
+     (* FILL IN HERE *)
+   - Progress
+     (* FILL IN HERE *)
+   - Preservation
+     (* FILL IN HERE *)

End StlcProp.

# Exercise: STLC with Arithmetic

To see how the STLC might function as the core of a real programming language, let's extend it with a concrete base type of numbers and some constants and primitive operators.

```
Module STLCArith.
Import STLC.
```

To types, we add a base type of natural numbers (and remove booleans, for brevity).