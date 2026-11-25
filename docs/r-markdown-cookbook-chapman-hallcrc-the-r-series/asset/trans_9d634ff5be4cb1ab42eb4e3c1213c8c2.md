
remotes::install_github("noamross/redoc")

安装该包后，你可以使用输出格式 redoc::redoc：

```
---
output: redoc::redoc
---
```

### 管理样式

- 加粗
- 副标题
- 细微强调
- 细微引用
- 表格（使用前隐藏）
- 表格 3D 效果 1（使用前隐藏）
- 表格 3D 效果 2（使用前隐藏）
- 表格 3D 效果 3（使用前隐藏）
- 表格题注
- 表格经典 1（使用前隐藏）

表格预览（使用前隐藏）：
+正文
字体：(亚洲) +正文 (Cambria)，(默认) +正文 (Cambria)，左对齐
行距：单倍，段后：
10 磅，孤行/寡行控制

图 8.3：修改 Word 文档中表格的样式。

此输出格式会生成一个 Word 文档，该文档实际上存储了原始的 Rmd 文档，因此该 Word 文档可以转换回 Rmd。Word 中的修订将转换为使用 Critic-Markup 语法（http://criticmarkup.com）书写的文本。例如，{++ important ++} 表示在文本中插入单词“important”。

你可以通过函数 redoc::dedoc() 将 redoc::redoc 生成的 Word 文档转换为 Rmd，例如，redoc::dedoc("file.docx") 将生成 file.Rmd。在此过程中，你可以通过 track_changes 参数决定如何处理 Word 中的修订，例如，你可以接受或拒绝更改，或将修订转换为 CriticMarkup。我们建议使用 track_changes = 'criticmarkup'，以避免修订被永久丢失。

编辑 Word 文档时，你应该编辑那些 _不是_ 由 R Markdown 中的代码块或内联 R 表达式自动生成的部分。例如，如果表格是由代码块中的 knitr::kable() 自动生成的，你绝不能编辑该表格，因为当你通过 dedoc() 将 Word 转换为 Rmd 时，此类更改会丢失。为避免意外编辑代码块自动生成的结果，你可以在 redoc::redoc 格式中将选项 high_tight_outputs 设置为 true，这意味着自动输出将在 Word 中以背景色高亮显示。你应该告诉你的协作者，他们不应触碰 Word 文档中这些高亮显示的部分。

再次说明，**redoc** 包仍处于实验阶段，目前其未来尚不明确，因此这里的介绍有意保持简短。如有疑问，我们建议你阅读其在 GitHub 上的文档。

### 8.3 设置单个元素的样式

由于 Markdown 的简洁性，你可以将一些全局样式应用到 Word 文档（见第 8.1 节），但要为单个元素设置样式并不简单，例如更改某个单词的颜色，或使某个段落居中。

David Gohel 继续致力于让在 R 中处理 Office 文档更加容易，于 2018 年开始开发 **officedown** 包（Gohel and Ross, 2018），该包旨在将一些 **officer**（Gohel, 2020b）功能引入 R Markdown。截至撰写本文时，该包仍处于实验阶段，尽管其初始版本已发布在 CRAN 上。你可以从 CRAN 或 GitHub 安装它：

```
# install from CRAN
install.packages("officedown")
# or GitHub
remotes::install_github("davidgohel/officedown")
```

安装该包后，你需要在 R Markdown 文档中加载它，例如，

```{r, setup, include=FALSE}
library(officedown)
```

**officedown** 包中有一个输出格式 rdocx_document，它默认基于 rmarkdown::word_document，并具有其他一些功能，例如为表格和图形设置样式。

**officedown** 包允许你通过 **officer** 包为特定的 Word 元素设置样式。例如，你可以通过函数 officer::fp_text() 创建样式，并通过内联 R 表达式 ftext() 将该样式应用到一段文本：

---
title: Style text with officedown
output:
  officedown::rdocx_document: default
---

```{r}
library(officedown)
library(officer)
ft <- fp_text(color = 'red', bold = TRUE)
```

# 测试
**officedown** 包是
`r ftext('awesome', ftr=

除了 officer 中的函数外，officedown 还允许你使用一些特殊的

HTML 注释来执行 **officer** 任务。例如，函数 officer::block_pour_docx() 可用于将外部 Word 文档导入当前文档；或者，你也可以在 R Markdown 中使用 HTML 注释：

```
<!---BLOCK_POUR_DOCX{file: 'my-file.docx'}--->
```

这等价于内联 R 表达式：

```
`r block_pour_docx(file = 'my-file.docx')`
```

你还可以使用 **officedown** 和 **officer** 做以下事情：

- 插入分页符。

- 将内容放入多栏布局。

- 更改段落设置。

- 插入目录。

- 更改节的方向（横向或纵向）。

要了解更多关于 **officedown** 的信息，请查看其文档：https://davidgohel.github.io/officedown/。

## 9 多种输出格式

R Markdown 的一个主要优势是，它可以从单一源文件创建多种输出格式，这个源文件可以是一个或多个 Rmd 文档。例如，本书就是用 R Markdown 编写的，并编译为两种格式：用于打印的 PDF 和用于在线版本的 HTML。

有时，让代码块的某个输出元素适用于所有输出格式可能很有挑战性。例如，在 HTML 输出中使用一条 CSS 规则（`img { border-radius: 50%; }`）创建圆角圆形图像极其简单，但在 LaTeX 输出中就不那么简单（通常需要涉及 TikZ 图形）。

有时，某个输出元素就是不可能适用于所有输出格式。例如，你可以使用 **gifski** 包（Ooms, 2018）（见第 4.14 节）轻松创建 GIF 动画，它在 HTML 输出中会完美运行，但如果不额外处理 GIF 文件并使用额外的 LaTeX 包，就无法将这样的动画嵌入 LaTeX 输出。

本章提供了一些可适用于多种格式的示例。如果某个功能仅适用于特定输出格式，我们将向你展示如何根据输出格式有条件地启用或禁用它。

### 9.1 LaTeX 或 HTML 输出

LaTeX 和 HTML 是两种常用的输出格式。函数 `knitr::is_latex_output()` 会告诉你输出格式是否为 LaTeX（包括 Pandoc 输出格式 latex 和 beamer）。类似地，函数 `knitr::is_html_output()` 会告诉你输出格式是否为 HTML。默认情况下，以下 Pandoc 输出格式被视为 HTML 格式：markdown、epub、html、html4、html5、revealjs、s5、slideous 和 slidy。如果你不认为某个 Pandoc 格式是 HTML，可以使用 `excludes` 参数将其排除，例如，

```
# do not treat markdown as an HTML format
knitr::is_html_output(excludes = "markdown")
## [1] FALSE
```

如果某个输出元素只能在 LaTeX 或 HTML 中生成，你可以使用这些函数有条件地生成它。例如，当表格在 PDF 页面上太大时，你可以将表格放在较小字号的 LaTeX 环境中，但这样的 LaTeX 环境当然不适用于 HTML 输出，因此不应包含在 HTML 输出中（如果你想调整 HTML 输出的字号，可以使用 CSS）。下面是一个完整示例：

```
---
title: Render a table in a tiny environment
output:
pdf_document: default
html_document: default
---
```{r, setup, include=FALSE}
knitr::opts_chunk$set(echo = FALSE)
options(knitr.table.format = function() {
  if (knitr::is_latex_output()) 'latex' else 'pandoc'
})
```
The LaTeX environment `tiny` is only generated for LaTeX output.
```{r, include=knitr::is_latex_output()}
knitr::asis_output('\\n\\n\\begin{tiny}' )
```
```{r}
knitr::kable(mtcars)
```
```{r, include=knitr::is_latex_output()}
knitr::asis_output('\\end{tiny}\\n\\n')
```
By comparison, below is the table with the normal font size.
```{r}
knitr::kable(mtcars)
```
```

上面示例中的关键是代码块选项 include = knitr::is_latex_output()。也就是说，环境 \begin{tiny} \end{tiny} 仅在输出格式为
