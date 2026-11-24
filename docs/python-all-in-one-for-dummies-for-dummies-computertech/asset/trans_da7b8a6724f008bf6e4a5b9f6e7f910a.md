

## 将 Firebase 时间戳转换为 Python 日期

和往常一样，在 Python 应用中处理日期和时间时，首先要确保已导入 datetime 模块，通常使用代码 `import datetime as dt`，其中 `dt` 是一个可选别名（一个比全名更容易输入的昵称）。

因为我们知道 Firebase 的日期时间是基于 UTC 的，所以我们知道可以使用 `datetime.utcfromtimestamp()` 方法将其转换为 Python 时间。但这里有个陷阱。如果严格按照文档操作，你会期望这段代码能正常工作：

```
last_visit = dt.datetime.utcfromtimestamp(v['last_visit'])
```

然而，在 Windows 上，显然该纳秒分辨率有点过高，这段代码会引发 OS Error 异常。幸运的是，有一个简单的解决方法。将该 `last_visit` 数字除以 1,000 可以去掉最后几位数字，从而得到一个 Windows 能够处理的较低分辨率的 `datetime`。在这个应用中，我们真正关心的只是最后访问的日期；我们完全不关心时间。所以你可以只获取日期，并通过像这样编写代码来绕过错误：

```
last_visit = dt.datetime.utcfromtimestamp(v['last_visit']/1000).date()
```

那么，在 `last_visit` 变量中你最终得到的是一个简单的 Python 日期。因此，你可以使用标准 f-string 按喜好格式化日期。例如，在 f-string 中使用以下内容来显示该日期：

```
[last_visit: %m/%d/%y]
```

输出中的日期将采用 mm/dd/yyyy 格式，如下所示：

```
12/20/2018
12/19/2018
12/19/2018
12/17/2018
12/26/2018
11/30/2018
11/16/2018
12/26/2018
12/26/2018
12/26/2018
12/13/2018
```

## 从 Python 字符串加载无键 JSON

我们在前面示例中使用的 load() 方法是从文件加载 JSON 数据。但是，JSON 数据始终以文本文件形式传输，因此你可以将整个内容复制/粘贴到一个 Python 字符串中。通常你会给整个字符串一个变量名，并将其设置为以三个引号开头和结尾的文档字符串。将所有 JSON 数据放在三个引号内，如下面的代码所示。（为了保持代码简短，我们只包含了几个人的数据，但至少你可以看到数据的结构。）

```
import json
# Here the JSON data is in a big string named json_string.
# It starts and the first triple quotation marks and extends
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

虽然能够像这样在代码中查看所有数据可能很好，但有一个很大的缺点：你无法遍历字符串来访问单个数据项。如果要遍历，需要将字符串中的 JSON 数据加载到某种对象中。为此，请使用 json.loads()（其中 s 代表 from string），如下面的代码所示。和往常一样，peep_data 只是我们编造的一个名称，用于区分加载的 JSON 数据和字符串中的数据：

```
# Load JSON data from the big json_string string.
peep_data = json.loads(json_string)
```

现在你有了一个可用于操作的对象（peep_data），你可以遍历它并一次处理一段代码，如下所示：

```
# Now you can loop through the peep_data collection.
for p in peep_data['people']:
    print(p['Full Name'], p['Birth Year'], p['Date Joined'], p['Is Active'], p['Balance'])
```

图 2-7 显示了所有代码以及在 VS Code 中运行该代码的结果。

![](img/dcee1ad8be3cf272156328b546ca6285_332_0.png)

## 从 Python 字符串加载带键 JSON

带键数据也可以存储在 Python 字符串中。在下面的示例中，我们再次使用了 json_string 作为变量名，但如你所见，字符串内的数据结构略有不同。第一个项的键为 1，第二个项的键为 2。但同样，代码使用 json.loads(json_string) 将这些数据从字符串加载到 JSON 对象中：

```
import json
# Here the JSON data is in a big string named json_string,
# It starts and the first triple quotation marks and extends
# down to the last triple quotation marks.
json_string = """
    {
    "1": {
        "count": 9601,
        "lastreferrer": "https://difference-engine.com/Courses/tal-5-1118/",
        "lastvisit": "12/28/2018",
        "page": "/etg/downloadpdf.html"
    },
    "2": {
        "count": 3342,
        "lastreferrer": "https://alansimpson.me/",
        "lastvisit": "12/19/2018",
        "page": "/html_css/index.html"
    }
    }
"""

# Load JSON data from the big json_string string.
hits_data = json.loads(json_string)

# Now you can loop through the hits_data collection
for k, v in hits_data.items():
    print(f"{k}. {v['count']:5} - {v['page']}")
```

末尾的循环按以下代码所示的格式打印每个项的键、点击次数和页面名称。请注意，此循环使用名为 k 和 v 的两个变量遍历 hits_data.items()，这是遍历字典嵌套字典的标准语法：

- 1. 9601 - /etg/downloadpdf.html
- 2. 3342 - /html_css/index.html

## 更改 JSON 数据

当在数据字典中拥有 JSON 数据时，可以使用标准字典过程（最初在 Book 2, Chapter 4 中介绍）来操作字典中的数据。在使用键、值变量遍历数据字典时，可以使用相对简单的语法更改任何键:值对的值：

```
value['key'] = newdata
```

键和值只是循环中的 k 和 v 变量。例如，假设你正在遍历从 Firebase 数据库创建的字典，其中包含显示为 UTC 时间戳数字的 lastvisit 字段。你想将此时间戳更改为更熟悉的 Python 格式的字符串。按以下代码设置循环，其中循环内的第一行创建一个名为 pydate 的新变量，该变量包含作为 Python 日期的日期。然后第二行将 v['lastvisit'] 的内容替换为 mm/dd/yy 格式的此日期：

```
for k, v in hits.items():
    # Convert the Firebase date to a Python date.
    pydate = dt.datetime.utcfromtimestamp(v['lastvisit']/1000).date()
    # In the dictionary, replace the Firebase date with string of Python date.
    v['lastvisit'] = f"{pydate:%m/%d/%y}"
```

当此循环完成后，“lastvisit”列的所有值将是 mm/dd/yyyy 格式的日期，而不是 Firebase 时间戳格式。

## 从字典中删除数据

要在遍历字典时从中删除数据，请使用语法 pop('keyname', None)。将 'keyname' 替换为要删除的列名。例如，要从 Firebase 数据库 JSON 示例创建的字典中删除所有 lastreferrer 键名和数据，请将 v.pop('lastreferrer', None) 添加到循环中。

图 2-8 显示了一个示例，其中第 1–8 行将 Firebase 数据导入名为 hits 的 Python 对象。第 10 行启动一个遍历字典中每个键（k）和值（v）的循环。第 12 行将时间戳转换为名为 pydate 的 Python 日期。然后第 16 行将 lastvisit 列中原本的时间戳替换为该 Python 日期作为 mm/dd/yyyy 格式的字符串。第 16 行，v.pop('lastreferrer', None)，从每个字典中删除整个 lastreferrer 键:值对。最后一个循环显示做出这些更改后字典中的内容。

请记住，你在 Python 中对字典所做的更改不会影响加载 JSON 数据的文件或字符串。如果要创建新的 JSON 字符串或文件，请使用下文讨论的 json.dumps() 或 json.dump() 方法。

```
import json
import datetime as dt
...
# Code block content is blurry but represents Python JSON handling
```

图 2-8. 更改字典中一个键的值并从字典中删除整个键:值对。

## 将 Python 数据转储为 JSON

到目前为止，我们一直在讨论将外部世界的 JSON 数据带入你的应用，以便 Python 可以使用其数据。有时你可能想走相反的方向，即获取应用中已以字典格式存在的某些数据，并将其导出为 JSON，以传递给另一个应用、公众或其他对象。这时 json.dump() 和 json.dumps() 方法就派上用场了。dumps() 方法创建数据的 JSON 字符串，该字符串仍在内存中，你可以 print() 它来查看。例如，前面的代码示例将 Firebase 数据库导入 Python 字典，然后遍历该字典将所有时间戳更改为 mm/dd/yyyy 日期，并删除所有 lastreferrer 键:值对。那么，假设你想要创建这个新字典的 JSON 字符串。你可以像这样使用 dumps 来创建名为 new_dict 的字符串，你也可以将该字符串打印到控制台。循环外的最后两行代码将是：

```
# Looping is done, copy new dictionary to JSON string.
new_dict = json.dumps(hits)
print(new_dict)
```

new_dict 字符串将以其原生、不太易读的格式显示，看起来大致如下：

