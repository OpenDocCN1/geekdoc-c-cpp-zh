

| 函数 | 示例代码 | 结果 |
| :--- | :--- | :--- |
| DAY | day=day(date); | 月份中的天数 (1-31) |
| QTR | quarter=qtr(date); | 季度 (1-4) |
| WEEKDAY | wkday=weekday(date); | 星期中的天数 (1-7) |
| MONTH | month=month(date); | 月份 (1-12) |
| YEAR | yr=year(date); | 年份 (4 位数字) |
| INTCK | x=intck('day',d1,d2);<br>x=intck('week',d1,d2);<br>x=intck('month',d1,d2);<br>x=intck('qtr',d1,d2);<br>x=intck('year',d1,d2); | D1 到 D2 的天数<br>D1 到 D2 的周数<br>D1 到 D2 的月数<br>D1 到 D2 的季度数<br>D1 到 D2 的年数 |
| INTNX | x=intnx('interval',<br>start-from,increment); | 日期、时间或日期时间值 |
| DATDIF | x=datdif(date1,date2,'ACT/ACT'); | date1 和 date2 之间的天数 |
| YRDIF | x=yrdif(date1,date2,'ACT/ACT'); | date1 和 date2 之间的年数 |

## YEAR、QTR、MONTH 和 DAY 函数

### YEAR、QTR、MONTH 和 DAY 函数概述

每个 SAS 日期值都可以查询其年份、季度、月份和日期的值。您可以使用 YEAR、QTR、MONTH 和 DAY 函数提取这些值。它们的工作方式相同。

```
Syntax, YEAR, QTR, MONTH, and DAY functions:
YEAR(date)
QTR(date)
MONTH(date)
DAY(date)
```

date 是 SAS 值，可以指定为变量或 SAS 日期常量。

YEAR 函数返回一个四位数字值，表示年份（例如，2018）。QTR 函数从 SAS 日期值返回 1、2、3 或 4，以指示日期值所属的年份季度。MONTH 函数返回 1 到 12 之间的数字值，表示年份中的月份。值 1 表示一月，2 表示二月，依此类推。DAY 函数返回 1 到 31 之间的数字值，表示月份中的天数。

### 表 14.6 选定的日期函数及其用途

| 函数 | 描述 | 形式 | 示例值 |
| :--- | :--- | :--- | :--- |
| YEAR | 从 SAS 日期值中提取年份值。 | YEAR(date) | 2018 |
| QTR | 从 SAS 日期值中提取季度值 | QTR(date) | 1 |
| MONTH | 从 SAS 日期值中提取月份值。 | MONTH(date) | 12 |
| DAY | 从 SAS 日期值中提取日期值 | DAY(date) | 5 |

### 示例：查找年份和月份

假设您要创建数据集 Cert.Temp 的一个子集，其中包含所有在 2017 年 11 月受雇的临时员工的信息。数据集 Cert.Temp 包含员工雇佣的开始和结束日期，但数据集中没有月份或年份变量。要确定员工受雇的年份，可以将 YEAR 函数应用于包含员工开始日期的变量 Startdate。以下是编写 YEAR 函数的一种方法：

```
year(startdate)
```

同样，要确定员工受雇的月份，可以将 MONTH 函数应用于 StartDate。

```
month(startdate)
```

要创建新数据集，请在 DATA 步骤的子集 IF 语句中包含这些函数。子集 IF 语句指定新数据集仅包含 YEAR 函数提取值为 2017 且 MONTH 函数提取值为 11 的观测值。值 11 代表 11 月。

```
data work.nov17;
set cert.temp;
if year(startdate)=2017 and month(startdate)=11;
run;
```

当您向程序中添加 PROC PRINT 步骤时，可以查看新数据集。

```
proc print data=work.nov17;
format startdate enddate birthdate date9.;
run;
```

新数据集仅包含在 2017 年 11 月受雇的员工的信息。

### 输出 14.3 Work.Nov17 的 PROC PRINT 输出（部分输出）

| Obs | 地址 | 开始日期 | 结束日期 |
|---|---|---|---|
| 1 | 65 ELM DR | 19NOV2017 | 12JAN2018 |
| 2 | 712 HARDWICK STREET | 22NOV2017 | 30DEC2017 |
| 3 | 11 TALYN COURT | 02NOV2017 | 13NOV2017 |
| 4 | 101 HYNERIAN DR | 16NOV2017 | 04JAN2018 |

### 示例：查找年份

假设您要创建数据集 Cert.Temp 的一个子集，其中包含所有在特定年份（例如 2016 年）受雇的临时员工的信息。Cert.Temp 包含员工开始为公司工作的日期及其结束日期，但没有年份变量。

要确定员工受雇的年份，可以将 YEAR 函数应用于包含员工开始日期的变量 StartDate。编写 YEAR 函数如下：

```
year(startdate);
```

要创建新数据集，请在 DATA 步骤的子集 IF 语句中包含此函数。此子集 IF 语句指定仅将 YEAR 函数提取值为 2016 的观测值放入新数据集。

```
data work.temp16;
   set cert.temp;
   if year(startdate)=2016;
   run;
```

当您向程序中添加 PROC PRINT 步骤时，可以查看新数据集。

```
data work.temp16;
   set cert.temp;
   if year(startdate)=2016;
   run;
proc print data=work.temp16;
   format startdate enddate birthdate date9.;
   run;
```

新数据集仅包含在 2016 年受雇的员工的信息。

### 输出 14.4 Work.Temp16 的 PROC PRINT 输出（部分输出）

| Obs | 地址 | 城市 | 州 | 邮编 | 电话 | 开始日期 | 结束日期 |
|---|---|---|---|---|---|---|---|
| 1 | 11 RYGEL ROAD | CHAPEL HILL | NC | 27514 | 9972070 | 02AUG2016 | 17AUG2017 |

## WEEKDAY 函数

### WEEKDAY 函数概述

WEEKDAY 函数使您能够从 SAS 日期值中提取星期中的天数。

WEEKDAY 函数的语法：
WEEKDAY(date)
date 是 SAS 日期值，可以指定为变量或 SAS 日期常量。

WEEKDAY 函数返回 1 到 7 之间的数字值。这些值表示一周中的天数。

### 表 14.7 WEEKDAY 函数的值

| 值 | 等于 | 星期中的天数 |
|---|---|---|
| 1 | = | 星期日 |
| 2 | = | 星期一 |
| 3 | = | 星期二 |
| 4 | = | 星期三 |
| 5 | = | 星期四 |
| 6 | = | 星期五 |
| 7 | = | 星期六 |

### 示例：WEEKDAY 函数

例如，假设数据集 Cert.Sch 包含广播计划。变量 AirDate 包含 SAS 日期值。要创建仅包含周末广播的数据集，请在子集 IF 语句中使用 WEEKDAY 函数。仅包含 AirDate 值对应于星期六或星期日的观测值。

```
data work.schwkend;
set cert.sch;
if weekday(airdate) in(1,7);
run;
proc print data=work.schwkend;
run;
```

### 输出 14.5 WEEKDAY 函数的 PROC PRINT 输出

| Obs | 节目 | 制作方 | 播出日期 |
|---|---|---|---|
| 1 | River to River | NPR | 04/01/2000 |
| 2 | World Cafe | WXPN | 04/08/2000 |
| 3 | Classical Music | NPR | 04/08/2000 |
| 4 | Symphony Live | NPR | 04/01/2000 |
| 5 | Symphony Live | NPR | 04/16/2000 |
| 6 | World Cafe | WXPN | 04/08/2000 |

注意：在上面的示例中，语句 `if weekday(airdate) in (1,7) ;` 与 `if weekday(airdate)=7 or weekday(airdate)=1 ;` 相同。

## MDY 函数

### MDY 函数概述

MDY 函数从月份、日期和年份值返回 SAS 日期值。

MDY 函数的语法：

```
MDY (month, day, year)
```

- `month` 指定表示 1 到 12 之间整数的数值常量、变量或表达式。
- `day` 指定表示 1 到 31 之间整数的数值常量、变量或表达式。
- `year` 指定表示两位数或四位数整数的数值常量、变量或表达式，该整数表示年份。

### 示例：MDY 函数

在数据集 CertDates 中，月份、日期和年份的值存储在数值变量 Month、Day 和 Year 中。可以编写以下 MDY 函数来创建 SAS 日期值：

```
mdy(month,day,year)
```

要创建包含 SAS 日期值的新变量，请将此函数放在赋值语句中。

```
data work.datestamp;
   set cert.dates;
   Dates=mdy(month,day,year);
run;
```

```
proc print data=work.datestamp;
   format date mmddyy10.;
run;

