

#!/usr/bin/env python3
import json

LAXtoSFO = [
    {
        "LAXtoSFO": "PDXtoORD",
        "lastupdated": "https://difference-engine.com/Courses/tal-6-118/",
        "lastupdated": "14611826776",
        "lastupdated": "https://example.com/file.html"
    },
    {
        "LAXtoSFO": "ORDtoPDX",
        "lastupdated": "14611826776",
        "lastupdated": "https://example.com/file.html"
    },
    {
        "LAXtoSFO": "PDXtoORD",
        "lastupdated": "14611826776",
        "lastupdated": "https://example.com/file.html"
    },
    {
        "LAXtoSFO": "ORDtoPDX",
        "lastupdated": "14611826776",
        "lastupdated": "https://example.com/file.html"
    },
    {
        "LAXtoSFO": "PDXtoORD",
        "lastupdated": "14611826776",
        "lastupdated": "https://example.com/file.html"
    }
]

图 2-4：将 Google Firebase 实时数据库数据导出为键控 JSON 文件。

## 了解序列化

说到 JSON，你首先要学的流行术语就是序列化。序列化是将对象（例如 Python 字典）转换为字节流或字符流的过程，以便通过网络传输、存储在文件或数据库中，或存储在内存中。其主要目的是以一种方式保存对象中的所有信息，以便在任何其他计算机上都能轻松检索。将信息转换回对象的过程称为反序列化。为了简单起见，你可以只考虑使用以下定义：

- 序列化：将对象转换为字符串。
- 反序列化：将字符串转换为对象。

Python 标准库包含一个 json 模块，可帮助你处理 JSON 文件。由于它是标准库的一部分，你只需在代码顶部附近放置 `import json` 即可访问其功能。用于序列化和反序列化 JSON 的四个主要方法在表 2-1 中总结。

JSON 中的数据类型与 Python 中的数据类型相似但不完全相同。表 2-2 列出了在序列化和反序列化时两种语言之间的数据类型转换方式。

### 表 2-1 用于序列化和反序列化 JSON 数据的 Python JSON 方法

| 方法 | 用途 |
| --- | --- |
| json.dump() | 将 Python 数据写入（序列化）到 JSON 文件（或流）。 |
| json.dumps() | 将 Python 对象写入（序列化）到 JSON 字符串。 |
| json.load() | 从文件或类似对象加载（反序列化）JSON。 |
| json.loads() | 从字符串加载（反序列化）JSON 数据。 |

### 表 2-2 Python 和 JSON 数据转换

| Python | JSON |
| --- | --- |
| Dict | Object |
| List, tuple | Array |
| Str | String |
| Int and float | Number |
| True | True |
| False | False |
| None | Null |

## 从 JSON 文件加载数据

要从 JSON 文件加载数据，请确保在代码顶部附近导入 json。然后可以使用常规文件 open() 方法打开文件。与其他类型的文件一样，如果需要保留数据中的非 ASCII 字符，可以添加 encoding = "utf-8"。还可以使用 newline="" 以避免在每行末尾带入换行符。换行符实际上不是数据的一部分；它是在屏幕上显示数据时结束行的隐藏字符。

> 在尝试此代码时，绝不要将应用命名为 json.py。这会更改代码顶部附近 import json 的含义，并在你尝试测试代码时导致应用显示奇怪的错误消息。

要将 JSON 数据加载到 Python 中，请想出一个变量名来保存数据（我们使用 `people`）。然后使用 `json.load()` 将文件内容加载到变量中，如下所示：

```
import json
# This is the Excel data (no keys)
filename = 'people_from_excel.json'
# Open the file (standard file open stuff)
with open(filename, 'r', encoding='utf-8', newline='') as f:
    # Load the whole json file into an object named people
    people = json.load(f)
```

运行此代码不会在屏幕上显示任何内容。但是，你可以通过在最后一行下方使用不带缩进的 `print()` 语句以多种方式探索 `people` 对象。例如，以下内容显示 `people` 变量中的所有内容：

```
print(people)
```

输出以方括号（`[]`）开头和结尾，这表明 `people` 是一个列表。要验证它是列表，可以运行以下代码行：

```
print(type(people))
```

Python 显示以下内容：

```
<class 'list'>
```

这一行告诉你该对象是 `list` 类的实例。换句话说，它是一个 `list` 对象，尽管大多数人会直接称其为列表。

由于该对象是列表，你可以遍历它。在循环中，你可以显示每个项目的类型，如下所示：

```
for p in people:
    print(type(p))
```

输出如下：

```
<class 'dict'>
<class 'dict'>
<class 'dict'>
<class 'dict'>
<class 'dict'>
<class 'dict'>
<class 'dict'>
<class 'dict'>
```

这是有用的信息，因为它告诉你列表中的每个“人物”（在代码中我们将其缩写为 p）都是一个 Python 字典。因此在循环中，你可以按键隔离每个值。例如，请看以下代码：

```
for p in people:
    print(p['Full Name'], p['Birth Year'], p['Date Joined'],
          p['Is Active'], p['Balance'])
```

运行此代码会显示 JSON 文件中的所有数据，如下所示。这些数据来自先前在图 2-1 中显示的 Excel 电子表格。

```
Angst, Annie 1982 406554 True 300
Bónas, Barry 1973 40956 False -123.45
Schadenfreude, Sandy 2084 37683 True 0
Weltschmerz, Wanda 1995 34448 False 999999.99
Malaise, Mindy 2006 38477 True 454.81
O’Possum, Ollie 1987 356388 True -10800
Pusillanimity, Pamela 1979 936665 True 12345.67
```

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_322_0.png)

如果打开和遍历 JSON 文件的所有代码太复杂，请记住你随时可以要求生成式 AI 提供帮助。例如，你可以告诉 Claude.ai 或 Copilot 编写 Python 代码来打开名为 whatever.json 的 .json 文件，遍历其内容并处理任何异常。然后只需根据你的即时需求调整它编写的代码即可。

## 将 Excel 日期转换为 JSON 日期

你可能在想：“嘿，等等……Date Joined 列中的那些 40554、40950、37683 数字是怎么回事？”嗯，那些是序列日期，但你可以将它们转换为 Python 日期。你需要导入 xlrd（Excel 读取器）和 datetime 模块。第一步是安装该模块，方法是在 VS Code 终端窗格中输入以下命令：

```
pip install xlrd
```

我们将在第 4 册中更多地讨论模块和 pip install。但目前，上述命令将帮助你开始使用此应用。在你的 Python 应用中，要将 p['Date Joined'] 列中的该整数转换为 Python 日期，请使用以下代码：

```
y, m, d, h, i, s = xlrd.xldate_as_tuple(p['Date Joined'], 0)
joined = dt.date(y, m, d)
```

要以熟悉的格式显示此日期，请使用 f-string，如下所示：

```
print(f"{joined:%m/%d/%Y}")
```

以下是所有代码，包括文件顶部的必要导入：

```
import json, xlrd
import datetime as dt
# This is the Excel data (no keys)
filename = 'people_from_excel.json'
# Open the file (standard open stuff)
with open(filename, "r", encoding="utf-8", newline="") as f:
    # Load the whole json file into an object named people
    people = json.load(f)

# Dictionaries are in a list, loop through and display each dictionary.
for p in people:
    name = p["Full Name"]
    byear = p["Birth Year"]
    # Excel date pretty tricky, use xlrd module.
    y, m, d, h, i, s = xlrd.xldate_as_tuple(p["Date Joined"], 0)
    joined = dt.date(y, m, d)
    balance = "${:,.2f}".format(p["Balance"], ".2f"
    print(f"{name:<22} {byear} {joined:%m/%d/%Y} {balance:>12}")
```

以下是输出，格式整齐，看起来比 JSON 数据更像原始 Excel 数据。如果你需要以 dd/mm/yyyy 格式显示数据，请将代码最后一行中的模式更改为 %d/%m/%Y。

| 姓名 | 年份 | 日期 | 余额 |
|---|---|---|---|
| Angst, Annie | 1982 | 01/11/2011 | $300.00 |
| Bónas, Barry | 1973 | 02/11/2012 | $-123.45 |
| Schadenfreude, Sandy | 2004 | 03/03/2003 | $0.00 |
| Weltschmerz, Wanda | 1995 | 04/24/1994 | $999,999.99 |
| Malaise, Mindy | 2006 | 06/05/2005 | $454.01 |
| O'Possum, Ollie | 1987 | 07/27/1997 | $-1,000.00 |
| Pusillanimity, Pamela | 1979 | 08/08/2008 | $12,345.67 |

## 遍历键控 JSON 文件

打开和加载键控 JSON 文件与打开非键控文件相同。但是，加载数据后，它是字典的字典，而不是字典的列表。例如，以下是打开和加载我们从 Firebase 导出的数据的代码（原始数据如图 2-4 所示）。这些数据包含网站页面的点击次数，包括页面名称、目前为止的点击次数、最后一个引荐页（发送某人访问该页面的最后一个页面）和

