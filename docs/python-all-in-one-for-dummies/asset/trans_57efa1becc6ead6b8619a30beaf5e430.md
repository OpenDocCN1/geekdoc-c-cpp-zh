

上次访问的日期和时间。如你所见，打开和加载 JSON 数据的代码与之前基本相同。JSON 数据加载到我们命名为 hits 的对象中：

```python
import json
import datetime as dt
# This is the Firebase JSON data (keyed).
filename = 'firebase_hitcounts.json'
# Open the file, standard file open stuff.
with open(filename, 'r', encoding='utf-8', newline='') as f:
    # Load the whole file into an object named people
    hits = json.load(f)
print(type(hits))
```

运行此代码时，最后一行会显示加载了 JSON 数据的 hits 对象的数据类型，即 <class 'dict'>。这表明 hits 对象是一个字典的字典，而不是单个字典的列表。可以使用简单的循环遍历此字典，就像我们处理无键 JSON 文件时所做的那样：

```python
for p in hits:
    print(p)
```

然而，结果是你看不到太多数据。你只能看到较大 hits 字典中包含的每个子字典的键：

```
-LAQOyAxixh-Pw6pQXBMZ
-LAQOxgqk4h4jJnJXS
-LAQwrC1iZQwUvCayLO
-LAQs2nsVwXbAwUxxE
-LAQw5j-jfuQaG8WlSX
-LAQ7ShdqPgQABdNmS0
-LAQsQbvqVpJ0JwUehP
-L10F2WxM7OlqYGRwH
-L12DPAwxnV1-cx7Zw-
```

此输出既不是错误也不是问题。这只是嵌套字典的工作方式。但别担心，访问每个字典内部的数据很容易。例如，你可以使用两个循环变量，我们将其称为 k（表示键）和 v（表示值），来遍历 hits.items()：

```python
for k, v in hits.items():
    print(k, v)
```

使用两个循环变量会给你一个不同的视图，你会看到每个键后面跟着用花括号括起来的该键对应的字典，如图 2-5 所示。（花括号告诉你内部的数据在一个字典中。）

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_325_0.png)

每个子字典的值都在这个循环的 v 对象中。如果要访问单个数据项，请使用 v 后跟一对方括号，其中包含键名（即字段）。例如，v['count'] 包含给定行中存储为 count 的任何内容。查看此代码，它显示数据但不显示键：

```python
for k, v in hits.items():
    # Store items in variables.
    key = k
    hits = v['count']
    last_visit = v['last_visit']
    page = v['page']
    came_from = v['lastreferrer']
    print(f'{hits} {last_visit} {page:<28} {came_from}')
```

输出是每个字典中的数据，以稍微容易阅读的方式格式化，如图 2-6 所示。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_325_1.png)

你可能已经注意到，lastvisit 列又出现了一种奇怪的情况。日期显示为 545316328750 格式，而不是更常见的 mm/dd/yyyy 格式。这次我们不能怪 Excel，因为这些日期从未在 Excel 中。你看到的是数据项最后一次写入数据库时的 Firebase 时间戳。此日期表示为 UTC 日期，包括精确到纳秒的时间，这就是数字如此长的原因。显然，如果人们要理解这些日期，你应该将它们转换为 Python 日期，如下一节所述。

## 将 Firebase 时间戳转换为 Python 日期

与往常一样，在 Python 应用中处理日期和时间时，首先要确保已导入 datetime 模块，通常通过代码 import datetime as dt 来实现，其中 dt 是一个可选别名（比全名更易输入的昵称）。

由于 Firebase 日期时间基于 UTC，我们知道可以使用 datetime.utcfromtimestamp() 方法将该日期转换为 Python 时间。但有个问题。如果按照文档操作，你会期望以下代码能工作：

```python
last_visit = dt.datetime.utcfromtimestamp(v['last_visit'])
```

然而，显然我们在前一节中提到的纳秒级分辨率在 Windows 上有点过高，这段代码会引发 OS Error 异常。幸运的是，有一个简单的解决方法。将该 lastvisit 数字除以 1,000 可以去掉最后几位数字，使其进入 Windows 可以处理的较低分辨率日期时间。在这个应用程序中，我们真正关心的只是上次访问的日期，而不关心时间。因此，你可以只获取日期，并通过像这样编写代码来绕过错误：

```python
last_visit = dt.datetime.utcfromtimestamp(v['last_visit'] / 1000).date()
```

你最终会在 last_visit 变量中得到一个简单的 Python 日期，因此可以使用标准 f-string 按喜好格式化日期。例如，在 f-string 中使用以下内容来显示 last_visit 日期：

```python
{last_visit:%m/%d/%Y}
```

输出中的日期将采用 mm/dd/yyyy 格式，如下所示：

```
12/20/2018
12/19/2018
12/17/2018
12/20/2018
11/30/2018
12/16/2018
12/20/2018
12/20/2018
12/19/2018
```

## 从 Python 字符串加载无键 JSON

之前示例中使用的 load() 方法从文件加载了 JSON 数据。但是，由于 JSON 数据始终以文本文件形式传输，你可以将整个内容复制粘贴到 Python 字符串中。通常，你会给字符串一个变量名，并将其设置为以三个引号开头和结尾的三重引号字符串（类似于 Python 文档字符串）。将所有 JSON 数据放在三重引号内，如下面的代码所示。为了保持代码简短，我们只包含了少数几个人的数据，但至少你可以看到数据的结构：

```python
import json

# Here the JSON data is in a big string named json_string.
# It starts with the first triple quotation marks and extends
# down to the last triple quotation marks.
json_string = """
{
    "people": [
        {
            "Full Name": "Angst, Annie",
            "Birth Year": 1982,
            "Date Joined": "01/11/2011",
            "Is Active": true,
            "Balance": 300
        },
        {
            "Full Name": "Schadenfreude, Sandy",
            "Birth Year": 2004,
            "Date Joined": "03/03/2003",
            "Is Active": true,
            "Balance": 0
        }
    ]
}
"""
```

这样在代码中查看所有数据可能不错，但有一个很大的缺点：你无法遍历字符串来访问单个数据项。如果要进行循环，你需要将字符串中的 JSON 数据加载到对象中。为此，请使用 `json.loads()`（其中 `loads` 中的 `s` 代表 `from string`），如下面的代码所示。这个 `peep_data` 是我们编造的名称，用于区分加载的 JSON 数据和字符串中的数据：

```python
# Load JSON data from the big json_string string.
peep_data = json.loads(json_string)
```

现在你有了一个对象（`peep_data`），可以逐个处理代码来遍历它，如下所示：

```python
# Now you can loop through the peep_data collection.
for p in peep_data["people"]:
    print(p["Full Name"], p["Birth Year"], p["Date Joined"],
          p["Is Active"], p["Balance"])
```

图 2-7：从字典中一次显示一个值的输出（请参见图片底部）。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_328_0.png)

## 从 Python 字符串加载带键 JSON 数据

你不仅可以在 Python 字符串中存储无键数据，还可以存储带键数据。在以下示例中，我们再次使用 json_string 作为变量名，但字符串内部的数据结构不同。第一项的键为 1，第二项的键为 2。但同样，代码使用 json.loads(json_string) 将这些数据从字符串加载到 JSON 对象中：

```python
import json
# Here the JSON data is in a big string named json_string.
# It starts with the first triple quotation marks and extends
# down to the last triple quotation marks.
json_string = """
{
    "1": {
        "count": 9061,
        "lastreferer": "https://difference-engine.com/Courses/tnl-5-1118/",
        "lastvisit": "12/28/2018",
        "page": "/etg/downloadpdf.html"
    },
    "2": {
        "count": 3342,
        "lastreferer": "https://alamsiemson.me/",
        "lastvisit": "12/19/2018",
        "page": "/html/css/index.html"
    }
}
"""
# Load JSON data from the big json_string string.
hits_data = json.loads(json_string)

# Now you can loop through the hits_data collection.
for k, v in hits_data.items():
    print(f"{k}. {v['count']} – {v['page']}")
```

结尾的循环使用名为 k 和 v 的两个变量来遍历 hits_data.items()，这是遍历字典的字典的标准语法。循环打印每个项的键、命中次数和页面名称，格式如下面的代码所示：

```
1. 9061 – /etg/downloadpdf.html
2. 3342 – /html/css/index.html
```

