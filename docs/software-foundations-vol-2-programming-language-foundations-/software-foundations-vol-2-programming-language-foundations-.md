# 软件基础 第2卷 编程语言基础 第2版








阅读

下载


## 前言

### 顶部

### 欢迎

## 概览

- 程序验证
- 类型系统
- 延伸阅读

### 给教师的说明

### 致谢

## 程序等价性 (Equiv)

### 顶部

### 行为等价性

- 定义
- 简单示例

### 行为等价性的性质

- 行为等价性是等价关系
- 行为等价性是同余关系

### 程序变换

- 常量折叠变换
- 常量折叠的健全性

### 证明不等式

### 扩展练习：非确定性 Imp

### 附加练习

## 霍尔逻辑 第一部分 (Hoare)

### 顶部

### 断言

### 霍尔三元组

### 证明规则

- 赋值
- 后继
- 旁白：`eapply` 策略
- 跳过
- 顺序执行
- 条件语句
- 循环

### 总结

### 附加练习

## 霍尔逻辑 第二部分 (Hoare2)

### 顶部

### 装饰程序

- 示例：使用加法和减法交换
- 示例：简单条件语句
- 示例：归约为零
- 示例：除法

### 寻找循环不变式

- 示例：慢减法
- 练习：慢赋值
- 练习：慢加法
- 示例：奇偶性
- 示例：求平方根
- 示例：平方
- 练习：阶乘
- 练习：最小值
- 练习：幂级数

### 最弱前置条件（可选）

### 正式装饰程序（高级）

- 语法
- 提取验证条件
- 自动化

### 示例

- 进一步练习

## 霍尔逻辑作为逻辑 (HoareAsLogic)

### 顶部

### 定义

### 性质

## 小步操作语义 (Smallstep)

### 顶部

### 玩具语言

### 关系

- 值
- 强进展与范式

### 多步归约

- 示例
- 再论范式
- 大步与小步的等价性
- 附加练习

### 小步 Imp

### 并发 Imp

### 小步栈机器

### 旁白：`normalize` 策略

## 类型系统 (Types)

### 顶部

### 带类型的算术表达式

- 语法
- 操作语义
- 范式与值
- 类型化
- 进展
- 类型保持
- 类型健全性
- 附加练习

## 简单类型 lambda 演算 (Stlc)

### 顶部

### 概览

### 语法

- 类型
- 项

### 操作语义

- 值
- 替换
- 归约
- 示例

### 类型化

- 上下文
- 类型化关系
- 示例

### STLC 的性质 (StlcProp)

### 顶部

### 规范式

### 进展

### 保持性

- 自由出现
- 替换
- 主定理

### 类型健全性

### 类型唯一性

### 附加练习

- 练习：带算术的 STLC

## 关于简单类型 lambda 演算的更多内容 (MoreStlc)

### 顶部

### STLC 的简单扩展

- 数字
- Let 绑定
- 对
- 单位类型
- 和类型
- 列表
- 一般递归
- 记录

### 练习：形式化扩展

- 示例
- 类型化的性质

## 子类型 (Sub)

### 顶部

### 概念

- 一个激励性示例
- 子类型与面向对象语言
- 子含规则
- 子类型关系
- 练习

### 正式定义

- 核心定义
- 子类型
- 类型化

### 性质

- 子类型的反演引理
- 规范式
- 进展
- 类型化的反演引理
- 上下文不变性
- 替换
- 保持性
- 通过乘积和 Top 的记录
- 练习

### 练习：添加乘积

## STLC 的类型检查器 (Typechecking)

### 顶部

### 比较类型

### 类型检查器

### 旁白：改进记法

### 性质

### 练习

## 向 STLC 添加记录 (Records)

### 顶部

### 添加记录

### 形式化记录

- 示例
- 类型化的性质

## 可变引用的类型化 (References)

### 顶部

### 定义

### 语法

### 实用方面

- 副作用与顺序执行
- 引用与别名
- 共享状态
- 对象
- 复合类型的引用
- 空引用
- 垃圾回收

### 操作语义

- 位置
- 存储
- 归约

### 类型化

- 存储类型化
- 类型化关系

### 性质

- 类型良好的存储
- 扩展存储类型化
- 终于保持性
- 替换引理
- 赋值保持存储类型化
- 存储的削弱
- 保持性！
- 进展

### 引用与非终止

### 附加练习

## 带记录的子类型 (RecordSub)

### 顶部

### 核心定义

### 子类型

- 定义
- 示例
- 子类型的性质

### 类型化

- 类型化示例
- 类型化的性质

## STLC 的归一化 (Norm)

### 顶部

### 语言

### 归一化

- R_T 中的成员在归约下保持不变
- 类型 t 的项的闭实例属于 R_T

## 一组实用的通用策略 (LibTactics)

### 顶部

### 用于 Ltac 编程的工具

- 恒等延续
- 策略的无类型参数
- 策略的可选参数
- 策略的通配符参数
- 位置标记
- 策略的参数列表
- 引理数据库
- 即时删除假设

### 作为参数的数字

- 测试策略
- 测试 evars 和非 evars
- 检查目标中无 evar
- 引入 evars 的辅助函数
- 假设标记
- 更多假设标记
- 解构项
- 出现处的动作与非出现处的动作
- `eq` 的别名

### 类似 intuition 的简化目标的常用策略

### 后向和前向链式

- 应用
- 断言
- 实例化与前向链式
- 应用的实验性策略
- 添加假设
- 重言式的应用
- 模等式的应用
- 荒谬目标

### 引入与泛化

- 引入
- 使用 `and =>>` 的引入
- 泛化
- 命名

### 重写

- 替换
- 更改
- 重命名
- 展开
- 简化
- 归约
- 替换
- 用于处理证明无关性的策略
- 证明等式

### 反演

- 基本反演
- 带替换的反演
- 带替换的注入
- 带替换的反演和注入——粗略实现
- 情况分析

### 归纳

### 共归纳

### 可判定相等

### 等价

### N 元合取与析取

### 用于证明类型类实例的策略

### 用于调用自动化的策略

- 用于解析兼容性的定义
- 用于向引理添加局部提示的 hint
- jauto，一种新的自动化策略
- 自动化策略的定义
- 轻量自动化的解析
- 强自动化的解析

### 用于整理证明上下文的策略

- 隐藏假设
- 排序假设
- 清除假设

### 用于开发目的的策略

- 跳过子目标

### 与标准库的兼容性

## Coq 策略库：温和入门 (UseTactics)

### 顶部

### 用于命名和执行反演的策略

- intro 策略
- inverts 策略

### 用于 N 元连接词的策略

- splits 策略
- branch 策略

### 用于处理相等的策略

- asserts_rewrite 和 cuts_rewrite 策略
- subst 策略
- f_equal 策略
- applys_eq 策略

### 一些方便的简写

- unfolds 策略
- false 和 tryfalse 策略
- gen 策略
- admits, admit_rewrite 和 admit_goal 策略
- sort 策略





### 高级引数实例化策略
- let的工作原理
- apply、forward和specialize的工作原理
- 实例化示例

### 摘要

## Coq证明中自动化的理论与实践（UseAuto）

### 顶部

### 证明搜索的基本特性
- 证明搜索的强度
- 基础
- 合取
- 析取
- 存在量词
- 否定
- 相等

## 证明搜索的工作原理
- 搜索深度
- 回溯
- 添加提示
- 策略中自动化的集成

## 使用自动化的示例证明
- 确定性
- STLC的类型保持
- STLC的进展
- 大步与小步
- STLCRef的类型保持
- STLCRef的进展
- 子类型

## 证明搜索的高级主题
- 以正确方式陈述引数
- 证明搜索过程中的定义展开
- 荒谬目标的自动化证明
- 传递性引数的自动化

## 判定过程
- Omega
- Ring
- Congruence

## 摘要

## 部分求值（PE）

## 顶部

## 常量折叠的泛化
- 部分状态
- 算术表达式
- 布尔表达式

## 无循环命令的部分求值
- 赋值
- 条件语句
- 部分求值关系
- 示例
- 部分求值的正确性

## 循环的部分求值
- 示例
- 正确性

## 流程图程序的部分求值
- 基本块
- 流程图程序
- 基本块和流程图程序的部分求值

## 后记

### 顶部

### 回顾过去

### 环顾四周

### 展望未来

## 参考文献（Bib）

### 顶部

### 本卷引用的资源

## 前言

### 欢迎

这本电子书是对程序和程序设计语言数学研究中基本概念的综述。主题包括Coq证明助手的高级用法、操作语义、Hoare逻辑和静态类型系统。本文的阐述面向广泛的读者，从高年级本科生到博士生和研究人员。不假设读者具备逻辑或程序设计语言方面的特定背景，尽管一定的数学成熟度会有所帮助。

与软件基础系列中的所有书籍一样，本书百分之百形式化并经过机器检查：整篇文本实际上是Coq的脚本。它旨在与Coq的交互式会话一起阅读（或在其中阅读）。文本中的所有细节在Coq中都完全形式化，大多数练习都设计为使用Coq来完成。

这些文件被组织成一系列核心章节，涵盖大约半个学期的材料，并组织成连贯的线性叙事，此外还包括若干涵盖附加主题的“离题”章节。所有核心章节都适合高年级本科生和研究生。

本书建立在《逻辑基础》（软件基础，第1卷）的材料之上。它可以与该书一起用于一学期的程序设计语言理论课程。或者，对于学生已经熟悉《逻辑基础》中部分或全部材料的班级，仅凭本书就有大量额外材料来填满大部分学期。

### 概览

本书发展了两个主要的概念线索：

- (1) 关于推理特定程序属性的形式技术（例如，排序函数或编译器遵循某些形式规范的事实）；以及
- (2) 使用*类型系统*为给定程序设计语言中的*所有*程序建立良好行为保证（例如，类型正确的Java程序在运行时不能被破坏的事实）。

每个线索本身都足够丰富，可以单独填满一整门课程，同时处理两者自然意味着会有许多内容未被涉及。尽管如此，我们希望读者会发现这些主题相互照亮和放大，并且将它们结合起来为深入研究其中任何一个创建了良好的基础。进一步阅读的建议可以在*后记*章节中找到。所有引用作品的书目信息可以在文件Bib中找到。

### 程序验证

在本书的第一部分，我们介绍了构建可靠软件（和硬件）的两个至关重要的广泛主题：证明特定*程序*的特定属性的技术，以及证明整个编程*语言*的一般属性的技术。

对于这两者，我们首先需要一种将程序表示为数学对象的方法，以便我们可以精确地谈论它们，以及用数学函数或关系来描述它们行为的方法。我们完成这些任务的主要工具是*抽象语法*和*操作语义*，这是一种通过编写抽象解释器来指定程序设计语言的方法。在开始时，我们使用所谓的“大步”风格的操作语义，当适用时，这会导致简单且易读的定义。后来，我们转换为较低级别的“小步”风格，这有助于做出一些有用的区分（例如，不同类型的非终止程序行为之间），并且适用于更广泛的语言特性，包括并发性。

我们详细考虑的第一种编程语言是*Imp*，一种玩具语言，捕捉了传统命令式编程的核心特性：变量、赋值、条件语句和循环。

我们研究了两种不同的推理Imp程序属性的方法。首先，我们考虑说两个Imp程序是*等价*的意味着什么，其直观意义是它们在任何初始内存状态下启动时表现出相同的行为。这种等价性概念随后成为判断*元程序*（即操作其他程序的程序，例如编译器和优化器）正确性的标准。我们为Imp构建了一个简单的优化器并证明了它是正确的。

其次，我们开发了一种方法论，用于证明给定的Imp程序满足其行为的一些形式规范。我们介绍了*Hoare三元组*的概念——即带有前置条件和后置条件的Imp程序，描述了它们期望启动时的内存满足什么条件，以及它们承诺终止时的内存满足什么条件——以及*Hoare逻辑*的推理原则，这是一种专门用于方便地对命令式程序进行组合式推理的领域特定逻辑，内置了诸如“循环不变式”等概念。

本部分课程旨在让读者了解在各种现实世界软件和硬件验证任务中使用的关键思想和数学工具。

### 类型系统

本书的另一个主要主题，大约涵盖本书的后半部分，是*类型系统*——用于建立给定语言中*所有*程序属性的强大工具。

类型系统是*轻量形式方法*这一高度成功的形式验证技术类别中最成熟、最流行的示例。这些是能力适度的推理技术——适度到自动检查器可以内置在编译器、链接器或程序分析器中，因此即使不熟悉底层理论的程序员也可以使用。轻量形式方法的其他示例包括硬件和软件模型检查器、合同检查器和运行时监控技术。

这也与本书的开头形成了完整的圆圈：我们在本部分中研究其属性的语言，*简单类型lambda演算*，本质上是Coq自身核心的简化模型！

### 延伸阅读

本文旨在自包含，但希望深入了解特定主题的读者将在*后记*章节中找到一些进一步阅读的建议。

### 给教师的说明

如果您计划在自己的课程中使用这些材料，您无疑会发现想要更改、改进或添加的内容。欢迎您的贡献！请参阅《逻辑基础》的*前言*以获取说明。

### 致谢

*软件基础*系列的开发部分得到了国家科学基金会在NSF Expeditions拨款1521523下的支持，*深度规范的科学*。

(* 2019年2月7日 星期四 20:09:22 EST *)





## EQUIV

## 程序等价

```
Set Warnings "-notation-overridden,-parsing".
From PLF Require Import Maps.
From Coq Require Import Bool.Bool.
From Coq Require Import Arith.Arith.
From Coq Require Import Init.Nat.
From Coq Require Import Arith.PeanoNat. Import Nat.
From Coq Require Import Arith.EqNat.
From Coq Require Import omega.Omega.
From Coq Require Import Lists.List.
From Coq Require Import Logic.FunctionalExtensionality.
Import ListNotations.
From PLF Require Import Imp.
```

### 关于做练习的一些建议：

- 我们要求你完成的大多数Coq证明都与我们提供的证明相似。在开始做练习题之前，请花时间仔细研读我们的证明（包括非正式证明和Coq证明），并确保你详细理解它们。这将为你节省大量时间。
- 我们现在进行的Coq证明足够复杂，基本上不可能通过随机试验或“凭直觉”来完成。你需要先有一个关于为什么该属性成立以及证明将如何进行的想法。最好的方法是在动手做正式证明之前，先在纸上写出至少一个非正式证明的草稿——一个能让你直觉上相信定理成立的草稿。或者，找个朋友，试着说服他们定理是成立的；然后尝试将你的解释形式化。
- 使用自动化来节省工作！如果你试图显式地写出所有情况，本章的证明可能会变得非常长。

## 行为等价

在前一章中，我们研究了一个非常简单的程序变换的正确性：optimize_0plus 函数。我们当时考虑的编程语言是算术表达式语言的第一个版本——没有变量——因此在那个环境下，定义程序变换的正确性非常容易：它应该始终产生一个与原程序求值结果相同的程序。

要讨论完整Imp语言中程序变换的正确性，特别是赋值，我们需要考虑变量和状态的作用。

## 定义

对于带有变量的aexps和bexp，我们想要的定义很明确：如果两个aexp或bexp在每个状态下都求值为相同的结果，则它们是行为等价的。

```
Definition aequiv (a1 a2 : aexp) : Prop :=
  (st : state),
  aeval st a1 = aeval st a2.
```

```
Definition bequiv (b1 b2 : bexp) : Prop :=
  (st : state),
  beval st b1 = beval st b2.
```

以下是算术表达式和布尔表达式等价的一些简单示例。

```
Theorem aequiv_example: aequiv (X - X) 0.
```

```
Theorem bequiv_example: bequiv (X - X = 0)%imp true.
```

对于命令，情况稍微微妙一些。我们不能简单地说“如果两个命令在相同的初始状态下启动时求值为相同的结束状态，则它们是行为等价的”，因为有些命令在某些初始状态下运行时根本不会终止到任何最终状态！我们需要的是：如果对于任何给定的初始状态，两个命令要么（1）都发散，要么（2）都终止于相同的最终状态，则它们是行为等价的。表达这一点的一种简洁方式是“如果第一个命令在某个特定状态下终止，那么第二个命令也会终止，反之亦然。”

```
Definition cequiv (c1 c2 : com) : Prop :=
  (st st' : state),
  (st =[ c1 ]=> st') <-> (st =[ c2 ]=> st').
```

## 简单示例

为了举例说明命令等价，让我们先看看一些涉及SKIP的平凡程序变换：

```
Theorem skip_left : c,
```

## 等价：程序等价

```
cequiv
(SKIP;; c)
c.
Proof.
(* WORKED IN CLASS *)
intros c st st'.
split; intros H.
- (* -> *)
inversion H; subst.
inversion H2; subst.
assumption.
- (* <- *)
apply E_Seq with st.
apply E_Skip.
assumption.
Qed.
```

## 练习：2星，标准 (skip_right)

证明在命令后添加SKIP会产生等价程序

```
Theorem skip_right : c,
cequiv
(c ;; SKIP)
c.
Proof.
(* FILL IN HERE *) Admitted.
```

同样，这里是一个优化TEST命令的简单变换：

```
Theorem TEST_true_simple : c1 c2,
cequiv
(TEST true THEN c1 ELSE c2 FI)
c1.
```

当然，没有（人类）程序员会写一个守恒为字面量true的条件。但他们可能会写一个守恒等价于true的条件：定理：如果b等价于BTrue，那么TEST b THEN c1 ELSE c2 FI等价于c1。

## 证明：

- (-) 我们必须证明，对于所有st和st'，如果 st =[ TEST b THEN c1 ELSE c2 FI ]=> st'，那么 st =[ c1 ]=> st'。
- 按照可能用于推导 st =[ TEST b THEN c1 ELSE c2 FI ]=> st' 的规则进行情况分析，即 E_IfTrue 和 E_IfFalse。
- o 假设推导 st =[ TEST b THEN c1 ELSE c2 FI ]=> st' 的最后一条规则是 E_IfTrue。那么根据 E_IfTrue 的前提，我们有 st =[ c1 ]=> st'。这正是我们要证明的。

- 另一方面，假设推导 st =[ TEST b THEN c1 ELSE c2 FI ]=> st' 的最后一条规则是 E_IfFalse。那么我们知道 beval st b = false 且 st =[ c2 ]=> st'。

回顾 b 等价于 BTrue，即对于所有 st，beval st b = beval st BTrue。特别是，这意味着 beval st b = true，因为 beval st BTrue = true。但这与 E_IfFalse 要求 beval st b = false 矛盾。因此，最后一条规则不可能是 E_IfFalse。

- (<-) 我们必须证明，对于所有 st 和 st'，如果 st =[ c1 ]=> st'，那么 st =[ TEST b THEN c1 ELSE c2 FI ]=> st'。

由于 b 等价于 BTrue，我们知道 beval st b = beval st BTrue = true。结合假设 st =[ c1 ]=> st'，我们可以应用 E_IfTrue 推导出 st =[ TEST b THEN c1 ELSE c2 FI ]=> st'。

这是此证明的正式版本：

```
Theorem TEST_true: b c1 c2,
  bequiv b BTrue ->
  cequiv
    (TEST b THEN c1 ELSE c2 FI)
    c1.
```

## 练习：2星，标准，推荐 (TEST_false)

```
Theorem TEST_false : b c1 c2,
  bequiv b BFalse ->
  cequiv
    (TEST b THEN c1 ELSE c2 FI)
    c2.
Proof.
(* FILL IN HERE *) Admitted.
```

## 练习：3星，标准 (swap_if_branches)

证明如果我们也否定其守恒，就可以交换IF的分支。

```
Theorem swap_if_branches : b e1 e2,
  cequiv
    (TEST b THEN e1 ELSE e2 FI)
    (TEST BNot b THEN e2 ELSE e1 FI).
Proof.
(* FILL IN HERE *) Admitted.
```

对于WHILE循环，我们可以给出一对类似的定理。守恒等价于BFalse的循环等价于SKIP，而守恒等价于BTrue的循环等价于WHILE BTrue DO SKIP END（或任何其他非终止程序）。第一个事实很容易。

```
Theorem WHILE_false : b c,
bequiv b BFalse ->
cequiv
(WHILE b DO c END)
SKIP.
```

## 练习：2星，高级，可选 (WHILE_false_informal)

编写WHILE_false的非正式证明。
(* FILL IN HERE *)

要证明第二个事实，我们需要一个辅助引理，指出守恒等价于BTrue的WHILE循环永远不会终止。

引理：如果b等价于BTrue，则不可能出现 st =[ WHILE b DO c END ]=> st' 的情况。

证明：假设 st =[ WHILE b DO c END ]=> st'。我们通过对 st =[ WHILE b DO c END ]=> st' 的推导进行归纳，表明该假设会导致矛盾。需要考虑的只有两种情况：E_WhileFalse 和 E_WhileTrue，其余情况都会产生矛盾。

- 假设 st =[ WHILE b DO c END ]=> st' 是使用规则 E_WhileFalse 证明的。那么根据假设 beval st b = false。但这与 b 等价于 BTrue 的假设矛盾。
- 假设 st =[ WHILE b DO c END ]=> st' 是使用规则 E_WhileTrue 证明的。我们必须有：
  1. beval st b = true，2. 存在某个 st0 使得 st =[ c ]=> st0 且 st0 =[ WHILE b DO c END ]=> st'，3. 并且我们有归纳假设，即 st0 =[ WHILE b DO c END ]=> st' 会导致矛盾，

通过 2 和 3 得到矛盾。

```
Lemma WHILE_true_nonterm : b c st st',
bequiv b BTrue ->
~ ( st =[ WHILE b DO c END ]=> st' ).
```

```
Proof.
(* WORKED IN CLASS *)
intros b c st st' Hb.
intros H.
remember (WHILE b DO c END) as cw eqn:Heqcw.
induction H;
(* Most rules don't apply; we rule them out by inversion: *)
inversion Heqcw; subst; clear Heqcw.
(* The two interesting cases are the ones for WHILE loops: *)
```





- (* E_WhileFalse *) (* 矛盾 -- b 始终为真！*)  unfold bequiv in Hb. (* rewrite 能够实例化 st 中的量词 *)  rewrite Hb in H. inversion H.
- (* E_WhileTrue *) (* 直接由归纳假设得出 *)  apply IHceval2. reflexivity. Qed.

### 练习：2 星，标准，可选 (WHILE_true_nonterm_informal)

用英语解释 WHILE_true_nonterm 引理的含义。

```
(* FILL IN HERE *)
```

### 练习：2 星，标准，推荐 (WHILE_true)

证明以下定理。提示：你在这里会想要使用 WHILE_true_nonterm。

```
Theorem WHILE_true : b c,
cequiv b true ->
cequiv
(WHILE b DO c END)
(WHILE true DO SKIP END).
```

```
Proof.
(* FILL IN HERE *) Admitted.
```

关于 WHILE 命令的一个更有趣的事实是，可以“展开”任意数量的副本而不改变含义。循环展开是真实编译器中常见的变换。

```
Theorem loop_unrolling : b c,
cequiv
(WHILE b DO c END)
(TEST b THEN (c ;; WHILE b DO c END) ELSE SKIP FI).
```

```
Proof.
(* WORKED IN CLASS *)
[]
```

### 练习：2 星，标准，可选 (seq_assoc)

```
Theorem seq_assoc : c1 c2 c3,
cequiv ((c1;;c2);;c3) (c1;;(c2;;c3)).
```

```
Proof.
(* FILL IN HERE *) Admitted.
```

证明涉及赋值的程序属性时，一个有用的地方在于程序状态被外延地对待（例如，x !-> m x ; m 和 m 是相等的映射）。

```
Theorem identity_assignment : x,
cequiv
(x ::= x)
SKIP.
Proof.
intros.
split; intros H; inversion H; subst.
- (* -> *)
rewrite E_update_same.
apply E_Skip.
- (* <- *)
assert (Hx : st' = [ x ::= x ] (x !-> st' x ; st')).
{ apply E_Ass. reflexivity. }
rewrite E_update_same in Hx.
apply Hx.
Qed.
```

### 练习：2 星，标准，推荐 (assign_aequiv)

```
Theorem assign_aequiv : (x : string) e,
aequiv x e ->
cequiv SKIP (x ::= e).
Proof.
(* FILL IN HERE *) Admitted.
```

### 练习：2 星，标准 (equiv_classes)。

给出以下程序，将在 Imp 中等价的程序分组。你的答案应给出为一个列表的列表，其中每个子列表代表一组等价程序。例如，如果你认为程序 (a) 到 (h) 互相等价，但不等价于 (i)，你的答案应该如下所示：

```
[ [ prog_a; prog_b; prog_c; prog_d; prog_e; prog_f; prog_g; prog_h
] ;;
[ prog_i ]
```

在 equiv_classes 的定义中写下你的答案。

```
Definition prog_a : com :=
(WHILE ~(X <= 0) DO
X ::= X + 1
END)%imp.
```

```
Definition prog_b : com :=
(TEST X = 0 THEN
X ::= X + 1;;
Y ::= 1
ELSE
Y ::= 0
FI;;
X ::= X - Y;;
Y ::= 0)%imp.
```

```
Definition prog_c : com :=
SKIP%imp.
```

```
Definition prog_d : com :=
  (WHILE ~ (X = 0) DO
   X := (X * Y) + 1
   END)%imp.
```

```
Definition prog_e : com :=
  (Y := 0)%imp.
```

```
Definition prog_f : com :=
  (Y := X + 1;;
   WHILE ~ (X = Y) DO
   Y := X + 1
   END)%imp.
```

```
Definition prog_g : com :=
  (WHILE true DO
   SKIP
   END)%imp.
```

```
Definition prog_h : com :=
  (WHILE ~ (X = X) DO
   X := X + 1
   END)%imp.
```

```
Definition prog_i : com :=
  (WHILE ~ (X = Y) DO
   X := Y + 1
   END)%imp.
```

```
Definition equiv_classes : list (list com)
  (* REPLACE THIS LINE WITH "= _your_definition_ ." *). Admitted.
(* Do not modify the following line: *)
Definition manual_grade_for_equiv_classes : option (nat*string) :=
  None.
```

## 行为等价性的属性

接下来，我们考虑程序等价性的一些基本属性。

### 行为等价性是一种等价关系

首先，我们验证 aexps、bexps 和 coms 上的等价性确实是 _等价关系_ — 即，它们是自反的、对称的和传递的。所有证明都很简单。

```
Lemma refl_aequiv : (a : aexp), aequiv a a.
■
```

```
Lemma sym_aequiv : (a1 a2 : aexp),
  aequiv a1 a2 → aequiv a2 a1.
```

```
Lemma trans_aequiv : (a1 a2 a3 : aexp),
  aequiv a1 a2 -> aequiv a2 a3 -> aequiv a1 a3.

Lemma refl_bequiv : (b : bexp), bequiv b b.

Lemma sym_bequiv : (b1 b2 : bexp),
  bequiv b1 b2 -> bequiv b2 b1.

Lemma trans_bequiv : (b1 b2 b3 : bexp),
  bequiv b1 b2 -> bequiv b2 b3 -> bequiv b1 b3.

Lemma refl_cequiv : (c : com), cequiv c c.

Lemma sym_cequiv : (c1 c2 : com),
  cequiv c1 c2 -> cequiv c2 c1.

Lemma iff_trans : (P1 P2 P3 : Prop),
  (P1 <-> P2) -> (P2 <-> P3) -> (P1 <-> P3).

Lemma trans_cequiv : (c1 c2 c3 : com),
  cequiv c1 c2 -> cequiv c2 c3 -> cequiv c1 c3.
```

## 行为等价性是一种一致性

不太明显的是，行为等价性也是一种一致性。也就是说，两个子程序的等价性意味着它们所嵌入的较大程序的等价性：

```
aequiv a1 a1'
---------------------------
cequiv (x ::= a1) (x ::= a1')

cequiv c1 c1'   cequiv c2 c2'
---------------------------------
cequiv (c1;;c2) (c1';;c2')
```

... 其他命令形式亦然。

（请注意，我们在这里使用推理规则表示法，并非作为定义的一部分，只是为了以可读的格式写下一些有效的蕴含。我们将在下面证明这些蕴含。）

我们将在下一节（在 fold_constants_com_sound 的证明中）看到这些一致性属性为什么重要的一个具体示例，但主要思想是，它们允许我们用一个等价的小部分替换大程序的一小部分，并知道整个大程序是等价的，而无需对不变部分进行显式证明 — 即，对大程序进行小更改的“证明负担”与更改的大小成正比，而与程序大小无关。

```
Theorem CAss_congruence : x a1 a1',
 aequiv a1 a1' ->
 cequiv (CAss x a1) (CAss x a1').
```

循环的一致性属性稍微有趣一些，因为它需要归纳。

定理：等价性对 WHILE 是一致性的 — 也就是说，如果 b1 等价于 b1' 且 c1 等价于 c1'，那么 WHILE b1 DO c1 END 等价于 WHILE b1' DO c1' END。

证明：假设 b1 等价于 b1' 且 c1 等价于 c1'。我们必须证明，对于每个 st 和 st'，st = [ WHILE b1 DO c1 END ] st' 当且仅当 st = [ WHILE b1' DO c1' END ] st'。我们分别考虑两个方向。

- (->) 我们通过对 st = [ WHILE b1 DO c1 END ] st' 的推导进行归纳，来证明 st = [ WHILE b1 DO c1 END ] st' 蕴含 st = [ WHILE b1' DO c1' END ] st'。唯一非平凡的情况是推导中的最后一条规则是 E_WhileFalse 或 E_WhileTrue。

  - E_WhileFalse：在这种情况下，规则的形式给出 beval st b1 = false 且 st = st'。但是，由于 b1 和 b1' 等价，我们有 beval st b1' = false，且 E_WhileFalse 适用，从而得到 st = [ WHILE b1' DO c1' END ] st'，如所要求。

  - E_WhileTrue：规则的形式现在给出 beval st b1 = true，其中 st = [ c1 ] st'0 且 st'0 = [ WHILE b1 DO c1 END ] st' 对于某个状态 st'0，并伴有归纳假设 st'0 = [ WHILE b1' DO c1' END ] st'。由于 c1 和 c1' 等价，我们知道 st = [ c1' ] st'0。并且由于 b1 和 b1' 等价，我们有 beval st b1' = true。现在 E_WhileTrue 适用，从而得到 st = [ WHILE b1' DO c1' END ] st'，如所要求。

- (<-) 类似。

```
Theorem CWhile_congruence : b1 b1' c1 c1',
 bequiv b1 b1' -> cequiv c1 c1' ->
 cequiv (WHILE b1 DO c1 END) (WHILE b1' DO c1' END).
```

```
Proof.
 (* WORKED IN CLASS *)
 unfold equiv, cequiv.
 intros b b' c c' Hble Hcle st st'.
split; intros Hce.
- (* -> *)
remember (WHILE b1 DO c1 END)%imp as cwhile
eqn:Heqwhile.
induction Hce; inversion Heqcwhile; subst.
+ (* E_WhileFalse *)
apply E_WhileFalse. rewrite <- Hble. apply H.
+ (* E_WhileTrue *)
apply E_WhileTrue with (st' := st').
* (* show loop runs *) rewrite <- Hble. apply H.
* (* body execution *)
apply (Hce st st'). apply Hce1.
* (* subsequent loop execution *)
apply IHHe2. reflexivity.
- (* <-> *)
remember (WHILE b1' DO c1' END)%imp as c'while
eqn:Heqc'while.
induction Hce; inversion Heqc'while; subst.
+ (* E_WhileFalse *)
apply E_WhileFalse. rewrite <- Hble. apply H.
+ (* E_WhileTrue *)
apply E_WhileTrue with (st' := st').
* (* show loop runs *) rewrite <- Hble. apply H.
* (* body execution *)
apply (Hce st st'). apply Hce1.
* (* subsequent loop execution *)
apply IHHe2. reflexivity. Qed.
```

### 练习：3 星，标准，可选 (CSeq_congruence)

```
Theorem CSeq_congruence : c1 c1' c2 c2',
cequiv c1 c1' -> cequiv c2 c2' ->
cequiv (c1;;c2) (c1';;c2').
```

### 练习：3 星，标准 (CIf congruence)

```
Theorem CIf_congruence : b b' c1 c1' c2 c2',
bequiv b b' -> cequiv c1 c1' -> cequiv c2 c2' ->
cequiv (TEST b THEN c1 ELSE c2 FI)
(TEST b' THEN c1' ELSE c2' FI).
Proof.
(* FILL IN HERE *) Admitted.
```

例如，这里有两个等价程序及其等价性证明...

```
Example congruence_example:
cequiv
(* Program 1: *)





(X ::= 0;;
TEST X = 0
THEN
  Y ::= 0
ELSE
  Y ::= 42
FI)
(* Program 2: *)
(X ::= 0;;
TEST X = 0
THEN
  Y ::= X - X (* <--- Changed here *)
ELSE
  Y ::= 42
FI).
Proof.
  apply CSeq_congruence.
  - apply refl_cequiv.
  - apply CIf_congruence.
    + apply refl_bequiv.
    + apply Cass_congruence. unfold aequiv. simpl.
      * symmetry. apply minus_diag.
    + apply refl_cequiv.
Qed.

## 练习：3 星，高级，可选 (not_congr)

我们已经证明 cequiv 关系既是命令上的等价关系，也是兼容关系。你能想到一个命令上的关系，它是等价关系但不是兼容关系吗？

```
(* FILL IN HERE *)
```

## 程序变换

程序变换是一个以程序作为输入并输出该程序某个变体的函数。常量折叠等编译器优化是典型示例，但还有许多其他示例。

如果程序变换保留了原始程序的行为，则称其为健全的。

```
Definition atrans_sound (atrans : aexp -> aexp) : Prop :=
  (a : aexp),
  aequiv a (atrans a).

Definition btrans_sound (btrans : bexp -> bexp) : Prop :=
  (b : bexp),
  bequiv b (btrans b).

Definition ctrans_sound (ctrans : com -> com) : Prop :=
  (c : com),
  cequiv c (ctrans c).
```

### 常量折叠变换

当表达式不包含任何变量引用时，它是 *常量* 的。

常量折叠是一种优化，它查找常量表达式并用它们的值替换它们。

```
Fixpoint fold_constants_aexp (a : aexp) : aexp :=
match a with
| ANum n => ANum n
| AId x => AId x
| APlus a1 a2 =>
match (fold_constants_aexp a1,
fold_constants_aexp a2)
with
| (ANum n1, ANum n2) => ANum (n1 + n2)
| (a1', a2') => APlus a1' a2'
end
| AMinus a1 a2 =>
match (fold_constants_aexp a1,
fold_constants_aexp a2)
with
| (ANum n1, ANum n2) => ANum (n1 - n2)
| (a1', a2') => AMinus a1' a2'
end
| AMult a1 a2 =>
match (fold_constants_aexp a1,
fold_constants_aexp a2)
with
| (ANum n1, ANum n2) => ANum (n1 * n2)
| (a1', a2') => AMult a1' a2'
end
end.
```

```
Example fold_aexp_ex1 :
fold_constants_aexp ((1 + 2) * X)
= (3 * X)%imp.
■
```

请注意，这个版本的常量折叠不会消除平凡的加法等操作——我们出于简洁性考虑，专注于单一优化。加入其他简化表达式的方法并不困难；定义和证明只会变得更长。

```
Example fold_aexp_ex2 :
fold_constants_aexp (X - ((0 * 6) + Y))%imp = (X - (0 + Y))%imp.
■
```

我们不仅可以将 fold_constants_aexp 扩展到布尔表达式（在 BEq 和 BLe 情况中），还可以查找常量布尔表达式并就地求值。

```
Fixpoint fold_constants_bexp (b : bexp) : bexp :=
  match b with
  | BTrue => BTrue
  | BFalse => BFalse
  | BEq a1 a2 =>
    match (fold_constants_aexp a1,
           fold_constants_aexp a2) with
    | (ANum n1, ANum n2) =>
      if n1 =? n2 then BTrue else BFalse
    | (a1', a2') =>
      BEq a1' a2'
    end
  | BLe a1 a2 =>
    match (fold_constants_aexp a1,
           fold_constants_aexp a2) with
    | (ANum n1, ANum n2) =>
      if n1 <=? n2 then BTrue else BFalse
    | (a1', a2') =>
      BLe a1' a2'
    end
  | BNot b1 =>
    match (fold_constants_bexp b1) with
    | BTrue => BFalse
    | BFalse => BTrue
    | b1' => BNot b1'
    end
  | BAnd b1 b2 =>
    match (fold_constants_bexp b1,
           fold_constants_bexp b2) with
    | (BTrue, BTrue) => BTrue
    | (BTrue, BFalse) => BFalse
    | (BFalse, BTrue) => BFalse
    | (BFalse, BFalse) => BFalse
    | (b1', b2') => BAnd b1' b2'
    end
end.
```

```
Example fold_bexp_ex1 :
  fold_constants_bexp (true && ~(false && true))%imp
  = true.
```

```
Example fold_bexp_ex2 :
  fold_constants_bexp ((X = Y) && (0 = (2 - (1 + 1))))%imp
  = ((X = Y) && true)%imp.
```

要在命令中折叠常数，我们对所有嵌入表达式应用相应的折叠函数。

```
Open Scope imp.
Fixpoint fold_constants_com (c : com) : com :=
  match c with
  | SKIP =>
    SKIP
  | x ::= a =>
    x ::= (fold_constants_aexp a)
  | c1 ;; c2 =>
    (fold_constants_com c1) ;; (fold_constants_com c2)
  | TEST b THEN c1 ELSE c2 FI =>
    match fold_constants_bexp b with
    | BTrue => fold_constants_com c1
    | BFalse => fold_constants_com c2
    | b' => TEST b' THEN fold_constants_com c1
             ELSE fold_constants_com c2 FI
    end
  | WHILE b DO c END =>
    match fold_constants_bexp b with
    | BTrue => WHILE BTrue DO SKIP END
    | BFalse => SKIP
    | b' => WHILE b' DO (fold_constants_com c) END
    end
end.
Close Scope imp.
```

```
Example fold_com_ex1 :
fold_constants_com
(* Original program: *)
(X ::= 4 + 5;;
Y ::= X - 3;;
TEST (X = Y) THEN SKIP
ELSE Y ::= 0 FI;;
TEST Y <= 4 THEN X ::= X + 1 ELSE Y ::= 0 FI;;
WHILE Y = 0 DO
X ::= X + 1
END) %imp.
= (* After constant folding: *)
(X ::= 9;;
Y ::= X - 3;;
TEST (X = Y) THEN SKIP
ELSE Y ::= 0 FI;;
Y ::= 0;;
WHILE Y = 0 DO
X ::= X + 1
END) %imp.
```

### 常量折叠的健全性

现在我们需要证明我们所做的是正确的。

以下是算术表达式的证明：

```
Theorem fold_constants_aexp_sound :
  atrans_sound fold_constants_aexp.
```

## 练习：3 星，标准，可选 (fold_bexp_Eq_informal)

以下是布尔表达式常量折叠健全性论证中 BEq 情况的非正式证明。请仔细阅读，并将其与随后的正式证明进行比较。然后填写正式证明中的 BEq 情况（如果可能，不要查看 BEq 情况）。

**定理：** 布尔常量折叠函数 `fold_constants_bexp` 是健全的。

**证明：** 我们必须证明对于所有布尔表达式 `b`，`b` 与 `fold_constants_bexp b` 等价。对 `b` 进行归纳。我们只展示 `b` 形式为 `BEq a1 a2` 的情况。

```
b = BEq a1 a2.
```

在这种情况下，我们需要证明

```
beval st (BEq a1 a2)
= beval st (fold_constants_bexp (BEq a1 a2)).
```

需要考虑两种情况：

- 首先，假设存在某些 `n1` 和 `n2`，使得 `fold_constants_aexp a1 = ANum n1` 且 `fold_constants_aexp a2 = ANum n2`。

在这种情况下，我们有

```
fold_constants_bexp (BEq a1 a2)
= if n1 =? n2 then BTrue else BFalse
```

以及

```
beval st (BEq a1 a2)
= (aeval st a1) =? (aeval st a2).
```

根据算术表达式常量折叠的健全性（引理 `fold_constants_aexp_sound`），我们知道

```
aeval st a1
= aeval st (fold_constants_aexp a1)
= aeval st (ANum n1)
= n1
```

以及

```
aeval st a2
= aeval st (fold_constants_aexp a2)
= aeval st (ANum n2)
= n2,
```

因此

```
beval st (BEq a1 a2)
= (aeval st a1) =? (aeval st a2)
= n1 =? n2.
```

此外，不难看出（分别考虑 n1 = n2 和 n1 <> n2 的情况），

```
beval st (if n1 =? n2 then BTrue else BFalse)
= if n1 =? n2 then beval st BTrue else beval st BFalse
= if n1 =? n2 then true else false
= n1 =? n2.
```

所以

```
beval st (BEq a1 a2)
= n1 =? n2.
= beval st (if n1 =? n2 then BTrue else BFalse),
```

正如所要求的。

- 否则，fold_constants_aexp a1 和 fold_constants_aexp a2 中有一个不是常量。在这种情况下，我们必须证明

```
beval st (BEq a1 a2)
= beval st (BEq (fold_constants_aexp a1)
   (fold_constants_aexp a2)),
```

这，根据 beval 的定义，与证明以下内容相同

```
(aeval st a1) =? (aeval st a2)
= (aeval st (fold_constants_aexp a1)) =?
  (aeval st (fold_constants_aexp a2)).
```

但是，算术表达式常量折叠的健全性（fold_constants_aexp_sound）给出了

```
aeval st a1 = aeval st (fold_constants_aexp a1)
aeval st a2 = aeval st (fold_constants_aexp a2),
```

从而完成了该情况。

```
Theorem fold_constants_bexp_sound:
  btrans_sound fold_constants_bexp.
Proof.
  unfold btrans_sound. intros b. unfold bequiv. intros st.
  induction b;
  (* BTrue and BFalse are immediate *)
  try reflexivity.
  - (* BEq *)
    simpl.
```

（当有大量构造函数时进行归纳，指定变量名称是一件麻烦的事，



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





-   4) {{True}} c {{False}}

-   5) {{X = m}}
    c
    {{Y = real_fact m}}

-   6) {{X = m}}
    c
    {{(Z * Z) <= m /\ ~(((S Z) * (S Z)) <= m)}}

-   (* FILL IN HERE *)

## 练习：1 星，标准，可选 (valid_triples)

下列哪些 Hoare 三元组是 _有效_ 的——即，P、c 和 Q 之间声称的关系是正确的？

-   1) {{True}} X ::= 5 {{X = 5}}

-   2) {{X = 2}} X ::= X + 1 {{X = 3}}

-   3) {{True}} X ::= 5;; Y ::= 0 {{X = 5}}

-   4) {{X = 2 /\ X = 3}} X ::= 5 {{X = 0}}

-   5) {{True}} SKIP {{False}}

-   6) {{False}} SKIP {{True}}

-   7) {{True}} WHILE true DO SKIP END {{False}}

-   8) {{X = 0}}
    WHILE X = 0 DO X ::= X + 1 END
    {{X = 1}}

-   9) {{X = 1}}
    WHILE ~(X = 0) DO X ::= X + 1 END
    {{X = 100}}

-   (* FILL IN HERE *)

为了为即将到来的内容做热身，这里有关于 Hoare 三元组的两个简单事实。（请确保你理解它们的含义。）

```
Theorem hoare_post_true : (P Q : Assertion) c,
({ st, Q st } ->
{{P}} c {{Q}}.
```

```
Theorem hoare_pre_false : (P Q : Assertion) c,
({ st, ~(P st) } ->
{{P}} c {{Q}}.
```

## 证明规则

Hoare 逻辑的目标是为证明特定 Hoare 三元组的有效性提供一种 *组成性* 方法。也就是说，我们希望程序正确性证明的结构能够反映程序本身的结构。为此，在下面的章节中，我们将为 Imp 中命令的不同语法形式引入推理规则——针对赋值、序列、条件语句等各一种——再加上几条用于“粘合”事物的“结构”规则。然后，我们就能使用这些证明规则来证明程序的正确性，而无需展开 `hoare_triple` 的定义。

### 赋值

赋值规则是 Hoare 逻辑证明规则中最基本的。其工作原理如下。

考虑这个有效的 Hoare 三元组：

```
{{ Y = 1 }} X ::= Y {{ X = 1 }}
```

换句话说：如果我们从 `Y` 的值为 `1` 的状态开始，并将 `Y` 赋值给 `X`，那么我们将结束于 `X` 为 `1` 的状态。也就是说，等于 `1` 的属性从 `Y` 传递到了 `X`。

同样，在

```
{{ Y + Z = 1 }} X ::= Y + Z {{ X = 1 }}
```

中，相同的属性（等于 1）从赋值右侧的表达式 `Y + Z` 传递到了 `X`。

更一般地，如果 `a` 是 *任意* 算术表达式，那么

```
{{ a = 1 }} X ::= a {{ X = 1 }}
```

是一个有效的 Hoare 三元组。

更一般地，要断言任意断言 `Q` 在 `X ::= a` 之后成立，我们需要假设 `Q` 在 `X ::= a` 之前成立，但 `Q` 中所有 `X` 的出现都被 *替换为 `a`*。这引出了赋值的 Hoare 规则

```
{{ Q [X -> a] }} X ::= a {{ Q }}
```

其中 "Q [ X > a ]" 读作 "Q where a is substituted for X"（即“用 a 替换 X 后的 Q”）。

例如，以下是赋值规则的有效应用：

```
{{ (X <= 5) [X > X + 1]
  i.e., X + 1 <= 5 }}
X ::= X + 1
{{ X <= 5 }}
```

```
{{ (X = 3) [X > 3]
  i.e., 3 = 3 }}
X ::= 3
{{ X = 3 }}
```

```
{{ (0 <= X /\ X <= 5) [X > 3]
  i.e., (0 <= 3 /\ 3 <= 5) }}
X ::= 3
{{ 0 <= X /\ X <= 5 }}
```

为了形式化该规则，我们首先需要形式化“在断言中用表达式替换 Imp 变量”的概念，我们称之为断言替换，或 assn_sub。也就是说，给定一个命题 P、一个变量 X 和一个算术表达式 a，我们希望推导出另一个命题 P'，它与 P 完全相同，只是 P' 在 P 提到 X 的地方都提及 a。

由于 P 是任意的 Coq 断言，我们无法直接“编辑”其文本。但是，我们可以通过在更新后的状态中求值 P 来达到相同的效果：

```
Definition assn_sub X a P : Assertion :=
  fun (st : state) =>
    P (X !-> aeval st a ; st).
```

```
Notation "P [ X > a ]" := (assn_sub X a P)
  (at level 10, X at next level).
```

也就是说，P [ X > a ] 代表一个断言——我们称之为 P'——它与 P 类似，只是在 P 在当前状态中查找变量 X 的地方，P' 则使用表达式 a 的值。

为了看看这是如何工作的，让我们通过几个例子来计算会发生什么。首先，假设 P' 是 (X <= 5) [X > 3] —— 更正式地说，P' 是 Coq 表达式

```
fun st =>
  (fun st' => st' X <= 5)
  (X !-> aeval st 3 ; st),
```

它简化为

```
fun st =>
  (fun st' => st' X <= 5)
  (X !-> 3 ; st)
```

并进一步简化为

```
fun st
  ((X !-> 3 ; st) X) <= 5
```

最后简化为

```
fun st
  3 <= 5.
```

也就是说，P' 是断言 3 小于或等于 5（如预期）。

为了一个更有趣的例子，假设 P' 是 (X <= 5) [X > X + 1]。正式地说，P' 是 Coq 表达式

```
fun st
  (fun st' => st' X <= 5)
  (X !-> aeval st (X + 1) ; st),
```

它简化为

```
(X !-> aeval st (X + 1) ; st) X <= 5
```

并进一步简化为

```
fun st
  (aeval st (X + 1)) <= 5.
```

也就是说，P' 是断言 X + 1 最多为 5。

现在，使用替换概念，我们可以给出赋值的精确证明规则：

```
{{Q [X -> a]}} X ::= a {{Q}}
```

我们可以正式证明该规则确实有效。

```
Theorem hoare_asgn : Q X a,
  {{Q [X -> a]}} X ::= a {{Q}}.
```

下面是使用该规则的第一个形式化证明。

```
Example assn_sub_example :
  {{(fun st => st X <= 5) [X > X + 1]}}
  X ::= X + 1
  {{fun st => st X <= 5}}.
Proof.
  (* WORKED IN CLASS *)
  apply hoare_asgn. Qed.
```

当然，更有帮助的是证明这个更简单的三元组：

```
{{X < 4}} X ::= X + 1 {{X < 5}}
```

我们将在下一节中看到如何做到这一点。

## 练习：2 星，标准 (hoare_asgn_examples)

将这些非正式的 Hoare 三元组翻译...

```
1) {{ (X ≤ 10) [X > 2 * X] }}
  X ::= 2 * X
  {{ X ≤ 10 }}
```

```
2) {{ (0 ≤ X /\ X ≤ 5) [X > 3] }}
  X ::= 3
  {{ 0 ≤ X /\ X ≤ 5 }}
```

...为形式化语句（使用名称 assn_sub_ex1 和 assn_sub_ex2）并使用 hoare_asgn 来证明它们。

```
(* FILL IN HERE *)
```

(* 不要修改以下行：*)

```
Definition manual_grade_for_hoare_asgn_examples : option (nat*string)
:= None.
```

## 练习：2 星，标准，推荐 (hoare_asgn_wrong)

几乎每个人第一次看到赋值规则时都会觉得它是“反向”的。如果这仍然让人困惑，思考一下替代的“前向”规则可能会有帮助。下面是一个看似自然的规则：

```
{{ True }} X ::= a {{ X = a }} (hoare_asgn_wrong)
```

给出一个反例，证明该规则不正确，并非正式地论证这确实是一个反例。（提示：该规则对算术表达式 a 进行全称量化，你的反例需要展示一个规则不适用的 a。）

```
(* FILL IN HERE *)
```

(* 不要修改以下行：*)

```
Definition manual_grade_for_hoare_asgn_wrong : option (nat*string) :=
None.
```

## 练习：3 星，高级 (hoare_asgn_fwd)

然而，通过使用参数 m（一个 Coq 数字）来记住 X 的原始值，我们可以定义一个直观上“前向”而非“反向”工作的赋值 Hoare 规则。

```
{{fun st => P st /\ st X = m}} (hoare_asgn_fwd)
```

```
X ::= a
{{fun st => P (X !-> m ; st) /\ st X = aeval (X !-> m ; st) a }}
(where st' = (X !-> m ; st))
```

请注意，我们使用 X 的原始值来重构赋值发生前的状态 st'。证明该规则是正确的。（另请注意，此规则比 hoare_asgn 更复杂。）

```
Theorem hoare_asgn_fwd :
  m a P,
  {{fun st => P st /\ st X = m}}
  X ::= a
  {{fun st => P (X !-> m ; st) /\ st X = aeval (X !-> m ; st) a }}.
Proof.
(* FILL IN HERE *) Admitted.
```

## 练习：2 星，高级，可选 (hoare_asgn_fwd_exists)

定义赋值前向规则的另一种方法是对被赋值变量的先前值进行存在量化。证明它是正确的。

```
{{fun st => P st}}
X ::= a
{{fun st => exists m, P (X !-> m ; st) /\ st X = aeval (X !-> m ; st) a }}
```

```
Theorem hoare_asgn_fwd_exists :
  a P,
  {{fun st => P st}}
  X ::= a
  {{fun st => exists m, P (X !-> m ; st) /\ st X = aeval (X !-> m ; st) a }}.
Proof.
intros a P.
(* FILL IN HERE *) Admitted.
```

## 后果

有时，我们从 Hoare 规则中得到的前条件和后条件并不完全是我们在特定情况下想要的——它们可能在逻辑上等价，但具有不同的语法形式，无法与我们试图证明的目标统一，或者它们实际上可能比我们需要的在逻辑上更弱（对于前条件）或更强（对于后条件）。

例如，虽然

```
{{ (X = 3) [X > 3]}} X ::= 3 {{X = 3}} ,
```





{{ True }} X ::= 3 {{ X = 3 }}

并不成立。这个三元组是有效的，但它不是 hoare_asgn 的一个实例，因为 True 和 (X = 3) [X -> 3] 不是语法上相等的断言。然而，它们在逻辑上是等价的，所以如果一个三元组有效，那么另一个也一定有效。我们可以用以下规则来捕捉这一观察：

```
{{P'}} c {{Q}}
P =>> P'
---------------- (hoare_consequence_pre_equiv)
{{P}} c {{Q}}
```

沿着这个思路再进一步，我们可以看到，对有效三元组的前置条件进行加强或对后置条件进行减弱，总会产生另一个有效三元组。这一观察由两个后果规则捕捉。

```
{{P'}} c {{Q}}
P =>> P'
---------------- (hoare_consequence_pre)
{{P}} c {{Q}}
```

```
{{P}} c {{Q}}
Q =>> Q'
---------------- (hoare_consequence_post)
{{P}} c {{Q'}}
```

以下是正式版本：

```
Theorem hoare_consequence_pre : (P P' Q : Assertion) c,
{{P'}} c {{Q}} ->
P =>> P' ->
{{P}} c {{Q}}.
```

```
Theorem hoare_consequence_post : (P Q Q' : Assertion) c,
{{P}} c {{Q}} ->
Q' =>> Q ->
{{P}} c {{Q'}}.
```

例如，我们可以这样使用第一个后果规则：

```
{{ True }} =>>
{{ 1 = 1 }}
X ::= 1
{{ X = 1 }}
```

或者，正式地……

```
Example hoare_asgn_example1 :
(fun st _ => True) X ::= 1 (fun st _ => st X = 1).
Proof.
(* WORKED IN CLASS *)
apply hoare_consequence_pre
with (P' := (fun st _ st X = 1) [X -> 1]).
apply hoare_asgn.
intros st H. unfold assn_sub, t_update. simpl. reflexivity.
Qed.
```

我们也可以用它来证明前面提到的例子。

```
(( X < 4 ) ) =>>
(( ( X < 5 ) [X -> X + 1] ))
X ::= X + 1
(( X < 5 ))
```

或者，正式地……

```
Example assn_sub_example2 :
((fun st => st X < 4 ))
X ::= X + 1
((fun st => st X < 5 )).
Proof.
(* WORKED IN CLASS *)
apply hoare_consequence_pre
with (P' := (fun st => st X < 5) [X -> X + 1]).
apply hoare_asgn.
intros st H. unfold assn_sub, t_update. simpl. omega.
Qed.
```

最后，为了证明方便，这里有一个组合后果规则，允许我们一次性改变前置条件和后置条件。

```
{{P'}} c {{Q'}}
P =>> P'
Q' =>> Q
{{P}} c {{Q}} (hoare_consequence)
```

```
Theorem hoare_consequence : (P P' Q Q' : Assertion) c,
{{P'}} c {{Q'}} ->
P =>> P' ->
Q' =>> Q ->
{{P}} c {{Q}}.
```

## 旁白：eapply 策略

现在正是重新审视 eapply 策略的好时机，我们在《逻辑基础》的 Auto 章节中简要介绍过它。

在上面 hoare_asgn_example1 和 hoare_consequence 的证明中，我们不得不显式地写出 "with (P' := ...)"，以确保 hoare_consequence_pre 规则前件中的所有元变量都被设置为具体值。（由于 P' 不出现在 hoare_consequence_pre 的结论中，将结论与当前目标进行统一的过程不会将 P' 限定为特定的断言。）

这很令人烦恼，一方面是因为断言有点长，另一方面是因为在 hoare_asgn_example1 中，我们接下来要做的事情——应用 hoare_asgn 规则——就会告诉我们它到底应该是什么！我们可以使用 eapply 而不是 apply 来告诉 Coq，

基本上，“耐心点：缺失的部分将在证明后面填补。”

```
Example hoare_asgn_example1' :
  ((fun st => True) ⊢
   X ::= 1
   ⊢ (fun st => st X = 1)).
Proof.
  apply hoare_consequence_pre.
  apply hoare_asgn.
  intros st H. reflexivity. Qed.
```

一般来说，eapply H 策略的工作方式与 apply H 类似，只不过，如果将目标与 H 的结论进行统一无法确定如何实例化 H 前件中出现的所有变量，eapply H 会将这些变量替换为存在变量（写作 ??nat），它们充当占位符，表示将在证明后面（通过进一步的统一）确定的表达式。

为了使 Qed 成功，所有存在变量都需要在证明结束时被确定。否则 Coq 会（理所当然地）拒绝接受该证明。请记住，Coq 策略构建证明对象，而包含存在变量的证明对象是不完整的。

```
Lemma silly1 :
  (P : nat → nat → Prop) (Q : nat → Prop),
  ( x y : nat, P x y →
  Q 42.
Proof.
  intros P Q HP HQ. apply HQ. apply HP.
```

Coq 在 apply HP 之后会发出警告。（“所有剩余目标都搁置了”意味着我们已经完成了所有顶级证明义务，但在过程中我们把一些目标搁置起来稍后处理，而那些目标尚未完成。）尝试用 Qed 关闭证明会报错。

```
Abort .
```

还有一个额外的约束是，存在变量不能被实例化为包含在创建该存在变量时不存在的普通变量的项。（这一技术限制的原因是，允许这种实例化会导致 Coq 逻辑的不一致。）

```
Lemma silly2 :
  (P : nat → nat → Prop) (Q : nat → Prop),
  (exists y, P 42 y) ->
  (forall x y : nat, P x y → Q x) ->
  Q 42.
Proof.
  intros P Q HP HQ. apply HQ. destruct HP as [y HP'].
```

上面执行 apply HP' 会失败，并出现以下错误：

```
Error: Impossible to unify "?175" with "y".
```

在这种情况下，有一个简单的修复方法：在执行 apply HQ 之前先执行 destruct HP。

```
Abort .
```

```
Lemma silly2_fixed :
  (P : nat -> nat -> Prop) (Q : nat -> Prop),
  (exists y, P 42 y) ->
  (forall x y : nat, P x y -> Q x) ->
  Q 42.
Proof.
  intros P Q HP HQ. destruct HP as [y HP']. apply HQ. apply HP'.
Qed.
```

最后一步中的 apply HP' 将目标中的存在变量与变量 y 进行统一。

请注意，assumption 策略在这种情况下不起作用，因为它无法处理存在变量。不过，Coq 还提供了 eassumption 策略，如果某个前件在存在变量实例化程度上与目标匹配，它就能解决目标。如果我们愿意，可以用它来代替 apply HP'。

```
Lemma silly2_assumption : (P : nat -> nat -> Prop) (Q : nat -> Prop),
  (exists y, P 42 y) ->
  (forall x y : nat, P x y -> Q x) ->
  Q 42.
Proof.
  intros P Q HP HQ. destruct HP as [y HP']. eapply HQ. assumption.
Qed.
```

## 练习：2 星，标准 (hoare_asgn_examples_2)

将这些非正式的 Hoare 三元组……

```
{{ X + 1 <= 5 }} X ::= X + 1 {{ X <= 5 }}
{{ 0 <= 3 /\ 3 <= 5 }} X ::= 3 {{ 0 <= X /\ X <= 5 }}
```

……翻译为正式语句（命名为 assn_sub_ex1' 和 assn_sub_ex2'），并使用 hoare_asgn 和 hoare_consequence_pre 来证明它们。

```
(* FILL IN HERE *)
(* Do not modify the following line: *)
Definition manual_grade_for_hoare_asgn_examples_2 : option
(nat*string) := None.
```

## 跳过

由于 SKIP 不改变状态，它保持任何断言 P：

```
{{ P }} SKIP {{ P }}               (hoare_skip)
```

```
Theorem hoare_skip : P,
  {{P}} SKIP {{P}}.
```

## 顺序执行

更有趣的是，如果命令 c1 将任何满足 P 的状态带入满足 Q 的状态，且 c2 将任何满足 Q 的状态带入满足 R 的状态，那么先执行 c1 再执行 c2 将把任何满足 P 的状态带入满足 R 的状态：

{{ P }} c1 {{ Q }}
{{ Q }} c2 {{ R }}
------------------- (hoare_seq)
{{ P }} c1;;c2 {{ R }}

```
Theorem hoare_seq : P Q R c1 c2,
{{Q}} c2 {{R}} ->
{{P}} c1 {{Q}} ->
{{P}} c1;;c2 {{R}}.
```

请注意，在正式规则 hoare_seq 中，前件的顺序是颠倒的（c2 在 c1 之前）。这与我们使用该规则的许多情况中信息的自然流动相符，因为构建 Hoare 逻辑证明的自然方式是从程序的末尾（带有最终后置条件）开始，并将后置条件通过命令向后推，直到到达开头。

非正式地，使用顺序规则展示证明的一种好方法是将其作为“装饰程序”，其中中间断言 Q 写在 c1 和 c2 之间：

```
{{ a = n }}
X ::= a;;
{{ X = n }} <-- decoration for Q
SKIP
{{ X = n }}
```

下面是一个同时涉及赋值和顺序执行的程序示例。

```
Example hoare_asgn_example3 : a n,
{{fun st => aeval st a = n}}
X ::= a;; SKIP
{{fun st => st X = n}}.
Proof.
intros a n. eapply hoare_seq.
- (* right part of seq *)
  apply hoare_skip.
- (* left part of seq *)
  eapply hoare_consequence_pre. apply hoare_asgn.
  intros st H. subst. reflexivity.
Qed.
```

我们通常将 hoare_seq 与 hoare_consequence_pre 和 eapply 策略结合使用，如本例所示。





## 练习：2 星，标准，推荐 (hoare_asgn_example4)

将这个“装饰程序”翻译成形式化证明：

```
{{ True }} -->
X ::= 1;;   {{ (1 = 1) }}
{{ X = 1 }} -->
{{ X = 1 /\ 2 = 2 }}
Y ::= 2
{{ X = 1 /\ Y = 2 }}
```

(注意“-->”装饰的使用，每个都标记一次 hoare_consequence_pre 的使用。)

```
Example hoare_asgn_example4 :
  (fun st => True) -->
  X ::= 1;; Y ::= 2
  {{fun st => st X = 1 /\ st Y = 2}}.
Proof.
  (* FILL IN HERE *) Admitted.
```

## 练习：3 星，标准 (swap_exercise)

编写一个交换 X 和 Y 值的 Imp 程序 c，并证明它满足以下规范：

```
{{ X ≤ Y }} c {{ Y ≤ X }}
```

你的证明不需要使用 unfold hoare_triple。（提示：记住，赋值规则最好“从后向前”应用，即从后置条件到前置条件。因此，你的证明应该从程序的末尾开始，向回推导到开头。）

```
Definition swap_program : com
(* REPLACE THIS LINE WITH ":= _your_definition_ ." *). Admitted.
Theorem swap_exercise :
  {{fun st => st X ≤ st Y}}
  swap_program
  {{fun st => st Y ≤ st X}}.
Proof.
  (* FILL IN HERE *) Admitted.
```

## 练习：3 星，标准 (hoarestate1)

解释为什么以下命题无法证明：

```
(∀ (a : aexp) (n : nat),
  {{fun st => aeval st a = n}
```

```
X ::= 3;; Y ::= a
{{fun st => st Y = n}}.
(* FILL IN HERE *)
(* Do not modify the following line: *)
Definition manual_grade_for_hoarestate1 : option (nat*string) := None.
```

## 条件语句

我们希望针对条件命令推理采用什么样的规则？

当然，如果在执行任一分支后断言 Q 都成立，那么在整个条件语句之后它也成立。因此，我们可能会想写出：

```
{{P}} c1 {{Q}}
{{P}} c2 {{Q}}
----------------
{{P}} TEST b THEN c1 ELSE c2 {{Q}}
```

然而，这个规则相当弱。例如，使用此规则，我们无法证明

```
{{ True }}
TEST X = 0
THEN Y ::= 2
ELSE Y ::= X + 1
FI
{{ X <= Y }}
```

因为该规则对“then”和“else”分支中赋值发生时的状态一无所知。

幸运的是，我们可以说得更精确一些。在“then”分支中，我们知道布尔表达式 b 求值为真；在“else”分支中，我们知道它求值为假。将这些信息放入规则的前提中，在推理 c1 和 c2 的行为（即它们建立后置条件 Q 的原因）时能为我们提供更多信息。

```
{{P /\ b}} c1 {{Q}}
{{P /\ ~b}} c2 {{Q}}
----------------
{{P}} TEST b THEN c1 ELSE c2 FI {{Q}} (hoare_if)
```

要正式解释这个规则，我们需要做一些工作。严格来说，我们写出的断言 P /\ b 是一个断言与布尔表达式的合取——也就是说，它无法通过类型检查。要修复这个问题，我们需要一种方式，将任意 bexp b 正式“*提升*”为一个断言。我们将用 bassn b 表示断言“布尔表达式 b 求值为真（在给定状态中）”。

```
Definition bassn b : Assertion :=
fun st => (beval st b = true).
```

### 关于 bassn 的几个有用事实：

```
Lemma bexp_eval_true : ∀ b st,
beval st b = true → (bassn b) st.
```

```
Lemma bexp_eval_false : ∀ b st,
beval st b = false → ¬((bassn b) st).
```

现在我们可以正式化条件语句的 Hoare 证明规则并证明其正确性。

```
Theorem hoare_if : P Q b c1 c2,
{{fun st => P st /\ bassn b st}} c1 {{Q}} →
{{fun st => P st /\ ¬(bassn b st)}} c2 {{Q}} →
{{P}} TEST b THEN c1 ELSE c2 FI {{Q}}.
```

### 示例

下面是一个形式化证明，证明我们用来激发该规则的程序满足我们给出的规范。

```
Example if_example :
{{fun st => True}}
TEST X = 0
THEN Y ::= 2
ELSE Y ::= X + 1
FI
{{fun st => st X ≤ st Y}}.
```

## 练习：2 星，标准 (if_minus_plus)

使用 hoare_if 证明以下 Hoare 三元组。不要使用 unfold hoare_triple。

```
Theorem if_minus_plus :
{{fun st => True}}
TEST X ≤ Y
THEN Z ::= Y - X
ELSE Y ::= X + Z
FI
{{fun st => st Y = st X + st Z}}.
Proof.
(* FILL IN HERE *) Admitted.
```

## 练习：单向条件语句

## 练习：4 星，标准 (if1_hoare)

在这个练习中，我们考虑扩展 Imp，加入形式为 IF b THEN c FI 的“单向条件语句”。这里 b 是布尔表达式，c 是命令。如果 b 求值为真，则执行命令 c。如果 b 求值为假，则 IF b THEN c FI 不做任何操作。

我们建议你在尝试后续练习之前先完成这个练习，因为它应该有助于巩固你对材料的理解。

第一步是扩展命令的语法并引入常用的记法。（我们已经为你完成了这一步。我们使用单独的模块来防止污染全局命名空间。）

```
Module If1.

Inductive com : Type :=
  | CSkip : com
  | CAss : string → aexp → com
  | CSeq : com → com → com
  | CIf : bexp → com → com → com
  | While : bexp → com → com
  | CIf1 : bexp → com → com.

Notation "'SKIP'" :=
  CSkip : imp_scope.
Notation "c_1 ;; c_2" :=
  (CSeq c_1 c_2) (at level 80, right associativity) : imp_scope.
Notation "X '::=' a" :=
  (CAss X a) (at level 60) : imp_scope.
Notation "'WHILE' b 'DO' c 'END'" :=
  (CWhile b c) (at level 80, right associativity) : imp_scope.
Notation "'TEST' e_1 'THEN' e_2 'ELSE' e_3 'FI'" :=
  (CIf e_1 e_2 e_3) (at level 80, right associativity) : imp_scope.
Notation "'IF1' b 'THEN' c 'FI'" :=
  (CIf1 b c) (at level 80, right associativity) : imp_scope.
```

接下来，我们需要扩展求值关系以容纳 If1 分支。这由你来完成……需要向 ceval 添加什么规则来求值单向条件语句？

```
Reserved Notation "st =['c] 'st'" (at level 40).

Open Scope imp_scope.
Inductive ceval : com → state → state → Prop :=
  | E_Skip : st =[ SKIP ] st
  | E_Ass : st a1 n x,
      aeval st a1 = n →
      st =[ x ::= a1 ] (x !-> n ; st)
  | E_Seq : c1 c2 st st' st'',
      st =[ c1 ] st' →
      st' =[ c2 ] st'' →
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
  | E_WhileTrue : st st' b c,
    beval st b = true ->
    st =[ c ] st' ->
    st' =[ WHILE b DO c END ] st'' ->
    st =[ WHILE b DO c END ] st'
  (* FILL IN HERE *)
where "st '=[ c ] 'st''" := (ceval c st st').
Close Scope imp_scope.
```

现在我们逐字重复 Hoare 三元组的定义和记法。

```
Definition hoare_triple
  (P : Assertion) (c : com) (Q : Assertion) : Prop :=
  st st',
  st =[ c ] st' ->
  P st ->
  Q st'.
```

```
Notation "{{ P }} c {{ Q }}" := (hoare_triple P c Q)
  (at level 90, c at next level)
  : hoare_spec_scope.
```

最后，我们（即你）需要陈述并证明一个定理 hoare_if1，它表达了针对单向条件语句的适当 Hoare 逻辑证明规则。尝试提出一个既可靠又尽可能精确的规则。

```
(* FILL IN HERE *)
```

为了获得满分，请正式证明 hoare_if1_good，表明你的规则足够精确，可以证明以下有效的 Hoare 三元组：

```
Lemma hoare_if1_good :
  {{ fun st => st X + st Y = st Z }}
  (IF1 ~ (Y = 0) THEN
    X ::= X + Y
  FI)
  {{ fun st => st X = st Z }}.
Proof. (* FILL IN HERE *) Admitted.
End If1.
```

(* Do not modify the following line: *)
Definition manual_grade_for_if1_hoare : option (nat*string) := None.

## 循环

最后，我们需要一条关于 while 循环的推理规则。

假设我们有一个循环

```
WHILE b DO c END
```

并且我们想要找到一个前置条件 P 和一个后置条件 Q，使得

```
{{P}} WHILE b DO c END {{Q}}
```

是一个有效的三元组。

首先，让我们考虑 b 在开始时为假的情况——也就是说，假设循环体根本不执行。在这种情况下，循环的行为类似于 SKIP，因此我们可能会想写出：

```
{{P}} WHILE b DO c END {{P}} .
```

但是，正如我们上面对条件语句所指出的，在结束时我们知道更多——不仅是 P，还包括当前状态中 b 为假这一事实。因此，我们可以稍微丰富一下后置条件：

```
{{P}} WHILE b DO c END {{P /\ ~b}}
```

如果循环体确实执行了，该怎么办？为了确保循环最终退出时 P 成立，我们当然需要确保命令 c 保证在 c 结束时 P 成立。此外，由于 P 在 c 的第一次执行开始时成立，并且每次 c 执行结束时都会重新建立 P，我们总可以假设 P 在 c 开始时成立。这引出了以下规则：

```
({{P}} c {{P}})
```

```
{{P}} WHILE b DO c END {{P /\ ~b}}
```

这几乎就是我们想要的规则，但同样可以稍微改进一下：在循环体开始时，我们不仅知道 P 成立，还知道守护条件 b 在当前状态中为真。

这为我们在推理 c（证明它建立了



在它结束时保持不变)。这引导我们得出规则的最终版本：

```coq
{{P \land b}} c {{P}}
------------------------------------ (hoare_while)
{{P}} WHILE b DO c END {{P \land \neg b}}
```

命题 P 被称为循环的 _不变量_。

```coq
Theorem P_is_while_invariant : P b c,
  {{fun st => P st \land b st}} c {{P}} ->
  {{P}} WHILE b DO c END {{fun st => P st \land \neg (b st)}} .
```

术语中一个微妙之处在于，将某个断言 P 称为“循环不变量”不仅意味着它被循环体保持（即 {{P}} c {{P}}，其中 c 是循环体），而是 P _连同循环守护条件为真的事实_ 是 c 确保 P 作为后条件的充分前条件。

这是一个稍弱（但重要）的要求。

例如，如果 P 是断言 X = 0，那么 P 是循环的一个不变量：

```coq
WHILE X = 2 DO X := 1 END
```

尽管它显然 _不_ 被循环体保持。

```coq
Example while_example :
  {{fun st => st X <= 3}}
  WHILE X <= 2
  DO X ::= X + 1 END
  {{fun st => st X = 3}} .
```

我们可以使用 WHILE 规则来证明以下 Hoare 三元组...

```coq
Theorem always_loop_hoare : P Q,
  {{P}} WHILE true DO SKIP END {{Q}} .
```

当然，如果我们记住 `hoare_triple` 的定义断言后条件必须 _仅_ 在命令终止时成立，那么这个结果就不足为奇了。如果命令不终止，我们可以随意证明关于后条件的任何事情。

只讨论命令终止时发生什么（而不证明它们确实终止）的 Hoare 规则通常被认为描述了“部分”正确性的逻辑。也可以为“总”正确性给出 Hoare 规则，这些规则内置了命令终止的事实。然而，在本课程中，我们只讨论部分正确性。

## 练习：REPEAT

## 练习：4 星，高级 (hoare_repeat)

在这个练习中，我们将向命令语言添加一个新命令：`REPEAT c UNTIL b` END。你将为 REPEAT 编写求值规则，并为涉及它的程序向语言添加一个新的 Hoare 规则。（你可能记得求值规则在 Auto 章节的一个示例中给出。这里尽量自己想出来，而不是偷看。）

```coq
Module RepeatExercise.

Inductive com : Type :=
  | CSkip : com
  | CAsgn : string → aexp → com
  | CSeq : com → com → com
  | CIf : bexp → com → com → com
  | CWhile : bexp → com → com → com
  | CRepeat : com → bexp → com.
```

REPEAT 的行为类似于 WHILE，不同之处在于循环守护条件在每次执行循环体后检查，只要守护条件保持为假，循环就会重复。因此，循环体至少会执行一次。

```coq
Notation "'SKIP'" :=
  CSkip.

Notation "c1 ;; c2" :=
  (CSeq c1 c2) (at level 80, right associativity).

Notation "'X' '::=' a" :=
  (CAsgn X a) (at level 60).

Notation "'WHILE' b 'DO' c 'END'" :=
  (CWhile b c) (at level 80, right associativity).

Notation "'TEST' e1 'THEN' e2 'ELSE' e3 'FI'" :=
  (CIf e1 e2 e3) (at level 80, right associativity).

Notation "'REPEAT' e1 'UNTIL' b2 'END'" :=
  (CRepeat e1 b2) (at level 80, right associativity).
```

在下面的 ceval 中为 REPEAT 添加新规则。你可以使用 WHILE 的规则作为指南，但请记住 REPEAT 的循环体应始终至少执行一次，并且当守护条件变为真时循环结束。

```coq
Reserved Notation "st '=[ c ]→ st'" (at level 40).

Inductive ceval : state → com → state → Prop :=
  | E_Skip : ∀ st,
      st =[ SKIP ]→ st
  | E_Ass : ∀ st a1 n x,
      aeval st a1 = n →
      st =[ x ::= a1 ]→ (x !-> n ; st)
  | E_Seq : ∀ c1 c2 st st' st'',
      st =[ c1 ]→ st' →
      st' =[ c2 ]→ st'' →
      st =[ c1 ;; c2 ]→ st''
  | E_IfTrue : ∀ st b c1 c2,
      beval st b = true →
      st =[ c1 ]→ st' →
      st =[ TEST b THEN c1 ELSE c2 FI ]→ st'
  | E_IfFalse : ∀ st st' b c1 c2,
      beval st b = false →
      st =[ c2 ]→ st' →
      st =[ TEST b THEN c1 ELSE c2 FI ]→ st'
  | E_WhileFalse : ∀ b st c,
      beval st b = false →
      st =[ WHILE b DO c END ] st
  | E_WhileTrue : ∀ st st' st'' b c,
      beval st b = true →
      st =[ c ]→ st' →
      st' =[ WHILE b DO c END ]→ st'' →
      st =[ WHILE b DO c END ]→ st''
  (* FILL IN HERE *)
where "st '=[ c ]→ st''" := (ceval st c st'').
```

上面的几个定义，此处复制以便使用新的 ceval。

```coq
Definition hoare_triple (P : Assertion) (c : com) (Q : Assertion)
: Prop :=
  ∀ st st', st =[ c ]→ st' → P st → Q st'.
```

```coq
Notation "{{ P }} c {{ Q }}" :=
  (hoare_triple P c Q) (at level 90, c at next level).
```

为了确保你正确掌握了 REPEAT 的求值规则，请证明 ex1_repeat 求值正确。

```coq
Definition ex1_repeat :=
  REPEAT
  X ::= 1;;
  Y ::= Y + 1
  UNTIL X = 1 END.
```

```coq
Theorem ex1_repeat_works :
  empty_st =[ ex1_repeat ] (Y !-> 1 ; X !-> 1).
Proof.
(* FILL IN HERE *) Admitted.
```

现在陈述并证明一个定理 hoare_repeat，它表达了适用于 repeat 命令的证明规则。以 hoare_while 为模型，并尽可能使你的规则精确。

```coq
(* FILL IN HERE *)
```

为了获得满分，请确保（非正式地）你的规则可用于证明以下有效的 Hoare 三元组：

```coq
{{ X > 0 }}
REPEAT
Y ::= X;;
X ::= X - 1
UNTIL X = 0 END
{{ X = 0 \land Y > 0 }}
End RepeatExercise.
(* Do not modify the following line: *)
Definition manual_grade_for_hoare_repeat : option (nat*string) :=
None.
```

## 总结

到目前为止，我们已将 Hoare 逻辑作为推理 Imp 程序的工具介绍。Hoare 逻辑的规则如下：

```coq
{{Q [X := a]}} X::=a {{Q}} (hoare_asgn)

{{ P }} SKIP {{ P }} (hoare_skip)

{{ P }} c1 {{ Q }}
{{ Q }} c2 {{ R }}
------------------- (hoare_seq)
{{ P }} c1;;c2 {{ R }}

{{P \land b}} c1 {{Q}}
{{P \land \neg b}} c2 {{Q}}
-------------------------------- (hoare_if)
{{P}} TEST b THEN c1 ELSE c2 FI {{Q}}

{{P \land b}} c {{P}}
---------------- (hoare_while)
{{P}} WHILE b DO c END {{P \land \neg b}}

{{P'}} c {{Q'}}
P ->> P'
Q' ->> Q
----------- (hoare_consequence)
{{P}} c {{Q}}
```

在下一章中，我们将看到如何使用这些规则来证明程序满足其行为规范。

## 附加练习

练习：3 星，标准 (hoare_havoc)

在这个练习中，我们将为 HAVOC 命令推导证明规则，它类似于 Imp 章节中的非确定性 any 表达式。

首先，我们将这项工作封装在一个单独的模块中，并回顾 Himp 命令的语法和大步语义。

```coq
Module Himp.

Inductive com : Type :=
  | CSkip : com
  | CAsgn : string → aexp → com
  | CSeq : com → com → com
  | CIf : bexp → com → com → com
  | CWhile : bexp → com → com
  | CHavoc : string → com.
```

```coq
Notation "'SKIP' := CSkip.
Notation "X '::=' a" :=
  (CAsgn X a) (at level 60).
Notation "c1 ;; c2" :=
  (CSeq c1 c2) (at level 80, right associativity).
Notation "'WHILE' b 'DO' c 'END'" :=
  (CWhile b c) (at level 80, right associativity).
Notation "'TEST' e1 'THEN' e2 'ELSE' e3 'FI'" :=
  (CIf e1 e2 e3) (at level 80, right associativity).
Notation "'HAVOC' X" := (CHavoc X) (at level 60).
```

```coq
Reserved Notation "st =[ c ]→ st'" (at level 40).
```

```coq
Inductive ceval : com → state → state → Prop :=
  | E_Skip : ∀ st,
      st =[ SKIP ]→ st
  | E_Ass : ∀ st a1 n x,
      aeval st a1 = n →
      st =[ x ::= a1 ]→ (x !-> n ; st)
  | E_Seq : ∀ c1 c2 st st' st'',
      st =[ c1 ]→ st' →
      st' =[ c2 ]→ st'' →
      st =[ c1 ;; c2 ]→ st''
  | E_IfTrue : ∀ st st' b c1 c2,
      beval st b = true →
      st =[ c1 ]→ st' →
      st =[ TEST b THEN c1 ELSE c2 FI ]→ st'
  | E_IfFalse : ∀ st st' b c1 c2,
      beval st b = false →
      st =[ c2 ]→ st' →
      st =[ TEST b THEN c1 ELSE c2 FI ]→ st'
  | E_WhileFalse : ∀ b st c,
      beval st b = false →
      st =[ WHILE b DO c END ] st
  | E_WhileTrue : ∀ st st' st'' b c,
      beval st b = true →
      st =[ c ]→ st' →
```





st' =[ WHILE b DO c END ] st'' ->
st =[ WHILE b DO c END ] st''
| E_Havoc : st x n,
st =[ HAVOC x ] (x !-> n ; st)
where "st '=[ c ]' st''" := (ceval c st st').

霍尔三元组的定义与之前完全相同。

```
Definition hoare_triple (P:Assertion) (c:com) (Q:Assertion) : Prop :=
st', st =[ c ] st' -> P st -> Q st'.
```

```
Notation "{{ P }} c {{ Q }}" := (hoare_triple P c Q)
(at level 90, c at next level)
: hoare_spec_scope.
```

通过定义 havoc_pre 完成下面 HAVOC 命令的霍尔规则，并证明所得规则正确。

```
Definition havoc_pre (X : string) (Q : Assertion) : Assertion
(* REPLACE THIS LINE WITH ":= _your_definition_ ." *). Admitted.
```

```
Theorem hoare_havoc : (Q : Assertion) (X : string),
({{ havoc_pre X Q }} HAVOC X {{ Q }}).
Proof.
(* FILL IN HERE *) Admitted.
End Himp.
```

## 练习：4 星，标准，可选（assert 与 assume）

```
Module HoareAssertAssume.
```

在本练习中，我们将扩展 IMP，添加两条命令：ASSERT 和 ASSUME。这两条命令都是用来指示某个语句在程序到达这部分时应当成立。然而它们有以下区别：

- 如果 ASSERT 语句失败，会导致程序进入错误状态并退出。
- 如果 ASSUME 语句失败，程序根本无法求值。换句话说，程序会卡住且没有最终状态。

新的命令集如下：

```
Inductive com : Type :=
| CSkip : com
| CAss : string → aexp → com
| CSeq : com → com → com
| CIf : bexp → com → com → com
| CWhile : bexp → com → com
| CAssert : bexp → com
| CAssume : bexp → com.
```

```
Notation "'SKIP'" := CSkip.
Notation "x '::=' a" :=
  (CAss x a) (at level 60).
Notation "c1 ;; c2" :=
  (CSeq c1 c2) (at level 80, right associativity).
Notation "WHILE b 'DO' c 'END'" :=
  (CWhile b c) (at level 80, right associativity).
Notation " 'TEST' c1 'THEN' c2 'ELSE' c3 'FI'" :=
  (CIf c1 c2 c3) (at level 80, right associativity).
Notation " 'ASSERT' b" :=
  (CAssert b) (at level 60).
Notation " 'ASSUME' b" :=
  (CAssume b) (at level 60).
```

为了定义 ASSERT 和 ASSUME 的行为，我们需要添加表示错误的符号，用于指示断言失败。因此，我们修改了 ceval 关系，使其将起始状态与最终状态或错误相关联。结果类型表示程序的终值，要么是状态，要么是错误：

```
Inductive result : Type :=
  | RNormal : state -> result
  | RError : result.
```

现在我们可以给出新语言的 ceval 关系了。

```
Inductive ceval : com -> state -> result -> Prop :=
  (* Old rules, same modified *)
  | E_Skip : st,
      st =[ SKIP ] RNormal st
  | E_Ass : st a1 n x,
      aeval st a1 = n ->
      st =[ x ::= a1 ] RNormal (x !-> n ; st)
  | E_SeqNormal : c1 c2 st st' r,
      st =[ c1 ] RNormal st' ->
      st' =[ c2 ] r ->
      st =[ c1 ;; c2 ] r
  | E_SeqError : c1 c2 st,
      st =[ c1 ] RError ->
      st =[ c1 ;; c2 ] RError
  | E_IfTrue : st b c1 c2 r,
      beval st b = true ->
      st =[ c1 ] r ->
      st =[ TEST b THEN c1 ELSE c2 FI ] r
  | E_IfFalse : st b c1 c2 r,
      beval st b = false ->
      st =[ c2 ] r ->
      st =[ TEST b THEN c1 ELSE c2 FI ] r
  | E_WhileFalse : st b c,
      beval st b = false ->
      st =[ WHILE b DO c END ] RNormal st
| E_WhileTrueNormal : st st' r b c,
  beval st b = true ->
  st =[ c ] RNormal st' ->
  st' =[ WHILE b DO c END ] r ->
  st =[ WHILE b DO c END ] r
| E_WhileTrueError : st b c,
  beval st b = true ->
  st =[ c ] RError ->
  st =[ WHILE b DO c END ] RError
```

```
(* Rules for Assert and Assume *)
```

```
| E_AssertTrue : st b,
  beval st b = true ->
  st =[ ASSERT b ] RNormal st
| E_AssertFalse : st b,
  beval st b = false ->
  st =[ ASSERT b ] RError
| E_Assume : st b,
  beval st b = true ->
  st =[ ASSUME b ] RNormal st
```

where "st '[' c ']' 'r' := (ceval c st r).

我们重新定义霍尔三元组：现在，{{P}} c {{Q}} 的含义是，只要 c 在满足 P 的状态下启动，并以结果 r 终止，那么 r 就不是错误，且 r 的状态满足 Q。

```
Definition hoare_triple
(P : Assertion) (c : com) (Q : Assertion) : Prop :=
  st r,
  st =[ c ] r -> P st ->
  ( st', r = RNormal st' -> Q st' ).
```

```
Notation "{{ P }} c {{ Q }}" :=
  (hoare_triple P c Q) (at level 90, c at next level)
  : hoare_spec_scope.
```

为了测试你对这一修改的理解，请给出一个由 ASSUME 语句满足但 ASSERT 语句不满足的前条件和后条件示例。然后证明任何适用于 ASSERT 的三元组也适用于 ASSUME。

```
Theorem assert_assume_differ : P b Q,
  ({{P}} ASSERT b {{Q}}) ->
  ~ ({{P}} ASSUME b {{Q}}).
Proof.
  (* FILL IN HERE *) Admitted.
```

```
Theorem assert_implies_assume : P b Q,
  ({{P}} ASSERT b {{Q}}) ->
  ({{P}} ASSUME b {{Q}}).
Proof.
  (* FILL IN HERE *) Admitted.
```

你的任务现在是为 ASSERT 和 ASSUME 陈述霍尔规则，并使用它们来证明一个简单程序的正确性。将你的霍尔规则定理命名为 hoare_assert 和 hoare_assume。

为了帮助你，我们提供了适应新语义的旧霍尔规则的证明。

```
Theorem hoare_asgn : Q X a,
{{Q [X -> a]}} X ::= a {{Q}}.
Proof.
unfold hoare_triple.
intros Q X a st st' HE HQ.
inversion HE. subst.
(X !-> aeval st a ; st). split; try reflexivity.
assumption. Qed.
```

```
Theorem hoare_consequence_pre : (P P' Q : Assertion) c,
{{P'}} c {{Q}} ->
P ->> P' ->
{{P}} c {{Q}}.
Proof.
intros P P' Q c Hhoare Himp.
intros st st' Hc HP. apply (Hhoare st st').
assumption. apply Himp. assumption. Qed.
```

```
Theorem hoare_consequence_post : (P Q Q' : Assertion) c,
{{P}} c {{Q'}} ->
Q' ->> Q ->
{{P}} c {{Q}}.
Proof.
intros P Q Q' c Hhoare Himp.
intros st st' Hc HP.
unfold hoare_triple in Hhoare.
assert ( st', r = RNormal st' -> Q' st').
{ apply (Hhoare st); assumption. }
destruct H as [st' [Hr HQ']].
st'. split; try assumption.
apply Himp. assumption.
Qed.
```

```
Theorem hoare_seq : P Q R c1 c2,
{{Q}} c2 {{R}} ->
{{P}} c1 {{Q}} ->
{{P}} c1;;c2 {{R}}.
Proof.
intros P Q R c1 c2 H1 H2 st st' H12 Pre.
inversion H12; subst.
- eapply H1.
  + apply H2.
  + apply H2 in H3. apply H3 in Pre.
    destruct Pre as [st'0 [Heq H0]].
    inversion Heq; subst. assumption.
- (* Find contradictory assumption *)
  apply H2 in H5. apply H5 in Pre.
  destruct Pre as [st' [C _]].
  inversion C.
Qed.
```

在下方陈述并证明你的霍尔规则 hoare_assert 和 hoare_assume。

```
(* FILL IN HERE *)
```

## 以下是其他证明规则（健全性检查）

```
Theorem hoare_skip : P,
{{P}} SKIP {{P}}.
Proof.
  intros P st st' H HP. inversion H. subst.
  eexists. split. reflexivity. assumption.
Qed.
```

```
Theorem hoare_if : P Q b c1 c2,
{{fun st => P st /\ bassn b st}} c1 {{Q}} ->
{{fun st => P st /\ ~(bassn b st)}} c2 {{Q}} ->
{{P}} TEST b THEN c1 ELSE c2 FI {{Q}}.
Proof.
  intros P Q b c1 c2 HTrue HFalse st st' HE HP.
  inversion HE; subst.
  - (* b is true *)
    apply (HTrue st st'). assumption.
    split. assumption.
    apply bexp_eval_true. assumption.
  - (* b is false *)
    apply (HFalse st st'). assumption.
    split. assumption.
    apply bexp_eval_false. assumption. Qed.
```

```
Theorem hoare_while : P b c,
{{fun st => P st /\ bassn b st}} c {{P}} ->
{{P}} WHILE b DO c END {{fun st => P st /\ ~(bassn b st)}}.
Proof.
  intros P b c Hhoare st st' He HP.
  remember (WHILE b DO c END) as wcom eqn:Heqwcom.
  induction He;
  try (inversion Heqwcom); subst; clear Heqwcom.
  - (* E_WhileFalse *)
    eexists. split. reflexivity. split.
    assumption. apply bexp_eval_false. assumption.
  - (* E_WhileTrue *)
    clear IHHe1.
    apply IHHe2. reflexivity.
    clear IHHe2 He2 r.
    unfold hoare_triple in Hhoare.
    apply Hhoare in He1.
    + destruct He1 as [st1 [Heq Hst1]].
      inversion Heq; subst. assumption.
    + split; assumption.
  - (* E_WhileTrueError *)
    exfalso. clear IHHe.
    unfold hoare_triple in Hhoare.
    apply Hhoare in He.
    + destruct He as [st' [C _]]. inversion C.
    + split; assumption.
```





Qed.

```
Example assert_assume_example:
  {{fun st => True}}
ASSUME (X = 1);;
X ::= X + 1;;
ASSUME (X = 2)
{{fun st => True}}.
Proof.
  (* FILL IN HERE *) Admitted.
End HoareAssertAssume.
```

(* Thu Feb 7 20:09:23 EST 2019 *)

## HOARE2

## 霍尔逻辑，第二部分

```
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Strings.String.
From PLF Require Import Maps.
From Coq Require Import Bool.Bool.
From Coq Require Import Arith.Arith.
From Coq Require Import Arith.EqNat.
From Coq Require Import Arith.PeanoNat. Import Nat.
From Coq Require Import omega.Omega.
From PLF Require Import Hoare.
From PLF Require Import Imp.
```

### 装饰程序

霍尔逻辑的美妙之处在于它是 *组合式* 的：证明的结构严格遵循程序的结构。

这表明，我们可以通过在程序的每个命令上加上适当的断言来“装饰”程序，从而记录证明的核心思想（非正式地，省略一些低级计算细节）。

这样的 *装饰程序* 内部包含了关于其自身正确性的论证。

例如，考虑以下程序：

```
X ::= m;;
Z ::= p;;
WHILE ~ (X = 0) DO
  Z ::= Z - 1;;
  X ::= X - 1
END
```

（注意参数 m 和 p，它们代表固定但任意的数字。从形式上讲，它们只是类型为 nat 的 Coq 变量。）以下是该程序的一个可能规范：

```
{{ True }}
X ::= m;;
Z ::= p;;
WHILE ~ (X = 0) DO
  Z ::= Z - 1;;
  X ::= X - 1
END
{{ Z = p - m }}
```

以下是该程序的一个装饰版本，体现了对该规范的证明：

```
{{ True }} -->
{{ m = m }}
X ::= m;;
{{ X = m }} -->
{{ X = m  p = p }}
Z ::= p;;
{{ X = m  Z = p }} -->
{{ Z - X = p - m }}
WHILE ~ (X = 0) DO
{{ (Z - X = p - m  X != 0) }} -->
{{ (Z - 1) - (X - 1) = p - m }}
Z ::= Z - 1;;
{{ Z - (X - 1) = p - m }}
X ::= X - 1
{{ Z - X = p - m }}
END
{{ Z - X = p - m  ~(X != 0) }} -->
{{ Z = p - m }}
```

具体来说，装饰程序由程序文本与断言交错组成（断言可以是单个断言，也可以是由蕴含分隔的两个断言）。

要检查装饰程序是否代表一个有效的证明，我们需要检查每个单独的命令是否与其附近的断言在以下意义上局部一致：

- 如果 SKIP 的前条件和后条件相同，则它是局部一致的：
  - `{{ P }} SKIP {{ P }}`

- 如果 c1 和 c2 的顺序组合（相对于断言 P 和 R）是局部一致的，当且仅当 c1 是局部一致的（相对于 P 和 Q）且 c2 是局部一致的（相对于 Q 和 R）：
  - `{{ P }} c_1;;c_2 {{ Q }} c_2 {{ R }}`

- 如果赋值的前条件是其后条件的适当替换，则它是局部一致的：

```
{{ P [X := a] }}
X ::= a
{{ P }}
```

- 如果条件语句（相对于断言 P 和 Q）的 "then" 和 "else" 分支顶部的断言分别正好是 P  b 和 P  ¬b，且其 "then" 分支（相对于 P  b 和 Q）是局部一致的，其 "else" 分支（相对于 P  ¬b 和 Q）也是局部一致的，则它是局部一致的：

```
{{ P }}
TEST b THEN
{{ P  b }}
c1
{{ Q }}
ELSE
{{ P  ¬b }}
c2
{{ Q }}
FI
{{ Q }}
```

- 如果带有前条件 P 的 while 循环的后条件是 P  ¬b，且其循环体的前条件和后条件分别正好是 P  b 和 P，并且其循环体是局部一致的，则它是局部一致的：

```
{{ P }}
WHILE b DO
{{ P  b }}
c1
{{ P }}
END
{{ P  ¬b }}
```

- 如果由 --> 分隔的一对断言中，第一个蕴含第二个，则它们是局部一致的：

```
{{ P }} -->
{{ P' }}
```

这对应于 hoare_consequence 的应用，也是装饰程序中唯一一个检查装饰是否正确并非完全机械和语法化，而可能涉及逻辑和/或算术推理的地方。

这些局部一致性条件本质上描述了验证给定证明正确性的一个过程。这种验证涉及检查每个单独的命令是否与其附带的断言局部一致。

如果我们相反地对为给定规范寻找证明感兴趣，我们需要发现正确的断言。这几乎可以以机械的方式完成，除了寻找循环不变式，这是下一节的主题。在本节的其余部分，我们将详细解释如何为几个不涉及非平凡循环不变式的简单程序构建装饰。

### 示例：使用加法和减法进行交换

以下是一个使用加法和减法交换两个变量值的程序（而不是通过赋值给临时变量）。

```
X ::= X + Y;;
Y ::= X - Y;;
X ::= X - Y
```

我们可以（非正式地）使用装饰来证明该程序是正确的——即，它始终交换变量 X 和 Y 的值。

- 1. {{ X = m  Y = n }} -->
- 2. {{ ((X + Y) - ((X + Y) - Y) = n  (X + Y) - Y = m }}
  - X ::= X + Y;;
- 3. {{ X - (X - Y) = n  X - Y = m }}
  - Y ::= X - Y;;
- 4. {{ X - Y = n  Y = m }}
  - X ::= X - Y
- 5. {{ X = n  Y = m }}

这些装饰可以按以下方式构建：

- 我们从未装饰的程序（未编号的行）开始。
- 我们添加规范——即外部前条件 (1) 和后条件 (5)。在前条件中，我们使用参数 m 和 n 来记住变量 X 和 Y 的初始值，以便在后条件 (5) 中引用它们。
- 我们从 (5) 开始，机械地向后工作，直到到达 (2)。在每一步，我们通过将赋值变量替换为赋值的右侧来从后条件得到赋值的前条件。例如，我们通过在 (5) 中将 X 替换为 X - Y 得到 (4)，并通过在 (4) 中将 Y 替换为 X - Y 得到 (3)。
- 最后，我们验证 (1) 在逻辑上蕴含 (2)——即，从 (1) 到 (2) 的步骤是后果律的有效应用。为此，我们将 X 替换为 m，将 Y 替换为 n，并按如下计算：

```
(m + n) - ((m + n) - n) = n   (m + n) - n = m
(m + n) - m = n       m = m
n = n       m = m
```

请注意，由于我们使用的是自然数而不是固定宽度的机器整数，因此不需要担心此论证中任何地方的算术溢出可能性。这使事情简单得多！

### 示例：简单条件语句

以下是一个使用条件语句的简单装饰程序：

```
(1) {{True}}
TEST X <= Y THEN
(2) {{True X <= Y}} -->
(3) {{(Y - X) + X = Y (Y - X) + Y = X}}
Z ::= Y - X
(4) {{Z + X = Y Z + Y = X}}
ELSE
(5) {{True ~(X <= Y)}} -->
(6) {{((X - Y) + X = Y (X - Y) + Y = X}}
Z ::= X - Y
(7) {{Z + X = Y Z + Y = X}}
FI
(8) {{Z + X = Y Z + Y = X}}
```

这些装饰是按以下方式构建的：

- 我们从外部前条件 (1) 和后条件 (8) 开始。
- 我们遵循 `hoare_if` 规则规定的格式，将后条件 (8) 复制到 (4) 和 (7)。我们将前条件 (1) 与条件语句的守卫结合以得到 (2)。我们将 (1) 与条件语句的否定守卫结合以得到 (5)。
- 为了使用赋值规则并得到 (3)，我们在 (4) 中将 `Z` 替换为 `Y - X`。为了得到 (6)，我们在 (7) 中将 `Z` 替换为 `X - Y`。
- 最后，我们验证 (2) 蕴含 (3) 且 (5) 蕴含 (6)。这两个蕴含都至关重要地依赖于从守卫中获得的 `X` 和 `Y` 的顺序。例如，知道 `X <= Y` 确保从 `Y` 减去 `X` 然后再加回 `X` 会产生 `Y`，正如 (3) 的第一个析取所要求的那样。同样，知道 `~(X <= Y)` 确保从 `X` 减去 `Y` 然后再加回 `Y` 会产生 `X`，正如 (6) 的第二个析取所需要的那样。请注意，`n - m + m = n` 对于任意自然数 `n` 和 `m` 并不成立（例如，`3 - 5 + 5 = 5`）。

### 练习：2 星，标准 (if_minus_plus_reloaded)

为以下程序填写有效的装饰：

```
{{ True }}
TEST X <= Y THEN
-->
-->
Z ::= Y - X
-->
ELSE
```





{{
}}
>>>
}}
Y ::= X + Z
{{
}}
FI
{{ Y = X + Z }}
(* Do not modify the following line: *)
Definition manual_grade_for_decorations_in_if_minus_plus_reloaded :
  option (nat*string) := None.

## 示例：归零

Here is a WHILE loop that is so simple it needs no invariant (i.e., the invariant True will do the job).

```
(1)   {{ True }}
          WHILE ~ (X = 0) DO
    (2)     {{ True  X <> 0 }} >>>
    (3)     {{ True }}
        X ::= X - 1
    (4)     {{ True }}
          END
    (5)   {{ True  X = 0 }} >>>
    (6)   {{ X = 0 }}
```

The decorations can be constructed as follows:

- Start with the outer precondition (1) and postcondition (6).
- Following the format dictated by the `hoare_while` rule, we copy (1) to (4). We conjoin (1) with the guard to obtain (2) and with the negation of the guard to obtain (5). Note that, because the outer postcondition (6) does not syntactically match (5), we need a trivial use of the consequence rule from (5) to (6).
- Assertion (3) is the same as (4), because X does not appear in 4, so the substitution in the assignment rule is trivial.
- Finally, the implication between (2) and (3) is also trivial.

From an informal proof in the form of a decorated program, it is easy to read off a formal proof using the Coq versions of the Hoare rules. Note that we do _not_ unfold the definition of `hoare_triple` anywhere in this proof — the idea is to use the Hoare rules as a self-contained logic for reasoning about programs.

```
Definition reduce_to_zero' : com :=
  (WHILE ~ (X = 0) DO
   X ::= X - 1
  END)%imp.
Theorem reduce_to_zero_correct' :
  {{fun st => True}}
```
`reduce_to_zero'`
`{{fun st => st X = 0}}`.

## 示例：除法

The following Imp program calculates the integer quotient and remainder of two numbers m and n that are arbitrary constants in the program.

```
X ::= m;;
Y ::= 0;;
WHILE n <= X DO
  X ::= X - n;;
  Y ::= Y + 1
END;;
```

If we replace m and n by concrete numbers and execute the program, it will terminate with the variable X set to the remainder when m is divided by n and Y set to the quotient.

In order to give a specification to this program we need to remember that dividing m by n produces a remainder X and a quotient Y such that n * Y + X = m /\ X < n.

It turns out that we get lucky with this program and don't have to think very hard about the loop invariant: the invariant is just the first conjunct n * Y + X = m, and we can use this to decorate the program.

- (1) {{ True }} =>>
- (2) {{ n * 0 + m = m }}
- X ::= m;;
- (3) {{ n * 0 + X = m }}
- Y ::= 0;;
- (4) {{ n * Y + X = m }}
- WHILE n <= X DO
- (5) {{ n * Y + X = m /\ n <= X }} =>>
- (6) {{ n * (Y + 1) + (X - n) = m }}
- X ::= X - n;;
- (7) {{ n * (Y + 1) + X = m }}
- Y ::= Y + 1
- (8) {{ n * Y + X = m }}
- END
- (9) {{ n * Y + X = m /\ X < n }}

Assertions (4), (5), (8), and (9) are derived mechanically from the invariant and the loop's guard. Assertions (8), (7), and (6) are derived using the assignment rule going backwards from (8) to (6). Assertions (4), (3), and (2) are again backwards applications of the assignment rule.

Now that we've decorated the program it only remains to check that the two uses of the consequence rule are correct — i.e., that (1) implies (2) and that (5) implies (6). This is indeed the case, so we have a valid decorated program.

## 查找循环不变式

Once the outermost precondition and postcondition are chosen, the only creative part in verifying programs using Hoare Logic is finding the right loop invariants. The reason this is difficult is the same as the reason that inductive mathematical proofs are: strengthening the loop invariant (or the induction hypothesis) means that you have a stronger assumption to work with when trying to establish the postcondition of the loop body (or complete the induction step of the proof), but it also means that the loop body's postcondition (or the statement being proved inductively) is stronger and thus harder to prove!

This section explains how to approach the challenge of finding loop invariants through a series of examples and exercises.

## 示例：慢减法

The following program subtracts the value of X from the value of Y by repeatedly decrementing both X and Y. We want to verify its correctness with respect to the pre- and postconditions shown:

```
(( X = m Y = n ))
WHILE ~(X = 0) DO
  Y ::= Y - 1 ;;
  X ::= X - 1
END
(( Y = n - m ))
```

To verify this program, we need to find an invariant Inv for the loop. As a first step we can leave Inv as an unknown and build a skeleton for the proof by applying the rules for local consistency (working from the end of the program to the beginning, as usual, and without any thinking at all yet).

This leads to the following skeleton:

```
(1)     (( X = m Y = n )) =>>          (a)
(2)         (( Inv ))
    WHILE ~(X = 0) DO
(3)     (( Inv X <> 0 )) =>>           (c)
(4)     (( Inv [X > X-1] [Y > Y-1] ))
      Y ::= Y - 1 ;;
(5)     (( Inv [Y > X-1] ))
      X ::= X - 1
(6)     (( Inv ))
    END
(7) {{ Inv ~(X <> 0) }} ->> (b)
(8) {{ Y = n - m }}
```

By examining this skeleton, we can see that any valid Inv will have to respect three conditions:

- (a) it must be weak enough to be implied by the loop's precondition, i.e., (1) must imply (2);
- (b) it must be strong enough to imply the program's postcondition, i.e., (7) must imply (8);
- (c) it must be preserved by each iteration of the loop (given that the loop guard evaluates to true), i.e., (3) must imply (4).

These conditions are actually independent of the particular program and specification we are considering. Indeed, every loop invariant has to satisfy them. One way to find an invariant that simultaneously satisfies these three conditions is by using an iterative process: start with a "candidate" invariant (e.g., a guess or a heuristic choice) and check the three conditions above; if any of the checks fails, try to use the information that we get from the failure to produce another — hopefully better — candidate invariant, and repeat.

For instance, in the reduce-to-zero example above, we saw that, for a very simple loop, choosing True as an invariant did the job. So let's try instantiating Inv with True in the skeleton above and see what we get...

```
(1) {{ X = m Y = n }} ->> (a - OK)
(2) {{ True }}
WHILE ~(X = 0) DO
(3) {{ True X <> 0 }} ->> (c - OK)
(4) {{ True }}
Y ::= Y - 1;;
(5) {{ True }}
X ::= X - 1
(6) {{ True }}
END
(7) {{ True X = 0 }} ->> (b - WRONG !)
(8) {{ Y = n - m }}
```

While conditions (a) and (c) are trivially satisfied, condition (b) is wrong, i.e., it is not the case that True X = 0 (7) implies Y = n - m (8). In fact, the two assertions are completely unrelated, so it is very easy to find a counterexample to the implication (say, Y = X = m = 0 and n = 1).

If we want (b) to hold, we need to strengthen the invariant so that it implies the postcondition (8). One simple way to do this is to let the invariant be the postcondition. So let's return to our skeleton, instantiate Inv with Y = n - m, and check conditions (a) to (c) again.

```
(1) {{ X = m Y = n }} ->> (a - WRONG !)
(2) {{ Y = n - m }}
WHILE ~(X = 0) DO
(3) {{ Y = n - m X <> 0 }} ->> (c - WRONG !)
(4) {{ Y - 1 = n - m }}
Y ::= Y - 1;;
(5) {{ Y = n - m }}
X ::= X - 1
(6) {{ Y = n - m }}
END
(7) {{ Y = n - m X = 0 }} =>> (b - OK)
(8) {{ Y = n - m }}
```

This condition, condition (b) holds trivially, but (a) and (c) are broken. Condition (a) requires that (1) X = m Y = n implies (2) Y = n - m. If we substitute Y by n we have to show that n = n - m for arbitrary m and n, which is not the case (for instance, when m = n = 1). Condition (c) requires that n - m - 1 = n - m, which fails, for instance, for n = 1 and m = 0. So, although Y = n - m holds at the end of the loop, it does not hold from the start, and it doesn't hold on each iteration; it is not a correct invariant!

This failure is not very surprising: the variable Y changes during the loop, while m and n are constant, so the assertion we chose didn't have much chance of being an invariant!

To do better, we need to generalize (8) to some statement that is equivalent to (8) when X is 0, since this will be the case when the loop terminates, and that "fills the gap" in some appropriate way when X is nonzero. Looking at how the loop works, we can observe that X and Y are decremented together until X reaches 0. So, if X = 2 and Y = 5 initially, after one iteration of the loop we obtain X = 1 and Y = 4; after two iterations X = 0 and Y = 3; and then the loop stops. Notice that the difference between Y and X stays constant between iterations: initially, Y = n and X = m, and the difference is always n - m. So let's try instantiating Inv in the skeleton above with Y - X = n - m.

```
(1) {{ X = m Y = n }} =>> (a - OK)
(2) {{ Y - X = n - m }}
WHILE ~ (X = 0) DO
(3) {{ Y - X = n - m X <> 0 }} =>> (c - OK)
(4) {{ (Y - 1) - (X - 1) = n - m }}
Y ::= Y - 1;;
(5) {{ Y - X - 1 = n - m }}
X ::= X - 1
(6) {{ Y - X = n - m }}
END
(7) {{ Y - X = n - m X = 0 }} =>> (b - OK)
(8) {{ Y = n - m }}
```

Success! Conditions (a), (b) and (c) all hold now. (To verify (c), we need to check that, under the assumption that X <> 0, we have Y - X = (Y - 1) - (X - 1); this holds for all natural numbers X and Y.)

## 练习：慢赋值

## 练习：2 星，标准 (slow_assignment)




将当前存储在 X 中的数字赋值给变量 Y 的一种迂回方法是先将 Y 设为 0，然后递减 X 直到它变为 0，每一步都递增 Y。下面是实现这一想法的程序：

```
{{ X = m }}
Y ::= 0;
WHILE ~(X = 0) DO
  X ::= X - 1;;
  Y ::= Y + 1
END
{{ Y = m }}
```

编写一个非正式的装饰程序，证明该过程是正确的。

```
(* FILL IN HERE *)
```

```
(* Do not modify the following line: *)
```

```
Definition manual_grade_for_decorations_in_slow_assignment : option
(nat * string) := None.
```

## 练习：慢加法

## 练习：3 星，标准，可选 (add_slowly_decoration)

下面的程序通过反复递减 X 和递增 Z，将变量 X 加到变量 Z 中。

```
WHILE ~(X = 0) DO
  Z ::= Z + 1;;
  X ::= X - 1
END
```

参照上面的 subtract_slowly 示例，选择一个前置条件和后置条件，对 add_slowly 给出适当的规范；然后（非正式地）相应地装饰程序。

```
(* FILL IN HERE *)
```

## 示例：奇偶性

下面是一个计算 X 中初始存储值的奇偶性的可爱小程序（由 Daniel Cristofani 提出）。

```
{{ X = m }}
WHILE 2 <= X DO
  X ::= X - 2
END
```

```
{{ X = parity m }}
```

规范中使用的数学奇偶函数在 Coq 中定义如下：

```
Fixpoint parity x :=
  match x with
  | 0 => 0
  | 1 => 1
  | S (S x') => parity x'
  end.
```

后置条件在循环开始时不成立，因为对于任意 m，m = parity m 不成立，因此我们不能将其作为不变式。为了找到一个有效的不变式，让我们思考一下这个循环的作用。每次迭代都将 X 减 2，这保持了 X 的奇偶性。因此 X 的奇偶性不变，即它是不变式。X 的初始值是 m，所以 X 的奇偶性始终等于 m 的奇偶性。使用 parity X = parity m 作为不变式，我们得到以下装饰程序：

```
{{ X = m }} >>>
{{ parity X = parity m }}
WHILE 2 <= X DO
  {{ parity X = parity m /\ 2 <= X }} >>>
  {{ parity (X-2) = parity m }}
  X ::= X - 2
  {{ parity X = parity m }}
END
{{ parity X = parity m /\ X < 2 }} >>>
{{ X = parity m }}
```

使用这个不变式，条件 (a)、(b) 和 (c) 均满足。为验证 (b)，我们观察到，当 X < 2 时，有 parity X = X（在 parity 的定义中可以轻易看出这一点）。为验证 (c)，我们观察到，当 2 <= X 时，有 parity X = parity (X-2)。

## 练习：3 星，标准，可选 (parity formal)

将此证明翻译为 Coq。参考 reduce_to_zero 示例获取思路。你可能会发现以下两个引理有用：

```
Lemma parity_ge_2 : x,
  2 <= x ->
  parity (x - 2) = parity x.
```

```
Lemma parity_lt_2 : x,
  ~2 <= x ->
  parity (x) = x.
```

```
Theorem parity_correct : m,
  {{ fun st => st X = m }}
  WHILE 2 <= X DO
    X ::= X - 2
  END
  {{ fun st |- st X = parity m }}.
Proof.
(* FILL IN HERE *) Admitted.
```

## 示例：求平方根

下面的程序通过朴素迭代计算 X 的（整数）平方根：

```
{{ X = m }}
Z ::= 0;;
WHILE (Z+1)*(Z+1) <= X DO
  Z ::= Z+1
END
{{ Z * Z <= m /\ m < (Z+1)*(Z+1) }}
```

与上面一样，我们可以尝试使用后置条件作为候选不变式，得到以下装饰程序：

- (1) {{ X=m }} >>>
- (a - (2) 的第二个合取式错误！)
- (2) {{ 0 <= m /\ m<1*1 }}
- Z ::= 0;;
- (3) {{ Z * Z <= m /\ m<(Z+1)*(Z+1) }}
- WHILE (Z+1)*(Z+1) <= X DO
- (4) {{ Z * Z <= m /\ (Z+1)*(Z+1)<=X }} >>>   (c - 错误！)
- (5) {{ (Z+1)*(Z+1)<=m /\ m<(Z+2)*(Z+2) }}
- Z ::= Z+1
- (6) {{ Z * Z <= m /\ m<(Z+1)*(Z+1) }}
- END
- (7) {{ Z * Z <= m /\ m<(Z+1)*(Z+1) /\ ~ ((Z+1)*(Z+1)<=X) } >>> (b - 正确)
- (8) {{ Z * Z <= m /\ m<(Z+1)*(Z+1) }}

这行不太好：条件 (a) 和 (c) 都失败了。观察条件 (c)，我们看到 (4) 的第二个合取式与 (5) 的第一个合取式几乎相同，只是 (4) 提到 X 而 (5) 提到 m。但请注意，该程序中从未对 X 赋值，因此我们应始终有 X=m；我们没有将 (1) 中的信息传播到循环不变式中，但我们可以！

此外，我们不需要 (8) 的第二个合取式，因为我们可以从守护条件的否定——即 (7) 中的第三个合取式——在假设 X=m 的前提下得到它。这使我们可以稍微简化一下。

因此我们现在尝试将 X = m /\ Z * Z <= m 作为循环不变式：

```
(( X = m )) >>>
(( X = m /\ 0 * 0 <= m ))
Z ::= 0;
(( X = m /\ Z * Z <= m ))
WHILE (Z+1)*(Z+1) <= X DO
(( X = m /\ Z * Z <= m /\ (Z+1)*(Z+1) <= X )) >>>
(( X = m /\ (Z+1)*(Z+1) <= m ))
Z ::= Z + 1
(( X = m /\ Z * Z <= m ))
END
(( X = m /\ Z * Z <= m /\ X < (Z+1)*(Z+1) )) >>>
(( Z * Z <= m /\ m < (Z+1)*(Z+1) ))
```

这行得通，因为现在条件 (a)、(b) 和 (c) 都平凡地满足了。

非常常见的是，如果一个变量在循环中以只读方式使用（即它被程序或规范引用，但循环不会改变它），则有必要将其不变的事实添加到循环不变式中。

## 示例：求平方

下面的程序通过重复加法计算 X 的平方：

```
(( X = m ))
Y ::= 0;;
Z ::= 0;;
WHILE ~ (Y = X) DO
  Z ::= Z + X;;
  Y ::= Y + 1
END
(( Z = m * m ))
```

首先要注意的是，循环读取 X 但不改变其值。正如我们在前一个示例中看到的，在这种情况下，将 X = m 添加到不变式中是个好主意。另一个通常在不变式中有用的内容是后置条件，因此我们也添加它，得到不变式候选 Z = m * X /\ X = m。

```
(( X = m )) >>>
(( 0 = m * m /\ X = m ))
Y ::= 0;;
(( 0 = m * m /\ X = m ))
Z ::= 0;;
(( Z = m * m /\ X = m ))
WHILE ~ (Y = X) DO
(( Z = Y * X /\ X = m /\ Y != X )) >>>
(( Z + X = m * m /\ X = m ))
Z ::= Z + X;;
(( Z = m * m /\ X = m ))
Y ::= Y + 1
(( Z = m * m /\ X = m ))
END
(( Z = m * m /\ X = m /\ ~ (Y != X) )) >> (b - OK)
(( Z = m * m ))
```

条件 (a) 和 (c) 失败是因为 Z = m * m 部分。虽然 Z 从 0 开始并逐步增加到 m * m，但我们不能指望 Z 从一开始就是 m * m。如果我们观察 Z 在循环中的变化，第 1 次迭代后 Z = m，第 2 次迭代后 Z = 2 * m，最后 Z = m * m。由于变量 Y 跟踪循环次数，这引导我们得出一个新的不变式候选：Z = Y * m /\ X = m。

```
{{ X = m }} >> (a - OK)
{{ 0 = 0 * m /\ X = m }}
Y ::= 0;;
{{ 0 = Y * m /\ X = m }}
Z ::= 0;;
{{ Z = Y * m /\ X = m }}
WHILE ~(Y = X) DO
{{ Z = Y * m /\ X = m /\ Y != X }} >> (c - OK)
{{ Z + X = (Y + 1) * m /\ X = m }}
Z ::= Z + X;;
{{ Z = (Y + 1) * m /\ X = m }}
Y ::= Y + 1
{{ Z = Y * m /\ X = m }}
END
{{ Z = Y * m /\ X = m /\ ~ (Y != X) }} >> (b - OK)
{{ Z = m * m }}
```

这个新不变式使得证明得以通过：所有三个条件都易于检查。

值得比较后置条件 Z = m * m 和不变式中的合取式 Z = Y * m。在从后置条件转向不变式时，通常需要将参数替换为变量——或者涉及变量和参数的表达式，如 m - Y。

## 练习：阶乘

## 练习：3 星，标准 (factorial)

回顾 n! 表示 n 的阶乘（即 n! = 1 * 2 * ... * n）。下面是一个 Imp 程序，它计算变量 X 中初始存储数字的阶乘，并将结果放入变量 Y 中：

```
{{ X = m }}
Y ::= 1 ;;
```

```
WHILE ~(X = 0)
DO
  Y ::= Y * X ;;
  X ::= X - 1
END
{{ Y = m! }}
```

填写以下装饰程序中的空白。为了获得满分，请确保断言中使用的所有算术运算在自然数上都有定义。

```
{{ X = m }} >>>
{{
}}
Y ::= 1 ;;
{{
}}
WHILE ~(X = 0)
DO {{
}} >>>
{{
}}
Y ::= Y * X ;;
{{
}}
X ::= X - 1
{{
}}
END
{{
}} >>>
{{
Y = m! }}
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_decorations_in_factorial : option
(nat * string) := None.
```

> (* LY: 我看到一个 factorial_dec 的提交
> 使用另一个程序，而不是非正式练习中给出的程序。我接受了它，因为
> 练习不要求重用给定的程序，并且我们没有严格定义在 Imp 中“实现”
> 阶乘的含义。
> 这个其他程序“实现”阶乘的方式与 two_loops_dec“实现”
> 和 (a + b + c) 的方式相同。
> *)

## 练习：最小值

## 练习：3 星，标准 (Min_Hoare)

为以下程序填写有效的装饰。在你的标注步骤中，你可以（默默地）依赖以下关于 min 的事实：

```
Lemma lemma : x y,
```




((x=0) /\ (y=0)) -> min x y = 0.
Lemma lemma2 : forall x y,
min (x-1) (y-1) = (min x y) - 1.

加上标准的学校代数，一如既往。

```
{{ True }} ==>
{{
}}
X ::= a;;
{{
}}
Y ::= b;;
{{
}}
Z ::= 0;;
{{
}}
WHILE ~(X = 0) && ~(Y = 0) DO
{{
}} ==>
{{
}}
X ::= X - 1;;
{{
}}
Y ::= Y - 1;;
{{
}}
Z ::= Z + 1
{{
}}
END
{{
}} ==>
{{
Z = min a b }}
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_decorations_in_Min_Hoare : option
(nat*string) := None.
```

## 练习：3 星，标准 (two_loops)

以下是一种非常低效的将 3 个数相加的方法：

```
X ::= 0;;
Y ::= 0;;
Z ::= c;;
WHILE ~(X = a) DO
X ::= X + 1;;
Z ::= Z + 1
END;;
WHILE ~(Y = b) DO
Y ::= Y + 1;;
Z ::= Z + 1
END
```

通过填写以下装饰程序中的空白，证明它按预期工作。

```
{{ True }} =>>
{{ }}
X ::= 0;;
{{ }}
Y ::= 0;;
{{ }}
Z ::= c;;
{{ }}
WHILE ~(X = a) DO
{{ }}
{{ }} =>>
X ::= X + 1;;
{{ }}
Z ::= Z + 1
{{ }}
END;;
{{ }}
{{ }} =>>
{{ }}
WHILE ~(Y = b) DO
{{ }}
{{ }} =>>
{{ }}
Y ::= Y + 1;;
{{ }}
Z ::= Z + 1
{{ }}
END
{{ }}
{{ }} =>>
{{ Z = a + b + c }}
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_decorations_in_two_loops : option
(nat*string) := None.
```

## 练习：幂级数

## 练习：4 星，标准，可选 (dpow2_down)

以下是一个计算级数的程序：1 + 2 + 2^2 + ... + 2^m = 2^(m+1) - 1

```
X ::= 0;;
Y ::= 1;;
Z ::= 1;;
WHILE ~(X = m) DO
  Z ::= 2 * Z ;;
  Y ::= Y + Z ;;
  X ::= X + 1
END
```

为此编写一个装饰程序。

```
(* FILL IN HERE *)
```

## 最弱前置条件（可选）

某些 Hoare 三元组比其他三元组更有趣。例如，

```
{{ False }} X ::= Y + 1 {{ X <= 5 }}
```

这并不十分有趣：虽然它完全有效，但没有告诉我们任何有用的信息。由于没有任何状态满足前置条件，它并未描述任何可以使用命令 X ::= Y + 1 来实现后置条件 X <= 5 的情况。

相比之下，

```
{{ Y <= 4 \/ Z = 0 }} X ::= Y + 1 {{ X <= 5 }}
```

这很有用：它告诉我们，如果我们能以某种方式创造一个已知 Y <= 4 \/ Z = 0 的情况，那么运行此命令将产生满足后置条件的状态。然而，这个三元组仍不如它可能的那样有用，因为前置条件中的 Z = 0 子句实际上与后置条件 X <= 5 无关。最有用的三元组（针对此命令和后置条件）是这个：

```
{{ Y <= 4 }} X ::= Y + 1 {{ X <= 5 }}
```

换句话说，Y <= 4 是命令 X ::= Y + 1 针对后置条件 X <= 5 的最弱有效前置条件。

一般来说，我们说“P 是命令 c 针对后置条件 Q 的最弱前置条件”是指 {{ P }} c {{ Q }} 成立，并且每当 P' 是一个断言使得 {{ P' }} c {{ Q }} 成立时，对于所有状态 st，都有 P' st 蕴含 P st。

```
Definition is_wp P c Q :=
  {{P}} c {{Q}}
  /\ (P', {{P'}} c {{Q}} -> (P' ==> P)).
```

也就是说，P 是 c 针对 Q 的最弱前置条件，当且仅当 (a) P 是 c 和 Q 的一个前置条件，且 (b) P 是保证执行 c 后 Q 成立的最弱（最容易满足）断言。

## 练习：1 星，标准，可选 (wp)

以下命令针对以下后置条件的最弱前置条件是什么？

- 1) {{ ? }} SKIP {{ X = 5 }}
- 2) {{ ? }} X ::= Y + Z {{ X = 5 }}
- 3) {{ ? }} X ::= Y {{ X = Y }}
- 4) {{ ? }}
     TEST X = 0 THEN Y ::= Z + 1 ELSE Y ::= W + 2 FI
     {{ Y = 5 }}
- 5) {{ ? }}
     X ::= 5
     {{ X = 0 }}
- 6) {{ ? }}
     WHILE true DO X ::= 0 END
     {{ X = 0 }}
- (* FILL IN HERE *)

## 练习：3 星，高级，可选 (is_wp_formal)

使用 hoare_triple 的定义，正式证明 Y ≤ 4 确实是 X ::= Y + 1 针对后置条件 X ≤ 5 的最弱前置条件。

```
Theorem is_wp_example :
  is_wp (fun st => st Y ≤ 4)
  (X ::= Y + 1) (fun st => st X ≤ 5).
Proof.
  (* FILL IN HERE *) Admitted.
```

## 练习：2 星，高级，可选 (hoare_asgn_weakest)

证明 hoare_asgn 规则中的前置条件实际上是最弱前置条件。

```
Theorem hoare_asgn_weakest : ∀ X a,
  is_wp (Q [X > a]) (X ::= a) Q.
Proof.
  (* FILL IN HERE *) Admitted.
```

## 练习：2 星，高级，可选 (hoare_havoc_weakest)

证明你在 Hoare 章节的 himp_hoare 练习中的 havoc_pre 规则返回的是最弱前置条件。

```
Module Himp2.
Import Himp.

Lemma hoare_havoc_weakest : (P Q : Assertion) (X : string),
  {{ P }} HAVOC X {{ Q }} ->
  P -> havoc_pre X Q.
Proof.
(* FILL IN HERE *) Admitted.
```

## 正式装饰程序（高级）

我们对装饰程序的非正式约定实际上是一种展示 Hoare 三元组的方式，其中命令被标注了足够多的嵌入式断言，以至于检查三元组的有效性被归约为简单的逻辑和代数计算，以证明某些断言蕴含其他断言。在本节中，我们表明这种非正式的展示风格实际上可以完全形式化，并且检查装饰程序的有效性大多可以自动化。

### 语法

我们需要做的第一件事是形式化带有嵌入式断言的命令语法的一个变体。我们将新命令称为装饰命令，或 dcoms。

我们不希望每个命令都同时带有前置条件和后置条件，因为两个命令的序列会包含冗余的装饰——第一个命令的后置条件很可能与第二个命令的前置条件相同。相反，装饰仅对应后置条件添加。使用一个名为 decorated 的单独类型来为整个程序添加一个前置条件。

```
Inductive dcom : Type :=
| DCSkip : Assertion -> dcom
| DCSeq : dcom -> dcom -> dcom
| DCAsgn : string -> aexp -> Assertion -> dcom
| DCIf : bexp -> Assertion -> dcom -> Assertion -> dcom
  -> Assertion -> dcom
| DCWhile : bexp -> Assertion -> dcom -> Assertion -> dcom
  -> Assertion -> dcom
| DCPre : Assertion -> dcom -> dcom
| DCPost : dcom -> Assertion -> dcom.
```

```
Inductive decorated : Type :=
| Decorated : Assertion -> dcom -> decorated.
```

```
Delimit Scope default with default.
```

```
Notation "'SKIP' {{ P }}" := (DCSkip P)
(at level 10) : dcom_scope.
```

```
Notation "X '::=' a {{ P }}" := (DCAsgn X a P)
(at level 60, a at next level) : dcom_scope.
```

```
Notation "'WHILE' b 'DO' {{ Pbody }} d 'END' {{ Ppost }}"
    := (DCWhile b Pbody d Ppost)
    (at level 80, right associativity) : dcom_scope.
Notation "'TEST' b 'THEN' {{ P }} d 'ELSE' {{ P' }} d 'FI' {{ Q }}"
    := (DCIf b P d P' d Q)
    (at level 80, right associativity) : dcom_scope.
Notation "a '>>=' {{ P P' }} d"
    := (DCPre P d)
    (at level 90, right associativity) : dcom_scope.
Notation "d '>>=' {{ P P' }}"
    := (DCPost d P)
    (at level 80, right associativity) : dcom_scope.
Notation "d ;; d'"
    := (DCSeq d d')
    (at level 80, right associativity) : dcom_scope.
Notation "{{ P }} d"
    := (Decorated P d)
    (at level 90) : dcom_scope.
```

```
Delimit Scope dcom_scope with dcom.
Open Scope dcom_scope.
```

```
Example dec0 :=
  SKIP {{ fun st => True }}.
Example dec1 :=
  WHILE true DO {{ fun st => True }} SKIP {{ fun st => True }} END
  {{ fun st => True }}.
Set Printing All.
```

为了避免与普通 `command`s 的现有 `Notation` 定义冲突，我们在一个名为 `dcom_scope` 的特殊作用域中引入这些记法，并在文件的其余部分 `Open` 此作用域。

细心的读者会注意到，我们定义了两种显式指定前置条件的记法，一种带有 `a >>=`，一种不带。不带的版本旨在用于在程序的最顶部提供初始前置条件。

```
Example dec_while : decorated :=
  {{ fun st => True }}
  WHILE ~ (X = 0)
  DO
    {{ fun st => True => st X <> 0 }}
    X ::= X - 1
    {{ fun _ => True }}
  END
  {{ fun st => True => st X = 0 }} =>>
  {{ fun st => st X = 0 }}.
```

从 `dcom` 到 `com` 很容易，只需擦除所有注释即可。

```
Fixpoint extract (d : dcom) : com :=
  match d with
  | DCSkip _ => SKIP
  | DCSeq d1 d2 => (extract d1 ;; extract d2)
  | DCAsgn X a _ => X ::= a
```


```
| DCIf b d1 d2 => TEST b THEN extract d1 ELSE extract d2 FI
| DCWhile b d => WHILE b DO extract d END
| DCPre _ d => extract d
| DCPost d => extract d
end.
```

```
Definition extract_dec (dec : decorated) : com :=
match dec with
| Decorated P d => extract d
end.
```

在 dcom 的定义中放置断言的具体位置有些微妙。最简单的做法是为每个 dcom 添加前置条件和后置条件。但这会导致程序非常冗长，包含大量重复的断言：例如，像 SKIP ; SKIP 这样的程序必须标注为

```
{{P}} {{P}} SKIP {{P}} ;; {{P}} SKIP {{P}} {{P}},
```

每个 SKIP 都有前置条件和后置条件，分号上也有相同的前置条件和后置条件！

相反，我们遵循的规则如下：

- 每个 dcom d 期望的后置条件嵌入在 d 中。
- 前置条件由上下文提供。

换句话说，该表示的不变量是：一个 dcom d 加上一个前置条件 P 决定了一个 Hoare 三元组 {{P}} (extract d) {{post d}}，其中 post 定义如下：

```
Fixpoint post (d : dcom) : Assertion :=
match d with
| DCSkip P => P
| DCSeq d1 d2 => post d2
| DCAsgn X a Q => Q
| DCIf b P1 d1 P2 d2 Q => Q
| DCWhile b Pbody d Ppost => Ppost
| DCPre _ d => post d
| DCPost d Q => Q
end.
```

从装饰程序中提取前置条件和后置条件很简单。

```
Definition pre_dec (dec : decorated) : Assertion :=
match dec with
| Decorated P d => P
end.
```

```
Definition post_dec (dec : decorated) : Assertion :=
match dec with
| Decorated P d => post d
end.
```

我们可以如下表达装饰程序正确的含义：

```
Definition dec_correct (dec : decorated) :=
  {{pre_dec dec}} (extract_dec dec) {{post_dec dec}}.
```

要检查这个 Hoare 三元组是否 *有效*，我们需要一种从装饰程序中提取“证明义务”的方法。这些义务通常被称为 *验证条件*，因为它们是必须验证的事实，以确保装饰在逻辑上自洽，从而构成正确性的完整证明。

## 提取验证条件

函数 `verification_conditions` 接受一个 `dcom d` 和一个前置条件 `P`，并返回一个 *命题*，如果该命题可被证明，则意味着三元组 `{{P}} (extract d) {{post d}}` 是有效的。

它通过遍历 `d` 并生成一个大合取来实现，其中包含了我们在描述装饰程序的非正式规则时列出的所有“局部检查”。（严格来说，我们需要对非正式规则做一些小调整，以加入一些后果规则的应用，但对应关系应该是清晰的。）

```
Fixpoint verification_conditions (P : Assertion) (d : dcom) : Prop :=
  match d with
  | DCSkip Q =>
      (P ==> Q)
  | DCSeq d1 d2 =>
      verification_conditions P d1
      /\ verification_conditions (post d1) d2
  | DCAsgn X a Q =>
      (P ==> assn_sub X a Q)
  | DCIf b P1 d1 P2 d2 Q =>
      ((bassn b ==> P1)
      /\ (~bassn b ==> P2)
      /\ (post d1 ==> Q)
      /\ (post d2 ==> Q)
      /\ verification_conditions P1 d1
      /\ verification_conditions P2 d2)
  | DCWhile b Pbody d Ppost =>
      (* post d is the loop invariant and the initial
         precondition *)
      ((P ==> post d)
      /\ ((bassn b /\ post d) ==> Pbody)
      /\ ((~bassn b /\ post d) ==> Ppost)
      /\ verification_conditions Pbody d)
  | DCPre P' d =>
      ((P ==> P')
      /\ verification_conditions P' d)
  | DCPost d Q =>
      (verification_conditions P d
      /\ (post d ==> Q))
  end.
```

现在是关键定理，说明 `verification_conditions` 工作正确。不出所料，我们在证明中需要用到每一条 Hoare 逻辑规则。

```
Theorem verification_correct : forall d P,
verification_conditions P d -> {{P}} (extract d) {{post d}}.
```

## 自动化

现在所有部件都已就绪，我们可以验证整个程序了。

```
Definition verification_conditions_dec (dec : decorated) : Prop :=
match dec with
| Decorated P d => verification_conditions P d
end.
```

```
Lemma verification_correct_dec : forall dec,
verification_conditions_dec dec -> dec_correct dec.
```

```
Proof.
intros [P d]. apply verification_correct.
Qed.
```

verification_conditions 生成的命题相当大，其中包含许多本质上是平凡的合取项。

```
Eval simpl in (verification_conditions_dec dec_while).
```

```
===>
(((fun _ : state => True) => (fun _ : state => True))
((fun st : state => bassn (~(X = 0)) st) =>
 (fun st : state => st X <> 0))
((fun st : state => ~bassn (~(X = 0)) st) =>
 (fun st : state => st X = 0))
(fun st : state => st X <> 0) =>
 (fun _ : state => [X > X - 1])
(fun st : state => st X = 0) =>
 (fun st : state => st X = 0)
```

原则上，我们可以使用目前拥有的策略来处理这样的命题，但通过一些自动化可以使事情变得更加顺畅。我们首先定义一个自定义 verify 策略，它反复使用 split 将所有合取项转换为独立的子目标，然后使用 omega 和 eauto（在《逻辑基础》的 Auto 章节中描述）来尽可能多地处理它们。

```
Tactic Notation "verify" :=
apply verification_correct;
repeat split;
simpl; unfold assert_implies;
unfold bassn in *; unfold beval in *; unfold aeval in *;
unfold assn_sub; intros;
repeat rewrite t_update_eq;
repeat (rewrite t_update_neg; [| (intro X; inversion X)]);
simpl in *;
repeat match goal with [H : _ _ _] destruct H end;
repeat rewrite not_true_iff_false in *;
repeat rewrite not_false_iff_true in *;
repeat rewrite negb_true_iff in *;
repeat rewrite negb_false_iff in *;
repeat rewrite eqb_eq in *;
repeat rewrite eqb_neq in *;
repeat rewrite leb_iff in *;
repeat rewrite leb_iff_conv in *;
try subst;
repeat
  match goal with
  | [ H : st _ = _ ] => rewrite -> H in *; clear H
  | [ H : _ = st _ ] => rewrite <- H in *; clear H
  end
try eauto; try omega.
```

verify 完成工作后，剩下的就是检查装饰是否正确的“有趣部分”。对于非常简单的示例，verify 有时甚至可以立即解决目标（前提是标注是正确的！）。

```
Theorem dec_while_correct :
  dec_correct dec_while.
Proof. verify. Qed.
```

另一个示例（形式化我们之前见过的一个装饰程序）：

```
Example subtract_slowly_dec (m : nat) (p : nat) : decorated :=
  {{ fun st => st X = m /\ st Z = p }} ->>
  {{ fun st => st Z - st X = p - m }}
  WHILE ~ (X = 0) DO
  {{ fun st => st Z - st X = p - m /\ st X <> 0 }} ->>
  {{ fun st => (st Z - 1) - (st X - 1) = p - m }}
  Z ::= Z - 1;;
  X ::= X - 1;;
  {{ fun st => st Z - st X = p - m }} ;;
  END
  {{ fun st => st Z - st X = p - m /\ st X = 0 }} ->>
  {{ fun st => st Z = p - m }}.
Theorem subtract_slowly_dec_correct : forall m p,
  dec_correct (subtract_slowly_dec m p).
Proof. intros m p. verify. (* this grinds for a bit! *) Qed.
```

## 示例

在本节中，我们使用上面开发的自动化来验证与我们见过的大多数非正式程序对应的正式装饰程序。

## 使用加法和减法进行交换

```
Definition swap : com :=
  X ::= X + Y;;
  Y ::= X - Y;;
  X ::= X - Y.
```

```
Definition swap_dec m n : decorated :=
  {{ fun st => st X = m /\ st Y = n }} ->>
  {{ fun st => (st X + st Y) - ((st X + st Y) - st Y) = n
               /\ (st X + st Y) - st Y = m }}
  X ::= X + Y
  {{ fun st => st X - (st X - st Y) = n /\ st X - st Y = m }};;
  Y ::= X - Y
  {{ fun st => st X - st Y = n /\ st Y = m }};;
  X ::= X - Y
  {{ fun st => st X = n /\ st Y = m }}.
```

```
Theorem swap_correct : forall m n,
dec_correct (swap_dec m n).
Proof. intros; verify. Qed.
```

## 简单条件语句

```
Definition if_minus_plus_com :=
  (TEST X <= Y
   THEN Z ::= Y - X
   ELSE Y ::= X + Z
   FI)%imp.
```

```
Definition if_minus_plus_dec :=
  {{fun st => True}}
  TEST X <= Y THEN
  {{ fun st => True /\ st X <= st Y }} ->>
  {{ fun st => st Y = st X + (st Y - st X) }}
  Z ::= Y - X
  {{ fun st => st Y = st X + st Z }}
  ELSE
  {{ fun st => True /\ ~(st X <= st Y) }} ->>
  {{ fun st => st X + st Z = st X + st Z }}
  Y ::= X + Z
  {{ fun st => st Y = st X + st Z }}
  FI
  {{fun st => st Y = st X + st Z}}.
```

```
Theorem if_minus_plus_correct : dec_correct if_minus_plus_dec.
Proof. verify. Qed.
```

```
Definition if_minus_dec :=
  {{fun st => True}}
  TEST X <= Y THEN
  {{fun st => True /\ st X <= st Y }} ->>
  {{fun st => (st Y - st X) + st X = st Y
```





Z := Y - X
    {{ (st Y - st X) + st Y = st X }}
    {{ fun st => st Z + st X = st Y /\ st Z + st Y = st X }}
ELSE
    {{ fun st => True /\ ~(st X <= st Y) }} =>>
    {{ fun st => (st X - st Y) + st X = st Y /\ (st X - st Y) + st Y = st X }}
Z := X - Y
    {{ fun st => st Z + st X = st Y /\ st Z + st Y = st X }}
FI
{{ fun st => st Z + st X = st Y /\ st Z + st Y = st X }}.
Theorem if_minus_correct :
dec_correct if_minus_dec.
Proof. verify. Qed.

## 除法

```
Definition div_mod_dec (a b : nat) : decorated :=
{{ fun st => True }} =>>
{{ fun st => b * 0 + a = a }}
X ::= a
{{ fun st => b * 0 + st X = a }};;
Y ::= 0
{{ fun st => b * st Y + st X = a }};;
WHILE b <= X DO
{{ fun st => b * st Y + st X = a /\ b <= st X }} =>>
{{ fun st => b * (st Y + 1) + (st X - b) = a }}
X ::= X - b
{{ fun st => b * (st Y + 1) + st X = a }};;
Y ::= Y + 1
{{ fun st => b * st Y + st X = a }}
END
{{ fun st => b * st Y + st X = a /\ ~(b <= st X) }} =>>
{{ fun st => b * st Y + st X = a /\ (st X < b) }}.
```

```
Theorem div_mod_dec_correct : forall a b,
dec_correct (div_mod_dec a b).
Proof. intros a b. verify.
rewrite mult_plus_distr_l. omega.
Qed.
```

## 奇偶性

```
Definition find_parity : com :=
WHILE 2 <= X DO
X := X - 2
END.
```

实际上，为这个程序的循环不变式有几种表述方式。下面是一种自然而然的表述方式，它会导致一个相当冗长的证明：

```
Inductive ev : nat -> Prop :=
  | ev_0 : ev 0
  | ev_SS : forall n : nat, ev n -> ev (S (S n)).
```

```
Definition find_parity_dec m : decorated :=
  {{ fun st => st X = m }} =>>
  {{ fun st => st X <= m /\ ev (m - st X) }}
  WHILE 2 <= X DO
    {{ st X <= m /\ ev (m - st X) /\ 2 <= st X }} =>>
    {{ fun st => st X - 2 <= m /\ ev (m - (st X - 2)) }}
    X ::= X - 2
  {{ fun st => st X <= m /\ ev (m - st X) }}
  END
  {{ st X <= m /\ ev (m - st X) /\ st X < 2 }} =>>
  {{ fun st => st X = 0 -> ev m }}.
```

```
Lemma l1 : forall m n p,
  p <= n ->
  n <= m ->
  m - (n - p) = m - n + p.
Proof. intros. omega. Qed.
```

```
Lemma l2 : forall m,
  ev m ->
  ev (m + 2).
Proof. intros. rewrite plus_comm. simpl. constructor. assumption.
Qed.
```

```
Lemma l3' : forall m,
  ev m ->
  ev (S m).
Proof. induction m; intros H1 H2. inversion H2. apply IHm.
  inversion H2; subst; assumption. assumption. Qed.
```

```
Lemma l3 : forall m,
  1 <= m ->
  ev m ->
  ev (m - 1) ->
  False.
Proof. intros. apply l2 in H1.
  assert (G : m - 1 + 2 = S m). clear H0 H1. omega.
  rewrite G in H1. apply l3' in H0. apply H0. assumption. Qed.
```

```
Theorem find_parity_correct : forall m,
  dec_correct (find_parity_dec m).
Proof.
  intro m. verify;
    (* simplification too aggressive ... reverting a bit *)
    fold (2 <=? (st X)) in *;
    try rewrite leb_iff in *;
    try rewrite leb_iff_conv in *; eauto; try omega.
    - (* invariant holds initially *)
      rewrite minus_diag. constructor.
    - (* invariant preserved *)
      rewrite l1; try assumption.
      apply l2; assumption.
    - (* invariant strong enough to imply conclusion
      (-> direction) *)
      rewrite <- minus_n_O in H2. assumption.
    - (* invariant strong enough to imply conclusion
      (<- direction) *)
      destruct (st X) as [[| [|n]]].
      (* by H1 X can only be 0 or 1 *)
      + (* st X = 0 *)
        reflexivity.
      + (* st X = 1 *)
        apply l3 in H; try assumption. inversion H.
      + (* st X = 2 *)
        clear H0 H2. (* omega confused otherwise *)
        omega.
    Qed.
```

下面是编写不变式的一种更直观的方式：
```
Definition find_parity_dec' m : decorated :=
{{ fun st => st X = m }} =>>
{{ fun st => ev (st X) <-> ev m }}
WHILE 2 <= st X DO
{{ fun st => (ev (st X) <-> ev m) /\ 2 <= st X }} =>>
{{ fun st => (ev (st X - 2) <-> ev m) }}
X ::= X - 2
{{ fun st => (ev (st X) <-> ev m) }}
END
{{ fun st => (ev (st X) <-> ev m) /\ ~(2 <= st X) }} =>>
{{ fun st => st X = 0 <-> ev m }}.
```

```
Lemma l4 : forall m,
  2 <= m ->
  (ev (m - 2) <-> ev m).
Proof.
  induction m; intros. split; intro; constructor.
  destruct m. inversion H. inversion H1. simpl in *.
  rewrite <- minus_n_O in *. split; intro.
  constructor. assumption.
  inversion H0. assumption.
Qed.
```

```
Theorem find_parity_correct' : forall m,
  dec_correct (find_parity_dec' m).
Proof.
  intros m. verify;
  (* simplification too aggressive ... reverting a bit *)
  fold (2 <=? (st X)) in *;
  try rewrite leb_iff in *;
  try rewrite leb_iff_conv in *; intuition; eauto; try omega.
  - (* invariant preserved (part 1) *)
    rewrite l4 in H0; eauto.
  - (* invariant preserved (part 2) *)
    rewrite l4; eauto.
  - (* invariant strong enough to imply conclusion
    (-> direction) *)
    apply H0. constructor.
  - (* invariant strong enough to imply conclusion
    (<- direction) *)
    destruct (st X) as [[ [| n]]]. (* by H1 X can only be 0 or 1 *)
    + (* st X = 0 *)
      reflexivity.
    + (* st X = 1 *)
      inversion H.
    + (* st X = 2 *)
      clear H0 H H3. (* omega confused otherwise *)
      omega.
  Qed.
```

下面是我们为这个程序找到的最简单的不变式：

```
Definition parity_dec m : decorated :=
{{ fun st => st X = m }} =>>
{{ fun st => parity (st X) = parity m }}
WHILE 2 <= X DO
{{ fun st => parity (st X) = parity m /\ 2 <= st X }} =>>
{{ fun st => parity (st X - 2) = parity m }}
X ::= X - 2
{{ fun st => parity (st X) = parity m }}
END
{{ fun st => parity (st X) = parity m /\ ~(2 <= st X) }} =>>
{{ fun st => st X = parity m }}.
```

```
Theorem parity_dec_correct : forall m,
dec_correct (parity_dec m).
Proof.
  intros. verify;
  (* simplification too aggressive ... reverting a bit *)
  fold (2 <=? (st X)) in *;
  try rewrite leb_iff in *;
  try rewrite leb_iff_conv in *; eauto; try omega.
  - (* invariant preserved *)
    rewrite <- H. apply parity_ge2. assumption.
  - (* invariant strong enough *)
    rewrite <- H. symmetry. apply parity_lt2. assumption.
  Qed.
```

## 平方根

```
Definition sqrt_dec m : decorated :=
{{ fun st => st X = m }} =>>
{{ fun st => st X = m /\ 0 * 0 <= m }}
Z := 0
{{ fun st => st X = m /\ st Z * st Z <= m }};;
WHILE (Z + 1) * (Z + 1) <= X DO
```

```
{{ fun st => (st X = m /\ st Z * st Z <= m) /\ (st Z + 1) * (st Z + 1) <= st X }} =>>
{{ fun st => st X = m /\ (st Z + 1) * (st Z + 1) <= m }}
Z ::= Z + 1
{{ fun st => st X = m /\ st Z * st Z <= m }}
END
{{ fun st => (st X = m /\ st Z * st Z <= m) /\ ~((st Z + 1) * (st Z + 1) <= st X) }} =>>
{{ fun st => st Z * st Z <= m /\ m < (st Z + 1) * (st Z + 1) }}.
```

Theorem sqrt_correct : forall m,
dec_correct (sqrt_dec m).
Proof. intro m. verify. Qed.

## 平方

同样，对平方程序的标注有几种方式。我们找到的最简单的变体 square_simpler_dec 放在最后给出。

```
Definition square_dec (m : nat) : decorated :=
  {{ fun st => st X = m }}
  Y ::= X
  {{ fun st => st X = m /\ st Y = m }};;
  Z ::= 0
  {{ fun st => st X = m /\ st Y = m /\ st Z = 0 }} =>>
  {{ fun st => st Z + st X * st Y = m * m }};;
  WHILE ~(Y = 0) DO
  {{ fun st => st Z + st X * st Y = m * m /\ st Y <> 0 }} =>>
  {{ fun st => (st Z + st X) + st X * (st Y - 1) = m * m }}
  Z ::= Z + X
  {{ fun st => st Z + st X * (st Y - 1) = m * m }};;
  Y ::= Y - 1
  {{ fun st => st Z + st X * st Y = m * m }}
  END
  {{ fun st => st Z + st X * st Y = m * m /\ st Y = 0 }} =>>
  {{ fun st => st Z = m * m }}.
```

Theorem square_dec_correct : forall m,
dec_correct (square_dec m).

```
Proof.
  intro m. verify.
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
  {{ fun st => True }}
```

```
X := n
{{ fun st => st X = n }};;
Y := X
{{ fun st => st X = n /\ st Y = n }};;
Z := 0
{{ fun st => st X = n /\ st Y = n /\ st Z = 0 }} =>>
{{ fun st => st Z = st X * (st X - st Y) /\ st X = n /\ st Y <= st X }};;
WHILE ~(Y = 0) DO
{{ fun st => (st Z = st X * (st X - st Y) /\ st X = n /\ st Y <= st X) /\ st Y <> 0 }}
Z := Z + X
{{ fun st => st Z = st X * (st X - (st Y - 1)) /\ st X = n /\ st Y <= st X }};;
Y ::= Y - 1
{{ fun st => st Z = st X * (st X - st Y) /\ st X = n /\ st Y <= st X }}
END
{{ fun st => (st Z = st X * (st X - st Y) /\ st X = n /\ st Y <= st X) }} =>>
{{ fun st => st Z = n * n }};;
```

```
Theorem square_dec'_correct : forall n,
dec_correct (square_dec' n).
Proof.
  intro n. verify.
  - (* invariant holds initially *)
    rewrite minus_diag. omega.
  - (* invariant preserved *) subst.
    rewrite mult_minus_distr_l.
    repeat rewrite mult_minus_distr_l. rewrite mult_1_r.
    assert (G : forall n m p, m <= n -> p <= m -> n - (m - p) = n - m + p).
    intros. omega.
    rewrite G. reflexivity. apply mult_le_compat_l. assumption.
    destruct (st Y). apply False_ind. apply H0. reflexivity.
    clear. rewrite mult_succ_r. rewrite plus_comm.
    apply le_plus_l.
  - (* invariant + negation of guard imply desired postcondition *)
    rewrite <- minus_n_O. reflexivity.
  Qed.
```

```
Definition square_simpler_dec (m : nat) : decorated :=
{{ fun st => st X = m }} =>>
{{ fun st => 0 = 0 * m /\ st X = m }}
Y := 0
{{ fun st => 0 = (st Y) * m /\ st X = m }};;
Z := 0
{{ fun st => st Z = (st Y) * m /\ st X = m }} =>>
{{ fun st => st Z = (st Y) * m /\ st X = m }};;
WHILE ~(Y = X) DO
{{ fun st => (st Z = (st Y) * m /\ st X = m)



```
st Y <> st X }} =>
{{ fun st st Z + st X = ((st Y) + 1) * m st X = m }}
Z := Z + X
{{ fun st st Z = ((st Y) + 1) * m st X = m }};;
Y := Y + 1
{{ fun st st Z = (st Y) * m st X = m }}
END
{{ fun st (st Z = (st Y) * m st X = m) st Y = st X }} =>
{{ fun st st Z = m * m }}.
```

Theorem square_simpler_dec_correct : forall m,
dec_correct (square_simpler_dec m).

Proof.
intro m. verify.
rewrite mult_plus_distr_r. simpl. rewrite <- plus_n_O.
reflexivity.
Qed.

## 两个循环

```
Definition two_loops_dec (a b c : nat) : decorated :=
{{ fun st True }} =>
{{ fun st c = 0 + c 0 = 0 }}
X := 0
{{ fun st c = st X + c 0 = 0 }};;
Y := 0
{{ fun st c = st X + c st Y = 0 }};;
Z := c
{{ fun st st Z = st X + c st Y = 0 }};;
WHILE ~(X = a) DO
{{ fun st (st Z = st X + c st Y = 0) st X <> a }} =>
{{ fun st st Z + 1 = st X + 1 + c st Y = 0 }}
X := X + 1
{{ fun st st Z + 1 = st X + c st Y = 0 }};;
Z := Z + 1
{{ fun st st Z = st X + c st Y = 0 }}
END
{{ fun st (st Z = st X + c st Y = 0) st X = a }} =>
{{ fun st st Z = a + st Y + c }};;
WHILE ~(Y = b) DO
{{ fun st st Z = a + st Y + c st Y <> b }} =>
{{ fun st st Z + 1 = a + st Y + 1 + c }}
Y := Y + 1
{{ fun st st Z + 1 = a + st Y + c }};;
Z := Z + 1
{{ fun st st Z = a + st Y + c }}
END
{{ fun st (st Z = a + st Y + c) st Y = b }} =>
{{ fun st st Z = a + b + c }}.
```

Theorem two_loops_correct : forall a b c,
dec_correct (two_loops_dec a b c).

Proof. intros a b c. verify. Qed.

## 幂级数

```
Fixpoint pow2 n :=
  match n with
  | 0 => 1
  | S n' => 2 * (pow2 n')
  end.
```

```
Definition dpow2_down (n : nat) :=
  (( fun st => True ) =>>
   (( fun st => 1 = (pow2 ((0 + 1)) - 1 = pow2 0 ))
   X := 0
   {{ fun st => 1 = (pow2 ((0 + 1)) - 1 = pow2 (st X) };;
   Y := 1
   {{ fun st => st Y = (pow2 ((st X + 1)) - 1 = pow2 (st X) };;
   Z := 1
   {{ fun st => st Y = (pow2 ((st X + 1)) - 1 /\ st Z = pow2 (st X) };;
   WHILE ~(X = n) DO
   {{ fun st => (st Y = (pow2 ((st X + 1)) - 1 /\ st Z = pow2 (st X))
   st X <> n ) } =>>
   {{ fun st => st Y + 2 * st Z = (pow2 ((st X + 2)) - 1
   2 * st Z = pow2 (st X + 1) }}
   Z := 2 * Z
   {{ fun st => st Y + st Z = (pow2 ((st X + 2)) - 1
   st Z = pow2 (st X + 1) };;
   Y := Y + Z
   {{ fun st => st Y = (pow2 ((st X + 2)) - 1
   st Z = pow2 (st X + 1) };;
   X := X + 1
   {{ fun st => st Y = (pow2 ((st X + 1)) - 1
   st Z = pow2 (st X) }}
   END
   {{ fun st => (st Y = (pow2 ((st X + 1)) - 1 /\ st Z = pow2 (st X))
   st X = n ) } =>>
   {{ fun st => st Y = pow2 (n+1) - 1 }}.
```

```
Lemma pow2_plus_1 : forall n,
pow2 (n+1) = pow2 n + pow2 n.
Proof. induction n; simpl. reflexivity. omega. Qed.
```

```
Lemma pow2_le1 : forall n, pow2 n >= 1.
Proof. induction n. simpl. constructor. simpl. omega. Qed.
```

```
Theorem dpow2_down_correct : forall n,
dec_correct (dpow2_down n).
Proof.
intro n. verify.
- (* 1 *)
rewrite pow2_plus_1. rewrite <- H0. reflexivity.
- (* 2 *)
rewrite <- plus_n_O.
rewrite <- pow2_plus_1. remember (st X) as n.
replace (pow2 (n + 1) - 1 + pow2 (n + 1))
with (pow2 (n + 1) + pow2 (n + 1) - 1) by omega.
rewrite <- pow2_plus_1.
replace (n + 1 + 1) with (n + 2) by omega.
reflexivity.
- (* 3 *)
rewrite <- plus_n_O. rewrite <- pow2_plus_1.
reflexivity.
- (* 4 *)
replace (st X + 1 + 1) with (st X + 2) by omega.
reflexivity.
Qed.
```

## 进一步练习

## 练习：3 星，高级 (slow_assignment_dec)

在上面的 slow_assignment 练习中，我们看到一种将当前存储在 X 中的数字赋值给变量 Y 的迂回方法：将 Y 设为 0，然后递减 X 直到它达到 0，每步递增 Y。编写这个装饰程序的正式版本并证明其正确性。

```
Example slow_assignment_dec (m : nat) : decorated
(* REPLACE THIS LINE WITH ":= _your_definition_ ." *). Admitted.
Theorem slow_assignment_dec_correct : forall m,
dec_correct (slow_assignment_dec m).
Proof. (* FILL IN HERE *) Admitted.
(* Do not modify the following line: *)
Definition manual_grade_for_check_defn_of_slow_assignment_dec : option (nat*string) := None.
```

## 练习：4 星，高级 (factorial_dec)

回顾我们之前使用过的阶乘函数：

```
Fixpoint real_fact (n : nat) : nat :=
match n with
| O => 1
| S n' => n * (real_fact n')
end.
```

遵循 subtract_slowly_dec 的模式，编写一个实现阶乘函数的装饰程序 factorial_dec，并将其正确性证明为 factorial_dec_correct。

```
(* FILL IN HERE *)
(* Do not modify the following line: *)
Definition manual_grade_for_factorial_dec : option (nat*string) := None.
```

## 练习：4 星，高级，可选 (fib_eqn)

斐波那契函数通常这样编写：

```
Fixpoint fib n :=
  match n with
  | 0 => 1
  | 1 => 1
  | _ => fib (pred n) + fib (pred (pred n))
  end.
```

这无法通过 Coq 的终止检查器，但这里有一个稍微笨拙一些的可以通过的定义：

```
Fixpoint fib n :=
  match n with
  | 0 => 1
  | S n' =>
    match n' with
    | 0 => 1
    | S n'' => fib n' + fib n''
    end
  end.
```

证明 fib 满足以下等式：

```
Lemma fib_eqn : forall n,
  n > 0 ->
  fib n + fib (Init.Nat.pred n) = fib (n + 1).
Proof.
(* FILL IN HERE *) Admitted.
```

## 练习：4 星，高级，可选 (fib)

以下 Imp 程序在终止时将 fib n 的值留在变量 Y 中：

```
X := 1;;
Y := 1;;
Z := 1;;
WHILE ~(X = n + 1) DO
  T := Z;;
  Z := Z + Y;;
  Y := T;;
  X := X + 1
END
```

填写以下 dfib 的定义，并证明它满足此规范：

`{{ True }} dfib {{ Y = fib n }}`

```
Definition T : string := "T".
```

```
Definition dfib (n : nat) : decorated
(* REPLACE THIS LINE WITH ":= _your_definition_ ." *). Admitted.
Theorem dfib_correct : forall n,
dec_correct (dfib n).
(* FILL IN HERE *) Admitted.
```

## 练习：5 星，高级，可选 (improve_dcom)

本节中定义的正式装饰程序旨在尽可能与本章前面定义的非正式程序相似。如果我们放弃这一要求，就可以消除几乎所有注释，只要求显式提供最终后条件和循环不变式。执行此操作——即，定义一个注释尽可能少的 dcom 新版本，并调整导致 verification_correct 定理的其余形式化开发。

```
(* FILL IN HERE *)
```

## 练习：4 星，高级，可选 (implement_dcom)

调整 Logical Foundations 中 ImpParser 章节介绍的 Imp 解析器，以解析装饰命令（可以是我们的，或者更好的是，你在上一个练习中定义的命令）。

```
(* FILL IN HERE *)
```

```
(* Thu Feb 7 20:09:23 EST 2019 *)
```

## HOAREASLOGIC

## 作为逻辑的 Hoare 逻辑

Hoare 逻辑在 Hoare 章节中的表述可以被描述为“模型论的”：每个构造子的证明规则都被呈现为关于程序求值行为的 *定理*，程序正确性（Hoare 三元组的有效性）的证明是通过直接在 Coq 中组合这些定理来构建的。

呈现 Hoare 逻辑的另一种方法是定义一个完全独立的证明系统——一组关于命令、Hoare 三元组等的公理和推理规则——然后说 Hoare 三元组的证明是该逻辑中的有效推导。我们可以通过给出这个新逻辑中 *有效推导* 的归纳定义来做到这一点。

本章为可选章节。阅读之前，你需要先阅读 *Logical Foundations (Software Foundations, 第 1 卷)* 中的 ProofObjects 章节。

```
From PLF Require Import Imp.
From PLF Require Import Hoare.
```

## 定义

```
Inductive hoare_proof : Assertion -> com -> Assertion -> Type :=
  | H_Skip : P,
    hoare_proof P (SKIP) P
  | H_Asgn : Q V a,
    hoare_proof (assn_sub V a Q) (V := a) Q
  | H_Seq : P c Q d R,
    hoare_proof P c Q -> hoare_proof Q d R -> hoare_proof P (c;;d) R
  | H_If : P Q b c1 c2,
    hoare_proof (fun st => P st /\ bassn b st) c1 Q ->
    hoare_proof (fun st => P st /\ ~(bassn b st)) c2 Q ->
    hoare_proof P (TEST b THEN c1 ELSE c2 FI) Q
  | H_While : P b c,
    hoare_proof (fun st => P st /\ bassn b st) c P ->
```



```
hoare_proof P (WHILE b DO c END) (fun st => P st /\ ~(bassn b st))
| H_Consequence : forall (P Q P' Q' : Assertion) (c:com),
hoare_proof P' c Q' ->
(forall st, P st -> P' st) ->
(forall st, Q' st -> Q st) ->
hoare_proof P c Q.
```

我们不需要包含对应于 hoare_consequence_pre 或 hoare_consequence_post 的公理，因为这些可以很容易地从 H_Consequence 证明出来。

```
Lemma H_Consequence_pre : forall (P Q P': Assertion) (c:com),
hoare_proof P' c Q ->
(forall st, P st -> P' st) ->
hoare_proof P c Q.
```

```
Lemma H_Consequence_post : forall (P Q Q' : Assertion) (c:com),
hoare_proof P c Q' ->
(forall st, Q' st -> Q st) ->
hoare_proof P c Q.
```

作为示例，让我们构建一个表示 hoare 三元组推导的证明对象。

```
{{(X=3) [X > X + 2] [X > X + 1]}}
X ::= X + 1 ;; X ::= X + 2
{{X=3}}.
```

我们可以使用 Coq 的策略来帮助构建证明对象。

```
Example sample_proof :
hoare_proof
((fun st:state X = 3) [X > X + 2] [X > X + 1])
(X ::= X + 1 ;; X ::= X + 2)
(fun st:state X = 3).
Proof.
apply H_Seq; apply H_Asgn.
Qed.
(* Print sample_proof.
```

```
====>
H_Seq
((fun st : state => st X = 3) X > X + 2) X > X + 1)
(X ::= X + 1)
((fun st : state => st X = 3) X > X + 2)
(X ::= X + 2)
(fun st : state => st X = 3)
(H_Asgn
(fun st : state => st X = 3) X > X + 2)
X (X + 1))
(H_Asgn
(fun st : state => st X = 3)
X (X + 2))
```

## 属性

### 练习：2 星，标准 (hoare_proof_sound)

证明此类证明对象代表真实的主张。

```
Theorem hoare_proof_sound : forall P c Q,
hoare_proof P c Q -> ({{P}} c {{Q}}).
Proof.
(* FILL IN HERE *) Admitted.
```

我们也可以使用 Coq 的推理设施来证明关于 Hoare 逻辑的元定理。例如，这里是我们在 Hoare 章中看到的两个定理的类比——这次是用 Hoare 逻辑推导的语法（可证明性）来表达，而不是直接用 Hoare 三元组的语义。

第一个定理表明，对于每个 P 和 c，断言 {{P}} c {{True}} 在 Hoare 逻辑中是可证明的。请注意，该证明比 Hoare 中的语义证明更复杂：我们实际上需要对命令 c 的结构进行归纳。

```
Theorem H_Post_True_deriv:
forall c P, hoare_proof P c (fun _ True).
Proof.
intro c.
induction c; intro P.
- (* SKIP *)
apply H_Consequence.
apply H_Skip.
intros. apply H.
(* Proof of True *)
intros. apply I.
- (* ::= *)
eapply H_Consequence_pre.
apply H_Asgn.
intros. apply I.
- (* ; *)
eapply H_Consequence_pre.
apply H_Seq.
apply (IHc1 (fun _ True)).
apply IHc2.
intros. apply I.
- (* TEST *)
apply H_Consequence_pre with (fun _ True).
apply H_If.
apply IHc1.
apply IHc2.
intros. apply I.
- (* WHILE *)
eapply H_Consequence.
apply H_While.
apply IHc.
intros; apply I.
intros; apply I.
Qed.
```

同样，我们可以证明对于任何 c 和 Q，{{False}} c {{Q}} 是可证明的。

```
Lemma False_and_P_imp: forall P Q,
False -> Q.
Proof.
intros P Q [CONTRA HP].
destruct CONTRA.
Qed.
```

```
Tactic Notation "pre_false_helper" constr(CONSTR) :=
apply H_Consequence_pre;
[apply CONSTR | intros ? CONTRA; destruct CONTRA].
```

```
Theorem H_Pre_False_deriv:
forall c Q, hoare_proof (fun _ False) c Q.
Proof.
intros c.
intro Q.
induction c; intro Q.
- (* SKIP *) pre_false_helper H_Skip.
- (* ::= *) pre_false_helper H_Asgn.
- (* ;; *) pre_false_helper H_Seq. apply IHc1. apply IHc2.
- (* TEST *)
apply H_If; apply H_Consequence_pre.
apply IHc1. intro. apply False_and_P_imp.
apply IHc2. intro. apply False_and_P_imp.
- (* WHILE *)
apply H_Consequence_post.
apply H_While.
apply H_Consequence_pre.
apply IHc.
intro. apply False_and_P_imp.
intro. simpl. apply False_and_P_imp.
Qed.
```

作为最后一步，我们可以证明 hoare_proof 公理集足以证明关于（部分）正确性的任何真实事实。更准确地说，我们能够证明的任何语义 Hoare 三元组也可以从这些公理中证明。这样的公理集被称为 _相对完备_。我们的证明受到以下内容的启发：

http://www.ps.uni-saarland.de/courses/sem-ws11/script/Hoare.html

要进行证明，我们需要使用一种称为 _最弱前置条件_ 的技术装置来发明一些中间断言。给定命令 c 和所需的后置条件断言 Q，最弱前置条件 `wp c Q` 是一个断言 P，使得 {{P}} c {{Q}} 成立，并且，对于任何其他断言 P'，如果 {{P'}} c {{Q}} 成立，则 P -> P'。我们可以更直接地定义如下：

```
Definition wp (c:com) (Q:Assertion) : Assertion :=
fun s => forall s', s =[ c ]=> s' -> Q s'.
```

### 练习：1 星，标准 (wp_is_precondition)

```
Lemma wp_is_precondition: forall c Q,
{{wp c Q}} c {{Q}}.
(* FILL IN HERE *) Admitted.
```

### 练习：1 星，标准 (wp_is_weakest)

```
Lemma wp_is_weakest: forall c Q P',
{{P'}} c {{Q}} -> forall st, P' st -> wp c Q st.
(* FILL IN HERE *) Admitted.
```

以下实用引理也将很有用。

```
Lemma bassn_eval_false : forall b st,
~bassn b st -> beval st b = false.
Proof.
intros b st H. unfold bassn in H. destruct (beval st b).
exfalso. apply H. reflexivity.
reflexivity.
Qed.
```

### 练习：5 星，标准 (hoare_proof_complete)

完成定理的证明。

```
Theorem hoare_proof_complete: forall P c Q,
{{P}} c {{Q}} -> hoare_proof P c Q.
Proof.
intros P c. generalize dependent P.
induction c; intros P Q HT.
- (* SKIP *)
eapply H_Consequence.
apply H_Skip.
intros. assumption.
intro st. apply HT. apply E_Skip.
- (* ::= *)
eapply H_Consequence.
apply H_Asgn.
intros st. apply HT. econstructor. reflexivity.
intros; assumption.
- (* ;; *)
apply H_Seq with (wp c2 Q).
apply IHc1.
intros st' st'' E1 H. unfold wp. intros st'' E2.
apply HT. econstructor; assumption. assumption.
apply IHc2. intros st' st'' E1 H. apply H; assumption.
(* FILL IN HERE *) Admitted.
```

最后，我们可能希望我们的公理化 Hoare 逻辑是 *可判定的*；也就是说，存在一个（终止的）算法（*判定过程*），可以确定给定的 Hoare 三元组是否有效（可推导）。但这样的判定过程不存在！

考虑三元组 `{{True}} c {{False}}`。当且仅当 c 不终止时，该三元组有效。因此，任何能够确定任意三元组有效性的算法都可以解决停机问题。

同样，三元组 `{{True}} SKIP {{P}}` 当且仅当 `forall s, P s` 有效时才有效，其中 P 是 Coq 逻辑中的任意断言。但已知该逻辑不存在判定过程。

总体而言，这种公理化的呈现方式更清晰地说明了“在 Hoare 逻辑中给出证明”意味着什么。然而，从实际编写此类证明的角度来看，它并不完全令人满意：它相当冗长。Hoare2 章中关于形式化装饰程序的部分展示了我们可以做得更好。

```
(* Thu Feb 7 20:09:23 EST 2019 *)
```

## SMALLSTEP

### 小步操作语义

```
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Arith.Arith.
From Coq Require Import Arith.EqNat.
From Coq Require Import Init.Nat.
From Coq Require Import omega.Omega.
From Coq Require Import Lists.List.
Import ListNotations.
From PLF Require Import Maps.
From PLF Require Import Imp.
```

迄今我们所见的求值器（针对 aexps、bexps、命令等）均采用“大步”风格制定：它们指定给定表达式如何一次性求值为其最终值（或命令加存储如何求值为最终存储），即“一次性完成”。

这种风格对于许多目的来说简单而自然——确实，推广它的 Gilles Kahn 称其为自然语义。但它有一些做得不好的方面。特别是，它没有给我们提供一种自然的方式来讨论并发编程语言，其中程序的语义——即其行为的本质——不仅仅是哪些输入状态映射到哪些输出状态，还包括其沿途经过的中间状态，因为这些状态也可以被并发执行的代码观察到。

大步风格的另一个缺陷更具技术性，但在许多情况下至关重要。假设我们想要定义 Imp 的一个变体，其中变量可以保存数字或数字列表。在这种扩展语言的语法中，将有可能编写像 2 + nil 这样的奇怪表达式，我们对算术表达式的语义随后需要说明此类表达式的行为。一种可能性是维持每个算术表达式都求值为某个数字的约定，通过选择将列表视为数字的某种方式——例如，指定当列表出现在期望数字的上下文中时应将其解释为 0。但这实际上有点 hack。

更自然的方法是简单地说，像 2+nil 这样的表达式的行为是未定义的——即，它根本不求任何结果。我们可以轻松做到这一点：只需将 aeval 和 beval 制定为 Inductive 命题而不是 Fixpoints，以便将它们作为偏函数而不是全函数。

然而，现在我们遇到了一个严重的缺陷。在这种语言中，命令可能无法映射



从给定的起始状态到任何结束状态，原因有*两种截然不同*：要么是执行进入无限循环，要么是程序在某个时刻尝试执行一个毫无意义的操作，例如将数字加到列表中，以至于没有任何求值规则可以应用。

这两种结果——非终止与陷入错误配置的卡住状态——不应混淆。特别是，我们希望*允许*第一种（允许无限循环的可能性是我们为使用像*while*这样的通用循环构造进行编程的便利所付出的代价），但*防止*第二种（这本身就是错误的），例如通过向语言添加某种形式的*类型检查*。事实上，这将是本课程余下部分的一个主要主题。作为第一步，我们需要一种呈现语义的方法，使我们能够区分非终止和错误的“卡住状态”。

因此，出于许多原因，我们通常希望有一种更细粒度的方式来定义和推理程序行为。这是本章的主题。我们的目标是用“小步”关系替换“大步”`eval`关系，该关系指定对于给定程序，计算的“原子步骤”是如何执行的。

## 一个玩具语言

为了节省讨论的篇幅，让我们回到一个极其简单的语言，它只包含常量和加法。（我们使用单个字母——`C`和`P`（分别代表Constant和Plus）——作为构造函数名称，以简洁。）在本章末尾，我们将看到如何将相同的技术应用于完整的Imp语言。

```coq
Inductive tm : Type :=
  | C : nat -> tm (* Constant *)
  | P : tm -> tm -> tm. (* Plus *)
```

这是该语言的一个标准求值器，采用我们迄今一直使用的大步风格编写。

```coq
Fixpoint evalF (t : tm) : nat :=
  match t with
  | C n => n
  | P a1 a2 => evalF a1 + evalF a2
  end.
```

这是同一个求值器，采用完全相同的风格编写，但表述为归纳定义的关系。我们使用符号`t ==> n`表示“t求值为n。”

```
----------------------- (E_Const)
C n ==> n

t1 ==> n1   t2 ==> n2
----------------------- (E_Plus)
P t1 t2 ==> n1 + n2
```

```coq
Reserved Notation "t '==>' n" (at level 50, left associativity).
Inductive eval : tm -> nat -> Prop :=
| E_Const : ∀ n,
  C n ==> n
| E_Plus : ∀ t1 t2 n1 n2,
  t1 ==> n1 ->
  t2 ==> n2 ->
  P t1 t2 ==> (n1 + n2)
where "t '==>' n" := (eval t n).
Module SimpleArith1.
```

现在，这是相应的*小步*求值关系。

```
P (C n1) (C n2) --> C (n1 + n2)   (ST_PlusConstConst)
         t1 --> t1'
----------------------------------- (ST_Plus1)
P t1 t2 --> P t1' t2

         t2 --> t2'
----------------------------------- (ST_Plus2)
P (C n1) t2 --> P (C n1) t2'
```

```coq
Reserved Notation "t '-->' t'" (at level 40).
Inductive step : tm -> tm -> Prop :=
| ST_PlusConstConst : ∀ n1 n2,
  P (C n1) (C n2) --> C (n1 + n2)
| ST_Plus1 : ∀ t1 t1' t2,
  t1 --> t1' ->
  P t1 t2 --> P t1' t2
| ST_Plus2 : ∀ n1 t2 t2',
  t2 --> t2' ->
  P (C n1) t2 --> P (C n1) t2'
where "t '-->' t'" := (step t t').
```

需要注意：

- 我们只定义一个归约步骤，其中一个P节点被替换为其值。
- 每一步都会找到*最左侧*准备就绪的P节点（其两个操作数都是常量）并原地重写它。第一条规则说明如何重写P节点本身；另外两条规则说明如何找到它。
- 仅仅是一个常量的项无法进行一步。

让我们暂停一下，检查几个使用*步*关系进行推理的示例...

如果t1可以步进到t1'，那么P t1 t2步进到P t1' t2：

```coq
Example test_step_1 :
  P
  (P (C 0) (C 3))
  (P (C 2) (C 4))
-->
  P
  (C (0 + 3))
  (P (C 2) (C 4)).
```

## 练习：1 星，标准 (test_step_2)

求和的右侧只有在左侧完成后才能步进：如果t2可以步进到t2'，那么P (C n) t2步进到P (C n) t2'：

```coq
Example test_step_2 :
  P
  (C 0)
  (P
    (C 2)
    (P (C 0) (C 3))))
-->
  P
  (C 0)
  (P
    (C 2)
    (C (0 + 3))).
```

```coq
Proof.
(* FILL IN HERE *) Admitted.
```

End SimpleArith1.

## 关系

我们将使用几种不同的单步关系，因此稍微概括一下，并陈述一些关于一般关系的定义和定理是有帮助的。（可选章节Rel.v更详细地阐述了这些想法；如果这里的处理过于密集，可能会有用。）

集合X上的二元关系是一组由X的两个元素参数化的命题——即关于X元素对的命题。

```coq
Definition relation (X : Type) := X -> X -> Prop.
```

本章中这类关系的主要示例将是单步归纳关系-->,及其多步变体-->*（如下定义），但还有许多其他示例——例如，数字上的“等于”、“小于”、“小于或等于”和“是……的平方”关系，以及列表和字符串上的“前缀”关系。

-->关系的一个简单属性是，与Imp的大步求值关系一样，它是确定性的。

### 定理：对于每个t，最多只有一个t'使得t步进到t'（t --> t'可证明）。

证明草图：我们通过对step x y1的推导进行归纳来证明，如果x步进到y1和y2，那么y1和y2相等。需要考虑几种情况，取决于此推导中使用的最后一条规则以及给定的step x y2推导中的最后一条规则。

- 如果两者都是ST_PlusConstConst，结果立即成立。
- 两个推导都以ST_Plus1或ST_Plus2结束的情况，由归纳假设得出。
- 不可能一个是ST_PlusConstConst而另一个是ST_Plus1或ST_Plus2，因为这将意味着x的形式为P t1 t2，其中t1和t2都是常量（根据ST_PlusConstConst），并且t1或t2之一具有形式P _。
- 同样，不可能一个是ST_Plus1而另一个是ST_Plus2，因为这将意味着x的形式为P t1 t2，其中t1同时具有形式P t11 t12和形式C n。

正式地：

```coq
Definition deterministic {X : Type} (R : relation X) :=
  ∀ x y1 y2 : X, R x y1 → R x y2 → y1 = y2.

Module SimpleArith2.
Import SimpleArith1.

Theorem step_deterministic:
   deterministic step.

End SimpleArith2.
```

此证明中有些烦人的重复。每次使用inversion Hy都会产生三个子案例，其中只有一个是相关的（即与Hy上的归纳当前情况匹配的那个）。其他两个子案例需要通过在假设中找到矛盾并对其进行inversion来驳回。

在这种情况下，以下名为solve_by_inverts的自定义策略可能会有所帮助。如果可以通过对某个假设进行inversion来解决目标，它将解决目标；否则，它会失败。

```coq
Ltac solve_by_inverts n :=
  match goal with
  | [ H : ?T |- _ ] =>
    match type of T with
    | Prop =>
      solve [ inversion H; match n with S (S ?n') => subst; solve_by_inverts (S n') end ]
    end
  end.
```

它的工作原理细节目前不重要，但它说明了Coq的Ltac语言用于以编程方式定义特殊用途策略的强大功能。它在当前证明状态中查找一个类型为Prop（第二个匹配）的假设H（第一个匹配），使得对H执行inversion（如果其参数n大于一，则随后递归调用同一策略）完全解决当前目标。如果不存在这样的假设，它会失败。

我们通常希望以参数1调用solve_by_inverts（特别是因为较大的参数可能导致非常慢的证明检查），因此我们将solve_by_invert定义为此情况的简写。

```coq
Ltac solve_by_invert :=
  solve_by_inverts 1.
```

让我们看看如何使用此策略简化前一个定理的证明...

```coq
Module SimpleArith3.
Import SimpleArith1.

Theorem step_deterministic_alt: deterministic step.
Proof.
intros x y1 y2 Hy1 Hy2.
generalize dependent y2.
induction Hy1; intros y2 Hy2;
  inversion Hy2; subst; try solve_by_invert.
- (* ST_PlusConstConst *) reflexivity.
- (* ST_Plus1 *)
  apply IHHy1 in H2. rewrite H2. reflexivity.
- (* ST_Plus2 *)
  apply IHHy1 in H2. rewrite H2. reflexivity.
Qed.

End SimpleArith3.
```

## 值

接下来，用“值”的术语稍微重新表述单步归纳的定义将很有用。

将-->关系视为定义抽象机器可能很有用：

- 任何时刻，机器的状态都是一个项。
- 机器的一步是计算的一个原子单位——这里，是单个“加”操作。
- 机器的停机状态是不再有计算要执行的状态。

然后我们可以按以下方式执行项t：

- 将t作为机器的起始状态。
- 反复使用-->关系，找到一系列机器状态，从t开始，每个状态步进到下一个。
- 当无法再进行归约时，将机器的最终状态作为结果“读出”


的执行。

直观地，很明显机器的最终状态总是形如 C n 的项，其中 n 为某个数。我们称这样的项为 *值*。

```
Inductive value : tm -> Prop :=
  | v_const : forall n, value (C n).
```

引入值的概念后，我们可以在 --> 关系的定义中使用它，以一种稍微更优雅的方式编写 ST_Plus2 规则：

![](img/db308fc389ea4d8f8d0e3de086ebe28b_126_0.png)

![](img/db308fc389ea4d8f8d0e3de086ebe28b_126_1.png)

![](img/db308fc389ea4d8f8d0e3de086ebe28b_126_2.png)

同样，这里的变量名承载着重要信息：按照惯例，v1 仅取值于值，而 t1 和 t2 取值于任意项。（鉴于此惯例，显式的值假设可以说是多余的。我们暂时保留它，以便非正式规则与 Coq 版本的规则保持紧密对应，但稍后我们将在非正式规则中省略它，以求简洁。）

以下是正式规则：

```
Reserved Notation "t '-->' t'" (at level 40).

Inductive step : tm -> tm -> Prop :=
  | ST_PlusConstConst : forall n1 n2,
      P (C n1) (C n2) --> C (n1 + n2)
  | ST_Plus1 : forall t1 t1' t2,
      t1 --> t1' ->
      P t1 t2 --> P t1' t2
  | ST_Plus2 : forall v1 t2 t2',
      value v1 ->  (* <--- n.b. *)
      t2 --> t2' ->
      P v1 t2 --> P v1 t2'

where "t '-->' t'" := (step t t').
```

## 练习：3 星，标准，推荐 (redo_determinism)

作为对这一更改的合理性检查，让我们重新验证确定性。这里有一个非正式证明：

证明草图：我们必须证明，如果 x 可以一步推导到 y1 和 y2，那么 y1 和 y2 相等。

考虑 step x y1 和 step x y2 推导中使用的最终规则。

- 如果两者都是 ST_PlusConstConst，结果立即成立。
- 不可能出现一种是 ST_PlusConstConst 而另一种是 ST_Plus1 或 ST_Plus2 的情况，因为这将意味着 x 具有 P t1 t2 的形式，其中 t1 和 t2 都是常数（根据 ST_PlusConstConst），并且 t1 或 t2 之一具有 P _ 的形式。
- 同样，不可能出现一种是 ST_Plus1 而另一种是 ST_Plus2 的情况，因为这将意味着 x 具有 P t1 t2 的形式，其中 t1 既具有 P t11 t12 的形式又是一个值（因此 x 具有 C n 的形式）。
- 当两个推导都以 ST_Plus1 或 ST_Plus2 结尾的情况，由归纳假设得出。

此证明的大部分与上面的证明相同。但为了从练习中获得最大收益，你应该尝试从头编写你的正式版本，只有在卡住时才使用之前的版本。

```
Theorem step_deterministic :
deterministic step.
Proof.
(* FILL IN HERE *) Admitted.
```

## 强进展与范式

我们玩具语言的单步归约定义相当简单，但对于更大的语言，很容易遗漏一条规则，从而意外创造出一种情况：某个项无法进行一步归约，尽管它尚未完全归约为一个值。下面的定理表明，我们实际上并没有犯这样的错误。

> 定理（强进展）：如果 t 是一个项，那么要么 t 是一个值，要么存在一个项 t'，使得 t --> t'。

证明：对 t 进行归纳。

- 假设 t = C n。那么 t 是一个值。
- 假设 t = P t1 t2，其中（根据归纳假设）t1 要么是一个值，要么可以步进到某个 t1'，且 t2 要么是一个值，要么可以步进到某个 t2'。我们必须证明 P t1 t2 要么是一个值，要么步进到某个 t'。
  - 如果 t1 和 t2 都是值，那么 t 可以步进，根据 ST_PlusConstConst。
  - 如果 t1 是一个值且 t2 可以步进，那么 t 也可以步进，根据 ST_Plus2。
  - 如果 t1 可以步进，那么 t 也可以步进，根据 ST_Plus1。

或者，正式地：

```
Theorem strong_progress : forall t,
  value t \/ exists t', t --> t'.
```

这个重要属性被称为 *强进展*，因为每个项要么是一个值，要么可以通过步进到某个其他项来 "取得进展"。（限定词 "强" 将其与我们在后面章节中将看到的一个更精细的版本区分开来，该版本仅称为 *进展*。）

“取得进展”的概念可以扩展，以告诉我们关于值的一些有趣的事情：在这个语言中，值正是那些 *不能* 以这种方式取得进展的项。

为了正式地表述这一观察，让我们先给无法取得进展的项命名。我们将称它们为 *范式*。

```
Definition normal_form {X : Type} (R : relation X) (t : X) : Prop :=
  ~ exists t', R t t'.
```

请注意，此定义指定了在任意集合 X 上的 *任意关系* R 中什么是范式，而不仅仅是我们当前感兴趣的项上的特定单步归约关系。我们将在课程后面重复使用相同的术语来讨论其他关系。

我们可以使用此术语来概括我们在强进展定理中做出的观察：在这个语言中，范式和值实际上是同一回事。

```
Lemma value_is_nf : forall v,
  value v -> normal_form step v.
```

```
Lemma nf_is_value : forall t,
  normal_form step t -> value t.
```

```
Corollary nf_same_as_value : forall t,
  normal_form step t -> value t.
```

## 为什么这很有趣？

因为 *值* 是一个句法概念——它是通过查看项的形式来定义的——而 *范式* 是一个语义概念——它是通过查看项如何步进来定义的。

这些概念应该重合并不明显！

事实上，我们很容易错误地编写定义，使它们 *不* 重合。

## 练习：3 星，标准，可选 (*value_not_same_as_normal_form1*)

例如，我们可能错误地定义 *值*，使其包含一些尚未完成归约的项。（即使你不在 Coq 中完成本练习和后续练习，也要确保你能想到这样的项的示例。）

```
Module Temp1.
```

```
Inductive value : tm -> Prop :=
  | v_const : forall n, value (C n)
  | v_funny : forall n1 n2,
      value (P (C n1) (C n2)). (* <--- *)
```

```
Reserved Notation "t '-->' t'" (at level 40).
```

```
Inductive step : tm -> tm -> Prop :=
  | ST_PlusConstConst : forall n1 n2,
      P (C n1) (C n2) --> C (n1 + n2)
  | ST_Plus1 : forall t1 t1' t2,
      t1 --> t1' ->
      P t1 t2 --> P t1' t2
  | ST_Plus2 : forall v1 t2 t2',
      value v1 ->
      t2 --> t2' ->
      P v1 t2 --> P v1 t2'
```

```
where "t '-->' t'" := (step t t').
```

```
Lemma value_not_same_as_normal_form :
  exists v, value v /\ ~ normal_form step v.
Proof.
  (* FILL IN HERE *) Admitted.
End Temp1.
```

## 练习：2 星，标准，可选 (value_not_same_as_normal_form2)

或者，我们可能错误地定义 step，使其允许被指定为值的项进一步归约。

```
Module Temp2.
```

```
Inductive value : tm -> Prop :=
  | v_const : forall n, value (C n). (* Original definition *)
```

```
Reserved Notation "t '-->' t'" (at level 40).
```

```
Inductive step : tm -> tm -> Prop :=
  | ST_Funny : forall n,
      C n --> P n (C 0) (* <--- NEW *)
  | ST_PlusConstConst : forall n1 n2,
      P (C n1) (C n2) --> C (n1 + n2)
  | ST_Plus1 : forall t1 t1' t2,
      t1 --> t1' ->
      P t1 t2 --> P t1' t2
  | ST_Plus2 : forall v1 t2 t2',
      value v1 ->
      t2 --> t2' ->
      P v1 t2 --> P v1 t2'
```

```
where "t '-->' t'" := (step t t').

Lemma value_not_same_as_normal_form :
  exists v, value v /\ ~ normal_form step v.

End Temp2.
```

## 练习：3 星，标准，可选 (value_not_same_as_normal_form3)

最后，我们可能定义 value 和 step，使得存在某个项不是值，但在 step 关系中无法进行一步归约。这样的项被称为卡住项。在这种情况下，这是由语义中的错误引起的，但我们还将看到，即使在正确的语言定义中，允许某些项卡住也是有意义的。

```
Module Temp3.
```

```
Inductive value : tm -> Prop :=
  | v_const : forall n, value (C n).
```

```
Reserved Notation "t '-->' t'" (at level 40).
```

```
Inductive step : tm -> tm -> Prop :=
  | ST_PlusConstConst : forall n1 n2,
      P (C n1) (C n2) --> C (n1 + n2)
  | ST_Plus1 : forall t1 t1' t2,
      t1 --> t1' ->
      P t1 t2 --> P t1' t2
```

```
where "t '-->' t'" := (step t t').

(Note that ST_Plus2 is missing.)

Lemma value_not_same_as_normal_form :
  exists t, ~ value t /\ normal_form step t.

End Temp3.
```

## 附加练习

```
Module Temp4.
```

这里是另一种非常简单的语言，其项不是仅仅是加法表达式和数字，而是仅仅是布尔值 true 和 false 以及一个条件表达式...

```
Inductive tm : Type :=
| tru : tm
| fls : tm
```




## 练习：1 星，标准 (smallstep_bools)

以下哪些命题是可证明的？（这只是一个思维练习，但如果想要额外的挑战，欢迎在 Coq 中证明你的答案。）

```
| test : tm -> tm -> tm -> tm.
Inductive value : tm -> Prop :=
| v_tru : value tru
| v_fls : value fls.
Reserved Notation "t --> t'" (at level 40).
Inductive step : tm -> tm -> Prop :=
| ST_IfTrue : t1 t2,
    test tru t1 t2 --> t1
| ST_IfFalse : t1 t2,
    test fls t1 t2 --> t2
| ST_If : t1 t1' t2 t3,
    t1 --> t1'
    test t1 t2 t3 --> test t1' t2 t3
where "t --> t'" := (step t t').
```

```
Definition bool_step_prop1 :=
  fls --> fls.
(* FILL IN HERE *)
```

```
Definition bool_step_prop2 :=
  test
    tru
    (test tru tru tru)
    (test fls fls fls)
  --> tru.
(* FILL IN HERE *)
```

```
Definition bool_step_prop3 :=
  test
    (test tru tru tru)
    (test tru tru tru)
    fls
  -->
  test
    tru
    (test tru tru tru)
    fls.
(* FILL IN HERE *)
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_smallstep_bools : option (nat*string) :=
  None.
```

## 练习：3 星，标准，可选 (progress_bool)

正如我们为加法表达式证明了进展定理一样，我们也可以对布尔表达式这样做。

```
Theorem strong_progress : t,
value t   ( t', t --> t').
Proof.
(* FILL IN HERE *) Admitted.
```

## 练习：2 星，标准，可选 (step_deterministic)

```
Theorem step_deterministic :
  deterministic step.
Proof.
(* FILL IN HERE *) Admitted.
```

```
Module Temp5.
```

## 练习：2 星，标准 (smallstep_bool_shortcut)

假设我们想要为布尔表达式的步进关系添加一个“短路”，以便它可以识别条件表达式的 then 分支和 else 分支是否为相同的值（要么是 tru，要么是 fls），并将整个条件表达式在单步中归约为这个值，即使守卫尚未归约为值。例如，我们希望以下命题是可证明的：

```
test
  (test tru tru tru)
fls
fls
-->
fls.
```

为步进关系编写一个额外的子句以实现此效果，并证明 bool_step_prop4。

```
Reserved Notation "t --> t'" (at level 40).
Inductive step : tm -> tm -> Prop :=
  | ST_IfTrue  : t1 t2,
      test tru t1 t2 --> t1
  | ST_IfFalse : t1 t2,
      test fls t1 t2 --> t2
  | ST_If   : t1 t1' t2 t3,
      t1 --> t1',
```

```
test t1 t2 t3 --> test t1' t2 t3
(* FILL IN HERE *)
where "t --> t'" := (step t t').
Definition bool_step_prop4 :=
test
(test tru tru tru)
fls
fls
--> fls.
Example bool_step_prop4holds :
bool_step_prop4.
Proof.
(* FILL IN HERE *) Admitted.
```

## 练习：3 星，标准，可选 (properties_of_altered_step)

可以证明，讲义中步进关系的确定性和强进展定理对于上面给出的 step 定义也成立。在我们添加子句 ST_ShortCircuit 后...

- 步进关系是否仍然确定性？写 yes 或 no，并简要（1 句话）解释你的答案。

可选：在 Coq 中证明你的答案是正确的。

```
(* FILL IN HERE *)
```

- 强进展定理是否成立？写 yes 或 no，并简要（1 句话）解释你的答案。

可选：在 Coq 中证明你的答案是正确的。

```
(* FILL IN HERE *)
```

- 一般来说，如果我们从原始步进关系中移除一个或多个构造子，是否有任何方式会导致强进展失败？写 yes 或 no，并简要（1 句话）解释你的答案。

```
(* FILL IN HERE *)
```

```
End Temp5.
End Temp4.
```

## 多步归约

到目前为止，我们一直在使用单步归约关系 -->，它形式化了执行程序的抽象机器的单个步骤。

我们可以使用同一台机器将程序归约到完成——以找出它们产生的最终结果。这可以形式化如下：

- 首先，我们定义一个多步归约关系 -->*，如果 t 可以通过任意数量（包括零个）单步归约到达 t'，则它将项 t 和 t' 相关联。

- 然后，我们将项 t 的“结果”定义为 t 通过多步归约可以到达的范式。

由于我们将多次重用多步归约的概念，让我们费一点事，将其泛化地定义。

给定一个关系 R（就当前目的而言，它将是 -->），我们定义一个关系 multi R，称为 R 的多步闭包，如下所示。

```
Inductive multi {X : Type} (R : relation X) : relation X :=
  | multi_refl : (x : X), multi R x x
  | multi_step : (x y z : X),
      R x y ->
      multi R y z ->
      multi R x z.
```

(在《逻辑基础》的 Rel 章节和 Coq 标准库中，这个关系被称为 clos_refl_trans_n。我们在这里给它一个更短的名称，以提高可读性。)

这个定义的效果是，multi R 将两个元素 x 和 y 相关联，如果

- x = y，或者

- R x y，或者

- 存在某个非空序列 z1, z2, ..., zn，使得

```
R x z1
R z1 z2
...
R zn y.
```

因此，如果 R 描述单步计算，那么 z1 ... zn 就是 x 和 y 之间的中间计算步骤序列。

我们将 -->* 写作项上的多步关系。

```
Notation "t -->* t' " := (multi step t t') (at level 40).
```

关系 multi R 有几个关键属性。

首先，它显然是自反的（即，x, multi R x x）。在 -->*（即 multi step）关系的情况下，直觉是一个项可以通过执行零步来执行到自身。

其次，它包含 R——也就是说，单步执行是多步执行的一种特例。（正是这一事实证明了术语“R 的多步闭包”中“闭包”一词的合理性。）

```
Theorem multi_R : (X : Type) (R : relation X) (x y : X),
R x y -> (multi R) x y.
```

第三，multi R 是传递的。

```
Theorem multi_trans :
(X : Type) (R : relation X) (x y z : X),
multi R x y ->
multi R y z ->
multi R x z.
```

特别是，对于项上的多步关系，如果 t1 -->* t2 且 t2 -->* t3，则 t1 -->* t3。

## 示例

以下是多步关系的一个具体实例：

```
Lemma test_multistep_1:
P
(P (C 0) (C 3))
(P (C 2) (C 4))
-->*
C ((0 + 3) + (2 + 4)).
```

以下是证明同一事实的另一种证明，它使用 eapply 来避免显式构造所有中间项。

```
Lemma test_multistep_1':
P
(P (C 0) (C 3))
(P (C 2) (C 4))
-->*
C ((0 + 3) + (2 + 4)).
Proof.
apply multi_step. { apply ST_Plus1. apply ST_PlusConstConst. }
apply multi_step. { apply ST_Plus2. apply v_const.
apply ST_PlusConstConst. }
apply multi_step. { apply ST_PlusConstConst. }
apply multi_refl.
Qed.
```

## 练习：1 星，标准，可选 (test_multistep_2)

```
Lemma test_multistep_2:
C 3 -->* C 3.
Proof.
(* FILL IN HERE *) Admitted.
```

## 练习：1 星，标准，可选 (test_multistep_3)

```
Lemma test_multistep_3:
  P (C 0) (C 3)
-->*
  P (C 0) (C 3).
Proof.
(* FILL IN HERE *) Admitted.
```

## 练习：2 星，标准 (test_multistep_4)

```
Lemma test_multistep_4:
  P
  (C 0)
  ((P (C 2)
  (P (C 0) (C 3))))
-->*
  P
  (C 0)
  (C (2 + (0 + 3))).
Proof.
(* FILL IN HERE *) Admitted.
```

## 再论范式

如果 t 在零步或多步中归约到 t'，且 t' 是一个范式，我们说“t' 是 t 的一个范式。”

```
Definition step_normal_form := normal_form step.
Definition normal_form_of (t t' : tm) :=
  (t -->* t' step_normal_form t').
```

我们已经看到，对于我们的语言，单步归约是确定性的——也就是说，给定的项最多只能以一种方式进行单步归约。由此可知，如果 t 可以到达一个范式，那么这个范式是唯一的。换句话说，我们实际上可以将 normal_form t t' 读作“t' 是 t 的范式。”

## 练习：3 星，标准，可选 (normal_forms_unique)

```
Theorem normal_forms_unique:
  deterministic normal_form_of.
Proof.
(* We recommend using this initial setup as-is! *)
unfold deterministic. unfold normal_form_of.
intros x Y1 Y2 P1 P2.
inversion P1 as [P11 P12]; clear P1.
```



```
inversion P2 as [P21 P22]; clear P2.
generalize dependent y2.
(* FILL IN HERE *) Admitted.
```

确实，对于这种语言（虽然并非所有语言都是如此），任何术语 t 的归约最终都会达到一个范式——即，normal_form_of 是一个全函数。形式上，我们说步关系是归一化的。

```
Definition normalizing {X : Type} (R : relation X) :=
  forall t t',
  (multi R) t t' -> normal_form R t'.
```

要证明 step 是归一化的，我们需要几个引理。

首先，我们观察到，如果 t 经过多步归约到 t'，那么当 t 作为 P 节点的左子节点出现时，t 内部的相同归约步骤序列也是可能的；同样，当 t 作为左子节点是值的 P 节点的右子节点出现时也是如此。

```
Lemma multistep_congr_1 : forall t1 t1' t2,
  t1 -->* t1' ->
  P t1 t2 -->* P t1' t2.
```

### 练习：2 星，标准 (multistep_congr_2)

```
Lemma multistep_congr_2 : forall t1 t2 t2',
  value t1 ->
  t2 -->* t2' ->
  P t1 t2 -->* P t1 t2'.
Proof.
(* FILL IN HERE *) Admitted.
```

有了这些引理，主证明是一个直接的归纳。

定理：step 函数是归一化的——即，对于每个 t，都存在某个 t'，使得 t 归约到 t' 且 t' 是一个范式。

证明草图：对术语进行归纳。需要考虑两种情况：

- t = C n（某个 n）。这里 t 不进行步归约，且 t' = t。我们可以通过自反性推导左侧，并通过观察（a）值是范式（由 nf_same_as_value 得出）和（b）t 是值（由 v_const 得出）来推导右侧。
- t = P t1 t2（某些 t1 和 t2）。根据归纳假设，t1 和 t2 分别有范式 t1' 和 t2'。回顾范式是值（由 nf_same_as_value 得出）；我们知道 t1' = C n1 且 t2' = C n2（某些 n1 和 n2）。我们可以使用 multi_congr_1 和 multi_congr_2 合并 t1 和 t2 的 -->* 推导，来证明 P t1 t2 经过多步归约到 C (n1 + n2)。

很明显，我们选择的 t' = C (n1 + n2) 是一个值，进而也是一个范式。

```
Theorem step_normalizing :
  normalizing step.
```

## 大步语义与小步语义的等价性

我们以两种不同的方式（大步和小步）定义了我们的小型编程语言的运行语义，询问这些定义是否实际上定义了同一件事是有意义的！它们确实如此，尽管要证明这一点需要一些工作。细节留作练习。

### 练习：3 星，标准 (eval__multistep)

```
Theorem eval__multistep : forall t n,
  t ==> n -> t -->* C n.
```

证明的关键思想可以在下图中看到：

```
P t1 t2 --> (by ST_Plus1)
P t1' t2 --> (by ST_Plus1)
P t1'' t2 --> (by ST_Plus1)
...
P (C n1) t2 --> (by ST_Plus2)
P (C n1) t2' --> (by ST_Plus2)
P (C n1) t2'' --> (by ST_Plus2)
...
P (C n1) (C n2) --> (by ST_PlusConstConst)
C (n1 + n2)
```

也就是说，形式为 P t1 t2 的术语的多步归约分为三个阶段：

- 首先，我们使用 ST_Plus1 若干次将 t1 归约到一个范式，该范式必须（由 nf_same_as_value）是某个 n1 的形式 C n1。
- 接下来，我们使用 ST_Plus2 若干次将 t2 归约到一个范式，该范式必须再次是某个 n2 的形式 C n2。
- 最后，我们使用 ST_PlusConstConst 一次将 P (C n1) (C n2) 归约到 C (n1 + n2)。

为了形式化这一直觉，你需要使用上面的同构引理（你可能想现在回顾一下，以便能识别何时有用），以及 -->* 的一些基本性质：它是自反的、传递的，并且包含 -->。

```
Proof .
  (* FILL IN HERE *) Admitted.
```

### 练习：3 星，高级 (eval__multistep_inf)

编写 eval__multistep 证明的详细非正式版本。

```
(* FILL IN HERE *)
```

```
(* Do not modify the following line: *)
```

```
Definition manual_grade_for_eval__multistep_inf : option (nat*string)
:= None.
```

对于另一个方向，我们需要一个引理，它建立了单步归约与大步求值之间的关系。

### 练习：3 星，标准 (step__eval)

```
Lemma step__eval : forall t t' n,
  t --> t' ->
  t' ==> n ->
  t ==> n.
```

```
Proof.
intros t t' n Hs. generalize dependent n.
(* FILL IN HERE *) Admitted.
```

一旦表述正确，小步归约蕴含大步求值这一事实就很容易证明了。

证明通过对假设 normal_form_of t t' 中隐藏的多步归约序列进行归纳来进行。

在开始证明之前，请确保你理解该陈述。

### 练习：3 星，标准 (multistep__eval)

```
Theorem multistep__eval : forall t t',
  normal_form_of t t' -> exists n, t' = C n /\ t ==> n.
```

```
Proof.
(* FILL IN HERE *) Admitted.
```

## 附加练习

### 练习：3 星，标准，可选 (interp__tm)

请记住，我们还将术语的大步求值定义为一个函数 evalF。证明它与现有语义等价。（提示：我们刚刚证明了 eval 和 multistep 是等价的，因此从逻辑上讲，选择哪个都无关紧要。其中一个会比另一个更容易，不过！）

```
Theorem evalF_eval : forall t n,
  evalF t = n <-> t ==> n.
Proof.
(* FILL IN HERE *) Admitted.
```

### 练习：4 星，标准 (combined_properties)

我们之前分别考虑了算术表达式和条件表达式。本练习探讨两者如何交互。

```
Module Combined.

Inductive tm : Type :=
  | C : nat -> tm
  | P : tm -> tm -> tm
  | tru : tm
  | fls : tm
  | test : tm -> tm -> tm.

Inductive value : tm -> Prop :=
  | v_const : forall n, value (C n)
  | v_tru : value tru
  | v_fls : value fls.

Reserved Notation "t '-->' t'" (at level 40).

Inductive step : tm -> tm -> Prop :=
  | ST_PlusConstConst : forall n1 n2,
      P (C n1) (C n2) --> C (n1 + n2)
  | ST_Plus1 : forall t1 t1' t2,
      t1 --> t1' ->
      P t1 t2 --> P t1' t2
  | ST_Plus2 : forall v1 t2 t2',
      value v1 ->
      t2 --> t2' ->
      P v1 t2 --> P v1 t2'
  | ST_IfTrue : forall t1 t2,
      test true t1 t2 --> t1
  | ST_IfFalse : forall t1 t2,
      test fls t1 t2 --> t2
  | ST_If : forall t1 t1' t2 t3,
      t1 --> t1' ->
      test t1 t2 t3 --> test t1' t2 t3

where "t '-->' t'" := (step t t').
```

此前，我们分别对加法表达式和条件表达式证明了……

- 步关系是确定的，以及
- 一个强进展引理，指出每个术语要么是值，要么可以进行一步。

为组合语言正式证明或反驳这两个属性。（也就是说，陈述一个定理，说明该属性成立或不成立，并证明你的定理。）

```
(* FILL IN HERE *)
```

End Combined.

```
(* Do not modify the following line: *)
```

```
Definition manual_grade_for_combined_properties : option (nat*string)
:= None.
```

## 小步 Imp

现在来看一个更严肃的例子：Imp 运行语义的小步版本。

算术表达式和布尔表达式的小步归约关系是我们迄今为止所使用的小型语言的直接扩展。为了使它们更易读，我们为算术和布尔步关系引入了符号表示 -->a 和 -->b。

```
Inductive aval : aexp -> Prop :=
| av_num : forall n, aval (ANum n).
```

我们实际上不打算费心定义布尔值，因为它们在下面的 -->b 定义中不需要（为什么？），不过如果我们的语言稍大一些，可能会需要（为什么？）。

```
Reserved Notation "t '/' st '-->a' t' "
(at level 40, st at level 39).
```

```
Inductive astep : state -> aexp -> aexp -> Prop :=
| AS_Id : forall st i,
  AId i / st -->a ANum (st i)
| AS_Plus1 : forall st a1 a1' a2,
  a1 / st -->a a1' ->
  (APlus a1 a2) / st -->a (APlus a1' a2)
| AS_Plus2 : forall st v1 a2 a2',
  aval v1 ->
  a2 / st -->a a2' ->
  (APlus v1 a2) / st -->a (APlus v1 a2')
| AS_Plus : forall st n1 n2,
  APlus (ANum n1) (ANum n2) / st -->a ANum (n1 + n2)
| AMinus1 : forall st a1 a2,
  a1 / st -->a a1' ->
  (AMinus a1 a2) / st -->a (AMinus a1' a2)
| AMinus2 : forall st v1 a2 a2',
  aval v1 ->
  a2 / st -->a a2' ->
  (AMinus v1 a2) / st -->a (AMinus v1 a2')
```





```
| AS_Minus : st n1 n2,
  (AMinus (ANum n1) (ANum n2)) / st -->a (ANum (minus n1 n2))
| AS_Mult : st a1 a1' a2,
  a1 / st -->a a1' ->
  (AMult a1 a2) / st -->a (AMult a1' a2)
| AS_Mult2 : st v1 a2 a2',
  aval v1 ->
  a2 / st -->a a2' ->
  (AMult v1 a2) / st -->a (AMult v1 a2')
| AS_Mult : st n1 n2,
  (AMult (ANum n1) (ANum n2)) / st -->a (ANum (mult n1 n2))

where "t '/' st '-->a' t'" := (astep st t t').

Reserved Notation "t '/' st '-->b' t'"
  (at level 40, st at level 39).

Inductive bstep : state -> bexp -> bexp -> Prop :=
| BS_Eq1 : st a1 a1' a2,
  a1 / st -->a a1' ->
  (BEq a1 a2) / st -->b (BEq a1' a2)
| BS_Eq2 : st v1 a2 a2',
  aval v1 ->
  a2 / st -->a a2' ->
  (BEq v1 a2) / st -->b (BEq v1 a2')
| BS_Eq : st n1 n2,
  (BEq (ANum n1) (ANum n2)) / st -->b
  (if (n1 =? n2) then BTrue else BFalse)
| BS_LtEq1 : st a1 a1' a2,
  a1 / st -->a a1' ->
  (BLe a1 a2) / st -->b (BLe a1' a2)
| BS_LtEq2 : st v1 a2 a2',
  aval v1 ->
  a2 / st -->a a2' ->
  (BLe v1 a2) / st -->b (BLe v1 a2')
| BS_LtEq : st n1 n2,
  (BLe (ANum n1) (ANum n2)) / st -->b
  (if (n1 <=? n2) then BTrue else BFalse)
| BS_NotStep : st b1 b1',
  b1 / st -->b b1' ->
  (BNot b1) / st -->b (BNot b1')
| BS_NotTrue : st,
  (BNot BTrue) / st -->b BFalse
| BS_NotFalse : st,
  (BNot BFalse) / st -->b BTrue
| BS_AndTrueStep : st b2 b2',
  b2 / st -->b b2' ->
  (BAnd BTrue b2) / st -->b (BAnd BTrue b2')
| BS_AndStep : st b1 b1' b2,
  b1 / st -->b b1' ->
  (BAnd b1 b2) / st -->b (BAnd b1' b2)
| BS_AndTrueTrue : st,
  (BAnd BTrue BTrue) / st -->b BTrue
| BS_AndTrueFalse : st,
  (BAnd BTrue BFalse) / st -->b BFalse
| BS_AndFalse : st b2,
  (BAnd BFalse b2) / st -->b BFalse
```

where " t '/' st '-->'b' t' " := (bstep st t t').

命令的语义是有趣的部分。我们需要两个小技巧来使其工作：

- 我们将 SKIP 用作“命令值”——即，已达到正规形式的命令。
  - 赋值命令归约为 SKIP（以及一个更新后的状态）。
  - 顺序命令会等待其左侧子命令归约为 SKIP，然后丢弃它，以便继续与右侧子命令进行归约。
- 我们通过将 WHILE 命令转换为一个条件命令，后跟相同的 WHILE 来归约它。

（实现后一种技巧效果的其他方法也有，但它们都共享一个特点：在归约循环体的单个副本时，原始 WHILE 命令需要被保存在某个地方。）

```
Reserved Notation " t '/' st '-->' t' '/' st "
(at level 40, st at level 39, t' at level 39).
```

```
Open Scope imp_scope.
Inductive cstep_scope : (com * state) -> (com * state) -> Prop :=
| CS_AssStep : st i a a',
    a / st -->a a' ->
    (i ::= a) / st --> (i ::= a') / st
| CS_Ass : st i n,
    (i ::= (ANum n)) / st --> SKIP / (i !-> n ; st)
| CS_SeqStep : st c1 c1' st' c2,
    c1 / st --> c1' / st' ->
    (c1 ;; c2) / st --> (c1' ;; c2) / st'
| CS_SeqFinish : st c2,
    (SKIP ;; c2) / st --> c2 / st
| CS_IfStep : st b b' c1 c2,
    b / st -->b b' ->
    TEST b THEN c1 ELSE c2 FI / st -->
    (TEST b' THEN c1 ELSE c2 FI) / st
| CS_IfTrue : st c1 c2,
    TEST BTrue THEN c1 ELSE c2 FI / st --> c1 / st
| CS_IfFalse : st c1 c2,
  TEST BFalse THEN c1 ELSE c2 FI / st --> c2 / st
| CS_While : st b c1,
  WHILE b DO c1 END / st
  -->
  (TEST b THEN c1;; WHILE b DO c1 END ELSE SKIP FI) / st
where "t '/' st '-->' t' '/' st" := (cstep (t,st) (t',st')).
Close Scope imp_scope.
```

## 并发 Imp

最后，为了展示这种定义风格的威力，让我们用一种新的命令形式来丰富 Imp，该命令并行运行两个子命令，并在两者都终止时终止。为了反映调度的不可预测性，子命令的操作可以以任何顺序交错，但它们共享相同的内存，并可以通过读写相同的变量进行通信。

Module CImp.

```
Inductive com : Type :=
  | CSkip : com
  | CAss : string → aexp → com
  | CSeq : com → com → com
  | CIf : bexp → com → com → com
  | While : bexp → com → com
  | CPar : com → com → com. (* <--- NEW *)
```

```
Notation "SKIP" :=
  CSkip.
Notation "x '::=' a" :=
  (CAss x a) (at level 60).
Notation "c1 ;; c2" :=
  (CSeq c1 c2) (at level 80, right associativity).
Notation "WHILE b 'DO' c 'END'" :=
  (While b c) (at level 80, right associativity).
Notation "TEST b 'THEN' c1 'ELSE' c2 'FI'" :=
  (CIf b c1 c2) (at level 80, right associativity).
Notation "PAR c1 'WITH' c2 'END'" :=
  (CPar c1 c2) (at level 80, right associativity).
```

```
Inductive cstep : (com * state) → (com * state) → Prop :=
  (* Old part *)
  | CS_AssStep : st i a a',
      a / st -->a a' ->
      (i ::= a) / st --> (i ::= a') / st
  | CS_Ass :
      st i n,
      (i ::= (ANum n)) / st --> SKIP / (i !-> n ; st)
  | CS_SeqStep : st c1 c1' st' c2,
      c1 / st --> c1' / st' ->
      (c1 ;; c2) / st --> (c1' ;; c2) / st'
  | CS_SeqFinish : st c2,
      (SKIP ;; c2) / st --> c2 / st
  | CS_IfStep : st b b' c1 c2,
      b / st -->b b' ->
      (TEST b THEN c1 ELSE c2 FI) / st -->
      (TEST b' THEN c1 ELSE c2 FI) / st
  | CS_IfTrue : st c1 c2,
      (TEST BTrue THEN c1 ELSE c2 FI) / st --> c1 / st
  | CS_IfFalse : st c1 c2,
      (TEST BFalse THEN c1 ELSE c2 FI) / st --> c2 / st
  | CS_While : st b c1,
      (WHILE b DO c1 END) / st -->
      (TEST b THEN (c1;; (WHILE b DO c1 END)) ELSE SKIP FI) / st
  (* New part: *)
  | CS_Par1 : st c1 c1' c2 st',
      c1 / st --> c1' / st' ->
      (PAR c1 WITH c2 END) / st --> (PAR c1' WITH c2 END) / st'
  | CS_Par2 : st c1 c2 c2' st',
      c2 / st --> c2' / st' ->
      (PAR c1 WITH c2 END) / st --> (PAR c1 WITH c2' END) / st'
  | CS_ParDone : st,
      (PAR SKIP WITH SKIP END) / st --> SKIP / st
```

```
where "t '/' st '-->' t' '/' st" := (cstep (t,st) (t',st')).
```

```
Definition cmultistep := multi cstep.
```

```
Notation "t '/' st '-->' t' '/' st" :=
  (mult cstep (t,st) (t',st')).
(at level 40, st at level 39, t' at level 39).
```

该语言（许多）有趣的属性之一是，以下程序可以在变量 X 设置为任意值时终止。

```
Definition par_loop : com :=
PAR Y := 1
WITH
WHILE Y = 0 DO
X ::= X + 1
END
END.
```

特别是，它可以在 X 设置为 0 时终止：

```
Example par_loop_example_0:
  st',
  par_loop / empty_st -->* SKIP / st'
  st' X = 0.
```

它也可以在 X 设置为 2 时终止：

```
Example par_loop_example_2:
  st',
  par_loop / empty_st -->* SKIP / st'
  st' X = 2.
```

更一般地说……

## 练习：3 星，标准，可选 (par_body_n__Sn)

```
Lemma par_body_n__Sn : n st,
  st X = n /\ st Y = 0 ->
  par_loop / st -->* par_loop / (X !-> S n ; st).
Proof.
  (* FILL IN HERE *) Admitted.
```

## 练习：3 星，标准，可选 (par_body_n)

```
Lemma par_body_n : n st,
  st X = 0 /\ st Y = 0 ->
  st',
  par_loop / st -->* par_loop / st' /\ st' X = n /\ st' Y = 0.
Proof.
  (* FILL IN HERE *) Admitted.
```

……上述循环可以退出，X 可以有任何值。

```
Theorem par_loop_any_X:
  n, st',
  par_loop / empty_st -->* SKIP / st'
  st' X = n.
```

End CImp.

## 小步栈机

我们的最后一个例子是 Logical Foundations 的 Imp 章节中栈机示例的小步语义。

```
Definition stack := list nat.
Definition prog := list sinstr.
Inductive stack_step : state -> prog * stack -> prog * stack -> Prop :=
  | SS_Push : st stk n p',
      stack_step st (SPush n :: p', stk) (p', n :: stk)
  | SS_Load : st stk i p',
      stack_step st (SLoad i :: p', stk) (p', st i :: stk)
  | SS_Plus : st stk n m p',
      stack_step st (SPlus n :: m :: p', n :: m :: stk) (p', (m+n) :: stk)
  | SS_Minus : st stk n m p',
      stack_step st (SMinus n :: m :: p', n :: m :: stk) (p', (m-n) :: stk)
  | SS_Mult : st stk n m p',
      stack_step st (SMult n :: m :: p', n :: m :: stk) (p', (m*n) :: stk).
```

```
Theorem stack_step_deterministic : st,
  deterministic (stack_step st).
```

```
Definition stack_multistep st := multi (stack_step st).
```

## 练习：3 星，高级 (compiler_is_correct)

请回顾 Logical Foundations 的 Imp 章节中给出的 aexp 的 compile 定义。我们现在想要证明 s_compile 相对于栈机是正确的。

说明根据栈机小步语义，编译器正确意味着什么，然后证明它。

```
Definition compiler_is_correct_statement : Prop
(* REPLACE THIS LINE WITH ":= _your_definition_ ." *). Admitted.
```

```
Theorem compiler_is_correct : compiler_is_correct_statement.
Proof.
  (* FILL IN HERE *) Admitted.
```

## 旁注：一个 normalize 策略

在 Coq 中尝试编程语言定义时，我们经常想看看某个具体术语归约到什么——即，我们想要找到形式为 t -->* t' 的目标的证明，其中 t 是完全具体的术语，而 t' 是未知的。这些证明手动进行非常乏味。例如，考虑使用小步关系 astep 归约一个算术表达式。

```
Example step_example1 :
  (P (C 3) (P (C 3) (C 4)))
-->* (C 10).
Proof.
  apply multi_step with (P (C 3) (C 7)).
  apply ST_Plus2.
  apply v_const.
  apply ST_PlusConstConst.
  apply multi_step with (C 10).
  apply ST_PlusConstConst.
```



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





```coq
Inductive has_type : tm -> ty -> Prop :=
  | T_Tru :
      has_type tru Bool
  | T_Fls :
      has_type fls Bool
  | T_Test : t1 t2 t3 T,
      t1 Bool ->
      t2 T ->
      t3 T ->
      test t1 t2 t3 T
  | T_Zro :
      has_type zro Nat
  | T_Scc : t1,
      t1 Nat ->
      scc t1 Nat
  | T_Prd : t1,
      t1 Nat ->
      prd t1 Nat
  | T_Iszro : t1,
      t1 Nat ->
      iszro t1 Bool
```

```coq
where "' ' t ' ' T'" := (has_type t T).
```

```coq
Hint Constructors has_type.
```

```coq
Example has_type_l :
  test fls zro (scc zro) Nat.
Proof.
  apply T_Test.
  - apply T_Fls.
  - apply T_Zro.
  - apply T_Scc.
    + apply T_Zro.
Qed.
```

（由于我们已将类型关系的所有构造函数都包含在提示数据库中，auto 策略实际上可以自动找到此证明。）

重要的是要意识到，类型关系是一种保守的（或静态的）近似：它不考虑约简项时会发生什么——特别是，它不计算其正规形式的类型。

## 练习：1 星，标准，可选 (scc_hasty_nat__hastype_nat)

```coq
Example scc_hastype_nat__hastype_nat : t,
  scc t Nat ->
  t Nat.
Proof.
(* FILL IN HERE *) Admitted.
```

## 规范形式

以下两个引理捕捉了布尔值和数值的定义与类型关系一致的基本属性。

```coq
Lemma bool_canonical : t,
t Bool -> value t -> bvalue t.
```

```coq
Lemma nat_canonical : t,
t Nat -> value t -> nvalue t.
```

## 进展

类型关系享有两个关键属性。第一个是，带类型的正规形式不会卡住——或者说，如果一项带类型，那么它要么是一个值，要么至少可以走一步。我们称之为进展。

## 练习：3 星，标准 (finish_progress)

```coq
Theorem progress : t T,
t T ->
value t \/ t', t --> t'.
```

完成进展属性的正式证明。（在开始之前，请确保你理解下一个练习中给出的非正式证明部分——这将为你节省大量时间。）

## 练习：3 星，高级 (finish_progress_informal)

完成相应的非正式证明：

定理：如果 t T，那么要么 t 是一个值，要么存在某个 t' 使得 t --> t'。

证明：对 t T 的推导进行归纳。

- 如果推导中的最后一条规则是 T_Test，那么 t = test t1 then t2 else t3，且 t1 Bool、t2 T、t3 T。根据归纳假设，要么 t1 是一个值，要么 t1 可以步进到某个 t₁'。
  - 如果 t₁ 是一个值，那么根据规范形式引理以及 t₁ Bool 的事实，我们有 t₁ 是一个 bvalue——即它要么是 tru，要么是 fls。如果 t₁ = tru，则 t 通过 ST_TestTru 步进到 t₂；如果 t₁ = fls，则 t 通过 ST_TestFls 步进到 t₃。无论哪种情况，t 都可以步进，这正是我们要证明的。
  - 如果 t₁ 本身可以走一步，那么根据 ST_Test，t 也可以。
  - (* 此处填充 *)

```coq
(* Do not modify the following line: *)
Definition manual_grade_for_finish_progress_informal : option
(nat*string) := None.
```

这个定理比我们在 Smallstep 章中看到的强进展定理更有趣，在那里所有正规形式都是值。在这里，一项可以卡住，但前提是它没有带类型。

## 类型保持

类型的第二个关键属性是，当一个带类型的项走一步时，结果也是一个带类型的项。

## 练习：2 星，标准 (finish_preservation)

```coq
Theorem preservation : t t' T,
t T ->
t -> t'.
t' T.
```

完成保持属性的正式证明。（同样，请先确保你理解下一个练习中的非正式证明片段。）

![](img/db308fc389ea4d8f8d0e3de086ebe28b_157_0.png)

## 练习：3 星，高级 (finish_preservation_informal)

完成以下非正式证明：

> 定理：如果 t T 且 t --> t'，那么 t' T。

证明：对 t T 的推导进行归纳。

- 如果推导中的最后一条规则是 T_Test，那么 t = test t₁ then t₂ else t₃，且 t₁ Bool、t₂ T、t₃ T。检查小步归约关系的规则，并记住 t 的形式为 test ...，我们看到只有 ST_TestTru、ST_TestFls 或 ST_Test 可能被用来证明 t --> t'。
  - 如果最后一条规则是 ST_TestTru，那么 t' = t2。但我们知道 t2 T，所以我们完成了。
  - 如果最后一条规则是 ST_TestFls，那么 t' = t3。但我们知道 t3 T，所以我们完成了。
  - 如果最后一条规则是 ST_Test，那么 t' = test t1' then t2 else t3，其中 t1 --> t1'。我们知道 t1 Bool，因此根据归纳假设，t1' Bool。T_Test 规则随后给出 test t1' then t2 else t3 T，正如所要求的。
  - (* 此处填充 *)

```coq
(* Do not modify the following line: *)
Definition manual_grade_for_finish_preservation_informal : option
(nat*string) := None.
```

## 练习：3 星，标准 (preservation_alternate_proof)

现在通过对评估推导（而非类型推导）进行归纳，再次证明同一属性。首先仔细阅读并思考上述证明的前几行，以确保你理解每个证明在做什么。此证明的设置类似，但不完全相同。

```coq
Theorem preservation' : t t' T,
t T ->
t --> t' ->
t' T.
Proof with eauto.
(* FILL IN HERE *) Admitted.
```

保持定理常被称为主体归约，因为它告诉我们当类型关系的“主体”被归约时会发生什么。这一术语源于将类型语句视为句子的思考方式，其中项是主语，类型是谓语。

## 类型健全性

将进展和保持结合起来，我们看到一个带类型的项永远不会到达卡住状态。

```coq
Definition multistep := (multi step).
Notation "t1 '-->*' t2" := (multistep t1 t2) (at level 40).
```

```coq
Corollary soundness : t t' T,
t T ->
t -->* t' ->
~(stuck t').
```

## 附加练习

## 练习：2 星，标准，推荐 (subject_expansion)

在看到主体归约属性后，人们可能会想知道对立属性——主体扩展——是否也成立。也就是说，是否总是如此：如果 t --> t' 且 t' T，那么 t T？如果是，请证明它。如果不是，请给出一个反例。（你不需要在 Coq 中证明你的反例，但可以随意这样做。）

```coq
(* FILL IN HERE *)
```

```coq
(* Do not modify the following line: *)
Definition manual_grade_for_subject_expansion : option (nat*string) := None.
```

## 练习：2 星，标准 (variation1)

假设我们向类型关系添加以下新规则：

```coq
| T_SccBool : t,
  t Bool ->
scc t Bool
```

在存在此规则的情况下，以下哪些属性仍然成立？对于每一个，写出“仍然成立”或“变为假”。如果一个属性变为假，请给出一个反例。

- 步进的确定性 (* 此处填充 *)
- 进展 (* 此处填充 *)
- 保持 (* 此处填充 *)

```coq
(* Do not modify the following line: *)
Definition manual_grade_for_variation1 : option (nat*string) := None.
```

## 练习：2 星，标准 (variation2)

假设，相反，我们向步进关系添加以下新规则：

```coq
| ST_Funny1 : t2 t3,
  (test tru t2 t3) --> t3
```

在存在此规则的情况下，上述哪些属性变为假？对于每一个变为假的属性，请给出一个反例。(* 此处填充 *)

```coq
(* Do not modify the following line: *)
Definition manual_grade_for_variation2 : option (nat*string) := None.
```

## 练习：2 星，标准，可选 (variation3)

假设相反，我们添加以下规则：

```coq
| ST_Funny2 : t1 t2 t2' t3,
 t2 --> t2' ->
 (test t1 t2 t3) --> (test t1 t2' t3)
```

在存在此规则的情况下，上述哪些属性变为假？对于每一个变为假的属性，请给出一个反例。(* 此处填充 *)

## 练习：2 星，标准，可选 (variation4)

假设相反，我们添加以下规则：

```coq
| ST_Funny3 :
 (prd fls) --> (prd (prd fls))
```

在存在此规则的情况下，上述哪些属性变为假？对于每一个变为假的属性，请给出一个反例。(* 此处填充 *)

## 练习：2 星，标准，可选 (variation5)

假设相反，我们添加以下规则：

```coq
| T_Funny4 :
 zro Bool
```

在存在此规则的情况下，上述哪些属性变为假？对于每一个变为假的属性，请给出一个反例。(* 此处填充 *)

## 练习：2 星，标准，可选 (variation6)

假设相反，我们添加以下规则：

```coq
| T_Funny5 :
 prd zro Bool
```

在存在此规则的情况下，上述哪些属性变为假？对于每一个变为假的属性，请给出一个反例。(* 此处填充 *)

## 练习：3 星，标准，可选 (more_variations)

尝试自行编写一些类似上述的练习。试着找到方法



## 类型：类型系统

关于有选择地破坏属性——即，改变定义的方式，只破坏其中一个属性而不影响其他属性。

(* 此处填充 *)

### 练习：1 星，标准 (remove_predzro)

归约规则 ST_Predzro 有些违反直觉：我们可能会觉得，zro 的前驱应该是未定义的，而不是被定义为 zro。我们能否仅通过从 step 的定义中移除该规则来实现这一点？这样做会在其他地方造成任何问题吗？

(* 此处填充 *)

```
(* Do not modify the following line: *)
Definition manual_grade_for_remove_predzro : option (nat*string) :=
None.
```

### 练习：4 星，高级 (prog_pres_bigstep)

假设我们的求值关系以大步风格定义。陈述进展和保持属性的适当类比。（无需证明。）

你能看出这两个属性中的任何一个有什么局限性吗？它们是否允许非终止命令？为什么我们可能更倾向于使用小步语义来陈述保持和进展？

(* 此处填充 *)

```
(* Do not modify the following line: *)
Definition manual_grade_for_prog_pres_bigstep : option (nat*string) :=
None.
```

(* Thu Feb 7 20:09:24 EST 2019 *)

## STLC

### 简单类型 lambda 演算

简单类型 lambda 演算（STLC）是一个微型核心演算，体现了 _函数抽象_ 这一关键概念，这一概念以多种形式（函数、过程、方法等）出现在几乎所有现实世界的编程语言中。

我们将在形式化这个演算（语法、小步语义、类型规则）及其主要属性（进展和保持）时，遵循与前一章完全相同的模式。新的技术挑战源于 _变量绑定_ 和 _替换_ 机制。处理这些需要一些工作。

```
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Strings.String.
From PLF Require Import Maps.
From PLF Require Import Smallstep.
```

### 概述

STLC 建立在某些 _基类型_ 集合之上：布尔值、数字、字符串等。基类型的具体选择并不重要——无论我们选择什么，语言的构建及其理论性质都是一样的——因此为了简洁起见，我们暂时只取 `Bool`。在本章末尾，我们将看到如何添加更多基类型，并在后续章节中用对子、记录、子类型和可变状态等其他有用构造来丰富纯 STLC。

从布尔常量和条件表达式开始，我们添加三样东西：

- 变量
- 函数抽象
- 应用

这为我们提供了以下抽象语法构造子集合（首先用非正式的 BNF 表示法写出——我们将在下面形式化它）。

```
t ::= x        variable
    | \x:T1.t2 abstraction
    | t1 t2    application
    | tru      constant true
    | fls      constant false
    | test t1 then t2 else t3 conditional
```

在函数抽象 \x:T.t 中，\ 符号通常写作希腊字母 "lambda"（因此得名该演算）。变量 x 称为函数的参数；项 t 是其函数体。标注 :T1 指定了函数可以应用的参数类型。

### 示例：

- \x:Bool. x
  布尔值的恒等函数。
- (\x:Bool. x) tru
  应用于布尔值 tru 的布尔值恒等函数。
- \x:Bool. test x then fls else tru
  布尔 "非" 函数。
- \x:Bool. tru
  将每个（布尔）参数都映射到 tru 的常量函数。
- \x:Bool. \y:Bool. x
  一个接受两个布尔值并返回第一个值的两参数函数。（如同在 Coq 中，一个两参数函数实际上是一个一参数函数，其函数体也是一个一参数函数。）
- (\x:Bool. \y:Bool. x) fls tru
  一个接受两个布尔值并返回第一个值的两参数函数，应用于布尔值 fls 和 tru。
  如同在 Coq 中，应用是左结合的——即，该表达式被解析为 ((\x:Bool. \y:Bool. x) fls) tru。
- \f:Bool->Bool. f (f tru)
  一个高阶函数，它将一个函数 f（从布尔值到布尔值）作为参数，将 f 应用于 tru，然后再将 f 应用于结果。
- (\f:Bool->Bool. f (f tru)) (\x:Bool. fls)
  同样的高阶函数，应用于恒 fls 函数。

如最后几个示例所示，STLC 是一种高阶函数语言：我们可以编写将其他函数作为参数和/或将其他函数作为结果返回的函数。

STLC 不提供定义 *命名* 函数的任何原始语法——所有函数都是 "匿名" 的。我们将在 *MoreStlc* 章中看到，向我们现有的内容添加命名函数很容易——事实上，基本的命名和绑定机制是完全相同的。

STLC 的 *类型* 包括 `Bool`，它对布尔常量 `tru` 和 `fls` 以及产生布尔值的更复杂计算进行分类，此外还有对函数进行分类的 *箭头类型*。

```
T ::= Bool
    | T -> T
```

例如：

- `\x:Bool. fls has type Bool->Bool`
- `\x:Bool. x has type Bool->Bool`
- `(\x:Bool. x) tru has type Bool`
- `\x:Bool. \y:Bool. x has type Bool->Bool->Bool (i.e., Bool -> (Bool->Bool))`
- `(\x:Bool. \y:Bool. x) fls has type Bool->Bool`
- `(\x:Bool. \y:Bool. x) fls tru has type Bool`

### 语法

接下来，我们形式化 STLC 的语法。

```
Module STLC.
```

### 类型

```
Inductive ty : Type :=
  | Bool : ty
  | Arrow : ty -> ty -> ty.
```

### 项

```
Inductive tm : Type :=
  | var : string -> tm
  | app : tm -> tm -> tm
  | abs : string -> ty -> tm -> tm
  | tru : tm
  | fls : tm
  | test : tm -> tm -> tm -> tm.
```

请注意，抽象 \x:T.t（正式地，abs X T t）始终标注其参数的类型 T，这与 Coq（以及 ML、Haskell 等其他函数式语言）不同，后者使用类型推断来填充缺失的标注。我们这里不考虑类型推断。

### 示例...

```
Open Scope string_scope.

Definition x := "x".
Definition y := "y".
Definition z := "z".

Hint Unfold x.
Hint Unfold y.
Hint Unfold z.

idB = \\x:Bool. x
Notation idB :=
  (abs x Bool (var x)).

idBB = \\x:Bool->Bool. x
Notation idBB :=
  (abs x (Arrow Bool Bool) (var x)).

idBBBB = \\x:(Bool->Bool) -> (Bool->Bool). x
Notation idBBBB :=
  (abs x (Arrow (Arrow Bool Bool)
          (Arrow Bool Bool))
      (var x)).

k = \\x:Bool. \\y:Bool. x
Notation k := (abs x Bool (abs y Bool (var x))).

notB = \\x:Bool. test x then fls else tru
Notation notB := (abs x Bool (test (var x) fls tru)).

(We write these as Notations rather than Definitions to make things easier for auto.)
```

### 运算语义

要定义 STLC 项的小步语义，我们一如既往地先定义值的集合。接下来，我们定义自由变量和替换这两个关键概念，它们用于应用表达式的归约规则。最后，我们给出小步关系本身。

### 值

要定义 STLC 的值，我们需要考虑几种情况。

首先，对于语言的布尔部分，情况很明确：tru 和 fls 是唯一的值。测试表达式永远不是值。

其次，应用不是值：它表示对某个参数调用函数，这显然还有工作要做。

第三，对于抽象，我们有两种选择：

- 我们可以说，只有当 t 是值时，\x : T. t 才是值——即，只有当函数体已被归约（在不知道将被应用到什么参数的情况下尽可能归约）时。
- 或者我们可以说，\x : T. t 始终是值，无论 t 是否为值——换句话说，我们可以说归约在抽象处停止。

Coq 中求值表达式的常用方式做出第一种选择——例如，

```
Compute (fun x:bool => 3 + 4)
```

产生：

```
fun x:bool => 7
```

大多数现实世界的函数式编程语言做出第二种选择——函数体的归约仅在函数实际应用于参数时才开始。我们在这里也做出第二种选择。

```
Inductive value : tm -> Prop :=
| v_abs : forall x T t, value (abs x T t)
| v_tru : value tru
| v_fls : value fls.
```

```
Hint Constructors value .
```

最后，我们必须考虑什么构成完整程序。

直觉上，"完整程序"不得引用任何未定义的变量。我们将很快看到如何定义 STLC 项中的自由变量。完整程序是闭合的——即，它不包含任何自由变量。

（相反，带有自由变量的项通常称为开放项。）

由于我们选择不在抽象下进行归约，因此不需要担心变量是否为值，因为我们将始终 "从外向内" 归约程序，这意味着步关系将始终处理闭合项。

### 替换

现在我们来到了 STLC 的核心：将一个项替换为另一个项中的变量的操作。此操作将在下面用于定义函数应用的运算语义，在那里我们需要将参数项替换为函数体中的函数参数。例如，我们归约

```
(\x:Bool. test x then tru else x) fls
```



to

```
test fls then tru else fls
```

通过将函数体中的参数 x 替换为 fls。

一般来说，我们需要能够将某个给定的项 s 替换为另一项 t 中某个变量 x 的出现。在非正式讨论中，这通常写作 [x:=s]t，并读作“在 t 中用 s 替换 x”。

以下是一些示例：

- [x:=tru] (test x then x else fls) 结果为 test tru then tru else fls
- [x:=tru] x 结果为 tru
- [x:=tru] (test x then x else y) 结果为 test tru then tru else y
- [x:=tru] y 结果为 y
- [x:=tru] fls 结果为 fls（空替换）
- [x:=tru] (\y:Bool. test y then x else fls) 结果为 \y:Bool. test y then tru else fls
- [x:=tru] (\y:Bool. x) 结果为 \y:Bool. tru
- [x:=tru] (\y:Bool. y) 结果为 \y:Bool. y
- [x:=tru] (\x:Bool. x) 结果为 \x:Bool. x

最后一个示例非常重要：在 \x:Bool. x 中用 tru 替换 x 并不会得到 \x:Bool. tru！原因在于，\x:Bool. x 函数体中的 x 被抽象绑定：它是一个新的局部名称，只是碰巧与某个全局名称 x 拼写相同。

以下是非正式定义...

```
[x:=s]x = s
[x:=s]y = y if x != y
[x:=s] (\x:T11. t12) = \x:T11. t12
[x:=s] (\y:T11. t12) = \y:T11. [x:=s]t12 if x != y
[x:=s] (t1 t2) = ([x:=s]t1) ([x:=s]t2)
[x:=s] tru = tru
[x:=s] fls = fls
[x:=s] (test t1 then t2 else t3) = test [x:=s]t1 then [x:=s]t2 else [x:=s]t3
```

... 以及正式定义：

```
Reserved Notation "'[' x ':=' s ']' t" (at level 20).
Fixpoint subst (x : string) (s : tm) (t : tm) : tm :=
  match t with
  | var x' => if eqb_string x x' then s else t
  | abs x' T t1 => if eqb_string x x' then t1 else ([x:=s] t1)
  | app t1 t2 => app ([x:=s] t1) ([x:=s] t2)
  | tru => tru
  | fls => fls
  | test t1 t2 t3 => test ([x:=s] t1) ([x:=s] t2) ([x:=s] t3)
  end
where "[[ x := s ]]" t := (subst x s t).
```

技术说明：如果考虑被替换项 s 本身可能包含自由变量的情况，定义替换会变得更加棘手。由于我们这里只关心在闭项（即像 \x:Bool. x 这样为其提及的所有变量都提供了绑定器的项）上定义步关系，因此可以回避这种额外复杂性，但在形式化更丰富的语言时必须处理它。

例如，使用上述替换定义，将开放项 s = \x:Bool. r（其中 r 是对某个全局资源的自由引用）替换为项 t = \r:Bool. z（其中 r 是绑定变量）中的变量 z，我们将得到 \r:Bool. \x:Bool. r，其中 s 中对 r 的自由引用被 t 开头处的绑定器“捕获”了。

这为什么不好？因为它违反了绑定变量的名称无关紧要的原则。例如，如果我们重命名 t 中的绑定变量，比如令 t' = \w:Bool. z，那么 [x:=s]t' 为 \w:Bool. \x:Bool. r，其行为与 [x:=s]t = \r:Bool. \x:Bool. r 不同。也就是说，重命名绑定变量会改变 t 在替换下的行为。

有关此问题的进一步讨论，参见例如 [Aydemir 2008]。

## 练习：3 星，标准 (substi_correct)

我们上面给出的定义使用 Coq 的 Fixpoint 设施将替换定义为一个函数。假设我们想将替换定义为一个归纳关系 substi。我们已经通过提供 Inductive 头部和一个构造函数开始了定义；你的任务是填写其余的构造函数，并证明你定义的关系与上面给出的函数一致。

```
Inductive substi (s : tm) (x : string) : tm -> tm -> Prop :=
  | s_var : substi s x (var x) s
  (* FILL IN HERE *)
.
```

提示：构造函数 substi。

定理 substi_correct：对所有 s x t t'，[x:=s]t = t' 蕴含 substi s x t t'。

## 归约

STLC 的小步归约关系现在遵循与我们之前见过的相同的模式。直观地说，要归约一个函数应用，我们首先归约其左侧（函数），直到它变成一个抽象；然后归约其右侧（参数），直到它也是一个值；最后，我们将参数替换为抽象体中的绑定变量。这最后一条规则，非正式地写作

```
(\x:T.t12) v2 --> [x:=v2]t12
```

传统上称为 β-归约。

```
   value v2
--------------------------------------- (ST_AppAbs)
(\x:T.t12) v2 --> [x:=v2]t12
```

```
   t1 --> t1'
----------------------- (ST_App1)
t1 t2 --> t1' t2
```

```
   value v1   v2 --> v2'
----------------------- (ST_App2)
v1 t2 --> v1 t2'
```

... 以及条件语句的常规规则：

```
--------------------------------------- (ST_TestTru)
(test tru then t1 else t2) --> t1
```

```
--------------------------------------- (ST_TestFls)
(test fls then t1 else t2) --> t2
```

```
   t1 --> t1'
------------------------------------------------- (ST_Test)
(test t1 then t2 else t3) --> (test t1' then t2 else t3)
```

正式定义：

```
Reserved Notation "t1 '-->' t2" (at level 40).
Inductive step : tm -> tm -> Prop :=
  | ST_AppAbs : x:T.t12 v2,
      value v2 ->
      (app (abs x T t12) v2) --> [x:=v2]t12
  | ST_App1 : t1 t1' t2,
      t1 --> t1' ->
      app t1 t2 --> app t1' t2
  | ST_App2 : v1 t2 t2',
      value v1 ->
      t2 --> t2' ->
      app v1 t2 --> app v1 t2'
  | ST_TestTru : t1 t2,
      (test tru t1 t2) --> t1
  | ST_TestFls : t1 t2,
      (test fls t1 t2) --> t2
  | ST_Test : t1 t1' t2 t3,
      t1 --> t1' ->
      (test t1 t2 t3) --> (test t1' t2 t3)
```

其中 "t1 '-->' t2" := (step t1 t2)。

提示：构造函数 step。

记法 multistep := (multi step)。

记法 "t1 '-->* t2" := (multistep t1 t2)（优先级 40）。

## 示例

### 示例：

```
(\x:Bool -> Bool. x) (\x:Bool. x) -->* \x:Bool. x
```

即，

```
idBB idB -->* idB
```

引理 step_example1：

```
(app idBB idB) -->* idB.
```

证明。

```
apply multi_step.
apply ST_AppAbs.
apply v_abs.
simpl.
apply multi_refl. Qed.
```

### 示例：

```
(\x:Bool -> Bool. x) ((\x:Bool -> Bool. x) (\x:Bool. x))
-->* \x:Bool. x
```

即，

```
(idBB (idBB idB)) -->* idB.
```

引理 step_example2：

```
(app idBB (app idBB idB)) -->* idB.
```

证明。

```
eapply multi_step.
apply ST_App2. auto.
apply ST_AppAbs. auto.
eapply multi_step.
apply ST_AppAbs. simpl. auto.
simpl. apply multi_refl. Qed.
```

### 示例：

```
(\x:Bool -> Bool. x)
((\x:Bool. test x then fls else tru) tru
tru
-->* fls
```

即，

```
(idBB notB) tru -->* fls.
```

引理 step_example3：

```
app (app idBB notB) tru -->* fls.
```

证明。

```
eapply multi_step.
apply ST_App1. apply ST_AppAbs. auto. simpl.
eapply multi_step.
apply ST_AppAbs. auto. simpl.
eapply multi_step.
apply ST_TestTru. apply multi_refl. Qed.
```

### 示例：

```
(\x:Bool -> Bool. x)
((\x:Bool. test x then fls else tru) tru
-->* fls
```

即，

```
idBB (notB tru) -->* fls.
```

（注意，这个术语实际上不能通过类型检查；即便如此，我们仍可以询问它如何归约。）

引理 step_example4：

```
app idBB (app notB tru) -->* fls.
```

证明。

```
eapply multi_step.
apply ST_App2. auto.
apply ST_AppAbs. auto. simpl.
eapply multi_step.
apply ST_App2. auto.
apply ST_TestTru.
eapply multi_step.
apply ST_AppAbs. auto. simpl.
apply multi_refl. Qed.
```

我们可以使用 Smallstep 章节中定义的 normalize 策略来简化这些证明。

引理 step_example1'：

```
app idBB idB -->* idB.
```

证明. normalize. Qed.

引理 step_example2'：

```
app idBB (app idBB idB) -->* idB.
```

证明. normalize. Qed.

引理 step_example3'：

```
app (app idBB notB) tru -->* fls.
```

证明. normalize. Qed.

引理 step_example4'：

```
app idBB (app notB tru) -->* fls.
```

证明. normalize. Qed.

## 练习：2 星，标准 (step_example5)

尝试同时使用和不使用 normalize 来完成此题。

引理 step_example5：

```
app (app idBBBB idBB) idB
-->* idB.
```

证明。

(* FILL IN HERE *) Admitted.

引理 step_example5_with_normalize：

```
app (app idBBBB idBB) idB
-->* idB.
```

证明。

(* FILL IN HERE *) Admitted.

## 类型

接下来我们考虑 STLC 的类型关系。

## 上下文

问题：术语 "x y" 的类型是什么？

答案：这取决于 x 和 y 的类型！

即，为了给术语赋予类型，我们需要知道应该对其自由变量的类型做出什么假设。

这引出了一个三元类型判断，非正式地写作 Gamma t |- T，其中 Gamma 是一个“类型上下文”——即从变量到其类型的映射。

遵循部分映射的常规记法，我们写 (x |-> T11, Gamma) 表示“将部分函数 Gamma 更新为将 x 映射到 T。”

```
Definition context := partial_map ty.
```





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





```
| afi_var : x,
  appears_free_in x (var x)
| afi_app1 : x t1 t2,
  appears_free_in x t1 ->
  appears_free_in x (app t1 t2)
| afi_app2 : x t1 t2,
  appears_free_in x t2 ->
  appears_free_in x (app t1 t2)
| afi_abs : x y T11 t12,
  y <> x ->
  appears_free_in x t12 ->
  appears_free_in x (abs y T11 t12)
| afi_test1 : x t1 t2 t3,
  appears_free_in x t1 ->
  appears_free_in x (test t1 t2 t3)
| afi_test2 : x t1 t2,
  appears_free_in x t2 ->
  appears_free_in x (test t1 t2 t3)
| afi_test3 : x t1 t2 t3,
  appears_free_in x t3 ->
  appears_free_in x (test t1 t2 t3).
```

```
Hint Constructors appears_free_in.
```

术语的自由变量就是在其中以自由形式出现的变量。没有自由变量的术语被称为闭合术语。

```
Definition closed (t:tm) :=
  forall x, ~ appears_free_in x t.
```

开放术语是可能包含自由变量的术语。（也就是说，每个术语都是开放术语；闭合术语是开放术语的一个子集。“开放”精确意思是“可能包含自由变量”。）

## 练习：1 星，标准 (afi)

在下方空白处，以非正式推理规则表示法写出 appears_free_in 关系的规则。（你可以使用任何喜欢的记号惯例——本练习的目的只是让你思考每条规则的含义。）尽管这是一个相当底层的技术定义，但理解它对于理解替换及其性质至关重要，而替换及其性质正是 λ 演算的核心。

```
(* FILL IN HERE *)
```

```
(* Do not modify the following line: *)
```

```
Definition manual_grade_for_afi : option (nat*string) := None.
```

## 替换

要证明替换保持类型，我们首先需要一个连接自由变量和类型上下文的技术引理：如果变量 x 在术语 t 中以自由形式出现，并且我们知道 t 在上下文 Gamma 中类型正确，那么 Gamma 必须为 x 分配一个类型。

```
Lemma free_in_context : x T Gamma t,
  appears_free_in x t ->
  Gamma |- t : T ->
  exists T', Gamma x = Some T'.
```

证明：我们通过对 x 在 t 中以自由形式出现的证明进行归纳，表明对于所有上下文 Gamma，如果 t 在 Gamma 下类型正确，那么 Gamma 为 x 分配某种类型。

- 如果使用的最后一条规则是 afi_var，则 t = x，并且从 t 在 Gamma 下类型正确的假设中，我们立即可知 Gamma 为 x 分配了一个类型。
- 如果使用的最后一条规则是 afi_app1，则 t = t1 t2 且 x 在 t1 中以自由形式出现。由于 t 在 Gamma 下类型正确，我们可以从类型规则中看出 t1 也必须类型正确，然后归纳假设告诉我们 Gamma 为 x 分配了一个类型。
- 其他几乎所有情况都类似：x 在 t 的某个子项中以自由形式出现，并且由于 t 在 Gamma 下类型正确，我们知道 x 出现的那个 t 的子项也在 Gamma 下类型正确，而归纳假设给出了我们想要的确切结论。
- 唯一剩下的情况是 afi_abs。在这种情况下 t = \y:T11.t12 且 x 在 t12 中以自由形式出现，并且我们还知道 x 不同于 y。与之前情况的区别在于，虽然 t 在 Gamma 下类型正确，但它的主体 t12 在扩展上下文 (y :> T11; Gamma 下类型正确，因此归纳假设允许我们得出结论：x 被扩展上下文 (y :> T11; Gamma 分配了某种类型。要得出 Gamma 为 x 分配类型的结论，我们引用引理 update_neq，并注意 x 和 y 是不同的变量。

从 free_in_context 引理中，可以立即得出：任何在空上下文中类型正确的术语 t 都是闭合的（它没有自由变量）。

```
Corollary typable_empty__closed : t T,
  empty |- t : T ->
  closed t.
```

有时，当我们有某个类型关系 Gamma |- t : T 的证明时，我们需要将 Gamma 替换为另一个上下文 Gamma'。什么时候这样做是安全的？直觉上，至少必须满足：Gamma' 为 t 中所有以自由形式出现的变量分配的类型与 Gamma 相同。事实上，这是唯一需要的条件。

```
Lemma context_invariance : Gamma Gamma' t T,
  Gamma |- t : T ->
  (forall x, appears_free_in x t -> Gamma x = Gamma' x) ->
  Gamma' |- t : T.
```

证明：通过对 Gamma |- t : T 的推导进行归纳。

- 如果推导中的最后一条规则是 T_Var，则 t = x 且 Gamma x : T。根据假设，Gamma' x 也等于 T，因此通过 T_Var 可得 Gamma' |- t : T。
- 如果最后一条规则是 T_Abs，则 t = \y:T11. t12，其中 T = T11 -> T12 且 y :> T11; Gamma |- t12 : T12。归纳假设是：对于任何上下文 Gamma''，如果 y :> T11; Gamma 和 Gamma'' 为 t12 中所有自由变量分配相同的类型，那么 t12 在 Gamma'' 下具有类型 T12。设 Gamma' 为在 t 的自由变量上与 Gamma 一致的上下文；我们必须证明 Gamma' |- \y:T11. t12 : T11 -> T12。根据 T_Abs，只需证明 y :> T11; Gamma' |- t12 : T12。根据归纳假设（令 Gamma'' = y :> T11; Gamma'），只需证明 y :> T11; Gamma 和 y :> T11; Gamma' 在 t12 中所有以自由形式出现的变量上一致。在 t12 中以自由形式出现的任何变量必须是 y 或其他变量。y :> T11; Gamma 和 y :> T11; Gamma' 显然在 y 上一致。否则，请注意，除了 y 之外在 t12 中以自由形式出现的任何变量也在 t = \y:T11. t12 中以自由形式出现，并且根据假设 Gamma 和 Gamma' 在所有此类变量上一致；因此 y :> T11; Gamma 和 y :> T11; Gamma' 也一致。
- 如果最后一条规则是 T_App，则 t = t1 t2，其中 Gamma |- t1 : T2 -> T 且 Gamma |- t2 : T2。一个归纳假设指出：对于所有上下文 Gamma'，如果 Gamma' 在 t1 的自由变量上与 Gamma 一致，那么 t1 在 Gamma' 下具有类型 T2 -> T；对于 t2 也有类似的归纳假设。我们必须证明，在 Gamma' 在 t1 t2 的所有自由变量上与 Gamma 一致的假设下，t1 t2 也在 Gamma' 下具有类型 T。根据 T_App，只需证明 t1 和 t2 在 Gamma' 下具有与在 Gamma 下相同的类型。但是 t1 中所有自由变量也在 t1 t2 中以自由形式出现，t2 亦然；因此所需结果从归纳假设中得出。

现在我们来到了证明归约保持类型的概念核心——即替换保持类型的观察。

正式地说，所谓的替换引理是这样的：假设我们有一个带有自由变量 x 的术语 t，并且我们在假设 x 具有某种类型 U 的前提下为 t 分配了类型 T。另外，假设我们有另一个术语 v，并且已经证明 v 具有类型 U。那么，由于 v 满足我们在对 t 进行类型检查时对 x 所做的假设，我们可以用 v 替换 t 中 x 的每个出现，并得到一个仍然具有类型 T 的新术语。

引理：如果 x :> U; Gamma |- t : T 且 empty |- v : U，那么 Gamma |- [x:=v]t : T。

```
Lemma substitution_preserves_typing : Gamma x U t v T,
  (x :> U ; Gamma |- t : T) ->
  empty |- v : U ->
  Gamma |- [x:=v]t : T.
```

引理陈述中的一个技术细微之处在于，我们假设 v 在空上下文中具有类型 U——换句话说，我们假设 v 是闭合的。这个假设大大简化了证明中 T_Abs 情况（与假设 Gamma |- v : U 相比，这是此时另一个合理的假设），因为上下文不变引理告诉我们 v 在任何上下文中都具有类型 U——我们不必担心 v 中的自由变量与 T_Abs 引入到上下文中的变量发生冲突。

替换引理可以被视为一种“交换性质”。直觉上，它说替换和类型检查可以以任意顺序进行：我们可以分别为术语 t 和 v 分配类型（在合适的上下文中），然后使用替换将它们组合，或者先进行替换，然后为 [x:=v]t 分配类型——结果无论哪种方式都是相同的。

证明：我们通过对 t 进行归纳，表明对于所有 T 和 Gamma，如果 x :> U; Gamma |- t : T 且 v : U，那么 Gamma |- [x:=v]t : T。

- 如果 t 是一个变量，有两种情况需要考虑，取决于 t 是 x 还是其他变量。
- 如果 t = x，那么从 x :> U; Gamma |- x : T 这一事实我们得出 U = T。我们必须证明，在假设 v 在空上下文中具有类型 U = T 的前提下，[x:=v]x = v 在 Gamma 下具有类型 T。这源于上下文不变性：如果一个闭合术语在空上下文中具有类型 T，那么它在任何上下文中都具有该类型。
- 如果 t 是某个不等于 x 的变量 y，那么我们只需注意到 y 在 x :> U; Gamma 下具有与在 Gamma 下相同的类型。
- 如果 t 是抽象 \y:T11. t12，那么归纳假设告诉我们，对于所有 Gamma' 和 T'，如果 x :> U; Gamma' |- t12 : T' 且 v : U，那么 Gamma' |- [x:=v]t12 : T'。

结论中的替换行为取决于 x 和 y 是否为同一变量，表现不同。

首先，假设 x = y。那么，根据替换的定义，[x:=v]t = t，因此我们只需证明 Gamma |- t : T。但是我们知道 x :> U; Gamma |- t : T，并且，由于 y 在 \y:T11. t12 中不以自由形式出现，上下文不变引理得出 Gamma |- t : T。

其次，假设 x != y。我们知道通过类型关系的反演可得 x :> U; y :> T11; Gamma |- t12 : T12，根据上下文不变引理，由此可得 y :> T11; x :> U; Gamma |- t12 : T12，因此归纳假设适用，得出 y :> T11; Gamma |- [x:=v]t12 : T12。根据 T_Abs，Gamma |- \y:T11. [x:=v]t12 : T11->T12，并且根据替换的定义（注意 x != y），Gamma |- \y:T11. [x:=v]t12 : T11->T12，正如所要求的那样。





- 如果 t 是应用 t1 t2，则结果直接从替换的定义和归纳假设中得出。

- 剩余情况与应用情况类似。

技术说明：这个证明是一种罕见的情况，即对术语进行归纳（而不是对类型推导进行归纳）能得出更简单的论证。原因在于，假设 x :> U11, Gamma |- t T 并不完全通用，其含义是类型关系中的某个“槽位”——即上下文——不仅仅是一个变量，这意味着 Coq 原生的 induction 策略无法给我们提供所需的归纳假设。可以绕过这个问题，但所需的泛化稍微有点棘手。另一方面，术语 t 是完全通用的。

![](img/db308fc389ea4d8f8d0e3de086ebe28b_183_0.png)

## 主定理

我们现在拥有证明保存性所需的工具：如果一个闭合术语 t 具有类型 T 并且归约到 t'，那么 t' 也是具有类型 T 的闭合术语。换句话说，小步归约关系保持类型。

```
Theorem preservation : t t' T,
empty |- t T ->
t --> t' ->
empty |- t' T.
```

证明：通过对 |- t T 的推导进行归纳。

- 我们可以立即排除 T_Var、T_Abs、T_Tru 和 T_Fls 作为推导中的最终规则，因为在这些情况下 t 都无法进行归约。

- 如果推导中的最后一条规则是 T_App，则 t = t1 t2，并且存在子推导表明 |- t1 T11->T 和 |- t2 T11，外加两个归纳假设：(1) t1 --> t1' 蕴含 |- t1' T11->T，(2) t2 --> t2' 蕴含 |- t2' T11。现在有三种子情况需要考虑，分别对应可能用于表明 t1 t2 归约到 t' 的每条规则。

- 如果 t1 t2 通过 ST_App1 进行归约，且 t1 归约到 t1'，那么，根据第一个 IH，t1' 与 t1 具有相同的类型（|- t1 T11->T），因此根据 T_App，t1' t2 具有类型 T。

- ST_App2 情况类似，使用第二个 IH。

- 如果 t1 t2 通过 ST_AppAbs 进行归约，则 t1 = \x:T11.t12 且 t1 t2 归约到 [x:=t2]t12；所需结果现在由替换引理得出。

- 如果推导中的最后一条规则是 T_Test，则 t = test t1 then t2 else t3，其中 t1 为 Bool，t2 为 T，t3 为 T，外加三个归纳假设：(1) t1 --> t1' 蕴含 t1' 为 Bool，(2) t2 --> t2' 蕴含 t2' 为 T，(3) t3 --> t3' 蕴含 t3' 为 T。

根据 t 的归约方式，这里又有三种子情况需要考虑。

- 如果 t 通过 ST_TestTru 或 ST_TestFalse 归约到 t2 或 t3，则结果立即成立，因为 t2 和 t3 与 t 具有相同的类型。
- 否则，t 通过 ST_Test 归约，所需结论直接由第一个归纳假设得出。

![](img/db308fc389ea4d8f8d0e3de086ebe28b_184_0.png)

## 练习：2 星，标准，推荐 (subject_expansion_stlc)

Types 章节中的一个练习询问了关于算术和布尔表达式简单语言的主体扩展属性。该属性对该语言不成立，对 STLC 也不成立。也就是说，并非总是：如果 t --> t' 且 has_type t' T，则 empty |- t T。请通过给出一个不涉及条件表达式的反例来证明这一点。

你可以用文字非正式地陈述你的反例，并附上简要说明。

```
(* FILL IN HERE *)
```

```
(* Do not modify the following line: *)
```

```
Definition manual_grade_for_subject_expansion_stlc : option (nat*string) := None.
```

## 类型健全性

## 练习：2 星，标准，可选 (type_soundness)

将进度和保存性结合起来，证明一个类型良好的术语永远无法到达卡住状态。

```
Definition stuck (t:tm) : Prop :=
  (normal_form step) t \/ value t.
```

```
Corollary soundness : forall t T,
  empty |- t T ->
  ~(stuck t).
```

![](img/db308fc389ea4d8f8d0e3de086ebe28b_184_1.png)

## 类型唯一性

## 练习：3 星，标准 (unique_types)

STLC 的另一个良好属性是类型是唯一的：给定的术语（在给定的上下文中）最多只有一个类型。

```
Theorem unique_types : Gamma e T',
  Gamma e T ->
  Gamma e T' ->
  T = T'.
Proof.
  (* FILL IN HERE *) Admitted.
```

## 附加练习

## 练习：1 星，标准 (progress_preservation_statement)

在不偷看上面陈述的情况下，为简单类型 lambda 演算写出进度定理和保存性定理（作为 Coq 定理）。证明部分可以写 Admitted。

```
(* FILL IN HERE *)

(* Do not modify the following line: *)
Definition manual_grade_for_progress_preservation_statement : option
  (nat*string) := None.
```

## 练习：2 星，标准 (stlc_variation1)

假设我们添加一个新术语 zap，并带有以下归约规则

```
t --> zap   (ST_Zap)
```

以及以下类型规则：

```
Gamma zap T   (T_Zap)
```

在存在这些规则的情况下，以下哪些 STLC 属性仍然成立？对于每个属性，写出 "remains true" 或 "becomes false"。如果属性变为 false，请给出反例。

- 归约的确定性

```
(* FILL IN HERE *)
```

- 进度

```
(* FILL IN HERE *)
```

- 保存性

```
(* FILL IN HERE *)
```

```
(* 不要修改以下行： *)
```

```
Definition manual_grade_for_stlc_variation1 : option (nat*string) :=
None.
```

## 练习：2 星，标准 (stlc_variation2)

假设相反，我们添加一个新术语 foo，并带有以下归约规则：

```
(\x:A. x) --> foo   (ST_Ffoo1)
foo --> tru        (ST_Ffoo2)
```

在存在此规则的情况下，以下哪些 STLC 属性仍然成立？对于每个属性，写出 "remains true" 或 "becomes false"。如果属性变为 false，请给出反例。

- 归约的确定性

```
(* FILL IN HERE *)
```

- 进度

```
(* FILL IN HERE *)
```

- 保存性

```
(* FILL IN HERE *)
```

```
(* 不要修改以下行： *)
```

```
Definition manual_grade_for_stlc_variation2 : option (nat*string) :=
None.
```

## 练习：2 星，标准 (stlc_variation3)

假设相反，我们从归约关系中移除规则 ST_App1。在存在此规则的情况下，以下哪些 STLC 属性仍然成立？对于每个属性，写出 "remains true" 或 "becomes false"。如果属性变为 false，请给出反例。

- 归约的确定性

```
(* FILL IN HERE *)
```

- 进度

```
(* FILL IN HERE *)
```

- 保存性

```
(* FILL IN HERE *)
```

```
(* 不要修改以下行： *)
Definition manual_grade_for_stlc_variation3 : option (nat*string) :=
None.
```

## 练习：2 星，标准，可选 (stlc_variation4)

假设相反，我们向归约关系添加以下新规则：

```
(test tru then t1 else t2) --> tru (ST_FunnyTestTru)
```

在存在此规则的情况下，以下哪些 STLC 属性仍然成立？对于每个属性，写出 "remains true" 或 "becomes false"。如果属性变为 false，请给出反例。

- 归约的确定性

```
(* FILL IN HERE *)
```

- 进度

```
(* FILL IN HERE *)
```

- 保存性

```
(* FILL IN HERE *)
```

## 练习：2 星，标准，可选 (stlc_variation5)

假设相反，我们向类型关系添加以下新规则：

```
Gamma t1 Bool->Bool->Bool
Gamma t2 Bool
Gamma t1 t2 Bool (T_FunnyApp)
```

在存在此规则的情况下，以下哪些 STLC 属性仍然成立？对于每个属性，写出 "remains true" 或 "becomes false"。如果属性变为 false，请给出反例。

- 归约的确定性

```
(* FILL IN HERE *)
```

- 进度

```
(* FILL IN HERE *)
```

- 保存性

```
(* FILL IN HERE *)
```

## 练习：2 星，标准，可选 (stlc_variation6)

假设相反，我们向类型关系添加以下新规则：

```
Gamma   t1   Bool
Gamma   t2   Bool
-----------
Gamma   t1 t2   Bool   (T_FunnyApp)
```

在存在此规则的情况下，以下哪些 STLC 属性仍然成立？对于每个属性，写出 "remains true" 或 "becomes false"。如果属性变为 false，请给出反例。

- 归约的确定性

```
(* FILL IN HERE *)
```

- 进度

```
(* FILL IN HERE *)
```

- 保存性

```
(* FILL IN HERE *)
```

## 练习：2 星，标准，可选 (stlc_variation7)

假设我们向 STLC 的类型关系添加以下新规则：

```
\x:Bool.t   Bool   (T_FunnyAbs)
```

在存在此规则的情况下，以下哪些 STLC 属性仍然成立？对于每个属性，写出 "remains true" 或 "becomes false"。如果属性变为 false，请给出反例。

- 归约的确定性

```
(* FILL IN HERE *)
```

- 进度

```
(* FILL IN HERE *)
```

- 保存性

```
(* FILL IN HERE *)
```

End StlcProp.

## 练习：带算术的 STLC

为了了解 STLC 如何作为真实编程语言的核心，让我们用一个具体的数字基础类型以及一些常量和原始运算符来扩展它。

```
Module STLCArith.
Import STLC.
```

对于类型，我们添加一个自然数基础类型（为了简洁，移除布尔值）。





```
Inductive ty : Type :=
  | Arrow : ty -> ty -> ty
  | Nat : ty.
```

对术语，我们添加自然数常量，以及后继、前驱、乘法和零测试。

```
Inductive tm : Type :=
  | var : string -> tm
  | app : string -> ty -> tm -> tm
  | abs : string -> ty -> tm -> tm
  | const : nat -> tm
  | succ : tm -> tm
  | prd : tm -> tm
  | mlt : tm -> tm -> tm
  | test0 : tm -> tm -> tm -> tm.
```

## 练习：5 星，标准 (stlc_arith)

完成扩展算术的简单类型lambda演算（STLC）的定义和属性的形式化。这是一个较长的练习。具体来说：

- 1. 复制我们讲过的 STLC 的核心定义，以及关键的引理和定理，并将它们粘贴到文件的此位置。不要复制示例、练习等。（特别是，确保不要复制练习末尾的任何注释，以免混淆自动评分器。）

  你应该复制以下五个定义：

  - Fixpoint subst
  - Inductive value
  - Inductive step
  - Inductive has_type
  - Inductive appears_free_in

  以及五个定理及其证明：

  - Lemma context_invariance
  - Lemma free_in_context
  - Lemma substitution_preserves_typing
  - Theorem preservation
  - Theorem progress

  复制这些内容的“保留符号”、“符号”和“提示构造函数”也会有所帮助。

- 2. 编辑并扩展五个定义（subst、value、step、has_type 和 appears_free_in），使其适用于扩展了算术的新 STLC。

- 3. 扩展原始 STLC 所有五个属性的证明，以处理新的语法形式。确保 Coq 接受整个文件。

```
(* FILL IN HERE *)
(* Do not modify the following line: *)
Definition manual_grade_for_stlc_arith : option (nat*string) := None.
End STLCArith.
(* Thu Feb 7 20:09:24 EST 2019 *)
```

## MORESTLC

## 关于简单类型lambda演算的更多内容

```
Set Warnings "-notation-overridden,-parsing".
From PLF Require Import Maps.
From PLF Require Import Types.
From PLF Require Import Smallstep.
From PLF Require Import Stlc.
From Coq Require Import Strings.String.
```

## STLC 的简单扩展

简单类型lambda演算具有足够的结构使其理论特性变得有趣，但它并不是什么好的编程语言。

在本章中，我们通过引入若干在类型层面具有直接处理方法的熟悉特性，开始缩小与现实世界语言之间的差距。

## 数字

正如我们在 StlcProp 章节末尾的练习 stlc_arith 中所见，为自然数添加类型、常量和原始操作很容易——基本上只是结合 Types 和 Stlc 章节的问题。添加机器整数和浮点数等更现实的数字类型也很简单，尽管数字原语的规范当然会变得更棘手。

## let 绑定

编写复杂表达式时，为其部分子表达式命名以避免重复并提高可读性很有用。大多数语言提供一种或多种方法来做到这一点。例如，在 OCaml（和 Coq）中，我们可以写 let x = t1 in t2，意思是“将表达式 t1 归约为一个值，并在归约 t2 时将名称 x 绑定到该值。”

我们的 let 绑定遵循 OCaml，选择标准的按值求值顺序，其中 let 绑定项必须完全归约后，才能开始归约 let 主体。类型规则 T_Let 告诉我们，let 的类型可以通过计算 let 绑定项的类型、用带有此类型的绑定扩展上下文，并在丰富的上下文中计算主体的类型（即整个 let 表达式的类型）来计算。

到本书的这一点，直接查看定义此新特性的规则，可能比阅读大量传达相同信息的英文文本更容易。以下是这些规则：

### 语法：

```
t ::= Terms
| ... (other terms same as before)
| let x=t1 in t2 let-binding
```

### 归约：

```
t1 --> t1'
---------------------------- (ST_Let1)
let x=t1 in t2 --> let x=t1' in t2

let x=v1 in t2 --> [x:=v1]t2 (ST_LetValue)
```

### 类型：

```
Gamma t1 T1 x : T1; Gamma t2 T2
----------------------------------- (T_Let)
Gamma let x=t1 in t2 T2
```

## 对子

我们在 Coq 中的函数式编程示例频繁使用值对。这种对的类型称为乘积类型。

对子的形式化几乎太简单，不值得讨论。然而，让我们简要看一下定义的各个部分，以强调常见模式。

在 Coq 中，提取对子组件的原始方式是模式匹配。另一种选择是将 fst 和 snd——第一投影和第二投影运算符——作为原语。

只是为了好玩，让我们用这种方式处理对子。例如，以下是编写一个接受一对数字并返回它们的和与差的对的函数的方法：

```
\x : Nat*Nat .
let sum = x.fst + x.snd in
let diff = x.fst - x.snd in
(sum,diff)
```

因此，向简单类型lambda演算添加对子，涉及添加两种新的项形式——配对，写作 (t1, t2)，以及投影，写作 t.fst 表示从 t 的第一投影，t.snd 表示第二投影——再加上一个新的类型构造子 T1 * T2，称为 T1 和 T2 的乘积。

### 语法：

```
t ::=               Terms
  | ...
  | (t, t)          pair
  | t.fst           first projection
  | t.snd           second projection

v ::=               Values
  | ...
  | (v, v)          pair value

T ::=               Types
  | ...
  | T * T           product type
```

对于归约，我们需要几条新规则来指定对子和投影的行为。

```
  t1 --> t1'
------------------- (ST_Pair1)
(t1, t2) --> (t1', t2)

  t2 --> t2'
------------------- (ST_Pair2)
(v1, t2) --> (v1, t2')

  t1 --> t1'
------------------- (ST_Fst1)
t1.fst --> t1'.fst

------------------- (ST_FstPair)
(v1, v2).fst --> v1

  t1 --> t1'
------------------- (ST_Snd1)
t1.snd --> t1'.snd

------------------- (ST_SndPair)
(v1, v2).snd --> v2
```

规则 ST_FstPair 和 ST_SndPair 表示，当一个完全归约的对子遇到第一或第二投影时，结果是相应的组分。一致性规则 ST_Fst1 和 ST_Snd1 允许在投影下进行归约，当被投影的项尚未完全归约时。ST_Pair1 和 ST_Pair2 归约对子的各个部分：首先是左部分，然后——当左边出现一个值时——是右部分。这些规则中使用元变量 v 和 t 所产生的顺序强制对子采用从左到右的求值策略。（注意隐含约定，像 v 和 v1 这样的元变量只能表示值。）

我们还在上面的值定义中添加了一条子句，规定 (v1, v2) 是一个值。对子值的组分本身必须是值这一事实，确保作为参数传递给函数的对子将在函数体开始执行之前完全归约。

对子和投影的类型规则很简单。

```
Gamma t1 T1   Gamma t2 T2
----------------------------- (T_Pair)
Gamma (t1, t2) T1*T2

Gamma t T1*T2
---------------- (T_Fst)
Gamma t.fst T1

Gamma t T1*T2
---------------- (T_Snd)
Gamma t.snd T2
```

T_Pair 表示，如果 t1 具有类型 T1 且 t2 具有类型 T2，则 (t1, t2) 具有类型 T1*T2。

相反，T_Fst 和 T_Snd 告诉我们，如果 t 具有乘积类型 T1*T2（即，它将归约为一个对子），那么来自此对子的投影的类型分别是 T1 和 T2。

## 单位类型

另一个方便的基类型，尤其在 ML 系列语言中常见，是单元类型 Unit。它只有一个元素——术语常量 unit（小写 u）——以及一个使 unit 成为 Unit 元素的类型规则。我们还将 unit 添加到可能的值集合中——实际上，unit 是归约类型为 Unit 的表达式的唯一可能结果。

### 语法：

```
t ::= | ... Terms (other terms same as before)
      | unit unit

v ::= | ... Values
      | unit unit value

T ::= | ... Types
      | Unit unit type
```

### 类型：

```
Gamma unit Unit (T_Unit)
```

定义一个只有一个元素的类型似乎有点奇怪——毕竟，生活在这样的类型中的每个计算难道不都是平凡的吗？

这是一个公平的问题，实际上在 STLC 中 Unit 类型并不特别关键（虽然



我们将在下文看到它的两种用途。Unit 真正派上用场的地方是在具有副作用的更丰富的语言中——例如，会改变变量或指针的赋值语句、异常和其他各种非局部控制结构等。在这样的语言中，为仅为了其副作用而求值的表达式的（平凡）结果拥有一个类型是很方便的。

## 求和类型

许多程序需要处理可以采用两种不同形式的值。例如，我们可以使用学生的姓名或 ID 号来在数据库中标识学生。搜索函数可能返回匹配的值或错误代码。

这些是二元求和类型（有时称为不相交并集）的具体示例，它描述了一组从两个给定类型之一中取出的值，例如：

```
Nat + Bool
```

我们通过对组件类型的元素打标签来创建这些类型的元素。例如，如果 n 是一个 Nat，那么 inl n 是 Nat+Bool 的一个元素；同样，如果 b 是一个 Bool，那么 inr b 是一个 Nat+Bool。标签 inl 和 inr 的名称源于将它们视为函数的想法

```
inl Nat -> Nat + Bool
inr Bool -> Nat + Bool
```

将 Nat 或 Bool 的元素“注入”到求和类型 Nat+Bool 的左侧和右侧组件中。（但请注意，我们在形式化时并不实际将它们视为函数：inl 和 inr 是关键字，inl t 和 inr t 是原始语法形式，而不是函数应用。）

一般来说，类型 T1 + T2 的元素由打有 inl 标记的 T1 元素，加上打有 inr 标记的 T2 元素组成。

正如我们在 Coq 编程中所见，求和类型的一个重要用途是信号错误：

```
div Nat -> Nat -> (Nat + Unit)
div =
\x:Nat. \y:Nat.
test iszero y then
inr unit
else
inl ...
```

上面的类型 Nat + Unit 实际上与 Coq 中的 option nat 同构——也就是说，编写双向转换函数很容易。

要使用求和类型的元素，我们引入了一个 case 构造（Coq match 的非常简化形式）来对其进行解构。例如，以下过程将 Nat+Bool 转换为 Nat：

```
getNat Nat+Bool -> Nat
getNat =
\x:Nat+Bool.
case x of
inl n => n
| inr b => test b then 1 else 0
```

更正式地说...

### 语法：

```
t ::=
  | ...                                      (other terms same as before)
  | inl T t                                  tagging (left)
  | inr T t                                  tagging (right)
  | case t of                                case
    inl x => t
    | inr x => t
```

```
v ::=
  | ...
  | inl T v                                  tagged value (left)
  | inr T v                                  tagged value (right)
```

```
T ::=
  | ...
  | T + T                                    sum type
```

### 归约：

```
                                  t1 --> t1'
                                  ---------------- (ST_Inl)
                                  inl T2 t1 --> inl T2 t1'

                                  t2 --> t2'
                                  ---------------- (ST_Inr)
                                  inr T1 t2 --> inr T1 t2'

                                  t0 --> t0'
                                  ---------------------------------------- (ST_Case)
                                  case t0 of inl x1 t1 | inr x2 t2 -->
                                  case t0' of inl x1 t1 | inr x2 t2

                                  case (inl T2 v1) of inl x1 t1 | inr x2 t2
                                  ---------------------------------------- (ST_CaseInl)
                                  --> [x1:=v1]t1

                                  case (inr T1 v2) of inl x1 t1 | inr x2 t2
                                  ---------------------------------------- (ST_CaseInr)
                                  --> [x2:=v1]t2
```

### 类型检查：

```
Gamma |- t1 : T1
----------------------- (T_Inl)
Gamma |- inl T2 t1 : T1 + T2

Gamma |- t2 : T2
----------------------- (T_Inr)
Gamma |- inr T1 t2 : T1 + T2

Gamma |- t : T1+T2
x1 : T1; Gamma |- t1 : T
x2 : T2; Gamma |- t2 : T

Gamma |- case t of inl x1 t1 | inr x2 t2 : T (T_Case)
```

我们在 `inl` 和 `inr` 中使用类型注解来简化类型关系，这与我们对函数所做的类似。

如果没有这些额外信息，例如，类型规则 T_Inl 将不得不说明，一旦我们证明 t1 是类型 T1 的元素，我们就可以推导出 inl t1 是任何类型 T2 的 T1 + T2 的元素。例如，我们可以推导出 inl 5 : Nat + Nat 和 inl 5 : Nat + Bool（以及无限多的其他类型）。这种特性（从技术上讲，类型唯一性的失败）将意味着，我们无法通过简单地“从下往上读取规则”来构建类型检查算法，就像我们对迄今为止看到的所有其他功能所做的那样。

处理此困难有多种方法。我们在此采用的一种简单方法——强制程序员在执行注入时显式注明求和类型的“另一侧”。这对程序员来说有点繁琐（因此实际语言会采用其他解决方案），但易于理解和形式化。

## 列表

我们所见的类型特征可以分为像 Bool 这样的基础类型，以及像 -> 和 * 这样的从旧类型构建新类型的类型构造子。另一个有用的类型构造子是 List。对于每种类型 T，类型 List T 描述了元素来自 T 的有限长度列表。

原则上，我们可以使用对、求和类型和递归类型来对列表进行编码。但为递归类型赋予语义并非易事。相反，我们将直接讨论列表的特殊情况。

下面我们给出了列表的语法、语义和类型规则。除了显式类型注释在 nil 上是强制性的且不能出现在 cons 上这一事实外，这些列表与我们在 Coq 中构建的列表基本相同。我们使用 lcase 来解构列表，以避免处理诸如“空列表的头是什么？”之类的问题。

例如，这里是一个计算数字列表前两个元素之和的函数：

```
\x:List Nat.
lcase x of nil => 0
  | a::x' => lcase x' of nil => a
        | b::x'' => a+b
```

### 语法：

```
t ::= Terms
| ...
| nil T
| cons t t
| lcase t of nil => t
  | x::xt => t
```

```
v ::=   Values
  | ...
  | nil T        nil value
  | cons v v     cons value
```

```
T ::=   Types
  | ...
  | List T       list of Ts
```

### 归约：

```
t1 --> t1'
----------------------------------- (ST_Cons1)
cons t1 t2 --> cons t1' t2

t2 --> t2'
----------------------------------- (ST_Cons2)
cons v1 t2 --> cons v1 t2'

t1 --> t1'
--------------------------------------------------------------------------- (ST_Lcase1)
(lcase t1 of nil t2 | xh::xt t3) -->
(lcase t1' of nil t2 | xh::xt t3)

--------------------------------------------------------------------------- (ST_LcaseNil)
(lcase nil T of nil t2 | xh::xt t3) -->
--> t2

--------------------------------------------------------------------------- (ST_LcaseCons)
(lcase (cons vh vt) of nil t2 | xh::xt t3) -->
--> [xh:=vh, xt:=vt]t3
```

### 类型检查：

```
----------------------------------- (T_Nil)
Gamma |- nil T : List T

Gamma |- t1 : T   Gamma |- t2 : List T
----------------------------------- (T_Cons)
Gamma |- cons t1 t2 : List T

Gamma |- t1 : List T1
Gamma |- t2 : T
(h : T1; t : List T1; Gamma) |- t3 : T
----------------------------------- (T_Lcase)
Gamma |- (lcase t1 of nil t2 | h::t t3) : T
```

## 一般递归

大多数编程语言（包括 Coq）中常见的另一个设施是定义递归函数的能力。例如，我们希望能够像这样定义阶乘函数：

```
fact = \x:Nat.
    test x=0 then 1 else x * (fact (pred x))
```

请注意，此绑定器的右侧提到了被绑定的变量——这是我们上面对 let 的形式化所不允许的。

直接形式化这种“递归定义”机制是可能的，但需要一些额外的努力：特别是，我们必须在步骤关系的定义中传递一个递归函数定义的“环境”。

这里有一种表示递归函数的另一种方式，它有点冗长但同样强大，并且更容易形式化：我们不编写递归定义，而是定义一个名为 fix 的固定点算子，在归约过程中根据需要执行右侧递归定义的“展开”。

例如，不写

```
fact = \x:Nat.
    test x=0 then 1 else x * (fact (pred x))
```

我们将写：

```
fact =
    fix
    (\f:Nat->Nat.
    \x:Nat.
    test x=0 then 1 else x * (f (pred x)))
```

我们可以按如下方式从前者推导出后者：

- 在 fact 定义的右侧，将对 fact 的递归引用替换为一个新变量 f。
- 在前面添加一个绑定 f 的抽象，并带有适当的类型注解。（因为我们用 f 代替 fact，fact 的类型为 Nat->Nat，所以我们应要求 f 具有相同的类型。）新抽象的类型为 (Nat->Nat) -> (Nat->Nat)。
- 将 fix 应用于此抽象。此应用的类型为 Nat->Nat。
- 将所有这些作为 fact 的普通 let 绑定的右侧。

其直觉是，传递给 fix 的高阶函数 f 是 fact 函数的生成器：如果将 f 应用于一个“近似” fact 期望行为直到某个数字 n 的函数（即，一个在输入小于或等于 n 时返回正确结果，但我们不关心它对大于 n 的输入做什么的函数），那么 f 将返回一个略好一点的 fact 近似——一个对最多 n+1 的输入返回正确结果的函数。将 fix 应用于此生成器将返回其固定点，即一个对所有输入 n 都给出期望行为的函数。

（此处的术语“固定点”用于与普通数学中完全相同的意义，其中



函数 f 的不动点是一个输入 x，使得 f(x) = x。这里，类型 (Nat -> Nat) -> (Nat -> Nat) 的函数 F 的不动点是一个类型 Nat -> Nat 的函数 f，使得 F f 的行为与 f 相同。)

### 语法：

```
t ::
  | ...
  | fix t             fixed-point operator
```

### 归约：

```
  t1 --> t1'
------------------- (ST_Fix1)
fix t1 --> fix t1'

--------------------------------- (ST_FixAbs)
fix (\x:T1.t2) --> [x:=fix (\x:T1.t2)] t2
```

### 类型化：

```
  Gamma   t1   T1 -> T1
------------------------- (T_Fix)
  Gamma   fix t1   T1
```

让我们看看 ST_FixAbs 是如何通过归约 fact 3 = fix F 3 来工作的，其中 F = (\f. \x. test x=0 then 1 else x * (f (pred x)))（为简洁起见，省略了类型注解）。

```
fix F 3
=> ST_FixAbs + ST_App1
   (\x. test x=0 then 1 else x * (fix F (pred x))) 3
=> ST_AppAbs
   test 3=0 then 1 else 3 * (fix F (pred 3))
=> ST_Test0_Nonzero
   3 * (fix F (pred 3))
=> ST_FixAbs + ST_Mult2
   3 * ((\x. test x=0 then 1 else x * (fix F (pred x))) (pred 3))
=> ST_PredNat + ST_Mult2 + ST_App2
   3 * ((\x. test x=0 then 1 else x * (fix F (pred x))) 2)
=> ST_AppAbs + ST_Mult2
   3 * (test 2=0 then 1 else 2 * (fix F (pred 2)))
=> ST_Test0_Nonzero + ST_Mult2
   3 * (2 * (fix F (pred 2)))
=> ST_FixAbs + 2 x ST_Mult2
   3 * (2 * ((\x. test x=0 then 1 else x * (fix F (pred x))) (pred 2)))
=> ST_PredNat + 2 x ST_Mult2 + ST_App2
   3 * (2 * ((\x. test x=0 then 1 else x * (fix F (pred x))) 1))
=> ST_AppAbs + 2 x ST_Mult2
   3 * (2 * (test 1=0 then 1 else 1 * (fix F (pred 1))))
=> ST_Test0_Nonzero + 2 x ST_Mult2
3 * (2 * (1 * (fix F (pred 1)))))
~~> ST_FixAbs + 3 x ST_Mult2
3 * (2 * (1 * (\x. test x=0 then 1 else x * (fix F (pred x))) (pred 1))))
~~> ST_PredNat + 3 x ST_Mult2 + ST_App2
3 * (2 * (1 * (\x. test x=0 then 1 else x * (fix F (pred x))) 0)))
~~> ST_AppAbs + 3 x ST_Mult2
3 * (2 * (1 * (test 0=0 then 1 else 0 * (fix F (pred 0)))))
~~> ST_Test0Zero + 3 x ST_Mult2
3 * (2 * (1 * 1))
~~> ST_MultNats + 2 x ST_Mult2
3 * (2 * 1)
~~> ST_MultNats + ST_Mult2
3 * 2
~~> ST_MultNats
6
```

需要注意的是，与 Coq 中的 Fixpoint 定义不同，没有什么能阻止使用 fix 定义的函数发散。

### 练习：1 星，标准，可选 (halve_fix)

将这个非正式的递归定义翻译成使用 fix 的定义：

```
halve =
\x:Nat.
  test x=0 then 0
  else test (pred x)=0 then 0
  else 1 + (halve (pred (pred x)))
(* FILL IN HERE *)
```

### 练习：1 星，标准，可选 (fact_steps)

写出术语 `fact 1` 归约到范式所经历的步骤序列（假设算术运算的常规归约规则）。

```
(* FILL IN HERE *)
```

对任何 `T`，能够形成类型 `T->T` 的函数的不动点这一能力有一些令人惊讶的后果。特别是，它意味着 *每个* 类型都由某个术语 inhabiting。要看到这一点，请注意，对于每个类型 `T`，我们可以定义术语

```
fix (\x:T.x)
```

根据 `T_Fix` 和 `T_Abs`，此术语具有类型 `T`。根据 `ST_FixAbs`，它反复归约到其自身。因此它是 T 的一个发散元素。

更有用的是，这里有一个使用 fix 定义两参数递归函数的示例：

```
equal =
  fix
    (\eq:Nat->Nat->Bool.
      \m:Nat. \n:Nat.
        test m=0 then iszero n
        else test n=0 then fls
        else eq (pred m) (pred n))
```

最后，这里有一个使用 fix 定义一对递归函数的示例（说明规则 T_Fix 中的类型 T₁ 不必是函数类型）：

```
evenodd =
  fix
    (\eo: (Nat->Bool * Nat->Bool).
      let e = \n:Nat. test n=0 then tru else eo.snd (pred n) in
      let o = \n:Nat. test n=0 then fls else eo.fst (pred n) in
      (e, o))
even = evenodd.fst
odd = evenodd.snd
```

## 记录

作为 STLC 基本扩展的最后一个示例，让我们简要地看看如何定义记录及其类型。直观地说，记录可以通过两个直接的推广从对获得：它们是 n 元的（而不仅仅是二元的），并且它们的字段通过标签（而不是位置）来访问。

语法：

```
t ::=             Terms
  | ...
  | {i1=t1, ..., in=tn}   record
  | t.i           projection

v ::=             Values
  | ...
  | {i1=v1, ..., in=vn}   record value

T ::=             Types
  | ...
  | {i1:T1, ..., in:Tn}   record type
```

从乘积的推广应该相当明显。但值得注意的是，我们实际写下的内容比我们在前面各节和章节中使用的非正式语法更加非正式：我们在几个地方使用了 "..." 来表示"任意数量的这些"，并且省略了通常的边界条件的明确说明，即记录的标签不应包含任何重复。

### 归约：

```
ti --> ti'
--------------------------------------- (ST_Rcd)
{i1=v1, ..., im=vm, in=ti , ...}
--> {i1=v1, ..., im=vm, in=ti', ... }
```

```
t1 --> t1'
------------------- (ST_Proj1)
t1.i --> t1'.i
```

```
({..., i=vi, ...}).i --> vi   (ST_ProjRcd)
```

同样，这些规则有点非正式。例如，第一条规则的意思是"如果 ti 是最左边的非值字段，并且 ti 归约到 ti'，那么整个记录归约..." 在最后一条规则中，意图是只有一个字段名为 i，并且所有其他字段都必须包含值。

### 类型化规则也很简单：

```
Gamma   t1   T1   ...   Gamma   tn   Tn
--------------------------------------- (T_Rcd)
Gamma   {i1=t1, ..., in=tn}   {i1:T1, ..., in:Tn}

Gamma   t   {..., i:Ti, ...}
--------------------------- (T_Proj)
Gamma   t.i   Ti
```

形式化上述定义有几种方法。

- 我们可以直接形式化语法形式和推理规则，尽可能贴近我们上面给出的形式。这在概念上很简单，如果我们要构建一个真正的编译器，这可能是我们想要做的（特别是，它将允许我们以程序员容易理解的形式打印错误消息）。但是，规则的正式版本不会很漂亮或易于处理，因为上面的所有 ... 都必须被替换为显式的量化或推导。出于这个原因，记录未包含在本章末尾的扩展练习中。（在这里非正式地讨论它们仍然有用，因为它们将帮助激励在我们进入 Sub 章节时向类型系统添加子类型。）

- 或者，我们可以寻找一种更平滑的记录表示方式——例如，一种二进制表示，一个构造函数用于空记录，另一个构造函数用于向现有记录添加单个字段，而不是一个单体构造函数一次构建整个记录。如果我们主要有兴趣研究带有记录的演算的元理论，这是正确的方法，因为它导致了干净优雅的定义和证明。Records 章展示了如何做到这一点。

- 最后，如果我们愿意，可以完全避免形式化记录，通过规定记录表示法只是涉及对和积类型的更复杂表达式的非正式简写。我们在下一节中概述了这种方法。

### 记录编码（可选）

让我们看看如何仅使用对和 `unit` 来编码记录。（这种巧妙的编码，以及它也可以扩展到具有子类型的系统的观察，归功于 Luca Cardelli。）

首先，请注意，我们可以使用嵌套对和 `unit` 值来编码任意大小的 *元组*。为了避免重载对表示法 `(t1, t2)`，我们将使用不带标签的花括号来写下元组，所以 `()` 是空元组，`(5)` 是单例元组，`(5, 6)` 是 2-元组（从道德上讲与对相同），`(5, 6, 7)` 是三元组，等等。

```
{ } ---> unit (t1, t2, ..., tn) ---> (t1, rest) where (t2, ..., tn) ---> trest
```

同样，我们可以使用嵌套积类型来编码元组类型：

```
{ } ---> Unit (T1, T2, ..., Tn) ---> T1 * TRest where (T2, ..., Tn) ---> TRest
```

从元组中投影字段的操作可以使用一系列第二投影后跟第一投影来编码：

```
t.0 ---> t.fst t.(n+1) ---> (t.snd).n
```

接下来，假设记录标签上存在某种全序，这样我们可以将每个标签与一个唯一的自然数关联。这个数字称为标签的 *位置*。例如，我们可以这样分配位置：

| 标签 | 位置 |
|------|------|
| a | 0 |
| b | 1 |
| c | 2 |
| ... | ... |
| bar | 1395 |
| ... | ... |
| foo | 4460 |
| ... | ... |

我们使用这些位置通过按位置对字段进行排序来将记录值编码为元组（即嵌套对）。例如：

```
{a=5,b=6} ---> (5, 6) {a=5,c=7} ---> (5,unit,7) {c=7,a=5} ---> {5,unit,7} {c=5,b=3} ---> (unit,3,5) {f=8,c=5,a=7} ---> {7,unit,5,unit,8} {f=8,c=5} ---> {unit,unit,5,unit,8}
```

请注意，每个字段都出现在与其标签关联的位置，元组的大小由位置最高的标签决定，并且我们用 `unit` 填充未使用的位置。

我们对记录类型也做完全相同的事情：

```
{a:Nat,b:Nat} ---> {Nat,Nat} {c:Nat,a:Nat} ---> {Nat,Unit,Nat} {f:Nat,c:Nat} ---> {Unit,Unit,Nat,Unit,Nat}
```

最后，记录投影被编码为从适当位置进行的元组投影：

```
t.l ---> t.(position of l)
```

不难检查，这种编码验证了记录原始 "直接" 表示的所有类型化规则。（归约规则 "几乎被验证" —— 不完全是，因为编码重新排序了字段。）

当然，如果我们碰巧使用带有标签 `foo` 的记录，这种编码效率不会很高，但是



事情其实并不像看起来那么糟糕：例如，如果我们假设编译器可以一次性看到整个程序，我们可以选择标签的编号，以便将较小的位置分配给最常用的标签。确实，有些工业编译器基本上就是这样做的！

## 变体（可选）

正如乘积可以推广到记录一样，和类型可以推广到称为变体的 n 元标记类型。我们可以写类似 <l1:T1, l2:T2, ... ln:Tn> 的内容，而不是 T1+T2，其中 l1,l2,... 是字段标签，既用于构建实例，也用作 case 分支标签。

这些 n 元变体为我们提供了几乎足够的机制，从零开始构建任意归纳数据类型（如列表和树）——唯一缺少的是允许在类型定义中进行递归的方法。我们不会在此介绍，但详细内容可以在许多教材中找到——例如，《类型与编程语言》[Pierce 2002]。

## 练习：形式化扩展

```
Module STLCExtended.
```

## 练习：3 星，标准 (STLC_definitions)

在这一系列练习中，你将形式化本章描述的一些扩展。我们已提供术语和类型语法所需的添加内容，并包含了一些示例，你可以用它们来测试定义，以确保它们按预期工作。你将填写其余定义，并相应地扩展所有证明。

为了让你入门，我们已提供以下内容的实现：

- 数字
- 和类型
- 列表
- 单位

你需要完成以下内容的实现：

- 对子
- let（涉及绑定）
- fix

一个好的策略是分两次逐个处理扩展，而不是试图在一次遍历中从头到尾通读文件。对于每个定义或证明，首先仔细阅读为你提供的部分，参考 Stlc 章节中的文本以获取高层直觉，并参考嵌入式注释以了解详细机制。

## 语法

```
Inductive ty : Type :=
  | Arrow : ty -> ty -> ty
  | Nat : ty
  | Sum : ty -> ty -> ty
  | List : ty -> ty
  | Unit : ty
  | Prod : ty -> ty -> ty.
```

```
Inductive tm : Type :=
  (* pure STLC *)
  | var : string -> tm
  | app : tm -> tm -> tm
  | abs : string -> ty -> tm -> tm

  (* numbers *)
  | const : nat -> tm
  | succ : tm -> tm
  | pred : tm -> tm
  | mult : tm -> tm -> tm
  | test0 : tm -> tm -> tm -> tm

  (* sums *)
  | inl : ty -> tm -> tm
  | inr : ty -> tm -> tm
  | tcase : tm -> string -> tm -> string -> tm -> tm
    (* i.e., case t0 of inl x1 -> t1 | inr x2 -> t2 *)

  (* lists *)
  | tnil : ty -> tm
  | tcons : tm -> tm -> tm
  | tlcase : tm -> tm -> string -> string -> tm -> tm
    (* i.e., lcase t1 of | nil -> t2 | x::y -> t3 *)

  (* unit *)
  | unit : tm
```

```
(* You are going to be working on the following extensions: *)

(* pairs *)
| pair : tm -> tm -> tm
| fst : tm -> tm
| snd : tm -> tm

(* let *)
| tlet : string -> tm -> tm -> tm -> tm
  (* i.e., let x = t1 in t2 *)

(* fix *)
| tfix : tm -> tm.
```

请注意，为了简洁，我们省略了布尔值，而是提供了一个将零测试和条件结合在一起的 test0 形式。也就是说，不再编写

test x = 0 then ... else ...

我们将编写：

test0 x then ... else ...

## 替换

```
Fixpoint subst (x : string) (s : tm) (t : tm) : tm :=
  match t with
  | (* pure STLC *)
    | var y =>
      if eqb_string x y then s else t
    | abs y T t1 =>
      abs y T (if eqb_string x y then t1 else (subst x s t1))
    | app t1 t2 =>
      app (subst x s t1) (subst x s t2)
  | (* numbers *)
    | const n =>
      const n
    | succ t1 =>
      succ (subst x s t1)
    | pred t1 =>
      pred (subst x s t1)
    | mult t1 t2 =>
      mult (subst x s t1) (subst x s t2)
    | test0 t1 t2 t3 =>
      test0 (subst x s t1) (subst x s t2) (subst x s t3)
  | (* sums *)
    | inl T t1 =>
      inl T (subst x s t1)
    | inr T t1 =>
      inr T (subst x s t1)
    | tcase t0 y1 t1 y2 t2 =>
      tcase (subst x s t0)
        y1 (if eqb_string x y1 then t1 else (subst x s t1))
        y2 (if eqb_string x y2 then t2 else (subst x s t2))
  | (* lists *)
    | tnil T =>
      tnil T
    | tcons t1 t2 =>
      tcons (subst x s t1) (subst x s t2)
    | tlcase t1 t2 y1 y2 t3 =>
      tlcase (subst x s t1) (subst x s t2) y1 y2
        (if eqb_string x y1 then
          t3
        else if eqb_string x y2 then t3
        else (subst x s t3))
  | (* unit *)
    | unit =>
      unit
  (* Complete the following cases. *)
  (* pairs *)
  (* FILL IN HERE *)
  (* let *)
  (* FILL IN HERE *)
  (* fix *)
  (* FILL IN HERE *)
  | _ t (* ... and delete this line when you finish the exercise *)
end.
```

Notation "'['' x ';=' s ']' t" := (subst x s t) (at level 20).

## 归约

接下来我们定义语言中的值。

```
Inductive value : tm -> Prop :=
  (* In pure STLC, function abstractions are values: *)
  | v_abs : x T11 t12,
      value (abs x T11 t12)
  (* Numbers are values: *)
  | v_nat : n1,
      value (const n1)
  (* A tagged value is a value: *)
  | v_inl : v T,
      value v ->
      value (inl T v)
  | v_inr : v T,
      value v ->
      value (inr T v)
  (* A list is a value iff its head and tail are values: *)
  | v_nil : T, value (tnil T)
  | v_cons : v1 vl,
      value v1 ->
      value vl ->
      value (tcons v1 vl)
  (* A unit is always a value *)
  | v_unit : value unit
  (* A pair is a value if both components are: *)
  | v_pair : v1 v2,
      value v1 ->
      value v2 ->
      value (pair v1 v2).
```

Hint Constructors value.

Reserved Notation "t1 '-->' t2" (at level 40).

```
Inductive step : tm -> tm -> Prop :=
  (* pure STLC *)
  | ST_AppAbs : x T11 t12 v2,
      value v2 ->
      (app (abs x T11 t12) v2) --> [x:=v2]t12
  | ST_App1 : t1 t1' t2,
      t1 --> t1' ->
      (app t1 t2) --> (app t1' t2)
  | ST_App2 : v1 t2 t2',
      value v1 ->
      t2 --> t2' ->
      (app v1 t2) --> (app v1 t2')
  (* numbers *)
  | ST_Succ1 : t1 t1',
      t1 --> t1' ->
      (succ t1) --> (succ t1')
  | ST_SuccNat : n1,
      (succ (const n1)) --> (const (S n1))
  | ST_Pred1 : t1 t1',
      t1 --> t1' ->
      (pred t1) --> (pred t1')
  | ST_PredNat : n1,
      (pred (const n1)) --> (const (pred n1))
  | ST_Mult1 : t1 t1' t2,
      t1 --> t1' ->
      (mult t1 t2) --> (mult t1' t2)
  | ST_Mult2 : v1 t2 t2',
      value v1 ->
      t2 --> t2' ->
      (mult v1 t2) --> (mult v1 t2')
  | ST_Multconsts : n1 n2,
      (mult (const n1) (const n2)) --> (const (mult n1 n2))
  | ST_Test01 : t1 t1' t2 t3,
      t1 --> t1' ->
      (test0 t1 t2 t3) --> (test0 t1' t2 t3)
  | ST_Test0Zero : t2 t3,
      (test0 (const 0) t2 t3) --> t2
  | ST_Test0Nonzero : n t2 t3,
      (test0 (const (S n)) t2 t3) --> t3
  (* sums *)
  | ST_Inl : t1 t1' T,
      t1 --> t1' ->
      (inl T t1) --> (inl T t1')
  | ST_Inr : t1 t1' T,
      t1 --> t1' ->
      (inr T t1) --> (inr T t1')
  | ST_Case : t0 t0' x1 x2 t2,
      t0 --> t0' ->
      (tcase t0 x1 t1 x2 t2) --> (tcase t0' x1 t1 x2 t2)
  | ST_CaseInl : v0 x1 t1 x2 t2 T,
      value v0 ->
      (tcase (inl T v0) x1 t1 x2 t2) --> [x1:=v0]t1
  | ST_CaseInr : v0 x1 t1 x2 t2 T,
      value v0 ->
      (tcase (inr T v0) x1 t1 x2 t2) --> [x2:=v0]t2
  (* lists *)
  | ST_Cons1 : t1 t1' t2,
      t1 --> t1' ->
      (tcons t1 t2) --> (tcons t1' t2)
  | ST_Cons2 : v1 t2 t2',
      value v1 ->
      t2 --> t2' ->
      (tcons v1 t2) --> (tcons v1 t2')
  | ST_Lcase1 : t1 t1' t2 x1 x2 t3,
      t1 --> t1' ->
      (tlcase t1 t2 x1 x2 t3) --> (tlcase t1' t2 x1 x2 t3)
  | ST_LcaseNil : T t2 x1 x2 t3,
      (tlcase (tnil T) t2 x1 x2 t3) --> t2
  | ST_LcaseCons : v1 v2 t2 x1 x2 t3,
      value v1 ->
      value v2 ->
      (tlcase (tcons v1 v2) t2 x1 x2 t3)
      --> (subst x2 v2 (subst x1 v1 t3))
  (* Add rules for the following extensions. *)
  (* pairs *)
  (* FILL IN HERE *)
  (* let *)
  (* FILL IN HERE *)
  (* fix *)
  (* FILL IN HERE *)
```

where "t1 '-->' t2" := (step t1 t2).

Notation multistep := (multi step).

Notation "t1 '-->*' t2" := (multistep t1 t2) (at level 40).

Hint Constructors step.

## 类型化

Definition context := partial_map ty.

接下来我们定义类型规则。这些规则几乎直接转录了上面所示的推理规则。

Reserved Notation "Gamma ' |- ' t '∈' T" (at level 40).





```coq
Inductive has_type : context -> tm -> ty -> Prop :=
(* Typing rules for pure STLC *)
| T_Var : forall Gamma x T,
  Gamma x = Some T ->
  Gamma (var x) T
| T_Abs : forall Gamma x T11 T12 t12,
  (update Gamma x T11) t12 T12 ->
  Gamma (abs x T11 t12) (Arrow T11 T12)
| T_App : forall T1 T2 Gamma t1 t2,
  Gamma t1 (Arrow T1 T2) ->
  Gamma t2 T1 ->
  Gamma (app t1 t2) T2

(* numbers *)
| T_Nat : forall Gamma n1,
  Gamma (const n1) Nat
| T_Succ : forall Gamma t1,
  Gamma t1 Nat ->
  Gamma (succ t1) Nat
| T_Pred : forall Gamma t1,
  Gamma t1 Nat ->
  Gamma (pred t1) Nat
| T_Mult : forall Gamma t1 t2,
  Gamma t1 Nat ->
  Gamma t2 Nat ->
  Gamma (mult t1 t2) Nat
| T_Test0 : forall Gamma t1 t2 t3 T1,
  Gamma t1 Nat ->
  Gamma t2 T1 ->
  Gamma t3 T1 ->
  Gamma (test0 t1 t2 t3) T1

(* sums *)
| T_Inl : forall Gamma t1 T1 T2,
  Gamma t1 T1 ->
  Gamma (tinl T1 t1) (Sum T1 T2)
| T_Inr : forall Gamma t2 T1 T2,
  Gamma t2 T2 ->
  Gamma (tinr T1 t2) (Sum T1 T2)
| T_Case : forall Gamma t0 x1 T1 t1 x2 T2 t2 T,
  Gamma t0 (Sum T1 T2) ->
  (update Gamma x1 T1) t1 T ->
  (update Gamma x2 T2) t2 T ->
  Gamma (tcase t0 x1 t1 x2 t2) T

(* lists *)
| T_Nil : forall Gamma T,
  Gamma (tnil T) (List T)
| T_Cons : forall Gamma t1 t2 T1,
  Gamma t1 T1 ->
  Gamma t2 (List T1) ->
  Gamma (tcons t1 t2) (List T1)
| T_Lcase : forall Gamma t1 t2 x1 x2 t3 T1 T2,
  Gamma t1 (List T1) ->
  Gamma t2 T2 ->
  (update (update Gamma x2 (List T1)) x1 T1) t3 T2 ->
  Gamma (tlcase t1 t2 x1 x2 t3) T2
(* unit *)
| T_Unit : forall Gamma,
  Gamma unit Unit
(* Add rules for the following extensions. *)
(* pairs *)
(* FILL IN HERE *)
(* let *)
(* FILL IN HERE *)
(* fix *)
(* FILL IN HERE *)
where "Gamma '|- t : T" := (has_type Gamma t T).
Hint Constructors has_type.
(* Do not modify the following line: *)
Definition manual_grade_for_extensions_definition : option (nat*string) := None.
```

### 练习：3 星，标准 (STLC_EXAMPLES)

本节展示了上述示例（以及更多示例）的形式化版本。

对于每个示例，取消证明的注释，并在实现了足够的定义使测试通过后，将 Admitted 替换为 Qed。

开头的示例侧重于特定功能；你可以使用这些示例来确保给定功能的定义合理，然后再继续扩展文件中后面与该功能相关的证明用例。后面的示例需要所有功能共同使用，因此你需要在所有定义填写完毕后再回头处理这些示例。

```coq
Module Examples.
```

## 预备知识

首先，让我们定义几个变量名：

```coq
Open Scope string_scope.
Notation x := "x".
Notation y := "y".
Notation a := "a".
Notation f := "f".
Notation g := "g".
Notation l := "l".
Notation k := "k".
Notation i1 := "i1".
Notation i2 := "i2".
Notation processSum := "processSum".
Notation n := "n".
Notation eq := "eq".
Notation m := "m".
Notation evenodd := "evenodd".
Notation even := "even".
Notation odd := "odd".
Notation eo := "e0".
```

接下来，有一点 Coq 技巧用于自动化类型推导的搜索。你不需要详细理解这部分内容——只需浏览一下，以便在将来需要对 auto 进行自定义扩展时知道该寻找什么。

以下 Hint 声明指出，每当 auto 遇到形如 (Gamma (app e1 e1) T) 的目标时，应考虑使用 eapply T_App，并为中间类型 T1 留下一个存在性变量，lcase 的情况类似。该变量将在搜索 e1 和 e2 的类型推导过程中被填充。我们还包含一个提示，在求解等式目标时“更加努力”；这对于自动化 T_Var 的使用很有用（T_Var 的前提包含一个等式）。

```coq
Hint Extern 2 (has_type _ (app _ _) _)
  apply T_App; auto.
Hint Extern 2 (has_type _ (tlcase _ _ _ _) _)
  apply T_Lcase; auto.
Hint Extern 2 (_ = _) compute; reflexivity.
```

## 数字

```coq
Module Numtest.
```

(* test0 (pred (succ (pred (2 * 0))) then 5 else 6 *)

```coq
Definition test0 :=
  test0
  (pred
    (succ
      (pred
        (mult
          (const 2)
          (const 0)))))
  (const 5)
  (const 6).
```

```coq
Example typechecks :
  empty ⊢ test0 Nat.
Proof.
  unfold test0.
(* This typing derivation is quite deep, so we need
to increase the max search depth of auto from the
default 5 to 10. *)
  auto 10.
(* FILL IN HERE *) Admitted.
```

```coq
Example numtest_reduces :
  test0 -->* const 5.
Proof.
(* *)
  unfold test0. normalize.
(* *)
(* FILL IN HERE *) Admitted.
End Numtest.
```

## 乘积类型

```coq
Module Prodtest.
```

(* ((5,6),7).fst.snd *)

```coq
Definition test :=
  snd
  (fst
    (pair
      (pair
        (const 5)
        (const 6))
      (const 7)).

Example typechecks :
  empty ⊢ test Nat.
Proof. unfold test. auto 15. (* FILL IN HERE *) Admitted.
(* GRADE_THEOREM 0.25: typechecks *)

Example reduces :
  test -->* const 6.
Proof.
(* *)
  unfold test. normalize.
(* *)
(* FILL IN HERE *) Admitted.
(* GRADE_THEOREM 0.25: reduces *)
End Prodtest.
```

## let

```coq
Module LetTest.
```

```coq
(* let x = pred 6 in succ x *)
Definition test :=
  tlet
    x
    (pred (const 6))
    (succ (var x)).

Example typechecks :
  empty ⊢ test Nat.
Proof. unfold test. eauto 15. (* FILL IN HERE *) Admitted.
(* GRADE_THEOREM 0.25: typechecks *)

Example reduces :
  test -->* const 6.
Proof.
(*
   unfold test. normalize.
   *)
(* FILL IN HERE *) Admitted.
(* GRADE_THEOREM 0.25: reduces *)

End LetTest.
```

## 和类型

```coq
Module Sumtest1.
```

(* case (inl Nat 5) of
   inl x => x
 | inr y => y *)

```coq
Definition test :=
  tcase (tinl Nat (const 5))
    x (var x)
    y (var y).

Example typechecks :
  empty ⊢ test Nat.
Proof. unfold test. eauto 15. (* FILL IN HERE *) Admitted.

Example reduces :
  test -->* (const 5).
Proof.
(*
   unfold test. normalize.
   *)
(* FILL IN HERE *) Admitted.

End Sumtest1.

Module Sumtest2.

(* let processSum =
   \x:Nat+Nat.
   case x of
   inl n => n
   inr n => test0 n then 1 else 0 in
   (processSum (inl Nat 5), processSum (inr Nat 5)) *)

Definition test :=
  tlet
    processSum
    (abs x (Sum Nat Nat)
      (tcase (var x)
        n (var n)
        n (test0 (var n) (const 1) (const 0))))
    (pair
      (app (var processSum) (tinl Nat (const 5)))
      (app (var processSum) (tinr Nat (const 5)))).

Example typechecks :
  empty ⊢ test (Prod Nat Nat).

Proof. unfold test. eauto 15. (* FILL IN HERE *) Admitted.

Example reduces :
  test -->* (pair (const 5) (const 0)).

Proof.
(*
   unfold test. normalize.
   *)
(* FILL IN HERE *) Admitted.

End Sumtest2.
```

## 列表

```coq
Module ListTest.
```

(* let l = cons 5 (cons 6 (nil Nat)) in
   lcase l of
   nil => 0
 | x::y => x*x *)

```coq
Definition test :=
  tlet l
    (tcons (const 5) (tcons (const 6) (tnil Nat)))
    (tlcase (var l)
      (const 0)
      x y (mult (var x) (var x))).

Example typechecks :
  empty ⊢ test Nat.

Proof. unfold test. eauto 20. (* FILL IN HERE *) Admitted.

Example reduces :
  test -->* (const 25).

Proof.
(*
   unfold test. normalize.
   *)
(* FILL IN HERE *) Admitted.
End ListTest.
```

## fix

```coq
Module FixTest1.
```

(* fact := fix
   (\f:nat->nat.
   \n:nat.
   test a=0 then 1 else a * (f (pred a))) *)

```coq
Definition fact :=
  tfix
  (abs f (Arrow Nat Nat)
    (abs a Nat
      (test0
        (var a)
        (const 1)
        (mult
          (var a)
          (app (var f) (pred (var a))))))).
```

(警告：你可能能够对 fact 进行类型检查，但仍可能有一些规则是错误的！)

```coq
Example typechecks :
  empty |- fact (Arrow Nat Nat).
Proof. unfold fact. auto 10. (* FILL IN HERE *) Admitted.
(* GRADE_THEOREM 0.25: typechecks *)

Example reduces :
  (app fact (const 4)) -->* (const 24).
Proof.
(*
   unfold fact. normalize.

   *)
(* FILL IN HERE *) Admitted.
(* GRADE_THEOREM 0.25: reduces *)
End FixTest1.
```

```coq
Module FixTest2.
```

(* map :=
   \g:nat->nat.
   fix
   (\f:nat->nat.
   \l:nat.
   case l of
   =>
   | x::l -> (g x)::(f l)) *)

```coq
Definition map :=
  abs g (Arrow Nat Nat)
  (tfix
    (abs f (Arrow (List Nat) (List Nat))
      (abs l (List Nat)
        (tlcase (var l)
          (tnil Nat)
          x l (tcons (app (var g) (var x)))
          (app (var f) (var l)))))).
```

```coq
Example typechecks :
  empty ⊢ map
  (Arrow (Arrow Nat Nat)
  (Arrow (List Nat)
  (List Nat))).
Proof. unfold map. auto 10. (* FILL IN HERE *) Admitted.
(* GRADE_THEOREM 0.25: typechecks *)

Example reduces :
  app (app map (abs a Nat (succ (var a))))
  (tcons (const 1) (tcons (const 2) (tnil Nat)))
  -->* (tcons (const 1) (tcons (const 2) (tnil Nat))).
Proof.
(*
   unfold map. normalize.
   *)
(* FILL IN HERE *) Admitted.
(* GRADE_THEOREM 0.25: reduces *)
End FixTest2.
```

```coq
Module FixTest3.
```
(* equal =
   fix
   (\eq:Nat->Nat->Bool.
   \m:Nat. \n:Nat.
   test0 m then (test0 n then 1 else 0)
   else test0 n then 0
   else eq (pred m) (pred n)) *)

```coq
Definition equal :=
  tfix
  (abs eq (Arrow Nat (Arrow Nat Nat))
    (abs m Nat
      (abs n Nat
        (test0 (var m)
          (test0 (var n) (const 1) (const 0))
          (test0 (var n)
            (const 0)
            (app (app (var eq)
              (pred (var m)))
              (pred (var n)))))))).
```

```coq
Example typechecks :
  empty ⊢ equal (Arrow Nat (Arrow Nat Nat)).
Proof. unfold equal. auto 10. (* FILL IN HERE *) Admitted.
(* GRADE_THEOREM 0.25: typechecks *)

Example reduces :
  (app (app equal (const 4)) (const 4)) -->* (const 1).
Proof.
(*
   unfold equal. normalize.
```




)
(* 在此处填充 *) 承认。
(* GRADE_THEOREM 0.25: 归约 *)

```
Example reduces2 :
  (app (app equal (const 4)) (const 5)) -->* (const 0).
Proof.
  (* unfold equal. normalize. *)
  (* FILL IN HERE *) Admitted.
End FixTest3.
```

```
Module FixTest4.

(* let evenodd =
   fix
     (\eo: (Nat->Nat * Nat->Nat).
       let e = \n:Nat. test0 n then 1 else eo.snd (pred n) in
       let o = \n:Nat. test0 n then 0 else eo.fst (pred n) in
       (e,o)
     in
   let even = evenodd.fst in
   let odd = evenodd.snd in
   (even 3, even 4)
*)
```

```
Definition eotest :=
  tlet evenodd
    (tfix
      (abs eo (Prod (Arrow Nat Nat) (Arrow Nat Nat))
        (pair
          (abs n Nat
            (test0 (var n)
              (const 1)
              (app (snd (var eo)) (prd (var n)))))
          (abs n Nat
            (test0 (var n)
              (const 0)
              (app (fst (var eo)) (prd (var n)))))))
    (tlet even (fst (var evenodd))
      (tlet odd (snd (var evenodd))
        (pair
          (app (var even) (const 3))
          (app (var even) (const 4))))).
```

```
Example typechecks :
  empty eotest (Prod Nat Nat).
Proof. unfold eotest. eauto 30. (* FILL IN HERE *) Admitted.
(* GRADE_THEOREM 0.25: typechecks *)

Example reduces :
  eotest -->* (pair (const 0) (const 1)).
Proof.
  (* unfold eotest. normalize. *)
  (* FILL IN HERE *) Admitted.
```

```
(* GRADE_THEOREM 0.25: reduces *)
End FixTest4.
End Examples.
```

## 类型的属性

这个扩展系统的进展和保存证明与纯 STLC 基本相同（当然，当然更长）。

### 进展

### 练习：3 星，标准 (STLC_progress)

完成进展的证明。

定理：假设 empty |- t : T。那么要么 1. t 是一个值，要么 2. 对于某个 t'，t --> t'。

证明：对给定的类型推导进行归纳。

```
Theorem progress : forall t T,
  empty |- t : T ->
  value t \/ t', t --> t'.
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_progress : option (nat*string) := None.
```

### 上下文不变性

### 练习：3 星，标准 (STLC_context_invariance)

完成 appears_free_in 的定义，以及 context_invariance 和 free_in_context 的证明。

```
Inductive appears_free_in : string -> tm -> Prop :=
  | afi_var : forall x,
      appears_free_in x (var x)
  | afi_app1 : forall t1 t2,
      appears_free_in x t1 -> appears_free_in x (app t1 t2)
  | afi_app2 : forall t1 t2,
      appears_free_in x t2 -> appears_free_in x (app t1 t2)
  | afi_abs : forall x y T1 T2,
      y <> x ->
  appears_free_in x t12 ->
  appears_free_in x (abs y T11 t12)
(* numbers *)
| afif_succ : forall x t,
  appears_free_in x t ->
  appears_free_in x (scc t)
| afif_pred : forall x t,
  appears_free_in x t ->
  appears_free_in x (prd t)
| afif_mult1 : forall x t1 t2,
  appears_free_in x t1 ->
  appears_free_in x (mlt t1 t2)
| afif_mult2 : forall x t1 t2,
  appears_free_in x t2 ->
  appears_free_in x (mlt t1 t2)
| afif_test01 : forall x t1 t2 t3,
  appears_free_in x t1 ->
  appears_free_in x (test0 t1 t2 t3)
| afif_test02 : forall x t1 t2 t3,
  appears_free_in x t2 ->
  appears_free_in x (test0 t1 t2 t3)
| afif_test03 : forall x t1 t2 t3,
  appears_free_in x t3 ->
  appears_free_in x (test0 t1 t2 t3)
(* sums *)
| afif_inl : forall x t T,
  appears_free_in x t ->
  appears_free_in x (tinl T t)
| afif_inr : forall x t T,
  appears_free_in x t ->
  appears_free_in x (tinr T t)
| afif_case0 : forall x t0 x1 x2 t2,
  appears_free_in x ->
  appears_free_in x (tcase t0 x1 t1 x2 t2)
| afif_case1 : forall x t0 x1 t1 x2 t2,
  x1 <> x ->
  appears_free_in x t1 ->
  appears_free_in x (tcase t0 x1 t1 x2 t2)
| afif_case2 : forall x t0 x1 t1 x2 t2,
  x2 <> x ->
  appears_free_in x t2 ->
  appears_free_in x (tcase t0 x1 t1 x2 t2)
(* lists *)
| afif_cons1 : forall x t1 t2,
  appears_free_in x t1 ->
  appears_free_in x (tcons t1 t2)
| afif_cons2 : forall x t1 t2,
  appears_free_in x t2 ->
  appears_free_in x (tcons t1 t2)
| afi_lcase1 : forall x t1 t2 Y1 Y2 t3,
  appears_free_in x t1 ->
  appears_free_in x (tlcase t1 t2 Y1 Y2 t3)
| afi_lcase2 : forall x t1 t2 Y1 Y2 t3,
  appears_free_in x t2 ->
  appears_free_in x (tlcase t1 t2 Y1 Y2 t3)
| afi_lcase3 : forall x t1 t2 Y1 Y2 t3,
  Y1 <> x ->
  Y2 <> x ->
  appears_free_in x t3 ->
  appears_free_in x (tlcase t1 t2 Y1 Y2 t3)
```

```
(* Add rules for the following extensions. *)

(* pairs *)
(* FILL IN HERE *)
(* let *)
(* FILL IN HERE *)
(* fix *)
(* FILL IN HERE *)
.
```

提示：构造子 appears_free_in。

引理 context_invariance：forall Gamma Gamma' t S，
  Gamma |- t : S ->
  (forall x, appears_free_in x t -> Gamma x = Gamma' x) ->
  Gamma' |- t : S。

引理 free_in_context：forall x t T Gamma，
  appears_free_in x t ->
  Gamma |- t : T ->
  forall T', Gamma x = Some T'。

```
(* Do not modify the following line: *)
Definition manual_grade_for_context_invariance : option (nat*string) := None.
```

### 替换

### 练习：2 星，标准 (STLC_subst_preserves_typing)

完成 substitution_preserves_typing 的证明。

```
Lemma substitution_preserves_typing : forall Gamma X U v t S,
  (update Gamma X U) |- t : S ->
  empty |- v : U ->
  Gamma |- ([x:=v]t) : S.
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_substitution_preserves_typing : option (nat*string) := None.
```

### 保存

### 练习：3 星，标准 (STLC_preservation)

完成保存的证明。

```
Theorem preservation : forall t t' T,
  empty |- t : T ->
  t --> t' ->
  empty |- t' : T.
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_preservation : option (nat*string) := None.
```

End STLCExtended。

(* 2019 年 2 月 7 日 星期四 20:09:25 EST *)

## 子类型

```
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Strings.String.
From PLF Require Import Maps.
From PLF Require Import Types.
From PLF Require Import Smallstep.
```

### 概念

我们现在转向研究 _子类型_，这是支持面向对象编程风格所需的关键特性。

### 一个激励性的示例

假设我们正在编写一个涉及以下定义的两个记录类型的程序：

```
Person = {name:String, age:Nat}
Student = {name:String, age:Nat, gpa:Nat}
```

在带有记录的简单类型 lambda 演算中，项

```
(\r:Person. (r.age)+1) {name="Pat", age=21, gpa=1}
```

无法进行类型检查，因为它将一个想要两字段记录的函数应用于实际提供三个字段的参数，而 `T_App` 规则要求所应用函数的定义域类型必须与参数类型精确匹配。

但这很荒谬：我们传递给函数一个比它需要的 _更好_ 参数！

函数体对其记录参数 `r` 可能做的唯一事情就是从中投影字段 `age`：类型不允许其他任何操作，额外的 `gpa` 字段的存在与否完全没有区别。

因此，直觉上，这个函数似乎应该可以应用于任何至少具有 age 字段的记录值。

更一般地说，具有更多字段的记录在任何上下文中都 "至少和只包含这些字段子集的记录一样好"，这意味着属于更长记录类型的任何值都可以 _安全地_ 用于任何期望较短记录类型的上下文中。

如果上下文期望具有较短类型的东西，但我们实际上给它一个具有较长类型的东西，则不会发生任何不好的事情（正式地说，程序不会卡住）。

这里起作用的原则称为子类型。我们说“S 是 T 的子类型”，写作 S <: T，如果类型 S 的值可以安全地用于任何期望类型 T 值的上下文中。子类型的概念不仅适用于记录，还适用于语言中的所有类型构造子——函数、对子等。

安全替换原则：

- S 是 T 的子类型，写作 S <: T，如果类型 S 的值可以安全地用于任何期望类型 T 值的上下文中。

### 子类型与面向对象语言

子类型在许多编程语言中起着根本作用——特别是，它与面向对象语言中的子类化概念密切相关。

Java、C# 等语言中的对象可以被视为一个记录，其中一些字段是函数（“方法”），另一些字段是数据值（“字段”或“实例变量”）。

调用对象 o 上的方法 m 并传入一些参数 a1 . . an，大致包括将 o 的 m 字段投影出来并将其应用于 a1 . . an。

对象的类型称为类——或者在某些语言中称为接口。

它描述了对象提供哪些方法和哪些数据字段。

类和接口通过子类和子接口关系相关联。

属于子类（或子接口）的对象需要提供超类（或超接口）对象的所有方法和字段，此外可能还提供更多。

子类的对象可以替代超类的对象这一事实提供了一种灵活性，这对于组织复杂库非常有用。

例如，像 Java 的 Swing 框架这样的 GUI 工具包可能会定义一个名为 Component 的抽象接口，它收集了所有具有可在屏幕上显示并与用户交互的图形表示的对象的公共字段和方法，例如典型 GUI 中的按钮、复选框和滚动条。

现在，仅依赖此公共接口的方法可以应用于这些对象中的任何一个。

当然，真正的面向对象语言除了这些之外还包含许多其他特性。

例如，字段可以被更新。

字段和方法可以被声明为私有。

类可以提供在构造对象时使用的初始化器。

子类中的代码可以通过继承与超类中的代码协作。

类可以具有静态方法和字段。

等等，等等。

为了在此保持简单，我们不会处理这些问题中的任何一个——事实上，我们甚至不会再谈论对象或类。

（如果您感兴趣，[Pierce 2002] 中有大量讨论。）

相反，我们将在 STLC 的简化环境中研究子类/子接口关系背后的核心概念。

### 子类型规则



本章的目标是为简单类型 lambda 演算（包含 MoreStlc 中的一些基本扩展）添加子类型。这包括两个步骤：

- 定义类型之间的二元子类型关系。
- 丰富类型关系以考虑子类型。

第二步实际上非常简单。我们只向类型关系添加一条规则：所谓的子含规则：

```
Gamma t S   S <: T
-------------------
Gamma t T (T_Sub)
```

这条规则直观上说，可以“忘记”我们关于某个项的一些知识。

例如，我们可能知道 t 是一个带有两个字段的记录（例如，S = {x : A -> A, y : B -> B}），但选择忘记其中一个字段（T = {y : B -> B}）以便可以将 t 传递给只需要单字段记录的函数。

## 子类型关系

第一步——定义关系 S <: T——才是关键所在。让我们来看看其定义中的每个子句。

### 结构规则

首先，我们强加两个与任何特定类型构造子无关的“结构规则”：一条传递性规则，直观上说，如果 S 比 U 更好（更丰富、更安全），且 U 比 T 更好，那么 S 比 T 更好...

```
S <: U   U <: T
----------------
S <: T (S_Trans)
```

...以及一条自反性规则，因为任何类型 T 肯定和它本身一样好：

```
-------
T <: T (S_Refl)
```

### 积类型

现在我们逐个考虑各个类型构造子，从积类型开始。如果一对的每个组件都是另一对的子类型，则我们认为前一对是后一对的子类型。

```
S1 <: T1   S2 <: T2
--------------------
S1 * S2 <: T1 * T2 (S_Prod)
```

### 箭头类型

箭头类型的子类型规则稍微不那么直观。假设我们有函数 f 和 g，它们的类型如下：

```
f : C -> Student
g : (C -> Person) -> D
```

也就是说，f 是一个产出 Student 类型记录的函数，而 g 是一个（高阶）函数，它期望其参数是一个产出 Person 类型记录的函数。还假设 Student 是 Person 的子类型。那么应用 g f 是安全的，尽管它们的类型并不精确匹配，因为 g 对 f 能做的唯一事情就是将其应用于某个参数（类型为 C）；结果实际上会是一个 Student，而 g 期望的是一个 Person，但这是安全的，因为 g 之后能做的唯一事情就是投影出它所知道的两个字段（name 和 age），这些字段肯定会存在于现有字段中。

这个例子表明，箭头类型的子类型规则应该指出，如果两个箭头类型的结果类型存在子类型关系，那么这两个箭头类型就存在子类型关系：

```
S2 <: T2
---------------- (S_Arrow_Co)
S1 -> S2 <: S1 -> T2
```

我们可以将此推广，以允许两个箭头类型的参数也存在子类型关系：

```
T1 <: S1   S2 <: T2
------------------- (S_Arrow)
S1 -> S2 <: T1 -> T2
```

但请注意，参数类型是“反向”的子类型：为了得出 S1->S2 是 T1->T2 的子类型的结论，必须是 T1 是 S1 的子类型。箭头构造子在其第一个参数上据说是逆变的，在第二个参数上是协变的。

这里有一个说明这一点的例子：

```
f : Person -> C
g : (Student -> C) -> D
```

应用 g f 是安全的，因为 g 的函数体对 f 能做的唯一事情就是将其应用于某个 Student 类型的参数。由于 f 要求记录具有（至少）Person 的字段，这总是可行的。因此，Person -> C 是 Student -> C 的子类型，因为 Student 是 Person 的子类型。

直观上讲，如果我们有一个类型为 S1->S2 的函数 f，那么我们知道 f 接受 S1 类型的元素；显然，f 也会接受 S1 的任何子类型 T1 的元素。f 的类型还告诉我们它返回 S2 类型的元素；我们也可以将这些结果视为属于 S2 的任何超类型 T2。也就是说，任何类型为 S1->S2 的函数 f 也可以被视为具有类型 T1->T2。

### 记录类型

### 记录类型的子类型是什么？

基本直觉是，用一个“更大”的记录代替一个“更小”的记录总是安全的。也就是说，给定一个记录类型，添加额外字段总会产生一个子类型。如果某些代码期望一个带有字段 `x` 和 `y` 的记录，那么它接收一个带有字段 `x`、`y` 和 `z` 的记录是完全安全的：`z` 字段将被简单地忽略。例如，

```
{name:String, age:Nat, gpa:Nat} <: {name:String, age:Nat}
{name:String, age:Nat} <: {name:String}
{name:String} <: {}
```

这被称为记录的“宽度子类型”。

我们还可以通过将记录类型中某个字段的类型替换为其子类型来创建该记录类型的子类型。如果某些代码期望一个带有类型为 `T` 的字段 `x` 的记录，只要 `S` 是 `T` 的子类型，它就会很高兴接受一个带有类型为 `S` 的字段 `x` 的记录。例如，

```
{x:Student} <: {x:Person}
```

这被称为“深度子类型”。

最后，尽管记录类型的字段按特定顺序编写，但顺序并不重要。例如，

```
{name:String, age:Nat} <: {age:Nat, name:String}
```

这被称为“置换子类型”。

我们可以将这些要求形式化为记录的单个子类型规则，如下所示：

```
jk in j1..jn,
ip in i1..im, such that
jk=ip and Sp <: Tk
{i1:S1...im:Sm} <: {j1:T1...jn:Tn} (S_Rcd)
```

也就是说，左边的记录应该具有右边记录的所有字段标签（可能还有更多），而公共字段的类型应存在子类型关系。

然而，这条规则相当笨重且难以阅读，因此通常被分解为三个更简单的规则，可以使用 S_Trans 组合起来以达到所有相同的效果。

首先，在记录类型末尾添加字段会产生一个子类型：

```
n > m
{i1:T1...in:Tn} <: {i1:T1...im:Tm} (S_RcdWidth)
```

我们可以使用 S_RcdWidth 丢弃多字段记录的后面字段而保留前面字段，例如表明 {age:Nat, name:String} <: {age:Nat}。

其次，子类型可以应用于复合记录类型的组件内部：

```
S1 <: T1 ... Sn <: Tn
{i1:S1...in:Sn} <: {i1:T1...in:Tn} (S_RcdDepth)
```

例如，我们可以一起使用 S_RcdDepth 和 S_RcdWidth 来表明

```
{y:Student, x:Nat} <: {y:Person}.
```

第三，子类型可以重新排序字段。例如，我们希望 `{name:String, gpa:Nat, age:Nat} <: Person`。（我们还没有完全做到这一点：仅使用 `S_RcdDepth` 和 `S_RcdWidth`，我们只能从记录的*末尾*丢弃字段。）所以我们添加：

```
<i1:S1...in:Sn> is a permutation of <j1:T1...jn:Tn>
(i1:S1...in:Sn) <: (j1:T1...jn:Tn) (S_RcdPerm)
```

值得注意的是，完整的语言设计可能会选择不采用所有这些子类型规则。例如，在 Java 中：

- 每个类成员（字段或方法）都可以分配一个单一索引，在子类中添加成员时在“右侧”添加新索引（即，类没有置换）。
- 一个类可以实现多个接口——所谓的接口“多重继承”（即，允许接口进行置换）。
- 在 Java 的早期版本中，子类不能更改其超类方法的参数或结果类型（即，没有深度子类型或没有箭头子类型，具体取决于你如何看待它）。

### 练习：2 星，标准，推荐 (arrow_sub_wrong)

假设我们错误地将箭头类型两侧都定义为协变的子类型：

```
S1 <: T1   S2 <: T2
-------------------
S1 -> S2 <: T1 -> T2 (S_Arrow_wrong)
```

给出具有以下类型的函数 f 和 g 的具体示例...

```
f : Student -> Nat
g : (Person -> Nat) -> Nat
```

... 使得应用 g f 在执行过程中会卡住。（使用非正式语法。无需正式证明应用会卡住。）

```
(* Do not modify the following line: *)
Definition manual_grade_for_arrow_sub_wrong : option (nat*string) :=
None.
```

### Top

最后，为子类型关系提供一个最大元素是很方便的——一个位于所有其他类型之上且被所有（类型正确的）值所包含的类型。我们通过向语言添加一个名为 Top 的新类型常量，以及一个将其置于子类型关系中所有其他类型之上的子类型规则来实现这一点：

S <: Top
(S_Top)

Top 类型是 Java 和 C# 中 Object 类型的类比。

## 摘要

总之，我们通过从纯 STLC（基于某组基础类型）开始，然后……来构建带子类型的 STLC。

- 添加基础类型 Top，
- 添加子类型规则

```
Gamma   t   S   S <: T
-------------------
Gamma   t   T
(T_Sub)
```

到类型关系中，并

- 定义子类型关系如下：

```
S <: U   U <: T
----------------
S <: T
(S_Trans)
```

```
-----------
T <: T
(S_Refl)
```

```
-------
S <: Top
(S_Top)
```

```
S1 <: T1   S2 <: T2
-------------------
S1 * S2 <: T1 * T2
(S_Prod)
```

```
T1 <: S1   S2 <: T2
-------------------
S1 -> S2 <: T1 -> T2
(S_Arrow)
```

```
n > m
-------------------
{i1:T1...in:Tn} <: {i1:T1...im:Tm}
(S_RcdWidth)
```

```
S1 <: T1 ... Sn <: Tn
-------------------
{i1:S1...in:Sn} <: {i1:T1...in:Tn}
(S_RcdDepth)
```

```
{i1:S1...in:Sn} is a permutation of {j1:T1...jn:Tn}
---------------------------------------------------
{i1:S1...in:Sn} <: {j1:T1...jn:Tn}
(S_RcdPerm)
```

## 练习

### 练习：1 星，标准，可选 (subtype_instances_tf_1)

假设我们有类型 S、T、U 和 V，且 S <: T 以及 U <: V。那么以下哪些子类型断言为真？在每个断言后写出 true 或 false。（此处的 A、B 和 C 是 Bool、Nat 等基础类型。）

- T→S <: T→S
- Top→U <: S→Top
- (C→C) → (A*B) <: (C→C) → (Top*B)
- T→T→U <: S→S→V
- (T→T)→U <: (S→S)→V
- ((T→S)→T)→U <: ((S→T)→S)→V
- S*V <: T*U

### 练习：2 星，标准 (subtype_order)

以下类型恰好在子类型关系下形成线性序：

- Top
- Top → Student
- Student → Person
- Student → Top
- Person → Student

请将这些类型按从最具体到最一般的顺序排列。

类型 Top→Top→Student 在这个序列中的位置在哪里？也就是说，请说明 Top → (Top → Student) 与上述五种类型各自的关系。它可能与其中一些无关。

```
(* Do not modify the following line: *)
Definition manual_grade_for_subtype_order : option (nat*string) :=
None.
```

### 练习：1 星，标准 (subtype_instances_tf_2)

以下哪些陈述为真？在每个陈述后写出 true 或 false。

```
S T,
S <: T →
S→S <: T→T

S,
S <: A→A →
T,
S = T→T   T <: A
```

```
S T1 T2,
(S <: T1 -> T2) ->
S1 S2,
S = S1 -> S2 T1 <: S1 S2 <: T2
```

```
S,
S <: S→S
```

```
S,
S→S <: S
```

```
S T1 T2,
S <: T1*T2 ->
S1 S2,
S = S1*S2 S1 <: T1 S2 <: T2
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_subtype_instances_tf_2 : option (nat*string) := None.
```

### 练习：1 星，标准 (subtype_concepts_tf)

以下哪些陈述为真，哪些为假？

- 存在一个类型是所有其他类型的超类型。
- 存在一个类型是所有其他类型的子类型。
- 存在一个对类型是所有其他对类型的超类型。
- 存在一个对类型是所有其他对类型的子类型。
- 存在一个箭头类型是所有其他箭头类型的超类型。
- 存在一个箭头类型是所有其他箭头类型的子类型。
- 子类型关系中存在不同类型的无限下降链——即，类型的无限序列 S0、S1 等，使得所有 Si 互不相同，且每个 S(i+1) 都是 Si 的子类型。
- 子类型关系中存在不同类型的无限上升链——即，类型的无限序列 S0、S1 等，使得所有 Si 互不相同，且每个 S(i+1) 都是 Si 的超类型。

```
(* Do not modify the following line: *)
Definition manual_grade_for_subtype_concepts_tf : option (nat*string) := None.
```

### 练习：2 星，标准 (proper_subtypes)

以下陈述是真还是假？简要说明你的答案。（此处 Base n 表示一个基础类型，其中 n 是表示基础类型名称的字符串。参见下面的语法部分。）

```
T,
~(T = Bool   n, T = Base n) ->
S,
S <: T   S <> T
```

```
(* Do not modify the following line: *)
```

```
Definition manual_grade_for_proper_subtypes : option (nat*string) :=
```

```
None.
```

### 练习：2 星，标准 (small_large_1)

- 以下断言为真所需的最小类型 T 是什么（“最小”在子类型关系中）？（假设我们在基础类型中有 Unit，以及该类型的常量 unit。）

```
empty  (\p:T*Top. p.fst) ((\z:A.z), unit)  A→A
```

- 使同一断言为真的最大类型 T 是什么？

```
(* Do not modify the following line: *)
```

```
Definition manual_grade_for_small_large_1 : option (nat*string) :=
```

```
None.
```

### 练习：2 星，标准 (small_large_2)

- 以下断言为真所需的最小类型 T 是什么？

```
empty  (\p:(A→A * B→B). p) ((\z:A.z), (\z:B.z))  T
```

- 使同一断言为真的最大类型 T 是什么？

```
(* Do not modify the following line: *)
```

```
Definition manual_grade_for_small_large_2 : option (nat*string) :=
```

```
None.
```

### 练习：2 星，标准，可选 (small_large_3)

- 以下断言为真所需的最小类型 T 是什么？

```
a:A \p:(A*T). (p.snd) (p.fst) (a, \z:A.z) A
```

- 使同一断言为真的_最大_类型 T 是什么？

### 练习：2 星，标准 (small_large_4)

- 以下断言为真所需的_最小_类型 T 是什么？

```
S,
empty (\p:(A*T). (p.snd) (p.fst)) S
```

- 使同一断言为真的_最大_类型 T 是什么？

```
(* Do not modify the following line: *)
Definition manual_grade_for_small_large_4 : option (nat*string) := None.
```

### 练习：2 星，标准 (smallest_1)

以下断言为真所需的_最小_类型 T 是什么？

```
S t,
empty (\x:T. x x) t S
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_smallest_1 : option (nat*string) := None.
```

### 练习：2 星，标准 (smallest_2)

以下断言为真所需的_最小_类型 T 是什么？

```
empty (\x:Top. x) (\z:A.z) , (\z:B.z) T
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_smallest_2 : option (nat*string) := None.
```

### 练习：3 星，标准，可选 (count_supertypes)

记录类型 {x:A, y:C→C} 有多少个超类型？也就是说，有多少个不同的类型 T 满足 {x:A, y:C→C} <: T？（如果两种类型的写法不同，则我们认为它们不同，即使它们互为子类型。例如，{x:A, y:B} 和 {y:B, x:A} 是不同的。）

### 练习：2 星，标准 (pair_permutation)

乘积类型的子类型规则

```
S1 <: T1   S2 <: T2
------------------- (S_Prod)
S1*S2 <: T1*T2
```

直观上对应于记录的“深度”子类型规则。延续这一类比，我们可以考虑添加一个“置换”规则

```
T1*T2 <: T2*T1
```

用于乘积类型。这是个好主意吗？简要解释原因。

```
(* Do not modify the following line: *)
Definition manual_grade_for_pair_permutation : option (nat*string) :=
None.
```

## 正式定义

形式化我们上面讨论的大部分所需定义——特别是语言的语法和运行语义——与我们在上一章中看到的相同。我们只需用子类型规则扩展类型关系，并为子类型关系添加一个新的归纳式定义。让我们先处理相同的部分。

## 核心定义

## 语法

在本章剩余部分，我们仅形式化基础类型、布尔值、箭头类型、Unit 和 Top，省略记录类型并将乘积类型留作练习。为了更有趣的示例，我们将添加一组任意的基础类型，如 String、Float 等。（由于它们仅用于示例，我们不会费心为这些基础类型添加任何操作，但可以轻松地这样做。）

```
Inductive ty : Type :=
  | Top : ty
  | Bool : ty
  | Base : string → ty
  | Arrow : ty → ty → ty
  | Unit : ty
.
```


```
Inductive tm : Type :=
  | var : string -> tm
  | app : tm -> tm -> tm
  | abs : string -> ty -> tm -> tm
  | tru : tm
  | fls : tm
  | test : tm -> tm -> tm -> tm
  | unit : tm
.
```

## 替换

替换的定义与纯 STLC 中的完全相同。

```
Fixpoint subst (x:string) (s:tm) (t:tm) : tm :=
  match t with
  | var y =>
    if eqb_string x y then s else t
  | abs y T t1 =>
    abs y T (if eqb_string x y then t1 else (subst x s t1))
  | app t1 t2 =>
    app (subst x s t1) (subst x s t2)
  | tru =>
    tru
  | fls =>
    fls
  | test t1 t2 t3 =>
    test (subst x s t1) (subst x s t2) (subst x s t3)
  | unit =>
    unit
end.
```

Notation "'[! x ':= s ']' t" := (subst x s t) (at level 20).

## 归约

同样，值属性和步关系的定义。

```
Inductive value : tm -> Prop :=
  | v_abs : x T t,
    value (abs x T t)
  | v_true :
    value tru
  | v_false :
    value fls
  | v_unit :
    value unit
.
```

Hint Constructors value.

Reserved Notation "t1 '-->' t2" (at level 40).

```
Inductive step : tm -> tm -> Prop :=
  | ST_AppAbs : x T t12 v2,
    value v2 ->
    (app (abs x T t12) v2) --> [x:=v2]t12
  | ST_App1 : t1 t1' t2,
    t1 --> t1' ->
    (app t1 t2) --> (app t1' t2)
  | ST_App2 : v1 t2 t2',
    value v1 ->
    t2 --> t2' ->
    (app v1 t2) --> (app v1 t2')
  | ST_TestTrue : t1 t2,
    (test tru t1 t2) --> t1
  | ST_TestFalse : t1 t2,
    (test fls t1 t2) --> t2
  | ST_Test : t1 t1' t2 t3,
    t1 --> t1' ->
    (test t1 t2 t3) --> (test t1' t2 t3)
where "t1 --> t2" := (step t1 t2).
```

Hint Constructors step.

## 子类型

现在我们来到有趣的部分。我们首先定义子类型关系，并开发其一些重要的技术性质。

子类型的定义正是我们在激励性讨论中勾勒的那样。

```
Reserved Notation "T '<:' U" (at level 40).
```

```
Inductive subtype : ty -> ty -> Prop :=
  | S_Refl : T,
    T <: T
  | S_Trans : S U T,
    S <: U ->
    U <: T ->
    S <: T
  | S_Top : S,
    S <: Top
  | S_Arrow : S1 S2 T1 T2,
    T1 <: S1 ->
    S2 <: T2 ->
    (Arrow S1 S2) <: (Arrow T1 T2)
where "T '<:' U" := (subtype T U).
```

请注意，我们不需要为基础类型（Bool 和 Base）制定任何特殊规则：它们自动是自身的子类型（通过 S_Refl）和 Top 的子类型（通过 S_Top），这正是我们想要的全部。

Hint Constructors subtype.

Module Examples.

Open Scope string_scope.
Notation x := "x".
Notation y := "y".
Notation z := "z".

Notation A := (Base "A").
Notation B := (Base "B").
Notation C := (Base "C").

Notation String := (Base "String").
Notation Float := (Base "Float").
Notation Integer := (Base "Integer").

Example subtyping_example_0 :
  (Arrow C Bool) <: (Arrow C Top).
(* C->Bool <: C->Top *)
Proof. auto. Qed.

## 练习：2 星，标准，可选 (subtyping_judgements)

（在完成向语言中添加产品类型之前，请先将此练习标记为 Admitted — 请参阅练习 products — 至少直到文件中的此点）。

回顾一下，在 MoreStlc 章节中，可选部分“编码记录”描述了如何将记录编码为对。使用这种编码，定义表示以下记录类型的对类型：

```
Person := { name : String }
Student := { name : String ; gpa : Float }
Employee := { name : String ; ssn : Integer }
```

Definition Person : ty
(* REPLACE THIS LINE WITH ":= _your_definition_ ." *). Admitted.
Definition Student : ty
(* REPLACE THIS LINE WITH ":= _your_definition_ ." *). Admitted.
Definition Employee : ty
(* REPLACE THIS LINE WITH ":= _your_definition_ ." *). Admitted.

现在使用子类型关系的定义来证明以下内容：

Example sub_student_person :
  Student <: Person.
Proof.
(* FILL IN HERE *) Admitted.

Example sub_employee_person :
  Employee <: Person.
Proof.
(* FILL IN HERE *) Admitted.

以下事实在 Coq 中大多容易证明。为了从练习中获得最大收益，请确保你也理解如何在纸上证明它们！

## 练习：1 星，标准，可选 (subtyping_example_1)

```
Example subtyping_example_1 :
  (Arrow Top Student) <: (Arrow (Arrow C C) Person).
  (* Top->Student <: (C->C)->Person *)
Proof with eauto.
  (* FILL IN HERE *) Admitted.
```

## 练习：1 星，标准，可选 (subtyping_example_2)

```
Example subtyping_example_2 :
  (Arrow Top Person) <: (Arrow Person Top).
  (* Top->Person <: Person->Top *)
Proof with eauto.
  (* FILL IN HERE *) Admitted.

End Examples.
```

## 类型化

类型化关系的唯一变化是添加了子化规则 T_Sub。

Definition context := partial_map ty.

Reserved Notation "Gamma '|-' t '∈' T" (at level 40).

```
Inductive has_type : context → tm → ty → Prop :=
  (* Same as before *)
  | T_Var : ∀ Gamma x T,
      Gamma x = Some T →
      Gamma ⊢ var x T
  | T_Abs : ∀ Gamma x T11 T12 t12,
      (x ⊢ T11 ; Gamma) ⊢ t12 T12 →
      Gamma ⊢ abs x T11 t12 Arrow T11 T12
  | T_App : ∀ T1 T2 Gamma t1 t2,
      Gamma ⊢ t1 Arrow T1 T2 →
      Gamma ⊢ t2 T1 →
      Gamma ⊢ app t1 t2 T2
  | T_True : ∀ Gamma,
      Gamma ⊢ tru Bool
  | T_False : ∀ Gamma,
      Gamma ⊢ fls Bool
  | T_Test : ∀ t1 t2 t3 T Gamma,
      Gamma ⊢ t1 Bool →
      Gamma ⊢ t2 T →
      Gamma ⊢ t3 T →
      Gamma ⊢ test t1 t2 t3 T
  | T_Unit : ∀ Gamma,
      Gamma ⊢ unit Unit
  (* New rule of subsumption *)
  | T_Sub : ∀ Gamma t S T,
      Gamma ⊢ t S ->
      S <: T ->
      Gamma ⊢ t T
where "Gamma '|-' t '∈' T" := (has_type Gamma t T).
```

Hint Constructors has_type.

以下提示帮助 auto 和 eauto 构造类型化推导。它们仅在少数几个地方使用，但很好地说明了 auto 在稍多编程后能做什么。有关提示的更多信息，请参见 UseAuto 章节。

```
Hint Extern 2 (has_type _ (app _ _) _)
apply T_App; auto.
Hint Extern 2 (_ = _) compute; reflexivity.
Module Examples2.
Import Examples.
```

在向语言中添加产品类型后，执行以下练习。对于每个非正式的类型化判断，将其作为 Coq 中的正式语句编写并证明它。

## 练习：1 星，标准，可选 (typing_example_0)

```
(* empty ((\\z:A.z), (\\z:B.z))
(A->A * B->B) *)
(* FILL IN HERE *)
```

## 练习：2 星，标准，可选 (typing_example_1)

```
(* empty (\\x:(Top * B->B). x.snd) ((\\z:A.z), (\\z:B.z))
B->B *)
(* FILL IN HERE *)
```

## 练习：2 星，标准，可选 (typing_example_2)

```
(* empty (\\z:(C->C)->(Top * B->B). (z (\\x:C.x)).snd)
(\\z:C->C. ((\\z:A.z), (\\z:B.z)))
B->B *)
(* FILL IN HERE *)
```

End Examples2.

## 性质

我们想要检查的系统基本性质与以往相同：进展和保存。与 STLC 的引用扩展（References 章节）不同，我们不需要更改这些性质的陈述来考虑子类型。但是，它们的证明确实变得稍微复杂一些。

## 子类型的反演引理

在研究类型化关系的性质之前，我们需要建立子类型关系的一些关键结构性质：

- Bool 是 Bool 的唯一子类型，并且
- 每个箭头类型的子类型本身也是箭头类型。

这些被称为反演引理，因为它们在证明中起着与内置 inversion 策略类似的作用：给定存在某个子类型语句 S <: T 的推导的假设，以及对 S 和/或 T 的形状的一些约束，每个反演引理都会推理这个推导必须是什么样子，以便告诉我们关于 S 和 T 的形状以及它们各部分之间存在子类型关系的更多信息。

## 练习：2 星，标准，可选 (sub_inversion_Bool)

```
Lemma sub_inversion_Bool : U,
  U <: Bool ->
  U = Bool.
```

## 练习：3 星，标准 (sub_inversion_arrow)

```
Lemma sub_inversion_arrow : U V1 V2,
  U <: Arrow V1 V2 ->
  ∃ U1 U2,
  U = Arrow U1 U2 /\ V1 <: U1 /\ U2 <: V2.
```

## 规范形式

进展定理的证明——即一个类型正确的非值项总是可以采取一步——不需要太大改变：我们只需要一个小的改进。当我们考虑术语是应用 t1 t2 且 t1 和 t2 都是值的情况时，我们需要知道 t1 具有 lambda 抽象的形式，以便我们可以应用



## 练习：3 星，标准，可选（箭头类型的规范形式）

```
Lemma canonical_forms_of_arrow_types : forall Gamma s T1 T2,
Gamma |- s : Arrow T1 T2 ->
value s ->
exists x S1 s2,
s = abs x S1 s2.
```

同样，类型 Bool 的规范形式是常量 tru 和 fls。

```
Lemma canonical_forms_of_Bool : forall Gamma s,
Gamma |- s : Bool ->
value s ->
s = tru \/ s = fls.
```

## 进展

进展的证明现在与纯 STLC 中的证明类似，只是在几个地方我们调用了规范形式引理...

> 定理（进展）：对于任何项 t 和类型 T，如果 empty |- t T，那么 t 是一个值或者存在某个项 t' 使得 t --> t'。

> 证明：设 t 和 T 已知，且 empty |- t T。对类型推导进行归纳。

T_Abs、T_Unit、T_True 和 T_False 的情况是直接的，因为抽象、单元、tru 和 fls 已经是值。T_Var 的情况是空的，因为变量在空上下文中不能被类型化。剩下的情况更有趣：

- 如果类型推导的最后一步使用规则 T_App，那么存在项 t1、t2 和类型 T1、T2，使得 t = t1 t2，T = T2，empty |- t1 T1 -> T2，且 empty |- t2 T1。而且，根据归纳假设，要么 t1 是值，要么它可以步进；要么 t2 是值，要么它可以步进。有三种可能性需要考虑：

- 假设存在某个项 t1' 使得 t1 |-> t1'。那么根据 ST_App1，t1 t2 |-> t1' t2。

- 假设 t1 是值且存在某个项 t2' 使得 t2 |-> t2'。那么根据规则 ST_App2，t1 t2 |-> t1 t2'，因为 t1 是值。

- 最后，假设 t1 和 t2 都是值。根据箭头类型的规范形式引理，我们知道 t1 的形式为 λ x:S1.s2，其中 x、S1 和 s2 某些值。但是，(λ x:S1.s2) t2 |-> [x:=t2]s2 根据 ST_AppAbs，因为 t2 是值。

- 如果推导的最后一步使用规则 T_Test，那么存在项 t1、t2 和 t3，使得 t = test t1 then t2 else t3，且 empty |- t1 Bool，empty |- t2 T，empty |- t3 T。而且，根据归纳假设，要么 t1 是值，要么它可以步进。

- 如果 t1 是值，那么根据布尔值的规范形式引理，要么 t1 = tru，要么 t1 = fls。在这两种情况下，t 都可以步进，使用规则 ST_TestTrue 或 ST_TestFalse。

- 如果 t1 可以步进，那么 t 也可以步进，使用规则 ST_Test。

- 如果推导的最后一步由 T_Sub 完成，那么存在类型 S 使得 S <: T 且 empty |- t S。所需结果正是类型子推导的归纳假设。

正式：

```
Theorem progress : forall t T,
  empty |- t T ->
  value t \/ exists t', t --> t'.
```

## 类型化的反演引理

保持性定理的证明在加入子类型化后也变得稍微复杂一些。原因是，与上面的“子类型化的反演引理”一样，在纯 STLC 中有许多关于类型化关系的事实直接来自定义（正式地说：可以直接从反演策略获得），但在存在子类型化时需要真正的证明，因为存在多种方式来推导相同的 has_type 语句。

下面的反演引理告诉我们，如果我们有一个关于某个类型化语句 Gamma |- abs x S1 . t2 : T 的推导，且其主项是抽象，那么必定存在某个子推导为体 t2 赋予类型。

*引理：如果 Gamma |- abs x S1 . t2 : T，那么存在类型 S2，使得 x:S1; Gamma |- t2 : S2 且 S1 -> S2 <: T。*

（注意，引理并*不*说“那么 T 本身是箭头类型”——这很诱人，但是错误的！）

证明：设 Gamma、x、S1、t2 和 T 已知，如所述。对 Gamma |- abs x S1 . t2 : T 的推导进行归纳。情况 T_Var、T_App 是空的，因为那些规则不能用于为语法抽象赋予类型。

- 如果推导的最后一步是使用 T_Abs，那么存在类型 T12 使得 T = S1 -> T12 且 x:S1; Gamma |- t2 : T12。选取 T12 作为 S2 就得到了我们需要的：S1 -> T12 <: S1 -> T12 由 S_Refl 得出。

- 如果推导的最后一步是使用 T_Sub，那么存在类型 S 使得 S <: T 且 Gamma |- abs x S1 . t2 : S。类型子推导的归纳假设告诉我们存在某个类型 S2，使得 S1 -> S2 <: S 且 x:S1; Gamma |- t2 : S2。选取类型 S2 就得到了我们需要的，因为 S1 -> S2 <: T 然后由 S_Trans 得出。

### 正式：

```
Lemma typing_inversion_abs : forall Gamma x S1 t2 T,
Gamma |- (abs x S1 t2) : T ->
exists S2,
Arrow S1 S2 <: T /\
(x:S1; Gamma) |- t2 : S2.
```

### 同样...

```
Lemma typing_inversion_var : forall Gamma x T,
Gamma |- (var x) : T ->
exists S,
Gamma x = Some S /\ S <: T.
```

```
Lemma typing_inversion_app : forall Gamma t1 t2 T2,
Gamma |- (app t1 t2) : T2 ->
exists T1,
Gamma |- t1 : Arrow T1 T2 /\
Gamma |- t2 : T1.
```

```
Lemma typing_inversion_true : forall Gamma T,
Gamma |- tru : T ->
Bool <: T.
```

```
Lemma typing_inversion_false : forall Gamma T,
Gamma |- fls : T ->
Bool <: T.
```

```
Lemma typing_inversion_if : forall Gamma t1 t2 t3 T,
Gamma |- (test t1 t2 t3) : T ->
Gamma |- t1 : Bool /\
Gamma |- t2 : T /\
Gamma |- t3 : T.
```

```
Lemma typing_inversion_unit : forall Gamma T,
Gamma |- unit : T ->
Unit <: T.
```

类型化的反演引理以及箭头类型之间子类型化的反演引理可以打包成一个有用的“组合引理”，告诉我们下面实际需要的确切内容。

```
Lemma abs_arrow : forall x S1 s2 T1 T2,
empty |- (abs x S1 s2) : Arrow T1 T2 ->
T1 <: S1 /\
(x:S1; empty) |- s2 : T2.
```

## 上下文不变性

上下文不变性引理遵循与纯 STLC 中相同的模式。

```
Inductive appears_free_in : string -> tm -> Prop :=
| afi_var : forall x,
appears_free_in x (var x)
| afi_appl : forall x t1 t2,
appears_free_in x t1 -> appears_free_in x (app t1 t2)
| afi_app2 : forall x t1 t2,
appears_free_in x t2 -> appears_free_in x (app t1 t2)
| afi_abs : forall x y T11 t12,
y <> x ->
appears_free_in x t12 ->
appears_free_in x (abs y T11 t12)
| afi_test1 : forall x t1 t2 t3,
appears_free_in x t1 ->
appears_free_in x (test t1 t2 t3)
| afi_test2 : forall x t1 t2 t3,
appears_free_in x t2 ->
appears_free_in x (test t1 t2 t3)
| afi_test3 : forall x t1 t2 t3,
appears_free_in x t3 ->
appears_free_in x (test t1 t2 t3)
```

```
Hint Constructors appears_free_in.
Lemma context_invariance : forall Gamma Gamma' t S,
Gamma |- t : S ->
(forall x, appears_free_in x t -> Gamma x = Gamma' x) ->
Gamma' |- t : S.
Lemma free_in_context : forall x t T Gamma,
appears_free_in x t ->
Gamma |- t : T ->
exists T', Gamma x = Some T'.
```

## 替换

替换引理的证明沿用与纯 STLC 相同的思路。唯一显著的变化是，有几个地方，我们不再使用内置的反演策略，而是需要使用上面证明过的反演引理，从关于子项良好类型化的假设中提取结构信息。

```
Lemma substitution_preserves_typing : forall Gamma x U v t S,
(x:U; Gamma) |- t : S ->
empty |- v : U ->
Gamma |- [x:=v]t : S.
```

## 保持性

保持性的证明现在与早期章节几乎相同，在适当的地方使用替换引理，并再次使用上面的反演引理从类型化假设中提取结构信息。

定理（保持性）：如果 t、t' 是项，T 是类型，使得 empty |- t : T 且 t --> t'，那么 empty |- t' : T。

证明：设 t 和 T 已知，使得 empty |- t : T。我们对这个类型推导的结构进行归纳，保持 t' 一般。T_Abs、T_Unit、T_True 和 T_False 的情况是空的，因为抽象和常量不会步进。T_Var 的情况也是空的，因为上下文是空的。

- 如果推导的最后一步由 T_App 完成，那么存在项 t1 和 t2 以及类型 T1 和 T2，使得 t = t1 t2，T = T2，empty |- t1 : T1 -> T2，且 empty |- t2 : T1。

根据步进关系的定义，t1 t2 有三种步进方式。情况 ST_App1 和 ST_App2 立即由类型化的归纳假设得出。





子推导和一次 T_App 的使用。
假设相反，t1 t2 通过 ST_AppAbs 步进。则 t1 = \x:S.t12，其中 S 为某个类型，t12 为某个项，且 t' = [x:=t2]t12。
根据引理 abs_arrow，我们有 T1 <: S 且 x:S1 |- t12 : T2。随后根据替换引理（substitution_preserves_typing），可得 empty [x:=t2] t12 T2，正如所期望。

- 如果推导的最后一步使用规则 T_Test，则存在项 t1、t2 和 t3，使得 t = test t1 then t2 else t3，且 empty t1 Bool，empty t2 T，empty t3 T。此外，根据归纳假设，如果 t1 步进到 t1'，则 empty t1' : Bool。需考虑三种情况，具体取决于使用哪个规则来证明 t --> t'。

- 如果 t --> t' 通过规则 ST_Test，则 t' = test t1' then t2 else t3，且 t1 --> t1'。根据归纳假设，empty t1' Bool，因此根据 T_Test 得到 empty t' T。

- 如果 t --> t' 通过规则 ST_TestTrue 或 ST_TestFalse，则 t' = t2 或 t' = t3，且 empty t' T 由假设直接得出。

- 如果推导的最后一步由 T_Sub 完成，则存在类型 S，使得 S <: T 且 empty t S。该结果直接由类型推导子推导的归纳假设以及 T_Sub 的应用得出。

```
Theorem preservation : t → T',
empty t T →
t --> t' →
empty t' T.
```

## 通过积与 Top 的记录

此 STLC 与子类型化形式化为了简洁省略了记录类型。如果我们希望更严肃地处理它们，则有两种选择。

首先，我们可以将它们视为核心语言的一部分，为其编写适当的语法、类型和子类型化规则。章节 RecordSub 展示了此扩展的工作原理。

另一方面，如果我们将它们视为在解析器中去糖的派生形式，则不需要任何新规则：我们只需检查现有的积类型和 Unit 类型子类型化规则是否通过此编码产生合理的记录子类型化规则。为此，我们只需对先前描述的编码做一处小改动：在元组编码中不再使用 Unit 作为基础情况，在记录编码中不再使用 Unit 作为“不关心”占位符，而是使用 Top。因此：

```
{a:Nat, b:Nat} ----> {Nat, Nat} i.e., (Nat, (Nat, Top))
```

{c:Nat, a:Nat} ---> {Nat,Top,Nat}  i.e., (Nat, (Top,(Nat,Top)))

The encoding of record values doesn't change at all. It is easy (and instructive) to check that the subtyping rules above are validated by the encoding.

## 练习

### 练习：2 星，标准（变体）

本题的每个部分都建议了一种更改带 Unit 和子类型化的 STLC 定义的不同方法。（这些更改不是累加的：每个部分都从原始语言开始。）在每个部分中，列出哪些属性（进展、保存、两者或都不）变为错误。如果某个属性变为错误，请给出反例。

- 假设我们添加以下类型规则：
  Gamma |- t : S1->S2
  S1 <: T1   T1 <: S1   S2 <: T2
  -------------------------------
  Gamma |- t : T1->T2   (T_Funny1)

- 假设我们添加以下归约规则：
  unit --> (\x:Top. x)   (ST_Funny21)

- 假设我们添加以下子类型化规则：
  Unit <: Top->Top   (S_Funny3)

- 假设我们添加以下子类型化规则：
  Top->Top <: Unit   (S_Funny4)

- 假设我们添加以下归约规则：
  (unit t) --> (t unit)   (ST_Funny5)

- 假设我们添加相同的归约规则和一个新的类型规则：
  (unit t) --> (t unit)   (ST_Funny5)
  empty   unit   Top->Top   (T_Funny6)

- 假设我们将箭头子类型化规则更改为：

```
S_1 <: T_1   S_2 <: T_2
--------------------- (S_Arrow)
  S_1 -> S_2 <: T_1 -> T_2
```

(* 不要修改以下行： *)
Definition manual_grade_for_variations : option (nat*string) := None.

### 练习：添加积

向我们已定义的系统中添加对、投影和积类型是一件相对简单的事情。通过修改上述定义和证明来执行此扩展：

- 将对、第一和第二投影以及积类型的构造函数添加到 `ty` 和 `tm` 的定义中，并相应地扩展周围定义（参考章节 MoreSTLC）：
  - 值关系
  - 替换
  - 操作语义
  - 类型关系

- 使用以下规则扩展子类型化关系：

```
S_1 <: T_1   S_2 <: T_2
--------------------- (S_Prod)
  S_1 * S_2 <: T_1 * T_2
```

- 扩展进展、保存及其所有支持引理的证明，以处理新的构造。（您还需要添加几个全新的引理。）

```
(* FILL IN HERE *)
```

(* 不要修改以下行： *)
Definition manual_grade_for_products : option (nat*string) := None.

```
(* Fri Feb 8 06:31:30 EST 2019 *)
```

## 类型检查

### STLC 的类型检查器

STLC 的 has_type 关系定义了项属于某个类型（在某个上下文中）的含义。但它本身并未提供检查项是否良好类型化的算法。

幸运的是，定义 has_type 的规则是语法导向的——也就是说，对于语言的每种语法形式，只有一条规则可用于为该形式的项赋予类型。这使得将类型规则转换为类型检查函数的子句变得简单直接，该函数接受一个项和一个上下文，并返回项的类型或指示该项不可类型化。

本简短章节构建了这样的函数并证明了其正确性。

```
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Bool.Bool.
From PLF Require Import Maps.
From PLF Require Import Smallstep.
From PLF Require Import Stlc.
From PLF Require Import MoreStlc.
Module STLCtypes.
Export STLC.
```

### 比较类型

首先，我们需要一个函数来比较两个类型是否相等...

```
Fixpoint eqb_ty (T1 T2:ty) : bool :=
  match T1,T2 with
  | Bool, Bool => true
  | Arrow T11 T12, Arrow T21 T22 =>
    andb (eqb_ty T11 T21) (eqb_ty T12 T22)
  | _, _ => false
  end.
```

... 并且我们需要建立 eqb_ty 返回的布尔结果与其输入相等这一逻辑命题之间通常的双向联系。

```
Lemma eqb_ty_refl : forall T1,
eqb_ty T1 T1 = true.
```

```
Lemma eqb_ty_eq : forall T1 T2,
eqb_ty T1 T2 = true -> T1 = T2.
```

```
End STLCtypes.
```

### 类型检查器

类型检查器通过遍历给定项的结构来工作，返回 Some T 或 None。每次我们进行递归调用以找出子项的类型时，都需要对结果进行模式匹配以确保它们不是 None。此外，在 app 情况下，我们使用模式匹配来提取函数箭头类型的左右两侧（如果函数的类型不是某些 T11 和 T12 的 Arrow T11 T12，则失败）。

```
Module FirstTry.
Import STLCtypes.

Fixpoint type_check (Gamma : context) (t : tm) : option ty :=
  match t with
  | var x => Gamma x
  | abs T11 t12 =>
    match type_check (update Gamma x T11) t12 with
    | Some T12 => Some (Arrow T11 T12)
    | _ => None
    end
  | app t1 t2 =>
    match type_check Gamma t1, type_check Gamma t2 with
    | Some (Arrow T11 T12), Some T2 =>
      if eqb_ty T11 T2 then Some T12 else None
    | _, _ => None
    end
  | tru => Some Bool
  | fls => Some Bool
  | test guard t f =>
    match type_check Gamma guard with
    | Some Bool =>
      match type_check Gamma t, type_check Gamma f with
      | Some T1, Some T2 =>
        if eqb_ty T1 T2 then Some T1 else None
      | _ => None
      end
    | None => None
    end
  end.
End FirstTry.
```

### 旁白：改进记法

在考虑此算法的属性之前，让我们以更清晰的方式再次写出它，使用 Haskell 风格的“单子”记法来简化选项的管道处理。首先，我们定义一个记法来组合两个可能失败的（即返回选项的）计算：

```
Notation "x <- e1 ;; e2" := (match e1 with
  | Some x => e2
  | None => None
end)
(right associativity, at level 60).
```

其次，我们将 return 和 fail 定义为 Some 和 None 的同义词：

```
Notation "'return' e" := (Some e) (at level 60).
Notation "'fail'" := None.
```

```
Module STLCChecker.
Import STLCtypes.
```

现在我们可以使用这些记法以更具命令式风格的方式编写相同的类型检查函数。

```
Fixpoint type_check (Gamma : context) (t : tm) : option ty :=
  match t with
  | var x =>
    match Gamma x with
    | Some T => return T
    | None => fail
    end
  | abs x T11 t12 =>
    T12 <- type_check (update Gamma x T11) t12 ;;
    return (Arrow T11 T12)
  | app t1 t2 =>
    T1 <- type_check Gamma t1 ;;
    T2 <- type_check Gamma t2 ;;
    match T1 with
    | Arrow T T
```




```
if eqb_ty T11 T2 then return T12 else fail
| _ => fail
end
| true => return Bool
| false => return Bool
| test guard t1 t2 =>
Tguard <- type_check Gamma guard ;;
T1 <- type_check Gamma t1 ;;
T2 <- type_check Gamma t2 ;;
match Tguard with
| Bool => if eqb_ty T1 T2 then return T1 else fail
| _ => fail
end
end.
```

## 属性

要验证类型检查算法的正确性，我们证明它对于原始的 has_type 关系是健全且完备的——也就是说，type_check 和 has_type 定义的是同一个偏函数。

> Theorem type_checking_sound : forall Gamma t T,
> type_check Gamma t = Some T -> has_type Gamma t T.

> Theorem type_checking_complete : forall Gamma t T,
> has_type Gamma t T -> type_check Gamma t = Some T.

End STLCChecker.

## 练习

## 练习：5 星，标准 (typechecker_extensions)

在本练习中，我们将扩展类型检查器以处理 MoreStlc 章节中讨论的扩展特性。你的任务是填充以下内容中省略的情况。

```
Module TypecheckerExtensions.
(* Do not modify the following line: *)
Definition manual_grade_for_type_checking_sound : option (nat*string)
:= None.
```

## 类型检查：STLC 的类型检查器

```
(* Do not modify the following line: *)
Definition manual_grade_for_type_checking_complete : option
(nat*string) := None.
Import MoreStlc.
Import STLCExtended.
Fixpoint eqb_ty (T1 T2 : ty) : bool :=
match T1,T2 with
| Nat, Nat => true
| Unit, Unit => true
| Arrow T11 T12, Arrow T21 T22 => andb (eqb_ty T11 T21) (eqb_ty T12 T22)
| Prod T11 T12, Prod T21 T22 => andb (eqb_ty T11 T21) (eqb_ty T12 T22)
| Sum T11 T12, Sum T21 T22 => andb (eqb_ty T11 T21) (eqb_ty T12 T22)
| List T11, List T21 => eqb_ty T11 T21
| _, _ => false
end.
Lemma eqb_ty_refl : forall T1,
eqb_ty T1 T1 = true.
Proof.
intros T1.
induction T1; simpl;
try reflexivity;
try (rewrite IHT1_1; rewrite IHT1_2; reflexivity);
try (rewrite IHT1; reflexivity). Qed.
Lemma eqb_ty__eq : forall T1 T2,
eqb_ty T1 T2 = true -> T1 = T2.
Proof.
intros T1.
induction T1; intros T2 Hbeq; destruct T2; inversion Hbeq;
try reflexivity;
try (rewrite andb_true_iff in H0; inversion H0 as [Hbeq1 Hbeq2];
apply IHT1_1 in Hbeq1; apply IHT1_2 in Hbeq2; subst; auto);
try (apply IHT1 in Hbeq; subst; auto).
Qed.
Fixpoint type_check (Gamma : context) (t : tm) : option ty :=
match t with
| var x =>
match Gamma x with
| Some T => return T
| None => fail
end
| abs x1 T1 t2 =>
```

```
```coq
T2 <- type_check (update Gamma x1 T1) t2 ;;
return (Arrow T1 T2)
| app t1 t2 =>
T1 <- type_check Gamma t1 ;;
T2 <- type_check Gamma t2 ;;
match T1 with
| Arrow T11 T12 => if eqb_ty T11 T2 then return T12 else fail
| _ => fail
end
| const _ => return Nat
| succ t1 =>
T1 <- type_check Gamma t1 ;;
match T1 with
| Nat => return Nat
| _ => fail
end
| pred t1 =>
T1 <- type_check Gamma t1 ;;
match T1 with
| Nat => return Nat
| _ => fail
end
| mult t1 t2 =>
T1 <- type_check Gamma t1 ;;
T2 <- type_check Gamma t2 ;;
match T1, T2 with
| Nat, Nat => return Nat
| _, _ => fail
end
| test0 guard t f =>
Tguard <- type_check Gamma guard ;;
T1 <- type_check Gamma t ;;
T2 <- type_check Gamma f ;;
match Tguard with
| Nat => if eqb_ty T1 T2 then return T1 else fail
| _ => fail
end
```
```

```
```coq
(* Complete the following cases. *)
(* sums *)
(* FILL IN HERE *)
(* lists (the tlcase is given for free) *)
(* FILL IN HERE *)
tlcase t0 t1 x21 x22 t2 =>
| match type_check Gamma t0 with
| Some (List T) =>
match type_check Gamma t1,
```
```

```
type_check (update (update Gamma x22 (List T)) x21 T)
t2 with
| Some T1', Some T2' =>
if eqb_ty T1' T2' then Some T1' else None
| _ => None
end
| _ => None
end
(* unit *)
(* FILL IN HERE *)
(* pairs *)
(* FILL IN HERE *)
(* let *)
(* FILL IN HERE *)
(* fix *)
(* FILL IN HERE *)
...
(* ... and delete this line when you complete the exercise. *)
end.
```

出于娱乐目的，我们将使用比上面多一点自动化的方式来完成健全性证明，使用这些“超级策略”：

```
Ltac invert_typecheck Gamma t T :=
remember (type_check Gamma t) as TO;
destruct TO as [T|];
try solve_by_invert; try (inversion H0; eauto); try (subst; eauto).

Ltac analyze T1 T2 :=
destruct T as [T1 T2| | T1 T2 T1| | T1 T2]; try solve_by_invert.

Ltac fully_invert_typecheck Gamma t T1 T2 :=
let TX := fresh T in
remember (type_check Gamma t) as TO;
destruct TO as [TX|]; try solve_by_invert;
destruct TX as [T1 T2| | T1 T2 T1| | T1 T2];
try solve_by_invert; try (inversion H0; eauto); try (subst; eauto).

Ltac case_equality S T :=
destruct (eqb_ty S T) eqn: Heqb;
inversion H0; apply eqb_ty__eq in Heqb; subst; subst; eauto.
```

```
Theorem type_checking_sound : forall Gamma t T,
type_check Gamma t = Some T -> has_type Gamma t T.
Proof with eauto.
intros Gamma t. generalize dependent Gamma.
induction t; intros Gamma T Htc; inversion Htc.
- (* var *) rename s into x. destruct (Gamma x) eqn:H.
rename t into T'. inversion H0. subst. eauto. solve_by_invert.
- (* app *)
invert_typecheck Gamma t1 T1.
invert_typecheck Gamma t2 T2.
analyze T1 T11 T12.
case_equality T11 T2.
```

## 类型检查：STLC 的类型检查器

```
- (* abs *)
  rename s into x. rename t into T1.
  remember (update Gamma x T1) as Gamma'.
  invert_typecheck Gamma' t2 T0.

- (* const *) eauto.

- (* succ *)
  rename t into t1.
  fully_invert_typecheck Gamma t1 T1 T11 T12.

- (* pred *)
  rename t into t1.
  fully_invert_typecheck Gamma t1 T1 T11 T12.

- (* mult *)
  invert_typecheck Gamma t1 T1.
  invert_typecheck Gamma t2 T2.
  analyze T1 T11 T12; analyze T2 T21 T22.
  inversion H0. subst. eauto.

- (* test0 *)
  invert_typecheck Gamma t1 T1.
  invert_typecheck Gamma t2 T2.
  invert_typecheck Gamma t3 T3.
  destruct T1; try solve_by_invert.
  case_equality T2 T3.

(* FILL IN HERE *)

- (* tcase *)
  rename s into x31. rename s0 into x32.
  fully_invert_typecheck Gamma t1 T1 T11 T12.
  invert_typecheck Gamma t2 T2.
  remember (update (update Gamma x32 (List T11)) x31 T11) as Gamma'2.
  invert_typecheck Gamma'2 t3 T3.
  case_equality T2 T3.

(* FILL IN HERE *)

Qed.

Theorem type_checking_complete : forall Gamma t T,
  has_type Gamma t T -> type_check Gamma t = Some T.
Proof.
  intros Gamma t T Hty.
  induction Hty; simpl;
  try (rewrite IHHty);
  try (rewrite IHHty1);
  try (rewrite IHHty2);
  try (rewrite IHHty3);
  try (rewrite (eqb_ty_refl T1));
  try (rewrite (eqb_ty_refl T1));
  try (rewrite (eqb_ty_refl T2));
  eauto.

- destruct (Gamma x); try solve_by_invert. eauto.

Admitted. (* ... and delete this line *)

(*
Qed. (* ... and uncomment this one *)
*)
```

```
End TypecheckerExtensions.
```

## 练习：5 星，标准，可选 (stlc_step_function)

如前所述，我们展示了如何编写类型检查函数并证明其对于类型关系是健全且完备的。对运行语义也做同样的事——即，编写类型为 tm -> option tm 的函数 stepf，并证明其相对于 MoreStlc 章节中的 step 是健全且完备的。

```
Module StepFunction.
Import MoreStlc.
Import STLCExtended.

(* Operational semantics as a Coq function. *)
Fixpoint stepf (t : tm) : option tm
  (* REPLACE THIS LINE WITH " := _your_definition_ . " *). Admitted.

(* Soundness of stepf. *)
Theorem sound_stepf : forall t t',
  stepf t = Some t' -> t --> t'.
Proof. (* FILL IN HERE *) Admitted.

(* Completeness of stepf. *)
Theorem complete_stepf : forall t t',
  t --> t' -> stepf t = Some t'.
Proof. (* FILL IN HERE *) Admitted.

End StepFunction.
```

## 练习：5 星，标准，可选 (stlc_impl)

以《逻辑基础》中 ImpParser 章节描述的 Imp 解析器为指导，构建扩展 STLC 程序的解析器。将其与上述练习中的类型检查和步进函数结合，为该语言产生一个完整的类型检查器和解释器。

```
Module StlcImpl.
Import StepFunction.

(* FILL IN HERE *)
End StlcImpl.
```

```
(* Thu Feb 7 20:09:25 EST 2019 *)
```

## 记录

### 向 STLC 添加记录

```
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Strings.String.
From PLF Require Import Maps.
From PLF Require Import Imp.
From PLF Require Import Smallstep.
From PLF Require Import Stlc.
```

### 添加记录

我们在 MoreStlc 章节中了解到，记录可以被视为对乘积嵌套使用的语法糖。这对于简单示例是可以接受的，但这种编码是非正式的（实际上，如果我们真的这样处理记录，这将在解析器中完成，这里我们省略了），而且无论如何它效率都不高。因此，了解如何将记录视为语言的头等公民也很有趣。本章展示了如何做到这一点。

回顾我们之前给出的非正式定义：

```
Syntax:
t ::=                                      Terms:
  | {i1=t1, ..., in=tn}                    record
  | t.i                                    projection
  | ...

v ::=                                      Values:
  | {i1=v1, ..., in=vn}                    record value
  | ...

T ::=                                      Types:
  | {i1:T1, ..., in:Tn}                    record type
  | ...
```




## 归约:

```
ti ==> ti'
(ST_Rcd)
{i1=v1, ..., im=vm, in=tn, ...} ==> {i1=v1, ..., im=vm, in=tn', ...}

t1 ==> t1'
t1.i ==> t1'.i (ST_Proj1)

{..., i=vi, ...}.i ==> vi (ST_ProjRcd)
```

## 类型化:

```
Gamma t1 : T1 ... Gamma tn : Tn (T_Rcd)
Gamma {i1=t1, ..., in=tn} : {i1:T1, ..., in:Tn}

Gamma t : (..., i:Ti, ...) (T_Proj)
Gamma t.i : Ti
```

## 形式化记录

Module STLCExtendedRecords.

## 语法与运行语义

形式化记录类型语法最明显的方式是这样：

```
Module FirstTry.
Definition alist (X : Type) := list (string * X).
Inductive ty : Type :=
| Base : string -> ty
| Arrow : ty -> ty -> ty
| TRcd : (alist ty) -> ty.
```

不幸的是，在这里我们遇到了 Coq 的一个限制：这种类型不会自动给我们期望的归纳原理；在 TRcd 情况中，归纳假设没有提供关于列表中 ty 元素的任何信息，这对于我们想要进行的证明来说是无用的。

```
(* Check ty_ind.
====>
ty_ind :
forall P : ty -> Prop,
(forall i : id, P (Base i)) ->
(forall t : ty, P t -> forall t0 : ty, P t0
-> P (Arrow t t0)) ->
(forall a : alist ty, P (TRcd a)) ->   (* ??? *)
forall t : ty, P t
*)
End FirstTry.
```

有可能从 Coq 中获得更好的归纳原理，但具体做法的细节并不优雅，而且我们得到的原理不如 Coq 为简单的 Inductive 定义自动生成的那些原理直观易用。

幸运的是，有一种不同的形式化记录的方式，在某些方面甚至更简单、更自然：我们不使用标准的 Coq 列表类型，而是可以基本上将其构造函数（“nil”和“cons”）融入我们的类型语法中。

```
Inductive ty : Type :=
| Base : string -> ty
| Arrow : ty -> ty -> ty
| RNil : ty
| RCons : string -> ty -> ty -> ty.
```

同样，在项的层面上，我们有构造函数 trnil，用于空记录，以及 rcons，它将单个字段添加到字段列表的前面。

```
Inductive tm : Type :=
| var : string -> tm
| app : tm -> tm -> tm
| abs : string -> ty -> tm -> tm
(* records *)
| rproj : tm -> string -> tm
| trnil : tm
| rcons : string -> tm -> tm -> tm.
```

一些示例...

```
Open Scope string_scope.

Notation a := "a".
Notation f := "f".
Notation g := "g".
Notation l := "l".
Notation A := "A".
Notation A := (Base "A").
Notation B := (Base "B").
Notation k := "k".
Notation i₁ := "i₁".
Notation i₂ := "i₂".

{ i₁ : A }

(* Check (RCons i₁ A RNil). *)

{ i₁ : A→B, i₂ : A }

(* Check (RCons i₁ (Arrow A B)
(RCons i₂ A RNil)). *)
```

## 格式良好性

将记录的抽象语法从列表推广到 nil/cons 表示的一个问题是，它引入了编写这种奇怪类型的可能性...

```
Definition weird_type := RCons X A B.
```

其中记录类型的“尾”实际上并不是一个记录类型！

我们将构建类型判断，使得像 weird_type 这样的格式错误的类型永远不会被赋予项。为了支持这一点，我们定义谓词 record_ty 和 record_tm，用于识别记录类型和项，以及 well_formed_ty，用于排除格式错误的类型。

首先，如果一个类型仅在最外层使用 RNil 和 RCons 构建，那么它就是一个记录类型。

```
Inductive record_ty : ty -> Prop :=
| RTnil :
record_ty RNil
| RTcons : i T1 T2,
record_ty (RCons i T1 T2).
```

有了这个，我们可以定义格式良好的类型。

```
Inductive well_formed_ty : ty -> Prop :=
| wfBase : i,
well_formed_ty (Base i)
| wfArrow : T1 T2,
well_formed_ty T1 ->
well_formed_ty T2 ->
well_formed_ty (Arrow T1 T2)
| wfRNil :
well_formed_ty RNil
| wfRCons : i T1 T2,
well_formed_ty T1 ->
well_formed_ty T2 ->
record_ty T2 ->
well_formed_ty (RCons i T1 T2).
```

提示构造子 record_ty well_formed_ty.

请注意，record_ty 不是递归的——它只是检查最外层的构造函数。另一方面，well_formed_ty 属性验证整个类型是否格式良好，即每个记录的尾（RCons 的第二个参数）都是一个记录。

当然，我们也应该关心格式错误的项，而不仅仅是类型；但是类型检查可以在没有额外的 well_formed_tm 定义的帮助下排除这些项，因为它已经检查了项的结构。我们只需要一个 record_ty 的类似物，说明如果一个项是用 trnil 和 rcons 构建的，那么它就是一个记录项。

```
Inductive record_tm : tm -> Prop :=
| rtnil :
record_tm trnil
| rtcons : i t1 t2,
record_tm (rcons i t1 t2).
Hint Constructors record_tm.
```

## 替换

替换可以轻松扩展。

```
Fixpoint subst (x:string) (s:tm) (t:tm) : tm :=
match t with
| var y if eqb_string x y then s else t
| abs y T t1 => abs y T (if eqb_string x y then t1 else (subst x s t1))
| app t1 t2 => app (subst x s t1) (subst x s t2)
| rproj t1 i => rproj (subst x s t1) i
| trnil => trnil
| rcons i t1 tr1 => rcons i (subst x s t1) (subst x s tr1)
end.
```

```
Notation "'[' x '::=' s ']' t" := (subst x s t) (at level 20).
```

## 归约

如果一个记录的所有字段都是值，那么该记录就是一个值。

```
Inductive value : tm -> Prop :=
| v_abs : x T11 t12,
value (abs x T11 t12)
| v_rnil : value trnil,
| v_rcons : i v1 vr,
value v1 ->
value vr ->
value (rcons i v1 vr).
```

提示构造子 value.

要定义归约，我们需要一个从记录项中提取单个字段的实用函数：

```
Fixpoint tlookup (i:string) (tr:tm) : option tm :=
match tr with
| rcons i' t tr' => if eqb_string i i' then Some t else tlookup i tr'
| _ => None
end.
```

step 函数在投影规则中使用这个项级查找函数。

```
Reserved Notation "t1 '-->' t2" (at level 40).
```

```
Inductive step : tm -> tm -> Prop :=
| ST_AppAbs : x T t v ,
value v2 ->
(app (abs x T11 t12) v2) --> ([x:=v2]t12)
| ST_App1 : t1 t1' t2,
t1 --> t1' ->
(app t1 t2) --> (app t1' t2)
| ST_App2 : v1 t2 t2',
value v1 ->
t2 --> t2' ->
(app v1 t2) --> (app v1 t2')
| ST_Proj1 : t1 t1' i,
t1 --> t1' ->
(rproj t1 i) --> (rproj t1' i)
| ST_ProjRcd : tr i vi,
value tr ->
Lookup i tr = Some vi ->
(rproj tr i) --> vi
| ST_RcdHead : i t1 t1' tr2,
t1 --> t1' ->
(rcons i t1 tr2) --> (rcons i t1' tr2)
| ST_RcdTail : i v1 tr2 tr2',
value v1 ->
tr2 --> tr2' ->
(rcons i v1 tr2) --> (rcons i v1 tr2')
where "t1 '-->' t2" := (step t1 t2).
Notation multistep := (multi step).
Notation "t1 '-->*' t2" := (multistep t1 t2) (at level 40).
Hint Constructors step.
```

## 类型化

接下来我们定义类型规则。这些规则几乎是上面所示推理规则的直接转录：唯一显著的区别是使用了 well_formed_ty。在非正式的展示中，我们使用了一个只允许格式良好的记录类型的语法，因此不需要添加单独的检查。

我们希望保持的一个健全性条件是，每当 has_type Gamma t T 成立时，well_formed_ty T 也成立，这样 has_type 永远不会将格式错误的类型分配给项。事实上，我们在下面证明了这个定理。但是，我们不想用不必要的 well_formed_ty 使用来使 has_type 的定义变得混乱。相反，我们只在需要的地方放置 well_formed_ty 检查：即归纳调用 has_type 不会已经检查类型格式良好性的地方。例如，我们在 T_Var 情况中检查 well_formed_ty T，因为没有归纳的 has_type 调用会强制执行这一点。同样，在 T_Abs 情况中，我们要求 well_formed_ty T11 的证明，因为归纳的 has_type 调用只保证 T12 是格式良好的。

```
Fixpoint Lookup (i:string) (Tr:ty) : option ty :=
  match Tr with
  | RCons i' T Tr' =>
    if eqb_string i i' then Some T else Lookup i Tr'
  | _ => None
  end.
```

```
Definition context := partial_map ty.
```

```
Reserved Notation "Gamma '|- t ' T" (at level 40).
```

```
Inductive has_type : context -> tm -> ty -> Prop :=
  | T_Var : Gamma x T,
    Gamma x = Some T ->
    well_formed_ty T ->
    Gamma |- (var x) T
  | T_Abs : Gamma x T11 T12 t12,
    well_formed_ty T11 ->
    (update Gamma x T11) |- t12 T12 ->
    Gamma |- (abs x T11 t12) (Arrow T11 T12)
  | T_App : T1 T2 Gamma t1 t2,
    Gamma |- t1 (Arrow T1 T2) ->
    Gamma |- t2 T1 ->
    Gamma |- (app t1 t2) T2
  (* records: *)
  | T_Proj : Gamma i t Ti Tr,
    Gamma |- t Tr ->
    Lookup i Tr = Some Ti ->
    Gamma |- (rproj t i) Ti
  | T_RNil : Gamma,
    Gamma |- trnil RNil
  | T_RCons : Gamma i t tr Tr,
    Gamma |- t T ->
    Gamma |- tr Tr ->
    record_ty Tr ->
    record_tm tr ->
    Gamma |- (rcons i t tr) (RCons i T Tr)
```

```
where "Gamma '|- t ' T" := (has_type Gamma t T).
```

提示构造子 has_type.

## 示例

## 练习：2 星，标准（示例）

完成下面的证明。在本证明中，请随意使用 Coq 的自动化功能。但是，如果你对类型系统的工作原理不确定，你可能希望先使用基本功能（特别是使用 apply 而不是 eapply）进行证明，然后也许再将其压缩



使用自动化。在开始证明任何内容之前，请确保您理解它在说什么。

```coq
Lemma typing_example_2 :
  empty
  (app (abs a (RCons i1 (Arrow A A)
                 (RCons i2 (Arrow B B)
                 RNil))
         (rproj (var a) i2))
     (rcons i1 (abs a A (var a))
     (rcons i2 (abs b B (var a))
     RNil))
   (Arrow B B).
Proof.
  (* FILL IN HERE *) Admitted.
```

```coq
Example typing_nonexample :
  ~ T,
  (update empty a (RCons i2 (Arrow A A)
             RNil))
     (rcons i1 (abs a B (var a)) (var a))
   T.
Proof.
  (* FILL IN HERE *) Admitted.
```

```coq
Example typing_nonexample_2 : forall y,
  ~ T,
  (update empty y A)
     (app (abs a (RCons i1 A RNil)
         (rproj (var a) i1))
     (rcons i1 (var y) (rcons i2 (var y) RNil)))
   T.
Proof.
  (* FILL IN HERE *) Admitted.
```

## 类型的属性

该系统的进展和保存证明与纯简单类型 lambda 演算基本相同，但我们需要添加一些涉及记录的技术性引理。

## 格式良好性

```coq
Lemma wf_rcd_lookup : i T Ti,
  well_formed_ty T ->
  Lookup i T = Some Ti ->
  well_formed_ty Ti.
```

```coq
Lemma step_preserves_record_tm : forall tr tr',
  record_tm tr ->
  tr --> tr' ->
  record_tm tr'.
```

```coq
Lemma has_type_wf : forall Gamma t T,
  Gamma |- t : T ->
  well_formed_ty T.
```

## 字段查找

引理：如果 empty |- v : T 且 Tlookup i T 返回 Some Ti，则 tlookup i v 返回 Some ti，其中 ti 为某个项，使得 empty |- ti Ti。

证明：对类型推导 Hyp 进行归纳。由于 Tlookup i T = Some Ti，T 必须是记录类型，这一事实加上 v 是值这一事实，通过检查排除了大部分情况，只剩下 T_RCons 情况。

如果类型推导的最后一步是通过 T_RCons，则对于某些 i0、t、tr、T 和 Tr，有 t = rcons i0 t tr 且 T = RCons i0 T Tr。

这留下两种可能性需要考虑——要么 i0 = i，要么 i0 ≠ i。

- 如果 i = i0，则由于 Tlookup i (RCons i0 T Tr) = Some Ti，可得 T = Ti。由此可知 t 本身满足该定理。
- 另一方面，假设 i ≠ i0。则

  Tlookup i T = Tlookup i Tr

  且

  tlookup i t = tlookup i tr，

  所以结果由归纳假设得出。

以下是正式声明：

```coq
Lemma lookup_field_in_value : forall v T i Ti,
  value v ->
  empty |- v T ->
  Tlookup i T = Some Ti ->
  forall ti, tlookup i v = Some ti -> empty |- ti Ti.
```

## 进展

```coq
Theorem progress : forall t T,
  empty |- t T ->
  value t \/ exists t', t --> t'.
```

## 上下文不变性

```coq
Inductive appears_free_in : string -> tm -> Prop :=
  | afi_var : forall x,
    appears_free_in x (var x)
  | afi_appl : forall x t1 t2,
    appears_free_in x t1 -> appears_free_in x (app t1 t2)
  | afi_app2 : forall x t1 t2,
    appears_free_in x t2 -> appears_free_in x (app t1 t2)
  | afi_abs : forall x y T11 t12,
    y <> x ->
    appears_free_in x t12 ->
    appears_free_in x (abs y T11 t12)
  | afi_proj : forall x t i,
    appears_free_in x t ->
    appears_free_in x (rproj t i)
  | afi_rhead : forall x ti ti tr,
    appears_free_in x ti ->
    appears_free_in x (rcons i ti tr)
  | afi_rtail : forall x ti ti tr,
    appears_free_in x tr ->
    appears_free_in x (rcons i ti tr).
```

```coq
Hint Constructors appears_free_in.
```

```coq
Lemma context_invariance : forall Gamma Gamma' t S,
  Gamma |- t S ->
  (forall x, appears_free_in x t -> Gamma x = Gamma' x) ->
  Gamma' |- t S.
```

```coq
Lemma free_in_context : forall x t T Gamma,
  appears_free_in x t ->
  Gamma |- t T ->
  exists T', Gamma x = Some T'.
```

## 保存

```coq
Lemma substitution_preserves_typing : forall Gamma x U v t S,
  (update Gamma x U) |- t S ->
  empty |- v U ->
  Gamma |- [x:=v]t S.
```

使用 eauto 进行证明。
(* 定理：如果 x |-> U; Gamma |- t : S 且 empty |- v : U，则
   Gamma |- [x:=v]t : S *)
intros Gamma x U v t S Htypt Htypv.
generalize dependent Gamma. generalize dependent S.
(* 证明：对项 t 进行归纳。大部分情况直接来自归纳假设，var、abs、rcons 除外。前者不是自动的，因为我们必须推理变量如何交互。在 rcons 的情况下，我们需要做一些额外工作来证明将项替换为另一项不会改变它是否为记录项。 *)

induction t.

intros S Gamma Htypt simpl; inversion Htypt; subst...

- (* var *)

simpl. rename s into y.

(* 如果 t = y，我们知道 empty |- v : U 且 x |-> U; Gamma |- y : S，并且通过反演，update Gamma x U y = Some S。我们想要证明 Gamma |- [x:=v]y : S。

需要考虑两种情况：要么 x = y，要么 x ≠ y。 *)

unfold update, t_update in H0.

destruct (eqb_stringP x y) as [Hxy | Hxy].

+ (* x = y *)

(* 如果 x = y，则我们知道 U = S，且 [x:=v]y = v。因此我们实际上需要证明：如果 empty |- v : U，则 Gamma |- v : U。我们已经证明了该定理的一个更一般版本，即 subst。 *)

inversion H0; subst. clear H0.

eapply context_invariance...

intros x Hcontra.

destruct (free_in_context _ _ S empty Hcontra) as [T' HT']...

inversion HT'.

+ (* x <> y *)

(* 如果 x ≠ y，则 Gamma y = Some S 且替换无效。我们可以通过 T_Var 证明 Gamma |- y : S。 *)

apply T_Var...

- (* abs *)

rename s into y. rename t into T11.

(* 如果 t = abs y T11 t0，则我们知道 x |-> U; Gamma |- abs y T11 t0 : T11 -> T12，x |-> U; y |-> T11; Gamma |- t0 : T12，empty |- v : U *)

作为我们的归纳假设，我们知道对于所有 S 和 Gamma，x |-> U; Gamma |- t0 : S 蕴含 Gamma |- [x:=v]t0 : S。

我们可以计算得出

```
[x:=v]t = abs y T11 (if eqb_string x y then t0 else [x:=v]t0)
```

并且我们必须证明 Gamma |- [x:=v]t : T11 -> T12。我们知道我们将使用 T_Abs 来完成此操作，因此仍需证明：y |-> T11; Gamma |- if eqb_string x y then t0 else [x:=v]t0 : T12

我们考虑两种情况：x = y 和 x ≠ y。 *)

apply T_Abs...

destruct (eqb_stringP x y) as [Hxy | Hxy].
+ (* x = y *)
  (* 如果 x = y，则替换无效。上下文不变性表明 y:U; y:T11 和 Gamma, y:T11 是等价的。由于 t0 : T12 在前一个上下文中，在后一个上下文中也是如此。 *)
  eapply context_invariance...
  subst.
  intros x Hafi. unfold update, t_update.
  destruct (eqb_stringP y x)...
+ (* x <> y *)
  (* 如果 x ≠ y，则归纳假设和上下文不变性允许我们证明
     x |-> U; y |-> T11; Gamma |- t0 : T12 =>
     y |-> T11; x |-> U; Gamma |- t0 : T12 =>
     y |-> T11; Gamma |- [x:=v]t0 : T12 *)
  apply IHt. eapply context_invariance...
  intros z Hafi. unfold update, t_update.
  destruct (eqb_stringP y z)...
  subst. rewrite false_eqb_string...
- (* rcons *)
  apply T_RCons... inversion H7; subst; simpl...
Qed.

```coq
Theorem preservation : forall t t' T,
  empty |- t T ->
  t --> t' ->
  empty |- t' T.
Proof with eauto.
intros t t' HT.
(* Theorem: If empty |- t : T and t --> t', then
   empty |- t' : T. *)
remember (@empty ty) as Gamma. generalize dependent HeqGamma.
generalize dependent t'.
(* Proof: By induction on the given typing derivation.
   Many cases are contradictory (T_Var, T_Abs) or follow
   directly from the IH (T_RCons). We show just the
   interesting ones. *)
induction HT;
intros t' HeqGamma HE; subst; inversion HE; subst...
- (* T_App *)
  (* If the last rule used was T_App, then t = t1 t2,
     and three rules could have been used to show t --> t':
     ST_App1, ST_App2, and ST_AppAbs. In the first two
     cases, the result follows directly from the IH. *)
  inversion HE; subst...
+ (* ST_AppAbs *)
  (* For the third case, suppose
     t1 = abs x T11 t12
     and
     t2 = v2. We must show that empty |- [x:=v2]t12 : T2.
     We know by assumption that
     empty |- abs x T11 t12 : T1 -> T2
     and by inversion
     x : T1 |- t12 : T2

     We have already proven that substitution_preserves_typing and empty |- v2 : T1 by assumption, so we are done. *)
  apply substitution_preserves_typing with T1...
  inversion HT1...

+   - (* T_Proj *)

  (* If the last rule was T_Proj, then t = rproj t1 i. Two rules could have caused t --> t': T_Proj1 and T_ProjRcd. The typing of t' follows from the IH in the former case, so we only consider T_ProjRcd. Here we have that t is a record value. Since rule T_Proj was used, we know empty |- t : Tr and Tlookup i Tr = Some Ti for some i and Tr. We may therefore apply lemma lookup_field_in_value to find the record element this projection steps to. *)
  destruct (lookup_field_in_value _ _ _ _ H2 HT H) as [vi [Hget Htyp]]. rewrite Ht in Hget. inversion Hget. subst...

+   - (* T_RCons *)

  (* If the last rule was T_RCons, then t = rcons i t tr for some i, t and tr such that record_tm tr. If the step is by ST_Rcd_Head, the result is immediate by the IH. If the step is by ST_Rcd_Tail, tr --> tr2' for some tr2' and we must also use lemma step_preserves_record_tm to show record_tm tr2'. *)
  apply T_RCons... eapply step_preserves_record_tm... Qed.
```

End STLCExtendedRecords.

(* Thu Feb 7 20:09:25 EST 2019 *)




## 引用

### 可变引用的类型

到目前为止，我们已经考虑过多种 *纯* 语言特性，包括函数抽象、数字和布尔值等基本类型，以及记录和变体等结构化类型。这些特性构成了大多数编程语言的骨干——包括纯函数式语言（如 Haskell）和“大部分函数式”语言（如 ML），以及命令式语言（如 C）和面向对象语言（如 Java、C# 和 Scala）。

然而，大多数实用语言还包含各种 *非纯* 特性，这些特性无法用我们迄今为止使用的简单语义框架来描述。具体来说，除了产生结果之外，这些语言中的计算还可以对可变变量（引用单元、数组、可变记录字段等）进行赋值；向文件、显示器或网络连接执行输入和输出；通过异常、跳转或延续进行非局部控制转移；进行进程间同步和通信；等等。在编程语言文献中，计算的这种“副作用”统称为 *计算效应*。

在本章中，我们将看到如何将一种计算效应——可变引用——添加到我们已研究的演算中。主要扩展将是显式处理 *存储*（或 *堆*）和 *指针*，它们命名存储位置。这个扩展定义起来相当直接；最有趣的部分是我们需要对类型保持定理的陈述进行的改进。

```
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Strings.String.
From Coq Require Import Arith.Arith.
From Coq Require Import omega.Omega.
From PLF Require Import Maps.
From PLF Require Import Smallstep.
From Coq Require Import Lists.List.
Import ListNotations.
```

## 定义

几乎每种编程语言都提供某种形式的赋值操作，用于更改先前分配的存储片段的内容。（Coq 的内部语言 Gallina 是个罕见的例外！）

在某些语言中——尤其是 ML 及其亲缘语言——名称绑定机制和赋值机制是分开的。我们可以有一个值为数字 5 的变量 x，或者有一个值为引用（或指针）的变量 y，该引用指向当前内容为 5 的可变单元。这些是不同的东西，程序员可以感知到这种差异。我们可以将 x 与另一个数字相加，但不能对其赋值。我们可以使用 y 为其指向的单元赋予新值（通过编写 y := 84），但不能直接将 y 用作类似 + 的操作的参数。相反，我们必须显式地对其解引用，编写 !y 以获取其当前内容。

在大多数其他语言中——特别是 C 家族的所有成员（包括 Java）——每个变量名都指向一个可变单元，而对变量进行解引用以获取其当前内容的操作是隐式的。

出于形式研究的目的，将这些机制分开是有用的。本章的发展将密切遵循 ML 的模型。将这里学到的经验应用于类 C 语言，只是一个简单的问题，即合并一些区别，并将解引用等一些操作变为隐式而非显式。

## 语法

在本章中，我们研究将可变引用添加到带有自然数的简单类型 lambda 演算中。

```
Module STLCRef.
```

引用的基本操作是分配、解引用和赋值。

- 要分配引用，我们使用 ref 运算符，为新单元提供初始值。例如，ref 5 创建一个包含值 5 的新单元，并归约为对该单元的引用。
- 要读取该单元的当前值，我们使用解引用运算符 ! ；例如，!(ref 5) 归约为 5。
- 要更改单元中存储的值，我们使用赋值运算符。如果 r 是引用，r := 7 将把值 7 存储在 r 引用的单元中。

## 类型

我们从带有自然数的简单类型 lambda 演算入手。除了基本自然数类型和箭头类型之外，我们还需要添加两种类型来处理引用。首先，我们需要单元类型，我们将把它用作赋值操作的结果类型。然后我们添加 *引用类型*。

如果 T 是一种类型，那么 Ref T 是持有类型 T 值的单元的引用类型。

```
T ::= Nat
    | Unit
    | T -> T
    | Ref T
```

```
Inductive ty : Type :=
  | Nat : ty
  | Unit : ty
  | Arrow : ty -> ty -> ty
  | Ref : ty -> ty.
```

## 术语

除了变量、抽象、应用、与自然数相关的术语和单元之外，为了处理可变引用，我们还需要四种额外的术语：

| t ::= ... | 术语 |
| --- | --- |
| ref t | 分配 |
| !t | 解引用 |
| t1 := t2 | 赋值 |
| l | 位置 |

```
Inductive tm : Type :=
  (* STLC with numbers: *)
  | var : string -> tm
  | app : tm -> tm -> tm
  | abs : string -> ty -> tm -> tm
  | const : nat -> tm
  | succ : tm -> tm
  | pred : tm -> tm
  | mult : tm -> tm -> tm
  | test0 : tm -> tm -> tm -> tm
  (* New terms: *)
  | unit : tm
  | ref : tm -> tm
  | deref : tm -> tm
  | assign : tm -> tm -> tm
  | loc : nat -> tm.
```

直观地说：

- ref t（正式记作 ref t）分配一个带有值 t 的新引用单元，并归约为新分配单元的位置；
- !t（正式记作 deref t）归约为 t 引用的单元的内容；
- t1 := t2（正式记作 assign t1 t2）将 t2 赋给 t1 引用的单元；以及
- l（正式记作 loc l）是位置 l 处单元的引用。我们稍后将讨论位置。

在非正式示例中，我们还将自由使用 MoreStlc 章中开发的 STLC 扩展；然而，为了保持证明简洁，我们不会在此再次费心形式化它们。（这样做很容易，因为那些特性与引用之间没有非常有趣的交互。）

## 类型（预览）

非正式地，分配、解引用和赋值的类型规则如下：

```
Gamma       t1 : T1
---------------------------- (T_Ref)
Gamma       ref t1 : Ref T1

Gamma       t1 : Ref T11
---------------------------- (T_Deref)
Gamma       !t1 : T11

Gamma       t1 : Ref T11
Gamma       t2 : T11
---------------------------- (T_Assign)
Gamma       t1 := t2 : Unit
```

位置的规则需要更多机制，这将促使对其他规则做一些改变；我们稍后将回到此问题。

## 值和替换

除了抽象和数字之外，我们还有两种新的值类型：单元值和位置。

```
Inductive value : tm -> Prop :=
  | v_abs : x T t,
    value (abs x T t)
  | v_nat : n,
    value (const n)
  | v_unit :
    value unit
  | v_loc : l,
    value (loc l).
Hint Constructors value.
```

扩展替换以处理新的术语语法是直接的。

```
Fixpoint subst (x:string) (s:tm) (t:tm) : tm :=
  match t with
  | var x' =>
      if eqb_string x x' then s else t
  | app t1 t2 =>
      app (subst x s t1) (subst x s t2)
  | abs x' T t1 =>
      if eqb_string x x' then t else abs x' T (subst x s t1)
  | const n =>
      t
  | succ t1 =>
      succ (subst x s t1)
  | pred t1 =>
      pred (subst x s t1)
  | mult t1 t2 =>
      mult (subst x s t1) (subst x s t2)
  | test0 t1 t2 t3 =>
      test0 (subst x s t1) (subst x s t2) (subst x s t3)
  | unit =>
      t
  | ref t1 =>
      ref (subst x s t1)
  | deref t1 =>
      deref (subst x s t1)
  | assign t1 t2 =>
      assign (subst x s t1) (subst x s t2)
  | loc _ =>
      t
  end.
```

```
Notation "'[' 'x ':= 's ']' 't'" := (subst x s t) (at level 20).
```

## 实用性

### 副作用和排序

我们选择将赋值表达式的结果设为平凡值 unit，这一事实允许对排序进行很好的缩写。例如，我们可以写

`r:=succ(!r); !r`

作为
`(\x:Unit. !r) (r:=succ(!r))`
的缩写。

这有效地按顺序归约两个表达式并返回第二个的值。将第一个表达式的类型限制为 Unit 有助于类型检查器捕获一些愚蠢的错误，因为它只允许我们在第一个值确实保证是平凡的情况下丢弃它。

请注意，如果第二个表达式也是赋值，那么整个序列的类型将是 Unit，因此我们可以有效地将其放在另一个 ; 的左边，以构建更长的赋值序列：

```
r:=succ(!r); r:=succ(!r); r:=succ(!r); r:=succ(!r); !r
```

正式地，我们将排序作为派生形式 tseq 引入，它展开为抽象和


一个应用。

```
Definition tseq t1 t2 :=
  app (abs "x" Unit t2) t1.
```

### 引用与别名

必须牢记绑定到某个变量 `r` 的 _引用_ 与该引用所指向的存储中的 _单元_ 之间的区别。

如果我们复制 `r`，例如将其值绑定到另一个变量 `s`，那么被复制的只是 _引用_，而非单元本身的内容。

例如，在归约

```
let r = ref 5 in
let s = r in
s := 82;
(!r)+1
```

之后，`r` 所引用的单元将包含值 82，而整个表达式的结果将是 83。引用 `r` 和 `s` 被称为同一单元的 _别名_。

别名的可能性会使带有引用的程序推理起来相当棘手。例如，表达式

```
r := 5; r := !s
```

将 5 赋值给 `r`，然后立即用 `s` 的当前值将其覆盖；这与单个赋值

```
r := !s
```

的效果完全相同；_除非_ 我们碰巧在 `r` 和 `s` 是同一单元的 _别名_ 的上下文中执行此操作!!

### 共享状态

当然，别名也是引用有用的很大一部分。特别是，它允许我们在程序的不同部分之间建立“隐式通信通道”——共享状态。例如，假设我们定义一个引用单元和两个操作其内容的函数：

```
let c = ref 0 in
let incc = \_:Unit. (c := succ (!c); !c) in
let decc = \_:Unit. (c := pred (!c); !c) in
...
```

请注意，由于它们的参数类型是 `Unit`，`incc` 和 `decc` 定义中的抽象的参数并未向这些函数的函数体提供任何有用信息（将通配符 `_` 用作绑定变量的名称是对此的提醒）。相反，这些抽象的目的是“减慢”函数体的执行。由于函数抽象是值，这两个 `let` 仅通过将这些函数绑定到名称 `incc` 和 `decc` 来执行，而不是实际递增或递减 `c`。之后，对这些函数中的每一个的调用都会导致其函数体执行一次，并对 `c` 执行相应的变更。这类函数通常被称为 thunks。

在这些声明的上下文中，调用 inc 会导致可以通过调用 decc 观察到的对 c 的更改。例如，如果我们将 ... 替换为 (inc unit; inc unit; decc unit)，则整个程序的结果将是 1。

## 对象

我们可以进一步编写一个函数，创建 c、inc 和 decc，将 inc 和 decc 打包到一个记录中，并返回该记录：

```
newcounter =
  \_:Unit.
  let c = ref 0 in
  let inc = \_:Unit. (c := succ (!c); !c) in
  let decc = \_:Unit. (c := pred (!c); !c) in
  (i=inc, d=decc)
```

现在，每次调用 newcounter 时，我们都会得到一个共享对同一存储单元 c 访问权限的函数新记录。newcounter 的调用者无法直接访问此存储单元，但可以通过调用这两个函数间接影响它。换句话说，我们创建了一种简单形式的对象。

```
let c1 = newcounter unit in
let c2 = newcounter unit in
// Note that we've allocated two separate storage cells now!
let r1 = c1.i unit in
let r2 = c2.i unit in
r2 // yields 1, not 2!
```

## 练习：1 星，标准，可选 (store_draw)

在执行到前两个 let 完成且第三个 let 即将开始的点上，在纸上绘制存储的内容。

```
(* FILL IN HERE *)
```

## 复合类型的引用

引用单元不必仅包含一个数字：我们上面定义的原语允许我们创建任何类型值的引用，包括函数。例如，我们可以使用函数的引用来给出数字数组的（低效）实现，如下所示。将 NatArray 写为类型 Ref (Nat->Nat)。

回顾 MoreStlc 章节中的 equal 函数：

```
equal =
```

```
fix
(\eq:Nat->Nat->Bool.
\m:Nat. \n:Nat.
if m=0 then iszero n
else if n=0 then false
else eq (pred m) (pred n))
```

要构建一个新数组，我们分配一个引用单元，并用一个函数填充它，该函数在给定索引时始终返回 0。

```
newarray = \_:Unit. ref (\n:Nat.0)
```

要查找数组中的元素，我们只需将函数应用于所需索引。

```
lookup = \a:NatArray. \n:Nat. (!a) n
```

编码中有趣的部分是 update 函数。它接受一个数组、一个索引和一个要存储在该索引处的新值，并通过创建（并在引用中存储）一个新函数来完成其工作，当该函数被要求返回此特定索引处的值时，它将返回传递给 update 的新值，而在所有其他索引上，它将查找传递给先前存储在引用中的函数。

```
update = \a:NatArray. \m:Nat. \v:Nat.
let oldf = !a in
a := (\n:Nat. if equal m n then v else oldf n);
```

对包含其他引用的值的引用也非常有用，允许我们定义可变列表和树等数据结构。

## 练习：2 星，标准，推荐 (compact_update)

如果我们将 update 更紧凑地定义如下

```
update = \a:NatArray. \m:Nat. \v:Nat.
a := (\n:Nat. if equal m n then v else (!a) n)
```

它的行为会相同吗？

```
(* FILL IN HERE *)
```

```
(* Do not modify the following line: *)
```

```
Definition manual_grade_for_compact_update : option (nat*string) :=
None.
```

### 空引用

我们的引用与 C 风格可变变量之间还有一个最终的显著区别：在 C 类语言中，持有指向堆的指针的变量有时可能具有 NULL 值。解引用这样的“空指针”是一个错误，结果要么是一个干净的异常（Java 和 C#），要么是任意且可能不安全的行为（C 及其亲戚，如 C++）。空指针在 C 类语言中会造成重大麻烦：任何指针都可能为 null 的事实意味着程序中的任何解引用操作都可能失败。

即使在 ML 类语言中，也偶尔会出现我们手头可能有也可能没有有效指针的情况。幸运的是，不需要扩展引用的基本机制来表示这种情况：MoreStlc 章节中引入的和类型已经为我们提供了所需的一切。

首先，我们可以使用和类型来构建 Logical Foundations 的 Lists 章节中引入的选项类型的类比。将 Option T 定义为 Unit + T 的缩写。

然后，对 T 的“可空引用”只是类型 Option { Ref T } 的一个元素。

### 垃圾回收

在我们继续形式化引用之前，应该提及的最后一个问题是存储释放。我们没有提供任何用于在不再需要引用单元时释放它们的原语。相反，像许多现代语言（包括 ML 和 Java）一样，我们依赖运行时系统执行垃圾回收，自动识别并重用程序已无法到达的单元。

这不仅仅是语言设计的品味问题：在存在显式释放操作的情况下，要实现类型安全是极其困难的。原因之一是熟悉的悬空引用问题：我们分配一个保存数字的单元，将其引用保存在某个数据结构中，使用一段时间，然后释放它并分配一个保存布尔值的新单元，可能重用相同的存储。现在我们可以有两个指向同一存储单元的名称——一个类型为 Ref Nat，另一个类型为 Ref Bool。

## 练习：2 星，标准 (type_safety_violation)

展示这如何导致类型安全的违反。

```
(* FILL IN HERE *)
```

```
(* Do not modify the following line: *)
Definition manual_grade_for_type_safety_violation : option (nat*string) := None.
```

### 操作语义

## 位置

引用处理中最微妙的方面出现在我们考虑如何形式化其操作行为时。要了解原因，一种方法是问：“Ref T 类型的值应该是什么？”我们需要考虑到的关键观察是，归约 ref 运算符应该做一些事情——即分配一些存储——并且该操作的结果应该是对该存储的引用。

那么，引用是什么？





大多数编程语言实现中的运行时存储本质上只是一个巨大的字节数组。运行时系统会跟踪该数组中当前哪些部分正在使用；当我们需要分配一个新的引用单元时，我们会从存储的空闲区域分配一段足够大的空间（整数单元占4字节，存储浮点数的单元占8字节，等等），在某处记录它正在被使用，并返回新分配区域起始位置的索引（通常是32位或64位整数）。这些索引就是引用。

就当前目的而言，无需如此具体。我们可以将存储视为一个值数组，而不是字节数组，从而抽象掉不同值的运行时表示的大小差异。那么，引用仅仅是存储中的一个索引。（如果愿意，我们甚至可以抽象掉这些索引是数字这一事实，但为了在Coq中进行形式化，使用数字比较方便。）我们使用“位置”一词而不是“引用”或“指针”，以强调这种抽象特性。

以这种方式抽象地处理位置将阻止我们建模C等低级语言中存在的指针运算。这种限制是故意的。虽然指针运算偶尔非常有用，尤其是在实现垃圾回收器等低级服务时，但大多数类型系统无法跟踪它：知道存储中位置n包含一个浮点数，并不能告诉我们关于位置n+4的类型的任何有用信息。在C语言中，指针运算是类型安全违反的臭名昭著的来源。

## 存储

回顾一下，在IMP的小步操作语义中，步骤关系除了需要携带正在执行的程序外，还需要携带一个辅助状态。同样，一旦我们向STLC添加了引用单元，我们的步骤关系就必须携带一个存储来跟踪引用单元的内容。

我们可以复用在IMP中用于表示状态的相同函数式表示，但为了在本章中进行证明，将存储简单地表示为一个值列表实际上更方便。（之前没有使用这种表示的原因是，在IMP中，程序可以随时修改任何位置，因此状态必须准备好将任何变量映射到一个值。然而，在带有引用的STLC中，创建引用单元的唯一方法是使用ref t1，它将t1的值放入一个新的引用单元中，并归约为新创建引用单元的位置。在归约此类表达式时，我们可以直接在表示存储的列表末尾添加一个新的引用单元。）

```
Definition store := list tm.
```

我们使用store_lookup n st来检索存储st中位置n处的引用单元的值。请注意，我们必须为nth提供一个默认值，以防我们尝试查找一个过大的索引。（事实上，我们永远不会真正这样做，但证明我们不会这样做需要一些工作。）

```
Definition store_lookup (n:nat) (st:store) :=
nth n st unit.
```

要更新存储，我们使用replace函数，它替换特定索引处单元的内容。

```
Fixpoint replace {A:Type} (n:nat) (x:A) (l:list A) : list A :=
match l with
| nil => nil
| h :: t =>
match n with
| O => x :: t
| S n' => h :: replace n' x t
end
end.
```

如预期，我们还需要一些关于replace的技术性引理；它们很容易证明。

```
Lemma replace_nil : A n (x:A),
replace x n nil = nil.
```

```
Lemma length_replace : A n x (l:list A),
length (replace n x l) = length l.
```

```
Lemma lookup_replace_eq : l t st,
l < length st ->
store_lookup l (replace l t st) = t.
```

```
Lemma lookup_replace_neq : l1 l2 t st,
l1 <> l2 ->
store_lookup l1 (replace l2 t st) = store_lookup l1 st.
```

## 归约

接下来，我们需要扩展操作语义以考虑存储。由于归约表达式的结果通常取决于其归约所在的存储的内容，求值规则应该不仅接受一个术语，还要接受一个存储作为参数。此外，由于术语的归约可能会对存储产生副作用，而这些副作用可能会影响未来对其他术语的归约，归约规则需要返回一个新存储。因此，单步归约关系的形式需要从 t --> t' 变为 t / st --> t' / st'，其中st和st'是存储的起始和结束状态。

为了推进这一变更，我们首先需要用存储来扩展我们所有现有的归约规则：

```
value v2
(\x:T.t12) v2 / st --> [x:=v2]t12 / st (ST_AppAbs)
t1 / st --> t1' / st'
t1 t2 / st --> t1' t2 / st' (ST_App1)
```

```
value v1 t2 / st --> t2' / st'
v1 t2 / st --> v1 t2' / st' (ST_App2)
```

请注意，第一条规则返回的存储保持不变，因为函数应用本身没有副作用。其他两条规则只是将副作用从前提传播到结论。

现在，归约ref表达式的结果将是一个新鲜位置；这就是为什么我们将位置包含在术语的语法和值的集合中。至关重要的是，注意对术语语法做此扩展并不意味着我们打算让程序员编写涉及显式具体位置的术语：此类术语仅会在归约过程中作为中间结果出现。这可能看起来很奇怪，但它自然源于我们的设计决策，即用修改后的术语表示每个归约步骤的结果。如果我们选择了一个更“类机器”的模型，例如，带有显式栈来包含绑定标识符的值，那么将位置添加到允许的值集合中的想法可能会显得更明显。

基于这种扩展的语法，我们可以给出操纵位置和存储的新构造的归约规则。首先，要归约解引用表达式!t1，我们必须先将t1归约直到它成为一个值：

```
t1 / st --> t1' / st'
!t1 / st --> !t1' / st' (ST_Deref)
```

一旦t1归约完成，我们应该得到形式为!l的表达式，其中l是某个位置。（尝试解引用任何其他类型的值（例如函数或unit）的术语是错误的，尝试解引用大于当前已分配存储大小|st|的位置的术语也是错误的；在这种情况下，归约规则会简单地卡住。下面建立的类型安全性质保证我们，类型正确的术语永远不会以这种方式表现不当。）

```
l < |st|
!(loc l) / st --> lookup l st / st (ST_DerefLoc)
```

接下来，要归约赋值表达式t1 := t2，我们必须先将t1归约直到它成为一个值（一个位置），然后将t2归约直到它成为一个值（任何类型）：

```
t1 / st --> t1' / st'
t1 := t2 / st --> t1' := t2 / st' (ST_Assign1)
```

```
t2 / st --> t2' / st'
v1 := t2 / st --> v1 := t2' / st' (ST_Assign2)
```

一旦我们处理完t1和t2，我们就得到形式为l := v2的表达式，我们通过更新存储来执行它，使位置l包含v2：

```
l < |st|
loc l := v2 / st --> unit / [l:=v2]st (ST_Assign)
```

记法[l:=v2] st表示“将l映射到v2并将所有其他位置映射到与st相同内容的存储”。请注意，此归约步骤产生的术语只是unit；有趣的结果是更新后的存储。

最后，要归约形式为ref t1的表达式，我们首先将t1归约直到它成为一个值：

```
t1 / st --> t1' / st'
--------------------------------------- (ST_Ref)
ref t1 / st --> ref t1' / st'
```

然后，要归约ref本身，我们在当前存储的末尾选择一个新鲜位置——即位置|st|——并产生一个用新值v1扩展st的新存储。

```
ref v1 / st --> loc |st| / st, v1   (ST_RefValue)
```

此步骤产生的值是新分配的位置本身。（正式地，st , v1表示st ++ v1:nil——即，要向存储添加一个新的引用单元，我们将其追加到末尾。）

请注意，这些归约规则不执行任何形式的垃圾回收：我们只是允许存储在归约过程中无限制地增长。这不影响归约结果的正确性（毕竟，“垃圾”的定义正是存储中不再可达、因此无法在归约中发挥任何进一步作用的部分），但这意味着我们求值器的朴素实现可能会耗尽内存，而更复杂的求值器则可以通过重用内容已成为垃圾的位置来继续。

以下是规则的正式形式：

```
Reserved Notation "t1 '/' st '-->' t2 '/' st2"
(at level 40, st1 at level 39, t2 at level 39).
```

```
Import ListNotations.
```

```
Inductive step : tm * store -> tm * store -> Prop :=
| ST_AppAbs : x T t12 v2 st,
  value v2 ->
  app (abs x T t12) v2 / st --> [x:=v2]t12 / st
| ST_App1 : t1 t1' t2 st st',
  t1 / st --> t1' / st' ->
  app t1 t2 / st --> app t1' t2 / st'
| ST_App2 : v1 t2 t2' st st',
  value v1 ->
  t2 / st --> t2' / st' ->
  app v1 t2 / st --> app v1 t2' / st'
| ST_SuccNat : n st,
  succ (const n) / st --> const (S n) / st
| ST_Succ : t1 t1' st st',
  t1 / st --> t1' / st' ->

succ t1 / st --> succ t1' / st'

| ST_PredNat : n st,
| pred (const n) / st --> const (pred n) / st

| ST_Pred : t1 t1' st st',
t1 / st --> t1' / st' ->
pred t1 / st --> pred t1' / st'

| ST_MultNats : n1 n2 st,
| mult (const n1) (const n2) / st --> const (mult n1 n2) / st

| ST_Mult1 : t1 t2 t1' st st',
t1 / st --> t1' / st' ->
mult t1 t2 / st --> mult t1' t2 / st'

| ST_Mult2 : v1 t2 t2' st st',
value v1 /\
t2 / st --> t2' / st' ->
mult v1 t2 / st --> mult v1 t2' / st'

| ST_If0 : t1 t1' t2 t3 st st',
t1 / st --> t1' / st' ->
test0 t1 t2 t3 / st --> test0 t1' t2 t3 / st'

| ST_If0_Zero : t2 t3 st,
test0 (const 0) t2 t3 / st --> t2 / st

| ST_If0_Nonzero : n t2 t3 st,
test0 (const (S n)) t2 t3 / st --> t3 / st

| ST_RefValue : v1 st,
value v1 /\
ref v1 / st --> loc (length st) / (st ++ v1 :: nil)

| ST_Ref : t1 t1' st st',
t1 / st --> t1' / st' ->
ref t1 / st --> ref t1' / st'

| ST_DerefLoc : st l,
l < length st /\
deref (loc l) / st --> store_lookup l st / st

| ST_Deref : t1 t1' st st',
t1 / st --> t1' / st' ->
deref t1 / st --> deref t1' / st'

| ST_Assign : v2 l st,
value v2 /\
l < length st ->
assign (loc l) v2 / st --> unit / replace l v2 st

| ST_Assign1 : t1 t1' t2 st st',
t1 / st --> t1' / st' ->
assign t1 t2 / st --> assign t1' t2 / st'

| ST_Assign2 : v1 t2 t2' st st',
value v1 /\
t2 / st --> t2' / st' ->
assign v1 t2 / st --> assign v1 t2' / st'

```
where "t1 '/' st1 '-->' t2 '/' st2" := (step (t1,st1) (t2,st2)).
```

这里有一点稍微丑陋的地方需要注意：在 ST_RefValue 规则中，我们通过编写 st ++ v1 :: nil 来扩展状态，而不是更自然的 st ++ [v1]。这样做的原因是，我们为替换定义的符号使用方括号，这与标准库中列表的符号冲突。

提示 Constructors step。

```
Definition multistep := (multi step).
Notation "t1 '/' st '-->*' t2 '/' st" :=
(multistep (t1,st) (t2,st))
(at level 40, st at level 39, t2 at level 39).
```

## 类型

为自由变量分配类型的上下文与 STLC 完全相同：从标识符到类型的部分映射。

```
Definition context := partial_map ty.
```

## 存储类型

在扩展了我们的语法和归约规则以支持引用之后，我们的最后工作是为新的构造编写类型规则（当然，还要检查这些规则是否正确！）。自然而然，关键问题是：“一个位置的类型是什么？”

首先，请注意，在对程序员实际编写的术语进行类型检查时，这个问题不会出现。具体的位置常量只出现在归约的中间结果中；它们不属于程序员编写的语言。因此，我们只需要在归约序列的中间确定一个位置的类型，例如，在尝试应用进展或保存引理时。因此，尽管我们通常将类型视为程序的静态属性，但位置的类型也取决于程序的动态进展，这是合理的。

作为第一次尝试，请注意，当我们归约包含具体位置的术语时，结果的类型取决于我们开始时的存储内容。例如，如果在存储 [unit, unit] 中归约术语 !(loc 1)，结果是 unit；如果在存储 [unit, \x:Unit.x] 中归约同一个术语，结果是 \x:Unit.x。相对于前一个存储，位置 1 的类型是 Unit，而相对于后一个存储，它的类型是 Unit->Unit。这一观察立即引导我们对位置的类型规则做出第一次尝试：

| Gamma | lookup l st : T1 |
|---|---|
| Gamma | loc l : Ref T1 |

也就是说，要找到位置 l 的类型，我们在存储中查找 l 的当前内容并计算其内容的类型 T1。位置的类型随后为 Ref T1。

这样开始之后，我们需要再进一步才能达到一致的状态。实际上，通过使术语的类型依赖于存储，我们已将类型关系从三元关系（上下文、术语和类型之间）改为四元关系（上下文、存储、术语和类型之间）。由于存储直观上是计算术语类型时的上下文的一部分，让我们将存储写在转式符左边来表示这个四元关系：Gamma ; st |- t : T。我们对引用的类型规则现在有如下形式：

```
Gamma ; st |- lookup l st : T1
------------------------------
Gamma ; st |- loc l : Ref T1
```

系统中其余的所有类型规则都以类似的方式与存储一起扩展。（其他规则不需要对存储做任何有趣的事情——只需从前提传递到结论。）

然而，这个规则还不够好。一方面，类型检查效率相当低，因为计算位置 l 的类型涉及计算 l 当前内容 v 的类型。如果 l 在术语 t 中出现多次，在为 t 构建类型推导的过程中，我们会多次重新计算 v 的类型。更糟的是，如果 v 本身包含位置，那么每次它们出现时都必须重新计算它们的类型。更糟的是，如果存储中包含循环，所提议的位置类型规则可能根本无法推导出任何内容。例如，对于这个存储，位置 0 没有有限的类型推导：

```
[\\x:Nat. (! (loc 1)) x, \\x:Nat. (! (loc 0)) x]
```

## 练习：2 星，标准 (cyclic_store)

你能找到一个术语，其归约会创建这个特定的循环存储吗？

```
(* Do not modify the following line. *)
Definition manual_grade_for_cyclic_store : option (nat*string) :=
None.
```

这些问题源于我们所提议的位置类型规则要求我们每次在术语中提到位置时都重新计算其类型。但直觉上，这不应该是必要的。毕竟，当一个位置第一次被创建时，我们知道正在存储到其中的初始值的类型。假设我们愿意强制执行一个不变量：给定位置中包含的值的类型永不改变；也就是说，尽管我们以后可能会向该位置存储其他值，但那些其他值始终与初始值具有相同的类型。换句话说，我们始终在心中为存储中的每个位置设定一个单一、确定的类型，该类型在分配位置时固定下来。然后，这些预期的类型可以收集在一起作为存储类型——一个将位置映射到类型的有限函数。

与我们见过的其他类型系统一样，对允许更新的这种保守类型限制意味着，我们将把一些可以完美归约而不会卡住的程序判定为类型错误。

就像我们对存储所做的那样，我们将简单地将存储类型表示为类型列表：索引 i 处的类型记录了我们期望存储在单元格 i 中的值的类型。

```
Definition store_ty := list ty.
```

store_Tlookup 函数检索特定索引处的类型。

```
Definition store_Tlookup (n:nat) (ST:store_ty) :=
nth n ST Unit.
```

假设我们有一个描述某个术语 t 将在其中归约的存储 st 的存储类型 ST。那么我们可以使用 ST 来计算 t 的结果的类型，而无需直接查看 st。例如，如果 ST 是 [Unit, Unit-Unit]，那么我们可以立即推断 !(loc l) 具有类型 Unit-Unit。更一般地，位置的类型规则可以用存储类型重新表述如下：

```
l < |ST|
-----------------------
Gamma; ST loc l : Ref (lookup l ST)
```

也就是说，只要 l 是一个有效位置，我们就可以通过在 ST 中查找它来计算 l 的类型。类型再次是一个四元关系，但它是基于存储类型而非具体存储进行参数化的。其余的类型规则也类似地用存储类型进行扩展。

## 类型关系

我们现在可以为带引用的 STLC 形式化类型关系。以下是我们要添加到基础 STLC（包含数字和 Unit）中的规则：

```
l < |ST|
-----------------------
Gamma; ST loc l : Ref (lookup l ST)   (T_Loc)
```

```
Gamma; ST t1 : T1
-----------------------
Gamma; ST ref t1 : Ref T1   (T_Ref)
```

```
Gamma; ST t1 : Ref T11
-----------------------
Gamma; ST !t1 : T11   (T_Deref)
```

```
Gamma; ST t1 : Ref T11
Gamma; ST t2 : T11
-----------------------
Gamma; ST t1 := t2 : Unit   (T_Assign)
```

```
Reserved Notation "Gamma ','; ST '' '|- t ':' T" (at level 40).
```

```
Inductive has_type : context -> store_ty -> tm -> ty -> Prop :=
| T_Var : Gamma ST x T,
  Gamma x = Some T ->
  Gamma ST (var x) T
| T_Abs : Gamma ST x T11 T12 t12,
  (update Gamma x T) ; ST t T ->



```coq
Gamma; ST (abs x T11 t12)      (Arrow T11 T12)
| T_App : T1 T2 Gamma ST t1 t2,
Gamma; ST t1 (Arrow T1 T2) |
Gamma; ST t2 T1 |
Gamma; ST (app t1 t2) T2
| T_Nat : Gamma ST n,
Gamma; ST (const n) Nat
| T_Succ : Gamma ST t1,
Gamma; ST t1 Nat |
Gamma; ST (succ t1) Nat
| T_Pred : Gamma ST t1,
Gamma; ST t1 Nat |
Gamma; ST (pred t1) Nat
| T_Mult : Gamma ST t1 t2,
Gamma; ST t1 Nat |
Gamma; ST t2 Nat |
Gamma; ST (mult t1 t2) Nat
| T_If0 : Gamma ST t1 t2 t3 T,
Gamma; ST t1 Nat |
Gamma; ST t2 T |
Gamma; ST t3 T |
Gamma; ST (test0 t1 t2 t3) T
| T_Unit : Gamma ST,
Gamma; ST unit Unit
| T_Loc : Gamma ST l,
l < length ST |
Gamma; ST (loc l) (Ref (store_Tlookup l ST))
| T_Ref : Gamma ST t1 T1,
Gamma; ST t1 T1 |
Gamma; ST (ref t1) (Ref T1)
| T_Deref : Gamma ST t1 T11,
Gamma; ST t1 (Ref T11) |
Gamma; ST (deref t1) T11
| T_Assign : Gamma ST t1 t2 T11,
Gamma; ST t1 (Ref T11) |
Gamma; ST t2 T11 |
Gamma; ST (assign t1 t2) Unit
```

其中 "Gamma; ST |- t \in T" := (has_type Gamma ST t T).

提示构造子 has_type.

当然，这些类型规则只有在归约过程中使用的具体存储实际上符合我们为类型检查所假设的存储类型时，才能准确预测归约结果。这一前提正好与基本 STLC 中自由变量的情况相似：

替换引理保证，如果 Gamma |- t \in T，那么我们可以用 Gamma 中列出的类型的值替换 t 中的自由变量，从而得到类型为 T 的闭合项；根据类型保持定理，如果它产生任何结果，则会归约为类型为 T 的最终结果。我们将在下面看到如何为存储和存储类型形式化类似的直觉。

然而，为了对程序员实际编写的项进行类型检查，我们不需要使用任何技巧来猜测应该使用什么存储类型。具体位置仅出现在归约的中间结果中；它们不在程序员编写的语言中。因此，我们可以简单地针对空存储类型对程序员的项进行类型检查。随着归约的进行和新位置的创建，我们总能通过查看放置在新分配单元中的初始值的类型来看到如何扩展存储类型；这种直觉在下面的类型保持定理陈述中得到形式化。

## 属性

我们的最终任务是检查带引用的 STLC 中的标准类型安全属性是否继续成立。进展定理（“类型正确的项不会卡住”）几乎可以像 STLC 一样陈述和证明；我们只需要在证明中添加几个简单的情况来处理新的构造。保持定理稍微有趣一些，所以让我们先看看它。

### 类型正确的存储

由于我们扩展了归约关系（带有初始和最终存储）和类型关系（带有存储类型），我们需要修改保持性的陈述以包含这些参数。但显然，我们不能只是添加存储和存储类型而不说明它们之间的关系——也就是说，这是错误的：

```coq
Theorem preservation_wrong1 : ST T t st t' st',
  empty; ST |- t \in T ->
  t / st --> t' / st' ->
  empty; ST |- t' \in T.
Abort.
```

如果我们根据关于存储中值类型的一组假设进行类型检查，然后根据违反这些假设的存储进行归约，结果将是灾难性的。我们说，如果存储 st 中每个位置 l 处的项具有 ST 中位置 l 处的类型，则存储 st 相对于存储类型 ST 是类型正确的。由于只有闭合项才会被存储在位置中（为什么？），因此在空上下文中对它们进行类型化就足够了。以下对 store_well_typed 的定义形式化了这一点。

```coq
Definition store_well_typed (ST:store_ty) (st:store) :=
  length ST = length st /\
  (forall l, l < length st ->
    empty; ST |- store_lookup l st \in store_Tlookup l ST).
```

非正式地，我们将写 ST st 表示 store_well_typed ST st。

直觉上，如果存储中的每个值都具有存储类型预测的类型，则存储 st 与存储类型 ST 一致。唯一微妙的一点是，在对存储中的值进行类型化时，我们向类型关系提供了完全相同的存储类型。这使我们能够对像上面看到的那样的循环存储进行类型化。

### 练习：2 星，标准 (store_not_unique)

你能找到一个存储 st 和两个不同的存储类型 ST1 和 ST2，使得 ST1 st 和 ST2 st 都成立吗？

```coq
(* FILL IN HERE *)
```

```coq
(* Do not modify the following line: *)
```

```coq
Definition manual_grade_for_store_not_unique : option (nat*string) := None.
```

我们现在可以陈述一个更接近所需保持属性的内容：

```coq
Theorem preservation_wrong2 : ST T t st t' st',
  empty; ST |- t \in T ->
  t / st --> t' / st' ->
  store_well_typed ST st ->
  empty; ST |- t' \in T.
Abort.
```

除了分配规则 ST_RefValue 之外，该陈述对所有归约规则都适用。问题是，该规则产生的存储比初始存储具有更大的域，从而使上述陈述的结论无效：如果 st' 包含对新位置 l 的绑定，那么 l 不能在 ST 的域中，并且 t'（它肯定提到 l）在 ST 下不可类型化。

## 扩展存储类型

显然，由于存储在归约过程中可以增大，我们还需要允许存储类型增长。这促使了以下定义。我们说存储类型 ST' 扩展 ST，如果 ST' 只是在 ST 的末尾添加了一些新类型。

```coq
Inductive extends : store_ty -> store_ty -> Prop :=
  | extends_nil : ST',
    extends ST' nil
  | extends_cons : x ST' ST,
    extends ST' ST ->
    extends (x::ST') (x::ST).
Hint Constructors extends.
```

我们需要一些关于扩展上下文的技术性引理。

首先，在扩展的存储类型中查找类型会产生与原始存储类型相同的结果：

```coq
Lemma extends_lookup : forall l ST ST',
  l < length ST ->
  extends ST' ST ->
  store_Tlookup l ST' = store_Tlookup l ST.
```

其次，如果 ST' 扩展 ST，则 ST' 的长度至少为 ST 的长度。

```coq
Lemma length_extends : forall l ST ST',
  l < length ST ->
  extends ST' ST ->
  l < length ST'.
```

最后，ST ++ T 扩展 ST，并且 extends 具有自反性。

```coq
Lemma extends_app : ST T,
  extends (ST ++ T) ST.
```

```coq
Lemma extends_refl : ST,
  extends ST ST.
```

### 保持性，终于

我们现在可以给出类型保持属性的最终正确陈述：

```coq
Definition preservation_theorem := forall ST t' T st st',
  empty; ST |- t \in T ->
  store_well_typed ST st ->
  t / st --> t' / st' ->
  exists ST',
    extends ST' ST /\
    empty; ST' |- t' \in T /\
    store_well_typed ST' st'.
```

请注意，保持定理仅断言存在某个扩展 ST 的存储类型 ST'（即，在所有旧位置的值上与 ST 一致），使得新项 t' 相对于 ST' 是类型正确的；它并不告诉我们 ST' 到底是什么。当然，直觉上很清楚，ST' 要么就是 ST，要么正好是 ST ++ T1::nil，其中 T1 是扩展存储 st ++ v1::nil 中值 v1 的类型，但明确陈述这一点会使定理陈述复杂化，而实际上并不会使其更有用：上面较弱的版本已经处于正确的形式（因为其结论蕴含其假设），可以反复“转动曲柄”并得出结论：每个归约步骤序列都保持类型正确性。将其与进展属性结合，我们就得到了通常的保证：“类型正确的程序永远不会出错。”

为了证明这一点，像往常一样，我们需要一些引理。

## 替换引理

首先，我们需要标准替换引理的一个简单扩展，以及我们在 STLC 的替换引理证明中使用的关于上下文不变性的相同机制。

```coq
Inductive appears_free_in : string -> tm -> Prop :=
| afi_var : x,
  appears_free_in x (var x)
| afi_appl : x t1 t2,
  appears_free_in x t1 -> appears_free_in x (app t1 t2)
| afi_app2 : x t1 t2,
  appears_free_in x t2 -> appears_free_in x (app t1 t2)
| afi_abs : x y T11 t12,
  y # x ->
  appears_free_in x t12 ->
  appears_free_in x (abs y T11 t12)
| afi_succ : x t1,
  appears_free_in x t1 ->
  appears_free_in x (succ t1)
| afi_pred : x t1,
  appears_free_in x t1 ->
  appears_free_in x (pred t1)
| afi_mult1 : x t1 t2,
  appears_free_in x t1 ->
  appears_free_in x (mult t1 t2)
| afi_mult2 : x t1 t2,
  appears_free_in x t2 ->
  appears_free_in x (mult t1 t2)
| afi_if0_1 : x t1 t2 t3,
  appears_free_in x t1 ->
  appears_free_in x (test0 t1 t2 t3)
| afi_if0_2 : x t1 t2 t3,
  appears_free_in x t2 ->
  appears_free_in x (test0 t1 t2 t3)
| afi_if0_3 : x t1 t2 t3,
  appears_free_in x t3 ->
  appears_free_in x (test0 t1 t2 t3)
| afi_ref : x t1,
  appears_free_in x t1 -> appears_free_in x (ref t1)
| afi_deref : x t1,
  appears_free_in x t1 -> appears_free_in x (deref t1)
| afi_assign1 : x t1 t2,
  appears_free_in x t1 -> appears_free_in x (assign t1 t2)
| afi_assign2 : x t1 t2,
  appears_free_in x t2 -> appears_free_in x (assign t1 t2).
```





## 赋值保存存储类型

接下来，我们必须证明，将存储中某个单元的内容替换为适当类型的新值不会改变存储的整体类型。（这对于 ST_Assign 规则是必需的。）

```coq
Hint Constructors appears_free_in.

Lemma free_in_context : forall x t T Gamma ST,
  appears_free_in x t ->
  Gamma; ST |- t \in T ->
  exists T', Gamma x = Some T'.

Lemma context_invariance : forall Gamma Gamma' ST t T,
  Gamma; ST |- t \in T ->
  (forall x, appears_free_in x t -> Gamma x = Gamma' x) ->
  Gamma'; ST |- t \in T.

Lemma substitution_preserves_typing : forall Gamma ST x s S t T,
  empty; ST |- s \in S ->
  (update Gamma x S); ST |- t \in T ->
  Gamma; ST |- [x:=s]t \in T.
```

```coq
Lemma assign_pres_store_typing : forall ST st l t,
  l < length st ->
  store_well_typed ST st ->
  empty; ST |- t \in store_Tlookup l ST ->
  store_well_typed ST (replace l t st).
```

## 存储的弱化

最后，我们需要一个关于存储类型的引理，指出如果将一个存储类型扩展一个新位置，那么扩展后的存储类型仍然允许我们为相同的项分配与原始存储类型相同的类型。

（这个引理被称为 store_weakening，因为它类似于证明理论中发现的“弱化”引理，这些引理表明，向某个逻辑理论添加新假设不会减少可证明定理的集合。）

```coq
Lemma store_weakening : forall Gamma ST ST' t T,
  extends ST' ST ->
  Gamma; ST |- t \in T ->
  Gamma; ST' |- t \in T.
```

我们可以使用 store_weakening 引理来证明，如果一个存储相对于某个存储类型是良好类型化的，那么用新项 t 扩展的存储仍将相对于扩展了 t 的类型的存储类型是良好类型化的。

```coq
Lemma store_well_typed_app : forall ST st t1 T1,
  store_well_typed ST st ->
  empty; ST |- t1 \in T1 ->
  store_well_typed (ST ++ T1::nil) (st ++ t1::nil).
```

## 保存性！

现在一切准备就绪，保存性的证明实际上相当直接。

首先从一个技术性引理开始：

```coq
Lemma nth_eq_last : forall A (l:list A) x d,
  nth (length l) (l ++ x::nil) d = x.
```

最后，这里是保存性定理及其证明：

```coq
Theorem preservation : forall ST t t' T st st',
  empty; ST |- t \in T ->
  store_well_typed ST st ->
  t / st --> t' / st' ->
  exists ST',
    (empty; ST' |- t' \in T
   /\ store_well_typed ST' st').
```

## 练习：3 星，标准 (preservation_informal)

撰写保存性定理的仔细非正式证明，重点关注 T_App、T_Deref、T_Assign 和 T_Ref 情况。

```
(* FILL IN HERE *)
```

```
(* Do not modify the following line: *)
```

```coq
Definition manual_grade_for_preservation_informal : option
  (nat*string) := None.
```

## 进度性

如我们所说，该系统的进度性证明相当容易；证明与 STLC 的进度性证明非常相似，只是为新的语法结构增加了几个新情况。

```coq
Theorem progress : forall ST t T st,
  empty; ST |- t \in T ->
  store_well_typed ST st ->
  (value t \/ exists t' st', t / st --> t' / st').
```

## 引用与非终止

关于 STLC 的一个重要事实（在 Norm 章中证明）是它是 _归一化的_ —— 也就是说，每个良好类型化的项都可以在有限步骤内归约为一个值。

STLC + 引用又如何呢？令人惊讶的是，添加引用会导致我们失去归一化属性：存在 STLC + 引用中的良好类型化项，它们可以无限地继续归约，而永远达不到范式！

我们如何构造这样的项？主要思想是创建一个调用自身的函数。我们首先创建一个调用存储在引用单元中的另一个函数的函数；诀窍是我们随后偷偷加入一个对自身的引用！

```
(\r:Ref (Unit -> Unit).
  r := (\x:Unit. (!r) unit); (!r) unit

(ref (\x:Unit.unit))
```

首先，ref (\x:Unit.unit) 创建一个指向类型为 Unit -> Unit 的单元的引用。然后我们将此引用作为参数传递给一个函数，该函数将其绑定到名称 r，并将其赋值给函数 \x:Unit.(!r) unit —— 也就是说，该函数忽略其参数并在参数 unit 上调用存储在 r 中的函数；但当然，那个函数就是它自身！为了启动发散循环，我们通过求值 (!r) unit 来执行存储在单元中的函数。

以下是在 Coq 中的发散项：

```coq
Module ExampleVariables.

Open Scope string_scope.

Definition x := "x".
Definition y := "y".
Definition r := "r".
Definition s := "s".

End ExampleVariables.

Module RefsAndNontermination.
Import ExampleVariables.

Definition loop_fun :=
  abs x Unit (app (deref (var r)) unit).

Definition loop :=
  app
    (abs r (Ref (Arrow Unit Unit))
      (tseq (assign (var r) loop_fun)
        (app (deref (var r)) unit)))
    (ref (abs x Unit unit)).
```

这个项是良好类型化的：

```coq
Lemma loop_typeable : forall T, empty; nil |- loop \in T.
```

为了正式证明该项发散，我们首先定义单步归约关系的 step_closure，记作 -->+。这与单步归约的自反步闭包（我们一直写作 -->*）类似，只是它不是自反的：t -->+ t' 表示 t 可以通过一步或多步归约到达 t'。

```coq
Inductive step_closure {X:Type} (R: relation X) : X -> X -> Prop :=
  | sc_one : (x y : X),
      R x y -> step_closure R x y
  | sc_step : (x y z : X),
      R x y ->
      step_closure R y z ->
      step_closure R x z.
```

```coq
Definition multistep1 := (step_closure step).
Notation "t1 '->*' t2 -->* t2 'st' :=
   (multistep1 (t1,t2) (t2,st))"
   (at level 40, st at level 39, t2 at level 39).
```

现在，我们可以证明表达式 loop 归约为表达式 !(loc 0) unit 和大小为一的存储 [r:=(loc 0)]loop_fun。

为方便起见，我们引入 normalize 策略的一个小变体，称为 reduce，它在每一步都尝试用 multi_refl 求解目标，而不是等到目标无法再归约为止。当然，重点在于 loop 不会归一化，因此旧的 normalize 策略将陷入无限循环，永远地归约它！

```coq
Ltac print_goal := match goal with ?x idtac x end.
Ltac reduce :=
  repeat [print_goal; eapply multi_step ;
          [ (eauto 10; fail) | (instantiate; compute)] ;
          try solve [apply multi_refl]].
```

接下来，我们使用 reduce 证明 loop 从空存储开始归约为 !(loc 0) unit。

```coq
Lemma loop_steps_to_loop_fun :
  loop / nil -->*
  app (deref (loc 0)) unit / cons [(r:=loc 0)loop_fun] nil.
Proof.
  unfold loop.
  reduce.
Qed.
```

最后，我们证明后一个表达式在两步内归约为它自身！！

```coq
Lemma loop_fun_step_self :
  app (deref (loc 0)) unit / cons [(r:=loc 0)loop_fun] nil -->+
  app (deref (loc 0)) unit / cons [(r:=loc 0)loop_fun] nil.
```

## 练习：4 星，标准 (factorial_ref)

使用上述思想在带引用的 STLC 中实现一个阶乘函数。（无需正式证明它确实表现得像阶乘。只需取消下面示例的注释，以确保它在应用于参数 4 时给出正确结果。）

```coq
Definition factorial : tm
(* REPLACE THIS LINE WITH ":= _your_definition_ ." *).
Admitted.
```

```coq
Lemma factorial_type : empty; nil |- factorial \in (Arrow Nat Nat).
Proof with eauto.
(* FILL IN HERE *) Admitted.
```

如果你的定义正确，你应该能够只取消下面示例的注释；证明应该使用 reduce 策略完全自动化。

```
(*
Lemma factorial_4 : exists st,
app factorial (const 4) / nil -->* const 24 / st.
Proof.
exists. unfold factorial. reduce.
Qed.
*)
```

## 附加练习

## 练习：5 星，标准，可选 (garbage_collector)

挑战问题：修改我们的形式化以包含垃圾回收的说明，并证明它满足你能想到的关于它的任何良好属性。

```coq
End RefsAndNontermination.
End STLCRef.
```

```
(* Thu Feb 7 20:09:25 EST 2019 *)
```





## 记录子类型

## 带记录的子类型

本章将纯 STLC 的两个重要扩展——记录（来自 Records 章节）和子类型（来自 Sub 章节）——相结合，并探讨它们之间的交互作用。大部分概念已在前面章节中讨论过，因此此处的表述较为简洁。我们仅在涉及非标准之处时加以注释。

```coq
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Strings.String.
From PLF Require Import Maps.
From PLF Require Import Smallstep.
From PLF Require Import MoreStlc.
```

## 核心定义

### 语法

```coq
Inductive ty : Type :=
  (* proper types *)
  | Top : ty
  | Base : string -> ty
  | Arrow : ty -> ty -> ty
  (* record types *)
  | RNil : ty
  | RCons : string -> ty -> ty -> ty.

Inductive tm : Type :=
  (* proper terms *)
  | var : string -> tm
  | app : tm -> tm -> tm
  | abs : string -> ty -> tm -> tm
  | rproj : tm -> string -> tm
  (* record terms *)
  | rnil : tm
  | rcons : string -> tm -> tm -> tm.
```

### 良构性

项和类型的语法稍显宽松，因为它允许出现诸如记录类型的最终“尾”为 Top 或某个箭头类型而非 RNil 等情况。为避免此类情况，有必要假设我们遇到的所有记录类型和项都遵循一些简单的良构性条件。

一个有趣的技术问题是：如果丢弃这些条件，系统的基本性质——进展（progress）和保存（preservation）——是否仍然成立。我认为它们成立，并鼓励有动力的读者尝试从类型化和子类型的定义中删除这些条件，并相应调整本章其余部分的证明来验证这一点。这并非一项平凡的练习（否则我早就做了！），但不应涉及改变证明的基本结构。如果有人确实这样做了，请告知我。---BCP 5/16.

```coq
Inductive record_ty : ty -> Prop :=
| RTnil :
  record_ty RNil
| RTcons : i T1 T2,
  record_ty (RCons i T1 T2).
```

```coq
Inductive record_tm : tm -> Prop :=
| rtnil :
  record_tm rnil
| rtcons : i t1 t2,
  record_tm (rcons i t1 t2).
```

```coq
Inductive well_formed_ty : ty -> Prop :=
| wfTop :
  well_formed_ty Top
| wfBase : i,
  well_formed_ty (Base i)
| wfArrow : T1 T2,
  well_formed_ty T1 ->
  well_formed_ty T2 ->
  well_formed_ty (Arrow T1 T2)
| wfrNil :
  well_formed_ty RNil
| wfrCons : i T1 T2,
  well_formed_ty T1 ->
  well_formed_ty T2 ->
  record_ty T2 ->
  well_formed_ty (RCons i T1 T2).
```

Hint Constructors record_ty record_tm well_formed_ty.

## 替换

替换和归约与前文相同。

```coq
Fixpoint subst (x:string) (s:tm) (t:tm) : tm :=
  match t with
  | var y => if eqb_string x y then s else t
  | abs y T t1 => abs y T (if eqb_string x y then t1
                             else (subst x s t1))
  | app t1 t2 => app (subst x s t1) (subst x s t2)
  | rproj t1 i => rproj (subst x s t1) i
  | rnil => rnil
  | rcons i t1 tr2 => rcons i (subst x s t1) (subst x s tr2)
  end.
```

Notation "'[' x ':= s ']' t" := (subst x s t) (at level 20).

## 归约

```coq
Inductive value : tm -> Prop :=
| v_abs : x T t,
  value (abs x T t)
| v_rnil : value rnil
| v_rcons : v v vr,
  value v ->
  value vr ->
  value (rcons i v vr).
```

Hint Constructors value.

```coq
Fixpoint Tlookup (i:string) (Tr:ty) : option ty :=
  match Tr with
  | RCons i' T Tr' =>
    if eqb_string i i' then Some T else Tlookup i Tr'
  | _ => None
  end.
```

```coq
Fixpoint tlookup (i:string) (tr:tm) : option tm :=
  match tr with
  | rcons i' t tr' =>
    if eqb_string i i' then Some t else tlookup i tr'
  | _ => None
  end.
```

Reserved Notation "t1 '-->' t2" (at level 40).

Inductive step : tm -> tm -> Prop :=
```coq
| ST_AppAbs : x T t12 v2,
  value v2 ->
  (app (abs x T t12) v2) --> [x:=v2]t12
| ST_App1 : t1 t1' t2,
  t1 --> t1' ->
  (app t1 t2) --> (app t1' t2)
| ST_App2 : v1 T2 t2',
  value v1 ->
  t2 --> t2' ->
  (app v1 t2') --> (app v1 t2')
| ST_Proj1 : tr tr' i,
  tr --> tr' ->
  (rproj tr i) --> (rproj tr' i)
| ST_ProjRcd : tr i vi,
  value tr ->
  tlookup i tr = Some vi ->
  (rproj tr i) --> vi
| ST_Rcd_Head : i t1 t1' tr2,
  t1 --> t1' ->
  (rcons i t1 tr2) --> (rcons i t1' tr2)
| ST_Rcd_Tail : i v1 tr2 tr2',
  value v1 ->
  tr2 --> tr2' ->
  (rcons i v1 tr2) --> (rcons i v1 tr2')
where "t1 --> t2" := (step t1 t2).
```

Hint Constructors step.

## 子类型

现在我们来到有趣的部分，即我们添加的特性开始相互作用的地方。我们首先定义子类型关系，并发展其一些重要的技术性质。

### 定义

子类型的定义基本上就是我们在 Sub 章节讨论记录子类型时勾勒的内容，但我们需要在某些规则中添加良构性边界条件。此外，我们用处理仅第一个字段的二元规则取代了“n 元”的宽度、深度和置换子类型规则。

```coq
Reserved Notation "T '<:' U" (at level 40).
Inductive subtype : ty -> ty -> Prop :=
(* Subtyping between proper types *)
| S_Refl : T,
  well_formed_ty T ->
  T <: T
| S_Trans : S U T,
  S <: U ->
  U <: T ->
  S <: T
| S_Top : S,
  well_formed_ty S →
  S <: Top
| S_Arrow : S1 S2 T1 T2,
  T1 <: S1 →
  S2 <: T2 →
  Arrow S1 S2 <: Arrow T1 T2
(* Subtyping between record types *)
| S_RcdWidth : i T1 T2,
  well_formed_ty (RCons i T1 T2) →
  RCons i T1 T2 <: RNil
| S_RcdDepth : i S1 T1 Sr2 Tr2,
  S1 <: T1 →
  Sr2 <: Tr2 →
  record_ty Sr2 →
  record_ty Tr2 →
  RCons i S1 Sr2 <: RCons i T1 Tr2
| S_RcdPerm : i1 i2 T1 T2 Tr3,
  well_formed_ty (RCons i1 T1 (RCons i2 T2 Tr3)) →
  i1 ≠ i2 →
  RCons i1 T1 (RCons i2 T2 Tr3)
  <: RCons i2 T2 (RCons i1 T1 Tr3)
```

where "T <:' U" := (subtype T U).

Hint Constructors subtype.

### 示例

```coq
Module Examples.
Open Scope string_scope.

Notation x := "x".
Notation y := "y".
Notation z := "z".
Notation j := "j".
Notation k := "k".
Notation i := "i".
Notation A := (Base "A").
Notation B := (Base "B").
Notation C := (Base "C").

Definition TRcd_j :=
  (RCons j (Arrow B B) RNil). (* (j:B→B) *)

Definition TRcd_kj :=
  RCons k A (TRcd_j). (* (k:C→C,j:B→B) *)

Example subtyping_example_0 :
  subtype (Arrow C TRcd_kj)
    (Arrow C RNil).
```

```coq
(* C->[k:A=>A,j:B=>B] <: C->[C->] {*} *)
Proof.
apply S_Arrow.
apply S_Refl. auto.
unfold TRcd_kj, TRcd_j. apply S_RcdWidth; auto.
Qed.
```

以下事实在 Coq 中大多容易证明。为了获得最大收益，请确保你也理解如何在纸上证明它们！

#### 练习：2 星，标准 (subtyping_example_1)

```coq
Example subtyping_example_1 :
  subtype TRcd_kj TRcd_j.
(* [k:A=>A,j:B=>B] <: [j:B=>B] {*} *)
Proof with eauto.
(* FILL IN HERE *) Admitted.
```

#### 练习：1 星，标准 (subtyping_example_2)

```coq
Example subtyping_example_2 :
  subtype (Arrow Top TRcd_kj)
          (Arrow (Arrow C C) TRcd_j).
(* Top->[k:A=>A,j:B=>B] <: (C->C)->[j:B=>B] {*} *)
Proof with eauto.
(* FILL IN HERE *) Admitted.
```

#### 练习：1 星，标准 (subtyping_example_3)

```coq
Example subtyping_example_3 :
  subtype (Arrow Rnil (RCons j A Rnil))
          (Arrow (RCons k B Rnil) Rnil).
(* [ ]->[j:A] <: [k:B]->[ ] {*} *)
Proof with eauto.
(* FILL IN HERE *) Admitted.
```

#### 练习：2 星，标准 (subtyping_example_4)

```coq
Example subtyping_example_4 :
  subtype (RCons x A (RCons y B (RCons z Rnil)))
          (RCons z C (RCons y B (RCons x A Rnil))).
(* [x:A,y:B,z:C] <: [z:C,y:B,x:A] {*} *)
Proof with eauto.
(* FILL IN HERE *) Admitted.
```

End Examples.

## 子类型的性质

### 良构性

要开始证明关于子类型的内容，我们需要几个技术性引理，它们直观上（1）允许我们从子类型推导中提取嵌入的良构性假设，以及（2）记录良构记录类型的字段本身也是良构类型这一事实。

```coq
Lemma subtype__wf : S T,
  subtype S T ->
  well_formed_ty T -> well_formed_ty S.
```

```coq
Lemma wf_rcd_lookup : i T Ti,
  well_formed_ty T ->
  Tlookup i T = Some Ti ->
  well_formed_ty Ti.
```

### 字段查找

在存在子类型的情况下，记录匹配引理变得稍微复杂一些，原因有二。首先，记录类型不再必然描述相应项的确切结构。其次，基于类型化推导进行归纳推理一般来说变得更加困难，因为类型化不再是语法导向的。

```coq
Lemma rcd_types_match : S i Ti,
  subtype S T ->
  Tlookup i T = Some Ti ->
  forall Si, Tlookup i S = Some Si -> subtype Si Ti.
```

#### 练习：3 星，标准 (rcd_types_match_informal)

编写 rcd_types_match 引理的仔细非正式证明。

```coq
(* FILL IN HERE *)
```

```coq
(* Do not modify the following line: *)
Definition manual_grade_for_rcd_types_match_informal : option
  (nat*string) := None.
```

### 反演引理





### 练习：3 星，标准，可选 (sub_inversion_arrow)

```
Lemma sub_inversion_arrow : U V1 V2,
subtype U (Arrow V1 V2) ->
forall U1 U2, U = Arrow U1 U2 -> subtype V1 U1 -> subtype U2 V2.
```

## 类型化

```
Definition context := partial_map ty.
```

```
Reserved Notation "Gamma '|- t 'in' T" (at level 40).
```

```
Inductive has_type : context -> tm -> ty -> Prop :=
  | T_Var : Gamma x T,
    Gamma x = Some T ->
    well_formed_ty T ->
    Gamma |- x \in T
  | T_Abs : Gamma x T11 T12 t12,
    well_formed_ty T11 ->
    update Gamma x T11 |- t12 \in T12 ->
    Gamma |- abs x T11 t12 \in Arrow T11 T12
  | T_App : T1 T2 Gamma t1 t2,
    Gamma |- t1 \in Arrow T1 T2 ->
    Gamma |- t2 \in T1 ->
    Gamma |- app t1 t2 \in T2
  | T_Proj : Gamma i t T Ti,
    Gamma |- t \in T ->
    Tlookup i T = Some Ti ->
    Gamma |- rproj i t \in Ti
  (* Subsumption *)
  | T_Sub : Gamma t S T,
    Gamma |- t \in S ->
    subtype S T ->
    Gamma |- t \in T
  (* Rules for record terms *)
  | T_RNil : Gamma,
    Gamma |- rnil \in RNil
  | R_Cons : Gamma i t T tr Tr,
    Gamma |- t \in T ->
    Gamma |- tr \in Tr ->
    record_ty Tr ->
    record_tm tr ->
    Gamma |- rcons i t tr \in RCons i T Tr
```

```
where "Gamma '|- t 'in' T" := (has_type Gamma t T).
```

```
Hint Constructors has_type.
```

### 类型化示例

```
Module Examples2.
Import Examples.
```

### 练习：1 星，标准 (typing_example_0)

```
Definition trcd_kj :=
  (rcons k (abs z A (var z))
    (rcons j (abs z B (var z))
      rnil)).
```

```
Example typing_example_0 :
  has_type empty
    (rcons k (abs z A (var z))
      (rcons j (abs z B (var z))
        rnil))
  trcd_kj.
(* empty
   (k=(\z:A.z), j=(\z:B.z)) : (k:A=>A, j:B=>B) *)
```

### 练习：2 星，标准 (typing_example_1)

```
Example typing_example_1 :
  has_type empty
    (app (abs x trcd_j (rproj (var x) j))
      (trcd_kj))
  (Arrow B B).
(* empty
   (\x:(k:A=>A,j:B=>B). x.j)
   (k=(\z:A.z), j=(\z:B.z))
   : B=>B *)
```

### 练习：2 星，标准，可选 (typing_example_2)

```
Example typing_example_2 :
  has_type empty
    (app (abs z (Arrow (Arrow C C) trcd_j)
      (rproj (app (var z)
        (abs x C (var x))))
      j))
    (abs z (Arrow (Arrow C C) trcd_kj))
  (Arrow B B).
(* empty
   (\z:(C=>C)=>{j:B=>B}. (z (\x:C.x)).j)
   (\z:C=>C. (k=(\z:A.z), j=(\z:B.z)))
   : B=>B *)
```

```
End Examples2.
```

## 类型化的性质

### 良构性

```
Lemma has_type_wf : Gamma t T,
has_type Gamma t T -> well_formed_ty T.
```

```
Lemma step_preserves_record_tm : tr tr',
record_tm tr ->
tr --> tr' ->
record_tm tr'.
```

### 字段查找

```
Lemma lookup_field_in_value : v T i Ti,
value v ->
has_type empty v T ->
Tlookup i T = Some Ti ->
forall vi, tlookup i v = Some vi -> has_type empty vi Ti.
```

### 进步性

### 练习：3 星，标准 (canonical_forms_of_arrow_types)

```
Lemma canonical_forms_of_arrow_types : Gamma s T1 T2,
has_type Gamma s (Arrow T1 T2) ->
value s ->
forall x S1 s2, s = abs x S1 s2.
```

```
Theorem progress : t T,
has_type empty t T ->
value t \/ exists t', t --> t'.
```

定理：对于任意项 t 和类型 T，如果 empty |- t : T，则 t 是一个值，或者存在某项 t' 使得 t --> t'。

证明：设 t 和 T 满足 empty |- t : T。我们对给定的类型化推导进行归纳。

- 如果类型化推导的最后一步是 T_Abs 或 T_RNil，则结论立即成立，因为抽象和 {} 始终是值。T_Var 的情况是空的，因为变量在空上下文中不能被类型化。

- 如果类型化推导的最后一步由 T_App 给出，则存在项 t1、t2 和类型 T1、T2，使得 t = t1 t2，T = T2，empty |- t1 : T1 -> T2 且 empty |- t2 : T1。

这些类型化推导的归纳假设得出：t1 是值或可以归约，且 t2 是值或可以归约。

- 假设存在某项 t1' 使得 t1 --> t1'。则由 ST_App1 得 t1 t2 --> t1' t2。

- 否则，t1 是一个值。

- 假设存在某项 t2' 使得 t2 --> t2'。由于 t1 是值，由规则 ST_App2 得 t1 t2 --> t1 t2'。

- 否则，t2 是一个值。根据引理 canonical_forms_of_arrow_types，存在某些 x、S1 和 s2 使得 t1 = \x:S1.s2。但由于 t2 是值，由 ST_AppAbs 得 (\x:S1.s2) t2 --> [x:=t2]s2。

- 如果推导的最后一步由 T_Proj 给出，则存在某项 tr、类型 Tr 和标签 i，使得 t = tr.i，empty |- tr : Tr，且 Tlookup i Tr = Some T。

根据归纳假设，tr 要么是值，要么可以归约。如果存在某项 tr' 使得 tr --> tr'，则由规则 ST_Proj1 得 tr.i --> tr'.i。

如果 tr 是值，则引理 lookup_field_in_value 得出存在某项 ti 使得 tlookup i tr = Some ti。由此，由规则 ST_ProjRcd 得 tr.i --> ti。

- 如果推导的最后一步由 T_Sub 给出，则存在类型 S 使得 S <: T 且 empty |- t : S。所需结果正是类型化子推导的归纳假设。

- 如果推导的最后一步由 T_RCons 给出，则存在某些项 t1、tr，类型 T1、Tr 和标签 t，使得 t = (i=t1, tr)，T = (i:T1, Tr)，record_ty tr，record_tm tr，empty |- t1 : T1 且 empty |- tr : Tr。

这些类型化推导的归纳假设得出：t1 是值或可以归约，且 tr 是值或可以归约。我们分别考虑每种情况：

- 假设存在某项 t1' 使得 t1 --> t1'。则由规则 ST_Rcd_Head 得 (i=t1, tr) --> (i=t1', tr)。

- 否则，t1 是一个值。

- 假设存在某项 tr' 使得 tr --> tr'。由于 t1 是值，由规则 ST_Rcd_Tail 得 {i=t1, tr} --> {i=t1, tr'}。

- 否则，tr 也是一个值。因此，{i=t1, tr} 是一个值，由 v_rcons 得出。

### 反演引理

```
Lemma typing_inversion_var : Gamma x T,
has_type Gamma (var x) T ->
forall S, Gamma x = Some S -> subtype S T.
```

```
Lemma typing_inversion_app : Gamma t1 t2 T2,
has_type Gamma (app t1 t2) T2 ->
forall T1, has_type Gamma t1 (Arrow T1 T2) -> has_type Gamma t2 T1.
```

```
Lemma typing_inversion_abs : Gamma x S1 t2 T,
has_type Gamma (abs x S1 t2) T ->
exists S2, subtype (Arrow S1 S2) T /\
has_type (update Gamma x S1) t2 S2.
```

```
Lemma typing_inversion_proj : Gamma i t1 Ti,
has_type Gamma (rproj t1 i) Ti ->
exists T Si, Tlookup i T = Some Si /\ subtype Si Ti /\ has_type Gamma t1 T.
```

```
Lemma typing_inversion_rcons : Gamma i ti tr T,
has_type Gamma (rcons i ti tr) T ->
exists Si Sr, subtype (RCons i Si Sr) T /\
has_type Gamma ti Si /\ record_tm tr /\ has_type Gamma tr Sr.
```

```
Lemma abs_arrow : x S1 s2 T1 T2,
has_type empty (abs x S1 s2) (Arrow T1 T2) ->
subtype T1 S1 ->
has_type (update empty x S1) s2 T2.
```

### 上下文不变性

```
Inductive appears_free_in : string -> tm -> Prop :=
  | afi_var : x,
    appears_free_in x (var x)
  | afi_appl : x t1 t2,
    appears_free_in x t1 -> appears_free_in x (app t1 t2)
  | afi_app2 : x t1 t2,
    appears_free_in x t2 -> appears_free_in x (app t1 t2)
  | afi_abs : x y T11 t12,
    y <> x ->
    appears_free_in x t12 ->
    appears_free_in x (abs y T11 t12)
  | afi_proj : x t i,
    appears_free_in x t ->
    appears_free_in x (rproj t i)
  | afi_rhead : x i t tr,
    appears_free_in x t ->
    appears_free_in x (rcons i t tr)
  | afi_rtail : x i t tr,
    appears_free_in x tr ->
    appears_free_in x (rcons i t tr).
```

```
Hint Constructors appears_free_in.
```

```
Lemma context_invariance : Gamma Gamma' t S,
  has_type Gamma t S ->
  forall x, appears_free_in x t -> Gamma x = Gamma' x ->
  has_type Gamma' t S.
```

```
Lemma free_in_context : x t T Gamma,
  appears_free_in x t ->
  has_type Gamma t T ->
  exists T', Gamma x = Some T'.
```

### 保存性

```
Lemma substitution_preserves_typing : Gamma X U v t S,
  has_type (update Gamma X U) t S ->
  has_type empty v U ->
  has_type Gamma ([X:=v]t) S.
```

```
Theorem preservation : t t' T,
  has_type empty t T ->
  t --> t' ->
  has_type empty t' T.
```

定理：如果 t、t' 是项，T 是类型，且 empty |- t : T 与 t --> t'，则 empty |- t' : T。

证明：设 t 和 T 满足 empty |- t : T。我们对该类型化推导的结构进行归纳，t' 保持一般性。T_Abs 和 T_RNil 的情况是空的，因为抽象和 {} 不会归约。T_Var 的情况也是空的，因为上下文为空。

- 如果推导的最后一步由 T_App 给出，则存在项 t1、t2 和类型 T1、T2，使得 t = t1 t2，T = T2，empty |- t1 : T1 -> T2 且 empty |- t2 : T1。

通过检查归约关系的定义，t1 t2 有三种归约方式。ST_App1 和 ST_App2 的情况直接由类型化子推导的归纳假设以及 T_App 的使用得出。

- 假设 t1 t2 通过 ST_AppAbs 归约。则存在某类型 S 和项 t12 使得 t1 = \x:S.t12，且 t' = [x:=t2]t12。

根据引理 abs_arrow，我们有 T1 <: S 且 x:S1 s2 : T2。随后，根据引理 substitution_preserves_typing，得到 empty [x:=t2]t12 : T2，如所期望。

- 如果推导的最后一步由 T_Proj 给出，则存在某项 tr、类型 Tr 和标签 i，使得 t = tr.i，empty |- tr : Tr，且 Tlookup i Tr = Some T。

该类型化推导的归纳假设告诉我们：对于任意项 tr'，如果 tr --> tr'，则 empty |- tr' : Tr。检查归约关系的定义可知，投影有两种归约方式。ST_Proj1 的情况直接由归纳假设得出。

相反，假设 tr.i 通过 ST_ProjRcd 归约。则 tr 是值，且存在某项 vi 使得 tlookup i tr = Some vi 并且 t' = vi。但根据引理 lookup_field_in_value，得到 empty |- vi : T，如所期望。

- 如果推导的最后一步由 T_Sub 给出，则存在类型 S 使得 S <: T 且 empty |- t : S。结果直接由类型化子推导的归纳假设以及 T_Sub 的应用得出。

- 如果推导的最后一步由 T_RCons 给出，则存在某些项 t1、tr，类型 T1、Tr 和标签 t，使得 t = (i=t1, tr)，T = (i:T1, Tr)，record_ty tr，record_tm tr，empty |- t1 : T1 且 empty |- tr : Tr。

根据归约关系的定义，t 必须通过 ST_Rcd_Head 或 ST_Rcd_Tail 归约。第一种情况下，结果由 t1 的类型化推导的归纳假设及 T_RCons 得出。第二种情况下，结果由 tr 的类型化推导的归纳假设、T_RCons 以及 step_preserves_record_tm 引理的使用得出。




## 规范化

## 简单类型 λ 演算的规范化

```
Set Warnings "-notation-overridden,-parsing".
From Coq Require Import Lists.List. Import ListNotations.
From Coq Require Import Strings.String.
From PLF Require Import Maps.
From PLF Require Import Smallstep.

Hint Constructors multi.
```

> (* 本章由 Andrew Tolmach 编写和维护 *)

本章是可选章节，基于 Pierce 的 _类型与程序设计语言_ (_Types and Programming Languages_) 第 12 章。将两章一起阅读可能会有所帮助，因为该章包含此处未重复的解释和非正式证明。

在本章中，我们考虑简单类型 λ 演算的另一个基本理论性质：即，类型正确的程序的求值保证在有限步骤内停止——也就是说，每个类型正确的项都是 _可规范化的_。

与我们迄今考虑过的类型安全性质不同，规范化性质不扩展到全功能编程语言，因为这些语言几乎总是用诸如一般递归（参见 MoreStlc 章节）或递归类型等构造扩展简单类型 λ 演算，这些构造可用于编写非终止程序。然而，当我们考虑多态版本的 λ 演算（如 System F-omega）的元理论时，规范化问题会在类型层面重新出现：在这个系统中，类型语言实际上包含了简单类型 λ 演算的一个副本，而类型检查算法的终止将取决于类型表达式上的“规范化”操作保证终止这一事实。

研究规范化证明的另一个原因是，它们是类型理论文献中最优美——也是最令人震撼——的数学之一，通常（如本章所示）涉及 _逻辑关系_ 这一基本证明技术。

我们在此考虑的演算是基于单个基类型 `bool` 并带有对的简单类型 λ 演算。我们将为基本 λ 演算项提供大部分细节，将 `bool` 视为未解释的基类型，并将布尔运算符和对的扩展留给读者。即使对于基础演算，规范化也并非完全平凡，因为每个项的归约都可能在子项中复制可归约表达式。

## 练习：2 星，标准 (norm_fail)

如果我们尝试通过对类型正确项的大小进行直接归纳来证明规范化，在哪里会失败？

```
(* FILL IN HERE *)
```

```
(* 不要修改以下行：*)
```

```
Definition manual_grade_for_norm_fail : option (nat*string) := None.
```

## 练习：5 星，标准，推荐 (norm)

理解这样复杂证明的最佳方法是（1）帮助填充它和（2）扩展它。我们省略了以下开发中的一些部分，包括一些引理的证明以及所有涉及积和条件的情况。请填充它们。

```
(* 不要修改以下行：*)
```

```
Definition manual_grade_for_norm : option (nat*string) := None.
```

## 语言

我们首先重复相关的语言定义，它与 MoreStlc 章节中的类似，再加上包括类型保持和步骤确定性在内的支持结果。（我们不需要进展。）你可以直接跳到规范化部分……

## 语法与运算语义

```
Inductive ty : Type :=
| Bool : ty
| Arrow : ty -> ty -> ty
| Prod : ty -> ty -> ty
.
```

```
Inductive tm : Type :=
(* 纯 STLC *)
| var : string -> tm
| app : tm -> tm -> tm
| abs : string -> tm -> tm -> tm
(* 对 *)
| pair : tm -> tm -> tm
| fst : tm -> tm
| snd : tm -> tm
(* 布尔值 *)
| tru : tm
| fls : tm
| test : tm -> tm -> tm -> tm.
(* 即，test t0 then t1 else t2 *)
```

## 替换

```
Fixpoint subst (x:string) (s:tm) (t:tm) : tm :=
  match t with
  | var y => if eqb_string x y then s else t
  | abs y T t1 =>
      abs y T (if eqb_string x y then t1 else (subst x s t1))
  | app t1 t2 => app (subst x s t1) (subst x s t2)
  | pair t1 t2 => pair (subst x s t1) (subst x s t2)
  | fst t1 => fst (subst x s t1)
  | snd t1 => snd (subst x s t1)
  | tru => tru
  | fls => fls
  | test t0 t1 t2 =>
      test (subst x s t0) (subst x s t1) (subst x s t2)
  end.
```

Notation "'[' x ':= s ']' t ' := (subst x s t) (at level 20).

## 归约

```
Inductive value : tm -> Prop :=
  | v_abs : x T11 t12,
    value (abs x T11 t12)
  | v_pair : v1 v2,
    value v1 ->
    value v2 ->
    value (pair v1 v2)
  | v_tru : value tru
  | v_fls : value fls
.
```

Hint Constructors value.

Reserved Notation "t1 '-->' t2" (at level 40).

```
Inductive step : tm -> tm -> Prop :=
  | ST_AppAbs : x T11 t12 v2,
    value v2 ->
    (app (abs x T11 t12) v2) --> [x:=v2]t12
  | ST_App1 : t1 t1' t2,
    t1 --> t1' ->
    (app t1 t2) --> (app t1' t2)
  | ST_App2 : v1 t2 t2',
    value v1 ->
    t2 --> t2' ->
    (app v1 t2) --> (app v1 t2')

  (* 对 *)
  | ST_Pair1 : t1 t1' t2,
    t1 --> t1' ->
    (pair t1 t2) --> (pair t1' t2)

  | ST_Pair2 : v1 t2 t2',
    value v1 ->
    t2 --> t2' ->
    (pair v1 t2) --> (pair v1 t2')

  | ST_Fst : t1 t1',
    t1 --> t1' ->
    (fst t1) --> (fst t1')

  | ST_FstPair : v1 v2,
    value v1 ->
    value v2 ->
    (fst (pair v1 v2)) --> v1

  | ST_Snd : t1 t1',
    t1 --> t1' ->
    (snd t1) --> (snd t1')

  | ST_SndPair : v1 v2,
    value v1 ->
    value v2 ->
    (snd (pair v1 v2)) --> v2

  (* 布尔值 *)
  | ST_TestTrue : t1 t2,
    (test tru t1 t2) --> t1

  | ST_TestFalse : t1 t2,
    (test fls t1 t2) --> t2

  | ST_Test : t0 t0' t1 t2,
    t0 --> t0' ->
    (test t0 t1 t2) --> (test t0' t1 t2)
```

where "t1 '-->' t2" := (step t1 t2).

Notation multistep := (multi step).

Notation "t1 '-->*' t2" := (multistep t1 t2) (at level 40).

Hint Constructors step.

Notation step_normal_form := (normal_form step).

Lemma value_normal : t, value t -> step_normal_form t.

## 类型

```
Definition context := partial_map ty.

Inductive has_type : context -> tm -> ty -> Prop :=
  (* 适当项的类型规则 *)
  | T_Var : Gamma x T,
      Gamma x = Some T ->
      has_type Gamma (var x) T,
  | T_Abs : forall x T11 T12 t12,
      has_type (update_context Gamma x T11) t12 T12 ->
      has_type Gamma (abs x T11 t12) (Arrow T11 T12)
  | T_App : T1 T2 Gamma t1 t2,
      has_type Gamma t1 (Arrow T1 T2) ->
      has_type Gamma t2 T1 ->
      has_type Gamma (app t1 t2) T2
  (* 对 *)
  | T_Pair : Gamma t1 t2 T1 T2,
      has_type Gamma t1 T1 ->
      has_type Gamma t2 T2 ->
      has_type Gamma (pair t1 t2) (Prod T1 T2)
  | T_Fst : Gamma t T1 T2,
      has_type Gamma t (Prod T1 T2) ->
      has_type Gamma (fst t) T1
  | T_Snd : Gamma t T1 T2,
      has_type Gamma t (Prod T1 T2) ->
      has_type Gamma (snd t) T2
  (* 布尔值 *)
  | T_True : Gamma,
      has_type Gamma tru Bool
  | T_False : Gamma,
      has_type Gamma fls Bool
  | T_Test : Gamma t0 t1 t2 T,
      has_type Gamma t0 Bool ->
      has_type Gamma t1 T ->
      has_type Gamma t2 T ->
      has_type Gamma (test t0 t1 t2) T
.
Hint Constructors has_type.
Hint Extern 2 (has_type _ (app _ _)) =>
  eapply T_App; auto.
Hint Extern 2 (_ = _) =>
  compute; reflexivity.
```

## 上下文不变性

```
Inductive appears_free_in : string -> tm -> Prop :=
  | afi_var : forall x,
      appears_free_in x (var x)
  | afi_app1 : forall x t1 t2,
      appears_free_in x t1 ->
      appears_free_in x (app t1 t2)
  | afi_app2 : forall x t1 t2,
      appears_free_in x t2 ->
      appears_free_in x (app t1 t2)
  | afi_abs : forall x y T11 t12,
      y <> x ->
      appears_free_in x t12 ->
      appears_free_in x (abs y T11 t12)
  (* 对 *)
  | afi_pair1 : forall x t1 t2,
      appears_free_in x t1 ->
      appears_free_in x (pair t1 t2)
  | afi_pair2 : forall x t1 t2,
      appears_free_in x t2 ->
      appears_free_in x (pair t1 t2)
  | afi_fst : forall x t,
      appears_free_in x t ->
      appears_free_in x (fst t)
  | afi_snd : forall x t,
      appears_free_in x t ->
      appears_free_in x (snd t)
  (* 布尔值 *)
  | afi_test0 : forall x t0 t1 t2,
      appears_free_in x t0 ->
      appears_free_in x (test t0 t1 t2)
  | afi_test1 : forall x t0 t1 t2,
      appears_free_in x t1 ->
      appears_free_in x (test t0 t1 t2)
  | afi_test2 : forall x t0 t1 t2,
      appears_free_in x t2 ->
      appears_free_in x (test t0 t1 t2)
.
Hint Constructors appears_free_in.
```

```
Definition closed (t:tm) :=
  forall x, ~ appears_free_in x t.
```

```
Lemma context_invariance : Gamma Gamma' t S,
  has_type Gamma t S ->
  (forall x, appears_free_in x t -> Gamma x = Gamma' x) ->
  has_type Gamma' t S.
```

```
Lemma free_in_context : x t T Gamma,
  appears_free_in x t ->
  has_type Gamma t T ->
  exists T', Gamma x = Some T'.
```





## 类型保持

```
Corollary typable_empty_closed : t T,
  has_type empty t T →
  closed t.
```

```
Lemma substitution_preserves_typing : Gamma x U v t S,
  has_type (update Gamma x U) t S →
  has_type value v U →
  has_type Gamma ([x:=v]t) S.
```

```
Theorem preservation : t t' T,
  has_type empty t T →
  t --> t' →
  has_type empty t' T.
```

## 确定性

```
Lemma step_deterministic :
  deterministic step.
```

## 归一化

现在来看实际的归一化证明。

我们的目标是证明每个类型正确的术语都归约到一个正规形式。事实上，证明稍强一点的东西更方便，即每个类型正确的术语都归约到一个值。这从较弱的属性通过 Progress 也能推出（为什么？），但否则我们不需要 Progress，而且上面也懒得重新证明它。

以下是关键定义：

```
Definition halts (t:tm) : Prop := t', t -->* t'  value t'.
```

一个平凡的事实：

```
Lemma value_halts : v, value v → halts v.
```

归一化证明中的关键问题（如同许多归纳证明一样）是找到足够强的归纳假设。为此，我们首先为每种类型 T 定义一组类型为 T 的闭式术语 R_T。我们将使用关系 R 来指定这些集合，当 t 属于 R_T 时写作 R T t。（集合 R_T 有时被称为饱和集或归约候选。）

以下是基础语言中 R 的定义：

- R bool t 当且仅当 t 是类型为 bool 的闭式术语，且 t 归约到一个值
- R (T1 -> T2) t 当且仅当 t 是类型为 T1 -> T2 的闭式术语，且 t 归约到一个值，并且对于任意满足 R T1 s 的术语 s，都有 R T2 (t s)。

这个定义给了我们需要的加强归纳假设。我们的主要目标是表明所有程序——即所有基础类型的闭式术语——都会终止。但是基础类型的闭式术语可能包含函数类型的子项，因此我们也需要知道关于这些子项的信息。此外，仅知道这些子项会终止是不够的，因为将归一化的函数应用到归一化的参数上涉及替换，这可能会启用更多归约步骤。因此，我们需要对函数类型的术语有更强的条件：不仅它们自身应该终止，而且当应用到终止的参数时，它们应该产生终止的结果。

R 的形式是逻辑关系证明技术的特征。（由于这里我们只处理一元关系，也许更恰当地说是逻辑属性。）如果我们想证明类型 A 的所有闭式术语都具有某个属性 P，我们通过对类型进行归纳来证明：所有类型为 A 的术语都具有属性 P，所有类型为 A -> A 的术语都保持属性 P，所有类型为 (A -> A) -> (A -> A) 的术语都保持“保持属性 P”这个属性，以此类推。我们通过定义一组按类型索引的属性来做到这一点。对于基础类型 A，该属性就是 P。对于函数类型，它表示函数应该将满足输入类型属性的值映射到满足输出类型属性的值。

当我们在 Coq 中形式化 R 的定义时，我们遇到了一个问题。最明显的表述方式是将其作为一个参数化的 Inductive 命题，如下所示：

```
Inductive R : ty -> tm -> Prop :=
| R_bool : b t, has_type empty t Bool ->
halts t ->
R Bool t
| R_arrow : T1 T2 t, has_type empty t (Arrow T1 T2) ->
halts t ->
(s, R T1 s -> R T2 (app t s)) ->
R (Arrow T1 T2) t.
```

不幸的是，Coq 拒绝了这个定义，因为它违反了归纳定义的严格正性要求，该要求规定正在定义的类型不得出现在构造函数参数类型的箭头左侧。在这里，违反此规则的是 R_arrow 的第三个参数，即 ( s, R T1 s -> R T2 (app t s) )，具体来说是 R T1 s 部分。（应用此规则时，分隔构造函数参数的最外层箭头不计入；否则我们根本不可能有真正的归纳属性！）该规则的原因是，使用非正递归定义的类型可以用于构建非终止函数，正如我们所知，这将对 Coq 的逻辑健全性造成灾难。尽管我们在这种情况下想要的关系可能完全无害，但 Coq 仍然拒绝它，因为它未通过正性测试。

幸运的是，事实证明我们 *可以* 使用 Fixpoint 来定义 R：

```
Fixpoint R (T:ty) (t:tm) {struct T} : Prop :=
  has_type empty t T  halts t
with
  | Bool   True
  | Arrow T1 T2   ( s, R T1 s -> R T2 (app t s) )
(* ... edit the next line when dealing with products *)
  Prod T1 T2   False (* FILL IN HERE *)
end).
```

根据此定义，直接可得的结果是，每个集合 R_T 中的每个元素都会归约到一个值，并且具有类型 T 的闭式性：

```
Lemma R_hhalts : {T} {t}, R T t -> halts t.
```

```
Lemma R_typable_empty : {T} {t}, R T t -> has_type empty t T.
```

现在我们继续展示主要结果，即每个类型为 T 的类型正确术语都是 R_T 的元素。结合 R_hhalts，这将表明每个类型正确的术语都会归约到一个值。

### R_T 中的成员在归约下保持不变

我们从一个初步引理开始，它展示了一种强保持属性，即 R_T 中的成员在归约下是 *不变* 的。我们需要这个属性的两个方向，即既要表明 R_T 中的术语在向前走一步后仍留在 R_T 中，也要表明任何在一步后最终位于 R_T 中的术语一开始就已经在 R_T 中了。

首先，一个简单的初步引理。请注意，在正向方向中，证明取决于我们的语言是确定性的事实。这个引理对于非确定性语言可能仍然成立，但证明会更难！

```
Lemma step_preserves_halting : t t', (t --> t') -> (halts t <-> halts t').
```

现在是主要引理，它分为两部分，分别对应每个方向。每部分都通过对类型 T 的结构进行归纳来证明。事实上，这就是我们根本利用类型结构的地方。

留在 R_T 中的一个要求是保持类型 T。在正向方向中，我们从普通的类型保持中得到这一点。

```
Lemma step_preserves_R : T t t', (t --> t') -> R T t -> R T t'.
```

推广到多步是平凡的：

```
Lemma multistep_preserves_R : T t t',
(t -->* t') -> R T t -> R T t'.
```

在反向方向中，我们必须将 t 在步进前具有类型 T 作为额外假设添加进去。

```
Lemma step_preserves_R' : T t t',
has_type empty t T -> (t --> t') -> R T t' -> R T t.
```

```
Lemma multistep_preserves_R' : T t t',
has_type empty t T -> (t -->* t') -> R T t' -> R T t.
```

## 类型 T 的闭式术语属于 R_T

现在我们继续展示每个类型为 T 的术语都属于 R_T。这里，归纳将在类型推导上进行（看到关于类型正确术语的证明而不在某处涉及对类型推导的归纳，那将是令人惊讶的）。这里唯一的技术困难在于处理抽象情况。由于我们正在进行归证，要证明术语 abs x T1 t2 属于 R_ (T1->T2)，应该涉及应用归纳假设来表明 t2 属于 R_ (T2)。但是 R_ (T2) 被定义为闭式术语的集合，而 t2 可能包含自由变量 x，所以这说不通。

这个问题通过使用一个标准技巧来适当地推广归纳假设来解决：而不是证明涉及闭式术语的陈述，我们将其推广以涵盖开放术语 t 的所有闭式实例。非正式地，该引理的陈述将如下所示：

> 如果 x1 : T1, ... xn : Tn |- t : T 且 v1, ..., vn 是值，使得 R T1 v1, R T2 v2, ..., R Tn vn，那么 R T ([x1:=v1][x2:=v2]...[xn:=vn]t)。

证明将通过对类型推导 x1 : T1, ... xn : Tn |- t : T 进行归纳来进行；最有趣的情况将是抽象的情况。

## 多重替换、多重扩展和实例化

然而，在我们可以形式化该引理的陈述和证明之前，我们需要构建一些（相当繁琐）的机制来处理这样一个事实：我们正在对术语 t 执行多重替换，并对类型上下文进行多重扩展。特别是，我们必须精确地了解替换发生的顺序以及它们如何相互作用。通常这些细节在非正式的纸面证明中被简单地省略，但当然 Coq 不会允许我们这样做。由于这里我们替换的是闭式术语，我们不需要担心一个替换可能如何影响另一个替换所放置的术语。但我们仍然需要担心替换的顺序，因为同一个标识符很可能在 x1, ... xn 中多次出现，并带有不同的关联 vi 和 Ti。




为了使一切精确，我们假设环境从左到右扩展，多个替换从右到左执行。要看出这是一致的，假设我们有一个环境写作 ... y : bool, ..., y : nat, ... 和一个相应的项替换写作 ... [y := (tbool true)] ... [y := (const 3)] ... 。由于环境从左到右扩展，绑定 y : nat 隐藏了绑定 y : bool；由于替换从右到左执行，我们先执行替换 y := (const 3)，这样替换 y := (tbool true) 就没有效果。替换因此正确地保持了项的类型。

牢记这些要点，以下定义应该是合理的。

```
Definition env := list (string * tm).
Fixpoint msubst (ss:env) (t:tm) {struct ss} : tm :=
match ss with
| nil => t
| ((x,s)::ss') => msubst ss' ([x:=s]t)
end.
```

我们需要类似的机制来讨论使用 (标识符, 类型) 对列表对类型上下文进行重复扩展，我们称之为类型赋值。

```
Definition tass := list (string * ty).
Fixpoint mupdate (Gamma : context) (xts : tass) :=
match xts with
| nil => Gamma
| ((x,v)::xts') => update (mupdate Gamma xts') x v
end.
```

我们需要一些简单的操作，它们在环境和类型赋值上统一工作

```
Fixpoint lookup {X:Set} (k : string) (l : list (string * X)) {struct l} : option X :=
match l with
| nil => None
| (j,x) :: l' =>
if eqb_string j k then Some x else lookup k l'
end.
```

```
Fixpoint drop {X:Set} (n:string) (nxs:list (string * X)) {struct nxs} : list (string * X) :=
match nxs with
| nil => nil
| ((n',x)::nxs') =>
if eqb_string n' n then drop n nxs'
else (n',x)::(drop n nxs')
end.
```

实例化将一个类型赋值和一个值环境结合起来，它们具有相同的域，其中对应元素在 R 中。

```
Inductive instantiation : tass -> env -> Prop :=
| V_nil :
  instantiation nil nil
| V_cons : x T v c e,
  value v -> R T v ->
  instantiation c e ->
  instantiation ((x,T)::c) ((x,v)::e).
```

我们现在继续证明这些定义的各种属性。

## 更多替换事实

首先，我们需要一些关于（普通）替换的额外引理。

```
Lemma vacuous_substitution : t x,
  ~appears_free_in x t ->
  t', [x:=t']t = t.
```

```
Lemma subst_closed: t,
  closed t ->
  x t', [x:=t']t = t.
```

```
Lemma subst_not_afi : t x v,
  closed v -> ~appears_free_in x ([x:=v]t).
```

```
Lemma duplicate_subst : t' x t v,
  closed v -> [x:=t]([x:=v]t') = [x:=v]t'.
```

```
Lemma swap_subst : t x x1 v v1,
  x <> x1 ->
  closed v -> closed v1 ->
  [x1:=v1]([x:=v]t) = [x:=v]([x1:=v1]t).
```

## 多重替换的属性

```
Lemma msubst_closed: t, closed t -> ss, msubst ss t = t.
```

封闭环境是指只包含封闭项的环境。

```
Fixpoint closed_env (env:env) {struct env} :=
match env with
| nil => True
| (x,t)::env' => closed t /\ closed_env env'
end.
```

接下来是一系列引理，描述封闭项的 msubst 如何分配到 subst 和每个项形式上

```
Lemma subst_msubst: env x v t, closed v -> closed_env env ->
msubst env ([x:=v]t) = [x:=v](msubst (drop x env) t).
```

```
Lemma msubst_var: ss x, closed_env ss ->
msubst ss (var x) =
match lookup x ss with
| Some t => t
| None => var x
end.
```

```
Lemma msubst_abs: ss x T t,
msubst ss (abs x T t) = abs x T (msubst (drop x ss) t).
```

```
Lemma msubst_app : ss t1 t2, msubst ss (app t1 t2) = app (msubst ss
t1) (msubst ss t2).
```

你需要为其他项构造函数编写类似的函数。

```
(* FILL IN HERE *)
```

## 多重扩展的属性

我们需要将类型赋值的行为与其对应的上下文的行为联系起来。

```
Lemma mupdate_lookup : (c : tass) (x:string),
lookup x c = (mupdate empty c) x.
```

```
Lemma mupdate_drop : (c: tass) Gamma x x',
mupdate Gamma (drop x c) x'
= if eqb_string x x' then Gamma x' else mupdate Gamma c x'.
```

## 实例化的属性

这些是直接的。

```
Lemma instantiation_domains_match: {c} {e},
instantiation c e ->
{x} {T},
lookup x c = Some T -> exists t, lookup x e = Some t.
```

```
Lemma instantiation_env_closed : c e,
instantiation c e -> closed_env e.
```

```
Lemma instantiation_R : c e,
instantiation c e ->
x t T,
lookup x c = Some T ->
lookup x e = Some t -> R T t.
```

```
Lemma instantiation_drop : c env,
instantiation c env ->
x, instantiation (drop x c) (drop x env).
```

## 多步的同构引理

我们只需要其中的几个；根据需要添加。

```
Lemma multistep_App2 : v t t',
value v -> (t -->* t') -> (app v t) -->* (app v t').
```

```
(* FILL IN HERE *)
```

## R 引理。

我们终于可以把所有东西放在一起了。

关于替换下类型保持的关键引理可以提升到多重替换：

```
Lemma msubst_preserves_typing : c e,
instantiation c e ->
Gamma t S, has_type (mupdate Gamma c) t S ->
has_type Gamma (msubst e t) S.
```

最后，主要引理。

```
Lemma msubst_R : c env t T,
has_type (mupdate empty c) t T ->
instantiation c env ->
R T (msubst env t).
```

## 归一化定理

和最终定理：

Theorem normalization : t T, has_type empty t T -> halts t.

(* Thu Feb 7 20:09:26 EST 2019 *)

## LIBTACTICS

### 一组实用的通用战术集合

(* 章节由 Arthur Charguéraud 维护 *)

本文件包含一组战术，扩展了 Coq 标准发行版提供的内置战术集。它旨在克服标准战术集的若干局限性，从而帮助用户编写更简短、更健壮的脚本。

希望，随着时间的推移，Coq 战术会得到改进，本文件最终应该变得无用。与此同时，认真的 Coq 用户可能会发现它非常有用。

本文件包含这些战术的实现和详细文档。SF 读者无需阅读本文件；相反，鼓励他/她阅读名为 UseTactics.v 的章节，这是 LibTactic 库中最有用战术的温和介绍。

主要提供的功能有：

- 为命名假设提供更方便的语法，引入和倒置战术只以类型为 `Prop` 的假设的名称作为输入，而不是所有变量的名称。
- 提供对 N-ary 合取、析取和存在量词进行真正操作的战术，隐藏底层实现基于二元命题的事实。
- 方便的自动化支持：后跟符号 "~" 或 "~~" 的战术将对生成的子目标调用自动化。符号 "~" 代表 `auto`，"~~" 代表 `intuition eauto`。这些绑定可以自定义。
- 提供前向链式战术，用变量或假设或两者的混合来实例化引理。
- 提供了更强大的 `apply` 实现（它基于 `refine`，因此在转换方面表现更好）。
- 改进的倒置战术，它替换由标准倒置机制生成的变量上的等式。此外，它支持消除依赖类型的等式（需要公理 K，这是一种弱形式的证明无关性）。
- 编写证明时节省时间的战术，用于断言假设或子目标的战术，以及改进的清除、重命名和排序假设的战术。

## 外部致谢：

- 感谢 Xavier Leroy 提供前向战术的想法
- 感谢 Georges Gonthier 在 rapply 中的实现技巧

Set Implicit Arguments.

Require Import List.

```
(* Very important to remove hint trans_eq_bool from LibBool,
otherwise auto slows down dramatically:
Lemma test : forall b, b = false.
time eauto 7. (* takes over 4 seconds to fail! *) *)
```

Remove Hints Bool.trans_eq_bool.

## 用于使用 Ltac 进行编程的工具

## 标识延续

```
Ltac idcont tt :=
  idtac.
```

## 战术的无类型参数

任何 Coq 值都可以装箱为 Boxer 类型。这对于使用 Coq 计算来实现战术很有用。

```
Inductive Boxer : Type :=
  | boxer : (A:Type), A -> Boxer.
```

## 战术的可选参数

ltac_no_arg 是一个常量，可用于在战术定义中模拟可选参数。在战术调用上使用 mytactic ltac_no_arg，并使用 match arg with ltac_no_arg . 或 match type of arg with ltac_No_arg .. 来测试是否提供了参数。

```
Inductive ltac_No_arg : Set :=
  | ltac_no_arg : ltac_No_arg.
```

## 战术的通配符参数

ltac_wild 是一个常量，可用于在战术定义中模拟通配符参数。记法是 __。




```coq
Inductive ltac_Wild : Set :=
| ltac_wild : ltac_Wild.
```

```coq
Notation "__" := ltac_wild : ltac_scope.
```

ltac_wilds 是另一个常量，通常用于模拟 N 个通配符的序列，N 根据上下文适当选择。记法是 ____.

```coq
Inductive ltac_Wilds : Set :=
| ltac_wilds : ltac_Wilds.
```

```coq
Notation "__" := ltac_wilds : ltac_scope.
```

```coq
Open Scope ltac_scope.
```

## 位置标记

ltac_Mark 和 ltac_mark 是虚拟定义，由策略用作哨兵，用于在上下文或目标中标记某个位置。

```coq
Inductive ltac_Mark : Type :=
| ltac_mark : ltac_Mark.
```

gen_until_mark 对上下文中的假设重复执行 generalize，从底部开始，一旦遇到类型为 Mark 的假设即停止。如果上下文中没有出现 Mark，则失败。

```coq
Ltac gen_until_mark :=
match goal with H: ?T _
| ltac_Mark clear H
| _ => generalize H; clear H; gen_until_mark
end end.
```

gen_until_mark_with_processing F 与 gen_until_mark 类似，区别在于它在 generalize 每个假设之前立即调用 F。这对于处理假设很有用。

```coq
Ltac gen_until_mark_with_processing cont :=
match goal with H: ?T _
match ltac_Mark clear H
| _ => cont H; generalize H; clear H;
gen_until_mark_with_processing cont
end end.
```

intro_until_mark 重复执行 intro 直到遇到类型为 Mark 的假设。它会丢弃 Mark 假设。如果 Mark 在目标中未作为假设出现，则失败。

```coq
Ltac intro_until_mark :=
match goal with
| (ltac_Mark -> _) intros _
| _ => intro; intro_until_mark
end.
```

## 策略的参数列表

一种类型为 list Boxer 的数据类型用于在 ltac 中操作 Coq 值列表。记法为 >> v1 v2 ... vN，用于构建包含 v1 到 vN 值的列表。

```coq
Notation ">>" :=
  (@nil Boxer)
  (at level 0).

  : ltac_scope.

Notation ">>" v1 :=
  ((boxer v1)::nil)
  (at level 0, v1 at level 0)

  : ltac_scope.

Notation ">>" v1 v2 :=
  ((boxer v1)::(boxer v2)::nil)
  (at level 0, v1 at level 0, v2 at level 0)

  : ltac_scope.

Notation ">>" v1 v2 v3 :=
  ((boxer v1)::(boxer v2)::(boxer v3)::nil)
  (at level 0, v1 at level 0, v2 at level 0, v3 at level 0)

  : ltac_scope.

Notation ">>" v1 v2 v3 v4 :=
  ((boxer v1)::(boxer v2)::(boxer v3)::(boxer v4)::nil)
  (at level 0, v1 at level 0, v2 at level 0, v3 at level 0,
   v4 at level 0)

  : ltac_scope.

Notation ">>" v1 v2 v3 v4 v5 :=
  ((boxer v1)::(boxer v2)::(boxer v3)::(boxer v4)::(boxer v5)::nil)
  (at level 0, v1 at level 0, v2 at level 0, v3 at level 0,
   v4 at level 0, v5 at level 0)

  : ltac_scope.

Notation ">>" v1 v2 v3 v4 v5 v6 :=
  ((boxer v1)::(boxer v2)::(boxer v3)::(boxer v4)::(boxer v5)
   :: (boxer v6)::nil)
  (at level 0, v1 at level 0, v2 at level 0, v3 at level 0,
   v4 at level 0, v5 at level 0, v6 at level 0)

  : ltac_scope.

Notation ">>" v1 v2 v3 v4 v5 v6 v7 :=
  ((boxer v1)::(boxer v2)::(boxer v3)::(boxer v4)::(boxer v5)
   :: (boxer v6)::(boxer v7)::nil)
  (at level 0, v1 at level 0, v2 at level 0, v3 at level 0,
   v4 at level 0, v5 at level 0, v6 at level 0, v7 at level 0)

  : ltac_scope.

Notation ">>" v1 v2 v3 v4 v5 v6 v7 v8 :=
  ((boxer v1)::(boxer v2)::(boxer v3)::(boxer v4)::(boxer v5)
   :: (boxer v6)::(boxer v7)::(boxer v8)::nil)
  (at level 0, v1 at level 0, v2 at level 0, v3 at level 0,
   v4 at level 0, v5 at level 0, v6 at level 0, v7 at level 0,
   v8 at level 0)
: ltac_scope.
```

```coq
Notation ">>' v1 v2 v3 v4 v5 v6 v7 v8 v9" :=
  ((boxer v1) :: (boxer v2) :: (boxer v3) :: (boxer v4) :: (boxer v5)
  :: (boxer v6) :: (boxer v7) :: (boxer v8) :: (boxer v9) :: nil )
  (at level 0, v1 at level 0, v2 at level 0, v3 at level 0,
  v4 at level 0, v5 at level 0, v6 at level 0, v7 at level 0,
  v8 at level 0, v9 at level 0)
: ltac_scope.
```

```coq
Notation ">>' v1 v2 v3 v4 v5 v6 v7 v8 v9 v10" :=
  ((boxer v1) :: (boxer v2) :: (boxer v3) :: (boxer v4) :: (boxer v5)
  :: (boxer v6) :: (boxer v7) :: (boxer v8) :: (boxer v9) :: (boxer
  v10) :: nil )
  (at level 0, v1 at level 0, v2 at level 0, v3 at level 0,
  v4 at level 0, v5 at level 0, v6 at level 0, v7 at level 0,
  v8 at level 0, v9 at level 0, v10 at level 0)
: ltac_scope.
```

```coq
Notation ">>' v1 v2 v3 v4 v5 v6 v7 v8 v9 v10 v11" :=
  ((boxer v1) :: (boxer v2) :: (boxer v3) :: (boxer v4) :: (boxer v5)
  :: (boxer v6) :: (boxer v7) :: (boxer v8) :: (boxer v9) :: (boxer v10)
  :: (boxer v11) :: nil )
  (at level 0, v1 at level 0, v2 at level 0, v3 at level 0,
  v4 at level 0, v5 at level 0, v6 at level 0, v7 at level 0,
  v8 at level 0, v9 at level 0, v10 at level 0, v11 at level 0)
: ltac_scope.
```

```coq
Notation ">>' v1 v2 v3 v4 v5 v6 v7 v8 v9 v10 v11 v12" :=
  ((boxer v1) :: (boxer v2) :: (boxer v3) :: (boxer v4) :: (boxer v5)
  :: (boxer v6) :: (boxer v7) :: (boxer v8) :: (boxer v9) :: (boxer v10)
  :: (boxer v11) :: (boxer v12) :: nil )
  (at level 0, v1 at level 0, v2 at level 0, v3 at level 0,
  v4 at level 0, v5 at level 0, v6 at level 0, v7 at level 0,
  v8 at level 0, v9 at level 0, v10 at level 0, v11 at level 0,
  v12 at level 0)
: ltac_scope.
```

```coq
Notation ">>' v1 v2 v3 v4 v5 v6 v7 v8 v9 v10 v11 v12 v13" :=
  ((boxer v1) :: (boxer v2) :: (boxer v3) :: (boxer v4) :: (boxer v5)
  :: (boxer v6) :: (boxer v7) :: (boxer v8) :: (boxer v9) :: (boxer v10)
  :: (boxer v11) :: (boxer v12) :: (boxer v13) :: nil )
  (at level 0, v1 at level 0, v2 at level 0, v3 at level 0,
  v4 at level 0, v5 at level 0, v6 at level 0, v7 at level 0,
  v8 at level 0, v9 at level 0, v10 at level 0, v11 at level 0,
  v12 at level 0, v13 at level 0)
: ltac_scope.
```

策略 list_boxer_of 输入一个项 E，并根据以下规则返回类型为 "list boxer" 的项：

- 如果 E 已经是 "list Boxer" 类型，则返回 E；
- 否则，返回列表 `(boxer E) :: nil`。

```coq
Ltac list_boxer_of E :=
  match list of E with
  | List.list Boxer constr:(E)
  | _ constr:((boxer E) :: nil)
  end.
```

## 引理数据库

使用提示设施实现将项映射到项的数据库。要声明新数据库，请使用定义：Definition mydatabase := True。

然后，要将 mykey 映射到 myvalue，请写入提示：Hint Extern 1 (Register mydatabase mykey) Provide myvalue。

最后，要查询与键关联的值，请运行策略 ltac_database_get mydatabase mykey。这会将项 myvalue 放在目标的开头。然后可以使用 intro 对其命名和利用。

```coq
Inductive ltac_database_token : Prop := ltac_database_token.
```

```coq
Definition ltac_database (D:Boxer) (T:Boxer) (A:Boxer) :=
  ltac_database_token.
```

```coq
Notation "'Register' D T" := (ltac_database (boxer D) (boxer T) _)
  (at level 69, D at level 0, T at level 0).
```

```coq
Lemma ltac_database_provide : (A:Boxer) (D:Boxer) (T:Boxer),
  ltac.database D T A.
```

```coq
Proof using... split. Qed.
```

```coq
Ltac Provide T := apply (@ltac_database_provide (boxer T)).
```

```coq
Ltac ltac_database_get D T :=
  let A := fresh "TEMP" in evar (A:Boxer);
  let H := fresh "TEMP" in
  assert (H : ltac_database (boxer D) (boxer T) A);
  [ subst A; auto
  | subst A; match type of H with ltac_database _ _ (boxer ?L)
             generalize L end; clear H ].
```

```coq
(* Note for a possible alternative implementation of the ltac_database_token:
Inductive ltac_database : Type :=
| ltac_database : forall A, A -> ltac_database.
Implicit Arguments ltac_database A.
*)
```

## 即时删除假设

在传递给 lets 或 applys 或 forwards 或 specializes 等策略的参数列表 >> H1 H2 .. HN 中，可以将术语 rm（一个恒等函数）放在要删除的假设名称前面。

```coq
Definition rm (A:Type) (X:A) := X.
```

rm_term E 删除一个与 E 具有相同类型的假设。

```coq
Ltac rm_term E :=
  let T := type of E in
  match goal with H: T _ try clear H end.
```

rm_inside E 对 E 中任何形式为 rm Ei 的子项调用 rm_term Ei。

```coq
Ltac rm_inside E :=
  let go E := rm_inside E in
  match E with
  | rm ?X => rm_term X
  | ?X1 ?X2 =>
    go X1; go X2
  | ?X1 ?X2 ?X3 =>
    go X1; go X2; go X3
  | ?X1 ?X2 ?X3 ?X4 =>
    go X1; go X2; go X3; go X4
  | ?X1 ?X2 ?X3 ?X4 ?X5 =>
    go X1; go X2; go X3; go X4; go X5
  | ?X1 ?X2 ?X3 ?X4 ?X5 ?X6 =>
    go X1; go X2; go X3; go X4; go X5; go X6
  | ?X1 ?X2 ?X3 ?X4 ?X5 ?X6 ?X7 =>
    go X1; go X2; go X3; go X4; go X5; go X6; go X7
  | ?X1 ?X2 ?X3 ?X4 ?X5 ?X6 ?X7 ?X8 =>
    go X1; go X2; go X3; go X4; go X5; go X6; go X7; go X8
  | ?X1 ?X2 ?X3 ?X4 ?X5 ?X6 ?X7 ?X8 ?X9 =>
    go X1; go X2; go X3; go X4; go X5; go X6; go X7; go X8; go X9
  | ?X1 ?X2 ?X3 ?X4 ?X5 ?X6 ?X7 ?X8 ?X9 ?X10 =>
    go X1; go X2; go X3; go X4; go X5; go X6; go X7; go X8; go X9; go X10
  _ idtac
end.
```

为了获得更快的性能，可以通过将此定义的主体替换为 idtac 来禁用 rm_inside。

```coq
Ltac fast_rm_inside E :=
  rm_inside E.
```

## 作为参数的数字

当策略将自然数作为参数时，它可以被解析为自然数或相对数。为了使策略能够将其参数转换为自然数，我们提供了一个转换策略。

```coq
Require BinPos Coq.ZArith.BinInt.
```



Require Coq.Numbers.BinNums Coq.ZArith.BinInt.

```coq
Definition ltac_int_to_nat (x:BinInt.Z) : nat :=
match x with
| BinInt.Z0 => 0%nat
| BinInt.Zpos p => BinPos.nat_of_P p
| BinInt.Zneg p => 0%nat
end.
```

```coq
Ltac number_to_nat N :=
match type of N with
| nat => constr:(N)
| BinInt.Z => let N' := constr:(ltac_int_to_nat N) in eval compute in N'
end.
```

ltac_pattern E at K 与 pattern E at K 相同，不同之处在于 K 是 Coq 数字（nat 或 Z）而非 Ltac 整数。语法 ltac_pattern E as K in H 也可用。

```coq
Tactic Notation "ltac_pattern" constr(E) "at" constr(K) :=
match number_to_nat K with
| 1 => pattern E at 1
| 2 => pattern E at 2
| 3 => pattern E at 3
| 4 => pattern E at 4
| 5 => pattern E at 5
| 6 => pattern E at 6
| 7 => pattern E at 7
| 8 => pattern E at 8
| _ => fail "ltac_pattern: arity not supported"
end.
```

```coq
Tactic Notation "ltac_pattern" constr(E) "at" constr(K) "in" hyp(H) :=
match number_to_nat K with
| 1 => pattern E at 1 in H
| 2 => pattern E at 2 in H
| 3 => pattern E at 3 in H
| 4 => pattern E at 4 in H
| 5 => pattern E at 5 in H
| 6 => pattern E at 6 in H
| 7 => pattern E at 7 in H
| 8 => pattern E at 8 in H
| _ => fail "ltac_pattern: arity not supported"
end.
```

ltac_set (x := E) at K 与 set (x := E) at K 相同，不同之处在于 K 是 Coq 数字（nat 或 Z）而非 Ltac 整数。

```coq
Tactic Notation "ltac_set" "(" ident(X) ":=" constr(E) ")" "at" constr(K) :=
match number_to_nat K with
| 1%nat => set (X := E) at 1
| 2%nat => set (X := E) at 2
| 3%nat => set (X := E) at 3
| 4%nat => set (X := E) at 4
| 5%nat => set (X := E) at 5
| 6%nat => set (X := E) at 6
| 7%nat => set (X := E) at 7
| 8%nat => set (X := E) at 8
| 9%nat => set (X := E) at 9
| 10%nat => set (X := E) at 10
| 11%nat => set (X := E) at 11
| 12%nat => set (X := E) at 12
| 13%nat => set (X := E) at 13
| _ => fail "ltac_set: arity not supported"
end.
```

## 测试策略

show tac 执行一个产生结果的策略 tac，然后显示其结果。

```coq
Tactic Notation "show" tactic(tac) :=
let R := tac in pose R.
```

dup N 生成当前目标的 N 个副本。它用于构建示例，以说明策略的行为。dup 是 dup 2 的缩写。

```coq
Lemma dup_lemma : P -> P -> P.
Proof using. auto. Qed.
```

```coq
Ltac dup_tactic N :=
match number_to_nat N with
| 0 => idtac
| S 0 => idtac
| S ?N' => apply dup_lemma; [ | dup_tactic N' ]
end.
```

```coq
Tactic Notation "dup" constr(N) :=
dup_tactic N.
Tactic Notation "dup" :=
dup 2.
```

## 测试 evars 和非 evars

is_not_evar E 仅在 E 不是 evar 时成功；否则失败。因此它实现了 is_evar 的否定。

```coq
Ltac is_not_evar E :=
first [ is_evar E; fail 1
| idtac ].
```

is_evar_as_bool E 如果 E 是 evar 则求值为 true，否则求值为 false。

```coq
Ltac is_evar_as_bool E :=
constr:(ltac:(first
[ is_evar E; exact true
| exact false ])).
```

## 检查目标中是否无 Evar

```coq
Ltac check_noevar M :=
first [ has_evar M; fail 2 | idtac ].
```

```coq
Ltac check_noevar_hyp H :=
let T := type of H in check_noevar T.
```

```coq
Ltac check_noevar_goal :=
match goal with ?G => check_noevar G end.
```

## 引入 Evar 的辅助函数

with_evar T (fun M tac) 创建一个新的 evar，可在策略 tac 中以名称 M 使用。

```coq
Ltac with_evar_base T cont :=
let x := fresh "TEMP" in evar (x:T); cont x; subst x.
```

```coq
Tactic Notation "with_evar" constr(T) tactic(cont) :=
with_evar_base T cont.
```

## 假设的标记

get_last_hyp tt 是一个函数，返回上下文底部的最后一个假设。它用于获取与假设关联的默认名称，例如 intro; let H := get_last_hyp tt in let H' := fresh "P" H in ...

```coq
Ltac get_last_hyp tt :=
match goal with
| H: _ |- _ => constr:(H)
end.
```

## 更多假设的标记

ltac_tag_subst 是假设的特定标记，用于标记待替换的等式假设。

```coq
Definition ltac_tag_subst (A:Type) (x:A) := x.
```

ltac_to_generalize 是待推广假设的特定标记。

```coq
Definition ltac_to_generalize (A:Type) (x:A) := x.
```

```coq
Ltac gen_to_generalize :=
repeat match goal with
| H: ltac_to_generalize _ _ => generalize H; clear H
end.
```

```coq
Ltac mark_to_generalize H :=
let T := type of H in
change T with (ltac_to_generalize T) in H.
```

## 解构术语

get_head E 是一个策略，返回术语 E 的头常量，即，当应用于形式为 P x1 ... xN 的术语时，它返回 P。如果 E 不是应用，则返回 E。警告：在某些情况下，当目标是积且使用此函数的结果时，该策略似乎会循环。

```coq
Ltac get_head E :=
match E with
| ?P _ => constr:(P)
| _ => constr:(E)
end.
```

get_fun_arg E 是一个策略，用于分解应用术语 E，即，当应用于形式为 X1 ... XN 的术语时，它返回一个由 X1 ... X(N-1) 和 XN 组成的对。

```coq
Ltac get_fun_arg E :=
match E with
| ?X1 ?X2 ?X3 ?X4 ?X5 ?X6 ?X7 ?X => constr:((X1 X2 X3 X4 X5 X6 X7, X))
| ?X1 ?X2 ?X3 ?X4 ?X5 ?X6 ?X => constr:((X1 X2 X3 X4 X5 X6, X))
| ?X1 ?X2 ?X3 ?X4 ?X5 ?X => constr:((X1 X2 X3 X4 X5, X))
| ?X1 ?X2 ?X3 ?X4 ?X => constr:((X1 X2 X3 X4, X))
| ?X1 ?X2 ?X3 ?X => constr:((X1 X2 X3, X))
| ?X1 ?X2 ?X => constr:((X1 X2, X))
| ?X1 ?X => constr:((X1, X))
end.
```

## 出现处的操作和非出现处的操作

ltac_action_at K of E do Tac 隔离目标中 E 的第 K 个出现，将其设置为某个命名模式 P 的形式 P E，然后调用策略 Tac，最后展开 P。语法 ltac_action_at K of E in H do Tac 也可用。

```coq
Tactic Notation "ltac_action_at" constr(K) "of" constr(E) "do"
tactic(Tac) :=
let p := fresh "TEMP" in ltac_pattern E at K;
match goal with ?P _ => set (p:=P) end;
Tac; unfold p; clear p.
```

```coq
Tactic Notation "ltac_action_at" constr(K) "of" constr(E) "in" hyp(H)
"do" tactic(Tac) :=
let p := fresh "TEMP" in ltac_pattern E at K in H;
match type of H with ?P _ => set (p:=P) in H end;
Tac; unfold p in H; clear p.
```

protects E do Tac 临时为表达式 E 分配一个名称，以便执行策略 Tac 时不会修改 E。例如，这可用于限制 simpl 的作用。

```coq
Tactic Notation "protects" constr(E) "do" tactic(Tac) :=
(* let x := fresh "TEMP" in sets_eq x: E; T; subst x. *)
let x := fresh "TEMP" in let H := fresh "TEMP" in
set (X := E) in *; assert (H : X = E) by reflexivity;
clearbody X; Tac; subst x.

Tactic Notation "protects" constr(E) "do" tactic(Tac) "/" :=
protects E do Tac.
```

## eq 的别名

eq' 是 eq 的别名，用于归纳定义中的等式，以免它们与由 inversion 生成的等式混淆。

```coq
Definition eq' := @eq.
```

```coq
Hint Unfold eq'.
```

```coq
Notation "x '=' y" := (@eq' _ x y)
(at level 70, y at next level).
```

## 类似 intuition 的简化目标的常用策略

```coq
Ltac jauto_set_hyps :=
repeat match goal with
| H: ?T _ =>
  match T with
  | _ => destruct H
  | a, _ => destruct H
  | _ => generalize H; clear H
  end
end.
```

```coq
Ltac jauto_set_goal :=
repeat match goal with
| a, _ => esplit
| _ => split
end.
```

```coq
Ltac jauto_set :=
intros; jauto_set_hyps;
intros; jauto_set_goal;
unfold not in *.
```

## 后向和前向链式推理

### 应用

```coq
Ltac old_refine f :=
  refine f. (* ; shelve_unifiable. *)
```

rapply 是一个类似于 eapply 的策略，但它基于 refine 策略，因此在理论上更强大（至少在理论上）。简而言之，它可以在需要时为参数匹配执行即时转换，并在需要时实例化存在量词。

```coq
Tactic Notation "rapply" constr(t) :=
  first
  [ eexact (@t)
  | old_refine (@t)
  | old_refine (@t _)
  | old_refine (@t _ _)
  | old_refine (@t _ _ _)
  | old_refine (@t _ _ _ _)
  | old_refine (@t _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _ _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _ _ _ _ _ _ _ _)
  | old_refine (@t _ _ _ _ _ _ _ _ _ _ _ _ _ _ _)
  ].
```

策略 applys_N T（其中 N 是自然数）提供了一种更高效的使用 applys T 的方法。它通过显式指定函数 T 的元数，避免尝试所有可能的元数。

```coq
Tactic Notation "rapply_0" constr(t) :=
  old_refine (@t).
Tactic Notation "rapply_1" constr(t) :=
  old_refine (@t _).
Tactic Notation "rapply_2" constr(t) :=
  old_refine (@t _ _).
Tactic Notation "rapply_3" constr(t) :=
  old_refine (@t _ _ _).
Tactic Notation "rapply_4" constr(t) :=
  old_refine (@t _ _ _ _).
Tactic Notation "rapply_5" constr(t) :=
  old_refine (@t _ _ _ _ _).
Tactic Notation "rapply_6" constr(t) :=
  old_refine (@t _ _ _ _ _ _).
Tactic Notation "rapply_7" constr(t) :=
  old_refine (@t _ _ _ _ _ _ _).
```





Tactic Notation "rapply_8" constr(t) :=
  old_refine (@t ________).
Tactic Notation "rapply_9" constr(t) :=
  old_refine (@t __________).
Tactic Notation "rapply_10" constr(t) :=
  old_refine (@t ___________).

lets_base H E 将假设 H : T 添加到上下文中，其中 T 是术语 E 的类型。如果 H 是引入模式，它将根据该模式析构 H。

```
Ltac lets_base I E := generalize E; intros I.
```

applys_to H E 通过将假设 H 的类型替换为将术语 E 应用于 H 的结果来转换假设 H 的类型。直观地说，它相当于 lets H : (E H)。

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

applys_to H1, ..., HN E 将 E 应用于多个假设

```
Tactic Notation "applys_to" "hyp (H1) ," "hyp (H2)" constr(E) :=
  applys_to H1 E; applys_to H2 E.
Tactic Notation "applys_to" "hyp (H1) ," "hyp (H2) ," "hyp (H3)" constr(E)
  :=
  applys_to H1 E; applys_to H2 E; applys_to H3 E.
Tactic Notation "applys_to" "hyp (H1) ," "hyp (H2) ," "hyp (H3) ,"
  "hyp (H4)" constr(E) :=
  applys_to H1 E; applys_to H2 E; applys_to H3 E; applys_to H4 E.
```

constructors 调用 constructor 或 econstructor。

```
Tactic Notation "constructors" :=
  first [ constructor | econstructor ]; unfold eq'.
```

## 断言

asserts H: T 是 assert (H : T) 的另一种语法，也适用于引入模式。例如，可以写：asserts [x P] ( n, n = 3 )，或 asserts [H|H] (n = 0 n = 1)。

```
Tactic Notation "asserts" simple_intropattern(I) : constr(T) :=
  let H := fresh "TEMP" in assert (H : T);
[ | generalize H; clear H; intros I ].
```

asserts H1 .. HN: T 是 asserts [H1 H2 .. HN] T 的简写。

```
Tactic Notation "asserts" simple_intropattern(I1)
simple_intropattern(I2) ":" constr(T) :=
asserts [I1 I2]: T.
```

```
Tactic Notation "asserts" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3) ":" constr(T) :=
asserts [I1 [I2 I3]]: T.
```

```
Tactic Notation "asserts" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4) ":" constr(T) :=
asserts [I1 [I2 [I3 I4]]]: T.
```

```
Tactic Notation "asserts" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4) simple_intropattern(I5) ":" constr(T) :=
asserts [I1 [I2 [I3 [I4 I5]]]]: T.
```

```
Tactic Notation "asserts" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4) simple_intropattern(I5)
simple_intropattern(I6) ":" constr(T) :=
asserts [I1 [I2 [I3 [I4 [I5 I6]]]]]: T.
```

asserts: T 是 asserts H: T，其中 H 会自动选择。

```
Tactic Notation "asserts" ":" constr(T) :=
let H := fresh "TEMP" in asserts H : T.
```

cuts H: T 与 asserts H: T 相同，只是生成的两个子目标被互换：子目标 T 排在第二位。请注意，与 cut 不同，它会引入假设。

```
Tactic Notation "cuts" simple_intropattern(I)
cut (T); [ intros I | idtac ].
```

cuts: T 是 cuts H: T，其中 H 会自动选择。

```
Tactic Notation "cuts" ":" constr(T) :=
let H := fresh "TEMP" in cuts H: T.
```

cuts H1 .. HN: T 是 cuts [H1 H2 .. HN] T 的简写。

```
Tactic Notation "cuts" simple_intropattern(I1)
simple_intropattern(I2) ":" constr(T) :=
cuts [I1 I2]: T.
```

```
Tactic Notation "cuts" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3) ":" constr(T) :=
cuts [I1 [I2 I3]]: T.
```

```
Tactic Notation "cuts" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4) ":" constr(T) :=
cuts [I1 [I2 [I3 I4]]]: T.
Tactic Notation "cuts" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4) simple_intropattern(I5) ":" constr(T) :=
cuts [I1 [I2 [I3 [I4 I5]]]]: T.
Tactic Notation "cuts" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4) simple_intropattern(I5)
simple_intropattern(I6) ":" constr(T) :=
cuts [I1 [I2 [I3 [I4 [I5 I6]]]]]: T.
```

## 实例化与前向链式推理

实例化策略用于在某些参数上实例化引理 E（其类型为积）。E 的类型由蕴含和全称量化组成，例如 x, P x -> y z, Q x y z -> R z。

第一种可能性是按顺序提供参数：先 x，然后是 P x 的证明，然后是 y 等等。在这种模式下，称为“Args”，所有参数都必须提供。如果提供了通配符（写作 __），则会在参数位置引入一个存在性变量。

非常方便的是，可以给出引理应实例化的某些参数，并让策略自动找出下划线应插入的位置。下划线参数 __ 的解释如下：下划线表示我们想要跳过与下一个真实参数（real means not an underscore）具有相同类型的参数。如果下划线后面没有真实参数，则下划线用于第一个可能的参数。

一般语法是 tactic (>> E1 .. EN)，其中 tactic 是策略名称（可能带有一些参数），Ei 是参数。此外，某些策略接受语法 tactic E1 .. EN 作为 tactic (>> E1 .. EN) 的简写，适用于 N 最大为 5 的值。

最后，如果参数 EN 是三重下划线 ___，则相当于提供一组通配符，带有适当数量的通配符。这意味着引理的所有剩余参数都将被实例化。在这种情况下，结论中的定义不会展开。

```
(* Underlying implementation *)
Ltac app_assert t P cont :=
let H := fresh "TEMP" in
assert (H : P); [ | cont (t H); clear H ].
```

```
Ltac app_evar t A cont :=
let x := fresh "TEMP" in
evar (x:A);
let t' := constr:(t x) in
let t'' := (eval unfold x in t') in
subst x; cont t''.

Ltac app_arg t P v cont :=
let H := fresh "TEMP" in
assert (H : P); [ apply v | cont (t H); try clear H ].
```

```
Ltac build_app_alls t final :=
let rec go t :=
match type of t with
| ?P -> ?Q app_assert t P go
| _:?A, _ app_evar t A go
end in
go t.
```

```
Ltac boxerlist_next_type vs :=
match vs with
| nil constr:(ltac_wild)
| (boxer ltac_wild)::?vs' boxerlist_next_type vs'
| (boxer ltac_wilds)::_ constr:(ltac_wild)
| (@boxer ?? _)::_ constr:(T)
end.
```

```
(* Note: refuse to instantiate a dependent hypothesis with a proposition;
refuse to instantiate an argument of type Type with one that
does not have the type Type.
*)
```

```
Ltac build_app_hns t final :=
let rec go vs :=
match vs with
| nil first [ final t | fail 1 ]
| (boxer ltac_wilds)::_ first [ build_app_alls t final | fail 1 ]
| (boxer ?v)::?vs'
| let cont' t := go t' vs in
let cont' t' := go t' vs' in
let T := type of t in
let T := eval hnf in T in
match v with
| ltac_wild
first [ let U := boxerlist_next_type vs' in
match U with
| ltac_wild
match T with
| ?P -> ?Q first [ app_assert t P cont' | fail 3 ]
| _:?A, _ first [ app_evar t A cont' | fail 3 ]
end
|
match T with (* should test T for unifiability *)
| U -> ?Q first [ app_assert t U cont' | fail 3 ]
| _:U, _ first [ app_evar t U cont' | fail 3 ]
| ?P -> ?Q first [ app_assert t P cont | fail 3 ]
| _:?A, _ first [ app_evar t A cont | fail 3 ]
end
end
| fail 2 ]
| _
match T with
| ?P -> ?Q first [ app_arg t P v cont'
| app_assert t P cont
fail 3 ]
| _:Type, _
match type of v with
| Type first [ cont' (t v)
| app_evar t Type cont
fail 3 ]
| _ first [ app_evar t Type cont
| fail 3 ]
end
| _:?A,
let V := type of v in
match type of V with
| Prop first [ app_evar t A cont
| fail 3 ]
| _ first [ cont' (t v)
| app_evar t A cont
fail 3 ]
end
end
end
end
end
in
go t vs.
```

## 较新版本：支持类型类

```
Ltac app_typeclass t cont :=
let t' := constr:(t _) in
cont t'.
```

```
Ltac build_app_alls t final :=
let rec go t :=
match type of t with
| ?P -> ?Q app_assert t P go
| _:?A,
first [ app_evar t A go
| app_typeclass t go
| fail 3 ]
| _ final t
end in
go t.
```

```
Ltac build_app_hnts t vs final :=
let rec go vs :=
match vs with
| nil first [ final t | fail 1 ]
| (boxer ltac_wilds):: _ first [ build_app_alls t final | fail 1 ]
| (boxer ?v)::?vs'
let cont t' := go t' vs in
let cont' t' := go t' vs' in
let T := type of t in
let T := eval hnf in T in
match v with
```



```
| ltac_wild
  first [ let U := boxerlist_next_type vs' in
    match U with
    | ltac_wild
      match T with
      | ?P -> ?Q first [ app_assert t P cont' | fail 3 ]
        | _:?A, _ first [ app_typeclass t cont',
          | app_evar t A cont',
          | fail 3 ]
      end
      | _ match T with (* should test T for unifiability *)
        | U -> ?Q first [ app_assert t U cont' | fail 3 ]
        | _:U, _ first
          | app_typeclass t cont'
          | app_evar t U cont'
          | fail 3 ]
        | ?P -> ?Q first [ app_assert t P cont | fail 3 ]
        | _:?A, _ first
          | app_typeclass t cont
          | app_evar t A cont
          | fail 3 ]
      end
      | fail 2 ]
    | _ match T with
      | ?P -> ?Q first [ app_arg t P v cont'
        | app_assert t P cont
        | fail 3 ]
      | _:Type, _ match type of v with
        | Type first [ cont' (t v)
          | app_evar t Type cont
          | fail 3 ]
        | _ first [ app_evar t Type cont
          | fail 3 ]
      end
      | _:?A, _ let V := type of v in
        match type of V with
        | Prop first [ app_typeclass t cont
          | app_evar t A cont
          | fail 3 ]
        | _ first [ cont' (t v)
          | app_typeclass t cont
          | app_evar t A cont
          | fail 3 ]
        end
      end
    end
    end in
    go t vs.
    (* --TODO: use local function for first ... *)
    (* --old version
```

```
Ltac build_app_hnts t vs final :=
  let rec go t vs :=
    match vs with
    | nil => first
      | fail 1
      | (boxer ltac_wilds):_ =>> first build_app_alls t final | fail 1
      | (boxer ?v):?vs' =>>
        let cont t v := go t vs in
        let cont' t v := go t' vs' in
        let T : type of t in
        let T := eval hnf in T in
        match v with
        | ltac_wild =>
          first let U := boxerlist_next_type vs' in match U with |
          first match T with | ?P -> ?Q first [ app_assert t P cont' |
          fail 3 ] | _:?A, _ first [ app_evar t A cont' | fail 3 ] end | _
          match T with (* should test T for unifiability *) |
          U -> ?Q first [ app_assert t U cont' | fail 3 ] | _:U, _
          first [ app_evar t U cont' | fail 3 ] | ?P -> ?Q first [ app_assert
          t P cont' | fail 3 ] | _:?A, _ first [ app_evar t A cont | fail 3
          ] end end | fail 2 |
        _ =>>
          match T with
          | ?P -> ?Q =>> first app_arg t P v cont' | app_assert t P
          cont | fail 3 |
          forall _:?A, _ =>> first cont' (t v) | app_evar t A cont |
          fail 3
          end
        end in
      go t vs.
*)
```

```
Ltac build_app_args final :=
  first [
    match args with (@boxer ?T ?t)::?vs
    let t := constr:(t:T) in
    build_app_hnts t vs final;
    fast_rm_inside args
    end
    | fail 1 "Instantiation fails for:" args].
```

```
Ltac unfold_head_until_product T :=
  eval hnf in T.
```

```
Ltac args_unfold_head_if_not_product args :=
  match args with (@boxer ?T ?t)::?vs
  let T' := unfold_head_until_product T in
  constr:((@boxer T' t)::vs)
  end.
```

```
Ltac args_unfold_head_if_not_product_but_params args :=
  match args with
  | (boxer ?t)::(boxer ?v)::?vs
    args_unfold_head_if_not_product args
  | _ constr:(args)
  end.
```

lets H : (>> E0 E1 .. EN) 将在参数 Ei（可能是通配符 __）上实例化引理 E0，并将生成的项命名为 H。H 可以是引入模式，或引入模式序列 I1 I2 IN，也可以为空。语法 lets H : E0 E1 .. EN 也可用。如果最后一个参数 EN 是 __（三重下划线），则将实例化 H 的所有参数。

```
ltac lets_build I Ei :=
  let args := list_boxer_of Ei in
  let args := args_unfold_head_if_not_product_but_params args in
  (* let Ei'' := args_unfold_head_if_not_product Ei'' in*)
  build_app args ltac:(fun R => lets_base I R).
```

```
Tactic Notation "lets" simple_intropattern(I) ":" constr(E) :=
  lets_build I E.
Tactic Notation "lets" ":" constr(E) :=
  let H := fresh in lets H: E.
Tactic Notation "lets" ":" constr(E0)
  constr(A1) :=
  lets: (>> E0 A1).
Tactic Notation "lets" ":" constr(E0)
  constr(A1) constr(A2) :=
  lets: (>> E0 A1 A2).
Tactic Notation "lets" ":" constr(E0)
  constr(A1) constr(A2) constr(A3) :=
  lets: (>> E0 A1 A2 A3).
Tactic Notation "lets" ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) :=
  lets: (>> E0 A1 A2 A3 A4).
Tactic Notation "lets" ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
  lets: (>> E0 A1 A2 A3 A4 A5).
```

```
(* -- todo: deprecated, do not use *)
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
  ":" constr(E) :=
  lets [I1 I2]: E.
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
  simple_intropattern(I3) ":" constr(E) :=
  lets [I1 [I2 I3]]: E.
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
  simple_intropattern(I3) simple_intropattern(I4) ":" constr(E) :=
  lets [I1 [I2 [I3 I4]]]: E.
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
  simple_intropattern(I3) simple_intropattern(I4)
  simple_intropattern(I5) ":" constr(E) :=
  lets [I1 [I2 [I3 [I4 I5]]]]: E.
Tactic Notation "lets" simple_intropattern(I) ":" constr(E0)
  constr(A1) :=
  lets I: (>> E0 A1).
```

```
Tactic Notation "lets" simple_intropattern(I) "::" constr(E0)
  constr(A1) constr(A2) :=
  lets I: (>> E0 A1 A2).
```

```
Tactic Notation "lets" simple_intropattern(I) "::" constr(E0)
  constr(A1) constr(A2) constr(A3) :=
  lets I: (>> E0 A1 A2 A3).
```

```
Tactic Notation "lets" simple_intropattern(I) "::" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) :=
  lets I: (>> E0 A1 A2 A3 A4).
```

```
Tactic Notation "lets" simple_intropattern(I) "::" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
  lets I: (>> E0 A1 A2 A3 A4 A5).
```

```
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
"::" constr(E0)
  constr(A1) :=
  lets [I1 I2]: E0 A1.
```

```
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
"::" constr(E0)
  constr(A1) constr(A2) :=
  lets [I1 I2]: E0 A1 A2.
```

```
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
"::" constr(E0)
  constr(A1) constr(A2) constr(A3) :=
  lets [I1 I2]: E0 A1 A2 A3.
```

```
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
"::" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) :=
  lets [I1 I2]: E0 A1 A2 A3 A4.
```

```
Tactic Notation "lets" simple_intropattern(I1) simple_intropattern(I2)
"::" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
  lets [I1 I2]: E0 A1 A2 A3 A4 A5.
```

forwards H: (>> E0 E1 .. EN) 是 forwards H: (>> E0 E1 .. EN ___) 的简写。参数 Ei 可以是通配符 ___（E0 除外）。H 可以是引入模式，或引入模式序列，也可以为空。语法 forwards H: E0 E1 .. EN 也可用。

```
Ltac forwards_build_app_arg Ei :=
  let args := list_boxer_of Ei in
  let args := (eval simpl in (args ++ ((boxer ___):nil))) in
  let args := args_unfold_head_if_not_product args in
  args.
```

```
Ltac forwards_then Ei cont :=
  let args := forwards_build_app_arg Ei in
  let args := args_unfold_head_if_not_product_but_params args in
  build_app args cont.
```

```
Tactic Notation "forwards" simple_intropattern(I) ":" constr(Ei) :=
  let args := forwards_build_app_arg Ei in
  lets I: args.
```

```
Tactic Notation "forwards" ":" constr(E) :=
  let H := fresh in forwards H: E.
```

```
Tactic Notation "forwards" ":" constr(E0)
constr(A1) :=
  forwards: (>> E0 A1).
```

```
Tactic Notation "forwards" ":" constr(E0)
constr(A1) constr(A2) :=
  forwards: (>> E0 A1 A2).
```

```
Tactic Notation "forwards" ":" constr(E0)
constr(A1) constr(A2) constr(A3) :=
  forwards: (>> E0 A1 A2 A3).
```

```
Tactic Notation "forwards" ":" constr(E0)
constr(A1) constr(A2) constr(A3) constr(A4) :=
  forwards: (>> E0 A1 A2 A3 A4).
```

```
Tactic Notation "forwards" ":" constr(E0)
constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
  forwards: (>> E0 A1 A2 A3 A4 A5).
```

```
(* --TODO: deprecated, do not use *)
```

```
Tactic Notation "forwards" simple_intropattern(I1)
simple_intropattern(I2)
":" constr(E) :=
  forwards [I1 I2]: E.
```

```
Tactic Notation "forwards" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) ":" constr(E) :=
  forwards [I1 [I2 I3]]: E.
```

```
Tactic Notation "forwards" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) simple_intropattern(I4) ":" constr(E) :=
  forwards [I1 [I2 [I3 I4]]]: E.
```

```
Tactic Notation "forwards" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) simple_intropattern(I4)
simple_intropattern(I5) ":" constr(E) :=
  forwards [I1 [I2 [I3 [I4 I5]]]]: E.
```

```
Tactic Notation "forwards" simple_intropattern(I) ":" constr(E0)
constr(A1) :=
  forwards I: (>> E0 A1).
```

```
Tactic Notation "forwards" simple_intropattern(I) ":" constr(E0)
constr(A1) constr(A2) :=
  forwards I: (>> E0 A1 A2).
```





## LibTactics：一组实用的通用战术集

```
Tactic Notation "forwards" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) constr(A3) :=
  forwards I: (>> E0 A1 A2 A3).
```

```
Tactic Notation "forwards" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) :=
  forwards I: (>> E0 A1 A2 A3 A4).
```

```
Tactic Notation "forwards" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
  forwards I: (>> E0 A1 A2 A3 A4 A5).
```

forwards_nounfold I: E 类似于 forwards I: E，但如果 E 中没有可见的量化或假设，则不会展开 E 的头常量。它主要用于战术。

```
Tactic Notation "forwards_nounfold" simple_intropattern(I) ":"
  constr(Ei) :=
  let args := list_boxer_of Ei in
  let args := (eval simpl in (args ++ ((boxer __):nil))) in
  build_app args ltac:(fun R lets_base I R).
```

forwards_nounfold_then E ltac:(fun K ..) 类似于 forwards E，但它会将生成的项以名称 K 提供给一个延续。

```
Ltac forwards_nounfold_then Ei cont :=
  let args := list_boxer_of Ei in
  let args := (eval simpl in (args ++ ((boxer __):nil))) in
  build_app args cont.
```

applys (>> E0 E1 .. EN) 在参数 Ei（可能是通配符 __）上实例化引理 E0，并使用之前定义的战术 applys 将生成的项应用于当前目标。也可使用 applys E0 E1 E2 .. EN。

```
Ltac applys_build Ei :=
  let args := list_boxer_of Ei in
  let args := args_unfold_head_if_not_product_but_params args in
  build_app args ltac:(fun R
  first [ apply R | eapply R | rapply R ]).
```

```
Ltac applys_base E :=
  match type of E with
  | list Boxer applys_build E
  | _ first [ apply R | apply applys_build E ]
  end; fast_rm_inside E.
```

```
Tactic Notation "applys" constr(E) :=
  applys_base E.
```

```
Tactic Notation "applys" constr(E0) constr(A1) :=
  applys (>> E0 A1).
```

```
Tactic Notation "applys" constr(E0) constr(A1) constr(A2) :=
  applys (>> E0 A1 A2).
```

```
Tactic Notation "applys" constr(E0) constr(A1) constr(A2) constr(A3)
:=
  applys (>> E0 A1 A2 A3).
```

```
Tactic Notation "applys" constr(E0) constr(A1) constr(A2) constr(A3)
constr(A4) :=
  applys (>> E0 A1 A2 A3 A4).
```

```
Tactic Notation "applys" constr(E0) constr(A1) constr(A2) constr(A3)
constr(A4) constr(A5) :=
  applys (>> E0 A1 A2 A3 A4 A5).
```

fapplys (>> E0 E1 .. EN) 在参数 Ei 和参数 __ 上实例化引理 E0，这意味着所有 evars 应该被显式实例化，并将生成的项应用于当前目标。也可使用 fapplys E0 E1 E2 .. EN。

```
Ltac fapplys_build Ei :=
  let args := list_boxer_of Ei in
  let args := (eval simpl in (args ++ ((boxer __):nil))) in
  let args := args_unfold_head_if_not_product_but_params args in
  build_app args ltac:(fun R apply R).
```

```
Tactic Notation "fapplys" constr(E0) := (* -- todo: use the tactic for that*)
  match type of E0 with
  | list Boxer fapplys_build E0
  | _ fapplys_build (>> E0)
  end.
```

```
Tactic Notation "fapplys" constr(E0) constr(A1) :=
  fapplys (>> E0 A1).
```

```
Tactic Notation "fapplys" constr(E0) constr(A1) constr(A2) :=
  fapplys (>> E0 A1 A2).
```

```
Tactic Notation "fapplys" constr(E0) constr(A1) constr(A2) constr(A3) :=
  fapplys (>> E0 A1 A2 A3).
```

```
Tactic Notation "fapplys" constr(E0) constr(A1) constr(A2) constr(A3)
constr(A4) :=
  fapplys (>> E0 A1 A2 A3 A4).
```

```
Tactic Notation "fapplys" constr(E0) constr(A1) constr(A2) constr(A3)
constr(A4) constr(A5) :=
  fapplys (>> E0 A1 A2 A3 A4 A5).
```

specializes H (>> E1 E2 .. EN) 将在参数 Ei（可能是通配符 __）上实例化假设 H。如果最后一个参数 EN 是 __（三个下划线），则 H 的所有参数都将被实例化。

```
Ltac specializes_build H Ei :=
  let H' := fresh "TEMP" in rename H into H';
  let args := list_boxer_of Ei in
  let args := (constr:((boxer H'):args) in
  let args := args_unfold_head_if_not_product args in
  build_app args ltac:(fun R lets H: R);
  clear H'.
```

```
Ltac specializes_base H Ei :=
  specialize_build H Ei; fast_rm_inside Ei.
```

```
Tactic Notation "specialize" hyp(H) :=
specialize_base H (____).
```

```
Tactic Notation "specialize" hyp(H) constr(A) :=
specialize_base H A.
```

```
Tactic Notation "specialize" hyp(H) constr(A1) constr(A2) :=
specialize H (>> A1 A2).
```

```
Tactic Notation "specialize" hyp(H) constr(A1) constr(A2) constr(A3) :=
specialize H (>> A1 A2 A3).
```

```
Tactic Notation "specialize" hyp(H) constr(A1) constr(A2) constr(A3) constr(A4) :=
specialize H (>> A1 A2 A3 A4).
```

```
Tactic Notation "specialize" hyp(H) constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
specialize H (>> A1 A2 A3 A4 A5).
```

specialize_vars H 等价于 specialize H __ ... __，其中双下划线的数量等于从 H 的类型中可见的依赖参数的数量。请注意，当前不执行任何展开（此行为未来可能会更改）。当前实现仅限于 H 为现有假设的情况 - TODO：泛化。

```
Ltac specialize_vars_base H :=
match type of H with
| ?P -> ?Q => fail 1
| _:_ => specialize H __
end.
```

```
Ltac specialize_vars_base H :=
repeat (specialize_vars_base H).
```

```
Tactic Notation "specialize_var" hyp(H) :=
specialize_vars_base H.
```

```
Tactic Notation "specialize_var" hyp(H) :=
specialize_vars_base H.
```

## 应用的实验性战术

fapply 是基于 forwards 的 apply 版本。

```
Tactic Notation "fapply" constr(E) :=
let H := fresh "TEMP" in forwards H: E;
first [ apply H | eapply H | rapply H | hnf; apply H
[ hnf; eapply H | applys H ].
(* --TODO: is applys redundant with rapply ? *)
```

sapply 代表 "super apply"。它尝试 apply、eapply、applys 和 fapply，并且还会先尝试对目标进行头范式化。

```
Tactic Notation "sapply" constr(H) :=
first [ apply H | eapply H | rapply H | applys H
| hnf; apply H | hnf; eapply H | hnf; applys H |
| fapply H ].
```

## 添加假设

lets_simpl H: E 与 lets H: E 相同，只是它会对假设 H 调用 simpl。

lets_simpl: E 也提供了。

```
Tactic Notation "lets_simpl" ident(H) ":" constr(E) :=
lets H: E; try simpl in H.
```

```
Tactic Notation "lets_simpl" ":" constr(T) :=
let H := fresh "TEMP" in lets_simpl H: T.
```

lets_hnf H: E 与 lets H: E 相同，只是它会调用 hnf 将定义设置为头范式。也提供了 lets_hnf: E。

```
Tactic Notation "lets_hnf" ident(H) ":" constr(E) :=
lets H: E; hnf in H.
```

```
Tactic Notation "lets_hnf" ":" constr(T) :=
let H := fresh "TEMP" in lets_hnf H: T.
```

puts X: E 是 pose (X := E) 的同义词。替代语法是 puts: E。

```
Tactic Notation "puts" ident(X) ":" constr(E) :=
pose (X := E).
```

```
Tactic Notation "puts" ":" constr(E) :=
let X := fresh "X" in pose (X := E).
```

## 重言式的应用

logic E（其中 E 是一个事实）等价于 assert H:E; [tauto | eapply H; clear H]。例如，它可用于先证明 [A] 再证明 [A -> B] 来证明合取 [A B]，通过命令 [logic (forall A B, A -> (A -> B) -> A B)]。

```
Ltac logic_base E cont :=
assert (H:E); [ cont tt | eapply H; clear H ].
```

```
Tactic Notation "logic" constr(E) :=
logic_base E ltac:(fun _ tauto).
```

## 模等式的应用

战术 equates 将形式为 P x y z 的目标替换为形式为 P x ?a z 的目标和一个子目标 ?a = y。引入 evar ?a 使得可以应用原本不适用于原始目标的引理，例如形式为 `nm, P n m` 的引理，因为 x 和 y 可能相等但不可转换。

用法是 equates i1 ... ik，其中索引是从右侧计数的要被 evars 替换的参数位置。如果给定参数为 0，则整个


目标被一个 avar 替换。

```coq
Section equatesLemma.
Variables (A0 A1 : Type).
Variables (A2 : (x1 : A1), Type).
Variables (A3 : (x1 : A1) (x2 : A2 x1), Type).
Variables (A4 : (x1 : A1) (x2 : A2 x1) (x3 : A3 x2), Type).
Variables (A5 : (x1 : A1) (x2 : A2 x1) (x3 : A3 x2) (x4 : A4 x3),
Type).
Variables (A6 : (x1 : A1) (x2 : A2 x1) (x3 : A3 x2) (x4 : A4 x3) (x5
: A5 x4), Type).

Lemma equates_0 : (P Q:Prop),
P -> P = Q -> Q.
Proof. intros. subst. auto. Qed.

Lemma equates_1 :
(P:A0->Prop) X1 y1,
P y1 -> x1 = y1 -> P x1.
Proof. intros. subst. auto. Qed.

Lemma equates_2 :
y1 (P:A0-> (x1:A1),Prop) x1 x2,
P y1 x2 -> x1 = y1 -> P x1 x2.
Proof. intros. subst. auto. Qed.

Lemma equates_3 :
y1 (P:A0-> (x1:A1)(x2:A2 x1),Prop) x1 x2 x3,
P y1 x2 x3 -> x1 = y1 -> P x1 x2 x3.
Proof. intros. subst. auto. Qed.

Lemma equates_4 :
y1 (P:A0-> (x1:A1)(x2:A2 x1)(x3:A3 x2),Prop) x1 x2 x3 x4,
P y1 x2 x3 x4 -> x1 = y1 -> P x1 x2 x3 x4.
Proof. intros. subst. auto. Qed.

Lemma equates_5 :
y1 (P:A0-> (x1:A1)(x2:A2 x1)(x3:A3 x2)(x4:A4 x3),Prop) x1 x2 x3 x4
x5,
P y1 x2 x3 x4 x5 -> x1 = y1 -> P x1 x2 x3 x4 x5.
Proof. intros. subst. auto. Qed.

Lemma equates_6 :
y1 (P:A0-> (x1:A1)(x2:A2 x1)(x3:A3 x2)(x4:A4 x3)(x5:A5 x4),Prop)
x1 x2 x3 x4 x5 x6,
P y1 x2 x3 x4 x5 x6 -> x1 = y1 -> P x1 x2 x3 x4 x5 x6.
Proof. intros. subst. auto. Qed.

End equatesLemma.
```

```coq
Ltac equates_lemma n :=
match number_to_nat n with
| 0 constr:(equates_0)
| 1 constr:(equates_1)
| 2 constr:(equates_2)
| 3 constr:(equates_3)
| 4 constr:(equates_4)
| 5 constr:(equates_5)
| 6 constr:(equates_6)
end.
```

```coq
Ltac equates_one n :=
  let L := equates_lemma n in
  apply L.
```

```coq
Ltac equates_several E cont :=
  let all_pos := match type of E with
    | List.list Boxer constr::(E) =>
      constr::((boxer E)::nil)
  end in
  let rec go pos :=
    match pos with
    | nil cont tt =>
    | (boxer ?n)::?pos' => equates_one n; [ instantiate; go pos' | ]
  end in
  go all_pos.
```

```coq
Tactic Notation "equates" constr(E) :=
  equates_several E ltac:(fun _ idtac).
Tactic Notation "equates" constr(n1) constr(n2) :=
  equates (>> n1 n2).
Tactic Notation "equates" constr(n1) constr(n2) constr(n3) :=
  equates (>> n1 n2 n3).
Tactic Notation "equates" constr(n1) constr(n2) constr(n3) constr(n4)
:=
  equates (>> n1 n2 n3 n4).
```

applies_eq H i1 .. iK 与 equates i1 .. iK 相同，随后在第一个子目标上应用 H。

```coq
Tactic Notation "applys_eq" constr(H) constr(E) :=
  equates_several E ltac:(fun _ sapply H).
Tactic Notation "applys_eq" constr(H) constr(n1) constr(n2) :=
  applys_eq H (>> n1 n2).
Tactic Notation "applys_eq" constr(H) constr(n1) constr(n2)
constr(n3) :=
  applys_eq H (>> n1 n2 n3).
Tactic Notation "applys_eq" constr(H) constr(n1) constr(n2)
constr(n3) constr(n4) :=
  applys_eq H (>> n1 n2 n3 n4).
```

## 荒谬目标

false_goal 将任何目标替换为目标 False。与下面的策略 false 不同，它不会尝试做其他任何事情。

```coq
Tactic Notation "false_goal" :=
elimtype False.
```

false_post 是用于证明形式为 False 的目标的底层策略。在默认实现中，如果上下文中包含 False 或形式为 C x1 .. xN = D y1 .. yM 的假设，或者 congruence 策略找到了某些 x 的 x <> x 的证明，则它会证明该目标。

```coq
Ltac false_post :=
solve [ assumption | discriminate | congruence ].
```

false 将任何目标替换为目标 False，并调用 false_post。

```coq
Tactic Notation "false" :=
false_goal; try false_post.
```

tryfalse 尝试通过矛盾来解决目标，如果无法解决，则保持目标不变。它等同于 try solve [ false ]。

```coq
Tactic Notation "tryfalse" :=
try solve [ false ].
```

false E 尝试利用引理 E 来证明目标为 false。false E1 .. EN 等同于 false (>> E1 .. EN)，它尝试应用 applyys (>> E1 .. EN)，如果不奏效，则尝试 forwards H: (>> E1 .. EN) 并随后执行 false。

```coq
Ltac false_then E cont :=
false_goal; first
[ apply E; instantiate
| forwards_then E ltac:(fun M
pose M; jauto_set_hyps; intros; false) ];
cont tt.
(* -- TODO: is cont needed? *)
```

```coq
Tactic Notation "false" constr(E) :=
false_then E ltac:(fun _ idtac).
```

```coq
Tactic Notation "false" constr(E) constr(E1) :=
false (>> E E1).
```

```coq
Tactic Notation "false" constr(E) constr(E1) constr(E2) :=
false (>> E E1 E2).
```

```coq
Tactic Notation "false" constr(E) constr(E1) constr(E2) constr(E3) :=
false (>> E E1 E2 E3).
```

```coq
Tactic Notation "false" constr(E) constr(E1) constr(E2) constr(E3)
constr(E4) :=
false (>> E E1 E2 E3 E4).
```

false_invert H 在调用 inversion H 和 false 后，如果目标变得荒谬，则证明该目标。

```coq
Ltac false_invert_for H :=
let M := fresh "TEMP" in pose (M := H); inversion H; false.
```

false_invert 可以证明任何目标，前提是上下文中（或作为目标开头处可见的全称量化假设）至少存在一个假设 H，可以通过调用 inversion H 来证明其荒谬。

```coq
Ltac false_invert_iter :=
match goal with H: _ =>
solve [ inversion H; false
| clear H; false_invert_iter
| fail 2 ] end.
```

Tactic Notation "false_invert" :=

```coq
intros; solve [ false_invert_iter | false ].
```

tryfalse_invert H 和 tryfalse_invert 与上述类似，但如果无法解决目标，则保持目标不变。

Tactic Notation "tryfalse_invert" constr(H) :=

```coq
try (false_invert H).
```

Tactic Notation "tryfalse_invert" :=

```coq
try false_invert.
```

false_neq_self_hyp 如果上下文中包含形式为 E <> E 的假设，则证明任何目标。它是 false 的受限和优化版本，仅供其他策略使用。

```coq
Ltac false_neq_self_hyp :=
match goal with H: ?x <> ?x _
false_goal; apply H; reflexivity end.
```

## 引入与泛化

## 引入

introv 仅用于命名非依赖假设。

- 如果在形式为 x, H 的目标上调用 introv，它应该引入目标开头处用 a 量化的所有变量，但不会引入在箭头构造符之前的假设，例如 P -> Q 中的假设。
- 如果在不是形式为 x, H 也不为 P -> Q 的目标上调用 introv，该策略会展开定义，直到目标采用形式 x, H 或 P -> Q。如果展开定义未产生这种形式的目标，则策略 introv 完全不执行任何操作。

> (* introv_rec 引入所有可见变量。它不会尝试展开任何定义。*)

```coq
Ltac introv_rec :=
match goal with
| ?P -> ?Q idtac
| -' - intro; intro; intro_rec
| - idtac
end.
```

(* intro_noarg 强制目标为 _ 或 _，
然后调用 intro_rec 来引入变量
（可能没有，在这种情况下 intro 与 hnf 相同）。
如果目标不是积，则它不执行任何操作。*)

```coq
Ltac intro_noarg :=
match goal with
| ?P -> ?Q idtac
| -' - intro_rec
?G hnf;
match goal with
| ?P -> ?Q idtac
| -' - intro_rec
end
- idtac
end.
```

(* 更简单但可能效率较低的实现 *)

```coq
Ltac intro_noarg_not_optimized :=
intro; match goal with H:_ _ revert H end; intro_rec.
```

(* intro_arg H 在引用该假设之前量化的变量后，以名称 H 引入一个非依赖假设。
如果不存在要引入的假设，则此策略失败。*)
(* todo: intro 中的 __ 表示 "intros" *)

```coq
Ltac intro_arg H :=
hnf; match goal with
| ?P -> ?Q intros H
| -' - intro; intro_arg H
end.
```

(* intro I1 .. IN 迭代 intro IK *)

```coq
Tactic Notation "intro" :=
intro_noarg.
Tactic Notation "intro" simple_intropattern(I1) :=
intro_arg I1.
Tactic Notation "intro" simple_intropattern(I1)
simple_intropattern(I2) :=
intro I1; intro I2.
Tactic Notation "intro" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) :=
intro I1; intro I2 I3.
Tactic Notation "intro" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3)
simple_intropattern(I4) :=
```




introv I1; introv I2 I3 I4.
Tactic Notation "introv" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) simple_intropattern(I4)
simple_intropattern(I5) :=
introv I1; introv I2 I3 I4 I5.
Tactic Notation "introv" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) simple_intropattern(I4)
simple_intropattern(I5)
simple_intropattern(I6) :=
introv I1; introv I2 I3 I4 I5 I6.
Tactic Notation "introv" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) simple_intropattern(I4)
simple_intropattern(I5)
simple_intropattern(I6) simple_intropattern(I7) :=
introv I1; introv I2 I3 I4 I5 I6 I7.
Tactic Notation "introv" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) simple_intropattern(I4)
simple_intropattern(I5)
simple_intropattern(I6)
simple_intropattern(I7) simple_intropattern(I8) :=
introv I1; introv I2 I3 I4 I5 I6 I7 I8.
Tactic Notation "introv" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) simple_intropattern(I4)
simple_intropattern(I5)
simple_intropattern(I6) simple_intropattern(I7)
simple_intropattern(I8)
simple_intropattern(I9) :=
introv I1; introv I2 I3 I4 I5 I6 I7 I8 I9.
Tactic Notation "introv" simple_intropattern(I1)
simple_intropattern(I2)
simple_intropattern(I3) simple_intropattern(I4)
simple_intropattern(I5)
simple_intropattern(I6) simple_intropattern(I7)
simple_intropattern(I8)
simple_intropattern(I9) simple_intropattern(I10) :=
introv I1; introv I2 I3 I4 I5 I6 I7 I8 I9 I10.

intros_all 会尽可能地重复执行 intro。与 intros 不同，它在过程中会展开任何定义。回顾一下，它还会展开否定的定义，因此对形如 x, P x -> ~Q 的目标应用 intros_all 会引入 x 和 P x 以及 Q，并在目标中留下 False。

Tactic Notation "intros_all" :=
repeat intro.

intros_hnf 引入一个假设并将其设为头范式

Tactic Notation "intro_hnf" :=
intro; match goal with H: _ _ hnf in H end.

## 使用  和 ==>> 进行引入

(* I_1 .. IN 与 intros I_1 .. IN 相同 *)

Ltac ltac_intros_post := idtac.

Tactic Notation " " :=
intros I_1.
Tactic Notation " " simple_intropattern (I_1) :=
intros I_1.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
:=
intros I_1 I_2.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) :=
intros I_1 I_2 I_3.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) simple_intropattern (I_4) :=
intros I_1 I_2 I_3 I_4.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) simple_intropattern (I_4)
simple_intropattern (I_5) :=
intros I_1 I_2 I_3 I_4 I_5.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) simple_intropattern (I_4)
simple_intropattern (I_5)
simple_intropattern (I_6) :=
intros I_1 I_2 I_3 I_4 I_5 I_6.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) simple_intropattern (I_4)
simple_intropattern (I_5)
simple_intropattern (I_6) simple_intropattern (I_7) :=
intros I_1 I_2 I_3 I_4 I_5 I_6 I_7.
Tactic Notation " " simple_intropattern (I_1) simple_intropattern (I_2)
simple_intropattern (I_3) simple_intropattern (I_4)
simple_intropattern (I_5)
simple_intropattern (I_6) simple_intropattern (I_7)
simple_intropattern (I_8) :=
intros I1 I2 I3 I4 I5 I6 I7 I8.
Tactic Notation " " simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5)
simple_intropattern (I6) simple_intropattern (I7)
simple_intropattern (I8)
simple_intropattern (I9) :=
intros I1 I2 I3 I4 I5 I6 I7 I8 I9.
Tactic Notation " " simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5)
simple_intropattern (I6) simple_intropattern (I7)
simple_intropattern (I8)
simple_intropattern (I9) simple_intropattern (I10) :=
intros I1 I2 I3 I4 I5 I6 I7 I8 I9 I10.

(* ==> 首先引入所有非依赖变量，
然后表现得像 intros。如果没有可见的头量词，它使用 hnf 展开目标的头。

备注：Inhab 的实例被视为非依赖并自动引入。 *)

(* 注意：此策略后来被重新定义以支持 Inhab *)

Ltac intro_nondeps_aux_special_intro G :=
fail.

Ltac intro_nondeps_aux is_already_hnf :=
match goal with
| (?P -> ?Q) idtac
| ?G _ _ intro_nondeps_aux_special_intro G;
intro; intro_nondeps_aux true
| ( _,_) intros ?; intro_nondeps_aux true
| _
match is_already_hnf with
| true idtac
| false hnf; intro_nondeps_aux true
end
end.

Ltac intro_nondeps tt := intro_nondeps_aux false.

Tactic Notation "=>" :=
intro_nondeps tt.
Tactic Notation "=>" simple_intropattern (I1) :=
=>; intros I1.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
:=
=>; intros I1 I2.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) :=
=>; intros I1 I2 I3.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4) :=
=>; intros I1 I2 I3 I4.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5) :=
=>; intros I1 I2 I3 I4 I5.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5)
simple_intropattern (I6) :=
=>; intros I1 I2 I3 I4 I5 I6.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5)
simple_intropattern (I6) simple_intropattern (I7) :=
=>; intros I1 I2 I3 I4 I5 I6 I7.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5)
simple_intropattern (I6) simple_intropattern (I7)
simple_intropattern (I8) :=
=>; intros I1 I2 I3 I4 I5 I6 I7 I8.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5)
simple_intropattern (I6) simple_intropattern (I7)
simple_intropattern (I8)
simple_intropattern (I9) :=
=>; intros I1 I2 I3 I4 I5 I6 I7 I8 I9.

Tactic Notation "=>" simple_intropattern (I1) simple_intropattern (I2)
simple_intropattern (I3) simple_intropattern (I4)
simple_intropattern (I5)
simple_intropattern (I6) simple_intropattern (I7)
simple_intropattern (I8)
simple_intropattern (I9) simple_intropattern (I10) :=
=>; intros I1 I2 I3 I4 I5 I6 I7 I8 I9 I10.

(* ------------------------- ------- *)

## 泛化

gen X1 .. XN 是对变量 XN...X1 依次调用 generalize dependent 的简写。请注意，变量按逆序泛化，遵循 generalize 策略的约定：这意味着 X1 将是生成目标中的第一个量化变量。

Tactic Notation "gen" ident (X1) :=
  generalize dependent X1.

Tactic Notation "gen" ident (X1) ident (X2) :=
  gen X2; gen X1.

Tactic Notation "gen" ident (X1) ident (X2) ident (X3) :=
  gen X3; gen X2; gen X1.

Tactic Notation "gen" ident (X1) ident (X2) ident (X3) ident (X4) :=
  gen X4; gen X3; gen X2; gen X1.

Tactic Notation "gen" ident (X1) ident (X2) ident (X3) ident (X4)
ident (X5) :=
  gen X5; gen X4; gen X3; gen X2; gen X1.

Tactic Notation "gen" ident (X1) ident (X2) ident (X3) ident (X4)
ident (X5) ident (X6) :=
  gen X6; gen X5; gen X4; gen X3; gen X2; gen X1.

Tactic Notation "gen" ident (X1) ident (X2) ident (X3) ident (X4)
ident (X5) ident (X6) ident (X7) :=
  gen X7; gen X6; gen X5; gen X4; gen X3; gen X2; gen X1.

Tactic Notation "gen" ident (X1) ident (X2) ident (X3) ident (X4)
ident (X5) ident (X6) ident (X7) ident (X8) :=
  gen X8; gen X7; gen X6; gen X5; gen X4; gen X3; gen X2; gen X1.

Tactic Notation "gen" ident (X1) ident (X2) ident (X3) ident (X4)
ident (X5) ident (X6) ident (X7) ident (X8) ident (X9) :=
  gen X9; gen X8; gen X7; gen X6; gen X5; gen X4; gen X3; gen
X1.

Tactic Notation "gen" ident (X1) ident (X2) ident (X3) ident (X4)
ident (X5) ident (X6) ident (X7) ident (X8) ident (X9) ident (X10) :=
  gen X10; gen X9; gen X8; gen X7; gen X6; gen X5; gen X4; gen X3; gen
X2; gen X1.

generalizes X 是调用 generalize X; clear X 的简写。它比策略 gen X 弱，因为它不支持依赖。它主要用于编写策略。

Tactic Notation "generalizes" hyp (X) :=
  generalize X; clear X.

Tactic Notation "generalizes" hyp (X1) hyp (X2) :=
  generalizes X1; generalizes X2.

Tactic Notation "generalizes" hyp (X1) hyp (X2) hyp (X3) :=
  generalizes X1 X2; generalizes X3.

Tactic Notation "generalizes" hyp (X1) hyp (X2) hyp (X3) hyp (X4) :=
  generalizes X1 X2 X3; generalizes X4.





## 命名

sets X: E 与在 * 中执行 set (X := E) 相同，即将 E 的所有出现替换为一个新的元变量 X，其定义为 E。

```coq
Tactic Notation "sets" ident(X) ":" constr(E) :=
set (X := E) in *.
```

def_to_eq E X H 适用于 X := E 是局部定义的情况。它添加假设 H: X = E，然后清除 X 的定义。def_to_eq_sym 类似，但生成的等式为 H: E = X。

```coq
Ltac def_to_eq X HX E :=
assert (HX : X = E) by reflexivity; clearbody X.
```

```coq
Ltac def_to_eq_sym X HX E :=
assert (HX : E = X) by reflexivity; clearbody X.
```

set_eq X H: E 为新名称 X 生成等式 H: X = E，并在当前目标中将 E 替换为 X。还可使用语法 set_eq X: E 和 set_eq: E。同样，set_eq <- X H: E 生成等式 H: E = X。

sets_eq X HX: E 作类似操作，但在整个目标中将 E 替换为 X。sets_eq X HX: E in H 在 H 中进行替换。set_eq X HX: E in 不执行任何替换。

```coq
Tactic Notation "set_eq" ident(X) ident(HX) ":" constr(E) :=
set (X := E); def_to_eq X HX E.
```

```coq
Tactic Notation "set_eq" ident(X) ":" constr(E) :=
let HX := fresh "EQ" X in set_eq X HX E.
```

```coq
Tactic Notation "set_eq" ":" constr(E) :=
let X := fresh "X" in set_eq X: E.
```

```coq
Tactic Notation "set_eq" "<-" ident(X) ident(HX) ":" constr(E) :=
set (X := E); def_to_eq_sym X HX E.
```

```coq
Tactic Notation "set_eq" "<-" ident(X) ":" constr(E) :=
let HX := fresh "EQ" X in set_eq <- X HX E.
```

```coq
Tactic Notation "set_eq" "<-" ":" constr(E) :=
let X := fresh "X" in set_eq <- X: E.
```

```coq
Tactic Notation "sets_eq" ident(X) ident(HX) ":" constr(E) :=
set (X := E) in *; def_to_eq X HX E.
```

```coq
Tactic Notation "sets_eq" ident(X) ":" constr(E) :=
let HX := fresh "EQ" X in sets_eq X HX E.
```

```coq
Tactic Notation "sets_eq" ":" constr(E) :=
let X := fresh "X" in sets_eq X: E.
```

```coq
Tactic Notation "sets_eq" "<-" ident(X) ident(HX) ":" constr(E) :=
set (X := E) in *; def_to_eq_sym X HX E.
```

```coq
Tactic Notation "sets_eq" "<-" ident(X) ":" constr(E) :=
let HX := fresh "EQ" X in sets_eq <- X HX E.
```

```coq
Tactic Notation "sets_eq" "<-" ":" constr(E) :=
let X := fresh "X" in sets_eq <- X: E.
```

```coq
Tactic Notation "set_eq" ident(X) ident(HX) ":" constr(E) "in" hyp(H) :=
set (X := E) in H; def_to_eq X HX E.
```

```coq
Tactic Notation "set_eq" ident(X) ":" constr(E) "in" hyp(H) :=
let HX := fresh "EQ" X in set_eq X HX E in H.
```

```coq
Tactic Notation "set_eq" ":" constr(E) "in" hyp(H) :=
let X := fresh "X" in set_eq X: E in H.
```

```coq
Tactic Notation "set_eq" "<-" ident(X) ident(HX) ":" constr(E) "in" hyp(H) :=
set (X := E) in H; def_to_eq_sym X HX E.
```

```coq
Tactic Notation "set_eq" "<-" ident(X) ":" constr(E) "in" hyp(H) :=
let HX := fresh "EQ" X in set_eq <- X HX: E in H.
```

```coq
Tactic Notation "set_eq" "<-" ":" constr(E) "in" hyp(H) :=
let X := fresh "X" in set_eq <- X: E in H.
```

```coq
Tactic Notation "set_eq" ident(X) ident(HX) ":" constr(E) "in" "*" :=
set (X := E) in *; def_to_eq X HX E.
```

```coq
Tactic Notation "set_eq" ident(X) ":" constr(E) "in" "*" :=
let HX := fresh "EQ" X in set_eq X HX: E in *.
```

```coq
Tactic Notation "set_eq" ":" constr(E) "in" "*" :=
let X := fresh "X" in set_eq X: E in *.
```

```coq
Tactic Notation "set_eq" "<-" ident(X) ident(HX) ":" constr(E) "in" "*" :=
set (X := E) in *; def_to_eq_sym X HX E.
```

```coq
Tactic Notation "set_eq" "<-" ident(X) ":" constr(E) "in" "*" :=
let HX := fresh "EQ" X in set_eq <- X HX: E in *.
```

```coq
Tactic Notation "set_eq" "<-" ":" constr(E) "in" "*" :=
let X := fresh "X" in set_eq <- X: E in *.
```

gen_eq X: E 是一种策略，其目的是引入等式，以绕过 induction 策略通常会丢失等式的局限性。gen_eq E as X 将术语 E 的所有出现替换为新变量 X，并将等式 X = E 作为额外假设添加到当前结论中。换句话说，结论 C 将被转换为 (X = E) -> C。也接受 gen_eq: E 和 gen_eq: E as X。

```coq
Tactic Notation "gen_eq" ident(X) ":" constr(E) :=
let EQ := fresh "EQ" X in sets_eq X EQ: E; revert EQ.
```

```coq
Tactic Notation "gen_eq" ":" constr(E) :=
let X := fresh "X" in gen_eq X: E.
```

```coq
Tactic Notation "gen_eq" ":" constr(E) "as" ident(X) :=
gen_eq X: E.
```

```coq
Tactic Notation "gen_eq" ident(X1) ":" constr(E1) ","
ident(X2) ":" constr(E2) :=
gen_eq X2: E2; gen_eq X1: E1.
```

```coq
Tactic Notation "gen_eq" ident(X1) ":" constr(E1) ","
ident(X2) ":" constr(E2) "," ident(X3) ":" constr(E3) :=
gen_eq X3: E3; gen_eq X2: E2; gen_eq X1: E1.
```

sets_let X 在目标中查找第一个 let 表达式，并将其主体命名为 X。sets_eq_let X 类似，但会生成一个显式等式。策略 sets_let X in H 和 sets_eq_let X in H 允许指定特定假设（默认情况下，考虑第一个包含 let 的假设）。

已知限制：似乎无法从 ltac 支持对术语中多个 let-in 构造进行命名。

```coq
Ltac sets_let_base tac :=
match goal with
| context[let _ := ?E in _] => tac E; cbv zeta
| H: context[let _ := ?E in _] => tac E; cbv zeta in H
end.
```

```coq
Ltac sets_let_in_base H tac :=
  match type of H with
  | context[let _ := ?E in _] => tac E; cbv zeta in H
  end.
```

```coq
Tactic Notation "sets_let" ident(X) :=
  sets_let_base ltac:(fun E => sets X: E).
Tactic Notation "sets_let" ident(X) "in" hyp(H) :=
  sets_let_in_base H ltac:(fun E => sets X: E).
Tactic Notation "sets_eq_let" ident(X) :=
  sets_let_base ltac:(fun E => sets_eq X: E).
Tactic Notation "sets_eq_let" ident(X) "in" hyp(H) :=
  sets_let_in_base H ltac:(fun E => sets_eq X: E).
```

## 重写

rewrites E 与 rewrite 类似，但支持 rm 指令以即时清除假设，并且支持形式为 `rewrites (>> E1 E2 E3)` 的参数列表，以指示在调用 rewrites 之前先调用 forwards。

```coq
Ltac rewrites_base E cont :=
  match type of E with
  | List.list Boxer forwards_then E cont
  | _ => cont E; fast_rm_inside E
  end.
```

```coq
Tactic Notation "rewrites" constr(E) :=
  rewrites_base E ltac:(fun M => rewrite M ).
Tactic Notation "rewrites" constr(E) "in" hyp(H) :=
  rewrites_base E ltac:(fun M => rewrite M in H).
Tactic Notation "rewrites" constr(E) "in" "*" :=
  rewrites_base E ltac:(fun M => rewrite M in *).
Tactic Notation "rewrites" "<-" constr(E) :=
  rewrites_base E ltac:(fun M => rewrite <- M ).
Tactic Notation "rewrites" "<-" constr(E) "in" hyp(H) :=
  rewrites_base E ltac:(fun M => rewrite <- M in H).
Tactic Notation "rewrites" "<-" constr(E) "in" "*" :=
  rewrites_base E ltac:(fun M => rewrite <- M in *).
```

(* --TODO: extend tactics below to use rewrites *)

rewrite_all E 是 rewrite E 的迭代版本，只要可能就持续重写。警告：此策略很容易进入无限循环。从右到左和/或进入假设的重写语法与 rewrite 的语法类似。

```coq
Tactic Notation "rewrite_all" constr(E) :=
  repeat rewrite E.
Tactic Notation "rewrite_all" "<-" constr(E) :=
  repeat rewrite <- E.
Tactic Notation "rewrite_all" constr(E) "in" ident(H) :=
  repeat rewrite E in H.
Tactic Notation "rewrite_all" "<-" constr(E) "in" ident(H) :=
  repeat rewrite <- E in H.
Tactic Notation "rewrite_all" constr(E) "in" "*" :=
  repeat rewrite E in *.
Tactic Notation "rewrite_all" "<-" constr(E) "in" "*" :=
  repeat rewrite <- E in *.
```

## LibTactics：一组实用的通用策略

asserts_rewrite E 断言等式 E 成立（生成相应的子目标），并立即在当前目标中重写它。它避免为等式命名并稍后清除它。从右到左和/或进入假设的重写语法与 rewrite 的语法类似。注意：策略 replace 起着类似的作用。

```coq
Ltac asserts_rewrite_tactic E action :=
  let EQ := fresh "TEMP" in (assert EQ : E :=
    [ idtac | action EQ; clear EQ ]).
```

```coq
Tactic Notation "asserts_rewrite" constr(E) :=
  asserts_rewrite_tactic E ltac:(fun EQ => rewrite EQ).
Tactic Notation "asserts_rewrite" "<-" constr(E) :=
  asserts_rewrite_tactic E ltac:(fun EQ => rewrite <- EQ).
Tactic Notation "asserts_rewrite" constr(E) "in" hyp(H) :=
  asserts_rewrite_tactic E ltac:(fun EQ => rewrite EQ in H).
Tactic Notation "asserts_rewrite" "<-" constr(E) "in" hyp(H) :=
  asserts_rewrite_tactic E ltac:(fun EQ => rewrite <- EQ in H).
Tactic Notation "asserts_rewrite" constr(E) "in" "*" :=
  asserts_rewrite_tactic E ltac:(fun EQ => rewrite EQ in *).
Tactic Notation "asserts_rewrite" "<-" constr(E) "in" "*" :=
  asserts_rewrite_tactic E ltac:(fun EQ => rewrite <- EQ in *).
```

cuts_rewrite E 与 asserts_rewrite E 相同，只是子目标被置换。

```coq
Ltac cuts_rewrite_tactic E action :=
  let EQ := fresh "TEMP" in (cuts EQ: E;
    [ action EQ; clear EQ | idtac ]).
```

```coq
Tactic Notation "cuts_rewrite" constr(E) :=
  cuts_rewrite_tactic E ltac:(fun EQ => rewrite EQ).
Tactic Notation "cuts_rewrite" "<-" constr(E) :=
  cuts_rewrite_tactic E ltac:(fun EQ => rewrite <- EQ).
Tactic Notation "cuts_rewrite" constr(E) "in" hyp(H) :=
  cuts_rewrite_tactic E ltac:(fun EQ => rewrite EQ in H).
Tactic Notation "cuts_rewrite" "<-" constr(E) "in" hyp(H) :=
  cuts_rewrite_tactic E ltac:(fun EQ => rewrite <- EQ in H).
```

rewrite_except H EQ 在除假设 H 以外的所有地方重写等式 EQ。主要用于其他策略。

```coq
Ltac rewrite_except H EQ :=
  let K := fresh "TEMP" in let T := type of H in
  set (K := T) in H;
  rewrite EQ in *; unfold K in H; clear K.
```

rewrites E at K 适用于 E 形式为 T1 = T2 的情况，在 K 处重写等式 E。





当前目标中 T1 的出现。语法 rewrites <- E at K 和 rewrites E at K in H 也可用。

```
```
Tactic Notation "rewrites" constr(E) "at" constr(K) :=
  match type of E with ?T1 = ?T2 =>
    ltac_action_at K of T1 do (rewrites E) end.
Tactic Notation "rewrites" "<-" constr(E) "at" constr(K) :=
  match type of E with ?T1 = ?T2 =>
    ltac_action_at K of T2 do (rewrites <- E) end.
Tactic Notation "rewrites" constr(E) "at" constr(K) "in" hyp(H) :=
  match type of E with ?T1 = ?T2 =>
    ltac_action_at K of T1 in H do (rewrites E in H) end.
Tactic Notation "rewrites" "<-" constr(E) "at" constr(K) "in" hyp(H)
:= match type of E with ?T1 = ?T2 =>
    ltac_action_at K of T2 in H do (rewrites <- E in H) end.
```
```

## 替换

replaces E with F 与 replace E with F 相同，只是等式 E = F 会作为第一个子目标生成。语法 replaces E with F in H 也可用。注意，与 replace 相反，replaces 不会尝试通过假设来求解等式。注意：replaces E with F 类似于 asserts_rewrite (E = F)。

```
```
Tactic Notation "replaces" constr(E) "with" constr(F) :=
  let T := fresh "TEMP" in assert (T: E = F); [ | replace E with F;
    clear T ].
Tactic Notation "replaces" constr(E) "with" constr(F) "in" hyp(H) :=
  let T := fresh "TEMP" in assert (T: E = F); [ | replace E with F in
    H; clear T ].
```
```

replaces E at K with F 将当前目标中 E 的第 K 个出现替换为 F。语法 replaces E at K with F in H 也可用。

```
```
Tactic Notation "replaces" constr(E) "at" constr(K) "with" constr(F)
:= let T := fresh "TEMP" in assert (T: E = F); [ | rewrites T at K;
    clear T ].
Tactic Notation "replaces" constr(E) "at" constr(K) "with" constr(F)
  "in" hyp(H) :=
  let T := fresh "TEMP" in assert (T: E = F); [ | rewrites T at K in
    H; clear T ].
```
```

## 更改

changes 类似于 change，但它不会在执行任务时静默失败。（注意，changes 是使用 rewrite 实现的，这意味着与原始 change 策略相比，它可能会执行额外的 beta 归约。）

```
(* --TODO: support "changes (E1 = E2)" *)
```

```
Tactic Notation "changes" constr(E1) "with" constr(E2) "in" hyp(H) :=
  asserts_rewrite (E1 = E2) in H; [ reflexivity | ].
```

```
Tactic Notation "changes" constr(E1) "with" constr(E2) :=
  asserts_rewrite (E1 = E2); [ reflexivity | ].
```

```
Tactic Notation "changes" constr(E1) "with" constr(E2) "in" "*" :=
  asserts_rewrite (E1 = E2) in *; [ reflexivity | ].
```

### 重命名

renames X1 to Y1, ..., XN to YN 是一系列重命名操作的简写

rename X1 into Y1.

```
Tactic Notation "renames" ident (X1) "to" ident (Y1) :=
  rename X1 into Y1.
```

```
Tactic Notation "renames" ident (X1) "to" ident (Y1) ","
  ident (X2) "to" ident (Y2) :=
  renames X1 to Y1; renames X2 to Y2.
```

```
Tactic Notation "renames" ident (X1) "to" ident (Y1) ","
  ident (X2) "to" ident (Y2) "," ident (X3) "to" ident (Y3) :=
  renames X1 to Y1; renames X2 to Y2, X3 to Y3.
```

```
Tactic Notation "renames" ident (X1) "to" ident (Y1) ","
  ident (X2) "to" ident (Y2) "," ident (X3) "to" ident (Y3) ","
  ident (X4) "to" ident (Y4) :=
  renames X1 to Y1; renames X2 to Y2, X3 to Y3, X4 to Y4.
```

```
Tactic Notation "renames" ident (X1) "to" ident (Y1) ","
  ident (X2) "to" ident (Y2) "," ident (X3) "to" ident (Y3) ","
  ident (X4) "to" ident (Y4) "," ident (X5) "to" ident (Y5) :=
  renames X1 to Y1; renames X2 to Y2, X3 to Y3, X4 to Y4, X5 to Y5.
```

```
Tactic Notation "renames" ident (X1) "to" ident (Y1) ","
  ident (X2) "to" ident (Y2) "," ident (X3) "to" ident (Y3) ","
  ident (X4) "to" ident (Y4) "," ident (X5) "to" ident (Y5) ","
  ident (X6) "to" ident (Y6) :=
  renames X1 to Y1; renames X2 to Y2, X3 to Y3, X4 to Y4, X5 to Y5, X6
  to Y6.
```

### 展开

unfolds 展开目标中的头定义，即如果目标形式为 P x1 ... xN，则它会调用 unfold P。如果目标是一个等式，它会尝试展开左侧的头常量，否则尝试右侧。如果目标是一个积类型，它会先调用 intros。警告：此策略在 LibReflect 中被重写。

```
Ltac apply_to_head_of E cont :=
  let go E :=
    let P := get_head E in cont P in
    match E with
    | _ :: _ => intros; apply_to_head_of E cont
    | ?A = ?B => first [ go A | go B ]
    | ?A => go A
    end.
```

```
Ltac unfolds_base :=
  match goal with
  | ?G => apply_to_head_of G ltac:(fun P => unfold P)
  end.
```

```
Tactic Notation "unfolds" :=
  unfolds_base.
```

unfolds in H 展开假设 H 的头定义，即如果 H 的类型为 P x1 ... xN，则它会在 H 中调用 unfold P。

```
Ltac unfolds_in_base H :=
  match type of H with
  | ?G => apply_to_head_of G ltac:(fun P => unfold P in H)
  end.
```

```
Tactic Notation "unfolds" "in" hyp(H) :=
  unfolds_in_base H.
```

unfolds in H1,H2,...,HN 允许一次性在多个假设中展开头常量。

```
Tactic Notation "unfolds" "in" hyp(H1) hyp(H2) :=
  unfolds in H1; unfolds in H2.
Tactic Notation "unfolds" "in" hyp(H1) hyp(H2) hyp(H3) :=
  unfolds in H1; unfolds in H2; unfolds in H3.
Tactic Notation "unfolds" "in" hyp(H1) hyp(H2) hyp(H3) hyp(H4) :=
  unfolds in H1; unfolds in H2; unfolds in H3; unfolds in H4.
Tactic Notation "unfolds" "in" hyp(H1) hyp(H2) hyp(H3) hyp(H4)
hyp(H5) :=
  unfolds in H1; unfolds in H2; unfolds in H3; unfolds in H4; unfolds in H5.
```

unfolds P1,..,PN 是 unfold P1,..,PN in * 的快捷方式。

```
Tactic Notation "unfolds" constr(F1) :=
  unfold F1 in *.
Tactic Notation "unfolds" constr(F1) "," constr(F2) :=
  unfold F1,F2 in *.
Tactic Notation "unfolds" constr(F1) "," constr(F2)
"," constr(F3) :=
  unfold F1,F2,F3 in *.
Tactic Notation "unfolds" constr(F1) "," constr(F2)
"," constr(F3) "," constr(F4) :=
  unfold F1,F2,F3,F4 in *.
Tactic Notation "unfolds" constr(F1) "," constr(F2)
"," constr(F3) "," constr(F4) "," constr(F5) :=
  unfold F1,F2,F3,F4,F5 in *.
```

```
Tactic Notation "unfolds" constr(F_1) "," constr(F_2)
"," constr(F_3) "," constr(F_4) "," constr(F_5) "," constr(F_6) :=
  unfold F_1,F_2,F_3,F_4,F_5,F_6 in *.
Tactic Notation "unfolds" constr(F_1) "," constr(F_2)
"," constr(F_3) "," constr(F_4) "," constr(F_5)
"," constr(F_6) "," constr(F_7) :=
  unfold F_1,F_2,F_3,F_4,F_5,F_6,F_7 in *.
Tactic Notation "unfolds" constr(F_1) "," constr(F_2)
"," constr(F_3) "," constr(F_4) "," constr(F_5)
"," constr(F_6) "," constr(F_7) "," constr(F_8) :=
  unfold F_1,F_2,F_3,F_4,F_5,F_6,F_7,F_8 in *.
```

folds P_1,..,PN 是 fold P_1 in *; ..; fold PN in * 的快捷方式。

```
Tactic Notation "folds" constr(H) :=
  fold H in *.
Tactic Notation "folds" constr(H_1) "," constr(H_2) :=
  folds H_1; folds H_2.
Tactic Notation "folds" constr(H_1) "," constr(H_2) "," constr(H_3) :=
  folds H_1; folds H_2; folds H_3.
Tactic Notation "folds" constr(H_1) "," constr(H_2) "," constr(H_3)
"," constr(H_4) :=
  folds H_1; folds H_2; folds H_3; folds H_4.
Tactic Notation "folds" constr(H_1) "," constr(H_2) "," constr(H_3)
"," constr(H_4) "," constr(H_5) :=
  folds H_1; folds H_2; folds H_3; folds H_4; folds H_5.
```

## 简化

simpls 是 simpl in * 的快捷方式。

```
Tactic Notation "simpls" :=
  simpl in *.
```

simpls P_1,..,PN 是 simpl P_1 in *; ..; simpl PN in * 的快捷方式。

```
Tactic Notation "simpls" constr(F_1) :=
  simpl F_1 in *.
Tactic Notation "simpls" constr(F_1) "," constr(F_2) :=
  simpls F_1; simpls F_2.
Tactic Notation "simpls" constr(F_1) "," constr(F_2)
"," constr(F_3) :=
  simpls F_1; simpls F_2; simpls F_3.
Tactic Notation "simpls" constr(F_1) "," constr(F_2)
"," constr(F_3) "," constr(F_4) :=
  simpls F_1; simpls F_2; simpls F_3; simpls F_4.
```

unsimpl E 用 E 替换 X 的所有出现，其中 X 是策略 simpl 应用于 E 时会给出的结果。它对于撤销 simpl 过度简化的内容很有用。

```
Tactic Notation "unsimpl" constr(E) :=
  let F := (eval simpl in E) in change F with E.
```

unsimpl E in H 类似于 unsimpl E，但它在特定假设 H 内部应用。

```
Tactic Notation "unsimpl" constr(E) "in" hyp(H) :=
  let F := (eval simpl in E) in change F with E in H.
```

unsimpl E in * 在所有可能的地方应用 unsimpl E。unsimpls E 是其同义词。

```
Tactic Notation "unsimpl" constr(E) "in" "*" :=
  let F := (eval simpl in E) in change F with E in *.
Tactic Notation "unsimpls" constr(E) :=
  unsimpl E in *.
```

nosimpl' 保护 Coq 术语 t 免受某些形式的简化。有关此技巧的详细信息，请参阅 Gonthier 的工作。

```
Notation "nosimpl' t" := (match tt with tt _ t end)
  (at level 10).
```

## 归约

```
Tactic Notation "hnfs" := hnf in *.
```

## 代换

substs 与 subst 相同，只是当上下文中存在循环等式时它不会失败。

```
Tactic Notation "substs" :=
  repeat (match goal with H: ?x = ?y _ _
    first [ subst x | subst y ] end).
```

以下是 substs 的实现，它允许在证明上下文中给定位置之后的所有假设上调用 subst。

```
Ltac substs_below limit :=
  match goal with
  | H: ?T _ =>
    match T with
    | limit => idtac
    | ?x = ?y =>
      first [ subst x; substs_below limit
        | subst y; substs_below limit
        ]
    end.
```

substs below body E 对上下文中第一个主体为 E 的假设下方出现的所有等式应用 subst。如果上下文中没有这样的假设，则它等同于 subst。例如，如果 H 是一个假设，则 substs below H 将替换等式


在假设 H 之下。

```
Tactic Notation "substs" "below" "body" constr(M) :=
  substs_below M.
```

substs below H 对假设 H 之下上下文中出现的所有等式应用 subst。注意，当前实现在技术上是不正确的，因为它会混淆具有相同主体的不同假设。

```
Tactic Notation "substs" "below" hyp(H) :=
  match type of H with ?M => substs below body M end.
```

subst_hyp H 替换上下文中第一个假设所包含的等式。

```
Ltac intro_subst_hyp := fail. (* definition further on *)
```

subst_hyp H 替换 H 中所包含的等式。

```
Ltac subst_hyp_base H :=
  match type of H with
  | (?_ -> ?_) = (?_ -> ?_) => injection H; clear H; do 4
    intro_subst_hyp
  | (?_ -> ?_) = (?_ -> ?_) => injection H; clear H; do 4
    intro_subst_hyp
  | (?_ -> ?_) = (?_ -> ?_) => injection H; clear H; do 3 intro_subst_hyp
  | (?_ -> ?_) = (?_ -> ?_) => injection H; clear H; do 2 intro_subst_hyp
  | ?x = ?x => clear H
  | ?x = ?y => first [ subst x | subst y ]
  end.
```

```
Tactic Notation "subst_hyp" hyp(H) := subst_hyp_base H.
```

```
Ltac intro_subst_hyp :=
  let H := fresh "TEMP" in intros H; subst_hyp H.
```

intro_subst 是 intro H; subst_hyp H 的简写：它引入并替换当前目标开头的等式。

```
Tactic Notation "intro_subst" :=
  let H := fresh "TEMP" in intros H; subst_hyp H.
```

subst_local 替换上下文中的所有局部定义

```
Ltac subst_local :=
  repeat match goal with H:=_ => _ => subst H end.
```

subst_eq E 接受一个等式 x = t，并在目标中到处将 x 替换为 t

```
Ltac subst_eq_base E :=
  let H := fresh "TEMP" in lets H: E; subst_hyp H.
```

```
Tactic Notation "subst_eq" constr(E) :=
  subst_eq_base E.
```

## 处理证明无关性的策略

```
Require Import Proofirrelevance.
```

pi_rewrite E 将类型为 Prop 的 E 替换为一个新的统一变量，因此这是利用证明无关性的一种实用方法，而无需显式编写 rewrite (proof_irrelevance E E')。当 E' 是一个大表达式时尤其有用。

```
Ltac pi_rewrite_base E rewrite_tac :=
  let E' := fresh "TEMP" in let T := type of E in evar (E':T);
  rewrite_tac (@proof_irrelevance _ E E'); subst E'.
```

```
Tactic Notation "pi_rewrite" constr(E) :=
  pi_rewrite_base E ltac:(fun X => rewrite X).
```

```
Tactic Notation "pi_rewrite" constr(E) "in" hyp(H) :=
  pi_rewrite_base E ltac:(fun X => rewrite X in H).
```

## 证明等式

注意：当前实现仅支持最多五元

fequal 是 f_equal 的一个变体，在 n 元组之间的等式上表现更好。

```
Ltac fequal_base :=
  let go := f_equal; [ fequal_base | ] in
  match goal with
  | (_, _, _) = (_, _, _) => go
  | (_, _, _, _) = (_, _, _, _) => go
  | (_, _, _, _, _) = (_, _, _, _, _) => go
  | (_, _, _, _, _, _) = (_, _, _, _, _, _) => go
  | _ => f_equal
end.
```

```
Tactic Notation "fequal" :=
  fequal_base.
```

fequals 与 fequal 相同，不同之处在于它尝试使用反射性和一致性（以及证明无关性原理）求解所有平凡子目标。fequals 适用于形式为 f x1 .. xN = f y1 .. yN 的目标，并生成一些形式为 xi = yi 的子目标。

```
Ltac fequal_post :=
  first [ reflexivity | congruence | apply proof_irrelevance | idtac ].
```

```
Tactic Notation "fequals" :=
  fequal; fequal_post.
```

fequals_rec 递归调用 fequals。它等价于 repeat (progress fequals)。

```
Tactic Notation "fequals_rec" :=
  repeat (progress fequals).
```

## 倒置

### 基础倒置

invert keep H 与 inversion H 相同，不同之处在于它将获得的所有事实都放入目标中。关键字 keep 表示不应删除假设 H。

```
Tactic Notation "invert" "keep" hyp(H) :=
pose ltac_mark; inversion H; gen_until_mark.
```

invert keep H as X1 .. XN 与 inversion H as ... 相同，不同之处在于只有非变量假设需要显式命名，其方式类似于 intro 仅用于命名假设。

```
Tactic Notation "invert" "keep" hyp(H) "as" simple_intropattern(I1) :=
invert keep H; intro I1.
Tactic Notation "invert" "keep" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) :=
invert keep H; intro I1 I2.
Tactic Notation "invert" "keep" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3) :=
invert keep H; intro I1 I2 I3.
```

invert H 与 inversion H 相同，不同之处在于它将获得的所有事实都放入目标中并清除假设 H。换句话说，它等价于 invert keep H; clear H。

```
Tactic Notation "invert" hyp(H) :=
invert keep H; clear H.
```

invert H as X1 .. XN 与 invert keep H as X1 .. XN 相同，但它也会清除假设 H。

```
Tactic Notation "invert_tactic" hyp(H) tactic(tac) :=
let H' := fresh "TEMP" in rename H into H'; tac H'; clear H'.
Tactic Notation "invert" hyp(H) "as" simple_intropattern(I1) :=
invert_tactic H (fun H => invert keep H as I1).
Tactic Notation "invert" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) :=
invert_tactic H (fun H => invert keep H as I1 I2).
Tactic Notation "invert" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3) :=
invert_tactic H (fun H => invert keep H as I1 I2 I3).
```

### 带替换的倒置

我们的倒置策略能够利用证明无关性消除由倒置生成的依赖等式。

```
(* --
we do not import Eqdep because it imports nasty hints automatically
From TLC Require Import Eqdep. *)
```

```
Axiom inj_pair2 :
(* is in fact derivable from the axioms in LibAxiom.v *)
(U : Type) (P : U -> Type) (p : U) (x y : P p),
existT P p x = existT P p y -> x = y.
(* Proof using. apply Eqdep.EqdepTheory.inj_pair2. Qed. *)
```

```
Ltac inverts_tactic H i1 i2 i3 i4 i5 i6 :=
let rec go i1 i2 i3 i4 i5 i6 :=
match goal with
| (ltac_mark _) intros _
| (?x = ?y -> _) let H := fresh "TEMP" in intro H;
first [ subst x | subst y ];
go i1 i2 i3 i4 i5 i6
| (existT ?P ?Px = existT ?P ?Py ?y -> _)
let H := fresh "TEMP" in intro H;
generalize (@inj_pair2 _ P p x y H);
clear H; go i1 i2 i3 i4 i5 i6
| (?P -> ?Q) i1; go i2 i3 i4 i5 i6 ltac:(intro)
| (_, _) intro; go i1 i2 i3 i4 i5 i6
end in
generalize ltac_mark; invert keep H; go i1 i2 i3 i4 i5 i6;
unfold eq' in *.
```

inverts keep H 与 invert keep H 相同，不同之处在于它将 subst 应用于倒置生成的所有等式。

```
Tactic Notation "inverts" "keep" hyp(H) :=
inverts_tactic H ltac:(intro) ltac:(intro) ltac:(intro)
ltac:(intro) ltac:(intro) ltac:(intro).
```

inverts keep H as X1 .. XN 与 invert keep H as X1 .. XN 相同，不同之处在于它将 subst 应用于倒置生成的所有等式

```
Tactic Notation "inverts" "keep" hyp(H) "as" simple_intropattern(I1)
:=
inverts_tactic H ltac:(intros I1)
ltac:(intro) ltac:(intro) ltac:(intro) ltac:(intro) ltac:(intro).
```

```
Tactic Notation "inverts" "keep" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) :=
inverts_tactic H ltac:(intros I1) ltac:(intros I2)
ltac:(intro) ltac:(intro) ltac:(intro) ltac:(intro).
```

```
Tactic Notation "inverts" "keep" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3) :=
inverts_tactic H ltac:(intros I1) ltac:(intros I2) ltac:(intros I3)
ltac:(intro) ltac:(intro) ltac:(intro) ltac:(intro).
```

## LibTactics：一组实用的通用策略

```
Tactic Notation "inverts" "keep" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4) :=
inverts_tactic H ltac:(intros I1) ltac:(intros I2) ltac:(intros I3)
ltac:(intros I4) ltac:(intro) ltac:(intro).
Tactic Notation "inverts" "keep" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4)
simple_intropattern(I5) :=
inverts_tactic H ltac:(intros I1) ltac:(intros I2) ltac:(intros I3)
ltac:(intros I4) ltac:(intros I5) ltac:(intro).
Tactic Notation "inverts" "keep" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4)
simple_intropattern(I5) simple_intropattern(I6) :=
inverts_tactic H ltac:(intros I1) ltac:(intros I2) ltac:(intros I3)
ltac:(intros I4) ltac:(intros I5) ltac:(intros I6).
```

inverts H 与 inverts keep H 相同，不同之处在于它清除假设 H。

```
Tactic Notation "inverts" hyp(H) :=
inverts keep H; try clear H.
```

inverts H as X1 .. XN 与 inverts keep H as X1 .. XN 相同，但它也会清除假设 H。

```
Tactic Notation "inverts_tactic" hyp(H) tactic(tac) :=
  let H' := fresh "TEMP" in rename H into H'; tac H'; clear H'.
Tactic Notation "inverts" hyp(H) "as" simple_intropattern(I1) :=
  invert_tactic H (fun H => inverts keep H as I1).
Tactic Notation "inverts" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) :=
  invert_tactic H (fun H => inverts keep H as I1 I2).
Tactic Notation "inverts" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3) :=
  invert_tactic H (fun H => inverts keep H as I1 I2 I3).
Tactic Notation "inverts" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4) :=
  invert_tactic H (fun H => inverts keep H as I1 I2 I3 I4).
Tactic Notation "inverts" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4)
simple_intropattern(I5) :=
  invert_tactic H (fun H => inverts keep H as I1 I2 I3 I4 I5).
Tactic Notation "inverts" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4)
simple_intropattern(I5) simple_intropattern(I6) :=
  invert_tactic H (fun H => inverts keep H as I1 I2 I3 I4 I5 I6).




inverts H as 对假设 H 执行反演，替换生成的等式，并将其他新创建的假设放入目标中，以便用户显式命名。inverts keep H 与此相同，只是它不会清除 H。TODO: 使用此方法重新实现上面的 inverts

```
Ltac inverts_as_tactic H :=
  let rec go tt :=
    match goal with
    | (ltac:Mark _ _) => intros _
    | (?x = ?y -> _)  => let H := fresh "TEMP" in intro H;
                         first [ subst x | subst y ];
                         go tt
    | (existT ?P ?P x = existT ?P ?P y ?y -> _)
    => let H := fresh "TEMP" in intro H;
       generalize (@inj_pair2 _ P p x y H);
       clear H; go tt
    | ( _, _) =>
       intro; let H := get_last_hyp tt in mark_to_generalize H; go tt
    end
pose ltac_mark; inversion H;
generalize ltac_mark; gen_until_mark;
go tt; gen_to_generalize; unfolds ltac_to_generalize;
unfold eq' in *.
```

```
Tactic Notation "inverts" "keep" hyp(H) "as" :=
inverts_as_tactic H.
```

```
Tactic Notation "inverts" hyp(H) "as" :=
inverts_as_tactic H; clear H.
```

```
Tactic Notation "inverts" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4)
simple_intropattern(I5) simple_intropattern(I6)
simple_intropattern(I7) :=
inverts H as; introv I1 I2 I3 I4 I5 I6 I7.
Tactic Notation "inverts" hyp(H) "as" simple_intropattern(I1)
simple_intropattern(I2) simple_intropattern(I3)
simple_intropattern(I4)
simple_intropattern(I5) simple_intropattern(I6)
simple_intropattern(I7)
simple_intropattern(I8) :=
inverts H as; introv I1 I2 I3 I4 I5 I6 I7 I8.
```

lets_inverts E as I1 .. IN 在直觉上等价于 inverts E，区别在于它适用于任何表达式，而不仅仅是假设的名称。

```
Ltac lets_inverts_base E cont :=
  let H := fresh "TEMP" in lets H: E; try cont H.
```

```
Tactic Notation "lets_inverts" constr(E) :=
lets_inverts_base E ltac:(fun H inverts H).
```

## 带替换的注入

injcts 的底层实现

```
Ltac injcts_tactic H :=
  let rec go _ :=
    match goal with
    | (ltac_mark -> _) => intros _
    | (?x = ?y -> _) =>
      let H := fresh "TEMP" in intro H;
      first [ subst x | subst y | idtac ];
      go tt
    end in
  generalize ltac_mark; injection H; go tt.
```

injcts keep H 获取形式为 C a1 .. aN = C b1 .. bN 的假设 H，并替换所有已生成的等式 ai = bi。

```
Tactic Notation "injcts" "keep" hyp(H) :=
  injcts_tactic H.
```

injcts H 与 injcts keep H 类似，但会清除假设 H。

```
Tactic Notation "injcts" hyp(H) :=
  injcts_tactic H; clear H.
```

injection H as X1 .. XN 等同于执行 injection 后跟 intros X1 .. XN

```
Tactic Notation "inject" hyp(H) :=
  injection H.
Tactic Notation "inject" hyp(H) "as" ident(X1) :=
  injection H; intros X1.
Tactic Notation "inject" hyp(H) "as" ident(X1) ident(X2) :=
  injection H; intros X1 X2.
Tactic Notation "inject" hyp(H) "as" ident(X1) ident(X2) ident(X3) :=
  injection H; intros X1 X2 X3.
Tactic Notation "inject" hyp(H) "as" ident(X1) ident(X2) ident(X3)
ident(X4) :=
injection H; intros X1 X2 X3 X4.
Tactic Notation "inject" hyp(H) "as" ident(X1) ident(X2) ident(X3) ident(X4) ident(X5) :=
injection H; intros X1 X2 X3 X4 X5.
```

## 带替换的反演与注入——粗略实现

本节提供的 inversions 和 injections 策略与 inverts 和 injects 类似，区别在于它们会对上下文中的所有等式执行替换，而不仅仅是新生成的等式。代价是它们的实现更简单。

已弃用：这些策略不应再使用。

inversions keep H 与 inversions H 相同，但不会清除假设 H。

```
Tactic Notation "inversions" "keep" hyp(H) :=
inversion H; subst.
```

inversions H 是 inversion H 后跟 subst 和 clear H 的快捷方式。它是 inverts keep H 的粗略实现，当证明上下文中已包含等式时表现不佳。如果更好的实现证明太慢，则提供此方法作为备选。

```
Tactic Notation "inversions" hyp(H) :=
inversion H; subst; try clear H.
```

injections keep H 与 injection H 后跟 intros 和 subst 相同。它是 injects keep H 的粗略实现，当证明上下文中已包含等式，或目标以 forall 或蕴含式开头时表现不佳。

```
Tactic Notation "injections" "keep" hyp(H) :=
injection H; intros; subst.
```

injections H 与 injection H 后跟 clear H、intros 和 subst 相同。它是 injects keep H 的粗略实现，当证明上下文中已包含等式，或目标以 forall 或蕴含式开头时表现不佳。

```
Tactic Notation "injections" "keep" hyp(H) :=
injection H; clear H; intros; subst.
```

## 情况分析

cases 与 case_eq E 类似，区别在于它在上下文中而非目标中生成等式，并且生成的等式方向相反。语法 cases E as H 允许指定该假设的名称。

```
Tactic Notation "cases" constr(E) "as" ident(H) :=
let X := fresh "TEMP" in
set (X := E) in *; def_to_eq_sym X H E;
destruct X.
```

```
Tactic Notation "cases" constr(E) :=
let H := fresh "Eq" in cases E as H.
```

case_if_post H 将稍后定义为一种策略，用于清理假设 H 和目标。默认情况下，它会查找明显的矛盾。目前，此策略在 LibReflect 中被扩展以清理布尔命题。

```
Ltac case_if_post H :=
tryfalse.
```

case_if 在目标中查找形式为 if ?B then ?E1 else ?E2 的模式，并通过调用 destruct B 对 B 进行情况分析。包含矛盾的子目标会被丢弃。case_if 首先在目标中查找，否则在第一个包含 if 语句的假设中查找。case_if in H 可用于指定要考虑的假设。语法 case_if as Eq 和 case_if in H as Eq 允许命名来自情况分析的假设。

```
Ltac case_if_on_tactic_core E Eq :=
match type of E with
| (_ + _) => destruct E as [Eq | Eq]
| _ => let X := fresh "TEMP" in
sets_eq <- X Eq: E;
destruct X
end.
```

```
Ltac case_if_on_tactic E Eq :=
case_if_on_tactic_core E Eq; case_if_post Eq.
```

```
Tactic Notation "case_if_on" constr(E) "as" simple_intropattern(Eq) :=
case_if_on_tactic E Eq.
```

```
Tactic Notation "case_if" "as" simple_intropattern(Eq) :=
match goal with
| context [if ?B then _ else _] => case_if_on B as Eq
| K: context [if ?B then _ else _] => case_if_on B as Eq
end.
```

```
Tactic Notation "case_if" "in" hyp(H) "as" simple_intropattern(Eq) :=
match type of H with context [if ?B then _ else _]
case_if_on B as Eq with context [if ?B then _ else _]
```

```
Tactic Notation "case_if" :=
let Eq := fresh "C" in case_if as Eq.
```

```
Tactic Notation "case_if" "in" hyp(H) :=
let Eq := fresh "C" in case_if in H as Eq.
```

cases_if 与 case_if 类似，有两个主要区别：如果它创建形式为 x = y 的等式，然后在目标中替换它。

```
Ltac cases_if_on_tactic_core E Eq :=
match type of E with
| (_ + _) => destruct E as [Eq|Eq]; try subst_hyp Eq
| _ => let X := fresh "TEMP" in
sets_eq <- X Eq: E;
destruct X
end.
```



```
Ltac cases_if_on_tactic E Eq :=
cases_if_on_tactic_core E Eq; try false; case_if_post Eq.
```

```
Tactic Notation "cases_if_on" constr(E) "as" simple_intropattern(EQ) :=
cases_if_on_tactic E Eq.
```

```
Tactic Notation "cases_if" "as" simple_intropattern(EQ) :=
match goal with
| context [if ?B then _ else _] cases_if_on B as Eq
| K: context [if ?B then _ else _] _ cases_if_on B as Eq
end.
```

```
Tactic Notation "cases_if" "in" hyp(H) "as" simple_intropattern(EQ) :=
match type of H with context [if ?B then _ else _]
cases_if_on B as Eq end.
```

```
Tactic Notation "cases_if" :=
let Eq := fresh "C" in cases_if as Eq.
```

```
Tactic Notation "cases_if" "in" hyp(H) :=
let Eq := fresh "C" in cases_if in H as Eq.
```

case_ifs 类似于 repeat case_if

```
Ltac case_ifs_core :=
repeat case_if.
```

```
Tactic Notation "case_ifs" :=
case_ifs_core.
```

destruct_if 在目标中查找形式为 if ?B then ?E_1 else ?E_2 的模式，并通过调用 destruct B 对 B 进行案例分析。它首先在目标中查找，否则在第一个包含 if 语句的假设中查找。

```
Ltac destruct_if_post := try false.
```

```
Tactic Notation "destruct_if"
"as" simple_intropattern(EQ1) simple_intropattern(EQ2) :=
match goal with
| context [if ?B then _ else _] destruct B as [EQ1|EQ2]
| K: context [if ?B then _ else _] _ destruct B as [EQ1|EQ2]
end;
destruct_if_post.
```

```
Tactic Notation "destruct_if" "in" hyp(H)
"as" simple_intropattern(EQ1) simple_intropattern(EQ2) :=
match type of H with context [if ?B then _ else _]
destruct B as [EQ1|EQ2] end;
destruct_if_post.
```

```
Tactic Notation "destruct_if" "as" simple_intropattern(EQ) :=
destruct_if as Eq Eq.
```

```
Tactic Notation "destruct_if" "in" hyp(H) "as" simple_intropattern(EQ) :=
destruct_if in H as Eq Eq.
```

```
Tactic Notation "destruct_if" :=
  let Eq := fresh "C" in destruct_if as Eq Eq.
Tactic Notation "destruct_if" "in" hyp(H) :=
  let Eq := fresh "C" in destruct_if in H as Eq Eq.
```

自 v8.5beta2 起已损坏。TODO：清理。

destruct_head_match 在目标形式为 match ?E with ... 或 match ?E with ... = _ 或 _ = match ?E with ... 时，对头模式匹配的参数进行案例分析。由于 Ltac 的限制，如果未出现匹配，此 tactic 不会失败。相反，它可能会对目标中的某个未指定子项进行案例分析。

警告：实验性。

```
Ltac find_head_match T :=
  match T with
  | context [?E] => E
  | _ => fail 1
  end.
```

```
Ltac destruct_head_match_core cont :=
  match goal with
  | ?T1 = ?T2 first [ let E := find_head_match T1 in cont E
                      | let E := find_head_match T2 in cont E ]
  | ?T1 => let E := find_head_match T1 in cont E
  end;
destruct_if_post.
```

```
Tactic Notation "destruct_head_match" "as" simple_intropattern(I) :=
  destruct_head_match_core ltac:(fun E => destruct E as I).
```

```
Tactic Notation "destruct_head_match" :=
  destruct_head_match_core ltac:(fun E => destruct E).
```

(**--为与 remember 兼容而提供 *)

cases' E 与 case_eq E 类似，不同之处在于它在上下文中生成等式，而不是在目标中。语法 cases' E as H 允许指定该假设的名称 H。

```
Tactic Notation "cases'" constr(E) "as" ident(H) :=
  let X := fresh "TEMP" in
  set (X := E) in *; def_to_eq X H E;
  destruct X.
```

```
Tactic Notation "cases'" constr(E) :=
  let x := fresh "Eq" in cases' E as x.
```

cases_if' 与 cases' if 类似，不同之处在于它生成对称等式。

```
Ltac cases_if_on' E Eq :=
  match type of E with
  | {_}+{_} => destruct E as [Eq|Eq]; try false; subst_hyp Eq
  | _ => let X := fresh "TEMP" in
         sets_eq X Eq E;
         destruct X
  end; case_if_post Eq.
```

```
Tactic Notation "cases_if'" "as" simple_intropattern(Eq) :=
  match goal with
  | context [ if ?B then _ else _ ] cases_if_on' B Eq
  | K: context [ if ?B then _ else _ ] _ cases_if_on' B Eq
  end.
```

```
Tactic Notation "cases_if'" :=
  let Eq := fresh "C" in cases_if' as Eq.
```

## 归纳

inductions E 是 dependent induction E 的简写。inductions E gen X1 .. XN 是 dependent induction E generalizing X1 .. XN 的简写。

From Coq Require Import Program.Equality.

```
Ltac inductions_post :=
  unfold eq' in *.

Tactic Notation "inductions" ident(E) :=
  dependent induction E; inductions_post.

Tactic Notation "inductions" ident(E) "gen" ident(X1) :=
  dependent induction E generalizing X1; inductions_post.

Tactic Notation "inductions" ident(E) "gen" ident(X1) ident(X2) :=
  dependent induction E generalizing X1 X2; inductions_post.

Tactic Notation "inductions" ident(E) "gen" ident(X1) ident(X2)
  ident(X3) :=
  dependent induction E generalizing X1 X2 X3; inductions_post.

Tactic Notation "inductions" ident(E) "gen" ident(X1) ident(X2)
  ident(X3) ident(X4) :=
  dependent induction E generalizing X1 X2 X3 X4; inductions_post.

Tactic Notation "inductions" ident(E) "gen" ident(X1) ident(X2)
  ident(X3) ident(X4) ident(X5) :=
  dependent induction E generalizing X1 X2 X3 X4 X5; inductions_post.

Tactic Notation "inductions" ident(E) "gen" ident(X1) ident(X2)
  ident(X3) ident(X4) ident(X5) ident(X6) :=
  dependent induction E generalizing X1 X2 X3 X4 X5 X6;
  inductions_post.

Tactic Notation "inductions" ident(E) "gen" ident(X1) ident(X2)
  ident(X3) ident(X4) ident(X5) ident(X6) ident(X7) :=
  dependent induction E generalizing X1 X2 X3 X4 X5 X6 X7;
  inductions_post.

Tactic Notation "inductions" ident(E) "gen" ident(X1) ident(X2)
  ident(X3) ident(X4) ident(X5) ident(X6) ident(X7) ident(X8) :=
  dependent induction E generalizing X1 X2 X3 X4 X5 X6 X7 X8;
  inductions_post.
```

induction_wf IH: E X 用于应用给定良基关系的良基归纳原理。它适用于目标 PX，其中 PX 是关于 X 的命题。首先，它使用模式 X 将目标设置为 (fun a => P a) X 的形式，然后应用在 E 上实例化的良基归纳原理。

此处 E 可以是以下之一：

- R 类型为 A-->Prop 的 wf R 的证明
- 类型为 A-->Prop 的二元关系
- 类型为 A -> nat 的度量 / 仅在使用 LibWf 时

语法 induction_wf: E X 和 induction_wf E X。

```
(* DEPRECATED
Tactic Notation "induction_wf" ident(IH) ":" constr(E) ident(X) :=
pattern X; apply (well_founded_ind E); clear X; intros X IH.
*)
```

```
(* Tactic is later extended in module LibWf *)
Ltac induction_wf_core_then IH E X cont :=
let T := type of E in
let T := eval hnf in T in
let clearX tt :=
first [ clear X | fail 3 "the variable on which the induction is
done appears in the hypotheses" ] in
match T with
(* Support for measures from LibWf, add this:
| ?A -> nat =>
induction_wf_core_then IH (wf_measure E) X cont
*)
| ?A -> ?A -> Prop
pattern X;
first [
applies well_founded_ind E;
clearX tt;
(* Support for wf from LibWf
change well_founded with wf; auto with wf *)
intros X IH; cont tt ]
|
pattern X;
applies well_founded_ind E;
clearX tt;
intros X IH;
cont tt
end.
```

```
Ltac induction_wf_core IH E X :=
induction_wf_core_then IH E X ltac:(fun _ idtac).
```

```
Tactic Notation "induction_wf" ident(IH) ":" constr(E) ident(X) :=
induction_wf_core IH E X.
Tactic Notation "induction_wf" ":" constr(E) ident(X) :=
let IH := fresh "IH" in induction_wf IH: E X.
```

关于推导高度的归纳：辅助 tactic `induct_height` 有助于证明包含最大高度计数器的辅助判断的等价性（示例请参见 LibTactics Demos）。

```
From Coq Require Import Arith.Compare_dec.
From Coq Require Import omega.Omega.
```

```
Lemma induct_height_max2 : n1 n2 : nat,
  n, n1 < n  n2 < n.
Proof using.
  intros. destruct (lt_dec n1 n2).
  (S n2). omega.
  (S n1). omega.
Qed.
```

```
Ltac induct_height_step x :=
  match goal with
  | H: _ =>
    let n := fresh "n" in let y := fresh "x" in
    destruct H as [n ?];
    forwards (y&?&?) induct_height_max2 n x;
    induct_height_step y
  | _ => (S x); eauto
  end.
```

```
Ltac induct_height := induct_height_step O.
```

## 共归纳

Tactic `cofixs IH` 类似于 `cofix IH`，不同之处在于共归纳假设被标记为 IH : COIND P 的形式，而不是仅为 IH : P。这有助于其他 tactic 使用 `clear_coind` 清除共归纳假设。

```
Definition COIND (P:Prop) := P.
```

```
Tactic Notation "cofixs" ident(IH) :=
  cofix IH;
  match type of IH with ?P => change P with (COIND P) in IH end.
```

Tactic `clear_coind` 清除所有共归纳假设，前提是它们已被标记。

```
Ltac clear_coind :=
  repeat match goal with H: COIND _ => clear H end.
```

Tactic `abstracts tac` 类似于 `abstract tac`，不同之处在于它清除共归纳假设，以便生产力检查会通过。例如，可以使用 `abstracts omega` 以获得与 `omega` 相同的行为，但会生成一个辅助引理。

```
Tactic Notation "abstracts" tactic(tac) :=
  clear_coind; tac.
```





## 可判定相等

decides_equality 与 decide equality 相同，区别在于它能够展开当前目标头部的定义。

```coq
Ltac decides_equality_tactic :=
  first [ decide equality | progress (unfolds); decides_equality_tactic
  ].
```

```coq
Tactic Notation "decides_equality" :=
  decides_equality_tactic.
```

## 等价

iff H 可用于证明等价 P <-> Q，并将每种情况下获得的假设命名为 H。iff 和 iff H1 H2 语法也可用于指定零个或两个名称。策略 iff <- H 交换两个子目标，即生成 (Q -> P) 作为第一个子目标。

```coq
Lemma iff_intro_swap : (P Q : Prop),
  (Q -> P) -> (P -> Q) -> (P <-> Q).
Proof using. intuition. Qed.
```

```coq
Tactic Notation "iff" simple_intropattern(H1) simple_intropattern(H2)
:=
  split; [ intros H1 | intros H2 ].
```

```coq
Tactic Notation "iff" simple_intropattern(H) :=
  iff H H.
```

```coq
Tactic Notation "iff" :=
  let H := fresh "H" in iff H.
```

```coq
Tactic Notation "iff" "<-" simple_intropattern(H1)
  simple_intropattern(H2) :=
  apply iff_intro_swap; [ intros H1 | intros H2 ].
```

```coq
Tactic Notation "iff" "<-" simple_intropattern(H) :=
  iff <- H H.
```

```coq
Tactic Notation "iff" "<-" :=
  let H := fresh "H" in iff <- H.
```

## N-ary 合取与析取

### 目标中的 N-ary 合取拆分

splits 的底层实现。

```coq
Ltac splits_tactic N :=
  match N with
  | O => fail
  | S O => idtac
  | S ?N' => split; [| splits_tactic N']
  end.
```

```coq
Ltac unfold_goal_until_conjunction :=
  match goal with
  | _ => progress (unfolds); unfold_goal_until_conjunction
  end.
```

```coq
Ltac get_term_conjunction_arity T :=
  match T with
  | _ _ _ _ _ _ _ _ => constr:(8)
  | _ _ _ _ _ _ _ => constr:(7)
  | _ _ _ _ _ _ => constr:(6)
  | _ _ _ _ _ => constr:(5)
  | _ _ _ _ => constr:(4)
  | _ _ _ => constr:(3)
  | _ _ => constr:(2)
  | _ ?T' =>
    let P := get_head T in
    let T' := eval unfold P in T in
    match T' with
    | T => fail 1
    | _ => get_term_conjunction_arity T'
    end
  end.
(* --TODO: warning this can loop... *)
```

```coq
Ltac get_goal_conjunction_arity :=
  match goal with ?T => get_term_conjunction_arity T end.
```

splits 适用于形式为 (T1 .. TN) 的目标，并将其析构为 N 个子目标 T1 .. TN。

如果目标不是合取，则它会展开头部定义。

```coq
Tactic Notation "splits" :=
  unfold_goal_until_conjunction;
  let N := get_goal_conjunction_arity in
  splits_tactic N.
```

splits N 与 splits 类似，区别在于它会展开尽可能多的定义以获得 N-ary 合取。

```coq
Tactic Notation "splits" constr(N) :=
  let N := number_to_nat N in
  splits_tactic N.
```

## N-ary 合取析构

destructs 的底层实现。

```coq
Ltac destructs_conjunction_tactic N T :=
  match N with
  | 2 => destruct T as [? ?]
  | 3 => destruct T as [? [? ?]]
  | 4 => destruct T as [? [? ? ?]]
  | 5 => destruct T as [? [? [? ? ?]]]
  | 6 => destruct T as [? [? [? [? [? ?]]]]]
  | 7 => destruct T as [? [? [? [? [? [? ?]]]]]]
  end.
```

destructs T 允许析构一个 N-ary 合取项 T。它等价于 destruct T as (H1 .. HN)，区别在于不需要手动指定 N 个不同的名称。

```coq
Tactic Notation "destructs" constr(T) :=
  let TT := type of T in
  let N := get_term_conjunction_arity TT in
  destructs_conjunction_tactic N T.
```

destructs N T 等价于 destruct T as (H1 .. HN)，区别在于不需要手动指定 N 个不同的名称。需要注意的是，它不仅限于 N-ary 合取。

```coq
Tactic Notation "destructs" constr(N) constr(T) :=
  let N := number_to_nat N in
  destructs_conjunction_tactic N T.
```

## 证明 N-ary 析取目标

### 理解 branch 的实现

```coq
Ltac branch_tactic K N :=
  match constr:((K,N)) with
  | (_,0) => fail 1
  | (0,_) => fail 1
  | (1,1) => idtac
  | (1,_) => idtac
  | (_,1) => fail 1
  | (S ?K', S ?N') => right; branch_tactic K' N'
  end.
```

```coq
Ltac unfold_goal_until_disjunction :=
  match goal with
  | _ => progress (unfolds); unfold_goal_until_disjunction
  end.
```

```coq
Ltac get_term_disjunction_arity T :=
  match T with
  | _ _ _ _ _ _ _ => constr:(8)
  | _ _ _ _ _ _ => constr:(7)
  | _ _ _ _ _ => constr:(6)
  | _ _ _ _ => constr:(5)
  | _ _ _ => constr:(4)
  | _ _ => constr:(3)
  | _ => constr:(2)
  | _ ?T' => get_term_disjunction_arity T'
  | _ =>
    let P := get_head T in
    let T' := eval unfold P in T in
    match T' with
    | T => fail 1
    | _ => get_term_disjunction_arity T'
    end
  end.
```

```coq
Ltac get_goal_disjunction_arity :=
  match goal with ?T => get_term_disjunction_arity T end.
```

branch N 适用于形式为 P_1 ... PK ... PN 的目标，并保留目标 PK。它只能展开头部定义（如果存在），但对于更复杂的展开，应使用策略 branch K of N。

```coq
Tactic Notation "branch" constr(K) :=
  let K := number_to_nat K in
  unfold_goal_until_disjunction;
  let N := get_goal_disjunction_arity in
  branch_tactic K N.
```

branch K of N 与 branch K 类似，区别在于析取的 arity N 是手动给定的，因此该版本的策略能够展开定义。换句话说，它适用于形式为 P_1 ... PK ... PN 的目标，并保留目标 PK。

```coq
Tactic Notation "branch" constr(K) "of" constr(N) :=
  let N := number_to_nat N in
  let K := number_to_nat K in
  branch_tactic K N.
```

## N-ary 析取析构

### branches 的底层实现

```coq
Ltac destructs_disjunction_tactic N T :=
  match N with
  | 2 => destruct T as [? | ?]
  | 3 => destruct T as [? | [? | [? | ?]]]
  | 4 => destruct T as [? | [? | [? | ?]]]
  | 5 => destruct T as [? | [? | [? | [? | [? | ?]]]]]
  end.
```

branches T 允许析构一个 N-ary 析取项 T。它等价于 destruct T as [ H_1 .. | H_N ]，并生成对应 N 种可能情况的 N 个子目标。

```coq
Tactic Notation "branches" constr(T) :=
  let TT := type of T in
  let N := get_term_disjunction_arity TT in
  destructs_disjunction_tactic N T.
```

branches N T 与 branches T 相同，区别在于 arity 被强制为 N。此版本在需要即时展开定义时很有用。

```coq
Tactic Notation "branches" constr(N) constr(T) :=
  let N := number_to_nat N in
  destructs_disjunction_tactic N T.
```

branches 会自动查找一个为析取的假设 h 并将其析构。

```coq
Tactic Notation "branches" :=
  match goal with h: _ _ _ => branches h end.
```

## N-ary 存在量词

```coq
(* Underlying implementation of . *)
Ltac get_term_existential_arity T :=
  match T with
  | x1 x2 x3 x4 x5 x6 x7 x8 _ => constr:(8)
  | x1 x2 x3 x4 x5 x6 x7 _ => constr:(7)
  | x1 x2 x3 x4 x5 x6 _ => constr:(6)
  | x1 x2 x3 x4 x5 _ => constr:(5)
  | x1 x2 x3 x4 _ => constr:(4)
  | x1 x2 x3 _ => constr:(3)
  | x1 x2 _ => constr:(2)
  | x1 _ => constr:(1)
  | _ ?T' => get_term_existential_arity T'
  | _ =>
    let P := get_head T in
    let T' := eval unfold P in T in
    match T' with
    | T => fail 1
    | _ => get_term_existential_arity T'
    end
  end.
```

```coq
Ltac get_goal_existential_arity :=
  match goal with ?T => get_term_existential_arity T end.
```

$T_1 \dots TN$ 是 $T_1; \dots ; TN$ 的简写。它旨在证明形式为 exist X1 .. XN, P 的目标。如果提供的参数是 __（双下划线），则会引入一个 evar。T1 .. TN __ 等价于 T1 .. TN __ __ __，其中包含尽可能多的 __。

```coq
Tactic Notation "exists_original" constr(T1) :=
  T1.
Tactic Notation "exists" constr(T1) :=
  match T1 with
  | ltac_wild => esplit
  | ltac_wilds => repeat esplit
  | _ => T1
  end.
Tactic Notation "exists" constr(T1) constr(T2) :=
  T1; T2.
Tactic Notation "exists" constr(T1) constr(T2) constr(T3) :=
  T1; T2; T3.
Tactic Notation "exists" constr(T1) constr(T2) constr(T3) constr(T4)
:=
  T1; T2; T3; T4.




```
Tactic Notation "exists" constr(T1) constr(T2) constr(T3) constr(T4)
constr(T5) :=
T1; T2; T3; T4; T5.
```

```
Tactic Notation "exists" constr(T1) constr(T2) constr(T3) constr(T4)
constr(T5) constr(T6) :=
T1; T2; T3; T4; T5; T6.
```

为兼容 Coq 语法，还提供了 T1, ..., TN。

```
Tactic Notation "exists" constr(T1) "," constr(T2) :=
T1 T2.
```

```
Tactic Notation "exists" constr(T1) "," constr(T2) "," constr(T3) :=
T1 T2 T3.
```

```
Tactic Notation "exists" constr(T1) "," constr(T2) "," constr(T3) ","
constr(T4) :=
T1 T2 T3 T4.
```

```
Tactic Notation "exists" constr(T1) "," constr(T2) "," constr(T3) ","
constr(T4) ","
constr(T5) :=
T1 T2 T3 T4 T5.
```

```
Tactic Notation "exists" constr(T1) "," constr(T2) "," constr(T3) ","
constr(T4) ","
constr(T5) "," constr(T6) :=
T1 T2 T3 T4 T5 T6.
```

(* 策略 exists__ N 是 __ ... __ 的缩写
其中 N 为双下划线。该策略等价于
调用 exists__ N，其中 N 的值通过
统计目标开头处语法上存在的存在量词数量获得。
其行为与 __ 在目标为
仅在展开后才产生存在量词的定义的情况下有所不同。*)

```
Tactic Notation "exists__" constr(N) :=
let rec aux N :=
match N with
| 0 => idtac
| S ?N' => esplit; aux N'
end in
let N := number_to_nat N in aux N.
```

(* --TODO: 已弃用 *)

```
Tactic Notation "exists__" :=
let N := get_goal_existential_arity in
exists__ N.
```

(* --TODO: 似乎无法工作 *)

```
Tactic Notation "exists" :=
exists__.
```

(* --TODO: exists_all 是 exists__ 的新语法 *)

```
Tactic Notation "exists all" := exists .
```

## 假设中的存在量词和合取

unpack 或 unpack H 会析构所有或单个假设中的合取和存在量词。

```
Ltac unpack_core :=
  repeat match goal with
  | H: _ /\ _ => destruct H
  | H: (varname: _) /\ _ =>
    (* kludge to preserve the name of the quantified variable *)
    let name := fresh varname in
    destruct H as [name ?]
  end.
```

```
Ltac unpack_hypothesis H :=
  try match type of H with
  | _ =>
    let h1 := fresh "TEMP" in
    let h2 := fresh "TEMP" in
    destruct H as [h1 h2];
    unpack_hypothesis h1;
    unpack_hypothesis h2
  | (varname: _) , _ =>
    (* kludge to preserve the name of the quantified variable *)
    let name := fresh varname in
    let body := fresh "TEMP" in
    destruct H as [name body];
    unpack_hypothesis body
  end.
```

```
Tactic Notation "unpack" :=
  unpack_core.
Tactic Notation "unpack" constr(H) :=
  unpack_hypothesis H.
```

## 用于证明类型类实例的策略

typeclass 是一种专门用于查找类型类实例的自动化策略。

```
Tactic Notation "typeclass" :=
  let go _ := eauto with typeclass_instances in
  solve [ go tt | constructor; go tt ].
```

solve_typeclass 是 typeclass 的更简单版本，用于在 hint 策略中解析实例

```
Tactic Notation "solve_typeclass" :=
  solve [ eauto with typeclass_instances ].
```

## 调用自动化的策略

### 用于解析兼容性的定义

```
Tactic Notation "f_equal" :=
  f_equal.
Tactic Notation "constructor" :=
  constructor.
Tactic Notation "simple" :=
  simpl.
Tactic Notation "split" :=
  split.
Tactic Notation "right" :=
  right.
Tactic Notation "left" :=
  left.
```

### 用于向引理添加局部提示的 hint

hint E 将 E 添加为假设，以便自动化可以使用它。可用语法 hint E1,..,EN

```
Tactic Notation "hint" constr(E) :=
  let H := fresh "Hint" in lets H: E.
Tactic Notation "hint" constr(E1) "," constr(E2) :=
  hint E1; hint E2.
Tactic Notation "hint" constr(E1) "," constr(E2) "," constr(E3) :=
  hint E1; hint E2; hint (E3).
Tactic Notation "hint" constr(E1) "," constr(E2) "," constr(E3) "," constr(E4) :=
  hint E1; hint E2; hint (E3); hint (E4) .
```

### jauto，一种新的自动化策略

jauto 在处理 intuition eauto 方面更出色，因为它可以从上下文中打开存在量词。同时，jauto 可能比 intuition eauto 更快，因为它不会析构上下文中的析取。jauto 的策略可总结如下：

- 打开上下文中的所有存在量词和合取
- 对目标中的存在量词和合取调用 esplit 和 split
- 调用 eauto。

```
Tactic Notation "jauto" :=
  try solve [ jauto_set; eauto ].
Tactic Notation "jauto_fast" :=
  try solve [ auto | eauto | jauto ].
```

iauto 是 intuition eauto 的简写

```
Tactic Notation "iauto" := try solve [intuition eauto].
```

### 自动化策略的定义

以下两种策略定义了“轻量自动化”和“强自动化”的默认行为。这些策略可随时使用 Ltac ... := ... 语法重新定义。

auto_tilde 是每次在策略后使用符号 ~ 时会被调用的策略。

```
Ltac auto_tilde_default := auto.
```

```
Ltac auto_tilde := auto_tilde_default.
```

auto_star 是每次在策略后使用符号 * 时会被调用的策略。

(* SF 的特殊版本 *)

```
Ltac auto_star_default := try solve [ jauto ].
```

```
Ltac auto_star := auto_star_default.
```

autos~ 是策略 auto_tilde 的记法。其后可跟随 auto 在求解目标时可使用的引理（或证明项）。autos 是 autos~ 的别名。

```
Tactic Notation "autos" := auto_tilde.
```

```
Tactic Notation "autos" "~" := auto_tilde.
```

```
Tactic Notation "autos" "~" constr(E1) := lets: E1; auto_tilde.
```

```
Tactic Notation "autos" "~" constr(E1) constr(E2) := lets: E1; lets: E2; auto_tilde.
```

```
Tactic Notation "autos" "~" constr(E1) constr(E2) constr(E3) := lets: E1; lets: E2; lets: E3; auto_tilde.
```

autos* 是策略 auto_star 的记法。其后可跟随 auto 在求解目标时可使用的引理（或证明项）。

```
Tactic Notation "autos" "*" := auto_star.
```

```
Tactic Notation "autos" "*" constr(E1) := lets: E1; auto_star.
```

```
Tactic Notation "autos" "*" constr(E1) constr(E2) := lets: E1; lets: E2; auto_star.
```

```
Tactic Notation "autos" "*" constr(E1) constr(E2) constr(E3) := lets: E1; lets: E2; lets: E3; auto_star.
```

auto_false 是 auto 的一个版本，能够发现一些矛盾。对 -:| 形式的目标有临时性支持，会先调用 split。auto_false~ 和 auto_false* 也可用。

```
Ltac auto_false_base cont :=
  intros_all; try match goal with __ _ split end;
  solve [ cont tt | intros_all; false; cont tt ] .
```

```
Tactic Notation "auto_false" :=
auto_false_base ltac:(fun tt auto).
Tactic Notation "auto_false" "~" :=
auto_false_base ltac:(fun tt auto_tilde).
Tactic Notation "auto_false" "*" :=
auto_false_base ltac:(fun tt auto_star).
Tactic Notation "dauto" :=
dintuition eauto.
```

### 轻量自动化的解析

任何后跟符号 ⊢ 的策略都会在其所有子目标上调用 auto_tilde。有三个例外：

- cuts 和 asserts 仅在其第一个子目标上调用 auto，
- apply⊢ 依赖 sapply 而非 apply，
- tryfalse⊢ 定义为由 auto_tilde 处理的 tryfalse。

一些内置策略未使用策略记法定义，因此无法扩展，例如 simpl 和 unfold。对于这些策略，simpl⊢ 之类的记法将不可用。

```
Tactic Notation "equates" "~" constr(E) :=
equates E; auto_tilde.
```

```
Tactic Notation "equates" "~" constr(n1) constr(n2) :=
equates n1 n2; auto_tilde.
```

```
Tactic Notation "equates" "~" constr(n1) constr(n2) constr(n3) :=
equates n1 n2 n3; auto_tilde.
```

```
Tactic Notation "equates" "~" constr(n1) constr(n2) constr(n3) constr(n4) :=
equates n1 n2 n3 n4; auto_tilde.
```

```
Tactic Notation "applys_eq" "~" constr(H) constr(E) :=
applies_eq H E; auto_tilde.
```

```
Tactic Notation "applys_eq" "~" constr(H) constr(n1) constr(n2) :=
applies_eq H n1 n2; auto_tilde.
```

```
Tactic Notation "applys_eq" "~" constr(H) constr(n1) constr(n2) constr(n3) :=
applies_eq H n1 n2 n3; auto_tilde.
```

```
Tactic Notation "applys_eq" "~" constr(H) constr(n1) constr(n2) constr(n3) constr(n4) :=
applies_eq H n1 n2 n3 n4; auto_tilde.
```

```
Tactic Notation "apply" "~" constr(H) :=
applies H; auto_tilde.
```

```
Tactic Notation "destruct" "~" constr(H) :=
destruct H; auto_tilde.
```

```
Tactic Notation "destruct" "~" constr(H) "as" simple_intropattern(I) :=
```




destruct H as I; auto_tilde.

Tactic Notation "f_equal" "-" :=
  f_equal; auto_tilde.

Tactic Notation "induction" "-" constr(H) :=
  induction H; auto_tilde.

Tactic Notation "inversion" "-" constr(H) :=
  inversion H; auto_tilde.

Tactic Notation "split" "-" :=
  split; auto_tilde.

Tactic Notation "subst" "-" :=
  subst; auto_tilde.

Tactic Notation "right" "-" :=
  right; auto_tilde.

Tactic Notation "left" "-" :=
  left; auto_tilde.

Tactic Notation "constructor" "-" :=
  constructor; auto_tilde.

Tactic Notation "constructors" "-" :=
  constructors; auto_tilde.

Tactic Notation "false" "-" :=
  false; auto_tilde.

Tactic Notation "false" "-" constr(E) :=
  false then E ltac:(fun _ => auto_tilde).

Tactic Notation "false" "-" constr(E0) constr(E1) :=
  false E0 E1.

Tactic Notation "false" "-" constr(E0) constr(E1) constr(E2) :=
  false E0 E1 E2.

Tactic Notation "false" "-" constr(E0) constr(E1) constr(E2)
  constr(E3) :=
  false E0 E1 E2 E3.

Tactic Notation "false" "-" constr(E0) constr(E1) constr(E2)
  constr(E3) constr(E4) :=
  false E0 E1 E2 E3 E4.

Tactic Notation "tryfalse" "-" :=
  try solve [ false-].

Tactic Notation "asserts" "-" simple_intropattern(H) ":" constr(E) :=
  asserts H: E; [ auto_tilde | idtac ].

Tactic Notation "asserts" "-" ":" constr(E) :=
  let H := fresh "H" in asserts:H: E.

Tactic Notation "cuts" "-" simple_intropattern(H) ":" constr(E) :=
  cuts H: E; [ auto_tilde | idtac ].

Tactic Notation "cuts" "-" ":" constr(E) :=
  cuts: E; [ auto_tilde | idtac ].

Tactic Notation "lets" "-" simple_intropattern(I) ":" constr(E) :=
  lets I: E; auto_tilde.

Tactic Notation "lets" "-" simple_intropattern(I) ":" constr(E0)
  constr(A1) :=
  lets I: E0 A1; auto_tilde.

Tactic Notation "lets" "-" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) :=
  lets I: E0 A1 A2; auto_tilde.

Tactic Notation "lets" "~" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) constr(A3) :=
  lets I: E0 A1 A2 A3; auto_tilde.

Tactic Notation "lets" "~" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) :=
  lets I: E0 A1 A2 A3 A4; auto_tilde.

Tactic Notation "lets" "~" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
  lets I: E0 A1 A2 A3 A4 A5; auto_tilde.

Tactic Notation "lets" "" ":" constr(E) :=
  lets E; auto_tilde.

Tactic Notation "lets" "" ":" constr(E0)
  constr(A1) :=
  lets E0 A1; auto_tilde.

Tactic Notation "lets" "" ":" constr(E0)
  constr(A1) constr(A2) :=
  lets E0 A1 A2; auto_tilde.

Tactic Notation "lets" "" ":" constr(E0)
  constr(A1) constr(A2) constr(A3) :=
  lets E0 A1 A2 A3; auto_tilde.

Tactic Notation "lets" "" ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) :=
  lets E0 A1 A2 A3 A4; auto_tilde.

Tactic Notation "lets" "" ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
  lets E0 A1 A2 A3 A4 A5; auto_tilde.

Tactic Notation "forwards" "~" simple_intropattern(I) ":" constr(E) :=
  forwards I: E; auto_tilde.

Tactic Notation "forwards" "~" simple_intropattern(I) ":" constr(E0)
  constr(A1) :=
  forwards I: E0 A1; auto_tilde.

Tactic Notation "forwards" "~" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) :=
  forwards I: E0 A1 A2; auto_tilde.

Tactic Notation "forwards" "~" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) constr(A3) :=
  forwards I: E0 A1 A2 A3; auto_tilde.

Tactic Notation "forwards" "~" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) :=
  forwards I: E0 A1 A2 A3 A4; auto_tilde.

Tactic Notation "forwards" "~" simple_intropattern(I) ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
  forwards I: E0 A1 A2 A3 A4 A5; auto_tilde.

Tactic Notation "forwards" "" ":" constr(E) :=
  forwards: E; auto_tilde.

Tactic Notation "forwards" "~" ":" constr(E0)
  constr(A1) :=
  forwards: E0 A1; auto_tilde.

Tactic Notation "forwards" "~" ":" constr(E0)
  constr(A1) constr(A2) :=
  forwards: E0 A1 A2; auto_tilde.

Tactic Notation "forwards" "~" ":" constr(E0)
  constr(A1) constr(A2) constr(A3) :=
  forwards: E0 A1 A2 A3; auto_tilde.

Tactic Notation "forwards" "~" ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) :=
  forwards: E0 A1 A2 A3 A4; auto_tilde.

Tactic Notation "forwards" "~" ":" constr(E0)
  constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
  forwards: E0 A1 A2 A3 A4 A5; auto_tilde.

Tactic Notation "applies" "~" constr(H) :=
  apply H; auto_tilde. (*todo?*)

Tactic Notation "applies" "~" constr(E0) constr(A1) :=
  applies E0 A1; auto_tilde.

Tactic Notation "applies" "~" constr(E0) constr(A1) :=
  applies E0 A1; auto_tilde.

Tactic Notation "applies" "~" constr(E0) constr(A1) constr(A2) :=
  applies E0 A1 A2; auto_tilde.

Tactic Notation "applies" "~" constr(E0) constr(A1) constr(A2)
  constr(A3) :=
  applies E0 A1 A2 A3; auto_tilde.

Tactic Notation "applies" "~" constr(E0) constr(A1) constr(A2)
  constr(A3) constr(A4) :=
  applies E0 A1 A2 A3 A4; auto_tilde.

Tactic Notation "applies" "~" constr(E0) constr(A1) constr(A2)
  constr(A3) constr(A4) constr(A5) :=
  applies E0 A1 A2 A3 A4 A5; auto_tilde.

Tactic Notation "specializes" "~" hyp(H) :=
  specializes H; auto_tilde.

Tactic Notation "specializes" "~" hyp(H) constr(A1) :=
  specializes H A1; auto_tilde.

Tactic Notation "specializes" hyp(H) constr(A1) constr(A2) :=
  specializes H A1 A2; auto_tilde.

Tactic Notation "specializes" hyp(H) constr(A1) constr(A2) constr(A3) :=
  specializes H A1 A2 A3; auto_tilde.

Tactic Notation "specializes" hyp(H) constr(A1) constr(A2) constr(A3)
  constr(A4) :=
  specializes H A1 A2 A3 A4; auto_tilde.

Tactic Notation "specializes" hyp(H) constr(A1) constr(A2) constr(A3)
  constr(A4) constr(A5) :=
  specializes H A1 A2 A3 A4 A5; auto_tilde.

Tactic Notation "fapply" "->" constr(E) :=
  fapply E; auto_tilde.

Tactic Notation "apply" "->" constr(E) :=
  apply E; auto_tilde.

Tactic Notation "logic" "" constr(E) :=
  logic_base E ltac:(fun _ => auto_tilde).

Tactic Notation "intros_all" "" :=
  intros_all; auto_tilde.

Tactic Notation "unfolds" "" :=
  unfolds; auto_tilde.

Tactic Notation "unfolds" "->" constr(F1) :=
  unfolds F1; auto_tilde.

Tactic Notation "unfolds" "->" constr(F1) "," constr(F2) :=
  unfolds F1, F2; auto_tilde.

Tactic Notation "unfolds" "->" constr(F1) "," constr(F2) ","
  constr(F3) :=
  unfolds F1, F2, F3; auto_tilde.

Tactic Notation "unfolds" "->" constr(F1) "," constr(F2) ","
  constr(F3) ","
  constr(F4) :=
  unfolds F1, F2, F3, F4; auto_tilde.

Tactic Notation "simple" "->" :=
  simpl; auto_tilde.

Tactic Notation "simple" "->" "in" hyp(H) :=
  simpl in H; auto_tilde.

Tactic Notation "simpls" "" :=
  simpls; auto_tilde.

Tactic Notation "hnfs" "" :=
  hnfs; auto_tilde.

Tactic Notation "hnfs" "->" "in" hyp(H) :=
  hnf in H; auto_tilde.

Tactic Notation "substs" "->" :=
  substs; auto_tilde.

Tactic Notation "intro_hyp" "" hyp(H) :=
  subst_hyp H; auto_tilde.

Tactic Notation "intro_subst" "" :=
  intro_subst; auto_tilde.

Tactic Notation "subst_eq" "" constr(E) :=
  subst_eq E; auto_tilde.

Tactic Notation "rewrite" "" constr(E) :=
  rewrite E; auto_tilde.

Tactic Notation "rewrite" "" "<-" constr(E) :=
  rewrite <- E; auto_tilde.

Tactic Notation "rewrite" "" constr(E) "in" hyp(H) :=
  rewrite E in H; auto_tilde.

Tactic Notation "rewrite" "" "<-" constr(E) "in" hyp(H) :=
  rewrite <- E in H; auto_tilde.

Tactic Notation "rewrites" "-->" constr(E) :=
  rewrites E; auto_tilde.

Tactic Notation "rewrites" "-->" constr(E) "in" hyp(H) :=
  rewrites E in H; auto_tilde.

Tactic Notation "rewrites" "-->" constr(E) "in" "*" :=
  rewrites E in *; auto_tilde.

Tactic Notation "rewrites" "-->" "<--" constr(E) :=
  rewrites <-- E; auto_tilde.

Tactic Notation "rewrites" "-->" "<--" constr(E) "in" hyp(H) :=
  rewrites <-- E in H; auto_tilde.

Tactic Notation "rewrites" "-->" "<--" constr(E) "in" "*" :=
  rewrites <-- E in *; auto_tilde.

Tactic Notation "rewrite_all" "-->" constr(E) :=
  rewrite_all E; auto_tilde.

Tactic Notation "rewrite_all" "-->" "<--" constr(E) :=
  rewrite_all <-- E; auto_tilde.

Tactic Notation "rewrite_all" "-->" constr(E) "in" ident(H) :=
  rewrite_all E in H; auto_tilde.

Tactic Notation "rewrite_all" "-->" "<--" constr(E) "in" ident(H) :=
  rewrite_all <-- E in H; auto_tilde.

Tactic Notation "rewrite_all" "-->" constr(E) "in" "*" :=
  rewrite_all E in *; auto_tilde.

Tactic Notation "rewrite_all" "-->" "<--" constr(E) "in" "*" :=
  rewrite_all <-- E in *; auto_tilde.

Tactic Notation "asserts_rewrite" "-->" constr(E) :=
  asserts_rewrite E; auto_tilde.

Tactic Notation "asserts_rewrite" "-->" "<--" constr(E) :=
  asserts_rewrite <-- E; auto_tilde.

Tactic Notation "asserts_rewrite" "-->" constr(E) "in" hyp(H) :=
  asserts_rewrite E in H; auto_tilde.

Tactic Notation "asserts_rewrite" "-->" "<--" constr(E) "in" hyp(H) :=
  asserts_rewrite <-- E in H; auto_tilde.

Tactic Notation "asserts_rewrite" "-->" constr(E) "in" "*" :=
  asserts_rewrite E in *; auto_tilde.

Tactic Notation "asserts_rewrite" "-->" "<--" constr(E) "in" "*" :=
  asserts_rewrite <-- E in *; auto_tilde.

Tactic Notation "cuts_rewrite" "-->" constr(E) :=
  cuts_rewrite E; auto_tilde.

Tactic Notation "cuts_rewrite" "-->" "<--" constr(E) :=
  cuts_rewrite <-- E; auto_tilde.

Tactic Notation "cuts_rewrite" "-->" constr(E) "in" hyp(H) :=
  cuts_rewrite E in H; auto_tilde.

Tactic Notation "cuts_rewrite" "-->" "<--" constr(E) "in" hyp(H) :=
  cuts_rewrite <-- E in H; auto_tilde.

Tactic Notation "erewrite" "-->" constr(E) :=
  erewrite E; auto_tilde.

Tactic Notation "fequal" "-->" :=
  fequal; auto_tilde.

Tactic Notation "fequals" "-->" :=
  fequals; auto_tilde.

Tactic Notation "pi_rewrite" "-->" constr(E) :=
  pi_rewrite E; auto_tilde.

Tactic Notation "pi_rewrite" "-->" constr(E) "in" hyp(H) :=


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





forwards: E0 A1 A2 A3; auto_star.

Tactic Notation "forwards" "**" ":" constr(E0)
constr(A1) constr(A2) constr(A3) constr(A4) :=
forwards: E0 A1 A2 A3 A4; auto_star.

Tactic Notation "forwards" "**" ":" constr(E0)
constr(A1) constr(A2) constr(A3) constr(A4) constr(A5) :=
forwards: E0 A1 A2 A3 A4 A5; auto_star.

Tactic Notation "applys" "**" constr(H) :=
applys H; auto_star. (*todo*)

Tactic Notation "applys" "**" constr(E0) constr(A1) :=
applys E0 A1; auto_star.

Tactic Notation "applys" "**" constr(E0) constr(A1) :=
applys E0 A1; auto_star.

Tactic Notation "applys" "**" constr(E0) constr(A1) constr(A2) :=
applys E0 A1 A2; auto_star.

Tactic Notation "applys" "**" constr(E0) constr(A1) constr(A2)
constr(A3) :=
applys E0 A1 A2 A3; auto_star.

Tactic Notation "applys" "**" constr(E0) constr(A1) constr(A2)
constr(A3) constr(A4) :=
applys E0 A1 A2 A3 A4; auto_star.

Tactic Notation "applys" "**" constr(E0) constr(A1) constr(A2)
constr(A3) constr(A4) constr(A5) :=
applys E0 A1 A2 A3 A4 A5; auto_star.

Tactic Notation "specializes" "**" hyp(H) :=
specializes H; auto_star.

Tactic Notation "specializes" "**" hyp(H) constr(A1) :=
specializes H A1; auto_star.

Tactic Notation "specializes" hyp(H) constr(A1) constr(A2) :=
specializes H A1 A2; auto_star.

Tactic Notation "specializes" hyp(H) constr(A1) constr(A2) constr(A3)
:=
specializes H A1 A2 A3; auto_star.

Tactic Notation "specializes" hyp(H) constr(A1) constr(A2) constr(A3)
constr(A4) :=
specializes H A1 A2 A3 A4; auto_star.

Tactic Notation "specializes" hyp(H) constr(A1) constr(A2) constr(A3)
constr(A4) constr(A5) :=
specializes H A1 A2 A3 A4 A5; auto_star.

Tactic Notation "fapply" "**" constr(E) :=
fapply E; auto_star.

Tactic Notation "sapply" "**" constr(E) :=
sapply E; auto_star.

Tactic Notation "logic" constr(E) :=
logic_base E ltac:(fun _ auto_star).

## LibTactics: 一组实用的通用战术

```
```
Tactic Notation "intros_all" "*" :=
  intros_all; auto_star.
Tactic Notation "unfolds" "*" :=
  unfolds; auto_star.
Tactic Notation "unfolds" "*" constr(F1) :=
  unfolds F1; auto_star.
Tactic Notation "unfolds" "*" constr(F1) "," constr(F2) :=
  unfolds F1, F2; auto_star.
Tactic Notation "unfolds" "*" constr(F1) "," constr(F2) ","
  constr(F3) :=
  unfolds F1, F2, F3; auto_star.
Tactic Notation "unfolds" "*" constr(F1) "," constr(F2) ","
  constr(F3) "," constr(F4) :=
  unfolds F1, F2, F3, F4; auto_star.
Tactic Notation "simple" "*" :=
  simpl; auto_star.
Tactic Notation "simple" "*" "in" hyp(H) :=
  simpl in H; auto_star.
Tactic Notation "simpls" "*" :=
  simpls; auto_star.
Tactic Notation "hnfs" "*" :=
  hnfs; auto_star.
Tactic Notation "hnfs" "*" "in" hyp(H) :=
  hnf in H; auto_star.
Tactic Notation "substs" "*" :=
  substs; auto_star.
Tactic Notation "intro_hyp" "*" hyp(H) :=
  subst_hyp H; auto_star.
Tactic Notation "intro_subst" "*" :=
  intro_subset; auto_star.
Tactic Notation "subst_eq" "*" constr(E) :=
  subst_eq E; auto_star.
Tactic Notation "rewrite" "*" constr(E) :=
  rewrite E; auto_star.
Tactic Notation "rewrite" "*" "<-" constr(E) :=
  rewrite <- E; auto_star.
Tactic Notation "rewrite" "*" constr(E) "in" hyp(H) :=
  rewrite E in H; auto_star.
Tactic Notation "rewrite" "*" "<-" constr(E) "in" hyp(H) :=
  rewrite <- E in H; auto_star.
Tactic Notation "rewrites" "*" constr(E) :=
  rewrites E; auto_star.
Tactic Notation "rewrites" "*" constr(E) "in" hyp(H) :=
  rewrites E in H; auto_star.
Tactic Notation "rewrites" "*" constr(E) "in" "*" :=
  rewrites E in *; auto_star.
Tactic Notation "rewrites" "*" "<-" constr(E) :=
  rewrites <- E; auto_star.
Tactic Notation "rewrites" "*" "<-" constr(E) "in" hyp(H) :=
  rewrites <- E in H; auto_star.
```

```
Tactic Notation "rewrite" "**" "<-" constr(E) "in" "**" :=
  rewrite <- E in *; auto_star.
Tactic Notation "rewrite_all" "**" constr(E) :=
  rewrite_all E; auto_star.
Tactic Notation "rewrite_all" "**" "<-" constr(E) :=
  rewrite_all <- E; auto_star.
Tactic Notation "rewrite_all" "**" constr(E) "in" ident(H) :=
  rewrite_all E in H; auto_star.
Tactic Notation "rewrite_all" "**" "<-" constr(E) "in" ident(H) :=
  rewrite_all <- E in H; auto_star.
Tactic Notation "rewrite_all" "**" constr(E) "in" "**" :=
  rewrite_all E in *; auto_star.
Tactic Notation "rewrite_all" "**" "<-" constr(E) "in" "**" :=
  rewrite_all <- E in *; auto_star.

Tactic Notation "asserts_rewrite" "**" constr(E) :=
  asserts_rewrite E; auto_star.
Tactic Notation "asserts_rewrite" "**" "<-" constr(E) :=
  asserts_rewrite <- E; auto_star.
Tactic Notation "asserts_rewrite" "**" constr(E) "in" hyp(H) :=
  asserts_rewrite E; auto_star.
Tactic Notation "asserts_rewrite" "**" "<-" constr(E) "in" hyp(H) :=
  asserts_rewrite <- E; auto_star.
Tactic Notation "asserts_rewrite" "**" constr(E) "in" "**" :=
  asserts_rewrite E in *; auto_tilde.
Tactic Notation "asserts_rewrite" "**" "<-" constr(E) "in" "**" :=
  asserts_rewrite <- E in *; auto_tilde.

Tactic Notation "cuts_rewrite" "**" constr(E) :=
  cuts_rewrite E; auto_star.
Tactic Notation "cuts_rewrite" "**" "<-" constr(E) :=
  cuts_rewrite <- E; auto_star.
Tactic Notation "cuts_rewrite" "**" constr(E) "in" hyp(H) :=
  cuts_rewrite E in H; auto_star.
Tactic Notation "cuts_rewrite" "**" "<-" constr(E) "in" hyp(H) :=
  cuts_rewrite <- E in H; auto_star.

Tactic Notation "erewrite" "**" constr(E) :=
  erewrite E; auto_star.

Tactic Notation "fequal" "**" :=
  fequal; auto_star.
Tactic Notation "fequals" "**" :=
  fequals; auto_star.

Tactic Notation "pi_rewrite" "**" constr(E) :=
  pi_rewrite E; auto_star.
Tactic Notation "pi_rewrite" "**" constr(E) "in" hyp(H) :=
  pi_rewrite E in H; auto_star.

Tactic Notation "invert" "**" hyp(H) :=
  invert H; auto_star.
Tactic Notation "inverts" "**" hyp(H) :=
  inverts H; auto_star.
Tactic Notation "inverts" "**" hyp(E) "as" :=
  inverts E as; auto_star.
Tactic Notation "injects" "**" hyp(H) :=
  injects H; auto_star.
```

```
Tactic Notation "inversions" "**" hyp(H) :=
  inversions H; auto_star.
Tactic Notation "cases" "**" constr(E) "as" ident(H) :=
  cases E as H; auto_star.
Tactic Notation "cases" "**" constr(E) :=
  cases E; auto_star.
Tactic Notation "case_if" "**" :=
  case_if; auto_star.
Tactic Notation "case_ifs" "**" :=
  case_ifs; auto_star.
Tactic Notation "case_if" "**" "in" hyp(H) :=
  case_if in H; auto_star.
Tactic Notation "cases_if" "**" :=
  cases_if; auto_star.
Tactic Notation "cases_if" "**" "in" hyp(H) :=
  cases_if in H; auto_star.
Tactic Notation "destruct_if" "**" :=
  destruct_if; auto_star.
Tactic Notation "destruct_if" "**" "in" hyp(H) :=
  destruct_if in H; auto_star.
Tactic Notation "destruct_head_match" "**" :=
  destruct_head_match; auto_star.
```

```
Tactic Notation "cases'" "**" constr(E) "as" ident(H) :=
  cases' E as H; auto_star.
Tactic Notation "cases'" "**" constr(E) :=
  cases' E; auto_star.
Tactic Notation "cases_if'" "**" "as" ident(H) :=
  cases_if' as H; auto_star.
Tactic Notation "cases_if'" "**" :=
  cases_if'; auto_star.
```

```
Tactic Notation "decides_equality" "**" :=
  decides_equality; auto_star.
```

```
Tactic Notation "iff" "**" :=
  iff; auto_star.
Tactic Notation "iff" "**" simple_intropattern(I) :=
  iff I; auto_star.
```

```
Tactic Notation "splits" "**" :=
  splits; auto_star.
Tactic Notation "splits" "**" constr(N) :=
  splits N; auto_star.
```

```
Tactic Notation "destructs" "**" constr(T) :=
  destructs T; auto_star.
Tactic Notation "destructs" "**" constr(N) constr(T) :=
  destructs N T; auto_star.
```

```
Tactic Notation "branch" "**" constr(N) :=
  branch N; auto_star.
Tactic Notation "branch" "**" constr(K) "of" constr(N) :=
  branch K of N; auto_star.
```

```
Tactic Notation "branches" "**" constr(T) :=
  branches T; auto_star.
Tactic Notation "branches" "**" constr(N) constr(T) :=
  branches N T; auto_star.
```

Tactic Notation "exists" "*" :=
  exists; auto_star.
Tactic Notation "exists" "__" "*" :=
  exists__; auto_star.
Tactic Notation "exists" "*" constr (T1) :=
  exists T1; auto_star.
Tactic Notation "exists" "*" constr (T1) constr (T2) :=
  exists T1 T2; auto_star.
Tactic Notation "exists" "*" constr (T1) constr (T2) constr (T3) :=
  exists T1 T2 T3; auto_star.
Tactic Notation "exists" "*" constr (T1) constr (T2) constr (T3)
  constr (T4) :=
  exists T1 T2 T3 T4; auto_star.
Tactic Notation "exists" "*" constr (T1) constr (T2) constr (T3)
  constr (T4)
  constr (T5) :=
  exists T1 T2 T3 T4 T5; auto_star.
Tactic Notation "exists" "*" constr (T1) constr (T2) constr (T3)
  constr (T4)
  constr (T5) constr (T6) :=
  exists T1 T2 T3 T4 T5 T6; auto_star.
Tactic Notation "exists" "*" constr (T1) "," constr (T2) :=
  exists T1, T2; auto_star.
Tactic Notation "exists" "*" constr (T1) "," constr (T2) "," constr (T3)
  :=
  exists T1, T2, T3; auto_star.
Tactic Notation "exists" "*" constr (T1) "," constr (T2) "," constr (T3)
  "," constr (T4) :=
  exists T1, T2, T3, T4; auto_star.
Tactic Notation "exists" "*" constr (T1) "," constr (T2) "," constr (T3)
  "," constr (T4) "," constr (T5) :=
  exists T1, T2, T3, T4, T5; auto_star.
Tactic Notation "exists" "*" constr (T1) "," constr (T2) "," constr (T3)
  "," constr (T4) "," constr (T5) "," constr (T6) :=
  exists T1, T2, T3, T4, T5, T6; auto_star.

## 整理证明上下文的战术





## 隐藏假设

```
(* Implementation *)

Definition ltsac_something (P:Type) (e:P) := e.

Notation "'Something'" :=
  (@ltsac_something _ _).

Lemma ltsac_something_eq : (e:Type),
  e = (@ltsac_something _ e).
Proof using. auto. Qed.

Lemma ltsac_something_hide : (e:Type),
  e -> (@ltsac_something _ e).
Proof using. auto. Qed.

Lemma ltsac_something_show : (e:Type),
  (@ltsac_something _ e) -> e.
Proof using. auto. Qed.
```

hide_def x 和 show_def x 可用于隐藏/显示定义 x 的主体。

```
Tactic Notation "hide_def" hyp(x) :=
  let x' := constr:(x) in
  let T := eval unfold x in x' in
  change T with (@ltsac_something _ T) in x.

Tactic Notation "show_def" hyp(x) :=
  let x' := constr:(x) in
  let U := eval unfold x in x' in
  change U with @ltsac_something _ ?T
```

show_def 在目标中展开 Something。

```
Tactic Notation "show_def" :=
  unfold ltsac_something.

Tactic Notation "show_def" "in" hyp(H) :=
  unfold ltsac_something in H.

Tactic Notation "show_def" "in" "*" :=
  unfold ltsac_something in *.
```

hide_defs 和 show_defs 适用于所有定义。

```
Tactic Notation "hide_defs" :=
  repeat match goal with H := ? _ _
  | @ltsac_something _ _ fail 1
  | _ change T with (@ltsac_something _ T) in H
  end.

Tactic Notation "show_defs" :=
  repeat match goal with H := (@ltsac_something _ ?T) _
  change (@ltsac_something _ T) with T in H end.
```

hide_hyp H 将 H 的类型替换为记号 Something，show_hyp H 揭示假设的类型。请注意，假设 H 仍可转换为 H 的实际类型。

```coq
Tactic Notation "show_hyp" hyp(H) :=
  apply ltsac_something_show in H.
```

```coq
Tactic Notation "hide_hyp" hyp(H) :=
  apply ltsac_something_hide in H.
```

hide_hyps 和 show_hyps 可用于隐藏/显示所有类型为 Prop 的假设。

```coq
Tactic Notation "show_hyps" :=
  repeat match goal with
  H : @ltsac_something _ _ _ show_hyp H end.
```

```coq
Tactic Notation "hide_hyps" :=
  repeat match goal with H: ?T _
  | Prop =>
  match T with
  | @ltsac_something _ _ fail 2
  | _ hide_hyp H
  end
  | _ fail 1
  end
  end.
```

hide H 和 show H 会自动在 hide_hyp 或 hide_def 之间选择，并在 show_hyp 或 show_def 之间选择。同样，hide_all 和 show_all 适用于所有。

```coq
Tactic Notation "hide" hyp(H) :=
  first [hide_def H | hide_hyp H].
```

```coq
Tactic Notation "show" hyp(H) :=
  first [show_def H | show_hyp H].
```

```coq
Tactic Notation "hide_all" :=
  hide_hyps; hide_defs.
```

```coq
Tactic Notation "show_all" :=
  unfold ltsac_something in *.
```

hide_term E 可用于从目标中隐藏一个项。show_term 或 show_term E 可用于揭示它。hide_term E in H 可用于指定一个假设。

```coq
Tactic Notation "hide_term" constr(E) :=
  change E with (@ltsac_something _ E).
```

```coq
Tactic Notation "show_term" constr(E) :=
  change (@ltsac_something _ E) with E.
```

```coq
Tactic Notation "show_term" :=
  unfold ltsac_something.
```

```coq
Tactic Notation "hide_term" constr(E) "in" hyp(H) :=
  change E with (@ltsac_something _ E) in H.
```

```coq
Tactic Notation "show_term" constr(E) "in" hyp(H) :=
  change (@ltsac_something _ E) with E in H.
```

```coq
Tactic Notation "show_term" "in" hyp(H) :=
  unfold ltsac_something in H.
```

show_unfold R 展开 R 的定义并揭示 R 的隐藏定义。——todo:test, and implement using unfold simply

```
(* --TODO: change "unfolds" *)
```

```
Tactic Notation "show_unfold" constr(R1) :=
unfold R1; show_def.
```

```
Tactic Notation "show_unfold" constr(R1) "," constr(R2) :=
unfold R1, R2; show_def.
```

## 排序假设

sort 通过将上下文中的所有命题（类型为 Prop 的假设）移动到上下文底部来整理假设。

```
Ltac sort_tactic :=
  try match goal with H: ?T _
    match type of T with Prop => generalizes H; (try sort_tactic); intro
    end end.
```

```
Tactic Notation "sort" :=
  sort_tactic.
```

## 清除假设

clears X1 .. XN 是 clear 的一种变体，它清除变量 X1..XN 以及所有依赖于它们的假设。与 clear 不同，它永远不会失败。

```
Tactic Notation "clears" ident(X1) :=
  let rec doit _ :=
    match goal with
    | H:context[X1] _ => clear H; try (doit tt)
    | _ => clear X1
    end in doit tt.
```

```
Tactic Notation "clears" ident(X1) ident(X2) :=
  clears X1; clears X2.
```

```
Tactic Notation "clears" ident(X1) ident(X2) ident(X3) :=
  clears X1; clears X2; clears X3.
```

```
Tactic Notation "clears" ident(X1) ident(X2) ident(X3) ident(X4) :=
  clears X1; clears X2; clears X3; clears X4.
```

```
Tactic Notation "clears" ident(X1) ident(X2) ident(X3) ident(X4) ident(X5) :=
  clears X1; clears X2; clears X3; clears X4; clears X5.
```

```
Tactic Notation "clears" ident(X1) ident(X2) ident(X3) ident(X4) ident(X5) ident(X6) :=
  clears X1; clears X2; clears X3; clears X4; clears X5; clears X6.
```

clears（不带任何参数）清除上下文中所有未使用的变量。换句话说，它会删除任何不是命题（即不是 Prop 类型）且不出现在另一个假设或目标中的变量。

```
(* --TODO: rename to clears_var ? *)
```

```
Ltac clears_tactic :=
 match goal with H: ?T _
 match type of T with
 | Prop => generalizes H; (try clears_tactic); intro
 | ?TT => clears H; (try clears_tactic)
 | ?TT => generalizes H; (try clears_tactic); intro
 end end.
```

```
Tactic Notation "clears" :=
 clears_tactic.
```

clears_all 清除上下文中所有可清除的假设。它只保留在目标中提及的假设。

```
Ltac clears_or_generalizes_all_core :=
 repeat match goal with H: _ _
 first [ clear H | generalizes H ] end.
```

```
Tactic Notation "clears_all" :=
 generalize ltac_mark;
 clears_or_generalizes_all_core;
 intro_until_mark.
```

clears_but H1 H2 .. HN 清除所有假设，除了提及的假设和无法清除的假设。

```
Ltac clears_but_core cont :=
 generalize ltac_mark;
 cont tt;
 clears_or_generalizes_all_core;
 intro_until_mark.
```

```
Tactic Notation "clears_but" :=
 clears_but_core ltac:(fun _ idtac).
```

```
Tactic Notation "clears_but" ident (H1) :=
 clears_but_core ltac:(fun _ gen H1).
```

```
Tactic Notation "clears_but" ident (H1) ident (H2) :=
 clears_but_core ltac:(fun _ gen H1 H2).
```

```
Tactic Notation "clears_but" ident (H1) ident (H2) ident (H3) :=
 clears_but_core ltac:(fun _ gen H1 H2 H3).
```

```
Tactic Notation "clears_but" ident (H1) ident (H2) ident (H3) ident (H4) :=
 clears_but_core ltac:(fun _ gen H1 H2 H3 H4).
```

```
Tactic Notation "clears_but" ident (H1) ident (H2) ident (H3) ident (H4) ident (H5) :=
 clears_but_core ltac:(fun _ gen H1 H2 H3 H4 H5).
```

```
Lemma demo_clears_all_and_clears_but :
 x y:nat, y < 2 -> x = x -> x >= 2 -> x < 3 -> True.
```

```
Proof using.
intro M1 M2 M3. dup 6.
(* clears_all clears all hypotheses. *)
clears_all. auto.
(* clears_but H clears all but H *)
clears_but M3. auto.
clears_but y. auto.
clears_but x. auto.
clears_but M2 M3. auto.
clears_but x y. auto.
Qed.
```

clears_last 清除上下文中的最后一个假设。clears_last N 清除上下文中的最后 N 个假设。

```
Tactic Notation "clears_last" :=
  match goal with H: ?T _ => clear H end.
Ltac clears_last_base N :=
  match number_to_nat N with
  | 0 => idtac
  | S ?p => clears_last; clears_last_base p
  end.
Tactic Notation "clears_last" constr(N) :=
  clears_last_base N.
```

## 开发用途的策略

## 跳过子目标

```
(* SF DOES NOT NEED an alternative implementation of the skip tactic *)
```

```
Tactic Notation "skip" :=
  admit.
```

demo 类似于 admit，但它记录了 admit 是有意为之的事实。

```
Tactic Notation "demo" :=
  skip.
```

admits H: T 将一个名为 H 类型为 T 的假设添加到当前上下文中，盲目地假设它为真。admit: T 是另一种可能的语法。请注意，H 可以是一个引入模式。

```
Tactic Notation "admits" simple_intropattern(I) ":" constr(T) :=
  asserts I: T; [ skip | ].
Tactic Notation "admits" ":" constr(T) :=
  let H := fresh "TEMP" in admits H: T.
Tactic Notation "admits" "=" ":" constr(T) :=
```





```coq
admits: T; auto_tilde.
Tactic Notation "admits" "*" ":" constr(T) :=
admits T; auto_star.
```

admit_cuts T 只是将当前目标替换为 T。

```coq
Tactic Notation "admit_cuts" constr(T) :=
cuts: T; [ skip | ].
```

admit_goal H 适用于任何目标。它只是假设当前目标为真。该假设命名为 "H"。它对于设置归纳或树归纳证明很有用。语法 admit_goal 也被接受。

```coq
Tactic Notation "admit_goal" ident(H) :=
match goal with ?G admits H: G end.
```

```coq
Tactic Notation "admit_goal" :=
let IH := fresh "IH" in admit_goal IH.
```

当 T 是等式时，可以应用 admit_rewrite T。它盲目地假设此等式为真，并在目标中重写它。

```coq
Tactic Notation "admit_rewrite" constr(T) :=
let M := fresh "TEMP" in admits M: T; rewrite M; clear M.
```

admit_rewrite T in H 与 admit_rewrite 类似，只是它在假设 H 中重写。

```coq
Tactic Notation "admit_rewrite" constr(T) "in" hyp(H) :=
let M := fresh "TEMP" in admits M: T; rewrite M in H; clear M.
```

admit_rewrites_all T 与 admit_rewrite 类似，只是它在所有地方重写（目标和所有假设）。

```coq
Tactic Notation "admit_rewrite_all" constr(T) :=
let M := fresh "TEMP" in admits M: T; rewrite_all M; clear M.
```

forwards_nounfold_admit_sides_then E ltac:(fun K ..) 类似于 forwards: E，但它将生成的术语以名称 K 提供给延续，并使用 skip 策略承认由 E 的实例化产生的任何边界条件。

```coq
Inductive ltac_goal_to_discard := ltac_goal_to_discard_intro.
```

```coq
Ltac forwards_nounfold_admit_sides_then S cont :=
let MARK := fresh "TEMP" in
generalize ltac_goal_to_discard_intro;
intro MARK;
forwards_nounfold_then S ltac:(fun K
clear MARK;
cont K);
match goal with
| MARK: ltac_goal_to_discard _ skip
| _ idtac
end.
```

```coq
( * ********************************************************************** * )
```

## 与标准库的兼容性

模块 Program 包含与当前模块冲突的定义。如果直接或间接（例如，通过 Setoid 或 ZArith）导入 Program，则需要通过顶层命令导入兼容性定义：Import LibTacticsCompatibility。

```coq
Module LibTacticsCompatibility.
  Tactic Notation "apply" "*" constr(H) :=
    apply H; auto_star.
  Tactic Notation "subst" "*" :=
    subst; auto_star.
End LibTacticsCompatibility.

Open Scope nat_scope.

(* Thu Feb 7 20:09:27 EST 2019 *)
```

## 使用策略

### Coq 策略库：温和介绍

(* 本章由 Arthur Charguéraud 编写和维护 *)

Coq 自带一组内置策略，例如 reflexivity、intros、inversion 等等。虽然可以仅使用这些策略进行证明，但通过使用一组更强大的策略，可以显著提高你的工作效率。本章描述了许多此类有用的策略，出于各种原因，它们目前尚未在 Coq 中默认提供。这些策略定义在 LibTactics.v 文件中。

```coq
Set Warnings "-notation-overridden,-parsing".

From Coq Require Import Arith.Arith.

From PLF Require Import Maps.
From PLF Require Import Imp.
From PLF Require Import Types.
From PLF Require Import Smallstep.
From PLF Require Import LibTactics.

From PLF Require Stlc.
From PLF Require Equiv.
From PLF Require Imp.
From PLF Require References.
From PLF Require Smallstep.
From PLF Require Hoare.
From PLF Require Sub.
```

注意：SSReflect 是另一个提供强大策略的包。库 "LibTactics" 与 "SSReflect" 在两个方面有所不同：

- "SSReflect" 主要用于证明数学定理，而 "LibTactics" 主要用于证明编程语言方面的定理。特别是，"LibTactics" 提供了一些在 "SSReflect" 包中没有对应物的有用策略。
- "SSReflect" 完全重新思考了策略的呈现方式，而 "LibTactics" 大多坚持 Coq 策略的传统呈现方式，仅提供一些额外的策略。出于这个原因，"LibTactics" 可能比 "SSReflect" 更容易上手。

本章是一个教程，重点介绍 "LibTactics" 库中最有用的功能。它不旨在展示 "LibTactics" 的所有功能。策略的详细规范可以在源文件 LibTactics.v 中找到。更多文档和演示可以在 http://www.chargueraud.org/softs/icl/ 上找到。

在本教程中，策略是使用 "Software Foundations" 课程核心章节中的示例来介绍的。为了说明给定策略的各种用法，我们使用一个复制给定目标的策略。更准确地说，dup 生成当前目标的两个副本，而 dup n 生成 n 个副本。

## 用于命名和执行倒置的策略

本节介绍以下策略：

- introv，用于更高效地命名假设，
- inverts，用于改进 inversion 策略。

### introv 策略

```coq
Module IntrovExamples.
Import Stlc.
Import Imp.
Import STLC.
```

introv 策略允许自动引入定理中的变量，并显式命名涉及的假设。在接下来的示例中，确定性语句中涉及的变量 c、st、st1 和 st2 无需显式命名，因为它们的名称已经在引理的语句中给出。相反，为两个假设提供名称很有用，我们分别将它们命名为 E1 和 E2。

```coq
Theorem ceval_deterministic: c st st1 st2,
  st = [ c ] st1 ->
  st = [ c ] st2 ->
  st1 = st2.
Proof.
introv E1 E2. (* was intros c st st1 st2 E1 E2 *)
Abort.
```

当没有需要命名的假设时，可以不带任何参数调用 introv。

```coq
Theorem dist_exists_or : (X:Type) (P Q : X -> Prop),
  ( x, P x Q x) -> ( x, P x) ( x, Q x).
Proof.
introv. (* was intros X P Q *)
Abort.
```

introv 策略也适用于 ∀ 和 → 交替出现的语句。

```coq
Theorem ceval_deterministic': c st st1,
  (st = [ c ] st1) ->
  st2 =
  (st = [ c ] st2) ->
  st1 = st2.
Proof.
  introv E1 E2. (* was intros c st st1 E1 st2 E2 *)
  Abort.
```

与 intros 的参数一样，introv 的参数可以是结构化模式。

```coq
Theorem exists_impl': X (P : X → Prop) (Q : Prop) (R : Prop),
  (  x, P x → Q) →
  ((∀ x, P x) → Q).
Proof.
  introv [x H2]. eauto.
  (* same as intros X P Q R H1 [x H2], which is itself short
     for intros X P Q R H1 H2. destruct H2 as [x H2]. *)
  Qed.
```

注意：即使需要展开定义才能揭示假设，introv 策略也能工作。

```coq
End IntrovExamples.
```

### inverts 策略

```coq
Module InvertsExamples.
  Import Stlc.
  Import Equiv.
  Import Imp.
  Import STLC.
```

Coq 的 inversion 策略有三个方面不尽如人意。首先，它会产生一堆等式，通常希望使用 subst 将其代换掉。其次，它为假设引入了无意义的名称。第三，调用 inversion H 不会从上下文中移除 H，尽管在大多数情况下，假设在被倒置后不再需要。inverts 策略解决了所有这三个问题。它旨在替代 inversion 策略。

下一个示例说明 inverts H 策略的行为大多与 inversion H 相似，只是它执行一些代换以消除 inversion 产生的平凡等式。

```coq
Theorem skip_left: c,
  cequiv (SKIP;; c) c.
Proof.
  introv. split; intros H.
  dup. (* duplicate the goal for comparison *)
(* was... *)
- inversion H subst. inversion H2. subst. assumption.
(* now... *)
- inverts H. inverts H2. assumption.
Abort.
```

下一个稍微有趣一点的示例。

```coq
Theorem ceval_deterministic: c st st1 st2,
  st =[ c ] st1 ->
  st =[ c ] st2 ->
  st1 = st2.
Proof.
  introv E1 E2. generalize dependent st2.
  induction E1; intros st2 E2.
  admit. (* admit. (* skip some basic cases *
  dup. (* duplicate the goal for comparison *)
  (* was: *)
  - inversion E2. subst. admit.
  (* now: *)
  - inverts E2. admit.
Abort.
```

inverts H as 策略与 inverts H 类似，只是生成的变量和假设被放置在目标中而不是上下文中。这种策略允许使用 intros 或 introv 显式命名这些新变量和假设。

```coq
Theorem ceval_deterministic': c st st1 st2,
  st =[ c ] st1 ->
  st =[ c ] st2 ->
  st1 = st2.
Proof.
  introv E1 E2. generalize dependent st2.
  (induction E1); intros st2 E2;
  inverts E2 as.
  - (* E_Skip *) reflexivity.
  - (* E_Ass *)
    (* Observe that the variable n is not automatically
       substituted because, contrary to inversion E2; subst,
       the tactic inverts E2 does not substitute the equalities
       that exist before running the inversion. *)
    (* new: *) subst n.
    reflexivity.
  - (* E_Seq *)
    (* Here, the newly created variables can be introduced
       using intros, so they can be assigned meaningful names,
       for example st3 instead of st'0. *)
    (* new: *) intros st3 Red1 Red2.
    assert (st' = st3) as Eq1.
    { (* Proof of assertion *) apply IHE1_1; assumption. }
    subst st3.
```





apply IHE1_2. assumption.
(* E_IffTrue *)
(* b1 归约为 true *)
(* 在像这样简单的情况下，无需提供有意义的名称，因此可以直接使用 intros *)
(* new: *) intros.
(* 应用 IHE1. assumption. *)
- (* b1 归约为 false（矛盾）*)
(* new: *) intros.
rewrite H in H5. inversion H5.
(* 其他情况类似 *)
Abort.

在 inversion 调用产生单个子目标的特殊情况下，可以使用语法 inverts H as H1 H2 H3 来调用 inverts 并将新假设命名为 H1、H2 和 H3。换句话说，策略 inverts H as H1 H2 H3 等同于 inverts H as; intros H1 H2 H3。示例如下。

```
Theorem skip_left' : C,
cequiv (SKIP;; c) c.
Proof.
introv. split; intros H.
inverts H as U V. (* 新假设命名为 U 和 V *)
inverts U. assumption.
Abort.
```

接下来是一个更复杂的示例。特别是，此示例表明正在被反演的假设的名称可以重复使用。

```
Example typing_nonexample_1 :
~ T,
has_type empty
(abs x Bool
(abs y Bool
(app (var x) (var y))))
T.
Proof.
dup 3.
(* 旧证明：*)
- intros C. destruct C.
inversion H. subst. clear H.
inversion H5. subst. clear H5.
inversion H4. subst. clear H4.
inversion H2. subst. clear H2.
inversion H1.
(* 新证明：*)
- intros C. destruct C.
inverts H as H1.
inverts H1 as H2.
inverts H2 as H3 H4.
inverts H3 as H5.
inverts H5.

(* 新证明，替代方案：*)
- intros C. destruct C.
  inverts H as H.
  inverts H as H.
  inverts H as H1 H2.
  inverts H1 as H1.
  inverts H1.

Qed.

End InvertsExamples.
```

注意：在极少数需要对假设 H 执行反演而又不从上下文中清除 H 的罕见情况下，可以使用策略 inverts keep H，其中关键字 keep 表示应在上下文中保留该假设。

## N-ary 连接词的策略

由于 Coq 使用二元构造子 /\ 和 \/ 对合取和析取进行编码，处理 N 个事实的合取或析取有时会非常繁琐。出于此原因，“LibTactics”提供了直接支持 n-ary 合取和析取的策略。它还直接支持 n-ary 存在量词。

本节介绍以下策略：

- splits 用于分解 n-ary 合取，
- branch 用于分解 n-ary 析取

```
Module NaryExamples.
Import References.
Import Smallstep.
Import STLCRef.
```

### splits 策略

splits 策略适用于由 n 个命题的合取组成的目标，它会产生 n 个子目标。例如，它将目标 G1 /\ G2 /\ G3 分解为三个子目标 G1、G2 和 G3。

```
Lemma demo_splits : n m,
n > 0 /\ n < m /\ m < 10 /\ m <> 3.
Proof.
intros. splits.
Abort.
```

### branch 策略

策略 branch k 可用于证明 n-ary 析取。例如，如果目标采用 G1 \/ G2 \/ G3 的形式，策略 branch 2 将仅保留 G2 作为子目标。以下示例说明了 branch 策略的行为。

```
Lemma demo_branch : n m.
n < m \/ n = m \/ m < n.
Proof.
intros.
destruct (lt_eq_lt_dec n m) as [[H1|H2]|H3].
- branch 1. apply H1.
- branch 2. apply H2.
- branch 3. apply H3.
Qed.
End NaryExamples.
```

## 处理等式的策略

与其他交互式证明助手相比，Coq 的一个主要弱点是其对等式推理的支持相对薄弱。接下来描述的策略旨在简化操作等式的证明脚本片段。

本节介绍以下策略：

- asserts_rewrite 用于引入一个等式以进行重写，
- cuts_rewrite，类似，只是其子目标被互换，
- substs 用于改进 subst 策略，
- f_equal 用于改进 f_equal 策略，
- applys_eq 用于利用假设 P x z 来证明 P x y，自动产生等式 y = z 作为子目标。

Module EqualityExamples.

### asserts_rewrite 和 cuts_rewrite 策略

策略 asserts_rewrite (E1 = E2) 在目标中将 E1 替换为 E2，并产生目标 E1 = E2。

```
Theorem mult_0_plus : n m : nat,
(0 + n) * m = n * m.
Proof.
dup.
(* 旧证明：*)
intros n m.
assert (H : 0 + n = n). reflexivity. rewrite <- H.
reflexivity.
(* 新证明：*)
intros n m.
asserts_rewrite (0 + n = n).
reflexivity. (* 子目标 0+n = n *)
reflexivity. (* 子目标 n*m = m*n *)
Qed.
```

(** 注意：语法 asserts_rewrite (E1 = E2) in H 允许在假设 H 中进行重写，而不是在目标中。*)

策略 cuts_rewrite (E1 = E2) 类似于 asserts_rewrite (E1 = E2)，只是等式 E1 = E2 出现为第一个子目标。

```
Theorem mult_0_plus' : n m : nat,
  (0 + n) * m = n * m.
Proof.
  intros n m.
  cuts_rewrite (0 + n = n).
  reflexivity. (* 子目标 n*m = m*n *)
  reflexivity. (* 子目标 0+n = n *)
Qed.
```

更一般地，策略 asserts_rewrite 和 cuts_rewrite 可以接受一个引数作为参数。例如，可以编写 asserts_rewrite (forall a b, a*(S b) = a*b+a)。当 a 和 b 是大项时，这种表述很有用，因为无需重复它们的陈述。

```
Theorem mult_0_plus'' : u v w x y z: nat,
  (u + v) * (S (w * x + y)) = z.
Proof.
  intros. asserts_rewrite (forall a b, a*(S b) = a*b+a).
  (* 第一个子目标: forall a b, a*(S b) = a*b+a *)
  (* 第二个子目标: (u + v) * (w * x + y) + (u + v) = z *)
  Abort.
```

### substs 策略

策略 substs 类似于 subst，但当目标包含“循环等式”（例如 x = f x）时，它不会失败。

```
Lemma demo_substs : x y (f:nat -> nat),
  x = f x ->
  y = x ->
  y = f x.
Proof.
  intros. substs. (* 策略 subst 在此处会失败 *)
  assumption.
Qed.
```

### fequals 策略

策略 fequals 类似于 f_equal，但它会直接解决所有产生的平凡子目标。此外，策略 fequals 对元组之间的等式提供了增强处理。

```
Lemma demo_fequals : (a b c d e : nat) (f : nat -> nat -> nat -> nat -> nat),
  a = 1 ->
  b = e ->
  e = 2 ->
  f a b c d = f 1 2 c 4.
Proof.
  intros. fequals.
  (* 子目标 a = 1、b = 2 和 c = c 已证明，d = 4 仍剩 *)
  Abort.
```

### applys_eq 策略

策略 applys_eq 是 eapply 的一个变体，它为无法统一的子项引入等式。例如，假设目标是命题 P x y，并且我们有断言 P x z 成立的假设 H。我们知道可以证明 y 等于 z。因此，我们可以调用策略 asserts_rewrite (y = z) 并将目标更改为 P x z，但这需要复制粘贴 y 和 z 的值。使用策略 applys_eq，我们可以调用 applys_eq H 1，它证明目标并仅留下子目标 y = z。传递给 applys_eq 的参数值 1 表示我们要为 P x y 的第一个参数（从右侧计数）引入一个等式。以下三个示例说明了调用 applys_eq H 1、调用 applys_eq H 2 和调用 applys_eq H 1 2 的行为。

```
Axiom big_expression_using : nat -> nat. (* 示例中使用 *)
```

```
Lemma demo_applys_eq_1 : (P:nat -> nat -> Prop) x y z,
  P x (big_expression_using z) ->
  P x (big_expression_using y).
```

```
Proof.
  intro H. dup.
  (* 旧证明：*)
  assert (Eq: big_expression_using y = big_expression_using z).
  admit. (* 假设我们可以以某种方式证明这个等式。*)
  rewrite Eq. apply H.
  (* 新证明：*)
  applys_eq H 1.
  admit. (* 假设我们可以以某种方式证明这个等式。*)
  Abort.
```

如果不匹配发生在 P 的第一个参数而不是第二个参数上，我们将编写 applys_eq H 2。请记住，出现次数是从右侧计数的。

```
Lemma demo_applys_eq_2 : (P:nat -> nat -> Prop) x y z,
  P (big_expression_using z) x ->
  P (big_expression_using y) x.
```

```
Proof.
  intro H. applys_eq H 2.
  Abort.
```

当两个参数都不匹配时，我们希望产生两个等式。为此，我们可以调用 applys_eq H 1 2。更一般地，策略 applys_eq 期望一个引数


作为参数的一系列自然数。

```
Lemma demo_applys_eq_3 : (P:nat->nat->Prop) x1 x2 y1 y2,
P (big_expression_using x2) (big_expression_using y2) ->
P (big_expression_using x1) (big_expression_using y1).
Proof.
introv H. applys_eq H 1 2.
(* produces two subgoals:
big_expression_using x1 = big_expression_using x2
big_expression_using y1 = big_expression_using y2 *)
Abort.
End EqualityExamples.
```

## 一些方便的简写

本节教程介绍了一些有助于使证明脚本更简短、更易读的策略：

- unfolds（无参数）用于展开头定义，
- false 用于将目标替换为 False，
- gen 作为 dependent generalize 的简写，
- admits 用于命名一个已承认的事实，
- admit_rewrite 用于使用已承认的等式进行重写，
- admit_goal 用于通过跳过某些顺序递减的证明来设置归纳证明，
- sort 用于通过将所有命题移到底部来重新排序证明上下文。

## 策略 unfolds

```
Module UnfoldsExample.
Import Hoare.
```

策略 unfolds（不带任何参数）展开目标的头常量。该策略省去了显式命名常量的需要。

```
Lemma bexp_eval_true : b st,
beval st b = true ->
(bassn b) st.
Proof.
intros b st Hbe. dup.
(* The old proof: *)
unfold bassn. assumption.
(* The new proof: *)
unfolds. assumption.
Qed.
```

备注：与可能展开多个常量的策略 hnf 不同，unfolds 仅执行单步展开。

备注：策略 unfolds in H 可用于展开假设 H 的头定义。

```
End UnfoldsExample.
```

## 策略 false 和 tryfalse

策略 false 可用于将任何目标替换为 False。简而言之，它是 exfalso 的简写。此外，如果目标包含荒谬的假设（如 False 或 0 = S n），或包含矛盾的假设（如 x = true 和 x = false），则 false 可证明该目标。

```
Lemma demo_false : n,
S n = 1 →
n = 0.
Proof.
intros. destruct n. reflexivity. false.
Qed.
```

策略 false 可以接受一个参数：false H 将目标替换为 False 然后应用 H。

```
Lemma demo_false_arg :
( n, n < 0 → False) →
3 < 0 →
4 < 0.
Proof.
intros H L. false H. apply L.
Qed.
```

策略 tryfalse 是 try solve [false] 的简写：它尝试在目标中寻找矛盾。策略 tryfalse 通常在情况分析后调用。

```
Lemma demo_tryfalse : n,
S n = 1 →
n = 0.
Proof.
intros. destruct n; tryfalse. reflexivity.
Qed.
```

## 策略 gen

策略 gen 是 generalize dependent 的简写，可一次接受多个参数。该策略的调用形式为 gen x y z。

```
Module GenExample.
Import Stlc.
Import STLC.
```

```
Lemma substitution_preserves_typing : Gamma x U v t S,
has_type (update Gamma x U) t S →
has_type empty v U →
has_type Gamma ({x=v} t) S.
Proof.
dup.
(* The old proof: *)
intros Gamma x U v t S Htypt Htypv.
generalize dependent S. generalize dependent Gamma.
induction t; intros; simpl.
admit. admit. admit. admit. admit. admit.
(* The new proof: *)
introv Htypt Htypv. gen S Gamma.
induction t; intros; simpl.
admit. admit. admit. admit. admit. admit.
Abort.
End GenExample.
```

## 策略 admits、admit_rewrite 和 admit_goal

在构建证明时，暂时承认给定的子目标非常有用。提供了几个策略作为内置 admit 策略的有用封装。

```
Module SkipExample.
Import Stlc.
Import STLC.
```

策略 admits H: P 将假设 H: P 添加到上下文中，而不检查命题 P 是否为真。它用于利用一个事实并推迟其证明。注意：admits H: P 只是 assert (H:P). admit 的简写。

```
Theorem demo_admits : True.
Proof.
admits H: ( n m : nat, (0 + n) * m = n * m).
Abort.
```

策略 admit_rewrite (E1 = E2) 在目标中用 E2 替换 E1，而不检查 E1 是否实际上等于 E2。

```
Theorem mult_plus_0 : n m : nat,
(n + 0) * m = n * m.
Proof.
dup 3.
(* The old proof: *)
intros n m.
assert (H: n + 0 = n). admit. rewrite -> H. clear H.
reflexivity.
(* The new proof: *)
intros n m.
admit_rewrite (n + 0 = n).
reflexivity.
```

(* 备注：admit_rewrite 可以接受一个引语句作为参数，
如 asserts_rewrite。例如：*)
```
intros n m.
admit_rewrite ( a, a + 0 = a).
reflexivity.
Admitted.
```

策略 admit_goal 将当前目标作为假设添加。这个技巧有助于设置归纳证明的结构，而无需担心归纳假设仅应用于较小的参数。使用 skip_goal，可以分两步构建证明：首先，检查主要参数是否成立，而不浪费时间修复归纳假设的细节；然后，专注于修复归纳假设的调用。

```
Theorem ceval_deterministic: c st st1 st2,
  st =[ c ] st1 ->
  st =[ c ] st2 ->
  st1 = st2.
Proof.
(* The tactic admit_goal creates an hypothesis called IH
   asserting that the statement of ceval_deterministic is true. *)
admit_goal.
(* Of course, if we call assumption here, then the goal is solved
   right away, but the point is to do the proof and use IH
   only at the places where we need an induction hypothesis. *)
introv E1 E2. gen st2.
(induction E1); introv E2; inverts E2 as.
- (* E_Skip *) reflexivity.
- (* E_Ass *) *)
  subst n.
  reflexivity.
- (* E_Seq *)
  intros st3 Red1 Red2.
  assert (st' = st3) as EQ1.
  { (* Proof of assertion *) ...
    subst st3.
    (* was: apply IHE1_2. assumption.] *)
    (* new: *) eapply IH. eapply E1_2. apply Red2.
  (* The other cases are similar. *)
Abort.
End SkipExample.
```

## 策略 sort

```
Module SortExamples.
  Import Imp.
```

策略 sort 通过将所有变量置于顶部、所有假设置于底部来重新组织证明上下文，从而使证明上下文更易读。

```
Theorem ceval_deterministic: c st st1 st2,
st =[ c ] st1 ->
st =[ c ] st2 ->
st1 = st2.
Proof.
intros c st st1 st2 E1 E2.
generalize dependent st2.
(induction E1); intros st2 E2; invt E2.
admit. admit. (* Skipping some trivial cases *)
sort. (* Observe how the context is reorganized *)
Abort.
End SortExamples.
```

## 高级引语实例化的策略

本最后一节描述了一种机制：通过提供引语的一些参数并将其他参数留为隐式来实例化引语。未提供实例化的变量将转化为存在变量，未提供实例化的事实将转化为子目标。

备注：此实例化机制远超“隐式参数”机制的能力。本节描述的实例化机制的要点在于，你不再需要花时间去弄清楚需要写多少个下划线符号。

本节将使用 Coq 的一个有用特性来分解合取和存在式。简而言之，像 intros 或 destruct 这样的策略可以提供一个模式 (H1 & H2 & H3 & H4 & H5)，它是 [H1 [H2 [H3 [H4 H5]]]] 的简写。例如，destruct (H ___ Htypt) as [T [Hctx Hsub]]. 可以重写为 destruct (H ___ Htypt) as (T & Hctx & Hsub)。

## lets 的工作原理

当我们有一个想要利用的引语（或假设）时，通常需要显式地向该引语提供参数，写类似这样的内容：destruct (typing_inversion_var ___ Htypt) as (T & Hctx & Hsub)。多次编写“下划线”符号很麻烦。不仅需要弄清楚要写多少个，还会使证明脚本看起来相当丑陋。使用 lets 策略，可以简单地写：lets (T & Hctx & Hsub): typing_inversion_var Htypt。

简而言之，此 lets 策略允许对一组变量和假设对引语进行特化。语法为 lets I : E0 E1 .. EN，用于通过将事实 E0 应用于参数 E1 到 EN 来构建名为 I 的假设。不需要提供所有参数，但提供的参数必须按正确顺序提供。该策略依赖于基于类型的首匹配算法，以找出如何用提供的参数实例化引语。




所提供的参数。

```
Module ExamplesLets.
Import Sub.
```

```
(* To illustrate the working of lets, assume that we want to
exploit the following lemma. *)
```

```
Import Sub.
```

```
Axiom typing_inversion_var : (G:context) (x:string) (T:ty),
has_type G (var x) T ->
S, G x = Some S -> subtype S T.
```

首先，假设我们有一个形式为 has_type G (var x) T 的假设 H。我们可以通过调用策略 lets K: typing_inversion_var H 来获取引理 typing_inversion_var 的结论，如下所示。

```
Lemma demo_lets_1 : (G:context) (x:string) (T:ty),
has_type G (var x) T ->
True.
Proof.
intros G x T H. dup.
(* step-by-step: *)
lets K: typing_inversion_var H.
destruct K as (S & Eq & Sub).
admit.
(* all at-once: *)
lets (S & Eq & Sub): typing_inversion_var H.
admit.
Abort.
```

假设现在我们知道 G、x 和 T 的值，并希望得到 S，同时将 has_type G (var x) T 作为子目标生成。为了表示我们希望 typing_inversion_var 的所有剩余参数作为子目标生成，我们使用三下划线符号 ___。（我们稍后将介绍一个名为 forwards 的简写策略，以避免编写三个下划线。）

```
Lemma demo_lets_2 : (G:context) (x:string) (T:ty), True.
Proof.
intros G x T.
lets (S & Eq & Sub): typing_inversion_var G x T ___.
Abort.
```

通常，只有一个上下文 G 和一个类型 T 适合用于证明 has_type G (var x) T，因此我们不需要费心显式地提供 G 和 T。调用 lets (S & Eq & Sub): typing_inversion_var x 即可。随后，变量 G 和 T 将使用存在性变量进行实例化。

```
Lemma demo_lets_3 : (x:string), True.
Proof.
intros x.
lets (S & Eq & Sub): typing_inversion_var x ___.
Abort.
```

我们甚至可以不提供任何参数来实例化 typing_inversion_var。在这种情况下，将引入三个统一变量。

```
Lemma demo_lets_4 : True.
Proof.
lets (S & Eq & Sub): typing_inversion_var ___.
Abort.
```

注意：如果我们只将引理的名称作为参数提供给 lets，它只会将该引理添加到证明上下文中，而不会尝试实例化其任何参数。

```
Lemma demo_lets_5 : True.
Proof.
lets H: typing_inversion_var.
Abort.
```

lets 的最后一个有用特性是双下划线符号，它允许在多个参数具有相同类型时跳过一个参数。在以下示例中，我们的假设对两个变量 n 和 m 进行量化，两者类型均为 nat。我们希望 m 被实例化为值 3，但不指定 n 的值。这可以通过编写 lets K: H ___ 3 来实现。

```
Lemma demo_lets_underscore :
( n m, n <= m -> n < m+1) ->
True.
Proof.
intros H.
(* If we do not use a double underscore, the first argument,
which is n, gets instantiated as 3. *)
lets K: H 3. (* gives K of type m, 3 <= m -> 3 < m+1 *)
clear K.
(* The double underscore preceding 3 indicates that we want
to skip a value that has the type nat (because 3 has
the type nat). So, the variable m gets instantiated as 3. *)
lets K: H ___ 3. (* gives K of type ?X <= 3 -> ?X < 3+1 *)
clear K.
Abort.
```

注意：可以使用 lets : E0 E1 E2 代替 lets H : E0 E1 E2。在这种情况下，名称 H 是任意选择的。

注意：策略 lets 最多接受五个参数。对于提供超过五个参数的情况，有另一种语法可用。它由特殊符号 >> 引入的列表组成，例如 lets H: (>> E0 E1 E2 E3 E4 E5 E6 E7 E8 E9 10)。

```
End ExamplesLets.
```

## applies、forwards 和 specializes 的工作原理

策略 applies、forwards 和 specializes 是简写形式，可用于代替 lets 来执行特定任务。

- forwards 是实例化引理所有参数的简写。更准确地说，forwards H : E0 E1 E2 E3 与 lets H : E0 E1 E2 E3 ___ 相同，其中三下划线具有前面解释过的相同含义。

- applies 允许使用 lets 的高级实例化模式构建引理，并立即应用该引理。因此，applys E0 E1 E2 E3 与 lets H : E0 E1 E2 E3 后跟 eapply H 然后 clear H 相同。

- specializes 是使用特定参数就地实例化上下文中假设的简写。更准确地说，specializes H E0 E1 与 lets H' : H E0 E1 后跟 clear H 并将 H' 重命名为 H 相同。

applys 的使用示例将在后面出现。forwards 的多个示例可以在教程章节 UseAuto 中找到。

## 实例化示例

```
Module ExamplesInstantiations.
Import Sub.
```

以下证明展示了几个用 lets 代替 destruct 的示例，以及用 applys 代替 apply 的示例。该证明还包含一些需要作为练习填空的空白处。

```
Lemma substitution_preserves_typing : Gamma x U v t S,
  has_type (update Gamma x U) t S ->
  has_type empty v U ->
  has_type Gamma ([x:=v]t) S.
Proof with eauto.
  intros Gamma x U v t S Htypt Htypv.
  generalize dependent S. generalize dependent Gamma.
  (induction t); intros; simpl.
  - (* var *)
    rename s into y.
    (* An example where destruct is replaced with lets. *)
    (* old: destruct (typing_inversion_var __ _ Htypt) as T [Hctx
    Hsub].*)
    (* new: *) lets (T&Hctx&Hsub): typing_inversion_var Htypt.
    unfold update, t_update in Hctx.
    destruct (eqb_stringP x y)...
    + (* x=y *)
      subst.
      inversion Hctx; subst. clear Hctx.
      apply context_invariance with empty...
      intros x Hcontra.
    (* A more involved example. *)
    (* old: destruct (free_in_context __ _ S empty Hcontra)
    as T' HT'... *)
    (* new: *)
    lets [T' HT']: free_in_context S (@empty ty) Hcontra...
    inversion HT'.
  - (* app *)
    (* Exercise: replace the following destruct with a lets. *)
    (* old: destruct (typing_inversion_app __ __ HTypt)
    as T1 [HTypt1 HTypt2]. apply T_App... *)
    (* FILL IN HERE *) admit.
  - (* abs *)
    rename s into y. rename t into T1.
    (* Here is another example of using lets. *)
    (* old: destruct (typing_inversion_abs __ __ HTypt). *)
    (* new: *) lets (T2&Hsub&HTypt2): typing_inversion_abs HTypt.
    (* An example of where apply with can be replaced with applys. *)
    (* old: apply T_Sub with (Arrow T1 T2)... *)
    (* new: *) applys T_Sub (Arrow T1 T2)...
    apply T_Abs...
    destruct (eqb_stringP x y).
    + (* x=y *)
      apply context_invariance...
      subst.
      intros x Hafi. unfold update, t_update.
      destruct (eqb_stringP y x)...
    + (* x<>y *)
      apply IHt. eapply context_invariance...
      intros z Hafi. unfold update, t_update.
      destruct (eqb_stringP y z)...
      subst. rewrite false_eqb_string...
  - (* tru *)
    lets: typing_inversion_true HTypt...
  - (* fls *)
    lets: typing_inversion_false HTypt...
  - (* test *)
    lets (HTyp1&HTyp2&HTyp3): typing_inversion_if HTypt...
  - (* unit *)
    (* An example where assert can be replaced with lets. *)
    (* old: assert (subtype Unit S)
    by apply (typing_inversion_unit __ HTypt)... *)
    (* new: *) lets: typing_inversion_unit HTypt...
    Admitted.
End ExamplesInstantiations.
```

## 总结

- introv 和 inverts 改进命名和反演。
- false 和 tryfalse 有助于丢弃荒谬的目标。
- unfolds 自动对头定义调用 unfold。
- gen 帮助设置用于归纳的目标。
- cases 和 cases_if 有助于情况分析。
- splits 和 branch 用于处理 n-ary 构造。
- asserts_rewrite、cuts_rewrite、subsths 和 fequals 有助于处理等式。
- lets、forwards、specializes 和 applies 提供非常方便地实例化引理的方法。
- applys_eq 可以节省在应用引理之前执行手动重写步骤的需要。
- admits、admit_rewrite 和 admit_goal 提供灵活性，以选择先尝试和解决哪些子目标。

使用这些策略可以提高 Coq 证明中的生产力。

如果您有兴趣在自己的开发中使用 LibTactics.v，请确保从以下网址获取最新版本：http://www.chargueraud.org/softs/tlc/。

( * Thu Feb 7 20:09:27 EST 2019 * )





## USEAUTO

### Coq证明中自动化的理论与实践

(* 本章由 Arthur Chargueraud 编写和维护 *)

在机器检查的证明中，每一个细节都必须得到证明。这可能会导致巨大的证明脚本。幸运的是，Coq自带证明搜索机制和多个决策过程，使系统能够自动合成简单的证明片段。当设置得当时，自动化非常强大。本章的目的是解释Coq中自动化的工作原理。

本章分为两部分。第一部分侧重于一种称为“证明搜索”的一般机制。简而言之，证明搜索包括以各种可能的方式天真地尝试应用引理和假设。第二部分描述了“决策过程”，这些是擅长解决属于Coq逻辑特定片段的证明义务的策略。

本章中使用的许多示例由小引理组成，这些引理是为了说明自动化的特定方面而编造的。这些示例与软件基础课程的其余部分完全独立。本章还包含一些较大的示例，用于说明如何在现实证明中使用自动化。这些示例取自课程的其他章节（主要来自STLC），我们展示的证明使用了库LibTactics.v中的策略，该库在UseTactics章节中介绍。

```
From Coq Require Import Arith.Arith.
From PLF Require Import Maps.
From PLF Require Import Smallstep.
From PLF Require Import Stlc.
From PLF Require Import LibTactics.
From PLF Require Imp.
From Coq Require Import Lists.List.
Import ListNotations.
```

## 证明搜索的基本特性

证明搜索的思想是用单个策略（例如auto）的调用来替代应用引理和假设的一系列策略。这种证明自动化形式节省了大量精力。它通常会导致更短的证明脚本，并且这些脚本通常对更改更具鲁棒性。如果对定义做了一点小更改，利用自动化的证明可能根本不需要修改。当然，使用过多的自动化是个坏主意。当证明脚本不再记录证明的主要论点时，在定义更改后脚本损坏时，修复它就会变得困难。总的来说，合理使用自动化通常是一大胜利，因为它在构建证明脚本和随后维护这些脚本方面都节省了大量时间。

## 证明搜索的强度

我们将研究四种证明搜索策略：auto、eauto、iauto和jauto。策略auto和eauto是Coq内置的。策略iauto是内置策略try solve [intuition eauto]的缩写。策略jauto定义在库LibTactics中，它在调用eauto之前仅对目标进行一些预处理。本章的目的是解释证明搜索的一般原则，并提供经验法则，以推断上述四种策略中哪一种最适合解决给定的目标。

证明搜索是效率与表达能力之间的折中，即策略能解决的目标的复杂性与策略终止所需时间之间的权衡。策略auto仅通过使用基本策略reflexivity、assumption和apply来构建证明。策略eauto还可以利用apply。策略jauto通过能够打开上下文中出现的合取和存在量词来扩展eauto。策略iauto能够以相当巧妙的方式处理合取、析取和否定；但是它无法从上下文中打开存在量词。此外，当目标涉及多个析取时，iauto通常会变得非常慢。

请注意，证明搜索策略从不执行任何重写步骤（策略rewrite、subst），也不对任意数据结构或属性进行情况分析（策略destruct和inversion），也不进行归纳证明（策略induction）。因此，证明搜索确实旨在自动化证明各个分支的最后几步。它无法发现证明的整体结构。

## 基础

策略auto能够解决可以通过一系列intros、apply、assumption和reflexivity来证明的目标。下面给出两个示例。第一个示例展示了auto随时调用reflexivity的能力。事实上，调用reflexivity始终是auto尝试做的第一件事。

```
Lemma solving_by__reflexivity :
  2 + 3 = 5.
Proof. auto. Qed.
```

第二个示例说明了一个需要连续两次调用apply的证明。目标是证明：如果对于任意n，Q n蕴含P n，且对于任意n，Q n成立，那么P 2成立。

```
Lemma solving_by_apply : (P Q : nat->Prop),
  (n, Q n -> P n) ->
  (n, Q n) ->
  P 2.
Proof. auto. Qed.
```

如果我们想查看auto得出了什么证明，一种可能性是使用命令查看生成的证明项：

```
Print solving_by_apply.
```

证明项是：

```
fun (P Q : nat -> Prop) (H : n : nat, Q n -> P n) (H0 : n : nat, Q n) H 2
(H0 2)
```

这基本上意味着auto应用了假设H（第一个），然后应用了假设H0（第二个）。

策略auto可以调用apply但不能调用eapply。因此，auto无法利用那些实例化无法直接从证明目标中推导出的引理。要利用此类引理，需要调用策略eauto，它能够调用eapply。

在下面的示例中，第一个假设断言P n对于某个m成立，目标是证明Q 1蕴含P 2。这个蕴含直接从假设中得出，通过将m实例化为值1。下面的证明脚本显示eauto成功解决了目标，而auto无法做到。

```
Lemma solving_by_eapply : (P Q : nat->Prop),
  (n m, Q m -> P n) ->
  Q 1 ->
  P 2.
Proof. auto. eauto. Qed.
```

## 合取

迄今为止，我们已经看到eauto比auto更强，因为它可以处理eapply。同样，我们将看到jauto和iauto比auto和eauto更强，因为它们对合取提供了更好的支持。

策略auto和eauto可以证明形式为F /\ F'的目标，其中F和F'是两个命题，只要在当前上下文中F和F'都能被证明即可。下面是一个示例。

```
Lemma solving_conj_goal : (P : nat->Prop) (F : Prop),
  (n, P n) ->
  F /\
  F -> P 2.
Proof. auto. Qed.
```

然而，当假设是合取时，auto和eauto无法利用这个合取。起初，eauto能够证明非常复杂的目标，却无法证明F /\ F'蕴含F，这可能相当令人惊讶。策略iauto和jauto能够分解上下文中的合取。下面是一个示例。

```coq
Lemma solving_conj_hyp : (F F' : Prop),
  F /\ F' ->
  F.
Proof. auto. eauto. jauto. (* or iauto *) Qed.
```

策略jauto的实现是先调用名为jauto_set的预处理策略，然后调用eauto。因此，要了解jauto的工作原理，可以直接调用策略jauto_set。

```coq
Lemma solving_conj_hyp' : (F F' : Prop),
  F /\ F' ->
  F.
Proof. intros. jauto_set. eauto. Qed.
```

接下来是一个更复杂的目标，可以由iauto和jauto解决。

```coq
Lemma solving_conj_more : (P Q R : nat->Prop) (F : Prop),
  (F -> (n m, (Q m /\ R n) -> P n)) ->
  (F -> R 2) ->
  Q 1 ->
  P 2.
Proof. jauto. (* or iauto *) Qed.
```

iauto和jauto的策略是对顶层合取进行全局分析，然后调用eauto。因此，这些策略不擅长处理作为某些全称量词假设的结论出现的合取。下面的示例说明了Coq证明搜索机制的一般弱点。

```coq
Lemma solving_conj_hyp_forall : (P Q : nat->Prop),
  (n, P n /\ Q n) ->
  P 2.
Proof.
auto. eauto. iauto. jauto.
(* Nothing works, so we have to do some of the work by hand *)
intros. destruct (H 2). auto.
Qed.
```

这种情况略显令人失望，因为自动化能够证明下面这个非常相似的目标。唯一的区别是全称量词已被分配到合取上。

```coq
Lemma solved_by_jauto : (P Q : nat->Prop) (F : Prop),
  (n, P n) (n, Q n) ->
  P 2.
Proof. jauto. (* or iauto *) Qed.
```





## 析取（Disjunctions）

策略 `auto` 和 `eauto` 可以处理目标中出现的析取。

```
Lemma solving_disj_goal : (F F' : Prop),
  F ->
  F \/ F'.
Proof. auto. Qed.
```

然而，只有 `iauto` 能够自动化对上下文中出现的析取进行推理。例如，`iauto` 可以证明 `F \/ F'` 蕴含 `F' \/ F`。

```
Lemma solving_disj_hyp : (F F' : Prop),
  F \/ F' ->
  F' \/ F.
Proof. auto. eauto. jauto. iauto. Qed.
```

更一般地，`iauto` 可以处理合取、析取和否定的复杂组合。下面是一个示例。

```
Lemma solving_tauto : (F1 F2 F3 : Prop),
  ((~F1 \/ F3) /\ (F2 -> ~F3)) ->
  (F2 -> F1) ->
  (F2 -> F3) ->
  ~F2.
Proof. iauto. Qed.
```

然而，`iauto` 自动对析取进行情况分析的能力也有其缺点：`iauto` 可能非常慢。如果上下文涉及带有析取的多个假设，`iauto` 通常会生成指数数量的子目标，并在其上调用 `eauto`。`jauto` 相比 `iauto` 的一个主要优势是，它永远不会花费时间进行这种情况分析。

## 存在量词（Existentials）

策略 `eauto`、`iauto` 和 `jauto` 可以证明结论为存在量词的目标。例如，如果目标是 `∃ x, f x`，策略 `eauto` 会引入一个存在变量，比如 `?25`，来代替 `x`。剩余的目标是 `f ?25`，`eauto` 尝试求解这个目标，并允许自己将 `?25` 实例化为任何合适的值。例如，如果可用假设 `f 2`，则变量 `?25` 会被实例化为 `2`，目标也就求解了，如下所示。

```
Lemma solving_exists_goal : (f : nat->Prop),
  f 2 ->
  ∃ x, f x.
Proof.
  auto. (* observe that auto does not deal with existentials, *)
  eauto. (* whereas eauto, iauto and jauto solve the goal *)
  Qed.
```

`jauto` 相对于其他证明搜索策略的一大优势在于，它能够利用存在量化的假设，即形式为 `∃ x, P` 的假设。

```
Lemma solving_exists_hyp : (f g : nat->Prop),
  (∀ x, f x -> g x) ->
  (∃ a, f a) ->
  (∃ a, g a).
Proof.
  auto. eauto. iauto. (* All of these tactics fail, *)
  jauto. (* whereas jauto succeeds. *)
  (* For the details, run intros. jauto_set. eauto *)
  Qed.
```

## 否定（Negation）

策略 `auto` 和 `eauto` 在否定操作方面存在一些局限性，这主要与以下事实有关：否定写作 `¬P`，定义为 `P -> False`，但此定义的展开不会自动执行。请考虑以下示例。

```
Lemma negation_study_1 : (P : nat->Prop),
  P 0 ->
  (∀ x, ¬P x) ->
  False.
Proof.
  intros P H0 HX.
  eauto. (* It fails to see that HX applies *)
  unfold not in *. eauto.
  Qed.
```

出于此原因，策略 `iauto` 和 `jauto` 在其预处理过程中会系统地调用 `unfold not in *`。因此，它们能够立即求解前面的目标。

```
Lemma negation_study_2 : (P : nat->Prop),
  P 0 ->
  (∀ x, ¬P x) ->
  False.
Proof. jauto. (* or iauto *) Qed.
```

我们将稍后再讨论证明搜索相对于定义展开的行为。

## 等式（Equalities）

Coq 的证明搜索功能不擅长利用等式。它只能进行非常基本的操作，例如利用自反性和对称性，仅此而已。下面是一个 `auto` 可以求解的简单示例，它先调用对称性，然后应用假设。

```
Lemma equality_by_auto : (f g : nat->Prop),
  (∀ x, f x = g x) ->
  g 2 = f 2.
Proof. auto. Qed.
```

要自动化对等式进行更高级的推理，应该尝试使用策略 `congruence`，它将在本章末尾的“决策过程”部分介绍。

## 证明搜索的工作原理

### 搜索深度

策略 `auto` 的工作方式如下。它首先尝试调用 `reflexivity` 和 `assumption`。如果其中任何一个调用求解了目标，任务即完成。否则，`auto` 尝试应用最近引入的、可以应用于目标且不会产生错误的假设。此应用会产生子目标。有两种可能的情况。如果产生的子目标可以通过递归调用 `auto` 求解，则任务完成。否则，如果此应用产生至少一个 `auto` 无法求解的子目标，则 `auto` 重新开始，尝试应用第二最近引入的假设。它以类似的方式继续，直到找到证明或不再有假设可尝试。

非常重要的是，要清楚 `auto` 策略执行过程中涉及的回溯过程；否则，其行为可能会非常令人困惑。例如，`auto` 无法求解以下平凡的目标。

```
Lemma search_depth_0 :
  True True True True True True.
Proof.
  auto.
Abort.
```

`auto` 无法求解目标的原因是合取太多。如果只有五个，`auto` 就会成功求解证明，但六个就太多了。策略 `auto` 限制了在证明中可以应用的引理和假设的数量，以确保证明搜索最终终止。默认情况下，最大步数为五。可以指定不同的界限，例如编写 `auto 6` 来搜索最多包含六个步骤的证明。例如，`auto 6` 将求解前面的引理。（同样，可以调用 `eauto 6` 或 `intuition auto 6`。）`auto n` 的参数 `n` 被称为“搜索深度”。策略 `auto` 简单定义为 `auto 5` 的缩写。

`auto n` 的行为可以总结如下。它首先尝试使用 `reflexivity` 和 `assumption` 求解目标。如果失败，它尝试应用一个假设（或已在提示数据库中注册的引理），此应用会产生若干子目标。然后在每个子目标上调用 `auto (n-1)`。如果所有子目标都求解了，任务完成；否则，`auto n` 尝试应用不同的假设。

在此过程中，`auto n` 调用 `auto (n-1)`，而 `auto (n-1)` 又可能调用 `auto (n-2)`，以此类推。策略 `auto 0` 只尝试 `reflexivity` 和 `assumption`，不尝试应用任何引理。总的来说，这意味着当允许的最大步数被超过时，`auto` 策略停止搜索并回溯以尝试调查其他路径。

以下引理承认一个涉及恰好三个步骤的唯一证明。因此，当且仅当 `n` 大于三时，`auto n` 证明此目标。

```
Lemma search_depth_1 : (P : nat->Prop),
  P 0 ->
  (P 0 -> P 1) ->
  (P 1 -> P 2) ->
  (P 2).
Proof.
auto 0. (* does not find the proof *)
auto 1. (* does not find the proof *)
auto 2. (* does not find the proof *)
auto 3. (* finds the proof *)
(* more generally, auto n solves the goal if n >= 3 *)
Qed.
```

我们可以通过引入一个断言 `P k` 可从 `P (k-1)` 推导出的假设（对所有 `k` 成立），并保留假设 `P 0` 来推广此示例。策略 `auto`（与 `auto 5` 相同）能够推导出所有 `k` 小于 5 的 `P k` 值。例如，它可以证明 `P 4`。

```
Lemma search_depth_3 : (P : nat->Prop),
  (* Hypothesis H1: *) (P 0) ->
  (* Hypothesis H2: *) (∀ k, P (k-1) -> P k) ->
  (* Goal: *) (P 4).
Proof. auto. Qed.
```

然而，要证明 `P 5`，需要至少调用 `auto 6`。

```
Lemma search_depth_4 : (P : nat->Prop),
  (* Hypothesis H1: *) (P 0) ->
  (* Hypothesis H2: *) (∀ k, P (k-1) -> P k) ->
  (* Goal: *) (P 5).
Proof. auto. auto 6. Qed.
```

因为 `auto` 在有限深度下查找证明，存在这样的情况：`auto` 可以证明目标 `F`，也可以证明目标 `F'`，但无法证明 `F /\ F'`。在以下示例中，`auto` 可以证明 `P 4`，但无法证明 `P 4 /\ P 4`，因为合取的拆分消耗一个证明步骤。要证明合取，需要增加搜索深度，至少使用 `auto 6`。

```
Lemma search_depth_5 : (P : nat->Prop),
  (* Hypothesis H1: *) (P 0) ->
  (* Hypothesis H2: *) (∀ k, P (k-1) -> P k) ->
  (* Goal: *) (P 4 /\ P 4).
Proof. auto. auto 6. Qed.
```

### 回溯

在前一节中，我们考虑过在每一步都有唯一



assumption that auto could apply. In general, auto can have several choices at every step. The strategy of auto consists of trying all of the possibilities (using a depth-first search exploration).

auto 可能应用的假设。一般来说，auto 在每一步都可能有多种选择。auto 的策略是尝试所有可能性（使用深度优先搜索探索）。

To illustrate how automation works, we are going to extend the previous example with an additional assumption asserting that P k is also derivable from P (k + 1). Adding this hypothesis offers a new possibility that auto could consider at every step.

为了说明自动化的工作原理，我们将在之前的示例基础上扩展一个额外的假设，断言 P k 也可以从 P (k + 1) 推导出来。添加这个假设为 auto 在每一步可以考虑的可能性提供了新的选择。

There exists a special command that one can use for tracing all the steps that proof-search considers. To view such a trace, one should write debug eauto. (For some reason, the command debug auto does not exist, so we have to use the command debug eauto instead.)

存在一个特殊命令，可用于跟踪证明搜索考虑的所有步骤。要查看这样的跟踪，应该编写 debug eauto。（出于某种原因，命令 debug auto 不存在，因此我们必须使用 debug eauto 命令。）

```
Lemma working_of_auto_1 : (P : nat->Prop),
  (* Hypothesis H1: * ) (P 0) ->
  (* Hypothesis H2: * ) (k, P (k+1) -> P k) ->
  (* Hypothesis H3: * ) (k, P (k+1) -> P k) ->
  (* Goal: * ) (P 2).
(* Uncomment "debug" in the following line to see the debug trace: *)
Proof. intros P H1 H2 H3. (* debug *) eauto. Qed.
```

The output message produced by debug eauto is as follows.

debug eauto 生成的输出消息如下。

```
1 depth=5
1.1 depth=4 simple apply H2
1.1.1 depth=3 simple apply H2
1.1.1.1 depth=3 exact H1
```

The depth indicates the value of n with which eauto n is called. The tactics shown in the message indicate that the first thing that eauto has tried to do is to apply H2. The effect of applying H2 is to replace the goal P 2 with the goal P 1. Then, again, H2 has been applied, changing the goal P 1 into P 0. At that point, the goal was exactly the hypothesis H1.

depth 表示调用 eauto n 时的 n 值。消息中显示的策略表明，eauto 首先尝试做的事情是应用 H2。应用 H2 的效果是将目标 P 2 替换为目标 P 1。然后，再次应用 H2，将目标 P 1 更改为 P 0。此时，目标正好是假设 H1。

It seems that eauto was quite lucky there, as it never even tried to use the hypothesis H3 at any time. The reason is that auto always tried to use the H2 first. So, let's permute the hypotheses H2 and H3 and see what happens.

看起来 eauto 在那里运气不错，因为它根本没有尝试使用假设 H3。原因是 auto 始终优先尝试使用 H2。那么，让我们交换假设 H2 和 H3，看看会发生什么。

```
Lemma working_of_auto_2 : (P : nat->Prop),
  (* Hypothesis H1: * ) (P 0) ->
  (* Hypothesis H2: * ) (k, P (k+1) -> P k) ->
  (* Hypothesis H3: * ) (k, P (k-1) -> P k) ->
  (* Goal: * ) (P 2).
Proof. intros P H1 H3 H2. (* debug *) eauto. Qed.
```

This time, the output message suggests that the proof search investigates many possibilities. If we print the proof term:

这一次，输出消息表明证明搜索调查了许多可能性。如果我们打印证明项：

```
Print working_of_auto_2.
```

we observe that the proof term refers to H3. Thus the proof is not the simplest one, since only H2 and H1 are needed.

我们观察到证明项引用了 H3。因此，证明不是最简单的，因为只需要 H2 和 H1。

It turns out that the proof goes through the proof obligation P 3, even though it is not required to do so. The following tree drawing describes all the goals that eauto has been going through.

事实证明，证明经过了证明义务 P 3，尽管不需要这样做。以下树状图描述了 eauto 经历的所有目标。

```
|5|4||3||2||1||0| -- below, tabulation indicates the depth

[P 2]
-> [P 3]
-> [P 4]
-> [P 5]
-> [P 6]
-> [P 7]
-> [P 5]
-> [P 4]
-> [P 5]
-> [P 3]
-> [P 3]
-> [P 4]
-> [P 5]
-> [P 3]
-> [P 2]
-> [P 3]
-> [P 1]
-> [P 2]
-> [P 3]
-> [P 4]
-> [P 5]
-> [P 3]
-> [P 2]
-> [P 3]
-> [P 1]
-> [P 1]
-> [P 2]
-> [P 3]
-> [P 1]
-> [P 0]
-> !! Done !!
```

The first few lines read as follows. To prove P 2, eauto 5 has first tried to apply H3, producing the subgoal P 3. To solve it, eauto has tried again to apply H3, producing the goal P 4.

前几行的含义如下。要证明 P 2，eauto 5 首先尝试应用 H3，产生子目标 P 3。为了求解它，eauto 再次尝试应用 H3，产生目标 P 4。

Similarly, the search goes through P 5, P 6 and P 7. When reaching P 7, the tactic eauto 0 is called but as it is not allowed to try and apply any lemma, it fails. So, we come back to the goal P 6, and try this time to apply hypothesis H2, producing the subgoal P 5. Here again, eauto 0 fails to solve this goal.

同样，搜索经过了 P 5、P 6 和 P 7。当到达 P 7 时，会调用策略 eauto 0，但由于不允许尝试应用任何引理，它失败了。因此，我们回到目标 P 6，这次尝试应用假设 H2，产生子目标 P 5。同样，eauto 0 未能求解这个目标。

The process goes on and on, until backtracking to P 3 and trying to apply H3 three times in a row, going through P 2 and P 1 and P 0. This search tree explains why eauto came up with a proof term starting with an application of H3.

这个过程一直持续下去，直到回溯到 P 3 并连续三次尝试应用 H3，经过 P 2、P 1 和 P 0。这个搜索树解释了为什么 eauto 得出了以应用 H3 开头的证明项。

## Adding Hints

## 添加提示

By default, auto (and eauto) only tries to apply the hypotheses that appear in the proof context. There are two possibilities for telling auto to exploit a lemma that have been proved previously: either adding the lemma as an assumption just before calling auto, or adding the lemma as a hint, so that it can be used by every calls to auto.

默认情况下，auto（和 eauto）只尝试应用证明上下文中出现的假设。有两种方法可以告诉 auto 利用之前证明过的引理：要么在调用 auto 之前将引理作为假设添加，要么将引理作为提示添加，以便每次调用 auto 都可以使用它。

The first possibility is useful to have auto exploit a lemma that only serves at this particular point. To add the lemma as hypothesis, one can type generalize mylemma; intros, or simply lets: mylemma (the latter requires LibTactics.v).

第一种方法适用于让 auto 利用仅在特定点起作用的引理。要将引理作为假设添加，可以键入 generalize mylemma; intros，或者简单地使用 lets: mylemma（后者需要 LibTactics.v）。

The second possibility is useful for lemmas that need to be exploited several times. The syntax for adding a lemma as a hint is Hint Resolve mylemma. For example:

第二种方法适用于需要多次利用的引理。将引理作为提示添加的语法是 Hint Resolve mylemma。例如：

```
Lemma nat_le_refl : (x:nat), x ≤ x.
Proof. apply le_n. Qed.

Hint Resolve nat_le_refl.
```

A convenient shorthand for adding all the constructors of an inductive datatype as hints is the command Hint Constructors mydatatype.

将归纳数据类型的所有构造函数作为提示添加的便捷简写是命令 Hint Constructors mydatatype。

Warning: some lemmas, such as transitivity results, should not be added as hints as they would very badly affect the performance of proof search. The description of this problem and the presentation of a general work-around for transitivity lemmas appear further on.

警告：某些引理，例如传递性结果，不应添加为提示，因为它们会严重影响证明搜索的性能。关于此问题的描述以及针对传递性引理的一般解决方案将在后面介绍。

## Integration of Automation in Tactics

## 将自动化集成到策略中

The library "LibTactics" introduces a convenient feature for invoking automation after calling a tactic. In short, it suffices to add the symbol star (*) to the name of a tactic. For example, apply* H is equivalent to apply H; auto_star, where auto_star is a tactic that can be defined as needed.

库 "LibTactics" 引入了一个方便的功能，用于在调用策略后调用自动化。简而言之，只需在策略名称后添加星号（*）符号即可。例如，apply* H 等同于 apply H; auto_star，其中 auto_star 是一个可根据需要定义的策略。

The definition of auto_star, which determines the meaning of the star symbol, can be modified whenever needed. Simply write:

auto_star 的定义决定了星号符号的含义，可以随时修改。只需编写：

```
Ltac auto_star ::= a_new_definition.
```

Observe the use of ::= instead of :=, which indicates that the tactic is being rebound to a new definition. So, the default definition is as follows.

请注意使用 ::= 而不是 :=，这表示策略正在重新绑定到新定义。因此，默认定义如下。

```
Ltac auto_star ::= try solve [ jauto ].
```

Nearly all standard Coq tactics and all the tactics from "LibTactics" can be called with a star symbol. For example, one can invoke `subst *`, `destruct * H`, `inverts * H`, `lets * I: H x`, `specializes * H x`, and so on.. There are two notable exceptions. The tactic `auto *` is just another name for the tactic `auto_star`. And the tactic `apply * H` calls `eapply H` (or the more powerful `applys H` if needed), and then calls `auto_star`. Note that there is no `eapply * H` tactic, use `apply * H` instead.

几乎所有标准 Coq 策略和 "LibTactics" 中的所有策略都可以带星号符号调用。例如，可以调用 `subst *`、`destruct * H`、`inverts * H`、`lets * I: H x`、`specializes * H x` 等等。有两个显著的例外。策略 `auto *` 只是策略 `auto_star` 的另一个名称。而策略 `apply * H` 调用 `eapply H`（或在需要时更强大的 `applys H`），然后调用 `auto_star`。请注意，没有 `eapply * H` 策略，请改用 `apply * H`。

In large developments, it can be convenient to use two degrees of automation. Typically, one would use a fast tactic, like `auto`, and a slower but more powerful tactic, like `jauto`. To allow for a smooth coexistence of the two forms of automation, `LibTactics.v` also defines a "tilde" version of tactics, like `apply~ H`, `destruct~ H`, `subst~`, `auto~` and so on. The meaning of the tilde symbol is described by the `auto_tilde` tactic, whose default implementation is `auto`.

在大型开发中，使用两种自动化程度可能很方便。通常，人们会使用快速策略，如 `auto`，以及较慢但更强大的策略，如 `jauto`。为了允许两种自动化形式平滑共存，`LibTactics.v` 还定义了策略的 "波浪号" 版本，如 `apply~ H`、`destruct~ H`、`subst~`、`auto~` 等等。波浪号符号的含义由 `auto_tilde` 策略描述，其默认实现是 `auto`。

```
Ltac auto_tilde ::= auto.
```

In the examples that follow, only `auto_star` is needed.

在接下来的示例中，只需要 `auto_star`。

An alternative, possibly more efficient version of `auto_star` is the following:

`auto_star` 的另一种可能更高效的版本如下：

```
Ltac auto_star ::= try solve eassumption | auto | jauto .
```

With the above definition, `auto_star` first tries to solve the goal using the assumptions; if it fails, it tries using `auto`, and if this still fails, then it calls `jauto`. Even though `jauto` is strictly stronger than `eassumption` and `auto`, it makes sense to call these tactics first, because, when they succeed, they save a lot of time, and when they fail to prove the goal, they fail very quickly.

根据上述定义，`auto_star` 首先尝试使用假设求解目标；如果失败，它尝试使用 `auto`，如果这仍然失败，则调用 `jauto`。尽管 `jauto` 严格强于 `eassumption` 和 `auto`，但首先调用这些策略是有意义的，因为当它们成功时，可以节省大量时间，当它们未能证明目标时，它们会非常快地失败。

## Example Proofs using Automation

## 使用自动化的示例证明

Let's see how to use proof search in practice on the main theorems of the "Software Foundations" course, proving in particular results such as determinism, preservation and progress.

让我们看看如何在实践中使用证明搜索来处理 "Software Foundations" 课程的主要定理，特别是证明确定性、保存性和进度等结果。

### Determinism

### 确定性

```
Module DeterministicImp.
Import Imp.
```

Recall the original proof of the determinism lemma for the IMP language, shown below.

回顾下面所示的 IMP 语言确定性引理的原始证明。

```
Theorem ceval_deterministic: c st st1 st2,
  st = [ c ] st1 ->
  st = [ c ] st2 ->
  st1 = st2.
Proof.
  intros c st st1 st2 E1 E2.
  generalize dependent st2.
  (induction E1); intros st2 E2; inversion E2; subst.
- (* E_Skip *) reflexivity.
- (* E_Ass *) reflexivity.
- (* E_Seq *)
  assert (st' = st'0) as EQ1.
  { (* Proof of assertion *) apply IHE1_1; assumption. }
  subst st'0.
  apply IHE1_2. assumption.
(* E_IfTrue *)
- (* b1 reduces to true *)
  apply IHE1. assumption.
- (* b1 reduces to false (contradiction) *)
  rewrite H in H5. inversion H5.
(* E_IfFalse *)
- (* b1 reduces to true (contradiction) *)
  rewrite H in H5. inversion H5.
- (* b1 reduces to false *)
  apply IHE1. assumption.
(* E_WhileFalse *)
- (* b1 reduces to true *)
  reflexivity.
- (* b1 reduces to false (contradiction) *)
  rewrite H in H2. inversion H2.
(* E_WhileTrue *)
- (* b1 reduces to true (contradiction) *)
  rewrite H in H4. inversion H4.
- (* b1 reduces to false *)
  assert (st' = st'0) as EQ1.
  { (* Proof of assertion *) apply IHE1_1; assumption. }
  subst st'0.
  apply IHE1_2. assumption.
Qed.
```

Exercise: rewrite this proof using auto whenever possible. (The solution uses auto 9 times.)

练习：尽可能使用 auto 重写此证明。（解决方案使用了 9 次 auto。）

```
Theorem ceval_deterministic': c st st1 st2,
  st =[ c ] st1 ->
  st =[ c ] st2 ->
  st1 = st2.
Proof.
(* FILL IN HERE *) admit.
Admitted.
```

In fact, using automation is not just a matter of calling auto in place of one or two other tactics. Using automation is about rethinking the organization of sequences of tactics so as to minimize the effort involved in writing and maintaining the proof. This process is eased by the use of the tactics from LibTactics.v. So, before trying to optimize the way automation is used, let's first rewrite the proof of determinism:

事实上，使用自动化不仅仅是用 auto 替换一两个其他策略的问题。使用自动化是关于重新思考策略序列的组织，以最大限度地减少编写和维护证明所需的精力。使用 LibTactics.v 中的策略可以简化这一过程。因此，在尝试优化自动化的使用方式之前，让我们先重写确定性的证明：

- use introV H instead of intros x H,
- use gen x instead of generalize dependent x,

- 使用 introV H 代替 intros x H，
- 使用 gen x 代替 generalize dependent x，



- 使用 inverts H 代替 inversion H；subst，
- 使用 tryfalse 处理矛盾，并消除 beval st b1 = true 和 beval st b1 = false 同时出现在上下文中的情况。

```coq
Theorem ceval_deterministic'': c st st1 st2,
  st =[ c ] st1 ->
  st =[ c ] st2 ->
  st1 = st2.
Proof.
  introv E1 E2. gen st2.
  induction E1; intros; inverts E2; tryfalse.
  - auto.
  - auto.
  - assert (st' = st'0). auto. subst. auto.
  - auto.
  - auto.
  - assert (st' = st'0). auto. subst. auto.
Qed.
```

要获得简洁整洁的证明脚本，我们必须删除 assert (st' = st'0) 的调用。这样的策略调用并不理想，因为它引用了名称自动生成的某些变量。这类策略往往非常脆弱。策略 assert (st' = st'0) 用于断言我们希望从归纳假设中推导出的结论。因此，与其显式地陈述这个结论，不如请 Coq 实例化归纳假设，利用自动化来确定如何实例化它。策略 forwards（在 LibTactics.v 中描述）正好有助于实例化一个事实。那么，让我们看看它在我们的示例中是如何工作的。

```coq
Theorem ceval_deterministic''': c st st1 st2,
  st =[ c ] st1 ->
  st =[ c ] st2 ->
  st1 = st2.
Proof.
  (* Let's replay the proof up to the assert tactic. *)
  introv E1 E2. gen st2.
  induction E1; intros; inverts E2; tryfalse.
  - auto.
  - auto.
  (* We duplicate the goal for comparing different proofs. *)
  - dup 4.
  (* The old proof: *)
  + assert (st' = st'0). apply IHE1_1. apply H1.
    (* produces H: st' = st'0. *) skip.
  (* The new proof, without automation: *)
  + forwards: IHE1_1. apply H1.
    (* produces H: st' = st'0. *) skip.
  (* The new proof, with automation: *)
  + forwards: IHE1_1. eauto.
    (* produces H: st' = st'0. *) skip.
  (* The new proof, with integrated automation: *)
  + forwards*: IHE1_1.
    (* produces H: st' = st'0. *) skip.
Abort.
```

要完善证明脚本，只需使用星号将对 auto 的调用因式化。这样，确定性的证明就可以重写为仅 4 行，且包含不超过 10 个策略。

```coq
Theorem ceval_deterministic'''': c st st1 st2,
  st =[ c ] st1 ->
  st =[ c ] st2 ->
  st1 = st2.
Proof.
  introv E1 E2. gen st2.
  induction E1; intros; inverts* E2; tryfalse.
  - forwards*: IHE1_1. subst*.
  - forwards*: IHE1_1. subst*.
Qed.
End DeterministicImp.
```

## STLC 的保存性

为了探讨如何自动化保存性引理的证明，我们先导入陈述该引理所需的定义。

```coq
Set Warnings "-notation-overridden,-parsing".
From PLF Require Import StlcProp.
Module PreservationProgressStlc.
Import STLC.
Import STLCProp.
```

请参考下面展示的 STLC 保存性证明。该证明已经通过三点机制使用了 eauto。

```coq
Theorem preservation : t t' T,
  has_type empty t T ->
  t --> t' ->
  has_type empty t' T.
Proof with eauto.
  remember (@empty ty) as Gamma.
  intros t t' HT. generalize dependent t'.
  (induction HT); intros t' HE; subst Gamma.
  - (* T_Var *)
    inversion HE.
  - (* T_Abs *)
    inversion HE.
  - (* T_App *)
    inversion HE; subst...
    (* The ST_App1 and ST_App2 cases are immediate by induction, and *)
    (* auto takes care of them *)
    + (* ST_AppAbs *)
      apply substitution_preserves_typing with T11...
      inversion HT1...
  - (* T_True *)
    inversion HE.
  - (* T_False *)
    inversion HE.
  - (* T_If *)
    inversion HE; subst...
Qed.
```

练习：使用 LibTactics 中的策略重写此证明，并使用星号而非三点符号来调用自动化。更具体地说，利用策略 inverts* 和 applies*，在调用 inverts 或 applies 之后调用 auto*。解答只有三行长。

```coq
Theorem preservation' : t t' T,
  has_type empty t T ->
  t --> t' ->
  has_type empty t' T.
Proof.
  (* FILL IN HERE *) admit.
Admitted.
```

## STLC 的进展性

请参考进展性定理的证明。

```coq
Theorem progress : t T,
  has_type empty t T ->
  value t \/ t --> t'.
Proof with eauto.
  intros t T Ht.
  remember (@empty ty) as Gamma.
  (induction Ht); subst Gamma...
  - (* T_Var *)
    inversion H.
  - (* T_App *)
    destruct IHHt1...
    + (* t1 is a value *)
      destruct IHHt2...
      * (* t2 is a value *)
        inversion H; subst; try solve_by_invert.
        ([X0:=t2]t)...
      * (* t2 steps *)
        destruct t2 as [t2' Hstep]. (app t1 t2')...
    + (* t1 steps *)
      destruct H as [t1' Hstep]. (app t1' t2)...
  - (* T_If *)
    right. destruct IHHt1...
    destruct t1; try solve_by_invert....
    inversion H. (test x0 t2 t3)...
Qed.
```

练习：优化上述证明。提示：使用 destruct* 和 inverts*。解答可容纳在 10 行短行中。

```coq
Theorem progress' : t T,
  has_type empty t T ->
  value t \/ t', t --> t'.
Proof.
  (* FILL IN HERE *) admit.
Admitted.
End PreservationProgressStlc.
```

## 大步与小步

```coq
From PLF Require Import Smallstep.
Require Import Program.
Module Semantics.
```

请参考将小步归约判断与大步归约判断相关联的证明。

```coq
Theorem multistep__eval : t v,
  normal_form_of t v -> n, v = C n t ==> n.
Proof.
  intros t v Hnorm.
  unfold normal_form_of in Hnorm.
  inversion Hnorm as [Hs Hnf]; clear Hnorm.
  rewrite nf_same_as_value in Hnf. inversion Hnf. clear Hnf.
  n. split. reflexivity.
  induction Hs; subst.
  - (* multi_refl *)
    apply E_Const.
  - (* multi_step *)
    eapply step__eval. eassumption. apply IHs. reflexivity.
Qed.
```

我们的目标是优化上述证明。通常将归纳隔离到单独的引理中会更容易。因此，我们将首先证明一个中间结果，该结果由正在进行归纳的判断组成。

练习：使用策略 introv、induction 和 subst，以及 apply* 证明以下结果。解答可容纳在 3 行短行中。

```coq
Theorem multistep__eval_ind : t v,
  t -->* v -> n, C n = v -> t ==> n.
Proof.
  (* FILL IN HERE *) admit.
Admitted.
```

练习：使用上述引理，简化 multistep__eval 结果的证明。你应该使用策略 introv、inverts、split* 和 apply*。解答可容纳在 2 行中。

```coq
Theorem multistep_eval' : t v,
  normal_form_of t v -> n, v = C n t ==> n.
Proof.
  (* FILL IN HERE *) admit.
Admitted.
```

如果我们试图将两个证明合并为一个，很可能会失败，因为 induction 策略存在局限性。确实，当该策略应用于参数未归约为变量的属性（例如 t -->* (C n)）时，它会丢失信息。因此，你需要使用名为 dependent induction 的更强大策略。（该策略仅在导入 Program 库后可用，如我们上面所做。）

练习：证明引理 multistep_eval，而不调用引理 multistep_eval_ind，即内联 multistep_eval_ind 中涉及的归纳证明，使用策略 dependent induction 代替 induction。解答可容纳在 6 行中。

```coq
Theorem multistep_eval' : t v,
  normal_form_of t v -> n, v = C n t ==> n.
Proof.
  (* FILL IN HERE *) admit.
Admitted.
```

结束 Semantics。

## STLCRef 的保存性

```coq
From Coq Require Import omega.Omega.
From PLF Require Import References.
Import STLCRef.
Require Import Program.
Module PreservationProgressReferences.
Hint Resolve store_weakening extends_refl.
```

STLCRef 的保存性证明可在 References 章节中找到。优化后的证明脚本短了一倍多。以下材料解释了如何构建优化后的证明脚本。保存性定理的优化后证明脚本将随后出现。

```coq
Theorem preservation : ST t t' T st st',
  has_type empty ST t T ->
  store_well_typed ST st ->
  t / st --> t' / st' ->
  ST',
  (extends ST' ST
  has_type empty ST' t' T
  store_well_typed ST' st').
Proof.
  (* old: Proof. with eauto using store_weakening, extends_refl.
  new: Proof., and the two lemmas are registered as hints
  before the proof of the lemma, possibly inside a section in
  order to restrict the scope of the hints. *)
```



```
remember (@empty ty) as Gamma. intro Ht. gen t'.
induction Ht; intro HST Hstep;
(* old: subst; try solve_by_invert; inversion Hstep; subst; try
(eauto using store_weakening, extends_refl).
new: subst Gamma; inverts Hstep; eauto.
We want to be more precise on what exactly we substitute,
and we do not want to call try solve_by_invert which
is way too slow. *)
subst Gamma; inverts Hstep; eauto.

(* T_App *)
- (* ST_AppAbs *)
(* old:
exists ST. inversion Ht1; subst.
split; try split... eapply substitution_preserves_typing... *)
(* new: we use inverts in place of inversion and splits* to
split the conjunction, and applys* in place of apply... *)
ST. inverts Ht1. splits*. applys* substitution_preserves_typing.

- (* ST_App1 *)
(* old:
eapply IHHt1 in H0...
inversion H0 as ST' [Hext [Hty Hsty]].
exists ST'... *)
(* new: The tactic eapply IHHt1 in H0... applies IHHt1 to H0.
But H0 is the only thing that IHHt1 could be applied to, so
then eauto can figure this out on its own. The tactic
forwards is used to instantiate all the arguments of IHHt1,
producing existential variables and subgoals when needed. *)
forwards: IHHt1. eauto. eauto.
(* At this point, we need to decompose the hypothesis H that has
just been created by forwards. This is done by the first part
of the preprocessing phase of jauto. *)
jauto_set_hyps; intros.
(* It remains to decompose the goal, which is done by the second
part of the preprocessing phase of jauto. *)
jauto_set_goal; intros.
(* All the subgoals produced can then be solved by eauto. *)
eauto. eauto. eauto.

- (* ST_App2 *)
(* old:
eapply IHHt2 in H5...
inversion H5 as ST' [Hext [Hty Hsty]].
exists ST'... *)
(* new: this time, we need to call forwards on IHHt2,
and we call jauto right away, by writing forwards*,
proving the goal in a single tactic! *)
forwards*: IHHt2.

(* The same trick works for many of the other subgoals. *)
- forwards*: IHHt.
- forwards*: IHHt.
- forwards*: IHHt1.
- forwards*: IHHt2.
- forwards*: IHHt1.
- forwards*: IHHt2.

- (* T_Ref *)
+ (* ST_RefValue *)
(* old:
exists (ST ++ T1::nil).
inversion HST; subst.
split.
apply extends_app.
split.
replace (TRef T1)
with (TRef (store_Tlookup (length st) (ST ++ T1::nil))).
apply T_Loc.
rewrite <- H. rewrite app_length_plus_comm. simpl. omega.
unfold store_Tlookup. rewrite <-
H. rewrite app_nth2; try omega.
rewrite minus_diag. simpl. reflexivity.
apply store_well_typed_app; assumption. *)

(* new: In this proof case, we need to perform an inversion
without removing the hypothesis. The tactic inverts keep
serves exactly this purpose. *)
(ST ++ T1::nil). inverts keep HST. splits.
(* The proof of the first subgoal needs no change *)
apply extends_app.
(* For the second subgoal, we use the tactic applys_eq to avoid
a manual replace before T_loc can be applied. *)
applys_eq T_Loc 1.
(* To justify the inequality, there is no need to call rewrite <-
H,
because the tactic omega is able to exploit H on its own.
So, only the rewriting of app_length and the call to the
tactic omega remain, with a call to simpl to unfold the
definition of app. *)
rewrite app_length. simpl. omega.

(* The next proof case is hard to polish because it relies on the
lemma app_nthl whose statement is not automation-friendly.
We'll come back to this proof case further on. *)
unfold store_Tlookup. rewrite <- H. rewrite* app_nth2.
(* Last, we replace apply ...; assumption with apply* .. *)
rewrite minus_diag. simpl. reflexivity.
apply* store_well_typed_app.

- forwards*: IHt.

- (* T_Deref *)
+ (* ST_DerefLoc *)
(* old:
exists ST. split; try split...
destruct HST as _ Hsty.
replace T11 with (store_Tlookup l ST).
apply Hsty..
inversion Ht; subst... *)
(* new: we start by calling ST and splits*. *)
ST. splits*.
(* new: we replace destruct HST as [_ Hsty] by the following *)
lets [_ Hsty]: HST.
(* new: then we use the tactic applys_eq to avoid the need to
perform a manual replace before applying Hsty. *)
applys_eq* Hsty 1.
(* new: we then can call inverts in place of inversion;subst *)
inverts* Ht.

- forwards*: IIHt.

- (* T_Assign *)
  + (* ST_Assign *)
  (* old:
    exists ST. split; try split...
    eapply assign_pres_store_typing...
    inversion Ht_1; subst... *)
  (* new: simply using nicer tactics *)
  ST. splits*. applys* assign_pres_store_typing. inverts* Ht_1.
  - forwards*: IIHt1.
  - forwards*: IIHt2.
Qed.
```

让我们回到那个难以优化的证明案例。困难在于 nth_eq_last 的陈述，其形式为 nth (length l) (l ++ x::nil) d = x。这个引理很难利用，因为它的第一个参数 length l 提到了一个列表 l，该列表必须与 l ++ x::nil 中出现的 l 完全相同。在实践中，第一个参数通常是一个自然数 n，它可以证明等于 length l，但在语法上并不等于 length l。有一个简单的修复方法可以使 nth_eq_last 易于应用：等价地引入中间变量 n，使目标变为 nth n (l ++ x::nil) d = x，并附带一个断言 n = length l。

```
Lemma nth_eq_last' : (A : Type) (l : list A) (x d : A) (n : nat),
  n = length l -> nth n (l ++ x::nil) d = x.
Proof. intros. subst. apply nth_eq_last. Qed.
```

保存定理中关于 ref 的证明案例随后变得容易证明得多，因为 rewrite nth_eq_last' 现在可以成功。

```
Lemma preservation_ref : (st:store) (ST : store_ty) T1,
  length ST = length st ->
  Ref T1 = Ref (store_Tlookup (length st) (ST ++ T1::nil)).
Proof.
intros. dup.

(* A first proof, with an explicit unfold *)
unfold store_Tlookup. rewrite* nth_eq_last'.

(* A second proof, with a call to fequal *)
fequal. symmetry. apply* nth_eq_last'.
Qed.
```

接下来总结优化后的保存证明。

```
Theorem preservation' : ST t t' T st st',
  has_type empty ST t T ->
  store_well_typed ST st ->
  t / st --> t' / st' ->
ST',
(extends ST' ST
  has_type empty ST' t' T
  store_well_typed ST' st').
Proof.
  remember (@empty ty) as Gamma. intro Ht. gen t'.
  induction Ht; intro HST Hstep; subst Gamma; inverts Hstep; eauto.
  - ST. inverts Ht1. splits*. applies* substitution_preserves_typing.
  - forwards*: IAHt1.
  - forwards*: IAHt2.
  - forwards*: IAHt.
  - forwards*: IAHt.
  - forwards*: IAHt1.
  - forwards*: IAHt2.
  - forwards*: IAHt1.
  - forwards*: IAHt2.
  - (ST ++ T1::nil). inverts keep HST. splits.
    apply extends_app.
    applies_eq T_Loc 1.
    rewrite app_length. simpl. omega.
    unfold store_Tlookup. rewrite* nth_eq_last'.
    apply* store_well_typed_app.
  - forwards*: IAHt.
  - ST. splits*. lets [ Hsty]: HST.
    applies_eq* Hsty l. inverts* Ht.
    forwards*: IAHt.
  - ST. splits*. applies* assign_pres_store_typing. inverts* Ht1.
  - forwards*: IAHt1.
  - forwards*: IAHt2.
Qed.
```

## STLCRef 的进展

STLCRef 的进展证明可以在 References 章节中找到。同样，优化后的证明脚本大约只有原来的一半长度。

```
Theorem progress : ST t T st,
  has_type empty ST t T ->
  store_well_typed ST st ->
  (value t \/ t st', t / st --> t' / st').
Proof.
  intro Ht HST. remember (@empty ty) as Gamma.
  induction Ht; subst Gamma; tryfalse; try solve [left*].
  - right. destruct* IAHt1 as [K[]].
    inverts K; inverts Ht1.
    destruct* IAHt2.
  - right. destruct* IAHt as [K[]].
    inverts K; try solve [inverts Ht]. eauto.
  - right. destruct* IAHt as [K[]].
    inverts K; try solve [inverts Ht]. eauto.
  - right. destruct* IAHt1 as [K[]].
    inverts K; try solve [inverts Ht1].
    destruct* IAHt2 as [M[]].
    inverts M; try solve [inverts Ht2]. eauto.
  - right. destruct* IHt1 as [K].
    inverts K; try solve [inverts Ht1]. destruct* IAHt2.
  - right. destruct* IHHt.
  - right. destruct* IHHt as [K].
    inverts K; inverts Ht as M.
    inverts HST as N. rewrite* N in M.
  - right. destruct* IHHt1 as [K].
    destruct* IAHt2.
    inverts K; inverts Ht1 as M.
    inverts HST as N. rewrite* N in M.

Qed.

End PreservationProgressReferences.
```

## 子类型

```
From PLF Require Sub.
Module SubtypingInversion.
Import Subt.
```

考虑在带有子类型的类型系统中，抽象的类型判断的反演引理。

```
Lemma abs_arrow : x S1 s2 T1 T2,
  has_type empty (abs x S1 s2) (Arrow T1 T2) ->
  subtype T1 S1 ->
  has_type (update empty x S1) s2 T2.
Proof with eauto.
intros x S1 s2 T1 T2 Hty.
apply typing_inversion_abs in Hty.
destruct Hty as [S2 [Hsub Hty]].
apply sub_inversion_arrow in Hsub.
destruct Hsub as [U1 [U2 [Heq [Hsub1 Hsub2]]]].
inversion Heq; subst...
Qed.
```

练习：使用 intro、lets 和 inverts* 优化证明脚本。特别是，你会发现将模式 apply K in H. destruct H as I 替换为 lets I : K H 很有用。解决方案只需 3 行。

```
Lemma abs_arrow' : x S1 s2 T1 T2,
  has_type empty (abs x S1 s2) (Arrow T1 T2) ->
  subtype T1 S1 ->
  has_type (update empty x S1) s2 T2.
Proof.
(* FILL IN HERE *) admit.
Admitted.
End SubtypingInversion.





## 证明搜索的高级主题

### 以正确的方式陈述引理

由于其深度优先策略，`eauto` 随着搜索深度增加可能会变得指数级缓慢，即使存在简短的证明。一般来说，为了使证明搜索运行得相当快，应避免使用大于 5 或 6 的搜索深度。此外，应尽量减少适用引理的数量，并且通常应首先放置那些证明能有效实例化存在变量的假设。

事实上，`eauto` 能够解决某些目标的能力实际上取决于陈述假设的顺序。这一点通过以下示例说明，其中 `P` 是自然数的一个属性。该属性是这样的：只要存在至少一个不为零的 `m` 使得 `P m` 成立，那么对于任何 `n`，`P n` 都成立。目标是证明 `P 2` 蕴含 `P 1`。当关于 `P` 的假设以 `forall n m, P m -> m <> 0 -> P n` 的形式陈述时，`eauto` 有效。然而，使用 `forall n m, m <> 0 -> P m -> P n` 时，策略 `eauto` 失败。

```
Lemma order_matters_1 : (P : nat->Prop),
  (forall n m, P m -> m <> 0 -> P n) ->
P 2 ->
P 1.
Proof.
eauto. (* Success *)
(* The proof: intros P H K. apply H. apply K. auto. *)
Qed.
```

```
Lemma order_matters_2 : (P : nat->Prop),
  (forall n m, m <> 0 -> P m -> P n) ->
P 5 ->
P 1.
Proof.
eauto. (* Failure *)
(* To understand why, let us replay the previous proof *)
intros P H K.
apply H.
(* The application of eapply has left two subgoals,
   ?X <> 0 and P ?X, where ?X is an existential variable. *)
(* Solving the first subgoal is easy for eauto: it suffices
   to instantiate ?X as the value 1, which is the simplest
   value that satisfies ?X <> 0. *)
eauto.
(* But then the second goal becomes P 1, which is where we
   started from. So, eauto gets stuck at this point. *)
Abort.
```

理解这一点非常重要：假设 `forall n m, P m -> m <> 0 -> P n` 是 eauto 友好的，而 `forall n m, m <> 0 -> P m -> P n` 则完全不是。猜测一个使得 `P m` 成立的 `m` 值，然后检查 `m <> 0` 是否成立，效果很好，因为使得 `P m` 成立的 `m` 值很少。因此，`eauto` 很可能找到正确的那个。另一方面，猜测一个使得 `m <> 0` 的 `m` 值，然后检查 `P m` 是否成立，效果不好，因为有许多 `m` 值满足 `m <> 0` 但不满足 `P m`。

## 证明搜索期间定义的展开

在正式开发中，通常鼓励使用中间定义，因为这通常会导致更简洁、更易读的陈述。然而，定义可能会使自动化证明变得稍微困难一些。问题是，证明搜索机制不太明显地知道何时需要展开定义。请注意，一种在调用证明搜索之前展开所有定义的天真策略无法扩展到大型证明，因此我们避免使用它。本节介绍了一些在调用证明搜索之前避免手动展开定义的技术。

为了说明定义的处理，让 `P` 成为自然数上的一个抽象属性，并让 `myFact` 成为一个表示命题 `P x` 对于任何小于或等于 3 的 `x` 成立的定义。

```
Axiom P : nat -> Prop.
Definition myFact := forall x, x <= 3 -> P x.
```

在假设 `P x` 对于任何 `x` 都成立的前提下，证明 `myFact` 应该是平凡的。然而，除非我们显式展开 `myFact` 的定义，否则 `auto` 无法证明它。

```
Lemma demo_hint_unfold_goal_1 :
  (forall x, P x) ->
  myFact.
Proof.
  auto. (* Proof search doesn't know what to do, *)
  unfold myFact. auto. (* unless we unfold the definition. *)
  Qed.
```

为了自动化展开作为证明义务出现的定义，可以使用命令 `Hint Unfold myFact` 来告诉 Coq，每当 `myFact` 出现在目标中时，它应该始终尝试展开 `myFact`。

```
Hint Unfold myFact.
```

这次，自动化能够看穿 `myFact` 的定义。

```
Lemma demo_hint_unfold_goal_2 :
  (forall x, P x) ->
  myFact.
Proof. auto. Qed.
```

然而，`Hint Unfold` 机制仅适用于展开出现在目标中的定义。一般来说，证明搜索不会展开上下文中的定义。例如，假设我们想要在假设 `True -> myFact` 的前提下证明 `P 3` 成立。

```
Lemma demo_hint_unfold_context_1 :
  (True -> myFact) ->
  P 3.
Proof.
intros.
auto. (* fails *)
unfold myFact in *. auto. (* succeeds *)
Qed.
```

之前的规则实际上有一个例外：如果假设可以直接应用于当前目标，则出现在假设中的常量会自动展开。例如，`auto` 可以证明 `myFact -> P 3`，如下所示。

```
Lemma demo_hint_unfold_context_2 :
  myFact ->
  P 3.
Proof. auto. Qed.
```

## 证明荒谬目标的自动化

在本节中，我们将看到，以否定结尾的引理通常作为提示不太有用，而结论为 `False` 的引理可以作为有用的提示，但拥有太多此类引理会使证明搜索效率低下。我们还将看到解决效率问题的一个实际权宜之计。

考虑以下引理，它断言小于或等于 3 的数不大于 3。

```
Parameter le_not_gt : forall x,
  (x <= 3) ->
  ~(x > 3).
```

或者，可以陈述大于 3 的数不小于或等于 3。

```
Parameter gt_not_le : forall x,
  (x > 3) ->
  ~(x <= 3).
```

事实上，这两个陈述都等同于第三个陈述，即 `x <= 3` 和 `x > 3` 是矛盾的，因为它们蕴含 `False`。

```
Parameter le_gt_false : forall x,
  (x <= 3) ->
  (x > 3) ->
  False.
```

以下调查旨在找出这三个陈述中哪个相对于证明自动化最方便。以下材料被包含在一个 Section 中，以限制我们添加的提示的范围。换句话说，在 section 结束后，section 内添加的提示将不再生效。

```
Section DemoAbsurd1.
```

让我们尝试将第一个引理 `le_not_gt` 添加为提示，并看看我们是否能证明命题 `forall x, x <= 3 /\ x > 3` 是荒谬的。

```
Hint Resolve le_not_gt.
```

```
Lemma demo_auto_absurd_1 :
  (forall x, x <= 3 /\ x > 3) ->
  False.
Proof.
  intros. jauto_set. (* decomposes the assumption *)
  (* debug *) eauto. (* does not see that le_not_gt could apply *)
  eapply le_not_gt. eauto. eauto.
Qed.
```

引理 `gt_not_le` 与 `le_not_gt` 对称，因此不会更好。第三个引理 `le_gt_false` 是一个更有用的提示，因为它结论为 `False`，因此当当前目标为 `False` 时，证明搜索会尝试应用它。

```
Hint Resolve le_gt_false.

Lemma demo_auto_absurd_2 :
  (forall x, x <= 3 /\ x > 3) ->
  False.
Proof.
  dup.

(* detailed version: *)
  intros. jauto_set. (* debug *) eauto.

(* short version: *)
  jauto.
Qed.
```

总结，形式为 `H1 → H2 → False` 的引理比 `H1 → ¬ H2` 作为提示要有效得多，尽管这两个陈述在否定符号 `¬` 的定义下是等价的。

话虽如此，应谨慎将结论为 `False` 的引理添加为提示。原因是，每当达到目标 `False` 时，证明搜索机制可能会在应用合适的提示之前，先尝试应用所有结论为 `False` 的提示。

```
End DemoAbsurd1.
```

将结论为 `False` 的引理添加为提示，在局部上可以是一个非常有效的解决方案。然而，这种方法对于全局提示来说无法扩展。对于大多数实际应用，给出要用于推导矛盾的引理名称是合理的。策略 `false H` 由 Libfacts 提供，用于此目的：`false H` 将目标替换为 `False` 并调用 `eapply H`。其行为如下所述。请注意，三个陈述 `le_not_gt`、`gt_not_le` 或 `le_gt_false` 中的任何一个都可以使用。

```
Lemma demo_false : forall x,
  (x <= 3) ->
  (x > 3) ->
  4 = 5.
Proof.
  intros. dup 4.

(* A failed proof: *)
  - false. eapply le_gt_false.
  + auto. (* here, auto does not prove ?x <= 3 by using H but
    by using the lemma le_refl : forall x, x <= x. *)
```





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





## Ring

与 omega 相比，ring 策略增加了对乘法的支持，但放弃了对不等式进行推理的能力。此外，它仅支持整数（类型 Z），而不支持自然数（类型 nat）。下面是一个使用 ring 的示例。

```
Require Import ZArith.
Module RingDemo.
  Open Scope Z_scope.
  (* Arithmetic symbols are now interpreted in Z *)

  Lemma ring_demo : (x y z : Z),
    x * (y + z) - z * 3 * x
    = x * y - 2 * x * z.
  Proof. intros. ring. Qed.

End RingDemo.
```

## Congruence

congruence 策略能够利用证明上下文中的等式，自动执行建立目标所需的重写操作。它比 subst 策略略强一些，subst 只能处理形式为 x = e 的等式，其中 x 是变量，e 是表达式。

```
Lemma congruence_demo_1 :
  (f : nat->nat->nat) (g h : nat->nat) (x y z : nat),
  f (g x) (g y) = z ->
  2 = g x ->
  g y = h z ->
  f 2 (h z) = z.
Proof. intros. congruence. Qed.
```

此外，congruence 能够利用全称量化的等式，例如 ∀ a, g a = h a。

```
Lemma congruence_demo_2 :
  (f : nat->nat->nat) (g h : nat->nat) (x y z : nat),
  ( a, g a = h a) ->
  f (g x) (g y) = z ->
  g x = 2 ->
  f 2 (h y) = z.
Proof. congruence. Qed.
```

下面是一个 congruence 非常有用的示例。

```
Lemma congruence_demo_4 : (f g : nat->nat),
  ( a, f a = g a) ->
  f (g (g 2)) = g (f (f 2)).
Proof. congruence. Qed.
```

如果目标蕴含一个与证明上下文中可用的不等式相矛盾的等式，congruence 策略能够证明矛盾。

```
Lemma congruence_demo_3 :
  (f g h : nat->nat) (x : nat),
  ( a, f a = h a) ->
  g x = f x ->
  g x = h x ->
  g x <> h x ->
  False.
Proof. congruence. Qed.
```

congruence 的优势之一是它是一个非常快速的策略。因此，在可能有帮助的地方不应犹豫调用它。

## Summary

让我们总结一下可用的主要自动化策略。

- `auto` 自动应用 reflexivity、assumption 和 apply。
- `eauto` 此外尝试 eapply，特别是可以实例化结论中的存在量化。
- `iauto` 在 eauto 的基础上增加了对否定、合取和析取的支持。然而，其对析取的支持可能使其变得指数级缓慢。
- `jauto` 在 eauto 的基础上增加了对否定、合取以及假设开头处存在量化的支持。
- `congruence` 有助于对等式和不等式进行推理。
- `omega` 证明带有等式和不等式的算术目标，但不支持乘法。
- `ring` 证明带有乘法的算术目标，但不支持不等式。

为了适当设置自动化，请牢记以下经验法则：

- 自动化关乎平衡：自动化不足会使证明在变更时不够稳健，而过多的自动化则会使证明在出错时非常难以修复。
- 如果一个引理不是目标导向的（即，其中一些变量不出现在其结论中），则需要对前提进行排序，使得证明前面的前提能最大程度地提高正确实例化那些不出现在结论中的变量的机会。
- 结论为 False 的引理应仅作为局部提示添加，即作为当前节中的提示。
- 传递性引理绝不应被视为提示；如果确实需要自动化传递性推理，则需要设置一个 Extern Hint。
- 定义通常需要伴随一个 Hint Unfold。

成为自动化这门黑艺术的大师当然需要一定的投入，但这项投入将很快得到回报。

## PE

### PARTIAL EVALUATION

(* Chapter written and maintained by Chung-chieh Shan *)

Equiv 章节将常量折叠作为程序转换的一个示例引入，并证明了它保持程序的语义。常量折叠作用于显式常量，例如 ANum 表达式。例如，它将命令 Y ::= 3 + 1 简化为命令 Y ::= 4。然而，它不会沿数据流传播已知常量。例如，它不会将序列

```
X ::= 3;; Y ::= X + 1
```

简化为

```
X ::= 3;; Y ::= 4
```

因为它在处理到 Y 时会忘记 X 是 3。

我们自然会希望增强常量折叠，使其传播已知常量并利用它们来简化程序。这样做构成了一种初步的部分求值。正如我们将看到的，部分求值之所以如此命名，是因为它就像运行程序一样，只是只能评估程序的一部分，因为只知道程序输入的一部分。例如，在不知道 Y 的初始值的情况下，我们只能将程序

```
X ::= 3;; Y ::= (X + 1) - Y
```

简化为

```
X ::= 3;; Y ::= 4 - Y
```

```
From PLF Require Import Maps.
From Coq Require Import Bool.Bool.
From Coq Require Import Arith.Arith.
From Coq Require Import Arith.EqNat.
From Coq Require Import Arith.PeanoNat. Import Nat.
From Coq Require Import omega.Omega.
From Coq Require Import Logic.FunctionalExtensionality.
From Coq Require Import Lists.List.
Import ListNotations.
```

```
From PLF Require Import Smallstep.
From PLF Require Import Imp.
```

## Generalizing Constant Folding

部分求值的起点是表示我们对状态的部分知识。例如，在上面两个赋值之间，部分求值器可能只知道 X 是 3，而对其他任何变量一无所知。

## Partial States

从概念上讲，我们可以将这种部分状态视为类型 string -> option nat（与具体的完整状态的类型 string -> nat 相对）。然而，除了在部分状态中查找和更新单个变量的值之外，我们可能还想比较两个部分状态，以查看它们是否以及在哪里不同，从而处理条件控制流。无法以这种方式比较两个任意函数，因此我们以更具体的格式表示部分状态：作为 string * nat 对的列表。

```
Definition pe_state := list (string * nat).
```

其思想是，一个变量（类型为 string）出现在列表中当且仅当我们知道其当前的 nat 值。因此，`pe_lookup` 函数解释这种具体表示。（如果同一个变量在列表中出现多次，则第一次出现生效，但我们将定义部分求值器以永远不构造这样的 `pe_state`。）

```
Fixpoint pe_lookup (pe_st : pe_state) (V:string) : option nat :=
  match pe_st with
  | [] => None
  | (V',n')::pe_st => if eqb_string V V' then Some n'
                          else pe_lookup pe_st V
end.
```

例如，`empty_pe_state` 表示对每个变量一无所知——即将每个标识符映射到 `None` 的函数。

更一般地说，如果表示 `pe_state` 的列表不包含某个标识符，那么该 `pe_state` 必须将该标识符映射到 `None`。在证明这一事实之前，我们首先定义一个用于处理字符串相等性推理的有用策略。策略 `compare V V'`

意味着对 `eqb_string V V'` 进行情况分析推理。在 `V = V'` 的情况下，该策略将 `V` 替换为 `V'` 贯穿始终。

```
Tactic Notation "compare" ident(i) ident(j) :=
  let H := fresh "H" i j in
  destruct (eqb_stringP i j);
[ subst j | ].
```

```
Theorem pe_domain: pe_st V n,
  pe_lookup pe_st V = Some n ->
  In V (map (fst _ _) pe_st).
Proof. intros pe_st V n H. induction pe_st as [| [V' n'] pe_st].
- (* *) inversion H.
- (* :: *) simpl in H. simpl. compare V V'; auto. Qed.
```

在接下来的内容中，我们将大量使用标准库中的 In 属性，该属性也在 Logic.v 中定义：

```
Print In.
(* ===> Fixpoint In {A:Type} (a: A) (l:list A) : Prop :=
   match l with
   | => False
   | b :: m => b = a \/ In a m
   end
   : forall A : Type, A -> list A -> Prop *)
```

除了我们已经遇到的关于 In 的各种引理之外，下面这个（取自标准库）也将很有用：

```
Check filter_In.
(* ===> filter_In : forall (A : Type) (f : A ->
   bool) (x : A) (l : list A),
   In x (filter f l) <->
   In x l /\ f x = true *)
```

如果类型 A 具有用于测试其元素相等性的 eqb 算子，我们可以计算一个布尔值 inb eqb a l 来测试 In a l 是否成立。

```
Fixpoint inb_eqb {A : Type} (eqb : A -> A -> bool) (a : A) (l : list A) :=
  match l with
  | [] => false
  | a'::l' => eqb a a' || inb eqb a l'
  end.
```

可以很容易地利用 reflect 属性将 inb 与 In 联系起来：

```
Lemma inbP : A : Type, eqb : A->A->bool,
  ( a1 a2, reflect (a1 = a2) (eqb a1 a2)) ->
  a l, reflect (In a l) (inb eqb a l).
Proof.
  intros A eqb beqP a l.
  induction l as [| a' l' IH].
  - constructor. intros [].
  - simpl. destruct (beqP a a').
  + subst. constructor. left. reflexivity.
  + simpl. destruct IH; constructor.
    * right. trivial.
    * intros [H1 | H2]; congruence.
  Qed.
```

## 算术表达式





对算术表达式（aexp）进行部分求值非常简单——它基本上与常量折叠（constant folding，fold_constants_aexp）相同，只是有时部分状态会告诉我们变量的当前值，我们可以将其替换为常量表达式。

```coq
Fixpoint pe_aexp (pe_st : pe_state) (a : aexp) : aexp :=
  match a with
  | ANum n => ANum n
  | AId i =>
      match pe_lookup pe_st i with ( * <----- NEW * )
      | Some n => ANum n
      | None => AId i
      end
  | APlus a1 a2 =>
      match (pe_aexp pe_st a1, pe_aexp pe_st a2) with
      | (ANum n1, ANum n2) => ANum (n1 + n2)
      | (a1', a2') => APlus a1' a2'
      end
  | AMinus a1 a2 =>
      match (pe_aexp pe_st a1, pe_aexp pe_st a2) with
      | (ANum n1, ANum n2) => ANum (n1 - n2)
      | (a1', a2') => AMinus a1' a2'
      end
  | AMult a1 a2 =>
      match (pe_aexp pe_st a1, pe_aexp pe_st a2) with
      | (ANum n1, ANum n2) => ANum (n1 * n2)
      | (a1', a2') => AMult a1' a2'
      end
  end.
```

这个部分求值器会折叠常量，但不应用加法的结合律。

```coq
Example test_pe_aexp1:
pe_aexp [(X,3)] (X + 1 + Y)%imp
== (4 + Y)%imp.
```

```coq
Example test_pe_aexp2:
pe_aexp [(Y,3)] (X + 1 + Y)%imp
== (X + 1 + 3)%imp.
```

那么，pe_aexp 在什么意义上是正确的？定义 pe_aexp 正确性如下是合理的：只要完整状态 st:state 与部分状态 pe_st:pe_state 一致（换句话说，pe_st 赋值的每个变量，st 都赋予相同的值），在 st 中对 a 求值和对 pe_aexp pe_st a 求值会得到相同的结果。这一说法确实成立。

```coq
Definition pe_consistent (st:state) (pe_st:pe_state) :=
  forall n, Some n = pe_lookup pe_st V -> st V = n.
```

```coq
Theorem pe_aexp_correct_weak:
  forall st pe_st a,
  pe_consistent st pe_st ->
  aeval st a = aeval st (pe_aexp pe_st a).
```

```coq
Proof. unfold pe_consistent. intros st pe_st H a.
induction a; simpl;
try reflexivity;
try (destruct (pe_aexp pe_st a1);
destruct (pe_aexp pe_st a2);
destruct IHa1; rewrite IHa2; reflexivity).
(* Compared to fold_constants_aexp_sound,
the only interesting case is AId *)
- (* AId *)
remember (pe_lookup pe_st x) as l. destruct l.
+ (* Some *) rewrite H with (n:=n) by apply Heql. reflexivity.
+ (* None *) reflexivity.
Qed.
```

不过，我们很快希望部分求值器能够删除赋值。例如，它会将

```
X ::= 3;; Y ::= X - Y;; X ::= 4
```

简化为仅

```
Y ::= 3 - Y;; X ::= 4
```

通过将对 X 的赋值推迟到最后来实现。为了完成这种简化，我们需要对

```
pe_aexp [(X,3)] (X - Y)
```

进行部分求值的结果等于 3 - Y 和 _不_ 原始表达式 X - Y。毕竟，将

```
X ::= 3;; Y ::= X - Y;; X ::= 4
```

转换为

```
Y ::= X - Y;; X ::= 4
```

不仅是低效，而且是不正确的。尽管输出表达式 3 - Y 和 X - Y 都满足我们刚刚证明的正确性标准。事实上，如果我们只是定义 pe_aexp pe_st a = a，那么定理 pe_aexp_correct_weak 就会平凡地成立。

相反，我们希望以更强的意义证明 pe_aexp 是正确的：部分求值生成的表达式（aeval st (pe_aexp pe_st a)）的求值不得依赖于完整状态 st 中已在部分状态 pe_st 中指定的那些部分。更精确地说，让我们定义一个函数 pe_override，它用 pe_st 的内容更新 st。换句话说，pe_override 在 st 之上执行 pe_st 中列出的赋值。

```coq
Fixpoint pe_update (st:state) (pe_st:pe_state) : state :=
match pe_st with
| [] => st
| (V,n)::pe_st => t_update (pe_update st pe_st) V n
end.
```

示例 test_pe_update：

```coq
pe_update (Y !-> 1) [(X,3); (Z,2)]
= (X !-> 3 ; Z !-> 2 ; Y !-> 1).
```

尽管 pe_update 操作的是表示 pe_state 的具体列表，但其行为完全由 pe_state 的 pe_lookup 解释定义。

```coq
Theorem pe_update_correct: st pe_st V0,
pe_update st pe_st V0 =
match pe_lookup pe_st V0 with
| Some n => n
| None => st V0
end.
Proof. intros. induction pe_st as [| [V n] pe_st]. reflexivity.
simpl in *. unfold t_update.
compare V0 V; auto. rewrite <- eqb_string_refl; auto. rewrite false_eqb_string; auto. Qed.
```

我们可以从两种方式将 pe_consistent 与 pe_update 联系起来。首先，用部分状态覆盖一个状态总是会得到一个与部分状态一致的状态。其次，如果一个状态已经与部分状态一致，那么用部分状态覆盖该状态会得到相同的状态。

```coq
Theorem pe_update_consistent: st pe_st,
pe_consistent (pe_update st pe_st) pe_st.
Proof. intros st pe_st V n H. rewrite pe_update_correct.
destruct (pe_lookup pe_st V); inversion H. reflexivity. Qed.
```

```coq
Theorem pe_consistent_update: st pe_st,
pe_consistent st pe_st -> V, st V = pe_update st pe_st V.
Proof. intros st pe_st H V. rewrite pe_update_correct.
remember (pe_lookup pe_st V) as l. destruct l; auto. Qed.
```

现在我们可以陈述并证明，pe_aexp 在更强的意义下是正确的，这将帮助我们定义部分求值器的其余部分。

直觉上，使用部分求值运行程序是一个两阶段过程。在第一个静态阶段，我们针对某个部分状态对给定程序进行部分求值，得到一个残余程序。在第二个动态阶段，我们针对状态的其余部分对残余程序求值。这个动态状态为在静态（部分）状态中未知的那些变量提供值。因此，残余程序应等同于将部分状态中列出的赋值前置到原始程序之前。

```coq
Theorem pe_aexp_correct: (pe_st:pe_state) (a:aexp) (st:state),
aeval (pe_update st pe_st) a = aeval st (pe_aexp pe_st a).
Proof.
intros pe_st a st.
induction a; simpl.
try reflexivity;
try (destruct (pe_aexp pe_st a1));
destruct (pe_aexp pe_st a2);
rewrite IHa1; rewrite IHa2; reflexivity).
(* Compared to fold_constants_aexp_sound, the only
interesting case is AId. *)
rewrite pe_update_correct. destruct (pe_lookup pe_st x);
```

## 布尔表达式

布尔表达式的部分求值是类似的。事实上，它完全类似于布尔表达式的常量折叠，因为我们的语言没有布尔变量。

```coq
Fixpoint pe_bexp (pe_st : pe_state) (b : bexp) : bexp :=
  match b with
  | BTrue => BTrue
  | BFalse => BFalse
  | BEq a1 a2 =>
    match (pe_aexp pe_st a1, pe_aexp pe_st a2) with
    | (ANum n1, ANum n2) => if n1 =? n2 then BTrue else BFalse
    | (a1', a2') => BEq a1' a2'
    end
  | BLe a1 a2 =>
    match (pe_aexp pe_st a1, pe_aexp pe_st a2) with
    | (ANum n1, ANum n2) => if n1 <=? n2 then BTrue else BFalse
    | (a1', a2') => BLe a1' a2'
    end
  | BNot b1 =>
    match (pe_bexp pe_st b1) with
    | BTrue => BFalse
    | BFalse => BTrue
    | b1' => BNot b1'
    end
  | BAnd b1 b2 =>
    match (pe_bexp pe_st b1, pe_bexp pe_st b2) with
    | (BTrue, BTrue) => BTrue
    | (BTrue, BFalse) => BFalse
    | (BFalse, BTrue) => BFalse
    | (BFalse, BFalse) => BFalse
    | (b1', b2') => BAnd b1' b2'
    end
  end.
```

```coq
Example test_pe_bexp1:
pe_bexp [(X,3)] (~(X <= 3))%imp
= false.
■
```

```coq
Example test_pe_bexp2: forall (b:bexp),
  b = ~((X <= (X + 1)))%imp ->
  pe_bexp [] b = b.
Proof. intros b H. rewrite H. reflexivity. Qed.
```

pe_bexp 的正确性与上面的 pe_aexp 的正确性类似。

```coq
Theorem pe_bexp_correct : (pe_st:pe_state) (b:bexp) (st:state),
beval (pe_update st pe_st) b = beval st (pe_bexp pe_st b).
Proof.
intros pe_st b st.
induction b; simpl;
try reflexivity.
try (remember (pe_aexp pe_st a1) as a1',
remember (pe_aexp pe_st a2) as a2';
assert (H1: aeval (pe_update st pe_st) a1 = aeval st a1');
assert (H2: aeval (pe_update st pe_st) a2 = aeval st a2');
try (subst; apply pe_aexp_correct);
destruct a1'; destruct a2'; rewrite H1; rewrite H2;
simpl; try destruct (n =? n0);
try destruct (n <? n0); reflexivity);
try (destruct (pe_bexp pe_st b); rewrite IHb; reflexivity);
try (destruct (pe_bexp pe_st b1));
destruct (pe_bexp pe_st b2);
rewrite IHb1; rewrite IHb2; reflexivity).
Qed.
```

## 命令的部分求值，无循环

命令的部分求值又如何呢？部分求值与全求值之间的类比继续存在：正如命令的全求值将初始状态转换为最终状态一样，命令的部分求值将初始部分状态转换为最终部分状态。区别在于，由于状态是部分的，命令的某些部分在静态阶段可能无法执行。因此，正如 pe_aexp 返回残余 aexp、pe_bexp 返回残余 bexp 一样，对命令进行部分求值会产生一个残余命令。

我们的部分求值器与全求值器的另一个相似之处在于，它并非对所有命令都会终止。构建一个对所有命令都会终止的部分求值器并不困难；困难的是构建一个既对所有命令都会终止，又能自动执行所需优化（例如循环展开）的部分求值器。通常，通过以不同的方式编写源程序，使静态信息与动态信息的分离更加明显，可以诱导部分求值器更频繁地终止并执行更多优化。这种诱导就是绑定时间改进的艺术。变量的绑定时间告诉我们其值何时已知——要么是“静态”，要么是“动态”。

无论如何，目前我们只能接受这样一个事实：我们的部分求值器不是从源命令和初始部分状态到残余命令和最终部分状态的全函数。为了建模这种非终止性，就像命令的全求值一样，我们使用一个归纳定义的关系。我们写

```
c_1 / st \\ c_1' / st'
```



表示在初始部分状态 st 上对源命令 c1 进行部分求值，得到残余命令 c1' 和最终部分状态 st'。例如，我们希望类似如下内容成立

```
[] / {X ::= 3 ;; Y ::= Z * (X + X)} \ {Y ::= Z * 6} / [(X, 3)]
```

成立。对 X 的赋值出现在最终部分状态中，而非残余命令中。

（编写类似 st = [c1] c1' / st' 的内容会更接近 Imp 中使用的记法；也许这应该被更改！）

## 赋值

让我们先考虑如何对赋值进行部分求值。上面源程序中的两个赋值需要以不同方式处理。第一个赋值 X ::= 3 是静态的：其右侧是一个常量（更一般地说，可简化为常量），因此我们应将部分状态中 X 更新为 3，且不产生任何残余代码。（实际上，我们会产生一个残余 SKIP。）第二个赋值 Y ::= Z * (X + X) 是动态的：其右侧无法简化为常量，因此我们应将其保留在残余代码中，并从部分状态中移除 Y（如果存在）。为了实现这两种情况，我们定义了函数 pe_add 和 pe_remove。与上面的 pe_update 类似，这些函数作用于表示 pe_state 的具体列表，但定理 pe_add_correct 和 pe_remove_correct 通过 pe_state 的 pe_lookup 解释来指定其行为。

```
Fixpoint pe_remove (pe_st:pe_state) (V:string) : pe_state :=
match pe_st with
| [] => []
| (V',n')::pe_st => if eqb_string V V' then pe_remove pe_st V
else (V',n') :: pe_remove pe_st V
end.
```

```
Theorem pe_remove_correct: forall pe_st V V0,
pe_lookup (pe_remove pe_st V) V0
= if eqb_string V V0 then None else pe_lookup pe_st V0.
```

```
Proof. intros pe_st V V0. induction pe_st as [ [V' n'] pe_st].
- (* *) destruct (eqb_string V V0); reflexivity.
- + (* equal *) rewrite IHpe_st.
destruct (eqb_string V V0); reflexivity.
rewrite false_eqb_string; auto.
+ (* not equal *) simpl. compare V0 V'.
* (* equal *) rewrite false_eqb_string; auto.
* (* not equal *) rewrite IHpe_st. reflexivity.
Qed.
```

```
Definition pe_add (pe_st:pe_state) (V:string) (n:nat) : pe_state :=
(V,n) :: pe_remove pe_st V.
```

```
Theorem pe_add_correct: forall pe_st n V0,
pe_lookup (pe_add pe_st V n) V0
= if eqb_string V V0 then Some n else pe_lookup pe_st V.
```

```
Proof. intros pe_st V n V0. unfold pe_add. simpl.
compare V V0.
- (* equal *) rewrite <- eqb_string_refl; auto.
- (* not equal *) rewrite pe_remove_correct.
repeat rewrite false_eqb_string; auto.
Qed.
```

我们将使用下面的两个定理，分别证明我们的部分求值器能正确处理动态赋值和静态赋值。

```
Theorem pe_update_update_remove: forall st_pe_st V n,
t_update (pe_update st_pe_st) V n =
pe.update (t_update st V n) (pe_remove pe_st V).
Proof. intros st_pe_st V n. apply functional_extensionality.
intros V0. unfold t_update. rewrite !pe_update_correct.
rewrite pe_remove_correct. destruct (eqb_string V V0); reflexivity.
Qed.
```

```
Theorem pe_update_update_add: forall st_pe_st V n,
t_update (pe_update st_pe_st) V n =
pe_update (pe_add st_pe_st V n).
Proof. intros st_pe_st V n. apply functional_extensionality. intros
V0.
unfold t_update. rewrite !pe_update_correct. rewrite pe_add_correct.
destruct (eqb_string V V0); reflexivity. Qed.
```

## 条件语句

比起对赋值进行部分求值，条件语句 TEST b₁ THEN c₁ ELSE c₂ FI 更为棘手。如果 b₁ 简化为 BTrue 或 BFalse，则很简单：我们知道会执行哪个分支，因此直接取该分支即可。如果 b₁ 无法简化为常量，则需要同时处理两个分支，且两个分支的最终部分状态可能不同！

下面的程序说明了这种困难：

```
X ::= 3;;
TEST Y <= 4 THEN
Y ::= 4;;
TEST X <= Y THEN Y ::= 999 ELSE SKIP FI
ELSE SKIP FI
```

假设初始部分状态为空。我们无法静态地知道 Y 与 4 的比较结果，因此必须对（外层）条件语句的两个分支都进行部分求值。在 THEN 分支中，我们知道 Y 被设置为 4，甚至可以利用这一知识对代码进行一定程度的简化。在 ELSE 分支中，我们仍然不知道 Y 最终的精确值。最终部分状态和残余程序应该是什么？

处理此类动态条件语句的一种方法是取两个分支最终部分状态的交集。在本例中，我们取 (Y, 4)、(X, 3) 和 (X, 3) 的交集，因此总体最终部分状态为 (X, 3)。为了补偿遗忘 Y 为 4 这一事实，我们需要在 THEN 分支末尾添加一个赋值 Y := 4。因此，残余程序将类似于

```
SKIP;
TEST Y <= 4 THEN
  SKIP;
  SKIP;
  Y := 4
ELSE SKIP FI
```

在 Coq 中实现此情况需要几个辅助函数：我们需要计算两个 pe_state 的交集，并将它们的差异转换为一系列赋值。

首先，我们展示如何计算两个 pe_state 是否在给定变量上存在分歧。在定理 pe_disagree_domain 中，我们证明两个 pe_state 只能在至少出现在其中一个中的变量上存在分歧。

```
Definition pe_disagree_at (pe_st1 pe_st2 : pe_state) (V:string) :
bool :=
  match pe_lookup pe_st1 V, pe_lookup pe_st2 V with
  | Some x, Some y => negb (x =? y)
  | None, None => false
  | _, _ => true
  end.
```

```
Theorem pe_disagree_domain: forall (pe_st1 pe_st2 : pe_state) (V:string),
true = pe_disagree_at pe_st1 pe_st2 V ->
In V (map (@fst _) pe_st1 ++ map (@fst _) pe_st2).
Proof. unfold pe_disagree_at. intros pe_st1 pe_st2 V H.
apply in_app_iff.
remember (pe_lookup pe_st1 V) as lookup1.
destruct lookup1 as [n1|]. left. apply pe_domain with n1. auto.
remember (pe_lookup pe_st2 V) as lookup2.
destruct lookup2 as [n2|]. right. apply pe_domain with n2. auto.
inversion H. Qed.
```

我们定义 pe_compare 函数来列出两个给定 pe_state 存在分歧的变量。根据定理 pe_compare_correct，该列表是精确的：一个变量出现在列表中，当且仅当两个给定 pe_state 在该变量上存在分歧。此外，我们使用 pe_unique 函数来消除列表中的重复项。

```
Fixpoint pe_unique (l : list string) : list string :=
  match l with
  | [] => []
  | x :: l =>
    x :: filter (fun y => if eqb_string x y then false else true)
    (pe_unique l)
  end.
```

```
Theorem pe_unique_correct: forall l x,
In x l -> In x (pe_unique l).
Proof. intros l x. induction l as [| h t]. reflexivity.
simpl in *. split.
- (* -> *)
  intros. inversion H; clear H.
  left. assumption.
  destruct (eqb_stringP h x).
  left. assumption.
  right. apply filter_In. split.
  apply IHt. assumption.
  rewrite false_eqb_string; auto.
- (* <- *)
  intros. inversion H; clear H.
  left. assumption.
  apply filter_In in H0. inversion H0. right. apply IHt.
  assumption.
Qed.
```

```
Definition pe_compare (pe_st1 pe_st2 : pe_state) : list string :=
pe_unique (filter (pe_disagree_at pe_st1 pe_st2)
(map (@fst _) pe_st1 ++ map (@fst _) pe_st2)).
```

```
Theorem pe_compare_correct: forall pe_st1 pe_st2 V,
pe_lookup pe_st1 V = pe_lookup pe_st2 V ->
~In V (pe_compare pe_st1 pe_st2).
```

```
Proof. intros pe_st1 pe_st2 V.
unfold pe_compare. rewrite <- pe_unique_correct. rewrite filter_In.
split; intros Heq.
- (* -> *)
  intro. destruct H. unfold pe_disagree_at in H0. rewrite Heq in H0.
  destruct (pe_lookup pe_st2 V).
  rewrite <- beq_nat_refl in H0. inversion H0.
  inversion H0.
- (* <- *)
  assert (Hagree: pe_disagree_at pe_st1 pe_st2 V = false).
  { (* Proof of assertion *)
    remember (pe_disagree_at pe_st1 pe_st2 V) as disagree.
    destruct disagree; [] reflexivity.
    apply pe_disagree_domain in Heqdisagree.
    exfalso. apply Heq. split. assumption. reflexivity. }
  unfold pe_disagree_at in Hagree.
  destruct (pe_lookup pe_st1 V) as [n1|];
  destruct (pe_lookup pe_st2 V) as [n2|];
  try reflexivity; try solve_by_invert.
  rewrite negb_false_iff in Hagree.
  apply eqb_eq in Hagree. subst. reflexivity. Qed.
```

两个部分状态的交集是指从其中一个中移除所有两者存在分歧的变量后的结果。我们定义函数 pe_removes（基于上面的 pe_remove），以一次性移除整个变量列表。

定理 pe_compare_removes表明，无论我们从两个部分状态中的哪一个移除变量，此交集操作结果的 pe_lookup 解释都是相同的。





变量来自。因为 pe_update 仅依赖于 pe_lookup 对部分状态的解释，pe_update 也不在乎我们从哪个部分状态中移除变量；定理 pe_compare_update 将在不久的正确性证明中使用。

```
Fixpoint pe_removes (pe_st:pe_state) (ids : list string) : pe_state
:=
match ids with
| [] => pe_st
| V::ids => pe_remove (pe_removes pe_st ids) V
end.
```

```
Theorem pe_removes_correct: pe_st ids V,
pe_lookup (pe_removes pe_st ids) V =
if inb eqb_string V ids then None else pe_lookup pe_st V.
```

```
Proof. intros pe_st ids V. induction ids as [| V' ids]. reflexivity.
simpl. rewrite pe_remove_correct. rewrite IHids.
compare V' V.
- rewrite <- eqb_string_refl. reflexivity.
- rewrite false_eqb_string; try congruence. reflexivity.
Qed.
```

```
Theorem pe_compare_removes: pe_st1 pe_st2 V,
pe_lookup (pe_removes pe_st1 (pe_compare pe_st1 pe_st2)) V =
pe_lookup (pe_removes pe_st2 (pe_compare pe_st1 pe_st2)) V.
```

```
Proof.
intros pe_st1 pe_st2 V. rewrite !pe_removes_correct.
destruct (inbP _ _ eqb_stringP V (pe_compare pe_st1 pe_st2)).
- reflexivity.
- apply pe_compare_correct. auto. Qed.
```

```
Theorem pe_compare_update: pe_st1 pe_st2 st,
pe_update st (pe_removes pe_st1 (pe_compare pe_st1 pe_st2)) =
pe_update st (pe_removes pe_st2 (pe_compare pe_st1 pe_st2)).
```

```
Proof. intros. apply functional_extensionality. intros V.
rewrite !pe_update_correct. rewrite pe_compare_removes. reflexivity.
Qed.
```

最后，我们定义一个 assign 函数，将两个部分状态之间的差异转换为一系列赋值命令。更准确地说，assign pe_st ids 为 ids 中列出的每个变量生成一个赋值命令。

```
Fixpoint assign (pe_st : pe_state) (ids : list string) : com :=
match ids with
| [] => SKIP
| V::ids => match pe_lookup pe_st V with
| Some n => (assign pe_st ids;; V ::= ANum n)
| None => assign pe_st ids
end
end.
```

assign 生成的命令总是会终止，因为它只是一系列赋值。下面的（全）函数 assigned 计算命令对（动态）状态的影响。定理 assign_removes 然后确认生成的赋值完美补偿了从部分状态中移除变量的操作。

```
Definition assigned (pe_st:pe_state) (ids : list string) (st:state) :
state :=
  fun V => if inb eqb_string V ids then
    match pe_lookup pe_st V with
    | Some n => n
    | None => st V
    end
  else st V.
```

```
Theorem assign_removes: pe_st ids st,
pe_update st pe_st =
pe_update (assigned pe_st ids st) (pe_removes pe_st ids).
```

```
Proof. intros pe_st ids st. apply functional_extensionality. intros V.
rewrite !pe_update_correct. rewrite pe_removes_correct. unfold assigned.
destruct (inbP _ _ eqb_stringP V ids); destruct (pe_lookup pe_st V);
reflexivity.
Qed.
```

```
Lemma ceval_extensionality: c st st1 st2,
st = [ c ] st1 -> (forall V, st1 V = st2 V) -> st = [ c ] st2.
```

```
Proof. intros c st st1 st2 H Heq.
apply functional_extensionality in Heq. rewrite <- Heq. apply H.
Qed.
```

```
Theorem eval_assign: pe_st ids st,
st = [ assign pe_st ids ] assigned pe_st ids st.
```

```
Proof. intros pe_st ids st. induction ids as [ | V ids]; simpl.
- (* *) apply ceval_extensionality. apply E_Skip. reflexivity.
- (* V::ids *)
remember (pe_lookup pe_st V) as lookup. destruct lookup.
+ (* Some *) apply E_Seq. apply IHids. unfold assigned. simpl.
apply ceval_extensionality. apply E_Ass. simpl. reflexivity.
intros V0. unfold t_update. compare V V0.
* (* equal *) rewrite <- Heqlookup. rewrite <- eqb_string_refl.
reflexivity.
* (* not equal *) rewrite false_eqb_string; simpl; congruence.
+ (* None *) apply ceval_extensionality. apply IHids.
unfold assigned. intros V0. simpl. compare V V0.
* (* equal *) rewrite <- Heqlookup.
rewrite <- eqb_string_refl.
destruct (inbP _ _ eqb_stringP V ids); reflexivity.
* (* not equal *) rewrite false_eqb_string; simpl; congruence.
Qed.
```

## 部分求值关系

终于，我们可以将无循环命令的部分求值器定义为一个归纳关系！PE_AssDynamic 和 PE_IF 中的不等式条件只是为了保持部分求值器的确定性；它们并非正确性所必需。

```
Reserved Notation "c1 //' st '\\' c1' //' st'"
(at level 40, st at level 39, c1' at level 39).
Inductive pe_com : com -> pe_state -> pe_state -> Prop :=
| PE_Skip : pe_st,
SKIP / pe_st \\ SKIP / pe_st
| PE_AssStatic : pe_st a1 n1 l,
pe_aexp pe_st a1 = ANum n1 ->
(l :=: a1) / pe_st \\ SKIP / pe_add_pe_st l n1
| PE_AssDynamic : pe_st a1 a1' l,
pe_aexp pe_st a1 = a1' /\
~ (exists n, a1' = ANum n) ->
(l :=: a1) / pe_st \\ (l :=: a1') / pe_remove pe_st l
| PE_Seq : pe_st pe_st' pe_st'' c1 c2 c1' c2',
c1 / pe_st \\ c1' / pe_st' ->
c2 / pe_st' \\ c2' / pe_st'' ->
(c1 ;; c2) / pe_st \\ (c1 ;; c2') / pe_st''
| PE_IfTrue : pe_st pe_st' b1 c1 c2 c1',
pe_bexp pe_st b1 = BTrue ->
c1 / pe_st \\ c1' / pe_st' ->
(TEST b1 THEN c1 ELSE c2 FI) / pe_st \\ c1' / pe_st'
| PE_IfFalse : pe_st pe_st' b1 c1 c2 c2',
pe_bexp pe_st b1 = BFalse ->
c2 / pe_st \\ c2' / pe_st'' ->
(TEST b1 THEN c1 ELSE c2 FI) / pe_st \\ c2' / pe_st'
| PE_If : pe_st pe_st1 pe_st2 b1 c1 c2 c1' c2',
pe_bexp pe_st b1 <> BTrue /\
pe_bexp pe_st b1 <> BFalse ->
c1 / pe_st \\ c1' / pe_st ->
c2 / pe_st \\ c2' / pe_st2 ->
(TEST b1 THEN c1 ELSE c2 FI) / pe_st
\\ (TEST pe_bexp pe_st b1
THEN c1' ;; assign pe_st1 (pe_compare pe_st1 pe_st2)
ELSE c2' ;; assign pe_st2 (pe_compare pe_st1 pe_st2) FI)
/ pe_removes pe_st1 (pe_compare pe_st1 pe_st2)
where "c1 //' st '\\' c1' //' st'" := (pe_com c1 st c1' st').
Hint Constructors pe_com.
Hint Constructors ceval.
```

## 示例

下面是使用部分求值器的一些示例。要使 pe_com 关系实际上可用于自动部分求值，我们需要在 Coq 中定义更多自动化策略。这并不难做，但这里不需要。

```
Example pe_example1:
  (X ::= 3 ;; Y ::= Z * (X + X))%imp
/ [] \\ (SKIP;; Y ::= Z * 6)%imp / [(X,3)].
Proof. eapply PE_Seq. eapply PE_AssStatic. reflexivity.
apply PE_AssDynamic. reflexivity. intros n H. inversion H. Qed.
```

```
Example pe_example2:
  (X ::= 3 ;; TEST X <= 4 THEN X ::= 4 ELSE SKIP FI)%imp
/ [] \\ (SKIP;; SKIP)%imp / [(X,4)].
Proof. eapply PE_Seq. eapply PE_AssStatic. reflexivity.
eapply PE_IfTrue. reflexivity.
apply PE_AssStatic. reflexivity. Qed.
```

```
Example pe_example3:
  (X ::= 3;;
  TEST Y <= 4 THEN
    Y ::= 4;;
    TEST X = Y THEN Y ::= 999 ELSE SKIP FI
  ELSE SKIP FI)%imp / []
\\ (SKIP;;
    TEST Y <= 4 THEN
      (SKIP;; SKIP;;); Y ::= 4)
    ELSE SKIP;; SKIP FI)%imp
/ [(X,3)].
Proof. erewrite f_equal2 with (f := fun c st _ _ / \\ c / st).
eapply PE_Seq. eapply PE_AssStatic. reflexivity.
eapply PE_If; intuition eauto; try solve_by_invert.
econstructor; apply PE_AssStatic. reflexivity.
eapply PE_IfFalse. reflexivity. econstructor.
reflexivity. reflexivity. Qed.
```

## 部分求值的正确性

最后，让我们证明这个部分求值器是正确的！

```
Reserved Notation "c '/' pe_st '||' pe_st '||' st '\\' st''"
(at level 40, pe_st' at level 39, st at level 39).
```

```
Inductive pe_ceval
(c':com) (pe_st':pe_state) (st:state) (st'':state) : Prop :=
  | pe_ceval_intro : st',
      st = [ c' ] st' ->
      pe_update st' pe_st' = st'' ->
      c' / pe_st' / st \\ st''
where "c '/' pe_st' '/' st '\\' st''" := (pe_ceval c' pe_st' st st'').
```

```
Hint Constructors pe_ceval.
```

```
Theorem pe_com_complete:
  c pe_st pe_st' c', c / pe_st \\ c' / pe_st' ->
  st st'',
  (pe_update st pe_st = [ c ] st'') ->
  (c' / pe_st' / st \\ st'').
Proof. intros c pe_st pe_st' c' Hpe.
induction Hpe; intros st st'' Heval;
try (inversion Heval; subst;
  try (rewrite <- pe_bexp_correct, -> H in *; solve_by_invert));
  [];
eauto.
- (* PE_AssStatic *) econstructor. econstructor.
  rewrite -> pe_aexp_correct. rewrite <- pe_update_update_add.
  rewrite H. reflexivity.
- (* PE_AssDynamic *) econstructor. econstructor. reflexivity.
  rewrite <- pe_aexp_correct. rewrite <- pe_update_update_remove.
  reflexivity.
- (* PE_Seq *)
  destruct IHHe1. eassumption. subst.
  edestruct IHHe2. eassumption.
  eauto.
- (* PE_If *) inversion Heval; subst.
  + (* E_IfTrue *) edestruct IHHe1. eassumption.
    econstructor. apply E_IfTrue. rewrite <- pe_bexp_correct.
  assumption.
  apply E_Seq. eassumption. apply eval_assign.
  rewrite <- assign_removes. eassumption.
  + (* E_IfFalse *) edestruct IHHe2. eassumption.
    econstructor. apply E_IfFalse. rewrite <- pe_bexp_correct.
  assumption.
  apply E_Seq. eassumption. apply eval_assign.
  rewrite <- pe_compare_update.
  rewrite <- assign_removes. assumption.
Qed.
```

```
Theorem pe_com_sound:
c pe_st pe_st' c', c / pe_st \\ c' / pe_st' ->
  st '',
(c' / pe_st' / st \\ st'') ->
  (pe_update st pe_st = [ c ] st'').
Proof. intros c pe_st pe_st' c' Hpe.
induction Hpe;
  intros st st'' [st' Heval Heq];
  try (inversion Heval; []; subst); auto.
- (* PE_AssStatic *) rewrite <- pe_update_update_add. apply E_Ass.
  rewrite -> pe_aexp_correct. rewrite -> H. reflexivity.
- (* PE_AssDynamic *) rewrite <- pe_update_update_remove. apply
  E_Ass.
  rewrite <- pe_aexp_correct. reflexivity.
- (* PE_Seq *) apply E_Seq; eauto.
- (* PE_IfTrue *) apply E_IfTrue.
  rewrite <- pe_bexp_correct. rewrite -> H. reflexivity. eauto.
- (* PE_IfFalse *) apply E_IfFalse.
  rewrite <- pe_bexp_correct. rewrite -> H. reflexivity. eauto.
- (* PE_If *)
  inversion Heval; subst; inversion H7;
  (apply ceval_deterministic in H8; [| apply eval_assign]);
  subst.
+ (* E_IfTrue *)
  apply E_IfTrue. rewrite <- pe_bexp_correct. assumption.
  rewrite <- assign_removes. eauto.
+ (* E_IfFalse *)
  rewrite <- pe_compare_update.




应用 E_IfFalse。重写 -> pe_bexp_correct。假设。
重写 <- assign_removes。eauto。
Qed。

主要定理。感谢 David Mendez 提出此表述！

```
Corollary pe_com_correct:
  forall c pe_st pe_st' c', c / pe_st \\ c' / pe_st' ->
  forall st'',
  (pe_update st pe_st = [ c ] st'') ~
  (c' / pe_st' / st \\ st'').
```

```
Proof. intros c pe_st pe_st' c' H st st''. split.
- (* -> *) apply pe_com_complete. apply H.
- (* <- *) apply pe_com_sound. apply H.
Qed.
```

## 循环的部分求值

乍一看，将上面的部分求值关系 pe_com 扩展到循环似乎很简单。确实，许多循环都很容易处理。例如，考虑这个反复平方循环：

```
WHILE 1 <= X DO
Y ::= Y * Y;;
X ::= X - 1
END
```

如果我们既不知道 X 也不知道 Y 的静态值，那么整个循环都是动态的，残余命令应保持不变。如果我们知道 X 但不知道 Y，那么循环可以完全展开，残余命令应为，例如：

```
Y ::= Y * Y;;
Y ::= Y * Y;;
Y ::= Y * Y
```

如果 X 初始为 3（最终为 0）。一般来说，如果循环体的最终部分状态等于初始状态，或者其守护条件是静态的，那么循环就容易进行部分求值。

但还有其他循环，在 Imp 中很难表达我们想要的残余程序。例如，考虑这个用于检查 Y 是否为偶数或奇数的程序：

```
X ::= 0;;
WHILE 1 <= Y DO
Y ::= Y - 1 ;;
X ::= 1 - X
END
```

循环期间 X 的值在 0 和 1 之间交替。理想情况下，我们希望将此循环展开两次（而非完全展开），得到类似下面的内容：

```
WHILE 1 <= Y DO
  Y := Y - 1;;
  IF 1 <= Y THEN
    Y := Y - 1
  ELSE
    X := 1;; EXIT
  FI
END;;
X := 0
```

不幸的是，Imp 中没有 EXIT 命令。在不扩展语言中可用控制结构范围的情况下，我们所能做的最好办法是重复循环守护测试或添加标志变量。这两种选择都不太理想。

尽管如此，作为一个旁注，下面是对 Imp 命令进行部分求值的一次尝试。我们向 pe_com 关系添加了一个额外的命令参数 c''，用于跟踪要卷起的循环。

## 模块 Loop。

```
Reserved Notation "c1 '//' st '\\' c1' '/' st' '/' c''"
(at level 40, st at level 39, c1' at level 39, st' at level 39).

Inductive pe_com : com -> pe_state -> com -> pe_state -> com -> Prop :=
  | PE_Skip : pe_st,
    SKIP // pe_st \\ SKIP / pe_st / SKIP
  | PE_AssStatic : pe_st a1 n1 l,
    pe_aexp pe_st a1 = ANum n1 ->
    (l ::= a1) // pe_st \\ SKIP / pe_add_pe_st l n1 / SKIP
  | PE_AssDynamic : pe_st a1 a1' l,
    pe_aexp pe_st a1 = a1' ->
    (forall n, a1' <> ANum n) ->
    (l ::= a1) // pe_st \\ (l ::= a1') / pe_remove pe_st l / SKIP
  | PE_Seq : pe_st pe_st' pe_st'' c1 c2 c1' c2' c'',
    c1 // pe_st \\ c1' / pe_st' / SKIP ->
    c2 // pe_st' \\ c2' / pe_st'' / c'' ->
    (c1 ;; c2) // pe_st \\ (c1' ;; c2') / pe_st'' / c''
  | PE_IfTrue : pe_st pe_st' b1 c1 c2 c1' c'',
    pe_bexp pe_st b1 = BTrue ->
    c1 // pe_st \\ c1' / pe_st' / c'' ->
    (TEST b1 THEN c1 ELSE c2 FI) // pe_st \\ c1' / pe_st' / c''
  | PE_IfFalse : pe_st pe_st' b1 c1 c2 c2' c'',
    pe_bexp pe_st b1 = BFalse ->
    c2 // pe_st \\ c2' / pe_st' / c'' ->
    (TEST b1 THEN c1 ELSE c2 FI) // pe_st \\ c2' / pe_st' / c''
  | PE_If : pe_st pe_st1 pe_st2 b1 c1 c2 c1' c2' c'',
    pe_bexp pe_st b1 <> BTrue ->
    pe_bexp pe_st b1 <> BFalse ->
    c1 / pe_st \\ c1' / pe_st1 / c'' ->
    c2 / pe_st \\ c2' / pe_st2 / c'' ->
    (TEST b1 THEN c1 ELSE c2 FI) / pe_st ->
    \\ (TEST pe_bexp pe_st b1
        THEN c1' ;; assign pe_st1 (pe_compare pe_st1 pe_st2)
        ELSE c2' ;; assign pe_st2 (pe_compare pe_st1 pe_st2) FI)
    / pe_removes pe_st1 (pe_compare pe_st1 pe_st2)
    / c''
```

```
  | PE_WhileFalse : pe_st b1 c1,
    pe_bexp pe_st b1 = BFalse ->
    (WHILE b1 DO c1 END) / pe_st \\ SKIP / pe_st / SKIP
  | PE_WhileTrue : pe_st pe_st' pe_st'' b1 c1 c1' c2' c2'',
    pe_bexp pe_st b1 = BTrue ->
    c1 / pe_st \\ c1' / pe_st' / SKIP ->
    (WHILE b1 DO c1 END) / pe_st \\ c2' / pe_st'' / c2'' ->
    pe_compare pe_st pe_st'' = [] ->
    (WHILE b1 DO c1 END) / pe_st \\ (c1';; c2') / pe_st'' / c2''
  | PE_While : pe_st pe_st' pe_st'' b1 c1 c1' c2' c2'',
    pe_bexp pe_st b1 <> BFalse ->
    pe_bexp pe_st b1 <> BTrue ->
    c1 / pe_st \\ c1' / pe_st' / SKIP ->
    (WHILE b1 DO c1 END) / pe_st \\ c2' / pe_st'' / c2'' ->
    pe_compare pe_st pe_st'' = [] ->
    (c2'' = SKIP \/ c2'' = WHILE b1 DO c1 END) ->
    (WHILE b1 DO c1 END) / pe_st
    \\ (TEST pe_bexp pe_st b1
        THEN c1';; c2';; assign pe_st'' (pe_compare pe_st pe_st'')
        ELSE assign pe_st (pe_compare pe_st pe_st'') FI)
    / pe_removes pe_st (pe_compare pe_st pe_st'')
    / c2''
  | PE_WhileFixedEnd : pe_st b1 c1,
    pe_bexp pe_st b1 <> BFalse ->
    (WHILE b1 DO c1 END) / pe_st \\ SKIP / pe_st / (WHILE b1 DO c1 END)
  | PE_WhileFixedLoop : pe_st pe_st' pe_st'' b1 c1 c1' c2',
    pe_bexp pe_st b1 = BTrue ->
    c1 / pe_st \\ c1' / pe_st' / SKIP ->
    (WHILE b1 DO c1 END) / pe_st'
    \\ c2' / pe_st'' / (WHILE b1 DO c1 END) ->
    pe_compare pe_st pe_st'' = [] ->
    (WHILE b1 DO c1 END) / pe_st
    \\ (WHILE BTrue DO SKIP END) / pe_st / SKIP
  (* Because we have an infinite loop, we should actually
     start to throw away the rest of the program:
     (WHILE b1 DO c1 END) / pe_st
     \\ SKIP / pe_st / (WHILE BTrue DO SKIP END) *)
  | PE_WhileFixed : pe_st pe_st' pe_st'' b1 c1 c1' c2',
    pe_bexp pe_st b1 <> BFalse ->
    pe_bexp pe_st b1 <> BTrue ->
    c1 // pe_st \\ c1' / pe_st' / SKIP ->
    (WHILE b1 DO c1 END) / pe_st'
    \\ c2' / pe_st'' / (WHILE b1 DO c1 END) ->
    pe_compare pe_st pe_st'' = [] ->
    (WHILE b1 DO c1 END) / pe_st
    \\ (WHILE pe_bexp pe_st b1 DO c1';; c2' END) / pe_st / SKIP
where "c1 '/' st '\\' c1' '/' st' '/' c''" := (pe_com c1 st c1' st' c'').
Hint Constructors pe_com.
```

## 示例

```
Ltac step i :=
(eapply i; intuition eauto; try solve_by_invert);
repeat (try eapply PE_Seq;
try (eapply PE_AssStatic; simpl; reflexivity);
try (eapply PE_AssDynamic;
[ simpl; reflexivity
| intuition eauto; solve_by_invert])).
```

```
Definition square_loop: com :=
(WHILE 1 <= X DO
Y ::= Y * Y;;
X ::= X - 1
END)%imp.
```

```
Example pe_loop_example1:
square_loop / []
\\ (WHILE 1 <= X DO
(Y ::= Y * Y;;
X ::= X - 1);; SKIP
END)%imp / [] / SKIP.
```

```
Proof. erewrite f_equal2 with (f := fun c st _ => c / st / SKIP).
step PE_WhileFixed. step PE_WhileFixedEnd. reflexivity.
reflexivity. reflexivity. Qed.
```

```
Example pe_loop_example2:
(X ::= 3;; square_loop)%imp / []
\\ (SKIP;;
(Y ::= Y * Y;; SKIP);;
(Y ::= Y * Y;; SKIP);;
(Y ::= Y * Y;; SKIP);;
SKIP)%imp / [(X,0)] / SKIP%imp.
```

```
Proof. erewrite f_equal2 with (f := fun c st _ => c / st / SKIP).
apply PE_Seq. apply PE_AssStatic. reflexivity.
step PE_WhileTrue.
step PE_WhileTrue.
step PE_WhileTrue.
step PE_WhileFalse.
inversion H. inversion H.
reflexivity. reflexivity. Qed.
```

```
Example pe_loop_example3:
(Z ::= 3;; subtract_slowly) / []
\\ SKIP;;
TEST ~ (X = 0) THEN
(SKIP;; X ::= X - 1);;
TEST ~ (X = 0) THEN
(SKIP;; X ::= X - 1);;
TEST ~ (X = 0) THEN
(SKIP;; X ::= X - 1);;
WHILE ~ (X = 0) DO
(SKIP;; X ::= X - 1);; SKIP
END;;
SKIP;;
SKIP;;
ELSE SKIP;; Z ::= 1 FI;; SKIP
ELSE SKIP;; Z ::= 2 FI;; SKIP
ELSE SKIP;; Z ::= 3 FI)%imp / [] / SKIP.
```

```
Proof. erewrite f_equal2 with (f := fun c st _ _ => c / st / SKIP).
eapply PE_Seq. eapply PE_AssStatic. reflexivity.
step PE_While.
step PE_While.
step PE_While.
step PE_WhileFixed.
step PE_WhileFixedEnd.
reflexivity. inversion H. inversion H. inversion H.
reflexivity. reflexivity. Qed.
```

```
Example pe_loop_example4:
(X ::= 0;;
WHILE X <= 2 DO
X ::= 1 - X
END)%imp / [] \\ (SKIP;; WHILE BTrue DO SKIP END)%imp / [(X,0)] /
SKIP.
```

```
Proof. erewrite f_equal2 with (f := fun c st _ _ => c / st / SKIP).
eapply PE_Seq. eapply PE_AssStatic. reflexivity.
step PE_WhileFixedLoop.
step PE_WhileTrue.
step PE_WhileFixedEnd.
inversion H. reflexivity. reflexivity. reflexivity. Qed.
```

## 正确性

由于这个部分求值器可以将循环展开 n 次（其中 n 是大于 1 的有限整数），为了证明其正确性，我们需要对动态求值进入循环体的次数进行归纳，而不是对动态求值进行结构归纳。

```
Reserved Notation "c1 '/' st '\\' st' '#' n"
(at level 40, st at level 39, st' at level 39).
```

```
Inductive ceval_count : com -> state -> state -> nat -> Prop :=


```
| E_Skip : st,
SKIP / st \\ st # 0
| E_Ass : st a1 n l,
aeval st a1 = n ->
(l ::= a1) / st \\ (t_update st l n) # 0
| E_Seq : c1 c2 st st' st'' n1 n2,
c1 / st \\ st' # n1 ->
c2 / st' \\ st'' # n2 ->
(c1 ;; c2) / st \\ st'' # (n1 + n2)
| E_IfTrue : st st' b1 c1 c2 n,
beval st b1 = true ->
c1 / st \\ st' # n ->
(TEST b1 THEN c1 ELSE c2 FI) / st \\ st' # n
| E_IfFalse : st st' b1 c1 c2 n,
beval st b1 = false ->
c2 / st \\ st' # n ->
(TEST b1 THEN c1 ELSE c2 FI) / st \\ st' # n
| E_WhileFalse : b1 st c1,
beval st b1 = false ->
(WHILE b1 DO c1 END) / st \\ st # 0
| E_WhileTrue : st st' st'' b1 c1 n1 n2,
beval st b1 = true ->
c1 / st \\ st' # n1 ->
(WHILE b1 DO c1 END) / st' \\ st'' # n2 ->
(WHILE b1 DO c1 END) / st \\ st'' # S (n1 + n2)

where "c1 '/' st '\\' st' '# n' := (ceval_count c1 st st' n).

Hint Constructors ceval_count.

Theorem ceval_count_complete: forall c st st', st = [ c ] st' -> forall n, c / st \\ st' # n.
Proof. intros c st st' Heval.
induction Heval;
try inversion IHHeval1;
try inversion IHHeval2;
try inversion IHHeval;
eauto. Qed.

Theorem ceval_count_sound: forall c st st' n, c / st \\ st' # n -> st = [ c ] st'.
Proof. intros c st st' n Heval. induction Heval; eauto. Qed.

Theorem pe_compare_nil_lookup: forall pe_st1 pe_st2, pe_compare pe_st1 pe_st2 = [] -> forall V, pe_lookup pe_st1 V = pe_lookup pe_st2 V.
Proof. intros pe_st1 pe_st2 H V.
apply (pe_compare_correct pe_st1 pe_st2 V).
rewrite H. intro. inversion H0. Qed.

Theorem pe_compare_nil_update: forall pe_st1 pe_st2, pe_compare pe_st1 pe_st2 = [] -> forall st, pe_update st pe_st1 = pe_update st pe_st2.
Proof. intros pe_st1 pe_st2 H st.
apply functional_extensionality. intros V.
rewrite !pe_update_correct.
apply pe_compare_nil_lookup with (V:=V) in H.
rewrite H. reflexivity. Qed.

Reserved Notation "c' //' pe_st' '//' c'' '//' st '\\' st'' ''#' n"
(at level 40, pe_st' at level 39, c'' at level 39,
st at level 39, st'' at level 39).

Inductive pe_ceval_count (c':com) (pe_st':pe_state) (c'' :com)
(st'' :state) (n:nat) : Prop :=
| pe_ceval_count_intro : st' n',
st = [ c' ] st' ->
c'' / pe_st' / st' \\ st'' # n' ->
n' <= n ->
c' / pe_st' / c'' / st \\ st'' # n
where "c' //' pe_st' '//' c'' '//' st '\\' st'' ''#' n" :=
(pe_ceval_count c' pe_st' c'' st st'' n).

Hint Constructors pe_ceval_count.

Lemma pe_ceval_count_le: forall c' pe_st' c'' st st'' n n', n' <= n ->
c' / pe_st' / c'' / st \\ st'' # n' ->
c' / pe_st' / c'' / st \\ st'' # n.
Proof. intros c' pe_st' c'' st st'' n n' Hle H. inversion H.
econstructor; try eassumption. omega. Qed.

Theorem pe_com_complete: forall c pe_st pe_st' c'' c', c / pe_st \\ c' / pe_st' / c'' ->
forall st st'' n,
(c / pe_st' st pe_st \\ st'' # n) ->
(c' / pe_st' / c'' / st \\ st'' # n).
Proof. intros c pe_st pe_st' c'' c' Hpe.
induction Hpe; intros st st'' n Heval;
try (inversion Heval; subst;
try (rewrite <- pe_bexp_correct, -> H in *; solve_by_invert);
[]).
eauto.

+   - (* PE_AssStatic *) econstructor. econstructor.
+   rewrite -> pe_aexp_correct. rewrite <- pe_update_update_add.
+   rewrite -> H. apply E_Skip. auto.
+   - (* PE_AssDynamic *) econstructor. econstructor. reflexivity.
+   rewrite -> pe_aexp_correct. rewrite <- pe_update_update_remove.
+   apply E_Skip. auto.
+   - (* PE_Seq *)
+   edestruct IHHpe1 as [? ? ? Hskip ?]. eassumption.
+   inversion Hskip. subst.
+   edestruct IHHpe2. eassumption.
+   econstructor; eauto. omega.
+   - (* PE_If *) inversion Heval; subst.
+   + (* E_IfTrue *) edestruct IHHpe1. assumption.

econstructor. apply E_IfTrue. rewrite <- pe_bexp_correct.
assumption.
eapply E_Seq. assumption. apply eval_assign.
rewrite <- assign_removes. eassumption. eassumption.
+ (* E_IfFalse *) destruct IHHpe2. assumption.
econstructor. apply E_IfFalse. rewrite <- pe_bexp_correct.
assumption.

eapply E_Seq. assumption. apply eval_assign.
rewrite <- pe_compare_update.
rewrite <- assign_removes. assumption. assumption.

- (* PE_WhileTrue *)
edestruct IHHpel as [? ? ? Hskip ?]. assumption.
inversion Hskip. subst.
edestruct IHHpe2. assumption.
econstructor; eauto. omega.

- (* PE_While *) inversion Heval; subst.
+ (* E_WhileFalse *) econstructor. apply E_IfFalse.
rewrite <- pe_bexp_correct. assumption.
apply eval_assign.
rewrite <- assign_removes. inversion H2; subst; auto.
auto.
+ (* E_WhileTrue *)
edestruct IHHpel as [? ? ? Hskip ?]. assumption.
inversion Hskip. subst.
edestruct IHHpe2. assumption.
econstructor. apply E_IfTrue.
rewrite <- pe_bexp_correct. assumption.
repeat apply E_Seq. eauto. apply eval_assign.
rewrite <- pe_compare_update, <- assign_removes. assumption.
omega.

- (* PE_WhileFixedLoop *) exfalso.
generalize dependent st. intros n.
clear - H H0 IHHpel IHHpe2. generalize dependent st.
induction n using lt_wf_ind; intros st Heval. inversion Heval;
subst.
+ (* E_WhileFalse *) rewrite pe_bexp_correct, H in H7. inversion
H7.
+ (* E_WhileTrue *)
edestruct IHHpel as [? ? ? Hskip ?]. assumption.
inversion Hskip. subst.
edestruct IHHpe2. assumption.
rewrite <- (pe_compare_nil_update __ H0) in H7.
apply H1 in H7; [| omega]. inversion H7.

- (* PE_WhileFixed *) generalize dependent st.
induction n using lt_wf_ind; intros st Heval. inversion Heval;
subst.
+ (* E_WhileFalse *) rewrite pe_bexp_correct in H9. eauto.
+ (* E_WhileTrue *) rewrite pe_bexp_correct in H5.
edestruct IHHpel as [? ? ? Hskip ?]. assumption.
inversion Hskip. subst.
edestruct IHHpe2. assumption.
rewrite <- (pe_compare_nil_update __ H1) in H9.
apply H2 in H9; [| omega]. inversion H9.
econstructor; [ apply E_WhileTrue; eauto | assumption |

omega]. Qed.

```
Theorem pe_com_sound: forall c pe_st pe_st' c' c'', c / pe_st \\ c' / pe_st' / c'' ->
forall st''' n,
(c' / pe_st' / c'' / st \\ st'' # n) ->
(pe_update st pe_st = [ c ] st''').
Proof. intros c pe_st pe_st' c' c'' Hpe.
 induction Hpe;
 intros st''' n [st' n' Heval' Hle];
 try (inversion Heval; []; subst);
 try (inversion Heval'; []; subst); eauto.
 - (* PE_AssStatic *) rewrite <- pe_update_update_add. apply E_Ass.
   rewrite -> pe_aexp_correct. rewrite <- H. reflexivity.
 - (* PE_AssDynamic *) rewrite <- pe_update_update_remove. apply E_Ass.
   rewrite <- pe_aexp_correct. reflexivity.
 - (* PE_Seq *) apply E_Seq; eauto.
 - (* PE_IfTrue *) apply E_IfTrue.
   rewrite -> pe_bexp_correct. rewrite <- H. reflexivity.
   apply IHHe1. eauto.
 - (* PE_IfFalse *) apply E_IfFalse.
   rewrite -> pe_bexp_correct. rewrite <- H. reflexivity.
   apply IHHe1. eauto.
 - (* PE_If *) inversion Heval; subst; inversion H7; subst; clear H7.
   + (* E_WhileTrue *)
     apply ceval_deterministic in H7; [| apply eval_assign]. subst.
     rewrite <- assign_removes in Heval'.
     apply E_IfTrue. rewrite -> pe_bexp_correct. assumption.
     apply IHHe1. eauto.
   + (* E_WhileFalse *)
     apply ceval_deterministic in H7; [| apply eval_assign]. subst.
     rewrite <- pe_compare_update in Heval'.
     rewrite <- assign_removes in Heval'.
     apply E_IfFalse. rewrite -> pe_bexp_correct. assumption.
     apply IHHe1. eauto.
 - (* PE_WhileFalse *) apply E_WhileFalse.
   rewrite -> pe_bexp_correct. rewrite <- H. reflexivity.
 - (* PE_WhileTrue *) apply E_WhileTrue.
   rewrite -> pe_bexp_correct. rewrite <- H. reflexivity.
   apply IHHe1. eauto. apply IHHe2. eauto.
 - (* PE_While *) inversion Heval; subst.
   + (* E_WhileTrue *)
     inversion H9. subst. clear H9.
     inversion H10. subst. clear H10.
     apply ceval_deterministic in H11; [| apply eval_assign]. subst.
     rewrite <- pe_compare_update in Heval'.
     rewrite <- assign_removes in Heval'.
     apply E_WhileTrue. rewrite -> pe_bexp_correct. assumption.
     apply IHHe1. eauto.
   + (* E_WhileFalse *) apply ceval_count_sound in Heval'.
     apply ceval_deterministic in H7; [| apply eval_assign]. subst.
     rewrite <- assign_removes in Heval'.

inversion H2; subst.
* ( * c2'' = SKIP * ) inversion Heval'. subst. apply E_WhileFalse.
rewrite -> pe_bexp_correct. assumption.
* ( * c2'' = WHILE b1 DO c1 END * ) assumption.
- ( * PE_WhileFixedEnd * ) apply ceval_count_sound. apply Heval'.
- ( * PE_WhileFixedLoop * )
apply loop_never_stops in Heval. inversion Heval.
- ( * PE_WhileFixed * )
clear - H1 IHHpe1 IHHpe2 Heval.
remember (WHILE pe_bexp pe_st b1 DO c1';; c2' END)%imp as c'.
induction Heval;
inversion Heqc'; subst; clear Heqc'.
+ ( * E_WhileFalse * ) apply E_WhileFalse.
rewrite pe_bexp_correct. assumption.
+ ( * E_WhileTrue * )
assert (IHHeval2' : IHHeval2 (refl_equal _)).
apply ceval_count_complete in IHHeval2', inversion IHHeval2'.
clear IHHeval IHHeval2 IHHeval2'.
inversion Heval1. subst.
apply E_WhileTrue. rewrite pe_bexp_correct. assumption. eauto.
eapply IHHpe2. econstructor. assumption.
rewrite <- (pe_compare_nil_update _ _ H1). eassumption. apply
le_n.
Qed.
```

```
Corollary pe_com_correct: forall c pe_st pe_st' c', c / pe_st \\ c' / pe_st' / SKIP ->
forall st st'',
(pe_update st pe_st = [ c ] st'') <-> (exists st', st = [ c' ] st' /\ pe_update st' pe_st' = st'').
Proof. intros c pe_st pe_st' c' H st st''. split.
- ( * -> ) intros Heval.
apply ceval_count_complete in Heval. inversion Heval as [n
Heval'].
apply pe_com_complete with (st:=st) (st'':=st'') (n:=n) in H.
inversion H as [? ? ? Hskip ?]. inversion Hskip. subst. eauto.
assumption.
- ( * <- ) intros [st' [Heval Heq]]. subst st''.
eapply pe_com_sound in H. apply H.
econstructor. apply Heval. apply E_Skip. apply le_n.
Qed.
```

结束循环。

## 流程图程序的部分求值

与其直接对 WHILE 循环进行部分求值，对命令式程序进行部分求值的标准方法是将它们转换为流程图。换句话说，事实证明，向我们的语言添加标签和跳转会使部分求值变得容易得多。对流程图进行部分求值的结果是一个残余流程图。如果我们运气好，残余流程图中的跳转可以转换回 WHILE 循环，但这在一般情况下是不可能的；我们不


在此继续。

## Basic blocks

流程图由**基本块**组成，我们用归纳类型`block`来表示它们。基本块是一系列赋值（构造子`Assign`），最后以条件跳转（构造子`If`）或无条件跳转（构造子`Goto`）结束。跳转的目标由**标签**指定，标签可以是任意类型。因此，我们按标签的类型对`block`类型进行参数化。

```
Inductive block (Label:Type) : Type :=
| Goto : Label → block Label
| If : bexp → Label → Label → block Label
| Assign : string → aexp → block Label → block Label.
```

```
Arguments Goto (Label) __.
Arguments If (Label) __ __.
Arguments Assign (Label) __ __.
```

我们将上面在 Imp 中表达的“奇偶”程序作为贯穿示例。将此程序转换为流程图需要 4 个标签，因此我们定义以下类型。

```
Inductive parity_label : Type :=
| entry : parity_label
| loop : parity_label
| body : parity_label
| done : parity_label.
```

以下块是示例程序中`body`标签处的基本块。

```
Definition parity_body : block parity_label :=
Assign Y (Y - 1)
(Assign X (1 - X)
(Goto loop)).
```

给定初始状态，对基本块求值即计算最终状态和下一个要跳转的标签。因为基本块不**包含**循环或其他控制结构，基本块的求值是一个全函数——我们不需要担心非终止问题。

```
Fixpoint keval {L:Type} (st:state) (k : block L) : state * L :=
match k with
| Goto l ⇒ (st, l)
| If b l1 l2 ⇒ (st, if beval st b then l1 else l2)
| Assign i a k ⇒ keval (t_update st i (aeval st a)) k
end.
```

```
Example keval_example:
keval empty_st parity_body
= ((X !-> 1 ; Y !-> 0), loop).
```

## Flowchart programs

流程图程序只是一个将标签映射到基本块的查找函数。实际上，有些标签是停止状态，不映射到任何基本块。因此，更准确地说，标签类型为 L 的流程图程序是一个从 L 到 option (block L) 的函数。

```
Definition program (L:Type) : Type := L -> option (block L).
```

```
Definition parity : program parity_label := fun l ⇒
match l with
| entry ⇒ Some (Assign X 0 (Goto loop))
| loop ⇒ Some (If (l <= Y) body done)
| body ⇒ Some parity_body
| done ⇒ None (* halt *)
end.
```

与基本块不同，程序可能不终止，因此我们用归纳关系 peval 而非递归函数来建模程序的求值。

```
Inductive peval (L:Type) (p : program L)
: state -> L -> state -> Prop :=
| E_None: st l,
p l = None ->
peval p st l st l
| E_Some: st l k st' l' st'' l''',
p l = Some k ->
keval st k = (st', l') ->
peval p st' l' st'' l''' ->
peval p st l st''' l'''.
```

```
Example parity_eval: peval parity empty_st entry empty_st done.
Proof. erewrite f_equal with (f := fun st peval __ _ st_).
apply E_Some. reflexivity. reflexivity.
apply E_Some. reflexivity. reflexivity.
apply E_None. reflexivity.
apply functional_extensionality. intros i. rewrite t_update_same;
auto.
Qed.
```

## Partial Evaluation of Basic Blocks and Flowchart Programs

部分求值以系统的方式改变标签类型：如果原来的标签类型是 L，它将变成 pe_state * L。因此，原程序中的同一标签可能会与不同的部分状态配对，从而展开或膨胀为多个标签。例如，奇偶程序中的标签 loop 将变成两个标签：(((X,0)), loop) 和 (((X,1)), loop)。这种标签类型的变化体现在即将定义的 pe_block 和 pe_program 的类型中。

```
Fixpoint pe_block {L:Type} (pe_st:pe_state) (k : block L)
: block (pe_state * L) :=
match k with
| Goto l ⇒ Goto (pe_st, l)
| If b l1 l2 ⇒
  match pe_bexp pe_st b with
  | BTrue ⇒ Goto (pe_st, l1)
  | BFalse ⇒ Goto (pe_st, l2)
  | b' ⇒ If b' (pe_st, l1) (pe_st, l2)
  end
| Assign i a k ⇒
  match pe_aexp pe_st a with
  | Anum n ⇒ pe_block (pe_add pe_st i n) k
  | a' ⇒ Assign i a' (pe_block (pe_remove pe_st i) k)
  end
end.
```

```
Example pe_block_example:
pe_block [(X,0)] parity_body
= Assign Y (Y - 1) (Goto ((X,1), loop)).
```

```
Theorem pe_block_correct: (L:Type) st pe_st k st' pe_st' (l':L),
keval st (pe_block pe_st k) = (st', (pe_st', l')) ~
keval (pe_update st pe_st) k = (pe_update st' pe_st', l').
Proof. intros. generalize dependent st. generalize dependent st'.
induction k as [l | b l1 l2 | i a k].
intros st pe_st H.
- (* Goto *) inversion H; reflexivity.
- (* If *)
replace (keval st (pe_block pe_st (If b l1 l2)))
with (keval st (If (pe_bexp pe_st b) (pe_st, l1) (pe_st, l2)))
in H by (simpl; destruct (pe_bexp pe_st b); reflexivity).
simpl in *. rewrite pe_bexp_correct.
destruct (beval st (pe_bexp pe_st b)); inversion H; reflexivity.
- (* Assign *)
simpl in *. rewrite pe_aexp_correct.
destruct (pe_aexp pe_st a); simpl;
try solve [rewrite pe_update_update_add; apply IHk; apply H];
solve [rewrite pe_update_update_remove; apply IHk; apply H].
Qed.
```

```
Definition pe_program (L:Type) (p : program L)
: program (pe_state * L) :=
fun pe_l ⇒ match pe_l with
| (pe_st, l) ⇒ option_map (pe_block pe_st) (p l)
end.
```

```
Inductive pe_peval (L:Type) (p : program L)
(st:state) (pe_st:pe_state) (l:L) (st'o:state) (l':L) : Prop :=
| pe_peval_intro : st' pe_st',
peval (pe_program p) st (pe_st, l) st' (pe_st', l') ~
pe_update st' pe_st' = st'o ~
pe_peval p st pe_st l st'o l'.
```

```
Theorem pe_program_correct:
(L:Type) (p : program L) st pe_st l st'o l',
peval p (pe_update st pe_st) l st'o l' ~
pe_peval p st pe_st l st'o l'.
Proof. intros.
split.
- (* -> *) intros Heval.
remember (pe_update st pe_st) as sto.
generalize dependent pe_st. generalize dependent st.
induction Heval as
[ sto l Hlookup | sto l k st'o l' st''o l'' Hlookup Hkeval Heval
];
intros st pe_st Heqsto; subst sto.
+ (* E_None *) eapply pe_peval_intro. apply E_None.
simpl. rewrite Hlookup. reflexivity. reflexivity.
+ (* E_Some *)
remember (keval st (pe_block pe_st k)) as x.
destruct x as [st' [pe_st' l']].
symmetry in Heqx. erewrite pe_block_correct in Hkeval by apply
Heqx.
inversion Hkeval. subst st'o l'_. clear Hkeval.
destruct IHHkeval. reflexivity. subst st'o. clear IHHkeval.
eapply pe_peval_intro; [| reflexivity]. eapply E_Some; eauto.
simpl. rewrite Hlookup. reflexivity.
- (* <- *) intros [st' pe_st' Heqst'o].
remember (pe_st', l) as pe_st'1.
remember (pe_st', l') as pe_st'1'.
generalize dependent pe_st. generalize dependent l.
induction Heval as
[ st [pe_st' _ l_] Hlookup
| st [pe_st' _ l_] pe_k st' [pe_st'_ l'] st'' [pe_st'' l'']
Hlookup Hkeval Heval ];
intros l pe_st Heqst_st1;
inversion Heqpe_st_l; inversion Heqpe_st_l'1; repeat subst.
+ (* E_None *) apply E_None. simpl in Hlookup.
destruct (p l'); [ solve [ inversion Hlookup ] | reflexivity ].
+ (* E_Some *)
simpl in Hlookup. remember (p l) as k.
destruct k as [k|]; inversion Hlookup; subst.
eapply E_Some; eauto. apply pe_block_correct. apply Hkeval.
Qed.
(* Thu Feb 7 20:09:27 EST 2019 *)
```

## POSTSCRIPT

后记

恭喜：我们已经走到了最后！

## Looking Back

回顾

我们已经涵盖了大量内容。以下是对我们从《逻辑基础》开始所遵循的整个轨迹的快速回顾...

- 函数式编程：
    - "声明式"编程风格（对不可变数据结构进行递归，而不是对可变数组或指针结构进行循环）
    - 高阶函数
    - 多态
- 逻辑，软件工程的数学基础：
    - 逻辑 ~ 微积分
    - 软件工程 ~ 机械/土木工程
    - 归纳定义的集合和关系
    - 归纳证明
    - 证明对象
- Coq，工业级证明助手：
    - 函数式核心语言
    - 核心策略
    - 自动化
- 编程语言基础：
    - 用于精确指定的记号和定义技术
        - 抽象语法
        - 操作语义
        - 大步风格





- 小步风格
- 类型系统
- 程序等价
- 霍尔逻辑
- 类型系统的基本元理论
  - 进展与保存
- 子类型理论

## 环顾四周

这些核心主题的大规模应用无处不在，既存在于正在进行的研究项目中，也存在于现实世界的软件系统中。以下是一些涉及现实世界软件和硬件系统的正式、机器检查验证的近期示例，以让您了解当今正在进行的工作...

### CompCert

CompCert 是一个针对几乎所有 ISO C90 / ANSI C 语言的完全验证优化编译器，可为 x86、ARM 和 PowerPC 处理器生成代码。CompCert 的全部内容均使用 Gallina 编写，并使用 Coq 的提取设施提取为高效的 OCaml 程序。

> "CompCert 项目研究用于关键嵌入式软件的现实编译器的形式验证。此类经过验证的编译器附带数学上的、机器检查的证明，证明生成的可执行代码的行为完全符合源程序语义所规定的内容。通过排除编译器引入错误的可能性，经过验证的编译器增强了可以通过将形式方法应用于源程序所获得的保证。"

2011 年，CompCert 被纳入一项里程碑式研究，该研究使用 CSmith 工具对大量现实世界的 C 编译器进行模糊测试。CSmith 作者写道：

- 我们 CompCert 结果中引人注目的是，我们在所有其他编译器中发现的中端错误都不存在。截至 2011 年初，正在开发中的 CompCert 版本是我们测试过的唯一 CSmith 无法找到错误代码错误的编译器。这并非缺乏尝试：我们为此任务投入了大约六个 CPU 年。CompCert 表现出的明显不可破坏性支持一个强有力的论点，即在证明框架内开发编译器优化，其中安全检查是显式且经过机器检查的，对编译器用户具有切实的好处。

http://compcert.inria.fr

### seL4

seL4 是一个完全验证的微内核，被认为是世界上第一个具有端到端实现正确性和安全性强制执行证明的操作系统内核。它使用 C 和 ARM 汇编语言实现，并使用 Isabelle 进行规范和验证。代码作为开源提供。

> "seL4 已经过全面的形式验证：一个严格的过程，以数学方式证明其可执行代码在硬件上运行时，正确实现规范允许的行为，且不包含其他行为。此外，我们已证明规范具有所需的安全和安全属性（完整性和机密性）... 验证的成本远低于传统的高可靠性开发方法，同时提供了传统方法无法提供的保证。"

https://sel4.systems

### CertiKOS

CertiKOS 是一个从零开始的、完全验证的虚拟机监控程序，使用 CompCert C 编写并在 Coq 中验证。

> "CertiKOS 项目旨在为构建大规模认证系统软件开发一种新颖且实用的编程基础设施。通过结合编程语言、操作系统和形式方法的最新进展，我们希望攻克以下研究问题：(1) 哪种操作系统内核结构可以为可扩展性、安全性和韧性提供最佳支持？(2) 哪些语义模型和程序逻辑可以最好地捕捉这些抽象？(3) 开发此类认证内核的合适编程语言和环境是什么？以及 (4) 如何构建自动化设施，使认证软件开发真正实现规模化？"

http://flint.cs.yale.edu/certikos/

### Ironclad

Ironclad Apps 是一组完全验证的 Web 应用程序，包括一个用于安全签署声明的“公证人”、一个密码哈希器、一个多用户可信计数器和一个差分隐私数据库。

该系统使用面向验证的编程语言 Dafny 编写，并使用基于霍尔逻辑的验证工具 Boogie 进行验证。

> "Ironclad 应用程序允许用户将其数据安全地传输到远程机器，并保证在该机器上执行的每条指令都遵循应用程序行为的正式抽象规范。这不仅消除了缓冲区溢出、解析错误或数据泄漏等实现漏洞，而且还会告诉用户应用程序随时将如何表现。我们通过完整的低级软件验证提供这些保证。然后，我们使用加密和安全硬件，从经过验证的软件到远程用户启用安全通道。"

https://github.com/Microsoft/Ironclad/tree/master/ironclad-apps

### Verdi

Verdi 是一个用于实现和正式验证分布式系统的框架。

“Verdi 支持从理想化到现实的多种不同故障模型。Verdi 的经过验证的系统变换器 (VSTs) 封装了常见的容错技术。开发人员可以在理想化故障模型中验证应用程序，然后应用 VST 以获得在更具对抗性的环境中保证具有类似属性的应用程序。Verdi 使用 Coq 证明助手开发，系统被提取为 OCaml 以供执行。Verdi 系统（包括容错键值存储）可实现与未经验证的对照器相当的性能。”

http://verdi.uwplse.org

### DeepSpec

深度规范科学是一个 NSF“远征”项目（从 2016 年到 2020 年），专注于软件和硬件的完全功能正确性的规范和验证。它还赞助研讨会和暑期学校。

- 网站：http://deepspec.org/
- 概述演示文稿：
  - http://deepspec.org/about/
  - https://www.youtube.com/watch?v=IPNdsnRWBkk

### REMS

REMS 是一个关于主流系统严谨工程的欧洲项目。它为广泛的关键现实世界接口、协议和 API 产生了详细的形式规范，包括 C 语言、ELF 链接器格式、ARM、Power、MIPS、CHERI 和 RISC-V 指令集、ARM 和 Power 处理器的弱内存模型以及 POSIX 文件系统。

> 该项目专注于轻量级严谨方法：精确规范（事后和设计期间）以及针对规范进行测试，仅在某些情况下进行完全验证。该项目强调构建有用（且可重用）的语义和工具。我们正在构建一些关键计算抽象（处理器架构、编程语言、并发操作系统接口和网络协议）的准确全规模数学模型，研究如何做到这一点，并调查此类模型如何用于新的验证研究以及新的系统和编程语言研究。为支持所有这些工作，我们还在开发新的规范工具及其基础。

http://www.cl.cam.ac.uk/~pes20/rems/

### 其他

还有更多。其他值得查看的项目包括：

- Vellvm（LLVM 优化通道的形式规范和验证）
- Zach Tatlock 的经过形式认证的浏览器
- Tobias Nipkow 对大部分 Java 的形式化
- CakeML 经过验证的 ML 编译器
- Greg Morrisett 对 x86 指令集的形式规范以及 RockSalt 软件故障隔离工具（Google Native Client 的更好、更快、更安全的版本）
- Ur/Web，一种用于经过验证的 Web 应用程序的编程语言，嵌入在 Coq 中
- 普林斯顿经过验证的软件工具链

## 展望

一些了解更多信息的好地方...

- 本书包含若干可选章节，涵盖您可能发现有用的主题。请查看目录和章节依赖图以找到它们。
- 更多关于霍尔逻辑和程序验证
  - 《编程语言形式语义：导论》，Glynn Winskel 著 [Winskel 1993]。
  - 许多实用验证工具，例如 Microsoft 的 Boogie 系统、Java 扩展静态检查等。
- 更多关于编程语言基础：
  - 《基于 Isabelle/HOL 的具体语义》，Tobias Nipkow 和 Gerwin Klein 著 [Nipkow 2014]
  - 《类型与编程语言》，Benjamin C. Pierce 著 [Pierce 2002]。
  - 《编程语言实用基础》，Robert Harper 著 [Harper 2016]。
  - 《编程语言基础》，John C. Mitchell 著 [Mitchell 1996]。
- Iron Lambda（http://iron.ouroborus.net/）是一组针对复杂度逐渐增加的函数式语言的 Coq 形式化。它填补了软件基础课程结束与当前研究论文中出现的内容之间的部分差距。该集合至少包含若干 STLC 和多态 lambda 演算（系统 F）变体的进展和保存定理。
- 最后，以下是一些编程语言和形式验证的主要会议：
  - 编程语言原理 (POPL)
  - 编程语言设计与实现 (PLDI)
  - 函数式编程国际会议 (ICFP)
  - 计算机辅助验证 (CAV)
  - 交互式定理证明 (ITP)
  - 认证程序与证明 (CPP)
  - SPLASH/OOPSLA 会议
  - 原理与实践研讨会 (PIP)





## CoqPL 工作坊

(* Thu Feb 7 20:09:27 EST 2019 *)

## 参考文献

### BIB

### 本卷引用的资源

- [Aydemir 2008] Brian Aydemir, Arthur Charguéraud, Benjamin C. Pierce, Randy Pollack, 和 Stephanie Weirich. 《工程化形式元理论》. 在 ACM SIGPLAN-SIGACT 编程语言原理研讨会 (POPL), 旧金山, 加利福尼亚, 第 3-15 页. ACM, 2008 年 1 月. http://www.cis.upenn.edu/~bcpierce/papers/binders.pdf
- [Harper 2015] 《编程语言实践基础》, Robert Harper 著. 剑桥大学出版社. 第二版, 2016. http://tinyurl.com/z82xwta
- [Mitchell 1996] 《编程语言基础》, John C. Mitchell 著. MIT 出版社, 1996. http://tinyurl.com/zkosawv
- [Nipkow 2014] 《使用 Isabelle/HOL 的具体语义》, Tobias Nipkow 和 Gerwin Klein 著. Springer, 2014. http://www.concrete-semantics.org
- [Pierce 2002] 《类型与编程语言》, Benjamin C. Pierce 著. MIT 出版社, 2002. http://tinyurl.com/gtnudmu
- [Pugh 1991] Pugh, William. “Omega 测试：一种用于依赖性分析的快速实用整数规划算法.” 1991 年 ACM/IEEE 超级计算会议论文集. ACM, 1991. http://dl.acm.org/citation.cfm?id=125848
- [Winskel 1993] 《编程语言形式语义：导论》, Glynn Winskel 著. MIT 出版社, 1993. http://tinyurl.com/j2k6Gev7

- 全局索引 ABCDEFGHIJKLMNOPQRSTUVWXYZ: _ (1911 个条目)
- 记法索引 ABCDEFGHIJKLMNOPQRSTUVWXYZ: _ (132 个条目)
- 模块索引 ABCDEFGHIJKLMNOPQRSTUVWXYZ_ (65 个条目)
- 变量索引 ABCDEFGHIJKLMNOPQRSTUVWXYZ_ (7 个条目)
- 库索引 ABCDEFGHIJKLMNOPQRSTUVWXYZ_ (22 个条目)
- 构造子索引 ABCDEFGHIJKLMNOPQRSTUVWXYZ_ (670 个条目)
- 引理索引 ABCDEFGHIJKLMNOPQRSTUVWXYZ_ (455 个条目)
- 公理索引 ABCDEFGHIJKLMNOPQRSTUVWXYZ_ (11 个条目)
- 归纳索引 ABCDEFGHIJKLMNOPQRSTUVWXYZ_ (121 个条目)
- 节索引 ABCDEFGHIJKLMNOPQRSTUVWXYZ_ (3 个条目)
- 缩写索引 ABCDEFGHIJKLMNOPQRSTUVWXYZ_ (55 个条目)
- 定义索引 ABCDEFGHIJKLMNOPQRSTUVWXYZ_ (370 个条目)

## 全局索引

### A

- abs [构造子, 在 PLF.Sub 中]
- abs [构造子, 在 PLF.RecordSub 中]
- abs [构造子, 在 PLF.Norm 中]
- abs_arrow [引理, 在 PLF.Sub 中]
- abs_arrow [引理, 在 PLF.RecordSub 中]
- aequiv [定义, 在 PLF.Equiv 中]
- aequiv_example [引理, 在 PLF.Equiv 中]
- aeval_weakening [引理, 在 PLF.Equiv 中]
- afi_abs [构造子, 在 PLF.RecordSub 中]
- afi_abs [构造子, 在 PLF.Sub 中]
- afi_abs [构造子, 在 PLF.Norm 中]
- afi_app1 [构造子, 在 PLF.Norm 中]
- afi_app1 [构造子, 在 PLF.Sub 中]
- afi_app1 [构造子, 在 PLF.RecordSub 中]
- afi_app2 [构造子, 在 PLF.Sub 中]
- afi_app2 [构造子, 在 PLF.RecordSub 中]
- afi_app2 [构造子, 在 PLF.Norm 中]
- afi_fst [构造子, 在 PLF.Norm 中]
- afi_pair1 [构造子, 在 PLF.Norm 中]
- afi_pair2 [构造子, 在 PLF.Norm 中]
- afi_proj [构造子, 在 PLF.RecordSub 中]
- afi_rhead [构造子, 在 PLF.RecordSub 中]
- afi_rtail [构造子, 在 PLF.RecordSub 中]
- afi_snd [构造子, 在 PLF.Norm 中]
- afi_test0 [构造子, 在 PLF.Norm 中]
- afi_test1 [构造子, 在 PLF.Norm 中]
- afi_test1 [构造子, 在 PLF.Sub 中]
- afi_test2 [构造子, 在 PLF.Sub 中]
- afi_test2 [构造子, 在 PLF.Norm 中]
- afi_test3 [构造子, 在 PLF.Sub 中]
- afi_var [构造子, 在 PLF.RecordSub 中]
- afi_var [构造子, 在 PLF.Norm 中]
- afi_var [构造子, 在 PLF.Sub 中]
- always_loop_hoare [引理, 在 PLF.Hoare 中]
- app [构造子, 在 PLF.RecordSub 中]
- app [构造子, 在 PLF.Sub 中]
- app [构造子, 在 PLF.Norm 中]
- appears_free_in [归纳定义, 在 PLF.Sub 中]
- appears_free_in [归纳定义, 在 PLF.RecordSub 中]
- appears_free_in [归纳定义, 在 PLF.Norm 中]
- Arrow [构造子, 在 PLF.RecordSub 中]
- Arrow [构造子, 在 PLF.Sub 中]
- Arrow [构造子, 在 PLF.Norm 中]
- Assertion [定义, 在 PLF.Hoare 中]
- assert_implies [定义, 在 PLF.Hoare 中]
- Assign [构造子, 在 PLF.PE 中]
- assign [定义, 在 PLF.PE 中]
- assigned [定义 在 PLF.PE 中]
- assign_aequiv [引理, 在 PLF.Equiv 中]
- assign_removes [引理, 在 PLF.PE 中]
- assn_sub [定义, 在 PLF.Hoare 中]
- assn_sub_example [定义, 在 PLF.Hoare 中]
- assn_sub_example2 [定义, 在 PLF.Hoare 中]
- astep [归纳定义, 在 PLF.Smallstep 中]
- AS_Id [构造子, 在 PLF.Smallstep 中]
- AS_Minus [构造子, 在 PLF.Smallstep 中]
- AS_Minus1 [构造子, 在 PLF.Smallstep 中]
- AS_Minus2 [构造子, 在 PLF.Smallstep 中]
- AS_Mult [构造子, 在 PLF.Smallstep 中]
- AS_Mult1 [构造子, 在 PLF.Smallstep 中]
- AS_Mult2 [构造子, 在 PLF.Smallstep 中]
- AS_Plus [构造子, 在 PLF.Smallstep 中]
- AS_Plus1 [构造子, 在 PLF.Smallstep 中]
- AS_Plus2 [构造子, 在 PLF.Smallstep 中]
- atrans_sound [定义, 在 PLF.Equiv 中]
- aval [归纳定义, 在 PLF.Smallstep 中]
- av_num [构造子, 在 PLF.Smallstep 中]

### B

- Base [构造子, 在 PLF.Sub 中]
- Base [构造子, 在 PLF.RecordSub 中]
- bassn [定义, 在 PLF.Hoare 中]
- bassn_eval_false [引理, 在 PLF.HoareAsLogic 中]
- bequiv [定义, 在 PLF.Equiv 中]
- bequiv_example [引理, 在 PLF.Equiv 中]
- bexp_eval_false [引理, 在 PLF.Hoare 中]
- bexp_eval_true [引理, 在 PLF.Hoare 中]
- Bib [库]
- block [归纳定义, 在 PLF.PE 中]
- body [构造子, 在 PLF.PE 中]
- Bool [构造子, 在 PLF.Sub 中]
- Bool [构造子, 在 PLF.Types 中]
- Bool [构造子, 在 PLF.Norm 中]
- bool_canonical [引理, 在 PLF.Types 中]
- boxer [构造子, 在 PLF.LibTactics 中]
- Boxer [归纳定义, 在 PLF.LibTactics 中]
- bstep [归纳定义, 在 PLF.Smallstep 中]
- BS_AndFalse [构造子, 在 PLF.Smallstep 中]
- BS_AndStep [构造子, 在 PLF.Smallstep 中]
- BS_AndTrueFalse [构造子, 在 PLF.Smallstep 中]
- BS_AndTrueTrue [构造子, 在 PLF.Smallstep 中]
- BS_Eq [构造子, 在 PLF.Smallstep 中]
- BS_Eq1 [构造子, 在 PLF.Smallstep 中]
- BS_Eq2 [构造子, 在 PLF.Smallstep 中]
- BS_LtEq [构造子, 在 PLF.Smallstep 中]
- BS_LtEq1 [构造子, 在 PLF.Smallstep 中]
- BS_LtEq2 [构造子, 在 PLF.Smallstep 中]
- BS_NotFalse [构造子, 在 PLF.Smallstep 中]
- BS_NotStep [构造子, 在 PLF.Smallstep 中]
- BS_NotTrue [构造子, 在 PLF.Smallstep 中]
- btrans_sound [定义, 在 PLF.Equiv 中]
- bvalue [归纳定义, 在 PLF.Types 中]
- bv_fls [构造子, 在 PLF.Types 中]
- bv_tru [构造子, 在 PLF.Types 中]

## 索引

- C [构造子, 在 PLF.Smallstep 中]
- canonical_forms_of_arrow_types [引理, 在 PLF.RecordSub 中]
- canonical_forms_of_arrow_types [引理, 在 PLF.Sub 中]
- canonical_forms_of_Bool [引理, 在 PLF.Sub 中]
- capapprox [定义, 在 PLF.Equiv 中]
- CAss_congruence [引理, 在 PLF.Equiv 中]
- cequiv [定义, 在 PLF.Equiv 中]
- ceval_extensionality [引理, 在 PLF.PE 中]
- Cfl_congruence [引理, 在 PLF.Equiv 中]
- Clmp [模块, 在 PLF.Smallstep 中]
- Clmp.CAss [构造子, 在 PLF.Smallstep 中]
- Clmp.Cfl [构造子, 在 PLF.Smallstep 中]
- Clmp.cmultistep [定义, 在 PLF.Smallstep 中]
- Clmp.com [归纳定义, 在 PLF.Smallstep 中]
- Clmp.CPar [构造子, 在 PLF.Smallstep 中]
- Climp.CSeq [构造子, 在 PLF.Smallstep 中]
- Climp.CSkip [构造子, 在 PLF.Smallstep 中]
- Climp.cstep [归纳定义, 在 PLF.Smallstep 中]
- Climp.CS_Ass [构造子, 在 PLF.Smallstep 中]
- Climp.CS_AssStep [构造子, 在 PLF.Smallstep 中]
- Climp.CS_IfFalse [构造子, 在 PLF.Smallstep 中]
- Climp.CS_IfStep [构造子, 在 PLF.Smallstep 中]
- Climp.CS_IfTrue [构造子, 在 PLF.Smallstep 中]
- Climp.CS_Par1 [构造子, 在 PLF.Smallstep 中]
- Climp.CS_Par2 [构造子, 在 PLF.Smallstep 中]
- Climp.CS_SeqFinish [构造子, 在 PLF.Smallstep 中]
- Climp.CS_SeqStep [构造子, 在 PLF.Smallstep 中]
- Climp.CS_While [构造子, 在 PLF.Smallstep 中]
- Climp.CWhile [构造子, 在 PLF.Smallstep 中]
- Climp.par_body_n [引理, 在 PLF.Smallstep 中]
- Climp.par_body_n__Sn [引理, 在 PLF.Smallstep 中]
- Climp.par_loop [定义, 在 PLF.Smallstep 中]
- Climp.par_loop_any_X [引理, 在 PLF.Smallstep 中]
- Climp.par_loop_example_0 [定义, 在 PLF.Smallstep 中]
- Climp.par_loop_example_2 [定义, 在 PLF.Smallstep 中]
- ->' x '/' x'\<sim>Climp::x' '/' x' -->' x' '/' x [记法, 在 PLF.Smallstep 中]
- ->' x '/' x'\<sim>Climp::x'' '/' x' -->' x' '/' x [记法, 在 PLF.Smallstep 中]
- Climp::x' -->' x [记法, 在 PLF.Smallstep 中]
- Climp::x' -->' x [记法, 在 PLF.Smallstep 中]
- Climp::'PAR' x 'WITH' x 'END' [记法, 在 PLF.Smallstep 中]
- Climp::'SKIP' [记法, 在 PLF.Smallstep 中]
- Climp::'TEST' x 'THEN' x 'ELSE' x 'FI' [记法, 在 PLF.Smallstep 中]
- Climp::'WHILE' x 'DO' x 'END' [记法, 在 PLF.Smallstep 中]
- closed [定义, 在 PLF.Norm 中]
- closed_env [定义, 在 PLF.Norm 中]
- cmin [定义, 在 PLF.Equiv 中]
- cmin_minimal [引理, 在 PLF.Equiv 中]
- COIND [定义, 在 PLF.LibTactics 中]
- Combined [模块, 在 PLF.Smallstep 中]
- Combined.C [构造子, 在 PLF.Smallstep 中]
- Combined.fls [构造子, 在 PLF.Smallstep 中]
- Combined.P [构造子, 在 PLF.Smallstep 中]
- Combined.step [归纳定义, 在 PLF.Smallstep 中]
- Combined.ST_If [构造子, 在 PLF.Smallstep 中]
- Combined.ST_IffFalse [构造子, 在 PLF.Smallstep 中]
- Combined.ST_IffTrue [构造子, 在 PLF.Smallstep 中]
- Combined.ST_PlusConstConst [构造子, 在 PLF.Smallstep 中]
- Combined.ST_Plus1 [构造子, 在 PLF.Smallstep 中]
- Combined.ST_Plus2 [构造子, 在 PLF.Smallstep 中]
- Combined.test [构造子, 在 PLF.Smallstep 中]
- Combined.tm [归纳定义, 在 PLF.Smallstep 中]
- Combined.tru [构造子, 在 PLF.Smallstep 中]
- Combined.value [归纳定义, 在 PLF.Smallstep 中]
- Combined.v_const [构造子, 在 PLF.Smallstep 中]
- Combined.v_fls [构造子, 在 PLF.Smallstep 中]
- Combined.v_tru [构造子, 在 PLF.Smallstep 中]
- ->' x'>Combined::x' -->' x [记法, 在 PLF.Smallstep 中]
- compiler_is_correct [引理, 在 PLF.Smallstep 中]
- compiler_is_correct_statement [定义, 在 PLF.Smallstep 中]
- congruence_demo_1 [引理, 在 PLF.UseAuto 中]
- congruence_demo_2 [引理, 在 PLF.UseAuto 中]
- congruence_demo_3 [引理, 在 PLF.UseAuto 中]
- congruence_demo_4 [引理, 在 PLF.UseAuto 中]
- congruence_example [定义, 在 PLF.Equiv 中]




- context [定义, 在 PLF.Sub 中]
- context [定义, 在 PLF.RecordSub 中]
- context [定义, 在 PLF.Norm 中]
- context_invariance [引理, 在 PLF.Sub 中]
- context_invariance [引理, 在 PLF.Norm 中]
- context_invariance [引理, 在 PLF.RecordSub 中]
- CSeq_congruence [引理, 在 PLF.Equiv 中]
- cstep [归纳型, 在 PLF.Smallstep 中]
- CS_Ass [构造子, 在 PLF.Smallstep 中]
- CS_AssStep [构造子, 在 PLF.Smallstep 中]
- CS_IfFalse [构造子, 在 PLF.Smallstep 中]
- CS_IfStep [构造子, 在 PLF.Smallstep 中]
- CS_IfTrue [构造子, 在 PLF.Smallstep 中]
- CS_SeqFinish [构造子, 在 PLF.Smallstep 中]
- CS_SeqStep [构造子, 在 PLF.Smallstep 中]
- CS_While [构造子, 在 PLF.Smallstep 中]
- ctrans_sound [定义, 在 PLF.Equiv 中]
- CWhile_congruence [引理, 在 PLF.Equiv 中]
- c3 [定义, 在 PLF.Equiv 中]
- c3_c4_different [引理, 在 PLF.Equiv 中]
- c4 [定义, 在 PLF.Equiv 中]

## D
- DCA [构造子, 在 PLF.Hoare2 中]
- DCif [构造子, 在 PLF.Hoare2 中]
- dcom [归纳型, 在 PLF.Hoare2 中]
- DCPost [构造子, 在 PLF.Hoare2 中]
- DCPre [构造子, 在 PLF.Hoare2 中]
- DCSeq [构造子, 在 PLF.Hoare2 中]
- DCSkip [构造子, 在 PLF.Hoare2 中]
- DCWhile [构造子, 在 PLF.Hoare2 中]
- decorated [归纳型, 在 PLF.Hoare2 中]
- Decorated [构造子, 在 PLF.Hoare2 中]
- dec0 [定义, 在 PLF.Hoare2 中]
- dec1 [定义, 在 PLF.Hoare2 中]
- dec_correct [定义, 在 PLF.Hoare2 中]
- dec_while [定义, 在 PLF.Hoare2 中]
- dec_while_correct [引理, 在 PLF.Hoare2 中]
- DemoAbsurd1 [节, 在 PLF.UseAuto 中]
- demo_auto_absurd_1 [引理, 在 PLF.UseAuto 中]
- demo_auto_absurd_2 [引理, 在 PLF.UseAuto 中]
- demo_clears_all_and_clears_but [引理, 在 PLF.LibTactics 中]
- demo_false [引理, 在 PLF.UseAuto 中]
- demo_false [引理, 在 PLF.UseTactics 中]
- demo_false_arg [引理, 在 PLF.UseTactics 中]
- demo_hint_unfold_context_1 [引理, 在 PLF.UseAuto 中]
- demo_hint_unfold_context_2 [引理, 在 PLF.UseAuto 中]
- demo_hint_unfold_goal_1 [引理, 在 PLF.UseAuto 中]
- demo_hint_unfold_goal_2 [引理, 在 PLF.UseAuto 中]
- demo_tryfalse [引理, 在 PLF.UseTactics 中]
- deterministic [定义, 在 PLF.Smallstep 中]
- DeterministicImp [模块, 在 PLF.UseAuto 中]
- DeterministicImp.ceval_deterministic [引理, 在 PLF.UseAuto 中]
- DeterministicImp.ceval_deterministic' [引理, 在 PLF.UseAuto 中]
- DeterministicImp.ceval_deterministic'' [引理, 在 PLF.UseAuto 中]
- DeterministicImp.ceval_deterministic''' [引理, 在 PLF.UseAuto 中]
- dfib [定义, 在 PLF.Hoare2 中]
- dfib_correct [引理, 在 PLF.Hoare2 中]
- div_mod_dec [定义, 在 PLF.Hoare2 中]
- div_mod_dec_correct [引理, 在 PLF.Hoare2 中]
- done [构造子, 在 PLF.PE 中]
- dpow2_down [定义, 在 PLF.Hoare2 中]
- dpow2_down_correct [引理, 在 PLF.Hoare2 中]
- drop [定义, 在 PLF.Norm 中]
- duplicate_subst [引理, 在 PLF.Norm 中]
- dup_lemma [引理, 在 PLF.LibTactics 中]

## E
- empty_pe_state [定义, 在 PLF.PE 中]
- entry [构造子, 在 PLF.PE 中]
- env [定义, 在 PLF.Norm 中]
- EqualityExamples [模块, 在 PLF.UseTactics 中]
- EqualityExamples.big_expression_using [公理, 在 PLF.UseTactics 中]
- EqualityExamples.demo_applys_eq_1 [引理, 在 PLF.UseTactics 中]
- EqualityExamples.demo_applys_eq_2 [引理, 在 PLF.UseTactics 中]
- EqualityExamples.demo_applys_eq_3 [引理, 在 PLF.UseTactics 中]
- EqualityExamples.demo_fequals [引理, 在 PLF.UseTactics 中]
- EqualityExamples.demo_substs [引理, 在 PLF.UseTactics 中]
- EqualityExamples.mult_0_plus [引理, 在 PLF.UseTactics 中]
- EqualityExamples.mult_0_plus' [引理, 在 PLF.UseTactics 中]
- EqualityExamples.mult_0_plus'' [引理, 在 PLF.UseTactics 中]
- equality_by_auto [引理, 在 PLF.UseAuto 中]
- equalsLemma [节, 在 PLF.LibTactics 中]
- equalsLemma.A0 [变量, 在 PLF.LibTactics 中]
- equalsLemma.A1 [变量, 在 PLF.LibTactics 中]
- equalsLemma.A2 [变量, 在 PLF.LibTactics 中]
- equalsLemma.A3 [变量, 在 PLF.LibTactics 中]
- equalsLemma.A4 [变量, 在 PLF.LibTactics 中]
- equalsLemma.A5 [变量, 在 PLF.LibTactics 中]
- equalsLemma.A6 [变量, 在 PLF.LibTactics 中]
- equals_0 [引理, 在 PLF.LibTactics 中]
- equals_1 [引理, 在 PLF.LibTactics 中]
- equals_2 [引理, 在 PLF.LibTactics 中]
- equals_3 [引理, 在 PLF.LibTactics 中]
- equals_4 [引理, 在 PLF.LibTactics 中]
- equals_5 [引理, 在 PLF.LibTactics 中]
- Equiv [引理, 在 PLF.LibTactics 中]
- Equiv [库]
- equiv_classes [定义, 在 PLF.Equiv 中]
- eq' [定义, 在 PLF.LibTactics 中]
- ev [归纳型, 在 PLF.Hoare2 中]
- eval [归纳型, 在 PLF.Smallstep 中]
- evalF [定义, 在 PLF.Smallstep 中]
- evalF_eval [引理, 在 PLF.Smallstep 中]
- eval_assign [引理, 在 PLF.PE 中]
- eval_multistep [引理, 在 PLF.Smallstep 中]
- ev_SS [构造子, 在 PLF.Hoare2 中]
- ev_0 [构造子, 在 PLF.Hoare2 中]
- Examples [模块, 在 PLF.Sub 中]
- Examples [模块, 在 PLF.RecordSub 中]

## 索引
- ExamplesInstantiations [模块, 在 PLF.UseTactics 中]
- ExamplesInstantiations.substitution_preserves_typing [引理, 在 PLF.UseTactics 中]
- ExamplesLets [模块, 在 PLF.UseTactics 中]
- ExamplesLets.demo_lets_underscore [引理, 在 PLF.UseTactics 中]
- ExamplesLets.demo_lets_1 [引理, 在 PLF.UseTactics 中]
- ExamplesLets.demo_lets_2 [引理, 在 PLF.UseTactics 中]
- ExamplesLets.demo_lets_3 [引理, 在 PLF.UseTactics 中]
- ExamplesLets.demo_lets_4 [引理, 在 PLF.UseTactics 中]
- ExamplesLets.demo_lets_5 [引理, 在 PLF.UseTactics 中]
- ExamplesLets.typing_inversion_var [公理, 在 PLF.UseTactics 中]
- Examples.A [缩写, 在 PLF.Sub 中]
- Examples.A [缩写, 在 PLF.RecordSub 中]
- Examples.B [缩写, 在 PLF.Sub 中]
- Examples.B [缩写, 在 PLF.RecordSub 中]
- Examples.C [缩写, 在 PLF.Sub 中]
- Examples.C [缩写, 在 PLF.RecordSub 中]
- Examples.Employee [定义, 在 PLF.Sub 中]
- Examples.Float [缩写, 在 PLF.Sub 中]
- Examples.I [缩写, 在 PLF.RecordSub 中]
- Examples.Integer [缩写, 在 PLF.Sub 中]
- Examples.j [缩写, 在 PLF.RecordSub 中]
- Examples.k [缩写, 在 PLF.RecordSub 中]
- Examples.Person [定义, 在 PLF.Sub 中]
- Examples.String [缩写, 在 PLF.Sub 中]
- Examples.Student [定义, 在 PLF.Sub 中]
- Examples.subtyping_example_0 [定义, 在 PLF.RecordSub 中]
- Examples.subtyping_example_0 [定义, 在 PLF.Sub 中]
- Examples.subtyping_example_1 [定义, 在 PLF.RecordSub 中]
- Examples.subtyping_example_1 [定义, 在 PLF.Sub 中]
- Examples.subtyping_example_2 [定义, 在 PLF.RecordSub 中]
- Examples.subtyping_example_2 [定义, 在 PLF.Sub 中]
- Examples.subtyping_example_3 [定义, 在 PLF.RecordSub 中]
- Examples.subtyping_example_4 [定义, 在 PLF.RecordSub 中]
- Examples.sub_employee_person [定义, 在 PLF.Sub 中]
- Examples.sub_student_person [定义, 在 PLF.Sub 中]
- Examples.TRcd_j [定义, 在 PLF.RecordSub 中]
- Examples.TRcd_kj [定义, 在 PLF.RecordSub 中]
- Examples.x [缩写, 在 PLF.Sub 中]
- Examples.x [缩写, 在 PLF.RecordSub 中]
- Examples.y [缩写, 在 PLF.Sub 中]
- Examples.y [缩写, 在 PLF.RecordSub 中]
- Examples.z [缩写, 在 PLF.Sub 中]
- Examples.z [缩写, 在 PLF.RecordSub 中]
- Examples2 [模块, 在 PLF.RecordSub 中]
- Examples2 [模块, 在 PLF.Sub 中]
- Examples2.TRcd_kj [定义, 在 PLF.RecordSub 中]
- Examples2.typing_example_0 [定义, 在 PLF.RecordSub 中]
- Examples2.typing_example_1 [定义, 在 PLF.RecordSub 中]
- Examples2.typing_example_2 [定义, 在 PLF.RecordSub 中]
- ExAssertions [模块, 在 PLF.Hoare 中]
- ExAssertions.as1 [定义, 在 PLF.Hoare 中]
- ExAssertions.as2 [定义, 在 PLF.Hoare 中]
- ExAssertions.as3 [定义, 在 PLF.Hoare 中]
- ExAssertions.as4 [定义, 在 PLF.Hoare 中]
- ExAssertions.as5 [定义, 在 PLF.Hoare 中]
- ExAssertions.as6 [定义, 在 PLF.Hoare 中]
- extract [定义, 在 PLF.Hoare2 中]
- extract_dec [定义, 在 PLF.Hoare2 中]
- E_Const [构造子, 在 PLF.Smallstep 中]
- E_None [构造子, 在 PLF.PE 中]
- E_Plus [构造子, 在 PLF.Smallstep 中]
- E_Some [构造子, 在 PLF.PE 中]

## F
- False_and_P_imp [引理, 在 PLF.HoareAsLogic 中]
- fib [定义, 在 PLF.Hoare2 中]
- fib_eqn [引理, 在 PLF.Hoare2 中]
- find_parity [定义, 在 PLF.Hoare2 中]
- find_parity_correct [引理, 在 PLF.Hoare2 中]
- find_parity_correct' [引理, 在 PLF.Hoare2 中]
- find_parity_dec [定义, 在 PLF.Hoare2 中]
- find_parity_dec' [定义, 在 PLF.Hoare2 中]
- FindTry [模块, 在 PLF.Typechecking 中]
- FirstTry.type_check [定义, 在 PLF.Typechecking 中]
- fls [构造子, 在 PLF.Norm 中]
- fls [构造子, 在 PLF.Types 中]
- fls [构造子, 在 PLF.Sub 中]
- fold_aexp_ex1 [定义, 在 PLF.Equiv 中]
- fold_aexp_ex2 [定义, 在 PLF.Equiv 中]
- fold_bexp_ex1 [定义, 在 PLF.Equiv 中]
- fold_bexp_ex2 [定义, 在 PLF.Equiv 中]
- fold_com_ex1 [定义, 在 PLF.Equiv 中]
- fold_constants_aexp [定义, 在 PLF.Equiv 中]
- fold_constants_aexp_sound [引理, 在 PLF.Equiv 中]
- fold_constants_bexp [定义, 在 PLF.Equiv 中]
- fold_constants_bexp_sound [引理, 在 PLF.Equiv 中]
- fold_constants_com [定义, 在 PLF.Equiv 中]
- fold_constants_com_sound [引理, 在 PLF.Equiv 中]
- free_in_context [引理, 在 PLF.RecordSub 中]
- free_in_context [引理, 在 PLF.Norm 中]
- free_in_context [引理, 在 PLF.Sub 中]
- fst [构造子, 在 PLF.Norm 中]

## G
- GenExample [模块, 在 PLF.UseTactics 中]
- GenExample.substitution_preserves_typing [引理, 在 PLF.UseTactics 中]
- Goto [构造子, 在 PLF.PE 中]
- gt_not_le [公理, 在 PLF.UseAuto 中]

## H
- halts [定义, 在 PLF.Norm 中]
- has_type [归纳型, 在 PLF.Sub 中]
- has_type [归纳型, 在 PLF.Types 中]
- has_type [归纳型, 在 PLF.RecordSub 中]
- has_type [归纳型, 在 PLF.Norm 中]



- has_type_not [定义, 在 PLF.Types]
- has_type_1 [定义, 在 PLF.Types]
- has_type_wf [引理, 在 PLF.RecordSub]
- Himp [模块, 在 PLF.Equiv]
- Himp [模块, 在 PLF.Hoare]
- Himp.CASgn [构造子, 在 PLF.Hoare]
- Himp.CAAss [构造子, 在 PLF.Equiv]
- Himp.cequiv [定义, 在 PLF.Equiv]
- Himp.ceval [归纳, 在 PLF.Equiv]
- Himp.ceval [归纳, 在 PLF.Hoare]
- Himp.CHavoc [构造子, 在 PLF.Hoare]
- Himp.CHavoc [构造子, 在 PLF.Equiv]
- Himp.CIf [构造子, 在 PLF.Hoare]
- Himp.CIf [构造子, 在 PLF.Equiv]
- Himp.cm [构造子, 在 PLF.Equiv]
- Himp.cm [归纳, 在 PLF.Equiv]
- Himp.cm [归纳, 在 PLF.Hoare]
- Himp.CSeq [构造子, 在 PLF.Hoare]
- Himp.CSeq [构造子, 在 PLF.Equiv]
- Himp.CSkip [构造子, 在 PLF.Hoare]
- Himp.CSkip [构造子, 在 PLF.Equiv]
- Himp.CWhile [构造子, 在 PLF.Hoare]
- Himp.CWhile [构造子, 在 PLF.Equiv]
- Himp.E_Ass [构造子, 在 PLF.Equiv]
- Himp.E_Ass [构造子, 在 PLF.Hoare]
- Himp.E_Havoc [构造子, 在 PLF.Hoare]
- Himp.E_IfFalse [构造子, 在 PLF.Hoare]
- Himp.E_IfFalse [构造子, 在 PLF.Equiv]
- Himp.E_IfTrue [构造子, 在 PLF.Equiv]
- Himp.E_IfTrue [构造子, 在 PLF.Hoare]
- Himp.E_Seq [构造子, 在 PLF.Equiv]
- Himp.E_Seq [构造子, 在 PLF.Hoare]
- Himp.E_Skip [构造子, 在 PLF.Hoare]
- Himp.E_Skip [构造子, 在 PLF.Equiv]
- Himp.E_WhileFalse [构造子, 在 PLF.Hoare]
- Himp.E_WhileFalse [构造子, 在 PLF.Equiv]
- Himp.E_WhileTrue [构造子, 在 PLF.Equiv]
- Himp.E_WhileTrue [构造子, 在 PLF.Hoare]
- Himp.havoc_example1 [定义, 在 PLF.Equiv]
- Himp.havoc_example2 [定义, 在 PLF.Equiv]
- Himp.havoc_pre [定义, 在 PLF.Hoare]
- Himp.hoare_havoc [引理, 在 PLF.Hoare]
- Himp.hoare_triple [定义, 在 PLF.Hoare]
- Himp.manual_grade_for_Check_rule_for_HAVOC [定义, 在 PLF.Equiv]
- Himp.pcopy [定义, 在 PLF.Equiv]
- Himp.ptwice [定义, 在 PLF.Equiv]
- Himp.ptwice_cequiv_pcopy [引理, 在 PLF.Equiv]
- Himp.pXY [定义, 在 PLF.Equiv]
- Himp.pXY_cequiv_pXYX [引理, 在 PLF.Equiv]
- Himp.pYX [定义, 在 PLF.Equiv]
- Himp.p1 [定义, 在 PLF.Equiv]
- Himp.p1_may_diverge [引理, 在 PLF.Equiv]
- Himp.p1_p2_cequiv [引理, 在 PLF.Equiv]
- Himp.p2 [定义, 在 PLF.Equiv]
- Himp.p2_may_diverge [引理, 在 PLF.Equiv]
- Himp.p3 [定义, 在 PLF.Equiv]
- Himp.p3_p4_inequiv [引理, 在 PLF.Equiv]
- Himp.p4 [定义, 在 PLF.Equiv]
- Himp.p4 [定义, 在 PLF.Equiv]
- Himp.p5 [定义, 在 PLF.Equiv]
- Himp.p5_p6_equiv [引理, 在 PLF.Equiv]
- Himp.p6 [定义, 在 PLF.Equiv]
- Himp.hoare_spec_scope:"{x}".x"{f}".x"{x}" [记法, 在 PLF.Hoare]
- Himp.imp_scope:x := "_x" [记法, 在 PLF.Equiv]
- Himp.imp_scope:x := "_x" [记法, 在 PLF.Equiv]
- Himp.imp_scope:HAVOC" x [记法, 在 PLF.Equiv]
- Himp.imp_scope:SKIP" [记法, 在 PLF.Equiv]
- Himp.imp_scope:TEST" x "THEN "_x "ELSE" x "FI" [记法, 在 PLF.Equiv]
- Himp.imp_scope:WHILE"_x "DO "_x "END" [记法, 在 PLF.Equiv]
- Himp." := " x [记法, 在 PLF.Hoare]
- Himp." := " x [记法, 在 PLF.Hoare]
- Himp." :=<[_x]=>" >_x [记法, 在 PLF.Equiv]
- Himp." :=[f]:=<[_x]=>" >_x [记法, 在 PLF.Hoare]
- Himp." :=[f]:=<[_x]=>" >_x [记法, 在 PLF.Hoare]
- Himp.HAVOC" x [记法, 在 PLF.Hoare]
- Himp.SKIP" [记法, 在 PLF.Hoare]
- Himp.TEST" x "THEN "_x "ELSE" x "FI" [记法, 在 PLF.Hoare]
- Himp.WHILE"_x "DO "_x "END" [记法, 在 PLF.Hoare]
- Himp2 [模块, 在 PLF.Hoare2]
- Himp2.hoare_weakest [引理, 在 PLF.Hoare2]
- HintsTransitivity [节, 在 PLF.UseAuto]
- Hoare [库]
- HoareAsLogic [库]
- HoareAssertAssume [模块, 在 PLF.Hoare]
- HoareAssertAssume.assert_assume_differ [引理, 在 PLF.Hoare]
- HoareAssertAssume.assert_assume_example [定义, 在 PLF.Hoare]
- HoareAssertAssume.assert_assume_implies_assume [引理, 在 PLF.Hoare]
- HoareAssertAssume.CAss [构造子, 在 PLF.Hoare]
- HoareAssertAssume.CAssr [构造子, 在 PLF.Hoare]
- HoareAssertAssume.CAssume [构造子, 在 PLF.Hoare]
- HoareAssertAssume.Ceval [归纳, 在 PLF.Hoare]
- HoareAssertAssume.Clf [构造子, 在 PLF.Hoare]
- HoareAssertAssume.com [归纳, 在 PLF.Hoare]
- HoareAssertAssume.CSeq [构造子, 在 PLF.Hoare]
- HoareAssertAssume.CSkip [构造子, 在 PLF.Hoare]
- HoareAssertAssume.CWhile [构造子, 在 PLF.Hoare]
- HoareAssertAssume.E_Ass [构造子, 在 PLF.Hoare]
- HoareAssertAssume.E_AssertFalse [构造子, 在 PLF.Hoare]
- HoareAssertAssume.E_AssertTrue [构造子, 在 PLF.Hoare]
- HoareAssertAssume.E_Assume [构造子, 在 PLF.Hoare]
- HoareAssertAssume.E_IfFalse [构造子, 在 PLF.Hoare]
- HoareAssertAssume.E_IfTrue [构造子, 在 PLF.Hoare]
- HoareAssertAssume.E_SeqError [构造子, 在 PLF.Hoare]
- HoareAssertAssume.E_SeqNormal [构造子, 在 PLF.Hoare]
- HoareAssertAssume.E_Skip [构造子, 在 PLF.Hoare]
- HoareAssertAssume.E_WhileFalse [构造子, 在 PLF.Hoare]
- HoareAssertAssume.E_WhileTrueError [构造子, 在 PLF.Hoare]
- HoareAssertAssume.E_WhileTrueNormal [构造子, 在 PLF.Hoare]
- HoareAssertAssume.hoare_asgn [引理, 在 PLF.Hoare]
- HoareAssertAssume.hoare_consequence_post [引理, 在 PLF.Hoare]
- HoareAssertAssume.hoare_consequence_pre [引理, 在 PLF.Hoare]
- HoareAssertAssume.hoare_if [引理, 在 PLF.Hoare]
- HoareAssertAssume.hoare_seq [引理, 在 PLF.Hoare]
- HoareAssertAssume.hoare_skip [引理, 在 PLF.Hoare]
- HoareAssertAssume.hoare_triple [定义, 在 PLF.Hoare]
- HoareAssertAssume.hoare_while [引理, 在 PLF.Hoare]
- HoareAssertAssume.RError [构造子, 在 PLF.Hoare]
- HoareAssertAssume.result [归纳, 在 PLF.Hoare]
- HoareAssertAssume.RNormal [构造子, 在 PLF.Hoare]
- HoareAssertAssume.hoare_spec_scope:"{x}".x"{f}".x"{x}" [记法, 在 PLF.Hoare]
- HoareAssertAssume." :=<[_x]=>" >_x [记法, 在 PLF.Hoare]
- HoareAssertAssume." :=_x" [记法, 在 PLF.Hoare]
- HoareAssertAssume." ==[_x]=>" >_x [记法, 在 PLF.Hoare]
- HoareAssertAssume."ASSERT" x [记法, 在 PLF.Hoare]
- HoareAssertAssume."ASSUME" x [记法, 在 PLF.Hoare]
- HoareAssertAssume."SKIP" [记法, 在 PLF.Hoare]
- HoareAssertAssume."TEST" x "THEN" x "ELSE" x "FI" [记法, 在 PLF.Hoare]
- HoareAssertAssume."WHILE" x "DO" x "END" [记法, 在 PLF.Hoare]
- Hoare2 [库]
- hoare_asgn [引理, 在 PLF.Hoare]
- hoare_asgn_example1 [定义, 在 PLF.Hoare]
- hoare_asgn_example1' [定义, 在 PLF.Hoare]
- hoare_asgn_example3 [定义, 在 PLF.Hoare]
- hoare_asgn_example4 [定义, 在 PLF.Hoare]
- hoare_asgn_fwd [引理, 在 PLF.Hoare]
- hoare_asgn_fwd_exists [引理, 在 PLF.Hoare]
- hoare_asgn_weakest [引理, 在 PLF.Hoare2]
- hoare_consequence [引理, 在 PLF.Hoare]
- hoare_consequence_post [引理, 在 PLF.Hoare]
- hoare_consequence_pre [引理, 在 PLF.Hoare]
- hoare_if [引理, 在 PLF.Hoare]
- hoare_post_true [引理, 在 PLF.Hoare]
- hoare_pre_false [引理, 在 PLF.Hoare]
- hoare_proof [归纳, 在 PLF.HoareLogic]
- hoare_proof_complete [引理, 在 PLF.HoareAsLogic]
- hoare_proof_sound [引理, 在 PLF.HoareAsLogic]
- hoare_seq [引理, 在 PLF.Hoare]
- hoare_skip [引理, 在 PLF.Hoare]
- hoare_triple [定义, 在 PLF.Hoare]
- hoare_while [引理, 在 PLF.Hoare]
- H_Asgn [构造子, 在 PLF.HoareAsLogic]
- H_Consequence [构造子, 在 PLF.HoareAsLogic]
- H_Consequence_post [引理, 在 PLF.HoareAsLogic]
- H_Consequence_pre [引理, 在 PLF.HoareAsLogic]
- H_If [构造子, 在 PLF.HoareAsLogic]
- H_Post_True_deriv [引理, 在 PLF.HoareAsLogic]
- H_Pre_False_deriv [引理, 在 PLF.HoareAsLogic]
- H_Seq [构造子, 在 PLF.HoareAsLogic]
- H_Skip [构造子, 在 PLF.HoareAsLogic]
- H_While [构造子, 在 PLF.HoareAsLogic]

- identity_assignment [引理, 在 PLF.Equiv]
- If [构造子, 在 PLF.PE]
- iff_intro_swap [引理, 在 PLF.LibTactics]
- iff_trans [引理, 在 PLF.Equiv]
- If_1 [模块, 在 PLF.Hoare]
- If_1.CAss [构造子, 在 PLF.Hoare]
- If_1.cval [归纳, 在 PLF.Hoare]
- If_1.CIf [构造子, 在 PLF.Hoare]
- If_1.CIf1 [构造子, 在 PLF.Hoare]
- If_1.com [归纳, 在 PLF.Hoare]
- If_1.CSeq [构造子, 在 PLF.Hoare]
- If_1.CSkip [构造子, 在 PLF.Hoare]
- If_1.CWhile [构造子, 在 PLF.Hoare]




- If1,_E_Ass [构造函数, 在 PLF.Hoare 中]
- If1,_E_IfFalse [构造函数, 在 PLF.Hoare 中]
- If1,_E_IfTrue [构造函数, 在 PLF.Hoare 中]
- If1,_E_Seq [构造函数, 在 PLF.Hoare 中]
- If1,_E_Skip [构造函数, 在 PLF.Hoare 中]
- If1,_E_WhileFalse [构造函数, 在 PLF.Hoare 中]
- If1,_E_WhileTrue [构造函数, 在 PLF.Hoare 中]
- If1,_hoare_if1_good [引理, 在 PLF.Hoare 中]
- If1,_hoare_triple [定义, 在 PLF.Hoare 中]
- If1,..hoare_spec_scope:'{_X_}'_X_'{_X_}' [记法, 在 PLF.Hoare 中]
- If1,..imp_scope:x:'=:'x [记法, 在 PLF.Hoare 中]
- If1,..imp_scope:x:'::'x [记法, 在 PLF.Hoare 中]
- If1,..imp_scope:'IF'_'x_'THEN'_'x_'FI' [记法, 在 PLF.Hoare 中]
- If1,..imp_scope:'SKIP' [记法, 在 PLF.Hoare 中]
- If1,..imp_scope:'TEST'_'x_'THEN'_'x_'ELSE'_'x_'FI' [记法, 在 PLF.Hoare 中]
- If1,..imp_scope:'WHILE'_'x_'DO'_'x_'END' [记法, 在 PLF.Hoare 中]
- If1,::'x':='[x_]'->'x' [记法, 在 PLF.Hoare 中]
- if_example [定义, 在 PLF.Hoare 中]
- if_minus_correct [引理, 在 PLF.Hoare2 中]
- if_minus_dec [定义, 在 PLF.Hoare2 中]
- if_minus_plus [引理, 在 PLF.Hoare 中]
- if_minus_plus_com [定义, 在 PLF.Hoare2 中]
- if_minus_plus_correct [引理, 在 PLF.Hoare2 中]
- if_minus_plus_dec [定义, 在 PLF.Hoare2 中]
- inb [定义, 在 PLF.PE 中]
- inpB [引理, 在 PLF.PE 中]
- induct_height_max2 [引理, 在 PLF.LibTactics 中]
- indquiv_exercise [引理, 在 PLF.Equiv 中]
- in_pair2 [公理, 在 PLF.LibTactics 中]
- instantiation [归纳式, 在 PLF.Norm 中]
- instantiation_domains_match [引理, 在 PLF.Norm 中]
- instantiation_drop [引理, 在 PLF.Norm 中]
- instantiation_env_closed [引理, 在 PLF.Norm 中]
- instantiation_R [引理, 在 PLF.Norm 中]
- IntrovExamples [模块, 在 PLF.UseTactics 中]
- IntrovExamples.ceval_deterministic [引理, 在 PLF.UseTactics 中]
- IntrovExamples.ceval_deterministic' [引理, 在 PLF.UseTactics 中]
- IntrovExamples.dist_exists_or [引理, 在 PLF.UseTactics 中]
- IntrovExamples.exists_impl [引理, 在 PLF.UseTactics 中]
- IntrovExamples [模块, 在 PLF.UseTactics 中]
- IntrovExamples.ceval_deterministic [引理, 在 PLF.UseTactics 中]
- IntrovExamples.ceval_deterministic' [引理, 在 PLF.UseTactics 中]
- IntrovExamples.skip_left [引理, 在 PLF.UseTactics 中]
- IntrovExamples.skip_left' [引理, 在 PLF.UseTactics 中]
- InvertsExamples.typing_nonexample_1 [定义, 在 PLF.UseTactics 中]
- iszro [构造函数, 在 PLF.Types 中]
- is_wp [定义, 在 PLF.Hoare2 中]
- is_wp_example [引理, 在 PLF.Hoare2 中]

## K

- keval [定义, 在 PLF.PE 中]
- keval_example [定义, 在 PLF.PE 中]

## L

- le_gt_false [公理, 在 PLF.UseAuto 中]
- le_not_gt [公理, 在 PLF.UseAuto 中]
- LibTactics [库]
- LibTacticsCompatibility [模块, 在 PLF.LibTactics 中]
- lookup [定义, 在 PLF.Norm 中]
- lookup_field_in_value [引理, 在 PLF.RecordSub 中]
- Loop [模块, 在 PLF.PE 中]
- Loop [构造函数, 在 PLF.PE 中]
- Loop.ceval_count [归纳式, 在 PLF.PE 中]
- Loop.ceval_count_complete [引理, 在 PLF.PE 中]
- Loop.ceval_count_sound [引理, 在 PLF.PE 中]
- Loop.E'Ass [构造函数, 在 PLF.PE 中]
- Loop.E'IfFalse [构造函数, 在 PLF.PE 中]
- Loop.E'IfTrue [构造函数, 在 PLF.PE 中]
- Loop.E'Seq [构造函数, 在 PLF.PE 中]
- Loop.E'Skip [构造函数, 在 PLF.PE 中]
- Loop.E'WhileFalse [构造函数, 在 PLF.PE 中]
- Loop.E'WhileTrue [构造函数, 在 PLF.PE 中]
- Loop.PE.AssDynamic [构造函数, 在 PLF.PE 中]
- Loop.PE.AssStatic [构造函数, 在 PLF.PE 中]
- Loop.pe_ceval_count [归纳式, 在 PLF.PE 中]
- Loop.pe_ceval_count_intro [构造函数, 在 PLF.PE 中]
- Loop.pe_ceval_count_lemma [引理, 在 PLF.PE 中]
- Loop.pe_com [归纳式, 在 PLF.PE 中]
- Loop.pe_com_nil_lookup [引理, 在 PLF.PE 中]
- Loop.pe_com_nil_update [引理, 在 PLF.PE 中]
- Loop.pe_com_complete [引理, 在 PLF.PE 中]
- Loop.pe_com_correct [引理, 在 PLF.PE 中]
- Loop.pe_com_sound [引理, 在 PLF.PE 中]
- Loop.PE [构造函数, 在 PLF.PE 中]
- Loop.PE_IfFalse [构造函数, 在 PLF.PE 中]
- Loop.PE_IfTrue [构造函数, 在 PLF.PE 中]
- Loop.pe_loop_example1 [定义, 在 PLF.PE 中]
- Loop.pe_loop_example2 [定义, 在 PLF.PE 中]
- Loop.pe_loop_example3 [定义, 在 PLF.PE 中]
- Loop.pe_loop_example4 [定义, 在 PLF.PE 中]
- Loop.PE_Seq [构造函数, 在 PLF.PE 中]
- Loop.PE_Skip [构造函数, 在 PLF.PE 中]
- Loop.PE_While [构造函数, 在 PLF.PE 中]
- Loop.PE_WhileFalse [构造函数, 在 PLF.PE 中]
- Loop.PE_WhileFixed [构造函数, 在 PLF.PE 中]
- Loop.PE_WhileFixedEnd [构造函数, 在 PLF.PE 中]
- Loop.PE_WhileFixedLoop [构造函数, 在 PLF.PE 中]
- Loop.PE_WhileTrue [构造函数, 在 PLF.PE 中]
- Loop.square_loop [定义, 在 PLF.PE 中]
- Loop::"x" \/ "x" \/ "x" \/ "x" \/ "x" # x [记法, 在 PLF.PE 中]
- Loop::"x" \/ "x" \/ "x" # x [记法, 在 PLF.PE 中]
- Loop::"x" \/ "x" \/ "x" \/ x [记法, 在 PLF.PE 中]
- Loop_unrolling [引理, 在 PLF.Equiv 中]
- ltac_database [定义, 在 PLF.LibTactics 中]
- ltac_database_provide [引理, 在 PLF.LibTactics 中]
- ltac_database_token [构造函数, 在 PLF.LibTactics 中]
- ltac_database_token [归纳式, 在 PLF.LibTactics 中]
- ltac_goal_to_discard [归纳式, 在 PLF.LibTactics 中]
- ltac_goal_to_discard_intro [构造函数, 在 PLF.LibTactics 中]
- ltac_int_to_nat [定义, 在 PLF.LibTactics 中]
- ltac_Mark [归纳式, 在 PLF.LibTactics 中]
- ltac_mark [构造函数, 在 PLF.LibTactics 中]
- ltac_No_arg [归纳式, 在 PLF.LibTactics 中]
- ltac_no_arg [构造函数, 在 PLF.LibTactics 中]
- ltac_something [定义, 在 PLF.LibTactics 中]
- ltac_something_eq [引理, 在 PLF.LibTactics 中]
- ltac_something_hide [引理, 在 PLF.LibTactics 中]
- ltac_something_show [引理, 在 PLF.LibTactics 中]
- ltac_tag_subset [定义, 在 PLF.LibTactics 中]
- ltac_to_generalize [定义, 在 PLF.LibTactics 中]
- ltac_Wild [归纳式, 在 PLF.LibTactics 中]
- ltac_wild [构造函数, 在 PLF.LibTactics 中]
- ltac_wilds [构造函数, 在 PLF.LibTactics 中]
- ltac_Wilds [归纳式, 在 PLF.LibTactics 中]
- l1 [引理, 在 PLF.Hoare2 中]
- l2 [引理, 在 PLF.Hoare2 中]
- l3 [引理, 在 PLF.Hoare2 中]
- l3' [引理, 在 PLF.Hoare2 中]
- l4 [引理, 在 PLF.Hoare2 中]

## M

- manual_grade_for_arrow_sub_wrong [定义, 在 PLF.Sub 中]
- manual_grade_for_check_defn_of_slow_assignment_dec [定义, 在 PLF.Hoare2 中]
- manual_grade_for_combined_properties [定义, 在 PLF.Smallstep 中]
- manual_grade_for_decorations_in_factorial [定义, 在 PLF.Hoare2 中]
- manual_grade_for_decorations_in_if_minus_plus_reloaded [定义, 在 PLF.Hoare2 中]
- manual_grade_for_decorations_in_Min_Hoare [定义, 在 PLF.Hoare2 中]
- manual_grade_for_decorations_in_slow_assignment [定义, 在 PLF.Hoare2 中]
- manual_grade_for_decorations_in_two_loops [定义, 在 PLF.Hoare2 中]
- manual_grade_for_equiv_classes [定义, 在 PLF.Equiv 中]
- manual_grade_for_eval_multistep_inf [定义, 在 PLF.Smallstep 中]
- manual_grade_for_factorial_dec [定义, 在 PLF.Hoare2 中]
- manual_grade_for_finish_preservation_informal [定义, 在 PLF.Types 中]
- manual_grade_for_finish_progress_informal [定义, 在 PLF.Types 中]
- manual_grade_for_hoarestate1 [定义, 在 PLF.Hoare 中]
- manual_grade_for_hoare_asgn_examples [定义, 在 PLF.Hoare 中]
- manual_grade_for_hoare_asgn_examples_2 [定义, 在 PLF.Hoare 中]
- manual_grade_for_hoare_asgn_wrong [定义, 在 PLF.Hoare 中]
- manual_grade_for_hoare_repeat [定义, 在 PLF.Hoare 中]
- manual_grade_for_if1_hoare [定义, 在 PLF.Hoare 中]
- manual_grade_for_norm [定义, 在 PLF.Norm 中]
- manual_grade_for_norm_fail [定义, 在 PLF.Norm 中]
- manual_grade_for_pair_permutation [定义, 在 PLF.Sub 中]
- manual_grade_for_properties [定义, 在 PLF.Sub 中]
- manual_grade_for_prog_pres_bigstep [定义, 在 PLF.Types 中]
- manual_grade_for_proper_subtypes [定义, 在 PLF.Sub 中]
- manual_grade_for_rcd_types_match_informal [定义, 在 PLF.RecordSub 中]
- manual_grade_for_remove_predzero [定义, 在 PLF.Types 中]
- manual_grade_for_smallest_1 [定义, 在 PLF.Sub 中]
- manual_grade_for_smallest_2 [定义, 在 PLF.Sub 中]
- manual_grade_for_small_large_1 [定义, 在 PLF.Sub 中]
- manual_grade_for_small_large_2 [定义, 在 PLF.Sub 中]
- manual_grade_for_small_large_4 [定义, 在 PLF.Sub 中]
- manual_grade_for_subject_expansion [定义, 在 PLF.Types 中]
- manual_grade_for_subtype_concepts_tf [定义, 在 PLF.Sub 中]
- manual_grade_for_subtype_instances_tf_2 [定义, 在 PLF.Sub 中]
- manual_grade_for_subtype_order [定义, 在 PLF.Sub 中]
- manual_grade_for_variations [定义, 在 PLF.Sub 中]
- manual_grade_for_variation1 [定义, 在 PLF.Types 中]
- manual_grade_for_variation2 [定义, 在 PLF.Types 中]
- MoreSlic [库]
- msubst [定义, 在 PLF.Norm 中]
- msubst_abs [引理, 在 PLF.Norm 中]
- msubst_app [引理, 在 PLF.Norm 中]
- msubst_closed [引理, 在 PLF.Norm 中]
- msubst_preserves_typing [引理, 在 PLF.Norm 中]
- msubst_R [引理, 在 PLF.Norm 中]
- msubst_var [引理, 在 PLF.Norm 中]
- multi [归纳式, 在 PLF.Smallstep 中]
- multistep [缩写, 在 PLF.Norm 中]
- multistep [定义, 在 PLF.Types 中]
- multistep_App2 [引理, 在 PLF.Norm 中]
- multistep_congr_1 [引理, 在 PLF.Smallstep 中]
- multistep_congr_2 [引理, 在 PLF.Smallstep 中]
- multistep_preserves_R [引理, 在 PLF.Norm 中]
- multistep_preserves_R' [引理, 在 PLF.Norm 中]
- multistep_eval [引理, 在 PLF.Smallstep 中]
- multi_R [引理, 在 PLF.Smallstep 中]
- multi_refl [构造函数, 在 PLF.Smallstep 中]
- multi_step [构造函数, 在 PLF.Smallstep 中]
- multi_trans [引理, 在 PLF.Smallstep 中]
- mupdate [定义, 在 PLF.Norm 中]
- mupdate_drop [引理, 在 PLF.Norm 中]
- mupdate_lookup [引理, 在 PLF.Norm 中]
- myFact [定义, 在 PLF.UseAuto 中]

## N

- NaryExamples [模块, 在 PLF.UseTactics 中]
- NaryExamples.demo_branch [引理, 在 PLF.UseTactics 中]
- NaryExamples.demo_splits [引理, 在 PLF.UseTactics 中]
- Nat [构造函数, 在 PLF.Types 中]
- nat_canonical [引理, 在 PLF.Types 中]
- nat_le_refl [引理, 在 PLF.UseAuto 中]
- negation_study_1 [引理, 在 PLF.UseAuto 中]
- negation_study_2 [引理, 在 PLF.UseAuto 中]
- nf_is_value [引理, 在 PLF.Smallstep 中]
- nf_same_as_value [引理, 在 PLF.Smallstep 中]
- Norm [库]
- normalize [引理, 在 PLF.Norm 中]
- normalize_ex [引理, 在 PLF.Smallstep 中]
- normalize_ex' [引理, 在 PLF.Smallstep 中]
- normalize_ex' [定义, 在 PLF.Smallstep 中]
- normal_form [定义, 在 PLF.Smallstep 中]
- normal_forms_unique [引理, 在 PLF.Smallstep 中]
- normal_form_of [定义, 在 PLF.Smallstep 中]
- nvalue [归纳式, 在 PLF.Types 中]





- nv_scc [构造函数, 在 PLF.Types 中]
- nv_zro [构造函数, 在 PLF.Types 中]

## O

- omega_demo_1 [引理, 在 PLF.UseAuto 中]
- omega_demo_2 [引理, 在 PLF.UseAuto 中]
- omega_demo_3 [引理, 在 PLF.UseAuto 中]
- omega_demo_4 [引理, 在 PLF.UseAuto 中]
- order_matters_1 [引理, 在 PLF.UseAuto 中]
- order_matters_2 [引理, 在 PLF.UseAuto 中]

## P

- P [公理, 在 PLF.UseAuto 中]
- P [构造函数, 在 PLF.Smallstep 中]
- pair [构造函数, 在 PLF.Norm 中]
- parity [定义, 在 PLF.PE 中]
- parity [定义, 在 PLF.Hoare2 中]
- parity_body [定义, 在 PLF.PE 中]
- parity_correct [引理, 在 PLF.Hoare2 中]
- parity_dec [定义, 在 PLF.Hoare2 中]
- parity_dec_correct [引理, 在 PLF.Hoare2 中]
- parity_eval [定义, 在 PLF.PE 中]
- parity_ge_2 [引理, 在 PLF.Hoare2 中]
- parity_label [归纳类型, 在 PLF.PE 中]
- parity_it_2 [引理, 在 PLF.Hoare2 中]
- PE [库]
- peval [归纳类型, 在 PLF.PE 中]
- pe_add [定义, 在 PLF.PE 中]
- pe_add_correct [引理, 在 PLF.PE 中]
- pe_aexp [定义, 在 PLF.PE 中]
- pe_aexp_correct [引理, 在 PLF.PE 中]
- pe_aexp_correct_weak [引理, 在 PLF.PE 中]
- PE_AssDynamic [构造函数, 在 PLF.PE 中]
- PE_AssStatic [构造函数, 在 PLF.PE 中]
- pe_bexp [定义, 在 PLF.PE 中]
- pe_bexp_correct [引理, 在 PLF.PE 中]
- pe_block [定义, 在 PLF.PE 中]
- pe_block_correct [引理, 在 PLF.PE 中]
- pe_block_example [定义, 在 PLF.PE 中]
- pe_ceval [归纳类型, 在 PLF.PE 中]
- pe_ceval_intro [构造函数, 在 PLF.PE 中]
- pe_ceval [归纳类型, 在 PLF.PE 中]
- pe_compare [定义, 在 PLF.PE 中]
- pe_compare_correct [引理, 在 PLF.PE 中]
- pe_compare_removes [引理, 在 PLF.PE 中]
- pe_compare_update [引理, 在 PLF.PE 中]
- pe_compare_complete [引理, 在 PLF.PE 中]
- pe_com_correct [引理, 在 PLF.PE 中]
- pe_com_sound [引理, 在 PLF.PE 中]
- pe_consistent [定义, 在 PLF.PE 中]
- pe_consistent_update [引理, 在 PLF.PE 中]
- pe_disagree_at [定义, 在 PLF.PE 中]
- pe_disagree_domain [引理, 在 PLF.PE 中]
- pe_domain [引理, 在 PLF.PE 中]
- pe_example1 [定义, 在 PLF.PE 中]
- pe_example2 [定义, 在 PLF.PE 中]
- pe_example3 [定义, 在 PLF.PE 中]
- PE_If [构造函数, 在 PLF.PE 中]
- PE_IfFalse [构造函数, 在 PLF.PE 中]
- PE_IfTrue [构造函数, 在 PLF.PE 中]
- pe_lookup [定义, 在 PLF.PE 中]
- pe_peval [归纳类型, 在 PLF.PE 中]
- pe_peval_intro [构造函数, 在 PLF.PE 中]
- pe_program [定义, 在 PLF.PE 中]
- pe_program_correct [引理, 在 PLF.PE 中]
- pe_remove [定义, 在 PLF.PE 中]
- pe_removes [定义, 在 PLF.PE 中]
- pe_removes_correct [引理, 在 PLF.PE 中]
- pe_remove_correct [引理, 在 PLF.PE 中]
- PE_Seq [构造函数, 在 PLF.PE 中]
- PE_Skip [构造函数, 在 PLF.PE 中]
- pe_state [定义, 在 PLF.PE 中]
- pe_unique [定义, 在 PLF.PE 中]
- pe_unique_correct [引理, 在 PLF.PE 中]
- pe_update [定义, 在 PLF.PE 中]
- pe_update_consistent [引理, 在 PLF.PE 中]
- pe_update_correct [引理, 在 PLF.PE 中]
- pe_update_update_add [引理, 在 PLF.PE 中]
- pe_update_update_remove [引理, 在 PLF.PE 中]
- post [定义, 在 PLF.Hoare2 中]
- Postscript [库]
- post_dec [定义, 在 PLF.Hoare2 中]
- pow2 [定义, 在 PLF.Hoare2 中]
- pow2_le_1 [引理, 在 PLF.Hoare2 中]
- pow2_plus_1 [引理, 在 PLF.Hoare2 中]
- prd [构造函数, 在 PLF.Types 中]
- Preface [库]
- preservation [引理, 在 PLF.Norm 中]
- preservation [引理, 在 PLF.Types 中]
- preservation [引理, 在 PLF.RecordSub 中]
- preservation [引理, 在 PLF.Sub 中]
- PreservationProgressReferences [模块, 在 PLF.UseAuto 中]
- PreservationProgressReferences.nth_eq_last' [引理, 在 PLF.UseAuto 中]
- PreservationProgressReferences.preservation [引理, 在 PLF.UseAuto 中]
- PreservationProgressReferences.preservation' [引理, 在 PLF.UseAuto 中]
- PreservationProgressReferences.preservation_ref [引理, 在 PLF.UseAuto 中]
- PreservationProgressReferences.progress [引理, 在 PLF.UseAuto 中]
- PreservationProgressStlc [模块, 在 PLF.UseAuto 中]
- PreservationProgressStlc.preservation [引理, 在 PLF.UseAuto 中]
- PreservationProgressStlc.preservation' [引理, 在 PLF.UseAuto 中]
- PreservationProgressStlc.progress [引理, 在 PLF.UseAuto 中]
- PreservationProgressStlc.progress' [引理, 在 PLF.UseAuto 中]
- preservation' [引理, 在 PLF.Types 中]
- pred_dec [定义, 在 PLF.Hoare2 中]
- Prod [构造函数, 在 PLF.Norm 中]
- prog [定义, 在 PLF.SmallStep 中]
- program [定义, 在 PLF.PE 中]
- progress [引理, 在 PLF.Types 中]
- progress [引理, 在 PLF.RecordSub 中]
- progress [引理, 在 PLF.Sub 中]
- prog_a [定义, 在 PLF.Equiv 中]
- prog_b [定义, 在 PLF.Equiv 中]
- prog_c [定义, 在 PLF.Equiv 中]
- prog_d [定义, 在 PLF.Equiv 中]
- prog_e [定义, 在 PLF.Equiv 中]
- prog_f [定义, 在 PLF.Equiv 中]
- prog_g [定义, 在 PLF.Equiv 中]
- prog_h [定义, 在 PLF.Equiv 中]
- prog_i [定义, 在 PLF.Equiv 中]

## R

- R [定义, 在 PLF.Norm 中]
- rcd_types_match [引理, 在 PLF.RecordSub 中]
- rcons [构造函数, 在 PLF.RecordSub 中]
- RCons [构造函数, 在 PLF.RecordSub 中]
- real_fact [定义, 在 PLF.Hoare2 中]
- Records [库]
- RecordSub [库]
- record_tm [归纳类型, 在 PLF.RecordSub 中]
- record_ty [归纳类型, 在 PLF.RecordSub 中]
- reduce_to_zero' [定义, 在 PLF.Hoare2 中]
- reduce_to_zero_correct' [引理, 在 PLF.Hoare2 中]
- References [库]
- refl_aeqviv [引理, 在 PLF.Equiv 中]
- refl_Beqviv [引理, 在 PLF.Equiv 中]
- refl_ceqviv [引理, 在 PLF.Equiv 中]
- relation [定义, 在 PLF.Smallstep 中]
- RepeatExercise [模块, 在 PLF.Hoare 中]
- RepeatExercise.CASign [构造函数, 在 PLF.Hoare 中]
- RepeatExercise.ceval [归纳类型, 在 PLF.Hoare 中]
- RepeatExercise.CIf [构造函数, 在 PLF.Hoare 中]
- RepeatExercise.CIf [归纳类型, 在 PLF.Hoare 中]
- RepeatExercise.CRepeat [构造函数, 在 PLF.Hoare 中]
- RepeatExercise.CSeq [构造函数, 在 PLF.Hoare 中]
- RepeatExercise.CSkip [构造函数, 在 PLF.Hoare 中]
- RepeatExercise.CWhile [构造函数, 在 PLF.Hoare 中]
- RepeatExercise.ex1_repeat [定义, 在 PLF.Hoare 中]
- RepeatExercise.ex1_repeat_works [引理, 在 PLF.Hoare 中]
- RepeatExercise.E_Ass [构造函数, 在 PLF.Hoare 中]
- RepeatExercise.E_IfFalse [构造函数, 在 PLF.Hoare 中]
- RepeatExercise.E_IfTrue [构造函数, 在 PLF.Hoare 中]
- RepeatExercise.E_Seq [构造函数, 在 PLF.Hoare 中]
- RepeatExercise.E_Skip [构造函数, 在 PLF.Hoare 中]
- RepeatExercise.E_WhileFalse [构造函数, 在 PLF.Hoare 中]
- RepeatExercise.E_WhileTrue [构造函数, 在 PLF.Hoare 中]
- RepeatExercise.hoare_triple [定义, 在 PLF.Hoare 中]
- RepeatExercise.:=:='_x [记法, 在 PLF.Hoare 中]
- RepeatExercise.:=":_ [x 记法, 在 PLF.Hoare 中]
- RepeatExercise.:='_ [x :=']_ [x 记法, 在 PLF.Hoare 中]
- RepeatExercise.:=REPEAT_x 'UNTIL' x 'END' [记法, 在 PLF.Hoare 中]
- RepeatExercise.:SKIP' [记法, 在 PLF.Hoare 中]
- RepeatExercise.:TEST' x 'THEN' x 'ELSE' x 'FI' [记法, 在 PLF.Hoare 中]
- RepeatExercise.:WHILE' x 'DO' x 'END' [记法, 在 PLF.Hoare 中]
- RepeatExercise.:{'_ x '}' 'T' '_ x '}' [记法, 在 PLF.Hoare 中]
- RingDemo [模块, 在 PLF.UseAuto 中]
- RingDemo.ring_demo [引理, 在 PLF.UseAuto 中]
- rm [定义, 在 PLF.LibTactics 中]
- rnil [构造函数, 在 PLF.RecordSub 中]
- RNil [构造函数, 在 PLF.RecordSub 中]
- rproj [构造函数, 在 PLF.RecordSub 中]
- RTCons [构造函数, 在 PLF.RecordSub 中]
- rtcons [构造函数, 在 PLF.RecordSub 中]
- RTnil [构造函数, 在 PLF.RecordSub 中]
- rtnil [构造函数, 在 PLF.RecordSub 中]
- R_haltS [引理, 在 PLF.Norm 中]
- R_typable_empty [引理, 在 PLF.Norm 中]

## S

- sample_proof [定义, 在 PLF.HoareAsLogic 中]
- scc [构造函数, 在 PLF.Types 中]
- scc_hastype_nat_hastype_nat [定义, 在 PLF.Types 中]
- search_depth_0 [引理, 在 PLF.UseAuto 中]
- search_depth_1 [引理, 在 PLF.UseAuto 中]
- search_depth_3 [引理, 在 PLF.UseAuto 中]
- search_depth_4 [引理, 在 PLF.UseAuto 中]
- search_depth_5 [引理, 在 PLF.UseAuto 中]
- Semantics [模块, 在 PLF.UseAuto 中]
- Semantics.multistep_eval_ind [引理, 在 PLF.UseAuto 中]
- Semantics.multistep_eval [引理, 在 PLF.UseAuto 中]
- Semantics.multistep_eval' [引理, 在 PLF.UseAuto 中]
- Semantics.multistep_eval' [引理, 在 PLF.UseAuto 中]
- Semantics.multistep [引理, 在 PLF.UseAuto 中]
- seq_assoc [引理, 在 PLF.Equiv 中]
- silly1 [引理, 在 PLF.Hoare 中]
- silly2 [引理, 在 PLF.Hoare 中]
- silly2_assumption [引理, 在 PLF.Hoare 中]
- silly2_fixed [引理, 在 PLF.Hoare 中]
- SimpleArith1 [模块, 在 PLF.Smallstep 中]
- SimpleArith1.step [归纳类型, 在 PLF.Smallstep 中]
- SimpleArith1.ST_PlusConstConst [构造函数, 在 PLF.Smallstep 中]
- SimpleArith1.ST_Plus1 [构造函数, 在 PLF.Smallstep 中]
- SimpleArith1.STEP_Plus2 [构造函数, 在 PLF.Smallstep 中]
- SimpleArith1.test_step_1 [定义, 在 PLF.Smallstep 中]
- SimpleArith1.test_step_2 [定义, 在 PLF.Smallstep 中]
- SimpleArith1.1 -> x' : -> x' [记法, 在 PLF.Smallstep 中]
- SimpleArith2 [模块, 在 PLF.Smallstep 中]
- SimpleArith2.step_deterministic [引理, 在 PLF.Smallstep 中]
- SimpleArith3 [模块, 在 PLF.Smallstep 中]
- SimpleArith3.step_deterministic_alt [引理, 在 PLF.Smallstep 中]
- SkipExample [模块, 在 PLF.UseTactics 中]
- SkipExample.ceval_deterministic [引理, 在 PLF.UseTactics 中]
- SkipExample.demo_admits [引理, 在 PLF.UseTactics 中]
- SkipExample.mult_plus_0 [引理, 在 PLF.UseTactics 中]
- skip_left [引理, 在 PLF.Equiv 中]
- skip_right [引理, 在 PLF.Equiv 中]
- slow_assignment_dec [定义, 在 PLF.Hoare2 中]
- slow_assignment_dec_correct [引理, 在 PLF.Hoare2 中]
- Smallstep [库]
- snd [构造函数, 在 PLF.Norm 中]
- solved_by_jauto [引理, 在 PLF.UseAuto 中]
- solving_by_apply [引理, 在 PLF.UseAuto 中]
- solving_by_eapply [引理, 在 PLF.UseAuto 中]
- solving_by_reflexivity [引理, 在 PLF.UseAuto 中]
- solving_conj_goal [引理, 在 PLF.UseAuto 中]




## 索引

- solving_conj_hyp [引理, 在 PLF.UseAuto]
- solving_conj_hyp' [引理, 在 PLF.UseAuto]
- solving_conj_hyp_forall [引理, 在 PLF.UseAuto]
- solving_conj_more [引理, 在 PLF.UseAuto]
- solving_disj_goal [引理, 在 PLF.UseAuto]
- solving_disj_hyp [引理, 在 PLF.UseAuto]
- solving_exists_goal [引理, 在 PLF.UseAuto]
- solving_exists_hyp [引理, 在 PLF.UseAuto]
- solving_tauto [引理, 在 PLF.UseAuto]
- some_term_is_stuck [定义, 在 PLF.Types]
- SortExamples [模块, 在 PLF.UseTactics]
- SortExamples_ceval_deterministic [引理, 在 PLF.UseTactics]
- soundness [引理, 在 PLF.Types]
- sqrt_correct [引理, 在 PLF.Hoare2]
- sqrt_dec [定义, 在 PLF.Hoare2]
- square_dec [定义, 在 PLF.Hoare2]
- square_dec' [定义, 在 PLF.Hoare2]
- square_dec_correct [引理, 在 PLF.Hoare2]
- square_dec_correct [引理, 在 PLF.Hoare2]
- square_simpler_dec_correct [定义, 在 PLF.Hoare2]
- square_simpler_dec_correct [引理, 在 PLF.Hoare2]
- SS_Load [构造子, 在 PLF.Smallstep]
- SS_Minus [构造子, 在 PLF.Smallstep]
- SS_Mult [构造子, 在 PLF.Smallstep]
- SS_Plus [构造子, 在 PLF.Smallstep]
- SS_Push [构造子, 在 PLF.Smallstep]
- stack [定义, 在 PLF.Smallstep]
- stack_multistep [定义, 在 PLF.Smallstep]
- stack_step [归纳, 在 PLF.Smallstep]
- stack_step_deterministic [引理, 在 PLF.Smallstep]
- step [归纳, 在 PLF.Norm]
- step [归纳, 在 PLF.Sub]
- step [归纳, 在 PLF.RecordSub]
- step [归纳, 在 PLF.Types]
- step [归纳, 在 PLF.Smallstep]
- StepFunction [模块, 在 PLF.Typechecking]
- StepFunction_complete_stepf [引理, 在 PLF.Typechecking]
- StepFunction_sound_stepf [引理, 在 PLF.Typechecking]
- StepFunction_stepf [定义, 在 PLF.Typechecking]
- step_deterministic [引理, 在 PLF.Norm]
- step_deterministic [引理, 在 PLF.Types]
- step_deterministic [引理, 在 PLF.Smallstep]
- step_example1 [定义, 在 PLF.Smallstep]
- step_example1' [定义, 在 PLF.Smallstep]
- step_example1" [定义, 在 PLF.Smallstep]
- step_example1"" [定义, 在 PLF.Smallstep]
- step_normalizing [引理, 在 PLF.Smallstep]
- step_normal_form [定义, 在 PLF.Smallstep]
- step_normal_form [缩写, 在 PLF.Norm]
- step_normal_form [缩写, 在 PLF.Types]
- step_preserves_halting [引理, 在 PLF.Norm]
- step_preserves_R [引理, 在 PLF.Norm]
- step_preserves_record_tm [引理, 在 PLF.RecordSub]
- step_preserves_R' [引理, 在 PLF.Norm]
- step_eval [引理, 在 PLF.Smallstep]
- STLC [模块, 在 PLF.Stlc]
- Stlc [库]
- STLCArith [模块, 在 PLF.StlcProp]
- STLCArith.abs [构造子, 在 PLF.StlcProp]
- STLCArith.app [构造子, 在 PLF.StlcProp]
- STLCArith.Arrow [构造子, 在 PLF.StlcProp]
- STLCArith.const [构造子, 在 PLF.StlcProp]
- STLCArith.manual_grade_for_stlc_arith [定义, 在 PLF.StlcProp]
- STLCArith.mlt [构造子, 在 PLF.StlcProp]
- STLCArith.Nat [构造子, 在 PLF.StlcProp]
- STLCArith.prd [构造子, 在 PLF.StlcProp]
- STLCArith.scc [构造子, 在 PLF.StlcProp]
- STLCArith.test0 [构造子, 在 PLF.StlcProp]
- STLCArith.tm [归纳, 在 PLF.StlcProp]
- STLCArith.ty [归纳, 在 PLF.StlcProp]
- STLCArith.var [构造子, 在 PLF.StlcProp]
- STLCChecker [模块, 在 PLF.Typechecking]
- STLCChecker.type_check [定义, 在 PLF.Typechecking]
- STLCChecker.type_checking_complete [引理, 在 PLF.Typechecking]
- STLCChecker.type_checking_sound [引理, 在 PLF.Typechecking]
- STLCExtended [模块, 在 PLF.MoreStlc]
- STLCExtendedRecords [模块, 在 PLF.Records]
- STLCExtendedRecords.A [缩写, 在 PLF.Records]
- STLCExtendedRecords.a [缩写, 在 PLF.Records]
- STLCExtendedRecords.abs [构造子, 在 PLF.Records]
- STLCExtendedRecords.afi_abs [构造子, 在 PLF.Records]
- STLCExtendedRecords.afi_app1 [构造子, 在 PLF.Records]
- STLCExtendedRecords.afi_app2 [构造子, 在 PLF.Records]
- STLCExtendedRecords.afi_proj [构造子, 在 PLF.Records]
- STLCExtendedRecords.afi_rhead [构造子, 在 PLF.Records]
- STLCExtendedRecords.afi_rtail [构造子, 在 PLF.Records]
- STLCExtendedRecords.afi_var [构造子, 在 PLF.Records]
- STLCExtendedRecords.app [构造子, 在 PLF.Records]
- STLCExtendedRecords.appears_free_in [归纳, 在 PLF.Records]
- STLCExtendedRecords.Arrow [构造子, 在 PLF.Records]
- STLCExtendedRecords.B [缩写, 在 PLF.Records]
- STLCExtendedRecords.Base [构造子, 在 PLF.Records]
- STLCExtendedRecords.context [定义, 在 PLF.Records]
- STLCExtendedRecords.context_invariance [引理, 在 PLF.Records]
- STLCExtendedRecords.f [缩写, 在 PLF.Records]
- STLCExtendedRecords.FirstTry [模块, 在 PLF.Records]
- STLCExtendedRecords.FirstTry.alist [定义, 在 PLF.Records]
- STLCExtendedRecords.FirstTry.Arrow [构造子, 在 PLF.Records]
- STLCExtendedRecords.FirstTry.Base [构造子, 在 PLF.Records]
- STLCExtendedRecords.FirstTry.TRcd [构造子, 在 PLF.Records]
- STLCExtendedRecords.FirstTry.ty [归纳, 在 PLF.Records]
- STLCExtendedRecords.free_in_context [引理, 在 PLF.Records]
- STLCExtendedRecords.g [缩写, 在 PLF.Records]
- STLCExtendedRecords.has_type [归纳, 在 PLF.Records]
- STLCExtendedRecords.has_type_wf [引理, 在 PLF.Records]
- STLCExtendedRecords.i1 [缩写, 在 PLF.Records]
- STLCExtendedRecords.i2 [缩写, 在 PLF.Records]
- STLCExtendedRecords.k [缩写, 在 PLF.Records]
- STLCExtendedRecords.l [缩写, 在 PLF.Records]
- STLCExtendedRecords.lookup_field_in_value [引理, 在 PLF.Records]
- STLCExtendedRecords.multistep [缩写, 在 PLF.Records]
- STLCExtendedRecords.preservation [引理, 在 PLF.Records]
- STLCExtendedRecords.progress [引理, 在 PLF.Records]
- STLCExtendedRecords.RCons [构造子, 在 PLF.Records]
- STLCExtendedRecords.rcons [构造子, 在 PLF.Records]
- STLCExtendedRecords.record_tm [归纳, 在 PLF.Records]
- STLCExtendedRecords.record_ty [归纳, 在 PLF.Records]
- STLCExtendedRecords.RNil [构造子, 在 PLF.Records]
- STLCExtendedRecords.rproj [构造子, 在 PLF.Records]
- STLCExtendedRecords.RTcons [构造子, 在 PLF.Records]
- STLCExtendedRecords.rticons [构造子, 在 PLF.Records]
- STLCExtendedRecords.RTnil [构造子, 在 PLF.Records]
- STLCExtendedRecords.rtnil [构造子, 在 PLF.Records]
- STLCExtendedRecords.step [归纳, 在 PLF.Records]
- STLCExtendedRecords.step_preserves_record_tm [引理, 在 PLF.Records]
- STLCExtendedRecords.ST_AppAbs [构造子, 在 PLF.Records]
- STLCExtendedRecords.ST_App1 [构造子, 在 PLF.Records]
- STLCExtendedRecords.ST_App2 [构造子, 在 PLF.Records]
- STLCExtendedRecords.ST_ProjRcd [构造子, 在 PLF.Records]
- STLCExtendedRecords.ST_Proj1 [构造子, 在 PLF.Records]
- STLCExtendedRecords.ST_Rcd_Head [构造子, 在 PLF.Records]
- STLCExtendedRecords.ST_Rcd_Tail [构造子, 在 PLF.Records]
- STLCExtendedRecords.subst [定义, 在 PLF.Records]
- STLCExtendedRecords.substitution_preserves_typing [引理, 在 PLF.Records]
- STLCExtendedRecords.tlookup [定义, 在 PLF.Records]
- STLCExtendedRecords.Tlookup [定义, 在 PLF.Records]
- STLCExtendedRecords.tm [归纳, 在 PLF.Records]
- STLCExtendedRecords.trnil [构造子, 在 PLF.Records]
- STLCExtendedRecords.ty [归纳, 在 PLF.Records]
- STLCExtendedRecords.typing_example_2 [引理, 在 PLF.Records]
- STLCExtendedRecords.typing_nonexample [定义, 在 PLF.Records]
- STLCExtendedRecords.typing_nonexample_2 [定义, 在 PLF.Records]
- STLCExtendedRecords.T_Abs [构造子, 在 PLF.Records]
- STLCExtendedRecords.T_App [构造子, 在 PLF.Records]
- STLCExtendedRecords.T_Proj [构造子, 在 PLF.Records]
- STLCExtendedRecords.T_RCons [构造子, 在 PLF.Records]
- STLCExtendedRecords.T_RNil [构造子, 在 PLF.Records]
- STLCExtendedRecords.T_Var [构造子, 在 PLF.Records]
- STLCExtendedRecords.value [归纳, 在 PLF.Records]
- STLCExtendedRecords.var [构造子, 在 PLF.Records]
- STLCExtendedRecords.v_abs [构造子, 在 PLF.Records]
- STLCExtendedRecords.v_rcons [构造子, 在 PLF.Records]
- STLCExtendedRecords.v_rnil [构造子, 在 PLF.Records]
- STLCExtendedRecords.weird_type [定义, 在 PLF.Records]
- STLCExtendedRecords.well_formed_ty [归纳, 在 PLF.Records]
- STLCExtendedRecords.wfArrow [构造子, 在 PLF.Records]
- STLCExtendedRecords.wfBase [构造子, 在 PLF.Records]
- STLCExtendedRecords.wfRCons [构造子, 在 PLF.Records]
- STLCExtendedRecords.wfRNil [构造子, 在 PLF.Records]
- STLCExtendedRecords.wf_rd_lookup [引理, 在 PLF.Records]
- -> "x" > STLCExtendedRecords... :: "x" -> "x" [x [记法, 在 PLF.Records]
- -> "x" > STLCExtendedRecords... :: "x" -> "x" [x [记法, 在 PLF.Records]
- STLCExtendedRecords... :: "x" |- "x" = "x" ]] x [记法, 在 PLF.Records]
- STLCExtended.abs [构造子, 在 PLF.MoreStlc]
- STLCExtended.afi_abs [构造子, 在 PLF.MoreStlc]
- STLCExtended.afi_app1 [构造子, 在 PLF.MoreStlc]
- STLCExtended.afi_app2 [构造子, 在 PLF.MoreStlc]
- STLCExtended.ifi_case0 [构造子, 在 PLF.MoreStlc]
- STLCExtended.ifi_case1 [构造子, 在 PLF.MoreStlc]
- STLCExtended.ifi_case2 [构造子, 在 PLF.MoreStlc]
- STLCExtended.ifi_cons1 [构造子, 在 PLF.MoreStlc]
- STLCExtended.ifi_cons2 [构造子, 在 PLF.MoreStlc]
- STLCExtended.ifi_inl [构造子, 在 PLF.MoreStlc]
- STLCExtended.ifi_inr [构造子, 在 PLF.MoreStlc]
- STLCExtended.ifi_nil [构造子, 在 PLF.MoreStlc]
- STLCExtended.ifi_case1 [构造子, 在 PLF.MoreStlc]
- STLCExtended.ifi_case2 [构造子, 在 PLF.MoreStlc]
- STLCExtended.ifi_case3 [构造子, 在 PLF.MoreStlc]
- STLCExtended.afi_mult1 [构造子, 在 PLF.MoreStlc]
- STLCExtended.afi_mult2 [构造子, 在 PLF.MoreStlc]



## 索引

- STLCExtended.afi_pred [构造子, 在 PLF.MoreStlc]
- STLCExtended.afi_succ [构造子, 在 PLF.MoreStlc]
- STLCExtended.afi_test01 [构造子, 在 PLF.MoreStlc]
- STLCExtended.afi_test02 [构造子, 在 PLF.MoreStlc]
- STLCExtended.afi_test03 [构造子, 在 PLF.MoreStlc]
- STLCExtended.afi_var [构造子, 在 PLF.MoreStlc]
- STLCExtended.app [构造子, 在 PLF.MoreStlc]
- STLCExtended.appears_free_in [归纳定义, 在 PLF.MoreStlc]
- STLCExtended.Arrow [构造子, 在 PLF.MoreStlc]
- STLCExtended.const [构造子, 在 PLF.MoreStlc]
- STLCExtended.context [定义, 在 PLF.MoreStlc]
- STLCExtended.context_invariance [引理, 在 PLF.MoreStlc]
- STLCExtended.Examples [模块, 在 PLF.MoreStlc]
- STLCExtended.Examples.a [缩写, 在 PLF.MoreStlc]
- STLCExtended.Examples.eo [缩写, 在 PLF.MoreStlc]
- STLCExtended.Examples.eq [缩写, 在 PLF.MoreStlc]
- STLCExtended.Examples.even [缩写, 在 PLF.MoreStlc]
- STLCExtended.Examples.evenodd [缩写, 在 PLF.MoreStlc]
- STLCExtended.Examples.f [缩写, 在 PLF.MoreStlc]
- STLCExtended.Examples.FixTest1 [模块, 在 PLF.MoreStlc]
- STLCExtended.Examples.FixTest1.fact [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.FixTest1.reduces [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.FixTest1.typechecks [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.FixTest2 [模块, 在 PLF.MoreStlc]
- STLCExtended.Examples.FixTest2.map [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.FixTest2.reduces [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.FixTest2.typechecks [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.FixTest3 [模块, 在 PLF.MoreStlc]
- STLCExtended.Examples.FixTest3.equal [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.FixTest3.reduces [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.FixTest3.reduces2 [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.FixTest3.typechecks [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.FixTest4 [模块, 在 PLF.MoreStlc]
- STLCExtended.Examples.FixTest4.eotest [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.FixTest4.reduces [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.FixTest4.typechecks [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.g [缩写, 在 PLF.MoreStlc]
- STLCExtended.Examples.if [缩写, 在 PLF.MoreStlc]
- STLCExtended.Examples.i2 [缩写, 在 PLF.MoreStlc]
- STLCExtended.Examples.k [缩写, 在 PLF.MoreStlc]
- STLCExtended.Examples.l [缩写, 在 PLF.MoreStlc]
- STLCExtended.Examples.LetTest [模块, 在 PLF.MoreStlc]
- STLCExtended.Examples.LetTest.reduces [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.LetTest.test [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.LetTest.typechecks [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.ListTest [模块, 在 PLF.MoreStlc]
- STLCExtended.Examples.ListTest.reduces [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.ListTest.test [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.ListTest.typechecks [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.m [缩写, 在 PLF.MoreStlc]
- STLCExtended.Examples.n [缩写, 在 PLF.MoreStlc]
- STLCExtended.Examples.Numtest [模块, 在 PLF.MoreStlc]
- STLCExtended.Examples.Numtest.numtest_reduces [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.Numtest.test [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.Numtest.typechecks [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.odd [缩写, 在 PLF.MoreStlc]
- STLCExtended.Examples.processSum [缩写, 在 PLF.MoreStlc]
- STLCExtended.Examples.ProdtTest [模块, 在 PLF.MoreStlc]
- STLCExtended.Examples.ProdtTest.reduces [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.ProdtTest.test [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.ProdtTest.typechecks [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.Sumtest1 [模块, 在 PLF.MoreStlc]
- STLCExtended.Examples.Sumtest1.reduces [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.Sumtest1.test [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.Sumtest1.typechecks [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.Sumtest2 [模块, 在 PLF.MoreStlc]
- STLCExtended.Examples.Sumtest2.reduces [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.Sumtest2.test [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.Sumtest2.typechecks [定义, 在 PLF.MoreStlc]
- STLCExtended.Examples.x [缩写, 在 PLF.MoreStlc]
- STLCExtended.Examples.y [缩写, 在 PLF.MoreStlc]
- STLCExtended.free_in_context [引理, 在 PLF.MoreStlc]
- STLCExtended.fst [构造子, 在 PLF.MoreStlc]
- STLCExtended.has_type [归纳定义, 在 PLF.MoreStlc]
- STLCExtended.List [构造子, 在 PLF.MoreStlc]
- STLCExtended.manual_grade_for_context_invariance [定义, 在 PLF.MoreStlc]
- STLCExtended.manual_grade_for_extensions_definition [定义, 在 PLF.MoreStlc]
- STLCExtended.manual_grade_for_extension [定义, 在 PLF.MoreStlc]
- STLCExtended.manual_grade_for_progress [定义, 在 PLF.MoreStlc]
- STLCExtended.manual_grade_for_substitution_preserves_typing [定义, 在 PLF.MoreStlc]
- STLCExtended.mult [构造子, 在 PLF.MoreStlc]
- STLCExtended.multistep [缩写, 在 PLF.MoreStlc]
- STLCExtended.Nat [构造子, 在 PLF.MoreStlc]
- STLCExtended.pair [构造子, 在 PLF.MoreStlc]
- STLCExtended.pred [构造子, 在 PLF.MoreStlc]
- STLCExtended.preservation [引理, 在 PLF.MoreStlc]
- STLCExtended.Prod [构造子, 在 PLF.MoreStlc]
- STLCExtended.progress [引理, 在 PLF.MoreStlc]
- STLCExtended.scc [构造子, 在 PLF.MoreStlc]
- STLCExtended.snd [构造子, 在 PLF.MoreStlc]
- STLCExtended.step [归纳定义, 在 PLF.MoreStlc]
- STLCExtended.ST_AppAbs [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_App1 [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_App2 [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_Case [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_CaseInl [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_CaseInr [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_Cons1 [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_Cons2 [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_Inl [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_Inr [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_LcaseCons [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_LcaseNil [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_Lcase1 [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_Multconsts [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_Mult1 [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_Mult2 [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_Pred [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_PredNat [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_SuccNat [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_Succ1 [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_Test0Nonzero [构造子, 在 PLF.MoreStlc]
- STLCExtended.ST_Test0Zero [构造子, 在 PLF.MoreStlc]
- STLCExtended.subst [定义, 在 PLF.MoreStlc]
- STLCExtended.substitution_preserves_typing [引理, 在 PLF.MoreStlc]
- STLCExtended.Sum [构造子, 在 PLF.MoreStlc]
- STLCExtended.tcase [构造子, 在 PLF.MoreStlc]
- STLCExtended.tcons [构造子, 在 PLF.MoreStlc]
- STLCExtended.test0 [构造子, 在 PLF.MoreStlc]
- STLCExtended.tfix [构造子, 在 PLF.MoreStlc]
- STLCExtended.tinl [构造子, 在 PLF.MoreStlc]
- STLCExtended.tinr [构造子, 在 PLF.MoreStlc]
- STLCExtended.tlcase [构造子, 在 PLF.MoreStlc]
- STLCExtended.tlet [构造子, 在 PLF.MoreStlc]
- STLCExtended.tm [归纳定义, 在 PLF.MoreStlc]
- STLCExtended.tnil [构造子, 在 PLF.MoreStlc]
- STLCExtended.ty [归纳定义, 在 PLF.MoreStlc]
- STLCExtended.T_Abs [构造子, 在 PLF.MoreStlc]
- STLCExtended.T_App [构造子, 在 PLF.MoreStlc]
- STLCExtended.T_Case [构造子, 在 PLF.MoreStlc]
- STLCExtended.T_Cons [构造子, 在 PLF.MoreStlc]
- STLCExtended.T_Inf [构造子, 在 PLF.MoreStlc]
- STLCExtended.T_Inr [构造子, 在 PLF.MoreStlc]
- STLCExtended.T_Lcase [构造子, 在 PLF.MoreStlc]
- STLCExtended.T_Mult [构造子, 在 PLF.MoreStlc]
- STLCExtended.T_Nat [构造子, 在 PLF.MoreStlc]
- STLCExtended.T_Nil [构造子, 在 PLF.MoreStlc]
- STLCExtended.T_Pred [构造子, 在 PLF.MoreStlc]
- STLCExtended.T_Succ [构造子, 在 PLF.MoreStlc]
- STLCExtended.T_Test0 [构造子, 在 PLF.MoreStlc]
- STLCExtended.T_Unit [构造子, 在 PLF.MoreStlc]
- STLCExtended.T_Var [构造子, 在 PLF.MoreStlc]
- STLCExtended.unit [构造子, 在 PLF.MoreStlc]
- STLCExtended.Unit [构造子, 在 PLF.MoreStlc]
- STLCExtended.value [归纳定义, 在 PLF.MoreStlc]
- STLCExtended.value [构造子, 在 PLF.MoreStlc]
- STLCExtended.v_abs [构造子, 在 PLF.MoreStlc]
- STLCExtended.v_inl [构造子, 在 PLF.MoreStlc]
- STLCExtended.v_inr [构造子, 在 PLF.MoreStlc]
- STLCExtended.v_icons [构造子, 在 PLF.MoreStlc]
- STLCExtended.v_inil [构造子, 在 PLF.MoreStlc]
- STLCExtended.v_nat [构造子, 在 PLF.MoreStlc]
- STLCExtended.v_pair [构造子, 在 PLF.MoreStlc]
- STLCExtended.v_unit [构造子, 在 PLF.MoreStlc]
- STLCExtended.:: x' --> x' x [记法, 在 PLF.MoreStlc]
- STLCExtended.:: x' --> x' x [记法, 在 PLF.MoreStlc]
- STLCExtended... x' . ' x' . ' x' [记法, 在 PLF.MoreStlc]
- STLCExtended...:[ [ x' .=: x' ] ] x [记法, 在 PLF.MoreStlc]
- StlcImpl [模块, 在 PLF.StlcTypechecking]
- StlcProp [模块, 在 PLF.StlcProp]
- StlcProp [库]
- STLCProp.afi_abs [构造子, 在 PLF.StlcProp]
- STLCProp.afi_app1 [构造子, 在 PLF.StlcProp]
- STLCProp.afi_app2 [构造子, 在 PLF.StlcProp]
- STLCProp.afi_test1 [构造子, 在 PLF.StlcProp]
- STLCProp.afi_test2 [构造子, 在 PLF.StlcProp]
- STLCProp.afi_test3 [构造子, 在 PLF.StlcProp]
- STLCProp.afi_var [构造子, 在 PLF.StlcProp]
- STLCProp.appears_free_in [归纳定义, 在 PLF.StlcProp]
- STLCProp.canonical_forms_bool [引理, 在 PLF.StlcProp]
- STLCProp.canonical_forms_fun [引理, 在 PLF.StlcProp]
- STLCProp.closed [定义, 在 PLF.StlcProp]
- STLCProp.context_invariance [引理, 在 PLF.StlcProp]
- STLCProp.free_in_context [引理, 在 PLF.StlcProp]
- STLCProp.manual_grade_for_afi [定义, 在 PLF.StlcProp]
- STLCProp.manual_grade_for_progress_preservation_statement [定义, 在 PLF.StlcProp]
- STLCProp.manual_grade_for_stlc_variation1 [定义, 在 PLF.StlcProp]




## 索引

- STLCProp.manual_grade_for_stlc_variation2 [定义, 在 PLF.StlcProp]
- STLCProp.manual_grade_for_stlc_variation3 [定义, 在 PLF.StlcProp]
- STLCProp.manual_grade_for_subject_expansion_stlc [定义, 在 PLF.StlcProp]
- STLCProp.preservation [引理, 在 PLF.StlcProp]
- STLCProp.progress [引理, 在 PLF.StlcProp]
- STLCProp.progress' [引理, 在 PLF.StlcProp]
- STLCProp.soundness [引理, 在 PLF.StlcProp]
- STLCProp.stuck [定义, 在 PLF.StlcProp]
- STLCProp.substitution_preserves_typing [引理, 在 PLF.StlcProp]
- STLCProp.typeable_empty_closed [引理, 在 PLF.StlcProp]
- STLCProp.unique_types [引理, 在 PLF.StlcProp]
- STLCRef [模块, 在 PLF.References]
- STLCRef.abs [构造子, 在 PLF.References]
- STLCRef.afi_abs [构造子, 在 PLF.References]
- STLCRef.afi_app1 [构造子, 在 PLF.References]
- STLCRef.afi_app2 [构造子, 在 PLF.References]
- STLCRef.afi_assign1 [构造子, 在 PLF.References]
- STLCRef.afi_assign2 [构造子, 在 PLF.References]
- STLCRef.afi_deref [构造子, 在 PLF.References]
- STLCRef.afi_if0_1 [构造子, 在 PLF.References]
- STLCRef.afi_if0_2 [构造子, 在 PLF.References]
- STLCRef.afi_if0_3 [构造子, 在 PLF.References]
- STLCRef.afi_mult1 [构造子, 在 PLF.References]
- STLCRef.afi_mult2 [构造子, 在 PLF.References]
- STLCRef.afi_pred [构造子, 在 PLF.References]
- STLCRef.afi_ref [构造子, 在 PLF.References]
- STLCRef.afi_succ [构造子, 在 PLF.References]
- STLCRef.afi_var [构造子, 在 PLF.References]
- STLCRef.appear_free_in [归纳, 在 PLF.References]
- STLCRef.Assign [构造子, 在 PLF.References]
- STLCRef.assign [构造子, 在 PLF.References]
- STLCRef.assign_pres_store_typing [引理, 在 PLF.References]
- STLCRef.const [构造子, 在 PLF.References]
- STLCRef.context [定义, 在 PLF.References]
- STLCRef.context_Invariance [引理, 在 PLF.References]
- STLCRef.deref [构造子, 在 PLF.References]
- STLCRef.ExampleVariables [模块, 在 PLF.References]
- STLCRef.ExampleVariables.r [定义, 在 PLF.References]
- STLCRef.ExampleVariables.s [定义, 在 PLF.References]
- STLCRef.ExampleVariables.x [定义, 在 PLF.References]
- STLCRef.ExampleVariables.y [定义, 在 PLF.References]
- STLCRef.extends [归纳, 在 PLF.References]
- STLCRef.extends_app [引理, 在 PLF.References]
- STLCRef.extends_cons [构造子, 在 PLF.References]
- STLCRef.extends_lookup [引理, 在 PLF.References]
- STLCRef.extends_nil [构造子, 在 PLF.References]
- STLCRef.extends_refl [引理, 在 PLF.References]
- STLCRef.free_in_context [引理, 在 PLF.References]
- STLCRef.has_type [归纳, 在 PLF.References]
- STLCRef.length_extends [引理, 在 PLF.References]
- STLCRef.length_replace [引理, 在 PLF.References]
- STLCRef.loc [构造子, 在 PLF.References]
- STLCRef.lookup_replace_eq [引理, 在 PLF.References]
- STLCRef.lookup_replace_neq [引理, 在 PLF.References]
- STLCRef.manual_grade_for_compact_update [定义, 在 PLF.References]
- STLCRef.manual_grade_for_cyclic_store [定义, 在 PLF.References]
- STLCRef.manual_grade_for_preservation_informal [定义, 在 PLF.References]
- STLCRef.manual_grade_for_store_not_unique [定义, 在 PLF.References]
- STLCRef.manual_grade_for_type_safety_violation [定义, 在 PLF.References]
- STLCRef.mlt [构造子, 在 PLF.References]
- STLCRef.multistep [定义, 在 PLF.References]
- STLCRef.Nat [构造子, 在 PLF.References]
- STLCRef.nth_eq_last [引理, 在 PLF.References]
- STLCRef.prd [构造子, 在 PLF.References]
- STLCRef.preservation [引理, 在 PLF.References]
- STLCRef.preservation_theorem [定义, 在 PLF.References]
- STLCRef.preservation_wrong1 [引理, 在 PLF.References]
- STLCRef.preservation_wrong2 [引理, 在 PLF.References]
- STLCRef.progress [引理, 在 PLF.References]
- STLCRef.Ref [构造子, 在 PLF.References]
- STLCRef.Ref [构造子, 在 PLF.References]
- STLCRef.RefsAndNontermination [模块, 在 PLF.References]
- STLCRef.RefsAndNontermination.factorial [定义, 在 PLF.References]
- STLCRef.RefsAndNontermination.factorial_type [引理, 在 PLF.References]
- STLCRef.RefsAndNontermination.loop [定义, 在 PLF.References]
- STLCRef.RefsAndNontermination.loop_fun [定义, 在 PLF.References]
- STLCRef.RefsAndNontermination.loop_fun_step_self [引理, 在 PLF.References]
- STLCRef.RefsAndNontermination.loop_steps_to_loop_fun [引理, 在 PLF.References]
- STLCRef.RefsAndNontermination.loop_typeable [引理, 在 PLF.References]
- STLCRef.RefsAndNontermination.multistep1 [定义, 在 PLF.References]
- STLCRef.RefsAndNontermination.sc_one [构造子, 在 PLF.References]
- STLCRef.RefsAndNontermination.sc_step [构造子, 在 PLF.References]
- STLCRef.RefsAndNontermination.step_closure [归纳, 在 PLF.References]
- STLCRef.RefsAndNontermination.::x' / x' -->+ x' / x' [记法, 在 PLF.References]
- STLCRef.replace [定义, 在 PLF.References]
- STLCRef.replace_nil [引理, 在 PLF.References]
- STLCRef.scc [构造子, 在 PLF.References]
- STLCRef.step [归纳, 在 PLF.References]
- STLCRef.store [定义, 在 PLF.References]
- STLCRef.store_lookup [定义, 在 PLF.References]
- STLCRef.store_Tlookup [定义, 在 PLF.References]
- STLCRef.store_ty [定义, 在 PLF.References]
- STLCRef.store_weakening [引理, 在 PLF.References]
- STLCRef.store_well_typed [定义, 在 PLF.References]
- STLCRef.store_well_typed_app [引理, 在 PLF.References]
- STLCRef.ST_AppAbs [构造子, 在 PLF.References]
- STLCRef.ST_App1 [构造子, 在 PLF.References]
- STLCRef.ST_App2 [构造子, 在 PLF.References]
- STLCRef.ST_Assign [构造子, 在 PLF.References]
- STLCRef.ST_Assign1 [构造子, 在 PLF.References]
- STLCRef.ST_Assign2 [构造子, 在 PLF.References]
- STLCRef.ST_Deref [构造子, 在 PLF.References]
- STLCRef.ST_DerefLoc [构造子, 在 PLF.References]
- STLCRef.ST_If0 [构造子, 在 PLF.References]
- STLCRef.ST_If0_Nonzero [构造子, 在 PLF.References]
- STLCRef.ST_If0_Zero [构造子, 在 PLF.References]
- STLCRef.ST_MultNats [构造子, 在 PLF.References]
- STLCRef.ST_Mult1 [构造子, 在 PLF.References]
- STLCRef.ST_Mult2 [构造子, 在 PLF.References]
- STLCRef.ST_Pred [构造子, 在 PLF.References]
- STLCRef.ST_PredNat [构造子, 在 PLF.References]
- STLCRef.ST_Ref [构造子, 在 PLF.References]
- STLCRef.ST_RefValue [构造子, 在 PLF.References]
- STLCRef.ST_Succ [构造子, 在 PLF.References]
- STLCRef.ST_SuccNat [构造子, 在 PLF.References]
- STLCRef.subst [定义, 在 PLF.References]
- STLCRef.substitution_preserves_typing [引理, 在 PLF.References]
- STLCRef.test0 [构造子, 在 PLF.References]
- STLCRef.tm [归纳, 在 PLF.References]
- STLCRef.tseq [定义, 在 PLF.References]
- STLCRef.ty [归纳, 在 PLF.References]
- STLCRef.T_Abs [构造子, 在 PLF.References]
- STLCRef.T_App [构造子, 在 PLF.References]
- STLCRef.T_Assign [构造子, 在 PLF.References]
- STLCRef.T_Deref [构造子, 在 PLF.References]
- STLCRef.T_If0 [构造子, 在 PLF.References]
- STLCRef.T_Loc [构造子, 在 PLF.References]
- STLCRef.T_Mult [构造子, 在 PLF.References]
- STLCRef.T_Nat [构造子, 在 PLF.References]
- STLCRef.T_Pred [构造子, 在 PLF.References]
- STLCRef.T_Ref [构造子, 在 PLF.References]
- STLCRef.T_Succ [构造子, 在 PLF.References]
- STLCRef.T_Unit [构造子, 在 PLF.References]
- STLCRef.T_Var [构造子, 在 PLF.References]
- STLCRef.unit [构造子, 在 PLF.References]
- STLCRef.value [归纳, 在 PLF.References]
- STLCRef.var [构造子, 在 PLF.References]
- STLCRef.v_abs [构造子, 在 PLF.References]
- STLCRef.v_loc [构造子, 在 PLF.References]
- STLCRef.v_nat [构造子, 在 PLF.References]
- STLCRef.:->' x /' "x" ->' x /' x [记法, 在 PLF.References]
- STLCRef.:->' x /' "x" ->" x /' x [记法, 在 PLF.References]
- STLCRef.::"x" : "x" "x" [记法, 在 PLF.References]
- STLCRef.:["x" :=->' x /' x [记法, 在 PLF.References]
- STLCTypes [模块, 在 PLF.Typechecking]
- STLCTypes.eqb_ty [定义, 在 PLF.Typechecking]
- STLCTypes.eqb_ty_refl [引理, 在 PLF.Typechecking]
- STLCTypes.eqb_ty__eq [引理, 在 PLF.Typechecking]
- STLC.abs [构造子, 在 PLF.Stlc]
- STLC.app [构造子, 在 PLF.Stlc]
- STLC.Arrow [构造子, 在 PLF.Stlc]
- STLC.Bool [构造子, 在 PLF.Stlc]
- STLC.context [定义, 在 PLF.Stlc]
- STLC.false [构造子, 在 PLF.Stlc]
- STLC.has_type [归纳, 在 PLF.Stlc]
- STLC.idB [缩写, 在 PLF.Stlc]
- STLC.idBB [缩写, 在 PLF.Stlc]
- STLC.idBBBB [缩写, 在 PLF.Stlc]
- STLC.k [缩写, 在 PLF.Stlc]
- STLC.multistep [缩写, 在 PLF.Stlc]
- STLC.notb [缩写, 在 PLF.Stlc]
- STLC.step [归纳, 在 PLF.Stlc]
- STLC.step_example1 [引理, 在 PLF.Stlc]
- STLC.step_example1' [引理, 在 PLF.Stlc]
- STLC.step_example2 [引理, 在 PLF.Stlc]
- STLC.step_example2' [引理, 在 PLF.Stlc]
- STLC.step_example3 [引理, 在 PLF.Stlc]
- STLC.step_example3' [引理, 在 PLF.Stlc]
- STLC.step_example4 [引理, 在 PLF.Stlc]
- STLC.step_example4' [引理, 在 PLF.Stlc]
- STLC.step_example5 [引理, 在 PLF.Stlc]
- STLC.step_example5' [引理, 在 PLF.Stlc]
- STLC_ST_AppAbs [构造子, 在 PLF.Stlc]
- STLC_ST_App1 [构造子, 在 PLF.Stlc]
- STLC_ST_App2 [构造子, 在 PLF.Stlc]





## 索引

- STLC::ST_Test [构造子, 在 PLF::Stlc]
- STLC::ST_TestFls [构造子, 在 PLF::Stlc]
- STLC::ST_TestTru [构造子, 在 PLF::Stlc]
- STLC::bst [定义, 在 PLF::Stlc]
- STLC::substl [归纳定义, 在 PLF::Stlc]
- STLC::substi_correct [引理, 在 PLF::Stlc]
- STLC::s_varT [构造子, 在 PLF::Stlc]
- STLC::test [构造子, 在 PLF::Stlc]
- STLC::tm [归纳定义, 在 PLF::Stlc]
- STLC::tru [构造子, 在 PLF::Stlc]
- STLC::ty [归纳定义, 在 PLF::Stlc]
- STLC::typing_example_1 [定义, 在 PLF::Stlc]
- STLC::typing_example_1' [定义, 在 PLF::Stlc]
- STLC::typing_example_2 [定义, 在 PLF::Stlc]
- STLC::typing_example_2_full [定义, 在 PLF::Stlc]
- STLC::typing_example_3 [定义, 在 PLF::Stlc]
- STLC::typing_nonexample_1 [定义, 在 PLF::Stlc]
- STLC::typing_nonexample_3 [定义, 在 PLF::Stlc]
- STLC::T_Abs [构造子, 在 PLF::Stlc]
- STLC::T_App [构造子, 在 PLF::Stlc]
- STLC::T_Test [构造子, 在 PLF::Stlc]
- STLC::T_Tru [构造子, 在 PLF::Stlc]
- STLC::T_Var [构造子, 在 PLF::Stlc]
- STLC::value [归纳定义, 在 PLF::Stlc]
- STLC::var [构造子, 在 PLF::Stlc]
- STLC::v_abs [构造子, 在 PLF::Stlc]
- STLC::v_fls [构造子, 在 PLF::Stlc]
- STLC::v_tru [构造子, 在 PLF::Stlc]
- STLC::x [定义, 在 PLF::Stlc]
- STLC::y [定义, 在 PLF::Stlc]
- STLC::z [定义, 在 PLF::Stlc]
- ->' x'->STLC::->x'->' x [记法, 在 PLF::Stlc]
- ->>' x'->>STLC::->' x'->>' x [记法, 在 PLF::Stlc]
- STLC::->x'->' x'->' x [记法, 在 PLF::Stlc]
- STLC::--'[x':='x']' x [记法, 在 PLF::Stlc]
- strong_progress [引理, 在 PLF::Smallstep]
- stuck [定义, 在 PLF::Types]
- ST::AppAbs [构造子, 在 PLF::Sub]
- ST::AppAbs [构造子, 在 PLF::RecordSub]
- ST::AppAbs [构造子, 在 PLF::Norm]
- ST::App1 [构造子, 在 PLF::Sub]
- ST::App1 [构造子, 在 PLF::RecordSub]
- ST::App1 [构造子, 在 PLF::Norm]
- ST::App2 [构造子, 在 PLF::Sub]
- ST::App2 [构造子, 在 PLF::RecordSub]
- ST::App2 [构造子, 在 PLF::Norm]
- ST::Fst [构造子, 在 PLF::Norm]
- ST::FstPair [构造子, 在 PLF::Norm]
- ST::Iszro [构造子, 在 PLF::Types]
- ST::IszroScc [构造子, 在 PLF::Types]
- ST::IszroZro [构造子, 在 PLF::Types]
- ST::Pair1 [构造子, 在 PLF::Norm]
- ST::Pair2 [构造子, 在 PLF::Norm]
- ST::PlusConstConst [构造子, 在 PLF::Smallstep]
- ST::Plus1 [构造子, 在 PLF::Smallstep]
- ST::Plus2 [构造子, 在 PLF::Smallstep]
- ST::Prd [构造子, 在 PLF::Types]
- ST::PrdScc [构造子, 在 PLF::Types]
- ST::PrdZro [构造子, 在 PLF::Types]
- ST_ProjRcd [构造子, 在 PLF.RecordSub]
- ST_Proj1 [构造子, 在 PLF.RecordSub]
- ST_Rcd_Head [构造子, 在 PLF.RecordSub]
- ST_Rcd_Tail [构造子, 在 PLF.RecordSub]
- ST_Scc [构造子, 在 PLF.Types]
- ST_Snd [构造子, 在 PLF.Norm]
- ST_SndPair [构造子, 在 PLF.Norm]
- ST_Test [构造子, 在 PLF.Sub]
- ST_Test [构造子, 在 PLF.Norm]
- ST_Test [构造子, 在 PLF.Types]
- ST_TestFalse [构造子, 在 PLF.Sub]
- ST_TestFalse [构造子, 在 PLF.Norm]
- ST_TestFls [构造子, 在 PLF.Types]
- ST_TestTru [构造子, 在 PLF.Types]
- ST_TestTrue [构造子, 在 PLF.Sub]
- ST_TestTrue [构造子, 在 PLF.Norm]
- Sub [库]
- subst [定义, 在 PLF.Sub]
- subst [定义, 在 PLF.RecordSub]
- subst [定义, 在 PLF.Norm]
- substitution_preserves_typing [引理, 在 PLF.Norm]
- substitution_preserves_typing [引理, 在 PLF.Sub]
- substitution_preserves_typing [引理, 在 PLF.RecordSub]
- subst_aexp [定义, 在 PLF.Equiv]
- subst_aexp_exp [定义, 在 PLF.Equiv]
- subst_closed [引理, 在 PLF.Norm]
- subst_equiv [属性, 定义, 在 PLF.Equiv]
- subst_inequiv [引理, 在 PLF.Equiv]
- subst_insubst [引理, 在 PLF.Norm]
- subst_not_afi [引理, 在 PLF.Norm]
- subtract_slowly_dec [定义, 在 PLF.Hoare2]
- subtract_slowly_dec_correct [引理, 在 PLF.Hoare2]
- subtype [归纳定义, 在 PLF.Sub]
- subtype [公理, 在 PLF.UseAuto]
- subtype [归纳定义, 在 PLF.RecordSub]
- subtype_refl [公理, 在 PLF.UseAuto]
- subtype_trans [公理, 在 PLF.UseAuto]
- subtype_wf [引理, 在 PLF.RecordSub]
- SubtypingInversion [模块, 在 PLF.UseAuto]
- SubtypingInversion.abs_arrow [引理, 在 PLF.UseAuto]
- SubtypingInversion.abs_arrow' [引理, 在 PLF.UseAuto]
- sub_inversion_arrow [引理, 在 PLF.Sub]
- sub_inversion_arrow [引理, 在 PLF.RecordSub]
- sub_inversion_Bool [引理, 在 PLF.Sub]
- swap [定义, 在 PLF.Hoare2]
- swap_correct [引理, 在 PLF.Hoare2]
- swap_dec [定义, 在 PLF.Hoare2]
- swap_exercise [引理, 在 PLF.Hoare]
- swap_if_branches [引理, 在 PLF.Equiv]
- swap_noninterfering_assignments [引理, 在 PLF.Equiv]
- swap_program [定义, 在 PLF.Hoare]
- swap_subst [引理, 在 PLF.Norm]
- sym_aeqiv [引理, 在 PLF.Equiv]
- sym_beqiv [引理, 在 PLF.Equiv]
- sym_cequiv [引理, 在 PLF.Equiv]
- S_Arrow [构造子, 在 PLF.Sub]
- S_Arrow [构造子, 在 PLF::RecordSub]
- S_RcdDepth [构造子, 在 PLF::RecordSub]
- S_RcdPerm [构造子, 在 PLF::RecordSub]
- S_RcdWidth [构造子, 在 PLF::RecordSub]
- S_Refl [构造子, 在 PLF::Sub]
- S_Refl [构造子, 在 PLF::RecordSub]
- S_Top [构造子, 在 PLF::RecordSub]
- S_Top [构造子, 在 PLF::Sub]
- S_Trans [构造子, 在 PLF::Sub]
- S_Trans [构造子, 在 PLF::RecordSub]

### T

- T [定义, 在 PLF::Hoare2]
- tass [定义, 在 PLF::Norm]
- Temp1 [模块, 在 PLF::Smallstep]
- Temp1.step [归纳定义, 在 PLF::Smallstep]
- Temp1.ST_PlusConstConst [构造子, 在 PLF::Smallstep]
- Temp1.ST_Plus1 [构造子, 在 PLF::Smallstep]
- Temp1.ST_Plus2 [构造子, 在 PLF::Smallstep]
- Temp1.value [归纳定义, 在 PLF::Smallstep]
- Temp1.value_not_same_as_normal_form [引理, 在 PLF::Smallstep]
- Temp1.v_const [构造子, 在 PLF::Smallstep]
- Temp1.v_funny [构造子, 在 PLF::Smallstep]
- ->' x' >Temp1.::' ->' x [记法, 在 PLF::Smallstep]
- Temp2 [模块, 在 PLF::Smallstep]
- Temp2.step [归纳定义, 在 PLF::Smallstep]
- Temp2.ST_Funny [构造子, 在 PLF::Smallstep]
- Temp2.ST_PlusConstConst [构造子, 在 PLF::Smallstep]
- Temp2.ST_Plus1 [构造子, 在 PLF::Smallstep]
- Temp2.ST_Plus2 [构造子, 在 PLF::Smallstep]
- Temp2.value [归纳定义, 在 PLF::Smallstep]
- Temp2.value_not_same_as_normal_form [引理, 在 PLF::Smallstep]
- Temp2.v_const [构造子, 在 PLF::Smallstep]
- ->' x' >Temp2.::' ->' x [记法, 在 PLF::Smallstep]
- Temp3 [模块, 在 PLF::Smallstep]
- Temp3.step [归纳定义, 在 PLF::Smallstep]
- Temp3.ST_PlusConstConst [构造子, 在 PLF::Smallstep]
- Temp3.ST_Plus1 [构造子, 在 PLF::Smallstep]
- Temp3.value [归纳定义, 在 PLF::Smallstep]
- Temp3.value_not_same_as_normal_form [引理, 在 PLF::Smallstep]
- ->' x' >Temp3.::' ->' x [记法, 在 PLF::Smallstep]
- Temp4 [模块, 在 PLF::Smallstep]
- Temp4.bool_step_prop [定义, 在 PLF::Smallstep]
- Temp4.bool_step_prop2 [定义, 在 PLF::Smallstep]
- Temp4.bool_step_prop3 [定义, 在 PLF::Smallstep]
- Temp4.fls [构造子, 在 PLF::Smallstep]
- Temp4.manual_grade_for_smallstep_bools [定义, 在 PLF::Smallstep]
- Temp4.step [归纳定义, 在 PLF::Smallstep]
- Temp4.step_deterministic [引理, 在 PLF::Smallstep]
- Temp4.strong_progress [引理, 在 PLF::Smallstep]
- Temp4.ST_If [构造子, 在 PLF::Smallstep]
- Temp4.ST_IfFalse [构造子, 在 PLF::Smallstep]
- Temp4.ST_IfTrue [构造子, 在 PLF::Smallstep]
- Temp4.step5 [模块, 在 PLF::Smallstep]
- Temp4.Temp5.bool_step_prop4 [定义, 在 PLF::Smallstep]
- Temp4.Temp5.bool_step_prop4_holds [定义, 在 PLF::Smallstep]
- Temp4.Temp5.step [归纳定义, 在 PLF::Smallstep]
- Temp4.Temp5.ST_If [构造子, 在 PLF::Smallstep]
- Temp4.Temp5.ST_IfFalse [构造子, 在 PLF::Smallstep]
- Temp4.Temp5.ST_IfTrue [构造子, 在 PLF::Smallstep]
- -> 'x'>Temp4.Temp5::._x -> 'x [记法, 在 PLF::Smallstep]
- Temp4.test [构造子, 在 PLF::Smallstep]
- Temp4.tm [归纳定义, 在 PLF::Smallstep]
- Temp4.tru [构造子, 在 PLF::Smallstep]
- Temp4.value [归纳定义, 在 PLF::Smallstep]
- Temp4.v_fls [构造子, 在 PLF::Smallstep]
- Temp4.v_tru [构造子, 在 PLF::Smallstep]
- -> 'x'>Temp4::._x -> 'x [记法, 在 PLF::Smallstep]
- test [构造子, 在 PLF::Sub]
- test [构造子, 在 PLF::Types]
- test [构造子, 在 PLF::Norm]
- TEST_false [引理, 在 PLF::Equiv]
- test_multistep_1 [引理, 在 PLF::Smallstep]
- test_multistep_1' [引理, 在 PLF::Smallstep]
- test_multistep_2 [引理, 在 PLF::Smallstep]
- test_multistep_3 [引理, 在 PLF::Smallstep]
- test_multistep_4 [引理, 在 PLF::Smallstep]
- test_pe_aexp1 [定义, 在 PLF::PE]
- test_pe_bexp1 [定义, 在 PLF::PE]
- test_pe_bexp2 [定义, 在 PLF::PE]
- test_pe_update [定义, 在 PLF::PE]
- TEST_true [引理, 在 PLF::Equiv]
- TEST_true_simple [引理, 在 PLF::Equiv]
- test_pe_aexp2 [定义, 在 PLF::PE]
- Lookup [定义, 在 PLF::RecordSub]
- lookup [定义, 在 PLF::RecordSub]
- tm [归纳定义, 在 PLF::Norm]
- tm [归纳定义, 在 PLF::Smallstep]
- tm [归纳定义, 在 PLF::Types]
- tm [归纳定义, 在 PLF::RecordSub]
- tm [归纳定义, 在 PLF::Sub]
- Top [构造子, 在 PLF::RecordSub]
- Top [构造子, 在 PLF::Sub]
- transitivity_bad_hint_1 [引理, 在 PLF::UseAuto]
- transitivity_workaround_1 [引理, 在 PLF::UseAuto]
- transitivity_workaround_2 [引理, 在 PLF::UseAuto]
- trans_aequiv [引理, 在 PLF::Equiv]
- trans_bequiv [引理, 在 PLF::Equiv]
- trans_cequiv [引理, 在 PLF::Equiv]
- tru [构造子, 在 PLF::Types]
- tru [构造子, 在 PLF::Norm]
- tru [构造子, 在 PLF::Sub]
- two_loops_correct [引理, 在 PLF::Hoare2]
- two_loops_dec [定义, 在 PLF::Hoare2]
- ty [归纳定义, 在 PLF::RecordSub]
- ty [归纳定义, 在 PLF::Norm]
- ty [归纳定义, 在 PLF::Sub]
- ty [归纳定义, 在 PLF::Types]
- typ [公理, 在 PLF::UseAuto]
- typable_empty_closed [引理, 在 PLF::Norm]
- TypecheckerExtensions [模块, 在 PLF::Typechecking]
- TypecheckerExtensions.eqb_ty [定义, 在 PLF::Typechecking]
- TypecheckerExtensions.eqb_ty_refl [引理, 在 PLF::Typechecking]
- TypecheckerExtensions.eqb_ty_eq [引理, 在 PLF::Typechecking]
- TypecheckerExtensions.manual_grade_for_type_checking_complete [定义, 在 PLF::Typechecking]
- TypecheckerExtensions.manual_grade_for_type_checking_sound [定义, 在 PLF::Typechecking]




## 索引

- TypecheckerExtensions.type_check [定义, 在 PLF.Typechecking 中]
- TypecheckerExtensions.type_checking_complete [引理, 在 PLF.Typechecking 中]
- TypecheckerExtensions.type_checking_sound [引理, 在 PLF.Typechecking 中]
- Typechecking [库]
- Types [库]
- typing_inversion_abs [引理, 在 PLF.RecordSub 中]
- typing_inversion_abs [引理, 在 PLF.Sub 中]
- typing_inversion_app [引理, 在 PLF.Sub 中]
- typing_inversion_app [引理, 在 PLF.RecordSub 中]
- typing_inversion_false [引理, 在 PLF.Sub 中]
- typing_inversion_if [引理, 在 PLF.Sub 中]
- typing_inversion_proj [引理, 在 PLF.RecordSub 中]
- typing_inversion_rcns [引理, 在 PLF.RecordSub 中]
- typing_inversion_true [引理, 在 PLF.Sub 中]
- typing_inversion_unit [引理, 在 PLF.Sub 中]
- typing_inversion_var [引理, 在 PLF.Sub 中]
- typing_inversion_var [引理, 在 PLF.RecordSub 中]
- T_Abs [构造子, 在 PLF.Sub 中]
- T_Abs [构造子, 在 PLF.Norm 中]
- T_Abs [构造子, 在 PLF.RecordSub 中]
- T_App [构造子, 在 PLF.Sub 中]
- T_App [构造子, 在 PLF.RecordSub 中]
- T_App [构造子, 在 PLF.Norm 中]
- T_False [构造子, 在 PLF.Norm 中]
- T_False [构造子, 在 PLF.Sub 中]
- T_Fls [构造子, 在 PLF.Types 中]
- T_Fst [构造子, 在 PLF.Norm 中]
- T_Iszro [构造子, 在 PLF.Types 中]
- T_Pair [构造子, 在 PLF.Norm 中]
- T_Prd [构造子, 在 PLF.Types 中]
- T_Proj [构造子, 在 PLF.RecordSub 中]
- T_RCons [构造子, 在 PLF.RecordSub 中]
- T_RNil [构造子, 在 PLF.RecordSub 中]
- T_Scc [构造子, 在 PLF.Types 中]
- T_Snd [构造子, 在 PLF.Norm 中]
- T_Sub [构造子, 在 PLF.Sub 中]
- T_Sub [构造子, 在 PLF.RecordSub 中]
- T_Test [构造子, 在 PLF.Types 中]
- T_Test [构造子, 在 PLF.Norm 中]
- T_Test [构造子, 在 PLF.Sub 中]
- T_Tru [构造子, 在 PLF.Types 中]
- T_True [构造子, 在 PLF.Norm 中]
- T_True [构造子, 在 PLF.Sub 中]
- T_Unit [构造子, 在 PLF.Sub 中]
- T_Var [构造子, 在 PLF.RecordSub 中]
- T_Var [构造子, 在 PLF.Sub 中]
- T_Var [构造子, 在 PLF.Norm 中]
- T_Zro [构造子, 在 PLF.Types 中]

## U

- UnfoldsExample [模块, 在 PLF.UseTactics 中]
- UnfoldsExample.bexp_eval_true [引理, 在 PLF.UseTactics 中]
- unit [构造子, 在 PLF.Sub 中]
- Unit [构造子, 在 PLF.Sub 中]
- UseAuto [库]
- UseTactics [库]

## V

- vacuous_substitution [引理, 在 PLF.Norm 中]
- value [归纳, 在 PLF.Smallstep 中]
- value [归纳, 在 PLF.Norm 中]
- value [归纳, 在 PLF.RecordSub 中]
- value [归纳, 在 PLF.Sub 中]
- value [定义, 在 PLF.Types 中]
- value_halts [引理, 在 PLF.Norm 中]
- value_is_nf [引理, 在 PLF.Types 中]
- value_is_nf [引理, 在 PLF.Smallstep 中]
- value_normal [引理, 在 PLF.Norm 中]
- var [构造子, 在 PLF.Sub 中]
- var [构造子, 在 PLF.RecordSub 中]
- var [构造子, 在 PLF.Norm 中]
- var_not_used_in_aexp [归纳, 在 PLF.Equiv 中]
- verification_conditions [定义, 在 PLF.Hoare2 中]
- verification_conditions_dec [定义, 在 PLF.Hoare2 中]
- verification_correct [引理, 在 PLF.Hoare2 中]
- verification_correct_dec [引理, 在 PLF.Hoare2 中]
- VNUId [构造子, 在 PLF.Equiv 中]
- VNUMinus [构造子, 在 PLF.Equiv 中]
- VNUMult [构造子, 在 PLF.Equiv 中]
- VNUNum [构造子, 在 PLF.Equiv 中]
- VNUPlus [构造子, 在 PLF.Equiv 中]
- v_abs [构造子, 在 PLF.RecordSub 中]
- v_abs [构造子, 在 PLF.Sub 中]
- v_abs [构造子, 在 PLF.Norm 中]
- V_cons [构造子, 在 PLF.Norm 中]
- v_cons [构造子, 在 PLF.Smallstep 中]
- v_false [构造子, 在 PLF.Sub 中]
- v_fils [构造子, 在 PLF.Norm 中]
- V_nil [构造子, 在 PLF.Norm 中]
- v_pair [构造子, 在 PLF.Norm 中]
- v_rcns [构造子, 在 PLF.RecordSub 中]
- v_rnil [构造子, 在 PLF.RecordSub 中]
- v_tru [构造子, 在 PLF.Norm 中]
- v_true [构造子, 在 PLF.Sub 中]
- v_unit [构造子, 在 PLF.Sub 中]

## W

- well_formed_ty [归纳, 在 PLF.RecordSub 中]
- wfArrow [构造子, 在 PLF.RecordSub 中]
- wfBase [构造子, 在 PLF.RecordSub 中]
- wfRCons [构造子, 在 PLF.RecordSub 中]
- wfRNil [构造子, 在 PLF.RecordSub 中]
- wfTop [构造子, 在 PLF.RecordSub 中]
- wf_rcd_lookup [引理, 在 PLF.RecordSub 中]
- while_example [定义, 在 PLF.Hoare 中]
- WHILE_false [引理, 在 PLF.Equiv 中]
- WHILE_true [引理, 在 PLF.Equiv 中]

## 索引

- WHILE_true_nonterm [引理, 在 PLF.Equiv 中]
- working_of_auto_1 [引理, 在 PLF.UseAuto 中]
- working_of_auto_2 [引理, 在 PLF.UseAuto 中]
- wp [定义, 在 PLF.HoareAsLogic 中]
- wp_is_precondition [引理, 在 PLF.HoareAsLogic 中]
- wp_is_weakest [引理, 在 PLF.HoareAsLogic 中]

## Z

- zprop [定义, 在 PLF.Equiv 中]
- zprop_preserving [引理, 在 PLF.Equiv 中]
- zro [构造子, 在 PLF.Types 中]

## :

- => '{' '_' 'x' '}' '>' : dcom_scope 'x' ':' '>' '{' '_' 'x' '}' [符号, 在 PLF.Hoare2 中]
- :dcom_scope 'x' ':=' '_' 'x' '{' 'x' '}' [符号, 在 PLF.Hoare2 中]
- :dcom_scope 'x' ':=' 'x' [符号, 在 PLF.Hoare2 中]
- :dcom_scope 'SKIP' '{' 'x' '}' [符号, 在 PLF.Hoare2 中]
- :dcom_scope 'TEST' '_' 'THEN' '_' '{' 'x' '}' 'x' '_' 'ELSE' '_' '{' 'x' '}' 'x' '_' 'FI' '_' '{' 'x' '}' [符号, 在 PLF.Hoare2 中]
- :dcom_scope 'WHILE' '_' 'DO' '_' '{' 'x' '}' 'x' '_' 'END' '_' '{' 'x' '}' [符号, 在 PLF.Hoare2 中]
- => '{' '_' 'x' '}' '>' : dcom_scope ':' '->' '{' 'T' 'x' '}' 'x' [符号, 在 PLF.Hoare2 中]
- :dcom_scope '{' 'x' '}' 'x' [符号, 在 PLF.Hoare2 中]
- => 'x' '>' : hoare_spec_scope 'x' '->' '>' [符号, 在 PLF.Hoare 中]
- <=> 'x' '>' : hoare_spec_scope 'x' '<=>' '>' 'x' [符号, 在 PLF.Hoare 中]
- :hoare_spec_scope '{' 'x' '}' 'x' [符号, 在 PLF.Hoare 中]
- :ltac_scope '=>' [符号, 在 PLF.LibTactics 中]
- :ltac_scope '=>' 'x' [符号, 在 PLF.LibTactics 中]
- :ltac_scope '=>' '->' 'x' [符号, 在 PLF.LibTactics 中]
- :ltac_scope '=>' '-' 'x' [符号, 在 PLF.LibTactics 中]
- :ltac_scope '=>' '-' 'x' 'x' [符号, 在 PLF.LibTactics 中]
- :ltac_scope '=>' '-' 'x' 'x' 'x' [符号, 在 PLF.LibTactics 中]
- :ltac_scope '=>' '-' 'x' 'x' 'x' 'x' [符号, 在 PLF.LibTactics 中]
- :ltac_scope '=>' '-' 'x' 'x' 'x' 'x' 'x' [符号, 在 PLF.LibTactics 中]
- :ltac_scope '=>' '-' 'x' 'x' 'x' 'x' 'x' 'x' [符号, 在 PLF.LibTactics 中]
- :ltac_scope '=>' '-' 'x' 'x' 'x' 'x' 'x' 'x' 'x' [符号, 在 PLF.LibTactics 中]
- :ltac_scope '=>' '-' 'x' 'x' 'x' 'x' 'x' 'x' 'x' 'x' [符号, 在 PLF.LibTactics 中]
- :ltac_scope '=>' '-' 'x' 'x' 'x' 'x' 'x' 'x' 'x' 'x' 'x' [符号, 在 PLF.LibTactics 中]
- :ltac_scope '=>' '-' 'x' 'x' 'x' 'x' 'x' 'x' 'x' 'x' 'x' 'x' [符号, 在 PLF.LibTactics 中]
- :ltac_scope '=>' '-' 'x' 'x' 'x' 'x' 'x' 'x' 'x' 'x' 'x' 'x' 'x' [符号, 在 PLF.LibTactics 中]
- :ltac_scope '=>' '-' [符号, 在 PLF.LibTactics 中]
- :ltac_scope '_' [符号, 在 PLF.LibTactics 中]
- -> 'x' ':' 'x' '->' 's' '->' 'x' [符号, 在 PLF.Smallstep 中]
- => 'x' ':' 'x' '->' 's' '->' 'x' [符号, 在 PLF.Types 中]
- -> 'x' ':' 'x' '->' 's' '->' 'x' [符号, 在 PLF.Norm 中]
- -> 'x' ':' 'x' '->' 's' '->' 'x' [符号, 在 PLF.RecordSub 中]
- => 'x' ':' 'x' '->' 's' '->' 'x' [符号, 在 PLF.Sub 中]
- -> 'x' ':' 'x' '->' 's' '->' 'x' [符号, 在 PLF.Smallstep 中]
- => 'x' ':' 'x' '->' 's' '->' 'x' [符号, 在 PLF.Norm 中]
- -> 'x' ':' 'x' '->' 's' '->' 'x' [符号, 在 PLF.Types 中]
- => 'a' 'x' ':' 'x' '!_' 'x' '->' 'a' '_' 'x' [符号, 在 PLF.Smallstep 中]
- ->b' x'>::x'/' x '->b' x [符号, 在 PLF.Smallstep 中]
- ->'\_ x'/'x'>::x'/'\_ x'->'\_ x'/'\_ x [符号, 在 PLF.Smallstep 中]
- ::x'/' x'/'x'::'\_ [符号, 在 PLF.PE 中]
- ::x'/'\_ \_x'/'\_x' [符号, 在 PLF.PE 中]
- ::x'<-'x'::'\_ [符号, 在 PLF.Typechecking 中]
- ::x<:'x [符号, 在 PLF.Sub 中]
- ::x<='x [符号, 在 PLF.RecordSub 中]
- ::x='x [符号, 在 PLF.LibTactics 中]
- ::x==>'x [符号, 在 PLF.Smallstep 中]
- ->'x'|>'x':'\_x'->'\_x'] [符号, 在 PLF.Hoare 中]
- ::x'\_x'\_x' [符号, 在 PLF.Sub 中]
- ::x'\_x'\_x' [符号, 在 PLF.RecordSub 中]
- ::fail' [符号, 在 PLF.Typechecking 中]
- ::nosimpl' x [符号, 在 PLF.LibTactics 中]
- ::Register'\_x [符号, 在 PLF.LibTactics 中]
- ::return'\_x [符号, 在 PLF.Typechecking 中]
- ::Something' [符号, 在 PLF.LibTactics 中]
- ::'x'='='x' [符号, 在 PLF.Sub 中]
- ::'x'='='x' [符号, 在 PLF.RecordSub 中]
- ::'x'='='x' [符号, 在 PLF.Norm 中]
- :: '\_x' '\_x [符号, 在 PLF.Types 中]

## 符号索引

## C

- ->'\_ x'/"x">Clmp::x'/'\_ x'->'\_ x'/'\_ x [在 PLF.Smallstep 中]
- ->'\_ x'/'x'>Clmp::x'/'\_ x'->'\_ x'/'\_ x [在 PLF.Smallstep 中]
- Clmp::x'::'='x [在 PLF.Smallstep 中]
- Clmp::x'::'x [在 PLF.Smallstep 中]
- Clmp::PAR' x [在 PLF.Smallstep 中]
- Clmp::PAR' x 'WITH'\_x'\_END' [在 PLF.Smallstep 中]
- Clmp::SKIP' [在 PLF.Smallstep 中]
- Clmp::TEST'\_x'THEN'\_x'ELSE'\_x'FI' [在 PLF.Smallstep 中]
- Clmp::WHILE'\_x'DO'\_x'END' [在 PLF.Smallstep 中]
- ->'x'>Combined::x'->'\_x [在 PLF.Smallstep 中]

## H

- Himp.:hoare_spec_scope:"{'\_x'}'\_x'{'\_x'\_x'}' [在 PLF.Hoare 中]
- Himp.:imp_scope:x:='\_x [在 PLF.Equiv 中]
- Himp.:imp_scope:x:='\_x [在 PLF.Equiv 中]
- Himp.:imp_scope:HAVOC'\_x [在 PLF.Equiv 中]
- Himp.:imp_scope:SKIP' [在 PLF.Equiv 中]
- Himp.:imp_scope:TEST'\_x'THEN'\_x'ELSE'\_x'FI' [在 PLF.Equiv 中]
- Himp.:imp_scope:WHILE'\_x'DO'\_x'END' [在 PLF.Equiv 中]
- Himp::'\_x'='\_x [在 PLF.Hoare 中]
- Himp::x'::'\_x [在 PLF.Hoare 中]
- Himp.:x<=[x']==>'\_x [在 PLF.Equiv 中]




## H
- Himp::'x =['_x_ ']=>' x [in PLF.Hoare]
- Himp::'HAVOC' x [in PLF.Hoare]
- Himp::'SKIP' [in PLF.Hoare]
- Himp::'TEST' '_x_ 'THEN'_x_ 'ELSE'_x_ 'FI' [in PLF.Hoare]
- Himp::'WHILE'_x_ 'DO'_x_ 'END' [in PLF.Hoare]
- HoareAssertAssume::hoare_spec_scope:'{'_x_ '}'_'{'_x_ '}' [in PLF.Hoare]
- HoareAssertAssume::'x :=-'_x_ [in PLF.Hoare]
- HoareAssertAssume::'x :=-' [in PLF.Hoare]
- HoareAssertAssume::'x :=-''x [in PLF.Hoare]
- HoareAssertAssume::'x :=-'[x ']=>' x [in PLF.Hoare]
- HoareAssertAssume::'ASSERT'_x_ [in PLF.Hoare]
- HoareAssertAssume::'ASSUME'_x_ [in PLF.Hoare]
- HoareAssertAssume::'SKIP' [in PLF.Hoare]
- HoareAssertAssume::'TEST'_x_ 'THEN'_x_ 'ELSE'_x_ 'FI' [in PLF.Hoare]
- HoareAssertAssume::'WHILE'_x_ 'DO'_x_ 'END' [in PLF.Hoare]

## I
- If_..hoare_spec_scope:'{'_x_ '}'_'{'_x_ '}' [in PLF.Hoare]
- If_..imp_scope.x :='-'_x_ [in PLF.Hoare]
- If_..imp_scope.x :='-' [in PLF.Hoare]
- If_..imp_scope:'If'_x_ 'THEN'_x_ 'FI' [in PLF.Hoare]
- If_..imp_scope:'SKIP' [in PLF.Hoare]
- If_..imp_scope:'TEST'_x_ 'THEN'_x_ 'ELSE'_x_ 'FI' [in PLF.Hoare]
- If_..imp_scope:'WHILE'_x_ 'DO'_x_ 'END' [in PLF.Hoare]
- If_..::'x =['_x_ ']=>' x [in PLF.Hoare]

## L
- Loop::'x '/'_'x '/'_'x '/'x ''_x_ '#' x [in PLF.PE]
- Loop::'x '/'x ''_x_ '#' x [in PLF.PE]
- Loop::'x '/'x '\_'x '/'_'x '/'_x [in PLF.PE]

## R
- RepeatExercise::'x :='-' x [in PLF.Hoare]
- RepeatExercise::'x :='-' [in PLF.Hoare]
- RepeatExercise::'x :='-'[x ']=>' x [in PLF.Hoare]
- RepeatExercise::'REPEAT'_x_ 'UNTIL'_x_ 'END' [in PLF.Hoare]
- RepeatExercise::'SKIP' [in PLF.Hoare]
- RepeatExercise::'TEST'_x_ 'THEN'_x_ 'ELSE'_x_ 'FI' [in PLF.Hoare]
- RepeatExercise::'WHILE'_x_ 'DO'_x_ 'END' [in PLF.Hoare]
- RepeatExercise::'{'_x_ '}'_'{'_x_ '}' [in PLF.Hoare]

## S
- SimpleArith1::x -> x [in PLF.Smallstep]
- STLCExtendedRecords::x -> x [in PLF.Records]
- STLCExtendedRecords::x -> x [in PLF.Records]
- STLCExtendedRecords::x -> x -> x [in PLF.Records]
- STLCExtendedRecords::['x -> x = x'] [in PLF.Records]
- STLCExtended::x -> x [in PLF.MoreStlc]
- STLCExtended::x -> x [in PLF.MoreStlc]
- STLCExtended::x -> x -> x [in PLF.MoreStlc]
- STLCExtended::['x -> x = x'] [in PLF.MoreStlc]
- STLCRef.RefsAndNontermination::x / x -> x / x [in PLF.References]
- STLCRef::x / x -> x / x [in PLF.References]
- STLCRef::x / x -> x / x [in PLF.References]
- STLCRef::x -> x -> x [in PLF.References]
- STLCRef::['x -> x = x'] [in PLF.References]
- STLC::x -> x [in PLF.Stlc]
- STLC::x -> x [in PLF.Stlc]
- STLC::x -> x [in PLF.Stlc]
- STLC::['x -> x = x'] [in PLF.Stlc]

## T
- Temp1::x -> x [in PLF.Smallstep]
- Temp2::x -> x [in PLF.Smallstep]
- Temp3::x -> x [in PLF.Smallstep]
- Temp4.Temp5::x -> x [in PLF.Smallstep]
- Temp4::x -> x [in PLF.Smallstep]

## :
- dcom_scope:x -> '{ "x" }' [in PLF.Hoare2]
- dcom_scope:x -> '{ "x" }' [in PLF.Hoare2]
- dcom_scope:x -> x [in PLF.Hoare2]
- dcom_scope:SKIP' { 'x ' }' [in PLF.Hoare2]
- dcom_scope:'TEST 'x 'THEN '{ 'x ' }_x_ELSE'{ 'x ' }_x_Fi'{ 'x ' }' [in PLF.Hoare2]
- dcom_scope:'WHILE 'x 'DO '{ 'x ' }_x_'END '{ 'x ' }' [in PLF.Hoare2]
- dcom_scope:'->> '{ 'x ' }_x_ [in PLF.Hoare2]
- dcom_scope:{ '{ 'x ' }_x_ [in PLF.Hoare2]
- hoare_spec_scope:x -> x [in PLF.Hoare]
- hoare_spec_scope:x -> x [in PLF.Hoare]
- hoare_spec_scope:{ '{ 'x ' }_x_ [in PLF.Hoare]
- ltac_scope:'->> 'x [in PLF.LibTactics]
- ltac_scope:'->> 'x [in PLF.LibTactics]
- ltac_scope:'->> 'x x x [in PLF.LibTactics]
- ltac_scope:'->> 'x x x x [in PLF.LibTactics]
- ltac_scope:'->> 'x x x x x [in PLF.LibTactics]
- ltac_scope:'>' x x x x x x_x [in PLF.LibTactics]
- ltac_scope:'>>` x x x x x x_x x [in PLF.LibTactics]
- ltac_scope:'>>>` x x x x x x_x x x [in PLF.LibTactics]
- ltac_scope:'>>>>` x x x x x x_x x x x [in PLF.LibTactics]
- ltac_scope:'>>>>>` x x x x x x_x x x x x [in PLF.LibTactics]
- ltac_scope:'>>>>>>` x x x x x x_x x x x x x [in PLF.LibTactics]
- ltac_scope:'>>>>>>>` x x x x x x_x x x x x x x [in PLF.LibTactics]
- ltac_scope:'>>>>>>>>` x x x x x x_x x x x x x x x [in PLF.LibTactics]
- ltac_scope:'>>>>>>>>>` [in PLF.LibTactics]
- ltac_scope:'` [in PLF.LibTactics]
- ltac_scope:'`->` [in PLF.LibTactics]
- ` 'x':`x:->` 'x [in PLF.Smallstep]
- ` 'x':`x:->` 'x [in PLF.Types]
- ` 'x':`x:->` _x [in PLF.Norm]
- ` 'x':`x:->` _x [in PLF.RecordSub]
- ` 'x':`x:->` _x [in PLF.Sub]
- ` 'x':`x:->` _x [in PLF.Smallstep]
- ` 'x':`x:->` _x [in PLF.Norm]
- ` 'x':`x:->` _x [in PLF.Types]
- ` a' 'x':`x:->` _x ->`a _x [in PLF.Smallstep]
- ` b' 'x':`x:->` _x ->`b' _x [in PLF.Smallstep]
- ` 'x' 'x':`x:->` _x ->`_x ->` _x /`x [in PLF.Smallstep]
- `x' /`x 'x' \`x \`x [in PLF.PE]
- `x' /`x \`x \`x \`x [in PLF.PE]
- `x' <:`x :`x ::`x [in PLF.Typechecking]
- `x' <:`x [in PLF.Sub]
- `x' <:`x [in PLF.RecordSub]
- `x' =`>_x [in PLF.LibTactics]
- `x' ==>`>_x [in PLF.Smallstep]
- `_x '|'>`:`x: [`x '_x `->` _x ']'] [in PLF.Hoare]
- `x' '|'`x `->` _x [in PLF.Sub]
- `x' \`x `->` _x [in PLF.RecordSub]
- `fail' [in PLF.Typechecking]
- `nosimp!' _x [in PLF.LibTactics]
- `Register' _x [in PLF.LibTactics]
- `return' _x [in PLF.Typechecking]
- `Something' [in PLF.LibTactics]
- `['x '=' _x ']'] [in PLF.Sub]
- `['x '=' _x ']'] [in PLF.RecordSub]
- `['x '=' _x ']'] [in PLF.Norm]
- ` '_x' '_x' [in PLF.Types]

## 模块索引
### C
- Climp [in PLF.Smallstep]
- Combined [in PLF.Smallstep]

### D
- DeterministicImp [in PLF.UseAuto]

### E
- EqualityExamples [in PLF.UseTactics]
- Examples [in PLF.Sub]
- Examples [in PLF.RecordSub]
- ExamplesInstantiations [in PLF.UseTactics]
- ExamplesLets [in PLF.UseTactics]
- Examples2 [in PLF.RecordSub]
- Examples2 [in PLF.Sub]
- ExAssertions [in PLF.Hoare]

### F
- FirstTry [in PLF.Typechecking]

### G
- GenExample [in PLF.UseTactics]

### H
- Himp [in PLF.Equiv]
- Himp [in PLF.Hoare]
- Himp2 [in PLF.Hoare2]
- HoareAssertAssume [in PLF.Hoare]

### I
- If_t [in PLF.Hoare]
- IntrovExamples [in PLF.UseTactics]
- InvertsExamples [in PLF.UseTactics]

### L
- LibTacticsCompatibility [in PLF.LibTactics]
- Loop [in PLF.PE]

### N
- NaryExamples [in PLF.UseTactics]

### P
- PreservationProgressReferences [in PLF.UseAuto]
- PreservationProgressStlc [in PLF.UseAuto]

### R
- RepeatExercise [in PLF.Hoare]
- RingDemo [in PLF.UseAuto]

### S
- Semantics [in PLF.UseAuto]
- SimpleArith1 [in PLF.Smallstep]
- SimpleArith2 [in PLF.Smallstep]
- SimpleArith3 [in PLF.Smallstep]
- SkipExample [in PLF.UseTactics]
- SortExamples [in PLF.UseTactics]
- StepFunction [in PLF.Typechecking]
- STLC [in PLF.Stlc]
- STLCArith [in PLF.StlcProp]
- STLCChecker [in PLF.Typechecking]
- STLCExtended [in PLF.MoreStlc]
- STLCExtendedRecords [in PLF.Records]
- STLCExtendedRecords.FirstTry [in PLF.Records]
- STLCExtended.Examples [in PLF.MoreStlc]
- STLCExtended.Examples.FixTest1 [in PLF.MoreStlc]
- STLCExtended.Examples.FixTest2 [in PLF.MoreStlc]
- STLCExtended.Examples.FixTest3 [in PLF.MoreStlc]
- STLCExtended.Examples.FixTest4 [in PLF.MoreStlc]
- STLCExtended.Examples.LetTest [in PLF.MoreStlc]
- STLCExtended.Examples.ListTest [in PLF.MoreStlc]
- STLCExtended.Examples.Numtest [in PLF.MoreStlc]
- STLCExtended.Examples.Prodtest [in PLF.MoreStlc]
- STLCExtended.Examples.Sumtest1 [in PLF.MoreStlc]
- STLCExtended.Examples.Sumtest2 [in PLF.MoreStlc]
- StlcImpl [in PLF.Typechecking]
- STLCProp [in PLF.StlcProp]
- STLCRef [in PLF.References]
- STLCRef.Examples.Variables [in PLF.References]
- STLCRef.RefsAndNontermination [in PLF.References]

### T
- STLCTypes [in PLF.Typechecking]
- SubtypingInversion [in PLF.UseAuto]
- Temp1 [in PLF.Smallstep]
- Temp2 [in PLF.Smallstep]
- Temp3 [in PLF.Smallstep]
- Temp4 [in PLF.Smallstep]
- Temp4.Temp5 [in PLF.Smallstep]
- TypecheckerExtensions [in PLF.Typechecking]

### U
- UnfoldsExample [in PLF.UseTactics]

## 变量索引
### E
- equatesLemma.A0 [in PLF.LibTactics]
- equatesLemma.A1 [in PLF.LibTactics]
- equatesLemma.A2 [in PLF.LibTactics]
- equatesLemma.A3 [in PLF.LibTactics]
- equatesLemma.A4 [in PLF.LibTactics]
- equatesLemma.A5 [in PLF.LibTactics]
- equatesLemma.A6 [in PLF.LibTactics]

## 库索引
### B
- Bib

### E





+   等价

## H

- 霍尔
- 霍尔逻辑
- 霍尔2

## L

- 库策略

## M

- 更多STLC

## N

- 归一化

## P

- 部分求值
- 后记
- 前言

## R

- 记录
- 记录子类型
- 参考文献

## S

- 小步
- 简单类型λ演算
- STLC命题
- 子类型

## T

- 类型检查
- 类型

## U

- 使用自动化
- 使用策略

## 构造函数索引

### A

- abs [in PLF.Sub]
- abs [in PLF.RecordSub]
- abs [in PLF.Norm]
- afi_abs [in PLF.RecordSub]
- afi_abs [in PLF.Sub]
- afi_abs [in PLF.Norm]
- afi_app1 [in PLF.Norm]
- afi_app1 [in PLF.Sub]
- afi_app1 [in PLF.RecordSub]
- afi_app2 [in PLF.Sub]
- afi_app2 [in PLF.RecordSub]
- afi_app2 [in PLF.Norm]
- afi_fst [in PLF.Norm]
- afi_pair1 [in PLF.Norm]
- afi_pair2 [in PLF.Norm]
- afi_proj [in PLF.RecordSub]
- afi_rhead [in PLF.RecordSub]
- afi_rtail [in PLF.RecordSub]
- afi_snd [in PLF.Norm]
- afi_test0 [in PLF.Norm]
- afi_test1 [in PLF.Norm]
- afi_test1 [in PLF.Sub]
- afi_test2 [in PLF.Sub]
- afi_test2 [in PLF.Norm]
- afi_test3 [in PLF.Sub]
- afi_var [in PLF.RecordSub]
- afi_var [in PLF.Norm]
- afi_var [in PLF.Sub]
- app [in PLF.RecordSub]

## 索引

### A

- app [in PLF.Sub]
- app [in PLF.Norm]
- Arrow [in PLF.RecordSub]
- Arrow [in PLF.Sub]
- Arrow [in PLF.Norm]
- Assign [in PLF.PE]
- AS_Id [in PLF.Smallstep]
- AS_Minus [in PLF.Smallstep]
- AS_Minus1 [in PLF.Smallstep]
- AS_Minus2 [in PLF.Smallstep]
- AS_Mult [in PLF.Smallstep]
- AS_Mult1 [in PLF.Smallstep]
- AS_Mult2 [in PLF.Smallstep]
- AS_Plus [in PLF.Smallstep]
- AS_Plus1 [in PLF.Smallstep]
- AS_Plus2 [in PLF.Smallstep]
- av_num [in PLF.Smallstep]

### B

- Base [in PLF.Sub]
- Base [in PLF.RecordSub]
- body [in PLF.PE]
- Bool [in PLF.Sub]
- Bool [in PLF.Types]
- Bool [in PLF.Norm]
- boxer [in PLF.LibTactics]
- BS_AndFalse [in PLF.Smallstep]
- BS_AndStep [in PLF.Smallstep]
- BS_AndTrueFalse [in PLF.Smallstep]
- BS_AndTrueStep [in PLF.Smallstep]
- BS_AndTrueTrue [in PLF.Smallstep]
- BS_Eq [in PLF.Smallstep]
- BS_Eq1 [in PLF.Smallstep]
- BS_Eq2 [in PLF.Smallstep]
- BS_LtEq [in PLF.Smallstep]
- BS_LtEq1 [in PLF.Smallstep]
- BS_LtEq2 [in PLF.Smallstep]
- BS_NotFalse [in PLF.Smallstep]
- BS_NotStep [in PLF.Smallstep]
- BS_NotTrue [in PLF.Smallstep]
- bv_fIs [in PLF.Types]
- bv_tru [in PLF.Types]

### C

- C [in PLF.Smallstep]
- CImp.CAss [in PLF.Smallstep]
- CImp.CIf [in PLF.Smallstep]
- CImp.CPar [in PLF.Smallstep]
- CImp.CSeq [in PLF.Smallstep]
- CImp.CSkip [in PLF.Smallstep]
- CImp.CS_Ass [in PLF.Smallstep]
- CImp.CS_AssStep [in PLF.Smallstep]
- CImp.CS_IfFalse [in PLF.Smallstep]
- CImp.CS_IfStep [in PLF.Smallstep]
- CImp.CS_IfTrue [in PLF.Smallstep]
- CImp.CS_ParDone [in PLF.Smallstep]
- CImp.CS_Par1 [in PLF.Smallstep]
- CImp.CS_Par2 [in PLF.Smallstep]
- CImp.CS_SeqFinish [in PLF.Smallstep]
- CImp.CS_SeqStep [in PLF.Smallstep]
- CImp.CS_While [in PLF.Smallstep]
- CImp.CWhile [in PLF.Smallstep]
- Combined.C [in PLF.Smallstep]
- Combined.fls [in PLF.Smallstep]
- Combined.P [in PLF.Smallstep]
- Combined.ST_If [in PLF.Smallstep]
- Combined.ST_IfFalse [in PLF.Smallstep]
- Combined.ST_IfTrue [in PLF.Smallstep]
- Combined.ST_Plus1 [in PLF.Smallstep]
- Combined.ST_Plus2 [in PLF.Smallstep]
- Combined.test [in PLF.Smallstep]
- Combined.tru [in PLF.Smallstep]
- Combined.v_const [in PLF.Smallstep]
- Combined.v_fls [in PLF.Smallstep]
- Combined.v_tru [in PLF.Smallstep]
- CS_Ass [in PLF.Smallstep]
- CS_AssStep [in PLF.Smallstep]
- CS_IfFalse [in PLF.Smallstep]
- CS_IfStep [in PLF.Smallstep]
- CS_IfTrue [in PLF.Smallstep]
- CS_SeqFinish [in PLF.Smallstep]
- CS_SeqStep [in PLF.Smallstep]
- CS_While [in PLF.Smallstep]

### D

- DCA sign [in PLF.Hoare2]
- DCIf [in PLF.Hoare2]
- DCPost [in PLF.Hoare2]
- DCPre [in PLF.Hoare2]
- DCSeq [in PLF.Hoare2]
- DCSkip [in PLF.Hoare2]
- DCWhile [in PLF.Hoare2]
- Decorated [in PLF.Hoare2]
- done [in PLF.PE]

### E

- entry [in PLF.PE]
- ev_SS [in PLF.Hoare2]
- ev_0 [in PLF.Hoare2]
- E_Const [in PLF.Smallstep]
- E_None [in PLF.PE]
- E_Plus [in PLF.Smallstep]
- E_Some [in PLF.PE]

### F

- fls [in PLF.Norm]
- fls [in PLF.Types]
- fls [in PLF.Sub]
- fst [in PLF.Norm]

### G

- Goto [in PLF.PE]

### H

- Himp.CAsgn [in PLF.Hoare]
- Himp.CAss [in PLF.Equiv]
- Himp.Chavoc [in PLF.Hoare]
- Himp.Chavoc [in PLF.Equiv]
- Himp.CIf [in PLF.Hoare]
- Himp.CIf [in PLF.Equiv]
- Himp.CSeq [in PLF.Hoare]
- Himp.CSeq [in PLF.Equiv]
- Himp.CSkip [in PLF.Hoare]
- Himp.CSkip [in PLF.Equiv]
- Himp.CWhile [in PLF.Hoare]
- Himp.CWhile [in PLF.Equiv]
- Himp.E_Ass [in PLF.Equiv]
- Himp.E_Ass [in PLF.Hoare]
- Himp.E_Havoc [in PLF.Hoare]
- Himp.E_IfFalse [in PLF.Hoare]
- Himp.E_IfFalse [in PLF.Equiv]
- Himp.E_IfTrue [in PLF.Equiv]
- Himp.E_IfTrue [in PLF.Hoare]
- Himp.E_Seq [in PLF.Equiv]
- Himp.E_Seq [in PLF.Hoare]
- Himp.E_Skip [in PLF.Hoare]
- Himp.E_Skip [in PLF.Equiv]
- Himp.E_WhileFalse [in PLF.Hoare]
- Himp.E_WhileFalse [in PLF.Equiv]
- Himp.E_WhileTrue [in PLF.Equiv]
- Himp.E_WhileTrue [in PLF.Hoare]
- HoareAssertAssume.CAss [in PLF.Hoare]
- HoareAssertAssume.CIf [in PLF.Hoare]
- HoareAssertAssume.CSeq [in PLF.Hoare]
- HoareAssertAssume.CSkip [in PLF.Hoare]
- HoareAssertAssume.CWhile [in PLF.Hoare]
- HoareAssertAssume.E_Ass [in PLF.Hoare]
- HoareAssertAssume.E_AssertFalse [in PLF.Hoare]
- HoareAssertAssume.E_AssertTrue [in PLF.Hoare]
- HoareAssertAssume.E_Assume [in PLF.Hoare]
- HoareAssertAssume.E_IfFalse [in PLF.Hoare]
- HoareAssertAssume.E_IfTrue [in PLF.Hoare]
- HoareAssertAssume.E_SeqError [in PLF.Hoare]
- HoareAssertAssume.E_SeqNormal [in PLF.Hoare]
- HoareAssertAssume.E_Skip [in PLF.Hoare]
- HoareAssertAssume.E_WhileFalse [in PLF.Hoare]
- HoareAssertAssume.E_WhileTrueError [in PLF.Hoare]
- HoareAssertAssume.E_WhileTrueNormal [in PLF.Hoare]
- HoareAssertAssume.R_Error [in PLF.Hoare]
- HoareAssertAssume.RNormal [in PLF.Hoare]
- H_Asgn [in PLF.HoareAsLogic]
- H_Consequence [in PLF.HoareAsLogic]
- H_If [in PLF.HoareAsLogic]
- H_Seq [in PLF.HoareAsLogic]
- H_Skip [in PLF.HoareAsLogic]
- H_While [in PLF.HoareAsLogic]

### I

- If [in PLF.PE]
- If_CAss [in PLF.Hoare]
- If_CIf [in PLF.Hoare]
- If_CIf1 [in PLF.Hoare]
- If_CSeq [in PLF.Hoare]
- If_CSkip [in PLF.Hoare]
- If_CWhile [in PLF.Hoare]
- If_E_Ass [in PLF.Hoare]
- If_E_IfFalse [in PLF.Hoare]
- If_E_IfTrue [in PLF.Hoare]
- If_E_Seq [in PLF.Hoare]
- If_E_Skip [in PLF.Hoare]
- If_E_WhileFalse [in PLF.Hoare]
- If_E_WhileTrue [in PLF.Hoare]
- iszro [in PLF.Types]

### L

- loop [in PLF.PE]
- Loop.E_Ass [in PLF.PE]
- Loop.E_IfFalse [in PLF.PE]
- Loop.E_IfTrue [in PLF.PE]
- Loop.E_Seq [in PLF.PE]
- Loop.E_Skip [in PLF.PE]
- Loop.E_WhileFalse [in PLF.PE]
- Loop.E_WhileTrue [in PLF.PE]
- Loop.PE.AssDynamic [in PLF.PE]
- Loop.PE.AssStatic [in PLF.PE]
- Loop.pe_ceval_count_intro [in PLF.PE]
- Loop.PE [in PLF.PE]
- Loop.PE_IfFalse [in PLF.PE]
- Loop.PE_IfTrue [in PLF.PE]
- Loop.PE_Seq [in PLF.PE]
- Loop.PE_Skip [in PLF.PE]
- Loop.PE_While [in PLF.PE]
- Loop.PE_WhileFalse [in PLF.PE]
- Loop.PE_WhileFixed [in PLF.PE]
- Loop.PE_WhileFixedEnd [in PLF.PE]
- Loop.PE_WhileFixedLoop [in PLF.PE]
- Loop.PE_WhileTrue [in PLF.PE]
- Itac_database_token [in PLF.LibTactics]
- Itac_goal_to_discard_intro [in PLF.LibTactics]
- Itac_mark [in PLF.LibTactics]
- Itac_no_arg [in PLF.LibTactics]
- Itac_wild [in PLF.LibTactics]
- Itac_wilds [in PLF.LibTactics]

### M

- multi_refl [in PLF.Smallstep]
- multi_step [in PLF.Smallstep]

### N

- Nat [in PLF.Types]
- nv_scc [in PLF.Types]
- nv_zro [in PLF.Types]

### P

- P [in PLF.Smallstep]
- pair [in PLF.Norm]
- PE_AssDynamic [in PLF.PE]
- PE_AssStatic [in PLF.PE]
- pe_ceval_intro [in PLF.PE]
- PE_If [in PLF.PE]
- PE_IfFalse [in PLF.PE]
- PE_IfTrue [in PLF.PE]
- pe_peval_intro [in PLF.PE]
- PE_Seq [in PLF.PE]
- PE_Skip [in PLF.PE]
- prd [in PLF.Types]
- Prod [in PLF.Norm]




## R

- rcons [在 PLF.RecordSub]
- RCons [在 PLF.RecordSub]
- RepeatExercise.CAsgn [在 PLF.Hoare]
- RepeatExercise.CIf [在 PLF.Hoare]
- RepeatExercise.CRepeat [在 PLF.Hoare]
- RepeatExercise.CSeq [在 PLF.Hoare]
- RepeatExercise.CSkip [在 PLF.Hoare]
- RepeatExercise.CWhile [在 PLF.Hoare]
- RepeatExercise.E_Ass [在 PLF.Hoare]
- RepeatExercise.E_IfFalse [在 PLF.Hoare]
- RepeatExercise.E_IfTrue [在 PLF.Hoare]
- RepeatExercise.E_Seq [在 PLF.Hoare]
- RepeatExercise.E_Skip [在 PLF.Hoare]
- RepeatExercise.E_WhileFalse [在 PLF.Hoare]
- RepeatExercise.E_WhileTrue [在 PLF.Hoare]
- RepeatExercise.E_WhileTrue [在 PLF.Hoare]
- rnil [在 PLF.RecordSub]
- RNil [在 PLF.RecordSub]
- rproj [在 PLF.RecordSub]
- RTcons [在 PLF.RecordSub]
- rtcons [在 PLF.RecordSub]
- RTnil [在 PLF.RecordSub]
- rtnil [在 PLF.RecordSub]

## S

- scc [在 PLF.Types]
- SimpleArith1.ST_Plus1 [在 PLF.Smallstep]
- SimpleArith1.ST_Plus1 [在 PLF.Smallstep]
- SimpleArith1.ST_Plus2 [在 PLF.Smallstep]
- snd [在 PLF.Norm]
- SS_Load [在 PLF.Smallstep]
- SS_Minus [在 PLF.Smallstep]
- SS_Mult [在 PLF.Smallstep]
- SS_Plus [在 PLF.Smallstep]
- SS_Push [在 PLF.Smallstep]
- STLCArith.abs [在 PLF.StlcProp]
- STLCArith.app [在 PLF.StlcProp]
- STLCArith.Arrow [在 PLF.StlcProp]
- STLCArith.const [在 PLF.StlcProp]
- STLCArith.mlt [在 PLF.StlcProp]
- STLCArith.Nat [在 PLF.StlcProp]
- STLCArith.prd [在 PLF.StlcProp]
- STLCArith.scc [在 PLF.StlcProp]
- STLCArith.test0 [在 PLF.StlcProp]
- STLCArith.var [在 PLF.StlcProp]
- STLCExtendedRecords.abs [在 PLF.Records]
- STLCExtendedRecords.afi_abs [在 PLF.Records]
- STLCExtendedRecords.afi_app1 [在 PLF.Records]
- STLCExtendedRecords.afi_app2 [在 PLF.Records]
- STLCExtendedRecords.afi_proj [在 PLF.Records]
- STLCExtendedRecords.afi_rhead [在 PLF.Records]
- STLCExtendedRecords.afi_rtail [在 PLF.Records]
- STLCExtendedRecords.afi_var [在 PLF.Records]
- STLCExtendedRecords.app [在 PLF.Records]
- STLCExtendedRecords.Arrow [在 PLF.Records]
- STLCExtendedRecords.Base [在 PLF.Records]
- STLCExtendedRecords.FirstTry.Arrow [在 PLF.Records]
- STLCExtendedRecords.FirstTry.Base [在 PLF.Records]
- STLCExtendedRecords.FirstTry.TRcd [在 PLF.Records]
- STLCExtendedRecords.RCons [在 PLF.Records]
- STLCExtendedRecords.rcons [在 PLF.Records]
- STLCExtendedRecords.RNil [在 PLF.Records]
- STLCExtendedRecords.rnil [在 PLF.Records]
- STLCExtendedRecords.RTCons [在 PLF.Records]
- STLCExtendedRecords.rtcons [在 PLF.Records]
- STLCExtendedRecords.RTnil [在 PLF.Records]
- STLCExtendedRecords.rtnil [在 PLF.Records]
- STLCExtendedRecords.ST_AppAbs [在 PLF.Records]
- STLCExtendedRecords.ST_App1 [在 PLF.Records]
- STLCExtendedRecords.ST_App2 [在 PLF.Records]
- STLCExtendedRecords.ST_ProjRcd [在 PLF.Records]
- STLCExtendedRecords.ST_Proj1 [在 PLF.Records]
- STLCExtendedRecords.ST_Rcd_Head [在 PLF.Records]
- STLCExtendedRecords.ST_Rcd_Tail [在 PLF.Records]
- STLCExtendedRecords.trnil [在 PLF.Records]
- STLCExtendedRecords.T_Abs [在 PLF.Records]
- STLCExtendedRecords.T_App [在 PLF.Records]
- STLCExtendedRecords.T_Proj [在 PLF.Records]
- STLCExtendedRecords.T_RCons [在 PLF.Records]
- STLCExtendedRecords.T_RNil [在 PLF.Records]
- STLCExtendedRecords.T_Var [在 PLF.Records]
- STLCExtendedRecords.var [在 PLF.Records]
- STLCExtendedRecords.v_abs [在 PLF.Records]
- STLCExtendedRecords.v_rcons [在 PLF.Records]
- STLCExtendedRecords.v_rnil [在 PLF.Records]
- STLCExtendedRecords.wfArrow [在 PLF.Records]
- STLCExtendedRecords.wfBase [在 PLF.Records]
- STLCExtendedRecords.wfRCons [在 PLF.Records]
- STLCExtendedRecords.wfRNil [在 PLF.Records]
- STLCExtended.abs [在 PLF.MoreStlc]
- STLCExtended.afi_abs [在 PLF.MoreStlc]
- STLCExtended.afi_app1 [在 PLF.MoreStlc]
- STLCExtended.afi_app2 [在 PLF.MoreStlc]
- STLCExtended.afi_case0 [在 PLF.MoreStlc]
- STLCExtended.afi_case1 [在 PLF.MoreStlc]
- STLCExtended.afi_case2 [在 PLF.MoreStlc]
- STLCExtended.afi_cons2 [在 PLF.MoreStlc]
- STLCExtended.afi_inl [在 PLF.MoreStlc]
- STLCExtended.afi_inr [在 PLF.MoreStlc]
- STLCExtended.afi_case1 [在 PLF.MoreStlc]
- STLCExtended.afi_case2 [在 PLF.MoreStlc]
- STLCExtended.afi_case3 [在 PLF.MoreStlc]
- STLCExtended.afi_mult1 [在 PLF.MoreStlc]
- STLCExtended.afi_mult2 [在 PLF.MoreStlc]
- STLCExtended.afi_pred [在 PLF.MoreStlc]
- STLCExtended.afi_succ [在 PLF.MoreStlc]
- STLCExtended.afi_test01 [在 PLF.MoreStlc]
- STLCExtended.afi_test02 [在 PLF.MoreStlc]
- STLCExtended.afi_test03 [在 PLF.MoreStlc]
- STLCExtended.afi_var [在 PLF.MoreStlc]
- STLCExtended.app [在 PLF.MoreStlc]
- STLCExtended.Arrow [在 PLF.MoreStlc]
- STLCExtended.const [在 PLF.MoreStlc]

## 索引

- STLCExtended.fst [在 PLF.MoreStlc]
- STLCExtended.List [在 PLF.MoreStlc]
- STLCExtended.mlt [在 PLF.MoreStlc]
- STLCExtended.Nat [在 PLF.MoreStlc]
- STLCExtended.pair [在 PLF.MoreStlc]
- STLCExtended.prd [在 PLF.MoreStlc]
- STLCExtended.Prod [在 PLF.MoreStlc]
- STLCExtended.scc [在 PLF.MoreStlc]
- STLCExtended.snd [在 PLF.MoreStlc]
- STLCExtended.ST_AppAbs [在 PLF.MoreStlc]
- STLCExtended.ST_App1 [在 PLF.MoreStlc]
- STLCExtended.ST_App2 [在 PLF.MoreStlc]
- STLCExtended.ST_Case [在 PLF.MoreStlc]
- STLCExtended.ST_CaseInl [在 PLF.MoreStlc]
- STLCExtended.ST_CaseInr [在 PLF.MoreStlc]
- STLCExtended.ST_Cons1 [在 PLF.MoreStlc]
- STLCExtended.ST_Cons2 [在 PLF.MoreStlc]
- STLCExtended.ST_Inl [在 PLF.MoreStlc]
- STLCExtended.ST_Inr [在 PLF.MoreStlc]
- STLCExtended.ST_LcaseCons [在 PLF.MoreStlc]
- STLCExtended.ST_LcaseNil [在 PLF.MoreStlc]
- STLCExtended.ST_Lcase1 [在 PLF.MoreStlc]
- STLCExtended.ST_Mulconsts [在 PLF.MoreStlc]
- STLCExtended.ST_Mult1 [在 PLF.MoreStlc]
- STLCExtended.ST_Mult2 [在 PLF.MoreStlc]
- STLCExtended.ST_Pred [在 PLF.MoreStlc]
- STLCExtended.ST_PredNat [在 PLF.MoreStlc]
- STLCExtended.ST_SuccNat [在 PLF.MoreStlc]
- STLCExtended.ST_Succ1 [在 PLF.MoreStlc]
- STLCExtended.ST_Test0Nonzero [在 PLF.MoreStlc]
- STLCExtended.ST_Test0Zero [在 PLF.MoreStlc]
- STLCExtended.ST_Test01 [在 PLF.MoreStlc]
- STLCExtended.Sum [在 PLF.MoreStlc]
- STLCExtended.tcase [在 PLF.MoreStlc]
- STLCExtended.tcons [在 PLF.MoreStlc]
- STLCExtended.test0 [在 PLF.MoreStlc]
- STLCExtended.tfix [在 PLF.MoreStlc]
- STLCExtended.tinl [在 PLF.MoreStlc]
- STLCExtended.tinr [在 PLF.MoreStlc]
- STLCExtended.tlcase [在 PLF.MoreStlc]
- STLCExtended.tllet [在 PLF.MoreStlc]
- STLCExtended.tnil [在 PLF.MoreStlc]
- STLCExtended.T_Abs [在 PLF.MoreStlc]
- STLCExtended.T_App [在 PLF.MoreStlc]
- STLCExtended.T_Case [在 PLF.MoreStlc]
- STLCExtended.T_Inl [在 PLF.MoreStlc]
- STLCExtended.T_Inr [在 PLF.MoreStlc]
- STLCExtended.T_Lcase [在 PLF.MoreStlc]
- STLCExtended.T_Mult [在 PLF.MoreStlc]
- STLCExtended.T_Nat [在 PLF.MoreStlc]
- STLCExtended.T_Nil [在 PLF.MoreStlc]
- STLCExtended.T_Pred [在 PLF.MoreStlc]
- STLCExtended.T_Succ [在 PLF.MoreStlc]
- STLCExtended.T_Test0 [在 PLF.MoreStlc]
- STLCExtended.T_Unit [在 PLF.MoreStlc]
- STLCExtended.T_Var [在 PLF.MoreStlc]
- STLCExtended.unit [在 PLF.MoreStlc]
- STLCExtended.Unit [在 PLF.MoreStlc]
- STLCExtended.var [在 PLF.MoreStlc]

## 索引

- STLCExtended.v_abs [在 PLF.MoreStlc]
- STLCExtended.v_inl [在 PLF.MoreStlc]
- STLCExtended.v_inr [在 PLF.MoreStlc]
- STLCExtended.v_Icons [在 PLF.MoreStlc]
- STLCExtended.v_inl [在 PLF.MoreStlc]
- STLCExtended.v_nat [在 PLF.MoreStlc]
- STLCExtended.v_pair [在 PLF.MoreStlc]
- STLCExtended.v_unit [在 PLF.MoreStlc]
- STLCProp.afi_abs [在 PLF.StlcProp]
- STLCProp.afi_app1 [在 PLF.StlcProp]
- STLCProp.afi_app2 [在 PLF.StlcProp]
- STLCProp.afi_test1 [在 PLF.StlcProp]
- STLCProp.afi_test2 [在 PLF.StlcProp]
- STLCProp.afi_test3 [在 PLF.StlcProp]
- STLCProp.afi_var [在 PLF.StlcProp]
- STLCRef.abs [在 PLF.References]
- STLCRef.afi_abs [在 PLF.References]
- STLCRef.afi_app1 [在 PLF.References]
- STLCRef.afi_app2 [在 PLF.References]
- STLCRef.afi_assign1 [在 PLF.References]
- STLCRef.afi_assign2 [在 PLF.References]
- STLCRef.afi_deref [在 PLF.References]
- STLCRef.ifi_0_1 [在 PLF.References]
- STLCRef.ifi_0_2 [在 PLF.References]
- STLCRef.ifi_0_3 [在 PLF.References]
- STLCRef.ifi_mult1 [在 PLF.References]
- STLCRef.ifi_mult2 [在 PLF.References]
- STLCRef.ifi_pred [在 PLF.References]
- STLCRef.ifi_succ [在 PLF.References]
- STLCRef.var [在 PLF.References]
- STLCRef.app [在 PLF.References]
- STLCRef.Arrow [在 PLF.References]
- STLCRef.assign [在 PLF.References]
- STLCRef.const [在 PLF.References]
- STLCRef.deref [在 PLF.References]
- STLCRef.extends_cons [在 PLF.References]
- STLCRef.extends_nil [在 PLF.References]
- STLCRef.loc [在 PLF.References]
- STLCRef.mit [在 PLF.References]
- STLCRef.nat [在 PLF.References]
- STLCRef.prd [在 PLF.References]
- STLCRef.ref [在 PLF.References]
- STLCRef.Ref [在 PLF.References]
- STLCRef.RefsAndNontermination.sc_one [在 PLF.References]
- STLCRef.RefsAndNontermination.sc_step [在 PLF.References]
- STLCRef.scc [在 PLF.References]
- STLCRef.ST_AppAbs [在 PLF.References]
- STLCRef.ST_App1 [在 PLF.References]
- STLCRef.ST_App2 [在 PLF.References]
- STLCRef.ST_Assign [在 PLF.References]
- STLCRef.ST_Assign1 [在 PLF.References]
- STLCRef.ST_Assign2 [在 PLF.References]
- STLCRef.ST_Deref [在 PLF.References]
- STLCRef.ST_DerefLoc [在 PLF.References]
- STLCRef.ST_If0 [在 PLF.References]
- STLCRef.ST_If0_Nonzero [在 PLF.References]
- STLCRef.ST_If0_Zero [在 PLF.References]
- STLCRef.ST_MultNats [在 PLF.References]
- STLCRef.ST_Mult1 [在 PLF.References]



- STLCRef.ST_Mult2 [在 PLF.References]
- STLCRef.ST_Pred [在 PLF.References]
- STLCRef.ST_PredNat [在 PLF.References]
- STLCRef.ST_Ref [在 PLF.References]
- STLCRef.ST_RefValue [在 PLF.References]
- STLCRef.ST_Succ [在 PLF.References]
- STLCRef.ST_SuccNat [在 PLF.References]
- STLCRef.test0 [在 PLF.References]
- STLCRef.T_Abs [在 PLF.References]
- STLCRef.T_App [在 PLF.References]
- STLCRef.T_Assign [在 PLF.References]
- STLCRef.T_Deref [在 PLF.References]
- STLCRef.T_If0 [在 PLF.References]
- STLCRef.T_Loc [在 PLF.References]
- STLCRef.T_Mult [在 PLF.References]
- STLCRef.T_Nat [在 PLF.References]
- STLCRef.T_Pred [在 PLF.References]
- STLCRef.T_Ref [在 PLF.References]
- STLCRef.T_Succ [在 PLF.References]
- STLCRef.T_Unit [在 PLF.References]
- STLCRef.T_Var [在 PLF.References]
- STLCRef.unit [在 PLF.References]
- STLCRef.Unit [在 PLF.References]
- STLCRef.var [在 PLF.References]
- STLCRef.v_abs [在 PLF.References]
- STLCRef.v_loc [在 PLF.References]
- STLCRef.v_nat [在 PLF.References]
- STLCRef.v_unit [在 PLF.References]
- STLC.abs [在 PLF.Stlc]
- STLC.app [在 PLF.Stlc]
- STLC.Arrow [在 PLF.Stlc]
- STLC.Bool [在 PLF.Stlc]
- STLC.fls [在 PLF.Stlc]
- STLC.ST_AppAbs [在 PLF.Stlc]
- STLC.ST_App1 [在 PLF.Stlc]
- STLC.ST_App2 [在 PLF.Stlc]
- STLC.ST_Test [在 PLF.Stlc]
- STLC.ST_TestFls [在 PLF.Stlc]
- STLC.ST_TestTru [在 PLF.Stlc]
- STLC.s_var1 [在 PLF.Stlc]
- STLC.test [在 PLF.Stlc]
- STLC.tru [在 PLF.Stlc]
- STLC.T_Abs [在 PLF.Stlc]
- STLC.T_App [在 PLF.Stlc]
- STLC.T_Fls [在 PLF.Stlc]
- STLC.T_Test [在 PLF.Stlc]
- STLC.T_Tru [在 PLF.Stlc]
- STLC.T_Var [在 PLF.Stlc]
- STLC.var [在 PLF.Stlc]
- STLC.v_abs [在 PLF.Stlc]
- STLC.v_fls [在 PLF.Stlc]
- STLC.v_tru [在 PLF.Stlc]
- STLC.v_unit [在 PLF.Stlc]
- ST_AppAbs [在 PLF.Sub]
- ST_AppAbs [在 PLF.RecordSub]
- ST_AppAbs [在 PLF.Norm]
- ST_App1 [在 PLF.Sub]
- ST_App1 [在 PLF.RecordSub]
- ST_App1 [在 PLF.Norm]
- ST_App2 [在 PLF.RecordSub]
- ST_App2 [在 PLF.Norm]
- ST_App2 [在 PLF.Sub]
- ST_Fst [在 PLF.Norm]
- ST_FstPair [在 PLF.Norm]
- ST_Iszero [在 PLF.Types]
- ST_IszeroScc [在 PLF.Types]
- ST_IszeroZero [在 PLF.Types]
- ST_Pair1 [在 PLF.Norm]
- ST_Pair2 [在 PLF.Norm]
- ST_PlusConstConst [在 PLF.Smallstep]
- ST_Plus1 [在 PLF.Smallstep]
- ST_Plus2 [在 PLF.Smallstep]
- ST_Pred [在 PLF.Types]
- ST_PredScc [在 PLF.Types]
- ST_PredZero [在 PLF.Types]
- ST_ProjRcd [在 PLF.RecordSub]
- ST_Proj1 [在 PLF.RecordSub]
- ST_Rcd_Head [在 PLF.RecordSub]
- ST_Rcd_Tail [在 PLF.RecordSub]
- ST_Scc [在 PLF.Types]
- ST_Snd [在 PLF.Norm]
- ST_SndPair [在 PLF.Norm]
- ST_Test [在 PLF.Sub]
- ST_Test [在 PLF.Norm]
- ST_Test [在 PLF.Types]
- ST_TestFalse [在 PLF.Sub]
- ST_TestFalse [在 PLF.Norm]
- ST_TestFls [在 PLF.Types]
- ST_TestTru [在 PLF.Types]
- ST_TestTrue [在 PLF.Sub]
- ST_TestTrue [在 PLF.Norm]
- S_Arrow [在 PLF.Sub]
- S_Arrow [在 PLF.RecordSub]
- S_RcdDepth [在 PLF.RecordSub]
- S_RcdPerm [在 PLF.RecordSub]
- S_RcdWidth [在 PLF.RecordSub]
- S_Refl [在 PLF.Sub]
- S_Refl [在 PLF.RecordSub]
- S_Top [在 PLF.RecordSub]
- S_Top [在 PLF.Sub]
- S_Trans [在 PLF.Sub]
- S_Trans [在 PLF.RecordSub]

## T

- Temp1.ST_PlusConstConst [在 PLF.Smallstep]
- Temp1.ST_Plus1 [在 PLF.Smallstep]
- Temp1.ST_Plus2 [在 PLF.Smallstep]
- Temp1.v_const [在 PLF.Smallstep]
- Temp1.v_funny [在 PLF.Smallstep]
- Temp2.ST_Funny [在 PLF.Smallstep]
- Temp2.ST_PlusConstConst [在 PLF.Smallstep]
- Temp2.ST_Plus1 [在 PLF.Smallstep]
- Temp2.ST_Plus2 [在 PLF.Smallstep]
- Temp2.v_const [在 PLF.Smallstep]
- Temp3.ST_PlusConstConst [在 PLF.Smallstep]
- Temp3.ST_Plus1 [在 PLF.Smallstep]
- Temp3.v_const [在 PLF.Smallstep]

## 索引

- Temp4.fls [在 PLF.Smallstep]
- Temp4.ST_if [在 PLF.Smallstep]
- Temp4.ST_ifFalse [在 PLF.Smallstep]
- Temp4.ST_ifTrue [在 PLF.Smallstep]
- Temp4.Temp5_ST_if [在 PLF.Smallstep]
- Temp4.Temp5_ST_ifFalse [在 PLF.Smallstep]
- Temp4.Temp5_ST_ifTrue [在 PLF.Smallstep]
- Temp4.test [在 PLF.Smallstep]
- Temp4.tru [在 PLF.Smallstep]
- Temp4.v_fls [在 PLF.Smallstep]
- Temp4.v_tru [在 PLF.Smallstep]
- test [在 PLF.Sub]
- test [在 PLF.Types]
- test [在 PLF.Norm]
- Top [在 PLF.RecordSub]
- Top [在 PLF.Sub]
- tru [在 PLF.Types]
- tru [在 PLF.Norm]
- tru [在 PLF.Sub]
- T_Abs [在 PLF.Sub]
- T_Abs [在 PLF.Norm]
- T_Abs [在 PLF.RecordSub]
- T_App [在 PLF.Sub]
- T_App [在 PLF.RecordSub]
- T_App [在 PLF.Norm]
- T_False [在 PLF.Norm]
- T_False [在 PLF.Sub]
- T_Fls [在 PLF.Types]
- T_Fst [在 PLF.Norm]
- T_Iszero [在 PLF.Types]
- T_Pair [在 PLF.Norm]
- T_Pred [在 PLF.Types]
- T_Proj [在 PLF.RecordSub]
- T_RCons [在 PLF.RecordSub]
- T_RNil [在 PLF.RecordSub]
- T_Scc [在 PLF.Types]
- T_Snd [在 PLF.Norm]
- T_Sub [在 PLF.Sub]
- T_Sub [在 PLF.RecordSub]
- T_Test [在 PLF.Types]
- T_Test [在 PLF.Norm]
- T_Test [在 PLF.Sub]
- T_Tru [在 PLF.Types]
- T_True [在 PLF.Norm]
- T_True [在 PLF.Sub]
- T_Unit [在 PLF.Sub]
- T_Var [在 PLF.RecordSub]
- T_Var [在 PLF.Sub]
- T_Var [在 PLF.Norm]
- T_Zero [在 PLF.Types]

## U

- unit [在 PLF.Sub]
- Unit [在 PLF.Sub]

## V

- var [在 PLF.Sub]
- var [在 PLF.RecordSub]
- var [在 PLF.Norm]
- VNUId [在 PLF.Equiv]
- VNUMinus [在 PLF.Equiv]
- VNUMult [在 PLF.Equiv]
- VNUMum [在 PLF.Equiv]
- VNUPlus [在 PLF.Equiv]
- v_abs [在 PLF.RecordSub]
- v_abs [在 PLF.Sub]
- v_abs [在 PLF.Norm]
- V_cons [在 PLF.Norm]
- v_const [在 PLF.Smallstep]
- v_false [在 PLF.Sub]
- v_fls [在 PLF.Norm]
- V_nil [在 PLF.Norm]
- v_pair [在 PLF.Norm]
- v_rcons [在 PLF.RecordSub]
- v_rnil [在 PLF.RecordSub]
- v_tru [在 PLF.Norm]
- v_true [在 PLF.Sub]
- v_unit [在 PLF.Sub]

## W

- wfArrow [在 PLF.RecordSub]
- wfBase [在 PLF.RecordSub]
- wRCons [在 PLF.RecordSub]
- wRNil [在 PLF.RecordSub]
- wfTop [在 PLF.RecordSub]

## Z

- zero [在 PLF.Types]

## Lemma 索引

## A

- abs_arrow [在 PLF.Sub]
- abs_arrow [在 PLF.RecordSub]
- aequiv_example [在 PLF.Equiv]
- aeval_weakening [在 PLF.Equiv]
- always_loop_hoare [在 PLF.Hoare]
- assign_aequiv [在 PLF.Equiv]
- assign_removes [在 PLF.PE]

## B

- bassn_eval_false [在 PLF.HoareAsLogic]
- bequiv_example [在 PLF.Equiv]
- bexp_eval_false [在 PLF.Hoare]
- bexp_eval_true [在 PLF.Hoare]
- bool_canonical [在 PLF.Types]

## C

- canonical_forms_of_arrow_types [在 PLF.RecordSub]
- canonical_forms_of_arrow_types [在 PLF.Sub]
- canonical_forms_of_Bool [在 PLF.Sub]
- CAss_congruence [在 PLF.Equiv]
- ceval_extensionality [在 PLF.PE]
- CIf_congruence [在 PLF.Equiv]
- Cimp.par_body_n [在 PLF.Smallstep]
- Cimp.par_body_n _Sn [在 PLF.Smallstep]
- Cimp.par_loop_any_X [在 PLF.Smallstep]
- cmin_minimal [在 PLF.Equiv]
- compiler_is_correct [在 PLF.Smallstep]
- congruence_demo_1 [在 PLF.UseAuto]
- congruence_demo_2 [在 PLF.UseAuto]
- congruence_demo_3 [在 PLF.UseAuto]
- congruence_demo_4 [在 PLF.UseAuto]
- context_invariance [在 PLF.Sub]
- context_invariance [在 PLF.Norm]
- context_invariance [在 PLF.RecordSub]
- CSeq_congruence [在 PLF.Equiv]
- CWhile_congruence [在 PLF.Equiv]
- c3__c4_different [在 PLF.Equiv]

## D

- dec_while_correct [在 PLF.Hoare2]
- demo_auto_absurd_1 [在 PLF.UseAuto]
- demo_auto_absurd_2 [在 PLF.UseAuto]
- demo_clears_all_and_clears_but [在 PLF.LibTactics]
- demo_false [在 PLF.UseAuto]
- demo_false [在 PLF.UseTactics]
- demo_false_arg [在 PLF.UseTactics]
- demo_hint_unfold_context_1 [在 PLF.UseAuto]
- demo_hint_unfold_context_2 [在 PLF.UseAuto]
- demo_hint_unfold_goal_1 [在 PLF.UseAuto]
- demo_hint_unfold_goal_2 [在 PLF.UseAuto]
- demo_tryfalse [在 PLF.UseTactics]
- DeterministicImp.eval_deterministic [在 PLF.UseAuto]
- DeterministicImp.eval_deterministic' [在 PLF.UseAuto]
- DeterministicImp.eval_deterministic'' [在 PLF.UseAuto]
- DeterministicImp.eval_deterministic''' [在 PLF.UseAuto]
- DeterministicImp.eval_deterministic'' [在 PLF.UseAuto]
- DeterministicImp.eval_deterministic''' [在 PLF.UseAuto]
- dfib_correct [在 PLF.Hoare2]
- div_mod_dec_correct [在 PLF.Hoare2]
- dpow2_down_correct [在 PLF.Hoare2]
- duplicate_subst [在 PLF.Norm]
- dup_lemma [在 PLF.LibTactics]

## E

- EqualityExamples.demo_applys_eq_1 [在 PLF.UseTactics]
- EqualityExamples.demo_applys_eq_2 [在 PLF.UseTactics]
- EqualityExamples.demo_applys_eq_3 [在 PLF.UseTactics]
- EqualityExamples.demo_fequals [在 PLF.UseTactics]
- EqualityExamples.demo_substs [在 PLF.UseTactics]
- EqualityExamples.mult_0_plus [在 PLF.UseTactics]
- EqualityExamples.mult_0_plus' [在 PLF.UseTactics]
- EqualityExamples.mult_0_plus'' [在 PLF.UseTactics]
- EqualityExamples.mult_0_plus''' [在 PLF.UseTactics]
- equality_by_auto [在 PLF.UseAuto]
- equals_0 [在 PLF.LibTactics]
- equals_1 [在 PLF.LibTactics]
- equals_2 [在 PLF.LibTactics]
- equals_3 [在 PLF.LibTactics]
- equals_4 [在 PLF.LibTactics]
- equals_5 [在 PLF.LibTactics]
- equals_6 [在 PLF.LibTactics]
- evalF_eval [在 PLF.Smallstep]
- eval_assign [在 PLF.PE]
- eval_multistep [在 PLF.Smallstep]
- ExamplesInstantiations.substitution_preserves_typing [在 PLF.UseTactics]
- ExamplesLets.demo_lets_underscore [在 PLF.UseTactics]
- ExamplesLets.demo_lets_1 [在 PLF.UseTactics]
- ExamplesLets.demo_lets_2 [在 PLF.UseTactics]
- ExamplesLets.demo_lets_3 [在 PLF.UseTactics]
- ExamplesLets.demo_lets_4 [在 PLF.UseTactics]
- ExamplesLets.demo_lets_5 [在 PLF.UseTactics]

## F

- False_and_P_imp [在 PLF.HoareAsLogic]
- fib_eqn [在 PLF.Hoare2]
- find_parity_correct [在 PLF.Hoare2]
- find_parity_correct' [在 PLF.Hoare2]
- fold_constants_aexp_sound [在 PLF.Equiv]
- fold_constants_bexp_sound [在 PLF.Equiv]
- fold_constants_com_sound [在 PLF.Equiv]
- free_in_context [在 PLF.RecordSub]
- free_in_context [在 PLF.Norm]
- free_in_context [在 PLF.Sub]




## G

- GenExample.substitution_preserves_typing [in PLF.UseTactics]

## H

- has_type _wf [in PLF.RecordSub]
- Himp.hoare_hoav [in PLF.Hoare]
- Himp.ptwice_cequiv_pcopy [in PLF.Equiv]
- Himp.pXY_cequiv_pYX [in PLF.Equiv]
- Himp.p1_may_diverge [in PLF.Equiv]
- Himp.p1_p2_equiv [in PLF.Equiv]
- Himp.p2_may_diverge [in PLF.Equiv]
- Himp.p3_p4_inequiv [in PLF.Equiv]
- Himp.p5_p6_equiv [in PLF.Equiv]
- Himp2.hoare_hoav_weakest [in PLF.Hoare2]
- HoareAssertAssume.assert_assume_diff [in PLF.Hoare]
- HoareAssertAssume.assert_implies_assume [in PLF.Hoare]
- HoareAssertAssume.hoare_asgn [in PLF.Hoare]
- HoareAssertAssume.hoare_consequence_post [in PLF.Hoare]
- HoareAssertAssume.hoare_consequence_pre [in PLF.Hoare]
- HoareAssertAssume.hoare_if [in PLF.Hoare]
- HoareAssertAssume.hoare_seq [in PLF.Hoare]
- HoareAssertAssume.hoare_skip [in PLF.Hoare]
- HoareAssertAssume.hoare_while [in PLF.Hoare]
- hoare_asgn [in PLF.Hoare]
- hoare_asgn_fwd [in PLF.Hoare]
- hoare_asgn_fwd_exists [in PLF.Hoare]
- hoare_asgn_weakest [in PLF.Hoare2]
- hoare_consequence [in PLF.Hoare]
- hoare_consequence_post [in PLF.Hoare]
- hoare_consequence_pre [in PLF.Hoare]
- hoare_if [in PLF.Hoare]
- hoare_post_true [in PLF.Hoare]
- hoare_pre_false [in PLF.Hoare]
- hoare_proof_complete [in PLF.HoareAsLogic]
- hoare_proof_sound [in PLF.HoareAsLogic]
- hoare_seq [in PLF.Hoare]
- hoare_skip [in PLF.Hoare]
- hoare_while [in PLF.Hoare]
- H_Consequence_post [in PLF.HoareAsLogic]
- H_Consequence_pre [in PLF.HoareAsLogic]
- H_Post_True_deriv [in PLF.HoareAsLogic]
- H_Pre_False_deriv [in PLF.HoareAsLogic]

## I

- identity_assignment [in PLF.Equiv]
- iff_intro_swap [in PLF.LibTactics]
- iff_trans [in PLF.Equiv]
- lift_hoare_if1_good [in PLF.Hoare]
- if_minus_correct [in PLF.Hoare2]
- if_minus_plus [in PLF.Hoare]
- if_minus_plus_correct [in PLF.Hoare2]
- inbP [in PLF.PE]
- induct_height_max2 [in PLF.LibTactics]
- inequiv_exercise [in PLF.Equiv]
- instantiation_domains_match [in PLF.Norm]
- instantiation_drop [in PLF.Norm]
- instantiation_env_closed [in PLF.Norm]
- instantiation_R [in PLF.Norm]
- IntroExamples.ceval_deterministic [in PLF.UseTactics]
- IntroExamples.ceval_deterministic' [in PLF.UseTactics]
- IntroExamples.dist_exists_or [in PLF.UseTactics]
- IntroExamples.exists_impl [in PLF.UseTactics]
- InvertsExamples.ceval_deterministic [in PLF.UseTactics]
- InvertsExamples.ceval_deterministic' [in PLF.UseTactics]
- InvertsExamples.skip_left [in PLF.UseTactics]
- InvertsExamples.skip_left' [in PLF.UseTactics]
- is_wp_example [in PLF.Hoare2]

## L

- lookup_field_in_value [in PLF.RecordSub]
- Loop_ceval_count_complete [in PLF.PE]
- Loop_ceval_count_sound [in PLF.PE]
- Loop_pe_ceval_count_le [in PLF.PE]
- Loop_pe_compare_nil_lookup [in PLF.PE]
- Loop_pe_compare_nil_update [in PLF.PE]
- Loop_pe_com_complete [in PLF.PE]
- Loop_pe_com_correct [in PLF.PE]
- Loop_pe_com_sound [in PLF.PE]
- loop_unrolling [in PLF.Equiv]
- ltac_database_provide [in PLF.LibTactics]
- ltac_something_eq [in PLF.LibTactics]
- ltac_something_hide [in PLF.LibTactics]
- ltac_something_show [in PLF.LibTactics]
- l1 [in PLF.Hoare2]
- l2 [in PLF.Hoare2]
- l3 [in PLF.Hoare2]
- l3' [in PLF.Hoare2]
- l4 [in PLF.Hoare2]

## M

- msubst_abs [in PLF.Norm]
- msubst_app [in PLF.Norm]
- msubst_closed [in PLF.Norm]
- msubst_preserves_typing [in PLF.Norm]
- msubst_R [in PLF.Norm]
- msubst_var [in PLF.Norm]
- multistep_App2 [in PLF.Norm]
- multistep_congr_1 [in PLF.Smallstep]
- multistep_congr_2 [in PLF.Smallstep]
- multistep_preserves_R [in PLF.Norm]
- multistep_preserves_R' [in PLF.Norm]
- multistep_eval [in PLF.Smallstep]
- multi_R [in PLF.Smallstep]
- multi_trans [in PLF.Smallstep]
- mupdate_drop [in PLF.Norm]
- mupdate_lookup [in PLF.Norm]

## N

- NaryExamples.demo_branch [in PLF.UseTactics]
- NaryExamples.demo_splits [in PLF.UseTactics]
- nat_canonical [in PLF.Types]
- nat_le_refl [in PLF.UseAuto]
- negation_study_1 [in PLF.UseAuto]
- negation_study_2 [in PLF.UseAuto]
- nf_is_value [in PLF.Smallstep]
- nf_same_as_value [in PLF.Smallstep]
- normalization [in PLF.Norm]
- normalize_ex [in PLF.Smallstep]
- normalize_ex' [in PLF.Smallstep]
- normal_forms_unique [in PLF.Smallstep]

## O

- omega_demo_1 [in PLF.UseAuto]
- omega_demo_2 [in PLF.UseAuto]
- omega_demo_3 [in PLF.UseAuto]
- omega_demo_4 [in PLF.UseAuto]
- order_matters_1 [in PLF.UseAuto]
- order_matters_2 [in PLF.UseAuto]

## P

- parity_correct [in PLF.Hoare2]
- parity_dec_correct [in PLF.Hoare2]
- parity_ge_2 [in PLF.Hoare2]
- parity_lt_2 [in PLF.Hoare2]
- pe_add_correct [in PLF.PE]
- pe_aexp_correct [in PLF.PE]
- pe_aexp_correct_weak [in PLF.PE]
- pe_bexp_correct [in PLF.PE]
- pe_block_correct [in PLF.PE]
- pe_compare_correct [in PLF.PE]
- pe_compare_removes [in PLF.PE]
- pe_compare_update [in PLF.PE]
- pe_com_complete [in PLF.PE]
- pe_com_correct [in PLF.PE]
- pe_com_sound [in PLF.PE]
- pe_consistent_update [in PLF.PE]
- pe_disagree_domain [in PLF.PE]
- pe_domain [in PLF.PE]
- pe_program_correct [in PLF.PE]
- pe_removes_correct [in PLF.PE]
- pe_remove_correct [in PLF.PE]
- pe_unique_correct [in PLF.PE]
- pe_update_consistent [in PLF.PE]
- pe_update_correct [in PLF.PE]
- pe_update_update_add [in PLF.PE]
- pe_update_update_remove [in PLF.PE]
- pow2_le_1 [in PLF.Hoare2]
- pow2_plus_1 [in PLF.Hoare2]
- preservation [in PLF.Norm]
- preservation [in PLF.Types]
- preservation [in PLF.RecordSub]
- preservation [in PLF.Sub]
- PreservationProgressReferences.nth_eq_last' [in PLF.UseAuto]
- PreservationProgressReferences.preservation' [in PLF.UseAuto]
- PreservationProgressReferences.preservation' [in PLF.UseAuto]
- PreservationProgressReferences.preservation_ref [in PLF.UseAuto]
- PreservationProgressReferences.progress [in PLF.UseAuto]
- PreservationProgressStlc.preservation [in PLF.UseAuto]
- PreservationProgressStlc.preservation' [in PLF.UseAuto]
- PreservationProgressStlc.progress [in PLF.UseAuto]
- PreservationProgressStlc.progress' [in PLF.UseAuto]
- preservation' [in PLF.Types]
- progress [in PLF.Types]
- progress [in PLF.RecordSub]
- progress [in PLF.Sub]

## R

- rcd_types_match [in PLF.RecordSub]
- reduce_to_zero_correct' [in PLF.Hoare2]
- refl_aeqiv [in PLF.Equiv]
- refl_beqiv [in PLF.Equiv]
- refl_ceqiv [in PLF.Equiv]
- RepeatExercise.ex1_repeat_works [in PLF.Hoare]
- RingDemo.ring_demo [in PLF.UseAuto]
- R_halts [in PLF.Norm]
- R_typable_empty [in PLF.Norm]

## S

- search_depth_0 [in PLF.UseAuto]
- search_depth_1 [in PLF.UseAuto]
- search_depth_3 [in PLF.UseAuto]
- search_depth_4 [in PLF.UseAuto]
- search_depth_5 [in PLF.UseAuto]
- Semantics.multistep_eval_ind [in PLF.UseAuto]
- Semantics.multistep__eval' [in PLF.UseAuto]
- Semantics.multistep_eval' [in PLF.UseAuto]
- Semantics.multistep_eval' [in PLF.UseAuto]
- seq_assoc [in PLF.Equiv]
- silly1 [in PLF.Hoare]
- silly2 [in PLF.Hoare]
- silly2_assumption [in PLF.Hoare]
- silly2_fixed [in PLF.Hoare]
- SimpleArith2.step_deterministic [in PLF.Smallstep]
- SimpleArith3.step_deterministic_alt [in PLF.Smallstep]
- SkipExample.ceval_deterministic [in PLF.UseTactics]
- SkipExample.demo_admits [in PLF.UseTactics]
- SkipExample.mult_plus_0 [in PLF.UseTactics]
- skip_left [in PLF.Equiv]
- skip_right [in PLF.Equiv]
- slow_assignment_dec_correct [in PLF.Hoare2]
- solved_by_jauto [in PLF.UseAuto]
- solving_by_apply [in PLF.UseAuto]
- solving_by_eapply [in PLF.UseAuto]
- solving_by_reflexivity [in PLF.UseAuto]
- solving_conj_goal [in PLF.UseAuto]
- solving_conj_hyp [in PLF.UseAuto]
- solving_conj_hyp' [in PLF.UseAuto]
- solving_conj_hyp_forall [in PLF.UseAuto]
- solving_conj_more [in PLF.UseAuto]
- solving_disj_goal [in PLF.UseAuto]
- solving_disj_hyp [in PLF.UseAuto]
- solving_exists_goal [in PLF.UseAuto]
- solving_exists_hyp [in PLF.UseAuto]
- solving_tauto [in PLF.UseAuto]
- SortExamples.ceval_deterministic [in PLF.UseTactics]
- soundness [in PLF.Types]
- sqrt_correct [in PLF.Hoare2]
- square_dec_correct [in PLF.Hoare2]
- square_dec_correct [in PLF.Hoare2]
- square_simpler_dec_correct [in PLF.Hoare2]
- stack_step_deterministic [in PLF.Smallstep]
- StackFunction.complete_stepf [in PLF.Typechecking]
- StepFunction.sound_stepf [in PLF.Typechecking]
- step_deterministic [in PLF.Norm]
- step_deterministic [in PLF.Types]
- step_deterministic [in PLF.Smallstep]
- step_normalizing [in PLF.Smallstep]
- step_preserves_halting [in PLF.Norm]
- step_preserves_R [in PLF.Norm]
- step_preserves_record_tm [in PLF.RecordSub]
- step_preserves_R' [in PLF.Norm]
- step_eval [in PLF.Smallstep]
- STLCChecker.type_checking_complete [in PLF.Typechecking]
- STLCChecker.type_checking_sound [in PLF.Typechecking]
- STLCExtendedRecords.context_invariance [in PLF.Records]
- STLCExtendedRecords.free_in_context [in PLF.Records]
- STLCExtendedRecords.has_type_wf [in PLF.Records]
- STLCExtendedRecords.lookup_field_in_value [in PLF.Records]
- STLCExtendedRecords.preservation [in PLF.Records]
- STLCExtendedRecords.progress [in PLF.Records]
- STLCExtendedRecords.step_preserves_record_tm [in PLF.Records]
- STLCExtendedRecords.substitution_preserves_typing [in PLF.Records]
- STLCExtendedRecords.typing_example_2 [in PLF.Records]





- STLCExtendedRecords.wf_rcd_lookup [in PLF.Records]
- STLCExtended.context_invariance [in PLF.MoreStlc]
- STLCExtended.free_in_context [in PLF.MoreStlc]
- STLCExtended.preservation [in PLF.MoreStlc]
- STLCExtended.progress [in PLF.MoreStlc]
- STLCExtended.substitution_preserves_typing [in PLF.MoreStlc]
- STLCProp.canonical_forms_bool [in PLF.StlcProp]
- STLCProp.canonical_forms_fun [in PLF.StlcProp]
- STLCProp.context_invariance [in PLF.StlcProp]
- STLCProp.free_in_context [in PLF.StlcProp]
- STLCProp.preservation [in PLF.StlcProp]
- STLCProp.progress [in PLF.StlcProp]
- STLCProp.progress' [in PLF.StlcProp]
- STLCProp.soundness [in PLF.StlcProp]
- STLCProp.substitution_preserves_typing [in PLF.StlcProp]
- STLCProp.typable_empty_closed [in PLF.StlcProp]
- STLCProp.unique_types [in PLF.StlcProp]
- STLCRef.assign_pres_store_typing [in PLF.References]
- STLCRef.context_invariance [in PLF.References]
- STLCRef.extends_app [in PLF.References]
- STLCRef.extends_lookup [in PLF.References]
- STLCRef.extends_refl [in PLF.References]
- STLCRef.free_in_context [in PLF.References]
- STLCRef.length_extends [in PLF.References]
- STLCRef.length_replace [in PLF.References]
- STLCRef.lookup_replace_eq [in PLF.References]
- STLCRef.lookup_replace_neq [in PLF.References]
- STLCRef.nth_eq_last [in PLF.References]
- STLCRef.preservation [in PLF.References]
- STLCRef.preservation_wrong1 [in PLF.References]
- STLCRef.preservation_wrong2 [in PLF.References]
- STLCRef.progress [in PLF.References]
- STLCRef.RefsAndNontermination.factorial_type [in PLF.References]
- STLCRef.RefsAndNontermination.loop_fun_step_self [in PLF.References]
- STLCRef.RefsAndNontermination.loop_steps_to_loop_fun [in PLF.References]
- STLCRef.RefsAndNontermination.loop_typable [in PLF.References]
- STLCRef.replace_nil [in PLF.References]
- STLCRef.store_weakening [in PLF.References]
- STLCRef.store_well_typed_app [in PLF.References]
- STLCRef.substitution_preserves_typing [in PLF.References]
- STLCTypes.eqb_ty_refl [in PLF.Typechecking]
- STLCTypes.eqb_ty_eq [in PLF.Typechecking]
- STLC.step_example1 [in PLF.Stlc]
- STLC.step_example1' [in PLF.Stlc]
- STLC.step_example2 [in PLF.Stlc]
- STLC.step_example2' [in PLF.Stlc]
- STLC.step_example3 [in PLF.Stlc]
- STLC.step_example3' [in PLF.Stlc]
- STLC.step_example4 [in PLF.Stlc]
- STLC.step_example4' [in PLF.Stlc]
- STLC.step_example5 [in PLF.Stlc]
- STLC.step_example5_with_normalize [in PLF.Stlc]
- STLC.subst_correct [in PLF.Stlc]
- strong_progress [in PLF.Smallstep]
- substitution_preserves_typing [in PLF.Norm]
- substitution_preserves_typing [in PLF.Sub]
- substitution_preserves_typing [in PLF.RecordSub]
- subst_closed [in PLF.Norm]
- subst_inequiv [in PLF.Equiv]
- subst_msubst [in PLF.Norm]
- subst_not_afi [in PLF.Norm]
- subtract_slowly_dec_correct [in PLF.Hoare2]
- subtype_wf [in PLF.RecordSub]
- SubtypingInversion.abs_arrow [in PLF.UseAuto]
- SubtypingInversion.abs_arrow' [in PLF.UseAuto]
- sub_inversion_arrow [in PLF.Sub]
- sub_inversion_arrow [in PLF.RecordSub]
- sub_inversion_Bool [in PLF.Sub]
- swap_correct [in PLF.Hoare2]
- swap_exercise [in PLF.Hoare]
- swap_if_branches [in PLF.Equiv]
- swap_noninterfering_assignments [in PLF.Equiv]
- swap_subst [in PLF.Norm]
- sym_aeqiv [in PLF.Equiv]
- sym_beqiv [in PLF.Equiv]
- sym_cequiv [in PLF.Equiv]

## T

- Temp1.value_not_same_as_normal_form [in PLF.Smallstep]
- Temp2.value_not_same_as_normal_form [in PLF.Smallstep]
- Temp3.value_not_same_as_normal_form [in PLF.Smallstep]
- Temp4.step_deterministic [in PLF.Smallstep]
- Temp4.strong_progress [in PLF.Smallstep]
- TEST_false [in PLF.Equiv]
- test_multistep_1 [in PLF.Smallstep]
- test_multistep_1' [in PLF.Smallstep]
- test_multistep_2 [in PLF.Smallstep]
- test_multistep_3 [in PLF.Smallstep]
- test_multistep_4 [in PLF.Smallstep]
- TEST_true [in PLF.Equiv]
- TEST_true_simple [in PLF.Equiv]
- transitivity_bad_hint_1 [in PLF.UseAuto]
- transitivity_workaround_1 [in PLF.UseAuto]
- transitivity_workaround_2 [in PLF.UseAuto]
- trans_aeqiv [in PLF.Equiv]
- trans_beqiv [in PLF.Equiv]
- trans_cequiv [in PLF.Equiv]
- two_loops_correct [in PLF.Hoare2]
- typeable_empty_closed [in PLF.Norm]
- TypecheckerExtensions.eqb_ty_refl [in PLF.Typechecking]
- TypecheckerExtensions.eqb_ty_eq [in PLF.Typechecking]
- TypecheckerExtensions.type_checking_complete [in PLF.Typechecking]
- TypecheckerExtensions.type_checking_sound [in PLF.Typechecking]
- typing_inversion_abs [in PLF.RecordSub]
- typing_inversion_abs [in PLF.Sub]
- typing_inversion_app [in PLF.Sub]
- typing_inversion_app [in PLF.RecordSub]
- typing_inversion_false [in PLF.Sub]
- typing_inversion_if [in PLF.Sub]
- typing_inversion_proj [in PLF.RecordSub]
- typing_inversion_rcons [in PLF.RecordSub]
- typing_inversion_true [in PLF.Sub]
- typing_inversion_unit [in PLF.Sub]
- typing_inversion_var [in PLF.Sub]
- typing_inversion_var [in PLF.RecordSub]

## U

- UnfoldsExample.bexp_eval_true [in PLF.UseTactics]

## V

- vacuous_substitution [in PLF.Norm]
- value_halts [in PLF.Norm]
- value_is_nf [in PLF.Types]
- value_is_nf [in PLF.Smallstep]
- value_normal [in PLF.Norm]
- verification_correct [in PLF.Hoare2]
- verification_correct_dec [in PLF.Hoare2]

## W

- wf_rcd_lookup [in PLF.RecordSub]
- WHILE_false [in PLF.Equiv]
- WHILE_true [in PLF.Equiv]
- WHILE_true_nonterm [in PLF.Equiv]
- working_of_auto_1 [in PLF.UseAuto]
- working_of_auto_2 [in PLF.UseAuto]
- wp_is_precondition [in PLF.HoareAsLogic]
- wp_is_weakest [in PLF.HoareAsLogic]

## Z

- zprop_preserving [in PLF.Equiv]

## 公理索引

### E

- EqualityExamples.big_expression_using [in PLF.UseTactics]
- ExamplesLets.typing_inversion_var [in PLF.UseTactics]

### G

- gt_not_le [in PLF.UseAuto]

### I

- inj_pair2 [in PLF.LibTactics]

### L

- le_gt_false [in PLF.UseAuto]
- le_not_gt [in PLF.UseAuto]

### P

- P [in PLF.UseAuto]

### S

- subtype [in PLF.UseAuto]
- subtype_refl [in PLF.UseAuto]
- subtype_trans [in PLF.UseAuto]

### T

- typ [in PLF.UseAuto]

## 归纳索引

### A

- appears_free_in [in PLF.Sub]
- appears_free_in [in PLF.RecordSub]
- appears_free_in [in PLF.Norm]
- astep [in PLF.Smallstep]
- aval [in PLF.Smallstep]

### B

- block [in PLF.PE]
- Boxer [in PLF.LibTactics]
- bstep [in PLF.Smallstep]
- bvalue [in PLF.Types]

### C

- Climp.com [in PLF.Smallstep]
- Climp.cstep [in PLF.Smallstep]
- Combined.step [in PLF.Smallstep]
- Combined.trm [in PLF.Smallstep]
- Combined.value [in PLF.Smallstep]
- cstep [in PLF.Smallstep]

### D

- dcom [in PLF.Hoare2]
- decorated [in PLF.Hoare2]

### E

- ev [in PLF.Hoare2]
- eval [in PLF.Smallstep]

### H

- has_type [in PLF.Sub]
- has_type [in PLF.Types]
- has_type [in PLF.RecordSub]
- has_type [in PLF.Norm]
- Himp.ceval [in PLF.Equiv]
- Himp.ceval [in PLF.Hoare]
- Himp.com [in PLF.Equiv]
- Himp.com [in PLF.Hoare]
- HoareAssert.Assume.ceval [in PLF.Hoare]
- HoareAssert.Assume.com [in PLF.Hoare]
- HoareAssert.Assume.result [in PLF.Hoare]
- hoare_proof [in PLF.HoareAsLogic]

### I

- If_ceval [in PLF.Hoare]
- If1_com [in PLF.Hoare]
- instantiation [in PLF.Norm]

### L

- Loop_ceval_count [in PLF.PE]
- Loop_pe_ceval_count [in PLF.PE]
- Loop_pe_com [in PLF.PE]
- Ltac_database_token [in PLF.LibTactics]
- ltac_goal_to_discard [in PLF.LibTactics]
- ltac_Mark [in PLF.LibTactics]
- ltac_No_arg [in PLF.LibTactics]
- ltac_Wild [in PLF.LibTactics]
- ltac_Wilds [in PLF.LibTactics]

### M

- multi [in PLF.Smallstep]

### N

- nvalue [in PLF.Types]

### P

- parity_label [in PLF.PE]
- peval [in PLF.PE]
- pe_ceval [in PLF.PE]
- pe_com [in PLF.PE]
- pe_peval [in PLF.PE]

### R

- record_im [in PLF.RecordSub]
- record_ty [in PLF.RecordSub]
- RepeatExercise.ceval [in PLF.Hoare]

### S

- SimpleArith1.step [in PLF.Smallstep]
- stack_step [in PLF.Smallstep]
- step [in PLF.Norm]
- step [in PLF.Sub]
- step [in PLF.RecordSub]
- step [in PLF.Types]
- step [in PLF.Smallstep]
- STLCArith.tm [in PLF.StlcProp]
- STLCArith.ty [in PLF.StlcProp]
- STLCExtendedRecords.appears_free_in [in PLF.Records]
- STLCExtendedRecords.FirstTry_ty [in PLF.Records]
- STLCExtendedRecords.has_type [in PLF.Records]
- STLCExtendedRecords.record_tm [in PLF.Records]
- STLCExtendedRecords.record_ty [in PLF.Records]
- STLCExtendedRecords.step [in PLF.Records]
- STLCExtendedRecords.tm [in PLF.Records]
- STLCExtendedRecords.ty [in PLF.Records]
- STLCExtendedRecords.value [in PLF.Records]
- STLCExtendedRecords.well_formed_ty [in PLF.Records]
- STLCExtended.appears_free_in [in PLF.MoreStlc]
- STLCExtended.has_type [in PLF.MoreStlc]
- STLCExtended.step [in PLF.MoreStlc]
- STLCExtended.tm [in PLF.MoreStlc]
- STLCExtended.ty [in PLF.MoreStlc]
- STLCExtended.value [in PLF.MoreStlc]
- STLCProp.appears_free_in [in PLF.StlcProp]
- STLCRef.appears_free_in [in PLF.References]
- STLCRef.extends [in PLF.References]
- STLCRef.has_type [in PLF.References]
- STLCRef.RefsAndNontermination.step_closure [in PLF.References]
- STLCRef.step [in PLF.References]
- STLCRef.tm [in PLF.References]
- STLCRef.ty [in PLF.References]
- STLCRef.value [in PLF.References]
- STLC.has_type [in PLF.Stlc]
- STLC.step [in PLF.Stlc]
- STLC.substi [in PLF.Stlc]
- STLC.tm [in PLF.Stlc]
- STLC.ty [in PLF.Stlc]
- STLC.value [in PLF.Stlc]
- subtype [in PLF.Sub]
- subtype [in PLF.RecordSub]

### T

- Temp1.step [in PLF.Smallstep]
- Temp1.value [in PLF.Smallstep]
- Temp2.step [in PLF.Smallstep]
- Temp2.value [in PLF.Smallstep]





- Temp3.step [in PLF.Smallstep]
- Temp3.value [in PLF.Smallstep]
- Temp4.step [in PLF.Smallstep]
- Temp4.Tempb5.step [in PLF.Smallstep]
- Temp4.tm [in PLF.Smallstep]
- Temp4.value [in PLF.Smallstep]
- Temp4.value [in PLF.Smallstep]
- tm [in PLF.Norm]
- tm [in PLF.Smallstep]
- tm [in PLF.Types]
- tm [in PLF.RecordSub]
- tm [in PLF.Sub]
- ty [in PLF.RecordSub]
- ty [in PLF.Norm]
- ty [in PLF.Sub]
- ty [in PLF.Types]

### V

- value [in PLF.Smallstep]
- value [in PLF.Norm]
- value [in PLF.RecordSub]
- value [in PLF.Sub]
- var_not_used_in_aexp [in PLF.Equiv]

### W

- well_formed_ty [in PLF.RecordSub]

## 章节索引

### D

- DemoAbsurd1 [in PLF.UseAuto]

### E

- equatesLemma [in PLF.LibTactics]

### H

## 缩写索引

### E

- Examples.A [in PLF.Sub]
- Examples.A [in PLF.RecordSub]
- Examples.B [in PLF.Sub]
- Examples.B [in PLF.RecordSub]
- Examples.C [in PLF.Sub]
- Examples.C [in PLF.RecordSub]
- Examples.Float [in PLF.Sub]
- Examples.i [in PLF.RecordSub]
- Examples.Integer [in PLF.Sub]
- Examples.j [in PLF.RecordSub]
- Examples.k [in PLF.RecordSub]
- Examples.String [in PLF.Sub]
- Examples.x [in PLF.Sub]
- Examples.x [in PLF.RecordSub]
- Examples.y [in PLF.Sub]
- Examples.y [in PLF.RecordSub]
- Examples.z [in PLF.Sub]
- Examples.z [in PLF.RecordSub]

### M

- multistep [in PLF.Norm]

### S

- step_normal_form [in PLF.Norm]
- step_normal_form [in PLF.Types]
- STLCExtendedRecords.A [in PLF.Records]
- STLCExtendedRecords.a [in PLF.Records]
- STLCExtendedRecords.B [in PLF.Records]
- STLCExtendedRecords.f [in PLF.Records]
- STLCExtendedRecords.g [in PLF.Records]
- STLCExtendedRecords.i1 [in PLF.Records]
- STLCExtendedRecords.i2 [in PLF.Records]
- STLCExtendedRecords.k [in PLF.Records]
- STLCExtendedRecords.l [in PLF.Records]
- STLCExtendedRecords.multistep [in PLF.Records]
- STLCExtended.Examples.a [in PLF.MoreStlc]
- STLCExtended.Examples.eo [in PLF.MoreStlc]
- STLCExtended.Examples.eq [in PLF.MoreStlc]
- STLCExtended.Examples.even [in PLF.MoreStlc]
- STLCExtended.Examples.evenodd [in PLF.MoreStlc]
- STLCExtended.Examples.f [in PLF.MoreStlc]
- STLCExtended.Examples.g [in PLF.MoreStlc]
- STLCExtended.Examples.i [in PLF.MoreStlc]
- STLCExtended.Examples.i2 [in PLF.MoreStlc]
- STLCExtended.Examples.k [in PLF.MoreStlc]
- STLCExtended.Examples.l [in PLF.MoreStlc]
- STLCExtended.Examples.m [in PLF.MoreStlc]
- STLCExtended.Examples.n [in PLF.MoreStlc]
- STLCExtended.Examples.odd [in PLF.MoreStlc]
- STLCExtended.Examples.processSum [in PLF.MoreStlc]
- STLCExtended.Examples.x [in PLF.MoreStlc]
- STLCExtended.Examples.y [in PLF.MoreStlc]
- STLCExtended.multistep [in PLF.MoreStlc]
- STLC.idB [in PLF.Stlc]
- STLC.idBB [in PLF.Stlc]
- STLC.idBBBB [in PLF.Stlc]
- STLC.k [in PLF.Stlc]
- STLC.multistep [in PLF.Stlc]
- STLC.notB [in PLF.Stlc]

## 定义索引

### A

- aequiv [in PLF.Equiv]
- Assertion [in PLF.Hoare]
- assert_implies [in PLF.Hoare]
- assign [in PLF.PE]
- assigned [in PLF.PE]
- assn_sub [in PLF.Hoare]
- assn_sub_example [in PLF.Hoare]
- assn_sub_example2 [in PLF.Hoare]
- atrans_sound [in PLF.Equiv]

### B

- bassn [in PLF.Hoare]
- bequiv [in PLF.Equiv]
- btrans_sound [in PLF.Equiv]

### C

- caprox [in PLF.Equiv]
- cequiv [in PLF.Equiv]
- Climp.cmultistep [in PLF.Smallstep]
- Climp.par_loop [in PLF.Smallstep]
- Climp.par_loop_example_0 [in PLF.Smallstep]
- Climp.par_loop_example_2 [in PLF.Smallstep]
- closed [in PLF.Norm]
- closed_env [in PLF.Norm]
- cmin [in PLF.Equiv]
- COIND [in PLF.LibTactics]
- compiler_is_correct_statement [in PLF.Smallstep]
- congruence_example [in PLF.Equiv]
- context [in PLF.Sub]
- context [in PLF.RecordSub]
- context [in PLF.Norm]
- ctrans_sound [in PLF.Equiv]
- c₃ [in PLF.Equiv]
- c₄ [in PLF.Equiv]

### D

- dec0 [in PLF.Hoare2]
- dec1 [in PLF.Hoare2]
- dec_correct [in PLF.Hoare2]
- dec_while [in PLF.Hoare2]
- deterministic [in PLF.Smallstep]
- dfib [in PLF.Hoare2]
- div_mod_dec [in PLF.Hoare2]
- dpow2_down [in PLF.Hoare2]
- drop [in PLF.Norm]

### E

- empty_pe_state [in PLF.PE]
- env [in PLF.Norm]
- equiv_classes [in PLF.Equiv]
- eq [in PLF.LibTactics]
- evalF [in PLF.Smallstep]
- Examples.Employee [in PLF.Sub]
- Examples.Person [in PLF.Sub]
- Examples.Student [in PLF.Sub]
- Examples.subtyping_example_0 [in PLF.RecordSub]
- Examples.subtyping_example_0 [in PLF.Sub]
- Examples.subtyping_example_1 [in PLF.RecordSub]
- Examples.subtyping_example_1 [in PLF.Sub]
- Examples.subtyping_example_2 [in PLF.Sub]
- Examples.subtyping_example_2 [in PLF.RecordSub]
- Examples.subtyping_example_3 [in PLF.RecordSub]
- Examples.subtyping_example_4 [in PLF.RecordSub]
- Examples.sub_employee_person [in PLF.Sub]
- Examples.sub_student_person [in PLF.Sub]
- Examples.TRcd_j [in PLF.RecordSub]
- Examples.TRcd_Kj [in PLF.RecordSub]
- Examples2.trcd_kj [in PLF.RecordSub]
- Examples2.typing_example_0 [in PLF.RecordSub]
- Examples2.typing_example_1 [in PLF.RecordSub]
- Examples2.typing_example_2 [in PLF.RecordSub]
- ExAssertions.asT [in PLF.Hoare]
- ExAssertions.as2 [in PLF.Hoare]
- ExAssertions.as3 [in PLF.Hoare]
- ExAssertions.as4 [in PLF.Hoare]
- ExAssertions.as5 [in PLF.Hoare]
- ExAssertions.as6 [in PLF.Hoare]
- extract [in PLF.Hoare2]
- extract_dec [in PLF.Hoare2]

### F

- fib [in PLF.Hoare2]
- find_parity [in PLF.Hoare2]
- find_parity_dec [in PLF.Hoare2]
- find_parity_dec' [in PLF.Hoare2]
- FirstTry_type_check [in PLF.Typechecking]
- fold_aexp_ex1 [in PLF.Equiv]
- fold_aexp_ex2 [in PLF.Equiv]
- fold_bexp_ex1 [in PLF.Equiv]
- fold_bexp_ex2 [in PLF.Equiv]
- fold_com_ex1 [in PLF.Equiv]
- fold_constants_aexp [in PLF.Equiv]
- fold_constants_bexp [in PLF.Equiv]
- fold_constants_com [in PLF.Equiv]

### H

- halts [in PLF.Norm]
- has_type_not [in PLF.Types]
- has_type_1 [in PLF.Types]
- Himp.cequiv [in PLF.Equiv]
- Himp.havoc_example1 [in PLF.Equiv]
- Himp.havoc_example2 [in PLF.Equiv]
- Himp.havoc_pre [in PLF.Hoare]
- Himp.hoare_triple [in PLF.Hoare]
- Himp.manual_grade_for_Check_rule_for_HAVOC [in PLF.Equiv]
- Himp.pcopy [in PLF.Equiv]
- Himp.ptwice [in PLF.Equiv]
- Himp.pXY [in PLF.Equiv]
- Himp.pYX [in PLF.Equiv]
- Himp.p1 [in PLF.Equiv]
- Himp.p2 [in PLF.Equiv]
- Himp.p3 [in PLF.Equiv]
- Himp.p4 [in PLF.Equiv]
- Himp.p5 [in PLF.Equiv]
- Himp.p6 [in PLF.Equiv]
- HoareAssert_Assume_assert_assume_example [in PLF.Hoare]
- HoareAssertAssume_hoare_triple [in PLF.Hoare]
- hoare_asgn_example1 [in PLF.Hoare]
- hoare_asgn_example1' [in PLF.Hoare]
- hoare_asgn_example3 [in PLF.Hoare]
- hoare_asgn_example4 [in PLF.Hoare]
- hoare_triple [in PLF.Hoare]

### I

- if_+, hoare_triple [in PLF.Hoare]
- if_example [in PLF.Hoare]
- if_minus_dec [in PLF.Hoare2]
- if_minus_plus_com [in PLF.Hoare2]
- if_minus_plus_dec [in PLF.Hoare2]
- inb [in PLF.PE]
- InvertsExamples.typing_nonexample_1 [in PLF.UseTactics]
- is_wp [in PLF.Hoare2]

### K

- keval [in PLF.PE]
- keval_example [in PLF.PE]

### L

- lookup [in PLF.Norm]
- Loop.pe_loop_example1 [in PLF.PE]
- Loop.pe_loop_example2 [in PLF.PE]
- Loop.pe_loop_example3 [in PLF.PE]
- Loop.pe_loop_example4 [in PLF.PE]
- Loop.square_loop [in PLF.PE]
- ltac_database [in PLF.LibTactics]
- ltac_int_to_nat [in PLF.LibTactics]
- ltac_something [in PLF.LibTactics]
- ltac_tag_subset [in PLF.LibTactics]
- ltac_to_generalize [in PLF.LibTactics]

### M

- manual_grade_for_arrow_sub_wrong [in PLF.Sub]
- manual_grade_for_check_defn_of_slow_assignment_dec [in PLF.Hoare2]
- manual_grade_for_combined_properties [in PLF.Smallstep]
- manual_grade_for_decorations_in_factorial [in PLF.Hoare2]
- manual_grade_for_decorations_in_if_minus_plus_reloaded [in PLF.Hoare2]
- manual_grade_for_decorations_in_Min_Hoare [in PLF.Hoare2]
- manual_grade_for_decorations_in_slow_assignment [in PLF.Hoare2]
- manual_grade_for_decorations_in_two_Loops [in PLF.Hoare2]
- manual_grade_for_equiv_classes [in PLF.Equiv]
- manual_grade_for_eval__multistep_inf [in PLF.Smallstep]





- manual_grade_for_factorial_dec [in PLF.Hoare2]
- manual_grade_for_finish_preservation_informal [in PLF.Types]
- manual_grade_for_finish_progress_informal [in PLF.Types]
- manual_grade_for_hoarestate1 [in PLF.Hoare]
- manual_grade_for_hoare_asgn_examples [in PLF.Hoare]
- manual_grade_for_hoare_asgn_examples_2 [in PLF.Hoare]
- manual_grade_for_hoare_asgn_wrong [in PLF.Hoare]
- manual_grade_for_hoare_repeat [in PLF.Hoare]
- manual_grade_for_if1_hoare [in PLF.Hoare]
- manual_grade_for_norm [in PLF.Norm]
- manual_grade_for_norm_fail [in PLF.Norm]
- manual_grade_for_pair_permutation [in PLF.Sub]
- manual_grade_for_products [in PLF.Sub]
- manual_grade_for_prog_pres_bigstep [in PLF.Types]
- manual_grade_for_proper_subtypes [in PLF.Sub]
- manual_grade_for_rcd_types_match_informal [in PLF.RecordSub]
- manual_grade_for_remove_predzro [in PLF.Types]
- manual_grade_for_smallest_1 [in PLF.Sub]
- manual_grade_for_smallest_2 [in PLF.Sub]
- manual_grade_for_small_large_1 [in PLF.Sub]
- manual_grade_for_small_large_2 [in PLF.Sub]
- manual_grade_for_small_large_4 [in PLF.Sub]
- manual_grade_for_subject_expansion [in PLF.Types]
- manual_grade_for_subtype_concepts_tf [in PLF.Sub]
- manual_grade_for_subtype_instances_tf_2 [in PLF.Sub]
- manual_grade_for_subtype_order [in PLF.Sub]
- manual_grade_for_variations [in PLF.Sub]
- manual_grade_for_variation1 [in PLF.Types]
- manual_grade_for_variation2 [in PLF.Types]
- msubst [in PLF.Norm]
- multistep [in PLF.Types]
- mupdate [in PLF.Norm]
- myFact [in PLF.UseAuto]

## N

- normalizing [in PLF.Smallstep]
- normal_form [in PLF.Smallstep]
- normal_form_of [in PLF.Smallstep]

## P

- parity [in PLF.PE]
- parity [in PLF.Hoare2]
- parity_body [in PLF.PE]
- parity_dec [in PLF.Hoare2]
- parity_eval [in PLF.PE]
- pe_add [in PLF.PE]
- pe_aexp [in PLF.PE]
- pe_bexp [in PLF.PE]
- pe_block [in PLF.PE]
- pe_block_example [in PLF.PE]
- pe_compare [in PLF.PE]
- pe_consistent [in PLF.PE]
- pe_disagree_at [in PLF.PE]
- pe_exampleT [in PLF.PE]
- pe_example2 [in PLF.PE]
- pe_example3 [in PLF.PE]
- pe_lookup [in PLF.PE]
- pe_program [in PLF.PE]
- pe_remove [in PLF.PE]
- pe_removes [in PLF.PE]
- pe_state [in PLF.PE]
- pe_unique [in PLF.PE]
- pe_update [in PLF.PE]
- post [in PLF.Hoare2]
- post_dec [in PLF.Hoare2]
- post2 [in PLF.Hoare2]
- pre_dec [in PLF.Hoare2]
- prog [in PLF.Smallstep]
- program [in PLF.PE]
- prog_a [in PLF.Equiv]
- prog_b [in PLF.Equiv]
- prog_c [in PLF.Equiv]
- prog_d [in PLF.Equiv]
- prog_e [in PLF.Equiv]
- prog_f [in PLF.Equiv]
- prog_g [in PLF.Equiv]
- prog_h [in PLF.Equiv]
- prog_1 [in PLF.Equiv]

## R

- R [in PLF.Norm]
- real_fact [in PLF.Hoare2]
- reduce_to_zero' [in PLF.Hoare2]
- relation [in PLF.Smallstep]
- RepeatExercise.ex1_repeat [in PLF.Hoare]
- RepeatExercise.hoare_triple [in PLF.Hoare]
- rm [in PLF.LibTactics]

## S

- sample_proof [in PLF.HoareAsLogic]
- scc_hastype_nat _hastype_nat [in PLF.Types]
- SimpleArith1.test_step_1 [in PLF.Smallstep]
- SimpleArith1.test_step_2 [in PLF.Smallstep]
- slow_assignment_dec [in PLF.Hoare2]
- some_term_is_stuck [in PLF.Types]
- sort_dec [in PLF.Hoare2]
- square_dec [in PLF.Hoare2]
- square_dec' [in PLF.Hoare2]
- square_simpler_dec [in PLF.Hoare2]
- stack [in PLF.Smallstep]
- stack_multistep [in PLF.Smallstep]
- StepFunction.stepf [in PLF.Typechecking]

## 索引

- step_example1 [in PLF.Smallstep]
- step_example1' [in PLF.Smallstep]
- step_example1'' [in PLF.Smallstep]
- step_example1''' [in PLF.Smallstep]
- step_normal_form [in PLF.Smallstep]
- STLCArith.manual_grade_for_stlc_arith [in PLF.StlcProp]
- STLCChecker.type_check [in PLF.Typechecking]
- STLCExtendedRecords.context [in PLF.Records]
- STLCExtendedRecords.FirstTry_alt [in PLF.Records]
- STLCExtendedRecords.subst [in PLF.Records]
- STLCExtendedRecords.lookup [in PLF.Records]
- STLCExtendedRecords.Tlookup [in PLF.Records]
- STLCExtendedRecords.typing_nonexample [in PLF.Records]
- STLCExtendedRecords.typing_nonexample_2 [in PLF.Records]
- STLCExtendedRecords.weird_type [in PLF.Records]
- STLCExtended.context [in PLF.MoreStlc]
- STLCExtended.Examples.FixTest1.fact [in PLF.MoreStlc]
- STLCExtended.Examples.FixTest1.reduces [in PLF.MoreStlc]
- STLCExtended.Examples.FixTest1.typechecks [in PLF.MoreStlc]
- STLCExtended.Examples.FixTest2.map [in PLF.MoreStlc]
- STLCExtended.Examples.FixTest2.reduces [in PLF.MoreStlc]
- STLCExtended.Examples.FixTest2.typechecks [in PLF.MoreStlc]
- STLCExtended.Examples.FixTest3.equal [in PLF.MoreStlc]
- STLCExtended.Examples.FixTest3.reduces2 [in PLF.MoreStlc]
- STLCExtended.Examples.FixTest3.reduces [in PLF.MoreStlc]
- STLCExtended.Examples.FixTest3.typechecks [in PLF.MoreStlc]
- STLCExtended.Examples.FixTest4.eotest [in PLF.MoreStlc]
- STLCExtended.Examples.FixTest4.reduces [in PLF.MoreStlc]
- STLCExtended.Examples.FixTest4.typechecks [in PLF.MoreStlc]
- STLCExtended.Examples.LetTest.test [in PLF.MoreStlc]
- STLCExtended.Examples.LetTest.typechecks [in PLF.MoreStlc]
- STLCExtended.Examples.ListTest.reduces [in PLF.MoreStlc]
- STLCExtended.Examples.ListTest.test [in PLF.MoreStlc]
- STLCExtended.Examples.ListTest.typechecks [in PLF.MoreStlc]
- STLCExtended.Examples.Numtest.numtest_reduces [in PLF.MoreStlc]
- STLCExtended.Examples.Numtest.test [in PLF.MoreStlc]
- STLCExtended.Examples.Numtest.typechecks [in PLF.MoreStlc]
- STLCExtended.Examples.Prodtest.reduces [in PLF.MoreStlc]
- STLCExtended.Examples.Prodtest.test [in PLF.MoreStlc]
- STLCExtended.Examples.Prodtest.typechecks [in PLF.MoreStlc]
- STLCExtended.Examples.Sumtest1.reduces [in PLF.MoreStlc]
- STLCExtended.Examples.Sumtest1.test [in PLF.MoreStlc]
- STLCExtended.Examples.Sumtest1.typechecks [in PLF.MoreStlc]
- STLCExtended.Examples.Sumtest2.reduces [in PLF.MoreStlc]
- STLCExtended.Examples.Sumtest2.test [in PLF.MoreStlc]
- STLCExtended.Examples.Sumtest2.typechecks [in PLF.MoreStlc]
- STLCExtended.manual_grade_for_context_invariance [in PLF.MoreStlc]
- STLCExtended.manual_grade_for_extensions_definition [in PLF.MoreStlc]
- STLCExtended.manual_grade_for_preservation [in PLF.MoreStlc]
- STLCExtended.manual_grade_for_progress [in PLF.MoreStlc]
- STLCExtended.manual_grade_for_substitution_preserves_typing [in PLF.MoreStlc]
- STLCExtended.subst [in PLF.MoreStlc]
- STLCProp.closed [in PLF.StlcProp]
- STLCProp.manual_grade_for_afh [in PLF.StlcProp]
- STLCProp.manual_grade_for_progress_preservation_statement [in PLF.StlcProp]
- STLCProp.manual_grade_for_stlc_variation1 [in PLF.StlcProp]
- STLCProp.manual_grade_for_stlc_variation2 [in PLF.StlcProp]
- STLCProp.manual_grade_for_stlc_variation3 [in PLF.StlcProp]
- STLCProp.manual_grade_for_subject_expansion_stlc [in PLF.StlcProp]
- STLCProp.stuck [in PLF.StlcProp]
- STLCRef.context [in PLF.References]
- STLCRef.ExampleVariables.r [in PLF.References]
- STLCRef.ExampleVariables.s [in PLF.References]
- STLCRef.ExampleVariables.x [in PLF.References]
- STLCRef.ExampleVariables.y [in PLF.References]
- STLCRef.manual_grade_for_compact_update [in PLF.References]
- STLCRef.manual_grade_for_cyclic_store [in PLF.References]
- STLCRef.manual_grade_for_preservation_informal [in PLF.References]
- STLCRef.manual_grade_for_store_not_unique [in PLF.References]
- STLCRef.manual_grade_for_type_safety_violation [in PLF.References]
- STLCRef.multistep [in PLF.References]
- STLCRef.preservation_theorem [in PLF.References]
- STLCRef.RefsAndNontermination.factorial [in PLF.References]
- STLCRef.RefsAndNontermination.loop [in PLF.References]
- STLCRef.RefsAndNontermination.loop_fun [in PLF.References]
- STLCRef.RefsAndNontermination.multistep1 [in PLF.References]
- STLCRef.replace [in PLF.References]
- STLCRef.store [in PLF.References]
- STLCRef.store_lookup [in PLF.References]
- STLCRef.store_Tlookup [in PLF.References]
- STLCRef.store_ty [in PLF.References]
- STLCRef.store_well_typed [in PLF.References]
- STLCRef.substr [in PLF.References]
- STLCRef.tseq [in PLF.References]
- STLCTypes.eqb_ty [in PLF.Typechecking]
- STLC.context [in PLF.Stlc]
- STLC.substr [in PLF.Stlc]
- STLC.typing_example_1 [in PLF.Stlc]
- STLC.typing_example_1' [in PLF.Stlc]
- STLC.typing_example_2 [in PLF.Stlc]
- STLC.typing_example_2_full [in PLF.Stlc]
- STLC.typing_example_3 [in PLF.Stlc]
- STLC.typing_nonexample_1 [in PLF.Stlc]
- STLC.typing_nonexample_3 [in PLF.Stlc]
- STLC.x [in PLF.Stlc]
- STLC.y [in PLF.Stlc]
- STLC.z [in PLF.Stlc]
- stuck [in PLF.Types]
- subst [in PLF.Sub]
- subst [in PLF.RecordSub]
- subst [in PLF.Norm]
- subst_aexp [in PLF.Equiv]
- subst_aexp_ex [in PLF.Equiv]
- subst_equiv_property [in PLF.Equiv]
- subtract_slowy_dec [in PLF.Hoare2]
- swap [in PLF.Hoare2]
- swap_dec [in PLF.Hoare2]
- swap_program [in PLF.Hoare]

## T

- T [in PLF.Hoare2]
- tass [in PLF.Norm]
- Temp4.bool_step_prop1 [in PLF.Smallstep]
- Temp4.bool_step_prop2 [in PLF.Smallstep]
- Temp4.bool_step_prop3 [in PLF.Smallstep]





- Temp4.manual_grade_for_smallstep_bools [在 PLF.Smallstep]
- Temp4.Temp5.bool_step_propf [在 PLF.Smallstep]
- Temp4.Temp5.bool_step_propf_holds [在 PLF.Smallstep]
- test_pe_aexp1 [在 PLF.PE]
- test_pe_bexp1 [在 PLF.PE]
- test_pe_bexp2 [在 PLF.PE]
- test_pe_update [在 PLF.PE]
- test_pe_aexp2 [在 PLF.PE]
- Tlookup [在 PLF.RecordSub]
- tlookup [在 PLF.RecordSub]
- two_loops_dec [在 PLF.Hoare2]
- TypecheckerExtensions.eqb_ty [在 PLF.Typechecking]
- TypecheckerExtensions.manual_grade_for_type_checking_complete [在 PLF.Typechecking]
- TypecheckerExtensions.manual_grade_for_type_checking_sound [在 PLF.Typechecking]
- TypecheckerExtensions.type_check [在 PLF.Typechecking]

## V

- value [在 PLF.Types]
- verification_conditions [在 PLF.Hoare2]
- verification_conditions_dec [在 PLF.Hoare2]

## W

- while_example [在 PLF.Hoare]
- wp [在 PLF.HoareAsLogic]

## Z

- zprop [在 PLF.Equiv]

| 全局索引 | A B C D E F G H I J K L M N O P Q R S T U V W X Y Z _ | (1911 条目) |
| 记号索引 | A B C D E F G H I J K L M N O P Q R S T U V W X Y Z _ | (132 条目) |
| 模块索引 | A B C D E F G H I J K L M N O P Q R S T U V W X Y Z _ | (65 条目) |
| 变量索引 | A B C D E F G H I J K L M N O P Q R S T U V W X Y Z _ | (7 条目) |
| 库索引 | A B C D E F G H I J K L M N O P Q R S T U V W X Y Z _ | (22 条目) |
| 构造子索引 | A B C D E F G H I J K L M N O P Q R S T U V W X Y Z _ | (670 条目) |
| 引理 | A B C D E F G H I J K L M N O P Q R S T U V W X Y Z _ | (455 条目) |

## 索引

- 公理索引 A B C D E F G H I J K L M N O P Q R S T U V W X Y Z _ (11 条目)

- 归纳式索引 A B C D E F G H I J K L M N O P Q R S T U V W X Y Z _ (121 条目)

- 节索引 A B C D E F G H I J K L M N O P Q R S T U V W X Y Z _ (3 条目)

- 缩写索引 A B C D E F G H I J K L M N O P Q R S T U V W X Y Z _ (55 条目)

- 定义索引 A B C D E F G H I J K L M N O P Q R S T U V W X Y Z _ (370 条目)

## 章节依赖

蓝色方框 = 核心章节

黄色方框 = 贡献章节

灰色箭头 = 章节依赖

蓝色箭头 = 学期课程推荐路径

![](img/db308fc389ea4d8f8d0e3de086ebe28b_595_0.png)

Sub (子类型) → RecordSub (带记录的子类型) → 后记 → Bib (参考文献)

