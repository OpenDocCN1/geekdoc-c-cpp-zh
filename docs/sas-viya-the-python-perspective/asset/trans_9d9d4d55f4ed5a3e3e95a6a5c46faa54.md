

'''length_factor =
...:
petal_length;'''))
sepal_length *

### 关键字参数

```
In [96]: iris.set_params(where='''sepal_length > 6.8 and
...:
species =
"virginica''',
...:
computedvars=['length_factor'],
...:
computedvarsprogram='''length_factor
=
...:
sepal_length *
petal_length;'''))
```

### 字典

```
In [97]: iris.set_params({'where': '''sepal_length > 6.8
and
...:
species =
"virginica''',
...:
'computedvars':
['length_factor'],
...:
'computedvarsprogram':
'''length_factor =
...:
sepal_length *
petal_length;'''})
```

您还可以检查参数是否存在，然后像在 CASAction 对象上一样检索它们。

```
In [98]: iris.has_param('where')
Out[98]: True
```

```
In [99]: iris.has_param('groupby')
Out[99]: False
```

```
In [100]: iris.get_param('where')
Out[100]: 'sepal_length > 6.8 and species = "virginica"'
```

```
In [101]: iris.get_params('where', 'computedvars')
Out[101]: {'computedvars': ['length_factor'],
'where': 'sepal_length > 6.8 and species =
"virginica"'}
```

最后，您可以使用 del_param 或 del_params 删除表参数。

```
In [102]: iris
Out[102]: CASTable('data.iris', caslib='casuser',
    computedvars=['length_factor'],
    computedvarsprogram='length_factor *
petal_length;',
    where='sepal_length > 6.8 and
    species = "virginica"')
```

```
In [103]: iris.del_params('computedvars',
'computedvarsprogram')
```

```
In [104]: iris
Out[104]: CASTable('data.iris', caslib='casuser',
    where='sepal_length > 6.8 and
    species = "virginica"')
```

您可能记得，除了函数接口外，CASAction 对象还允许您使用属性接口设置参数。CASTable 对象也是如此。

## 使用属性接口管理参数

CASTable 参数可以使用属性样式接口以及先前描述的函数样式接口进行更改。

```
In [105]: iris = conn.CASTable('data.iris',
caslib='casuser')
```

```
In [106]: iris
Out[106]: CASTable('data.iris', caslib='casuser')
```

```
In [107]: iris.params.where = '''sepal_length > 6.8 and
...: species = "virginica"''
```

```
In [108]: iris
Out[108]: CASTable('data.iris', caslib='casuser',
    where='sepal_length > 6.8 and
    species = "virginica"')
```

如果您的参数包含列表，可以使用数组索引语法单独设置它们。

```
In [109]: iris.params.groupby[0] = 'species'
```

```
In [110]: iris.params.groupby[1] = 'sepal_length'
```

```
In [111]: iris
Out[111]: CASTable('data.iris', caslib='casuser',
   groupby=['species', 'sepal_length'],
   where='sepal_length > 6.8 and
   species = "virginica"')
```

检索参数值和删除它们也适用于 Python 的属性语法。

```
In [112]: iris.params.groupby
Out[112]: {0: 'length_factor', 1: 'width_factor'}
```

```
In [113]: del iris.params.groupby
```

```
In [114]: del iris.params.where
```

```
In [115]: iris
Out[115]: CASTable('data.iris', caslib='casuser')
```

您可能会注意到 groupby 参数显示为字典。这仅仅是因为当您像在前面示例中那样单独添加有序列表的键时，底层结构最终会变成字典。当参数传递给 CAS 时，它们会自动转换为有序列表。因此，就 SWAT 而言，带有整数键的字典等同于列表。

参数也可以直接在 CASTable 对象上设置，而不是在 params 级别上设置。使用这种形式时必须更加小心，因为与 CASTable 对象上的其他方法和属性发生名称冲突的可能性要大得多。

```
In [116]: iris
Out[116]: CASTable('data.iris', caslib='casuser')
```

```
In [117]: iris.groupby = ['species']
```

```
In [118]: iris.where = '''sepal_length > 6.8 and
...: species = "virginica"'''
```

```
In [119]: iris
Out[119]: CASTable('data.iris', caslib='casuser',
    groupby=['species'],
    where='sepal_length > 6.8 and species =
"virginica"')
```

这涵盖了您需要对 CASTable 参数执行的几乎所有操作。我们将在下一节中向您展示如何将它们实体化为服务器上的实际表。

## 实体化 CASTable 参数

我们之前提到过，CASTable 对象本质上是 CAS 表中数据的客户端视图。在 CASTable 对象上设置参数不会影响服务器上的表。一旦您创建了带有所有计算列和筛选条件的 CASTable，您可能希望将它们实体化为服务器上的内存表，以便从其他 CASTable 引用中访问它。您可以使用 partition 操作来实现这一点。请注意，partition 操作不仅用于此目的，但也适用于此情况。与 loadtable 一样，partition 操作输出具有一个 casTable 键，其中包含对新 CASTable 对象的引用。

```
In [122]: sub_iris = iris.partition()
```

```
In [123]: sub_iris
[caslib]
'CASUSER(username)'
[tableName]
'_T_ZX6QZEVP_6FIIJT25_2EYMPQQARS'
[rowsTransferred]
0
[shuffleWaitTime]
0.0
[minShuffleWaitTime]
1e+300
[maxShuffleWaitTime]
0.0
[averageShuffleWaitTime]
0.0
[casTable]

CASTable('__T_ZX6QZEVP_6FIIJT25_2EYMPQQARS',
    caslib='CASUSER(username)')

+ Elapsed: 0.00355s, user: 0.003s, mem: 1.62mb
```

```
In [124]: sub_iris = sub_iris.casTable
```

```
In [125]: sub_iris.fetch()
Out[125]:
[Fetch]

Selected Rows from Table __T_ZX6QZEVP_6FIIJT25_2EYMPQQARS

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 6.9 | 3.1 | 5.4 | 2.1 | virginica |
| 1 | 6.9 | 3.1 | 5.1 | 2.3 | virginica |
| 2 | 7.1 | 3.0 | 5.9 | 2.1 | virginica |
| 3 | 7.6 | 3.0 | 6.6 | 2.1 | virginica |
| 4 | 7.3 | 2.9 | 6.3 | 1.8 | virginica |
| 5 | 7.2 | 3.6 | 6.1 | 2.5 | virginica |
| 6 | 7.7 | 3.8 | 6.7 | 2.2 | virginica |
| 7 | 7.7 | 2.6 | 6.9 | 2.3 | virginica |
| 8 | 6.9 | 3.2 | 5.7 | 2.3 | virginica |
| 9 | 7.7 | 2.8 | 6.7 | 2.0 | virginica |
| 10 | 7.2 | 3.2 | 6.0 | 1.8 | virginica |
| 11 | 7.2 | 3.0 | 5.8 | 1.6 | virginica |
| 12 | 7.4 | 2.8 | 6.1 | 1.9 | virginica |
| 13 | 7.9 | 3.8 | 6.4 | 2.0 | virginica |
| 14 | 7.7 | 3.0 | 6.1 | 2.3 | virginica |
```

## 结论

在本章中，我们介绍了 CASAction 和 CASTable 对象，并向您展示了在 CASAction 和 CASTable 实例上设置参数的各种方法。根据您的编码风格或参数生成方式，您可以选择适当的方法来设置操作参数。既然我们已经了解了 CASAction 和 CASTable 对象的基础知识，让我们继续学习 CASTable 对象的高级用法。

## 第 6 章：使用 CAS 表

### 将 CASTable 对象用作 DataFrame

- CAS 表内省
- 计算简单统计量
- 从 CASTable 数据创建图表
- 将 CASTable 导出为其他格式

### 排序、数据选择和迭代

- 按排序顺序获取数据
- 遍历列和行
- 索引和选择数据的技术

### 即时数据处理

- 创建计算列
- 按组处理

### 结论

在上一章中，我们介绍了 CASAction 和 CASTable 对象。我们介绍了在 CASTable 对象上设置参数和调用操作的方法，但我们的介绍仅涵盖了基础知识。在本章中，我们将继续处理 CASTable 对象，涵盖多个主题，包括 DataFrame API、导出数据、创建可视化、获取和索引、创建临时列以及按组处理。

## 将 CASTable 对象用作 DataFrame

Pandas DataFrame 将 Python 编程语言的优雅性精美地应用于日常统计和数据分析中使用的数据结构。它支持对可装入计算机内存的数据集进行许多基本统计分析，并且还定义了使用 Python“花哨”的索引语法对数据集进行索引的有趣方式。CASTable 对象采用相同的 API 并将其应用于 CAS 中的表。这意味着您可以在 CAS 表上使用熟悉的 DataFrame API。CASTable 版本的 Pandas DataFrame 方法返回的结果类型在大多数情况下与同名 DataFrame 方法返回的结果类型相同。主要区别在于，CASTable 对象引用的数据量可能远大于单台台式机能够处理的数据量。

在以下部分中，我们将从描述 CAS 表本身的一些方法和属性开始，然后转向简单统计和 DataFrame API 的其他领域的方法。

### CAS 表内省

CAS 表的基本信息包括列名、数据类型和行数。到目前为止，我们一直使用 tableinfo 和 columninfo CAS 操作来获取这些信息。但是，我们也可以使用 DataFrame 属性和方法来达到同样的目的。可能最常用的获取此类信息的属性是 columns 属性。它只是列出表中所有列的名称。我们将 Iris 数据同时加载到 CAS 表和 DataFrame 中以进行比较。

```
# Import pandas
In [1]: import pandas as pd
```

```
# Read iris.csv into a DataFrame
In [2]: df = pd.read_csv('/u/username/data/iris.csv')
```

```
In [3]: df.columns
Out[3]: Index(['sepal_length', 'sepal_width',
'petal_length',
'petal_width', 'species']),
dtype='object')
```

```
# Load iris.csv into a CAS table
In [4]: tbl = conn.loadtable('data/iris.csv',
caslib='casuser').casTable
```

注意：Cloud Analytic Services 将文件 data/iris.csv 作为表 DATA.IRIS 在 caslib CASUSER(username) 中提供。

```
In [5]: tbl.columns
Out[5]: Index(['sepal_length', 'sepal_width',

