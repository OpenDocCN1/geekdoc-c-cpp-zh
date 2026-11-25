

- out.width：单个图表的输出宽度。通常你会将其设置为 100% 除以列数。例如，如果你有两个图表，out.width 选项应小于或等于 50%，否则图表可能会超出页面边距。

下面是一个示例：

```
---
output:
  pdf_document:
    extra_dependencies: "subfig"
---
```

```{r, fig.cap='Figure 1', fig.subcap=c('(a)', '(b)', '(c)')}
plot(1:10)
plot(cars, pch = 19)
boxplot(Sepal.Width ~ Species, data = iris)
```

输出如图 6.2 所示。为简单起见，我们在上述示例的代码块头中省略了一些代码块选项，包括 fig.ncol = 2、out.width = "50%"、fig.align = "center" 以及实际的长标题。

(a) 一个展示 1 到 10 数字的乏味散点图。

(b) 另一个针对 cars 数据的散点图，带有实心点。

(c) iris 数据的箱线图。

图 1：来自单个代码块的多个图表。

图 6.2：包含多个子图的图表环境示例。

## 6.7 渲染包含 Unicode 字符的文档

如果遇到如下错误：

```
! Package inputenc Error:
Unicode char \u8: not set up for use with LaTeX.
```

这可能意味着你正在使用默认的 LaTeX 引擎 pdflatex 将（中间 .tex）文档渲染为 PDF，而它无法处理文档中的某些 Unicode 字符。如果是这种情况，你可以切换到 xelatex 或 lualatex，例如，

```
output:
  pdf_document:
    latex_engine: xelatex
```

你也可以更改其他文档输出格式的 LaTeX 引擎，尤其是基于 pdf_document 的格式，例如 bookdown::pdf_document2 和 tufte::tufte_handout，例如，

```
output:
  bookdown::pdf_document2:
    latex_engine: lualatex
  tufte::tufte_handout:
    latex_engine: xelatex
```

## 6.8 生成 LaTeX 片段

如果你主要使用纯 LaTeX 文档，可能仍然会发现 R Markdown 很有用。有时，使用 R Markdown 编写并将文档转换为 LaTeX 片段（可包含在其他 LaTeX 文档中）可能更方便。

当将 Rmd 文档渲染为 LaTeX 时，它会生成包含 \documentclass{}、\begin{body} 和 \end{body} 的完整 LaTeX 文档。LaTeX 片段基本上就是完整 LaTeX 文档的正文部分。要渲染 LaTeX 片段，可以使用 latex_fragment 输出格式，例如，

```
---
output: latex_fragment
---
```

这将渲染一个 .tex 文件，例如，foo.Rmd 将渲染为 foo.tex，你可以使用 \input{foo.tex} 将此片段包含在另一个 LaTeX 文档中。

## 6.9 添加自定义页眉和页脚

LaTeX 宏包 fancyhdr 提供了多个命令来自定义文档的页眉和页脚行。有关更完整的指南，请参阅 https://ctan.org/pkg/fancyhdr 上的完整文档。

首先，必须加载该宏包。然后可以更改页眉样式，例如，

```
\usepackage{fancyhdr}
\pagestyle{fancy}
```

该宏包提供三种不同的接口，但我们将使用 \fancyhead 和 \fancyfoot 命令。格式语法为 \fancyhead[selectors]{output text}，其中 selectors 指定我们希望自定义的页眉部分。我们可以对页面定位符使用以下选择符：

- E 用于偶数页
- O 用于奇数页
- L 用于左侧
- C 用于中心
- R 用于右侧

例如，\fancyhead[LE, RO]{你的姓名} 会在偶数页的页眉左侧和奇数页的页眉右侧打印文本“你的姓名”。我们可以将其与其他 LaTeX 命令结合使用，以从文档中提取每页的详细信息：

- \thepage：当前页码。
- \thechapter：当前章号。
- \thesection：当前节号。
- \chaptername：英文单词“Chapter”，或当前语言中的等效词，或作者通过重新定义该命令指定的文本。
- \leftmark：当前顶级结构的名称和编号（大写字母）。
- \rightmark：当前次顶级结构的名称和编号（大写字母）。

下面是一些示例 LaTeX 代码，你可以使用第 6.1 节介绍的方法将其添加到导言区中：

```
\usepackage{fancyhdr}
\pagestyle{fancy}
% center of header
\fancyhead[CO, CE]{Your Document Header}
% center of footer
\fancyfoot[CO, CE]{And this is a fancy footer}
% page number on the left of even pages and right of odd pages
\fancyfoot[LE, RO]{\thepage}
```

默认情况下，PDF 文档的第一页不会显示页眉和页脚。如果我们希望在首页显示页脚，必须包含一行额外的 \fancypagestyle{plain}\pagestyle{fancy}。

## 6.10 使用自定义 Pandoc LaTeX 模板 (*)

Pandoc 通过模板将 Markdown 转换为 LaTeX。模板是一个包含 Pandoc 变量的 LaTeX 文件，Pandoc 会将这些变量替换为它们的值。下面是一个仅包含单个变量 $body$ 的简单模板：

```
\documentclass{article}
\begin{document}
$body$
\end{document}
```

$body$ 的值是从 Markdown 文档正文生成的 LaTeX 代码。例如，如果 Markdown 中的正文文本是 Hello **世界**！，则 $body$ 的值将是 Hello \textbf{世界}!。

如果第 6.1、6.2 和 6.4 节的 LaTeX 自定义方法对你来说不够，你可以尝试使用自定义模板。模板允许在其中使用任意 LaTeX 代码，因此更加灵活。要使用模板，请在 pdf_document 的 template 选项中包含模板路径，例如，

```
output:
  pdf_document:
    template: my-template.tex
```

Pandoc 的默认 LaTeX 模板可在 https://github.com/jgm/pandoc/tree/master/data/templates 中找到（名为 default.latex）。如果你想创建自己的模板，可以从这个模板开始。

有关 Pandoc 变量及其含义（例如 $body$ 和 $title$）的完整列表，请参阅 https://pandoc.org/MANUAL.html#templates 中的 Pandoc 手册。你也可以使用任意自定义变量，这些变量通常从 YAML 元数据传递给模板。如果你想通过示例学习，可以查看 MonashEBSTemplates 包（https://github.com/robjhyndman/MonashEBSTemplates），该包提供了多个自定义 LaTeX 模板。这些模板位于 inst/rmarkdown/templates/*/resources/ 目录下（此处 * 表示模板名称）。例如，输出格式 MonashEBSTemplates:memo 的模板允许你在 YAML 元数据中使用 branding 变量来控制是否包含莫纳什大学的品牌标志。这是通过模板中的 if 语句实现的，其形式如下：

```
$if(branding)$
\includegraphics[height=1.5cm]{monash2}
\vspace*{-0.6cm}
$else$
\vspace*{-1cm}
$endif$
```

## 6.11 编写原始 LaTeX 代码

默认情况下，Pandoc 在将文档转换为 LaTeX 时会保留 Markdown 文档中的原始 LaTeX 代码，因此你可以在 Markdown 中使用 LaTeX 命令或环境。但是，有时你的 LaTeX 代码可能过于复杂，Pandoc 无法解析，在这种情况下，Pandoc 会将内容视为普通 Markdown。后果是特殊 LaTeX 字符可能会被转义，例如，Pandoc 可能会将反斜杠 \ 转换为 \textbackslash{}。

要确保 Pandoc 不会修改 Markdown 文档中的原始 LaTeX 代码，可以将代码包裹在带有属性 =latex 的围栏代码块中，例如，

```
::: {=latex}
\begin{tabular}{ll}
A & B \\
A & B \\
\end{tabular}
:::
```

不要忘记 latex 前面的等号，即它是 =latex 而不是 latex。此功能要求 Pandoc 版本高于 2.0（可使用 rmarkdown::pandoc_version() 检查）。

## 6.12 面向资深 LaTeX 用户 (*)

R Markdown 当然不是编写或排版文档的最佳文档格式。简单性既是它的优点也是缺点。LaTeX 功能强大得多

