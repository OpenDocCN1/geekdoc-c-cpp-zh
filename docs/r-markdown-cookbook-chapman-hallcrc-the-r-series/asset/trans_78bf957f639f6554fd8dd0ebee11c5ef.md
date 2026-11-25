

你也可以使用 sass 引擎，Sass 语法与 SCSS 语法略有不同，例如，

```sass
::: {.sass}
$font-stack: "Comic Sans MS", cursive, sans-serif
$primary-color: #00FF00

.book.font-family-1
  font: 100% $font-stack
  color: $primary-color
:::
```

如果你正在阅读本节的 HTML 版本，你会注意到本页面的字体已更改为 Comic Sans，这可能会让你感到惊讶，但请不要惊慌——你并没有中风。

sass/scss 代码块通过 sass::sass() 函数编译。目前你可以通过代码块选项 engine.opts 自定义 CSS 代码的输出样式，例如 engine.opts = list(style = "expanded")。默认样式为 "compressed"。如果你不确定这意味着什么，请参阅帮助页面 ?sass::sass_options 并查找 output_style 参数。

https://bookdown.org/yihui/rmarkdown-cookbook/eng-sass.html
https://twitter.com/andrewheiss/status/12504388044542361600

## 16 管理项目

当你处理较大的项目或报告时，可能不希望将所有文本和代码都放在一个 R Markdown 文档中，而是将其组织在较小的单元中。本章介绍了如何组织与 R Markdown 相关的多个文件的技巧。

### 16.1 调用外部 R 脚本

如果你的 R Markdown 文档包含大量代码，可以考虑将部分代码放在外部 R 脚本中，并通过 `source()` 或 `sys.source()` 运行这些脚本，例如，

```{r, include=FALSE}
source("your-script.R", local = knitr::knit_global())
# or sys.source("your-script.R", envir = knitr::knit_global())
```

我们建议你在 `source()` 中显式使用参数 `local`，或在 `sys.source()` 中显式使用 `envir`，以确保代码在正确的环境中求值，即 `knitr::knit_global()`。它们的默认值可能不是合适的环境：你可能会在错误的环境中创建变量，并惊讶地发现某些对象在后续代码块中找不到。

接下来，在 R Markdown 文档中，你可以使用这些脚本中创建的对象（例如，数据对象或函数）。这种方式不仅能让你的 R Markdown 文档更加整洁，还能让你开发 R 代码更加方便（例如，使用纯 R 脚本调试 R 代码通常比在 R Markdown 中更容易）。

请注意，我们在上面的示例中使用了 `include = FALSE`，因为我们只想执行脚本而不显示任何输出。如果你确实需要输出，可以移除此代码块选项，或使用第 11.7 节中的选项来有选择地隐藏或显示不同类型的输出。

### 16.2 将外部脚本读入代码块

第 16.1 节中 source() 方法的一个缺点是，默认情况下你无法看到源代码。你可以使用 source(..., echo = TRUE)，但源代码不会被正确语法高亮。此外，你需要小心 source() 的 local 参数，如第 16.1 节所述。本节介绍了一种不存在这些问题的替代方法。

基本上，当你有一个或多个外部脚本时，可以读取它们并将内容传递给代码块的 code 选项。code 选项可以接受一个字符向量，并将其视为代码块的内容。下面我们展示几个示例。

- code 选项可以接受一个源代码的字符向量。例如：

```{r, code=c(' + l', 'if (TRUE) plot(cars)')}
```

- 你也可以读取外部文件：

```{r, code=xfun::read_utf8('your-script.R')}
```

- 你可以读取任意数量的脚本：

```{r, include=FALSE}
read_files <- function(files) {
  unlist(lapply(files, xfun::read_utf8))
}
```

```{r, code=read_files(c('one.R', 'two.R'))}
```

你也可以读取其他语言的脚本。有关如何在 R Markdown 中使用其他语言，请参见第 15 章。以下是一些非 R 代码的更多示例。

- 读取 Python 脚本：

```{python, code=xfun::read_utf8('script.py')}
```

- 读取 C++ 文件：

```{Rcpp, code=xfun::read_utf8('file.cpp')}
```

使用 code 选项，你可以在喜欢的编辑器中开发复杂代码，并将其读入 R Markdown 文档的代码块中。

## 16.3 从外部脚本读取多个代码块（*）

在第 16.2 节中，我们介绍了一种将代码读入单个代码块的方法。本节介绍了一种从外部脚本读取多个代码块的方法。关键是你需要在脚本中为代码添加标签，并在 R Markdown 文档的代码块中使用相同的标签，以便外部脚本中的代码可以通过函数 knitr::read_chunk() 映射到代码块。要在脚本中为一段代码添加标签，请在 ### --- 之后写上标签（可选，你可以在该行末尾添加一系列破折号）。一个脚本可以包含多个带标签的代码块，例如，

```
### ---- test-a -------
1 + 1

### ---- test-b -------
if (TRUE) {
  plot(cars)
}
```

我们假设上面脚本的文件名为 test.R。在 R Markdown 文档中，我们可以通过 knitr::read_chunk() 读取它，并使用带标签的代码块中的代码，例如，

读取外部脚本：

```{r, include=FALSE, cache=FALSE}
knitr::read_chunk('test.R')
```

现在我们可以使用代码，例如，

```{r, test-a, echo=FALSE}
```

```{r, test-b, fig.height=4}
```

请注意，我们使用 knitr::read_chunk() 主要是为了其副作用，因此请确保调用此函数的代码块未被缓存（有关解释，请参见第 11.4 节）。

与第 16.1 节和第 16.2 节中介绍的方法一样，此方法也为你提供了在独立环境中开发代码的灵活性。

## 16.4 子文档（*）

当你觉得 R Markdown 文档太长时，可以考虑将其拆分为较短的文档，并通过代码块选项 child 将它们作为子文档包含在主文档中。child 选项接受一个子文档路径的字符向量，例如，

```{r, child=c('one.Rmd', 'two.Rmd')}
```

由于 knitr 代码块选项可以接受任意 R 表达式的值，child 选项的一个应用是有条件地包含文档。例如，如果你的报告包含一个附录，其中包含老板可能不感兴趣的技术细节，你可以使用一个变量来控制是否将此附录包含在报告中：

如果此报告是给老板阅读的，请将 'BOSS_MODE' 改为 'TRUE'：

```{r, include=FALSE}
BOSS_MODE <- FALSE
```

有条件地包含附录：

```{r, child=if (!BOSS_MODE) 'appendix.Rmd'}
```

或者，如果你正在撰写一场尚未进行的足球比赛的新闻报道，你可以根据比赛结果包含不同的子文档，例如 child = if (winner == 'brazil') 'brazil.Rmd' else 'germany.Rmd'。一旦比赛（德国对阵巴西）结束，你就可以发布报告。

编译子文档的另一种方法是使用函数 knitr::knit_child()。你可以在 R 代码块或内联 R 表达式中调用此函数，例如，

```{r, echo=FALSE, results='asis'}
res <- knitr::knit_child('child.Rmd', quiet = TRUE)
cat(res, sep = '\n')
```

函数 knit_child() 返回一个编织输出的字符向量，我们可以使用 cat() 和代码块选项 results = 'as-is' 将其写回主文档。

你甚至可以将子文档用作模板，并使用不同的参数反复对其调用 knit_child()。在下面的示例中，我们使用 mpg 作为响应变量，mtcars 数据中的其余每个变量作为解释变量来运行回归。

```{r, echo=FALSE, results='asis'}
res <- lapply(setdiff(names(mtcars), 'mpg'), function(x) {
  knitr::knit_child(text = c(
    '## Regression on "', x, '"',
    '',
    '```{r}',
    'lm(mpg ~ ., data = mtcars[, c("mpg", x))]',
    '```'
    ''),
    envir = environment(), quiet = TRUE)
})
cat(unlist(res), sep = '\n')
```

为了使上述示例自包含，我们使用了 knit_child() 的 text 参数

