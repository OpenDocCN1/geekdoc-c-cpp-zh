

> 逻辑是草地上啁啾鸣叫的小鸟。
> > Spock

## 第 8 章 Haskell

对许多函数式编程纯粹主义者来说，Haskell 代表着纯粹与自由。它丰富而强大，但力量是有代价的。你不能只尝一两口。Haskell 会迫使你吃下整个函数式编程大卷饼。想想《星际迷航》中的 Spock。上面的引用¹很典型，拥抱逻辑与真理。他的角色具有单一纯粹的特质，这使他历代备受喜爱。Scala、Erlang 和 Clojure 允许你小剂量使用命令式概念，而 Haskell 不留这样的余地。这种纯函数式语言在进行 I/O 或累积状态时会挑战你。

### 8.1 Haskell 简介

与往常一样，要理解一种语言为何采纳某些妥协，你应从历史开始。在 20 世纪 80 年代初和中期，纯函数式编程分裂为多种语言。推动新研究的关键概念是惰性求值（如我们在 Clojure 中遇到的）和纯函数式编程。1987 年函数式编程语言与计算机体系结构会议上的一个小组成立，决定为纯函数式语言建立一个开放标准。Haskell 就诞生于该小组，于 1990 年诞生，并在 1998 年再次修订。当前标准称为 Haskell 98，已多次修订，包括对 Haskell 98 的修订以及定义名为 Haskell Prime 的新版本 Haskell。因此，Haskell 是从头开始构建为纯函数式语言，结合了最佳函数式语言的思想，并特别强调惰性求值。

- 《星际迷航：原初系列》，第 41 和 42 集：“我，马德” / “麻烦的 Tribbles。” Marc Daniels 执导。1967 年。Burbank, CA：20th CBS Paramount International Television，2001 年。

Haskell 具有强静态类型，与 Scala 类似。类型模型大多是推断的，并被广泛认为是任何函数式语言中最有效的类型系统之一。你会发现，类型系统允许多态和非常简洁的设计。

Haskell 还支持本书中你见过的其他概念。Haskell 允许 Erlang 风格的模式匹配和守卫。你还会发现 Clojure 风格的惰性求值和列表推导式，它们来自 Clojure 和 Erlang。

作为纯函数式语言，Haskell 不执行副作用。相反，函数可以返回一个副作用，稍后执行。你将在第 3 天看到这方面的示例，以及使用名为 _单子_ 的概念来保存状态的示例。

头几天将带你了解典型的函数式编程概念，如表达式、函数定义、高阶函数等。我们还将深入 Haskell 的类型模型，这会给你带来一些新概念。第 3 天将考验你。我们将研究参数化类型系统和单子，这些有时是难以掌握的概念。让我们开始吧。

### 8.2 第 1 天：逻辑

像 Spock 一样，你会发现 Haskell 的核心概念易于掌握。你将严格使用函数定义。给定相同的输入参数，你每次都会得到相同的输出参数。我将使用 GHC，即 Glasgow Haskell Compiler，版本 6.12.1。它在许多平台上广泛可用，但你也可以找到其他实现。与往常一样，我将在控制台中开始。输入 ghci：

```
GHCi, version 6.12.1: http://www.haskell.org/ghc/  :? for help
Loading package ghc-prim ... linking ... done.
Loading package integer-gmp ... linking ... done.
Loading package base ... linking ... done.
Loading package ffi-1.0 ... linking ... done.
```

你会看到 Haskell 加载几个包，然后就可以输入命令了。

### 表达式与原始类型

我们稍后将讨论 Haskell 的类型系统。在本节中，我们将关注原始类型。与许多其他语言一样，我们将从数字和一些简单表达式开始。我们将快速进入更高级的类型，如函数。

### 数字

到现在，你应该知道该怎么做。输入几个表达式：

```
Prelude> 4
4
Prelude> 4 + 1
5
Prelude> 4 + 1.0
5.0
Prelude> 4 + 2.0 * 5
14.0
```

运算顺序与你预期的差不多：

```
Prelude> 4 * 5 + 1
21
Prelude> 4 * (5 + 1)
24
```

请注意，你可以用括号对运算进行分组。你已经见过几种数字类型。让我们看看一些字符数据。

### 字符数据

字符串用双引号表示，如下所示：

```
Prelude> "hello"
"hello"
Prelude> "hello" + " world"
```

```
<interactive>:1:10:
    No instance for (Num [Char])
    arising from a use of `+' at <interactive>:1:0-17
    Possible fix: add an instance declaration for (Num [Char])
    In the expression: "hello" + " world"
    In the definition of `it': it = "hello" + " world"
```

```
Prelude> "hello" ++ " world"
"hello world"
```

请注意，你将使用 ++ 而不是 + 来连接字符串。你可以这样表示单个字符：

```
Prelude> 'a'
'a'
Prelude> ['a', 'b']
"ab"
```

请注意，字符串只是字符列表。让我们简要看看一些布尔值。

### 布尔值

布尔值是另一种原始类型，其工作方式与本书中大多数其他中缀记法语言类似。这些是相等和不相等表达式，返回布尔值：

```
Prelude> (4 + 5) == 9
True
Prelude> (5 + 5) /= 10
False
```

尝试一个 if/then 语句：

```
Prelude> if (5 == 5) then "true"
<interactive>:1:23: parse error (possibly incorrect indentation)
```

这是本书中与其他语言的第一个重大区别。在 Haskell 中，缩进很重要。Haskell 推测有一个缩进不正确的后续行。我们稍后会看到一些带缩进的结构。我们不会讨论控制缩进模式的布局；遵循可预测的缩进策略，模仿你在这里看到的内容，你就会没事。让我们写一个完整的 if/then/else 语句：

```
Prelude> if (5 == 5) then "true" else "false"
"true"
```

在 Haskell 中，if 是一个函数，而不是控制结构，这意味着它像任何其他函数一样返回一个值。让我们尝试几个 true/false 值：

```
Prelude> if 1 then "true" else "false"
<interactive>:1:13:
    No instance for (Num Bool)
    arising from a literal `1' at <interactive>:1:3
    ...
```

Haskell 是强类型的。if 严格接受布尔类型。让我们尝试强制另一种类型冲突：

```
Prelude> "one" + 1
<interactive>:1:10:
    No instance for (Num [Char])
    arising from a use of `+' at <interactive>:1:0-8
    ...
```

这条错误消息让我们第一次窥见 Haskell 的类型系统。它说“没有名为 + 的函数接受 Num 参数后跟 [Char]，即字符列表。”请注意，我们没有告诉 Haskell 事物的类型。语言根据线索推断类型。在任何时候，你都可以看到 Haskell 的类型推断在做什么。你可以使用 :t，或者打开 :t 选项来做类似的事情，如下所示：

```
Prelude> :set +t
Prelude> 5
5
it :: Integer
Prelude> 5.0
5.0
it :: Double
Prelude> "hello"
"hello"
it :: [Char]
Prelude> (5 == (2 + 3))
True
it :: Bool
```

现在，在每个表达式之后，你都可以看到该表达式返回的类型。让我提醒你，将 :t 与数字一起使用会令人困惑。这与数字和控制台之间的交互有关。尝试使用 :t 函数：

```
Prelude> :t 5
5 :: (Num t) => t
```

这与我们之前得到的类型 it :: Integer 不同。除非你执行了 :set，否则控制台会尽可能泛型地处理数字。而不是纯类型，你得到的是一个类，它是一组相似类型的描述。我们将在第 291 页的类中了解更多。

### 函数

函数是整个 Haskell 编程范式的核心。由于 Haskell 具有强静态类型，你将以两部分指定每个函数：可选的类型规范和实现。我们将快速浏览你在其他语言中见过的概念，所以请跟紧。

### 定义基本函数

Haskell 函数传统上有两部分：类型声明和函数声明。

最初，我们将在控制台中定义函数。我们将使用 let 函数将值绑定到实现。在定义函数之前，尝试 let。与 Lisp 一样，在 Haskell 中，let 在局部作用域中将变量绑定到函数。

