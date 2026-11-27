

但是 Coq 不总是选择漂亮的变量名。我们可以使用 rename 策略重命名上下文中的条目：rename a into a1 会将当前目标和上下文中的 a 改为 a1。）

remember (fold_constants_aexp a1) as a1' eqn:Heqa1'.
remember (fold_constants_aexp a2) as a2' eqn:Heqa2'.
replace (aeval st a1) with (aeval st a1') by
  (subst a1'; rewrite <- fold_constants_aexp_sound; reflexivity).
replace (aeval st a2) with (aeval st a2') by
  (subst a2'; rewrite <- fold_constants_aexp_sound; reflexivity).
destruct a1'; destruct a2'; try reflexibility.

(* 唯一有趣的情况是当 a1 和 a2 都在折叠后变成常量时 *)
simpl. destruct (n =? n0); reflexibility.

- (* Ble *)
(* 此处填充 *) admit.

- (* BNot *)
simpl. remember (fold_constants_bexp b) as b' eqn:Heqb'.
rewrite IHb.
destruct b'; reflexibility.

- (* BAnd *)
simpl.
remember (fold_constants_bexp b1) as b1' eqn:Heqb1'.
remember (fold_constants_bexp b2) as b2' eqn:Heqb2'.
rewrite IHb1. rewrite IHb2.
destruct b1'; destruct b2'; reflexibility.

(* 此处填充 *) Admitted.

## 练习：3 星，标准 (fold_constants_com_sound)

完成以下证明的 WHILE 情况。

```
Theorem fold_constants_com_sound :
  forall c,
  ctrans_sound fold_constants_com_sound c.
Proof.
  unfold ctrans_sound. intros c.
  induction c; simpl.
  - (* SKIP *) apply refl_cequiv.
    (* ::= *)
    apply CAss_congruence.
    apply fold_constants_aexp_sound.
  - (* ; *)
    apply CSeq_congruence; assumption.
  - (* TEST *)
    assert (equiv b (fold_constants_bexp b)). {
      apply fold_constants_bexp_sound. }
    destruct (fold_constants_bexp b) eqn:Heqb;
    try (apply CIf_congruence; assumption).
    (* (If the optimization doesn't eliminate the if, then the
       result is easy to prove from the IH and
       fold_constants_bexp_sound.) *)
    + (* b always true *)
      apply trans_cequiv with c1; try assumption.
      apply TEST_true; assumption.
+ (* b always false *)
  apply trans_cequiv with c2; try assumption.
  apply TEST_false; assumption.
- (* WHILE *)
  (* FILL IN HERE *) Admitted.
```

## (0 + n) 消除的健全性，再访

## 练习：4 星，高级，可选 (optimize_0plus)

回顾《逻辑基础》Imp 章节中 optimize_0plus 的定义：

```
Fixpoint optimize_0plus (e:aexp) : aexp :=
  match e with
  | ANum n => ANum n
  | APlus (ANum 0) e2 => optimize_0plus e2
  | APlus e1 e2 => APlus (optimize_0plus e1) (optimize_0plus e2)
  | AMinus e1 e2 => AMinus (optimize_0plus e1) (optimize_0plus e2)
  | AMult e1 e2 => AMult (optimize_0plus e1) (optimize_0plus e2)
  end.
```

请注意，此函数定义在旧的 aexp 上，不涉及状态。

编写此函数的新版本，以考虑变量，以及 bexp 和命令的类似版本：

- optimize_0plus_aexp
- optimize_0plus_bexp
- optimize_0plus_com

证明这三个函数是健全的，如同我们对 fold_constants_.* 所做的那样。请确保在 optimize_0plus_com 的证明中使用一致性引理——否则证明会很长！

然后定义一个命令优化器，它首先折叠常量（使用 fold_constants_com），然后消除 0 + n 项（使用 optimize_0plus_com）。

- 给出此优化器输出的一个有意义示例。
- 证明该优化器是健全的。（这部分应该非常简单。）

## 证明不等价性

假设 c1 是形式为 X ::= a1;; Y ::= a2 的命令，c2 是命令 X ::= a1;; Y ::= a2'，其中 a2' 是通过将 a1 替换为 a2 中所有 X 的出现而形成的。例如，c1 和 c2 可能是：

```
c1 = (X ::= 42 + 53;;
      Y ::= Y + X)
c2 = (X ::= 42 + 53;;
      Y ::= Y + (42 + 53))
```

显然，这个特定的 c1 和 c2 是等价的。这在一般情况下成立吗？

我们稍后会看到这并不成立，但现在值得停下来，看看你能否自己找到一个反例。

更正式地说，这里是将算术表达式 u 替换为另一个表达式 a 中给定变量 x 的每个出现的函数：

```
Fixpoint subst_aexp (x : string) (u : aexp) (a : aexp) : aexp :=
  match a with
  | ANum n => ANum n
  | AId x' => if eqb_string x x' then u else AId x'
  | APlus a1 a2 => APlus (subst_aexp x u a1) (subst_aexp x u a2)
  | AMinus a1 a2 => AMinus (subst_aexp x u a1) (subst_aexp x u a2)
  | AMult a1 a2 => AMult (subst_aexp x u a1) (subst_aexp x u a2)
  end.
```

示例 subst_aexp_ex：

```
subst_aexp X (42 + 53) (Y + X)%imp
= (Y + (42 + 53))%imp.
```

这里是我们感兴趣的属性，表达了上述描述的命令 c1 和 c2 总是等价的主张。

```
Definition subst_equiv_property := forall x1 x2 a1 a2,
  cequiv (x1 ::= a1;; x2 ::= a2)
         (x1 ::= a1;; x2 ::= subst_aexp x1 a1 a2).
```

不幸的是，该属性并不总是成立——也就是说，并非对于所有 x1、x2、a1 和 a2 都成立，

```
cequiv (x1 ::= a1;; x2 ::= a2)
(x1 ::= a1;; x2 ::= subst_aexp x1 a1 a2).
```

要看到这一点，假设（为了矛盾）对于所有 x1、x2、a1 和 a2，我们有

```
cequiv (x1 ::= a1;; x2 ::= a2)
  (x1 ::= a1;; x2 ::= subst_aexp x1 a1 a2).
```

考虑以下程序：

```
X ::= X + 1;; Y ::= X
```

请注意

```
empty_st = [ X ::= X + 1;; Y ::= X ] st1,
```

其中 st1 = (Y !-> 1 ; X !-> 1) 。

根据假设，我们知道

```
cequiv (X ::= X + 1;;
       Y ::= X)
      (X ::= X + 1;;
       Y ::= X + 1)
```

因此，根据 cequiv 的定义，我们有

```
empty_st = [ X ::= X + 1;; Y ::= X + 1 ] st1.
```

但我们也可以推导

```
empty_st = [ X ::= X + 1;; Y ::= X + 1 ] st2,
```

其中 st2 = (Y !-> 2 ; X !-> 1)。但 st1 <> st2，这是一个矛盾，因为 ceval 是确定性的！

```
Theorem subst_inequiv :
  ~subst_equiv_property.
```

![](img/db308fc389ea4d8f8d0e3de086ebe28b_35_0.png)

## 练习：4 星，标准，可选 (better_subst_equiv)

我们上面想到的等价性并非完全荒谬——它实际上几乎是正确的。要使其正确，我们只需要排除变量 x 出现在第一个赋值语句右侧的情况。

```
Inductive var_not_used_in_aexp (x : string) : aexp -> Prop :=
  | VNUNum : n, var_not_used_in_aexp x (ANum n)
  | VNUId : y, x <> y -> var_not_used_in_aexp x (AId y)
  | VNUPlus : a1 a2,
      var_not_used_in_aexp x a1 ->
      var_not_used_in_aexp x a2 ->
      var_not_used_in_aexp x (APlus a1 a2)
  | VNUMinus : a1 a2,
      var_not_used_in_aexp x a1 ->
      var_not_used_in_aexp x a2 ->
      var_not_used_in_aexp x (AMinus a1 a2)
  | VNUMult : a1 a2,
    var_not_used_in_aexp x a1 ->
    var_not_used_in_aexp x a2 ->
    var_not_used_in_aexp x (AMult a1 a2).
```

```
Lemma aeval_weakening : forall x st a ni,
var_not_used_in_aexp x a ->
aeval (x !-> ni ; st) a = aeval st a.
```

```
Proof.
(* FILL IN HERE *) Admitted.
```

使用 var_not_used_in_aexp，形式化并证明 subst_equiv_property 的一个正确版本。

```
(* FILL IN HERE *)
```

## 练习：3 星，标准 (inequiv_exercise)

证明无限循环与 SKIP 不等价

```
Theorem inequiv_exercise:
cequiv (WHILE true DO SKIP END) SKIP.
Proof.
(* FILL IN HERE *) Admitted.
```

## 扩展练习：非确定性 Imp

如我们所见（在 Imp 章节的定理 ceval_deterministic 中），Imp 的求值关系是确定性的。然而，非确定性是许多真实编程语言定义的重要组成部分。例如，在许多命令式语言（如 C 及其亲缘语言）中，函数参数的求值顺序是未指定的。程序片段

```
x = 0;
f(++x, x)
```

可能会以参数 (1, 0) 或 (1, 1) 调用 f，具体取决于编译器如何排序。这对程序员来说可能有点令人困惑，但它为编译器编写者提供了有用的自由。

在此练习中，我们将扩展 Imp，添加一个简单的非确定性命令，并研究这一变化如何影响程序等价性。新命令的语法为 HAVOC X，其中 X 是一个标识符。执行 HAVOC X 的效果是非确定性地向变量 X 赋予一个任意数字。例如，在执行以下程序后：
