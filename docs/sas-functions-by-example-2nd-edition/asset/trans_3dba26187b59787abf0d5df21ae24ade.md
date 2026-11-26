

数据集 VERY_FI 的列表

| ID | Answer | P | OK |
|---|---|---|---|
| 001 | ACBED | 0 | 1 |
| 002 | ABXDE | 3 | 0 |
| 003 | 12CCE | 1 | 0 |
| 004 | ABC E | 4 | 0 |

## 提取字符串部分的函数

本节描述的函数可以提取字符串的部分内容。当在等号左侧使用时，SUBSTR 函数还可用于将字符插入到现有字符串的特定位置。

### 函数：SUBSTR

**目的：** 提取字符串的一部分。当 SUBSTR 函数用于等号左侧时，它可以将指定字符放入现有字符串中。

```
SUBSTR(character-value, start <,length>)
```

`character-value` 是任何 SAS 字符值。
`start` 是字符串中的起始位置。
`length`（如果指定）是要包含在子字符串中的字符数。如果省略此参数，SUBSTR 函数将返回从起始位置到字符串末尾的所有字符。

如果之前未分配长度，则结果变量的长度将是 `character-value` 的长度。

## 示例

在这些示例中，STRING = "ABC123XYZ"。

| 函数 | 返回值 |
| :--- | :--- |
| SUBSTR(STRING,4,2) | "12" |
| SUBSTR(STRING,4) | "123XYZ" |
| SUBSTR(STRING,LENGTH(STRING)) | "Z"（字符串中的最后一个字符） |

## 程序 1.21：提取字符值的部分并创建字符变量和数值变量

```
**Primary function: SUBSTR
**Other function: INPUT;
data substring;
   input ID $1-9;
      length State $ 2;
      State = ID;
      Num = input(substr(ID,7,3),3.);
datalines;
NYXXXX123
NJ1234567
;
title 'Listing of Data Set SUBSTRING';
proc print data=substring noobs;
run;
```

## 说明

在此示例中，ID 包含州和数字信息。ID 变量的前两个字符包含州缩写，最后三个字符表示您希望用于创建数值变量的数字。一种有用且高效的技巧是用于获取州代码。由于 LENGTH 语句为 STATE 分配了长度为 2，因此将 STATE 设置等于 ID 会使 ID 的前两个字符（州代码）作为 STATE 的值。要从 ID 变量的最后 3 个字节获取数值，首先需要使用 SUBSTR 函数提取感兴趣的三个字符，然后使用 INPUT 函数执行字符到数值的转换。接下来显示数据集 SUBSTRING 的列表：

数据集 SUBSTRING 的列表

| ID | State | Num |
|---|---|---|
| NYXXXX123 | NY | 123 |
| NJ1234567 | NJ | 567 |

## 程序 1.22：无论字符串长度如何，提取字符串的最后两个字符

```
**Primary functions: LENGTH, SUBSTR;
data extract;
   input @1 String $20.;
   Last_two = substr(String,length(String)-1,2);
datalines;
ABCDE
AX12345SNY
126789
;
title "Listing of Data Set EXTRACT";
proc print data=extract noobs;
run;
```

## 说明

此程序演示了如何在字符串长度不同或未知时，一起使用 LENGTH 和 SUBSTR 函数来提取字符串的部分内容。要了解此程序的工作原理，请查看第一行数据。LENGTH 函数将返回 5，(5–1) = 4，即 STRING 中倒数第二个（次末）字符的位置。请参见以下列表：

| 字符串 | 最后两个字符 |
|---|---|
| ABCDE | DE |
| AX12345SNY | NY |
| 126789 | 89 |

## 程序 1.23：使用 SUBSTR 函数“解包”字符串

```
**Primary function: SUBSTR
**Other functions: INPUT;
data pack;
   input String $ 1-5;
   datalines;
12345
8 642
;
data unpack;
   set pack;
   array x{5};
   do j = 1 to 5;
      x[j] = input (substr(String,j),1,1.);
   end;
   drop j;
run;
title "Listing of Data Set UNPACK";
proc print data=unpack noobs;
run;
```

## 说明

有时您希望以紧凑、节省空间的方式存储一组一位数字。在此示例中，您希望存储五个一位数字。如果将每个数字存储为 8 字节数值，则每个观测值需要 40 字节的存储空间。通过将五个数字存储为 5 字节字符串，您只需要 5 字节的存储空间。但是，您需要使用 CPU 时间将字符串转换回五个数字。

关键在于使用 SUBSTR 函数，将 DO 循环的索引作为起始值。在提取每个数字时，可以使用 INPUT 函数执行字符到数值的转换。请注意，此程序中的 ARRAY 语句不包含变量列表。当省略此列表并将元素数量放在括号中时，SAS 会自动使用数组名称后跟 1 到 n 的数字，其中 n 是括号中的数字。接下来是数据集 UNPACK 的列表：

数据集 UNPACK 的列表

| 字符串 | x1 | x2 | x3 | x4 | x5 |
|---|---|---|---|---|---|
| 12345 | 1 | 2 | 3 | 4 | 5 |
| 8 642 | 8 | . | 6 | 4 | 2 |

## 函数：SUBSTR（等号左侧）

如前所述，在 SUBSTR 函数的描述中，有一种有趣且有用的用法——在等号左侧使用。

### 目的：将一个或多个字符放入现有字符串中。

### 语法：SUBSTR(character-value, start <, length>) = character-value

character-value 是任何 SAS 字符值。

start 是字符串中要放置新字符的起始位置。

length 是要放入该字符串的字符数。如果省略 length，则等号右侧的所有字符将替换 character-value 中的字符。

## 示例

在这些示例中，EXISTING = "ABCDEFGH"，NEW = "XY"。

| 函数 | 返回值 |
|---|---|
| SUBSTR(EXISTING,3,2) = NEW | EXISTING 现在为 = "ABXYEFGH" |
| SUBSTR(EXISTING,3,1) = "*" | EXISTING 现在为 = "AB*DEFGH" |

## 程序 1.24：演示在等号左侧使用 SUBSTR 函数

```
**Primary function: SUBSTR
**Other function: PUT;

data stars;
   input SBP DBP @@;
   length SBP_chk DBP_chk $ 4;
   SBP_chk = put(SBP,3.);
   DBP_chk = put(DBP,3.);
   if SBP gt 160 then substr(SBP_chk,4,1) = '* ';
   if DBP gt 90 then substr(DBP_chk,4,1) = '* ';

datalines;
120 80 180 92 200 110
;

title "Listing of data set STARS";
proc print data=stars noobs;
run;
```

## 说明

在此程序中，您希望通过在收缩压和舒张压值后放置星号来标记高值。请注意，变量 SBP_CHK 和 DBP_CHK 均由 LENGTH 语句分配了长度为 4。第四个位置需要存在，以防您想在此位置放置星号，以将值标记为异常。PUT 函数将血压数字放入相应字符变量的前 3 个字节中。然后，如果值高于指定级别，星号将放置在这些变量的第四个位置。

| SBP | DBP | SBP_chk | DBP_chk |
|---|---|---|---|
| 120 | 80 | 120 | 80 |
| 180 | 92 | 180* | 92* |
| 200 | 110 | 200* | 110* |

## 函数：SUBSTRN

目的：此函数与 SUBSTR 函数的用途相同，但具有几个附加功能。与 SUBSTR 函数不同，SUBSTRN 函数的起始位置和长度参数可以是 0 或负数而不会导致错误。特别是，如果长度为 0，该函数返回长度为 0 的字符串。在使用正则表达式函数时，这特别有用（例如，使用 PRXSUBSTR 函数时，如果未找到模式，长度参数可能为 0）。您可以在任何会使用 SUBSTR 函数的应用程序中使用 SUBSTRN 函数。0 或负数参数的效果将在以下对参数的描述中讨论。

语法：SUBSTRN(character-value, start <, length>)

character-value 是任何 SAS 字符变量。

start 是字符串中的起始位置。如果此值为非正数，则函数返回从 character-value 的第一个字符开始的子字符串（子字符串的长度将通过从 start 的值开始计数来计算）。请参见以下程序。

length 是子字符串中的字符数。如果此值为非正数（特别是 0），则函数返回长度为 0 的字符串。如果省略此参数，SUBSTRN 函数将返回从起始位置到字符串末尾的所有字符。

如果之前未分配长度，则结果变量的长度将是 character-value 的长度。

## 示例

在这些示例中，STRING = "ABCDE"。

| 函数 | 返回值 |
| :--- | :--- |
| SUBSTRN(STRING, 2, 3) | "BCD" |
| SUBSTRN(STRING, -1, 4) | "AB" |
| SUBSTRN(STRING, 4, 5) | "DE" |
| SUBSTRN(STRING, 3, 0) | 长度为 0 的字符串 |

