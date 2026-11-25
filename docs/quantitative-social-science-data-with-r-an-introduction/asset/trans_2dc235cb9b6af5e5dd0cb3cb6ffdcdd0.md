

深色线是中位数，箱体表示第一四分位数和第三四分位数之间的值。下水平线表示 -1.5 倍的 IQR，上水平线表示 +1.5 倍的 IQR。任何位于上方或下方的点都代表异常值——即超过 ±1.5 倍 IQR 的点。我们看到，城市数据区的中位数精神处方百分比高于农村数据区。我们还看到，城市数据区的 IQR 比农村数据区更宽。

我们也可以使用 ggplot 和 geom_boxplot() 函数来创建此图，并使用 labs() 函数添加标签。

```
x11()
ggplot(data=simd) +
  geom_boxplot(mapping=aes(urban, pct_depress)) +
  labs(x="Community Type", y="Percentage Prescribed Psychiatric Medication",
       title="Psychiatric Medication in Scottish Datazones")
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_144_1.png)

## 散点图

如果我们有 _间隔-_ 和 _比率级 x_ 和 _y_ 变量，_散点图_ 是首选的可视化技术。在本节中，我们将使用基本 R 绘图和 _ggplot_ 进行一系列散点图绘制。

在此，我们将使用按数据区划分的精神处方百分比（pct_depress）作为 y 轴变量，以及数据区中就业剥夺人群的百分比（pct_employment_deprived）作为 x 轴变量。pct_employment_deprived 变量衡量数据区中领取丧失劳动能力津贴、就业与支持津贴或严重残疾津贴的人员百分比——基本上是由于无法工作而获得的政府财政支持。

### 基本散点图

首先，让我们使用 R 的内置函数 `plot()`。在参数中，我们需要先列出 _y_ 变量，然后是 _x_ 变量，两者之间用 ~ 分隔。

```
plot(pct_depress ~ pct_employment_deprived, simd)
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_145_0.png)

这就是最基本的形式。它显示就业剥夺与数据区中精神处方百分比之间存在正相关关系。

### 使用 ggplot 的散点图

我们将首先使用 `ggplot()` 创建一个基本散点图。同样，我们首先告诉 R 绘图的基础，然后使用 `geom_point()` 函数来创建散点图。我们还需要在 `aes()` 参数中指定 _x_ 和 _y_ 变量是什么。

```
x11()
ggplot(data=simd) +
geom_point(mapping=aes(x=pct_employment_deprived,y=pct_depress))
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_146_0.png)

此散点图与我们使用 `plot()` 创建的散点图相同，但视觉效果更吸引人一些；使用 `ggplot()` 绘制散点图的优势将在我们添加选项后变得更加明显。

在散点图中，我们看到有些观测值互相重叠。当这种情况发生时，可能难以确定图中某些点的观测值数量。有时我们会做一种称为 '抖动' 的操作，稍微移动数据点使它们不重叠并在图上可见。我们只需在 `geom_point()` 参数中包含 `position="jitter"`。

```
x11()
ggplot(data=simd) +
  geom_point(mapping=aes(x=pct_employment_deprived, y=pct_depress),
             position="jitter")
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_146_1.png)

我们可以看到有些点只是稍微移动了一下，但这揭示了我们数据点的更好表现形式。我们将在下面其余的散点图中继续使用抖动选项。

我们还可以通过在 geom_point() 参数中包含 alpha= 选项来使点变浅。

```r
x11()
ggplot(data=simd) +
  geom_point(mapping=aes(x=pct_employment_deprived,y=pct_depress), position="jitter",
             alpha=1/10)
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_147_0.png)

较深色的点表示有点互相重叠的地方——换句话说，即具有相同 x 和 y 值的点。现在很明显，大多数数据区的就业剥夺百分比较低，精神处方百分比在 10% 到 20% 之间。

### 使用 ggplot 的散点图 – 三个变量

我们还可以在散点图中包含第三个变量。第三个变量将以所绘制点的差异形式显示。要使用颜色显示第三个变量，我们在 aes() 参数中添加 colour= 选项。我们将首先使用 urban 作为第三个变量。

```r
x11()
ggplot(data=simd) +
  geom_point(mapping=aes(x=pct_employment_deprived,y=pct_depress,
                         colour=urban), position="jitter")
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_148_0.png)

当以 urban/rural 作为第三个变量时，你看到了什么？大部分情况下，城市和农村数据区的就业剥夺水平和精神处方水平相似。然而，就业剥夺和精神处方水平最高的数据区似乎都是城市数据区。

接下来，让我们使用 factor_quintile 作为第三个变量。

```
x11()

ggplot(data=simd) +
  geom_point(mapping=aes(x=pct_employment_deprived,y=pct_depression,
    colour=factor_quintile), position="jitter")
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_148_1.png)

当以剥夺五分位数作为第三个变量时，你看到了什么？剥夺水平较高的数据区具有更高的就业剥夺百分比（这很合理，因为就业剥夺是整体剥夺措施的一部分），但也往往具有更高的精神处方百分比。

我们可以通过使用 scale_colour_manual() 函数并将值指定为颜色来控制颜色。我们需要确保指定的颜色数量与第三个变量中的类别数量相同。我们指定的每种颜色都链接到第三个变量中的特定值。例如，第一种颜色（'blue'）将对应第三个变量的第一个值（'rural'）。

```
x11()
ggplot(data=simd) +
  geom_point(mapping=aes(x=pct_employment_deprived,y=pct_depress,
                         colour=urban), position="jitter") +
  scale_colour_manual(values = c("blue", "red"))
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_149_0.png)

由于 factor_quintile 有五个值，我们需要指定五种颜色。

```
x11()
ggplot(data=simd) +
  geom_point(mapping=aes(x=pct_employment_deprived,y=pct_depress,
                         colour=factor_quintile), position="jitter") +
  scale_colour_manual(values = c("darkblue", "blue", "red", "green", "orange"))
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_150_0.png)

除了更改颜色之外，我们还可以使用灰色渐变来区分点。为此，我们需要将 scale_colour_grey() 函数添加到我们的 ggplot 中。

```r
x11()
ggplot(data=simd) +
  geom_point(mapping=aes(x=pct_employment_deprived,y=pct_depression,
                         colour=urban), position="jitter") +
  scale_colour_grey()
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_150_1.png)

与使用灰色渐变不同，我们可以选择使用形状而不是颜色来表示第三个变量。为此，我们在 aes() 参数中包含 shape= 选项，而不是 colour= 选项。

```
x11 ()
ggplot (data=simd) +
geom_point (mapping=aes (x=pct_employment_deprived,y=pct_depress,
shape=urban), position="jitter")
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_151_0.png)

```
x11 ()
ggplot (data=simd) +
geom_point (mapping=aes (x=pct_employment_deprived,y=pct_depress,
shape=factor_quintile), position="jitter")
```

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_151_1.png)

ggplot() 中形状选项的一个问题是，我们仅限于六种形状。

因此，使用默认设置，我们的第三个变量最多可以有六个类别。我们可以通过将 `scale_shape_manual ()` 函数添加到 `ggplot ()` 代码中来添加超过六种形状。

让我们看看如何实现这一点的示例。我们将使用变量 `health_board`（代表苏格兰 14 个不同的卫生委员会）作为我们的第三个变量。让我们看看如果只使用默认编码会发生什么。

```
x11 ()
ggplot (data=simd) +
geom_point(mapping=aes (x=pct_employment_deprived,y=pct_depress,
shape=health_board), position="jitter")
```

警告：形状调色板最多只能处理 6 个离散值，因为超过 6 个就难以区分；你有 14 个。如果必须使用，请考虑手动指定形状。

警告：已移除包含缺失值的 4478 行（geom_point）。

![](img/9aa47ac6c15ba4a08fcad06256e9f2c6_152_0.png)

请注意给出的警告，指示使用超过六个符号是不明智的；因此，只绘制了六种形状。只有前六个卫生委员会有符号，其余的是空白。要包含更多形状，我们需要手动操作。

R 有 25 种不同的符号选项可用于绘图；请在 Google 上查找列表以及哪些数字对应哪个符号。除非我们有特定偏好，否则可以简单地为我们的图使用前 14 个符号。我们将把 `scale_shape_manual ()` 函数添加到我们的 ggplot () 中，并在 `scale_shape_manual ()` 参数中包含 values=0:13。

```
x11 ()
ggplot (data=simd) +
geom_point (mapping=aes (x=pct_employment_deprived, y=pct_depress,

