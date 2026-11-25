

使用 **blastula** 包（Iannone 和 Cheng, 2020），您可以将 Rmd 文档渲染到电子邮件正文并发送电子邮件。要将 Rmd 文档渲染为电子邮件，该文档需要使用输出格式 blastula::blastula_email，

```
---
title: Weekly Report
output: blastula::blastula_email
---

Dear Boss,

Below is an analysis of the 'iris' data:

---
summary(iris)
plot(iris[, -5])
---

Please let me know if it is not boring enough.

Sincerely,
John
```

此 Rmd 文档应通过函数 blastula::render_email() 渲染，输出可以传递给 blastula::smtp_send()，它将发送电子邮件。请注意，smtp_send() 需要电子邮件服务器以及您的凭据。

如果您使用 RStudio Connect，可以在 https://solutions.rstudio.com/examples/blastula-overview/ 找到更多示例，包括自动化、条件化和参数化电子邮件。

## knitr 的代码块和包选项

**knitr** 包提供了大量代码块选项，用于自定义代码块的几乎所有组件，例如源代码、文本输出、图表和代码块的语言。它还提供了一些包级选项，用于自定义编织过程。本附录描述了 **knitr** 中可用的所有代码块选项和包选项。这些选项的默认值在列表项中用括号括起来。

### A.1 代码块选项

代码块选项写在代码块标题中。代码块标题的语法取决于文档格式，例如，对于 .Rnw 文档（R + LaTeX），代码块标题使用 `<<>>=` 编写，而对于 .Rmd 文档，代码块标题使用 `` ```{r} `` 编写。以下示例主要针对 R Markdown 文档，但在大多数情况下，代码块选项可以与任何文档格式一起使用。

代码块选项以 tag=value 的形式编写，如下所示：

```
```{r, my-chunk, echo=FALSE, fig.height=4, dev='jpeg'}
```
```

一个特殊的代码块选项是代码块标签（例如，上述示例中的 my-chunk）。只有代码块标签不需要标签（即，您只需提供值）。如果您偏好 tag=value 形式，也可以显式使用代码块选项 `label`，例如，

```
```{r, label='my-chunk'}
```
```

文档中每个代码块的代码块标签被假设是唯一的。这对于缓存和图表文件名尤其重要，因为这些文件名基于代码块标签。没有标签的代码块将被分配类似 unnamed-chunk-i 的标签，其中 i 是一个递增数字。

您可以使用 `knitr::opts_chunk$set()` 更改文档中代码块选项的默认值。例如，您可以将此内容放在文档的第一个代码块中：

```
```{r, setup, include=FALSE}
knitr::opts_chunk$set(
  comment = "", fig.width = 6, fig.height = 6
)
```
```

以下是关于代码块选项的更多提示：

- 1. 代码块标题必须写在一行上。您不能换行。

- 2. 尽量避免在代码块标签和路径中使用空格、句点（.）和下划线（_）。如果需要分隔符，建议使用连字符（-）代替。例如，setup-options 是一个好的标签，而 setup.options 和 chunk 1 是不好的；fig.path = 'figures/mcmc-' 是图表输出的好路径，而 fig.path = 'markov chain/monte carlo' 是不好的。

- 3. 所有选项值必须是有效的 R 表达式。您可以将它们视为传递给函数参数的值。

- 例如，接受字符值的选项必须加引号，例如，results = 'asis' 和 out.width = '\\\\textwidth'（请记住，反斜杠需要双反斜杠）。

- 理论上，代码块标签也应该加引号。但是，为了方便起见，如果您没有加引号，它会自动加引号（例如，`{r, 2a}` 将被解析为 `{r ,'2a'}`）。

- 只要是有效的 R 代码，您可以编写任意复杂的表达式。

以下是 knitr 中代码块选项的列表，记录格式为“选项：（默认值；值类型）”。

### A.1.1 代码求值

- eval: (TRUE; 逻辑值或数值) 是否求值代码块。它也可以是一个数值向量，用于选择要求值的 R 表达式，例如，eval = c(1, 3, 4)

将求值第一个、第三个和第四个表达式，而 eval = - (4:5) 将求值除第四个和第五个以外的所有表达式。

### A.1.2 文本输出

- echo: (TRUE; 逻辑值或数值) 是否在输出文档中显示源代码。除了 TRUE/FALSE（显示/隐藏源代码）之外，我们还可以使用数值向量来选择要在代码块中回显的 R 表达式，例如，echo = 2 : 3 表示仅回显第 2 个和第 3 个表达式，而 echo = -4 表示排除第 4 个表达式。

- results: ('markup'; 字符) 控制如何显示文本结果。请注意，此选项仅适用于普通文本输出（不包括警告、消息或错误）。可能的值如下：

- markup: 根据输出格式，使用适当的环境对文本输出进行标记。例如，对于 R Markdown，如果文本输出是字符串 "[1] 1 2 3"，knitr 产生的实际输出将是：

```
[1] 1 2 3
```

在这种情况下，results='markup' 表示将文本输出放在围栏代码块（''）中。

- asis: 原样写入文本输出，即将原始文本结果直接写入输出文档，不带任何标记。

```
```{r, results='asis'}
cat("I'm raw **Markdown** content.\n")
```
```

- hold: 保留代码块中的所有文本输出片段，并在代码块末尾一次性输出。

- hide（或 FALSE）: 隐藏文本输出。

- collapse: (FALSE; 逻辑值) 如果可能，是否将一个代码块中的所有源代码和输出块合并为一个块（默认情况下，它们写入单独的块）。此选项仅适用于 Markdown 文档。

- warning: (TRUE; 逻辑值) 是否在输出中保留警告（由 warning() 生成）。如果为 FALSE，所有警告将打印到控制台而不是输出文档。它也可以接受数值作为索引，以选择要包含在输出中的警告子集。请注意，这些值引用警告本身的索引（例如，3 表示“此代码块抛出的第三个警告”），而不是允许发出警告的表达式的索引。

- error: (TRUE; 逻辑值) 是否保留错误（来自 stop()）。默认情况下，即使出现错误，代码求值也不会停止！如果我们希望在出现错误时停止，需要将此选项设置为 FALSE。请注意，R Markdown 已将此默认值更改为 FALSE。当代码块选项 include = FALSE 时，knitr 会在出错时停止，因为在这种情况下很容易忽略潜在错误。

- message: (TRUE; 逻辑值) 是否保留由 message() 发出的消息（类似于 warning 选项）。

- include: (TRUE; 逻辑值) 是否将代码块输出包含在输出文档中。如果为 FALSE，则不会向输出文档写入任何内容，但代码仍会被求值，如果代码块中有任何图表，仍会生成图表文件，因此您可以稍后手动插入图表。

- strip.white: (TRUE; 逻辑值) 是否删除输出中源代码块开头或结尾的空行。

- class.output: (NULL; 字符) 要添加到文本输出块的类名向量。此选项仅适用于 R Markdown 中的 HTML 输出格式。例如，使用 class.output = c('foo', 'bar')，文本输出将放置在 <pre class="foo bar"> </pre> 中。

- class.message/class.warning/class.error: (NULL; 字符) 类似于 class.output，但应用于 R Markdown 输出中的消息、警告和错误。有关 class.source 的信息，请参见第 A.1.3 节，它同样适用于源代码块。

- attr.output/attr.message/attr.warning/attr.error: (NULL; 字符) 类似于上面的 class.* 选项，但用于为 Pandoc 指定任意围栏代码块属性；class.* 是 attr.* 的特殊应用，例如，class.source = 'numberlines' 等效于 attr.source = 'numberlines'，但 attr.source 可以接受任意属性值，例如，attr.source = c('.numberlines', 'startFrom="11"')。

- render: (knitr::knit_print; function (x, options, ...)) 用于打印代码块中可见值的函数。传递给此函数第一个参数（即 x）的值是代码块中每个表达式求值得到的值。当前代码块选项列表传递给参数 options。此函数预期返回一个字符串。有关更多信息，请查看关于自定义代码块的包 vignette。

