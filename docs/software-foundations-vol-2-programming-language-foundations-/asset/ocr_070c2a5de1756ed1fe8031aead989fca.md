# # Reduction

The small-step reduction relation for STLC now follows the same pattern as the ones we have seen before. Intuitively, to reduce a function application, we first reduce its left-hand side (the function) until it becomes an abstraction; then we reduce its right-hand side (the argument) until it is also a value; and finally we substitute the argument for the bound variable in the body of the abstraction. This last rule, written informally as

```
(\x:T.t12) v2 --> [x:=v2]t12
```

is traditionally called beta-reduction.

```
   value v2
--------------------------------------- (ST_AppAbs)
(\x:T.t12) v2 --> [x:=v2]t12
```

```
   t1 --> t1'
----------------------- (ST_App1)
t1 t2 --> t1' t2
```

```
   value v1   v2 --> v2'
----------------------- (ST_App2)
v1 t2 --> v1 t2'
```

... plus the usual rules for conditionals:

```
--------------------------------------- (ST_TestTru)
(test tru then t1 else t2) --> t1
```

```
--------------------------------------- (ST_TestFls)
(test fls then t1 else t2) --> t2
```

```
   t1 --> t1'
------------------------------------------------- (ST_Test)
(test t1 then t2 else t3) --> (test t1' then t2 else t3)
```

Formally:

```
Reserved Notation "t1 '-->' t2" (at level 40).
Inductive step : tm -> tm -> Prop :=
  | ST_AppAbs : x:T.t12 v2,
      value v2 ->
      (app (abs x T t12) v2) --> [x:=v2]t12
  | ST_App1 : t1 t1' t2,
      t1 --> t1' ->
      app t1 t2 --> app t1' t2
```