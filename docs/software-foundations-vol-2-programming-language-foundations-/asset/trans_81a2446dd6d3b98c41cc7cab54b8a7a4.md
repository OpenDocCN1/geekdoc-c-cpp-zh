

```
(* The second subgoal becomes 3 > 3, which is not provable. *)
+ skip.

(* A correct proof: *)
- false. eapply le_gt_false.
+ eauto. (** here, eauto uses H, as expected, to prove ?x ≤ 3 *)
+ eauto. (** so the second subgoal becomes x > 3 *)

(* The same proof using false: *)
- false le_gt_false. eauto. eauto.

(* The lemmas le_not_gt and gt_not_le work as well *)
- false. le_not_gt. eauto. eauto.

Abort.
```

在上述示例中，`false le_gt_false; eauto` 可以证明目标，但 `false le_gt_false; auto` 不行，因为 `auto` 没有正确实例化存在性变量。请注意，`false* le_gt_false` 也无效，因为星号符号会先尝试调用 `auto`。因此，完成证明有两种可能性：要么调用 `false le_gt_false; eauto`，要么调用 `false* (le_gt_false 3)`。

## 传递性引理的自动化

有些引理绝不应添加为提示，因为它们会严重拖慢证明搜索速度。典型的例子是传递性结果。本节描述了该问题并提出了一种通用的解决方法。

考虑一个子类型关系，写作 `subtype S T`，它关联两个类型为 `typ` 的对象 S 和 T。假设该关系已被证明具有自反性和传递性。相应的引理名为 `subtype_refl` 和 `subtype_trans`。

```
Parameter typ : Type.

Parameter subtype : typ -> typ -> Prop.

Parameter subtype_refl : T,
subtype T T.

Parameter subtype_trans : S T U,
subtype S T -> subtype T U -> subtype S U.
```

将自反性作为提示添加通常是个好主意，因此让我们将子类型的自反性作为提示添加。

```
Hint Resolve subtype_refl.
```

将传递性作为提示添加通常是个坏主意。为了理解原因，让我们将其作为提示添加并看看会发生什么。因为一旦添加了提示就无法删除，我们将打开一个 "Section"，以便将传递性提示的范围限制在该节内。

```
Section HintsTransitivity.

Hint Resolve subtype_trans.
```

现在，考虑目标 `S T, subtype S T`，它显然无望被求解。让我们在这个目标上调用 `eauto`。

```
Lemma transitivity_bad_hint_1 : S T,
  subtype S T.
Proof.
  intros. (* debug *) eauto. (* Investigates 106 applications... *)
  Abort.
```

请注意，关闭该节后，提示 `subtype_trans` 将不再生效。

```
End HintsTransitivity.
```

在前面的示例中，证明搜索花费了大量时间，试图以各种可能的方式应用传递性和自反性。其过程可以总结如下。第一个目标是 `subtype S T`。由于自反性不适用，`eauto` 调用传递性，这产生了两个子目标，`subtype ?X` 和 `subtype ?X T`。因此，第一个子目标 `subtype ?S ?X` 很简单，只需应用自反性即可。这将 `?X` 与 `S` 统一。因此，第二个子目标 `subtype ?X T` 变成了 `subtype S T`，这正是我们开始时的目标...

传递性引理的问题在于它适用于任何以子类型关系为结论的目标。正因为如此，`eauto` 会不断尝试应用它，尽管它大多数时候并不能帮助求解目标。因此，绝不应将传递性引理作为证明搜索的提示添加。

有一种通用的解决方法，可以在不牺牲效率的前提下利用自动化来利用传递性引理。这种解决方法依赖于一种称为 "external hint"（外部提示）的强大机制。该机制允许手动描述在证明搜索期间应尝试特定引理的条件。

对于子类型的传递性情况，我们将告诉 Coq 仅在证明上下文中已经包含形式为 `subtype S T` 或 `subtype T U` 的假设时，才尝试对形式为 `subtype S U` 的目标应用传递性引理。换句话说，只有在有证据表明此应用可能有帮助时，我们才应用传递性引理。要设置这个 "external hint"，需要编写以下内容。

```
Hint Extern 1 (subtype ?S ?U)
  match goal with
  | H: subtype ?S ?T _ apply (@subtype_trans S T U)
  | H: subtype ?T ?U _ apply (@subtype_trans S T U)
  end.
```

此提示声明可以这样理解。

- `"Hint Extern"` 引入提示。
- 数字 `"1"` 对应证明搜索的优先级。在实践中，使用什么优先级并不那么重要。
- 模式 `subtype ?S ?U` 描述了该模式应适用的目标类型。问号用于指示变量 `?S` 和 `?U` 应在提示描述的其余部分绑定到某个值。
- 构造 `match goal with ... end` 尝试在目标、证明上下文或两者中识别模式。
- 第一个模式是 `H : subtype S ?T _`。它表示上下文中应包含类型为 `subtype S ?T` 的假设 `H`，其中 `S` 必须与目标中的相同，而 `?T` 可以是任何值。
- `H : subtype S ?T _` 末尾的符号 `_` 表示我们不对证明义务的外观施加进一步条件。
- 其后的分支 `apply (@subtype_trans S T U)` 表示，如果目标形式为 `subtype S U` 且存在形式为 `subtype S T` 的假设，那么我们应尝试应用在参数 `S`、`T` 和 `U` 上实例化的传递性引理。（注意：`subtype_trans` 前面的符号 `@` 仅在激活 "Implicit Arguments" 功能时才实际需要。）
- 另一个分支对应形式为 `H : subtype ?T U` 的假设，是对称的。

注意：相同的外部提示可以重复用于任何其他传递关系，只需将 `subtype` 重命名为该关系的名称即可。

让我们看一个说明提示如何工作的示例。

```
Lemma transitivity_workaround_1 : T1 T2 T3 T4,
  subtype T1 T2 ->
  subtype T2 T3 ->
  subtype T3 T4 ->
  subtype T1 T4.
Proof.
  intros. (* debug *) eauto.
  (* The trace shows the external hint being used *)
  Qed.
```

我们还可以检查新的外部提示不会遭受复杂度爆炸。

```
Lemma transitivity_workaround_2 : S T,
  subtype S T.
Proof.
  intros. (* debug *) eauto. (* Investigates 0 applications *)
  Abort.
```

## 决策过程

决策过程能够求解陈述采用特定形式的证明义务。本节描述了三种有用的决策过程。策略 `omega` 处理涉及算术和不等式的目标，但不处理一般乘法。策略 `ring` 处理涉及算术（包括乘法）的目标，但不支持不等式。策略 `congruence` 能够通过利用证明上下文中可用的等式来证明等式和不等式。

## Omega

策略 `omega` 支持自然数（类型 `nat`）以及整数（类型 `Z`，通过包含模块 `ZArith` 可用）。它支持加法、减法、等式和不等式。在使用 `omega` 之前，需要按如下方式导入模块 `Omega`。

```
Require Import Omega.
```

这里有一个例子。设 `x` 和 `y` 为两个自然数（它们不能为负数）。假设 `y` 小于 4，假设 `x+x+1` 小于 `y`，并且假设 `x` 不为零。那么，`x` 必须等于 1。

```
Lemma omega_demo_1 : (x y : nat),
  (y <= 4) ->
  (x + x + 1 <= y) ->
  (x <> 0) ->
  (x = 1).
Proof. intros. omega. Qed.
```

另一个例子：如果 `z` 是 `x` 和 `y` 的平均值，且 `x` 和 `y` 之间的差最多为 4，那么 `x` 和 `z` 之间的差最多为 2。

```
Lemma omega_demo_2 : (x y z : nat),
  (x + y = z + z) ->
  (x - y <= 4) ->
  (x - z <= 2).
Proof. intros. omega. Qed.
```

如果上下文中的数学事实相互矛盾，可以使用 `omega` 证明 `False`。在下面的例子中，对 `x` 和 `y` 值的约束不能同时全部满足。

```
Lemma omega_demo_3 : (x y : nat),
  (x + 5 <= y) ->
  (y - x < 3) ->
  False.
Proof. intros. omega. Qed.
```

注意：`omega` 只能在结论归约为 `False` 时通过矛盾证明目标。当结论是任意命题 `P` 时，策略 `omega` 总是失败，尽管 `False` 蕴含任何命题 `P`（根据 `ex_falso_quodlibet`）。

```
Lemma omega_demo_4 : (x y : nat) (P : Prop),
  (x + 5 <= y) ->
  (y - x < 3) ->
  P.
Proof.
  intros.
  (* Calling omega at this point fails with the message:
     "Omega: Can't solve a goal with proposition variables" *)
  (* So, one needs to replace the goal by False first. *)
  false. omega.
Qed.

