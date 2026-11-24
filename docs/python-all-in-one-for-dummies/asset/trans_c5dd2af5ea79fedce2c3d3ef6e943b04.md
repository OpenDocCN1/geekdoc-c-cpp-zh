

(1995年3月31日 上午8:26). 要计算年龄，请用当前时间减去出生日期，即 now：

```
import datetime as dt
now = dt.datetime.now()
birthdate = dt.datetime(1995, 3, 31, 8, 26)
age = now - birthdate
print(age)
print(type(age))
```

结果会因运行代码的具体时间而异。但格式如下：

```
10362 days, 21:47:04.355252
<class 'datetime.timedelta'>
```

微秒级的秒数之所以出现，是因为 `datetime.now` 会从计算机时钟获取日期和时间，精确到微秒。

你并不总是需要在 `timedelta` 对象中使用微秒甚至秒。例如，假设你想确定某人的年龄。你可以先创建两个日期，一个名为 `today` 表示当天的日期，另一个名为 `birthdate` 包含出生日期。以下示例使用的出生日期是2000年12月31日：

```
import datetime as dt
today = dt.date.today()
birthday = dt.date(2000, 12, 31)
delta_age = (today - birthday)
print(delta_age)
```

在该示例中，我们使用 `today=dt.date.today()` 将名为 `today` 的变量设置为当前日期。这与之前使用的 `datetime.now` 类似，但仅包含当天的日期，不包含时间。最后两行代码创建一个名为 `delta_age` 的变量并打印变量中的内容。如果你运行此代码，将看到类似以下的输出（但不会完全相同，因为你的 `today` 日期将是运行应用时的当天日期）：

```
8261 days, 0:00:00
```

假设你真正想要的是以年为单位的年龄。你可以通过在 `timedelta` 后面加上 `.days` 将 `timedelta` 转换为天数。你可以将其放入另一个名为 `days_old` 的变量中。打印 `days_old` 及其类型会显示 `days_old` 是一个 int，即普通整数，可用于数学运算。例如，在以下代码中，`days_old` 变量接收的值是 `delta_age.days`，即上一行中 `delta_age` 转换为天数后的值：

```
delta_age = (today - birthday)
days_old = delta_age.days
print(days_old, type(days_old))
8261 <class 'int'>
```

要获取年数，请将天数除以365。如果只想要整数形式的年数，请使用地板除运算符（//）而不是常规除法（/）。（地板除会从商中删除小数部分，因此你得到一个整数。）如果需要，可以将该计算结果放入另一个变量中。例如，在以下代码中，`years_old` 变量包含通过将 `days_old` 除以365计算得出的值：

```
years_old = days_old // 365
print(years_old)
```

如果还想要月数，可以通过将天数除以365后取余数来粗略估算剩余天数。然后将该值除以30取整（因为平均每个月约有30天），即可得到月数的近似值。除法时使用 % 而不是 /，只获取除法后的余数。图1-18显示了Jupyter笔记本中事件的顺序，并附有注释说明正在发生的事情。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_120_0.png)

生成式AI也可以为你编写复杂的日期/时间代码。例如，你可以要求VS Code中的Copilot、ChatGPT或其他服务编写Python代码来计算两个日期之间的时间，或编写Python代码以美国格式显示当前日期和时间。

图1-18：从Timedelta对象计算年龄（年和月）。

```
import datetime as dt
# Today's date according to your computer
today = dt.date.today()
# Any birthday expressed as year, month, day
birthday = dt.date(2006, 1, 31)
# Duration between the dates as a timedelta
delta_age = today - birthday
# Duration between dates as a number (of days)
days_old = delta_age.days
# Floor divide days by 365 to get the number of years
years = days_old // 365
# Days left over is remainder of days_old divided by 365.
# Floor divide that remainder by 30 for approximate months.
months = days_old % 365 // 30
# Print in a format for your liking
print(f"You are {years} years and {months} months old.")
```

你是18岁零9个月大。

## 考虑时区

如你所知，你所在街区是中午时，并不意味着各处都是中午。图1-19显示了所有时区的地图。如果你想更仔细地查看，只需在网上搜索时区地图即可。在任何给定时刻，日期和时间取决于你在地球上的位置。有一种通用时间，称为协调世界时（UTC）。你可能听说过格林尼治标准时间（GMT）或军方使用的祖鲁时间，其理念相同。所有这些时间都指地球本初子午线（即0度经度）的时间，正好位于图1-19时区地图的中央。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_121_0.png)

图1-19：时区。

如今，大多数人依赖tz数据库（有时称为Olson数据库）作为时区信息的主要来源。它列出了所有当前时区和地点。如果你有兴趣了解所有细节，可以在网上搜索Olson数据库或tz数据库。时区名称太多，无法在此一一列出，但表1-10显示了美国时区的一些示例。左列是数据库中的正式名称。第二列显示更常见的名称。最后两列显示标准时间和夏令时相对于UTC的偏移量。

那么，为什么要告诉你所有这些呢？因为Python允许你使用两种不同类型的日期时间：

- Naive datetime：任何不包含与特定时区相关信息的日期时间
- Aware datetime：包含时区信息的日期时间

## 表1-10 Olson数据库中的示例时区

| 时区 | 常用名称 | UTC偏移量 | UTC夏令时偏移量 |
|---|---|---|---|
| Etc/UTC | UTC | +00:00 | +00:00 |
| Etc/UTC | Universal | +00:00 | +00:00 |
| America/Anchorage | US/Alaska | -09:00 | -08:00 |
| America/Adak | US/Aleutian | -10:00 | -09:00 |
| America/Phoenix | US/Arizona | -07:00 | -07:00 |
| America/Chicago | US/Central | -06:00 | -05:00 |
| America/New_York | US/Eastern | -05:00 | -04:00 |
| America/Indiana/Indianapolis | US/East-Indiana | -05:00 | -04:00 |
| America/Honolulu | US/Hawaii | -10:00 | -10:00 |
| America/Indiana/Knox | US/Indiana-Starke | -06:00 | -05:00 |
| America/Detroit | US/Michigan | -05:00 | -04:00 |
| America/Denver | US/Mountain | -07:00 | -06:00 |
| America/Los_Angeles | US/Pacific | -08:00 | -07:00 |
| Pacific/Pago_Pago | US/Samoa | -11:00 | -11:00 |

你使用date()定义的timedelta对象和日期始终是naive的。你以time()或datetime()对象创建的任何时间或日期时间默认也将是naive的。但对于这两者，如果有用，你可以选择包含时区信息，例如在向多个时区的受众展示活动日期时。

## 使用时区

当你从计算机系统时钟获取时间时，它是你所在时区的时间，但你没有指示该时区是什么。但是，你可以通过将你所在位置的now()与UTC时间的utcnow()进行比较，然后减去差值，来了解你的时间与UTC时间的差异，如图1-20所示。

当我们运行该代码时，当前时间为下午1:02，UTC时间为下午6:02。差值为5:00:00，即五小时（无分钟或秒）。我们的时间较早，因此我们的时区实际上是UTC-5小时。

```
# Get the datetime module and give it an alias
import datetime as dt

# Get the time from computer clock
here_now = dt.datetime.now()

# Get the UTC datetime right now
utc_now = dt.datetime.utcnow()

# Subtract to see difference
time_difference = (utc_now - here_now)

# Show results
print("Here now : " + (here_now.isoformat(" ")))
print("UTC time : " + (utc_now.isoformat(" ")))
print("Difference: " + str(time_difference))
```

Here now : 01:02 PM
UTC time : 06:02 PM
Difference: 5:00:00

图1-20：确定你的时间与UTC时间之间的差异。

请注意，如果你用较早的时间减去较晚的时间，会得到负数，这可能具有误导性，如下所示：

```
time_difference = (here_now - utc_now)
Difference: -1 day, 19:00:00
```

这实际上仍然是五个小时，因为如果你从24小时（一天）中减去1天零19小时，仍然会得到-5小时。这很棘手。但请记住，时区地图的右侧是东方，太阳在每个时区的东方升起。因此，当你所在时区的太阳升起时，右侧时区的太阳已经升起，而左侧时区的太阳尚未升起。

如果你想直接使用时区名称，则需要从Python的dateutil包中导入一些日期实用程序。具体来说，你需要从dateutil的tz类中导入gettz（get timezone的缩写）。因此，在代码中，在导入datetime的那一行之后，使用from dateutil.tz import gettz，如下所示：

```
# import datetime and dateutil tz
import datetime as dt
from dateutil.tz import gettz
```

之后，你可以使用gettz('name')获取任何时区的时区信息。将name替换为Olson数据库中的时区名称：例如，America/New_York代表美国东部时间，或Etc/UTC代表UTC时间。

图1-21显示了一个示例，其中我们使用datetime.now()获取五个不同时区（UTC和四个美国时区）的当前日期和时间。

