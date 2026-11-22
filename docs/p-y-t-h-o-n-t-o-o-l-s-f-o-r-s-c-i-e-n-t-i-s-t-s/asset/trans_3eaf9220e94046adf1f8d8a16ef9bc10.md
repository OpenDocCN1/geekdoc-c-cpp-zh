

其他工具可帮助您绘制大型数据集——例如，在散点图中——通过处理常见的点过度重叠问题，其中分布点的密度被遮挡（图 16-15）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_475_0.png)

图 16-15：Datashader（右侧）很好地处理了过度重叠的点（由 https://holoviews.org/ 提供）。

在另一个示例中，想象您正在使用 Bokeh 将数据直接复制到浏览器中，以便用户即使在没有运行实时 Python 进程的情况下也能与数据交互。如果数据集包含数百万或数十亿个样本，您将遇到 Web 浏览器的限制。但使用 Datashader，您可以将此大型数据集预渲染为固定大小的栅格图像，以捕获数据的分布。Bokeh 的交互式图则可以在缩放和平移时动态重新渲染这些图像，从而更轻松地在 Web 浏览器中处理大型数据集（图 16-16）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_475_1.png)

图 16-16：使用 HoloViews + Bokeh 生成基于 Datashader 的交互式图（由 https://datashader.org/ 提供）。

您可以在 https://examples.pyviz.org/ 的“选区划分”示例中看到 Datashader 的精彩实例。Datashader 与 HoloViews 和多个绘图库协同工作，生成了休斯顿人口地图，按种族进行颜色编码，将绘图变成了精美艺术，具有令人惊叹的水彩风格渲染，必须以彩色查看才能欣赏。

有关将 Datashader 与统计图结合使用的示例，请参见 https://holoviews.org/user_guide/Large_Data.html。Datashader 的联合创建者 Peter Wang 在 https://www.youtube.com/watch?v=J3C2ruxMwV/ 上提供了该库的易于理解的视频概述。

在所有这些示例中，请注意，使用 Datashader 时您会失去一些交互性。您仍然可以缩放和平移，但如果没有特殊支持，鼠标悬停事件等将不再起作用，因为浏览器不会保留所有数据点以供检查。作为回报，您将能够可视化数百万个数据点，而无需看着您的计算机卡顿至停止。

## Mayavi 和 ParaView

一种常见的科学实践是可视化点云，例如您可能在光探测和测距（LIDAR）扫描中发现的点云。像 Matplotlib 这样的通用工作库在一定程度上能够执行此任务，但在交互式可视化点云和其他 3D 图时，性能会迅速下降。例如，如果您尝试与大量样本进行交互，Matplotlib 会很慢，甚至可能导致计算机崩溃。即使 3D 表示成功渲染，它们看起来也不会很好，您可能很难理解所看到的内容。

Datashader 可以在这方面提供帮助，但对于用于物理过程等图形密集型 3D 和 4D 可视化，您需要像 Mayavi（发音为 Ma-ya-vee）这样的专用库，它可以处理*物理定位的*规则和不规则网格数据。这在一定程度上区分了 Mayavi 和 Datashader，因为后者更专注于在*任意空间*中可视化信息，而不一定是三维物理世界。

Mayavi 是一种用于 3D 科学数据可视化的开源、通用、跨平台工具。它从设计之初就考虑了脚本化和可扩展性。您可以将 Mayavi2 导入 Python 脚本，并将其用作类似 Matplotlib 的简单绘图库。它还提供一个可独立使用的应用程序（图 16-17）。

Mayavi2 使用 Python 编写，使用强大的可视化工具包（VTK）库，并通过 Tkinter 提供 GUI。它是跨平台的，可在任何同时提供 Python 和 VTK 的平台上运行（几乎任何 Unix、macOS 或 Windows 系统）。在一定程度上，您可以在 Jupyter 笔记本中使用 Mayavi。要查看一些 Mayavi2 图示例，请访问 https://docs.enthought.com/mayavi/mayavi/auto/examples.html 的画廊。

![](img/3b0a354c7b79ca72ad906e36596b24ff_477_0.png)

图 16-7：用于 3D 可视化的 Mayavi2 应用程序。请注意右下角的 Python 控制台。

Mayavi2 的替代品是 ParaView（图 16-18）。虽然专为 3D 设计，但它也支持 2D，交互性很强，并具有 Python 脚本接口。

![](img/3b0a354c7b79ca72ad906e36596b24ff_477_1.png)

图 16-8：用于 3D 可视化的 ParaView 应用程序。请注意左下角的 Python 控制台。

ParaView 由桑迪亚国家实验室开发，而 Mayavi 是 Enthought 的产品，其 Canopy 发行版是 Anaconda 的直接竞争对手。

## 仪表板

仪表板是一种易于阅读的交互式 GUI，通常以实时呈现。仪表板通常显示在链接到数据库的单个网页上，这允许显示的信息不断更新。示例科学仪表板包括气象站、地震监测和航天器跟踪（图 16-19）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_478_0.png)

图 16-9：NASA 航天器跟踪仪表板（由 https://www.nasa.gov 提供）。

仪表板可以真正提升数据的可用性和交互性，尤其是对非技术用户而言。它们还使数据可以从任何地方访问，只要您有互联网连接。在与外部各方合作或向分散的利益相关者提供结果时，这可能很重要。

仪表板需要执行多种任务，例如分析和可视化数据、监听并接受用户请求，以及通过 Web 服务器返回网页。您可以拼凑不同的库来处理这些任务，也可以直接使用专用的仪表板库。

Python 通过五个主要库支持更高级别的基于 Web 的仪表板：Dash、Streamlit、Voila、Panel 和 Bokeh（表 16-4）。这些库让您可以使用纯 Python 创建仪表板，因此您不需要学习 JavaScript 和 HTML 等底层支持语言。我们之前介绍了 Bokeh，因此这里将重点介绍其他四个。

### 表 16-4：Python 最重要的仪表板库

| 库 | 描述 | 网站 |
| :--- | :--- | :--- |
| Plotly Dash | 高级生产级/企业仪表板 | https://plotly.com/dash/ |
| Streamlit | 从多个绘图库快速轻松地构建 Web 应用 | https://streamlit.io/ |
| Voilà | 将 Jupyter 笔记本渲染为独立 Web 应用 | https://voila.readthedocs.io/ |
| Panel | 与几乎任何库一起构建交互式 Web 应用 | https://panel.holoviz.org/ |
| Bokeh | 用于大型或流式数据集的 Web 交互性 | https://bokeh.org/ |

在快速查看这四个工具之前，请注意，可以在其他库中实现仪表板的某些方面。绘图领域的老牌库 Matplotlib 支持多种 GUI 工具包接口，例如 Qt，可以生成可作为基于 Web 的仪表板替代方案的原生应用程序。虽然几个库使用 JavaScript 来帮助构建仪表板，但 Bokeh (https://bokeh-py.readthedocs.io/) 允许您使用纯 Python 构建它们。您可以将 ipywidgets 与 Jupyter Notebook 一起用于构建仪表板，但您需要使用单独的可部署服务器（例如 Voilà）来共享它。要了解更多信息，PyViz 托管了一个关于仪表板的页面，其中包括博客文章、比较文章链接以及替代或支持工具列表。您可以在 https://pyviz.org/dashboarding/ 找到它。

**注意** 我们之前介绍过的 Bokeh 包含一个小部件和应用库，以及用于图表和仪表板的服务器。它还支持大型数据集的实时流传输。但是，如果您打算使用 Bokeh 开发复杂的数据可视化，您需要一些 JavaScript 知识。Panel 基于 Bokeh 构建，就像 seaborn 基于 Matplotlib 构建一样，同样提供了一个更高级别的工具包来简化仪表板构建。它还支持除 Bokeh 之外的多个绘图库。

## Dash

Dash 是由 Plotly 开发的开源 Python 框架，作为部署 Web 分析应用程序的完整解决方案。Dash 基于 Plotly.js、React.js 和 Flask（一种从零开始构建 Web 应用的低级框架）构建。Dash 应用在 Web 浏览器中渲染，部署到服务器并通过 URL 共享。这使得 Dash 与平台无关且可在移动设备上使用。2020 年，Plotly 发布了 JupyterDash (https://github.com/plotly/jupyter-dash/)，这是一个专为从 Jupyter 环境构建 Dash 应用而设计的新库。

使用 Dash，您可以在短短几个小时内使用纯 Python 构建响应式自定义界面。顺便说一句，响应式意味着网页将在各种设备和屏幕尺寸上呈现良好。Dash 使用简单的模式来抽象掉大部分仪表板构建过程，

