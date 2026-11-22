

你可以分别在 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.get_dummies.html 和 https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.groupby.html 上了解更多有关 get_dummies() 和 groupby() 方法的信息。

## 使用 pairplot 获取全局视图

由于可视化对于理解数据非常有效，seaborn 提供了 pairplot() 方法来绘制数据集中变量之间的两两关系。该方法创建一个坐标轴网格，其中每个变量在单行中共享 y 轴，在单列中共享 x 轴。这样你可以快速发现数据中的模式。

要创建 pairplot，在新单元格中输入以下代码，然后按 SHIFT+ENTER：

```
sns.pairplot(df, hue='species', markers=['o', '*', 'd']);
```

这里的参数分别是 DataFrame 的名称、用于为图表着色的列以及标记类型。你可以在 https://matplotlib.org/stable/api/markers_api.html 上找到标记类型列表。

由于该数据集仅包含四个数值列，因此 pairplot（图 20-16）非常直观且易于理解。

![](img/3b0a354c7b79ca72ad906e36596b24ff_634_0.png)

图 20-16: 企鹅数据集的 pairplot

pairplot 使查看数据分布和关系变得容易。例如，点聚集成独立组的散点图很重要，因为它们表明主成分分析 (PCA) 和 k-近邻等分类策略应该能够区分不同物种。具有线性关系的散点图（如翅膀长度与体重）表明，当已知其中一个特征时，回归技术可以预测另一个特征。

## 使用 scatterplot 深入细节

尽管包含大量信息，但即使是 pairplot 也无法讲述全部故事。例如，性别在确定每个物种的体重和喙长方面起什么作用？要探索这一点，你需要更详细的图表。在新单元格中输入以下内容并按 SHIFT+ENTER：

```
# Investigate bill length vs. body mass by species by gender:
sns.scatterplot(data=df,
                x='bill_length_mm',
                y='body_mass_g',
                hue='species',
                style='species',
                size='gender')
plt.legend(bbox_to_anchor=(1.3, 1.0));
```

在调用 scatterplot() 时，hue、style 和 size 参数分别控制标记颜色、形状和大小。前两个基于物种，后一个基于性别；因此，代表雌性企鹅的数据点大小与同物种的雄性不同。使用 bbox_to_anchor 参数调用 legend() 可防止图例覆盖在图表上并遮挡部分数据。你应该得到图 20-17 中的结果。

![](img/3b0a354c7b79ca72ad906e36596b24ff_635_0.png)

图 20-17: 按物种着色并按性别调整大小的喙长与体重散点图

该图显示，每个物种的雌性通常比雄性更小，喙更短，体重更低。喙长似乎也与 Adélie 和 Gentoo 物种的体重更强相关，无论性别如何。

你可以在 https://seaborn.pydata.org/generated/seaborn.scatterplot.html 上了解更多有关 scatterplot 的信息。

## 使用 boxplot 和 stripplot 调查分类散点

我们可以使用箱线图和条带图等不同类型的图表进一步探索性别关系。要创建箱线图，在新单元格中输入以下代码并按 SHIFT+ENTER：

```
# Plot body mass by species by gender:
box = sns.boxplot(x="body_mass_g",
                  y="gender",
                  orient='h',
                  hue='species',
                  data=df)
```

这将生成图 20-18 中的图表。

![](img/3b0a354c7b79ca72ad906e36596b24ff_636_0.png)

图 20-18: 按物种和性别划分的企鹅体重箱线图

箱线图提供了关于数据对称性、分组和偏度的洞察。每个框涵盖数据分布的第一四分位数到第三四分位数，框内的垂直线标记中位数。“须”延伸以显示分布的其余部分，但被视为“异常值”的点除外，这些点由菱形表示。

根据图 20-18 中的箱线图，Adélie 和 Chinstrap 企鹅体型相似且比 Gentoo 企鹅小，且所有物种的雌性通常更小。然而，两性之间存在重叠，这意味着仅凭体重无法可靠地区分雄性和雌性。

seaborn 条带图会发布实际数据点，而不是像箱线图那样对其进行汇总。让我们检查两种物种和性别的喙长测量值。在新单元格中输入以下代码并按 SHIFT+ENTER：

```
# Plot bill length by species by gender:
strip = sns.stripplot(data=df,
                     x='bill_length_mm',
                     y='gender',
                     hue='species',
                     dodge=True)
```

dodge 参数会移动每个物种的点以减少重叠，使图表更易于阅读（图 20-19）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_637_0.png)

图 20-19: 按物种和性别划分的企鹅喙长条带图

根据该图，我们可以看到 Adélie 企鹅的喙比其他两个物种明显短。性别差异不那么明显，尽管所有物种的雌性企鹅平均喙长往往更短。

## 使用 jointplot 组合视图

企鹅的另一个潜在特征是喙的垂直厚度，称为其深度。你可以在图 20-2 中看到，Gentoo 企鹅有狭窄尖细的喙，而其他两个物种的喙则更圆润。尽管有许多图形比较方法，但让我们尝试使用核密度估计 (KDE) 进行联合图分析。

KDE 图是可视化数据集中观测值分布的一种方法，类似于直方图。但与直方图通过在离散箱中计数观测值来近似数据的基础概率密度不同，KDE 图使用高斯核平滑观测值，从而生成连续密度估计。这使得绘制多个分布时得到的图表更不杂乱、更易于解读。jointplot() 方法允许你使用双变量和单变量 KDE 图绘制两个变量。

在新单元格中输入以下内容，然后按 SHIFT+ENTER：

```
# Plot bill depth vs. bill length by species:
sns.jointplot(data=df,
              x="bill_length_mm",
              y="bill_depth_mm",
              kind="kde",
              hue="species",
              alpha=0.75);
```

这将生成图 20-20 中的图表。

![](img/3b0a354c7b79ca72ad906e36596b24ff_638_0.png)

图 20-20: 按物种划分的喙深与喙长联合图

从联合图边缘的高斯曲线可以清楚地看出，Adélie 以其较短的喙长而著称，而 Gentoo 以其较浅的喙深而著称。

你可以以多种方式自定义联合图。要查看一些示例，请查看 http://seaborn.pydata.org/generated/seaborn.jointplot.html 上的文档。

## 使用 radviz 可视化多维数据

pandas 库自带基于 Matplotlib 构建的绘图功能。其中包括 radviz()（径向可视化）方法，用于以 2D 格式绘制多维数据集（图 20-21）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_639_0.png)

图 20-21: 汽车数据集的 radviz 图示例

在径向可视化中，DataFrame 中的维度（如企鹅的体重或喙长）均匀分布在圆周上。这些数值列中的数据被归一化为 0 到 1 之间的值，以便所有维度具有相同的权重。然后将这些数据投影到圆形 2D 空间中，仿佛想象中的弹簧将它们固定在圆周上的列标签处。当作用在点上的“弹簧”力之和为零时，即绘制该点。

径向可视化本质上是直观的。维度值相似的点会绘制在中心附近，维度在圆上相对的点也会如此。维度值大于其他值的点会被“拉”向圆的那一侧。企鹅数据集只有四个维度，但 radviz() 方法可以处理更多维度。

要创建径向可视化，在新单元格中输入以下内容，然后按 SHIFT+ENTER：

```
# Make radial visualization:
sns.set_theme(context='talk')
plt.figure(figsize=(7, 7))
pd.plotting.radviz(df.drop(['island', 'gender'], axis=1),
                   class_column='species',
                   color=['black', 'red', 'grey'],
                   marker='+',
                   alpha=0.7)
plt.legend(loc=(1.01, 0.7));
```

为了获得更美观的 radviz 图，请使用 set_theme() 方法重置默认的 seaborn 绘图参数，并将 context 设置为 'talk'。context 参数控制图表元素（如标签大小和线条粗细）的缩放。基础 context 是 notebook，其他 context

