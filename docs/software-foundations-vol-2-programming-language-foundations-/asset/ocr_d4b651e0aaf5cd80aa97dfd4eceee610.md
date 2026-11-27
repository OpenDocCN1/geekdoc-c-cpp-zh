```
X ::= a
{{fun st => P st', st X = aeval st' a }}
(where st' = (X !-> m ; st))
```

Note that we use the original value of X to reconstruct the state st' before the assignment took place. Prove that this rule is correct. (Also note that this rule is more complicated than hoare_asgn.)

```
Theorem hoare_asgn_fwd :
  m a P,
  {{fun st => P st => st X = m}}
  X ::= a
  {{fun st => P (X !-> m ; st)
  st X = aeval (X !-> m ; st) a }}.
Proof.
(* FILL IN HERE *) Admitted.
```

# Exercise: 2 stars, advanced, optional (hoare_asgn_fwd_exists)

Another way to define a forward rule for assignment is to existentially quantify over the previous value of the assigned variable. Prove that it is correct.

```
{{fun st => P st}}
X ::= a
{{fun st => m, P (X !-> m ; st)
st X = aeval (X !-> m ; st) a }}
```

```
Theorem hoare_asgn_fwd_exists :
  a P,
  {{fun st => P st}}
  X ::= a
  m, P (X !-> m ; st)
  st X = aeval (X !-> m ; st) a }}.
Proof.
intros a P.
(* FILL IN HERE *) Admitted.
```

# Consequence

Sometimes the preconditions and postconditions we get from the Hoare rules won't quite be the ones we want in the particular situation at hand — they may be logically equivalent but have a different syntactic form that fails to unify with the goal we are trying to prove, or they actually may be logically weaker (for preconditions) or stronger (for postconditions) than what we need.

For instance, while

```
{{ (X = 3) [X > 3]}} X ::= 3 {{X = 3}} ,
```