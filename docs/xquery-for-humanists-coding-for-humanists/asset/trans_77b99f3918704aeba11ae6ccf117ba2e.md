

求值为“XQuery”，因为“X”是字符串中的第八个字符。

| 字母 | I | _ | l | o | v | e | _ | X | Q | u | e | r | y |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 位置 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 |

此函数的第二个签名添加了一个额外参数，即子字符串的长度，按字符数计量：

```
fn:substring($sourceString as xs:string?,
$start as xs:double,
$length as xs:double)
```

使用这种形式的函数，我们可以编写函数的另一个版本来仅提取单词“love”。在这种情况下，我们从第三个字符开始，提取四个字符的子字符串。

```
fn:substring("I love XQuery", 3, 4)
```

为同名函数编写不同签名的概念在编程术语中称为重载。虽然这个概念起初可能让人困惑，但它实际上促进了内置函数库的简洁性。如果函数不能重载，那么每个变体都必须有不同的名称，例如 substring-of-length() 用于支持 $length 参数的假设变体函数。函数的这种激增会使库变得混乱且难以导航。请记住，在规划 XQuery 程序时，要查看函数的不同签名。

内置函数库将函数划分为具有相关应用领域的类别。在向初学者教授 XQuery 时，我们通常要求学生从这些类别中选择一个——数字、字符串、布尔值、持续时间、日期和时间、节点、序列等——并尝试几个函数。让我们来看一些用于序列的函数。请记住，在 XQuery 中，通过在一组括号内用逗号分隔地连接项目来构造序列。让我们以这个城市示例序列开始探索序列函数：

```
("New York", "Paris", "Tokyo", "Buenos Aires")
```

用于处理序列的两个简单函数是 fn:head() 和 fn:tail()。前者的签名是

```
fn:head($arg as item()*) as item()?
```

用大白话说，这个函数接受任意数量项目的序列，并返回一个单一项目，该项目可能为空。换句话说，fn:head() 函数返回传给它的序列中的第一个项目。例如，

```
fn:head(("New York", "Paris", "Tokyo", "Buenos Aires"))
```

求值为 "New York"。如果你想知道为什么有两组括号，请记住我们正在向函数传递一个序列。内层括号括住序列中的项目。外层括号括住序列本身。

fn:tail() 函数与 fn:head() 相反。其签名是

```
fn:tail($arg as item()*) as item()*
```

这个函数接受一个项目序列作为参数，并返回零个或多个项目的序列。换句话说，fn:tail() 删除传给它的序列中的第一个项目并返回剩余项目。因此，

```
fn:tail(("New York", "Paris", "Tokyo", "Buenos Aires"))
```

求值为序列 ("Paris", "Tokyo", "Buenos Aires")。正如你所料，head 和 tail 函数配合使用非常方便。

如果你想查找上述序列中 Tokyo 的位置怎么办？你可以使用一个名为 fn:index-of() 的函数，它有两个签名。我们将使用这个两参数变体：fn:index-of($seq as xs:AnyAtomicType*, $search as xs:anyAtomicType) as xs:integer*。第一个参数接受一组 xs:anyAtomicType 值，这是一种包含数字、字符串、日期和其他所谓 *原子类型* 的数据类型。第二个参数是一个单一的 xs:anyAtomicType，用于指定我们要查找的序列中的项目。要在我们的序列中查找 Tokyo，我们将编写：

```
fn:index-of(("New York", "Paris", "Tokyo", "Buenos Aires"), "Tokyo")
```

我们得到 3 作为响应，因为 Tokyo 是序列中的第三个项目。请注意，XQuery 从 1 而不是 0 开始计数序列，这与许多其他编程语言不同。我们可以通过使用位置谓词过滤序列来测试我们是否得到了正确答案。

```
("New York", "Paris", "Tokyo", "Buenos Aires") [3]
```

而且，正如我们所料，我们得到了“Tokyo”作为响应。

对于比这更复杂的基于位置的过滤，请回想我们在第四章中学习过如何在谓词中使用 fn:position() 函数来针对位置序列进行过滤。要返回“New York”和“Tokyo”，我们将输入：

```
("New York", "Paris", "Tokyo", "Buenos Aires") [position() = (1, 3)]
```

fn:subsequence() 函数可用于按位置号选择序列片段。此函数的签名为 fn:subsequence($sourceSeq as item()*, $startingLoc as xs:double) as item()*。第一个参数是源序列，第二个参数是源序列中的起始位置（与上面看到的 fn:substring() 模式非常相似）。要返回“Tokyo”和“Buenos Aires”（实际上，如果序列更长，还会返回任何其他城市，请输入

```
fn:subsequence(("New York", "Paris", "Tokyo", "Buenos Aires"), 3)
```

此函数还有一个重载变体形式，带有第三个参数 $length as xs:double，即要包含在子序列中的长度（项目数）。此变体允许你将子序列长度限制为特定数量的项目。要仅返回“Paris”和“Tokyo”，请尝试

```
fn:subsequence(("New York", "Paris", "Tokyo", "Buenos Aires"), 2, 2)
```

在这里，子序列从 Paris 开始，因为它是源序列中的第二个位置。子序列随后包含两个项目（从第一个开始计数），结果为“Paris”和“Tokyo”。

我们可以继续回顾所有内置函数，但没有必要（也没有空间）逐一讲解标准库中的所有函数。归根结底，XQuery 自带许多有用的函数，你应该通过尝试每个函数来了解它们。

你使用的 XQuery 处理器还会附带所谓的扩展函数，即未内置到语言中的函数。虽然有许多内置函数，但语言设计者有意将内置函数库限制为提供某些核心操作。这为 XQuery 实现作为扩展函数提供了许多其他领域。为了促进 XQuery 实现之间 XQuery 代码的互操作性，社区团体应运而生，开发跨平台函数库。EXPath 社区提供用于访问文件系统、发送 HTTP 请求、处理二进制文件和执行加密的跨平台函数库。尽管有此类举措，但很可能始终会有特定于实现的扩展函数未能进入跨平台标准，尤其是涉及数据库索引和系统维护时。这可能看起来很混乱，但这种自由为 XQuery 实现提供了空间，以满足用户需求、进行创新并推动该领域的发展。

### 6.2 编写你自己的函数

XQuery 不会将你局限于内置函数或 XQuery 处理器提供的扩展函数。你可以编写自己的函数来扩展 XQuery 的功能。你编写的函数被恰当地称为用户定义函数。编写自己的函数提供了一种组织程序的方式。虽然你可以使用复杂的嵌套表达式系列来编写 XQuery 程序，但这通常不是个好主意，因为这会使你的代码难以阅读和理解。更好的模式是将代码分解为相互交互的较小函数，以完成你的结果。将代码封装在函数中不仅使你的程序更易于阅读，还能促进重用，因为你可以轻松地从你编写的其他程序中调用这些函数。在本节中，我们将教你编写自己的函数的基础知识。在下一节中，我们将向你展示如何使它们在其他程序中可重用，并可能在其他人编写的程序中可重用。

那么什么是用户定义函数呢？从最基本的意义上说，它是你定义签名的函数，指示它接受什么信息以及返回什么信息。当然，你还负责编写将传入信息转换为传出信息的代码。

让我们编写一个用户定义函数，它接受两个内容——标题和副标题——并返回一个结合两个标题的 TEI `<title>` 元素。例如，如果我们的函数输入为“Citizens at Last”（作为标题）和“The Woman Suffrage Movement in Texas”（作为副标题），则输出将是以下 TEI 元素。

```xml
<title type="full" xmlns="http://www.tei-c.org/ns/1.0">
  <title type="main">Citizens at Last</title>
  <title type="sub">The Woman Suffrage Movement in Texas</title>
</title>
```

我们的任务是编写一个函数，接受这些输入并生成预期的输出。

