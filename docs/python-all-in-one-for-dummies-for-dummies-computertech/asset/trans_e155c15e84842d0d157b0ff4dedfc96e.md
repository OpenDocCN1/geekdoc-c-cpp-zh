

| Method | Purpose |
| --- | --- |
| 方法 | 用途 |
| s.capitalize() | 返回首字母大写、其余字母小写的字符串。 |
| s.count(x [, y [, z]]) | 返回字符串 x 在字符串 s 中出现的次数。可选地，可以添加 y 作为起始点和 z 作为结束点，仅搜索字符串的一部分。 |
| s.find(x [, y [, z]]) | 返回一个数字，指示字符串 x 在字符串 s 中首次出现的位置。可选的 y 和 z 参数允许将搜索限制在字符串的一部分。如果未找到，则返回 -1。 |
| s.index(x [, y [, z]]) | 与 find 类似，但如果字符串 x 在字符串 s 中找不到，则返回“子字符串未找到”错误。 |
| s.isalpha() | 如果 s 长度至少为一个字符且仅包含字母（A-Z 或 a-z），则返回 True。 |
| s.isdecimal() | 如果 s 长度至少为一个字符且仅包含数字字符（0-9），则返回 True。 |
| s.islower() | 如果包含字母且所有这些字母都是小写，则返回 True。 |
| s.isnumeric() | 如果 s 长度至少为一个字符且仅包含数字字符（0-9），则返回 True。 |
| s.isprintable() | 如果字符串 s 仅包含可打印字符，则返回 True。 |
| s.istitle() | 如果字符串 s 包含字母且每个单词的首字母大写后跟小写字母，则返回 True。 |
| s.isupper() | 如果字符串中的所有字母都是大写，则返回 True。 |
| s.lower() | 返回将所有字母转换为小写的 s。 |
| s.lstrip() | 返回删除任何前导空格的 s。 |
| s.replace(x, y) | 返回字符串 s 的副本，其中所有字符 x 都被字符 y 替换。 |
| s.rfind(x [, y [, z]]) | 与 find 类似，但从字符串开头向后搜索。如果提供了 y 和 z，则从位置 z 向后搜索到位置 y。如果未找到字符串 x，则返回 -1。 |
| s.rindex() | 与 rfind 相同，但如果未找到子字符串，则返回错误。 |
| s.rstrip() | 返回删除任何尾随空格的字符串 s。 |
| s.strip() | 返回删除前导和尾随空格的字符串 s。 |
| s.swapcase() | 返回字符串 s，其中大写字母转换为小写，小写字母转换为大写。 |
| s.title() | 返回字符串 s，其中每个单词的首字母大写，所有其他字母小写。 |
| s.upper() | 返回将所有字母转换为大写的字符串 s。 |

你当然可以在 Jupyter Notebook、Python 提示符或 .py 文件中尝试这些方法。图 1-16 显示了在 Jupyter Notebook 中的一些示例，使用名为 s1、s2 和 s3 的三个字符串变量进行实验。运行代码的结果出现在代码下方。

> 不要费心去记忆甚至试图理解每个字符串方法。相反，请记住，如果你需要在 Python 中操作字符串，可以在 Google 上搜索 python 3 string methods 来了解有哪些可用方法。

```
s1 = "There is no such word as scheissenlodrop"
s2 = "A b c"
s3 = "ABC"
# Print first letter, the rest lowercase
print(s1.capitalize())
print(s1.lower())
# Count the number of spaces in s1
print(s1.count(' '))
# Find the dot in s1
print(s1.find('.'))
print(s1.index('.'))
# Is s1 all lowercase letters?
print(s1.islower())
print(s2.islower())
print(s3.islower())
# Strip leading and trailing whitespace from s2
print(s2.lstrip())
print(s2.rstrip())
# String splitting and trailing characters from s2
print(s2.split())
# Swap the case of letters in s3
print(s3.swapcase())
# Show s1 in title case (initial caps)
print(s1.title())
# Show s1 in uppercase
print(s1.upper())
print(s3.upper())
```

Abc
ABC
ABC
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ValueError: substring not found
0
False
True
False
['A', 'b', 'c']
aBc
There Is No Such Word As Scheissenlodrop
THERE IS NO SUCH WORD AS SCHEISSENLODROP
THERE IS NO SUCH WORD AS SCHEISSENLODROP

图 1-16：在 Python 3 中尝试字符串函数。

## 揭示日期和时间

在计算机世界中，我们经常使用日期和时间来进行调度，或者计算某事何时到期、已过期多少天。我们有时会使用时间戳来精确记录某个用户何时做了某事或某个事件何时发生。在 Python 中使用日期和时间有很多原因，但也许令人惊讶的是，不像字符串和数字那样，并不存在内置的日期时间数据类型。

要使用日期和时间，通常需要使用 datetime 模块。像任何模块一样，在使用之前需要先导入它。可以使用 `import datetime` 来完成。与任何导入一样，如果喜欢，可以添加一个更容易输入的别名（昵称）。例如，`import datetime as dt` 也可以。只需记住在调用该模块的功能时，代码中要输入 `dt` 而不是 `datetime`。

datetime 模块实际上是一个抽象基类，这是一种花哨的说法，表示它为语言提供了新的数据类型。对于日期和时间，这些数据类型如下：

- datetime.date：由月、日、年组成的日期（无时间信息）。
- datetime.time：由小时、分钟、秒、微秒组成的时间，如需要可选地包含时区信息（但无日期）。
- datetime.datetime：包含日期、时间和可选时区信息的单个数据项。

在前面的示例中，我们在每个类型前都加上了完整的单词 datetime，但如果使用别名（如 dt），则可以在代码中使用它。我们将在后续章节中分别讨论这些数据类型。

### 使用日期

Datetime.date 适用于时间不是问题的日期处理。有两种方法可以创建日期对象：可以使用 today() 方法，它通过计算机内部时钟获取今天的日期。或者可以在括号内按顺序指定年、月、日。

![](img/dcee1ad8be3cf272156328b546ca6285_125_0.png)

在指定月份或日期时，对于 datetime.date() 永远不要使用前导零。例如，2020 年 4 月 1 日必须表示为 2020, 4, 1 —— 如果输入 2020, 04, 01，则不会工作。

例如，导入 datetime 模块后，可以使用 date.today() 从计算机内部时钟获取当前日期。或者使用 date(year, month, day) 语法创建其他日期的日期对象：

```
# Import the datetime module, nickname dt
import datetime as dt
# Store today's date in a variable named today.
today = dt.date.today()

# Store some other date in a variable called last_of_teens
last_of_teens = dt.date(2019, 12, 31)
```

如果想亲自试一试，请在 Jupyter Notebook、Python 提示符或 py 文件中输入代码。使用 print() 函数查看每个变量的内容，如图 1-17 所示。你的 today 变量不会与图中相同；它将是你尝试时的当天日期。

![](img/dcee1ad8be3cf272156328b546ca6285_126_0.png)

可以使用 .month、.day 或 .year 隔离日期对象的任何部分。例如，在同一个 Jupyter 单元格或 Python 提示符中，执行以下代码：

```
print(last_of_teens.month)
print(last_of_teens.day)
print(last_of_teens.year)
```

```
12
31
2019
```

如第一个输出所示，默认日期显示为 yyyy-mm-dd，但可以按需格式化日期和时间。使用 f-strings（本章前面已讨论过），并结合表 1-6 中显示的指令（该表包括日期和时间的格式，我们将在本章后面讨论时间）。

| Directive | Description | Example |
|---|---|---|
| 指令 | 描述 | 示例 |
| %a | 星期几，缩写 | Sun |
| %A | 星期几，全称 | Sunday |
| %w | 星期几数字 0-6，其中 0 表示星期日 | 0 |
| %d | 月份中的天数 01-31 | 31 |
| %b | 月份名称缩写 | Jan |
| %B | 月份名称全称 | January |
| %m | 月份数字 01-12 | 01 |
| %y | 不含世纪的年份 | 19 |
| %Y | 含世纪的年份 | 2019 |
| %H | 小时 00-23 | 23 |
| %I | 小时 00-12 | 11 |
| %p | 上午/下午 | PM |
| %M | 分钟 00-59 | 01 |
| %S | 秒 00-59 | 01 |
| %f | 微秒 000000-999999 | 495846 |
| %z | UTC 偏移量 | -0500 |
| %Z | 时区 | EST |
| %j | 年中的天数 001-366 | 300 |
| %U | 年中的周数，周日为每周第一天，00-53 | 50 |
| %W | 年中的周数，周一为每周第一天，00-53 | 50 |
| %c | 日期和时间的本地化版本 | Tue Dec 31 23:59:59 2018 |
| %x | 日期的本地化版本 | 12/31/18 |
| %X | 时间的本地化版本 | 23:59:59 |
| %% | 一个 % 字符 | % |

