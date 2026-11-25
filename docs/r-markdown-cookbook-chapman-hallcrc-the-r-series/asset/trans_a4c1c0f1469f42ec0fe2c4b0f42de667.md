

```
1 + 1
if ( TRUE ) {
# SECRET!!
1:10
}
```

源钩子中 x 的值为：

```
c("1 + 1", "if ( TRUE ) { # SECRET!!\\n 1:10\\n}")
```

如果你想隐藏行而不是 R 代码表达式，则需要将 x 拆分为单独的行。你可以考虑使用函数 xfun::split_lines()。钩子函数的函数体将为：

```
x <- xfun::split_lines(x) # split into individual lines
x <- x[!grepl("# SECRET!!$", x)]
x <- paste(x, collapse = "\\n") # combine into a single string
hook_source(x, options)
```

本示例展示了如何操作源代码字符串，grepl() 当然不是字符串操作的唯一选择。在第 12.2 节中，我们将展示另一个示例。

## 12.2 为源代码添加行号

在本节中，我们展示了一个定义源钩子的示例，以将行号作为注释添加到源代码中。例如，对于这个代码块：

```
...{r}
if ( TRUE ) {
x <- 1:10
x + 1
}
...
```

我们希望输出为：

```
if (TRUE) { # 1
 x <- 1:10 # 2
 x + 1 #3
} #4
```

完整示例如下：

```
---
title: Add line numbers to source code
---
We set up a ‘source’ hook to add line numbers to the source code. The numbers appear in comments at the end of each line.
`{r, include=FALSE}
local({
  hook_source <- knitr::knit_hooks$get(‘source’)
  knitr::knit_hooks$set(source = function(x, options) {
    x <- xfun::split_lines(x)
    n <- nchar(x, ‘width’)
    i <- seq_along(x) # line numbers
    n <- n + nchar(i)
    s <- knitr:::v_spaces(max(n) - n)
    x <- paste(x, s, ‘ # ‘, i, sep = ‘’, collapse = ‘\n’)
    hook_source(x, options)
  })
})
```

现在我们可以测试新的钩子。当你编译此文档时，你将在尾随注释中看到行号。

```
```{r}
if (TRUE) {
 x <- 1:10
 x + 1
}
```
```

上述示例的主要技巧在于确定每行注释前所需的空格数量，以便注释可以右对齐。该数量取决于每行代码的宽度。我们留给读者自行消化钩子函数中的代码。请注意，内部函数 `knitr:::v_spaces()` 用于生成指定长度的空格，例如：

```
knitr:::v_spaces(c(1, 3, 6, 0))
```

```
## [1] "" "" "" "" ""
```

第 5.7 节中介绍的方法可能是你实际想要为源代码添加行号的方式。语法更简洁，并且适用于源代码和文本输出块。上述源钩子技巧主要旨在向你展示使用自定义函数操作源代码的一种可能性。

## 12.3 可滚动的文本输出

在第 7.4 节中，我们展示了如何通过 CSS 限制代码块和文本输出块的高度。事实上，有一种更简单的方法，使用代码块选项 `attr.source` 和 `attr.output` 向 Markdown 输出中的围栏代码块添加 style 属性（有关这些选项的更多信息，请参见第 11.13 节）。例如，对于带有 `attr.output` 选项的这个代码块：

```
```{r, attr.output='style="max-height: 100px;"'}
1:300
```
```

其 Markdown 输出将为：

```
```r
1:300
```
{style="max-height: 100px;"}
## [1] 1 2 3 4 5 6 7 8 9 10
## [11] 11 12 13 14 15 16 17 18 19 20
## ... ...
```

然后，文本输出块将由 Pandoc 转换为 HTML：

```
<pre style="max-height: 100px;">
<code>## [1] 1 2 3 4 5 6 7 8 9 10
## [11] 11 12 13 14 15 16 17 18 19 20
## ... ...</code>
</pre>
```

要了解有关 Pandoc 围栏代码块的更多信息，请阅读其手册。

`attr.source` 和 `attr.output` 选项使我们能够为单个代码块指定最大高度。然而，语法有点笨拙，并且需要更好地理解 CSS 和 Pandoc 的 Markdown 语法。下面我们展示一个自定义输出钩子的示例，它与自定义代码块选项 `max.height` 配合使用，因此你只需设置代码块选项如 `max.height = "100px"`，而无需使用 `attr.output = ' style="max-height: 100px;" '`。在此示例中，我们只操作 `options` 参数，而不操作 `x` 参数。

```
```
---
title: Scrollable code blocks
output:
  html_document:
    highlight: tango
---
```
```

我们设置了一个输出钩子，当代码块选项 `max.height` 被设置时，向文本输出添加 `style` 属性。

```
```
```{r, include=FALSE}
options(width = 60)
local({
  hook_output <- knitr::knit_hooks$get('output')
  knitr::knit_hooks$set(output = function(x, options) {
    if (!is.null(options$max.height)) options$attr.output <- c(
      options$attr.output,
      sprintf('style="max-height: %s;"', options$max.height)
    )
    hook_output(x, options)
  })
})
```
```
```

如果没有 `max.height` 选项，你将看到完整的输出，例如：

```
```
```{r}
1:100
```
```
```

现在我们将 `max.height` 设置为 `100px`。你将在文本输出中看到滚动条，因为其高度大于 100px。

```
```
```{r, max.height='100px'}
1:100
```
```
```

本质上，`max.height` 选项会被转换为 `attr.output` 选项。即使存在 `attr.output` 选项，它也有效，即它不会覆盖 `attr.output` 选项，例如，我们通过 `.numberLines` 属性在文本输出的左侧显示行号：

```
{r, max.height='100px', attr.output='.numberLines'}
1:100
...
```

图 12.1 显示了输出。请注意，在带有代码块选项 `attr.output` 的最后一个代码块中，该选项不会被 `max.height` 覆盖，因为我们通过将其与 `max.height` 生成的 style 属性组合来尊重现有属性：

```
options$attr.output <- c(
  options$attr.output,
  sprintf('style="max-height: %s;"', options$max.height)
)
```

你可以在源钩子中使用类似的技巧来限制源代码块的高度。

## 12.4 截断文本输出

当代码块的文本输出很长时，你可能只想显示前几行。例如，在打印几千行的数据框时，显示完整数据可能没有帮助，显示前几行可能就足够了。下面我们重新定义输出钩子，以便可以通过自定义代码块选项 `out.lines` 控制最大行数：

```
# save the built-in output hook
hook_output <- knitr::knit_hooks$get("output")

# set a new output hook to truncate text output
knitr::knit_hooks$set(output = function(x, options) {
  if (!is.null(n <- options$out.lines)) {
```

如果没有 `max.height` 选项，你将看到完整的输出，例如：

```
1:100
```

```
##  [1]  1  2  3  4  5  6  7  8  9 10 11 12 13
## [14] 14 15 16 17 18 19 20 21 22 23 24 25 26
## [27] 27 28 29 30 31 32 33 34 35 36 37 38 39
## [40] 40 41 42 43 44 45 46 47 48 49 50 51 52
## [53] 53 54 55 56 57 58 59 60 61 62 63 64 65
## [66] 66 67 68 69 70 71 72 73 74 75 76 77 78
## [79] 79 80 81 82 83 84 85 86 87 88 89 90 91
## [92] 92 93 94 95 96 97 98 99 100
```

现在我们将 `max.height` 设置为 `100px`。你将在文本输出中看到滚动条，因为其高度大于 100px。

```
1:100
```

```
##  [1]  1  2  3  4  5  6  7  8  9 10 11 12 13
## [14] 14 15 16 17 18 19 20 21 22 23 24 25 26
## [27] 27 28 29 30 31 32 33 34 35 36 37 38 39
## [40] 40 41 42 43 44 45 46 47 48 49 50 51 52
## [53] 53 54 55 56 57 58 59 60 61 62 63 64 65
```

本质上，`max.height` 选项会被转换为 `attr.output` 选项。即使存在 `attr.output` 选项，它也有效，即它不会覆盖 `attr.output` 选项，例如，我们通过 `.numberLines` 属性在文本输出的左侧显示行号：

```
1:100
```

```
 1  ##  [1]  1  2  3  4  5  6  7  8  9 10 11 12 13
 2  ## [14] 14 15 16 17 18 19 20 21 22 23 24 25 26
 3  ## [27] 27 28 29 30 31 32 33 34 35 36 37 38 39
 4  ## [40] 40 41 42 43 44 45 46 47 48 49 50 51 52
 5  ## [53] 53 54 55 56 57 58 59 60 61 62 63 64 65
```

图 12.1 可滚动文本输出示例，其高度在代码块选项 `max.height` 中指定。

```
x <- xfun::split_lines(x)
```

```
if (length(x) > n) {
  # truncate the output
  x <- c(head(x, n), "...\n")
}
x <- paste(x, collapse = "\n")
hook_output(x, options)
})
```

上述钩子函数的基本思想是：如果文本输出的行数大于代码块选项 `out.lines` 设置的阈值（在函数体中存储在变量 `n` 中），我们只保留前 `n` 行，并添加省略号 (...) 以指示输出已被截断。

现在我们可以通过在下面的代码块中设置代码块选项 `out.lines = 4` 来测试新的输出钩子：

```
print(cars)
```

```
##  speed dist
## 1     4    2
## 2     4   10
## 3     7    4
...
```

如预期，你将看到四行输出。由于我们已将原始输出钩子存储在 `hook_output` 中，可以通过再次调用 `set()` 方法将其恢复：

```
knitr::knit_hooks$set(output = hook_output)
```

作为读者的练习，你可以尝试以不同的方式截断输出：给定代码块选项 `out.lines` 来确定最大行数，你能否在中间而不是末尾截断输出？例如，如果 `out.lines = 10`，你提取前五行和后五行，并在中间添加 `....`，如下所示：

```
##  speed dist
## 1     4    2
## 2     4   10
## 3     7    4
## 4     7   22
```

