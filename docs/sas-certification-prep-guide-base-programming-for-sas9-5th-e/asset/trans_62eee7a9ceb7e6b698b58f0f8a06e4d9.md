
可以使用 PUT 语句来测试条件逻辑。

```
if totaltime>800 then TestLength='Long';
else if 750<=totaltime<=800 then TestLength='Normal';
else put 'NOTE: Check this Length: ' totaltime;
run;
```

## 删除不需要的观测值

可以在 IF-THEN 语句中指定任何可执行的 SAS 语句。例如，可以使用带有 DELETE 语句的 IF-THEN 语句来确定在读取数据时要省略哪些观测值。

语法，DELETE 语句：

```
DELETE;
```

要有条件地执行 DELETE 语句，请对 IF 语句使用以下语法：

```
IF expression THEN DELETE;
```

表达式的求值方式如下：

- 如果为真，则该观测值的执行停止。DELETE 语句从输出数据集中删除该观测值，控制权返回到 DATA 步的顶部。
- 如果为假，DELETE 语句不执行，处理继续执行 DATA 步中的下一条语句。

## 示例：IF-THEN 和 DELETE 语句

在以下示例中，IF-THEN 和 DELETE 语句会省略 RestHR 值低于 70 的任何观测值。

```
data work.stresstest;
set cert.tests;
if resthr<70 then delete;
Totaltime=(timemin*60)+timesec;
retain SumSec 5400;
sumsec+totaltime;
length TestLength $6;
if totaltime>800 then TestLength='Long';
else if 750<=totaltime<=800 then TestLength='Normal';
else if totaltime<750 then TestLength='Short';
run;
proc print data=work.stresstest;
run;
```

## 输出 9.5 RestHR 小于 70 的值不在输出中（部分输出）

| Obs | ID | Name | RestHR | MaxHR | RecHR | TimeMin | TimeSec | Tolerance | TotalTime | SumSec | TestLength |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2458 | Murray, W | 72 | 185 | 128 | 12 | 38 | D | 758 | 6158 | Normal |
| 2 | 2501 | Bonaventure, T | 78 | 177 | 139 | 11 | 13 | I | 673 | 6831 | Short |
| 3 | 2539 | LaMance, K | 75 | 168 | 141 | 11 | 46 | D | 706 | 7537 | Short |
| 4 | 2544 | Jones, M | 79 | 187 | 136 | 12 | 26 | N | 746 | 8283 | Short |
| 5 | 2555 | King, E | 70 | 167 | 122 | 13 | 13 | I | 793 | 9076 | Normal |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 12 | 2579 | Underwood, K | 72 | 165 | 127 | 13 | 19 | S | 799 | 14639 | Normal |
| 13 | 2584 | Takahashi, Y | 76 | 163 | 135 | 16 | 7 | D | 967 | 15606 | Long |
| 14 | 2598 | Ivan, H | 70 | 182 | 126 | 15 | 41 | N | 941 | 16547 | Long |
| 15 | 2589 | Wilcox, E | 78 | 189 | 138 | 14 | 57 | I | 897 | 17444 | Long |
| 16 | 2595 | Warren, C | 77 | 170 | 136 | 12 | 10 | S | 730 | 18174 | Short |

## 选择变量

您可能希望读取和处理不希望保留在输出数据集中的变量。在这种情况下，请使用 DROP= 和 KEEP= 数据集选项来指定要删除或保留的变量。

如果删除的变量多于保留的变量，请使用 KEEP= 选项而不是 DROP= 选项。

语法，DROP= 和 KEEP= 数据集选项：
**(DROP=variable(s))**
**(KEEP=variable(s))**

- DROP= 或 KEEP= 选项（在括号中）跟在包含要删除或保留的变量的数据集名称之后。
- variable(s) 标识要删除或保留的变量。

## 示例：DROP 数据集选项

假设您想使用 TimeMin 和 TimeSec 变量在 TotalTime 变量中计算总时间，但不希望将它们保留在输出数据集中。您只想保留 TotalTime 变量。使用 DROP 数据集选项时，TimeMin 和 TimeSec 变量不会写入输出数据集：

```
data work.stresstest (drop=timemin timesec);
set cert.tests;
if resthr<70 then delete;
TotalTime=(timemin*60)+timesec;
retain SumSec 5400;
sumsec+totaltime;
length TestLength $6;
if totaltime>800 then TestLength='Long';
else if 750<=totaltime<800 then TestLength='Normal';
```

```
else if totaltime<750 then TestLength='Short';
run;
proc print data=work.stresstest;
run;
```

## 输出 9.6 删除变量的 StressTest 数据集（部分输出）

| Obs | ID | Name | RestHR | MaxHR | RecHR | Tolerance | TotalTime | SumSec | TestLength |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2458 | Murray, W | 72 | 185 | 128 | D | 758 | 6158 | Normal |
| 2 | 2501 | Bonaventure, T | 78 | 177 | 139 | I | 673 | 6831 | Short |
| 3 | 2539 | LaMance, K | 75 | 168 | 141 | D | 706 | 7537 | Short |
| 4 | 2544 | Jones, M | 79 | 187 | 136 | N | 746 | 8283 | Short |
| 5 | 2555 | King, E | 70 | 167 | 122 | I | 793 | 9076 | Normal |
| ... | ... | ... | ... | ... | ... | ... | ... | ... | ... |
| 12 | 2579 | Underwood, K | 72 | 165 | 127 | S | 799 | 14639 | Normal |
| 13 | 2584 | Takahashi, Y | 76 | 163 | 135 | D | 967 | 15606 | Long |
| 14 | 2588 | Iwan, H | 70 | 182 | 126 | N | 941 | 16547 | Long |
| 15 | 2589 | Wilcox, E | 78 | 189 | 138 | I | 897 | 17444 | Long |
| 16 | 2595 | Warren, C | 77 | 170 | 136 | S | 730 | 18174 | Short |

从数据集中排除变量的另一种方法是使用 DROP 语句或 KEEP 语句。与 DROP= 和 KEEP= 数据集选项类似，这些语句会删除或保留变量。但是，DROP 和 KEEP 语句与 DROP= 和 KEEP= 数据集选项在以下方面有所不同：

- 不能在 SAS 过程步中使用 DROP 和 KEEP 语句。
- DROP 和 KEEP 语句适用于 DATA 语句中命名的所有输出数据集。要从某些数据集中排除变量而不从其他数据集中排除，请在 DATA 语句中使用 DROP= 和 KEEP= 数据集选项。

KEEP 语句与 DROP 语句类似，不同之处在于 KEEP 语句指定要写入输出数据集的变量列表。如果要保留的变量数量少于要删除的变量数量，请使用 KEEP 语句而不是 DROP 语句。

语法，DROP 和 KEEP 语句：

```
DROP variable(s);
KEEP variable(s);

variable(s) identifies the variables to drop or keep.
```

## 示例：使用 DROP 语句

以下示例使用 DROP 语句删除不需要的变量。

```
data work.stresstest;
   set cert.tests;
   if tolerance='D';
   drop timemin timesec;
```

```
TotalTime=(timemin*60)+timesec;
retain SumSec 5400;
sumsec+totaltime;
length TestLength $6;
if totaltime>800 then TestLength='Long';
else if 750<=totaltime<800 then TestLength='Normal';
else if totaltime<750 then TestLength='Short';
run;
proc print data=work.stresstest;
run;
```

## 章节测验

为每个问题选择最佳答案。使用附录中的答案键检查您的答案。

- 1. 给定以下数据集，哪个程序创建下面显示的输出？

| | StockNum | Finish | Style | Item | Price |
|---|---|---|---|---|---|
| 1 | 310 | oak | pedestal | table | 229.99 |
| 2 | 311 | maple | pedestal | table | 369.98 |
| 3 | 312 | brass | floor | lamp | 79.99 |
| 4 | 312 | brass | floor | lamp | 59.99 |
| 5 | 314 | glass | table | chair | 153.39 |
| 6 | 315 | oak | rocking | chair | 178.99 |
| 7 | 316 | oak | pedestal | table | 49.99 |
| 8 | 317 | glass | table | lamp | 169.99 |
| 9 | 318 | maple | rocking | chair | 199.99 |

| StockNum | Finish | Style | Item | TotalPrice |
|---|---|---|---|---|
| 310 | oak | pedestal | table | 229.99 |
| 311 | maple | pedestal | table | 599.98 |
| 312 | brass | floor | lamp | 679.97 |
| 313 | glass | table | lamp | 739.96 |
| 316 | glass | table | lamp | 789.95 |
| 317 | maple | pedestal | table | 959.94 |
| 318 | maple | rocking | chair | 1159.93 |

- a. 
  ```
  data test2;
  set cert.furniture;
  if finish='oak';
  if price<100 then delete;
  TotalPrice=price;
  drop price;
  run;
  proc print data=test2 noobs;
  run;
  ```

- b. 
  ```
  data test2;
  set cert.furniture;
  if finish='oak' and price<200;
  TotalPrice=price;
  drop price;
  run;
  proc print data=test2 nobs;
  run;
  ```

- c. 
  ```
  data cert2;
  set cert.furniture;
  if finish='oak' and price<200 then delete;
  TotalPrice=price;
  drop price;
  run;
  proc print data=test2 nobs;
  run;
  ```

- d. 
  ```
  data test2;
  set cert.furniture;
  if finish='oak' and price<100 then do;
  TotalPrice=price;
  drop price;
  end;
  run;
  proc print data=test2 nobs;
  run;
  ```

## 2. 考虑下面显示的 IF-THEN 语句。执行该语句时，首先求值哪个表达式？

```
if finlexam>95
and research='A' or
(project='A' and present='A'))
then Grades='A+';
```

- a. finlexam>95
- b. research='A'
- c. project='A' and present='A'
- d. research='A' or (project='A' and present='A')

## 3. 对于下面显示的观测值，IF-THEN 语句的结果是什么？

| Status | Type | Count | Action | Control |
|---|---|---|---|---|
| OK | 3 | 12 | E | Go |

```
if status='OK' and type=3
then Count+1;
if status='S' or action='E'
then Control='Stop';
```

- a. Count = 12 Control = Go
- b. Count = 13 Control = Stop
- c. Count = 12 Control = Stop
- d. Count = 13 Control = Go

## 4. 以下哪项可以确定新变量的长度？

