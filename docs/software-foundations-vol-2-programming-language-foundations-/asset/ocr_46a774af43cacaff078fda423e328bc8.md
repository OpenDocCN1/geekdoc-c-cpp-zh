+   1) {{ ? }} SKIP {{ X = 5 }}
+   2) {{ ? }} X ::= Y + Z {{ X = 5 }}
+   3) {{ ? }} X ::= Y {{ X = Y }}
+   4) {{ ? }}
+      TEST X = 0 THEN Y ::= Z + 1 ELSE Y ::= W + 2 FI
+      {{ Y = 5 }}
+   5) {{ ? }}
+      X ::= 5
+      {{ X = 0 }}
+   6) {{ ? }}
+      WHILE true DO X ::= 0 END
+      {{ X = 0 }}
+   (* FILL IN HERE *)

# Exercise: 3 stars, advanced, optional (is_wp_formal)

Prove formally, using the definition of hoare_triple, that Y ≤ 4 is indeed the weakest precondition of X ::= Y + 1 with respect to postcondition X ≤ 5.

```
Theorem is_wp_example :
  is_wp (fun st => st Y ≤ 4)
  (X ::= Y + 1) (fun st => st X ≤ 5).
Proof.
  (* FILL IN HERE *) Admitted.
```

# Exercise: 2 stars, advanced, optional (hoare_asgn_weakest)

Show that the precondition in the rule hoare_asgn is in fact the weakest precondition.

```
Theorem hoare_asgn_weakest : ∀ X a,
  is_wp (Q [X > a]) (X ::= a) Q.
Proof.
  (* FILL IN HERE *) Admitted.
```

# Exercise: 2 stars, advanced, optional (hoare_havoc_weakest)

Show that your havoc_pre rule from the himp_hoare exercise in the Hoare chapter returns the weakest precondition.