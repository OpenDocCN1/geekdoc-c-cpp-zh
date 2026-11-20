

如果字符串格式不正确，parse 方法会抛出 DateTimeParseException。每当使用 parse 方法时，都应将其放在 try 块中并捕获此异常，如本示例所示：

```
LocalDateTime dt;
try {
  dt = LocalDateTime.parse("2014-12-15T03:45PM");
} catch (DateTimeParseException ex) {
  System.out.println(ex.toString());
}
```

parse 方法特别适用于将用户输入转换为日期-时间对象。例如，您可以将其与 Scanner 类一起用于从控制台读取日期，也可以在 Swing 应用程序中使用 parse 从文本框读取日期。这样做时，应提示用户预期的日期格式，并捕获 DateTimeParseException，以防用户以错误格式输入日期。

## 使用 of 方法创建日期-时间对象

创建日期-时间对象的第三种方法是使用静态 of 方法，从其组成部分创建日期-时间对象。例如，您可以提供表示年、月、日的整数来创建 LocalDate 对象，如下所示：

```
LocalDate date = LocalDate.of(2014, 12, 15);
```

每个日期-时间类都有一个或多个 of 方法的变体，如表 5-2 所示。

| 类 | 方法 |
| :--- | :--- |
| LocalTime | of(int hour, int minute) |
| | of(int hour, int minute, int second) |
| | of(int hour, int minute, int second, int nanoOfSecond) |
| LocalDate | of(int year, int month, int dayOfMonth) |
| | of(int year, Month month, int dayOfMonth) |
| LocalDateTime | of(int year, int month, int dayOfMonth, int hour, int minute) |
| | of(int year, int month, int dayOfMonth, int hour, int minute, int second) |
| | of(int year, int month, int dayOfMonth, int hour, int minute, int second, int nanoOfSecond) |
| | of(int year, Month month, int dayOfMonth, int hour, int minute) |
| | of(int year, Month month, int dayOfMonth, int hour, int minute, int second) |
| | of(int year, Month month, int dayOfMonth, int hour, int minute, int second, int nanoOfSecond) |
| | of(LocalDate date, LocalTime time) |
| OffsetTime | of(int hour, int minute, int second, int nanoOfSecond, ZoneOffset offset) |
| | of(LocalTime time, ZoneOffset offset) |
| OffsetDateTime | of(int year, int month, int dayOfMonth, int hour, int minute, int second, int nanoOfSecond, ZoneOffset offset) |
| | of(LocalDate date, LocalTime time, ZoneOffset offset) |
| | of(LocalDateTime dateTime, ZoneOffset offset) |
| MonthDay | of(int month, int dayOfMonth) |
| | of(Month month, int dayOfMonth) |
| YearMonth | of(int year, int month) |
| Year | of(int year, Month month) |
| | of(int year) |

请注意，表 5-2 中的几个方法使用了其他类型 Month、ZoneOffset 和 ZoneId。这些类型将在以下各节中介绍。

## 使用 Month 枚举

表 5-2 中列出的几个方法允许您将月份指定为 Month 对象。Month 是一个枚举，表示一年中的十二个月，如下所示：

```
Month.JANUARY Month.MAY Month.SEPTEMBER
Month.FEBRUARY Month.JUNE Month.OCTOBER
Month.MARCH Month.JULY Month.NOVEMBER
Month.APRIL Month.AUGUST Month.DECEMBER
```

因此，您可以这样创建日期：

```
LocalDate date = LocalDate.of(2014, Month.DECEMBER, 15);
```

有趣的是，Month 枚举具有一些您可能偶尔会发现有用的有趣方法。例如，您可以这样打印 12 月的天数：

```
System.out.println("December hath " + Month.DECEMBER.length(false) + " days.");
```

length 方法中的 boolean 参数指示计算是否应针对闰年进行。有关 Month 枚举的其他有用方法，请参阅在线文档。

## 使用 ZonedDateTime 类

要创建 ZonedDateTime，必须首先使用 ZoneId 类创建时区对象。要创建时区，您必须知道要创建的时区的标准名称。不幸的是，有超过 500 个不同的区域 ID，并且它们会定期更改。因此在此列出它们不切实际，但您可以使用这段方便的代码轻松列出所有区域 ID：

```
for (String id : ZoneId.getAvailableZoneIds())
System.out.println(id);
```

此 for 循环将每个 ZoneId 的名称写入控制台。

一旦知道要使用的 ZoneId 的名称，您可以使用 ZoneId.of 创建它，然后使用它来创建 ZonedDateTime，如本示例所示：

```
ZoneId z = ZoneId.of("America/Los_Angeles");
ZonedDateTime zdate;
zdate = ZonedDateTime.of(2014, 12, 15, 0, 0, 0, 0, z);
```

或者，如果您愿意，可以在创建 ZonedDateTime 时直接创建 ZoneId：

```
zdate = ZonedDateTime.of(2014, 12, 15, 0, 0, 0,
ZoneId.of("America/Los_Angeles"));
```

## 使用 ZoneOffset 类

OffsetTime 和 OffsetDateTime 类的 of 方法使用一个名为 ZoneOffset 的其他类来指示与 UTC 的偏移量。您可以使用 ZoneOffset 类的以下任一方法创建 ZoneOffset：

```
of(String offsetId)
ofHours(int hours)
ofHoursMinutes(int hours, int minutes)
ofHoursMinutesSeconds(int hours, int minutes, int seconds)
ofTotalSeconds(int totalSeconds)
```

例如，您可以这样创建一个 -8 小时的 ZoneOffset：

```
ZoneOffset z = ZoneOffset.ofHours(-8);
```

或者，您可以将偏移量指定为字符串，如本示例所示：

```
ZoneOffset z = ZoneOffset.of("-08:00");
```

请注意，使用字符串偏移量时，必须为小时、分钟和（可选）秒提供两位数字。

有了 ZoneOffset 对象后，您可以使用它来创建 OffsetTime，如本示例所示：

```
OffsetTime time = OffsetTime.of(10, 30, 0, 0, z);
```

或者，如果您愿意，可以直接在 OffsetTime 的 of 方法调用中创建 ZoneOffset：

```
OffsetTime time = OffsetTime.of(10, 30, 0, 0,
ZoneOffset.ofHours(-8));
```

## 深入了解 LocalDate 类

基本的 java.time 类足够相似，一旦学会使用其中一个，您就会发现学习其余类也很容易。因此，在本章的其余部分，我将只关注一个类：LocalDate 类。该类表示一个日期（年、月、日），不带关联时间。在本节及以下各节中，您将学习如何使用该类的许多方法来提取日期信息、比较两个日期以及对日期进行计算。

表 5-3 显示了 LocalDate 类最常用的方法。为方便起见，此表包括用于创建 LocalDate 对象的方法，尽管这些方法在本章前面已经介绍过。

| 方法 | 说明 |
| :--- | :--- |
| 创建 LocalDate 对象的方法 | |
| LocalDate now() | 创建表示当前日期的 LocalDate 对象。 |
| LocalDate of(int year, int month, int dayOfMonth) | 使用给定的年、月、日创建 LocalDate 对象。 |
| LocalDate of(int year, Month month, int dayOfMonth) | 使用给定的年、月、日创建 LocalDate 对象。 |
| LocalDate parse(String text) | 通过解析文本字符串创建 LocalDate 对象。 |
| 提取日期信息的方法 | |
| int getYear() | 返回年份。 |
| Month getMonth() | 返回作为 Month 对象的月份。 |
| int getMonthValue() | 返回 1 到 12 之间的 int 类型月份。 |
| int getDayOfMonth() | 返回月份中的日期。 |
| DayOfWeek getDayOfWeek() | 返回作为 DayOfWeek 对象的星期几。 |
| int getDayOfYear() | 返回年份中的天数。 |
| int lengthOfMonth() | 返回本月的天数。 |
| int lengthOfYear() | 返回本年的天数。 |
| 比较日期的方法 | |
| boolean isAfter(LocalDate other) | 如果 other 在此日期之后，则返回 true。 |
| boolean isBefore(LocalDate other) | 如果 other 在此日期之后，则返回 true。 |
| boolean isEqual(LocalDate other) | 如果此日期和 other 表示相同的日期，则返回 true。 |

