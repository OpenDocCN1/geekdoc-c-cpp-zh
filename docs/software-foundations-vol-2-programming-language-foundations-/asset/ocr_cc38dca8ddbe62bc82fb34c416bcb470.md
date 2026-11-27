```
| E_IfTrue : st st' b c1 c2,
  beval st b = true ->
  st = [ c ] st' ->
  st = [ TEST b THEN c1 ELSE c2 FI ] st'
| E_IfFalse : st st' b c1 c2,
  beval st b = false ->
  st = [ c2 ] st' ->
  st = [ TEST b THEN c1 ELSE c2 FI ] st'
| E_WhileFalse : b st c,
  beval st b = false ->
  st = [ WHILE b DO c END ] st
| E_WhileTrue : st st' b c,
  beval st b = true ->
  st = [ c ] st' ->
  st' = [ WHILE b DO c END ] st'' ->
  st = [ WHILE b DO c END ] st'
(* FILL IN HERE *)
where "st '=[ c c' ] 'st''" := (ceval c st st').
Close Scope imp_scope.
```

Now we repeat (verbatim) the definition and notation of Hoare triples.

```
Definition hoare_triple
  (P : Assertion) (c : com) (Q : Assertion) : Prop :=
  st st',
  st = [ c ] st' ->
  P st ->
  Q st'.
```

```
Notation "{{ P }} c {{ Q }}" := (hoare_triple P c Q)
  (at level 90, c at next level)
  : hoare_spec_scope.
```

Finally, we (i.e., you) need to state and prove a theorem, hoare_if1, that expresses an appropriate Hoare logic proof rule for one-sided conditionals. Try to come up with a rule that is both sound and as precise as possible.

```
(* FILL IN HERE *)
```

For full credit, prove formally hoare_if1_good that your rule is precise enough to show the following valid Hoare triple:

```
{{ X + Y = Z }}
IF1 ~(Y = 0) THEN
  X ::= X + Y
FI
{{ X = Z }}
```

Hint: Your proof of this triple may need to use the other proof rules also. Because we're working in a separate module, you'll need to copy here the rules you find necessary.