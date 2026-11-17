

```
Plot[{Sin[x], Sin[2 x]}, {x, 0, 2 Pi},
PlotLegends -> "Expressions"]
```

![](img/60910083cb2403a38f4aea323205abb9_196_0.png)

TraditionalForm 对各种用途都很有用，包括更改输入和输出单元格的外观。单元格可以通过单击“单元格”菜单，选择“转换为”，然后选择 TraditionalForm 来转换为 TraditionalForm。要将单元格恢复为默认外观，请单击“单元格”菜单，选择“转换为”，然后选择 StandardForm。

PlotLegend 也接受其标签的显式设置。如果绘制了多条曲线，则可以通过将标签放在列表中来定义多个标签。

```
Plot[{Sin[x], Sin[2 x]}, {x, 0, 2 Pi},
PlotLegends -> {"first curve", "second curve"}]
```

![](img/60910083cb2403a38f4aea323205abb9_196_1.png)

图例的样式基于图表本身的样式，因此如果对图表进行了自定义，图例样式将自动匹配。

```
Plot[{Sin[x], Cos[x]}, {x, 0, 2 π},
PlotStyle -> {Directive[Red, Thick], Directive[Gray, Thick, Dashed]},
PlotLegends -> "Expressions"]
```

![](img/60910083cb2403a38f4aea323205abb9_197_0.png)

图例本身可以高度自定义和样式化。新用户可能最感兴趣的是更改图例的位置，可以通过将选项设置包装在 Placed 中来调整。在以下示例中，Placed 用于将图例移动到图表顶部。

```
Plot[{Sin[x], Cos[x]}, {x, 0, 2 π},
PlotStyle -> {Directive[Red, Thick], Directive[Gray, Thick, Dashed]},
PlotLegends -> Placed["Expressions", Top]]
```

![](img/60910083cb2403a38f4aea323205abb9_197_1.png)

Placed 的其他可能设置包括 Bottom 和 Left。

作为创建图例的替代方案，函数 Callout 可用于在图形中的特定位置创建标签。Callout 未列为 Plot 语句末尾附近的选项，而是包装在第一个元素周围，即正在绘制的函数。Callout 接受两个参数：正在绘制的函数或数据，然后是用于标签的表达式——最常见的是文本字符串。

```
Plot[{Callout[Sin[x], "sin(x)"], Callout[Cos[x], "cos(x)"]}, {x, 0, 2 Pi},
PlotStyle -> {Directive[Red, Thick], Directive[Gray, Thick, Dashed]}]
```

![](img/60910083cb2403a38f4aea323205abb9_198_0.png)

Callout 有一个可选的第三个参数来指定位置，出于方便起见，它使用与 PlotLegends 选项可用的相同命名值（Top、Bottom、Left 和 Right）。

```
Plot[{Callout[Sin[x], "sin(x)", Top], Callout[Cos[x], "cos(x)", Bottom]}, {x, 0, 2 Pi},
PlotStyle -> {Directive[Red, Thick], Directive[Gray, Thick, Dashed]}]
```

![](img/60910083cb2403a38f4aea323205abb9_198_1.png)

自动化是本书中的常见主题。当将 Bottom 或 Right 等命名值用作 Callout 的第三个参数时，Mathematica 会为标签选择图表中美观的区域。但是，Callout 的第三个参数也可以是特定值，从而允许精确放置标签。在以下示例中，函数和标签已更改，以显示 x 的正切图，并使用 callout 在 x = 2.5 处标记该函数。

```
Plot[Callout[Tan[x], "tan(x)", 2.5], {x, 0, 2 π}]
```

![](img/60910083cb2403a38f4aea323205abb9_199_0.png)

第三个参数可以作为对应值的符号给出，例如 π。

```
Plot[Callout[Tan[x], "tan(x)", π], {x, 0, 2 π}]
```

![](img/60910083cb2403a38f4aea323205abb9_199_1.png)

本章包含了使用 Plot 和 Plot3D 等命令绘制函数和曲面的许多示例。附加命令 Epilog 允许将点和线等形状添加到此可视化输出中。Epilog 与称为图元的对象一起工作，这些对象将在后续章节中更详细地讨论。目前，Epilog 将用于在前一个示例中绘制的同一条正切线上，在坐标 (π, 0) 处呈现一个点。

```
Plot[Callout[Tan[x], "tan(x)", π], {x, 0, 2 π}, Epilog -> Point[{π, 0}]]
```

![](img/60910083cb2403a38f4aea323205abb9_199_2.png)

可以使用 **PointSize** 更改点的大小。由于现在正在与 **Epilog** 选项一起使用多个命令，因此将它们用花括号括起来以将其转换为列表。

```
Plot[Callout[Tan[x], "tan(x)", Pi], {x, 0, 2 Pi}, Epilog -> {PointSize[Large], Point[{Pi, 0}]}]
```

![](img/60910083cb2403a38f4aea323205abb9_200_0.png)

## 网格和不透明度

许多 3D 图形默认显示网格。虽然这对于评估可能很有用，但有时会妨碍对表面的仔细检查，或者出于美观原因可能需要将其删除。通过设置 **Mesh -> None** 可以轻松删除网格。

```
Plot3D[Sin[x y], {x, 0, Pi}, {y, 0, Pi}, Mesh -> None]
```

![](img/60910083cb2403a38f4aea323205abb9_200_1.png)

使用 3D 表面时的另一个有用选项是 **Opacity**。此选项允许用户设置图形的透明度，0 表示完全透明，1 表示完全不透明。**Opacity** 可用于查看对象内部，如果关闭网格，此效果会更加明显。

```
ParametricPlot3D[{Cos[u], Sin[u] + Cos[v], Sin[v]}, {u, 0, 2 Pi}, {v, -Pi, Pi}, PlotStyle -> Opacity[0.3], Mesh -> None]
```

![](img/60910083cb2403a38f4aea323205abb9_201_0.png)

## 纹理

Mathematica 支持纹理映射，允许用户指定要放置在表面上的纹理。纹理映射对图表可能产生显著影响，尤其是与其他选项结合使用时。

```
SphericalPlot3D[1 + Sin[5 θ] Sin[10 φ]/10, {θ, 0, π}, {φ, 0, 2 π}]
```

![](img/60910083cb2403a38f4aea323205abb9_201_1.png)

现在绘制了同一表面，但设置了选项以移除坐标轴、移除网格、移除边界框、更改背景颜色并将照明调整为中性。

```
SphericalPlot3D[1 + Sin[5 φ] Sin[10 θ]/10, {θ, 0, π}, {φ, 0, 2 π}, Axes → False,
Mesh → None, Boxed → False,
Background → Black, Lighting → "Neutral"]
```

![](img/60910083cb2403a38f4aea323205abb9_202_0.png)

最后，Texture 命令与 PlotStyle 选项一起用于在图表表面上叠加图形。

```
SphericalPlot3D[1 + Sin[5 φ] Sin[10 θ]/10, {θ, 0, π}, {φ, 0, 2 π}, Axes → False,
Mesh → None, Boxed → False, Background → Black, Lighting → "Neutral",
PlotStyle → {Texture[ ]}]
```

![](img/60910083cb2403a38f4aea323205abb9_202_1.png)

可以将图像拖放到 Mathematica 笔记本中，并直接将其用作输入。

通过求值 ExampleData["Texture"] 可以找到内置黑白纹理的完整列表，然后可以通过将其值传递给 ExampleData 命令来访问特定纹理。

```
ExampleData["Texture"]

{{Texture, Bark}, {Texture, Bark2}, {Texture, Bark3}, {Texture, Bricks}, {Texture, Bricks2},
{Texture, Bricks3}, {Texture, Bricks4}, {Texture, Bricks5}, {Texture, Bricks6},
{Texture, Bricks7}, {Texture, Bricks8}, {Texture, BrickWall}, {Texture, Bubbles},
{Texture, Bubbles2}, {Texture, Bubbles3}, {Texture, Cloth}, {Texture, Cloth2},
{Texture, Cloth3}, {Texture, Grass}, {Texture, Grass2}, {Texture, Grass3},
{Texture, Grass4}, {Texture, Grass5}, {Texture, Gravel}, {Texture, Herringbone},
{Texture, Herringbone2}, {Texture, Herringbone3}, {Texture, HexagonalHoles},
{Texture, Leather}, {Texture, Leather2}, {Texture, Leather3}, {Texture, MetalGrates},
{Texture, Mosaic}, {Texture, Mosaic2}, {Texture, Mosaic3}, {Texture, Mosaic4},
{Texture, Mosaic5}, {Texture, Mosaic6}, {Texture, Pigskin}, {Texture, Pigskin2},
{Texture, Pigskin3}, {Texture, Raffia}, {Texture, Raffia2}, {Texture, Raffia3},
{Texture, Sand}, {Texture, Sand2}, {Texture, Sand3}, {Texture, Sand4},
{Texture, Sand5}, {Texture, Sand6}, {Texture, Shingles}, {Texture, Shingles2},
{Texture, Straw}, {Texture, Straw2}, {Texture, Straw3}, {Texture, TileRoof},
{Texture, Wall}, {Texture, Water}, {Texture, Water2}, {Texture, Water3},
{Texture, Wood}, {Texture, Wood2}, {Texture, Wood3}, {Texture, WoodFence}}
```

```
ExampleData[{"Texture", "Bark"}]
```

![](img/60910083cb2403a38f4aea323205abb9_203_0.png)

同样，可以通过求值 ExampleData["ColorTexture"] 找到彩色纹理。

