```
| E_Ass : st a1 n x,
  aeval st a1 = n ->
  st = [ x ::= a1 ] (x !-> n ; st)
| E_Seq : c1 c2 st st' st'',
  st =[ c1 ] st' ->
  st' =[ c2 ] st'' ->
  st =[ c1 ;; c2 ] st''
| E_IfTrue : st st' b c1 c2,
  beval st b = true ->
  st =[ c1 ] st' ->
  st =[ TEST b THEN c1 ELSE c2 FI ] st'
| E_IfFalse : st st' b c1 c2,
  beval st b = false ->
  st =[ c2 ] st' ->
  st =[ TEST b THEN c1 ELSE c2 FI ] st'
| E_WhileFalse : b st c,
  beval st b = false ->
  st =[ WHILE b DO c END ] st
| E_WhileTrue : st st' st'' b c,
  beval st b = true ->
  st =[ c ] st' ->
  st' =[ WHILE b DO c END ] st' ->
  st =[ WHILE b DO c END ] st''
(* FILL IN HERE *)
where "st =[ c ] st' " := (ceval c st st').
```

```
Close Scope imp_scope.
```

As a sanity check, the following claims should be provable for your definition:

```
Example havoc_exempl1 : empty_st =[ (HAVOC X)%imp ] (X !> 0).
```

Proof.

(* FILL IN HERE *) Admitted.

```
Example havoc_example2 :
empty_st =[ (SKIP;; HAVOC Z)%imp ] (Z !> 42).
```

Proof.

(* FILL IN HERE *) Admitted.

(* Do not modify the following line: *)

```
Definition manual_grade_for_Check_rule_for_HAVOC : option (nat*string)
:= None.
```

Finally, we repeat the definition of command equivalence from above:

```
Definition cequiv (c1 c2 : com) : Prop := st st' : state,
st =[ c1 ] st' ~ st =[ c2 ] st'.
```

Let's apply this definition to prove some nondeterministic programs equivalent / inequivalent.