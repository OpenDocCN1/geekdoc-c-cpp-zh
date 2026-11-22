

让我们将表 16-2 保存为逗号分隔值（.csv）文件，并使用 seaborn 查看死亡人数、每 10 万人口中的死亡率和病死率之间的关系：

```python
import pandas as pd
import seaborn as sns

sns.set_style('whitegrid')
df = pd.read_csv('johns_hopkins_covid_stats_apr_2021.csv')
scatter = sns.scatterplot(data=df,
                          x='Deaths',
                          y='Deaths/100K Pop1',
                          hue='Country',
                          style='Country',
                          size='Fatality Rate',
                          sizes=(50, 200))

scatter.legend(loc='center right', bbox_to_anchor=(1.4, 0.5), ncol=1);
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_460_0.png)

导入 pandas 和 seaborn 后，你设置图表样式，使其具有白色背景和网格线。然后，以 .csv 格式的数据被加载为名为 df 的 pandas DataFrame。创建散点图（scatter）只需一条命令。标记颜色（hue）和形状（style）基于国家，其大小反映病死率，大小范围为 50 到 200。你通过创建图例并调用图表来完成。请注意，通过使用表 16-2 中的 DataFrame 列名，代码易于阅读和理解。

尽管 seaborn 是建立在 Matplotlib 之上的抽象层，但它提供对底层 Matplotlib 对象的访问，因此你仍然可以对图表进行精确控制。当然，你需要一定程度了解 Matplotlib，才能以这种方式调整 seaborn 的默认设置。

与 Matplotlib 生成的图表相比，seaborn 图表被认为更具吸引力，因此更适合出版和演示。如果你只需要用更简单的代码和更好的默认设置制作静态图像，它是一个不错的选择。

即使你选择使用 Matplotlib 而不是 seaborn 封装器，你仍然可以导入 seaborn 并使用其主题来改善图表的视觉外观。示例，请参见 https://python-graph-gallery.com/106-seaborn-style-on-matplotlib-plot 和 https://seaborn.pydata.org/generated/seaborn.set_theme.html#highlight-themes。

## pandas 绘图 API

前一章讨论的 pandas 库拥有自己的绘图 API。pandas.plot()（https://pandas.pydata.org/pandas-docs/stable/user_guide/visualization.html）。该 API 已成为创建 2D 图表的事实标准，因为它可以使用 Matplotlib 和许多其他库作为其绘图后端。这使得你可以使用 pandas 学习一组绘图命令，然后将其应用于各种用于静态或交互式图表的库。

在 pandas 中进行绘图可以说是使用 Python 创建可视化的最简单方法。它特别适合用于数据探索的快速“一次性”图表。让我们来看看：

```python
import pandas as pd

female_ht_vs_wt = {'height': [137, 152, 168, 183, 198, 213],
                   'weight': [31.2, 42.5, 58.8, 72.3, 85.5, 108.3]}
df = pd.DataFrame(female_ht_vs_wt)
df.plot(kind='scatter', x='weight', y='height')
df.plot.bar(weight='height');
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_461_0.png)

![](img/3b0a354c7b79ca72ad906e36596b24ff_461_1.png)

导入 pandas 并创建一个包含女性身高与体重测量值的 Python 字典后，我们将字典转换为 pandas DataFrame。最后两行代码即可立即构建两个图表！还有什么比这更简单的呢？

这些图表非常简单，缺乏任何交互性，但别担心，pandas 与其他绘图库配合良好。只需付出很少努力，你就可以切换到替代绘图工具以获得更多功能。通过将 pandas 的绘图后端更改为 HoloViews（我们稍后将讨论的一个库），你可以生成交互式图表，允许你缩放、平移、保存，并将光标悬停在点上以查看其值。以下是代码及其结果示例：

```python
import pandas as pd

pd.options.plotting.backend = 'holoviews'

female_ht_vs_wt = {'height': [137, 152, 168, 183, 196, 213],
                   'weight': [31.2, 45.2, 58.8, 72.3, 84.5, 108.3]}

df = pd.DataFrame(female_ht_vs_wt)
df.plot(kind='scatter', x='weight', y='height')
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_462_0.png)

请注意，尽管更改了绘图库，你不需要更改原始绘图代码中的任何一行。要查看 Pandas .plot() API 的其他一些即插即用替代方案，请参见 https://pyviz.org/high-level/index.html#pandas-plot-api/。

## Altair

Altair 是一个开源的 Python 统计可视化库，与 pandas DataFrames 紧密对齐。它在寻找快速可视化小型数据集的方法的人们中很受欢迎。

Altair 自动处理大量绘图细节，让你专注于想要做什么，而不是按钮操作的“怎么做”部分。与前一节中的女性身高与体重示例类似，你只需将数据列链接到编码通道（例如 x 轴和 y 轴），即可创建图表。但这种易用性也带来了一些缺点。图表的可定制性不如 Matplotlib 制作的图表，并且没有 3D 绘图功能。

另一方面，所有 Altair 图表都可以变得交互式，这意味着你可以缩放、平移、突出显示图表区域、使用所选数据更新链接图表、启用工具提示（允许你将光标悬停在点上以获取详细信息）等等。Altair 可视化需要 JavaScript 前端来显示图表，因此应与 Jupyter 笔记本或带有笔记本支持的集成开发环境（IDE）一起使用。

与 Matplotlib 和其他逐步构建图表且没有中间阶段的命令式绘图库不同，Altair 本质上是声明式的，并生成一个 JSON 格式的图表对象，从中可以重建图表。JSON（JavaScript Object Notation 的缩写）是一种使用人类可读文本来存储和传输数据对象的文件和数据交换格式。因此，Altair 生成的不是由像素组成的图表，而是由数据加可视化规范组成的图表。

由于声明式绘图对象存储你的数据和相关元数据，因此在绘图渲染命令期间操作数据或将其与其他数据并排或叠加可视化非常简单。这也可能导致非常大的可视化文件大小，或将整个数据集存储在 Jupyter 笔记本中。尽管有一些变通方法可以帮助你管理内存和性能问题，但该库的文档建议绘制不超过 5,000 行数据（请参见 https://altair-viz.github.io/user_guide/faq.html#altair-faq-large-notebook/）。

使用 JSON 的另一个缺点是，如果与不可信的服务或不可信的浏览器一起使用，它可能会被黑客攻击。这可能会使托管的 Web 应用程序易受各种攻击的影响。

## Bokeh

Bokeh 是一个开源可视化库，支持从非常大的或流式数据集中创建交互式、可用于 Web 的图表。Bokeh（发音为 "BO-kay"）采用 Python 定义的图表，并自动在 Web 浏览器中使用 HTML 和 JavaScript（用于交互式网页的主导编程语言）将其渲染。它是维护和支持较好的库之一，并随 Anaconda 预安装。

Bokeh 可以输出 JSON 对象、HTML 文档或交互式 Web 应用程序。它具有三级接口，提供对图表的越来越多的控制，从简单快速到极其详细。然而，与 Matplotlib 不同，Bokeh 不为饼图、环形图或直方图等一些常见图表提供高级方法。这需要额外的工作，并使用 NumPy 等其他库。对 3D 绘图的支持也有限。因此，从实际角度来看，Bokeh 的原生 API 主要用于将图表作为 Web 应用程序或基于 HTML/JavaScript 的报告的一部分进行发布，或者在你需要生成高度交互式图表或仪表板时使用。

Bokeh 在 Jupyter 笔记本中工作良好，并允许你使用主题，你可以预先指定希望图表的外观，例如字体大小、坐标轴刻度、图例等等。图表还带有一个工具栏（图 16-4）用于交互，包括缩放、平移和保存。

- 使用平移工具在图表中移动图形。
- 使用框选缩放工具缩放到图表的某个区域。
- 使用滚轮缩放工具使用鼠标滚轮放大和缩小。
- 使用保存工具将图表的当前视图导出为 PNG 文件。
- 使用重置工具将视图返回到图表的默认设置。
- 使用帮助符号了解 Bokeh 中可用的更多工具。

图 16-4：Bokeh 图表工具栏（由 https://bokeh.org/ 提供）

最后，如果你想将数据保留在 pandas 中，可以使用一个名为 Pandas-Bokeh（https://github.com/PatrikHlobil/Pandas-Bokeh/）的库，它直接使用 pandas 数据对象并使用 Bokeh 将其渲染。这比单独使用 Bokeh 提供了更高级、更易于使用的界面。基于 Bokeh 构建的其他高级 API 包括用于绘图的 HoloViews、hvPlot 和 Chartify，以及用于创建仪表板的 Panel。我们将在本章后面介绍其中的大部分内容。

## Plotly

Plotly 是一个用于制作交互式出版质量图形的开源基于 Web 的工具包。它与 Bokeh 类似，构建交互式图表，从 Python 生成所需的 JavaScript。并且像 Bokeh 和 Matplotlib 一样，Plotly 是一个核心 Python 库，多个更高级别的库是在此基础上构建的。

Plotly 图表以 JSON 数据格式存储。这使得它们可移植，并可使用 R、Julia、MATLAB 等其他编程语言的脚本读取。其基于 Web 的可视化可以在 Jupyter 笔记本中显示，保存为独立的 HTML 文件，或集成到 Web 应用程序中。因为 Plotly 使用 JSON，所以它会遭受与 Altair 类似的内存和安全问题（请参见第 429 页的“Altair”）。

与 Matplotlib 和 seaborn 不同，Plotly 专注于在 Python 中创建用于嵌入 Web 应用的动态交互式图形。你可以创建基本图表，以及更独特的等高线图、树状图和 3D 图表（图 16-5）。

