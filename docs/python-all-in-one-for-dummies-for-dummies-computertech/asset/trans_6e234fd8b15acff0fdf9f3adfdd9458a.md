

## 第 2 章
### 处理 JSON 数据

JSON（JavaScript 对象表示法）是一种常用于面向对象数据的编组格式。这个术语，*编组格式*，通常指用于将数据从一台计算机发送到另一台计算机的格式。但是，一些数据库，例如 Google Firebase 的免费实时数据库，也实际以 JSON 格式存储数据。开头的名称 *JavaScript* 有时会让人有点困惑，尤其是当你使用 Python 而不是 JavaScript 来编写代码时。但不用担心。该格式起源于 JavaScript 世界。它现在是一种广为人知的通用格式，用于各种计算机和编程语言。

在本章中，你将学习 JSON 到底是什么，以及如何将数据导出到 JSON 和从 JSON 导入数据。如果你发现围绕 JSON 的所有流行语让你感到不安，不用担心。我们会先讲完所有术语。如你所见，JSON 数据的格式几乎与 Python 数据字典相同。因此，不需要学习大量新内容。此外，你已经拥有免费的 Python JSON 模块，这使得处理 JSON 数据更加容易。

### 组织 JSON 数据

JSON 数据大致相当于 Python 中的数据字典，这使得 JSON 文件相当容易处理。将其与表格数据进行比较可能是最容易理解的。例如，图 2-1 显示 Excel 工作表中的一些表格数据。图 2-2 显示转换为 JSON 格式后的相同数据。Excel 表中的每一行数据都简单地转换为 JSON 文件中的键/值对字典。当然，有很多花括号来指示这是字典数据。

| 全名 | 出生年份 | 加入日期 | 是否活跃 | 余额 |
| :--- | :--- | :--- | :--- | :--- |
| Angeli, Annie | 1982 | 1/11/2011 | TRUE | $300.00 |
| Schraufnagel, Barry | 1973 | 2/11/2012 | FALSE | -$123.45 |
| Schadenfreude, Sandy | 2004 | 3/1/2003 | TRUE | 50.00 |
| Wellschwert, Wanda | 1905 | 4/24/1994 | FALSE | $999999.99 |
| Ladoucette, Mandy | 2008 | 5/5/2005 | TRUE | $544.01 |
| Plutonium, Orrie | 1997 | 7/7/1977 | TRUE | -$1,000.00 |
| Pussillanimity, Pamela | 1979 | 8/12/2008 | TRUE | $12,345.67 |

图 2-1：Excel 电子表格中的一些数据。

```json
people_from_excel.json
1 {
2   "Full Name": "Angeli, Annie",
3   "Birth Year": 1982,
4   "Date Joined": "1/11/2011",
5   "Is Active": true,
6   "Balance": 300
7 },
8
9   "Full Name": "Schraufnagel, Barry",
10  "Birth Year": 1973,
11  "Date Joined": "2/11/2012",
12  "Is Active": false,
13  "Balance": -123.45
14 },
15
16  "Full Name": "Schadenfreude, Sandy",
17  "Birth Year": 2004,
18  "Date Joined": "3/1/2003",
19  "Is Active": true,
20  "Balance": 50
21 },
22
23  "Full Name": "Wellschwert, Wanda",
24  "Birth Year": 1905,
25  "Date Joined": "4/24/1994",
26  "Is Active": false,
27  "Balance": 999999.99
28 },
29
30  "Full Name": "Ladoucette, Mandy",
31  "Birth Year": 2008,
32  "Date Joined": "5/5/2005",
33  "Is Active": true,
34  "Balance": 544.01
35 },
36
37  "Full Name": "Plutonium, Orrie",
38  "Birth Year": 1997,
39  "Date Joined": "7/7/1977",
40  "Is Active": true,
41  "Balance": -1000.00
42 },
43
44  "Full Name": "Pussillanimity, Pamela",
45  "Birth Year": 1979,
46  "Date Joined": "8/12/2008",
47  "Is Active": true,
48  "Balance": 12345.67
49 }
```

图 2-2：转换为 JSON 格式的 Excel 电子表格数据。

这是一种制作 JSON 文件的方法。你也可以制作键控 JSON 文件，其中每个数据块都有一个唯一标识它的单个键（同一文件中的其他字典不能有相同的键）。键可以是数字或一些文本；哪个都无所谓，只要它对每个项目都是唯一的。当你下载别人创建的 JSON 文件时，文件是键控的并不罕见。例如，在 Alan 的个人网站上，他使用免费的 Google Firebase 实时数据库来计算每个页面的点击量以及每个页面的其他信息。这个实时数据库按图 2-3 所示存储数据。那些看起来像 -LA0qOx0gkp4jhnjQXS 的奇怪东西都是 Firebase 为每个数据项自动生成的键，以保证唯一性。每个键旁边的 + 号允许你展开和折叠每个键下的信息。

### 将 Excel 转换为 JSON

如果你想知道如何将示例 Excel 电子表格转换为 JSON，请将浏览器设置为 www.convertcsv.com/csv--to--json.htm 并按照以下步骤操作：

- 1. 在步骤 1 中，打开“选择文件”选项卡，将编码设置为 UTF-8，单击“浏览”按钮，选择你的 Excel 文件，然后单击“打开”。
- 2. 在步骤 2 中，确保“第一行是列名”选项已选中，并将“跳过行数”设置为 1 以跳过列标题行。
- 3. 在步骤 5 中，单击“CSV 转 JSON”按钮。
- 4. 在“保存结果”旁边，输入文件名，然后单击“下载结果”按钮。

该文件应以 .json 扩展名保存在你的下载文件夹（或你通常下载的任何位置）中。它是纯文本文件，因此你可以使用任何文本编辑器或类似 VS Code 的代码编辑器打开它。转换器会自动跳过 Excel 文件中的空行，因此你的 JSON 文件不会包含电子表格中空行的任何数据。如果你经常处理 Excel、CSV、JSON 及类似类型的数据，你可能想花些时间探索 http://www.convertcsv.com/ 网站的众多工具和功能。

![](img/dcee1ad8be3cf272156328b546ca6285_322_0.png)

如图所示，Firebase 还有一个“导出 JSON”选项，可将数据下载到计算机上的 JSON 文件。我们就是这样做的。图 2-4 显示了下载文件中数据的样子。你可以看出那是一个键控 JSON 文件，因为每个数据块前面都有一个唯一键，例如 -LA0qAyxxiPw6vgPXBMZ，后面跟着一个冒号。你可以在 Python 中处理键控和非键控 JSON 文件。

```json
{
  "logins/userId/9494": {
    "dateJoined": 6355,
    "email": "jimb@example.com",
    "lastVisit": 1451602800,
    "location": {"city": "Boulder", "state": "CO", "zip": 80302},
    "name": {"first": "Jim", "last": "Example"},
    "tags": ["python", "firebase"]
  },
  ...
}
```

图 2-4：导出到键控 JSON 文件的 Google Firebase 实时数据库数据。

一些读者可能已经注意到，JSON 文件中的“加入日期”字段看起来不像正常的 mm/dd/yyyy 日期。Firebase 数据库中的 lastvisit 字段是一个日期时间，尽管它看起来不像日期或时间。但不用担心。你将在本章后面学习如何将那些看起来奇怪的序列日期（它们被称为）转换为人类可读的格式。

### 理解序列化

说到 JSON，你必须学习的第一个流行语是序列化。序列化是将对象（例如 Python 字典）转换为可以通过网络发送、存储在文件或数据库中或存储在内存中的字节流（字符）的过程。主要目的是以一种可以在任何其他计算机上轻松检索的方式保存对象中包含的所有信息。将对象转换回来的过程称为反序列化。为了简单起见，你可以只考虑使用以下定义：

- >> 序列化：将对象转换为字符串。
- >> 反序列化：将字符串转换为对象。

Python 标准库包含一个 json 模块，可帮助你处理 JSON 文件。因为它是标准库的一部分，你只需在代码顶部附近放置 import json 即可访问其功能。用于序列化和反序列化 JSON 的四个主要方法在表 2-1 中总结。

### 表 2-1 用于序列化和反序列化 JSON 数据的 Python JSON 方法

| 方法 | 用途 |
|---|---|
| json.dump() | 将 Python 数据写入（序列化）到 JSON 文件（或流）。 |
| json.dumps() | 将 Python 对象写入（序列化）到 JSON 字符串。 |
| json.load() | 从文件或类似对象加载（反序列化）JSON。 |
| json.loads() | 从字符串加载（反序列化）JSON 数据。 |

JSON 中的数据类型与 Python 中的数据类型有些相似，但不完全相同。表 2-2 列出了在序列化和反序列化时两种语言之间的数据类型转换方式。

### 表 2-2 Python 和 JSON 数据转换

| Python | JSON |
|---|---|
| dict | object |
| list, tuple | array |
| str | string |
| int 和 float | number |
| True | true |
| False | false |
| None | null |

### 从 JSON 文件加载数据

要从 JSON 文件加载数据，请确保在代码顶部附近导入 json。然后你可以使用常规文件 open() 方法打开文件。与其他类型的文件一样，如果你认为有任何外国

