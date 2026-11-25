

这是你的报告。

```{r, include=FALSE}
# copy the R logo to the current directory
file.copy(file.path(R.home("doc"), "html", "logo.jpg"), '.')
```

示例输出如图 6.1 所示。

一种不需要特殊 LaTeX 包（titling）的替代方法是，直接使用 Markdown 语法将图像插入到标题字段中。例如：

![](img/50df2e4cd922aed887181e4d3351916e_104_0.png)

图 6.1：LaTeX 标题页上的徽标。

```
title:|
![](logo.jpg) {width=1in}
```

在这种情况下，你不需要在第一个示例的 YAML 前置元数据中使用 header-includes 字段。请注意，虽然你看不到它们，但在 ![](logo.jpg) {width=1in} 后面有两个尾随空格，这在 Markdown 中表示换行（参见第 4.12 节）。如果没有换行，图像和标题会在同一行，这可能不是你想要的。

## 6.4 包含其他 LaTeX 包

使用其他 LaTeX 包可以实现文档样式的广泛自定义。此外，一些包（如 **kableExtra**（Zhu, 2019））可能具有 LaTeX 依赖项，以便 R 包能够正常工作。与 R 类似，我们需要在 R Markdown 文档中加载包，然后才能使用它们的函数。

### 6.4.1 加载 LaTeX 包

我们可以使用 pdf_document YAML 设置中的 extra_dependencies 选项来加载其他 LaTeX 包。这样我们就可以提供一个要在中间 LaTeX 输出文档中加载的 LaTeX 包列表，例如，

```
---
title: "Using more LaTeX packages"
output:
pdf_document:
  extra_dependencies: ["bbm", "threeparttable"]
---
```

如果在加载包时需要指定选项，可以在列表中添加第二级，并将选项作为列表提供，例如，

```
output:
pdf_document:
  extra_dependencies:
    caption: ["labelfont={bf}"]
    hyperref: ["unicode=true", "breaklinks=true"]
    fmodern: null
```

对于熟悉 LaTeX 的人来说，这相当于以下 LaTeX 代码：

```
\usepackage[labelfont={bf}]{caption}
\usepackage[unicode=true, breaklinks=true]{hyperref}
\usepackage{fmodern}
```

与第 6.1 节中介绍的 includes 参数相比，使用 extra_dependencies 参数的优势在于你不需要包含外部文件，因此你的 Rmd 文档可以是自包含的。

## 6.4.2 示例包

LaTeX 拥有庞大的社区，通过综合 TeX 归档网络³（CTAN）提供了超过 4,000 个包。以下是你可以考虑在报告中使用的一些 LaTeX 包示例：

- pdfpages⁴：在文档中包含外部 PDF 文档的完整 PDF 页面。
- caption⁵：更改标题副标题的外观。例如，你可以将图形标题设为斜体或粗体。
- fancyhdr⁶：更改所有页面的页眉样式。

[^3]: https://ctan.org
[^4]: https://ctan.org/pkg/pdfpages
[^5]: https://ctan.org/pkg/caption
[^6]: https://ctan.org/pkg/fancyhdr

## 6.5 控制图形位置

与 LaTeX 的一个常见挫折是图形和表格的位置。与 Microsoft Word 等文字处理器不同，在文字处理器中，图形会直接放置在用户指定的位置，而 LaTeX 会尝试将图形放置在不违反某些排版规则的位置。这样做时，图形可能会漂浮到远离文本中引用位置的地方。本节将解释浮动环境（如图形）的工作原理的一些背景信息，并提供几个自定义其行为的选项。

### 6.5.1 浮动环境

默认情况下，带有标题的图形在 LaTeX 中使用 figure 环境生成。例如，Pandoc 会将包含图像的以下 Markdown 代码转换为

```
![This is a figure.](images/cool.jpg)
```

为以下 LaTeX 代码：

```
\begin{figure}
\includegraphics{images/cool.jpg}
\caption{This is a figure.}
\end{figure}
```

figure 环境是一个浮动环境。你可以在 https://en.wikibooks.org/wiki/LaTeX/Floats,_Figures_and_Captions 上阅读关于浮动的详细描述。简而言之，浮动用作无法跨页分割的内容（如表格和图形）的容器。如果图形或表格无法容纳在当前页面剩余的空间中，LaTeX 会尝试将其放置在下一页的顶部。如果图形足够高，它可能会占据整个下一页，即使还有几行文本的空间。该行为可以通过 \begin{figure} 后方方括号中的不同位置说明符来控制，例如 \begin{figure} [b]。以下是可能说明符的列表：

- h：在此处放置浮动，即大约在源文本中出现的同一点。
- t：页面顶部。
- b：页面底部。
- p：放置在仅用于浮动的特殊页面上。
- !：覆盖 LaTeX 用于确定“良好”浮动位置的内部参数。
- H：将浮动精确放置在 LaTeX 代码中的位置。这需要 float 包（\usepackage{float}）。

这些说明符可以组合使用，例如，! b 强制 LaTeX 将图形放置在页面底部。默认行为是 tbp。也就是说，LaTeX 会尝试将图形放置在页面顶部，然后放置在页面底部，最后放置在单独的页面上。

### 6.5.2 防止图形浮动

许多用户最初都希望防止图形在文档中浮动，以复制传统文字处理器的行为。为此，我们首先必须加载 LaTeX 包 float。可以通过在 YAML 中包含以下行来实现：

```
output:
pdf_document:
  extra_dependencies: ["float"]
```

我们可以使用代码块选项 fig.pos 来控制浮动行为。选项值 ! H 将防止文档中任何浮动。我们可以通过在 R Markdown 文档的第一个代码块中包含以下行，为文档设置默认行为，使所有代码块都具有此设置：

```
knitr::opts_chunk$set(fig.pos = "!H", out.extra = "")
```

一般来说，我们不建议用户强制 LaTeX 停止浮动图形。此解决方案是应读者要求包含在本书中的，<sup>7</sup> 但当 LaTeX 无法浮动图形时，可能会有一些严重的副作用。

<sup>7</sup>相关的 Stack Overflow 问题已被浏览超过 45,000 次：https://stackoverflow.com/q/16626462/559676。

### 6.5.3 强制浮动前移

强制所有浮动保持的一种替代方法是强制文本中的浮动前移。这可以消除一个常见问题，即图形在相关文本出现之前显示在页面顶部。这可能会破坏报告的阅读流程。我们可以使用 **flafter** LaTeX 包强制图形始终出现在文本之后，如下所示：

```
output:
pdf_document:
extra_dependencies: ["flafter"]
```

### 6.5.4 调整 LaTeX 放置规则（*）

LaTeX 自己的浮动放置参数可能会阻止你认为完全“合理”的放置——它们臭名昭著地保守。这些默认值显示在表 6.1 中。

为了鼓励 LaTeX 不要移动你的图形，我们可以更改这些默认设置。我们可以在 LaTeX 前置文件中包含以下内容，减少页面所需的最小文本量，并为浮动留出更多空间：

**表 6.1：** 默认 LaTeX 浮动设置。

| 命令 | 描述 | 默认值 |
|---|---|---|
| topfraction | 页面顶部浮动的最大比例 | 0.7 |
| bottomfraction | 页面底部浮动的最大比例 | 0.3 |
| textfraction | 页面文本的最小比例 | 0.2 |
| floatpagefraction | 应包含浮动的页面最小比例 | 0.5 |
| topnumber | 页面顶部浮动的最大数量 | 2 |
| bottomnumber | 页面底部浮动的最大数量 | 1 |
| totalnumber | 页面上浮动的最大数量 | 3 |

```
\renewcommand{\topfraction}{.85}
\renewcommand{\bottomfraction}{.7}
\renewcommand{\textfraction}{.15}
\renewcommand{\floatpagefraction}{.66}
\setcounter{topnumber}{3}
\setcounter{bottomnumber}{3}
\setcounter{totalnumber}{4}
```

如果我们已将这些行添加到 .tex 文件中，可以使用第 6.1 节介绍的方法将此文件包含在 LaTeX 文档的前言中。

## 6.6 LaTeX 子图形

有时你可能希望在单个图形环境中包含多个图像。子图形允许我们通过在单个环境中排列多个图像并为每个图像提供自己的子标题来实现这一点。

子图形需要 LaTeX 包 **subfig**。我们可以通过 pdf_document 输出中的 extra_dependencies YAML 选项加载它。例如：

```
---
output:
  pdf_document:
    extra_dependencies: "subfig"
---
```

要将代码块中的所有图表排列为子图形，必须使用代码块选项 fig.cap（整个图形环境的标题）和 fig.subcap（子图形标题的字符向量）。为了获得最佳输出，你还可以使用以下选项：

- fig.ncol：子图形的列数。默认情况下，所有图表都排列在单行中。你可以将它们分成多行。

