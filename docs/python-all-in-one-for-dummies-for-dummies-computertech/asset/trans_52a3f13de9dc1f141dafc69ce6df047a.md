

一些教程告诉你要使用 strftime 而不是 f-strings 来格式化日期和时间，这当然是一种可行的方法。不过，我们在这里继续使用较新的 f-strings，因为我们认为未来它们会比 strftime 更受青睐。

使用格式字符串时，请确保在指令之间放入空格、斜杠以及你希望在输出中出现的任何其他内容。例如，这一行：

```
print(f"{last_of_teens:%A, %b %d, %Y}")
```

...执行后显示如下：

```
Tuesday, December 31, 2019
```

要以 mm/dd/yyyy 格式显示日期，请使用 %m/%d/%Y，如下所示：

```
today's_date = f"{today:%m/%d/%Y}"
```

当你尝试时，输出将是当前日期，但格式应如下所示：

```
11/19/2018
```

表 1-7 显示了你可以用不同日期尝试的更多示例。

## 示例日期格式字符串

| 格式字符串 | 示例 |
| :--- | :--- |
| %a, %b %d %Y | Sat., Jun 01 2019 |
| %x | 06/01/19 |
| %m-%d-%y | 06-01-19 |
| This %A %B %d | This Saturday June 01 |
| %A %B %d is day number %j of %Y | Saturday June 01 is day number 152 of 2019 |

## 你的计算机日期和时间

如果你的计算机连接到互联网，其内部日期和时间应该是准确的。这是因为它从 NTP（网络时间协议）获取该信息，NTP 是任何计算机或应用都可以从互联网获取的标准时间。

日期-时间信息会根据你的时区进行调整，并考虑你所在位置的夏令时（如果该地使用夏令时）。换句话说，你计算机屏幕上显示的日期和时间应该与墙上的日历和时钟显示的一致。

## 使用时间

如果你想严格使用时间数据，请使用 `datetime.time` 类。使用 `time` 类定义时间对象的基本语法是

```
variable = datetime.time([hour[, minute[, second[, microsecond]]]])
```

请注意所有参数都是可选的。例如，不使用任何参数，如下所示：

```
midnight = dt.time()
print(midnight)
```

...将时间存储为 00:00:00，即正午夜。要验证它确实是一个时间，输入 `print(type(midnight))` 将显示

```
00:00:00
<class 'datetime.time'>
```

第二行告诉你，00:00:00 这个数字是来自 `datetime` 类的 `time` 对象。

你可以传递给 `time()` 的第四个可选值是微秒（秒的百万分之一）。例如，以下代码将一个比午夜早一百万分之一秒的时间放入名为 `almost_midnight` 的变量中，然后使用 `print()` 函数在屏幕上显示该时间。

```
almost_midnight = dt.time(23, 59, 59, 999999)
print(almost_midnight)
23:59:59.999999
```

你可以使用格式字符串配合表 1-6 中的时间指令来控制时间格式。表 1-8 显示了一些示例，使用 23:59:59.999999 作为示例时间。

## 示例日期格式字符串

| 格式字符串 | 示例 |
|---|---|
| %I:%M %p | 11:59 PM |
| %H:%M:%S and %f microseconds | 23:59:59 and 999999 microseconds |
| %X | 23:59:59 |

有时你只想处理日期，有时你只想处理时间。通常你希望使用日期和时间来精确定位某个时刻。为此，请使用 datetime 模块的 datetime 类。该类支持 now() 方法，可以从计算机时钟获取当前日期和时间，如下所示：

```
import datetime as dt
right_now = dt.datetime.now()
print(right_now)
```

print() 函数在屏幕上显示的具体内容取决于你执行代码的时间。但 datetime 值的格式将如下所示：

2019-11-19 14:03:07.525975

这意味着 2019 年 11 月 19 日下午 2:03（外加 7.525975 秒）。

你也可以使用下面显示的任何参数定义一个 datetime。月、日和年是必需的。其余参数均为可选，如果省略，时间部分将设置为零。

```
datetime(year, month, day, hour, [minute, [second, [microsecond]]])
```

以下是使用 2019 年 12 月 31 日 11:59 PM 的示例：

```
import datetime as dt
new_years_eve = dt.datetime(2019, 12, 31, 23, 59)
print(new_years_eve)
```

该 print() 语句的输出（无格式）如下：

```
2019-12-31 23:59:00
```

表 1-9 显示了使用表 1-6 中所示指令格式化 datetime 的示例。

## 示例日期时间格式字符串

| 格式字符串 | 示例 |
| :--- | :--- |
| %A, %B %d at %I:%M%p | Tuesday, December 31 at 11:59PM |
| %m/%d/%y at %H:%M%p | 12/31/19 at 23:59 |
| %I:%M %p on %b %d | 11:59 PM on Dec 31 |
| %x | 12/31/19 |
| %c | Tue Dec 31 23:59:00 2019 |
| %m/%d/%y at %I:%M %p | 12/31/19 at 11:59 PM |
| %I:%M %p on %m/%d/%y | 1:59 PM on 12/31/2019 |

## 计算时间跨度

有时仅知道日期或时间还不够。有时你需要知道持续时间，即计算机世界中通常称为 _时间跨度_ 的东西。换句话说，不是日期，也不是钟点，而是以年、月、周、天、小时、分钟或其他单位表示的“多久”。对于时间跨度，Python datetime 模块包含 datetime.timedelta 类。

每当你减去两个日期、时间或日期时间来确定它们之间的持续时间时，都会自动创建一个 timedelta 对象。例如，假设你创建几个变量来存储日期，一个用于元旦，另一个用于阵亡将士纪念日。然后你创建一个名为 days_between 的第三个变量，并将其设置为用较晚的日期减去较早的日期得到的差值，如下所示：

```
import datetime as dt
new_years_day = dt.date(2019, 1, 1)
memorial_day = dt.date(2019, 5, 27)
days_between = memorial_day - new_years_day
```

那么 days_between 的数据类型到底是什么？如果打印其值，你会得到 146 days, 0:00:00。换句话说，这两个日期之间相差 146 天；0:00:00 是时间，但由于两个日期都未指定具体时刻，这些值全部设置为零。如果你使用 Python 的 type() 函数来确定 days_between 的数据类型，你会看到它是 datetime 类的一个 timedelta 对象，如下所示：

```
<146 days, 0:00:00>
<class 'datetime.timedelta'>
```

当你用一个日期减去另一个日期以获取它们之间的时间时，timedelta 会自动发生。你也可以使用以下语法定义任何 timedelta（持续时间）：

```
datetime.timedelta(days=, seconds=, microseconds=, milliseconds=, minutes=, hours=, weeks=)
```

如果你提供了参数，必须在 = 号后面包含一个数字。如果你省略了参数，其值将设置为零。

为了了解这如何工作，请尝试以下代码。导入 datetime 模块后，使用 date() 创建一个日期。然后使用 timedelta() 创建一个 timedelta。如果你将日期和 timedelta 相加，你会得到一个新日期——在此例中，是 1/1/2019 之后 146 天的日期。

```
import datetime as dt
new_years_day = dt.date(2019, 1, 1)
duration = dt.timedelta(days=146)
print(new_years_day + duration)
```

2019-05-27

当然，你也可以进行减法。例如，如果你从 5/27/2019 开始减去 146 天，你会得到 1/1/2019，如下所示：

```
import datetime as dt
memorial_day = dt.date(2019, 5, 27)
duration = dt.timedelta(days=146)
print(memorial_day - duration)
```

2019-01-01

它也适用于日期时间。如果你想要小于一天的持续时间，只需给两个时间相同的日期。例如，考虑以下代码及其减法结果：

```
import datetime as dt
start_time = dt.datetime(2019, 3, 31, 8, 0, 0)
finish_time = dt.datetime(2019, 3, 31, 14, 34, 45)
time_between = finish_time - start_time
print(time_between)
print(type(time_between))
```

```
6:34:45
<class 'datetime.timedelta'>
```

我们知道 6:34:45 是一个持续 6 小时 34 分钟 45 秒的时间时长，因为首先，它是从一个时刻减去另一个时刻的结果。此外，打印该数据类型的 type() 告诉我们它是一个 timedelta（持续时间），而不是钟点时间。

以下是另一个使用不同上下文的日期时间的示例，一个是当前日期时间，另一个是带有分钟精度的出生日期时间（1995 年 3 月 31 日上午 8:26）。要计算年龄，请用当前时间减去出生日期：

```
import datetime as dt
now = dt.datetime.now()
birthdatetime = dt.datetime(1995, 3, 31, 8, 26)
age = now - birthdatetime
print(age)
print(type(age))
8634 days, 7:55:07.739804
<class 'datetime.timedelta'>
```

结果表示为 8634 天、7 小时、52 分钟和 1.967031 秒（微小的秒数值源于 datetime.now 从计算机时钟获取日期和时间精确到微秒的事实）。

你的 timedelta 不总是需要微秒甚至秒。例如，假设你正在尝试确定某人的年龄。你可以先创建两个日期，一个名为 today 表示今天的日期，另一个名为 birthdate 包含出生日期。以下示例使用 2000 年 1 月 31 日的出生日期：

