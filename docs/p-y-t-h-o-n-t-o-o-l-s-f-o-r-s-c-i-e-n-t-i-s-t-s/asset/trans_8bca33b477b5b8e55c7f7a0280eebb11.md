

如果你好奇我们是如何陷入这场混乱的，请花几分钟时间阅读 James Bednar 的博客文章“Python Data Visualization 2018: Why So Many Libraries?”（https://www.anaconda.com/blog/python-data-visualization-2018-why-so-many-libraries/）。你还应该看看他的书《Python 数据可视化》和 PyViz 网站（https://pyviz.org/），它们旨在帮助用户为自己的用途决定最佳的开源 Python 数据可视化工具，并提供链接、概述、比较、示例和详尽的工具列表。

## Matplotlib

Matplotlib 库是一个开源的综合性库，用于在 Python 中创建出版质量的静态、动画和交互式可视化。这些主要是 2D 图表，例如柱状图、饼图、散点图等，尽管也可以进行一些 3D 绘图（图 16-2）。Matplotlib 已有近 20 年历史，旨在为早期版本的 Python 提供熟悉的类 MATLAB 接口。MATLAB 是一种专有的科学编程语言，在流行程度上已被 Python 取代。

![](img/3b0a354c7b79ca72ad906e36596b24ff_455_0.png)

图 16-2：Matplotlib 图表类型的小样本（由 https://matplotlib.org/ 提供）

Matplotlib 的重点是创建用于出版物的静态图像以及用于数据探索和分析的交互式图形。这些交互式图形使用 Qt 等 GUI 工具包，而不是 Web 应用程序。该库随 Anaconda 预安装。

Matplotlib 是 Python 可视化领域的“王者”、“鼻祖”和“大佬”。它是一个庞大而详尽的库，许多替代产品都构建在其之上，就像其他产品构建在 NumPy（包括 Matplotlib）之上一样。同样，pandas 等库的内部可视化工具也利用 Matplotlib 方法。

Matplotlib 的座右铭是“让容易的事情更容易，让困难的事情成为可能”。它适用于所有操作系统，并处理所有常见的图像格式。它功能广泛，让你可以构建几乎可以想象的任何类型的图表，并且与 pandas、NumPy 和 scikit-learn 等其他流行的科学库兼容性很好，这要归功于 Matplotlib 和 IPython 社区之间的合作。

Matplotlib 是一个功能强大但低级的绘图引擎。这意味着你有大量的灵活性和选项，可以通过逐个组装组件来精确控制图表。但这种自由伴随着复杂性。当创建超出简单图表的任何内容时，你的代码可能会变得丑陋、密集且乏味。

Matplotlib API 的不友好程度在一定程度上因其流行度和成熟度而得到抵消。简单的在线搜索就会得出你想要制作的几乎任何图表的示例代码。其最大的资源无疑是 Matplotlib 画廊（https://matplotlib.org/gallery/index.html），一个用于制作大量各种图表的代码食谱“cookbook”。

Matplotlib 的其他问题在于其图表的外观和“可探索性”。虽然 Matplotlib 图表带有缩放、平移、保存和发布光标位置等交互功能（图 16-3），但与更现代的库中直接可用的功能相比，它们有些过时了。

![](img/3b0a354c7b79ca72ad906e36596b24ff_456_0.png)

图 16-3：外部 Qt 窗口中的 Matplotlib 图表（左）与 Jupyter 笔记本中的内联图表（右）

默认情况下，Matplotlib 的交互性旨在在外部窗口中工作，而不是在与代码相同的屏幕上内联工作。你可以在 Jupyter Notebook 和 JupyterLab 中强制启用内联交互性，但结果可能会出错。例如，保存按钮可能只是打开一个空白网页，而不是下载图表。其他库还提供更智能的光标悬停功能，可以显示有关发布数据的自定义信息。

作为 Matplotlib 统治地位和实用性的证明，许多外部包扩展或构建在 Matplotlib 功能之上（参见 https://matplotlib.org/3.2.1/thirdparty/packages/）。其中两个，mpldatacursor 和 mplcursors，允许你只需几行代码就为图表添加一些交互式数据光标功能。

同样，有一些附加可视化工具包在底层依赖 Matplotlib。最重要的是 seaborn，它旨在简化绘图并生成比 Matplotlib 默认值产生的图表更具吸引力的图表。seaborn 和 pandas 都是 Matplotlib 的封装，这让你可以用更少的代码访问 Matplotlib 的一些方法。

## seaborn

seaborn 库是一个基于 Matplotlib 构建的免费开源可视化库。它提供了一个更高级别（即更易于使用）的界面，用于绘制吸引人且信息丰富的统计图形，例如柱状图、散点图、直方图等。它还带有用于密度估计、置信界和回归函数的内置函数。不出所料，它与 pandas 和 NumPy 中的数据结构集成良好。Seaborn 随 Anaconda 预安装。

seaborn 的一个目标是通过使用面向数据集的绘图函数，使可视化成为探索和理解数据的核心部分。它使默认图表更具吸引力，并支持构建复杂的可视化。它通过使用高级多图网格和不同的调色板来帮助揭示数据模式（访问 https://seaborn.pydata.org/examples/index.html 查看一些示例）。

seaborn 旨在与 pandas 中流行的 DataFrame 对象配合使用，你可以轻松地将列名分配给图表轴。它还被认为比 Matplotlib 更适合制作多维图表。

在以下示例中，最后一行代码生成了一个吸引人的散点图，包括带有 95% 置信区间的线性回归线、边缘直方图和分布：

```
import seaborn as sns
tips = sns.load_dataset("tips")
sns.jointplot(data=tips, x="total_bill", y="tip", kind="reg");
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_457_0.png)

seaborn 的最佳功能之一是 pairplot。这种内置图表类型允许你在一个图中探索整个数据集中的成对关系，并可选择查看直方图、分层核密度估计、散点图等。以下是使用 Palmer Archipelago 数据集创建的 pairplot 示例，用于识别企鹅物种。数据作为 pandas DataFrame 加载（有关 pandas 库的概述，请参见第 15 章中的 pandas 部分）。

```
import seaborn as sns
penguins = sns.load_dataset('penguins')
sns.pairplot(data=penguins, hue='species', markers=['o', 'X', 's']);
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_458_0.png)

另一种内置图表类型 stripplot 是一种散点图，其中一个变量是类别变量。它非常适合比较企鹅物种之间的喙长：

```
sns.set_theme(style='whitegrid')
strip = sns.stripplot(x='bill_length_mm', y='species', data=penguins);
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_458_1.png)

与 Matplotlib 不同，seaborn 允许你在绘图操作*期间*操作数据。例如，你可以通过在 barplot() 方法中调用内置长度函数（len）来计算 penguins 数据集中的体质量样本数量：

```
bar = sns.barplot(data=penguins, x='species', y='body_mass_g', estimator=len)
bar.set(xlabel='Penguin Species', ylabel='Number of Samples');
```

![](img/3b0a354c7b79ca72ad906e36596b24ff_459_0.png)

让我们看看使用 seaborn 自定义图表有多容易。表 16-2 列出了病毒传播头一年左右内受 COVID-19 影响最严重的前 10 个国家（基于病例数）。致死率列列出了每 100 例确诊病例中的死亡人数。每 10 万人口死亡数列根据国家的总人口计算死亡人数。

| 国家 | 地区 | 病例数 | 死亡人数 | 每 10 万人口死亡数 | 致死率 |
|---|---|---|---|---|---|
| 美国 | 北美洲 | 31,197,873 | 562,066 | 171.80 | 0.018 |
| 印度 | 亚洲 | 13,527,717 | 170,179 | 12.58 | 0.013 |
| 巴西 | 拉丁美洲 | 13,482,023 | 353,137 | 168.59 | 0.026 |
| 法国 | 欧洲 | 5,119,585 | 98,909 | 147.65 | 0.019 |
| 俄罗斯 | 亚洲 | 4,589,209 | 101,282 | 70.10 | 0.022 |
| 英国 | 欧洲 | 4,384,610 | 127,331 | 191.51 | 0.029 |
| 土耳其 | 中东 | 3,849,011 | 33,939 | 41.23 | 0.009 |
| 意大利 | 欧洲 | 3,769,814 | 114,254 | 189.06 | 0.030 |
| 西班牙 | 欧洲 | 3,347,512 | 76,328 | 163.36 | 0.023 |
| 德国 | 欧洲 | 3,012,158 | 78,500 | 94.66 | 0.026 |

