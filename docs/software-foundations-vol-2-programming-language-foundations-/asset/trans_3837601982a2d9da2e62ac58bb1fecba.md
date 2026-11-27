

apply multi_refl.
Qed.

证明反复应用 multi_step，直到项达到规范形式。幸运的是，中间步骤的子证明足够简单，auto 配合适当的提示即可解决它们。

```
Hint Constructors step value.
Example step_example' :
(P (C 3) (P (C 3) (C 4)))
-->* (C 10).
Proof.
apply multi_step. auto. simpl.
apply multi_step. auto. simpl.
apply multi_refl.
Qed.
```

以下自定义 Tactic Notation 定义捕获了这一模式。此外，在每一步之前，我们会打印当前目标，以便跟踪项是如何被约简的。

```
Tactic Notation "?xgoal" :=
match goal with ?x idtac x end.
```

```
Tactic Notation "normalize" :=
repeat (print_goal; apply multi_step ;
[(eauto 10; fail) | (instantiate; simpl)]);
apply multi_refl.
```

```
Example step_example'' :
(P (C 3) (P (C 3) (C 4)))
-->* (C 10).
Proof.
normalize.
(* The print_goal in the normalize tactic shows
a trace of how the expression reduced...
(P (C 3) (P (C 3) (C 4))) -->* C 10
(P (C 3) (C 7)) -->* C 10
(C 10 -->* C 10
*)
Qed.
```

normalize 战术还提供了一种计算项的规范形式的简单方法，即从带有存在性绑定变量的目标开始。

```
Example step_example''' : exists e',
(P (C 3) (P (C 3) (C 4)))
-->* e'.
Proof.
apply ex_intro. normalize.
(* This time, the trace is:
(P (C 3) (P (C 3) (C 4))) -->* ?e')
(P (C 3) (C 7)) -->* ?e')
(C 10 -->* ?e')
where ?e' is the variable ``guessed'' by apply. *)
Qed.
```

### 练习：1 星，标准 (normalize_ex)

```
Theorem normalize_ex : exists e',
  (P (C 3) (P (C 2) (C 1)))
-->* e' /\ value e'.
Proof.
(* FILL IN HERE *) Admitted.
```

### 练习：1 星，标准，可选 (normalize_ex')

为进行比较，请使用 apply 而不是 eapply 来证明它。

```
Theorem normalize_ex' : exists e',
  (P (C 3) (P (C 2) (C 1)))
-->* e' /\ value e'.
Proof.
(* FILL IN HERE *) Admitted.
```

(* Thu Feb 7 20:09:24 EST 2019 *)

## 类型

### 类型系统

我们的下一个主要主题是 *类型系统*——根据表达式结果的“形状”对表达式进行分类的静态程序分析。我们将从最简单可想象的语言的类型化版本开始，介绍类型和类型规则的基本思想，以及关于类型系统的基本定理：*类型保持* 和 *进展*。在 *Stlc* 章节中，我们将进入 *简单类型 lambda 演算*，它是每种现代函数式编程语言（包括 Coq）的核心。

```
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Arith.Arith.
From PLF Require Import Maps.
From PLF Require Import Imp.
From PLF Require Import Smallstep.
Hint Constructors multi.
```

## 类型化算术表达式

为引出对类型系统的讨论，我们像往常一样从一个微小的玩具语言开始。我们希望它有可能因为运行时类型错误而导致程序出错，因此我们需要比 *Smallstep* 章节中使用的常量和加法语言稍微复杂一点的东西：单一数据类型（例如，数字）太简单了，但只有两种类型（数字和布尔值）就足以讲述一个有趣的故事。

语言定义完全是常规的。

### 语法

以下是非正式的语法：

```
t ::= tru
    | fls
    | test t then t else t
    | zro
    | scc t
    | prd t
    | iszro t
```

以下是正式定义：

```
Inductive tm : Type :=
  | tru : tm
  | fls : tm
  | test : tm -> tm -> tm -> tm
  | zro : tm
  | scc : tm -> tm
  | prd : tm -> tm
  | iszro : tm -> tm.
```

值是 tru、fls 和数值……

```
Inductive bvalue : tm -> Prop :=
  | bv_tru : bvalue tru
  | bv_fls : bvalue fls.
```

```
Inductive nvalue : tm -> Prop :=
  | nv_zro : nvalue zro
  | nv_scc : forall t, nvalue t -> nvalue (scc t).
```

```
Definition value (t : tm) := bvalue t \/ nvalue t.
```

```
Hint Constructors bvalue nvalue.
Hint Unfold value.
Hint Unfold update.
```

### 操作语义

首先是非正式的单步关系……

```
test tru then t1 else t2 --> t1       (ST_TestTru)

test fls then t1 else t2 --> t2       (ST_TestFls)

       t1 --> t1'
test t1 then t2 else t3 --> test t1' then t2 else t3   (ST_Test)

       t1 --> t1'
scc t1 --> scc t1'                   (ST_Scc)

       prd zro --> zro                      (ST_PrdZro)

numeric value v1
----------------
prd (scc v1) --> v1   (ST_PrdScc)

  t1 --> t1'
-------------
prd t1 --> prd t1'   (ST_Prd)

---------------
iszro zro --> tru   (ST_IszroZro)

  numeric value v1
------------------
iszro (scc v1) --> fls   (ST_IszroScc)

  t1 --> t1'
-------------
iszro t1 --> iszro t1'   (ST_Iszro)
```

……然后是正式定义：

```
Reserved Notation "t1 '-->' t2" (at level 40).
```

```
Inductive step : tm -> tm -> Prop :=
  | ST_TestTru : t1 t2,
      (test tru t1 t2) --> t1
  | ST_TestFls : t1 t2,
      (test fls t1 t2) --> t2
  | ST_Test : t1 t1' t2 t3,
      t1 --> t1' ->
      (test t1 t2 t3) --> (test t1' t2 t3)
  | ST_Scc : t1 t1',
      t1 --> t1' ->
      (scc t1) --> (scc t1')
  | ST_PrdZro :
      (prd zro) --> zro
  | ST_PrdScc : t1,
      nvalue t1 ->
      (prd (scc t1)) --> t1
  | ST_Prd : t1 t1',
      t1 --> t1' ->
      (prd t1) --> (prd t1')
  | ST_IszroZro :
      (iszro zro) --> tru
  | ST_IszroScc : t1,
      nvalue t1 ->
      (iszro (scc t1)) --> fls
  | ST_Iszro : t1 t1',
      t1 --> t1' ->
      (iszro t1) --> (iszro t1')
```

```
where "t1 '-->' t2" := (step t1 t2).
```

```
Hint Constructors step.
```

请注意，步关系并不关心被步的表达式在全局是否有意义——它只是检查 *下一步* 约简中的操作是否应用于正确种类的操作数。例如，项 `scc tru` 不能进行一步，但几乎同样显然荒谬的项

```
scc (test tru then tru else tru)
```

可以进行一步（在卡住之前）。

### 规范形式和值

关于这个步关系首先要注意的有趣一点是，Smallstep 章节中的强进展定理在这里不成立。也就是说，存在既是规范形式（不能进行一步）又不是值的项（因为我们没有将它们包含在可能的“约简结果”定义中）。这样的项是 *卡住* 的。

```
Notation step_normal_form := (normal_form step).
```

```
Definition stuck (t : tm) : Prop :=
step_normal_form t /\ ~ value t.
```

```
Hint Unfold stuck.
```

### 练习：2 星，标准 (some_term_is_stuck)

```
Example some_term_is_stuck :
exists t, stuck t.
```

```
Proof. (* FILL IN HERE *) Admitted.
```

然而，尽管在这个语言中值和规范形式 *不* 相同，但值的集合是规范形式集合的子集。这一点很重要，因为它表明我们没有意外地定义某些值仍然可以进行一步。

### 练习：3 星，标准 (value_is_nf)

```
Lemma value_is_nf : forall t,
value t -> step_normal_form t.
```

(提示：在证明中，你会到达一个需要使用归纳法来推理已知为数值的项的地步。这种归纳可以对项本身进行，也可以对它是数值的证据进行。无论哪种情况，证明都能成立，但你会发现一种方法比另一种要短得多。为了练习，请尝试两种方式都完成证明。)

### 练习：3 星，标准，可选 (step_deterministic)

使用 value_is_nf 表明步关系也是确定的。

```
Theorem step_deterministic:
  deterministic step.
Proof with eauto.
  (* FILL IN HERE *) Admitted.
```

### 类型化

下一个关键观察是，尽管这个语言有卡住的项，但它们总是荒谬的，以我们甚至不想赋予意义的方式混合布尔值和数字。我们可以通过定义一个类型关系来轻松排除这种类型错误的项，该关系将项与其最终结果的类型（数字或布尔值）相关联。

```
Inductive ty : Type :=
  | Bool : ty
  | Nat : ty.
```

在非正式记法中，类型关系通常写作 \vdash t \in T，读作 "t has type T"。该符号称为“转式”。下面，我们将看到更丰富的类型关系，其中一个或多个额外的“上下文”参数写在转式的左侧。目前，上下文始终为空。

```
-------
tru Bool
(T_Tru)

-------
fls Bool
(T_Fls)

t1 Bool   t2 T   t3 T
--------------------------------
test t1 then t2 else t3 T
(T_Test)

-------
zro Nat
(T_Zero)

t1 Nat
-------
scc t1 Nat
(T_Succ)

t1 Nat
-------
prd t1 Nat
(T_Prd)

t1 Nat
-------
iszro t1 Bool
(T_Iszro)
```

```
Reserved Notation "t \in T" (at level 40).

