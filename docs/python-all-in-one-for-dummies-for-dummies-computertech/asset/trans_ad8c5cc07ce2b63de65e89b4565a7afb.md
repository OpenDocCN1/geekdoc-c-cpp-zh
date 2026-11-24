
为了保留数据中的字符。你也可以使用 `newline=""` 来避免在每行末尾带入换行符，这实际上并不是数据的一部分。它只是在屏幕上显示数据时用来结束行的一个隐藏字符。

要将 JSON 数据加载到 Python 中，先想一个变量名来保存数据（我们将使用 people），然后使用 `json.load()` 将文件内容加载到变量中，如下所示：

```
import json

# This is the Excel data (no keys)
filename = 'people_from_excel.json'

# Open the file (standard file open stuff)
with open(filename, 'r', encoding='utf-8', newline='') as f:
    # Load the whole json file into an object named people
    people = json.load(f)
```

运行这段代码不会在屏幕上显示任何内容。但是，你可以在最后一行下方使用不带缩进的 `print()` 语句以多种方式探索 people 对象。例如，这

```
print(people)
```

... 显示 people 变量中的所有内容。在输出中，你可以看到它以方括号（[ ]）开头和结尾，这表明 people 是一个列表。为了验证这一点，你可以运行这一行代码：

```
print(type(people))
```

当你这样做时，Python 会显示 <class 'list'>，这表明该对象是 list 类的一个实例。换句话说，它是一个列表对象，尽管大多数人会简单地称其为列表。

```
<class 'list'>
```

因为它是一个列表，你可以遍历它。在循环中，你可以显示每个项目的类型，如下所示：

```
for p in people:
    print(type(p))
```

这段代码的输出如下：

```
<class 'dict'>
<class 'dict'>
<class 'dict'>
```

```
<class 'dict'>
<class 'dict'>
<class 'dict'>
<class 'dict'>
```

这是有用的信息，因为它告诉你，列表中的每个“people”（在该代码中我们将 JSON 缩写为 p）都是一个 Python 字典。因此，在循环中，你可以通过键来隔离每个值。例如，请看这段代码：

```
for p in people:
    print(p['Full Name'], p['Birth Year'], p['Date Joined'], p['Is Active'],
          p['Balance'])
```

运行这段代码会显示 JSON 文件中的所有数据，如下所示。这些数据来自之前图 2-1 中显示的 Excel 电子表格。

```
Angst, Annie 1982 40654 True 390
Bonafas, Barry 1973 40696 False -123 45
Schadenfreude, Sandy 2004 37685 True 0
Waltzschmerz, Wanda 1955 34448 False 99999.99
Malone, Mindy 2006 38477 True 454.01
O'Possum, Ollie 1987 33636 True -10866
Pusillanimity, Pamela 1973 39606 True 12345.67
```

## 将 Excel 日期转换为 JSON 日期

你可能在想：“嘿，等等……Date Joined 列中的那些 40554、40950、37683 数字是怎么回事？”嗯，那些是序列日期，但你当然可以将它们转换为 Python 日期。你需要导入 xlrd（Excel 读取器）和 datetime 模块。然后，要将 p['Date Joined'] 列中的该整数转换为 Python 日期，请使用此代码：

```
y, m, d, h, i, s = xlrd.xldate_as_tuple(p['Date Joined'], 0)
joined = dt.date(y, m, d)
```

要以熟悉的格式显示此日期，可以使用 f-string 如下：

```
print(f"{joined:%m/%d/%Y}")
```

以下是所有代码，包括文件顶部的必要导入：

```
import json, xlrd
import datetime as dt
# This is the Excel data (no keys)
filename = 'people_from_excel.json'

# Open the file (standard file open stuff)
with open(filename, 'r', encoding='utf-8', newline='') as f:
    # Load the whole json file into an object named people
    people = json.load(f)

# Dictionaries are in a list, loop through and display each dictionary.
for p in people:
    name=p['Full Name']
    byear = p['Birth Year']
    # Excel date pretty tricky, use xlrd module.
    y, m, d, h, i, s = xlrd.xldate_as_tuple(p['Date Joined'],0)
    joined = dt.date(y,m, d)
    balance = '$ '+f"{p['Balance']:.2f}"
    print(f"{name:<22} {byear} {joined:%m/%d/%Y} {balance:>12}")
```

以下是这段代码的输出，可以看到，它格式相当整齐，看起来比 JSON 数据更像原始 Excel 数据。如果你需要以 dd/mm/yyyy 格式显示数据，只需将最后一行中的模式更改为 %d/%m/%Y。

| 姓名 | 年份 | 日期 | 金额 |
|---|---|---|---|
| Angst, Annie | 1982 | 01/11/2011 | $300.00 |
| Bonafas, Barry | 1973 | 02/11/2012 | $-123.45 |
| Schadenfreude, Sandy | 2004 | 03/03/2003 | $ 0.00 |
| Waltzschmerz, Wanda | 1995 | 04/24/1994 | $999,999.99 |
| Malone, Mindy | 2006 | 05/05/2005 | $454.01 |
| O'Possum, Ollie | 1987 | 07/27/1997 | $-1,000.00 |
| Pusillanimity, Pamela | 1979 | 09/08/2008 | $12,345.67 |

## 遍历带键的 JSON 文件

打开和加载带键的 JSON 文件与打开非带键文件相同。但是，加载后，数据通常是一个单一的字典，而不是字典列表。例如，以下是打开和加载我们从 Firebase 导出的数据的代码（原始数据在图 3-4 中显示）。此数据包含网站页面的点击次数，包括页面名称、到 date 的点击次数、最后来源（最后将某人发送到该页面的页面）以及最后访问的日期和时间。如你所见，打开和加载 JSON 数据的代码基本相同。JSON 数据加载到我们命名为 hits 的对象中：

```
import json
import datetime as dt
# This is the Firebase JSON data (keyed).
filename = 'firebase_hitcounts.json'

# Open the file (standard file open stuff)
with open(filename, 'r', encoding='utf-8', newline='') as f:
    # Load the whole JSON file into an object named people
    hits = json.load(f)

print(type(hits))
```

运行这段代码时，最后一行会显示加载了 JSON 数据的 hits 对象的数据类型，即 <class 'dict'>。这表明 hits 对象是一个大字典，而不是单独字典的列表。你可以使用简单的循环遍历这个字典，就像我们对非带键 JSON 文件所做的那样，如下所示：

```
for p in hits:
    print(p)
```

然而，这样做的结果是你看不到太多数据。事实上，你只能看到较大的 hits 字典中包含的每个子字典的键：

```
-LAOqyXzrrlwP6qCX9W2M
-LAOqzDxgpm4P4rJhQX0S
-LAOxcw11oJZuQcvcJyLO
-LAOs2wVbJwabJwukXtSt
-LAOW9ja_fux02bWtS1IX
-LAQ7SfQpqkN0Ndm0C0
-LAQrS3a1w0rFu0Nw6P0
-L10lP7w7nu3UqjQMR
-L12DNwZmvt-c7z2er-
```

这不是错误或问题。这只是嵌套字典的工作方式。但不用担心，访问每个字典内部的数据相当容易。例如，你可以使用两个循环变量，我们将其称为 k（表示键）和 v（表示值），来遍历 hits.items()，如下所示：

```
for k, v in hits.items():
    print(k, v)
```

这会给你一个不同的视图，你可以看到每个键后面跟着该键的字典，用花括号括起来（花括号告诉你内部的数据在一个字典中）。图 2-5 显示了此输出。

每个子字典的值都在这个循环的 v 对象中。如果你想访问单个数据项，请使用 v，后面跟一对方括号，里面是键名（用于字段）。例如，v['count'] 包含存储为给定行中 count: 的任何内容。请看这段代码，我们甚至不费心显示键：

```
for k, v in hits.items():
    # Store items in variables.
    key = k
    hits = v['count']
    last_visit=v['lastvisit']
    page = v['page']
    came_from=v['lastreferrer']
    print(f"{hits} {last_visit} {page:<28} {came_from}")
```

![](img/dcee1ad8be3cf272156328b546ca6285_329_0.png)

此输出是每个字典的数据，以稍微容易阅读的方式格式化，如图 2-6 所示。

| 999 | 1446310870.0 | /reg/download.html | https://... |
| 3382 | 154531098185 | /hits_cas/index.html | https://... |
| 3700 | 1545209814800 | /hits_cas/code/dickles | https://... |
| 1204 | 1545209814800 | /hits_cas/code/dickles | https://... |
| 1356 | 1544674827770 | /javascript/code/quckies | https://... |
| 1387 | 1543303505507 | /hits_cas/code/quckies | https://... |
| 1492 | 1545250900809 | /datascience/cheatsheets | https://... |

你可能注意到 lastvisit 列出现了另一种奇怪情况。日期显示为 545316328750 这样的格式，而不是更熟悉的 mm/dd/yyyy 格式。这次我们不能责怪 Excel，因为这些日期从未在 Excel 中出现过。你在这里看到的是 Firebase 时间戳，表示数据项最后一次写入数据库的时间。此日期表示为 UTC 日期，包括精确到纳秒的时间。这就是数字如此长的原因。显然，如果你需要让人们能够理解这些日期，你需要将它们转换为 Python 日期，正如我们接下来讨论的。
