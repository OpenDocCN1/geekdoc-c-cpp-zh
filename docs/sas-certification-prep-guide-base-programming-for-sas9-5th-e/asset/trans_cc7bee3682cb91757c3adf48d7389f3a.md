

## 图 7.13 程序数据向量和输出数据集

**程序数据向量**

| 项目 | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice | _N_ | _ERROR_ |
|---|---|---|---|---|---|---|---|---|
| 6 个玻璃杯 | SB082 | 6 | 12 | $1.50 | 18 | . | 2 | 0 |

**SAS 数据集 Work.Update 输出**

| Obs | 项目 | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice |
|---|---|---|---|---|---|---|---|
| 2 | 6 个玻璃杯 | SB082 | 6 | 12 | $1.50 | 18 | $2.48 |

接下来，SalePrice 的值基于 CostPerUnit 的值计算，乘以 0.65，然后加上 CostPerUnit 的值。

```
data work.update;
  set cert.invent;
  Total=instock+backord;
  SalePrice=(CostPerUnit*0.65)+CostPerUnit;
  format CostPerUnit SalePrice dollar6.2;
run;
```

## 图 7.14 程序数据向量和输出数据集

**程序数据向量**

| 项目 | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice | _N_ | _ERROR_ |
|---|---|---|---|---|---|---|---|---|
| 6 个玻璃杯 | SB082 | 6 | 12 | $1.50 | 18 | $2.48 | 2 | 0 |

**SAS 数据集 Work.Update 输出**

| Obs | 项目 | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice |
|---|---|---|---|---|---|---|---|
| 2 | 6 个玻璃杯 | SB082 | 6 | 12 | $1.50 | 18 | $2.48 |

RUN 语句表示 DATA 步循环的结束。在 DATA 步底部，PDV 中的值作为第二个观测值写入数据集。

```
data work.update;
  set cert.invent;
  Total=instock+backord;
  SalePrice=(CostPerUnit*0.65)+CostPerUnit;
  format CostPerUnit SalePrice dollar6.2;
run;
```

接下来，_N_ 的值从 2 递增到 3，控制返回到 DATA 步顶部，Item、IDnum、InStock、BackOrd、CostPerUnit、Total 和 SalePrice 的值被重置为缺失值。

```
data work.update;
  set cert.invent;
  Total=instock+backord;
  SalePrice=(CostPerUnit*0.65)+CostPerUnit;
  format CostPerUnit SalePrice dollar6.2;
run;
```

## 图 7.15 程序数据向量和输出数据

| 项目 | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice | _N_ | _ERROR_ |
|---|---|---|---|---|---|---|---|---|
| | | . | . | . | . | . | 3 | 0 |

| Obs | 项目 | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice |
|---|---|---|---|---|---|---|---|
| 1 | 鸟食器 | LG088 | 3 | 20 | $5.00 | 23 | $8.25 |
| 2 | 6 个玻璃杯 | SB082 | 6 | 12 | $1.50 | 18 | $2.48 |

当 PROC IMPORT 读取原始数据时，SAS 在每次执行周期开始时将 DATA 步中每个变量的值设置为缺失值，但以下情况除外：

- RETAIN 语句中命名的变量
- 在求和语句中创建的变量
- 自动变量

相比之下，当从 SAS 数据集读取变量时，SAS 仅在 DATA 步第一次执行周期之前将值设置为缺失值。因此，变量会保留其值，直到有新值可用（例如，通过赋值语句或通过下一次执行 SET 或 MERGE 语句）。在 SET 或 MERGE 语句中使用选项创建的变量也会在执行周期之间保留其值。

## 文件结束标记

执行阶段以这种方式继续，直到在输入数据文件中达到文件结束标记。当输入数据文件中没有更多记录可读取时，新数据集的数据部分即完成，DATA 步停止。

这是 SAS 创建的输出数据集：

## 图 7.16 SAS 数据集 Work.Update

| Obs | 项目 | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice |
|---|---|---|---|---|---|---|---|
| 1 | 鸟食器 | LG088 | 3 | 20 | $5.00 | 23 | $8.25 |
| 2 | 6 个玻璃杯 | SB082 | 6 | 12 | $1.50 | 18 | $2.48 |
| 3 | 玻璃托盘 | BQ049 | 12 | 6 | $2.50 | 18 | $4.13 |
| 4 | 加厚衣架 | MN256 | 15 | 6 | $2.00 | 21 | $3.30 |
| 5 | 珠宝盒 | AJ498 | 23 | 0 | $6.50 | 23 | $10.73 |
| 6 | 红色围裙 | AQ072 | 9 | 12 | $1.00 | 21 | $1.65 |
| 7 | 水晶花瓶 | AQ672 | 27 | 0 | $7.00 | 27 | $11.55 |
| 8 | 野餐篮 | LS530 | 21 | 0 | $3.50 | 21 | $5.78 |
| 9 | 挂钟 | AN910 | 2 | 10 | $11.50 | 12 | $18.98 |

## 执行阶段结束

在执行阶段结束时，SAS 日志确认已读取输入数据文件，并显示数据集中的观测值数和变量数。

## 日志 7.1 SAS 日志

```
NOTE: There were 9 observations read from the data set
CERT.INVENT.
NOTE: The data set WORK.UPDATE has 9 observations and 7
variables.
```

请回顾，您可以使用 PRINT 过程显示数据集。

```
proc print data=work.update;
run;
```

## 输出 7.1 PRINT 过程的输出

| Obs | 项目 | IDnum | InStock | BackOrd | CostPerUnit | Total | SalePrice |
|---|---|---|---|---|---|---|---|
| 1 | 鸟食器 | LG088 | 3 | 20 | $5.00 | 23 | $8.25 |
| 2 | 6 个玻璃杯 | SB082 | 6 | 12 | $1.50 | 18 | $2.48 |
| 3 | 玻璃托盘 | BQ049 | 12 | 6 | $2.50 | 18 | $4.13 |
| 4 | 加厚衣架 | MN256 | 15 | 6 | $2.00 | 21 | $3.30 |
| 5 | 珠宝盒 | AJ498 | 23 | 0 | $6.50 | 23 | $10.73 |
| 6 | 红色围裙 | AQ072 | 9 | 12 | $1.00 | 21 | $1.65 |
| 7 | 水晶花瓶 | AQ672 | 27 | 0 | $7.00 | 27 | $11.55 |
| 8 | 野餐篮 | LS530 | 21 | 0 | $3.50 | 21 | $5.78 |
| 9 | 挂钟 | AN910 | 2 | 10 | $11.50 | 12 | $18.98 |

## 调试 DATA 步

## 诊断编译阶段中的错误

在编译阶段检测到的错误包括：

- 拼写错误的关键字和数据集名称
- 不平衡的引号
- 无效选项

在编译阶段，SAS 可以解释某些语法错误（例如将关键字 DATA 拼写为 DAAT）。如果无法解释错误，SAS 将执行以下操作：

- 在 SAS 日志中打印单词 ERROR 后跟错误消息
- 编译但不执行发生错误的步骤，并打印以下消息：
- NOTE: The SAS System stopped processing this step because of errors.

有些错误由 SAS 打印的消息完全解释；其他错误消息则不那么容易解释。例如，因为 SAS 语句是自由格式的，当您未以分号结束 SAS 语句时，SAS 无法检测错误。

## 诊断执行阶段中的错误

当 SAS 在执行阶段检测到错误时，根据错误类型，可能会出现以下情况：

- SAS 日志中显示注释、警告或错误消息。
- SAS 日志中显示 PDV 中存储的值。
- 步骤的处理继续或停止。

## 调试数据错误

请回顾，当数据值不适合程序中指定的 SAS 语句时，就会发生数据错误。SAS 在程序执行期间检测数据错误。当检测到数据错误时，SAS 继续执行程序。

一般来说，SAS 过程分析数据、生成输出或管理 SAS 文件。此外，SAS 过程可用于检测无效数据。除了 PRINT 过程显示缺失值外，以下过程可用于检测无效数据：

- PROC FREQ
- PROC MEANS

FREQ 过程通过查看不同值来检测无效的字符和数值。您可以使用 PROC FREQ 识别任何未赋予预期值的变量。

```
Syntax, FREQ procedure:
PROC FREQ DATA=SAS-data-set <NLEVELS>;
TABLES variable(s);
RUN;
```

- NLEVELS 选项显示一个表，提供 TABLES 语句中命名的每个变量的不同值的数量。
- TABLES 语句根据指定的变量数量指定要生成的频数表。

在以下示例中，数据集中包含变量 Gender 和 Age 的无效字符。PROC FREQ 显示变量的不同值，因此对于查找数据中的无效值很有用。您可以将 PROC FREQ 与 TABLES 语句结合使用，为特定变量生成频数表。

```
proc freq data=cert.pats;
tables Gender Age;
run;
```

在以下图中，请注意 Gender 的有效值（M 和 F）和无效值（G），以及 Age 的有效值和无效值（202）。在 Gender 和 Age 的 FREQ 表中，一个观测值中的数据需要清理。

