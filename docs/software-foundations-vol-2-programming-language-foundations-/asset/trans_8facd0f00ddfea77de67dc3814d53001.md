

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

