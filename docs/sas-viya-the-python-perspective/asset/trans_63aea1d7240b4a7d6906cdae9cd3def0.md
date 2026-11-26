
tables 或可以与 groupBy 变量结合使用，当 groupByMode 设置为 REDISTRIBUTE 时。

### computedvars
字典列表，可选
指定要创建的计算变量的名称。为 computedvarsprogram 参数中的每个参数指定一个表达式。

### computedvarsprogram
字符串，可选
为 computedvars 参数中包含的每个变量指定一个表达式。

### groupbymode
字符串，可选
指定服务器如何创建组。
默认值：NOSORT
值：NOSORT, REDISTRIBUTE

### computedondemand
布尔值，可选
当设置为 True 时，computedvars 参数中指定的计算变量在表加载时创建，而不是在操作开始时创建。
默认值：False

### singlepass
布尔值，可选
当设置为 True 时，数据不会在服务器上创建临时表。将此参数设置为 True 可以提高效率，但重复运行时数据可能没有稳定的顺序。
默认值：False

### importoptions
字典，可选
指定从数据源读取表的设置。

让我们创建一个 CASTable 对象，其中包含 where 参数以对行进行子集化，并且还包含 computedvars 和 computedvarsprogram 参数以创建计算列。我们之前未使用过 computedvars 或 computedvarsprogram。computedvarsprogram 参数是一个字符串，包含用于创建计算列值的代码。computedvars 参数是一个变量名列表，这些变量由 computedvarsprogram 创建，并在表中显示为计算列。

将 CASTable 对象视为一种“客户端视图”是一种思考方式。尽管您正在对行进行子集化并创建计算列，但您完全不会修改服务器端的表。这些参数只是存储在 CASTable 对象上，并在对 CASTable 对象调用操作时自动作为表参数发送。引用的 CAS 表始终相同，但在 CASTable 对象上调用的任何方法或 CAS 操作都使用该对象的数据视图来执行。

```
In [83]: iris = conn.CASTable('data.iris',
   caslib='casuser',   where='''sepal_length > 6.8
   ....:   and
   ....:   species =
   "virginica''',
   ....:   computedvars=
   ['length_factor'],
   ....:   computedvarsprogram='''length_factor =
   ....:   sepal_length *
   ....:   petal_length;''')
```

```
In [84]: iris
Out[84]: CASTable('data.iris', caslib='casuser',
   where='sepal_length > 6.8 and
   species = "virginica",
   computedvars=['length_factor'],
   computedvarsprogram='length_factor =
   sepal_length * petal_length;')
```

## 使用 fetchvars= 参数仅获取指定列

```
In [85]: iris.fetch(fetchvars=['sepal_length',
'petal_length',
....:
'length_factor'])
Out[85]:
```

## [Fetch]

表 DATA.IRIS 中的选定行

| | sepal_length | petal_length | length_factor |
|---|---|---|---|
| 0 | 6.9 | 5.4 | 37.26 |
| 1 | 6.9 | 5.1 | 35.19 |
| 2 | 7.1 | 5.9 | 41.89 |
| 3 | 7.6 | 6.6 | 50.16 |
| 4 | 7.3 | 6.3 | 45.99 |
| 5 | 7.2 | 6.1 | 43.92 |
| 6 | 7.7 | 6.7 | 51.59 |
| 7 | 7.7 | 6.9 | 53.13 |
| 8 | 6.9 | 5.7 | 39.33 |
| 9 | 7.7 | 6.7 | 51.59 |
| 10 | 7.2 | 6.0 | 43.20 |
| 11 | 7.2 | 5.8 | 41.76 |
| 12 | 7.4 | 6.1 | 45.14 |
| 13 | 7.9 | 6.4 | 50.56 |
| 14 | 7.7 | 6.1 | 46.97 |

+ 耗时：0.0135s，用户：0.01s，系统：0.007s，内存：2.55mb

CASTable 对象也可用作输出表。

```
**In [86]:** outtbl = conn.CASTable('summout',
caslib='casuser',
......: promote=True)
```

```
**In [87]:** iris.summary(casout=outtbl)
```

```
**Out[87]:**
```

## [OutputCasTables]

| | casLib | Name | Rows | Columns |
|---|---|---|---|---|
| 0 | CASUSER(username) | summout | 5 | 15 |

casTable

0 CASTable('summout', caslib='CASUSER (...

+ 耗时：0.0179s，用户：0.012s，系统：0.011s，内存：2.72mb

```
**In [88]:** outtbl.fetch()
```

```
**Out[88]:**
```

```
[Fetch]
```

## 表 SUMMOUT 中的选定行

| | _Column_ | _Min_ | _Max_ | _NObs_ | _NMiss_ | _Mean_ |
|---|---|---|---|---|---|---|
| 0 | sepal_length | 6.90 | 7.90 | 15.0 | 0.0 | 7.360000 |
| 1 | sepal_width | 2.60 | 3.80 | 15.0 | 0.0 | 3.126667 |
| 2 | petal_length | 5.10 | 6.90 | 15.0 | 0.0 | 6.120000 |
| 3 | petal_width | 1.60 | 2.50 | 15.0 | 0.0 | 2.086667 |
| 4 | length_factor | 35.19 | 53.13 | 15.0 | 0.0 | 45.178667 |

| | _Std_ | _StdErr_ | _Var_ | _USS_ | _CSS_ |
|---|---|---|---|---|---|
| 0 | 0.337639 | 0.087178 | 0.114000 | 814.1400 | 1.596000 |
| 1 | 0.353486 | 0.091270 | 0.124952 | 148.3900 | 1.749333 |
| 2 | 0.501711 | 0.129541 | 0.251714 | 565.3400 | 3.524000 |
| 3 | 0.241622 | 0.062386 | 0.058381 | 66.1300 | 0.817333 |
| 4 | 5.527611 | 1.427223 | 30.554484 | 31044.4416 | 427.762773 |

| | _T_ | _PRT_ |
|---|---|---|
| 0 | 84.424990 | 2.332581e-20 |
| 1 | 34.257443 | 6.662768e-15 |
| 2 | 47.243615 | 7.680656e-17 |
| 3 | 33.447458 | 9.278838e-15 |
| 4 | 31.654945 | 1.987447e-14 |

+ 耗时：0.00403s，用户：0.003s，内存：1.67mb

您可能会注意到，即使 CASTable 对象包含输出表参数（例如 promote=True），outtbl 变量也能与 fetch 操作一起使用。CASTable 对象是多态的，仅发送适合当前上下文的参数。在此示例中，上下文是输入表参数，因此在进行操作调用之前，promote=True 参数已自动删除。

除了在构造函数中设置参数外，您还可以在现有实例上设置参数。与 CASAction 对象一样，这些选项可以使用以下方式设置：1) 函数接口，以及 2) 属性/字典接口。

## 使用方法接口管理参数

设置参数的正式方法是使用 set_param、get_param、has_param 和 del_param 方法。这些方法的工作方式与 CASAction 对象相同。

与 CAS 操作调用一样，CASTable 定义可能很冗长。以下是一个示例：

```
conn.CASTable('data.iris', caslib='casuser',
              where='''sepal_length > 6.8 and
"virginica''',
              computedvars=
['length_factor'],
              computedvarsprogram='''length_factor = sepal_length * petal_length;''')
```

此 CASTable 定义仅使用简单的 where 子句并指定一个计算列。但是，对于包含更多计算列和其他参数的表，可读性会很困难。我们可以使用 CASAction 部分中相同的技术来单独设置参数，以增强可读性。让我们先创建一个带有名称和 caslib 的 CASTable 对象。然后，我们分别添加 where 参数和计算列参数。

```
In [89]: iris = conn.CASTable('data.iris',
caslib='casuser')
```

```
In [90]: iris.set_param('where',
 'sepal_length > 6.8 and species = "virginica"')
```

```
In [91]: iris.set_param('computedvars', ['length_factor'])
```

```
In [92]: iris.set_param('computedvarsprogram',
 'length_factor = sepal_length *
petal_length;')
```

```
In [93]: iris
Out[93]: CASTable('data.iris', caslib='casuser',
             computedvars=['length_factor'],
             computedvarsprogram='length_factor =
             sepal_length *
petal_length;',
             where='sepal_length > 6.8 and species = "virginica"')
```

```
In [94]: iris.fetch(to=5, fetchvars=['sepal_length',
'petal_length',
'length_factor'])

Out[94]:
[Fetch]
```

表 DATA.IRIS 中的选定行

| | sepal_length | petal_length | length_factor |
|---|---|---|---|
| 0 | 6.9 | 5.4 | 37.26 |
| 1 | 6.9 | 5.1 | 35.19 |
| 2 | 7.1 | 5.9 | 41.89 |
| 3 | 7.6 | 6.6 | 50.16 |
| 4 | 7.3 | 6.3 | 45.99 |

+ 耗时：0.0167s，用户：0.015s，系统：0.004s，内存：2.48mb

CASAction 对象上的所有 set_param 形式也同样适用。这包括使用两元素元组、字典和关键字参数。因此，以下所有内容均等效：

```
# String / value pairs
In [95]: iris.set_params('where', ''''sepal_length > 6.8
and
.....:             species =
"virginica'''',
.....:             'computedvars',
['length_factor'],
.....:             'computedvarsprogram', ''''length_factor
=
.....:             sepal_length *
petal_length;'''')
```

```
# Tuples
In [95]: iris.set_params(('where', ''''sepal_length > 6.8
and
.....:             species =
"virginica''''),
.....:             ('computedvars',
['length_factor']),
.....:             ('computedvarsprogram',
