

选中图形后，可以使用 **Drawing Tools** 自定义其外观。例如，**Stroke** 部分中的工具可用于更改颜色、不透明度、粗细和虚线样式。

```
Plot[Sin[x], {x, 0, 2 Pi}]
```

![](img/60910083cb2403a38f4aea323205abb9_181_0.png)

使用 **Drawing Tools** 调色板，可以轻松将上图更改为紫色、更粗且带虚线。生成的图形将类似于以下屏幕截图。

![](img/60910083cb2403a38f4aea323205abb9_181_1.png)

通过选择图形并单击 **Drawing Tools** 中 **Settings** 部分的重置按钮，可以将图形重置为默认外观。这非常方便，尤其是因为更改的设置（如粗细）会保留并应用于添加到图形的新组件；如果发生这种情况，选择新添加的组件并单击重置按钮将应用默认设置，这将删除自定义内容（例如虚线）。

使用 Suggestions Bar 而非 **Drawing Tools**（或反之）有什么优势？Suggestions Bar 的一个优势是它会打印其应用的选项的 Wolfram Language 语法，而 **Drawing Tools** 则不会。

除了编辑图形，**Drawing Tools** 还可用于向图形添加其他图形和文本组件。这允许使用箭头、描述和数学排版对图形进行交互式注释，在为讲义、报告和出版物准备图形时非常有用。以下示例显示了使用 **Drawing Tools** 添加箭头和文本元素后注释的图表。

```
Plot[Sin[x], {x, -2 Pi, 2 Pi}]
```

![](img/60910083cb2403a38f4aea323205abb9_182_0.png)

![](img/60910083cb2403a38f4aea323205abb9_182_1.png)

Drawing Tools 还可用于构建完整的图表或图形。要创建新图形，请从 Graphics 菜单中选择 New Graphic 以创建空白绘图区域。如有需要，调整画布大小并使用 Drawing Tools 添加和编辑组件。以下显示了使用 Drawing Tools 构建的图表示例。

![](img/60910083cb2403a38f4aea323205abb9_183_0.png)

> 在新绘图中添加线条时，拖动时按住 Shift 键即可绘制完全直线。拖动对象时还要注意弹出的蓝色线条；这些是对齐指南，可帮助您对齐、居中和排列组件。（如果看不到对齐指南，请打开 Drawing Tools 的 Settings 部分，然后单击左侧的对齐指南按钮将其打开。）

Drawing Tools 添加的每个组件都可以单独选择以进行进一步编辑、移动或删除。这使得通过更改元素或添加新元素来调整现有图形变得容易。

> 如果组件太靠近另一个组件而难以选择，请选择您不感兴趣的组件，并使用 Operations 部分中的工具将其发送到后面；这将重新排序图层，使您想要选择的组件更靠近前面，因此更容易选择。

## 使用助手调色板的选项模板

迄今，示例已展示如何使用 Suggestions Bar 和 **Drawing Tools** 将选项应用于图形。另一种方法是使用调色板创建选项模板。就像调色板在使用自由格式输入和直接键入 Wolfram Language 命令之间提供中间步骤一样，调色板可以在 **Drawing Tools** 的交互式编辑功能与直接应用选项所提供的更精细控制之间发挥类似作用。

使用 **Basic Math Assistant** 或 **Classroom Assistant** 调色板自定义图表非常简单：只需创建图表，将光标放置在包含绘图命令的单元格中的任何位置，导航到调色板中相应的 **2D** 或 **3D** 部分，然后从 **Options** 部分的下拉按钮中选择一个选项。

以下显示了两个图表示例：第一个没有任何选项，第二个是通过从 **Basic Math Assistant** 调色板的 **Options** 部分进行选择来应用选项。

![](img/60910083cb2403a38f4aea323205abb9_184_0.png)

为什么使用调色板粘贴选项模板？对于喜欢可视化菜单的用户，调色板对一些最常用选项进行了很好的展示。与 Suggestions Bar 不同，调色板中的按钮始终相同，无论可用的输出类型如何，因此如果您偏爱看到相同菜单的便利性，那么调色板适合您。

## 直接使用 Wolfram Language 命令使用选项

自定义图形输出最有效的方法是直接使用 Wolfram Language 指定选项。这对外观元素提供了更精细的控制，并可用于所有选项——而不仅仅是 Suggestions Bar、Drawing Tools 或调色板菜单中呈现的选项。

### 查找选项

查找特定命令可用的选项很容易：对特定函数求值 Options 命令会给出完整列表，显示可用选项及其默认值。例如，以下是 Plot 可用的前 10 个选项。

```
Take[Options[Plot], 10]
```

```
{AlignmentPoint -> Center, AspectRatio -> 1/GoldenRatio, Axes -> True,
AxesLabel -> None, AxesOrigin -> Automatic, AxesStyle -> {}, Background -> None,
BaselinePosition -> Automatic, BaseStyle -> {}, ClippingStyle -> None}
```

> Take 是一个有用的命令，用于显示列表的前 n 个元素。这里我们使用它仅显示前 10 个选项，而不是 Plot 命令可用的相当长的完整 60 个选项列表。有关 Take 的更多信息，请参阅第 17 章：线性代数。

不过，通常文档中相关函数页面会提供更全面的选项列表。导航到命令（例如 Plot）的函数页面，向下滚动并展开 Options 部分。将提供相关选项列表，展开特定选项将显示应用该选项的示例。

> 请记住，在文档中心中导航到任何命令函数页面的快捷方法是：突出显示命令名称，单击 Help 菜单，然后选择 Find Selected Function。

在向命令添加选项时，Mathematica 的 Code Assistance 也很有用；它会在将选项键入输入单元格时建议最常见的设置，这些建议可以单击以粘贴到输入单元格中。

![](img/60910083cb2403a38f4aea323205abb9_186_0.png)

### 自定义图表的一些有用选项

如果不复制文档的整个部分，就不可能强调每个有用的绘图选项。话虽如此，将提供一些最常用和最有用选项的概述，希望能激励读者继续自行探索。

#### PlotTheme

**PlotTheme** 选项可用于更改图表的整体外观，并可能影响颜色、粗细、坐标轴和框架等属性。此选项非常有用，因为相同的主题可以应用于不同类型的图表，以在结果中实现一致的外观，而无需为每个命令单独调整各个选项设置。例如，以下是使用 "Business" 设置的两个图表。

```
GraphicsRow[{
 Plot[{Sin[x], Cos[x]}, {x, 0, 2 Pi}, PlotTheme -> "Business"],
 Plot3D[Sin[x y], {x, -2, 2}, {y, -2, 2}, PlotTheme -> "Business"]
 }]
```

![](img/60910083cb2403a38f4aea323205abb9_186_1.png)

以下是使用 "Scientific" 设置的两个图表。

```
GraphicsRow[{
 Plot[{Sin[x], Cos[x]}, {x, 0, 2 Pi}, PlotTheme -> "Scientific"],
 Plot3D[Sin[x y], {x, -2, 2}, {y, -2, 2}, PlotTheme -> "Scientific"]
 }]
```

![](img/60910083cb2403a38f4aea323205abb9_187_0.png)

可以将更多选项应用于已设置 PlotTheme 选项的图表，因此如果需要，可以更改特定功能以进一步自定义结果。

> 如果要切换到以前版本的 Mathematica 中使用的默认样式，可以使用 PlotTheme -> "Classic" 选项设置。

#### PlotStyle

PlotStyle 选项可用于控制虚线、颜色和粗细等多种不同功能。这些功能通常可以使用符号形式或数值来指定。例如，以下使用特殊名称——Orange 和 Dashed——作为选项设置。

```
Plot[Sin[x], {x, 0, 2 Pi}, PlotStyle -> {Orange, Dashed}]
```

![](img/60910083cb2403a38f4aea323205abb9_187_1.png)

