

```
\newenvironment{cots}[1][][]{}
\newenvironment{cot}[1]{\begin{minipage}{#1}\ignorespaces}(%
\end{minipage})
\ifmode\unskip\fi
\aftergroup\useignorespacesandallpars}
\def\useignorespacesandallpars#1\ignorespaces\fi(%
#1\fi\ignorespacesandallpars}
\makeatletter
\def\ignorespacesandallpars(%
\@ifnextchar\par
{\expandafter\ignorespacesandallpars\@gobble}%
{}%
}
\makeatother
```

col 环境尤其复杂，主要是因为 Pandoc 在 LaTeX 输出中为每个 Div 启动一个新段落，而我们必须删除这些新段落。否则，Divs 无法并排放置。这些技巧借鉴自 https://tex.stackexchange.com/q/179016/9128。

对于 Beamer 输出，我们在 columns.tex 中应用相同的技巧。请注意，Pandoc 已为幻灯片提供了一些特殊的 Divs，例如 ::: {.columns}、::: {.column} 和 ::: {.incremental}。由于它们已经具有特殊含义，如果您打算按照本节所述的方式将 Div 转换为 LaTeX 环境，则必须小心不要使用这些类型的 Divs。这就是为什么我们没有使用 Div 类型 columns 或 column，而是选择了 cols 和 col。

有关 fenced Divs 的更多信息，请参阅第 9.6 节。

## LaTeX 输出

对于许多作者来说，其工作的主要输出将是 PDF 报告，在这种情况下，他们可以利用 LaTeX 强大的样式功能。在本章中，我们将讨论可用于自定义 PDF 报告的方法，例如在导言区中包含 LaTeX 代码或宏包、使用自定义 LaTeX 模板、添加页眉和页脚、生成子图形，以及在文档正文中编写原始 LaTeX 代码。

不过，在开始之前，我们想提醒您注意一点。R Markdown 的一个好处是，单个源文档可以创建多种格式的文档。通过将工作针对单一输出格式进行定制，您可能会改善单一输出格式的外观和性能，但代价是牺牲这种可迁移性。这个问题不仅存在于 LaTeX，也存在于所有其他输出格式中。

### 6.1 向导言区添加 LaTeX 代码

LaTeX 文档的一般结构如下：

```
\documentclass{article}
% preamble
\begin{document}
% body
\end{document}
```

也就是说，您在 \documentclass{} 中声明文档类，在导言区中加载某些 LaTeX 宏包并在必要时设置某些选项，然后在 \begin{document} 之后开始编写文档正文。Markdown 文档大部分是文档正文。

如果要向导言区添加任何内容，必须使用 pdf_document 的 includes 选项。该选项有三个子选项：in_header、before_body 和 after_body。每个子选项接受一个或多个文件路径。在 in_header 中指定的文件将被添加到导言区。在 before_body 和 after_body 中指定的文件分别被添加到文档正文之前和之后。

例如，下面是一个将文本中的超链接转换为脚注的技巧。当 PDF 输出文档打印在纸上时，此技巧非常有用，因为读者无法在纸上点击链接（由 \href{URL}{text} 生成），但可以在脚注中看到 URL。此技巧同时显示文本和 URL。

```
% you may want to save a copy of \href before redefining it
% \let\oldhref\href
\renewcommand{\href}[2]{#2\footnote{\url{#1}}}
```

您可以将上述代码保存到任意文件名的文件中，例如 preamble.tex。然后通过以下方式将其包含在导言区中：

```
output:
pdf_document:
 includes:
 in_header: "preamble.tex"
```

对于这个特定的技巧，您不必亲自实现，只需将 YAML 选项 links-as-notes 设置为 true 即可，因为它是 Pandoc 默认 LaTeX 模板的内置功能（参见第 6.2 节）。

向导言区添加代码的另一种方法是将其直接传递给 YAML 前置元数据中的 header-includes 字段。我们将在第 6.3 节中展示一个示例。使用 header-includes 的优点是您可以将所有内容保存在一个 R Markdown 文档中。但是，如果您的报告需要生成多种输出格式，我们仍建议您使用 includes 方法，因为 header-includes 字段是无条件的，也会包含在非 LaTeX 输出文档中。相比之下，includes 选项仅应用于 pdf_document 格式。

### 6.2 LaTeX 输出的 Pandoc 选项

如果您使用 LaTeX 输出的默认 Pandoc 模板，可以设置多个选项来调整 PDF 输出文档的外观。下面列出了几个示例选项，完整列表请参见 https://pandoc.org/MANUAL.html#variables-for-latex。

```
documentclass: book
classoption:
  - twocolumn
  - landscape
papersize: a5
linestretch: 1.5
fontsize: 12pt
links-as-notes: true
```

如果您了解一些 LaTeX 知识，这些选项的含义应该很清楚。documentclass 选项设置文档类，例如 article、book 和 report 等。classoption 是传递给文档类的选项列表，例如，您可以使用 twocolumn 选项创建双栏文档，¹ 或使用 landscape 选项创建横向布局（默认是纵向布局）。papersize 选项设置纸张大小，例如 a4、paper 或 a5。linestretch 选项设置行距。fontsize 选项设置字体大小，例如 10pt、11pt 或 12pt。links-as-notes 选项将文本中的链接转换为脚注，当 PDF 打印在纸上时这很有用，因为读者无法在纸上点击链接，但可以在脚注中看到 URL。

更改字体可能稍微复杂一些。这取决于您使用的 LaTeX 引擎。如果您使用 pdflatex（通常是大多数基于 LaTeX 的输出格式的默认引擎），可以使用 fontfamily 选项选择要加载到文档中的 LaTeX 字体宏包以更改字体，例如，

```
fontfamily: accanthis
output:
  pdf_document:
    latex_engine: pdflatex
```

然后文档将使用 Accanthis 字体。² 您可以访问 https://tug.org/FontCatalogue/ 查看许多其他 LaTeX 字体宏包的列表。如果您的 LaTeX 发行版是 TinyTeX 且所需的字体宏包未安装，编译文档时应会自动安装它们（参见第 1.2 节）。

如果您使用 xelatex 或 lualatex LaTeX 引擎，可以选择本地计算机上可用的字体，而无需安装额外的 LaTeX 宏包。可以使用 mainfont、sansfont 和 monofont 等 YAML 选项分别指定主字体、无衬线字体和等宽字体，例如，

```
mainfont: Arial
output:
  pdf_document:
    latex_engine: xelatex
```

生成 Beamer 幻灯片时，也可以使用其中一些 LaTeX 选项，因为 Beamer 文档也是 LaTeX 文档。此外，Pandoc 为 Beamer 幻灯片提供了更多选项，可在 https://pandoc.org/MANUAL.html#variables-for-beamer-slides 上找到。例如，您可以通过 institute 选项指定作者单位：

```
---
output: beamer_presentation
institute: "University of Hackers"
---
```

²https://tug.org/FontCatalogue/accanthis/

### 6.3 向标题页添加徽标

我们可以使用 **titling** LaTeX 宏包来修改标题块以包含图像。下面是一个完整示例，展示如何将 R 徽标 (`logo.jpg`) 添加到标题页。图像可以是 LaTeX 支持的任何格式（例如，jpg、png 或 pdf）。

```
---
title: Adding a Logo to LaTeX Title
author: Michael Harper
date: December 7th, 2018
output: pdf_document
header-includes:
  - \\usepackage{titling}
  - \\pretitle{\begin{center}
  - \\includegraphics[width=2in,height=2in]{logo.jpg}\\LARGE\\}
  - \\posttitle{\end{center}}
---

<!--- Optionally include a page break. This will force the start of the document to the second page -->
\newpage
```

