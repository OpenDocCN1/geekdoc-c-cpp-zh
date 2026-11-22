

```
In [33]: for i, date in enumerate(data):
    ...:     if i % 2 == 0:
    ...:         data_dt[i] = parse(date)
```

```
In [34]: data_dt
Out[34]:
[datetime.datetime(2022, 10, 31, 0, 0),
 'bobcat',
 datetime.datetime(2022, 11, 1, 0, 0),
 'fox',
 datetime.datetime(2022, 11, 2, 0, 0),
 ['bobcat', 'opossum']]
```

在这个示例中，我们复制了初始数据列表（data_dt），然后使用内置的 enumerate() 函数遍历数据列表，以同时获取列表中的项目及其索引。如果索引是偶数，即对应日期的位置，我们就在 data_dt 列表中解析了该位置的日期。现在我们既有原始数据，又有日期为 datetime 对象的版本。

虽然 parse() 对常见的已知日期格式很有用，但它无法处理所有情况。对于边缘情况，你需要使用 datetime 模块的 strptime() 方法并传递适当的格式说明。例如，假设你的实验助理使用下划线分隔日期组件输入了一堆日期：

```
In [35]: date = '2022_10_31'
```

parse() 方法无法识别此格式，并会引发错误：ParserError: Unknown string format: 2022_10_31。要处理这种非标准格式，请使用 strptime() 并结合表 21-2 中的指令。请务必将下划线放在相同的相对位置：

```
In [36]: datetime.strptime(date, '%Y_%m_%d')
Out[36]: datetime.datetime(2022, 10, 31, 0, 0)
```

与 parse() 类似，你可以使用 strptime() 转换日期序列。下面是一个使用列表推导式而非 for 循环的示例：

```
In [37]: dates = ('8/11/84', '9/11/84', '10/11/84')
```

```
In [38]: dates_dt = [datetime.strptime(date, '%m/%d/%y') for date in dates]
```

```
In [39]: dates_dt
Out[39]:
[datetime.datetime(1984, 8, 11, 0, 0),
 datetime.datetime(1984, 9, 11, 0, 0),
 datetime.datetime(1984, 10, 11, 0, 0)]
```

有关 dateutil 包的更多信息，请访问 https://pypi.org/project/python-dateutil。

## 使用 datetime 对象绘图

由于长日期标签容易重叠，绘制日期可能会很混乱。此外，标准绘图默认设置在显示刻度时不会考虑适当的时间间隔。要查看使用 Matplotlib 的示例，请在控制台中输入以下内容：

```
In [40]: import datetime as dt
    import numpy as np
    ...: import matplotlib.pyplot as plt

In [41]: dates = [dt.date(2022, 1, 31),
    ...:     dt.date(2022, 2, 28),
    ...:     dt.date(2022, 3, 31),
    ...:     dt.date(2022, 4, 30)]

In [42]: obs = [5, 12, 25, 42]

In [43]: plt.plot(dates, obs);
```

这会产生图 21-1 中所示的无法读取的结果。

![](img/3b0a354c7b79ca72ad906e36596b24ff_665_0.png)

图 21-1：x 轴上的重叠日期标签

在绘图时处理日期，你必须通过导入 matplotlib.dates 模块来告知 Matplotlib 它正在处理 datetime 对象。这个专用模块基于 datetime 和第三方 dateutil 模块构建。在其高级绘图功能中，它可以帮助你使用定位器方法定义时间刻度，这些方法可以查找并理解你正在使用的日期类型，例如月份和年份。

让我们使用 matplotlib.dates 重新构建之前的图表。请记住，在输入代码行时使用 CTRL-ENTER 以防止过早执行。

```
In [48]: import matplotlib.dates as mdates

In [45]: months = mdates.MonthLocator()

In [46]: days = mdates.DayLocator()

In [47]: date_fmt = mdates.DateFormatter('%Y-%m')

In [48]: fig, ax = plt.subplots()
    ...: plt.plot(dates, obs)
    ...: ax.xaxis.set_major_locator(months)
    ...: ax.xaxis.set_major_formatter(date_fmt)
    ...: ax.xaxis.set_minor_locator(days)
```

这会产生图 21-2 中所示的结果。

![](img/3b0a354c7b79ca72ad906e36596b24ff_666_0.png)

图 21-2：格式正确的日期图表

日期标签现在可读了，如果你的视力足够好，还能数出每个月每一天的适当刻度数量。定位器函数也可用于其他单位，例如小时、分钟、秒和星期几。要了解更多信息，请访问模块文档 https://matplotlib.org/stable/api/dates_api.html。

## 创建无时区对象与带时区对象

Python datetime 对象根据是否包含时区信息可分为无时区对象或带时区对象。无时区对象不包含时区信息，无法相对于其他 datetime 对象定位自身。具有时区和夏令时（DST）等元数据知识的带时区对象表示一个特定且明确的时间点，可以相对于其他带时区对象进行定位。

要生成带时区对象，datetime 和 time 对象具有一个可选的时区属性 tzinfo，用于捕获关于协调世界时（UTC）偏移量、时区名称以及是否生效夏令时的信息。

UTC 是格林威治标准时间（GMT）的继任者，代表世界调节时钟和时间的主要时间标准。精度通常以毫秒为单位，但使用卫星信号时可以实现亚微秒精度。UTC 不随季节变化，也不受夏令时影响。通过使用 UTC 工作，你可以放心地共享工作，并消除对繁琐时区及类似校正的需求。

尽管 tzinfo 属性可以保存详细的特定国家时区信息，但 datetime 模块的 timezone 类只能表示与 UTC 具有固定偏移量的简单时区，例如 UTC 本身或北美的 EST 和 EDT 时区。

要访问更详细的时区信息，可以使用第三方 pytz 库（https://pypi.org/project/pytz/），该库由 pandas 封装。要创建带时区的时间戳，请导入 pytz 并将 pytz 库中的时区名称传递给 datetime 方法。可以使用 common_timezones 属性查找这些名称，下面显示了列表中最后 10 个项目：

```
In [49]: import pytz

In [50]: pytz.common_timezones[-10:]
Out[50]:
['Pacific/Wake',
 'Pacific/Wallis',
 'Pacific/Apia',
 'US/Alaska',
 'US/Central',
 'US/Eastern',
 'US/Hawaii',
 'US/Mountain',
 'US/Pacific',
 'UTC']
```

首先，让我们在 UTC 中创建一个带时区的时间戳：

```
In [51]: aware = datetime(2022, 11, 2, 21, 15, 19, 426910, pytz.UTC)

In [52]: aware
Out[52]: datetime.datetime(2022, 11, 2, 21, 15, 19, 426910, tzinfo=<UTC>)
```

请注意，带时区的时间戳具有时区元数据（tzinfo=<UTC>）。

要将现有的无时区时间戳转换为带时区的时间戳，请在 pytz 时区上调用 localize() 方法并将 datetime 对象传递给该方法，如下所示：

```
In [53]: unaware = datetime(2022, 11, 3, 0, 0, 0)

In [54]: aware = pytz.timezone('Europe/London').localize(unaware)

In [55]: aware
Out[55]: datetime.datetime(2022, 11, 3, 0, 0, tzinfo=<DstTzInfo 'Europe/London' GMT0:00:00 STD>)
```

要在一个时区与另一个时区之间转换，可以使用 astimezone() 方法：

```
In [56]: here = datetime(2022, 11, 3, 14, 51, 3,
     tzinfo=pytz.timezone('US/Central'))

In [57]: there = here.astimezone(pytz.timezone('Europe/London'))

In [58]: there
Out[58]: datetime.datetime(2022, 11, 3, 20, 42, 3, tzinfo=<DstTzInfo 'Europe/London' GMT0:00:00 STD>)
```

pytz 库在进行转换时会考虑你所在地区的特殊性，例如夏令时。

**注意** 由于许多 datetime 方法将无时区 datetime 对象视为本地时间，因此最好使用带时区的 datetime 来表示 UTC 时间。因此，创建表示当前 UTC 时间的对象的推荐方法是调用 datetime.now(timezone.utc)。

## 测试你的知识

1. 哪个日期采用了全球标准数字日期格式？
   a. 23-2-2021
   b. 2021-2-23
   c. 2.23.2021
   d. 23/2/21

2. 哪些方法将日期的字符串表示形式转换为 datetime 对象？
   a. strftime()
   b. str()
   c. strptime()
   d. parse()

3. 哪个指令生成格式 '03/30/2022 21:09'？
   a. "%m/%d/%y %H:%M"
   b. "%m/%d/%Y %I:%M"
   c. "%m/%d/%Y %H:%M"
   d. "%m/%d/%y %H:%M"

4. 全球时间标准是什么？
   a. pytz
   b. US/Eastern
   c. UTC
   d. GMT

（未完待续）

