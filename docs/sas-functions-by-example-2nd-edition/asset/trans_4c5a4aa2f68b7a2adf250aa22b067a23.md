

Listing of Data Set CHANGE

| ID | 访问日期 | 收缩压 | 舒张压 | 收缩压差值 | 舒张压差值 |
|---|---|---|---|---|---|
| 1 | 02MAR2003 | 178 | 100 | -2 | -10 |
| 1 | 01APR2003 | 170 | 90 | -8 | -10 |
| 2 | 01APR2003 | 172 | 100 | 2 | 0 |
| 3 | 01JUN2003 | 128 | 82 | -2 | 2 |
| 3 | 01AUG2003 | 128 | 78 | 0 | -4 |

## 程序 10.3：计算每位患者首次和最后一次就诊之间的血压差值

```sas
***Primary function: DIF;
***This example uses the data set VISITS from the example above;
data first_last;
   set visits;
   by ID;
   ***Note: The DIF function is being executed conditionally.
   Be VERY careful if you do this;
   ***Delete any subject with only one visit;
   if first.ID and last.ID then delete;
   if first.ID or last.ID then do;
      Diff_SBP = dif(SBP);
      Diff_DBP = dif(DBP);
   end;
   if last.ID then output;
run;
title "Listing of Data Set FIRST_LAST";
proc print data=first_last noobs;
run;
```

### 说明

本示例清楚地演示了条件执行 DIF（或 LAG）函数时会发生什么。请注意，DIF 函数仅针对每个受试者的首次或最后一次就诊执行。与之前一样，首次就诊期间获得的值要么是当前值减去缺失值（第一个受试者），要么是当前值减去前一个受试者的最后一个值。这是为了“预先准备”并确保下次执行 DIF 函数时，它将计算首次和最后一次就诊之间的差值。

另请注意，仅在 DATA 步骤处理每个受试者的最后一次就诊时才会输出观测值。这是 DIF 函数的一个非常不寻常的应用，如果 DIF 或 LAG 函数是条件执行的，您应始终格外小心。与之前一样，您需要省略只有一次就诊的任何受试者的值。以下列表显示每个受试者的一条观测值，包含 SBP 和 DBP 的当前值以及首次和最后一次就诊之间的差值。

Listing of Data Set FIRST_LAST

| ID | 访问日期 | 收缩压 | 舒张压 | 收缩压差值 | 舒张压差值 |
|---|---|---|---|---|---|
| 1 | 01APR2003 | 170 | 90 | -10 | -20 |
| 2 | 01APR2003 | 172 | 100 | 2 | 0 |
| 3 | 01AUG2003 | 128 | 78 | -.2 | -.2 |

## 执行字符到数字或数字到字符转换的函数

### 函数：INPUT

本组中的前两个函数（INPUT 和 PUT）被归为一组，因为它们有一个共同点：它们通常用于执行字符到数字（INPUT）或数字到字符（PUT）转换。这两个函数起初可能令人困惑，但一旦掌握了诀窍，它们就非常有用。

**用途：** 执行字符到数字转换。也可用于将日期等字符值转换为真正的 SAS 数值日期。

**语法：** `INPUT( value, informat)`

value 是字符变量或字符表达式。

informat 是 SAS 或用户定义的格式。

### 示例

对于这些示例，N_CHAR = '123' 且 CHAR_DATE = '10/21/1980'。

| 函数 | 返回值 |
|---|---|
| INPUT (N_CHAR, 3.) | 123 (数值) |
| INPUT (N_CHAR, 9.) | 123 (数值) |
| INPUT (CHAR_DATE, MMDDYY10.) | 7599 (等于 10/21/1980) |

## 程序 10.4：使用 INPUT 函数执行字符到数字转换

```sas
**Primary function: INPUT;
***Create test data set;

data char;
   input Num $ Date1 : $10. Date2 : $9. Money : $12.;
datalines;
123 10/21/1980 21OCT1980 $123,000.45
XYZ 11/11/2003 01JAN1960 $123
;
data convert;
   set char(rename=(Num=C_num));
   Num = input(C_num, 9.);
   SASdate1 = input(Date1,mmddyy10.);
   SASdate2 = input(Date2,date9.);
   Dollar = input(Money,comma12.);
   format SASdate1 SASdate2 mmddyy10.;
run;

title "Listing of Data Set CONVERT";
proc print data=convert noobs;
run;
```

### 说明

CHAR 数据集中的所有变量都是字符变量。虽然您可以通过将字符变量乘以 1 或加 0 来强制 SAS 执行字符到数字转换，但这会导致 SAS 向日志写入消息，并且大多数 SAS 程序员认为这是糟糕的编程。在本示例中，用户希望对原先在 CHAR 数据集中为字符变量的数值变量使用相同的变量名 (NUM)。常用的技巧是使用 RENAME= 数据集选项重命名字符变量，这样您就可以为数值等效项保留相同的名称。SAS 变量不能同时既是字符值又是数值。

这两个日期被读取为字符值（从各种数据库或电子表格导入日期时经常会发生这种情况）。INPUT 函数允许您使用正确的 SAS 日期格式“读取”这些值。最后，带有美元符号和逗号的值通过使用逗号格式转换为数值。虽然不易察觉，但以下列表中的日期是使用 MMDDYY10. 格式设置的真实 SAS 日期。

| C_num | 日期1 | 日期2 | 金额 |
|---|---|---|---|
| 123 | 10/21/1980 | 21OCT1980 | $123,000.45 |
| XYZ | 11/11/2003 | 01JAN1960 | $123 |

| 数值 | SAS日期1 | SAS日期2 | 美元金额 |
|---|---|---|---|
| 123 | 10/21/1980 | 10/21/1980 | 123000.45 |
| . | 11/11/2003 | 01/01/1960 | 123.00 |

如果您查看 SAS 日志（如下所示），您会看到一条说明，指出字符值 XYZ 无法使用数字格式读取。

```
NOTE: Invalid argument to function INPUT at line 203 column 10.
C_NUM=XYZ DATE1=11/11/2003 DATE2=01JAN1960 MONEY=$123 NUM=.
SASDATE1=11/11/2003 SASDATE2=01/01/1960 DOLLAR=123 _ERROR_=1 _N_=2
NOTE: Mathematical operations could not be performed at the following
places. The results of the operations have been set to missing
values.
Each place is given by: (Number of times) (Line):(Column).
1 at 203:10
```

为了避免 SAS 日志中的错误消息，您可以在 INPUT 函数中使用 ?? 修饰符，方式与在 INPUT 语句中使用类似。因此，如果您将问题行重写如下，SAS 日志中将不会列出任何错误。

```
INPUT (C_NUM,?? 9.);
```

### 函数：INPUTC

本组中的下两个函数（INPUTC 和 INPUTN）与 INPUT 函数类似，但有一个重要区别：它们可以在运行时分配格式。INPUTC 函数用于字符格式，而 INPUTN 函数用于数值格式。当您希望从数据本身获得的信息中选择格式时，这些函数非常有用。

**用途：** 与 INPUT 函数类似，但字符格式可以在运行时分配。

**语法：**

```
INPUTC(value, char-informat)
```

value 是字符变量或字符表达式。

char-informat 是 SAS 或用户定义的格式。

### 示例

对于这些示例，INFOR1 = "$GENDER."，INFOR2 = "$YESNO."，VALUE1 = "1"，VALUE2 = "2"（$GENDER 和 $YESNO 是用户定义的格式）。

| 函数 | 返回值 |
|---|---|
| INPUTC(VALUE1, INFOR1) | "男性" |
| INPUTC(VALUE2, INFOR2) | "是" |

## 程序 10.5：使用 INPUTC 函数在运行时指定格式

```sas
***Primary function: INPUTC
***Other functions: PUT;

proc format;
   invalue $codea
      'A' = 'Chair'
      'B' = 'Desk'
      'C' = 'Table';
   invalue $codeb
      'A' = 'Office Chair'
      'B' = 'Big Desk'
      'C' = 'Coffee Table';
   value code1 = '$codea.'
      2 = '$codeb.';
run;
```

```sas
data items;
input Year Letter : $1. @@;
length $ 12;
Item = inputc(Letter, put(Year, code.));
datalines;
1 A 1 B 2 A 1 C 2 C 2 B
;
title "Listing of Data Set ITEMS";
proc print data=items noobs;
run;
```

### 说明

在本示例中，有两组办公家具代码，由两个格式 SCODEA 和 SCODEB 描述。作为数据值读入的变量 YEAR 告诉程序使用哪个格式。如果 YEAR 等于 1，PUT (YEAR, CODE.) 的结果是字符值 "SCODEA"。如果 YEAR 是 2，PUT 函数返回 "SCODEB"。然后将此值用于 INPUTC 函数。使用 SCODEA 格式读取 "A" 会得到值 "Chair"。使用 SCODEB 格式读取 "A" 会得到值 "Office Chair"，等等。以下是数据集 ITEMS 的列表：

| 年份 | 字母 | 项目 |
| :--- | :--- | :--- |
| 1 | A | 椅子 |
| 1 | B | 书桌 |
| 2 | A | 办公椅 |
| 1 | C | 桌子 |
| 2 | C | 茶几 |
| 2 | B | 大书桌 |

