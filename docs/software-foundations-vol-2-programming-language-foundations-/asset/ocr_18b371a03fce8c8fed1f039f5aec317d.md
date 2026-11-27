```
loc 1 := v2 / st --> unit / [1:=v2]st (ST_Assign)
```

The notation [1:=v2] st means "the store that maps 1 to v2 and maps all other locations to the same thing as st." Note that the term resulting from this reduction step is just unit; the interesting result is the updated store.

Finally, to reduce an expression of the form ref t1, we first reduce t1 until it becomes a value:

```
t1 / st --> t1' / st'
--------------------------------------- (ST_Ref)
ref t1 / st --> ref t1' / st'
```

Then, to reduce the ref itself, we choose a fresh location at the end of the current store — i.e., location | st | — and yield a new store that extends st with the new value v1.

```
ref v1 / st --> loc | st| / st,v1   (ST_RefValue)
```

The value resulting from this step is the newly allocated location itself. (Formally, st , v1 means st ++ v1:nil — i.e., to add a new reference cell to the store, we append it to the end.)

Note that these reduction rules do not perform any kind of garbage collection: we simply allow the store to keep growing without bound as reduction proceeds. This does not affect the correctness of the results of reduction (after all, the definition of "garbage" is precisely parts of the store that are no longer reachable and so cannot play any further role in reduction), but it means that a naive implementation of our evaluator might run out of memory where a more sophisticated evaluator would be able to continue by reusing locations whose contents have become garbage.

Here are the rules again, formally:

```
Reserved Notation "t1 '/' st '-->' t2 '/' st2"
(at level 40, st1 at level 39, t2 at level 39).
```

```
Import ListNotations.
```

```
Inductive step : tm * store -> tm * store -> Prop :=
| ST_AppAbs : x T t12 v2 st,
  value v2 ->
  app (abs x T t12) v2 / st --> [x:=v2]t12 / st
| ST_App1 : t1 t1' t2 st st',
  t1 / st --> t1' / st' ->
  app t1 t2 / st --> app t1' t2 / st'
| ST_App2 : v1 t2 t2' st st',
  value v1 ->
  t2 / st --> t2' / st' ->
  app v1 t2 / st --> app v1 t2'/ st'
| ST_SuccNat : n st,
  succ (const n) / st --> const (S n) / st
| ST_Succ : t1 t1' st st',
  t1 / st --> t1' / st' ->
```