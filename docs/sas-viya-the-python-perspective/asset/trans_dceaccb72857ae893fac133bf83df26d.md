

    'pydata/pandas/master/pandas/tests',
    'data/iris.csv')

```
In [13]: out
Out[13]:
[caslib]

'CASUSER(username)'

[tableName]

'IRIS'

[casTable]

CASTable('IRIS', caslib='CASUSER(username)')

+ Elapsed: 0.0629s, user: 0.037s, sys: 0.021s, mem: 48.4mb
```

上传方法的输出同样是一个 CASResults 对象。输出包含创建的表名、创建表所在的 CASLib，以及一个可用于与服务器上的表进行交互的 CASTable 对象。CASTable 对象拥有创建它的连接的所有相同 CAS 动作集和动作方法。它们还包含许多由 Pandas DataFrames 定义的方法，因此你可以像操作本地 DataFrame 一样对它们进行操作。但是，除非你显式获取数据或调用从表中返回数据的方法（例如 head 或 tail），否则所有操作都只是在客户端上组合（本质上创建一个客户端视图），直到实际从服务器检索数据为止。

我们可以使用 tableinfo 和 columninfo 等动作来访问表本身及其列的一般信息。

```
# Store CASTable object in its own variable.
In [14]: iris = out.casTable

# Call the tableinfo action on the CASTable object.
In [15]: iris.tableinfo()
Out[15]:
[TableInfo]
```

| 名称 | 行数 | 列数 | 编码 | 创建时间（格式化） | 修改时间（格式化） | Java字符集 | 创建时间 | 修改时间 | 全局 | 重复 | 视图 | 源名称 | 源Caslib | 压缩 | 创建者 | 修改者 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| IRIS | 150 | 5 | utf-8 | 01Nov2016:16:38:59 | 01Nov2016:16:38:59 | UTF8 | 1.793638e+09 | 1.793638e+09 | 0 | 0 | 0 | 0 | | | | username |

```
# Call the columninfo action on the CASTable.
In [16]: iris.columninfo()
Out[16]:
[ColumnInfo]
```

| 列 | ID | 类型 | 原始长度 | 格式化长度 | NFI |
|---|---|---|---|---|---|
| 0 | SepalLength | 1 | double | 8 | 12 |
| 1 | SepalWidth | 2 | double | 8 | 12 |
| 2 | PetalLength | 3 | double | 8 | 12 |
| 3 | PetalWidth | 4 | double | 8 | 12 |
| 4 | Name | 5 | varchar | 15 | 15 |

现在我们有了一些数据，让我们在其上运行一些更有趣的 CAS 动作。

## 在 CAS 表上执行动作

CAS 自带的 simple 动作集包含一些基本的分析动作。你可以使用 help 动作或 IPython ? 运算符来查看可用的动作。

```
In [17]: conn.simple?
Type: Simple
String form: <swat.cas.actions.Simple object at 0x4582b10>
File: swat/cas/actions.py
```

### 定义: conn.simple(self, *args, **kwargs)

文档字符串: 分析

### 动作

- simple.correlation : 生成 Pearson 积矩相关系数矩阵
- simple.crosstab : 执行单向或双向列联表
- simple.distinct : 计算变量列表中变量的不同值的数量
- simple.freq : 生成频数分布
- simple.groupby : 根据变量列表中的变量组合构建 BY 组
- simple.mdsummary : 计算多维汇总变量
- simple.numrows : 显示云服务表中的行数
- simple.paracoord : 生成变量列表中变量的平行坐标图
- simple.regression : 执行多项式线性回归
- simple.summary : 生成变量的描述性统计量，如样本均值、方差、样本量、平方和等
- simple.topk : 根据用户指定的排名顺序，返回变量列表中每个变量的前 K 个和后 K 个不同值

## 让我们在我们的 CAS 表上运行 summary 动作。

```
In [18]: summ = iris.summary()
```

```
In [19]: summ
Out[19]:
[Summary]
```

### IRIS 的描述性统计

| | 列 | 最小值 | 最大值 | N | 缺失值数 | 均值 | 求和 | 标准误 | 方差 | USS | CSS | 变异系数 | T... | ProbT |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | SepalLength | 4.3 | 7.9 | 150.0 | 0.0 | 5.843333 | 876.5 | 0.067611 | 0.685694 | 5223.85 | 102.168333 | 14.171126 | 86.42 | 3.331256e-129 |
| 1 | SepalWidth | 2.0 | 4.4 | 150.0 | 0.0 | 3.054000 | 458.1 | 0.035403 | 0.188004 | 1427.05 | 28.012600 | 14.197587 | 86.26 | 4.374977e-129 |
| 2 | PetalLength | 1.0 | 6.9 | 150.0 | 0.0 | 3.758667 | 563.8 | 0.144064 | 3.113179 | 2583.00 | 463.863733 | 46.942721 | 26.05 | 1.994305e-57 |
| 3 | PetalWidth | 0.1 | 2.5 | 150.0 | 0.0 | 1.198667 | 179.8 | 0.062312 | 0.582414 | 302.30 | 86.779733 | 63.667470 | 19.2 | 3.209704e-42 |

summary 动作以 SAS 用户熟悉的形式显示汇总统计信息。如果你希望以 Pandas 用户习惯的形式获取它们，可以使用 describe 方法（就像在 DataFrames 上一样）。

```
In [20]: iris.describe()
Out[20]:
```

| | SepalLength | SepalWidth | PetalLength | PetalWidth |
|---|---|---|---|---|
| 计数 | 150.000000 | 150.000000 | 150.000000 | 150.000000 |
| 均值 | 5.843333 | 3.054000 | 3.758667 | 1.198667 |
| 标准差 | 0.828066 | 0.433594 | 1.764420 | 0.763161 |
| 最小值 | 4.300000 | 2.000000 | 1.000000 | 0.100000 |
| 25% | 5.100000 | 2.800000 | 1.600000 | 0.300000 |
| 50% | 5.800000 | 3.000000 | 4.350000 | 1.300000 |
| 75% | 6.400000 | 3.300000 | 5.100000 | 1.800000 |
| 最大值 | 7.900000 | 4.400000 | 6.900000 | 2.500000 |

请注意，当你在 CASTable 对象上调用 describe 方法时，它会在后台调用各种 CAS 动作来进行计算。这包括 summary、percentile 和 topk 动作。这些动作的输出被组合成一个 DataFrame，形式与真正的 Pandas DataFrame describe 方法返回的相同。这使得你可以在此方法以及许多其他方法的工作流中互换使用 CASTable 对象和 DataFrame 对象。

## 数据可视化

由于从 CAS 服务器返回的表是 Pandas DataFrames 的子类，你可以对它们执行任何在 DataFrames 上有效的操作。你可以使用 plot 方法绘制动作的结果，或将它们作为输入用于更高级的包，例如 Matplotlib 和 Bokeh，这些内容将在后面的部分中详细介绍。

以下示例使用 plot 方法下载整个数据集，并使用默认选项对其进行绘图。

```
In [21]: iris.plot()
Out[21]: <matplotlib.axes.AxesSubplot at 0x5339050>
```

如果图表没有自动显示，你可能需要告诉 Matplotlib 显示它。

```
In [22]: import matplotlib.pyplot as plt
```

```
In [23]: plt.show()
```

plot 方法生成的输出如下。

![](img/69849ce92238e837aae657650debea64_34_0.png)

即使你加载了本示例中使用的相同数据集，你的图表也可能看起来不同，因为 CAS 以分布式方式存储数据。因此，除非在获取数据时对其进行排序，否则来自服务器的数据顺序不是确定的。如果你运行以下命令，你将按 SepalLength 和 SepalWidth 排序的数据进行绘图。

```
In [24]: iris.sort_values(['SepalLength', 'SepalWidth']).plot()
```

![](img/69849ce92238e837aae657650debea64_35_0.png)

## 关闭连接

与 Python 中的任何网络或文件资源一样，在使用完毕后应关闭 CAS 连接。如果保持打开，它们最终会超时并消失，但显式清理它们始终是个好主意。

```
In [25]: conn.close()
```

## 结论

希望这份 10 分钟指南足以让你了解 Python CAS 客户端的基本工作流程和功能。在接下来的章节中，我们将深入探讨 Python CAS 客户端的细节，以及如何将 SAS 分析的强大功能与 Python 环境中可用的工具相结合。

1 稍后在本书中，我们将向你展示如何存储密码，以便你不需要

