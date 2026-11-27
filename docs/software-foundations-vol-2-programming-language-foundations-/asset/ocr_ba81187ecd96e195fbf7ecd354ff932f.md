```
CSkip.
Notation "x '::=' a" :=
  (CAss x a) (at level 60).
Notation "c1 ;; c2" :=
  (CSeq c1 c2) (at level 80, right associativity).
Notation "WHILE b 'DO' c 'END'" :=
  (While b c) (at level 80, right associativity).
Notation " 'TEST' c1 'THEN' c2 'ELSE' c3 'FI'" :=
  (Cif c1 c2 c3) (at level 80, right associativity).
Notation " 'ASSERT' b" :=
  (CAssert b) (at level 60).
Notation " 'ASSUME' b" :=
  (CAssume b) (at level 60).
```

To define the behavior of ASSERT and ASSUME, we need to add notation for an error, which indicates that an assertion has failed. We modify the ceval relation, therefore, so that it relates a start state to either an end state or to error. The result type indicates the end value of a program, either a state or an error:

```
Inductive result : Type :=
  | RNormal : state -> result
  | RError : result.
```

Now we are ready to give you the ceval relation for the new language.

```
Inductive ceval : com -> state -> result -> Prop :=
  (* Old rules, same modified *)
  | E_Skip : st,
      st =[ SKIP ] RNormal st
  | E_Ass : st a1 n x,
      aeval st a1 = n ->
      st =[ x ::= a1 ] RNormal (x !-> n ; st)
  | E_SeqNormal : c1 c2 st st' r,
      st =[ c1 ] RNormal st' ->
      st' =[ c2 ] r ->
      st =[ c1 ;; c2 ] r
  | E_SeqError : c1 c2 st,
      st =[ c1 ] RError ->
      st =[ c1 ;; c2 ] RError
  | E_IfTrue : st r b1 c2,
      beval st b = true ->
      st =[ c1 ] r ->
      st =[ TEST b THEN c1 ELSE c2 FI ] r
  | E_IfFalse : st r b1 c2,
      beval st b = false ->
      st =[ c2 ] r ->
      st =[ TEST b THEN c1 ELSE c2 FI ] r
  | E_WhileFalse : st b c,
      beval st b = false ->
      st =[ WHILE b DO c END ] RNormal st
```