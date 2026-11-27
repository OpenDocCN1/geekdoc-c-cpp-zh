

## 类型关系

Gamma x = T
-----------
Gamma x T
(T_Var)

(x > T11 ; Gamma) t12 T12
---------------------------
Gamma \x:T11.t12 T11->T12
(T_Abs)

Gamma t1 T11->T12
Gamma t2 T11
-------------
Gamma t1 t2 T12
(T_App)

Gamma tru Bool
(T_Tru)

Gamma fls Bool
(T_Fls)

Gamma t1 Bool Gamma t2 T Gamma t3 T
-----------------------------------
Gamma test t1 then t2 else t3 T
(T_Test)

我们可以将三元关系 Gamma t T 读作：“在 Gamma 的假设下，项 t 具有类型 T。”

```
Reserved Notation "Gamma ',' t ',' T" (at level 40).

Inductive has_type : context -> tm -> ty -> Prop :=
  | T_Var : forall x T,
      Gamma x = Some T ->
      Gamma var x T
  | T_Abs : forall x T11 t12 T12,
      (x > T11 ; Gamma) t12 T12 ->
      Gamma abs x T11 t12 Arrow T11 T12
  | T_App : forall T11 T12 Gamma t1 t2,
      Gamma t1 Arrow T11 T12 ->
      Gamma t2 T11 ->
      Gamma app t1 t2 T12
  | T_Tru : forall Gamma,
      Gamma tru Bool
  | T_Fls : forall Gamma,
      Gamma fls Bool
  | T_Test : forall Gamma t1 t2 t3 T,
      Gamma t1 Bool ->
      Gamma t2 T ->
      Gamma t3 T ->
      Gamma test t1 t2 t3 T

where "Gamma ',' t ',' T" := (has_type Gamma t T).
```

## 示例

```
Example typing_example_1 :
  empty ⊢ abs x Bool (var x) ⊢ Arrow Bool Bool.
Proof.
  apply T_Abs. apply T_Var. reflexivity. Qed.
```

请注意，由于我们将 has_type 构造子添加到了提示数据库中，auto 实际上可以立即求解此示例。

```
Example typing_example_1' :
  empty ⊢ abs x Bool (var x) ⊢ Arrow Bool Bool.
Proof. auto. Qed.
```

更多示例：

```
empty \x:A. \y:A→A. y (y x)
  A → (A→A) → A.
```

## 练习：2 星，标准，可选 (typing_example_2_full)

在不使用 auto、eauto 或 eapply（或……）的情况下，证明相同的结果。

```
Example typing_example_2_full :
  empty
  (abs x Bool
    (abs y (Arrow Bool Bool)
      (app (var y) (app (var y) (var x)))))
  (Arrow Bool (Arrow (Arrow Bool Bool) Bool)).
Proof.
  (* FILL IN HERE *) Admitted.
```

## 练习：2 星，标准 (typing_example_3)

正式证明以下类型推导成立：

```
Example typing_example_3 :
  T,
  empty
  (abs x (Arrow Bool Bool)
    (abs y (Arrow Bool Bool)
      (abs z Bool
        (app (var y) (app (var x) (var z))))))
```

使用 auto 证明。

```
(* FILL IN HERE *) Admitted.
```

我们也可以证明某些项是 *不可类型化* 的。例如，让我们检查一下是否不存在为项 \x:Bool. \y:Bool, x y 分配类型的类型推导——即，

```
\ T,
empty \x:Bool. \y:Bool, x y  T.
```

![](img/db308fc389ea4d8f8d0e3de086ebe28b_175_0.png)

## 练习：3 星，标准，可选 (typing_nonexample_3)

另一个反例：

```
\ (S T,
empty \x:S. x x  T).
```

Example typing_nonexample_3 :

```
\ (S T,
empty
(abs x S
(app (var x) (var x)))
T).
```

证明。

```
(* FILL IN HERE *) Admitted.
```

End STLC.

(* Thu Feb 7 20:09:24 EST 2019 *)

## STLCPROP

### STLC 的属性

```
Set Warnings "-notation-overridden,-parsing".
From PLF Require Import Maps.
From PLF Require Import Types.
From PLF Require Import Stlc.
From PLF Require Import Smallstep.
Module STLCProp.
Import STLC.
```

在本章中，我们将发展简单类型 lambda 演算的基本理论——特别是类型安全定理。

### 规范形式

正如我们在 Types 章节中看到的简单演算一样，建立归约和类型基本性质的第一步是识别每种类型可能的规范形式（即，已类型化的闭值）。对于 Bool，这些是布尔值 tru 和 fls；对于箭头类型，它们是 lambda 抽象。

```
Lemma canonical_forms_bool : t,
  empty |- t : Bool ->
  value t ->
  (t = tru) \/ (t = fls).
```

```
Lemma canonical_forms_fun : t T1 T2,
  empty |- t : Arrow T1 T2 ->
  value t ->
  exists u, t = abs x T1 u.
```

### 进展

进展定理告诉我们，已类型化的闭项不会卡住：要么一个已类型化的项是一个值，要么它可以执行一步归约。证明是我们在 Types 章节中看到的进展证明的相对直接的扩展。我们先用英语给出证明，然后给出正式版本。

```
Theorem progress : t T,
empty |- t T ->
value t \/ t', t --> t'.
```

证明：通过对 |- t T 的推导进行归纳。

- 推导的最后一条规则不能是 T_Var，因为变量在空上下文中永远不会被良好类型化。
- T_Tru、T_Fls 和 T_Abs 情况是平凡的，因为在每种情况下，通过检查规则我们可以看出 t 是一个值。
- 如果推导的最后一条规则是 T_App，那么 t 具有形式 t1 t2，其中 t1 和 t2 为某些项，且 |- t1 T2 -> T 以及 |- t2 T2 对于某个类型 T2 成立。第一个子推导的归纳假设表明，要么 t1 是一个值，要么它可以执行归约步骤。
  - 如果 t1 是一个值，则考虑 t2，根据第二个子推导的归纳假设，t2 也必须要么是一个值，要么可以执行一步。
    - 假设 t2 是一个值。由于 t1 是具有箭头类型的值，它必须是一个 lambda 抽象；因此 t1 t2 可以通过 ST_AppAbs 执行一步。
    - 否则，t2 可以执行一步，因此 t1 t2 也可以通过 ST_App2 执行一步。
  - 如果 t1 可以执行一步，那么 t1 t2 也可以通过 ST_App1 执行一步。
- 如果推导的最后一条规则是 T_Test，那么 t = test t1 then t2 else t3，其中 t1 具有类型 Bool。第一个归纳假设表明 t1 要么是一个值，要么执行一步。
  - 如果 t1 是一个值，那么由于它具有类型 Bool，它必须是 tru 或 fls。如果它是 tru，则 t 归约到 t2；否则它归约到 t3。
  - 否则，t1 执行一步，因此 t 也执行一步（通过 ST_Test）。

## 练习：3 星，高级 (progress_from_term_ind)。

证明进展也可以通过对项进行归纳，而不是对类型推导进行归纳来证明。

```
Theorem progress' : t T,
empty |- t T ->
value t \/ t', t --> t'.
Proof.
intros t.
induction t; intros T Ht; auto.
(* FILL IN HERE *) Admitted.
```

### 保持性

类型健全性属性的另一半是在归约过程中保持类型。为此，我们需要开发一些关于变量和替换的技术工具。自顶向下（从我们实际关心的高级属性到更有趣证明的各种情况所需的最低级技术引理），故事如下：

- 保持性定理通过对类型推导进行归纳来证明，这与我们在 Types 章节中所做的基本相同。唯一显著不同的情况是 ST_AppAbs 规则的情况，其定义使用了替换操作。要看到这一步保持类型，我们需要知道替换本身也保持类型。因此我们证明一个……
- 替换引理，指出将（闭）项 s 替换项 t 中的变量 x 会保持 t 的类型。证明通过对 t 的形式进行归纳，并需要查看替换定义中的所有不同情况。这一次，棘手的情况是变量和函数抽象的情况。在这两种情况下，我们发现我们需要取一个在某个上下文 Gamma 中已被证明为良好类型化的项 s，并在略有不同的上下文 Gamma ' 中考虑相同的项 s。为此，我们证明一个……
- 上下文不变性引理，表明在上下文 Gamma 的“无关紧要的变化”下保持类型——特别是，不影响项中任何自由变量的变化。最后，为此，我们需要对……给出仔细的定义……
- 项中的自由变量——即，在项中不位于绑定同名变量的封闭函数抽象范围内的位置使用的变量。

当然，为了让 Coq 满意，我们需要以相反的顺序形式化这个故事……

### 自由出现

如果项 t 包含某个不在标记为 x 的抽象之下的 x 的出现，则变量 x 在项 t 中是自由的。例如：

- 在 \x:T->U. x y 中，y 是自由的，但 x 不是。
- 在 (\x:T->U. x y) x 中，x 和 y 都是自由的。
- 在 \x:T->U. \y:T. x y 中，没有变量是自由的。

正式定义：

```
Inductive appears_free_in : string -> tm -> Prop :=
```

