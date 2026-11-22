

你应该 _选择一种方法并坚持使用它_。他们建议使用面向对象风格，特别是对于复杂的图表，以及打算作为更大项目一部分重复使用的方法和脚本。

可以肯定的是，初学者觉得 Matplotlib 令人生畏的原因之一，是他们在现有代码中看到了这些方法的混合，例如在 Stack Overflow 等问答网站上。由于这是不可避免的，我建议你通读两种方法的描述，以便你能为自己做出明智的选择，并在旧代码或教程中遇到另一种方法时有所了解。

### 使用 pyplot 方法

要使用 pyplot 方法生成简单图表，请使用 Jupyter Qt 控制台。要从基础环境启动控制台，请打开 Anaconda 提示符（Windows）或终端（macOS 或 Linux）。

首先，运行以下命令（如果提示符名称中包含 "base"，可以忽略此命令）：

```
conda activate base
```

接下来，输入以下内容：

```
jupyter qtconsole
```

现在，将 Matplotlib 的 pyplot 模块导入控制台。为方便起见，并按照惯例，你应该使用别名 plt：

```
In [1]: import matplotlib.pyplot as plt
```

默认情况下，控制台中的图表将 _内联_ 显示（在控制台内）。要启用图表交互性（例如缩放和平移），可以使用魔法命令 `%matplotlib qt`。后续图表将在带有工具栏的外部 Qt 窗口中呈现。要恢复内联绘图，请使用 `%matplotlib inline` 魔法命令。

> **注意**  
> _在 Jupyter Notebook 中，你也可以使用 `%matplotlib notebook` 来启用单元格内交互性。不过，由于渲染在服务器端完成，这可能会导致绘制图表时出现一些延迟。_

现在，导入 NumPy 并使用它生成一个用于绘图的简单一维数组：

```
In [2]: import numpy as np
```

```
In [3]: data = np.arange(5, 10)
```

```
In [4]: data
Out[4]: array([5, 6, 7, 8, 9])
```

要绘制数据，请将其传递给名副其实的 plot() 方法：

```
In [5]: plt.plot(data);
```

行末的分号会抑制 Figure 对象名称的显示，你不需要它。现在你应该在控制台中看到图 19-3。

![](img/3b0a354c7b79ca72ad906e36596b24ff_574_0.png)

图 19-3：简单的自动生成折线图

这里有两点值得注意：我们在代码中没有显式引用 Figure 或 Axes 对象，因为 pyplot 在幕后处理了这些内容。我们也没有指定要在图表中显示哪些元素，包括沿 x 轴和 y 轴显示的刻度和值。相反，Matplotlib 查看了你的数据，并对你想要的图表类型以及如何对其进行注释做出了智能选择。

同样，plot() 方法用于绘制折线图，scatter() 用于绘制散点图，bar() 用于绘制柱状图，hist() 用于绘制直方图，pie() 用于绘制饼图，等等。我们将在接下来的章节中介绍其中许多方法，你也可以访问 https://matplotlib.org/stable/plot_types/index。

这些方法的自动化特性在你想要快速探索数据集时很有用，但生成的图表通常过于简单，不适合用于演示文稿或报告。一个问题是，plt.plot() 等方法的默认配置假设你希望每个轴的大小与输入数据的范围匹配（例如，如果数据限制在 5 到 8 之间，则 x 轴从 5 到 8，而不是 0 到 10）。它还假设你不需要图例、标题或轴标签，并且希望线条和标记以蓝色绘制。情况并不总是如此，因此 pyplot 提供了许多方法来使用标题、轴标签、网格等来美化图表。我们将在下一节介绍这些内容。

## 使用 pyplot 方法创建和操作图表

尽管 pyplot 被认为比面向对象风格更简单，但它仍然可以生成非常精巧的图表。为了演示，让我们使用一些 pyplot 方法来创建比图 19-3 中所示更复杂的图表。

悬链线是链条两端悬挂时所呈现的形状。它是自然界和建筑中常见的形状，例如在风压下的方形帆船以及密苏里州圣路易斯的著名拱门。你可以在控制台窗口中输入以下代码来生成悬链线，其中 cosh(x) 表示 x 值的双曲余弦：

```
In [6]: import numpy as np
In [7]: x = np.arange(-5, 5, 0.1)
In [8]: y = np.cosh(x)
```

现在，让我们使用宽度为 3 的黑色线条绘制悬链线，并添加标题、轴标签、轴值限制和背景网格。请务必在前六行后使用 CTRL-ENTER 以防止过早生成图表。在最后一行之后，你可以按 ENTER。

```
In [9]: plt.title('A Catenary')
    ...: plt.xlabel('Horizontal Distance')
    ...: plt.ylabel('Height')
    ...: plt.xlim(-8, 8)
    ...: plt.ylim(0, 60)
    ...: plt.plot(x, y, lw=3, color='k');
```

对于线条颜色，'k' 表示 "black" 的单字符简写表示法。你可以在 https://matplotlib.org/stable/tutorials/colors/colors.html 上查看更多颜色选项，并在 https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.html 上了解更多 plt.plot() 参数。你的输出应该类似于图 19-4。

在 Matplotlib 中，在图表画布上呈现的元素（如标题、图例或线条）称为 Artist 对象。标准图形对象（如矩形、圆形和文本）称为原始 Artist。保存原始元素的对象（如 Figure、Axes 和 Axis 对象）称为容器 Artist。

![](img/3b0a354c7b79ca72ad906e36596b24ff_576_0.png)

图 19-4：悬链线折线图

用于绘图和处理 Artist 的一些常见 pyplot 方法分别列于表 19-1 和表 19-2 中。要查看完整列表，请访问 https://matplotlib.org/stable/api/pyplot_summary.html。单击此在线列表中的方法名称将转到有关方法参数的详细信息，以及示例应用程序。要了解有关 Artist 的更多一般信息，请访问 https://matplotlib.org/stable/tutorials/intermediate/artists.html。

表 19-1：用于创建图表的有用 pyplot 方法

| 方法 | 描述 | 示例 |
| :--- | :--- | :--- |
| bar | 绘制柱状图 | plt.bar(x, height, width=0.8) |
| barh | 绘制水平柱状图 | plt.barh(x, height) |
| contour | 绘制等高线图 | plt.contour(X, Y, Z) |
| contourf | 绘制填充等高线图 | plt.contourf(X, Y, Z, cmap='Greys') |
| hist | 绘制 2D 直方图 | plt.hist(x, bins) |
| pie | 显示饼图 | plt.pie(x=[8, 80, 91], labels=['A', 'B', 'C']) |
| plot | 将数据绘制为线条/标记 | plt.plot(x, y, 'r-+') # 红色十字 |
| polar | 绘制极坐标图 | plt.polar(theta, r, 'bo') # 蓝色圆点 |
| scatter | 绘制散点图 | plt.scatter(x, y, marker='o') |
| stem | 绘制到 y 坐标的垂直线 | plt.stem(x, y) |

表 19-2：用于操作图表的有用 pyplot 方法

| 方法 | 描述 | 示例 |
| :--- | :--- | :--- |
| annotate | 向 Axes 添加文本、箭头 | plt.annotate('text', (x, y)) |
| axis | 设置轴属性（最小值、最大值） | plt.axis([xmin, xmax, ymin, ymax]) |
| axhline | 添加水平线 | plt.axhline(y, loc, lw=5) |
| axvline | 添加垂直线 | plt.axvline(x_loc, lw=3, c='red') |
| close | 关闭图表 | plt.close() |
| draw | 如果交互模式关闭，则更新 | plt.draw() |
| figure | 创建或激活图表 | plt.figure(figsize=(4.0, 6.0)) |
| grid | 添加网格线 | plt.grid() |
| imshow | 将数据显示为图像 | pic = plt.imread('img.png')<br>plt.imshow(pic, cmap='gray') |
| legend | 在 Axes 上放置图例 | plt.plot(data, label='Data')<br>plt.legend() |
| loglog | 在每个轴上使用对数缩放 | plt.loglog() |
| minorticks_off | 从轴中移除次要刻度 | plt.minorticks_off() |
| minorticks_on | 在轴上显示次要刻度 | plt.minorticks_on() |
| savefig | 保存为 .jpg、.png、.pdf 等 | plt.savefig('filename.jpg') |
| semilogx | 在 x 轴上使用对数缩放 | plt.semilogx() |
| semilogy | 在 y 轴上使用对数缩放 | plt.semilogy() |
| set_cmap | 设置颜色映射 | plt.set_cmap('Greens') |
| show | 显示从终端运行或交互模式关闭时的图表 | plt.show() |
| subplot | 在图表上创建子图 | plt.subplot(nrows, ncols, index) |
| text | 向 Axes 添加文本 | plt.text(x, y, 'text') |
| tight_layout | 调整子图中的填充 | plt.tight_layout(pad=3) |
| title | 向 Axes 添加标题 | plt.title('text') |
| xkcd | 启用 xkcd 手绘风格* | plt.xkcd() |
| xlabel | 设置 x 轴标签 | plt.xlabel('text') |
| xlim | 设置 x 轴限制 | plt.xlim(xmin, xmax) |
| xticks | 设置刻度信息 | plt.xticks([0, 2], rotation=30) |
| ylabel | 设置 y 轴标签 | plt.ylabel('text') |
| ylim | 设置 y 轴限制 | plt.ylim(ymin, ymax) |
| yticks | 设置刻度信息 | plt.yticks([0, 2], rotation=30) |

*要获得最佳效果，应安装 Humor Sans 字体。

请注意，表中的代码示例表示简单情况。大多数方法接受许多参数，让你能够针对...精细调整你的图表。
