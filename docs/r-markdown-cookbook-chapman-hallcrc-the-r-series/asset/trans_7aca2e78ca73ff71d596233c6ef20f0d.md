

```
1 + 1
if (TRUE) {
  2 + 2
}
...
```

第三个示例是关于如何自动为任何输出块添加行号，包括源代码块、文本输出、消息、警告和错误。我们在第 5.7 节中提到过如何使用 `attr.source` 和 `attr.output` 等代码块选项来添加行号。在这里，我们想使用单个代码块选项（本示例中的 `numberLines`）来控制我们要添加行号的块。

```
knitr::opts_hooks$set(
  numberLines = function(options) {
    attrs <- paste0("attr.", options$numberLines)
    options[attrs] <- lapply(options[attrs], c, ".numberLines")
    options
  }
)
knitr::opts_chunk$set(
  numberLines = c(
    "source", "output", "message", "warning", "error"
  )
)
```

基本上，选项钩 `numberLines` 会将属性 `.numberLines` 追加到输出块，而通过 `opts_chunk$set()` 设置的代码块选项 `numberLines` 则确保该选项钩会被执行。

有了上述设置，你可以在代码块上使用代码块选项 `numberLines` 来决定其哪些输出块会带有行号，例如 `numberLines = c(' source ', ' output ')`。指定 `numberLines = NULL` 将完全移除行号。

你可能会好奇这种方法与直接设置代码块选项有何不同，例如，就像我们在第 5.7 节中所做的那样，只需 `knitr::opts_chunk$set(attr.source = ' .numberLines ')`。在这里使用选项钩的优势在于，它们只会将属性 `.numberLines` 追加到代码块选项，这意味着它们不会覆盖现有的代码块属性值，例如，下面代码块的源代码块将带有行号（在上述设置下），且行号从第二行开始：

```
...{r, attr.source='startFrom="2"'}
# this comment line will not be numbered
1 + 1
...
```

这等同于：

```
...{r, attr.source=c('startFrom="2"', '.numberLines')}
# this comment line will not be numbered
1 + 1
...
```

## 输出钩（*）

使用 **knitr** 包，你可以控制代码块输出的每一部分，例如源代码、文本输出、消息和图表。这种控制是通过“输出钩”实现的。输出钩是一系列函数，它们将一段输出作为输入（通常是字符向量），并返回要写入输出文档的字符向量。目前这可能不太容易理解，但希望下面的小示例能让你更清楚地了解这个思路，该示例解释了简单代码块的输出是如何通过 **knitr** 的输出钩呈现的。

考虑包含一行代码的以下代码块：

```
``` {r}
1 + 1
```
```

**knitr** 评估代码块后，会得到两个输出元素，两者都存储为字符串：源代码 "1 + 1" 和文本输出 "[1] 2"。这些字符串将由代码块钩进一步处理，以生成所需的输出格式。例如，对于 Markdown 文档，**knitr** 会将源代码包裹在带有语言名称的围栏代码块中。这是通过源钩完成的，该钩大致如下所示：

```
# for the above case, 'x' is a character string '1 + 1'
function(x, options) {
  # the little 'r' here indicates the language name
  paste(c("```", x, "```"), collapse =
```

同样，文本输出由输出钩处理，该钩大致如下所示：

```
function(x, options) {
paste(c("", x,, collapse =
}
```

因此，上述代码块的最终输出是：

```
...r
1 + 1
...
[1] 2
...
```

实际的钩比上述两个函数更复杂，但思路是相同的。你可以通过 `get()` 方法从对象 `knit_hooks` 获取实际钩，例如：

```
# for meaningful output, the code below should be
# executed *inside* a code chunk of a knitr document
knitr::knit_hooks$get("source")
knitr::knit_hooks$get("output")
# or knitr::knit_hooks$get(c('source', 'output'))
```

除非你真正有兴趣为 **knitr** 包做出贡献，否则我们不建议你阅读这些内置钩的源代码。如果你感兴趣，这些代码可以在 https://github.com/yihui/knitr/tree/master/R 中命名为 hooks-*.R 形式的脚本中找到（例如，hooks-md.R 包含 R Markdown 文档的钩）。作为 **knitr** 用户，通常只需知道如何利用内置钩创建自定义输出钩即可。你将在本章的几个示例中学习这一点，我们在下面展示基本思路。

自定义输出钩通过 `knit_hooks` 的 `set()` 方法注册。由于该方法会覆盖现有的默认钩，我们建议你保存现有钩的副本，以自己的方式处理输出元素，并将结果传递给默认钩。通常的语法是：

```
# using local() is optional here (we just want to avoid
# creating unnecessary global variables like 'hook_old')
local({
hook_old <- knitr::knit_hooks$get("NAME") # save the old hook
knitr::knit_hooks$set(NAME = function(x, options) {
# now do whatever you want to do with x, and pass the
# new x to the old hook
hook_old(x, options)
})
})
```

这里，NAME 是钩的名称，可以是以下值之一：

- source: 处理源代码。
- output: 处理文本输出。
- warning: 处理警告（通常来自 `warning()`）。
- message: 处理消息（通常来自 `message()`）。
- error: 处理错误消息（通常来自 `stop()`）。
- plot: 处理图表文件路径。
- inline: 处理内联 R 表达式的输出。
- chunk: 处理整个代码块的输出。
- document: 处理整个文档。

钩函数中参数 x 的含义在上述列表中有说明。对于钩的 options 参数，它表示当前代码块的代码块选项（作为列表）。例如，如果你在代码块上设置了 `foo = TRUE`，可以在钩中通过 `options$foo` 获取其值。options 参数对 inline 和 document 钩不可用。

输出钩让你对代码块和文档输出的每一部分拥有终极控制权。与通常具有预定义用途的代码块选项相比，输出钩可以强大得多，因为它们是用户定义的函数，你可以在函数中做任何你想做的事情。

### 12.1 隐藏源代码

有时我们可能不希望在报告中完整显示源代码。例如，某行代码中可能包含密码。我们在第 11.7 节中提到过，你可以使用代码块选项 `echo` 来选择显示 R 代码中的哪些表达式（例如，通过 `echo = 2` 显示第二个表达式）。在本节中，我们提供了一种更灵活的方法，不需要你指定表达式的索引。

基本思路是向代码中添加一个特殊注释（例如 `# SECRET!!`）。当在代码行中检测到此注释时，你将省略该行。下面是使用源钩的完整示例：

```
---
title: Using the 'source hook to hide certain lines of code'
---
```

首先，我们设置一个“source”钩，以排除末尾包含字符串 `# SECRET!!` 的代码行。

```
{r, include=FALSE}
local({
  hook_source <- knitr::knit_hooks$get('source')
  knitr::knit_hooks$set(source = function(x, options) {
    x <- x[!grepl('# SECRET!!$', x)]
    hook_source(x, options)
  })
})
```

现在我们可以测试新钩了。当你编译此文档时，你将看不到带有特殊注释 `# SECRET!!` 的行。

```
{r}
1 + 1 # normal code to be displayed
# please use your real username and password
auth <- httr::authenticate("user", "passwd")
auth <- httr::authenticate("yihui", "horsebattery") # SECRET!!
httr::GET("http://httpbin.org/basic-auth/user/passwd", auth)
```

上述源钩中的关键部分是这一行，它通过 `grepl()` 在源代码向量 `x` 中匹配尾随注释 `# SECRET!!` 并排除匹配项：

```
x <- x[!grepl("# SECRET!!$", x)]
```

准确地说，上述钩将排除包含尾随注释 `# SECRET!!` 的整个表达式，而不是单独的行，因为 `x` 实际上是 R 表达式向量。例如，对于下面的代码块：

