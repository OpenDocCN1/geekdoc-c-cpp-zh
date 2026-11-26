

## 概述

## 介绍

垂直合并数据是指连接或交错数据的过程。在某些情况下，数据可能位于 SAS 数据集中。在其他情况下，数据可能存储在原始数据文件中。

在本章中，您将学习如何使用 FILENAME 和 INFILE 语句通过连接多个原始数据文件来创建 SAS 数据集。您还将学习如何使用 PROC APPEND 连接 SAS 数据集。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_517_0.png)

## 目标

- 使用 FILENAME 语句从多个原始数据文件创建 SAS 数据集
- 使用带有 FILEVAR= 选项的 INFILE 语句从多个原始数据文件创建 SAS 数据集
- 使用 APPEND 过程追加 SAS 数据集。

## 使用 FILENAME 语句

### 概述

您已经知道可以使用 FILENAME 语句将 fileref 与单个原始数据文件关联。您还可以使用 FILENAME 语句通过将单个 fileref 分配给要合并的原始数据文件来连接原始数据文件。

FILENAME 语句的一般形式：

```
FILENAME fileref('external-file1' 'external-file2' ... 'external-filen');
```

其中

fileref

是任意长度为八个字符或更少的 SAS 名称。

external-file

是外部文件的物理名称。物理名称是操作环境识别的名称。

### 注意：

所有文件规范都必须括在一组括号中。

当在 INFILE 语句中指定 fileref 时，每个已引用的原始数据文件都可以使用 INPUT 语句按顺序读入数据集。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_518_0.png)

如果您不熟悉原始数据文件的内容和结构，可以使用 PROC FSLIST 查看它们。

### 示例

在以下程序中，FILENAME 语句创建 fileref Qtr1，它引用原始数据文件 Month1.dat、Month2.dat 和 Month3.dat。这些文件存储在 Windows 操作环境的 C:\Sasuser 目录中。在 DATA 步骤中，INFILE 语句标识 fileref，INPUT 语句描述数据，就好像 Qtr1 引用单个原始数据文件一样。

```
filename qtr1 ('c:\sasuser\month1.dat','c:\sasuser\month2.dat'
               'c:\sasuser\month3.dat');
data work.firstqtr;
   infile qtr1;
   input Flight $ Origin $ Dest $
         Date : date9. RevCargo : comma15.2;
run;
```

### 表 14.1 原始数据文件 Month1.dat（前五条记录）

| 航班 | 出发地 | 目的地 | 日期 | 货运收入 |
|---|---|---|---|---|
| IA1200 | SYD | HKG | 01JAN2000 | $191,187.00 |
| IA1201 | SYD | HKG | 01JAN2000 | $169,653.00 |
| IA1030 | SYD | CBR | 01JAN2000 | $850.00 |
| IA1301 | SYD | CBR | 01JAN2000 | $970.00 |
| IA1032 | SYD | CBR | 01JAN2000 | $1,030.00 |

### 表 14.2 原始数据文件 Month2.dat（前五条记录）

| 航班 | 出发地 | 目的地 | 日期 | 货运收入 |
|---|---|---|---|---|
| IA1200 | SYD | HKG | 01FEB2000 | $177,801.00 |
| IA1201 | SYD | HKG | 01FEB2000 | $174,891.00 |
| IA1030 | SYD | CBR | 01FEB2000 | $1,070.00 |
| IA1301 | SYD | CBR | 01FEB2000 | $1,310.00 |
| IA1032 | SYD | CBR | 01FEB2000 | $850.00 |

### 表 14.3 原始数据文件 Month3.dat（前五条记录）

| 航班 | 出发地 | 目的地 | 日期 | 货运收入 |
|---|---|---|---|---|
| IA1200 | SYD | HKG | 01MAR2000 | $181,293.00 |
| IA1201 | SYD | HKG | 01MAR2000 | $173,727.00 |
| IA1030 | SYD | CBR | 01MAR2000 | $1,150.00 |
| IA1301 | SYD | CBR | 01MAR2000 | $910.00 |
| IA1032 | SYD | CBR | 01MAR2000 | $1,170.00 |

SAS 日志表明，Qtr1 引用的原始数据文件已按顺序读入 SAS 数据集 Work.FirstQtr。

### 表 14.4 SAS 日志

```
9  filename qtr1 ('c:\sasuser\month1.dat','c:\sasuser\month2.dat'
10            'c:\sasuser\month3.dat');
11
12  data work.firstqtr;
13     infile qtr1;
14     input Flight $ Origin $ Dest $
15     Date : date9. RevCargo : comma15.2;
16  run;
NOTE: The infile QTR1 is:
File Name=c:\sasuser\month1.dat,
File List=('c:\sasuser\month1.dat' 'c:\sasuser\month2.dat'
     'c:\sasuser\month3.dat'),
RECFM=V,LRECL=256
NOTE: The infile QTR1 is:
File Name=c:\sasuser\month2.dat,
File List=('c:\sasuser\month1.dat' 'c:\sasuser\month2.dat'
     'c:\sasuser\month3.dat'),
RECFM=V,LRECL=256
NOTE: The infile QTR1 is:
File Name=c:\sasuser\month3.dat,
File List=('c:\sasuser\month1.dat' 'c:\sasuser\month2.dat'
     'c:\sasuser\month3.dat'),
RECFM=V,LRECL=256
NOTE: 50 records were read from the infile QTR1.
The minimum record length was 33.
The maximum record length was 37.
NOTE: 50 records were read from the infile QTR1.
The minimum record length was 33.
The maximum record length was 37.
NOTE: 50 records were read from the infile QTR1.
The minimum record length was 33.
The maximum record length was 37.
NOTE: The data set WORK.FIRSTQTR has 150 observations
and 5 variables.
NOTE: DATA statement used (Total process time):
real time           4.02 seconds
cpu time            0.93 seconds
```

以下 PROC PRINT 输出显示 Work.FirstQtr 数据集中的部分观测值。

```
proc print data=work.firstqtr (firstobs=45 obs=55);
format date date9. revcargo dollar11.2;
run;
```

| 观测值 | 航班 | 出发地 | 目的地 | 日期 | 货运收入 |
|---|---|---|---|---|---|
| 45 | JA03506 | RDU | BNA | 01JAN2000 | $2,697.00 |
| 46 | JA03904 | RDU | MCI | 01JAN2000 | $4,161.00 |
| 47 | JA04503 | LHR | GLA | 01JAN2000 | $3,498.00 |
| 48 | JA04703 | LHR | FRA | 01JAN2000 | $3,225.00 |
| 49 | JA05002 | BRU | LHR | 01JAN2000 | $1,989.00 |
| 50 | JA05003 | BRU | LHR | 01JAN2000 | $2,379.00 |
| 51 | JA10200 | SYD | HKG | 01FEB2000 | $177,801.00 |
| 52 | JA10201 | SYD | HKG | 01FEB2000 | $174,891.00 |
| 53 | JA10300 | SYD | CBR | 01FEB2000 | $1,070.00 |
| 54 | JA10301 | SYD | CBR | 01FEB2000 | $1,310.00 |
| 55 | JA10302 | SYD | CBR | 01FEB2000 | $850.00 |

## 使用 INFILE 语句

### 概述

您可以使用带有 FILEVAR= 选项的 INFILE 语句使连接原始数据文件的过程更加灵活。FILEVAR= 选项使您能够动态地将当前打开的输入文件更改为新的输入文件。

带有 FILEVAR= 选项的 INFILE 语句的一般形式：

```
INFILE file-specification FILEVAR= variable;
```

其中

FILEVAR= variable

名称是一个变量，其值的变化会导致 INFILE 语句关闭当前输入文件并打开新的输入文件。

variable

包含一个字符串，即物理文件名。

当使用带有 FILEVAR= 选项的 INFILE 语句时，文件规范是一个占位符，而不是实际文件名或先前分配给文件的 fileref。SAS 使用此占位符向 SAS 日志报告处理信息。文件规范必须遵循与 fileref 相同的规则。

当 INFILE 语句执行时，它从 FILEVAR= 变量指定的文件中读取。与自动变量一样，此变量不会写入数据集。

### 示例

假设您想创建一个包含三个月数据的 SAS 数据集，这些数据存储在三个原始数据文件中。这三个月是当前月和前两个月。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_522_0.png)

在以下 INFILE 语句中，temp 是一个任意命名的占位符，而不是实际文件名或先前分配给文件的 fileref。FILEVAR= 变量 nextfile 包含要读取的原始数据文件的名称（例如，Month9.dat、Month10.dat 或 Month11.dat）。未包含 RUN 语句，因为程序不完整。

```
data work.quarter;
infile temp filevar=nextfile;
input Flight $ Origin $ Dest $
    Date : date9. RevCargo : comma15.2;
```

### 表 14.5 原始数据文件 Month9.dat（前五条记录）

| 航班 | 出发地 | 目的地 | 日期 | 货运收入 |
|---|---|---|---|---|
| IA10200 | SYD | HKG | 01SEP2000 | $189,441.00 |
| IA10201 | SYD | HKG | 01SEP2000 | $175,473.00 |
| IA10300 | SYD | CBR | 01SEP2000 | $1,370.00 |
| IA10301 | SYD | CBR | 01SEP2000 | $710.00 |
| IA10302 | SYD | CBR | 01SEP2000 | $1,210.00 |

### 表 14.6 原始数据文件 Month10.dat（前五条记录）

| 航班 | 出发地 | 目的地 | 日期 | 货运收入 |
|---|---|---|---|---|
| IA10200 | SYD | HKG | 01OCT2000 | $182,457.00 |
| IA10201 | SYD | HKG | 01OCT2000 | $160,923.00 |
| IA10300 | SYD | CBR | 01OCT2000 | $1,030.00 |
| IA10301 | SYD | CBR | 01OCT2000 | $870.00 |
| IA10302 | SYD | CBR | 01OCT2000 | $770.00 |

### 表 14.7 原始数据文件 Month11.dat（前五条记录）

| 航班 | 出发地 | 目的地 | 日期 | 货运收入 |
|---|---|---|---|---|
| IA10200 | SYD | HKG | 01NOV2000 | $176,637.00 |
| IA10201 | SYD | HKG | 01NOV2000 | $164,997.00 |
| IA10300 | SYD | CBR | 01NOV2000 | $1,243.00 |
| IA10301 | SYD | CBR | 01NOV2000 | $1,230.00 |
| IA10302 | SYD | CBR | 01NOV2000 | $790.00 |

注：您也可以使用多个 INFILE 语句或操作系统技术来合并原始数据文件。但是，本章仅讨论 FILENAME 语句和带有 FILEVAR= 选项的 INFILE 语句。

