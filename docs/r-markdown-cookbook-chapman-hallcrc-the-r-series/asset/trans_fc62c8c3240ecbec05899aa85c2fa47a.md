

在输出中。内联表达式消失了，因为它被替换为空字符串。然而，这只是第一步。要在输出中逐字显示内容，Markdown 的语法是将其包装在代码块中（缩进四个空格或使用反引号围栏）。如果你想查看上面的输出，这将是实际的源代码：

```
...
```{r, eval=TRUE}
1 + 1
...
```
```

为什么是四个反引号？这是因为你必须使用至少 N+i 个反引号来包裹 N 个反引号。

## 5.6.1 逐字显示内联表达式

有多种方法可以逐字显示内联表达式。第一种方法是在 `r` 之后中断内联表达式，例如，

```
This will show a verbatim inline R expression r
1+1`` in the output.
```

在输出文档中，你应该看到：

> 这将在输出中显示逐字的内联 R 表达式 `r 1+1`。

这个技巧之所以有效，有两个原因：(i) 对 Markdown 解析器来说，单个换行通常等同于一个空格（相比之下，两个连续的换行意味着开始一个新段落）；(ii) knitr 要求在 `r` 后面有一个空格才能解析它；如果缺少空格，它将不被视为内联表达式。

显示逐字内联 R 表达式的另一种方法是将 R 代码包装在 `knitr::inline_expr()` 中，例如，

```
This will show a verbatim inline R expression
`` `r knitr::inline_expr("1+1")` `` in the output.
```

我推荐第二种方法，因为第一种或多或少是一种利用 Markdown 语法和 knitr 解析器的技巧。

## 5.7 代码块行号

你可以通过块选项 `attr.source = ".numberLines"` 为源代码块添加行号，或通过 `attr.output = ".numberLines"` 为文本输出块添加行号（有关这些选项的更多信息，请参见第 11.13 节），例如，

```
::: {r, attr.source='.numberLines'}
if (TRUE) {
  x <- 1:10
  x + 1
}
:::
```

输出为：

```
1  if (TRUE) {
2    x <- 1:10
3    x + 1
4  }
```

请注意，对于 HTML 输出，你必须选择 Pandoc 提供的语法高亮主题，这意味着输出格式的 highlight 选项不应为 default 或 textmate。你可以使用帮助页面 `?rmarkdown::html_document` 上列出的其他值作为该选项，例如，

```
output:
  html_document:
    highlight: tango
```

对于 bookdown 的 gitbook 输出格式，你可能需要稍微调整 CSS，以便行号能正确显示在代码左侧。以下是本书中使用的内容（如果你发现行号离左边距太近，请将 left 值增大，例如 -0.2em）：

```
pre.numberSource code > span > a:first-child:before {
  left: -0.3em;
}
```

对于 revealjs 的 `revealjs_presentation` 输出格式（El Hattab 和 Allaire, 2017），你也可能需要调整 CSS。

```
.reveal pre code {
  overflow: visible;
}
```

如果你不知道如何将自定义 CSS 样式应用于 HTML 输出，请参见第 7.1 节。

你也可以通过 `startFrom` 属性指定起始编号，例如，

```
::: {r, attr.source='.numberLines startFrom="5"'}
if (TRUE) {
1:10
}
:::
```

目前 Word 输出不支持行号。

## 5.8 多列布局（*）

Pandoc 的 Markdown 支持幻灯片的多列布局，但不支持其他类型的文档。在这个配方中，我们展示如何在普通 HTML 文档和 LaTeX 文档中使用多列布局。这个配方受到 Atsushi Yasumoto 针对 knitr 问题 https://github.com/yihui/knitr/issues/1743 的解决方案的启发。

如果你只需要考虑 HTML 输出，这个配方会简单得多，因为通过 CSS 将 HTML 元素并排排列相对简单。如果你只需要将代码块的文本输出并排排列，会更简单。以下是第一个示例：

```
---
output: html_document
---

::: {r attr.source="style='display:inline-block;'", collapse=TRUE}
1:10 # a sequence from 1 to 10
10:1 # in the reverse order
:::
```

CSS 属性 `display: inline-block` 表示输出代码块（即 HTML 中的 `<pre>` 标签）应显示为内联元素。默认情况下，这些块显示为块级元素（即 `display: block;`）并将占据整行。块选项 `collapse = TRUE` 表示文本输出将合并到 R 源代码块中，因此源代码及其文本输出将放在同一个 `<pre>` 块中。

如果你想在 HTML 输出中将任意内容并排排列，可以使用 Pandoc 的 Div。“Div”这个名称来自 HTML 标签 `<div>`，但你可以将其解释为任意块或容器。Div 以三个或更多冒号开始和结束（例如，`:::`）。冒号更多的 Div 可以包含冒号较少的 Div。围栏 Div 的一个重要且有用的特性是你可以向其附加属性。例如，你可以将 CSS 属性 `display: flex;` 应用于外部容器，以便内部容器并排放置：

```
---
output: html_document
---

::: {style="display: flex;"}
::: {}
Here is the **first** Div.

:::{.r}
str(iris)
:::

:::

::: {}
And this block will be put on the right:

:::{.r}
plot(iris[, -5])
:::

:::

:::
```

在上面的示例中，外部 Div（`:::`）包含两个 Div（`:::`）。你当然可以在内部添加更多 Div。要了解非常强大的 CSS 属性 `display: flex;`（CSS Flexbox）的更多信息，你可以阅读 https://css-tricks.com/snippets/css/a-guide-to-flexbox/ 上的指南。CSS Grid（`display: grid;`）也非常强大，也可以在上面的示例中使用。如果你想尝试，可以将 `display: flex;` 更改为 `display: grid; grid-template-columns: 1fr 1fr; grid-column-gap: 10px;`。如果你想了解更多关于网格布局的信息，请参见 https://css-tricks.com/snippets/css/complete-guide-grid/ 上的指南。

如果你希望布局同时适用于 HTML 和 LaTeX 输出，则会更棘手。下面我们展示了一个完整示例，适用于 HTML 文档、LaTeX 文档和 Beamer 演示文稿：

```
---
output:
  html_document:
    css: columns.css
  pdf_document:
    keep_tex: true
    includes:
      in_header: columns.tex
  beamer_presentation:
    keep_tex: true
    includes:
      in_header: columns.tex
---
```

### 两列

以下是一个包含三个并排子 Div 的 Div。中间的 Div 是空的，只是为了在左侧和右侧 Div 之间增加更多空间。

```
::::: {.cols data-latex=""}
::: {.col data-latex="(0.55\textwidth)"}
```{r, echo=FALSE, fig.width=5, fig.height=4}
par(mar = c(4, 4, .2, .1))
plot(cars, pch = 19)
```
:::

::: {.col data-latex="(0.05\textwidth)"}
<!-- an empty Div (with a white space), serving as a column separator -->
:::

::: {.col data-latex="(0.4\textwidth)"}
The figure on the left-hand side shows the 'cars' data.
```

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.

:::
:::::::

![](img/50df2e4cd922aed887181e4d3351916e_98_0.png)

左侧图表显示 cars 数据。

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.

图 5.3：适用于 HTML、LaTeX 和 Beamer 输出的两列布局。

图 5.3 显示了输出。在这个示例中，我们使用了带有类 `.cols` 的外部 Div 和三个带有类 `.col` 的内部 Div。对于 HTML 输出，我们引入了外部 CSS 文件 `columns.css`，在其中对外部 Div 应用了 Flexbox 布局，以便内部 Div 可以并排放置：

```
.cols {display: flex; }
```

对于 LaTeX 输出（`pdf_document`），我们必须将存储在 `columns.tex` 中的一些脏技巧引入 LaTeX 前言，以定义 LaTeX 环境 `cols` 和 `col`：

