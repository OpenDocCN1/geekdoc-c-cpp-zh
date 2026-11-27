

Theorem zprop_preserving : c c',
zprop c -> capprop c c' -> zprop c'.
Proof. (* FILL IN HERE *) Admitted.
(* Thu Feb 7 20:09:23 EST 2019 *)

## HOARE

### 霍尔逻辑，第一部分

```
Set Warnings "-notation-overridden,-parsing".
From PLF Require Import Maps.
From Coq Require Import Bool.Bool.
From Coq Require Import Arith.Arith.
From Coq Require Import Arith.EqNat.
From Coq Require Import Arith.PeanoNat. Import Nat.
From Coq Require Import omega.Omega.
From PLF Require Import Imp.
```

在《逻辑基础》（软件基础，第 1 卷）的最后一章中，我们开始将课程第一部分开发的数学工具应用于研究一门名为 Imp 的小型编程语言的理论。

- 我们为 Imp 定义了一种 *抽象语法树* 类型，以及一种 *求值关系*（状态上的偏函数），用于指定程序的 *操作语义*。

我们定义的语言虽小，却涵盖了 C、C++ 和 Java 等全功能语言的一些关键特性，包括可变状态的基本概念以及一些常见的控制结构。

- 我们证明了若干 *元理论性质* —— 这里的“元”是指它们是关于语言整体的性质，而非语言中特定程序的性质。这些性质包括：

  - 求值的确定性
  - 一些不同定义写法的等价性（例如，算术表达式求值的函数式定义和关系式定义）
  - 某些程序类的保证终止
  - 若干有用程序变换的正确性（在保持语义的意义上）
  - 程序的行为等价性（在 `Equiv` 章中）

如果我们在此停止，我们已经拥有了一些有用的东西：一组用于定义和讨论编程语言及其特性的工具，这些工具在数学上精确、灵活且易于使用，并应用于一组关键属性。所有这些属性都是语言设计者、编译器编写者和用户可能关心的知识。事实上，其中许多属性对于我们理解所使用的编程语言如此基础，以至于我们可能不会自觉地将其视为“定理”。但看似直观明显的属性有时可能非常微妙（有时也微妙地错误）。

我们将在本卷后面讨论 _类型_ 和 _类型健全性_ 时再次回到整体语言的元理论属性主题。不过，在本章中，我们转向另一组问题。

我们的目标是进行一些简单的 _程序验证_ 示例——即，使用 Imp 的精确定义，正式证明特定程序满足其行为的特定规格说明。我们将开发一种称为 _Floyd-Hoare 逻辑_（通常简称为 _霍尔逻辑_）的推理系统，其中 Imp 的每个语法结构都配备了一个通用的“证明规则”，可用于组合式地推理涉及该结构的程序的正确性。

霍尔逻辑起源于 20 世纪 60 年代，并一直至今仍是密集研究的主题。它是学术界和工业界用于指定和验证真实软件系统的众多工具的核心。

霍尔逻辑结合了两个优美的想法：一种以自然方式编写程序 _规格说明_ 的方法，以及一种 _组合式证明技术_，用于证明程序相对于此类规格说明的正确性——这里的“组合式”是指证明的结构直接反映了它们所涉及的程序的结构。

本章概述……

### 主题：

- 针对 Imp 程序的 _函数式正确性_ 进行推理的系统方法

### 目标：

- 用于 _程序规格说明_ 的自然记法，以及

- 用于程序正确性的 _组合式_ 证明技术

### 计划：

- 规格说明（断言 / 霍尔三元组）

- 证明规则

- 循环不变式

- 带注释的程序

- 示例

### 断言

要讨论程序的规格说明，我们首先需要一种方式来对程序执行过程中特定点上成立的属性进行 _断言_ —— 即，关于执行到达该点时当前内存状态的声明。正式地说，断言只是由 _状态_ 索引的一族命题。

```
Definition Assertion := state -> Prop.
```

### 练习：1 星，标准，可选（断言）

用英语（或你喜欢的其他自然语言）改写以下断言。

```
Module ExAssertions.

Definition as1 : Assertion := fun st => st X = 3.
Definition as2 : Assertion := fun st => st X <= st Y.
Definition as3 : Assertion :=
  fun st => st X = 3 \/ st X <= st Y.
Definition as4 : Assertion :=
  fun st => st Z * st Z <= st X
    /\ ((S (st Z)) * (S (st Z))) <= st X.
Definition as5 : Assertion := fun st => True.
Definition as6 : Assertion := fun st => False.

(* FILL IN HERE *)
End ExAssertions.
```

这种编写断言的方式可能有点繁琐，原因有二：(1) 我们编写的每个断言都将以 `fun st` 开头；(2) 这个状态 `st` 是我们在断言中查找变量时唯一使用的状态（我们永远不需要同时讨论两个不同的内存状态）。为了非正式地讨论示例，我们将采用一些简化约定：我们将删除开头的 `fun st` ，并只写 `X` 来表示 `st X`。因此，我们不再编写

```
fun st => (st Z) * (st Z) <= m
  /\ ((S (st Z)) * (S (st Z))) <= m
```

我们将只写

```
Z * Z <= m /\ ((S Z) * (S Z) <= m).
```

这个示例还说明了我们在整个霍尔逻辑章节中将使用的一个约定：在非正式断言中，X、Y 和 Z 等大写字母是 Imp 变量，而 x、y、m 和 n 等小写字母是普通的 Coq 变量（类型为 `nat`）。这就是为什么在从非正式表达转换为正式表达时，我们将 `X` 替换为 `st X` 但保留 `m` 不变。

给定两个断言 `P` 和 `Q`，如果在某个状态 `st` 中 `P` 成立时 `Q` 也成立，则我们说 `P` _蕴含_ `Q`，记作 `P --> Q`。

```
Definition assert_implies (P Q : Assertion) : Prop :=
  forall st, P st --> Q st.
```

```
Notation "P --> Q" := (assert_implies P Q)
  (at level 80) : hoare_spec_scope.
Open Scope hoare_spec_scope.
```

（这里的 `hoare_spec_scope` 注解告诉 Coq，此记法不是全局的，而是旨在特定上下文中使用。`Open Scope` 告诉 Coq，此文件是这样的上下文之一。）

我们还需要断言之间蕴含的“当且仅当”变体：

```
Notation "P <==> Q" :=
  (P --> Q /\ Q --> P) (at level 80) : hoare_spec_scope.
```

### 霍尔三元组

接下来，我们需要一种方式来对命令的行为做出正式的声明。

一般来说，命令的行为是将一个状态转换为另一个状态，因此用命令执行前后为真的断言来表达关于命令的声明是很自然的：

- 如果命令 c 在满足断言 P 的状态下启动，并且 c 最终在某个最终状态下终止，那么这个最终状态将满足断言 Q。

这样的声明称为霍尔三元组。断言 P 称为 c 的前置条件，而 Q 是后置条件。

正式定义：

```
Definition hoare_triple
  (P : Assertion) (c : com) (Q : Assertion) : Prop :=
  forall st st',
  st = [ c ] st' ->
  P st ->
  Q st'.
```

由于我们将大量使用霍尔三元组，拥有一个紧凑的记法很有用：

```
{{P}} c {{Q}}.
```

（传统的记法是 {P} c {Q}，但单花括号在 Coq 中已用于其他用途。）

```
Notation "{{ P }} c {{ Q }}" :=
  (hoare_triple P c Q) (at level 90, c at next level)
  : hoare_spec_scope.
```

### 练习：1 星，标准，可选（三元组）

用英语改写以下霍尔三元组。

- 1) `{{True}} c {{X = 5}}`

- 2) `{{X = m}} c {{X = m + 5}}`

- 3) `{{X <= Y}} c {{Y <= X}}`

