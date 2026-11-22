

date-time 数据类型。这意味着将日期文本转换为时间戳，可以让你从时间戳中提取小时、分钟或秒，如下所示：

```
SQL> SELECT EXTRACT(HOUR FROM TO_TIMESTAMP('15-APR-2013')) AS hour
  2  FROM dual;
```

这将返回

| HOUR |
|------|
| 0 |

虽然单独提取时间元素通常没什么用，但上述示例让我能说明，任何 DATE 数据类型的时间元素都等于零，即 00:00:00 小时、分钟和秒。此外，Oracle 中的 date 数据类型是设置为每天第一秒的时间戳。

EXTRACT 函数还允许你在 WHERE 谓词中查找天、月或年的范围，如

```
SQL> SELECT SUM(transaction_amount)
  2  FROM transaction
  3  WHERE EXTRACT(MONTH FROM transaction_date) IN (1, 2, 3);
```

IN 运算符通常被称为查找运算符，因为它检查一个事物是否匹配集合中的一个事物。多或少，查找函数将单个值或变量与一组值进行比较。

将 EXTRACT 函数和 CASE 语句结合使用，可以让你像透视表一样转换数据。附录 B 中的“数据类型转换”和“Oracle 日期数学”部分展示了如何在 SQL 语句中进行此类转换的示例。

## FROM_TZ 函数

FROM_TZ 函数将时间戳值和时区转换为带时区的时间戳值。以下演示了 FROM_TZ 函数：

```
SQL> SELECT FROM_TZ(
  2       TIMESTAMP '2012-04-15 08:00:00', '8:00') AS "Date-Time"
  3  FROM dual;
```

它返回

| Date-Time |
|-----------|
| 15-APR-12 08.00.00.000000000 AM +08:00 |

## LAST_DAY 函数

LAST_DAY 函数允许你查找当前月份的最后一天。当你将其与日期数学技巧结合以获取月份的第一天时，它很有用。以下是 LAST_DAY 函数的示例：

```
SQL> SELECT SYSDATE AS today
  2  , LAST_DAY(SYSDATE) AS last_day
  3  FROM dual;
```

它返回

| TODAY | LAST_DAY |
|---|---|
| 17-APR-13 | 30-APR-13 |

将 1 加到 LAST_DAY 函数的返回值上，可得到下个月的第一天，如

```
SQL> SELECT SYSDATE AS today
  2  , LAST_DAY(SYSDATE) + 1 AS first_day
  3  FROM dual;
```

它返回

| TODAY | FIRST_DAY |
|---|---|
| 17-APR-13 | 01-MAY-13 |

## LOCALTIMESTAMP 函数

LOCALTIMESTAMP 函数允许你查看本地时间，而不是服务器时间。在本地服务器上测试此函数之前，你应该更改会话。你可以使用以下命令：

```
SQL> ALTER SESSION SET TIME_ZONE = '-8:00';
```

现在运行以下查询，它将显示两个日期之间八小时的差异：

```
SQL> COLUMN current_timestamp FORMAT A36
SQL> COLUMN localtimestamp FORMAT A30
SQL> SELECT CURRENT_TIMESTAMP
  2  , LOCALTIMESTAMP
  3  FROM dual;
```

它显示以下结果：

| CURRENT_TIMESTAMP | LOCALTIMESTAMP |
|---|---|
| 17-APR-13 08.02.53.883000 PM -08:00 | 17-APR-13 08.02.53.883000 PM |

## MONTHS_BETWEEN 函数

MONTHS_BETWEEN 函数计算两个日期之间的月份数及其小数等效值。它的工作原理如下：

```
SQL> SELECT MONTHS_BETWEEN(
  2  TO_DATE('07-04-2012','MM-DD-YYYY')
  3 , TO_DATE('01-01-2012', 'MM-DD-YYYY') AS Interval
  4 FROM dual;
```

它生成以下结果：

| INTERVAL |
|----------|
| 6.09677419 |

## NEW_TIME 函数

NEW_TIME 函数允许你使用表 C-1 中的任何参数设置新的日期和时间。NEW_TIME 函数采用三个参数：新日期、要显示的时区以及与提供的日期一起使用的时区。

你必须将 NLS_DATE_FORMAT 参数设置为显示 24 小时时间。返回类型始终是 DATE，无论提供的日期的数据类型如何。

以下将日期更改为 11 点 11 分 11 秒，并为太平洋时区的时间值显示大西洋时区的时间：

```
SQL> SELECT TO_CHAR (
  2 NEW_TIME(
  3 TO_DATE('15-APR-13 11:11:11', 'DD-MON-YYYY HH24:MI:SS')
  4 , 'AST', 'PST')
  5 , 'DD-MON-YYYY HH24:MI:SS') AS NEWDATE
  6 FROM dual;
```

它显示

| NEWDATE |
|----------|
| 15-APR-13 |

| 标准时间 | 夏令时 | 时区 |
|---|---|---|
| AST | ADT | 大西洋 |
| BST | BDT | 白令 |
| CST | CDT | 中部 |
| EST | EDT | 东部 |
| GMT | | 格林威治标准时间 |
| HST | HDT | 阿拉斯加-夏威夷 |
| MST | MDT | 山区 |
| NST | | 纽芬兰 |
| PST | PDT | 太平洋 |
| YST | YDT | 育空 |

表 C-1. 时区关键字

## ROUND 函数

ROUND 函数有两个角色。一个用于日期，另一个用于数字。它们需要不同的机制，因此在这里介绍这两个角色似乎很合适。数字角色的说明和示例也出现在本附录的“数字函数”部分中。

### ROUND(date) 函数

ROUND 函数允许你从日期时间数据类型中修剪时间、天、月和年。让我们来看看从日期时间数据类型 SYSDATE（它始终返回系统时钟值）中修剪时间：

```
SQL> SELECT TO_CHAR (
   2      SYSDATE, 'DD-MON-YYYY HH24:MI:SS') AS actual
   3    , TO_CHAR (
   4      ROUND(SYSDATE, 'DAY'),
   5      'DD-MON-YYYY HH24:MI:SS') AS trimmed
   6  FROM dual;
```

它返回

| ACTUAL | TRIMMED |
|--------|---------|
| 17-APR-2013 21:15:26 | 21-APR-2013 00:00:00 |

如你所见，修剪对时间有效，但会产生不正确的日期。不幸的是，Oracle Database 11g 和 12c 中的结果相同。

### ROUND(number) 函数

ROUND 函数还允许你将数字四舍五入为整数或小数等效值。以下将 2.5 四舍五入为整数：

```
SQL> SELECT ROUND(2.5, 0) FROM dual;
```

你应该注意，ROUND 函数在 2.5 时进位，在小于 2.5 的任何值时舍位。ROUND 函数在准备报表时很重要，尤其是财务报表。在使用 Oracle 的数学库时它非常有用，因为有些函数会返回不正确的值，例如 POWER 函数（请参见本附录后面的说明）。

## SYSDATE 函数

SYSDATE 函数以百分之一秒的精度返回当前日期时间值。显示结果的最简单方法是使用 TO_CHAR (date) 函数，如

```
SQL> SELECT TO_CHAR(SYSDATE, 'DD-MON-YYYY HH24:MI:SS') date_time
   2  FROM dual;
```

它返回当前格式化的日期时间值：

| DATE_TIME |
|-----------|
| 18-APR-2013 00:13:32 |

## SYSTIMESTAMP 函数

SYSTIMESTAMP 函数返回系统的当前时间戳。与其他示例一样，TO_CHAR(date) 函数提供格式化以查看时间：

```
SQL> SELECT TO_CHAR (
       SYSTIMESTAMP
       ,'DD-MON-YYYY HH24:MI:SS') AS CURRENT_TIME
   2  FROM dual;
```

它返回

| CURRENT_TIME |
|----------------------|
| 18-APR-2013 00:13:32 |

## TO_CHAR(date) 函数

TO_CHAR 函数的功能不仅限于日期转换，这就是为什么它也在本附录前面的“数据类型转换”部分中介绍的原因。虽然重写 TO_CHAR 函数部分似乎没有必要，但将内容放在两个位置以便快速参考，并提供日期和时间特定的格式模板，似乎是明智的。

TO_CHAR 采用两个参数，或调用参数：日期或日期时间，以及格式模板。日期的格式模板如下：

| DD | 两位数字的天 |
|---|---|
| MM | 两位数字的月 |
| MON | 三个字符的月，基于 NLS_LANG 值 |
| YY | 两位数字的年 |
| YYYY | 四位数字的绝对年 |
| RR | 两位数字的相对年 |
| HH | 两位数字的小时，值为 1 到 12 |
| HH24 | 两位数字的小时，值为 0 到 23 |
| MI | 两位数字的分钟，值为 0 到 59 |
| SS | 两位数字的秒，值为 0 到 59 |

以下演示将 DATE 转换为 CHAR：

```
SQL> DECLARE
  2    today DATE := SYSDATE;
  3  BEGIN
  4    dbms_output.put_line (TO_CHAR(today,'Mon DD, YYYY'));
  5  END;
  6  /
```

虽然你的日期将反映当前系统日期，但这打印的是撰写本文的那一天：

2007 年 9 月 27 日

