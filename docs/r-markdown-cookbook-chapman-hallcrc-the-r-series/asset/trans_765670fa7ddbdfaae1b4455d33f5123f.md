
![](img/50df2e4cd922aed887181e4d3351916e_72_0.png)

图 4.3：一个吃豆人动画。

该动画的图像格式是 GIF，这种格式非常适合 HTML 输出，但在 LaTeX 中直接支持 GIF 并不简单。这就是为什么如果你阅读的是本书的 PDF 或印刷版，在图 4.3 中只能看到两个静态图像帧。如果你阅读本书的在线版，就会看到真正的动画。

动画可以在 PDF 中工作，但有两个前提条件。第一，你必须加载 LaTeX 包 animate[^7]（如何加载见第 6.4 节）。第二，你只能使用 Acrobat Reader 查看动画。然后代码块选项 `fig.show = "animate"` 将使用 animate 包创建动画。下面是一个示例：

[^7]: https://ctan.org/pkg/animate

````markdown
---
title: Animations in PDF
output:
  pdf_document:
    extra_dependencies: animate
---
The animation below can only be viewed in Acrobat Reader.
```{r, fig.show='animate'}
for (i in 1:2) {
  pie(c(i %% 2, 6), col = c('red', 'yellow'), labels = NA)
}
```
````

动画中图像帧之间的时间间隔可以通过代码块选项 `interval` 设置。默认情况下，`interval = 1`（即一秒）。

R 包 animation（Xie, 2018）包含几个动画示例，用于说明统计计算中的方法和思想。gganimate 包（Pedersen and Robinson, 2020）允许我们基于 ggplot2（Wickham et al., 2019）创建平滑动画。这两个包都可以与 R Markdown 配合使用。

## 4.15 创建图表

有许多独立的程序（例如 Graphviz）可用于生成图表和流程图，但在 Rmd 文档的 R 代码块中直接管理它们可能更容易。

虽然 R 有多个不同的可用包，但我们只会简要介绍 DiagrammeR 包（Iannone, 2020），并在最后提及其他包。你可以在 https://rich-iannone.github.io/DiagrammeR/ 找到 DiagrammeR 的完整文档。在本节中，我们将介绍基本用法，以及如何在图表中使用 R 代码。

### 4.15.1 基本图表

DiagrammeR 提供了为多种不同绘图语言构建图的方法。我们将在本节展示一个 Graphviz 示例，但你也可以使用纯 R 代码配合 DiagrammeR 创建图和图表。

RStudio IDE 原生支持 Graphviz（`.gv`）和 mermaid（`.mmd`）文件。在 RStudio 中编辑这些类型的文件具有语法高亮的优势。RStudio 还允许你通过点击工具栏上的“预览”按钮来预览图表。图 4.4 是一个简单的流程图示例，其中四个矩形代表四个步骤，由下面的代码生成：

```r
DiagrammeR::grViz("digraph {
  graph [layout = dot, rankdir = TB]

  node [shape = rectangle]
  rec1 [label = 'Step 1. Wake up']
  rec2 [label = 'Step 2. Write code']
  rec3 [label = 'Step 3. ???']
  rec4 [label = 'Step 4. PROFIT!']

  # edge definitions with the node IDs
  rec1 -> rec2 -> rec3 -> rec4
}",
height = 500)
```

有大量控件可用于定义节点形状、颜色、线条类型，并添加额外参数。

### 4.15.2 向图中添加参数

Graphviz 替换允许将 R 表达式混入 Graphviz 图规范中，而不会牺牲可读性。如果你用 `@@` 指定替换，必须确保该替换有有效的 R 表达式。这些表达式放在脚注中，并且它们的求值结果必须是 R 向量对象。`@@` 表示法后面紧跟一个数字，该数字应对应 R 表达式脚注的编号。图 4.5 展示了在图表中嵌入并求值 R 代码的示例。

[^8]: 根据你的背景，本节对 DiagrammeR 的介绍可能带有偏向性。如果你对这个包感兴趣，请参阅其官方文档。

第 1 步：醒来

第 2 步：写代码

第 3 步：？？？

第 4 步：获利！

图 4.4：展示程序员白日梦的图表。

```r
DiagrammeR::grViz("
digraph graph2 {

  graph [layout = dot, rankdir = LR]

  # node definitions with substituted label text
  node [shape = oval]
  a [label = '@@1']
  b [label = '@@2']
  c [label = '@@3']
  d [label = '@@4']

  a -> b -> c -> d
}
[1]: names(iris)[1]
[2]: names(iris)[2]
[3]: names(iris)[3]
[4]: names(iris)[4]
",
height = 100)
```

![](img/50df2e4cd922aed887181e4d3351916e_76_0.png)

图 4.5：使用来自 R 的参数输入的图表。

### 4.15.3 用于制作图表的其他包

你也可以查看以下用于创建图表的包：**nomnoml**（Luraschi et al., 2020）、**diagram**（Soetaert, 2017）、**dagitty**（Textor and van der Zander, 2016）、**ggdag**（Barrett, 2020）和 **plantuml**（https://github.com/rkrug/plantuml）。

## 4.16 转义特殊字符

有些字符在 Markdown 语法中有特殊含义。如果你想原样保留这些字符，就必须对它们进行转义。例如，一对下划线包围文本通常会使文本变为斜体。如果你想保留原样的下划线而不是斜体文本，就需要转义这些下划线。转义特殊字符的方法是在它前面加一个反斜杠，例如，我这里不想要 \_斜体文本\_。同样，如果 # 并不表示章节标题，你可以写 \# 这不是标题。

正如第 4.12 节所述，一连串空白字符会被渲染为单个常规空格。如果你想按字面渲染一连串空格，就需要对每个空格进行转义，例如，保持 social\ \ distance。当一个空格被转义后，它会转换为“不换行空格”，这意味着该行不会在这个空格处换行，例如，Mr.\ Dervieux。

## 4.17 注释掉文本

在源文档中注释掉文本很有用，这些文本不会显示在最终输出文档中。为此，我们可以使用 HTML 语法 `<!-- your comment -->`。注释不会显示在任何输出格式中。

注释可以跨单行或多行。这对你撰写草稿内容可能很有用。

如果你使用 RStudio，可以使用键盘快捷键 Ctrl + Shift + C（macOS 上为 Command + Shift + C）注释掉一行文本。

## 4.18 在目录中省略标题

如果你不希望某些章节标题包含在目录中，可以给标题添加两个类：unlisted 和 unnumbered。例如：

```markdown
# Section heading {.unlisted.unnumbered}
```

请注意，此功能至少需要 Pandoc 2.10。你可以通过 `rmarkdown::pandoc_version()` 检查 Pandoc 版本。如果版本低于 2.10，可以安装较新版本（见第 1.1 节）。

## 4.19 将所有代码汇总到附录（*）

除非目标读者在阅读报告时对计算细节非常感兴趣，否则你可能不希望报告中显示源代码块。为此，你可以设置代码块选项 `echo = FALSE` 来隐藏源代码，这样读者就不会被用于计算的程序代码分散注意力。然而，为了可重复研究，源代码仍然很重要。有时读者可能希望在读完报告后验证计算的正确性。在这种情况下，一个好的做法是将所有代码块保留在报告正文中，并在文档末尾（例如附录中）显示它们。

有一种简单的方法可以提取文档中的所有代码块，并使用代码块选项 `ref.label` 和函数 `knitr::all_labels()` 将它们合并到一个代码块中，例如：

````markdown
# Appendix: All code for this report
```{r ref.label=knitr::all_labels(), echo=TRUE, eval=FALSE}
```
````

如果你不熟悉代码块选项 `ref.label`，请阅读第 14.1.3 节。

函数 `knitr::all_labels()` 返回文档中所有代码块标签的向量，因此 `ref.label = knitr::all_labels()` 表示将所有源代码块提取到这个代码块中。借助代码块选项 `echo = TRUE`（显示代码）和 `eval = FALSE`（不执行这个特定代码块，因为所有代码之前都已执行过），你可以在一个代码块中显示所有源代码的副本。

由于 `ref.label` 可以是任意代码块标签组成的字符向量，你当然可以筛选这些标签，以决定在代码附录中显示代码块的子集。下面是一个示例（感谢 Ariel Muldoon），它排除了标签 setup 和 get-labels：

````markdown
```{r get-labels, echo = FALSE}
labs = knitr::all_labels()
labs = setdiff(labs, c("setup", "get-labels"))
```

```{r all-code, ref.label=labs, eval=FALSE}
```
````

你也可以使用 `knitr::all_labels()` 的参数来筛选代码块。例如，你可以使用 `knitr::all_labels(engine == "Rcpp", echo == FALSE)` 获取所有使用 Rcpp 引擎（`engine == "Rcpp"`）且未在文档中显示（`echo = FALSE`）的代码块。如果你想精确控制哪些代码块显示在附录中，可以在某些代码块上使用特殊代码块选项 `appendix = TRUE`，并使用 `ref.label = knitr::all_labels(appendix == TRUE)` 获取这些代码块的标签。

[^9]: https://yihui.org/en/2018/09/code-appendix/

## 4.20 通过 Pandoc Lua 过滤器操作 Markdown（*）

从技术上讲，本节可能稍微进阶，但一旦你了解 Markdown 内容如何被转换为 Pandoc 抽象语法树（AST），你就能用名为 Lua 的编程语言操作任何 Markdown 元素。

基本上，当 Pandoc 读取 Markdown 文件时，内容会被解析为 AST。
