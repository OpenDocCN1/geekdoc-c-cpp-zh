```
```
Example pe_example1:
  (X ::= 3 ;; Y ::= Z * (X + X))%imp
/ [] \\ (SKIP;; Y ::= Z * 6)%imp / [(X,3)].
Proof. eapply PE_Seq. eapply PE_AssStatic. reflexivity.
apply PE_AssDynamic. reflexivity. intros n H. inversion H. Qed.
```
```

```
```
Example pe_example2:
  (X ::= 3 ;; TEST X <= 4 THEN X ::= 4 ELSE SKIP FI)%imp
/ [] \\ (SKIP;; SKIP)%imp / [(X,4)].
Proof. eapply PE_Seq. eapply PE_AssStatic. reflexivity.
eapply PE_IfTrue. reflexivity.
apply PE_AssStatic. reflexivity. Qed.
```
```

```
```
Example pe_example3:
  (X ::= 3;;
  TEST Y <= 4 THEN
    Y ::= 4;;
    TEST X = Y THEN Y ::= 999 ELSE SKIP FI
  ELSE SKIP FI)%imp / []
\\ (SKIP;;
    TEST Y <= 4 THEN
      (SKIP;; SKIP;;); Y ::= 4)
    ELSE SKIP;; SKIP FI)%imp
/ [(X,3)].
Proof. erewrite f_equal2 with (f := fun c st _ _ / \\ c / st).
eapply PE_Seq. eapply PE_AssStatic. reflexivity.
eapply PE_If; intuition eauto; try solve_by_invert.
econstructor; apply PE_AssStatic. reflexivity.
eapply PE_IfFalse. reflexivity. econstructor.
reflexivity. reflexivity. Qed.
```
```

# Correctness of Partial Evaluation

Finally let's prove that this partial evaluator is correct!

```
```
Reserved Notation "c '/' pe_st '||' pe_st '||' st '\\' st''"
(at level 40, pe_st' at level 39, st at level 39).
```
```

```
```
Inductive pe_ceval
(c':com) (pe_st':pe_state) (st:state) (st'':state) : Prop :=
  | pe_ceval_intro : st',
      st = [ c' ] st' ->
      pe_update st' pe_st' = st'' ->
      c' / pe_st' / st \\ st''
where "c '/' pe_st' '/' st '\\' st''" := (pe_ceval c' pe_st' st st'').
```
```

```
Hint Constructors pe_ceval.
```

```
```
Theorem pe_com_complete:
  c pe_st pe_st' c', c / pe_st \\ c' / pe_st' ->
  st st'',
  (pe_update st pe_st = [ c ] st'') ->
  (c' / pe_st' / st \\ st'').
Proof. intros c pe_st pe_st' c' Hpe.
induction Hpe; intros st st'' Heval;
```
```