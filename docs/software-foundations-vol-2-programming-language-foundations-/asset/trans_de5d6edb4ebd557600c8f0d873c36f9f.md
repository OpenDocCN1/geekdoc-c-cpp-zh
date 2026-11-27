

```
pi_rewrite E in H; auto_tilde.
Tactic Notation "invert" "->" hyp(H) :=
  invert H; auto_tilde.
Tactic Notation "inverts" "->" hyp(H) :=
  inverts H; auto_tilde.
Tactic Notation "inverts" "->" hyp(E) "as" :=
  inverts E as; auto_tilde.
Tactic Notation "injects" "->" hyp(H) :=
  injects H; auto_tilde.
Tactic Notation "inversions" "->" hyp(H) :=
  inversions H; auto_tilde.
```

```
Tactic Notation "cases" "->" constr(E) "as" ident(H) :=
  cases E as H; auto_tilde.
Tactic Notation "cases" "->" constr(E) :=
  cases E; auto_tilde.
Tactic Notation "case_if" "->" :=
  case_if; auto_tilde.
Tactic Notation "case_ifs" "->" :=
  case_ifs; auto_tilde.
Tactic Notation "case_if" "->" "in" hyp(H) :=
  case_if in H; auto_tilde.
Tactic Notation "cases_if" "->" :=
  cases_if; auto_tilde.
Tactic Notation "cases_if" "->" "in" hyp(H) :=
  cases_if in H; auto_tilde.
Tactic Notation "destruct_if" "->" :=
  destruct_if; auto_tilde.
Tactic Notation "destruct_if" "->" "in" hyp(H) :=
  destruct_if in H; auto_tilde.
Tactic Notation "destruct_head_match" "->" :=
  destruct_head_match; auto_tilde.
```

```
Tactic Notation "cases'" "->" constr(E) "as" ident(H) :=
  cases' E as H; auto_tilde.
Tactic Notation "cases'" "->" constr(E) :=
  cases' E; auto_tilde.
Tactic Notation "cases_if'" "->" "as" ident(H) :=
  cases_if' as H; auto_tilde.
Tactic Notation "cases_if'" "->" :=
  cases_if'; auto_tilde.
```

```
Tactic Notation "decides_equality" "->" :=
  decides_equality; auto_tilde.
```

```
Tactic Notation "iff" "->" :=
  iff; auto_tilde.
Tactic Notation "iff" "->" simple_intropattern(I) :=
  iff I; auto_tilde.
Tactic Notation "splits" "->" :=
  splits; auto_tilde.
Tactic Notation "splits" "->" constr(N) :=
  splits N; auto_tilde.
```

```
Tactic Notation "destructs" "->" constr(T) :=
  destructs T; auto_tilde.
Tactic Notation "destructs" "->" constr(N) constr(T) :=
  destructs N T; auto_tilde.
```

```
Tactic Notation "branch" "->" constr(N) :=
  branch N; auto_tilde.
Tactic Notation "branch" "->" constr(K) "of" constr(N) :=
  branch K of N; auto_tilde.

Tactic Notation "branches" "->" :=
  branches; auto_tilde.
Tactic Notation "branches" "->" constr(T) :=
  branches T; auto_tilde.
Tactic Notation "branches" "->" constr(N) constr(T) :=
  branches N T; auto_tilde.

Tactic Notation "exists" "->" :=
  ; auto_tilde.
Tactic Notation "exists_" "->" :=
  exists__; auto_tilde.
Tactic Notation "exists" "->" constr(T1) :=
  T1; auto_tilde.
Tactic Notation "exists" "->" constr(T1) constr(T2) :=
  T1 T2; auto_tilde.
Tactic Notation "exists" "->" constr(T1) constr(T2) constr(T3) :=
  T1 T2 T3; auto_tilde.
Tactic Notation "exists" "->" constr(T1) constr(T2) constr(T3)
constr(T4) :=
  T1 T2 T3 T4; auto_tilde.
Tactic Notation "exists" "->" constr(T1) constr(T2) constr(T3)
constr(T4)
constr(T5) :=
  T1 T2 T3 T4 T5; auto_tilde.
Tactic Notation "exists" "->" constr(T1) constr(T2) constr(T3)
constr(T4)
constr(T5) constr(T6) :=
  T1 T2 T3 T4 T5 T6; auto_tilde.

Tactic Notation "exists" "->" constr(T1) "," constr(T2) :=
  T1 T2; auto_tilde.
Tactic Notation "exists" "->" constr(T1) "," constr(T2) "," constr(T3)
:=
  T1 T2 T3; auto_tilde.
Tactic Notation "exists" "->" constr(T1) "," constr(T2) "," constr(T3)
","
constr(T4) :=
  T1 T2 T3 T4; auto_tilde.
Tactic Notation "exists" "->" constr(T1) "," constr(T2) "," constr(T3)
","
constr(T4) "," constr(T5) :=
  T1 T2 T3 T4 T5; auto_tilde.
Tactic Notation "exists" "->" constr(T1) "," constr(T2) "," constr(T3)
",
constr (T4) "," constr (T5) "," constr (T6) :=
T1 T2 T3 T4 T5 T6; auto_tilde.
```

## 强自动化解析

任何后跟符号 * 的策略都会在其所有子目标上调用 auto*。这些规则的例外情况与轻量自动化相同。

异常：如果你导入库 Coq.Classes.Equivalence，请使用 subs* 而不是 subst*。

```
Tactic Notation "equates" "**" constr (E) :=
  equates E; auto_star.
Tactic Notation "equates" "**" constr (n1) constr (n2) :=
  equates n1 n2; auto_star.
Tactic Notation "equates" "**" constr (n1) constr (n2) constr (n3) :=
  equates n1 n2 n3; auto_star.
Tactic Notation "equates" "**" constr (n1) constr (n2) constr (n3)
  constr (n4) :=
  equates n1 n2 n3 n4; auto_star.
```

```
Tactic Notation "applys_eq" "**" constr (H) constr (E) :=
  applys_eq H E; auto_star.
Tactic Notation "applys_eq" "**" constr (H) constr (n1) constr (n2) :=
  applys_eq H n1 n2; auto_star.
Tactic Notation "applys_eq" "**" constr (H) constr (n1) constr (n2)
  constr (n3) :=
  applys_eq H n1 n2 n3; auto_star.
Tactic Notation "applys_eq" "**" constr (H) constr (n1) constr (n2)
  constr (n3) constr (n4) :=
  applys_eq H n1 n2 n3 n4; auto_star.
```

```
Tactic Notation "apply" "**" constr (H) :=
  apply H; auto_star.
Tactic Notation "destruct" "**" constr (H) :=
  destruct H; auto_star.
Tactic Notation "destruct" "**" constr (H) "as" simple_intropattern (I)
  :=
  destruct H as I; auto_star.
Tactic Notation "f_equal" "**" :=
  f_equal; auto_star.
Tactic Notation "induction" "**" constr (H) :=
  induction H; auto_star.
Tactic Notation "inversion" "**" constr (H) :=
  inversion H; auto_star.
Tactic Notation "split" "**" :=
  split; auto_star.
Tactic Notation "subs" "**" :=
  subst; auto_star.
Tactic Notation "subst" "**" :=
  subst ; auto_star.
Tactic Notation "right" "*" :=
  right; auto_star.
Tactic Notation "left" "*" :=
  left; auto_star.
Tactic Notation "constructor" "*" :=
  constructor; auto_star.
Tactic Notation "constructors" "*" :=
  constructors; auto_star.
Tactic Notation "false" "*" :=
  false; auto_star.
Tactic Notation "false" "*" constr(E) :=
  false_then E tac:(fun _ => auto_star).
Tactic Notation "false" "*" constr(E0) constr(E1) :=
  false* (>> E0 E1).
Tactic Notation "false" "*" constr(E0) constr(E1) constr(E2) :=
  false* (>> E0 E1 E2).
Tactic Notation "false" "*" constr(E0) constr(E1) constr(E2)
  constr(E3) :=
  false* (>> E0 E1 E2 E3).
Tactic Notation "false" "*" constr(E0) constr(E1) constr(E2)
  constr(E3) constr(E4) :=
  false* (>> E0 E1 E2 E3 E4).
Tactic Notation "tryfalse" "*" :=
  try solve [ false* ].
Tactic Notation "asserts" "*" simple_intropattern(H) ":" constr(E) :=
  asserts H: E; [ auto_star | idtac ].
Tactic Notation "asserts" "*" simple_intropattern(H) ":" constr(E) :=
  let H := fresh "H" in asserts* H: E.
Tactic Notation "cuts" "*" simple_intropattern(H) ":" constr(E) :=
  cuts H: E; [ auto_star | idtac ].
Tactic Notation "cuts" "*" simple_intropattern(H) ":" constr(E) :=
  cuts: E; [ auto_star | idtac ].
Tactic Notation "lets" "*" simple_intropattern(I) ":" constr(E) :=
  lets I: E; auto_star.
Tactic Notation "lets" "*" simple_intropattern(I) ":" constr(E0)
  constr(A1) :=
  lets I: E0 A1; auto_star.
Tactic Notation "lets" "*" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) :=
  lets I: E0 A1 A2; auto_star.
Tactic Notation "lets" "*" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) constr(A3) :=
  lets I: E0 A1 A2 A3; auto_star.
Tactic Notation "lets" "*" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) :=
  lets I: E0 A1 A2 A3 A4; auto_star.
Tactic Notation "lets" "*" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
  lets I: E0 A1 A2 A3 A4 A5; auto_star.
```

```
lets I: E0 A1 A2 A3 A4 A5; auto_star.

Tactic Notation "lets" "*" ":" constr(E) :=
  lets: E; auto_star.

Tactic Notation "lets" "*" ":" constr(E0)
constr(A1) :=
  lets: E0 A1; auto_star.

Tactic Notation "lets" "*" ":" constr(E0)
constr(A1) constr(A2) :=
  lets: E0 A1 A2; auto_star.

Tactic Notation "lets" "*" ":" constr(E0)
constr(A1) constr(A2) constr(A3) :=
  lets: E0 A1 A2 A3; auto_star.

Tactic Notation "lets" "*" ":" constr(E0)
constr(A1) constr(A2) constr(A3) constr(A4) :=
  lets: E0 A1 A2 A3 A4; auto_star.

Tactic Notation "lets" "*" ":" constr(E0)
constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
  lets: E0 A1 A2 A3 A4 A5; auto_star.
```

```
Tactic Notation "forwards" "**" simple_intropattern(I) ":" constr(E)
:=
  forwards I: E; auto_star.

Tactic Notation "forwards" "**" simple_intropattern(I) ":" constr(E0)
constr(A1) :=
  forwards I: E0 A1; auto_star.

Tactic Notation "forwards" "**" simple_intropattern(I) ":" constr(E0)
constr(A1) constr(A2) :=
  forwards I: E0 A1 A2; auto_star.

Tactic Notation "forwards" "**" simple_intropattern(I) ":" constr(E0)
constr(A1) constr(A2) constr(A3) :=
  forwards I: E0 A1 A2 A3; auto_star.

Tactic Notation "forwards" "**" simple_intropattern(I) ":" constr(E0)
constr(A1) constr(A2) constr(A3) constr(A4) :=
  forwards I: E0 A1 A2 A3 A4; auto_star.

Tactic Notation "forwards" "**" simple_intropattern(I) ":" constr(E0)
constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
  forwards I: E0 A1 A2 A3 A4 A5; auto_star.
```

```
Tactic Notation "forwards" "**" ":" constr(E) :=
  forwards E; auto_star.

Tactic Notation "forwards" "**" ":" constr(E0)
constr (A1) :=
  forwards E0 A1; auto_star.

Tactic Notation "forwards" "**" ":" constr(E0)
constr (A1) constr (A2) :=
  forwards E0 A1 A2; auto_star.

Tactic Notation "forwards" "**" ":" constr(E0)
constr (A1) constr (A2) constr (A3) :=
```

