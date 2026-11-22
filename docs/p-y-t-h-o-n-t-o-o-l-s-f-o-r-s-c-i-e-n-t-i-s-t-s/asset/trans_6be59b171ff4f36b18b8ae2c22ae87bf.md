

| 方法 | 描述 |
| :--- | :--- |
| close() | 同步并关闭搁置对象 |
| get() | 返回与键关联的搁置值 |
| items() | 以元组形式返回搁置键值对 |
| keys() | 返回搁置键列表 |
| pop() | 移除指定的搁置键并返回关联的搁置值 |
| sync() | 如果搁置以 writeback 设置为 True 打开，则将缓存中的所有条目写回 |
| update() | 从另一个字典或可迭代对象更新搁置 |
| values() | 返回搁置值列表 |

其他一些方法返回可循环遍历的可迭代对象。以下是使用 items() 方法的示例，该方法以元组形式返回键值对：

```
In [128]: with shelf.open('dragon_shelf', 'r') as s:
    ...:
    ...: print(s.items())
    ...: ItemsView(<shelve.DbfilenameShelf object at 0x0000001D39568AF70>)
```

打印输出会得到一个对象名称，而不是你可能预期的键值对。要获取键值元组，请遍历输出，如下所示：

```
In [129]: with shelf.open('dragon_shelf', 'r') as s:
    ...:     for item in s.items():
    ...:         print(item)
    ...: ('prefix', ['Hungarian', 'Chinese', 'Peruvian'])
    ...: ('suffix', ['Horntail', 'Fireball', 'Vipertooth'])
```

你可以在 https://docs.python.org/3/library/shelve.html 上阅读关于 shelf 及其方法的更多内容。

## 使用 JSON 存储数据

使用 json 模块（https://docs.python.org/3/library/json.html），你可以将数据存储为单个人类可读字符串。以下是以 JSON 格式存储的 Python 字典示例：

```
{'key1': 'value1', 'key2': 'value2', 'key3': 'value3'}
```

它看起来就像一个普通的 Python 字典，只有一点不同：它被单引号括起来，使整个内容成为一个字符串。

与 pickle 和 shelf 相比，json 模块提供了一种更快、更安全的方式来存储和检索复杂的 Python 数据类型。然而，它支持的数据类型比 pickle 少，因为它仅限于字典、列表、null、布尔值、数字（整数和浮点数）、字符串和 JSON 对象。

JSON 还将帮助你访问万维网上的信息。作为一种轻量级数据交换格式，易于人类阅读和机器解析，许多网站的应用程序编程接口（API）使用 JSON 格式传递数据。

## 以 JSON 格式保存数据

要了解 json 的工作原理，让我们为三艘著名航天器的乘员容量创建一个 Python 字典，并以 JSON 格式保存。在控制台中输入以下内容：

```
In [130]: import json

In [131]: crew = dict(Mercury=1, Gemini=2, Apollo=3)

In [132]: crew
Out[132]: {'Mercury': 1, 'Gemini': 2, 'Apollo': 3}

In [133]: capsules_data = json.dumps(crew)

In [134]: capsules_data
Out[134]: '{"Mercury": 1, 'Gemini': 2, 'Apollo': 3}'

In [135]: with open('capsules_data.json', 'w') as f:
    ...:     f.write(capsules_data)
```

json.dumps() 方法将字典转换为 JSON 字符串。你可以使用 open() 函数以写入模式将 JSON 字符串写入持久化文件，就像之前所做的那样。新的 capsules_data.json 文件应该会出现在 Spyder 文件资源管理器窗格中（图 12-5）。

![](img/3b0a354c7b79ca72ad906e36596b24ff_373_0.png)

图 12-5：文件资源管理器窗格中的 capsules_data.json 文件

请注意 Spyder 如何使用特殊图标来标识该文件。由于它是人类可读的，你可以像打开文本文件一样打开它并读取其内容。

## 以 JSON 格式加载数据

现在，让我们打开、加载并使用 JSON 文件。我们将继续在控制台中工作，但以下示例也可以轻松在文本编辑器或 Jupyter Notebook 中编写的保存程序中完成：

```
In [136]: with open('capsules_data.json', 'r') as f:
   ...:     crew = json.load(f)

In [137]: print(f"The Mercury capsule had {crew['Mercury']} seat.")
The Mercury capsule had 1 seat.

In [138]: print(f"The Apollo capsule had {crew['Apollo']} seats.")
The Apollo capsule had 3 seats.
```

## 以 JSON 格式保存元组

JSON 格式中没有元组的概念。如果以 JSON 格式保存元组，你将得到一个列表。在控制台中输入以下内容以查看示例：

```
In [139]: import json

In [140]: t = (1, 2, 3)

In [141]: type(t)
Out[141]: tuple

In [142]: t_json = json.dumps(t)

In [143]: t_json
Out[143]: '[1, 2, 3]'

In [144]: t2 = json.loads(t_json)

In [145]: t2
Out[145]: [1, 2, 3]

In [146]: type(t2)
Out[146]: list
```

在简单情况下，你可以通过将输出转换回元组来处理此问题：

```
In [147]: t2 = tuple(t2)

In [148]: t2
Out[148]: (1, 2, 3)

In [149]: type(t2)
Out[149]: tuple
```

对于更复杂的情况，你可能需要在线搜索如何将元组与 JSON 一起使用。

## 打开文件时捕获异常

读取和写入文件属于用户交互类别，如第 10 章所见，当用户参与时，很多事情可能会出错。在处理文件时，这些包括尝试打开不存在的文件或使用不存在的路径、尝试在没有适当权限的情况下打开文件或文件夹、尝试打开文件夹而不是文件，等等。

这些问题无法在代码中修复，但你可以捕获这些异常并为用户提供一些有用的建议，而不是允许程序崩溃并在屏幕上输出乱码。

大多数常见的文件加载错误都属于名为 OSError 的操作系统异常类。这些包括表 12-1 中显示的错误。

### 表 12-1：与文件加载相关的常见错误

| 类 | 子类 |
|---|---|
| BlockingIOError | |
| ChildProcessError | |
| ConnectionError | BrokenPipeError |
| ConnectionError | ConnectionAbortedError |
| ConnectionError | ConnectionRefusedError |
| ConnectionError | ConnectionResetError |
| FileExistsError | |
| FileNotFoundError | |
| InterruptedError | |
| IsADirectoryError | |
| NotADirectoryError | |
| PermissionError | |
| ProcessLookupError | |
| TimeoutError | |

以下是一个示例，我们使用 OSError 来捕获由不存在的文件（fluffybunnyfeet.lol）抛出的异常。有关使用 try 和 except 的复习，请参见第 10 章。

```
In [150]: try:
    ...:     with open('fluffybunnyfeet.lol', 'r') as f:
    ...:         data = f.read()
    ...:     except OSError as e:
    ...:         print(e)
    ...:     else:
    ...:         print('File successfully loaded.')
    ...:     finally:
    ...:         print('File load process complete.')
[Errno 2] 没有该文件或目录: 'fluffybunnyfeet.lol'
文件加载过程完成。
```

except 子句打印了一条有用的消息，告知用户文件不存在（因为这是 FileNotFoundError）。finally 子句让用户知道文件加载过程已终止。请注意，finally 块无论结果如何都会执行，而 else 代码块仅在成功时执行。

以下是使用我们之前创建的 haiku.txt 文件的成功示例：

```
In [151]: try:
    ...:     with open('haiku.txt', 'r') as f:
    ...:         data = f.read()
    ...:     except OSError as e:
    ...:         print(e)
    ...:     else:
    ...:         print('File successfully loaded.')
    ...:     finally:
    ...:         print('File load process complete.')
文件加载成功。
文件加载过程完成。
```

有关 Python 内置异常的更多信息，请访问 https://docs.python.org/3/library/exceptions.html 的文档。

## 其他存储解决方案

如果你的数据足够复杂，可能需要更强大的存储解决方案。可扩展标记语言（XML）旨在存储和传输小到中等量的数据，并广泛用于共享结构化信息。YAML 是另一种人类可读的数据序列化语言，用于配置文件以及存储或传输数据的应用程序。与 XML 相比，它的语法极简。SQLite 是一个轻量级数据库，可提供零配置的关系数据库管理系统。分层数据格式（HDF5）用于存储大量科学数组数据。介绍这些存储系统超出了本书的范围，但你可以在网上找到关于每种系统的大量信息。

