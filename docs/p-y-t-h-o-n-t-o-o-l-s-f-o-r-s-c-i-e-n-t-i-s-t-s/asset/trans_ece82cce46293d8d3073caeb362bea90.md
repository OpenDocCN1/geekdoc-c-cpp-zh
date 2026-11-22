

![](img/3b0a354c7b79ca72ad906e36596b24ff_465_0.png)

图 16-5：使用 Plotly Express 制作的 3D 散点图

图 16-6 展示了一个 3D 网格示例。您甚至可以在图例和标题中显示 LaTeX 方程。

![](img/3b0a354c7b79ca72ad906e36596b24ff_465_1.png)

图 16-6：在 Plotly/Dash 中绘制为 3D 网格的凉鞋

Plotly 还能识别滑块、过滤器以及鼠悬停和光标点击事件。只需几行代码，您就能创建引人注目的交互式图表，在探索数据集时节省时间，并且可以轻松修改和导出。该工具包还允许对多个来源进行复杂的可视化，这与 Tableau 等产品不同，后者每个图表仅接受一个数据表作为输入。

Plotly 使用 JavaScript 编写，并驱动 Dash（https://dash.plotly.com/introduction），这是一个用于构建 Web 分析应用程序（称为仪表板）的开源 Python 框架。Dash 构建在 Plotly.js 之上，大大简化了在 Python 中构建高度自定义仪表板的过程。这些应用程序在 Web 浏览器中呈现，可以部署到服务器并通过 URL 共享。Dash 是跨平台的，并且已适配移动设备。我们将在“仪表板”一节（第 445 页）中进一步介绍 Dash。

Plotly 还附带一个名为 Plotly Express（https://plotly.com/python/plotly-express/）的高级、更直观的 API，它提供简写语法来一次性创建整个图表。它拥有 30 多个用于创建不同类型图形的函数，每个函数都经过精心设计，旨在尽可能一致且易于学习，让您在数据探索会话中能够轻松地从散点图切换到条形图，再到旭日图，等等。因此，Plotly Express 是使用 Plotly 创建常见图表的推荐起点。

Plotly Express 图表易于设置样式，从而能够实现非常有用的功能。假设您想查看两十年期间的月降雨总量，并了解八月和十月与其他月份相比如何。使用 Plotly Express，您可以轻松突出显示这些月份的折线，使其脱颖而出。借助交互式提示框，您可以切换尖峰线和悬停功能来查询数值（图 16-7）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_466_0.png)

图 16-7：带有突出显示折线、尖峰线和悬停框的 Plotly Express 折线图

Plotly Express 的另一个有用功能是图例是“活”的。单击图例中的某个类别一次，您会暂时将其从图表中移除。单击两次，所有其他折线都会消失，只保留该类别。图 16-8 中就是对八月（Aug）类别进行了此操作。您甚至可以为图表添加动画，以查看事物随时间的变化。这是理清混乱“意面”图表的绝佳方式！

降雨量（英寸）College Station, TX, 2000-2020

![](img/3b0a354c7b79ca72ad906e36596b24ff_467_0.png)

图 16-8：双击图例类别可通过移除其他数据来隔离该类别。

让我们重新审视捕获病毒传播第一年死亡统计数据的 COVID-19 数据集。您需要将以下代码和结果与第 427 页的 seaborn 示例进行比较。

```
import pandas as pd
import plotly.express as px

df = pd.read_csv('johns_hopkins_covid_stats_apr_2021.csv')
fig = px.scatter(df,
                 x='Deaths',
                 y='Deaths/100K Pop',
                 color='Country',
                 size='Fatality Rate',
                 text='Country')
fig.update_layout(showlegend=False)
fig.show()
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_467_1.png)

与之前的 seaborn 代码一样，它非常易读且易于理解。还要注意，Plotly Express 有一个名为 data_frame 的特定参数，毫无疑问地表明它是为使用 pandas 而构建的。

这里的一个不错的功能是，您可以轻松地在标记上方发布国家名称，从而使用一致的标记形状来进行轻松的大小比较。您不会得到与 seaborn 一样的自动“大小”图例，但 Plotly Express 通过自动允许鼠悬停事件来弥补这一点，如英国的图表所示。

Plotly Express 的另一个有用功能是 facet_plot，它允许您按地理区域查看之前的散点图：

```
---snip---
fig = px.scatter(data_frame=df,
                 x='Deaths',
                 y='Deaths/100K Pop',
                 color='Country',
                 size='Fatality Rate',
                 text='Country',
                 facet_col='Region')
fig.update_layout(showlegend=False)
fig.show()
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_468_0.png)

我们通过向 px.scatter() 方法添加单个参数来实现这一点。Plotly Express 主要用于探索性数据分析。您的数据必须采用非常特定的格式（它面向 pandas DataFrames），您自定义图表的整体能力有限，并且可能难以将可视化内容放入演示文稿中。为了能够完成您可能想要做的一切，您可能需要偶尔深入到完整的 Plotly API，或将 Plotly Express 与 Matplotlib 或 seaborn 等其他库结合使用。

还有一个围绕 Plotly 的独立第三方封装库，名为 cufflinks（https://github.com/santosjorge/cufflinks/），它在 Plotly 和 pandas 之间提供绑定。这可以帮助您使用 Pandas.plot() 接口从 pandas DataFrames 创建图表，但输出为 Plotly。

Plotly 和 Plotly Express 都能直接从 pandas DataFrames 构建用于 Web 的图表。您在 Jupyter 笔记本中创建的图表基本上可以复制并粘贴到 Dash 应用程序中，以快速实现仪表板。您可以在 https://plotly.com/python/scientific-charts/ 查看使用 Plotly 构建的一些科学图表示例。

## HoloViews

HoloViews 是一个开源库（请注意，我并未说是绘图库），旨在通过抽象绘图过程来简化可视化。HoloViews 提供了一组声明式绘图对象，这些对象存储您的数据及其关联元数据，从而使交互式数据可视化更加容易。其目标是支持科学研究的整个生命周期，从初始探索到出版，再到工作的复现和新扩展。

HoloViews 允许您将各种容器类型组合成用于视觉探索数据的数据结构。一些示例容器类型包括 Layout（用于将元素并排显示为单独的子图）、Overlay（用于将元素相互叠加显示）和 DynamicMap（用于自动更新并响应用户交互的动态图表）。要了解 DynamicMap 容器，请查看 https://holoviews.org/user_guide/Streaming_Data.html 和 https://holoviews.org/user_guide/Responding_to_Events.html 以观看动画示例。

HoloViews 使用 Matplotlib、Plotly 或 Bokeh 等合适的绘图库作为后端来生成最终图表。这让您可以专注于数据，而不是浪费时间编写绘图代码。作为绘图“中间人”，HoloViews 与 seaborn 和 pandas 等库集成良好，并且特别适用于使用 Datashader 等库可视化大型数据集（高达数十亿条数据，例如 https://holoviz.org/tutorial/Plotting.html）。

Python 绘图未来的一个愿景是使用一组库来简化在 Web 浏览器中处理小型和大型数据集的过程（图 16-9）。这将包括进行探索性分析、制作简单的小部件工具或构建功能齐全的仪表板。

![](img/3b0a354c7b79ca72ad906e36596b24ff_469_0.png)

图 16-9：HoloViz 维护的库 [由 holoviz.org 提供]

在这项协调工作中，HoloViews 和 GeoViews 为 Matplotlib、Bokeh、Datashader、Cartopy 和 Plotly 等库提供了一个单一、简洁且高级的 API。Panel 提供了一种统一的仪表板方法，Datashader 允许绘制非常大的数据集。Param 支持为在笔记本上下文中内外使用小部件而声明与用户相关的参数。这种安排允许您轻松在后端之间切换，而无需为每个新的绘图库学习命令。

