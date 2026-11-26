

## 程序 1.58：演示 COALESCEC 函数

```
**Primary function: COALESCEC;
data first_nomissing;
length First_nomiss $ 10;
input (Name1-Name3) (: $10.);
First_nomiss = coalescec(of Name1-Name3);
datalines;
Able Baker Charlie
. . Martin
Ron . Roger
;
title "Listing of data set FIRST_MISSING";
proc print data=first_nomissing;
run;
```

### 说明

你想要在名称列表中返回第一个非缺失名称。请注意，你需要一个 LENGTH 语句来定义返回值的长度。另外，由于你使用的是 Name1-Name3，需要在列表前加上 "of"。下面是列表：

| Obs | First_nomiss | Name1 | Name2 | Name3 |
|---|---|---|---|---|
| 1 | Able | Able | Baker | Charlie |
| 2 | Martin | | | Martin |
| 3 | Ron | Ron | | Roger |

## 函数：IFC

### 用途：

根据逻辑表达式的求值结果选择一个字符值。函数的第一个参数是一个逻辑表达式，其值可以是真、假或缺失。当表达式为真时，函数返回第二个参数的值；当表达式为假时，返回第三个参数的值；如果表达式为缺失值，则返回第四个参数的值。

如果未事先定义，返回变量的长度将为 200。

### 语法：

```
IFC(logical-expression, when-true, when-false <,when-missing>)
```

logical-expression 是一个数值。

when-true 是当 logical-expression 为真时由函数返回的字符值。

when-false 是当 logical-expression 为假时由函数返回的字符值。

when-missing 是当 logical-expression 为缺失值时由函数返回的字符值。

### 示例

| 函数 | 返回值 |
|---|---|
| IFC(SCORE1>85,N1,N2) | "Great" |
| IFC(SCORE2>85,N1,N2) | "Not Great" |
| IFC(1,"ABC","DEF") | "ABC" |
| IFC(.,"ABC","DEF","GHI") | "GHI" |

## 程序 1.59：根据逻辑表达式的值使用 IFC 函数选择字符值

```
***Primary function: IFC;

data testscore;
    length Category $ 9;
    input Name : $10. Score;
    if not missing(Score) then
        Category = ifc(Score ge 90, 'Excellent','Below 90');
datalines;
Ron 99
Mike 78
Susan .
Pete 91
George 65
;
title "Listing of data set TESTSCORE";
proc print data=testscore noobs;
run;
```

### 说明

对于所有 SCORE 大于或等于 90 的观测值，该函数返回 "Excellent"。SCORE 的所有其他值都会使逻辑表达式为假，因此返回 "Below 90"。请注意，SCORE 的缺失值不会导致表达式为缺失。

以下是该程序的输出：

| 姓名 | 分数 | 类别 |
|---|---|---|
| Ron | 99 | Excellent |
| Mike | 78 | Below 90 |
| Susan | . | |
| Pete | 91 | Excellent |
| George | 65 | Below 90 |

注意：Mike Zdeb 是我的首席审稿人之一，他建议修改程序，以便在 SCORE 为缺失值时生成不同的 CATEGORY 值。请查看以下代码：

```
data testscore;
length Category $ 9;
input Name : $10. Score;
Category = ifc(Score*(Score ge 90),'Excellent','Below 90','No Score');
datalines;
```

为什么这有效？当 SCORE 为缺失值时，表达式 SCORE GE 90 为假。为了在 SCORE 为缺失值时使逻辑表达式为缺失，你可以将表达式乘以 SCORE。这样，当 SCORE 为缺失值时，逻辑表达式也为缺失（因此函数选择第四个参数）。当 SCORE 不为缺失值时会发生什么？如果它低于 90，SCORE GE 90 为假（0），零乘以 SCORE 仍为假。如果 SCORE 大于或等于 90，SCORE GE 90 为真（1），1 乘以 SCORE 为真，因为所有非缺失且不等于 0 的数值都为真。

## 函数：RANK

### 用途：

获取 ASCII（或 EBCDIC）字符的相对位置。如果你想将每个字符与一个数字关联，以便 ARRAY 下标可以指向特定字符，这将很有用。

### 语法：

RANK(letter)

letter 可以是字符串字面量或 SAS 字符变量。如果字面量或变量包含多个字符，RANK 函数返回字符串中第一个字符的排序序列。

### 示例

| 函数 | 返回值 |
|---|---|
| RANK(STRING1) | 65 |
| RANK(STRING2) | 88 |
| RANK("X") | 88 |
| RANK("a") | 97 |

## 程序 1.60：使用排序序列将纯文本转换为摩斯电码

```
***Primary function: RANK
***Other functions: LENGTHN, UPCASE, SUBSTR;

title "Morse Code Conversion Using the RANK Function";
data _null_;
   array Do_dash[26] $ 4 temporary
   ('.-','-...','-.-.','-..','.','..-.','--.','....',
   '..','.---','-.-','.-..','--','-.','---','.--.',
   '--.-','.-.','...','-','..-','...-','.--','-..-',
   '-.--','--..');

   input @1 String $80.;
   file print;
   do i = 1 to lengthn(String);
      Letter = upcase(substr(String,i,1));
      if missing(Letter) then put Letter @;
      else do;
         Num = rank(Letter) - 64;
         put Do_dash[num] ' ';
      end;
   end;
   put;
datalines;
This is a test SOS
Now is the time for all good men
;
```

### 说明

RANK 函数对大写 A 返回值 65，对 B 返回值 66，依此类推（在 ASCII 字符集中）。如果从字母 A 到 Z 的 RANK 值中减去 64，你将得到数字 1 到 26。临时数组中的每个元素都是字母表中 26 个字母的摩斯电码等效值。

DO 循环从 1 到 STRING 的长度。每个字母都转换为大写，其在字母表中的顺序由表达式 RANK (LETTER) – 64 返回。然后将此值用作 DOT_DASH 数组中的下标，并将相应的点和划系列写入输出屏幕。作为“读者练习”，此问题也可以通过使用用户定义的格式将字母表中的字母映射到摩斯电码等效值的方式优雅地解决。以下是该程序的输出：

| 使用 RANK 函数的摩斯电码转换 |
| --- |
| . - - - - . - - - - . - - - - . - - - - . - - - - . - - - - . |
| - . . . - . . . - . . . - . . . - . . . - . . . - . . . - . |
| - . . . - . . . - . . . - . . . - . . . - . . . - . . . - . |

## 函数：REPEAT

### 用途：

创建字符串的多个副本。

### 语法：

`REPEAT (character-value, n)`

`character-value` 是任何 SAS 字符值。

`n` 是重复次数。该函数的结果是原始字符串加上 `n` 次重复。因此，如果 `n` 等于 1，结果将是原始字符串的两个副本。如果你没有声明存储 REPEAT 函数结果的字符变量的长度，它将默认为 200。

### 示例

| 函数 | 返回值 |
|---|---|
| REPEAT(STRING, 1) | "ABCABC" |
| REPEAT("HELLO ", 3) | "HELLO HELLO HELLO " |
| REPEAT("*", 5) | "*****" |

## 程序 1.61：使用 REPEAT 函数为输出值加下划线

```
***Featured Function: REPEAT;

title "Demonstrating the REPEAT Function";
data _null_;
   file print;
   input String $ 50.;
   if n = 1 then put 50*"*";
   Dash = repeat("-", length(String) - 1);
   put String / Dash;
datalines;
Short line
This is a longer line
Bye
;
```

### 说明

我必须承认，我想不出一个合理的程序来演示 REPEAT 函数。前面的程序用与字符串中字符数相同的短划线数为每个字符串加下划线。由于你希望短划线行的长度与字符串相同，因此需要从长度中减去 1，请记住 REPEAT 函数的结果是原始字符串的 n + 1 个副本（原始字符串加上 n 次重复）。

使用 REPEAT 函数时，请务必始终确保已为结果字符变量定义了长度，并请记住 REPEAT 函数的结果是原始字符串的 n + 1 次重复。以下是该程序的输出：

```
Demonstrating the REPEAT Function
************************************
Short line
-------
This is a longer line
--------------------------
Bye
---
```

## 函数：REVERSE

### 用途：

反转字符值的文本顺序。

### 语法：

REVERSE(character-value)

character-value 是任何 SAS 字符值。

### 示例

| 函数 | 返回值 |
|---|---|
| REVERSE(STRING1) | "EDCBA" |
| REVERSE(STRING2) | " ZYX" |
| REVERSE("1234") | "4321" |

## 程序 1.62：使用 REVERSE 函数创建倒序书写

```
**Primary function: REVERSE;
data backwards;
   input @1 String $char10.;
   Gnirts = reverse(String);
datalines;
Ron Cody
XYZ
```

