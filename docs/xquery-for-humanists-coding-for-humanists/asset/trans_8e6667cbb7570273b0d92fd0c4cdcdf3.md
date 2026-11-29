
而对三个连续项进行分析称为 _三元语法_。

例如，对短语 “I hope you have a nice day!” 进行三元语法分析会产生五个三元语法：

```
<ngram>I hope you</ngram>
<ngram>hope you have</ngram>
<ngram>you have a</ngram>
<ngram>have a nice</ngram>
<ngram>a nice day</ngram>
```

在 XQuery 中使用滑动窗口，我们可以轻松地将文本分割为 n-语法。让我们编写一个表达式来为上面的示例句子生成三元语法。

```
xquery version "3.1";

let $sentence := "I hope you have a nice day!"
let $tokens := fn:tokenize($sentence, " ")
let $ngram-length := 3

for sliding window $ngram in $tokens
start at $starting-pos when true()
only end at $ending-pos
when $ending-pos - $starting-pos + 1 eq $ngram-length
return <ngram>{ $ngram }</ngram>
```

本示例的开头与上面的示例类似。我们取一个句子，并使用 `fn:tokenize()` 函数将其分解为 _词元_。¹³

接下来是有趣的部分。我们使用滑动窗口而不是翻转窗口，因为我们想捕获所有连续词元的组合。

我们通过在起始子句中添加 `when true()`，在元组流的开头启动了滑动窗口。由于表达式 `true()` 自然会始终求值为布尔值 `true()`，因此窗口将从序列的第一个项目开始。

起始子句中的变量 $starting-pos 记录了窗口在元组流中的位置。因此，当我们开始时，$starting-pos 将等于 1。

唯一的结束子句表明我们将在哪里关闭窗口，可以说。在此情况下，我们还使用变量 $ending-pos 记录结束位置。每当 $ending-pos 比 $starting-pos 大两个元组时，我们就会关闭窗口。¹⁴ 我们使用限定词 only 来防止在序列末尾出现未完成的窗口。尝试去掉结束子句中的 only 并看看会发生什么。

我们的窗口每次会从序列中捕获三个词。与常规 for 子句类似，滑动窗口将从流中的下一个元组（而非结束位置）重新开始。因此，与翻转窗口不同，我们最终会得到重叠（滑动）窗口，这正是我们在此情况下想要的。下表说明了窗口逻辑如何识别我们的三元语法：

| $starting-pos | $ending-pos | 结束？ | 窗口 |
|---|---|---|---|
| 1 | 2 | false() | I hope |
| 1 | 3 | true() | I hope you |
| 1 | 4 | false() | I hope you have |
| 1 | 5 | false() | I hope you have a |
| 1 | 6 | false() | I hope you have a nice |
| 1 | 7 | false() | I hope you have a nice day! |
| 2 | 3 | false() | hope you |
| 2 | 4 | true() | hope you have |
| 2 | 5 | false() | hope you have a |
| 2 | 6 | false() | hope you have a nice |
| 2 | 7 | false() | hope you have a nice day! |
| 3 | 4 | false() | you have |
| 3 | 5 | true() | you have a |
| 3 | 6 | false() | you have a nice |
| 3 | 7 | false() | you have a nice day! |
| 4 | 5 | false() | have a |
| 4 | 6 | true() | have a nice |
| 4 | 7 | false() | have a nice day! |
| 5 | 6 | false() | a nice |
| 5 | 7 | true() | a nice day! |
| 6 | 7 | false() | nice day! |

您可以通过将 $ngram-length 变量调整为二来生成二元语法，或调整为四来生成四元语法，从而尝试更改 n-语法的大小。

我们尚未列举使用翻转窗口和滑动窗口时可用的所有子句和选项。还有用于访问前一项的子句，以及用于定义更复杂的启动和结束窗口条件的选项。

> “窗口处理是一种你可能在突然发现离不开它之前都不需要使用的技术。虽然不使用窗口也可能有实现相同结果的方法，但这些方法通常要复杂得多，有时甚至有点“ hacky ”。窗口处理为识别数据中的模式提供了一种优雅的解决方案，当你开始构建更复杂的 XQuery 程序时，你会发现它非常有用，或许不可或缺。”

本章介绍了几种新的 XQuery 工具：字符串构造函数、映射和数组，以及窗口。我们将这些工具归类为“高级”，因为它们是 XQuery 语言中相对较新的补充。您可能会发现，并非所有工具都已得到 XQuery 处理器的完全支持，但我们预计随着时间的推移，尤其是在用户为其工作请求这些功能时，符合性会有所提高。

当然，关于 XQuery 还有更多内容需要学习。随着我们不断深入，我们将继续介绍新的运算符和函数，但本章构成了一个过渡点。在下一章中，我们将关注更广泛的概念问题，在随后的章节中，我们将探讨一些在开始构建实际应用程序时需要知道的相关 XQuery 标准。

## 7.4 问题与练习

使用以下问题来复习您对材料的掌握情况，或与同学讨论：

- 1. 如果在 XQuery 中使用一对引号构造字符串，请列出四种拼接字符串的方法。
- 2. 你可能出于什么原因选择使用字符串连接运算符而不是 `fn:concat()`？
- 3. `fn:concat()` 和 `fn:string-join()` 之间有什么区别？
- 4. `fn:string-join()` 的单参数版本和双参数版本之间有什么区别？
- 5. 你可能出于什么原因选择使用字符串构造函数语法，而不是构造（和/或连接）字符串的其他方式？
- 6. 什么是 XQuery 序列？序列有哪些属性？
- 7. 空字符串 ("")

尝试以下练习以扩展您对材料的掌握：

- 1. 使用 `fn:string-join()` 编写一个用户定义函数，从字符串序列创建一个包含列表的短语，例如国家列表；项目之间应用逗号和空格分隔，并且“and”应位于最后一项之前。（如果你在第六章的此练习中使用了不同的方法，你更喜欢哪种方法？）
- 2. 如果你了解 JavaScript 或另一种你可能希望在 XQuery 中生成的语言，请使用字符串构造函数语法输出该语言的代码。
- 3. 使用 `fn:count()` 函数计算序列 `((), "Iran", "Syria", (), "Yemen")` 中的项目数量。这与序列 `("Iran", "Syria", "", "Yemen")` 中的项目数量相比如何？差异的原因是什么？
- 4. 从书架上拿一本有多位作者的书，使用 XML 数据结构 `<book><title>XQuery for Humanists</title><book/>` 构建一本图书信息列表的映射。将修订后的新映射绑定到变量 `$book`。使用映射查找运算符然后使用函数语法从该映射中检索标题。现在将这本书的一位作者作为 author 条目添加到映射中，并检索它。尝试添加第二个 author 条目，使用第二位作者的姓名。添加两个具有相同键的条目时是否遇到问题？（提示：更改第二个 author 条目的键可能会有所帮助。）为什么添加两个具有相同键的条目会出现问题？现在，将修订后的 author 条目封装在一个 authors 映射中。现在如何检索每位作者？将每位作者的姓名更改为两个条目，surname 和 given-name。尝试使用映射查找运算符和 `map:find()` 函数检索每位作者的 surname。使用 `map:size()` 函数计算 authors 条目中的条目数量。使用 `map:keys()` 检索 authors 条目内的条目名称。
- 5. 你将如何将作者姓名表示为数组，而不是单独的映射条目？使用函数语法和查找运算符语法检索每位作者。使用 `array:size()` 函数计算作者数量。
- 6. 将上面 `$book` 示例中的 authors 条目更改为使用数组作为其值，而不是单独的映射条目。创建另一个
