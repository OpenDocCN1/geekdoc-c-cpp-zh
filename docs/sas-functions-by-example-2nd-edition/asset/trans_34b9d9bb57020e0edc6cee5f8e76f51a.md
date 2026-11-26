

```
datalines;
50000 55000 57000 66000 65000 68000
;
title "Listing of Data Set ARRAY_2";
proc print data=array_2 noobs;
run;
```

### 说明

该程序员发现，在程序的两个数组中使用 YEAR 作为下标非常方便。请注意分隔这两个数组上下界的冒号。在这种情况下，这两个边界很明显，但我们仍将使用这两个边界函数来演示它们。在此，表达式 LBOUND(INCOME) 将返回值 1990，表达式 HBOUND(INCOME) 将返回值 1995。FORMAT 语句使用了一种鲜为人知但有用的 SAS 功能。该语句中两个变量名后面的冒号充当“通配符”字符。例如，INCOME: 指的是数据集中以字母 "INCOME" 开头的所有变量。以下是数据集 ARRAY_2 的列表：

| | Income1990 | Income1991 | Income1992 | Income1993 | Income1994 | Income1995 |
|---|---|---|---|---|---|---|
| | $50,000 | $55,000 | $57,000 | $66,000 | $65,000 | $68,000 |
| | Tax1990 | Tax1991 | Tax1992 | Tax1993 | Tax1994 | Tax1995 |
| | $12,500 | $13,750 | $14,250 | $16,500 | $16,250 | $17,000 |

在离开数组边界话题之前，有必要指出，当你提供自己的数组边界时，你很可能也希望提供变量列表。如果不提供此列表，SAS 将从 1 开始分配变量名。例如，如果你像这样声明一个数组：

```
array Income[1990:1995];
```

SAS 将引用变量 INCOME1 到 INCOME6。

## 第 6 章

## 截断函数

- 简介 225
- 对数值进行舍入和截断的函数 226
- CEIL 226
- FLOOR 227
- INT 229
- ROUND 230
- 返回存储在少于 8 字节中的 SAS 数值的函数 234
- TRUNC 234

### 简介

本章介绍五个涉及舍入或截断的函数。TRUNC 允许你对存储为少于 8 字节的数值进行逻辑比较。此外，ROUND 函数还有一种新颖的用法，即将值分组，例如年龄组。

还有一组函数（CEILZ、FLOORZ、INTZ 和 ROUNDZ）与本章中的函数类似，但它们不会对结果进行“模糊处理”。对结果进行模糊处理是指：如果结果在整数的 10^-12 范围内，则返回整数值。

### 对数值进行舍入和截断的函数

### 函数：CEIL

用途：向上舍入到下一个最大整数。

语法：CEIL (numeric-value)

numeric-value 是任何 SAS 数值变量、表达式或数值常量。对于负参数，返回的值是介于该数字和零之间的整数（请参见以下示例）。对于正参数，该函数仅返回数字的整数部分（与 INT 函数相同）。在整数值 10^-12 范围内的值将返回该整数。

### 示例

| 函数 | 返回 |
|---|---|
| CEIL(1.2) | 2 |
| CEIL(1.8) | 2 |
| CEIL(-1.2) | -1 |
| CEIL(-1.8) | -1 |

### 程序 6.1：使用 CEIL 函数将值向上舍入到下一个分

```
****Primary function CEIL;
data roundup;
   input Money @@;
   Up = ceil(100*Money)/100;
datalines;
123.452 45 1.12345 4.569
;
title "Listing of Data Set ROUNDUP";
proc print data=roundup noobs;
run;
```

### 说明

当你需要下一个最大整数时，可以使用 CEIL 函数。请记住，对于负参数，此函数等同于 INT 函数：值将向上舍入（即更接近零）。以下是数据集 ROUNDUP 的列表：

| Money | Up |
|---|---|
| 123.452 | 123.46 |
| 45.000 | 45.00 |
| 1.123 | 1.13 |
| 4.569 | 4.57 |

### 函数：FLOOR

**用途：** 向下舍入到下一个最小整数。这有时用于年龄，此时你希望得到一个人上次生日时的年龄。

**语法：** `FLOOR(numeric-value)`

numeric-value 是任何 SAS 数值变量、表达式或数值常量。对于正参数，此函数等同于 INT 函数。在整数 10^-12 范围内的值将返回该整数的值。对于负参数，此函数返回下一个更低的负数（请参见以下示例）：

### 示例

| 函数 | 返回 |
|---|---|
| FLOOR(1.2) | 1 |
| FLOOR(1.8) | 1 |
| FLOOR(-1.2) | -2 |
| FLOOR(-1.8) | -2 |

### 程序 6.2：计算一个人上次生日时的年龄（向下舍入）

```
**Primary function: FLOOR;
**Other function: YRDIF;

data fleur;
   input @1 DOB mmddyy10.;
   Age = yrdif(DOB, '01jan2003'd,"actual");
   Age_floor = floor(Age);
   **note: since age is positive, the int function is equivalent;
   format DOB mmddyy10.;
datalines;
10/21/1946
05/25/2000
;
title "Listing of Data Set FLEUR";
proc print data=fleur noobs;
run;
```

### 说明

AGE 通过使用 YRDIF 函数计算（参见第 4 章，“日期和时间函数”）。由于结果可能包含一年的小数部分，因此使用 FLOOR 函数返回下一个最小整数的值，即该人上次生日时的年龄。请注意，由于 AGE 始终为正数，INT 函数将给出等效结果，也可以在此处使用。以下是数据集 FLEUR 的列表：

| DOB | Age | Age_floor |
|---|---|---|
| 10/21/1946 | 56.1973 | 56 |
| 05/25/2000 | 2.6038 | 2 |

### 函数：INT

用途：删除数字的小数部分。

语法：INT (numeric-value)

numeric-value 是任何 SAS 数值变量、表达式或数值常量。对于正参数，此函数等同于 FLOOR 函数。在整数值 10^-12 范围内的值将返回该整数的值。对于负参数，此函数返回下一个更高的负数（请参见以下示例）：

### 示例

| 函数 | 返回 |
|---|---|
| INT(1.2) | 1 |
| INT(1.8) | 1 |
| INT(-1.2) | -1 |
| INT(-1.8) | -1 |

### 程序 6.3：使用 INT 函数计算一个人上次生日时的年龄

```
**Primary function: INT;
data ages;
    informat DOB mmddyy10.;
    input DOB @8.;
    Age = ('01jan2003'd - DOB)/365.25;
    Age_int = int(Age);
    format DOB mmddyy10.;
datalines;
10/21/1946 11/12/1956 6/7/2002 12/20/1966 3/6/1930 5/8/1980
;
title "Listing of Data Set AGES";
proc print data=ages noobs;
run;
```

### 说明

此程序与程序 6.2 类似。在此示例中，AGE 直接计算，未使用 YRDIF 函数，并使用 INT 函数代替 FLOOR 函数来删除年龄的小数部分。

```
Listing of Data Set AGES

             DOB      Age   Age_int

    10/21/1946  56.1973    56
    11/12/1956  46.1366    46
    06/07/2002   0.5699     0
    12/20/1966  36.0329    36
    03/06/1930  72.8247    72
    05/08/1980  22.6503    22
```

### 函数：ROUND

**用途：** 对数值进行舍入。舍入可以是到最接近的整数，也可以是到任何所需的值，例如最接近的十分之一或最接近的 10。

**语法：** `ROUND (numeric-value <, round-off-unit>)`

numeric-value 是任何 SAS 变量、数值表达式或数值常量。

round-off-unit 是一个值，用于确定如何进行舍入。如果省略 round-off-unit，则默认舍入单位为 1。值 .1 将舍入到最接近的十分之一。值 10 将舍入到最接近的 10。

### 示例

| 函数 | 返回 |
|---|---|
| ROUND(1.2) | 1 |
| ROUND(1.8) | 2 |
| ROUND(3.14159, .01) | 3.14 |
| ROUND(23.1, 5) | 25 |
| ROUND(-1.2) | -1 |

### 程序 6.4：以多种方式对学生成绩进行舍入

```
**Primary function: ROUND;
**Other function: MEAN;

data scores;
   input ID Test1-Test3;
   Test_ave = mean(of Test1-Test3);
   Round_one = round(Test_ave);
   Round_tenth = round(Test_ave,.1);
   Round_two = round(Test_ave,2);
datalines;
1 100 95 95
2 78 79 88
;
title "Listing of Data Set SCORES";
proc print data=scores noobs;
   id ID;
   var Test_ave Round;
run;
```

### 说明

此程序演示了 ROUND 函数的几种变体。第一行使用 ROUND 函数时未包含可选的第二个参数，因此值被舍入到最接近的整数。下一行将测试平均分舍入到最接近的十分之一。最后，第三次使用 ROUND 函数将测试平均分舍入到最接近的两个点。以下列表显示了不同舍入单位的结果：

