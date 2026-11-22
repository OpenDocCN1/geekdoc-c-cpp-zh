
到诸如字体样式和大小、线宽和颜色、旋转角度、爆炸视图等属性，以及更多内容（参见 https://matplotlib.org/stable/api/pyplot__summary.html）。

## 使用子图

迄今为止，我们一直使用单个图形，但有时你会希望将两个图并排比较，或将多个图表捆绑到汇总显示中。针对这些情况，Matplotlib 提供了 subplot() 方法。

要了解其工作原理，让我们先为两个不同的正弦波生成数据。

```
In [10]: time = np.arange(-12.5, 12.5, 0.1)
In [11]: amplitude = np.sin(time)
In [12]: amplitude_halved = np.sin(time) / 2
```

比较这些波形的一种方法是将它们绘制在同一个 Axes 中，如下所示：

```
In [13]: plt.plot(time, amplitude, label='sine1')
...: plt.plot(time, amplitude_halved, lw=3, ls='--', label='sine2')
...: plt.legend();
```

这将生成图 19-5 中的输出。默认情况下，曲线在 Qt 控制台中以不同颜色绘制，但由于这是一本黑白书，我们为 amplitude_halved 数据使用了不同的线宽（lw）和线型（ls），以将其与 amplitude 数据区分开。plt.plot() 中的 label 参数也允许使用图例。有关标记和线型可用字符的列表，请访问 https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.plot.html。

![](img/3b0a354c7b79ca72ad906e36596b24ff_578_0.png)

图 19-5：在同一个 Axes 对象中绘制的两个正弦波

如果你要比较多个曲线，单个图表可能会变得杂乱且难以阅读。在这些情况下，你会希望使用由 subplot() 方法创建的单独堆叠图。图 19-6 描述了此方法的语法，其中四个子图（Axes）被放置在一个 Figure 容器中。

![](img/3b0a354c7b79ca72ad906e36596b24ff_579_0.png)

图 19-6：理解 subplot() 方法

子图将按网格排列，传递给 subplot() 方法的前两个参数指定此网格的尺寸。第一个参数表示网格中的行数，第二个参数表示列数，第三个参数是活动子图的索引（在图中以灰色突出显示）。

活动子图是你在调用 plot() 或 scatter() 等方法时当前正在绘制的子图。与 Python 中的大多数事物不同，第一个索引是 1，而不是 0。

Matplotlib 使用一个称为“当前图形”（current figure）的概念来跟踪当前正在处理哪个 Axes。例如，当你调用 plt.plot() 时，pyplot 会创建一个新的“当前图形”Axes 来进行绘制。这就是为什么在处理图表时必须在控制台中按 CTRL-ENTER。一旦你按下 ENTER，图表即完成，并会排队一个新的“当前图形”。在使用多个子图时，index 参数告诉 pyplot 哪个子图代表“当前图形”。

> 为方便起见，你不需要在 subplot() 参数中使用逗号。例如，plt.subplot(223) 的作用与 plt.subplot(2, 2, 3) 相同，尽管它可能可读性较差。

现在，让我们将正弦波绘制为两个单独的堆叠图。过程是调用 subplot() 方法并更改其活动子图参数以更改当前子图。对于每个当前子图，plot() 方法将发布特定于该子图的数据，如下所示：

```
In [14]: plt.subplot(2, 1, 1)
...: plt.plot(time, amplitude, label='sine1')
...: plt.legend(loc='upper right')
...:
...: plt.subplot(2, 1, 2)
...: plt.ylim(-1, 1)
...: plt.plot(time, amplitude_halved, label='sine2')
...: plt.legend(loc='best');
```

请注意，如果你不在第二个图上设置 y 轴限制，pyplot 会自动缩放图表，使两个子图看起来相同。因为我们使用 ylim() 方法手动设置了比例，所以很明显第二个正弦波的振幅是第一个的一半（图 19-7）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_580_0.png)

图 19-7：在两个水平子图中显示的正弦波

这些图表看起来有点拥挤。让我们通过调用 tight_layout() 方法并传递一个 pad 值来给它们留出一些空间。pad 值越大，图表之间的间距越大，尽管可容纳的空间有限制。还有其他参数可用于精细调整显示；例如，可以使用 h_pad 和 w_pad 填充相邻子图边缘之间的高度和宽度。

使用箭头键调出之前的代码，并添加 tight_layout() 方法，如下所示：

```
In [15]: plt.subplot(2, 1, 1)
...: plt.plot(time, amplitude, label='sine1')
...: plt.legend(loc='upper right')
...:
...: plt.subplot(2, 1, 2)
...: plt.ylim(-1, 1)
...: plt.plot(time, amplitude_halved, label='sine2')
...: plt.legend(loc='best')
...:
...: plt.tight_layout(pad=2)
```

这将生成图 19-8 中的图表。现在很清楚哪个 x 轴对应哪个子图。

![](img/3b0a354c7b79ca72ad906e36596b24ff_581_0.png)

图 19-8：在图形上调用 tight_layout() 的结果

你刚刚了解了 subplot() 方法如何让你将图形细分为不同的绘图区域，然后将绘图命令集中在单个子图上。为了帮助你管理更复杂的图表，Matplotlib 提供了 GridSpec 类，我们将在下一节中介绍。

## 测试你的知识

- 1. Axes 对象表示：
  - a. 图表的 x、y 和 z 轴
  - b. 图表的单个元素，例如标题和图例
  - c. 单个图形元素的容器
  - d. 空白画布

- 2. 判断正误：对于复杂的图表，以及打算作为大型项目一部分重复使用的方法和脚本，Matplotlib 文档建议使用面向对象的样式。

- 3. 哪段代码会生成一个宽四列、高三行且第二个子图处于活动状态的子图网格？
  - a. plt.subplot(3, 4, 1)
  - b. plt.subplots(3, 4, 2)
  - c. plt.subplot(4, 3, 2)
  - d. plt.subplot(342)

- 4. `%matplotlib qt` 魔法命令用于：
  - a. 在控制台中启用图形
  - b. 在 Jupyter Notebook 中允许交互式图形
  - c. 打开带有交互式控件的外部窗口
  - d. 在使用外部窗口后恢复内联图形

- 5. 使用以下数据创建一个 Python 字典，记录火箭高度：Atlas: 57，Falcon9: 70，Saturn V: 111，Starship: 120。绘制数据的柱状图，将 y 轴标记为表示米单位的高度，并将柱宽设置为 0.3。

## 使用 GridSpec 构建多面板显示

matplotlib.gridspec 模块包含一个 GridSpec 类，它允许你将 Figure 拆分为一个子区域网格。这反过来又可以帮助你创建宽度和高度不同的子图。生成的 *多面板* 显示对于在演示文稿和报告中汇总信息非常有用。

### 构建火星多面板显示

让我们通过一个示例来学习：想象你正在研究火星上一个古老的湖床。你想总结一些关于赤铁矿、褐铁矿和矾矾石（三种与水成环境相关的含铁矿物）的发现。你已经为一张汇总图（图 19-9）草拟了布局，现在想使用 Matplotlib 来创建它。

![](img/3b0a354c7b79ca72ad906e36596b24ff_582_0.png)

图 19-9：火星研究汇总图的草图（使用表 19-2 中的 xkcd() 方法生成）

如果你想保存代码，可以在 Spyder 文本编辑器或 Jupyter Notebook 中创建此项目，而不是在控制台中。你已经在第 4、5 和 6 章中在这些应用程序里使用过 Matplotlib。如果你在 Jupyter Notebook 中工作，定义图表的所有代码都应包含在同一个单元格中。

首先，如果你还没有这样做，请导入 NumPy 和 Matplotlib：

```python
In [16]: import numpy as np
```

```python
In [17]: import matplotlib.pyplot as plt
```

现在，调用 GridSpec 创建一个 3x3 网格，并将生成的对象赋值给名为 gs（grid spec 的缩写）的变量。在控制台中，在此语句后使用 CTRL-ENTER，因为我们现在将开始定义子图：

```python
In [18]: gs = plt.GridSpec(3, 3)
```

前面的代码创建了一个包含三行三列的网格。要在此网格中放置子图，你需要对 gs 对象进行索引。与 subplot() 方法不同，索引从 0 开始，而不是 1。

图 19-10 显示了子图位置及其网格索引。要放置左上角的子图（用于保存直方图，如图 19-9 所示），请使用 gs[0, :2]。这引用第一行 [0] 和第一、二列 [:-2]。因此，子图跨越第一行的前两列。同样，gs[:2, 2] 跨越第三列的前两行，而 gs[2, 1] 将该子图放置在第三行的中心。

![](img/3b0a354c7b79ca72ad906e36596b24ff_583_0.png)

图 19-10：图 19-9 草图的子图，并标注了它们的 GridSpec 索引

在汇总图中构建子图之前，你需要使用图 19-10 中的索引指定其网格位置。现在让我们为
