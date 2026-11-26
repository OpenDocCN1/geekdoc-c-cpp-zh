
数据集 QUIZ_AVE 的列表

| ID | Quiz1 | Quiz2 | Quiz3 | Quiz4 | Quiz5 | Quiz6 |
|---|---|---|---|---|---|---|
| 001 | 6 | 7 | 8 | 9 | 8 | 7 |
| 002 | 6 | 8 | 8 | 8 | 8 | 8 |
| 003 | 7 | 8 | 9 | . | . | . |
| 004 | 9 | 9 | 1 | 9 | 9 | 9 |

| Quiz7 | Quiz8 | Quiz9 | N_of_quizzes | Quiz_ave |
|---|---|---|---|---|
| 6 | 7 | 8 | 9 | 7.71429 |
| 8 | 8 | . | 8 | 8.00000 |
| . | . | . | 3 | 8.00000 |
| 9 | . | . | 7 | 7.85714 |

接下来展示了 Program 7.10 的一个有趣替代方案。这里，使用 DO 循环来累加测验分数，从最高分到最低分。查看程序，然后研究以下解释：

## Program 7.11: Program 7.10 的替代版本

```
***Primary function: ORDINAL;
***Other functions: N and MIN;

data quiz_ave2;
   input ID $ Quiz1-Quiz9;
   N_of_quizzes = n(of Quiz1-Quiz9);
   Sum = 0;
   do i = 1 to min(N_of_quizzes,7);
      Sum + ordinal(10 - i,of Quiz1-Quiz9);
   end;
   Quiz_ave = Sum / min(N_of_quizzes,7);
datalines;
001 6 7 8 9 8 7 6 7 8
002 6 8 8 8 8 8 8 . .
003 7 8 9 . . . . . .
004 9 9 1 9 9 9 9 . .
;
title "Listing of Data Set QUIZ_AVE2";
proc print data=quiz_ave2 noobs heading=h;
run;
```

### 说明

虽然此程序比前一个程序更短，但实际上稍微复杂一些。不过，它是演示 N、MIN 和 ORDINAL 函数的好方法。

参加的测验次数使用 N 函数计算，并赋值给变量 N_OF_QUIZZES。在 DATA 步的每次迭代中，SUM 初始化为 0。DO 循环从 1 开始，到参加的测验次数或数字 7 结束，取两者中较小的一个。接下来，使用 SUM 语句将每个测验分数加到总和中，从最高测验分数到最低的非缺失测验分数。最后，通过将此总和除以参加的测验次数和数字 7 中较小的一个来计算平均值。此程序的输出与 Program 7.10 的输出相同，因此不予显示。

## 使用 ORDINAL 函数对观测值内的值进行排序

从 SAS 9.2 开始，两个 CALL 例程（CALL SORTN 和 CALL SORTC）提供了一种在观测值内排序值的方法（参见第 3 章）。因此，不再需要编写程序来完成此任务。此程序保留在此处，作为 ORDINAL 函数的良好演示。

本节中的程序和宏使用 ORDINAL 函数对观测值内的数值进行排序。例如，如果您有变量 X1–X10 并希望重新排列值，使 X1 保存最小值，X2 保存次小值，依此类推，可以使用此程序完成任务。

### Program 7.12: 对观测值内的值进行排序

```
**Primary function: ORDINAL
**Other functions: CALL SORTN;

data sort;
   input X1-X10;
   array X[10] X1-X10;
   array Sort_X[10] Sort_x1-Sort_x10;
   do i = 1 to 10;
      Sort_X[i] = ordinal(i,of X1-X10);
   end;
   drop i;
datalines;
5 2 9 1 3 . 6 . 22 7 0
;
title "Listing of Data Set SORT";
proc print data=sort noobs heading=h;
run;
```

```
*Using call SORTN;
data sort;
   input X1-X10;
   call sortn(of X1-X10);
datalines;
5 2 9 1 3 6 . . 22 7 0
;
title "Listing of Data Set SORT";
proc print data=sort noobs heading=h;
run;
```

### 说明

在我早期的一本书中，我编写了一个相当长且复杂的程序，使用冒泡排序算法对观测值内的值进行排序。那是在我熟悉 ORDINAL 函数之前。使用此函数大大简化了此任务。Program 7.12 保持原始值不变，并创建一组新变量来保存排序后的值。整个程序的关键是使用 DO 循环索引（I）作为 ORDINAL 函数的第一个参数，从而使新变量集（SORT_Xn）按排序顺序排列。

接下来显示第一个 PROC PRINT 的输出（第二个 PROC PRINT 的列表相同）：

| 数据集 SORT 的列表 | | | | | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| X1 | X2 | X3 | X4 | X5 | X6 | X7 | X8 | X9 | X10 | Sort_x1 | Sort_x2 | Sort_x3 | Sort_x4 |
| 5 | 2 | 9 | 1 | 3 | 6 | . | . | 22 | 7 | 0 | . | 0 | 1 | 2 |
| Sort_x5 | Sort_x6 | Sort_x7 | Sort_x8 | Sort_x9 | Sort_x10 | | | | | | | | |
| 3 | 5 | 6 | 7 | 9 | 22 | | | | | | | | |

再次请记住，使用 SAS 9.2 时，CALL SORTN 将对变量列表中的值进行排序。此程序保留在此处，作为 ORDINAL 函数和一个简单宏的演示。

以下程序中介绍的排序宏将对一组变量的值进行排序，并将排序后的值返回到原始变量名。例如，如果您的原始变量是 X1-X10，则运行宏后，相同的十个变量将具有排序后的值。以下是程序：

### Program 7.13: 对观测值内的值进行排序的宏

```
***Primary function: ORDINAL;
*NOTE: CALL SORTN can be used to sort values within an observation.
This program is included to provide another example of the ORDINAL
function as well as temporary arrays;
/* Data set name */
%macro sort_array(Dsn=,
                  Base=,
                  /* Prefix of variable name
                     eg. if variables are Ques1-Ques10,
                     Base would be Ques
                  */
                  N_of_elements = /* Number of variables */
                 );
data &Dsn;
   set &Dsn;
   array &Base{&n_of_elements};
   array Temp{&n_of_elements} temporary_;
   /* Transfer values to temporary array;
   do i = 1 to &N_of_elements;
      Temp[i] = ordinal(i, of &Base.1 - &Base&N_of_elements);
   end;
   ***put them back in the original variable names in order;
   do i = 1 to &N_of_elements;
      &Base[i] = Temp[i];
   end;
   drop i;
run;
%mend sort_array;
```

### 说明

此程序使用临时数组作为保存排序后值的位置，以便可以将其放回原始变量名。如果您想保留原始变量并创建一组新变量来保存排序后的值，可以轻松修改此程序。以下代码显示了宏调用前的数据集、宏调用以及排序完成后的数据集列表。

```
title "Listing of Data Set SORT before macro";
proc print data=sort noobs;
   var x1-x10;
run;
%sort_array(Dsn=sort, Base=x, N_of_elements=10)
title "Listing of Data Set SORT after macro";
proc print data=sort noobs;
   var x1-x10;
run;
```

以下两个列表显示宏按预期工作。

| 宏调用前数据集 SORT 的列表 | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| X1 | X2 | X3 | X4 | X5 | X6 | X7 | X8 | X9 | X10 |
| 5 | 2 | 9 | 1 | 3 | 6 | . | 22 | 7 | 0 |

| 宏调用后数据集 SORT 的列表 | | | | | | | | | |
|---|---|---|---|---|---|---|---|---|---|
| X1 | X2 | X3 | X4 | X5 | X6 | X7 | X8 | X9 | X10 |
| . | 0 | 1 | 2 | 3 | 5 | 6 | 7 | 9 | 22 |

## 使用 STD 函数执行 t-检验

最后一节使用 STD 函数以及其他几个函数来执行 t-检验（一种用于比较两组均值的统计检验），其中一组的所有值都在一个观测值中，另一组的所有值都在下一个观测值中。要使用 PROC TTEST，必须创建一个新数据集，其中每个值都在单独的观测值中，并伴有 GROUP 变量。

### Program 7.14: 执行 t-检验，其中每组的值都在单个观测值中

```
***Primary function: STD
***Other functions: N, MEAN, SQRT, PROBT, ABS;

title "T-Test Calculation";
data _null_;
file print;
infile datalines missover;
input Group $ x1-x50;
retain n1 Mean1 SD1 Group1;
if _N_ = 1 then do;
  Group1 = Group;
  N1 = n(of x1-x50);
  Mean1 = mean(of x1-x50);
  SD1 = std(of x1-x50);
end;
if _N_ = 2 then do;
  Group2 = Group;
  N2 = n(of x1-x50);
  Mean2 = mean(of x1-x50);
  SD2 = std(of x1-x50);
  Diff = Mean1 - Mean2;
  SD_pooled_2 = ((n1-1)*SD1**2 + (n2-1)*SD2**2) / (n1 + n2 - 2);
  T = abs(Diff) / (sqrt(SD_pooled_2/n1 + SD_pooled_2/n2));
  Prob = 2*(1 - probt(T,n1+n2-2));
end;
***Prepare the report;
put @1 "Group " Group +(-1) "."
@10 "N = " n1. 3.
@20 "Mean = " Mean1 7.3
@35 "SD = " SD1 7.4 /
@1 "Group " Group2 +(-1) "."
@10 "N = " n2. 3.
@20 "Mean = " Mean2 7.3
@35 "SD = " SD2 7.4 /
@1 "Difference = " Diff 7.3
@25 "T = " T 7.4
@40 "P(2-tail) = " Prob 7.4;
end;
datalines;
A 4 5 8 7 6 5 7
B 9 7 8 8 6 7 9 9 11
;
```
