

```
{rename=(empid=empnum)}
nobs=num point=i;
if empid=empnum then output;
end;
run;
```

生成的 Flighttimes3 数据集包含 135 个观测值，且没有缺失值。请记住，虽然可以使用 DATA 步骤生成与 PROC SQL 连接默认创建的相同结果，但 PROC SQL 步骤可能高效得多。

## 合并汇总数据和明细数据

### 概述

您已了解如何合并多个数据集中的数据。假设您想根据数据集中的单个值与数据的汇总统计量相比来计算百分比。您需要

- 创建汇总统计量
- 将汇总信息与原始数据集的明细行合并
- 计算百分比。

例如，数据集 Sasuser.Monthsum 从 1997 年到 1999 年，每个 SaleMon（月份和年份）值对应一行。每行包含有关航空公司产生的收入的信息。

注意：在 Sasuser.Monthsum 数据集中，SaleMon 变量的标签为 Sales Month。

### 表 15.5 SAS 数据集 Sasuser.Monthsum（部分列表）

| 销售月份 | RevCargo | 月份编号 |
|---|---|---|
| JAN1997 | $171,520,869.10 | 1 |
| JAN1998 | $238,786,807.60 | 1 |
| JAN1999 | $280,350,393.00 | 1 |
| FEB1997 | $177,671,530.40 | 2 |
| FEB1998 | $215,959,695.50 | 2 |
| FEB1999 | $253,999,924.00 | 2 |

假设您想生成一份报告，显示三年期间内每年每月产生的货运总收入占总货运收入的百分比。您可以汇总数据以获取三年期间的货运总收入，并将该值分配给汇总数据集中名为 Cargosum 的新变量。

### 表 15.6 汇总数据集

| Cargosum |
|---|
| $8,593,432,002.35 |

然后，您需要将汇总数据（Cargosum）与 Sasuser.Monthsum 中的明细数据合并，以便计算每个月的货运总收入百分比。

### 表 15.7 合并数据集的部分列表

| 销售月份 | RevCargo | 月份编号 | Cargosum | PctRev |
|---|---|---|---|---|
| JAN1997 | $171,520,869.10 | 1 | $8,593,432,002.35 | <RevCargo/Cargosum> |
| JAN1998 | $238,786,807.60 | 1 | $8,593,432,002.35 | <RevCargo/Cargosum> |
| JAN1999 | $280,350,393.00 | 1 | $8,593,432,002.35 | <RevCargo/Cargosum> |
| FEB1997 | $177,671,530.40 | 2 | $8,593,432,002.35 | <RevCargo/Cargosum> |
| FEB1998 | $215,959,695.50 | 2 | $8,593,432,002.35 | <RevCargo/Cargosum> |
| FEB1999 | $253,999,924.00 | 2 | $8,593,432,002.35 | <RevCargo/Cargosum> |

我们将更仔细地研究此任务。

### MEANS 过程

您应该已经知道如何使用 MEANS 过程来生成汇总统计量。默认情况下，PROC MEANS 生成包含描述性统计量的报告。可以使用 OUTPUT 语句将描述性统计量路由到 SAS 数据集，并使用 NOPRINT 选项抑制默认报告。

### PROC MEANS 与 OUTPUT 语句的一般形式：

```
PROC MEANS DATA=original-SAS-data-set NOPRINT;
   <VARvariable(s)>
   OUTPUT OUT=output-SAS-data-set
      statistic=output-variable(s);
RUN;
```

其中

original-SAS-data-set
指定生成汇总统计量的数据集。

variable(s)
正在分析的变量的名称。

output-SAS-data-set
存储描述性统计量的数据集的名称。

statistic
生成的汇总统计量之一。

output-variable(s)
用于在输出数据集中存储 statistic 值的变量名称。

PROC MEANS 步骤创建的输出数据集包含作为 output-variable(s) 值的请求统计量，以及自动包含的两个其他变量，如下所示：

- **_TYPE_** 包含有关分类变量的信息
- **_FREQ_** 包含输出级别所代表的观测值数量。

### 示例

以下程序创建名为 Sasuser.Summary 的汇总数据集。Summary 包含来自 Sasuser.Monthsum 的 RevCargo 值的总和，存储在变量 Cargosum 中。

```
proc means data=sasuser.monthsum noprint;
   var recargo;
   output out=sasuser.summary sum=Cargosum;
run;
proc print data=sasuser.summary;
run;
```

由于 NOPRINT 选项，PROC MEANS 步骤不会生成任何输出。打印 Sasuser.Summary 数据集会生成以下输出。

| 观测数 | _TYPE_ | _FREQ_ | Cargosum |
|---|---|---|---|
| 1 | 0 | 36 | $8,593,432,002.35 |

创建汇总统计量后，您需要将此汇总信息与数据集的明细行合并，以便计算百分比。请记住，可以使用多个 SET 语句来水平合并数据。

### 示例

此示例创建名为 Percent1 的新数据集，用于合并

- 来自 Sasuser.Summary 的汇总数据（三年期间的货运总收入）
- 来自 Sasuser.Monthsum 的明细数据（月份和当月货运总额）。

Percent1 还包含一个名为 PctRev 的新变量，用于记录每个观测值所代表的总收入的计算百分比。

请记住，自动变量 _N_ 用于跟踪 DATA 步骤开始执行的次数。以下 DATA 步骤使用 _N_ 来防止 SAS 在步骤的第一次迭代后到达 Sasuser.Summary 的 EOF 标记。由于 PDV 中的变量在每次迭代时不会重新初始化，因此从 Sasuser.Monthsum 读取的每个观测值中，Summary.Cargosum 的第一个值都将保留在 PDV 中。

- 1. 此示例显示以下 DATA 步骤的编译和执行。此 DATA 步骤创建一个新数据集，用于合并来自一个输入数据集（Sasuser.Summary）的汇总数据和来自第二个输入数据集（Sasuser.Monthsum）的明细数据。

```
data sasuser.percent1(drop=cargosum);
   if _N_=1 then set sasuser.summary(keep=cargosum);
   set sasuser.monthsum(keep=salemon revcargo);
   PctRev=revcargo/cargosum;
run;
```

- 2. 在编译阶段，SAS 读取输入数据集的描述部分并创建 PDV。_N_ 是一个临时变量，包含在 PDV 中，但不会包含在输出数据集中。
- 3. 执行开始。在 DATA 步骤的第一次迭代中，_N_ 的值为 1。IF 语句的求值结果为真，因此第一个 SET 语句执行，SAS 从 Sasuser.Summary 读取 Cargosum 的值并将其记录在 PDV 中。
- 4. 接下来，第二个 SET 语句执行。SAS 读取 Sasuser.Monthsum 中的第一个观测值，并将值记录在 PDV 中。
- 5. SAS 计算 PctRev 的值并将其记录在 PDV 中。
- 6. 在 DATA 步骤结束时，SAS 将 PDV 中的值写入输出数据集。由于 _N_ 是临时变量，因此不包含在输出数据集中。Cargosum 也从输出数据集中删除。
- 7. 在 DATA 步骤的第二次迭代中，_N_ 的值为 2，因此 IF 语句的求值结果为假，第一个 SET 语句不执行。但是，Cargosum 的值保留在 PDV 中。
- 8. 第二个 SET 语句执行。SAS 从 Sasuser.Monthsum 读取第二个观测值，并将值记录在 PDV 中。
- 9. 计算 PctRev 的值并将其记录在 PDV 中。SAS 将把 PDV 中的值写入输出数据集（_N_ 和 Cargosum 除外）。
- 10. DATA 步骤将继续执行，直到从 Sasuser.Monthsum 读取完所有观测值。

合并汇总数据和明细数据的另一种方法是在 DATA 步骤中创建汇总统计量，并在同一步骤中将其与明细数据合并。为此，您必须

- 读取数据一次并计算汇总统计量
- 重新读取数据，以将汇总统计量与明细数据合并并计算百分比。

### 求和语句

您可以在 DATA 步骤中使用求和语句来获取汇总统计量。求和语句将表达式的结果添加到累加器变量中。

求和语句的一般形式：
variable+expression;
其中

variable
指定累加器变量的名称。该变量必须是数值型。在读取第一个观测值之前，该变量会自动设置为 0。该变量的值会在一次 DATA 步骤执行到下一次执行之间保留。

expression
任何有效的 SAS 表达式。

> 注意：
> 如果表达式生成缺失值，求和语句会忽略它。（请记住，但是，如果表达式生成缺失值，赋值语句会赋予缺失值。）

> 注意：求和语句是少数几个不以关键字开头的 SAS 语句之一。

求和语句将加号（+）右侧表达式的结果添加到加号左侧的数值变量中。在 DATA 步骤的开头，数值变量的值不会像读取原始数据时通常那样设置为缺失值。相反，该变量会在程序数据向量中保留新值，以便用于处理下一个观测值。

### 示例

以下示例使用求和语句在 DO UNTIL 循环中生成汇总统计量。在 DATA 步骤的第一次执行中，DO UNTIL 循环读取 Sasuser.Monthsum 的每个观测值，并保持每个观测值的 RevCargo 总值的运行总计。在 DATA 步骤的每次后续执行中，此总计（存储在变量 TotalRev 中）除以 RevCargo 以计算新变量 PctRev。

> 注意：请记住，END= 数据集选项会创建一个包含文件结束指示符的临时变量。

- 1. 此示例显示以下 DATA 步骤的执行。此 DATA 步骤读取同一数据集 Sasuser.Monthsum 两次：第一次是为了创建汇总统计量；第二次是将汇总统计量合并回明细数据，以创建新数据集 Sasuser.Percent2。

