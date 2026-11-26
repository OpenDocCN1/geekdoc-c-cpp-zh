
importoptions.guessrows : int64, optional
指定用于确定变量数据类型的扫描行数。指定 0 以扫描所有行。
默认值：20
注意：取值范围是 1 <= n < 9223372036854775807

importoptions.delimiter : string, optional
指定用作字段分隔符的字符。
默认值：,

importoptions.vars : list of dicts, optional
指定变量的名称、类型、格式和其他元数据。

importoptions.vars[*].name : string, optional
指定变量的名称。

importoptions.vars[*].label : string, optional
指定变量的描述性标签。

... 已省略 ...

使用先前描述的 importoptions 参数，您可以通过更改分隔符来解析制表符分隔的文件，而不是逗号分隔的文件。

```
In [25]: out = conn.upload('/u/username/data/iris.tsv',
......: importoptions=dict(filetype='csv',
......: delimiter='\t')
......: casout=dict(name='iris_tsv',
......: caslib='casuser'))
```

NOTE: Cloud Analytic Services 已将上传的文件作为表 IRIS_TSV 在 caslib CASUSER(username) 中提供。
NOTE: 表 IRIS_TSV 已在 caslib CASUSER(username) 中从上传到 Cloud Analytic Services 的二进制数据创建。

```
In [26]: out
Out[26]:
[caslib]
'CASUSER(username)'
[tableName]
'IRIS_TSV'
[casTable]
CASTable('IRIS_TSV', caslib='CASUSER(username)')
+ Elapsed: 0.0918s, user: 0.051s, sys: 0.04s, mem: 64.7mb
```

现在我们已经了解了如何上传本地文件，让我们来看看从 URL 上传数据。

## 将数据从 URL 上传到 CAS 表

从 URL 上传数据的方式与从本地文件上传数据完全相同。唯一的区别是，您将 URL 指定为 upload 方法的第一个参数。

```
In [27]: out =
conn.upload('https://raw.githubusercontent.com/'
.....: 'sassoftware/sas-viya-
programming/',
.....: 'master/data/class.csv')
NOTE: Cloud Analytic Services made the uploaded file available as table CLASS in caslib CASUSER(username).
NOTE: The table CLASS has been created in caslib CASUSER(username) from binary data uploaded to Cloud Analytic Services.
```

```
In [28]: out
Out[28]:
[caslib]
'CASUSER(username)'
[tableName]
'CLASS'
[casTable]
CASTable('CLASS', caslib='CASUSER(username)')
+ Elapsed: 0.0948s, user: 0.06s, sys: 0.035s, mem: 64.7mb
```

关于从 URL 上传数据需要注意的一点是，文件不是由 CAS 服务器下载的。URL 会被下载到客户端的临时文件中，然后上传到服务器。虽然这种上传方式又快又方便，但在使用时请牢记这一事实。

## 将数据从 Pandas DataFrame 上传到 CAS 表

如果您已将数据存储在 Pandas DataFrame 中并希望将其上传到 CAS 表，那么 upload 方法同样是最快捷、最简单的方式。在处理 DataFrame 时，您将 DataFrame 对象作为第一个参数传递给 upload 方法，而不是文件名。在以下示例中，我们首先将 CSV 文件读入 DataFrame，然后将该 DataFrame 上传到 CAS。

```
# Read the CSV file with Pandas
In [29]: import pandas as pd

In [30]: df = pd.read_csv('/u/username/data/iris.csv')

# Quick check of data values
In [31]: df.head()
Out[31]:
```

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | setosa |

```
# Upload the DataFrame
```

```
In [32]: conn.upload(df)
NOTE: Cloud Analytic Services made the uploaded file available as table TMPWZJKVO_1 in caslib CASUSER(username).
NOTE: The table TMPWZJKVO_1 has been created in caslib CASUSER(username) from binary data uploaded to Cloud Analytic Services.
Out[32]:
[caslib]
'CASUSER(username)'
[tableName]
'TMPWZJKVO_1'
[casTable]
CASTable('TMPWZJKVO_1', caslib='CASUSER(username)')
+ Elapsed: 0.0897s, user: 0.059s, sys: 0.031s, mem: 64.7mb
```

```
In [33]: conn.fetch(table=dict(name='TMPWZJKVO_1',
.....:
             caslib='casuser'), to=5)
Out[33]:
[Fetch]
```

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | setosa |

您会发现，在 DataFrame 的情况下，表名始终是自动生成的，因为无法从文件名推断。当然，您始终可以使用 upload 方法的 casout 参数手动指定名称。

由于可以直接从 Pandas DataFrame 上传数据，您可以使用任何 Pandas 数据读取器来构建数据，然后将结果推送到 CAS。但是，尽管 DataFrame 上传器是上传数据的简单方法，但它也存在局限性。上传 DataFrame 时，它会先导出为 CSV，然后上传 CSV 文件。这对于字符和数值数据工作正常，但如果您的数据包含日期或时间，后台调用的 loadtable 操作始终会将它们视为字符数据。可以创建更自定义的数据加载器。这是下一节的主题。

## 使用数据消息处理程序

如果无法使用 loadtable 操作或 upload 方法等更简单的方法正确上传数据，您可能需要使用称为数据消息处理程序的更强大技术。数据消息处理程序是 Python 类，可以处理 CAS 服务器对数据批次的请求。在调用 addtable 操作时使用数据消息处理程序类。它们设置变量属性列表，并响应服务器对数据块的请求。

尽管数据消息处理程序比 upload 方法更强大，但它们仅适用于 CAS 的二进制协议。您无法将它们与 REST 接口一起使用。如果使用 REST 接口，则必须继续使用 upload 方法，或使用 loadtable 操作加载服务器端表。

SWAT 包包含三个主要的数据消息处理程序类：CASDataMsgHandler、PandasDataFrame 和 DBAPI。CASDataMsgHandler 类是一个抽象类，这意味着它不打算直接使用。它仅用作子类来创建具体的数据消息处理程序类，例如 PandasDataFrame 和 DBAPI。

正如您可能从名称中猜到的那样，PandasDataFrame 数据消息处理程序类支持 Pandas DataFrame 对象，而 DBAPI 数据消息处理程序类支持符合 DB-API 2.0 标准的数据库连接对象。PandasDataFrame 类有多个子类，对应于 Pandas 包提供的许多解析器和数据库连接。这些包括 CSV、Text、HTML、Excel、JSON、SQLQuery、SQLTable 和 Clipboard。这些类是方便的类，将数据解析和数据上传捆绑在一个类中。您也可以使用 Pandas 解析器创建自己的 DataFrame，然后使用通用的 PandasDataFrame 类上传结果。

所有数据消息处理程序类都包含在 swat.cas.datamsghandlers 包中。这需要输入的内容相当多，因此我们将按如下方式导入它，以便可以使用 dmh 别名。

```
In [34]: from swat.cas import datamsghandlers as dmh
```

要查看可用的数据消息处理程序类，可以使用 Python 的 __subclasses__ 方法。请注意，此方法仅打印直接子类。因此，您还必须遍历子类，以查看所有类。

```
In [35]: dmh.CASDataMsgHandler.__subclasses__()
Out[35]: [swat.cas.datamsghandlers.PandasDataFrame,
 swat.cas.datamsghandlers.DBAPI]
```

```
In [36]: dmh.PandasDataFrame.__subclasses__()
Out[36]:
[swat.cas.datamsghandlers.SQLTable,
 swat.cas.datamsghandlers.CSV,
 swat.cas.datamsghandlers.Text,
 swat.cas.datamsghandlers.JSON,
 swat.cas.datamsghandlers.HTML,
 swat.cas.datamsghandlers.SAS7BDAT,
 swat.cas.datamsghandlers.Clipboard,
 swat.cas.datamsghandlers.Excel,
 swat.cas.datamsghandlers.SQLQuery]
```

我们已经练习了加载 CSV 数据类型。现在让我们在下一个示例中看看另一种数据类型：HTML。

## HTML 数据消息处理程序

在此示例中，我们将查看从 HTML 文件加载数据。我们使用的 URL 是 https://www.fdic.gov/bank/individual/failed/banklist.html。该文档包含一个关于自 2000 年 10 月 1 日以来倒闭银行的详细信息表。这是一个特别好的示例，因为该表中的数据包括字符、数值和基于日期的列。
