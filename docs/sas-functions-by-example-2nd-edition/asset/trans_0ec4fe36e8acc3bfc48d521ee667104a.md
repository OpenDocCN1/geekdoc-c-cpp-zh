

day 是一个数值变量或常量，表示月份中的天数（一个从 1 到 31 的数字）。

year 是一个数值变量或常量，表示年份。

month、day 和 year 的值如果不构成有效日期，则会导致缺失值，并且错误消息会写入 SAS 日志。

### 示例

| 函数 | 返回值 |
| :--- | :--- |
| MDY(M,D,Y) | 16024 (15NOV2003 – 格式化值) |
| MDY (10,21,1980) | 7599 (21OCT1980 – 格式化值) |
| MDY (1,1,1950) | -3652 (01JAN1950 – 格式化值) |
| MDY (13,01,2003) | 数值缺失值 |

## 程序 4.1：从分别表示日期的天、月和年的变量中创建 SAS 日期值

```
***Primary function: MDY;

data funndate;
   input @1 Month 2.
         @7 Year 4.
         @13 Day 2. ;
Date = mdy(Month,Day,Year);
format Date mmddyy10.;
datalines;
05 2000 25
11 2001 02
;
title "Listing of FUNNYDATE";
proc print data=funndate noobs;
run;
```

### 说明

在此示例中，月、日和年的值不采用任何标准日期输入格式可用的形式。因此，将月、日和年值读入单独的变量，并使用 MDY 函数创建 SAS 日期。请参见以下列表：

| 月 | 年 | 日 | 日期 |
|---|---|---|---|
| 5 | 2000 | 25 | 05/25/2000 |
| 11 | 2001 | 2 | 11/02/2001 |

## 程序 4.2：读取日期的程序，如果日期中的日缺失，则将月份中的天数设置为 15

```
***Primary function: MDY;
***Other functions: SCAN, INPUT, MISSING;
data missing;
   input @1 Dummy $10.;
   Day = scan(Dummy,2,'/');
   if not missing(Day) then Date = input(Dummy,mmddyy10.);
   else Date = mdy(input(scan(Dummy,1,'/'),2.),
                   15,
                   input(scan(Dummy,3,'/'),4.));
   format Date date9.;
datalines;
10/21/1946
1/ /2000
01/ /2002
;
title "Listing of MISSING";
proc print data=missing noobs;
run;
```

### 说明

该程序读取日期，当月份中的天数缺失时，使用该月的 15 日。如果日期已作为字符串存储在 SAS 数据集中，则此方法效果良好。

首先将整个日期作为字符串读入变量 DUMMY。接下来，执行 SCAN 函数，以斜杠字符 (/) 作为“单词”分隔符。第二个单词是月份。如果该值不缺失，则使用 INPUT 函数将字符串转换为 SAS 日期。

如果 DAY 缺失，则使用 MDY 函数创建 SAS 日期，其中值 15 表示月份中的天数。列表如下：

| Dummy | 天 | 日期 |
|---|---|---|
| 10/21/1946 | 21 | 21OCT1946 |
| 1/ /2000 | | 15JAN2000 |
| 01/ /2002 | | 15JAN2002 |

## 函数：DHMS

### 用途

从 SAS 日期值和小时、分钟、秒的值创建 SAS 日期时间值。

### 语法

`DHMS (date, hour, minute, second)`

`date` 是 SAS 日期值，可以是变量或日期常量。

`hour` 是一天中的小时数值。如果 hour 大于 24，函数将返回相应的日期时间值。

`minute` 是分钟数值。

`second` 是秒数值。

无效的日期值会导致缺失值，并且错误消息会写入 SAS 日志。

### 示例

对于这些示例，DATE = '02JAN1960'D，H = 23，M = 15，S = 30。

| 函数 | 返回值 |
|---|---|
| DHMS (DATE,H,M,S) | 170130 (02JAN60:23:15:30 - 格式化) |
| DHMS ('04JUN2003'd,25,12,12) | 1370394732 (05JUN03:01:12:12 - 格式化) |
| DHMS ('01JAN1960'd,0,70,0) | 4200 (01JAN60:01:10:00 - 格式化) |

请参见程序 4.3。

## 函数：HMS

### 用途

从小时、分钟和秒创建 SAS 时间值。

### 语法

`HMS (hour, minute, second)`

`hour` 是对应小时数的值。

`minute` 是对应分钟数的值。

`second` 是对应秒数的值。

### 示例

对于这些示例，`H = 1`，`M = 30`，`S = 15`。

| 函数 | 返回值 |
|---|---|
| HMS (H, M, S) | 5415 (1:30:15 – 格式化值) |
| HMS (0, 0, 23) | 23 (0:00:23 – 格式化值) |

请参见程序 4.3。

## 函数：DATE 和 TODAY（等效函数）

### 用途

返回当前日期。

### 语法

`DATE ()` 或 `TODAY ()`

请注意，尽管这些函数不接受任何参数，但仍需要括号。

(TODAY 函数对 MEAN 函数说了什么？“别给我任何参数！”)

### 示例

注意：此函数于 2003 年 6 月 4 日运行。

| 函数 | 返回值 |
|---|---|
| DATE() | 15860 (04JUN2003 – 格式化) |
| TODAY() | 15860 (04JUN2003 – 格式化) |

请参见程序 4.3。

## 函数：DATETIME

### 用途

返回当前日期和时间的日期时间值。

### 语法

`DATETIME ()`

### 示例

注意：此函数于 2004 年 6 月 4 日晚上 8:10 运行。

| 函数 | 返回值 |
|---|---|
| DATETIME () | 1370376600 (04JUN03:20:10:00 – 格式化) |

请参见程序 4.3。

## 函数：TIME

### 用途

返回运行程序时的一天中的时间。

### 语法

`TIME ()`

### 示例

注意：此函数于晚上 8:10 运行。

| 函数 | 返回值 |
|---|---|
| TIME () | 72600 (20:10:00 – 格式化) |

## 程序 4.3：确定日期、日期时间值和一天中的时间

```
**Primary functions: DHMS, HMS, TODAY, DATETIME, TIME, YRDIF
**Other functions: INTF;

data test;
   Date = today();
   DT = datetime();
   Time = time();
   DT2 = dhms(Date,8,15,30);
   Time2 = hms(6,15,30);
   DOB = '01jan1960'd;
   Age = int(yrdif(DOB, Date,'actual'));
   format Date DOB date9. DT DT2 datetime. Time Time2 time.;
run;

title "Listing of Data Set TEST";
proc print data=test noobs;
run;
```

### 说明

该程序在 2009 年 11 月 10 日上午运行，因此日期、日期时间和时间值对应该日期和时间。

变量 DT2 是从当前日期和指定的小时、分钟、秒值创建的 SAS 日期时间值。TIME2 是从三个小时、分钟、秒值创建的 SAS 时间值。

最后，使用 YRDIF 函数计算了年龄。（有关 YRDIF 函数的详细信息和重要说明，请参见本章后面。）使用 INT 函数计算截至上次生日的年龄（它会丢弃小数点右侧的所有数字）。请参见以下列表：

数据集 TEST 的列表

| 日期 | DT | 时间 | DT2 |
|---|---|---|---|
| 10JUL2009 | 10JUL09:09:09:06 | 9:09:06 | 10JUL09:08:15:30 |

| 时间2 | DOB | 年龄 |
|---|---|---|
| 8:15:30 | 01JAN1960 | 49 |

## 创建数据集以演示其他日期函数

运行程序 4.4 创建名为 DATES 的 SAS 数据集。该数据集的列表如下。

## 程序 4.4：创建 DATES 数据集的程序

```
data dates;
    informat Date1 Date2 date9.;
    input Date1 Date2;
    format Date1 Date2 date9.;
    datalines;
    01JAN1960 15JAN1960
    02MAR1961 18FEB1962
    25DEC2000 03JAN2001
    01FEB2002 31MAR2002
    ;
    title "Listing of Data Set DATES";
    proc print data=dates noobs;
    run;
```

### 说明

虽然这不是一个函数示例程序，但应解释一个特性：由于 INPUT 语句读取列表输入（即数据值之间有一个或多个空格），并且需要提供输入格式以便将值读取为 SAS 日期值，因此 INFORMAT 语句位于 INPUT 语句之前，指示两个变量 DATE1 和 DATE2 应使用 DATE9. 输入格式读取。

数据集 DATES 的列表

| Date1 | Date2 |
|---|---|
| 01JAN1960 | 15JAN1960 |
| 02MAR1961 | 18FEB1962 |
| 25DEC2000 | 03JAN2001 |
| 01FEB2002 | 31MAR2002 |

## 从 SAS 日期中提取年、月、日等的函数

此组函数接受 SAS 日期值并返回日期的各个部分，例如年份、月份或星期几。由于这些函数在单个程序中演示，因此我们提供语法和示例。

### 函数：YEAR

### 用途

从 SAS 日期中提取年份。

### 语法

`YEAR(date)`

date 是 SAS 日期值。

### 示例

| 函数 | 返回值 |
|---|---|
| YEAR('16AUG2002'd) | 2002 |
| YEAR('16AUG02'd) | 2002 |

请参见程序 4.5。

