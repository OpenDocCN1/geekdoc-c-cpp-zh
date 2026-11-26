

```
run;
proc means data=sasuser.all sum;
where year(begin_date)=&year;
class location;
var fee;
title1 "Total Fees for &year Classes";
title2 "by Training Center";
run;
```

## 目标

- 认识使用宏变量的一些好处
- 在程序中任何地方替换宏变量的值
- 识别和显示自动宏变量
- 创建和显示用户定义的宏变量
- 认识宏变量的处理方式
- 在 SAS 日志中显示宏变量值和其他文本
- 使用宏字符函数
- 将宏引用与相邻文本或其他宏变量引用组合
- 使用宏引用函数。

## 基本概念

## 概述

在您编写的 SAS 程序中，您可能会发现需要多次引用同一个变量、数据集或文本字符串。

```
title "Total Sales for 2002";
data perm.sales2002;
set perm.sales;
if year(enddate)=2002;
run;
proc print data=perm.sales2002;
run;
```

然后，您可能需要更改程序中的引用，以便引用不同的变量、数据集或文本字符串。尤其是当程序很长时，扫描特定引用并手动更新它们可能需要花费大量时间，并且很容易忽略需要更新的引用。

```
title "Total Sales for 2001";
data perm.sales2001;
set perm.sales;
if year(enddate)=2002;
run;
proc print data=perm.sales2001;
run;
```

如果在程序中使用宏变量，这些更新会快速且简单，因为您只需在一个位置进行更改。

宏变量的值会插入到您的程序中，因此您只需进行一次更改，更改就会贯穿整个程序。

## 宏变量

宏变量是 SAS 宏设施的一部分，这是一个用于扩展和自定义 SAS 以及减少执行常见任务所需输入的程序代码量的工具。宏设施有自己的语言，使您可以将大量或少量文本打包成带有名称的单元。此后，您可以使用名称而不是文本本身来工作。

宏变量有两种类型：

- 自动宏变量，由 SAS 提供
- 用户定义的宏变量，其值由您创建和定义。

无论是自动还是用户定义的，宏变量都独立于 SAS 数据集，并包含一个文本字符串值，该值在您更改之前保持不变。宏变量的值会在引用宏变量的任何地方替换到您的程序中。

宏变量的值存储在符号表中。自动宏变量的值始终存储在全局符号表中，这意味着这些值在您的 SAS 会话中始终可用。用户定义的宏变量的值也通常存储在全局符号表中。

```
%let city=Dallas;
%let date=05JAN2000;
%let amount=975;
```

| 变量 | 值 | 类型 |
|---|---|---|
| SYSTIME | 09:31 | 自动变量 |
| SYSVER | 9.2 | |
| CITY | Dallas | 用户定义变量 |
| DATE | 05JAN2000 | |
| AMOUNT | 975 | |

宏变量可以在 SAS 程序的任何位置定义和引用，DATALINES 语句的数据行除外。您将在本章中了解更多关于如何定义和引用宏变量的内容。

## 引用宏变量

要在程序中替换宏变量的值，您必须*引用*该宏变量。宏变量引用是通过在宏变量名称前加上与符号 (&) 创建的。该引用会导致*宏处理器*在符号表中搜索命名变量，并在变量存在时返回变量的值。如果您需要在引号内（例如在标题中）引用宏变量，则必须使用双引号。宏处理器不会解析出现在单引号内的宏变量引用。

注：您将在本章后面了解更多关于宏处理器的内容。

| 全局符号表 |
|---|
| CITY | Dallas |
| DATE | 05JAN2000 |
| AMOUNT | 975 |

### 示例：引用宏变量

要引用上面所示全局符号表中的宏变量 *金额*，请在程序中放置 `&amount`，如下所示：

```
data new;
set perm.mast;
where fee=&amount;
run;
proc print;
run;

Code After Substitution
data new;
set perm.mast;
where fee=975;
run;
proc print;
run;
```

注：您将在本章中看到替换后的代码表示形式。在 SAS 会话中，您不会看到此代码。这些表示形式旨在向您展示宏处理后代码在幕后发生的情况。

### 示例：在标题中引用宏变量

要在标题中引用宏变量 *城市*，必须在 TITLE 语句中使用双引号括起来的标题文本，如下所示：

```
title "Students from &city";
```

当宏处理器无法解析宏变量引用时，会在 SAS 日志中打印一条消息。例如，引用不存在的宏变量会导致警告消息。引用无效的宏变量名称会导致错误消息。

| 表 9.1 SAS 日志 |
|---|
| 34 title "Students from &cityst"; |
| 警告：无法解析明显的符号引用 CITYST。 |
| 35 |
| 36 title "Students from *the_city_in_which_the_student_is_located*"; |
| 错误：符号变量名 THE_CITY_IN_WHICH_THE_STUDENT_I 必须 |
| 不超过 32 个字符。 |

## 使用自动宏变量

### 概述

SAS 为您创建和定义多个*自动宏变量*。自动宏变量包含有关您计算环境的信息，例如会话的日期和时间以及您正在运行的 SAS 版本。这些自动宏变量

- 在 SAS 启动时创建
- 是全局的（始终可用）
- 通常由 SAS 赋值
- 在某些情况下可以由用户赋值。

某些自动宏变量具有在 SAS 启动时设置的固定值。

| 名称 | 值 |
|---|---|
| SYSDATE | SAS 启动的日期 (DATE7.) |
| SYSDATE9 | SAS 启动的日期 (DATE9.) |
| SYSDAY | SAS 启动的星期几 |
| SYSTIME | SAS 启动的时间 |
| SYSENV | FORE（交互式执行）或 BACK（非交互式或批处理执行） |
| SYSSCP | 正在使用的操作系统的缩写，例如 WIN 或 LINUX |
| SYSVER | 正在使用的 SAS 版本 |
| SYSJOBID | 当前 SAS 会话或当前批处理作业的标识符（大型机系统的用户 ID 或作业名，其他系统的进程 ID (PID)） |

某些自动宏变量的值会根据提交的 SAS 语句自动更改。

| 名称 | 值 |
| :--- | :--- |
| SYSLAST | 最近创建的 SAS 数据集的名称，形式为 LIBREF.NAME。此值始终以大写字母存储。如果未创建数据集，则值为 _NULL_。 |
| SYSPARM | 启动 SAS 时指定的文本 |
| SYSERR | 包含由 DATA 步和某些 SAS 过程设置的返回代码状态，以指示步或过程是否成功执行 |

### 示例

您可以在报告的脚注中替换系统信息，例如 SAS 会话启动的时间、星期几和日期以及您正在运行的 SAS 版本。

```
footnote1 "Created &sysdate &sysdate9, &sysdatetime";
footnote2 "on the &syscpv system using Release &sysver";
title "REVENUES FOR DALLAS TRAINING CENTER";
proc tabulate data=sasuser.all(keep=location course_title fee);
   where upcase(location)="DALLAS";
   class course_title;
   var fee;
   table course_title* = " all="TOTALS",
         fee* * (n=f3. sum=f dollar10.)
         / rts=30 box="COURSE";
run;
```

| 课程 | N | 求和 |
| :--- | :--- | :--- |
| 人工智能 | 25 | $10.000 |
| 基础电信 | 18 | $14,310 |
| 计算机辅助设计 | 19 | $30.400 |
| 数据库设计 | 23 | $8.625 |
| 局域网 | 24 | $15.600 |
| 结构化查询语言 | 24 | $27.600 |
| 合计 | 133 | $106.535 |

创建于 08:37 星期三 20APR2011，在 WIN 系统上使用 9.3 版本

- 一天中的时间 (SYSTIME)

