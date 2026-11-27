```
{{
}}
>>>
}}
Y ::= X + Z
{{
}}
FI
{{ Y = X + Z }}
(* Do not modify the following line: *)
Definition manual_grade_for_decorations_in_if_minus_plus_reloaded :
  option (nat*string) := None.
```

# Example: Reduce to Zero

Here is a WHILE loop that is so simple it needs no invariant (i.e., the invariant True will do the job).

```
(1)   {{ True }}
          WHILE ~ (X = 0) DO
    (2)     {{ True  X <> 0 }} >>>
    (3)     {{ True }}
        X ::= X - 1
    (4)     {{ True }}
          END
    (5)   {{ True  X = 0 }} >>>
    (6)   {{ X = 0 }}
```

The decorations can be constructed as follows:

+   - Start with the outer precondition (1) and postcondition (6).
+   - Following the format dictated by the `hoare_while` rule, we copy (1) to (4). We conjoin (1) with the guard to obtain (2) and with the negation of the guard to obtain (5). Note that, because the outer postcondition (6) does not syntactically match (5), we need a trivial use of the consequence rule from (5) to (6).
+   - Assertion (3) is the same as (4), because X does not appear in 4, so the substitution in the assignment rule is trivial.
+   - Finally, the implication between (2) and (3) is also trivial.

From an informal proof in the form of a decorated program, it is easy to read off a formal proof using the Coq versions of the Hoare rules. Note that we do _not_ unfold the definition of `hoare_triple` anywhere in this proof — the idea is to use the Hoare rules as a self-contained logic for reasoning about programs.

```
Definition reduce_to_zero' : com :=
  (WHILE ~ (X = 0) DO
   X ::= X - 1
  END)%imp.
Theorem reduce_to_zero_correct' :
  {{fun st => True}}
```