

## 16.7 R 包 vignettes

如果你有开发 R 包的经验，或者你的项目需要为项目中编写的自定义函数提供清晰的文档和严格的测试，你可以考虑将项目组织为一个 R 包。如果你不知道如何创建 R 包，可以在 RStudio IDE 中轻松入门：点击菜单 文件 -> 新建项目，并将项目类型选择为 R 包。

使用 R 包来管理项目有很多好处。例如，你可以将数据集放在 data/ 文件夹中，在 R/ 目录下编写 R 代码，生成文档（例如，使用 roxygen2 包（Wickham et al., 2014））到 man/ 目录，并向 test/ 添加单元测试。说到 R Markdown 报告，你可以将它们编写为位于 vignettes/ 下的包 vignette。在 vignette 中，你可以加载数据集并调用包中的函数。当你构建包（通过命令 R CMD build 或 RStudio）时，vignette 将被自动编译。

在 R Markdown 中创建包 vignette，最简单的方法是通过 RStudio 菜单 文件 -> 新建文件 -> R Markdown -> 从模板（参见图 16.4）。然后从 rmarkdown 包中选择“包 vignette”，你将得到一个 vignette 模板。修改模板的标题、作者和其他元数据后，你就可以开始编写报告内容了。

或者，你可以安装 usethis 包（Wickham and Bryan, 2020），并使用其函数 `usethis::use_vignette()` 来创建 vignette 骨架。以下是包 vignette 的 YAML 前置元数据通常的样子：

![](img/50df2e4cd922aed887181e4d3351916e_288_0.png)

图 16.4 在 RStudio 中创建包 vignette。

```
---
title: "Vignette Title"
author: "Vignette Author"
output: rmarkdown::html_vignette
vignette: >
  %\VignetteIndexEntry{Vignette Title}
  %\VignetteEngine{knitr::rmarkdown}
  %\VignetteEncoding{UTF-8}
---
```

请注意，你需要同时在 title 字段和 \VignetteIndexEntry{} 命令中更改 vignette 标题。除了 vignette 中的上述信息外，你还需要在包的 DESCRIPTION 文件中完成两件事：

- 1. 在 DESCRIPTION 文件中指定 VignetteBuilder: knitr。
- 2. 在 DESCRIPTION 中添加 Suggests: knitr, markdown。

vignette 的输出格式不必是 HTML。它也可以是 PDF，因此你也可以使用 output: pdf_document。任何其他生成 HTML 或 PDF 的输出格式也可以，例如 beamer_presentation 和 tufte::tufte_html。但是，目前，R 只识别 HTML 和 PDF vignette。

## 16.8 R 包中的 R Markdown 模板

第 16.7 节中的图 16.4 说明了从 rmarkdown 包中检索可编辑的“包 vignette (HTML)”模板的过程。此 R Markdown 文件已预填充 R 包 vignette 所需的适当元数据。

同样，任何包都可以包含 R Markdown 模板，包用户可以通过 RStudio IDE（如图所示）或使用 rmarkdown::draft() 函数在任何平台上访问这些模板。

### 16.8.1 模板用例

模板是共享自定义结构、样式和内容的有用方式。这种“在野外”的优秀示例有很多。

许多模板通过预填充 YAML 元数据来添加结构和样式。我们已经通过 rmarkdown 包的“包 vignette (HTML)”模板看到了一个示例。同样，rmdformats 包（Barrier, 2020）提供了一些模板，这些模板将不同的自定义样式函数传递给 output 选项。

其他模板演示了包所需的文档结构。例如，pagedown 包（Xie et al., 2020）包含用于海报、简历和其他页面布局的众多模板。同样，xaringan 包的“忍者演示”模板（Xie, 2020f）演示了许多不同幻灯片格式选项的语法。

模板还可以演示包的功能和语法。例如，flexdashboard 包（Iannone et al., 2020）和 learnr 包（Schloerke et al., 2020）都包含带有代码块的模板，这些代码块分别调用包中的函数来创建示例仪表板或教程。

同样，模板还可以包含样板内容。例如，**rticles** 包（Allaire et al., 2020）提供了许多此类模板，以使 R Markdown 输出符合不同学术期刊所需的样式和内容指南。样板内容在组织环境中也很有用，例如团队生成季度报告。

### 16.8.2 模板设置

**usethis** 包（Wickham and Bryan, 2020）提供了一个用于创建模板的有用函数。运行 `usethis::use_rmarkdown_template("Template Name")` 将自动创建所需的目录结构和文件（你应提供自己的模板名称）。

如果你希望手动设置模板，请在 inst/rmarkdown/templates 目录下创建一个子目录。在此目录中，你需要保存至少两个文件：

- 1. 一个名为 `template.yaml` 的文件，它为 RStudio IDE 提供基本元数据，例如模板的人类可读名称。至少，此文件应包含 name 和 description 字段，例如，

```
name: Example Template
description: What this template does
```

如果你希望在选择模板时创建新目录，可以包含 `create_dir: true`。如果你的模板依赖于其他资源，这很有用。例如，**learnr** 包模板² 设置了 `create_dir: true`，而 **flexdashboard** 包模板³ 使用默认值 `create_dir: false`。你可以尝试在 RStudio 中打开这两个模板，以注意到不同的用户提示。

²https://github.com/rstudio/learnr/blob/master/inst/rmarkdown/templates/tutorial/template.yaml
³https://github.com/rstudio/flexdashboard/blob/master/inst/rmarkdown/templates/flex_dashboard/template.yaml

- 2. 保存在 `skeleton/skeleton.Rmd` 下的 R Markdown 文档。这可以包含你希望放入 R Markdown 文档的任何内容。

可选地，`skeleton` 文件夹还可以包含模板使用的其他资源，如样式表或图像。这些文件将与模板一起加载到用户的计算机上。

有关构建自定义 R Markdown 模板的更多详细信息，请参阅 RStudio Extensions⁴ 网站和《R Markdown 权威指南》（Xie et al., 2018）中的文档模板章节⁵。

⁴https://rstudio.github.io/rstudio-extensions/rmarkdown_templates.html
⁵https://bookdown.org/yihui/rmarkdown/document-templates.html

## 16.9 使用 bookdown 编写书籍和长篇报告

**bookdown** 包（Xie, 2020c）旨在创建由多个 R Markdown 文档组成的长篇文档。例如，如果你想写一本书，可以在各自的 Rmd 文件中编写每个章节，并使用 **bookdown** 将这些 Rmd 文件编译成一本书。

对于 RStudio 用户，最简单的入门方式是通过 IDE 创建一个 **bookdown** 项目：选择 文件 -> 新建项目 -> 新建目录 -> 使用 bookdown 的图书项目，如图 16.5 所示。

如果你不使用 RStudio，或者更喜欢从控制台操作，可以通过调用函数 `bookdown::bookdown_skeleton('your-bookdir')` 来获得相同的结果。

为了演示用法，我们在同一目录中提供了一个由三个文件组成的最小示例：

```
directory
|- index.Rmd
|- 01-intro.Rmd
|- 02-analysis.Rmd
```

![](img/50df2e4cd922aed887181e4d3351916e_292_0.png)

图 16.5 在 RStudio 中创建 bookdown 项目。

下面我们展示每个文件的内容并说明其作用。

- *index.Rmd*:

```
---
title: "A Minimal bookdown Project"
site: bookdown::bookdown_site
output: bookdown::gitbook
---

# Preface {-}

Some content
```

第一个文件通常称为 index.Rmd。它应该是你提供 YAML 前置元数据的唯一 Rmd 文件。它还应包含特殊的 YAML 字段 site: bookdown::bookdown_site，以便 rmarkdown 知道使用 bookdown 构建所有 Rmd

