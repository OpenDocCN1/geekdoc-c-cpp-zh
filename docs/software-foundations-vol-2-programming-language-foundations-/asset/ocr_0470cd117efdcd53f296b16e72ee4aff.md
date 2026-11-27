```
{{ fun st   (st X = m   st Z*st Z<=m)
   (st Z + 1)*(st Z + 1) <= st X }} ->>
{{ fun st   st X = m   (st Z+1)*(st Z+1)<=m }}
Z ::= Z + 1
{{ fun st   st X = m   st Z*st Z<=m }}
END
{{ fun st   (st X = m   st Z*st Z<=m)
   ~((st Z + 1)*(st Z + 1) <= st X) }} ->>
{{ fun st   st Z*st Z<=m   m<(st Z+1)*(st Z+1) }}.
```

Theorem sqrt_correct : m,
dec_correct (sqrt_dec m).
Proof. intro m. verify. Qed.

# Squaring

Again, there are several ways of annotating the squaring program. The simplest variant we've found, square_simpler_dec, is given last.

```
Definition square_dec (m : nat) : decorated :=
  {{ fun st   st X = m }}
  Y ::= X
  {{ fun st   st X = m   st Y = m }};;
  Z ::= 0
  {{ fun st   st X = m   st Y = m   st Z = 0 }} ->>
  {{ fun st   st Z + st X * st Y = m * m }};;
  WHILE ~(Y = 0) DO
  {{ fun st   st Z + st X * st Y = m * m   st Y <> 0 }} ->>
  {{ fun st   (st Z + st X) + st X * (st Y - 1) = m * m }}
  Z ::= Z + X
  {{ fun st   st Z + st X * (st Y - 1) = m * m }};;
  Y ::= Y - 1
  {{ fun st   st Z + st X * st Y = m * m }}
  END
  {{ fun st   st Z + st X * st Y = m * m   st Y = 0 }} ->>
  {{ fun st   st Z = m * m }}.
```

Theorem square_dec_correct : m,
dec_correct (square_dec m).

```
Proof.
  intro n. verify.
  - (* invariant preserved *)
    destruct (st Y) as [| y']. apply False_ind. apply H0.
    reflexivity.
  simpl. rewrite <- minus_n_O.
  assert (G : forall m n, m * S m = n + n * m). {
    clear. intros. induction n. reflexivity. simpl.
    rewrite IHn. omega. }
  rewrite <- H. rewrite G. rewrite plus_assoc. reflexivity.
Qed.
```

```
Definition square_dec' (n : nat) : decorated :=
  {{ fun st   True }}
```