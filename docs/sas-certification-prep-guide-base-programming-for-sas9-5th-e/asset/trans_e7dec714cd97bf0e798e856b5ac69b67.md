

在此示例中，如果您指定第三个单词，SCAN 函数返回的单词是 NY（YN 包含一个前导空格）。

## 指定多个分隔符

使用 SCAN 函数时，您可以根据需要指定任意数量的分隔符，以正确分隔字符表达式。当您指定多个分隔符时，SAS 会将任意一个分隔符或任意组合的分隔符用作单词分隔符。例如，如果您同时将斜杠和连字符指定为分隔符，SCAN 函数会将以下文本字符串分隔为三个单词：

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_268_0.png)

SCAN 函数将两个或多个相邻的分隔符（例如下面的括号和斜杠）视为一个分隔符。此外，前导分隔符无效。

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_268_1.png)

## 默认分隔符

如果在使用 SCAN 函数时未指定分隔符，则将使用默认分隔符。默认分隔符如下：

```
blank . < ( + | & ! $ * ) ; ^ - / , %
```

## 指定变量长度

如果在将变量指定为 SCAN 函数的参数之前未为其分配长度，则该变量将被赋予第一个参数的长度。此长度对于其余变量可能过小或过大。

您可以向 DATA 步骤添加 LENGTH 语句，并为所有三个变量指定适当的长度。LENGTH 语句应放置在包含 SCAN 函数的赋值语句之前，以便 SAS 在首次遇到变量时即可指定其长度。

```
data work.newnames(drop=name);
   set cert.staff;
   length LastName FirstName $ 12;
   LastName=scan(name,1);
   FirstName=scan(name,2);
   MiddleInitial=scan(name,3);
   run;
   proc print data=newnames;
   run;
```

## 输出 14.11 Work.NewNames 的 PROC PRINT 输出（部分输出）

| Obs | ID | DOB | WageCategory | WageRate | Bonus | LastName | FirstName | Middle_Initial |
|---|---|---|---|---|---|---|---|---|
| 1 | 1351 | -4685 | S | 3392.50 | 1187.38 | Farr | Sue | |
| 2 | 161 | -5114 | S | 5093.75 | 1782.81 | Cox | Kay | B |
| 3 | 212 | -2415 | S | 1813.30 | 634.65 | Moore | Ron | |
| 4 | 2512 | -2819 | S | 1572.50 | 550.37 | Ruth | G | H |
| 5 | 2532 | -780 | H | 13.48 | 500.00 | Hobbs | Roy | |
| .... 更多观察 .... | | | | | | | | |
| 21 | 5002 | -832 | S | 5910.75 | 2068.76 | Welch | W | B |
| 22 | 5112 | -4146 | S | 4045.85 | 1416.05 | Delgado | Ed | |
| 23 | 511 | -822 | S | 4480.50 | 1568.18 | Vega | Julie | |
| 24 | 5132 | -3129 | S | 6855.90 | 2399.57 | Overby | Phil | |
| 25 | 5151 | -10209 | S | 3163.00 | 1107.05 | Coxe | Susan | |
| 26 | 1351 | -4685 | S | 3392.50 | 1187.38 | Farr | Sue | |

## SUBSTR 函数

### SUBSTR 函数概述

SUBSTR 函数从字符串中的特定位置开始提取参数的子字符串。

### 图 14.3 SUBSTR 函数

```
Features = substr(VIN, 4, 5);
```

SUBSTR 函数可用于等号的右侧或左侧，以替换字符值常量。

### 语法，SUBSTR 函数：

```
SUBSTR(argument, position <,n>)
```

- argument 指定要扫描的字符变量或表达式。
- position 是要从中开始的字符位置。
- n 指定要提取的字符数。如果省略 n，则子字符串中包含所有剩余字符。

### 示例：SUBSTR 函数

此示例始于提取值的一部分的任务。在数据集 Cert.AgencyEmp 中，临时员工的姓名存储在三个名称变量中：LastName、FirstName 和 MiddleName。

| Obs | Agency | ID | LastName | FirstName | MiddleName |
|---|---|---|---|---|---|
| 1 | Administrative Support, Inc. | F274 | CICHOCK | ELIZABETH | MARIE |
| 2 | Administrative Support, Inc. | F101 | BENINCASA | HANNAH | LEE |
| 3 | OD Consulting, Inc. | F054 | SHERE | BRIAN | THOMAS |
| 4 | New Time Temps Agency | F077 | HODNOFF | RICHARD | LEE |

但是，假设您想要修改数据集以仅存储中间姓氏的首字母而不是完整的中间姓名。为此，您必须提取中间姓名值的第一个字母，并将这些值分配给新变量 MiddleInitial。

| Obs | Agency | ID | LastName | FirstName | MiddleInitial |
|---|---|---|---|---|---|
| 1 | Administrative Support, Inc. | F274 | CICHOCK | ELIZABETH | M |
| 2 | Administrative Support, Inc. | F101 | BENINCASA | HANNAH | L |
| 3 | OD Consulting, Inc. | F054 | SHERE | BRIAN | T |
| 4 | New Time Temps Agency | F077 | HODNOFF | RICHARD | L |

使用 SUBSTR 函数，您可以提取 MiddleName 值的第一个字母以创建新变量 MiddleInitial。

您可以按如下方式编写 SUBSTR 函数：

```
substr(middlename,1,1)
```

此函数从 MiddleName 的值中提取一个字符串。要提取的字符串从位置 1 开始，包含一个字符。此函数放置在 DATA 步骤的赋值语句中。

```
data work.agencyemp; drop middlename;
set cert.agencyemp;
length MiddleInitial $ 1;
MiddleInitial=substr(middlename,1,1);
run;
proc print data=work.agencyemp;
run;
```

新变量 MiddleInitial 被赋予与 MiddleName 相同的长度。随后，MiddleName 变量从新数据集中删除。

| Obs | Agency | ID | LastName | FirstName | MiddleInitial |
|---|---|---|---|---|---|
| 1 | Administrative Support, Inc. | F274 | CICHOCK | ELIZABETH | M |
| 2 | Administrative Support, Inc. | F101 | BENINCASA | HANNAH | L |
| 3 | OD Consulting, Inc. | F054 | SHERE | BRIAN | T |
| 4 | New Time Temps Agency | F077 | HODNOFF | RICHARD | L |

如果您知道值的位置，可以使用 SUBSTR 函数从任何字符值中提取子字符串。

### 使用 SUBSTR 替换文本

SUBSTR 函数还有第二种用途。此函数也可用于替换字符变量的内容。例如，假设本地电话交换机 622 已被交换机 433 替换。您需要更新 Cert.Temp 中的字符变量 Phone 以反映此更改。

| Obs | Address | Phone |
|---|---|---|
| 1 | 65 ELM DR | 6224549 |
| 2 | 11 SUN DR | 6222251 |
| 3 | 712 HARDWICK STREET | 9974749 |
| 4 | 5372 WHITEBUD ROAD | 6970540 |
| 5 | 11 TALYN COURT | 3633618 |

... 更多观察 ...

您可以使用 SUBSTR 函数完成此修改。当用于替换变量值时，SUBSTR 函数的语法与提取子字符串的语法相同。

```
SUBSTR(argument,position,n)
```

但是，在此情况下，请注意以下事项：

- 第一个参数指定要修改其值的字符变量。
- 第二个参数指定替换开始的位置。
- 第三个参数指定要替换的字符数。如果省略 n，则替换所有剩余字符。

### SUBSTR 函数的位置

SAS 根据函数在赋值语句中的位置，使用 SUBSTR 函数来提取子字符串或修改变量的值。

当函数位于赋值语句的右侧时，函数返回请求的字符串。

```
MiddleInitial=substr(middlename,1,1);
```

但是，如果将 SUBSTR 函数放置在赋值语句的左侧，则该函数用于修改变量值。

```
substr(region,1,3)='NW';
```

当 SUBSTR 函数修改变量值时，赋值语句的右侧必须指定要放入变量的值。例如，要将名为 Test 的变量的第四和第五个字符替换为值 92，请编写以下赋值语句：

```
substr(test,4,2)='92';
```

```
Test           Test
S7381K2   ->   S7392K2
S7381K7   ->   S7392K7
```

可以使用 SUBSTR 函数替换变量 Phone 中的 622 交换机。此赋值语句指定，新交换机 433 应从字符位置 1 开始放入变量 Phone，并替换三个字符。

```
data work.temp2;
set cert.temp;
substr(phone,1,3)='433';
run;
proc print data=work.temp2;
run;
```

但是，执行此 DATA 步骤会将值 433 放入 Phone 的所有值中。

| Obs | Address | ...更多变量 | Phone |
|---|---|---|---|
| 1 | 65 ELM DR | ... | 4334549 |
| 2 | 11 SUN DR | ... | 4333251 |
| 3 | 712 HARDWICK STREET | ... | 4334749 |
| 4 | 5372 WHITEBUD ROAD | ... | 4330540 |
| 5 | 11 TALYN COURT | ... | 4333618 |
| 6 | 101 HYNERIAN DR | ... | 4336732 |
| 7 | 11 RYGEL ROAD | ... | 4332070 |
| 8 | 121 E. MOYA STREET | ... | 4333020 |
| 9 | 1905 DOCK STREET | ... | 4335303 |
| 10 | 1304 CRESCENT AVE | ... | 4331557 |

