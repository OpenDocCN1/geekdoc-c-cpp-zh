

假设当前日期是2003年2月16日。使用以下程序，midmon（1月）和 lastmon（12月）的值将分别为1和0。由于不存在“00”月，该程序将无法读取第三个原始数据文件。

```sas
data work.quarter (drop=monthnum midmon lastmon);
   monthnum=month(today());
   midmon=monthnum-1;
   lastmon=monthnum-1;
   do i = monthnum, midmon, lastmon;
      nextfile='c:\sasuser\month' || compress(put(i,2.)) || '.dat';
      do until (lastobs);
         infile temp filevar=nextfile end=lastobs;
         input Flight $ Origin $ Dest $ Date : date9.
         RevCargo : comma15.2;
         output;
      end;
   end;
   stop;
run;
```

| 变量 | 值 |
|---|---|
| monthnum | 2 |
| midmon | 1 |
| lastmon | 0 |

您可以将 INTNX 函数与 TODAY 和 MONTH 函数配合使用，以正确确定任何给定日期的 midmon 和 lastmon 值。请记住，INTNX 函数会按给定间隔或间隔递增日期、时间或日期时间值，并返回日期、时间或日期时间值。

## 示例

假设当前日期是2003年1月30日。在以下程序中，monthnum 使用 TODAY 和 MONTH 函数被赋值为1。INTNX 函数与 TODAY 和 MONTH 函数配合使用，将 midmon 赋值为12，将 lastmon 赋值为11。

```sas
data work.quarter (drop=monthnum midmon lastmon);
   monthnum=month(today());
   midmon=month(intnx('month',today(),-1));
   lastmon=month(intnx('month',today(),-2));
   do i = monthnum, midmon, lastmon;
      nextfile='c:\sas\month' || compress(put(i,2.)) || '.dat';
      do until (lastobs);
         infile temp filevar=nextfile end=lastobs;
         input Flight $ Origin $ Dest $ Date : date9.
         RevCargo : comma15.2;
         output;
      end;
   end;
   stop;
run;
```

| 变量 | 值 |
|---|---|
| monthnum | 1 |
| midmon | 12 |
| lastmon | 11 |

以下 PROC PRINT 输出显示了 Work.Quarter 中的一部分观测值。

```sas
proc print data=work.quarter (firstobs=45 obs=55);
   label i='Month';
   format date date9.
   revcargo dollar11.2;
run;
```

| 观测 | 月份 | 航班 | 出发地 | 目的地 | 日期 | 货运收入 |
|---|---|---|---|---|---|---|
| 45 | 4 | IA02705 | RDU | MIA | 01APR2000 | $3,828.00 |
| 46 | 4 | IA02800 | MIA | RDU | 01APR2000 | $5,148.00 |
| 47 | 4 | IA02804 | MIA | RDU | 01APR2000 | $5,852.00 |
| 48 | 4 | IA02805 | MIA | RDU | 01APR2000 | $4,180.00 |
| 49 | 4 | IA03200 | ANC | SFO | 01APR2000 | $45,974.00 |
| 50 | 4 | IA03401 | ANC | RDU | 01APR2000 | $99,514.00 |
| 51 | 3 | IA10200 | SYD | HKG | 01MAR2000 | $181,293.00 |
| 52 | 3 | IA10201 | SYD | HKG | 01MAR2000 | $173,727.00 |
| 53 | 3 | IA10300 | SYD | CBR | 01MAR2000 | $1,150.00 |
| 54 | 3 | IA10301 | SYD | CBR | 01MAR2000 | $910.00 |
| 55 | 3 | IA10302 | SYD | CBR | 01MAR2000 | $1,170.00 |

## 追加 SAS 数据集

### 概述

现在您已经了解了几种连接原始数据文件的方法，我们可以探讨如何使用 APPEND 过程来连接两个 SAS 数据集。

一般形式，PROC APPEND：

```sas
PROC APPEND BASE=SAS-data-set DATA=SAS-data-set;
RUN;
```

其中：

- BASE=SAS-data-set 指定要向其中添加观测值的数据集。
- DATA=SAS-data-set 指定包含要追加到 BASE= 参数所指定的 SAS 数据集末尾的观测值的 SAS 数据集。

PROC APPEND 只读取 DATA= SAS 数据集中的数据，而不读取 BASE= SAS 数据集。即使 BASE= 数据集中存在 DATA= 数据集中不存在的变量，PROC APPEND 也会连接数据集。

当 BASE= 数据集包含的变量多于 DATA= 数据集时，将为从 DATA= 数据集读取的观测值中的额外变量赋予缺失值，并向 SAS 日志写入一条警告消息。

### 示例

SAS 数据集 Work.Cap2001 和 Work.Capacity 都包含以下变量：CapList、CapBusiness、CapEcon、Dest、FlightID、Origin 和 RouteID。但是，BASE= 数据集（Work.Cap2001）包含一个额外变量 Date，该变量未包含在 DATA= 数据集（Work.Capacity）中。

提交以下程序时，SAS 日志指示在 DATA= 文件中未找到变量 Date。

```sas
proc append base=work.cap2001 data=work.capacity;
run;
```

### 表 14.8 SAS 日志

```
NOTE: Appending WORK.CAPACITY to WORK.CAP2001.
WARNING: Variable Date was not found on DATA file.
NOTE: There were 50 observations read from the data set WORK.CAPACITY.
NOTE: 50 observations added.
NOTE: The data set WORK.CAP2001 has 100 observations and 8 variables.
NOTE: PROCEDURE APPEND used (Total process time):
```

追加版本的 Work.Cap2001 的 PROC PRINT 输出显示，已将缺失值赋予从 DATA= 数据集读取的观测值中的 Date。

```sas
proc print data=work.cap2001 (firstobs=45 obs=55);
run;
```

| 观测 | 航班ID | 路线ID | 出发地 | 目的地 | 容量列表 | 商务舱容量 | 经济舱容量 | 日期 |
|---|---|---|---|---|---|---|---|---|
| 45 | IA02503 | 0000025 | RDU | IND | 12 | 0 | 138 | 24JAN2001 |
| 46 | IA02504 | 0000025 | RDU | IND | 12 | 0 | 138 | 24JAN2001 |
| 47 | IA02600 | 0000026 | IND | RDU | 12 | 0 | 139 | 03JAN2001 |
| 48 | IA02605 | 0000026 | IND | RDU | 12 | 0 | 138 | 05JAN2001 |
| 49 | IA02603 | 0000026 | IND | RDU | 12 | 0 | 138 | 16JAN2001 |
| 50 | IA02703 | 0000027 | RDU | MIA | 12 | 0 | 138 | 17JAN2001 |
| 51 | IA00100 | 0000001 | RDU | LHR | 14 | 30 | 163 | . |
| 52 | IA00201 | 0000002 | LHR | RDU | 14 | 30 | 163 | . |
| 53 | IA00300 | 0000003 | RDU | FRA | 14 | 30 | 163 | . |
| 54 | IA00400 | 0000004 | FRA | RDU | 14 | 30 | 163 | . |
| 55 | IA00500 | 0000005 | RDU | JFK | 16 | . | 251 | . |

注意：您还可以使用 DATA 步 SET 语句垂直合并 SAS 数据。如果 SET 语句中出现多个数据集名称，则生成的输出数据集是所列所有数据集的连接。与 APPEND 过程不同，DATA 步中的 SET 语句会读取两个输入数据集中的所有观测值以进行连接。因此，对于连接数据集，APPEND 过程比 DATA 步中的 SET 语句更高效，因为它只读取 DATA= 数据集中的数据。

在以下程序中，SAS 先读取 Work.Cap2001 中的所有观测值，然后读取 Work.Capacity 中的所有观测值。

```sas
data work.new;
set work.cap2001 work.capacity;
run;
```

注意：您还可以使用 SQL 过程垂直合并 SAS 数据。有关使用 SQL 过程垂直合并数据的信息，请参见第 132 页中的“使用 PROC SQL 垂直合并表”。

### 使用 FORCE 选项

在前面的示例中，DATA= 数据集（Work.Capacity）包含的变量少于 BASE= 数据集（Work.Cap2001）。但是，当 DATA= 数据集包含的变量多于 BASE= 数据集时，您可能需要追加数据集。

当 DATA= 数据集包含 BASE= 数据集中不存在的变量时，必须将 FORCE 选项与 APPEND 过程一起使用以连接数据集。

一般形式，带 FORCE 选项的 PROC APPEND：

```sas
PROC APPEND BASE=SAS-data-set DATA=SAS-data-set FORCE;
```

> 注意：
> FORCE 选项可能因截断或丢弃变量而导致数据丢失。
> 使用 FORCE 选项时，BASE= 数据集的结构将用于追加的数据集。

### 示例

请记住，SAS 数据集 Work.Cap2001 和 Work.Capacity 都包含以下变量：CapId、CapBusiness、CapEcon、Dest、FlightID、Origin 和 RouteID。在这种情况下，DATA= 数据集（Work.Cap2001）包含一个额外变量 Date，该变量未包含在 BASE= 数据集（Work.Capacity）中。

提交以下程序时，SAS 日志指示未追加数据集，因为在 BASE= 文件中未找到变量 Date。

```sas
proc append base=work.capacity
data=work.cap2001;
run;
```

### 表 14.9 SAS 日志

```
NOTE: Appending WORK.CAP2001 to WORK.CAPACITY.
WARNING: Variable Date was not found on BASE file.
ERROR: No appending done because of anomalies listed above.
Use FORCE option to append these files.
NOTE: 0 observations added.
NOTE: The data set WORK.CAPACITY has 50 observations and 7 variables.
NOTE: Statements not processed because of errors noted above.
NOTE: PROCEDURE APPEND used (Total process time):
real time 0.02 seconds
cpu time 0.03 seconds
NOTE: The SAS System stopped processing this step because of errors.
```

当将 FORCE 选项与 PROC APPEND 一起使用时，SAS 日志指示已从 DATA= 数据集读取观测值，但将发生丢弃或截断。

```sas
proc append base=work.capacity
data=work.cap2001 force;
run;
```

