

## 程序 8.4：计算带有耶茨校正的卡方值，需要取绝对值

```
***Primary function: ABS;
***Other function: PROBCHI;

data yates;
   input A B C D;
   N = A + B + C + D;
   Yates = ( abs(A*D - B*C) - N/2)**2 * N /
           (A+B)*(C+D)*(A+C)*(B+D) ;
   Prob_Yates = 1 - prochi(Yates,1);
datalines;
10 20 30 40
2 9 8 5
;
title "listing of data set YATES";
proc print data=yates noobs;
run;
```

### 说明

带有耶茨校正的卡方公式对分子取绝对值，因此需要使用 ABS 函数。下面是列表：

| A | B | C | D | N | Yates | Prob_Yates |
|---|---|---|---|---|---|---|
| 10 | 20 | 30 | 40 | 100 | 0.44643 | 0.50404 |
| 2 | 9 | 8 | 5 | 24 | 2.99700 | 0.08342 |

## 函数：SQRT

### 目的

对一个值求平方根。

### 语法

SQRT (numeric-value)

numeric-value 是大于或等于零的数值变量或表达式。

### 示例

| 函数 | 返回值 |
|---|---|
| SQRT (16) | 4 |
| SQRT (-4) | 缺失值 |

## 程序 8.5：计算并打印整数及其平方根表格的程序

```
**Primary function: SQRT;
options ps=15; /* So the panels will display in PROC REPORT */
data square_root;
   do n = 1 to 40;
      Square_root = sqrt(n);
      Output;
   end;
run;

title "Table of Integers and Square Roots";
proc report data=square_root nowd panels=99;
   columns n Square_root;
   define n / display width=3 format=3.0;
   define Square_root /'Square Root' width=7 format=7.6;
run;
```

### 说明

这个非常直接的程序使用 DO 循环生成 1 到 40 的整数。SQRT 函数计算每个整数的平方根，OUTPUT 语句将观测值写入 SAS 数据集。在此示例中，使用了 PROC REPORT，以便可以使用 PANELS 选项。该选项创建电话簿样式的输出。如果面板数量超过页面可容纳的数量，PROC REPORT 会尝试尽可能多地放置面板。最后，在下面的列表中，页面大小选项设置为 15，以便面板出现在允许的空间内。

### 整数和平方根表

| n | 平方根 | n | 平方根 | n | 平方根 | n | 平方根 |
|---|---|---|---|---|---|---|---|
| 1 | 1.00000 | 12 | 3.46410 | 23 | 4.79583 | 34 | 5.83095 |
| 2 | 1.41421 | 13 | 3.60555 | 24 | 4.89898 | 35 | 5.91608 |
| 3 | 1.73205 | 14 | 3.74166 | 25 | 5.00000 | 36 | 6.00000 |
| 4 | 2.00000 | 15 | 3.87298 | 26 | 5.09902 | 37 | 6.08276 |
| 5 | 2.23607 | 16 | 4.00000 | 27 | 5.19615 | 38 | 6.16441 |
| 6 | 2.44949 | 17 | 4.12311 | 28 | 5.29150 | 39 | 6.24500 |
| 7 | 2.64575 | 18 | 4.24264 | 29 | 5.38516 | 40 | 6.32456 |
| 8 | 2.82843 | 19 | 4.35890 | 30 | 5.47723 | | |
| 9 | 3.00000 | 20 | 4.47214 | 31 | 5.56776 | | |
| 10 | 3.16228 | 21 | 4.58258 | 32 | 5.65685 | | |
| 11 | 3.31662 | 22 | 4.69042 | 33 | 5.74456 | | |

## 用于指数和对数运算的函数

这些函数被归为一组，因为它们都相关且语法相似。我将描述这三个函数，然后给出一个同时使用这三个函数的单一程序。

## 函数：EXP

### 目的

返回指数函数的值。EXP 计算自然对数的底数 e 的参数次幂值。

### 语法

`EXP (numeric-value)`

`numeric-value` 是数字、数值变量或表达式。

### 示例

| 函数 | 返回值 |
|---|---|
| EXP (2.718) | 15.150 |
| EXP (100) | 2.688 |
| EXP (0) | 1 |

## 函数：LOG

### 目的

计算参数的自然对数（底数 e）。

### 语法

LOG (numeric-value)

*numeric-value* 是正数值变量或表达式。

### 示例

| 函数 | 返回值 |
|---|---|
| LOG (2.718) | 1.000 |
| LOG (100) | 4.605 |
| LOG (1000) | 6.908 |

## 函数：LOG10

### 目的

计算参数的以 10 为底的对数。

### 语法

LOG10 (numeric-value)

*numeric-value* 是正数值变量或表达式。

### 示例

| 函数 | 返回值 |
|---|---|
| LOG10(2.718) | .434 |
| LOG10(100) | 2 |
| LOG10(1000) | 3 |

## 程序 8.6：创建整数、其以 10 为底和以 e 为底的对数以及其 n 次幂值的表格

```
**Primary functions: EXP, LOG, LOG10;
***Program to print a pretty table of integers (from 1 to 100),
results of the exponential function, base ten and base E logs;

data table;
   do n = 1 to 40;
      e = exp(n);
      ln = log(n);
      log = log10(n);
      output;
   end;
run;

title "Table of Exponents, Natural and Base 10 Logs";
proc report data=table nowd panels=99;
   columns n e ln log;
   define n / display right width=3 format=3.;
   define e / display right width=8 format=best8. 'Exp';
   define ln / display right width=7 format=7.4 'Natural Log';
   define log / display right width=7 format=7.4 'Base 10 Log';
run;
```

| n | 指数 | 自然对数 | 以 10 为底的对数 | n | 指数 | 自然对数 | 以 10 为底的对数 |
|---|---|---|---|---|---|---|---|
| 1 | 2.718282 | 0.0000 | 0.0000 | 12 | 162754.8 | 2.4849 | 1.0792 |
| 2 | 7.389056 | 0.6931 | 0.3010 | 13 | 442413.4 | 2.5649 | 1.1139 |
| 3 | 20.08554 | 1.0986 | 0.4771 | 14 | 1202604 | 2.6391 | 1.1461 |
| 4 | 54.59815 | 1.3863 | 0.6021 | 15 | 3269017 | 2.7081 | 1.1761 |
| 5 | 148.4132 | 1.6094 | 0.6990 | 16 | 8886111 | 2.7726 | 1.2041 |
| 6 | 403.4288 | 1.7918 | 0.7782 | 17 | 24154953 | 2.8332 | 1.2304 |
| 7 | 1096.633 | 1.9459 | 0.8451 | 18 | 65659969 | 2.8904 | 1.2553 |
| 8 | 2980.958 | 2.0794 | 0.9031 | 19 | 1.7848E8 | 2.9444 | 1.2788 |
| 9 | 8103.084 | 2.1972 | 0.9542 | 20 | 4.8517E8 | 2.9957 | 1.3010 |
| 10 | 22026.47 | 2.3026 | 1.0000 | 21 | 1.3188E9 | 3.0445 | 1.3222 |
| 11 | 59874.14 | 2.3979 | 1.0414 | 22 | 3.5849E9 | 3.0910 | 1.3424 |

| n | 指数 | 自然对数 | 以 10 为底的对数 | n | 指数 | 自然对数 | 以 10 为底的对数 |
|---|---|---|---|---|---|---|---|
| 23 | 9.7448E9 | 3.1355 | 1.3617 | 34 | 5.835E14 | 3.5264 | 1.5315 |
| 24 | 2.649E10 | 3.1781 | 1.3802 | 35 | 1.586E15 | 3.5553 | 1.5441 |
| 25 | 7.2E10 | 3.2189 | 1.3979 | 36 | 4.311E15 | 3.5835 | 1.5563 |
| 26 | 1.957E11 | 3.2581 | 1.4150 | 37 | 1.172E16 | 3.6109 | 1.5682 |
| 27 | 5.32E11 | 3.2958 | 1.4314 | 38 | 3.186E16 | 3.6376 | 1.5798 |
| 28 | 1.446E12 | 3.3322 | 1.4472 | 39 | 8.659E16 | 3.6636 | 1.5911 |
| 29 | 3.931E12 | 3.3673 | 1.4624 | 40 | 2.354E17 | 3.6889 | 1.6021 |
| 30 | 1.069E13 | 3.4012 | 1.4771 | | | | |
| 31 | 2.905E13 | 3.4340 | 1.4914 | | | | |
| 32 | 7.896E13 | 3.4657 | 1.5051 | | | | |
| 33 | 2.146E14 | 3.4965 | 1.5185 | | | | |

## 阶乘和伽马函数

在 SAS 7 之前，SAS 未包含 FACT 函数。有必要使用 GAMMA(N + 1) 等于 N! 的关系。

## 函数：FACT

### 目的

对其参数求阶乘。例如，4! = FACT(4) = 4 × 3 × 2 × 1 = 24。

### 语法

FACT (numeric-value)

numeric-value 是解析为大于或等于 0 的整数的数值变量或表达式。

### 示例

| 函数 | 返回值 |
|---|---|
| FACT(4) | 24 |
| FACT(0) | 1 |
| FACT(20) | 2.432902E18 |

## 程序 8.7：创建整数和阶乘的表格

```
**Primary function: FACT;
data factorial;
 do n = 1 to 12;
  Factorial_n = fact(n);
  output;
 end;
 format Factorial_n comma12.;
run;

title "Listing of data set FACTORIAL";
proc print data=factorial noobs;
run;
```

| n | 阶乘值 |
|---|---|
| 1 | 1 |
| 2 | 2 |
| 3 | 6 |
| 4 | 24 |
| 5 | 120 |
| 6 | 720 |
| 7 | 5,040 |
| 8 | 40,320 |
| 9 | 362,880 |
| 10 | 3,628,800 |
| 11 | 39,916,800 |
| 12 | 479,001,600 |

## 函数：GAMMA

### 目的

计算伽马函数的值。对于正整数，Gamma(X) = (X - 1)!。

### 语法

GAMMA (numeric-value)

numeric-value 是大于或等于 0 的数值变量或表达式。

### 示例

| 函数 | 返回值 |
|---|---|
| GAMMA (4) | 6 |
| GAMMA (1) | 1 |
| GAMMA (4.5) | 11.631728397 |

## 程序 8.8：演示 GAMMA 函数

```
***Primary function: GAMMA;
data table;
   do x = 1 to 5 by .05;
      Gamma = gamma(x);
      output;
   end;
run;
ods rtf file='c:\books\functions\gamma.rtf';
options device=jpeg;
symbol v=none i=sm;
title "Graph of Gamma Function from 1 to 5";
proc gplot data=table;
   plot Gamma * x;
run;
ods rtf close;

