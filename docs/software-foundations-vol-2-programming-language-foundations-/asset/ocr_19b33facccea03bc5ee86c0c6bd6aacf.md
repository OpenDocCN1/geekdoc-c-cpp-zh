nondeterministic any expression from the the Imp chapter.

First, we enclose this work in a separate module, and recall the syntax and big-step semantics of Himp commands.

```
```coq
Module Himp.

Inductive com : Type :=
  | CSkip : com
  | CAsgn : string -> aexp -> com
  | CSeq : com -> com -> com
  | CIf : bexp -> com -> com -> com
  | CWhile : bexp -> com -> com
  | CHavoc : string ~ com.
```
```

```
```coq
Notation "'SKIP' :="
CSkip.
Notation "X '::=' a" :=
(CAsgn X a) (at level 60).
Notation "c1 ;; c2" :=
(CSeq c1 c2) (at level 80, right associativity).
Notation "'WHILE' b 'DO' c 'END'" :=
(CWhile b c) (at level 80, right associativity).
Notation "'TEST' e1 'THEN' e2 'ELSE' e3 'FI'" :=
(CIf e1 e2 e3) (at level 80, right associativity).
Notation "'HAVOC' X" := (CHavoc X) (at level 60).
```
```

```
```coq
Reserved Notation "st =[' c '] 'st'" (at level 40).
```
```

```
```coq
Inductive ceval : com -> state -> state -> Prop :=
  | E_Skip : st,
      st =[' SKIP '] st
  | E_Ass : st a1 n x,
      aeval st a1 = n ->
      st =[' x ::= a1 '] (x !-> n ; st)
  | E_Seq : c1 c2 st st' st'',
      st =[' c1 '] st' ->
      st' =[' c2 '] st'' ->
      st =[' c1 ;; c2 '] st''
  | E_IfTrue : st st' b c1 c2,
      beval st b = true ->
      st =[' c1 '] st' ->
      st =[' TEST b THEN c1 ELSE c2 FI '] st'
  | E_IfFalse : st st' b c1 c2,
      beval st b = false ->
      st =[' c2 '] st' ->
      st =[' TEST b THEN c1 ELSE c2 FI '] st'
  | E_WhileFalse : b st c,
      beval st b = false ->
      st =[' WHILE b DO c END ] st
  | E_WhileTrue : st st' st'' b c,
      beval st b = true ->
      st =[' c ] st' ->
```
```