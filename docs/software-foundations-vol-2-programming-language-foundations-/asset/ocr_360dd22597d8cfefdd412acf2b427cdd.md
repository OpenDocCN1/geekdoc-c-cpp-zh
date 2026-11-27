# Exercise: 3 stars, standard (havoc_swap)

Are the following two programs equivalent?

```
Definition pxy :=
  (HAVOC X;; HAVOC Y)%imp.
```

```
Definition pyx :=
  (HAVOC Y;; HAVOC X)%imp.
```

If you think they are equivalent, prove it. If you think they are not, prove that.

```
Theorem pxy_cequiv_pyx :
  cequiv pxy pyx ~cequiv pyx pxy.
Proof. (* FILL IN HERE *) Admitted.
```

# Exercise: 4 stars, standard, optional (havoc_copy)

Are the following two programs equivalent?

```
Definition ptwice :=
  (HAVOC X;; HAVOC Y)%imp.
```

```
Definition pcopy :=
  (HAVOC X;; Y ::= X)%imp.
```

If you think they are equivalent, then prove it. If you think they are not, then prove that. (Hint: You may find the assert tactic useful.)

```
Theorem ptwice_cequiv_pcopy :
  cequiv ptwice pcopy ~cequiv pcopy ptwice.
Proof. (* FILL IN HERE *) Admitted.
```

The definition of program equivalence we are using here has some subtle consequences on programs that may loop forever. What cequiv says is that the set of possible terminating outcomes of two equivalent programs is the same. However, in a language with nondeterminism, like Himp, some programs always terminate, some programs always diverge, and some programs can nondeterministically terminate in some runs and diverge in others. The final part of the following exercise illustrates this phenomenon.

# Exercise: 4 stars, advanced (p1_p2_term)

Consider the following commands:

```
Definition p1 : com :=
  (WHILE ¬(X = 0) DO
    HAVOC Y;;
    X ::= X + 1
  END)%imp.
```

```
Definition p2 : com :=
  (WHILE ¬(X = 0) DO
```