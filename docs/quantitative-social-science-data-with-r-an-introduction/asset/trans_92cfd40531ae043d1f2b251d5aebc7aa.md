

直方图的一个关键美学选择是选择箱宽。箱宽告诉 R 我们希望条形的宽度是多少。例如，我们希望箱包含变量的五个值还是十个值？如果是五个值，那么我们的箱将如下所示：[0–5][5–10][10–14] 等等。如果是十个值，那么我们的箱将如下所示：[0–9][10–19][20–29] 等等。无论我们选择哪个箱宽，所有条形的宽度都将相同。条形的高度则取决于落入该箱中的观测值数量。下面我们将探讨更改箱宽的美学效果。

因为我们需要使用间隔/比率水平变量，因此将使用与柱状图不同的数据集。我们将使用 simd.csv 数据集，该数据集结合了 2016 年苏格兰多重剥夺指数。分析单位是苏格兰数据区，观测值总数为 6976 个数据区。

首先，我们将读取数据文件。

```
simd <- read.csv("simd.csv")
```

如前所述，我们可以使用命令 names(simd) 在控制台窗口中显示变量名。

我们将查看的一个变量是 pct_depress，即被处方精神科药物的人口百分比，其中有几个缺失值。为了避免绘图时出现警告消息，让我们对数据进行子集化以删除缺失值。

```
simd <- subset(simd, !is.na(pct_depress))
```

## 基本直方图 – 单变量

我们将首先使用 R 内置的 hist() 函数为变量 pct_depress 创建一个简单的直方图。

```
hist(simd$pct_depress)
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_136_0.png)

我们可以添加标题等，但暂时不做。原因是 hist() 函数生成的图表相当基本。这些图表适合快速查看，但您不会将其包含在论文或报告中。

为了确保我们都理解一致：直方图告诉了您什么？简单来说，直方图显示大多数苏格兰数据区的精神科处方率在 10-25% 左右，但在某些数据区中，百分比超过 30%。

## 使用 ggplot 的直方图 – 单变量

现在我们已经了解了基本直方图的样子，让我们使用 ggplot 制作一个更吸引人的图表。同样，我们将查看 pct_depress 变量。代码的第一部分告诉 R 我们正在使用 simd 创建 ggplot。第二部分指定我们使用 geom_histogram() 绘制 pct_depress，binwidth=1。

```
x11()
ggplot(data=simd) +
geom_histogram(mapping = aes(pct_depress), binwidth=1)
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_137_0.png)

我们可以通过简单更改 geom_histogram() 函数中的数字来更改箱宽。

```
x11()
ggplot(data=simd) +
geom_histogram(mapping = aes(pct_depress), binwidth=5)
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_138_0.png)

我们还可以使用 geom_histogram() 参数中的 fill= 选项为箱填充颜色。

```
x11()
ggplot(data=simd) +
geom_histogram(mapping = aes(pct_depress), binwidth=1, fill="red")
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_138_1.png)

我们可以使用 labs() 函数为直方图添加标签。

```
x11()
ggplot(data=simd) +
  geom_histogram(mapping = aes(pct_depress), binwidth=1) +
  labs(x="Percentage Prescribed Psychiatric Medication", y="Frequency",
       title="Psychiatric Medication by Scottish Datazones")
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_139_0.png)

## 使用 ggplot 的直方图 – 双变量

我们经常希望在直方图中绘制两个变量。与单变量直方图一样，我们需要一个间隔或比率水平变量，但第二个变量通常是名义或顺序变量。

首先，我们将使用 urban 变量作为第二个变量，它将数据区分为城市和农村地区（因此是名义水平变量）。我们在 geom_histogram() 函数中包含 aes(fill=urban) 来绘制第二个变量。在这样做之前，让我们使用 car 包中的 recode() 函数并包含 as.factor=TRUE 选项，对 urban 的值进行标记并将其转换为因子变量。

```
library(car)
simdurban <- recode(simd$urban, "0='Rural';1='Urban'",as.factor=TRUE)
class(simd$urban)
[1] "factor"
x11()
ggplot(data=simd) +
  geom_histogram(mapping = aes(pct_depress, fill=urban),
                 binwidth=1)
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_140_0.png)

直方图中的每个条形代表观测值的总数，而颜色代表有多少个观测值是农村或城市；颜色是堆叠的，而不是重叠的。从中我们可以看到，城市地区的处方百分比略高于农村地区。现在，让我们使用 simd_2016_quintile 创建一个直方图，这是一个顺序变量，根据总体剥夺水平将数据区分为五个分位数。该变量从 1（“最贫困”）到 5（“最不贫困”）。为了使图表更符合直觉，让我们再次使用 recode() 函数翻转编码，并将其转换为因子变量。我们将此新版本的变量命名为 factor_quintile。

```
simd$factor_quintile <- recode(simd$simd_2016_quintile,
                               "1=5;2=4;3=3;4=2;5=1",as.factor=TRUE)
class(simd$factor_quintile)
[1] "factor"
x11()
ggplot(data=simd) +
  geom_histogram(mapping = aes(pct_depress, fill=factor_quintile),
                 binwidth=1)
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_140_1.png)

您从这个直方图中看到了什么？最贫困的数据区也具有最高水平的精神科处方。

与使用堆叠值的直方图不同，我们还可以使用平滑密度创建直方图。从技术上讲，这称为核密度图，它说明连续变量的平滑分布，而不是将变量分组到直方图的特定箱中。因此，此类图表可以更清晰地表示分布，并使第二个变量的类别之间的差异更加清晰。首先让我们看看 urban。为此，我们只需将 geom_histogram() 更改为 geom_density()，并删除 binwidth 参数，因为没有条形。

```
x11()
ggplot(data=simd) +
geom_density(mapping = aes(pct_depress, fill=urban))
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_141_0.png)

这提供了与直方图类似的信息，但平滑的彩色密度可能更清晰。然而，一个问题是城市数据区的密度掩盖了农村数据区的密度。我们可以通过使用 geom_density() 参数中的 alpha= 选项来降低颜色阴影的深度来解决这个问题。alpha 为 1 与默认点阴影相同，而小于 1 的任何值都更浅。alpha 值越小，点越浅。下面我们设置 alpha=1/5。

```
x11()
ggplot(data=simd) +
geom_density(mapping = aes(pct_depress, fill=urban), alpha=1/5)
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_142_0.png)

现在我们可以清楚地分辨出城市和农村数据区的密度。同样，我们看到城市地区的处方百分比略高于农村地区。

现在让我们看看 factor_quintile 并包含 alpha=1/5。

```
x11()
ggplot(data=simd) +
  geom_density(mapping = aes(pct_depress, fill=factor_quintile), alpha=1/5)
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_142_1.png)

## 您现在看到了什么？

最后，让我们创建一个带有两个变量和标签的直方图。为此，我们再次使用 labs() 函数。

```
x11()
ggplot(data=simd) +
geom_histogram(mapping = aes(pct_depress, fill=urban),
binwidth=1) +
labs(x="Percentage Prescribed Psychiatric Medication", y="Frequency",
title="Psychiatric Medication by Urban/Rural Scottish Datazones",
fill="Community Type")
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_143_0.png)

## 箱线图

箱线图提供了一种可视化 _间隔/比率变量_ 与 _名义/顺序变量_ 之间关系的简单方法。许多研究人员更喜欢使用箱线图来描述关系，因为图表提供了五个汇总统计量：最小值、最大值、中位数、第一四分位数或第 25 百分位数、以及第三四分位数或第 75 百分位数（后两者之间的差异称为四分位距 (IQR)）。⁷⁵

让我们快速了解创建箱线图的两种方法。首先，我们将使用 R 的默认 `boxplot()` 函数创建箱线图。我们需要先放置 y 轴变量，然后使用 ~ 分隔 x 轴变量，然后指定我们正在使用的数据集。

```
boxplot (pct_depress~urban, data=simd)
```

> “另一种越来越流行的选择是小提琴图，它结合了箱线图与密度图。”

