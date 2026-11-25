
scientific = FALSE))

| X1 | X2 | X3 |
|---|---|---|
| 0.652 | 1,000 | -869.584 |
| 0.051 | 100,000 | -1,182.850 |
| 0.965 | 10,000,000 | 69.377 |

## 10.1.6 显示缺失值

默认情况下，缺失值（即 NA）在表中显示为字符串 NA。您可以使用全局 R 选项 `knitr.kable.NA` 将它们替换为其他值，或选择不显示任何内容（即留空 NA 单元格），例如，下面我们在第二个表中将 NA 单元格留空，并在第三个表中显示 **：

```r
d[rbind(c(1, 1), c(2, 3), c(3, 2))] <- NA
knitr::kable(d) # NA is displayed by default
```

| X1 | X2 | X3 |
|---|---|---|
| NA | 1e+03 | -869.58 |
| 0.0513 | 1e+05 | NA |
| 0.9654 | NA | 69.38 |

```r
# replace NA with empty strings
opts <- options(knitr.kable.NA = "")
knitr::kable(d)
```

| X1 | X2 | X3 |
|---|---|---|
| | 1e+03 | -869.58 |
| 0.0513 | 1e+05 | |
| 0.9654 | | 69.38 |

```r
options(knitr.kable.NA = "**")
knitr::kable(d)
```

| X1 | X2 | X3 |
|---|---|---|
| ** | 1e+03 | -869.58 |
| 0.0513 | 1e+05 | ** |
| 0.9654 | ** | 69.38 |

```r
options(opts) # restore global R options
```

## 10.1.7 转义特殊字符

如果您熟悉 HTML 或 LaTeX，就会知道这些语言中包含一些特殊字符。为了生成安全的输出，`kable()` 将默认通过参数 `escape = TRUE` 转义这些特殊字符，这意味着所有字符都将原样生成，且特殊字符将失去其特殊含义。例如，对于 HTML 表格，`>` 将被替换为 `>`，而 `_` 将被转义为 `\_`。对于 LaTeX 表格也是如此。如果您是专家并且知道如何正确使用特殊字符，可以通过 `escape = FALSE` 禁用此参数。在下面的第二个表中，我们包含了一些含有特殊字符 `$`、`\` 和 `_` 的 LaTeX 数学表达式：

```r
m <- lm(dist ~ speed, data = cars)
d <- coef(summary(m))
knitr::kable(d)
```

| | Estimate | Std. Error | t value | Pr(>|t|) |
|---|---|---|---|---|
| (Intercept) | -17.579 | 6.7584 | -2.601 | 0.0123 |
| speed | 3.932 | 0.4155 | 9.464 | 0.0000 |

```r
# add a few math expressions to row and column names
rownames(d) <- c("$\\beta_0$", "$\\beta_1$")
colnames(d)[4] <- "$P(T > |t|)$"
knitr::kable(d, escape = FALSE)
```

| | Estimate | Std. Error | t value | P(T > |t|) |
|---|---|---|---|---|
| \(\beta_0\) | -17.579 | 6.7584 | -2.601 | 0.0123 |
| \(\beta_1\) | 3.932 | 0.4155 | 9.464 | 0.0000 |

如果不使用 `escape = FALSE`，特殊字符将被转义或替换。例如，`$` 将被转义为 `\$`，`\_` 将被转义为 `\\_`，而 `\\` 将被替换为 `\textbackslash{}`：

```r
knitr::kable(d, format = "latex", escape = TRUE)
```

\begin{tabular}{l|r|r|r|r}
\hline
& Estimate & Std. Error & t value & \$P(T > |t|)\\
\hline
\textbackslash{}\textbackslash{}\beta\_0\$ & -17.579 & 6.7584 & -2.601 & 0.0123\\
\hline
\textbackslash{}\textbackslash{}\beta\_1\$ & 3.932 & 0.4155 & 9.464 & 0.0000\\
\hline
\end{tabular}

其他常见的 LaTeX 特殊字符包括 `#`、`%`、`&`、`{` 和 `}`。常见的 HTML 特殊字符包括 `&`、`<`、`>` 和 `"`。使用 `escape = FALSE` 生成表格时需要谨慎，并确保以正确的方式使用特殊字符。在 LaTeX 表格的列名或标题中包含 `%` 或 `_` 而未意识到它们是特殊字符的情况下使用 `escape = FALSE` 是一个非常错误的做法。

如果您不确定如何正确转义特殊字符，knitr 中有两个内部辅助函数。以下是一些示例：

```r
knitr:::escape_latex(c("100%", "# a comment", "column_name"))
```

## [1] "100\\%" "\\# a comment" "column\\_name"

```r
knitr:::escape_html(c("<address>", "x = \\"character\\"",
"a & b"))
```

## [1] "<address>"
## [2] "x = \"character\""
## [3] "a & b"

## 10.1.8 并排显示多个表格

您可以将数据框或矩阵的列表传递给 `kable()` 以生成并排显示的多个表格。例如，表 10.2 包含以下代码生成的两个表格：

```r
d1 <- head(cars, 3)
d2 <- head(mtcars[, 1:3], 5)
knitr::kable(
  list(d1, d2),
```

表 10.2：并排放置的两个表格。

| speed | dist | | mpg | cyl | disp |
|---|---|---|---|---|---|
| 4 | 2 | Mazda RX4 | 21.0 | 6 | 160 |
| 4 | 10 | Mazda RX4 Wag | 21.0 | 6 | 160 |
| 7 | 4 | Datsun 710 | 22.8 | 4 | 108 |
| | | Hornet 4 Drive | 21.4 | 6 | 258 |
| | | Hornet Sportabout | 18.7 | 8 | 360 |

```r
caption = 'Two tables placed side by side.',
booktabs = TRUE, valign = 't'
)
```

请注意，此功能仅适用于 HTML 和 PDF 输出。

如果您希望在并排放置表格时能够单独自定义每个表格，可以使用 `kables()` 函数（`kable()` 的复数形式），并将 `kable()` 对象的列表传递给它。例如，在表 10.3 中，我们更改了左表的列名，并将右表的小数位数设置为零：

```r
# data objects d1 and d2 are from the previous code chunk
knitr::kables(
  list(
    # the first kable() to change column names
    knitr::kable(
      d1, col.names = c('SPEED', 'DISTANCE'), valign = 't'
    ),
    # the second kable() to set the digits option
    knitr::kable(d2, digits = 0, valign = 't')
  ),
  caption = 'Two tables created by knitr::kables().'
```

## 10.1.9 从 for 循环生成多个表格 (*)

关于 `kable()` 的一个常见误解是它在 for 循环内无法工作。此问题并非 `kable()` 特有，在许多其他包中也存在。原因有点复杂。如果您有兴趣了解技术细节，可以在博客文章“The Ghost Printer behind Toplevel R Expressions”中找到解释。¹

表 10.3：由 knitr::kable() 创建的两个表格。

| SPEED | DISTANCE | | mpg | cyl | disp |
|---|---|---|---|---|---|
| 4 | 2 | Mazda RX4 | 21 | 6 | 160 |
| 4 | 10 | Mazda RX4 Wag | 21 | 6 | 160 |
| 7 | 4 | Datsun 710 | 23 | 4 | 108 |
| | | Hornet 4 Drive | 21 | 6 | 258 |
| | | Hornet Sportabout | 19 | 8 | 360 |

您可能期望以下代码块生成三个表格，但它不会：

```{r}
for (i in 1:3) {
  knitr::kable(head(iris))
}
```

您必须显式打印 `kable()` 的结果，并应用代码块选项 `results = 'asis'`，例如，

```{r, results='asis'}
for (i in 1:3) {
  print(knitr::kable(head(iris)))
}
```

¹https://yihui.org/en/2017/06/top-level-r-expressions/

一般来说，当从 for 循环生成输出时，我们建议在每个输出元素后添加几个换行符 (`\n`) 或 HTML 注释 (` -->`) 以清晰地分隔所有输出元素，例如，

```{r, results='asis'}
for (i in 1:3) {
  print(knitr::kable(head(iris), caption = 'A caption.'))
  cat('\n\n -->\n\n')
}
```

如果没有这些分隔符，Pandoc 可能无法识别各个元素。例如，当图表后紧跟一个表格时，表格将无法被识别：

![ ](logo.png)

| | mpg | cyl | disp | hp |
|---|---|---|---|---|
| Mazda RX4 | 21.0 | 6 | 160 | 110 |
| Mazda RX4 Wag | 21.0 | 6 | 160 | 110 |

但如果有这样的清晰分隔，则会被识别（注意我们在图像下方添加了一个空行）：

![ ](logo.png)

| | mpg | cyl | disp | hp |
|---|---|---|---|---|
| Mazda RX4 | 21.0 | 6 | 160 | 110 |
| Mazda RX4 Wag | 21.0 | 6 | 160 | 110 |

或

![ ](logo.png)
<!-- --->

| | mpg | cyl | disp | hp |
|---|---|---|---|---|
| Mazda RX4 | 21.0 | 6 | 160 | 110 |
| Mazda RX4 Wag | 21.0 | 6 | 160 | 110 |

## 10.1.10 自定义 LaTeX 表格 (*)

如果您只需要 LaTeX 输出格式，可以在 `kable()` 中使用一些额外选项。请注意，这些选项在 HTML 等其他输出类型中将被忽略。除非您已全局设置表格格式选项（参见第 10.1.1 节），否则在本节的示例中，您必须显式使用 `kable()` 的 `format` 参数，例如，

```r
knitr::kable(iris2, format = "latex", booktabs = TRUE)
```

当为表格分配标题时（参见第 10.1.4 节），`kable()` 将使用 table 环境来包含表格，即，

\begin{table}
% the table body (usually the tabular environment)
\end{table}

您可以通过 `table.envir` 参数更改此环境，例如，

```r
knitr::kable(cars[1:2, ], format = "latex", table.envir = "figure")
```

\begin{figure}
\begin{tabular}{r|r}
\hline
speed & dist\\
\hline
4 & 2\\
\hline
4 & 10\\
\hline
\end{tabular}
\end{figure}

表格的浮动位置由 `position` 参数控制。例如，我们可以尝试通过 `position = "!b"` 强制表格浮动到页面底部：

```r
knitr::kable(cars[1:2, ], format = "latex", table.envir = "table",

