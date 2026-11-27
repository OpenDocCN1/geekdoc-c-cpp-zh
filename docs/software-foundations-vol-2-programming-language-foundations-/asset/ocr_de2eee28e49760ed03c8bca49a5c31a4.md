```
S_1 <: T_1   S_2 <: T_2
--------------------- (S_Arrow)
  S_1 -> S_2 <: T_1 -> T_2
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_variations : option (nat*string) := None.
```

# # Exercise: Adding Products

# ## Exercise: 5 stars, standard (products)

Adding pairs, projections, and product types to the system we have defined is a relatively straightforward matter. Carry out this extension by modifying the definitions and proofs above:

+   - Add constructors for pairs, first and second projections, and product types to the definitions of `ty` and `tm`, and extend the surrounding definitions accordingly (refer to chapter MoreSTLC):
+     - value relation
+     - substitution
+     - operational semantics
+     - typing relation

+   - Extend the subtyping relation with this rule:

```
S_1 <: T_1   S_2 <: T_2
--------------------- (S_Prod)
  S_1 * S_2 <: T_1 * T_2
```

+   - Extend the proofs of progress, preservation, and all their supporting lemmas to deal with the new constructs. (You'll also need to add a couple of completely new lemmas.)

```
(* FILL IN HERE *)
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_products : option (nat*string) := None.
```

```
(* Fri Feb 8 06:31:30 EST 2019 *)
```