of execution.

Intuitively, it is clear that the final states of the machine are always terms of the form C n for some n. We call such terms *values*.

```
Inductive value : tm -> Prop :=
  | v_const : forall n, value (C n).
```

Having introduced the idea of values, we can use it in the definition of the --> relation to write ST_Plus2 rule in a slightly more elegant way:

![](bbox=[0.273, 0.23, 0.734, 0.253])

![](bbox=[0.359, 0.277, 0.641, 0.312])

![](bbox=[0.359, 0.335, 0.641, 0.39])

Again, the variable names here carry important information: by convention, v1 ranges only over values, while t1 and t2 range over arbitrary terms. (Given this convention, the explicit value hypothesis is arguably redundant. We'll keep it for now, to maintain a close correspondence between the informal and Coq versions of the rules, but later on we'll drop it in informal rules for brevity.)

Here are the formal rules:

```
Reserved Notation "t '-->' t'" (at level 40).

Inductive step : tm -> tm -> Prop :=
  | ST_PlusConstConst : forall n1 n2,
      P (C n1) (C n2) --> C (n1 + n2)
  | ST_Plus1 : forall t1 t1' t2,
      t1 --> t1' ->
      P t1 t2 --> P t1' t2
  | ST_Plus2 : forall v1 t2 t2',
      value v1 ->  (* <--- n.b. *)
      t2 --> t2' ->
      P v1 t2 --> P v1 t2'

where "t '-->' t'" := (step t t').
```

# Exercise: 3 stars, standard, recommended (redo_determinism)

As a sanity check on this change, let's re-verify determinism. Here's an informal proof: