

### 掷两个六面骰子得到 7
Distribution of total

![](img/60910083cb2403a38f4aea323205abb9_282_0.png)

(假设为公正的六面骰子)

对于涉及由特定分布所支配的行为的情况，Wolfram Language 命令 **Probability** 可用于计算该事件的概率。例如，掷出公正六面骰子出现三点的概率可以用离散均匀分布来描述，并且可以使用 **Probability** 命令来确定该事件发生的可能性。第一个参数是描述事件的表达式——在此例中为 `x == 3`——第二个参数是 `x` 采样所用的分布。

```
Probability[x == 3, x ~ DiscreteUniformDistribution[{1, 6}]]
```

\frac{1}{6}

分布符号 `~` 可以输入为 `Esc dist Esc`。其符号形式为 **Distributed**，因此 `x ~ distribution` 等价于 `Distributed[x, distribution]`。

前面的示例几乎可以按教科书中的表述方式来阅读：如果 x 从 1 到 6 的整数上的离散均匀分布中采样，那么 x = 3 的概率是多少？

**Probability** 也可用于复合语句，例如使用两个公正六面骰子掷出 12 的概率。在这种情况下，会使用两个 **DiscreteUniformDistribution** 命令的实例，每个代表每个骰子的可能结果，并使用 **&&** 运算符（**And** 的简写形式）将这两个事件连接在一起。

```
Probability[x + y == 12, x ~ DiscreteUniformDistribution[{1, 6}] &&
y ~ DiscreteUniformDistribution[{1, 6}]]
```

\(\frac{1}{36}\)

**Probability** 可与其他 Wolfram Language 命令一起使用。例如，**Table** 可用于生成掷两个骰子所有结果的概率列表。由于可能的结果有 11 个，从 2 到 12，这些将成为 **Table** 命令中迭代器的边界。

```
probs = Table[
 Probability[x + y == result, x ~ DiscreteUniformDistribution[{1, 6}] &&
 y ~ DiscreteUniformDistribution[{1, 6}]],
 {result, 2, 12, 1}]
```

```
{1/36, 1/18, 1/12, 1/9, 5/36, 1/6, 5/36, 1/9, 1/12, 1/18, 1/36}
```

> 符号 **&&** 是 **And** 函数的简写。语句 **expr1 && expr2** 和 **And[expr1, expr2]** 是相同的，因此请使用您喜欢的任一形式。当仅连接两个表达式时，**expr1 && expr2** 形式很方便，但对于长表达式，使用带有逗号分隔参数的正式命令名称可能更易于在脑中解析。

使用 BarChart 可视化此结果可能很有用。Table 语句用于生成结果列表（掷出 2、3、4、...、12）作为 ChartLabels 选项，同时也使用了 PlotLabel。

```
BarChart[probs, ChartLabels -> Table[i, {i, 2, 12, 1}],
 PlotLabel -> "Probability of rolling sums on two dice"]
```

![](img/60910083cb2403a38f4aea323205abb9_284_0.png)

## 使用分布

前面的示例介绍了 Probability 命令，并使用 DiscreteUniformDistribution 命令来描述某一类型的事件。Wolfram Language 为 Mathematica 用户提供了大量用于处理和建模各种行为的分布。这些分布包括一元分布、多元分布、连续分布和离散分布，此外还有针对金融等领域的专用分布。

可以对分布进行采样，如前面使用 Probability 命令从离散均匀分布中采样以模拟掷骰子结果所示。还可以计算分布的属性，例如概率密度函数（PDF）、累积分布函数（CDF）、度量和矩。以下示例显示了前面使用的离散均匀分布的概率密度函数。

```
PDF[DiscreteUniformDistribution[{1, 6}], x]
```

```
{
\frac{1}{6}   1 \leq x \leq 6
0     True
}
```

可以为 Wolfram Language 中的任何分布计算概率密度函数，例如均值为 0、标准差为 1 的正态分布。

```
Plot[PDF[NormalDistribution[0, 1], x], {x, -3, 3}, Filling -> Axis]
```

![](img/60910083cb2403a38f4aea323205abb9_285_0.png)

PDF 命令的输出甚至可以作为用户定义函数定义的一部分。以下示例创建了一个基于均值为 0、标准差为 1 的正态分布概率密度函数的函数 myFun。然后使用 myFun 计算特定点上的概率密度函数值。

```
myFun[x_] := PDF[NormalDistribution[0, 1], x]
```

```
myFun[0]
```

\frac{1}{\sqrt{2 \pi}}

接下来，myFun 与 Table 一起用于创建点列表。

```
points = Table[{x, myFun[x]}, {x, -3, 3, 1}];
```

```
ListPlot[points, PlotStyle -> {Red, PointSize[Medium]}]
```

![](img/60910083cb2403a38f4aea323205abb9_285_1.png)

现在，可以使用 myFun 绘制概率密度函数，并通过 Show 命令将其放置在与数据点相同的坐标轴上。

```
Show[
Plot[myFun[x], {x, -3, 3}, Filling -> Axis],
ListPlot[points, PlotStyle -> {Red, PointSize[Medium]}]]
```

![](img/60910083cb2403a38f4aea323205abb9_286_0.png)

如果你阅读过关于使用图形原语创建图表的章节，那么你就会知道图形是按顺序生成的：第一个放在最下面，下一个堆叠在其上，依此类推。Show 命令做了类似的事情。在此示例中，ListPlot 作为第二个参数传递，以便点出现在曲线之上。如果在传递给 Show 命令时反转 Plot 和 ListPlot 命令的顺序，你仍然会看到点，但它们会出现在曲线下方（或后面）。

此类示例也适合与 Manipulate 一起使用。以下命令创建了一个交互模型，可用于探索更改正态分布的均值和标准差参数的效果。

![](img/60910083cb2403a38f4aea323205abb9_287_0.png)

## 统计

Wolfram Language 对统计操作提供了全面的支持，为高级和专业用户提供了深度功能。本节将探讨用于计算基本度量、曲线拟合和可视化统计信息的一些命令。

## 描述性统计

Mathematica 可以计算各种数据度量，包括均值和中位数；方差、标准差和四分位距；偏度和峰度；以及多组数据的协方差和相关系数。与其他 Wolfram Language 命令一样，统计命令遵循相同的有意命名风格，即使之前未使用过某个命令，也能轻松猜出其名称。

```
data = {1, 2, 2, 3, 3, 3, 4, 4, 4, 4, 5, 5, 5, 5, 5};
```

```
Mean[data]
```

\frac{11}{3}

```
Median[data]
```

4

```
Commonest[data]
```

```
{5}
```

> 我知道你在想什么——没有 **Mode** 命令？在 Wolfram Language 命名惯例中，这是一个罕见的偏离（请原谅这个双关语！），即查找数据集中众数（或最常见值）的命令名称。在 Wolfram Language 中，此操作的命令名称为 **Commonest**，因为 **Mode** 是系统用于其他目的的保留符号。但是，如果你真的想在程序中使用该特定名称，可以定义自己的名为 `mode` 的函数，定义为 `mode[list_]:=Commonest[list]`。

这些命令适用于任意数据，例如包含符号值的数据集。

```
Mean[{p1, p2, p3, p4, p5}]
```

\frac{1}{5} (p1 + p2 + p3 + p4 + p5)

```
Commonest[{x, x^2, x^2, x^3, x^3, x^3}]
```

```
{x^3}
```

还有用于其他度量的命令，例如 **Variance**、**StandardDeviation**、**InterquartileRange**、**Covariance** 和 **Correlation**。

```
data = {1, 2, 2, 3, 3, 3, 4, 4, 4, 4, 5, 5, 5, 5};
```

```
Variance[data]
```

```
5/3
```

```
StandardDeviation[data]
```

```
\sqrt{\frac{5}{3}}
```

