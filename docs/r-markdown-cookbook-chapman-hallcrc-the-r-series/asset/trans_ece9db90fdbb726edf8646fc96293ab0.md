

接下来，我们为新类 'scroll-100' 添加规则，将高度限制为 100px，并通过代码块选项 'class.output' 将该类添加到代码块的输出中：

```
```{css, echo=FALSE}
.scroll-100 {
max-height: 100px;
overflow-y: auto;
background-color: inherit;
}
```
```

```
```{r, class.output="scroll-100"}
print(mtcars)
```
```

在上面的示例中，我们为所有代码块定义了全局最大高度 300px。请记住，在 HTML 输出中，代码块位于 <pre> 标签内。然后我们使用类属性将 <pre> 块的高度限制为 100px。这就是 CSS 选择器 pre[class] 的含义。默认情况下，文本输出将包含在 <pre> </pre> 内，而 R 代码块包含在 <pre class="r"> </pre> 内（请注意，此处的 <pre> 标签带有类属性）。

第二个 R 代码块的文本输出高度也是 100px。这是因为我们为输出分配了自定义类名 scroll-100，并将最大高度定义为 100px。

如果要为单个代码块指定不同的最大高度，可参阅第 12.3 节中的示例。

我们已定义一些 CSS 规则来限制代码块的高度。现在我们可以测试这些规则是否对代码块和文本输出生效：

```
# pretend that we have a lot of code in this chunk
if (1 + 1 == 2) {
  # of course that is true
  print(mtcars)
  # we just printed a lengthy data set
```

```
## mpg cyl disp hp drat wt qsec vs am gear carb
## Mazda RX4 21.0 6 160.0 110 3.90 2.620 16.46 0 1 4 4
## Mazda RX4 Wag 21.0 6 160.0 110 3.90 2.875 17.02 0 1 4 4
## Datsun 710 22.8 4 108.0 93 3.85 2.320 18.61 1 1 4 1
## Hornet 4 Drive 21.4 6 258.0 110 3.08 3.215 19.44 1 0 3 1
## Hornet Sportabout 18.7 8 360.0 175 3.15 3.440 17.02 0 0 3 2
## Valiant 18.1 6 225.0 105 2.76 3.460 20.22 1 0 3 1
## Duster 360 14.3 8 360.0 245 3.21 3.570 15.84 0 0 3 4
## Merc 240D 24.4 4 146.7 62 3.69 3.190 20.00 1 0 4 2
## Merc 230 22.8 4 140.8 95 3.92 3.150 22.90 1 0 4 2
## Merc 280 19.2 6 167.6 123 3.92 3.440 18.30 1 0 4 4
## Merc 280C 17.8 6 167.6 123 3.92 3.440 18.90 1 0 4 4
## Merc 450SE 16.4 8 275.8 180 3.07 4.070 17.40 0 0 3 3
## Merc 450SL 17.3 8 275.8 180 3.07 3.730 17.60 0 0 3 3
## Merc 450SLC 15.2 8 275.8 180 3.07 3.780 18.00 0 0 3 3
## Cadillac Fleetwood 10.4 8 472.0 205 2.93 5.250 17.98 0 0 3 4
```

接下来，我们为新类 `scroll-100` 添加规则，将高度限制为 100px，并通过代码块选项 `class.output` 将该类添加到代码块输出中：

```
print(mtcars)
```

```
## mpg cyl disp hp drat wt qsec vs am gear carb
## Mazda RX4 21.0 6 160.0 110 3.90 2.620 16.46 0 1 4 4
## Mazda RX4 Wag 21.0 6 160.0 110 3.90 2.875 17.02 0 1 4 4
## Datsun 710 22.8 4 108.0 93 3.85 2.320 18.61 1 1 4 1
## Hornet 4 Drive 21.4 6 258.0 110 3.08 3.215 19.44 1 0 3 1
```

图 7.3：使用自定义 CSS 实现可滚动的代码块。

## 7.5 初始折叠所有代码块但显示部分

如果输出文档中的代码块可能会分散读者的注意力，您可以选择最初将它们折叠。读者随后可以通过点击折叠按钮来显示它们：

```
output:
html_document:
code_fold: hide
```

您也可以选择最初展开所有代码块（以便读者稍后可以选择折叠它们）：

```
output:
html_document:
code_fold: show
```

如果最初折叠所有代码块，可以使用代码块选项 class.source = "fold-show" 指定某些块最初展开，例如：

```
---
title: Hide all code blocks and show some initially
output:
html_document:
code_folding: hide
---

```{r}
1 # code is hidden initially
```

```{r class.source = 'fold-show'}
2 # code is shown initially
```

```{r}
3 # also hidden
```
```

您也可以采用相反的方式，即显示所有代码块但最初隐藏其中一些。例如：

```
---
output:
html_document:
code_folding: show
---

```{r}
1 # code is shown initially

:::{r class.source = 'fold-hide'}
2 # code is hidden initially
:::

```

## 7.6 将内容放入选项卡中

在 HTML 报告中组织并行章节的一种自然方法是使用选项卡组。这样读者可以通过点击选项卡标题来查看不同章节的内容，而无需在页面上来回滚动。

要将章节转换为选项卡，可以将类属性 .tabset 添加到比要转换为选项卡的标题高一级的章节标题中，例如，将 .tabset 属性添加到二级标题会将所有后续的三级标题转换为选项卡。下面是一个完整示例：

```
---
title: Use tabs to organize content
output: html_document
---

You can turn parallel sections to tabs in 'html_document' output.

## Results {.tabset}

### Plots

We show a scatter plot in this section.

```{r, fig.dim=c(5, 3)}
par(mar = c(4, 4, .5, .1))
plot(mpg ~ hp, data = mtcars, pch = 19)
```

### Tables

We show the data in this tab.

```{r}
head(mtcars)
```
```

输出如图 7.4 所示。请注意，实际上您一次只能看到一个选项卡。在此图中，我们实际上拼接了两张截图，以便您同时看到两个选项卡。

您可以向上级章节标题添加另一个属性 `.tabset-pills` 为选项卡添加“药丸”效果，选项卡将具有深蓝色背景。

```
## Results {.tabset .tabset-pills}
```

默认情况下，第一个选项卡处于活动状态（即显示）。如果您希望最初显示不同的选项卡，可以将属性 `.active` 添加到该选项卡。

要结束选项卡组，需要启动一个上级的新章节标题。新章节标题可以为空，例如：

```
## Results {.tabset}

### Tab One

### Tab Two

## {-}
```

使用上述未编号（`{-}`）且为空的章节标题，我们可以结束选项卡组并继续编写更多段落。

本节展示一个散点图。

```
par(mar = c(4, 4, 0.5, 0.1))
plot(mpg ~ hp, data = mtcars, pch = 19)
```

![](img/50df2e4cd922aed887181e4d3351916e_128_0.png)

在此选项卡中展示数据。

```
head(mtcars)
```

| | mpg | cyl | disp | hp | drat | wt | qsec | vs | am | gear | carb |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Mazda RX4 | 21.0 | 6 | 160.0 | 110 | 3.90 | 2.620 | 16.46 | 0 | 1 | 4 | 4 |
| Mazda RX4 Wag | 21.0 | 6 | 160.0 | 110 | 3.90 | 2.875 | 17.02 | 0 | 1 | 4 | 4 |
| Datsun 710 | 22.8 | 4 | 108.0 | 93 | 3.85 | 2.320 | 18.61 | 1 | 1 | 4 | 1 |
| Hornet 4 Drive | 21.4 | 6 | 258.0 | 110 | 3.08 | 3.215 | 19.44 | 1 | 0 | 3 | 1 |
| Hornet Sportabout | 18.7 | 8 | 360.0 | 175 | 3.15 | 3.440 | 17.02 | 0 | 0 | 3 | 2 |
| Valiant | 18.1 | 6 | 225.0 | 105 | 2.76 | 3.460 | 20.22 | 1 | 0 | 3 | 1 |

图 7.4：将章节转换为选项卡。

## 7.7 在 HTML 输出文件中嵌入 Rmd 源文件

当您与他人共享 HTML 输出页面时，他们可能也需要 Rmd 源文件。例如，他们可能希望自行修改 Rmd 源文件并编译报告。您可以使用选项 code_download 将 Rmd 源文件的副本嵌入 HTML 输出文件中：

```
output:
  html_document:
    code_download: true
```

启用该选项后，HTML 输出页面将包含一个下载按钮，页面读者可以点击该按钮下载 Rmd 源文件。

## 7.8 在 HTML 输出文件中嵌入任意文件

如第 7.7 节所述，我们可以将 Rmd 源文档的副本嵌入 HTML 输出文件中。有时仅 Rmd 源文件可能不足以复现报告。例如，报告可能需要外部数据文件。xfun 包（Xie, aoaog）中有一系列函数，可让您在 HTML 输出文件中嵌入任意文件。要使用这些函数，请确保已安装以下 R 包：

```
xfun::pkg_load2(c("htmltools", "mime"))
```

然后您可以在 R 代码块中使用 xfun::embed_file()、xfun::embed_files() 或 xfun::embed_dir() 函数之一，将一个或多个文件或整个目录嵌入 HTML 输出中，例如：

```
```{r echo=FALSE}
# a single file
xfun::embed_file('source.Rmd')

# multiple files
xfun::embed_files(c('source.Rmd', 'data.csv'))

# a directory
xfun::embed_dir('data/', text = 'Download full data')
```
```

您也可以以编程方式提供文件列表，例如：

