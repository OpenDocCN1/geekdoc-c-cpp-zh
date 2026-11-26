

| ID | 测试平均分 | 第一轮 | 第十轮 | 第二轮 |
|---|---|---|---|---|
| 1 | 96.6667 | 97 | 96.7 | 96 |
| 2 | 81.6667 | 82 | 81.7 | 82 |

## 程序 6.5：使用 ROUND 函数将年龄分组为 10 年间隔

```
***Primary function: ROUND;
***Other function: YRDIF;

data decades;
    informat DOB mmddyy10.;
    Input DOB @@;
    Age = yrdif(DOB,'01jan2003'd,"actual");
    Decade = round(Age + 5, 10);
    format DOB mmddyy10.;
datalines;
10/21/1946 11/12/1956 6/7/2002 12/20/1966 3/6/1930 5/8/1980
11/11/1998 10/21/1990 5/5/1994 10/21/1992
;
title "Listing of Data Set DECADES";
proc print data=decades noobs;
run;
```

### 说明

这是 ROUND 函数的一种较为新颖的用法。使用此函数对数值进行分组时，必须格外小心。在此程序中，舍入单位为 10。如果不给 AGE 加 5，则 0 到 5 岁将被设为 0，大于 5 且小于 15 岁将被舍入为 10，以此类推。如果您希望 0–10 岁组设为 10，10–20 岁组设为 20，以此类推，可以在舍入前给数值加 5。一种更直接的方法是使用用户定义格式和 PUT 函数（或一系列 IF 和 ELSE IF 语句），其出错可能性可能小于此处介绍的方法。但话说回来，此方法只需一行代码。下面的清单展示了舍入的执行方式：

| 出生日期 | 年龄 | 十年组 |
|---|---|---|
| 10/21/1946 | 56.1973 | 60 |
| 11/12/1956 | 46.1366 | 50 |
| 06/07/2002 | 0.5699 | 10 |
| 12/20/1966 | 36.0329 | 40 |
| 03/06/1930 | 72.8247 | 80 |
| 05/08/1980 | 22.6503 | 30 |
| 11/11/1998 | 4.1397 | 10 |
| 10/21/1990 | 12.1973 | 20 |
| 05/05/1994 | 8.6603 | 10 |
| 10/21/1992 | 10.1967 | 20 |

## 演示各种截断函数之间的差异

以下程序（感谢 Mike Zdeb）演示了各种截断函数如何处理正值和负值：

## 程序 6.6：演示各种截断函数

```
***Primary functions: CEIL, FLOOR, INT, and ROUND;
data truncate;
   input x @@;
   Ceil = ceil(x);
   Floor = floor(x);
   Int = int(x);
   Round = round(x);
datalines;
7.2 7.8 -7.2 -7.8
;
title "Listing of Data Set TRUNCATE";
proc print data=truncate noobs;
run;
```

### 说明

下面的清单展示了各种截断函数如何处理正数和负数：

| x | Ceil | Floor | Int | Round |
|---|---|---|---|---|
| 7.2 | 8 | 7 | 7 | 7 |
| 7.8 | 8 | 7 | 7 | 8 |
| -7.2 | -7 | -8 | -7 | -7 |
| -7.8 | -7 | -8 | -7 | -8 |

## 返回存储在少于 8 字节中的 SAS 数值的函数

- **函数：** TRUNC

**用途：** 允许您在数值常量与存储在少于 8 字节中的 SAS 数值之间进行比较。请注意，这仅对非整数值有必要。请务必参考系统配套手册，查看有关 n 字节存储中可表示的最大整数的图表。

```
**Syntax:** `TRUNC(numeric-value, length)`
```

`numeric-value` 是任何 SAS 变量、数值表达式或数值常量。

`length` 是 3 到 8 之间的整数，表示字节数。

### 示例

| 函数 | 返回值 |
|---|---|
| TRUNC(3.,3) | 3.0000000000000 |
| TRUNC(3.,4) | 3.00000000000000 |
| TRUNC(3.,8) | 3.000000000000000 |
| TRUNC(3.1,3) | 3.0996093750000 |
| TRUNC(3.1,4) | 3.0999984741211 |
| TRUNC(3.1,8) | 3.100000000000000 |

## 程序 6.7：对精度少于 8 字节的数字进行逻辑比较

```
***Primary function: TRUNC;

data test;
   length x4 4 x8 8;
   input x4 x8;
   datalines;
1.234 1.234
;
data truncatest;
   set test;
   if x8 = 1.234 then Compare_x8 = 'True ';
   else Compare_x8 = 'False';
   if x4 = 1.234 then Compare_x4 = 'True ';
   else Compare_x4 = 'False';
   if x4 = trunc(1.234,4) then Compare_trunc_x4 = 'True ';
   else Compare_trunc_x4 = 'False';
run;

title "Listing of Data Set TRUNCTEST";
proc print data=truncatest noobs;
run;
```

### 说明

要理解这里发生的情况，您需要记住，所有数值（无论其存储长度如何）在加载到 PDV 时都会扩展为 8 字节。发生这种情况时，您会丢失精度。例如，如果您将数值存储在 4 字节中并将其加载到 PDV，SAS 会添加 4 字节的零。如果您随后尝试将此值与数值常量进行比较，这些值可能不一致。在此程序中，变量 X4 和 X8 从数据集 TEST 中读取。X8 的值与数值常量一致，COMPARE_X8 为 'TRUE'。但是，当您将 X4 的存储值与数值常量进行比较时，它们不一致。因此，在检查存储在少于 8 字节中的数值变量的值时，您应该使用 TRUNC 函数来创建与存储值具有相同字节数的数值常量。

请注意，如果您的值是整数，则无需使用 TRUNC 函数来进行比较。

请参见下面的清单以确认这一点：

| x4 | x8 | Compare_x8 | Compare_x4 | Compare_trunc_x4 |
|---|---|---|---|---|
| 1.23400 | 1.234 | True | False | True |

## 第 7 章 描述性统计函数

- 简介 238
- 确定 SAS 变量列表中缺失值和非缺失值数量的函数 238
- N 238
- NMISS 239
- 计算总和、平均值和中位数的函数 241
- MEAN 241
- MEDIAN 242
- SUM 242
- 计算数据值分散程度或离散程度的函数 244
- RANGE 244
- IQR 245
- STD 245
- 确定数据值排序顺序的函数 247
- MIN 247
- MAX 248
- SMALLEST 249
- LARGEST 251
- PCTL 255
- ORDINAL 257

### 简介

本章名为“描述性统计函数”，在某种程度上具有误导性。虽然某些函数（例如 MEAN（平均值）和 STD（标准差））可以被视为统计函数，但其中许多函数在日常非统计用途中也极其有用。所以，不要望而却步。与本书其他部分一样，我使用了与 SAS 文档相同的函数类别，以避免混淆。您会发现其中一些函数在 SAS 编程中不可或缺。

### 确定 SAS 变量列表中缺失值和非缺失值数量的函数

**函数：N**

**用途：** 确定数值列表中非缺失值的数量。

**语法：** N(<of> numeric-values)

numeric-values 是数值列表（数值变量或数字），用逗号分隔，或者是以 BASEEn 形式（例如 X1-X5）列出的变量列表。如果使用后一种样式，必须在列表前放置单词“of”。这样做的原因是，如果没有单词“of”，SAS 会将 X1-X5 这样的列表解释为 X1 的值减去 X5 的值。

### 示例

| 函数 | 返回值 |
| :--- | :--- |
| N (X, Y, Z) | 2 |
| N (OF X1-X4) | 3 |
| N (10, 20, . , 30, 40, 50) | 5 |
| N (OF X1-X4, Y, Z) | 4 |

## 程序 7.1：使用 N 函数确定变量列表中非缺失值的数量

```
**Primary functions: N, MEAN;

data quiz;
   input Quiz1-Quiz10;
   ****compute quiz average if 8 or more quizzes taken;
   if n(of Quiz1-Quiz10) ge 8 then Quiz_ave = mean(of Quiz1-Quiz10);
datalines;
90 88 79 100 97 96 95 93 88
60 90 66 77 . 88 84 86
90 . . 90 90 90 90 90 90
;
title "Listing of Data Set QUIZ";
proc print data=quiz noobs heading=h;
run;
```

### 说明

此程序使用 N 函数确定非缺失测验分数的数量。如果数量为 8 或更多，则计算平均值。否则，QUIZ_AVE 将为缺失值。在下面的清单中，请注意第二个观测值中 QUIZ_AVE 的缺失值。

| Quiz1 | Quiz2 | Quiz3 | Quiz4 | Quiz5 | Quiz6 | Quiz7 | Quiz8 | Quiz9 | Quiz10 | Quiz_ave |
|---|---|---|---|---|---|---|---|---|---|---|
| 90 | 88 | 79 | 100 | 97 | 96 | 94 | 95 | 93 | 88 | 92 |
| 60 | 90 | 66 | 77 | . | . | . | 88 | 84 | 86 | . |
| 90 | . | . | 90 | 90 | 90 | 90 | 90 | 90 | 90 | 90 |

### 函数：NMISS

**用途：** 确定数值列表中缺失值的数量。

**语法：** NMISS (<of> numeric-values)

numeric-values 是数值列表（数值变量或数字），用逗号分隔，或者是以 BASE_n-BASE_m 形式（例如 X1-X5）列出的变量列表。如果使用后一种样式，必须在列表前放置单词 "of"。

