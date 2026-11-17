

```
Show[Plot[x^2, {x, 0, 5}], ListPlot[{1, 4, 9, 16, 25}, PlotStyle -> {Red, PointSize[Medium]}]]]
```

![](img/60910083cb2403a38f4aea323205abb9_158_0.png)

## 可视化二维数字列表

本章迄今所示的示例均使用了一维数据集，但许多测量通常以二维数据集的形式表示。Wolfram 语言中的数据可视化命令旨在同时处理一维和多维数据。

当像 ListPlot 这样的命令接收到一维列表时，默认该列表包含对应于 x 值 1、2 等等的 y 值。ListPlot 还接受 (x, y) 对列表，而不仅仅是作为 y 坐标的单个高度值。以下两个示例产生等效输出。

```
ListPlot[{1, 4, 9, 16, 25}]
```

![](img/60910083cb2403a38f4aea323205abb9_158_1.png)

```
ListPlot[{{1, 1}, {2, 4}, {3, 9}, {4, 16}, {5, 25}}]
```

![](img/60910083cb2403a38f4aea323205abb9_159_0.png)

然而，这种更详细的 ListPlot 形式能够绘制数据非连续的列表，例如形式为 (1, 1)、(3, 9)、(5, 25) 的数据集。

```
ListPlot[{{1, 1}, {3, 9}, {5, 25}}]
```

![](img/60910083cb2403a38f4aea323205abb9_159_1.png)

上一节中的其他命令，如 ListLinePlot，也接受二维数据集作为输入。以下示例将三个数据集存储为变量，然后将这些变量放入列表中，作为 ListLinePlot 命令的参数传递。

```
dataset1 = {{1, 1}, {2, 4}, {3, 9}, {4, 16}, {5, 25}};
dataset2 = {{1, 3}, {2, 5}, {3, 7}, {4, 9}};
dataset3 = {{1, 2}, {2, 5}, {3, 9}, {4, 14}, {5, 20}};
ListLinePlot[{dataset1, dataset2, dataset3}]
```

![](img/60910083cb2403a38f4aea323205abb9_159_2.png)

您不必将数据集放入变量中；您可以将它们全部复制粘贴到一个巨大的列表中供 ListLinePlot 使用，但这样复制粘贴可能会很乏味，并且可能会创建一个占用大量空间的非常长的输入单元。

与其他 Wolfram 语言函数一样，数据可视化命令可以与 Manipulate 一起用于创建交互式模型，以探索与数据相关的行为。Manipulate 的一种用途可能是检查当数据集中越来越多的值被绘制时会发生什么。以下示例展示了如何构建有序对列表，其中 x 值为整数，y 值为第 x 个质数，例如 (5, 11)，因为 11 是第 5 个质数。（质数使用 Prime 命令查找。）

```
Manipulate[
ListLinePlot[Table[{n, Prime[n]}, {n, 1, max, 1}], PlotRange -> {{0, 50}, {0, 250}}],
{max, 1, 50, 1}]
```

![](img/60910083cb2403a38f4aea323205abb9_160_0.png)

请记住，可以通过单击控制器右侧的加号图标来展开 Manipulate 滑块的动画控件。动画控件包含一个输入字段，您可以在其中键入该参数的特定值。如果您选择超出预定义范围的值会发生什么？滑块条将以红色高亮显示，以告知您控制器的值超出了给定范围。

## 可视化三维数字列表

以三维可视化列表或数据集与以一维或二维可视化一样容易。迄今所示的许多绘图命令都有 3D 等效命令，例如 ListPlot 和 ListPlot3D。

由于本节将处理比本章前几节更大的数据集，Table 命令被用作生成示例数据集的高效方式，如以下命令所示。

```
data3 =
Table[
N[Sin[x] Cos[y]],
{x, -3, 3, 1},
{y, -3, 3, 1}];
```

data3 变量可以传递给 ListPlot3D 命令，以根据该数据集中的值可视化 3D 表面，并且此 3D 表面与其他对象具有相同的交互性（旋转、平移、缩放）。

```
ListPlot3D[data3]
```

![](img/60910083cb2403a38f4aea323205abb9_161_0.png)

上面的图表看起来不够平滑，这是可以预料的，因为绘制的点数较少。将分配给 data3 的 Table 语句中的步长从 1 减小到 0.1 将呈现更多点，从而使图形看起来更平滑。

若要仅可视化离散数据点而非点之间的连接网格，可以使用 ListPointPlot3D。每个点都应用相同的颜色，因为每个点都代表同一嵌套列表中的一个元素。

```
ListPointPlot3D[data3]
```

![](img/60910083cb2403a38f4aea323205abb9_162_0.png)

与之前的示例一样，Manipulate 提供了一种探索 3D 数据各种绘图函数的简便方法。本章前面的 Table 示例已扩展，以包含第四个参数来在创建数据集时指定步长。以下结果允许用户探索在采样更多点时可视化会发生什么变化。

```
Manipulate[
 func[Table[N[Sin[x] Cos[y], 10], {x, -3, 3, incr}, {y, -3, 3}]],
 {{incr, 1, "*step size*"}, 1, 0.05},
 {{func, ListPlot3D, "function"}, {ListPlot3D, ListPointPlot3D}}]
```

![](img/60910083cb2403a38f4aea323205abb9_162_1.png)

本章前面的 **Manipulate** 语句定义了变量 *data*，该变量用于列表图表并包含 **Initialization** 选项。此 **Manipulate** 语句不使用任何变量定义，而是使用 **Table** 函数内联生成数据集。由于没有定义任何变量，因此此 **Manipulate** 语句不需要 **Initialization** 选项。

## 可视化矩阵

向量和矩阵有专门的可视化命令。**ArrayPlot** 绘制数组的表示形式，用较深的颜色着色代表较大值的方块。

```
ArrayPlot[{{1, 2, 3, 4}, {5, 6, 7, 8}}]
```

![](img/60910083cb2403a38f4aea323205abb9_163_0.png)

**MatrixPlot** 遵循类似的逻辑，其中矩阵中元素的值决定了图中该位置的颜色，负值显示为冷色调（如蓝色），正值显示为暖色调（如橙色）。值的幅度越高，该位置对应的颜色就越强烈。

```
MatrixPlot[{{-10, -5, -1}, {2, 4, 6}, {20, 30, 40}}]
```

![](img/60910083cb2403a38f4aea323205abb9_163_1.png)

如果仅考虑幅度的理解，则 ArrayPlot 是一个不错的选择；但是，如果值的符号很重要，则 MatrixPlot 是合乎逻辑的选择，因为颜色提供了该额外信息。以下示例使用 RandomInteger 命令生成一个 25×25 的随机整数矩阵，值范围从 -100 到 100，然后并排使用 ArrayPlot 和 MatrixPlot 可视化相同的数据集。

```
d = RandomInteger[{-100, 100}, {25, 25}];
{ArrayPlot[d, Frame -> False], MatrixPlot[d, Frame -> False]}
```

![](img/60910083cb2403a38f4aea323205abb9_164_0.png)

> RandomInteger、RandomReal、RandomPrime 和其他命令非常适合生成随机值集。请记住，您可以通过在输入单元中求值 ?*Random* 来查找与给定字符串（如 "Random"）匹配的命令和符号列表。

## 与地理相关的图形

Mathematica 可以创建图形以显示地理信息，包括突出显示城市、国家和感兴趣的区域。函数 GeoGraphics 是一种用于可视化专用数据的函数，并与可以从 Mathematica 访问的策划数据紧密关联。

以下示例使用 GeoPosition 表示加利福尼亚州圣何塞的纬度和经度，然后使用 GeoGraphics 创建地图。

```
GeoGraphics[Point[GeoPosition[{37.2969, -121.819}]]]
```

![](img/60910083cb2403a38f4aea323205abb9_165_0.png)

地图上的点可能会与背景融合。GeoGraphics 可以接受选项以更改地图上点的颜色或大小。添加花括号是创建形式为 {color, size, geoposition} 的列表所必需的。

```
GeoGraphics[{Purple, PointSize[Large], Point[GeoPosition[{37.2969, -121.819}]]]}
```

![](img/60910083cb2403a38f4aea323205abb9_165_1.png)

