

45+(11.5/7) 而不是 (45+11.5)/7，但我们如何教会程序这条有用的规则（除法“优先级高于”加法）？标准答案是我们编写一个定义输入语法的语法，然后编写一个实现该语法规则的程序。例如：

```
// a simple expression grammar:

Expression:
    Term
    Expression "+" Term    // addition
    Expression "-" Term    // subtraction

Term:
    Primary
    Term "*" Primary        // multiplication
    Term "/" Primary        // division
    Term "%" Primary        // remainder (modulo)

Primary:
    Number
    "(" Expression ")"      // grouping

Number:
    floating-point-literal
```

这是一组简单的规则。最后一条规则读作“一个 Number 是一个 floating-point-literal。”倒数第二条规则说，“一个 Primary 是一个 Number 或 “(” 后跟一个 Expression 后跟 “)”。Expression 和 Term 的规则类似：每个都定义为后面某条规则的形式。

- 如 §6.3.2 所示，我们的标记 – 如从 C++ 定义中借用 – 包括
  - * floating-point-literal（如 C++ 所定义，例如 3.14、0.2742e 或 42）
  - * +, -, *, /, %（运算符）
  - * (,)（括号）

从最初的尝试性伪代码到这种方法，使用标记和语法实际上是一个巨大的概念飞跃。这是我们希望但很少在没有帮助的情况下实现的那种飞跃。这就是经验、文献和导师的作用所在。乍一看，语法可能看起来完全是胡言乱语。技术符号常常如此。但是，请记住，这是一种通用且优雅（你最终会体会到）的符号，用于表示你从初中（或更早）就能做的事情。你计算 1–2*3、1+2–3 和 3*2/4*2 没有任何问题。它似乎被硬编码在你的大脑中。但是，你能解释你是怎么做的吗？你能解释得足够好，让从未见过常规算术的人理解吗？你能针对每种运算符和操作数的组合都做到吗？为了以足够详细且足够精确的方式阐述解释，使计算机能够理解，我们需要一种符号——而语法是为此目的最强大且最常用的工具。

如何阅读语法？基本上，给定一些输入，你从“顶层规则” Expression 开始，搜索规则以找到与读取的标记匹配的项。根据语法读取标记流称为解析，执行此操作的程序通常称为解析器或语法分析器。我们的解析器从左到右读取标记，就像我们输入和阅读它们一样。让我们尝试一个非常简单的例子：2 是一个表达式吗？

- 1. 一个 Expression 必须是一个 Term 或以 Term 结尾。该 Term 必须是一个 Primary 或以 Primary 结尾。该 Primary 必须以 ( 开头或是一个 Number。显然，2 不是 (，而是一个 floating-point-literal，它是一个 Number，也就是一个 Primary。
- 2. 该 Primary（Number 2）前面没有 /、* 或 %，因此它是一个完整的 Term（而不是 /、* 或 % 表达式的结尾）。
- 3. 该 Term（Primary 2）前面没有 + 或 –，因此它是一个完整的 Expression（而不是 + 或 – 表达式的结尾）。

所以，根据我们的语法，2 是一个表达式。我们可以像这样说明通过语法的过程：

```
Parsing the number 2

Expression:           Expression
Term                  ↑
Expression "+" Term   Term
Expression "-" Term   ↑
Term:                 Primary
Primary               ↑
Term "*" Primary      Number
Term "/" Primary      ↑
Term "%" Primary      floating point-literal
Primary:              ↑
Number                2
Number
"(" Expression ")"
Number:
floating-point-literal
```

这表示了我们在定义中遵循的路径。沿着我们的路径回溯，我们可以说 2 是一个 Expression，因为 2 是一个 floating-point-literal，它是一个 Number，它是一个 Primary，它是一个 Term，它是一个 Expression。

让我们尝试稍微复杂一点的例子：2+3 是一个 Expression 吗？自然，大部分推理与 2 的情况相同：

- 1. 一个 Expression 必须是一个 Term 或以 Term 结尾，而该 Term 必须是一个 Primary 或以 Primary 结尾，并且一个 Primary 必须以 ( 开头或是一个 Number。显然 2 不是 (，但它是一个 floating-point-literal，它是一个 Number，也就是一个 Primary。
- 2. 该 Primary（Number 2）前面没有 /、* 或 %，因此它是一个完整的 Term（而不是 /、* 或 % 表达式的结尾）。
- 3. 该 Term（Primary 2）后面跟着一个 +，因此它是 Expression 第一部分的结尾，我们必须查找 + 后面的 Term。以完全相同的方式发现 2 是一个 Term，我们发现 3 是一个 Term。由于 3 后面没有 + 或 –，它是一个完整的 Term（而不是 + 或 – Expression 的第一部分）。因此，2+3 匹配 Expression+Term 规则，是一个 Expression。

同样，我们可以以图形方式说明这种推理（为简化起见，省略了 floating-point-literal 到 Number 的规则）：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_224_0.png)

这表示了我们在定义中遵循的路径。沿着我们的路径回溯，我们可以说 2+3 是一个 Expression，因为 2 是一个 term（也是一个 Expression），3 是一个 Term，并且一个 Expression 后跟 + 后跟一个 Term 是一个 Expression。

我们对语法感兴趣的真正原因是，它们可以解决如何正确解析同时包含 + 和 * 的表达式的问题，所以让我们尝试 45+11.5*7。但是，像上面那样详细地“模拟计算机”遵循规则是乏味的，所以让我们跳过一些我们已经为 2 和 2+3 经历过的中间步骤。显然，45、11.5 和 7 都是 floating-point-literals，它们是 Numbers，也就是 Primaries，因此我们可以忽略 Primary 下面的所有规则。于是我们得到：

- 1. 45 是一个 Expression，后面跟着一个 +，所以我们要找一个 Term 来完成 Expression+Term 规则。
- 2. 11.5 是一个 Term，后面跟着一个 *，所以我们要找一个 Primary 来完成 Term*Primary 规则。
- 3. 7 是一个 Primary，因此根据 Term*Primary 规则，11.5*7 是一个 Term。现在我们可以看到，根据 Expression+Term 规则，45+11.5*7 是一个 Expression。特别是，它是一个先进行乘法 11.5*7 然后进行加法 45+11.5*7 的 Expression，就像我们写了 45+(11.5*7) 一样。

同样，我们可以以图形方式说明这种推理（再次为简化起见，省略了 floating-point-literal 到 Number 的规则）：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_225_0.png)

同样，这表示了我们在定义中遵循的路径。注意 Term*Primary 规则如何确保 11.5 乘以 7 而不是加到 45 上。

你最初可能会发现这个逻辑难以跟随，但许多人确实会阅读语法，简单的语法并不难理解。然而，我们并非真的想教你理解 2+2 或 45+11*57。显然，你早就知道了。我们试图找到一种方法，让计算机“理解”45+11*57 以及你可能给它求值的所有其他复杂表达式。实际上，复杂的语法不适合人类阅读，但计算机擅长此道。它们能轻松、快速且正确地遵循此类语法规则。遵循精确规则正是计算机擅长的事情。

## 6.4.1 一次绕道：英语语法

如果你以前从未使用过语法，我们预料你现在头晕目眩。事实上，即使你以前见过语法，也可能感到头晕，但请看下面针对英语非常小的子集的语法：

- Sentence:
  - Noun Verb // 例如，C++ rules
  - Sentence Conjunction Sentence // 例如，Birds fly but fish swim
- Conjunction:
  - "and"
  - "or"
  - "but"
- Noun:
  - "birds"
  - "fish"
  - "C++"
- Verb:
  - "rules"
  - "fly"
  - "swim"

句子由词性构成（例如，名词、动词和连词）。可以根据这些规则解析句子，以确定哪些词是名词、动词等。这个简单的语法还包含语义上无意义的句子，例如“C++ fly and birds rules”，但修复那是另一回事，属于更高级书籍的范畴。

许多人在初中或外语课（例如英语课）中学习过或见过此类规则。这些语法规则非常基础。事实上，有严肃的神经学论据认为此类规则被硬编码进了我们的大脑！

