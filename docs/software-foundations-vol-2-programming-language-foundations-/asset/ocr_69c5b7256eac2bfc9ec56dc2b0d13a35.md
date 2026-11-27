```
Tactic Notation "rapply_8" constr(t) :=
  old_refine (@t ________).
Tactic Notation "rapply_9" constr(t) :=
  old_refine (@t __________).
Tactic Notation "rapply_10" constr(t) :=
  old_refine (@t ___________).
```

lets_base H E adds an hypothesis H : T to the context, where T is the type of term E. If H is an introduction pattern, it will destruct H according to the pattern.

```
Ltac lets_base I E := generalize E; intros I.
```

applys_to H E transform the type of hypothesis H by replacing it by the result of the application of the term E to H. Intuitively, it is equivalent to lets H : (E H).

```
Tactic Notation "applys_to" hyp(H) constr(E) :=
  let H' := fresh "TEMP" in rename H into H';
  (first [ lets_base H (E H')
    | lets_base H (E _ H')
    | lets_base H (E _ _ H')
    | lets_base H (E _ _ _ H')
    | lets_base H (E _ _ _ _ H')
    | lets_base H (E _ _ _ _ _ H')
    | lets_base H (E _ _ _ _ _ _ H')
    | lets_base H (E _ _ _ _ _ _ _ H')
    | lets_base H (E _ _ _ _ _ _ _ _ H')
    ]); clear H'.
```

applys_to H1, ..., HN E applies E to several hypotheses

```
Tactic Notation "applys_to" "hyp (H1) ," "hyp (H2) constr(E) :=
  applys_to H1 E; applys_to H2 E.
Tactic Notation "applys_to" "hyp (H1) ," "hyp (H2) ," "hyp (H3) constr(E)
  :=
  applys_to H1 E; applys_to H2 E; applys_to H3 E.
Tactic Notation "applys_to" "hyp (H1) ," "hyp (H2) ," "hyp (H3) ,"
  hyp (H4) constr(E) :=
  applys_to H1 E; applys_to H2 E; applys_to H3 E; applys_to H4 E.
```

constructors calls constructor or econstructor.

```
Tactic Notation "constructors" :=
  first [ constructor | econstructor ]; unfold eq'.
```

# Assertions

asserts H: T is another syntax for assert (H : T), which also works with introduction patterns. For instance, one can write: asserts \[x P\] ( n, n = 3 ), or asserts \[H|H\] (n = 0 n = 1).

```
Tactic Notation "asserts" simple_intropattern(I) : "constr(T) :=
  let H := fresh "TEMP" in assert (H : T);
```