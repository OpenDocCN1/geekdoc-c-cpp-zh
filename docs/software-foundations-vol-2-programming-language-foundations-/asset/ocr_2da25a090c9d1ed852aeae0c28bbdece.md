get\_head E is a tactic that returns the head constant of the term E, ie, when applied to a term
of the form P x1 ... xN it returns P. If E is not an application, it returns E. Warning: the tactic
seems to loop in some cases when the goal is a product and one uses the result of this function.

```
Ltac get\_head E :=
| match E with
| ?P ----------------------- constr:(P)
| ?P ----------------------- constr:(P)
| ?P ----------------------- constr:(P)
| ?P ----------------------- constr:(P)
| ?P ----------------------- constr:(P)
| ?P ----------------------- constr:(P)
| ?P ----------------------- constr:(P)
| ?P ----------------------- constr:(P)
| ?P ----------------------- constr:(P)
| ?P ----------------------- constr:(P)
| ?P ----------------------- constr:(P)
| ?P ----------------------- constr:(P)
| ?P ----------------------- constr:(P)
| ?P ----------------------- constr:(P)
| ?P ----------------------- constr:(P)
| ?P ----------------------- constr:(P)
| ?P ----------------------- constr:(P)
end.
```

get\_fun\_arg E is a tactic that decomposes an application term E, ie, when applied to a term
of the form X1 ... XN it returns a pair made of X1 ... X (N-1) and XN.

```
Ltac get\_fun\_arg E :=
| match E with
| ?X1 ?X2 ?X3 ?X4 ?X5 ?X6 ?X7 ?X constr:((X1 X2 X3 X4 X5 X6
X7|X)))
| ?X1 ?X2 ?X3 ?X4 ?X5 ?X6 ?X constr:((X1 X2 X3 X4 X5 X6,X)))
| ?X1 ?X2 ?X3 ?X4 ?X5 ?X constr:((X1 X2 X3 X4 X5,X)))
| ?X1 ?X2 ?X3 ?X4 ?X constr:((X1 X2 X3 X4,X)))
| ?X1 ?X2 ?X3 ?X constr:((X1 X2 X3,X)))
| ?X1 ?X2 ?X constr:((X1 X2,X)))
| ?X1 ?X constr:((X1,X)))
end.
```

# Action at Occurrence and Action Not at Occurrence

ltac\_action\_at K of E do Tac isolates the K-th occurrence of E in the goal, setting it in the
form P E for some named pattern P, then calls tactic Tac, and finally unfolds P. Syntax
ltac\_action\_at K of E in H do Tac is also available.

```
Tactic Notation "ltac\_action\_at" constr(K) "of" constr(E) "do"
tactic(Tac) :=
let p := fresh "TEMP" in ltac\_pattern E at K;
match goal with ?P _ set (p:=P) end;
Tac; unfold p; clear p.
```

```
Tactic Notation "ltac\_action\_at" constr(K) "of" constr(E) "in" hyp(H)
"do" tactic(Tac) :=
let p := fresh "TEMP" in ltac\_pattern E at K in H;
```