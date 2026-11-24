

## 各清晰度类型中的钻石数量

现在我们展示一个图表，它将向您显示每种清晰度类型中钻石的分布情况。使用 nano（或您喜欢的文本编辑器），打开名为 Plot_CountClarity.py 的文件并输入以下代码：

```
# Looking at the Shiny Diamonds

# import the pandas and numpy libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# read the diamonds CSV file
# build a DataFrame from the data
df = pd.read_csv('diamonds.csv')

import matplotlib.pyplot as plt

# count the number of each textual type of clarity
clarityindexes = df['clarity'].value_counts().index.tolist()
claritycount= df['clarity'].value_counts().values.tolist()

print(clarityindexes)
print(claritycount)

plt.bar(clarityindexes, claritycount)
plt.show() # or plt.savefig("name.png")
```

当您运行 Plot_CountClarity.py 程序时，您将看到图 2-2 所示的结果。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_466_0.png)

图 2-2：每种类型中的钻石清晰度计数。

再次提醒，请记住，钻石的清晰度是根据钻石内部包裹体的明显程度来衡量的：FL、IF、VVS1、VVS2、VS1、VS2、SI1、SI2、I1、I2、I3（按从好到坏的顺序排列：FL = 无瑕疵；I3 = 3 级包裹体）。请注意，我们的钻石数据集中没有无瑕疵钻石。

此图显示，中等质量的钻石 SI1、VS2 和 SI2 在我们的钻石数据集中占比最大。

## 每种颜色类型中的钻石数量

我们之前研究了清晰度与大小的关系，现在我们将研究钻石堆中颜色类型与每种清晰度类型中钻石数量的关系。使用 nano（或另一个文本编辑器），打开名为 Plot_CountColor.py 的文件并输入以下代码：

```
# Looking at the Shiny Diamonds

# import the pandas and numpy libraries
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# read the diamonds CSV file
# build a DataFrame from the data
df = pd.read_csv('diamonds.csv')

import matplotlib.pyplot as plt

# count the number of each textual type of color

colorindexes = df['color'].value_counts().index.tolist()
colorcount = df['color'].value_counts().values.tolist()

print(colorindexes)
print(colorcount)

plt.bar(colorindexes, colorcount)
plt.show() # or plt.savefig("name.png")
```

运行您的程序。结果如图 2-3 所示。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_468_0.png)

图 2-3：每种类型中的钻石颜色计数。

颜色 G 几乎无色，约占我们样本量的 20%。一般规则是颜色越少，价格越高。例外情况是粉色和蓝色，它们不在这个颜色映射和样本中。

## 使用 pandas 热图寻找相关性

我们的最后一个图表是热图，它显示数据库中数值之间的相关性。我们获取所有数值并创建一个矩阵，显示它们之间的相关程度。为了快速轻松地生成此图表，我们使用一个名为 seaborn 的 Python 和 Matplotlib 库，它提供了构建在 Matplotlib 之上并与 pandas DataFrame 集成的 API。这种集成使得 seaborn 非常适合数据科学。

使用 nano（或另一个文本编辑器），创建一个名为 Plot_Heat.py 的文件并输入以下代码：

```
# Looking at the Shiny Diamonds

# import the pandas and numpy library
import numpy as np
import pandas as pd

import matplotlib.pyplot as plt
import seaborn as sns

# read the diamonds CSV file
# build a DataFrame from the data
df = pd.read_csv('diamonds.csv')

# drop the index columns and text
df = df.drop('Unnamed: 0', axis=1)
df = df.drop('cut', axis=1)
df = df.drop('color', axis=1)
df = df.drop('clarity', axis=1)

f, ax = plt.subplots(figsize=(10, 8))
corr = df.corr()
print (corr)
#grayscale
cmap = sns.cubehelix_palette(50, hue=0.05, rot=0, light=0.95, dark=0.05,
    as_cmap=True)
sns.heatmap(corr, mask=np.zeros_like(corr, dtype=bool),
    cmap=cmap,
    square=True, ax=ax)
plt.show()
```

运行示例 Python 程序 Plot_Heat.py，以查看您的树莓派上是否安装了 seaborn。如果没有安装 seaborn，Python 会报导入错误。如果没有 seaborn，请键入以下命令：

```
sudo apt-get install python3-seaborn
```

运行程序，欣赏真实的数据可视化，如图 2-4 所示。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_469_0.png)

图 2-4：相关性热图。

首先要注意的是，颜色越深，两个变量之间的相关性越高。从左上角到右下角的对角线条带显示克拉与克拉的相关性为 100%。这并不奇怪。x、y 和 z 变量彼此相关，这意味着随着数据库中钻石在一个维度上增加，它们在另外两个维度上也会增加。

价格呢？随着克拉和尺寸增加，价格也随之增加。这很合理。有趣的是，深度——钻石的高度，从尖底（底部尖端）到台面（顶部平坦刻面），再除以其平均腰围直径——与价格的相关性不强，且略有负相关。

从这种地图中可以得出惊人的推论。热图对于发现数据中的一般交叉相关性非常出色。

看看颜色、清晰度和价格之间的相关性会很有趣。但此相关性未包含在图表中，因为颜色和清晰度列是文本，而相关性只能针对数值进行计算。

您可以通过用数字代码（例如 1-8）替换每个颜色字母，然后重新生成热图来解决缺乏相关性的问题。同样的技术也可用于钻石清晰度。再次强调，数据预处理是数据科学中耗时且有时困难的部分。

- 本章内容
- >> 访问超大数据
- >> 使用 Google Cloud BigQuery
- >> 构建您的第一个查询
- >> 使用 Matplotlib 可视化结果

## 第 3 章

### 使用 Google Cloud 的大数据

到目前为止，您一直在处理相对较小的数据集。在本章中，您将使用 Medicare 数据库中的大数据，然后是 NOAA（国家海洋和大气管理局）每小时都会变化的超大数据！

即使您有足够强大的计算机来下载像这样的大型数据集，也不是每个大数据集都可以下载。有些数据集无法合法下载。在 NOAA 的空气质量数据库的情况下，您每小时都需要下载一个新版本。在这些情况下，最好将数据留在原地并使用云。此外，当您让云来处理数据库和分析工作时，您的计算机不需要非常大或非常快。

要下载本章的代码，请访问 www.dummies.com/go/pythonaiofd3e，向下滚动到 Downloads 链接，然后单击 Book 5 代码的链接。

### 什么是大数据？

大数据是指太大或太复杂，无法使用传统数据处理技术处理的数据集。包含许多病例和许多行的数据对复杂的统计技术具有更高的适用性，并且通常会导致更低的假发现率。假发现率是指您错误地拒绝了假设的错误比例（换句话说，您得到了假阳性）。

如本小书第 1 章所述，随着计算机和传感器的普及并以不断增加的速率创建更多数据，大数据在我们的社会中变得越来越普遍。在本章中，我们讨论使用云来访问这些大型数据库（使用 Python 和 Pandas），然后在树莓派上可视化结果。

### 了解 Google Cloud 和 BigQuery

在第一个程序中，您使用 Google Cloud 访问数据，并使用 Google BigQuery 操作和分析数据。重要的是要明白，您不仅在使用云中的数据，还在使用云中的数据分析工具。基本上，您正在使用计算机告诉云中的计算机如何处理数据以及如何分析数据。本地计算机上发生的事情不多。

### Google Cloud Platform

Google Cloud Platform 是一套云计算服务，运行在与 Google 搜索和 YouTube 等 Google 最终用户产品相同的基础架构上。这种云策略在 Amazon 和 Microsoft 上已得到成功应用。Google 使用其自身的内部数据服务和产品来构建云服务。通过这种方法，用户和公司都能从产品和云的进步与改进中受益。

Google Cloud Platform 拥有 100 多种不同的 API（应用程序编程接口）和数据服务产品，可用于数据科学和人工智能。本章中我们使用的主要服务是名为 BigQuery 的 Google API。

### Google 的 BigQuery

表述性状态转移（REST）软件系统定义了一组用于创建 Web 服务的通信结构，通常使用 http 和

