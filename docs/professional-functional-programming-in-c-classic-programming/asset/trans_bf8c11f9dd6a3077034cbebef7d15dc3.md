

## 函数式语言

函数式编程并非特定于某种语言。然而，某些语言在该领域已存在很长时间，对函数式编程方法的演进产生了影响，而它们自身也最初受到这些方法的影响。本书的大部分内容仅包含 C# 示例，但了解传统上用于函数式编程的语言，或自早期以来以函数式编程为主要焦点而演进的语言，至少有个印象会很有用。

以下是用 LISP 编写的两个简单函数：

```
(defun calcLine (ch col line maxp)
  (let
    ((tch (if (= col (- maxp line)) (cons ch nil) (cons 46 nil))))
    (if (< col maxp) tch (append tch (calcLine ch (+ col 1) line maxp)) tch))
  ))
```

```
(defun calcLines (line maxp)
  (let*
    ((ch (+ line (char-int #\A)))
     (l (append (calcLine ch 0 line maxp) (cons 10 nil))))
    (if (= line maxp) l (append (append l (calcLines (+ line 1) maxp)) l))
    ))
```

此处使用的方言是 Common Lisp，即 LISP 的主要方言之一。不必精确理解这段代码片段的作用。LISP 方言家族中更有趣的方面在于其展现的结构和语法简洁性。可以说，LISP 的 Scheme 方言比 Common Lisp 更进一步地强化了这一理念，Scheme 是一种极其简单、具有非常强扩展性特性的语言。但总体想法立即变得清晰：语法最少，关键字和运算符很少，且块结构明显。你可能会将许多元素视为关键字或其他内置结构——例如 defun 或 append——但实际上它们是宏、函数或过程。它们确实可能随你选择的 LISP 系统开箱即用，但它们并非编译器魔法。你可以编写自己的实现或替换现有实现。许多程序不同意仅使用标准圆括号能让代码更易读，但仍很容易欣赏如此基础系统的优雅。

以下代码片段展示了在更现代的语言 Haskell 中对相同两个函数、相同算法的实现：

```
calcLine :: Int -> Int -> Int -> Int -> String
calcLine ch col line maxp =
  let tch = if maxp - line == col then [chr ch] else "." in
  if col == maxp
  then tch
else tch ++ (calcLine ch (col+1) line maxp) ++ tch
calcLines :: Int -> Int -> String
calcLines line maxp =
let ch = (ord "A") + line in
let l = (calcLine ch 0 line maxp) ++ "\n" in
if line == maxp
then l
else l ++ (calcLines (line+1) maxp) ++ l
```

Haskell 代码的结构风格截然不同。使用了不同类型的括号来创建列表推导式。if...then...else 结构是内置的，++ 运算符用于连接列表。函数的类型签名在 Haskell 中是常见做法，尽管并非严格要求。一个非常重要的区别不易立即看出：Haskell 是强类型语言，而 LISP 是动态类型语言。由于 Haskell 具有极强的类型推断能力，通常无需显式告知编译器类型；类型在编译时已知。Haskell 与 LISP 之间还有许多其他不可见的差异，但这不是本书的重点。

最后，以下是 Erlang 语言的一个示例，因某些 Erlang 特有元素而选用：

```
add(A, B) ->
Calc = whereis(calcservice),
Calc ! {self(), add, A, B},
receive
{Calc, Result} -> Result
end.

mult(A, B) ->
Calc = whereis(calcservice),
Calc ! {self(), mult, A, B},
receive
{Calc, Result} -> Result
end.

loop() ->
receive
{Sender, add, A, B} ->
Result = A + B,
io:format("adding: ~p~n", [Result]),
Sender ! {self(), Result},
loop();
{Sender, mult, A, B} ->
Result = A * B,
io:format("multiplying: ~p~n", [Result]),
Sender ! {self(), Result},
loop();
Other ->
io:format("I don't know how to do ~p~n", [Other]),
loop()
end.
```

这是一段非常简单的 Erlang 代码学习示例。然而，它使用了指向该语言及其运行时系统所提供的基于 Actor 模型的并行化支持的结构。Erlang 并非非常严格的函数式语言——像 `io:format` 提供的这类副作用在 Haskell 中不可能以这种方式混合。但在许多工业应用中，Erlang 今天凭借其稳定性和所提供的特定功能集发挥着重要作用。

正如你所见，函数式语言（如命令式语言一样）可以有多种不同的形态。从 LISP 的极简方法到 Haskell 的高级语法，再到 Erlang 的特定功能集，中间有许多步骤，为希望因其函数式起源而选择语言的程序员提供了广泛的语言谱系。今天，这三种语言家族都可用，拥有强大的运行时系统，甚至包括 .NET 上的 LISP 方言 Clojure。这些语言展示的一些理念将在即将到来的章节中进一步讨论。

## 与面向对象编程的关系

一个常见的假设是函数式编程的理念与其他编程流派的理念不兼容。但实际上，当今大多数可用语言都是混合的，意味着它们并非专注于单一编程技术。它们也没有理由这样做，因为不同技术常常可以互相补充。

面向对象编程带来了许多有趣的方面。其中之一是强烈关注封装，将数据和行为组合到类和对象中，并为它们的交互定义接口。这些理念帮助面向对象语言促进模块化，并基于程序员创建的模块实现某种复用。面向对象编程语言在主流编程中获得广泛采用的一个负责方面，是它们允许在计算机程序中建模现实世界场景的方式。许多业务应用场景专注于数据存储，而相关数据通常与物理项目相关，这些项目具有属性，并且通常由它们与环境中其他项目交互的方式来定义和区分。因此，面向对象机制不仅广泛适用，而且也易于掌握。

例如，在观察复杂的工业机器时，许多程序员会立即想出一种在代码中将其建模为轮子、齿轮和其他部件集合的方法。也许他们会将其视为一个抽象系统，接受一些原材料并生成最终产品。然而，对于某些应用，在相当抽象的层面上处理机器的功能可能很有趣。可能需要读取和分析测量值，如果机器足够复杂，数学考量可能会影响制造过程中部件组合和路径选择的决策。这个示例可以抽象地扩展到任何能够从输入生成输出的非物理装置。

实际上，物理视角和抽象视角都很重要。编程没有银弹，程序员需要理解手头的不同技术，并根据所面临的任何问题做出采用或放弃它们的决策。大多数程序都有数据建模重要的部分，也有算法重要的部分。当然，还有许多部分没有明确的区分，数据建模、算法以及各种其他方面都很重要。

这就是为什么许多现代编程语言都是混合的。这也不是一个新想法——ANSI 标准化的第一种面向对象编程语言是 Common Lisp。

## 总结

当今的 .NET 平台为混合软件开发提供了最佳可能的组合之一。.NET 最初是一个强大、现代且新开发的面向对象平台，多年来一直在函数式方向上迈出重大步伐。Microsoft F# 是 .NET 平台上完全支持的混合语言，其开发自 2002 年以来一直影响着平台决策。在光谱的另一端，虽然距离不算太远，有 C#，一种基于面向对象的新开发语言，几乎从诞生之初就同样受到函数式理念的影响。无论使用哪种语言编写的任何程序，其核心都是 .NET Framework 本身，可以说这是应用开发有史以来可用的最强大的基础库集合。

