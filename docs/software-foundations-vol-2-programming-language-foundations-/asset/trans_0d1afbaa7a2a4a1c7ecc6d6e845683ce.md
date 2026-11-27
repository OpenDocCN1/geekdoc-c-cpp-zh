

HAVOC Y ;;
Z ::= Y * 2

`Y` 的值可以是任意数字，而 `Z` 的值是 `Y` 的两倍（因此 `Z` 总是偶数）。
请注意，我们并未说明结果的 _概率_ — 只是说执行这段非确定性代码后，可能发生（无穷多）种不同的结果。

从某种意义上说，对其执行 `HAVOC` 的变量大致对应于 C 等低级语言中的未初始化变量。执行 `HAVOC` 后，该变量持有一个固定但任意的数字。语言定义中大多数非确定性来源之所以存在，正是因为程序员不关心做出哪种选择（因此最好将其留给编译器，选择运行速度更快的那个）。

我们将这种新语言称为 _Himp_（“带 HAVOC 的 Imp 扩展”）。

```
Module Himp .
```

要形式化 Himp，我们首先向命令的定义中添加一个子句。

```
Inductive com : Type :=
  | CSkip : com
  | CAss : string -> aexp -> com
  | CSeq : com -> com -> com
  | CIf : bexp -> com -> com -> com
  | While : bexp -> com -> com
  | CHavoc : string -> com . (* <--- NEW *)
```

```
Notation "SKIP" :=
  CSkip : imp_scope.
Notation "X '::=' a" :=
  (CAss X a) (at level 60) : imp_scope.
Notation "c1 ;; c2" :=
  (CSeq c1 c2) (at level 80, right associativity) : imp_scope.
Notation "WHILE b 'DO' c 'END'" :=
  (While b c) (at level 80, right associativity) : imp_scope.
Notation "TEST e1 'THEN' e2 'ELSE' e3 'FI'" :=
  (CIf e1 e2 e3) (at level 80, right associativity) : imp_scope.
Notation "HAVOC X" :=
  (CHavoc X) (at level 60) : imp_scope.
```

## 练习：2 星，标准 (himp_ceval)

现在，我们必须扩展操作语义。我们下面提供了 `ceval` 关系的模板，指定了大步语义。必须向 `ceval` 的定义中添加哪些规则，才能形式化 HAVOC 命令的行为？

```
Reserved Notation "st '=[' c ']' st'" (at level 40).
Open Scope imp_scope.
Inductive ceval : com -> state -> state -> Prop :=
  | E_Skip : st,
    st =[ SKIP ] st
| E_Ass : st a1 n x,
  aeval st a1 = n ->
  st =[ x ::= a1 ] (x !-> n ; st)
| E_Seq : c1 c2 st st' st'',
  st =[ c1 ] st' ->
  st' =[ c2 ] st'' ->
  st =[ c1 ;; c2 ] st''
| E_IfTrue : st st' b c1 c2,
  beval st b = true ->
  st =[ c1 ] st' ->
  st =[ TEST b THEN c1 ELSE c2 FI ] st'
| E_IfFalse : st st' b c1 c2,
  beval st b = false ->
  st =[ c2 ] st' ->
  st =[ TEST b THEN c1 ELSE c2 FI ] st'
| E_WhileFalse : b st c,
  beval st b = false ->
  st =[ WHILE b DO c END ] st
| E_WhileTrue : st st' st'' b c,
  beval st b = true ->
  st =[ c ] st' ->
  st' =[ WHILE b DO c END ] st' ->
  st =[ WHILE b DO c END ] st''
(* FILL IN HERE *)
where "st =[ c ] st' " := (ceval c st st').
```

```
Close Scope imp_scope.
```

作为 sanity check，使用你的定义应该能够证明以下断言：

```
Example havoc_example1 : empty_st =[ (HAVOC X)%imp ] (X !-> 0).
```

Proof.

(* FILL IN HERE *) Admitted.

```
Example havoc_example2 :
empty_st =[ (SKIP;; HAVOC Z)%imp ] (Z !-> 42).
```

Proof.

(* FILL IN HERE *) Admitted.

(* Do not modify the following line: *)

```
Definition manual_grade_for_Check_rule_for_HAVOC : option (nat*string)
:= None.
```

最后，我们重复上面的命令等价定义：

```
Definition cequiv (c1 c2 : com) : Prop := forall st st' : state,
st =[ c1 ] st' <-> st =[ c2 ] st'.
```

让我们应用这个定义来证明一些非确定性程序是等价还是不等价。

## 练习：3 星，标准 (havoc_swap)

以下两个程序是否等价？

```
Definition pxy :=
  (HAVOC X;; HAVOC Y)%imp.
```

```
Definition pyx :=
  (HAVOC Y;; HAVOC X)%imp.
```

如果你认为它们等价，请证明；如果你认为它们不等价，请证明。

```
Theorem pxy_cequiv_pyx :
  cequiv pxy pyx.
Proof. (* FILL IN HERE *) Admitted.
```

## 练习：4 星，标准，可选 (havoc_copy)

以下两个程序是否等价？

```
Definition ptwice :=
  (HAVOC X;; HAVOC Y)%imp.
```

```
Definition pcopy :=
  (HAVOC X;; Y ::= X)%imp.
```

如果你认为它们等价，请证明；如果你认为它们不等价，请证明。（提示：你可能会发现 assert 策略很有用。）

```
Theorem ptwice_cequiv_pcopy :
  cequiv ptwice pcopy.
Proof. (* FILL IN HERE *) Admitted.
```

我们在此使用的程序等价定义对可能永久循环的程序有一些微妙的后果。cequiv 表示，两个等价程序的可能终止结果集是相同的。然而，在像 Himp 这样具有非确定性的语言中，有些程序总是终止，有些程序总是发散，有些程序在某些运行中可以非确定性地终止，而在其他运行中发散。以下练习的最后部分说明了这种现象。

## 练习：4 星，高级 (p1_p2_term)

考虑以下命令：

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
    SKIP
  END)%imp.
```

直观地说，p1 和 p2 具有相同的终止行为：要么它们永久循环，要么它们以启动时的相同状态终止。我们可以用以下引理单独捕获 p1 和 p2 的终止行为：

```
Lemma p1_may_diverge : st st', st X <> 0 ->
~st =[ p1 ] st'.
Proof. (* FILL IN HERE *) Admitted.
```

```
Lemma p2_may_diverge : st st', st X <> 0 ->
~st =[ p2 ] st'.
Proof. (* FILL IN HERE *) Admitted.
```

## 练习：4 星，高级 (p1_p2_equiv)

使用这两个引理来证明 p1 和 p2 实际上是等价的。

```
Theorem p1_p2_equiv : cequiv p1 p2.
Proof. (* FILL IN HERE *) Admitted.
```

## 练习：4 星，高级 (p3_p4_inequiv)

证明以下程序不等价。（提示：p3 终止时 Z 的值应该是多少？p4 呢？）

```
Definition p3 : com :=
(Z ::= 1;;
WHILE ~ (X = 0) DO
HAVOC X;;
HAVOC Z
END) %imp.
```

```
Definition p4 : com :=
(X ::= 0;;
Z ::= 1)%imp.
```

```
Theorem p3_p4_inequiv : ~cequiv p3 p4.
Proof. (* FILL IN HERE *) Admitted.
```

## 练习：5 星，高级，可选 (p5_p6_equiv)

证明以下命令是等价的。（提示：如上所述，我们对 Imp 的 cequiv 定义只考虑可能的终止配置集：当给定相同的初始状态 st 时，两个程序等价当且仅当它们的可能终止状态集相同。如果 p5 终止，最终状态应该是什么？反过来说，是否总是可以使 p5 终止？）

```
Definition p5 : com :=
  (WHILE ~ (X = 1) DO
    HAVOC X
  END)%imp.

Definition p6 : com :=
  (X ::= 1)%imp.

Theorem p5_p6_equiv : cequiv p5 p6.
Proof. (* FILL IN HERE *) Admitted.

End Himp.
```

## 附加练习

## 练习：4 星，标准，可选 (for_while_equiv)

此练习扩展了 Imp 章节中的可选 add_for_loop 练习，其中要求你用 C 风格的 for 循环扩展命令语言。证明以下命令：

```
for (c1 ; b ; c2) {
  c3
}
```

与以下命令等价：

```
c1 ;
WHILE b DO
c3 ;
c2
END
```

```
(* FILL IN HERE *)
```

## 练习：3 星，标准，可选 (swap_noninterfering_assignments)

（提示：这个需要 functional_extensionality。）

```
Theorem swap_noninterfering_assignments: l1 l2 a1 a2,
l1 # l2 ->
var_not_used_in_aexp l1 a2 ->
var_not_used_in_aexp l2 a1 ->
cequiv
  (l1 := a1;; l2 := a2)
  (l2 := a2;; l1 := a1).
Proof.
(* FILL IN HERE *) Admitted.
```

## 练习：4 星，高级，可选 (capprox)

在此练习中，我们定义了一种称为 *程序近似* 的程序等价非对称变体。我们说程序 c1 *近似* 程序 c2，当且仅当对于 c1 终止的每个初始状态，c2 也终止并产生相同的最终状态。

正式地，程序近似定义如下：

```
Definition capapprox (c1 c2 : com) : Prop := forall st st',
  st =[ c1 ] st' -> st =[ c2 ] st'.
```

例如，程序

```
c1 = WHILE ~(X = 1) DO
  X := X - 1
END
```

近似 c2 = X ::= 1，但 c2 不近似 c1，因为当 X = 0 时 c1 不终止而 c2 终止。如果两个程序双向近似，则它们等价。

找出两个程序 c3 和 c4，使得它们互不近似。

```
Definition c3 : com
(* REPLACE THIS LINE WITH ":= _your_definition_ ." *). Admitted.
```

```
Definition c4 : com
(* REPLACE THIS LINE WITH ":= _your_definition_ ." *). Admitted.
```

```
Theorem c3_c4_different : ~capprox c3 c4 /\ ~capprox c4 c3.
Proof. (* FILL IN HERE *) Admitted.
```

找出一个近似其他所有程序的程序 cmin。

```
Definition cmin : com
(* REPLACE THIS LINE WITH ":= _your_definition_ ." *). Admitted.
```

```
Theorem cmin_minimal : forall c, capapprox cmin c.
Proof. (* FILL IN HERE *) Admitted.
```

最后，找出一个由程序近似保留（从左到右）的非平凡属性。

```
Definition zprop (c : com) : Prop
(* REPLACE THIS LINE WITH ":= _your_definition_ ." *). Admitted.

