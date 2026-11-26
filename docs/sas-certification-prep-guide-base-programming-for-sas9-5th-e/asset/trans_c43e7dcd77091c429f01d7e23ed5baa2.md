
语法，DO 语句，迭代：

```
DO index-variable=specification-1 < , ...specification-n>;
...more SAS statements...
END;
```

- index-variable 指定一个变量，其值控制 DO 组的执行。

> **注意：**
> **避免在 DO 组内更改索引变量。** 如果在迭代 DO 组内修改索引变量，可能会导致无限循环。

注：除非您指定删除它，否则索引变量会包含在正在创建的数据集中。

- specification 表示一个表达式或一系列表达式，例如：

```
start < TO stop > < BY increment > < WHILE(expression) | UNTIL(expression)>
```

DO 组首先在 index-variable 等于 start 时执行。start 的值在循环第一次执行前求值。

- start 指定索引变量的初始值。

> **提示：**
> 在 DO 组内对 stop 所做的任何更改都不会影响迭代次数。要在循环处理完成前停止迭代，请更改 index-variable 的值，或使用 LEAVE 语句转到循环外部的语句。

- TO stop 指定索引变量的结束值。

- BY increment 指定一个正数或负数（或产生数字的表达式）来控制 index-variable 的增量。

increment 的值在循环执行前求值。如果未指定增量，则索引变量增加 1。当 increment 为正数时，start 必须是下界，而 stop（如果存在）必须是循环的上界。如果 increment 为负数，start 必须是上界，而 stop（如果存在）必须是循环的下界。

- WHILE(expression) | UNTIL(expression) 在 DO 组执行前或执行后求值您指定的任何 SAS 表达式。将表达式括在括号中。

WHILE 表达式在每次循环执行前求值，因此只要表达式为真，组内的语句就会重复执行。UNTIL 表达式在每次循环执行后求值，因此组内的语句会重复执行，直到表达式为真。

注：可选的 TO 和 BY 子句的顺序可以颠倒。

注：当使用多个 specification 时，每个 specification 在其执行前都会被求值。

## 示例：处理迭代 DO 循环

DO 循环会重复处理一组语句，而非只执行一次。这可以大大减少重复计算所需的语句数量。例如，这 12 个求和语句计算公司来自投资的年度收益。请注意，所有 12 个语句都相同。

```
data work.earn (drop=month);
set cert.master;
Earned=0;
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
earned+(amount+earned)*(rate/12);
run;
```

在此程序中，每个求和语句累积某项投资一个月所赚取的计算利息。变量 Earned 在 DATA 步中创建，用于存储已赚取的利息。该投资按月复利，意味着已赚取利息的值是累积的。

相比之下，DO 循环使您能够使用更少的语句达到相同的结果。在此示例中，求和语句在 DATA 步的每次迭代期间在 DO 循环内执行 12 次。在此示例中，DO 组 Month 是索引变量，1 是起始变量，12 是停止变量。

```
data work.earnings (drop=month);
   set cert.master;
   Earned=0;
   do month=1 to 12;
      earned=(amount+earned)*(rate/12);
   end;
   Balance=Amount+Earned;
run;
proc print data=work.earnings;
run;
```

## Output 11.2 Work.Earnings 的 PROC PRINT 输出

| 观测 | 账户 | 金额 | 利率 | 已赚取 | 余额 |
|---|---|---|---|---|---|
| 1 | 1025 | 9600 | 0.07 | 693.985 | 10293.98 |
| 2 | 1026 | 1500 | 0.05 | 76.743 | 1576.74 |
| 3 | 1027 | 2500 | 0.05 | 127.905 | 2627.90 |
| 4 | 1028 | 5000 | 0.08 | 414.998 | 5415.00 |
| 5 | 1029 | 6500 | 0.07 | 469.886 | 6969.89 |
| 6 | 1030 | 5000 | 0.07 | 361.450 | 5361.45 |
| 7 | 1031 | 4000 | 0.06 | 246.711 | 4246.71 |
| 8 | 1032 | 3000 | 0.01 | 30.138 | 3030.14 |
| 9 | 1033 | 2500 | 0.04 | 101.854 | 2601.85 |
| 10 | 1034 | 3500 | 0.04 | 142.595 | 3642.60 |
| 11 | 1035 | 1000 | 0.02 | 20.184 | 1020.18 |

## 构建 DO 循环

### DO 循环执行

以下是 DO 循环在 DATA 步中的执行方式。此示例对一年期投资每月赚取的利息求和。

```
data work.earnings;
Amount=1000;
Rate=0.75/12;
do month=1 to 12;
   Earned=(amount+earned)*rate;
end;
run;
```

此 DATA 步不从外部源读取数据。提交后，它会编译，然后仅执行一次以生成数据。在编译期间，为 Work.Earnings 数据集创建程序数据向量。

程序数据向量

| _N_ | 金额 | 利率 | month | 已赚取 |
|---|---|---|---|---|
| . | . | . | . | . |

当 DATA 步执行时，Amount 和 Rate 的值会被赋予。

程序数据向量

| _N_ | 金额 | 利率 | month | 已赚取 |
|---|---|---|---|---|
| 1 | 1000 | 0.0625 | . | 0 |

接下来，DO 循环执行。在 DO 循环的每次执行期间，会计算 Earned 的值并将其加到其先前的值上。然后，Month 的值会递增。在第 12 次执行 DO 循环时，Month 的值递增到 12，Earned 的值为 1069.839。

程序数据向量

| _N_ | 金额 | 利率 | month | 已赚取 |
|---|---|---|---|---|
| 1 | 1000 | 0.0625 | 12 | 1069.83 |

在第 12 次执行 DO 循环后，Month 的值递增到 13。因为 13 超过了迭代 DO 语句的停止值，所以 DO 循环停止执行，处理继续到下一个 DATA 步语句。达到 DATA 步的末尾，值被写入 Work.Earnings 数据集，在此示例中，DATA 步结束。只有一个观测值被写入数据集。

### 图 11.1 SAS 数据集 Work.Earnings

| | 金额 | 利率 | month | 已赚取 |
|---|---|---|---|---|
| 1 | 1000 | 0.0625 | 13 | 1069.899918 |

请注意，索引变量 Month 也存储在数据集中。在大多数情况下，索引变量仅用于处理 DO 循环，可以从数据集中删除。

## 使用显式 OUTPUT 语句

要为 DO 循环的每次迭代创建一个观测值，请将 OUTPUT 语句放在循环内。默认情况下，每个 DATA 步在步末包含一个隐式 OUTPUT 语句。但在 DATA 步中放置显式 OUTPUT 语句会覆盖自动输出，导致 SAS 仅在执行显式 OUTPUT 语句时才向数据集添加观测值。

前一个示例创建了一个观测值，因为它在 DATA 步末尾使用了自动输出。在以下示例中，OUTPUT 语句覆盖了自动输出，因此 DATA 步写入 20 个观测值。

```
data work.earn;
   Value=2000;
   do Year=1 to 20;
      Interest=value * .075;
      value+interest;
      output;
   end;
run;
proc print data=work.earn;
run;
```

## 图 11.2 HTML 输出：每个 DO 循环内的 OUTPUT 语句（部分输出）

| 观测 | 值 | 利息 |
|---|---|---|
| 1 | 2150.00 | 150.000 |
| 2 | 2311.25 | 161.250 |
| 3 | 2484.59 | 173.344 |
| 4 | 2670.94 | 186.345 |
| 5 | 2871.26 | 200.320 |
| ... more observations ... | | |
| 15 | 5917.75 | 412.867 |
| 16 | 6361.59 | 443.832 |
| 17 | 6838.71 | 477.119 |
| 18 | 7351.61 | 512.903 |
| 19 | 7902.98 | 551.371 |
| 20 | 8495.70 | 592.723 |

## 递减 DO 循环

您可以通过为 BY 子句指定负值来递减 DO 循环的索引变量。例如，此迭代 DO 语句中的规范会减少索引

