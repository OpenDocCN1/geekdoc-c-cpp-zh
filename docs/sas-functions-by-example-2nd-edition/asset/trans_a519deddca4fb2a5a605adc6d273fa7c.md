

## 从字符串中删除字符的函数

COMPBL（压缩空格）可以将多个空格替换为单个空格。COMPRESS 函数不仅可以删除空格，还可以删除字符串中您指定的任何字符。

### 函数：COMPBL

**用途：** 将所有出现的两个或多个空格替换为单个空格。这对于标准化地址和姓名特别有用，因为其中可能输入了多个空格。

**语法：** COMPBL (_character-value_)

_character-value_ 是任何 SAS 字符值。

如果之前未分配长度，则生成变量的长度将为参数的长度。

### 示例

对于这些示例，CHAR = "A C XYZ"。

| 函数 | 返回值 |
|---|---|
| COMPBL(CHAR) | "A C XYZ" |
| COMPBL("X Y Z LAST") | "X Y Z LAST" |

### 程序 1.7：使用 COMPBL 函数将多个空格转换为单个空格

```
**Primary function: COMPBL;
data squeeze;
   input #1 @1 Name $20.
          #2 @1 Address $30.
          #3 @1 City $15.
          @20 State $2.
          @25 Zip $5.;
   Name = compbl(Name);
   Address = compbl(Address);
   City = compbl(City);
datalines;
Ron Cody
99 Lazy Brook Road
Flemington NJ 08822
Bill Brown
28 Cathy Street
North City NY 11518
;
title "Listing of Data Set SQUEEZE";
proc print data=squeeze;
id Name;
var Address City State Zip;
run;
```

### 说明

地址的每一行都经过 COMPBL 函数处理，将任何两个或多个空格的序列替换为单个空格。以下是数据集 SQUEEZE 的列表：

| 姓名 | 地址 | 城市 | 州 | 邮编 |
|---|---|---|---|---|
| Ron Cody | 99 Lazy Brook Road | Flemington | NJ | 08822 |
| Bill Brown | 28 Cathy Street | North City | NY | 11518 |

### 函数：COMPRESS

**用途：** 从字符值中删除指定字符。与 `k` 修饰符一起使用时，compress 可用于保留字符值中的字符（例如数字）并删除其他所有内容。

**语法：** `COMPRESS(character-value <, 'compress-list'> <, 'modifiers'>)`

`character-value` 是任何 SAS 字符值。

`compress-list` 是您要删除的字符的可选列表。如果省略此参数，则默认要删除的字符是空格。如果包含要删除的字符列表，则仅删除这些字符（除非使用了 `'k'` 修饰符）。如果列表中未包含空格，则不会删除空格。

`modifiers` 是引用字符类的可选修饰符列表。例如，`a` 修饰符指所有大写和小写字符。以下是一些更有用的修饰符：

- a 包含所有大写和小写字母。
- d 包含所有数字。
- s 包含所有空格字符（空格、水平和垂直制表符、回车、换行和换页符）。
- i 忽略字符的大小写。
- k 保留 `compress-list` 中列出的字符或由修饰符引用的字符，而不是删除它们。
- p 包含所有标点字符。

请注意，修饰符可以是大写或小写。

如果之前未分配长度，则生成变量的长度将为第一个参数的长度。

### 示例

在以下示例中，CHAR = "A C123XYZ"。

| 函数 | 返回值 |
|---|---|
| COMPRESS("A C XYZ") | "ACXYZ" |
| COMPRESS("(908) 777-1234", " (-)") | "9087771234" |
| COMPRESS(CHAR,, 'as') | "123" |
| COMPRESS(CHAR,"0123456789") | "A C XYZ" |
| COMPRESS(CHAR, 'd') | "A C XYZ" |
| COMPRESS(CHAR,"ABC", 'd') | "XYZ" |
| COMPRESS(CHAR,, 'kd') | "123" |

### 程序 1.8：从电话号码中删除破折号和括号

```
**Primary function: COMPRESS;

data phone_number;
   input Phone $ 1-15;
   Phone1 = compress(Phone);
   Phone2 = compress(Phone, '(- )');
   Phone3 = compress(Phone,'kd');
datalines;
(908)235-4490
(201) 555-77 99
;
title 'Listing of Data Set PHONE_NUMBER';
proc print data=phone_number;
run;
```

### 说明

对于变量 PHONE1，COMPRESS 函数的第二个参数被省略；因此，仅删除空格。对于 PHONE2，左括号和右括号、破折号和空格列在第二个参数中，因此从字符值中删除了所有这些字符。最后，对于 PHONE3，使用了两个修饰符 k（保留）和 d（数字）来保留 PHONE 值中的所有数字并删除其他所有内容。请注意，第一个参数后面有两个逗号。如果只使用一个逗号，SAS 会认为您想从 PHONE 值中删除 k 和 d。尽管 PHONE2 和 PHONE3 的结果相同，但通常最好指定您想保留的内容，而不是您想删除的内容。为什么呢？假设您的原始 PHONE 值包含一些不需要的字符，例如标点符号甚至不可打印字符。使用 k 和 d 修饰符可确保结果中仅包含数字。

以下列表显示输出：
数据集 PHONE_NUMBER 的列表

| 观测值 | 电话 | 电话1 | 电话2 | 电话3 |
|---|---|---|---|---|
| 1 | (908) 235-4490 | (908) 235-4490 | 9082354490 | 9082354490 |
| 2 | (201) 555-77 99 | (201) 555-7799 | 2015557799 | 2015557799 |

## 将社会安全号码转换为数值形式

这是另一个示例，COMPRESS 函数使将标准社会安全号码（包括破折号）转换为数值变得容易。

### 程序 1.9：将社会安全号码从字符转换为数值

```
***Primary function: COMPRESS
***Other function: INPUT;
data social;
   input @1 SS_char $11.;
   @1 Mike Zdeb commal.;
   SS_numeric = input(compress(SS_char,'-'),9.);
   SS_formatted = SS_numeric;
   format SS_formatted ssn.;
datalines;
123-45-6789
001-11-1111
;
title "Listing of Data Set SOCIAL";
proc print data=social noobs;
run;
```

### 说明

COMPRESS 函数用于删除社会安全号码中的破折号，INPUT 函数执行字符到数值的转换。

应当注意的是，可以使用 comma11. 格式直接将包括破折号在内的社会安全号码读入数值变量。这一技巧由 Mike Zdeb 在 2002 年秋季布法罗的 NESUG 研讨会上揭示。在此，将变量 SS_FORMATTED 设置为等于变量 SS_NUMERIC，以便您可以看到添加 SSN. 格式的效果。（请注意，SSN. 等同于 SSN11。）该格式以适当位置的前导零和破折号打印数值，如下列表所示：

| SS_char | Mike_Zdeb | SS_numeric | SS_formatted |
|---|---|---|---|
| 123-45-6789 | 123456789 | 123456789 | 123-45-6789 |
| 001-11-1111 | 1111111 | 1111111 | 001-11-1111 |

## 统计字符串中的数字个数

该程序采用一种新颖的方法计算字符串中的数字个数。它使用 COMPRESS 函数从字符串中删除所有数字，然后用原始长度减去结果长度来进行计算。

### 程序 1.10：统计字符串中的数字个数

```
**Primary functions: COMPRESS, LENGTHN;

data count;
   input String $20.;
   Only_letters = compress(String, ,'d');
   Num_numerals = length(String) - lengthn(Only_letters);
datalines;
ABC123XYZ
XXXXXX
12345
1234X
;
title "Listing of Data Set COUNT";
proc print data=count noobs;
run;
```

### 说明

这是 COMPRESS 函数的一个有趣应用。通过计算删除数字前后字符串的长度，该程序将长度差设置为原始字符串中的数字个数。请注意使用了 LENGTH 函数而不是 LENGTHN 函数。当 COMPRESS 函数作用于第三个观测值（全为数字）时，结果为空字符串。在这种情况下，LENGTH 函数返回值 1；LENGTHN 函数返回值 0。有关详细说明，请参阅 LENGTH 和 LENGTHN 函数描述。

| 字符串 | 仅字母 | 数字个数 |
| :--- | :--- | :--- |
| ABC123XYZ | ABCXYZ | 3 |
| XXXXX | XXXXX | 0 |
| 12345 | | 5 |
| 1234X | X | 4 |

## 查找字符的函数

此类别中的函数使您可以搜索字符串中的特定字符或字符类别（例如数字）。其中一些函数还可以定位字符串中字符不满足特定规范的第一个位置。本节中的许多函数是随 SAS®9 添加的，它们提供了一些新的有用功能。

### “ANY” 函数（ANYALNUM、ANYALPHA、ANYDIGIT、ANYPUNCT、ANYSPACE、ANYUPPER 和 ANYLOWER）

由于用途相似，此组函数一起描述。这些函数返回字符值中第一个字母数字、字母、数字等的位置。请注意，除了此处介绍的函数之外，还有其他“ANY”函数；这些是最常用的

