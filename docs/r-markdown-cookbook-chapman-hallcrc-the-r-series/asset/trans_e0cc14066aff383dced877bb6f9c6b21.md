
与 Markdown 在排版方面相比，代价是需要输入更多命令。如果排版对你来说优先级更高，并且你熟悉使用各种 LaTeX 命令和环境，你可以直接使用纯 LaTeX 代码而不是 Markdown 来编写整个文档。

**knitr** 包支持多种源文档格式，包括但不限于 R Markdown。下面是将 R 代码与纯 LaTeX 代码混合的示例：

```
\documentclass{article}
\usepackage[T1]{fontenc}
\begin{document}
Here is a code chunk.
<<foo, fig.height=4>>=
1 + 1
par(mar = c(4, 4, .2, .2))
plot(rnorm(100))
@
You can also write inline expressions, e.g. $\pi=\text{Sexpr{pi}}$,
and \text{Sexpr{1.9910214e28}} is a big number.
\end{document}
```

文件名通常带有扩展名 .Rnw，例如，上面的文件是 latex.Rnw。理念是相同的，但编写 R 代码块和内联 R 表达式的语法不同。R 代码块以 <<>>= 开头（可选的代码块选项在尖括号内），以 @ 结尾。内联 R 表达式写在 \text{Sexpr{}} 中。

函数 `knitr::knit()` 可以将 Rnw 文档编译为 LaTeX (.tex) 输出文件，然后可以通过 pdflatex 等 LaTeX 工具进一步编译为 PDF。你也可以使用 `knitr::knit2pdf()` 一次性将 Rnw 编译为 PDF。如果你使用 RStudio，可以点击工具栏上的“Compile PDF”按钮。请注意，编译 Rnw 文档的默认方法是通过 Sweave，你可能希望将其更改为 **knitr**（有关如何操作，请参阅帖子 http://stackoverflow.com/q/27592837/559676）。

Rnw 文档让你拥有 LaTeX 的全部功能。如果 Markdown 中存在确实难以解决的排版问题，这可能是你的最后手段。然而，在放弃 Markdown 之前，我们想提醒你，自定义 Pandoc LaTeX 模板也可能有所帮助（参见第 6.10 节）。

## 7 HTML 输出

与 LaTeX 相比，HTML 在分页输出的排版方面可能稍弱，但在呈现结果方面要强大得多，尤其是当与 CSS 和 JavaScript 结合使用时。例如，你可以在 HTML 中嵌入交互式应用程序，并动态修改 HTML 页面的外观甚至内容。一些用于 HTML 输出的有用且简单的 CSS 和 JavaScript 技巧在 LaTeX 输出中很难（而且通常不可能）复现。

在本章中，我们将介绍增强 R Markdown HTML 输出的技术，包括如何应用自定义 CSS 规则、使用自定义 HTML 模板、样式化或折叠代码块、在选项卡中排列内容以及在 HTML 页面中嵌入文件。

## 7.1 应用自定义 CSS

我们强烈建议你学习一些 CSS 和 JavaScript，如果你希望自定义 HTML 文档的外观。**blogdown** 书籍（Xie et al., 2017）的附录 B¹ 包含 HTML、CSS 和 JavaScript 的简短教程。

¹https://bookdown.org/yihui/blogdown/website-basics.html

对于初学者来说，理解 CSS 中的选择器和规则优先级至关重要，否则你可能会困惑为什么自定义 CSS 规则没有按预期工作（它们可能优先级不足）。

要在 Rmd 文档中包含一个或多个自定义样式表，可以使用 css 选项，例如，

```
output:
html_document:
css: "style.css"
```

要包含多个样式表，可以将它们列在括号中，例如，

```
output:
html_document:
css: ["style-1.css", "style-2.css"]
```

或者，你可以使用 css 代码块将 CSS 规则直接嵌入 Rmd 文档，例如，

我们在此处嵌入一个 'css' 代码块。

```{css, echo=FALSE}
p {
font-size: 32px;
}

...
```

代码块选项 echo = FALSE 表示 CSS 代码不会在输出中原样显示，但会生成一个包含 CSS 代码的 <style> 标签到 HTML 输出文件中。

## 7.2 居中章节标题

作为第 7.1 节中提到的方法的应用，我们可以使用它来调整标题的对齐方式。例如，你可以使用以下 CSS 代码将 1 级、2 级和 3 级标题居中：

```
h1, h2, h3 {
  text-align: center;
}
```

有关如何将 CSS 应用于 Rmd 文档，请参见第 7.1 节。

## 7.3 样式化代码块和文本输出

我们可以分别使用代码块选项 class.source 和 class.output 来自定义代码块及其文本输出的样式。这些选项接受类名的字符向量（有关更多信息，请参见第 11.13 节）。例如，当 class.source = "important" 时，输出中包含代码块的 HTML 元素将具有类 important。然后你可以为该类定义 CSS 规则。2 当你想要突出显示某个代码块或其文本输出时，这很有用。

默认情况下，R Markdown 的 HTML 输出包含 Bootstrap 框架，这使得更改代码和输出的外观变得容易，因为 Bootstrap 为背景预定义了一些 CSS 类：3 "bg-primary"、"bg-success"、"bg-info"、"bg-warning" 和 "bg-danger"。

下面是一个使用代码块选项 class.source = "bg-danger" 和 class.output = "bg-warning" 的示例，你可以在图 7.1 中查看其输出。

```
---
title: Change the chunk style
output: html_document
---
```

当你对数据框进行子集化时，不一定返回数据框。例如，如果你子集化两列，你会得到一个数据框，但当你尝试子集化一列时，你会得到一个向量：

```{r class.source="bg-danger", class.output="bg-warning"}
mtcars[1:5, "mpg"]
```

为了确保我们始终得到一个数据框，我们必须使用参数 'drop = FALSE'。现在我们使用代码块选项 'class.source = "bg-success"'。

```{r df-drop-ok, class.source="bg-success"}
mtcars[1:5, "mpg", drop = FALSE]
```

2 在这种情况下，规则将以 .important 开头，因为在 CSS 中，类前面加上句点 (.)。

3 https://getbootstrap.com/docs/3.4/css/#helper-classes

当你对数据框进行子集化时，不一定返回数据框。例如，如果你子集化两列，你会得到一个数据框，但当你尝试子集化一列时，你会得到一个向量：

```
mtcars[1:5, "mpg"]
```

```
## [1] 21.0 21.0 22.8 21.4 18.7
```

为了确保我们始终得到一个数据框，我们必须使用参数 drop = FALSE 。现在我们使用代码块选项 class.source = "bg-success" 。

```
mtcars[1:5, "mpg", drop = FALSE]
```

```
##             mpg
## Mazda RX4  21.0
## Mazda RX4 Wag  21.0
## Datsun 710  22.8
## Hornet 4 Drive  21.4
## Hornet Sportabout 18.7
```

图 7.1：带有由 Bootstrap 定义的背景颜色的代码块及其文本输出。

你也可以使用任意类名并相应地定义 CSS 规则。在这种情况下，你将不得不使用第 7.1 节中提到的方法包含你的自定义 CSS 规则。下面是一个示例：

```
---
title: Assign custom classes to chunks
output: html_document
---
```

首先，我们为类 'watch-out' 定义一些 CSS 规则。

::: {css, echo=FALSE}
.watch-out {
background-color: lightpink;
border: 3px solid red;
font-weight: bold;
}
:::

然后，我们通过代码块选项 'class.source' 将类 'watch-out' 分配给代码块。

::: {r class.source="watch-out"}
mtcars[1:5, "mpg"]
:::

输出样式如图 7.2 所示。

![](img/50df2e4cd922aed887181e4d3351916e_121_0.png)

如果你希望文档中的所有代码块都使用自定义样式，可以在全局 knitr 选项中设置 class.source，例如，

```
knitr::opts_chunk$set(class.source = "watch-out")
```

你可以将多个类应用到代码块。例如，使用 class.source = c("important", "warning")，代码块将有两个类，“important”和“warning”。

如果你想要装饰代码块中的单个元素而不是整个块，你可以考虑使用 **flair** 包（Bodwin and Glanz, 2020）。使用此包，你可以用自定义样式（例如，颜色、字体大小和/或字体粗细）来突出显示代码的不同部分（如固定字符串、函数名和参数）。

## 7.4 可滚动代码块（*）

当你需要在 HTML 页面上显示大量代码和/或原始文本输出时，限制其高度可能是可取的。否则，页面可能看起来过于冗长，对于那些不想阅读代码或其文本输出详细信息的人来说，跳过这些部分会很困难。解决这个问题有多种方法。一种解决方案是在 html_document 格式中使用 code_fold 选项。该选项将在输出中折叠代码块，读者可以通过单击按钮来展开它们（有关更多详细信息，请参见第 7.5 节）。

另一种可能的解决方案是，当代码块太长时，在固定高度内使其可滚动。这可以通过 CSS 属性 max-height 和 overflow-y 实现。下面是一个完整示例，其输出见图 7.3：

```
---
title: Scrollable code blocks
output: html_document
---
```

```{css, echo=FALSE}
pre {
max-height: 300px;
overflow-y: auto;
}

pre[class] {
max-height: 100px;
}
```

我们已定义一些 CSS 规则来限制代码块的高度。现在我们可以测试这些规则是否对代码块和文本输出有效：

```{r}
# pretend that we have a lot of code in this chunk
if (1 + 1 == 2) {
# of course that is true
print(mtcars)
# we just printed a lengthy data set
}
```
