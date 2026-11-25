

position = "!b")

```
\begin{table}[!b]
\begin{tabular}{r|r}
\hline
speed & dist\\
\hline
4 & 2\\
\hline
4 & 10\\
\hline
\end{tabular}
\end{table}
```

当表格有标题时，你也可以通过 caption.short 参数为其指定一个简短标题，例如，

```
knitr::kable(iris2, caption = "A long long long caption!",
caption.short = "A short one.")
```

简短标题会放入 LaTeX 的 \caption[]{} 命令的方括号中，并且常用于 PDF 输出文档的表格列表中（如果未提供简短标题，则会在那里显示完整标题）。

如果你熟悉用于出版质量表格的 LaTeX 宏包 booktabs²，可以设置 booktabs = TRUE，例如，

²https://ctan.org/pkg/booktabs

```
iris3 <- head(iris, 10)
knitr::kable(iris3, format = "latex", booktabs = TRUE)
```

| Sepal.Length | Sepal.Width | Petal.Length | Petal.Width | Species |
|---|---|---|---|---|
| 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 5.0 | 3.6 | 1.4 | 0.2 | setosa |
| 5.4 | 3.9 | 1.7 | 0.4 | setosa |
| 4.6 | 3.4 | 1.4 | 0.3 | setosa |
| 5.0 | 3.4 | 1.5 | 0.2 | setosa |
| 4.4 | 2.9 | 1.4 | 0.2 | setosa |
| 4.9 | 3.1 | 1.5 | 0.1 | setosa |

请注意，当你为 R Markdown 文档需要额外的 LaTeX 宏包（如 **booktabs**）时，必须在 YAML 中声明这些宏包（有关如何操作，请参见第 6.4 节）。

根据参数 booktabs 是 TRUE 还是 FALSE（默认值），表格外观不同。对于 booktabs = FALSE：

- 表格列由垂直线分隔。你可以通过 vline 参数显式删除垂直线，例如，`knitr::kable(iris, vline = "")`（默认值为 `vline = "|"`）。你可以将此选项设置为全局 R 选项，因此不需要为每个表格单独设置，例如，`options(knitr.table.vline = "")`。

- 水平线可以通过参数 `toprule`、`midrule`、`linesep` 和 `bottomrule` 定义。它们的默认值均为 `\hline`。

对于 booktabs = TRUE：

- 表格中没有垂直线，但你可以通过 vline 参数添加这些线。

- 表格仅为表头和底部行设置水平线。默认参数值为 `toprule = "\\toprule"`、`midrule = "\\midrule"` 和 `bottomrule = "\\bottomrule"`。默认情况下每五行会添加一个行间距。这由参数 `linesep` 控制，其默认值为 `c("", "", "", "", "\\addlinespace")`。如果你想每三行添加一个间距，可以这样做：

```
knitr::kable(iris3, format = "latex", linesep = c("", "", "\\addlinespace"), booktabs = TRUE)
```

| Sepal.Length | Sepal.Width | Petal.Length | Petal.Width | Species |
|---|---|---|---|---|
| 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 5.0 | 3.6 | 1.4 | 0.2 | setosa |
| 5.4 | 3.9 | 1.7 | 0.4 | setosa |
| 4.6 | 3.4 | 1.4 | 0.3 | setosa |
| 5.0 | 3.4 | 1.5 | 0.2 | setosa |
| 4.4 | 2.9 | 1.4 | 0.2 | setosa |
| 4.9 | 3.1 | 1.5 | 0.1 | setosa |

如果你想完全删除行间距，可以使用 linesep = ''。

有时你的表格可能超过一页。在这种情况下，你可以使用 longtable = TRUE 参数，它使用 LaTeX 宏包 longtable³ 将表格跨多页。

³https://ctan.org/pkg/longtable

当表格包含在表格环境中时（即，当表格有标题时），默认情况下表格居中对齐。如果你不想让表格居中，请使用 centering = FALSE 参数。

### 10.1.11 自定义 HTML 表格（*）

如果你想自定义通过 knitr::kable(format = "html") 生成的表格，除了前面各节提到的常用参数外，只有一个额外参数：table.attr。该参数允许你向 <table> 标签添加任意属性。例如：

```
knitr::kable(mtcars[1:2, 1:2], table.attr = "class=\"striped\"",
format = "html")
```

```
<table class="striped">
<thead>
<tr>
  <th style="text-align:left;"> </th>
  <th style="text-align:right;"> mpg </th>
  <th style="text-align:right;"> cyl </th>
</tr>
</thead>
<tbody>
<tr>
  <td style="text-align:left;"> Mazda RX4 </td>
  <td style="text-align:right;"> 21 </td>
  <td style="text-align:right;"> 6 </td>
</tr>
<tr>
<td style="text-align:left;"> Mazda RX4 Wag </td>
<td style="text-align:right;"> 21 </td>
<td style="text-align:right;"> 6 </td>
</tr>
</tbody>
</table>
```

我们向表格添加了一个名为 striped 的 class。然而，仅有一个类名不足以改变表格的外观。你必须为该类定义 CSS 规则。例如，要制作奇偶行颜色不同的斑马纹表格，可以为偶数行或奇数行添加浅灰色背景：

```
.striped tr:nth-child(even) { background: #eee; }
```

上述 CSS 规则意味着，所有行号为偶数（:nth-child(even)）且是 striped 类元素子元素的行（即 `<tr>` 标签）将具有背景色 #eee。

少量 CSS 就能让普通 HTML 表格看起来体面。图 10.1 是应用了以下 CSS 规则的 HTML 表格截图：

```
table {
  margin: auto;
  border-top: 1px solid #666;
  border-bottom: 1px solid #666;
}
table thead th { border-bottom: 1px solid #ddd; }
th, td { padding: 5px; }
thead, tfoot, tr:nth-child(even) { background: #eee; }
```

| Sepal.Length | Sepal.Width | Petal.Length | Petal.Width | Species |
|---|---|---|---|---|
| 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 5.0 | 3.6 | 1.4 | 0.2 | setosa |

图 10.1：使用 HTML 和 CSS 创建的斑马纹表格。

## 10.2 kableExtra 包

kableExtra 包（Zhu, 2019）旨在扩展使用 knitr::kable() 生成的表格的基本功能（请参见第 10.1 节）。由于 knitr::kable() 设计初衷就是简单（请随意将其理解为“Yihui 很懒”），它确实缺少许多其他包中常见的功能，而 kableExtra 完美填补了这一空白。kableExtra 最令人惊叹的地方在于，其大多数表格功能同时适用于 HTML 和 PDF 格式（例如，制作如图 10.1 所示的斑马纹表格）。

该包可以像往常一样从 CRAN 安装，或者你可以尝试 GitHub 上的开发版本（https://github.com/haozhu233/kableExtra）：

```
# install from CRAN
install.packages("kableExtra")
# install the development version
remotes::install_github("haozhu233/kableExtra")
```

该包在 https://haozhu233.github.io/kableExtra/ 上有详尽的文档，提供了大量示例，说明如何为 HTML 或 LaTeX 输出自定义 kable() 的输出。我们建议你自行阅读其文档，本节将仅展示少量示例。

kableExtra 包支持管道操作符 %>%。你可以将 kable() 的输出管道传递给 kableExtra 的样式函数，例如，

```
library(knitr)
library(kableExtra)
kable(iris) %>%
kable_styling(latex_options = "striped")
```

### 10.2.1 设置字体大小

kableExtra 中的 kable_styling() 函数允许你对整个表格进行样式设置。例如，你可以指定表格在页面上的对齐方式、宽度和字体大小。以下是使用较小字体大小的示例：

```
kable(head(iris, 5), booktabs = TRUE) %>%
kable_styling(font_size = 8)
```

| Sepal.Length | Sepal.Width | Petal.Length | Petal.Width | Species |
|---|---|---|---|---|
| 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 5.0 | 3.6 | 1.4 | 0.2 | setosa |

### 10.2.2 设置特定行/列的样式

函数 row_spec() 和 column_spec() 分别用于设置单个行和列的样式。在下面的示例中，我们将第一行设置为粗体和斜体，为第二行和第三行添加黑色背景并将字体颜色改为白色，给第四行加下划线并更改其字体，旋转第五行，并给第五列加删除线：

```
kable(head(iris, 5), align = 'c', booktabs = TRUE) %>%
row_spec(1, bold = TRUE, italic = TRUE) %>%
row_spec(2:3, color = 'white', background = 'black') %>%
row_spec(4, underline = TRUE, monospace = TRUE) %>%
row_spec(5, angle = 45) %>%
column_spec(5, strikeout = TRUE)
```

| Sepal.Length | Sepal.Width | Petal.Length | Petal.Width | Species |
|---|---|---|---|---|
| 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 5.0 | 3.6 | 1.4 | 0.2 | setosa |

同样，你可以使用 cell_spec() 函数设置单个单元格的样式。

