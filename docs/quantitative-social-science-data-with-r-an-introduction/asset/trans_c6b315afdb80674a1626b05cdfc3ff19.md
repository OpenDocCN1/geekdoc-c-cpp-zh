

无法排序。让我们使用之前读入的2014年苏格兰社会态度调查数据创建一些条形图。

我们将为其制作条形图的第一个变量询问受访者支持和/或认同哪个政党。该变量处于名义水平，我们可以使用 class() 函数双重检查它是否被分类为因子变量。

```
class(data$Party_Labels)
[1] "factor"
```

让我们首先使用 R 内置的 barplot() 函数创建一个条形图。花时间了解这个函数是值得的，因为它很常用，特别是当我们想快速查看某个变量或数据时。

我们需要首先使用 table() 函数创建一个对象（party），该函数统计 Party_Labels 每个类别的值，然后使用 barplot() 函数。

```
party <- table(data$Party_Labels)
barplot(party)
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_129_0.png)

这会创建一个简单的条形图。一个明显的问题是，如果不查阅代码本，我们就不知道所有值的含义，因为由于尺寸限制，只打印了一些标签。为解决这个问题，让我们创建一个 Party_Labels 的新版本，其中使用较短的标签。我们将使用 plyr 包，并使用 mapvalues() 函数将原始值映射到较短的标签。我们需要确保旧值与新标签匹配。例如，我们包含选项 from=c("1. Conservative", ...) 然后 to=c("1. Cons", ...)；这告诉 R 取值 "1" 并将其重新标记为 "1. Cons"。

```
library(plyr)
```

```
data$partyid <- mapvalues(data$Party_Labels, from = c("1.",
"Conservative", "2. Labour", "3. Liberal Democrat",
"4. SNP", "5. Green Party", "6. UKIP"), to = c(
"1. Cons", "2. Lab", "3. Lib Dems", "4. SNP",
"5. Greens", "6. UKIP"))
```

```
table(data$partyid)
```

| | 1. Cons | 2. Lab | 3. Lib Dems | 4. SNP | 5. Greens | 6. UKIP |
|---|---|---|---|---|---|---|
| | 191 | 443 | 70 | 363 | 42 | 37 |

现在，我们的变量 partyid 有了缩短的标签，我们可以继续创建条形图。

```
party2 <- table(data$partyid)
barplot(party2)
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_130_0.png)

即使有了标签，条形图也不太吸引人。让我们使用 ggplot() 改善外观。

## 使用 ggplot 的条形图

当我们只使用 ggplot() 绘制单个变量时，不需要指定 x 和 y 变量，因为默认情况下只有一个变量。让我们仅使用变量 partyid 创建一个初始条形图。在这样做之前，我们需要处理一个棘手的问题：如果我们要绘制的变量中存在缺失值（NAs），它们会出现在图中。为了消除条形图中的 NAs，我们对数据进行子集化，并告诉 R 仅绘制变量 partyid 的非缺失值。为此，我们在 subset() 参数中指定 !is.na，这意味着“非 NA”。我们将子集化后的数据称为 data1。

如果在标准 RStudio 环境中运行代码，图表位于右下角窗口，你可能会看到 partyid 的标签相互重叠。你可以拖动窗口使其变大。我更喜欢的另一种选择是让图表在其自己的窗口中弹出。为此，我们在 ggplot 命令之前使用 x11() 函数。

```
data1 <- subset(data, !is.na(partyid))
x11()
ggplot(data = data1) +
geom_bar(mapping = aes(partyid))
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_131_0.png)

在 RStudio 环境中，使用 x11() 使查看标签和条形图所传达的内容变得容易得多。那么，我们发现了什么？最多的受访者认同工党，其次是苏格兰民族党（SNP），然后是保守党。

如果我们想更改条形的颜色，只需在 geom_bar() 参数中包含 fill= 选项，然后加上我们想要的任何颜色。

```
x11()
ggplot(data = data1) +
geom_bar(mapping = aes(partyid), fill="blue")
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_132_0.png)

使用 `ggplot()` 也使在条形图中包含第二个变量变得容易。我们将使用一个询问受访者相信英国政府多大程度上会以人民的最大利益为重的变量（`GovTrust_NoNa`）。为了将该变量包含在条形图中，我们需要确保它是因子变量，并将其重命名为 trust。

```
data$trust <- as.factor(data$GovTrust_NoNa)
class(data$trust)
[1] "factor"
```

接下来，我们将使用 `car` 包对新变量 trust 的值进行重新编码，使这些值代表对英国政府信任程度的递增，从 1 = ‘从不信任’ 到 4 = ‘始终信任’。

```
library(car)
Loading required package: carData
data$trust <- recode(data$trust, "1='4. Always Trust';
2='3. Usually Trust'; 3='2. Sometimes Trust';
4='1. Never Trust'")
```

| 1. Never Trust | 2. Sometimes Trust | 3. Usually Trust |
|---|---|---|
| 592 | 676 | 169 |
| 4. Always Trust | | |
| 34 | | |

同样，我们需要消除即将绘制的变量中的 NA 值。因此，我们对数据进行子集化，仅请求 `partyid` 和 `trust` 的非缺失值，并将子集化后的数据称为 `data2`。

```
data2 <- subset(data, !is.na(partyid) & !is.na(trust))
```

现在我们可以为 partyid 和 trust 制作条形图了。不过，这次我们指定第二个变量（trust）将提供颜色，方法是在 aes() 参数中包含 fill=trust。

```
x11()
ggplot(data = data2) +
  geom_bar(mapping = aes(partyid, fill=trust))
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_133_0.png)

当将对英国政府的信任纳入考量时，条形图告诉你什么？除了少数受访者说你可以始终信任英国政府外，大量工党和 SNP 的认同者说你永远不能信任政府。但是，说你永远不能信任政府的保守党和自由民主党认同者的数量相对较少。这也许并不奇怪，因为在调查实施时，保守党和自由民主党联盟在议会中占多数；因此，如果这些政党的认同者说你永远不能信任政府，从含义上讲，这意味着他们认同的政党。

有时，像我们刚刚创建的这样的条形图可能有点令人困惑。相反，我们可能希望取消颜色堆叠，并将它们并排放置在每个 x 轴类别中。我们可以通过在 geom_bar() 参数中添加 position="dodge" 选项来实现这一点；请注意，代码位于 aes() 参数之外。

```
x11()
ggplot(data = data2) +
  geom_bar(mapping = aes(partyid, fill=trust), position="dodge")
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_134_0.png)

这提供了与之前条形图相同的信息，但也许以更易于理解的格式。

我们还可以通过添加 scale_fill_grey() 函数将颜色更改为灰色调，因为我们通常无法在文档中打印彩色。请注意，我们将此作为新图层添加，而不是在 geom_bar() 或 aes() 参数内。

```
x11()
ggplot(data = data2) +
  geom_bar(mapping = aes(partyid, fill=trust)) +
  scale_fill_grey()
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_134_1.png)

如果我们想将图表包含在论文或演示文稿中，最佳做法是包含信息丰富的标签，以便图表更易于理解。我们可以通过向图表添加 `labs()` 函数来实现这一点。除了为 x 轴和图表标题添加标签外，我们还可以更改图例名称，使其比变量名称更具信息性。为此，我们添加 `fill=` 选项和 `labs()` 函数的名称。请注意，这对应于 `geom_bar()` 函数中的 `fill=trust` 代码。

```
x11()
ggplot(data = data2) +
geom_bar(mapping = aes(partyid, fill=trust)) +
labs(x="Parties", title="Respondent Party Identification by Government Trust",
fill="Govt Trust")
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_135_0.png)

除非我们使用 R Markdown，否则需要保存图表，以便将其包含在使用 Word、PowerPoint、LaTeX 等的论文和演示文稿中。使用 `x11()` 保存图表时，我们只需单击菜单栏上的 `File`，然后单击 `Save As` 并选择所需的文件格式。有几种不同的格式选项，但通常我们将图表保存为 PDF 或图像文件（例如 .png、.jpeg）到我们选择的文件夹。要保存 RStudio `Plots` 窗口中的图表，我们只需单击 `Export`，然后选择所需的文件类型（即 PDF 或图像文件）。图表将自动保存到我们的工作目录中。

## 直方图

直方图与条形图非常相似，但用于表示间隔水平和比率水平变量。虽然条形图的条形之间有空格，但直方图没有，因为间隔水平和比率水平变量通常是连续的，并且其值具有顺序。理解直方图向我们展示的内容与我们在条形图中看到和讨论的内容类似。

