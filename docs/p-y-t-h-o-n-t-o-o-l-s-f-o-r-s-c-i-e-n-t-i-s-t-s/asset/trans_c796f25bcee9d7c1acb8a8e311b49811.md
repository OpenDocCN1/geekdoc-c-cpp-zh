

保留该信息。`inplace=True` 参数表示该方法会调整当前的 DataFrame，而不是返回其副本。作为替代方案，你可以简单地重新赋值 DataFrame，如下所示：

```
df = df.reset_index(drop=True)
```

调用 head() 方法显示索引现在是连续排序的（图 20-11）。

| | species | island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender |
|---|---|---|---|---|---|---|---|
| 0 | 阿德利 | 托格森 | 39.1 | 18.7 | 181.0 | 3750.0 | 男性 |
| 1 | 阿德利 | 托格森 | 39.5 | 17.4 | 186.0 | 3800.0 | 女性 |
| 2 | 阿德利 | 托格森 | 40.3 | 18.0 | 195.0 | 3250.0 | 女性 |
| 3 | 阿德利 | 托格森 | 36.7 | 19.3 | 193.0 | 3450.0 | 女性 |
| 4 | 阿德利 | 托格森 | 39.3 | 20.6 | 190.0 | 3650.0 | 男性 |

图 20-11: 重新索引后的 DataFrame 头部

Pandas 包含多个其他重新索引函数，例如 `reindex()` 和 `reindex_like()`。你可以在 https://pandas.pydata.org/pandas-docs/stable/reference/frame.html 上找到这些以及其他 DataFrame 函数。有关缺失值的更多信息，请参见 https://pandas.pydata.org/docs/user_guide/missing_data.html。

## 探索数据集

到此为止，你已通过检查重复项、删除缺失值和重新索引 DataFrame 来清理数据。当然，可能仍然存在问题，例如错误的值（比如企鹅体重为一百万克）。捕获并纠正这些问题需要探索数据集，pandas 和 seaborn 提供了多种方法来帮助你完成此过程。这些相同的方法将帮助你理解数据集，以便你可以制定解决项目目标的计划。

## 描述 DataFrame

让我们使用表格和图表的组合来探索 DataFrame。首先，我们将查看正在使用的数据类型和总体统计信息。在新单元格中，输入以下内容，然后按 SHIFT+ENTER：

```
# Display datatypes and data statistics:
df.dtypes
df.describe(include='all')
```

这将生成图 20-12 所示的输出。

```
species        object
island         object
bill_length_mm    float64
bill_depth_mm     float64
flipper_length_mm float64
body_mass_g       float64
gender            object
dtype: object
```

| | species | island | bill_length_mm | bill_depth_mm | flipper_length_mm | body_mass_g | gender |
|---|---|---|---|---|---|---|---|
| 计数 | 333 | 333 | 333.000000 | 333.000000 | 333.000000 | 333.000000 | 333 |
| 唯一值 | 3 | 3 | NaN | NaN | NaN | NaN | 2 |
| 众数 | 阿德利 | 比斯科 | NaN | NaN | NaN | NaN | 男性 |
| 频数 | 146 | 163 | NaN | NaN | NaN | NaN | 168 |
| 均值 | NaN | NaN | 43.927783 | 17.146865 | 200.969667 | 4207.50757 | NaN |
| 标准差 | NaN | NaN | 5.468698 | 1.969325 | 14.015765 | 805.215802 | NaN |
| 最小值 | NaN | NaN | 32.100000 | 13.100000 | 172.000000 | 2700.000000 | NaN |
| 25% | NaN | NaN | 39.500000 | 15.600000 | 190.000000 | 3550.000000 | NaN |
| 50% | NaN | NaN | 44.500000 | 17.300000 | 197.000000 | 4050.000000 | NaN |
| 75% | NaN | NaN | 48.600000 | 18.700000 | 213.000000 | 4775.000000 | NaN |
| 最大值 | NaN | NaN | 59.600000 | 21.500000 | 231.000000 | 6300.000000 | NaN |

图 20-12: dtypes() 和 describe() 方法的输出

describe() 方法返回 DataFrame 的快速统计概览。传递 all 会生成所有列的统计摘要。如果你省略 include 参数，则只会看到数值列的摘要。

表中存在的 NaN 值表示不适用的值，而非缺失值。例如，你无法对类别特征（如 species）求均值，因此结果显示为 NaN。

统计表不会告诉你数据集中的每个值是否有效，但它确实有助于界定情况有多好或多坏。如果最小值、最大值和均值看起来合理，那么数据集可能是可靠的。

## 使用 countplot 计算观测值

数据表虽然有用，但可能很密集且难以解读。例如，数据是偏向雄性企鹅还是雌性企鹅？信息就在那里，但你需要努力才能提取出来。

在这种情况下，创建数据可视化是有益的。seaborn 库提供了多种用于数据探索的统计图表类型（表 20-6）。你可以在 seaborn 画廊（https://seaborn.pydata.org/examples/index.html）中查看这些示例，并在 https://seaborn.pydata.org/tutorial.html 上找到绘图教程。

## 表 20-6: 有用的 seaborn 绘图方法

| 方法 | 描述 |
|---|---|
| barplot() | 使用高度或长度与所代表值成比例的柱状图来展示类别数据。 |
| boxplot() | 通过四分位数以图形方式表示数值数据的位置、分布和偏斜性。 |
| countplot() | 使用柱状图可视化每个类别箱中的观测值计数。 |
| histplot() | 用于将连续数据分箱并以类别形式显示的一系列柱状图。 |
| jointgrid() | 用于绘制带有边缘单变量图的双变量图的网格。 |
| jointplot() | jointgrid() 的包装器，用于使用预制双变量和单变量图绘制两个变量的 jointgrid()。 |
| lineplot() | 沿数轴显示数据的图形，在响应上方记录的标记指示出现次数。 |
| pairgrid() | 用于绘制数据集中成对关系的子图网格。 |
| pairplot() | pairgrid() 的更易于使用的包装器。 |
| relplot() | 用于使用散点图和折线图可视化统计关系的函数。 |
| scatterplot() | 使用笛卡尔坐标显示两个变量值的图。可以通过标记编码（颜色/大小/形状）加入其他变量。 |
| stripplot() | 一个变量为类别变量的散点图。 |
| swarmplot() | 点不重叠的 stripplot。 |
| violinplot() | boxplot 和核密度估计的组合，显示一个或多个类别变量的多个水平上的定量数据分布。 |

让我们看一个示例，在其中绘制企鹅数量及其性别。在新单元格中，输入以下内容，然后按 SHIFT+ENTER：

```
# Plot species and gender counts:
sns.countplot(data=df, x='species', hue='gender')
plt.xticks(rotation=45)
plt.legend(loc='best');
```

这将生成图 20-13 所示的输出。

通过可视化数据，我们可以立即看到，绳带企鹅的比例略低，且性别比例接近相等。

![](img/3b0a354c7b79ca72ad906e36596b24ff_632_0.png)

图 20-13: 企鹅物种和性别计数的柱状图

企鹅在 _每个岛屿_ 上的分布情况如何？它们是一个大幸福家庭，还是有些更喜欢某个岛屿？要检查这一点，在新单元格中输入以下代码，然后按 SHIFT+ENTER：

```
# Count and plot penguin species per island:
sns.countplot(data=df, x='island', hue='species')
plt.legend(loc='best');
```

这段代码统计每个岛屿的企鹅数量，以柱状图形式呈现结果，并根据物种为柱子着色（图 20-14）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_632_1.png)

图 20-14: 按岛屿采样的企鹅数量柱状图，按物种着色

根据图 20-14，我们可以看到，阿德利企鹅生活在所有岛屿上，但绳带企鹅仅分布于梦岛，巴布亚企鹅仅分布于比斯科岛（岛屿位置见图 20-1）。因此，如果你拥有托格森岛的测量数据，那么你知道自己正在处理阿德利企鹅。对于另外两个岛屿，维度空间也有所减小，因为你在两个岛屿上都只需在两个物种之间做出选择。

**注意** 这里的一个假设是每个岛屿都得到了充分采样。我们的意思是，如果某个企鹅物种在特定岛屿的数据集中不存在，那么该物种并不生活在该岛屿上。在实际研究中，你会希望验证这一假设，因为没有证据并不等于没有存在的证据。

统计每个岛屿上各物种数量的另一种方法是结合使用 pandas `get_dummies()` 方法和 `groupby()` 方法。第一种方法将类别变量转换为 `dummy` 变量，即用于表示类别数据的数值变量。第二种方法用于对大量数据进行分组并对这些组计算操作。

在这种情况下，我们希望按岛屿对企鹅物种求 `sum`，因此我们链式调用这些方法，将按岛屿列分组的物种列传递过去，然后跟随 `sum()` 方法。在新单元格中输入以下代码，然后按 SHIFT+ENTER：

```
# Count penguins per species per island
count_df = (pd.get_dummies(data=df, columns=['species']).groupby(
    'island', as_index=False).sum())
print(count_df.columns)
count_df[['island', 'species_Adelie', 'species_Gentoo', 'species_Chinstrap']]
```

调用 `pivot()` 可让你查看新“虚拟”列的名称（以粗体突出）：

```
Index(["island", "bill_length_mm", "bill_depth_mm", "flipper_length_mm",
       'body_mass_g', "species_Adelie", "species_Chinstrap", "species_Gentoo"],
      dtype='object')
```

代码的最后一行显示 `count_df` DataFrame 中的新列（图 20-15）。

| | 岛屿 | species_Adelie | species_Gentoo | species_Chinstrap |
|---|---|---|---|---|
| 0 | 比斯科 | 44 | 119 | 0 |
| 1 | 梦 | 55 | 0 | 68 |
| 2 | 托格森 | 47 | 0 | 0 |

图 20-15: count_df DataFrame，按企鹅物种对每个岛屿的列求和

检查表格数据的一个优势是，低值和高值一样明显。使用柱状图时，由于柱子很短，非常低的值可能会被误认为是 0。

