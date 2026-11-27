# Norm: Normalization of STLC

```
| ST_App2 : v1 t2 t2',
  value v1 ->
  t2 --> t2' ~
  (app v1 t2) --> (app v1 t2')

(* pairs *)
| ST_Pair1 : t1 t1' t2,
  t1 --> t1' ~
  (pair t1 t2) --> (pair t1' t2)

| ST_Pair2 : v1 t2 t2',
  value v1 ->
  t2 --> t2' ~
  (pair v1 t2) --> (pair v1 t2')
```

```
| ST_Fst : t1 t1',
  t1 --> t1' ~
  (fst t1) --> (fst t1')

| ST_FstPair : v1 v2,
  value v1 ->
  value v2 ->
  (fst (pair v1 v2)) --> v1

| ST_Snd : t1 t1',
  t1 --> t1' ~
  (snd t1) --> (snd t1')

| ST_SndPair : v1 v2,
  value v1 ->
  value v2 ->
  (snd (pair v1 v2)) --> v2

(* booleans *)
```

```
| ST_TestTrue : t1 t2,
  (test tru t1 t2) --> t1

| ST_TestFalse : t1 t2,
  (test fls t1 t2) --> t2

| ST_Test : t0 t0' t1 t2,
  t0 --> t0' ~
  (test t0 t1 t2) --> (test t0' t1 t2)
```

where "t1 '-->' t2" := (step t1 t2).

Notation multistep := (multi step).

Notation "t1 '-->*' t2" := (multistep t1 t2) (at level 40).

Hint Constructors step.

Notation step_normal_form := (normal_form step).

Lemma value_normal : t, value t -> step_normal_form t.