# SAS 函数示例 第2版

## 第二版前言

难以置信，自本书第一版出版以来已过去六年多。尽管 SAS 函数的重大变化随 SAS 9 而来，但此后又向 SAS 添加了许多新函数，同时也为旧函数增加了额外功能（例如向现有函数添加了新参数）。

在本版中，我删除了关于 SAS 正则表达式的章节，并更新了关于 Perl 正则表达式的章节。我还增加了一个新章节，介绍在观测值内对值进行排序的两个 CALL 例程（CALL SORTN 和 CALL SORTC）。如您将在这些 CALL 例程的示例中看到，它们非常有用。此外，还标注了 SAS 9.2 中的新功能。

的确，SAS 拥有如此多的函数，以至于您很难决定哪些函数是必不可少的，哪些可以省略。在教授我的函数课程时，我喜欢列出我所谓的“重磅”函数——那些改变我们编程方式的函数。以下是我最喜欢的几个：

MISSING 函数接受字符或数值参数，如果参数是缺失值则返回 True，否则返回 False。我不再编写诸如下面这样的语句：

```
if Age = . then Age_group = .;
```

相反，我编写

```
if missing(Age) then Age_group = .;
```

甚至，

```
if missing(Age) then call missing (Age_group);
```

还有其他几个函数也值得一提：带有诸如 'kd' 之类修饰符的 COMPRESS 函数也是我最喜欢的函数之一（请参阅第 1 章中该函数的一些示例）。INTNX 函数的 SAMEDAY 参数为该函数增加了巨大的功能（连同新的 HOLIDAY 函数）。我还建议所有学生使用三个 FIND 函数（FIND、FINDC 和 FINDW）来代替较旧的 INDEX 函数。我曾经认为连接函数不太有用；我已经改变了这一看法。我经常使用它们。

希望您能在这本书中找到自己喜欢的函数。

Ron Cody
2010 年冬季

## 第一版前言

SAS 函数提供了 SAS 的真正威力中的一部分。本书涵盖了近两百个最常用、最有用的函数和 CALL 例程——我并未试图描述每一个函数。与仅描述 SAS 函数的 SAS 语言手册或其他参考资料不同，本书向您展示了函数及其一个或多个使用示例。这些示例是完整的可运行程序。有时，示例演示函数的常见用法；在其他时候，用法并非传统，但仍然非常实用。一些示例展示了如何将多个函数组合使用以产生所需结果。

本书还包含对资深 SAS 用户有用的信息。例如，SAS 现在支持 Perl 正则表达式。此外，旧函数（例如 COMPRESS 和 SCAN）已添加了新参数，以增强其有用性。

SAS 的优势之一在于其处理字符数据的能力。您将在本书中找到大量字符处理示例。例如，有完整的程序使用函数组合（包括 SPEDIS（拼写距离）函数）来执行“模糊匹配”。

对于统计学倾向的读者，本书包含执行蒙特卡洛模拟的随机数函数示例，包括使用 SAS 输出传递系统 (ODS) 从过程捕获值到 SAS 数据集。

我决定沿用最新版 *_SAS OnlineDoc_* 中描述的相同函数类别。由于某些函数除了其类别所描述的明显用途之外，还有其他重要用途，因此我提供了两个列表，以便您按名称和按程序查找函数。还有一个包含函数和任务的传统索引。注意：本书中参数的表述可能与 *_SAS OnlineDoc_* 中参数的表述不同。

除了对 Base SAS 函数进行近乎完整的描述之外，我还提供了希望您在日常 Base SAS 任务中能用到的程序。其中几个更有用的示例也以 SAS 宏的形式呈现。本书中的所有程序均可从此书的作者页面下载，网址为 **support.sas.com/authors**。这些程序可以直接使用，也可以修改以适应您的特定应用。





顺便说一句，这是我在 sabbatical 假期期间写的第一本书。事实上，这也是我第一次休 sabbatical 假期。我非常享受写这本书的过程，尽管我被“迫”去维尔京戈达和意大利（基安蒂地区的一座别墅）进行研究旅行。喝了几瓶好酒之后，我才能想出一些有趣的例子加入这本书。

## Acknowledgments

我不认为有多少人会阅读致谢部分——这真是太遗憾了。尽管本书封面上只有一个名字，我的名字，但出版一本书确实需要一个团队。首先，我有一支评审团队，有些来自 SAS，另一些则是与 SAS 无关的朋友和同事。这个团队的部分成员只负责一两章——另一些人则从头到尾通读了全书。评审一本书，并且做好，是一项巨大的工作。我不确定为什么所有这些人都自愿做这件事，但我对他们极为感激。事实上，几位评审员评审过我的好几本书——而且他们还乐此不疲地回来！因此，我由衷感谢地承认我的评审团队的以下成员：

- Mike Zdeb, Paul Grant, Jason Secosky, Kurt Jones, Scott McElroy, Charley Mullin, Kathy Passarella, Kent Reeve, Russ Tyndall, and Sally Walczak

接下来，没有一本好书的出版能离开一位优秀的编辑，而我有一位出色的编辑。John West 太棒了。他总是积极乐观，让我的工作轻松了许多。他还得到了许多其他专家的协助，即：

- Joel Byrd，文稿编辑
- Candy Farrell，技术出版专员
- Shelly Goodin，市场
- Stacey Hamilton，市场
- Patrice Cherry，设计师 - 封面
- Jennifer Dilley，设计师 - 封底
- Mary Beth Steinbach，执行编辑

最后，就像许多小说作者喜欢做的那样，我也想感谢我妻子在写作项目中的支持。谢谢，Jan。

## 简介：SAS 函数和 CALL 例程简述

如果你编写过任何 SAS 程序，可能已经使用过多个函数，并对函数的功能有直观的了解。SAS 函数对值进行计算或操作，并返回一个单一值。例如，MONTH 函数从 SAS 日期中计算年份中的月份；ROUND 函数可以对数值进行四舍五入；TODAY 函数返回当前日期。

SAS 函数的形式是函数名，后跟一组括号。这些括号中通常有一个或多个参数。（某些函数，如 TODAY，不带参数，但你仍然需要在函数名后加上左括号和右括号，以告诉 SAS 你指的是 TODAY 函数，而不是名为 TODAY 的变量。）这些参数提供函数返回结果所需的信息。例如，语句 DAY_OF_WEEK = WEEKDAY(DATE) ; 从 SAS 日期中计算星期几，并将其赋给变量 DAY_OF_WEEK。与所有其他 SAS 函数一样，此函数返回一个单一值，该值要么赋给变量，要么在 SAS 表达式中使用。

最后，大多数 SAS 函数的参数可以是变量名、常量（如果需要字符参数，常量必须用单引号或双引号括起来），或表达式（表达式中也可能包含其他函数）。

CALL 例程与 SAS 函数有一些相似之处，因为它们通常执行类似的操作。但是，存在一些重要的区别。CALL 例程不用于赋值语句。相反，它们作为 SAS 语句独立存在。CALL 例程中的多个参数可以由例程赋予新值。例如，语句 CALL SCAN(string, n, position, length) ; 返回字符串中第 n 个“单词”的位置和长度。另一方面，SCAN 函数只返回一个单一值——字符串中的第 n 个单词。事实上，使用 CALL 例程而不是函数的主要原因是为了在单个语句中获取多个值。

本书中的函数和 CALL 例程按类别和主题排列。例如，在第 1 章“字符函数”中，有“查找字符的函数”或“从字符串中删除前导和尾随空格的函数”等主题。作者希望，这种排列方式（与字母顺序相反）能让你更快地找到所需的函数。

## 第 1 章 字符函数

### 简介 3

### 更改字符大小写的函数 5
- UPCASE 6
- LOWERCASE 7
- PROPCASE 9

### 从字符串中删除字符的函数 11
- COMPBL 11
- COMPRESS 12

### 查找字符的函数 16
- ANYALNUM 17
- NOTLOWER 30
- ANYALPHA 18
- FIND 32
- ANYDIGIT 19
- FINDC 34
- ANYPUNCT 20
- FINDW 39
- ANYSPACE 21
- INDEX 42
- ANYUPPER 22
- INDEXC 42
- ANYLOWER 23
- VERIFY 44
- NOTALNUM 26
- NOTALPHA 27
- NOTDIGIT 28
- NOTUPPER 29

### 提取字符串部分的函数 46
- SUBSTR 46
- SUBSTRN 52
- CHAR 54
- FIRST 55

### 连接两个或多个字符串的函数 57
- CALL CATS 58
- CATS 63
- CALL CATT 59
- CATT 64
- CALL CATX 60
- CATX 65
- CAT 62
- CATQ 66

### 从字符串中删除空格的函数 70
- LEFT 70
- TRIMN 75
- RIGHT 72
- STRIP 77
- TRIM 73

### 比较字符串的函数（精确和“模糊”比较） 78
- COMPARE 78
- COMPLEV 84
- CALL COMPCOST 81
- SOUNDEX 89
- COMPGED 82
- SPEDIS 92

### 将字符串分为“单词”的函数 97
- SCAN 97
- CALL SCAN 102

### 替换字符串中字母或单词的函数 106
- TRANSLATE 106
- TRANWRD 109

### 计算字符串长度的函数 111
- LENGTH 111
- LENGTHC 112
- LENGTHM 112
- LENGTHN 113

### 计算字符串中字母或子字符串数量的函数 114
- COUNT 114
- COUNTC 116
- COUNTW 118

### 其他字符串函数 121
- CHOOSEC 121
- CHOOSEN 123
- MISSING 125
- COALESCEC 128
- IFC 129
- RANK 132
- REPEAT 133
- REVERSE 135
- NLITERAL 136
- NVALID 138

### 简介

SAS 的一大优势在于其处理字符数据的能力。SAS 字符函数对此至关重要。本章中的函数和 CALL 例程集合使你能够对各种字符数据进行广泛操作。

随着 SAS®9 的推出，函数数量大大增加（尤其是字符函数）。此外，许多新的字符函数包含引用字符类（如所有数字或所有标点符号）的参数，使它们功能更加强大。

阅读本章后，你还会想要复习下一章关于 Perl 正则表达式的内容，这是处理字符数据的另一种方式。

在深入字符函数领域之前，了解 SAS 如何存储字符数据以及字符变量的长度如何分配非常重要。

### 字符变量的存储长度

在 DATA 步骤的编译阶段，SAS 变量被确定为字符型或数值型，SAS 字符变量的存储长度被确定，并且 SAS 数据集的描述部分被写入。以下程序将帮助你了解字符存储长度是如何确定的：

### 程序 1.1：SAS 如何确定字符变量的存储长度

```
data example;
   input Group $
         @10 String $3.;
   Left = 'x ';   * x and 4 blanks;
   Right = ' x';  * 4 blanks and x;
   Sub = substr(Group,1,2);
   Rep = repeat(Group,1);
datalines;
   ABCDEFGH 123
   XXXX      4
   YY        5
;
```

### 说明

本程序的目的不是演示 SAS 字符函数。这就是为什么本程序中的函数没有像本书中所有其他程序那样以 **粗体** 打印。让我们来看看此 DATA 步骤中创建的每个字符变量。要查看数据集 EXAMPLE1 中每个变量的存储长度，让我们运行 PROC CONTENTS。以下是程序：

### 程序 1.2：运行 PROC CONTENTS 以确定存储长度

```
title "PROC CONTENTS for Data Set EXAMPLE1";
proc contents data=example1 varnum;
run;
```

VARNUM 选项要求变量按其在 SAS 数据集中出现的顺序排列，而不是默认的字母顺序。输出如下：

| # | 变量 | 类型 | 长度 |
|---|---|---|---|
| 1 | Group | 字符 | 8 |
| 2 | String | 字符 | 3 |
| 3 | Left | 字符 | 5 |
| 4 | Right | 字符 | 5 |
| 5 | Sub | 字符 | 8 |
| 6 | Rep | 字符 | 200 |

首先，GROUP 使用列表输入读取。未使用任何格式，因此 SAS 会将变量的默认长度设为 8。由于 STRING 使用格式读取，长度设为格式宽度 3。LEFT 和 RIGHT 都是通过赋值语句创建的。因此，这两个变量的长度等于引号之间的字符数。在本程序中，使用单引号创建 LEFT 和 RIGHT。如果使用双引号，程序将产生相同的结果。在大多数情况下，你可以使用单引号或双引号来创建字符常量。请注意，如果变量在 DATA 步骤中出现多次，其长度由对该变量的**第一**次引用决定。

例如，初学 SAS 的程序员经常会在诸如下面的语句中遇到麻烦：

```
if Sex = 1 then Gender = 'Male';
else if Sex = 2 then Gender = 'Female';
```





## 改变字符大小写的函数

The length of GENDER in the two previous lines is 4, since the statement in which the variable first appears defines its length.

There are several ways to make sure a character variable is assigned the proper length. Probably the best way is to use a LENGTH statement. So, if you precede the two previous lines with the statement:

```
length Gender $ 6;
```

the length of GENDER will be 6, not 4. Some lazy programmers will "cheat" by adding two blanks after MALE in the assignment statement (me, never!). Another trick is to place the line for FEMALE first.

So, continuing on to the last two variables. You see a length of 8 for the variable SUB. As you will see later in this chapter, the SUBSTR (substring) function can extract some or all of one string and assign the result to a new variable. Since SAS has to determine variable lengths in the compile stage and since the SUBSTR arguments that define the starting point and the length of the substring could possibly be determined in the execution stage (from data values, for example), SAS does the logical thing: it gives the variable defined by the SUBSTR function the longest length it could possibly need—the length of the string from which you are taking the substring.

Finally, the variable REP is created by using the REPEAT function. As you will find out later in this chapter, the REPEAT function takes a string and repeats it as many times as directed by the second argument to the function. Using the same logic as the SUBSTR function, since the length of REP is determined in the compile stage and since the number of repetitions could vary, SAS gives it a default length of 200. A note of historical interest: Prior to SAS 7, the maximum length of character variables was 200. With the coming of SAS 7, the maximum length of character variables was increased to 32,767. SAS made a very wise decision to leave the default length at 200 for situations such as the REPEAT function described here. The take-home message is that you should always be sure that you know the storage lengths of your character variables.

Two old functions, UPCASE and LOWCASE, change the case of characters. As of SAS®9, a new function, PROPCASE (proper case), capitalizes the first letter of each word.

### Function: UPCASE

**Purpose:** To change all letters to uppercase.

**Note:** The corresponding function LOWCASE changes uppercase to lowercase.

### Syntax: UPCASE (character-value)

character-value is any SAS character value.

If a length has not been previously assigned, the length of the resulting variable will be the length of the argument.

### Examples

For these examples, CHAR = "ABCxyz".

| Function | Returns |
|---|---|
| UPCASE (CHAR) | "ABCXYZ" |
| UPCASE ("al$m?") | "AL$M?" |

### Program 1.3: Changing lowercase to uppercase for all character variables in a data set

```
***Primary function: UPCASE
**Other function: DIM;
data mixed;
  length a b c d e $ 1;
  input a b c d e x y;
datalines;
M F P P D 1 2
m f m f M 3 4
;
data upper;
  set mixed;
  array all_c[*] _character_;
  do i = 1 to dim(all_c);
    all_c[i] = upcase(all_c[i]);
  end;
  drop i;
run;
```

```
title 'Listing of Data Set UPPER';
proc print data=upper noobs;
run;
```

### Explanation

Remember that uppercase and lowercase values are represented by different internal codes, so if you are testing for a value such as Y for a variable and the actual value is y, you will not get a match. Therefore, it is often useful to convert all character values to either uppercase or lowercase before doing your logical comparisons. In this program, _CHARACTER_ was used in the array statement to represent all the character variables in the data set MIXED. Inspection of the following listing verifies that all lowercase values were changed to uppercase.

| | | | | | | |
|---|---|---|---|---|---|---|
| Listing of Data Set UPPER | | | | | | |
| a | b | c | d | e | x | y |
| M | F | P | P | D | 1 | 2 |
| M | F | M | F | M | 3 | 4 |

### Function: LOWCASE

**Purpose:** To change all letters to lowercase.

**Syntax:** `LOWCASE (character-value)`

character-value is any SAS character value.

**Note:** The corresponding function UPCASE changes lowercase to uppercase.

If a length has not been previously assigned, the length of the resulting variable will be the length of the argument.

### Examples

For these examples, CHAR = "ABCxyz" .

| Function | Returns |
|---|---|
| LOWCASE (CHAR) | "abcxyz" |
| LOWCASE ("A1&M?") | "a1&m?" |

### Program 1.4: Program to demonstrate the LOWCASE function

```
***Primary function: LOWCASE;

data wt;
   Input ID : $3. Unit : $1. Weight;
   Unit = lowcase(Unit);
   if Unit eq 'k' then Wt_lbs = 2.2*Weight;
   else if Unit = 'l' then Wt_lbs = Weight;
datalines;
001 k 100
002 K 101
003 L 201
004 l 166
;
title "Listing of Data Set WT";
proc print data=wt noobs;
run;
```

### Explanation

This program demonstrates a common problem—dealing with character data in mixed case. Here you see that the values of the variable Unit are sometimes in uppercase and sometimes in lowercase. A simple way to solve this problem is to use the LOWCASE function to ensure that all values of Unit will be in lowercase.

You could also have used the UPCASE function to convert all the Unit values to uppercase.

Note: If you have mixed case data, you can use the $UPCASE informat to convert the values to uppercase as they are being read. There is no corresponding $LOWCASE informat.

The remainder of the program is straightforward: after you convert all the values of Unit to lowercase, you only have to check for lowercase k's and l's to determine whether you need to multiply the Weight value by 2.2 or not. The following listing shows that this program worked as desired (the variables Unit and Weight would normally be dropped in a program like this):

Listing of Data Set WT

| ID | Unit | Weight | Wt_lbs |
|---|---|---|---|
| 001 | k | 100 | 220.0 |
| 002 | k | 101 | 222.2 |
| 003 | l | 201 | 201.0 |
| 004 | l | 166 | 166.0 |

### Function: PROPCASE

**Purpose:** To capitalize the first letter of each word in a string.

**Syntax:** `PROPCASE(character-value <,delimiters>)`

character-value is any SAS character value.

Delimiters An optional list of word delimiters. The default delimiters are blanks, forward slash, hyphen, open parenthesis, period, and tab.

If a length has not been previously assigned, the length of the resulting variable will be the length of the argument.

### Examples

For these examples, CHAR = "ABCxyz".

| Function | Returns |
| :--- | :--- |
| PROPCASE (CHAR) | "ABCxyz" |
| PROPCASE ("a1&m?") | "A1&m?" |
| PROPCASE ("mr. george w. bush") | "Mr. George W. Bush" |
| PROPCASE ("l'oeuf") | "L'oeuf ("the egg" in French)" |
| PROPCASE ("l'oeuf"," ") | "L'Oeuf" |

Note: It seems useful to use both blanks and single quotes as delimiters since you would like names such as D'Allesandro to have an uppercase letter following the single quote.

### Program 1.5: Capitalizing the first letter of each word in a string

```
***Primary function: PROPCASE;

data proper;
   input Name $20.;
   Name = propcase(Name);
datalines;
ronald cody
THomas eDISON
albert einstein
;
```

```
title "Listing of Data Set PROPER";
proc print data=proper noobs;
run;
```

### Explanation

In this program, you use the PROPCASE function to capitalize the first letter of the first and last names. Here is the listing:

| Name |
| --- |
| Ronald Cody |
| Thomas Edison |
| Albert Einstein |

### Program 1.6: Program to capitalize the first letter of each word in a string

```
***First and last name are two separate variables;
data proper;
   informat First Last $30.;
   input First Last;
   length Name $ 60;
   Name = catx(' ', First, Last);
   Name = propcase(Name);
datalines;
ronald cody
THOMAS eDISON
albert einstein
;
title "Listing of Data Set PROPER";
proc print data=proper noobs;
run;
```

### Explanation

In this program, the first and last names are stored in separate variables and you want a new variable (NAME) that contains both first and last name (in proper case).

The CATX function is used to concatenate the first and last name with a blank as the separator character. The PROPCASE function is then used to capitalize each name. The listing is identical to the preceding listing.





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



常见项（有关完整列表，请参阅知识库中的产品文档，网址为 http://support.sas.com/documentation）。

需要注意的是，可能需要将 TRIM 函数（或 STRIP 函数）与 "ANY" 以及尤其是 "NOT" 函数一起使用，因为前导或尾随空格可能会影响结果。例如，如果 X = "ABC "（ABC 后跟三个空格），Y = NOTALPHA(X)（返回 X 中第一个不是字母的字符的位置）将为 4，即第一个尾随空格的位置。因此，您可能希望像这样常规使用 TRIM（或 STRIP）：

```
Y = NOTALPHA(TRIM(X)) ;
```

请注意，有一组类似的函数（NOTALPHA、NOTDIGIT 等）的工作方式相似，并将在下一节中一起描述。一个程序示例紧随这些七个函数的描述之后。

## 函数：ANYALNUM

用途：定位首个出现的字母数字字符（任何大写或小写字母或数字）并返回其位置。如果未找到，该函数返回 0。使用可选参数，此函数可以从字符串中的任何位置开始搜索，并且如果需要，也可以从右向左搜索。

语法：ANYALNUM(character-value <,start>)

character-value 是任何 SAS 字符值。

start 是可选参数，用于指定开始搜索的字符串位置。如果省略，搜索从字符串开头开始。如果非零，搜索将从字符串中数字的绝对值对应的位置开始（从字符串最左侧位置开始计数）。如果 start 值为正，搜索从左向右进行；如果值为负，搜索从右向左进行。负值大于字符串长度会导致从字符串末尾开始从右向左扫描。如果 start 的值是大于字符串长度的正数，或者为 0，该函数返回 0。

### 示例

对于这些示例，STRING = "ABC 123 ?xyz_n"。

| 函数 | 返回值 |
|---|---|
| ANYALNUM(STRING) | 1（"A" 的位置） |
| ANYALNUM("???$§%") | 0（没有字母数字字符） |
| ANYALNUM(STRING, 5) | 5（"1" 的位置） |
| ANYALNUM(STRING, -4) | 3（"C" 的位置） |
| ANYALNUM(STRING, 6) | 6（"2" 的位置） |

## 函数：ANYALPHA

用途：定位首个出现的字母字符（任何大写或小写字母）并返回其位置。如果未找到，该函数返回 0。使用可选参数，此函数可以从字符串中的任何位置开始搜索，并且如果需要，也可以从右向左搜索。

### 语法：

```
ANYALPHA(character-value <,start>)
```

character-value 是任何 SAS 字符值。

start 是可选参数，用于指定开始搜索的字符串位置。如果省略，搜索从字符串开头开始。如果非零，搜索将从字符串中数字的绝对值对应的位置开始（从字符串最左侧位置开始计数）。如果 start 值为正，搜索从左向右进行；如果值为负，搜索从右向左进行。负值大于字符串长度会导致从字符串末尾开始从右向左扫描。如果 start 的值是大于字符串长度的正数，或者为 0，该函数返回 0。

### 示例

对于这些示例，STRING = "ABC 123 ?xyz_n"。

| 函数 | 返回值 |
| :--- | :--- |
| ANYALPHA(STRING) | 1（"A" 的位置） |
| ANYALPHA ("??$%&") | 0（没有字母字符） |
| ANYALPHA (STRING, 5) | 10（"x" 的位置） |
| ANYALPHA (STRING, -4) | 3（"C" 的位置） |
| ANYALPHA (STRING, 6) | 10（"x" 的位置） |

## 函数：ANYDIGIT

用途：定位首个出现的数字字符并返回其位置。如果未找到，该函数返回 0。使用可选参数，此函数可以从字符串中的任何位置开始搜索，并且如果需要，也可以从右向左搜索。

语法：ANYDIGIT(character-value <,start>)

character-value 是任何 SAS 字符值。

start 是可选参数，用于指定开始搜索的字符串位置。如果省略，搜索从字符串开头开始。如果非零，搜索将从字符串中数字的绝对值对应的位置开始（从字符串最左侧位置开始计数）。如果 start 值为正，搜索从左向右进行；如果值为负，搜索从右向左进行。负值大于字符串长度会导致从字符串末尾开始从右向左扫描。如果 start 的值是大于字符串长度的正数，或者为 0，该函数返回 0。

### 示例

对于这些示例，STRING = "ABC 123 ?xyz_n-"。

| 函数 | 返回值 |
|---|---|
| ANYDIGIT(STRING) | 5（"1" 的位置） |
| ANYDIGIT("???$%%") | 0（没有数字） |
| ANYDIGIT(STRING, 5) | 5（"1" 的位置） |
| ANYDIGIT(STRING, -4) | 0（位置 4 到 1 之间没有数字） |
| ANYDIGIT(STRING, 6) | 6（"2" 的位置） |

## 函数：ANYPUNCT

**用途：** 定位首个出现的标点字符并返回其位置。如果未找到，该函数返回 0。使用可选参数，此函数可以从字符串中的任何位置开始搜索，并且如果需要，也可以从右向左搜索。

在 ASCII 字符集中，以下字符被视为标点：

```
! " # $ % & ' ( ) * + , - . / : ;
< = > ? @ [ \ ] ^ _ ` { | } ~
```

### 语法：

```
ANYPUNCT(character-value <,start>)
```

character-value 是任何 SAS 字符值。

start 是可选参数，用于指定开始搜索的字符串位置。如果省略，搜索从字符串开头开始。如果非零，搜索将从字符串中数字的绝对值对应的位置开始（从字符串最左侧位置开始计数）。如果 start 值为正，搜索从左向右进行；如果值为负，搜索从右向左进行。负值大于字符串长度会导致从字符串末尾开始从右向左扫描。如果 start 的值是大于字符串长度的正数，或者为 0，该函数返回 0。

### 示例

对于这些示例，STRING = "A!C 123 ?xyz_n"。

| 函数 | 返回值 |
| :--- | :--- |
| ANYPUNCT(STRING) | 2（"!" 的位置） |
| ANYPUNCT ("??$%%") | 1（"?" 的位置） |
| ANYPUNCT (STRING, 5) | 9（"?" 的位置） |
| ANYPUNCT (STRING, -4) | 2（从位置 4 开始向左，"!" 的位置） |
| ANYPUNCT (STRING, -3) | 2（从位置 3 开始向左，"!" 的位置） |

## 函数：ANYSPACE

用途：定位首个出现的空白字符（空格、水平或垂直制表符、回车、换行和换页符）并返回其位置。如果未找到，该函数返回 0。使用可选参数，此函数可以从字符串中的任何位置开始搜索，并且如果需要，也可以从右向左搜索。

### 语法：ANYSPACE(character-value <,start>)

character-value 是任何 SAS 字符值。

start 是可选参数，用于指定开始搜索的字符串位置。如果省略，搜索从字符串开头开始。如果非零，搜索将从字符串中数字的绝对值对应的位置开始（从字符串最左侧位置开始计数）。如果 start 值为正，搜索从左向右进行；如果值为负，搜索从右向左进行。负值大于字符串长度会导致从字符串末尾开始从右向左扫描。如果 start 的值是大于字符串长度的正数，或者为 0，该函数返回 0。

### 示例

对于这些示例，STRING = "ABC 123 ?xyz_n"。





| 函数 | 返回值 |
|---|---|
| ANYSPACE(STRING) | 4（第一个空格的位置） |
| ANYSPACE("???$$%%") | 0（无空格） |
| ANYSPACE(STRING, 5) | 8（第二个空格的位置） |
| ANYSPACE(STRING, -4) | 4（第一个空格的位置） |

## Function: ANYUPPER

Purpose: 定位大写字母首次出现的位置并返回其位置。如果未找到，则该函数返回 0。使用可选参数，此函数可以从字符串中的任何位置开始搜索，并且如果需要，也可以从右向左搜索。

## Syntax: ANYUPPER(character-value <,start>)

character-value 是任何 SAS 字符值。

start 是一个可选参数，用于指定开始搜索的字符串位置。如果省略，则搜索从字符串开头开始。如果非零，则搜索从字符串中数字的绝对值对应的位置开始（从字符串最左侧位置开始计数）。如果 start 值为正，则搜索从左向右进行；如果值为负，则搜索从右向左进行。如果负值大于字符串长度，则从字符串末尾开始从右向左扫描。如果 start 的值是大于字符串长度的正数，或者为 0，则该函数返回 0。

## Examples

对于这些示例，STRING = "abcABC123"。

| 函数 | 返回值 |
|---|---|
| ANYUPPER(STRING) | 4（"A" 的位置） |
| ANYUPPER("abc123") | 0（无大写字符） |
| ANYUPPER(STRING, 5) | 5（"B" 的位置） |
| ANYUPPER(STRING, -9) | 6（"C" 的位置） |

## Function: ANYLOWER

**Purpose:** 定位小写字母首次出现的位置并返回其位置。如果未找到，则该函数返回 0。使用可选参数，此函数可以从字符串中的任何位置开始搜索，并且如果需要，也可以从右向左搜索。

**Syntax:** `ANYLOWER(character-value <,start>)`

`character-value` 是任何 SAS 字符值。

`start` 是一个可选参数，用于指定开始搜索的字符串位置。如果省略，则搜索从字符串开头开始。如果非零，则搜索从字符串中数字的绝对值对应的位置开始（从字符串最左侧位置开始计数）。如果 start 值为正，则搜索从左向右进行；如果值为负，则搜索从右向左进行。如果负值大于字符串长度，则从字符串末尾开始从右向左扫描。如果 `start` 的值是大于字符串长度的正数，或者为 0，则该函数返回 0。

## Examples

对于这些示例，`STRING = "abcABC123"`。

| 函数 | 返回值 |
|---|---|
| ANYLOWER(STRING) | 1（"a" 的位置） |
| ANYLOWER("ABC123") | 0（无小写字符） |
| ANYLOWER(STRING, 3) | 3（"c" 的位置） |
| ANYLOWER(STRING, -9) | 3（"c" 的位置） |

## Program 1.11: Demonstrating the "ANY" character functions

```
**Primary functions: ANYALNUM, ANYALPHA, ANYDIGIT, ANYPUNCT, ANYSPACE, ANYUPPER, and ANYLOWER;

data anywhere;
   input String $char20.;
   Alpha_num = anyalnum(String);
   Alpha_num_9 = anyalnum(String,-999 );
   Alpha = anyalpha(String);
   Alpha_5 = anyalpha(String,-5);
   Digit = anydigit(String);
   Digit_9 = anydigit(String,-999 );
   Punct = anypunct(String);
   Space = anyspace(String);
   Up = anyupper(String);
   Low = anylower(String);

datalines;
Once upon a time 123
HELP!
987654321
UPPER and lower
;
title "Listing of Data Set ANYWHERE";
proc print data=anywhere noobs heading=h;
run;
```

### Explanation

这些 "ANY" 函数的工作方式相似，唯一的区别在于它们搜索的字符值类型不同。使用起始值为 -999 的两条语句演示了一种从右向左搜索的简单方法，而无需知道字符串的长度（假设您没有任何长度超过 999 的字符串，在这种情况下可以选择更大的数字）。ANYALPHA 和 ANYDIGIT 等函数对于从字符串中提取值非常有用，特别是在数字或字母的位置不固定时。使用此组函数的替代方法是使用 Perl 正则表达式。有关正则表达式的完整讨论，请参见以下章节。请注意，在以下列表中，第二行和第三行的第一个空格位置分别为 6 和 10。这些是每个字符串中第一个尾随空格的位置（请记住 STRING 的长度为 20）。

**数据集 ANYWHERE 的列表**

| String | Alpha_num | Alpha_num_9 | Alpha | Alpha_5 | Digit | Digit_9 | Punct | Space | Up | Low |
|---|---|---|---|---|---|---|---|---|---|---|
| Once upon a time 123 | 1 | 20 | 1 | 4 | 18 | 20 | 0 | 5 | 1 | 2 |
| HELP! | 1 | 4 | 1 | 4 | 0 | 0 | 5 | 6 | 1 | 0 |
| 987654321 | 1 | 9 | 0 | 0 | 1 | 9 | 0 | 10 | 0 | 0 |
| UPPER and lower | 1 | 15 | 1 | 5 | 0 | 0 | 0 | 6 | 1 | 7 |

## Program 1.12: Using the functions ANYDIGIT and ANYSPACE to find the first number in a string

```
***Primary functions: ANYDIGIT and ANYSPACE
***Other functions: INPUT and SUBSTR;

data search_num;
   input String $60.;
   Start = anydigit(String);
   End = anyspace(String,Start);
   If Start;
   Num = input(substr(String,Start,End-Start),9.);
datalines;
This line has a 56 in it
two numbers 123 and 456 in this line
No digits here
;
title "Listing of Data Set SEARCH_NUM";
proc print data=search_num noobs;
run;
```

### Explanation

该程序识别包含数值（后跟一个或多个空格）的任何数据行中的第一个数字。ANYDIGIT 函数确定数字的第一个数字的位置，ANYSPACE 函数搜索数字后的第一个空格（此搜索的起始位置是第一个数字的位置）。SUBSTR 函数提取数字（从 START 的值开始，长度由 END 与 START 的差值确定）。最后，INPUT 函数执行字符到数值的转换。如果需要，您也可以将语句 IF START 写为 IF START GT 0。但是，任何非零或非缺失的数值都被视为“真”。以下列表显示该程序按预期工作。

**数据集 SEARCH_NUM 的列表**

| String | Start | End | Num |
|---|---|---|---|
| This line has a 56 in it | 17 | 19 | 56 |
| two numbers 123 and 456 in this line | 13 | 16 | 123 |
| No digits here | 0 | 0 | . |

## The "NOT" Functions (NOTALNUM, NOTALPHA, NOTDIGIT, NOTUPPER and NOTLOWER)

此组函数与 "ANY" 函数（例如 ANYALNUM、ANYALPHA 等）类似，不同之处在于这些函数返回不是特定值（字母数字、字符、数字或大写字符）的第一个字符值的位置。请注意，这不是 "NOT" 函数的完整列表。有关完整列表，请参见 Knowledge Base 中的 Product Documentation，网址为 http://support.sas.com/documentation。

与 "ANY" 函数一样，有一个可选参数用于指定搜索的起始位置和搜索方向。

### Function: NOTALNUM

Purpose: 确定字符串中不是字母数字（任何大写或小写字母或数字）的第一个字符的位置。如果未找到，则该函数返回 0。使用可选参数，此函数可以从字符串中的任何位置开始搜索，并且如果需要，也可以从右向左搜索。

### Syntax: NOTALNUM(character-value <,start>)

character-value 是任何 SAS 字符值。

start 是一个可选参数，用于指定开始搜索的字符串位置。如果省略，则搜索从字符串开头开始。如果非零，则搜索从字符串中数字的绝对值对应的位置开始（从字符串最左侧位置开始计数）。如果 start 值为正，则搜索从左向右进行；如果值为负，则搜索从右向左进行。如果负值大于字符串长度，则从字符串末尾开始从右向左扫描。如果 start 的值是大于字符串长度的正数，或者为 0，则该函数返回 0。

### Examples

对于这些示例，STRING = "ABC 123 ?xyz_n"。

| 函数 | 返回值 |
|---|---|
| NOTALNUM(STRING) | 4（第一个空格的位置） |
| NOTALNUM("Testing123") | 0（全部为字母数字值） |
| NOTALNUM("???$$%%") | 1（"?" 的位置） |
| NOTALNUM(STRING, 5) | 8（第二个空格的位置） |
| NOTALNUM(STRING, -6) | 4（第一个空格的位置） |
| NOTALNUM(STRING, 8) | 9（"?" 的位置） |

### Function: NOTALPHA

Purpose: 确定字符串中不是大写或小写字母（字母字符）的第一个字符的位置。如果未找到，则该函数返回 0。使用可选参数，此函数可以从字符串中的任何位置开始搜索，并且如果需要，也可以从右向左搜索。

### Syntax: NOTALPHA(character-value <,start>)

character-value 是任何 SAS 字符值。

start 是一个可选参数，用于指定开始搜索的字符串位置。如果省略，则搜索从字符串开头开始。如果非零，则搜索从字符串中数字的绝对值对应的位置开始（从字符串最左侧位置开始计数）。如果 start 值为正，则搜索从左向右进行；如果值为负，则搜索从右向左进行。如果负值大于字符串长度，则从字符串末尾开始从右向左扫描。





字符串末尾。如果 `_起始位置_` 的值是一个大于字符串长度的正数，或者为 0，则该函数返回 0。

## 示例

对于这些示例，STRING = "ABC 123 ?xyz_n_"。

| 函数 | 返回值 |
|---|---|
| NOTALPHA (STRING) | 4（第 1 个空格的位置） |
| NOTALPHA ("ABCabc") | 0（全部为字母字符） |
| NOTALPHA ("1?2$%&*") | 1（第一个 "?" 的位置） |
| NOTALPHA (STRING, 5) | 5（"1" 的位置） |
| NOTALPHA (STRING, -10) | 9（从位置 10 开始向左搜索，"?" 的位置） |
| NOTALPHA (STRING, 2) | 4（第 1 个空格的位置） |

## 函数：NOTDIGIT

### 用途：

确定字符串中第一个不是数字的字符的位置。如果未找到，则该函数返回 0。通过使用可选参数，此函数可以从字符串中的任何位置开始搜索，并且如果需要，也可以从右向左搜索。

### 语法：

```
NOTDIGIT(character-value <,start>)
```

`_字符值_` 是任何 SAS 字符值。

`_起始位置_` 是一个可选参数，用于指定开始搜索的字符串位置。如果省略，搜索从字符串的开头开始。如果它是非零值，搜索将从字符串中该数字绝对值对应的位置开始（从字符串最左侧位置开始计算）。如果 start 值为正，搜索从左向右进行；如果值为负，搜索从右向左进行。大于字符串长度的负值会导致从字符串末尾开始从右向左扫描。如果 `_起始位置_` 的值是一个大于字符串长度的正数，或者为 0，则该函数返回 0。

### 示例

对于这些示例，STRING = "ABC 123 ?xyz_n_"。

| 函数 | 返回值 |
|---|---|
| NOTDIGIT(STRING) | 1（"A" 的位置） |
| NOTDIGIT("123456") | 0（全部为数字） |
| NOTDIGIT("??$%%") | 1（"?" 的位置） |
| NOTDIGIT(STRING, 5) | 8（第 2 个空格的位置） |
| NOTDIGIT(STRING, -6) | 4（第 1 个空格的位置） |
| NOTDIGIT(STRING, 6) | 8（第 2 个空格的位置） |

## 函数：NOTUPPER

### 用途：

确定字符串中第一个不是大写字母的字符的位置。如果未找到，则该函数返回 0。通过使用可选参数，此函数可以从字符串中的任何位置开始搜索，并且如果需要，也可以从右向左搜索。

### 语法：NOTUPPER(character-value <,start>)

character-value 是任何 SAS 字符值。

start 是一个可选参数，用于指定开始搜索的字符串位置。如果省略，搜索从字符串的开头开始。如果它是非零值，搜索将从字符串中该数字绝对值对应的位置开始（从字符串最左侧位置开始计算）。如果 start 值为正，搜索从左向右进行；如果值为负，搜索从右向左进行。大于字符串长度的负值会导致从字符串末尾开始从右向左扫描。如果 start 的值是一个大于字符串长度的正数，或者为 0，则该函数返回 0。

### 示例

对于这些示例，STRING = "ABC 123 ?xyz_n "。

| 函数 | 返回值 |
|---|---|
| NOTUPPER ("ABCDabcd") | 5（"a" 的位置） |
| NOTUPPER ("ABCDEFG") | 0（全部为大写字符） |
| NOTUPPER (STRING) | 4（第 1 个空格的位置） |
| NOTUPPER ("???$$%%") | 1（"?" 的位置） |
| NOTUPPER (STRING, 5) | 5（"1" 的位置） |
| NOTUPPER (STRING, -6) | 6（"2" 的位置） |
| NOTUPPER (STRING, 6) | 6（"2" 的位置） |

## 函数：NOTLOWER

### 用途：

确定字符串中第一个不是小写字母的字符的位置。如果未找到，则该函数返回 0。通过使用可选参数，此函数可以从字符串中的任何位置开始搜索，并且如果需要，也可以从右向左搜索。

### 语法：NOTLOWER(character-value <,start>)

character-value 是任何 SAS 字符值。

start 是一个可选参数，用于指定开始搜索的字符串位置。如果省略，搜索从字符串的开头开始。如果它是非零值，搜索将从字符串中该数字绝对值对应的位置开始（从字符串最左侧位置开始计算）。如果 start 值为正，搜索从左向右进行；如果值为负，搜索从右向左进行。大于字符串长度的负值会导致从字符串末尾开始从右向左扫描。如果 start 的值是一个大于字符串长度的正数，或者为 0，则该函数返回 0。

### 示例

对于这些示例，STRING = "abc 123 ?XYZ_n"。

| 函数 | 返回值 |
|---|---|
| NOTLOWER ("ABCDabcd") | 1（"A" 的位置） |
| NOTLOWER ("abcdefg") | 0（全部为小写字符） |
| NOTLOWER (STRING) | 4（空格的位置） |
| NOTLOWER ("??$$%%") | 1（"?" 的位置） |
| NOTLOWER (STRING, 5) | 5（"1" 的位置） |
| NOTLOWER (STRING, -6) | 6（"2" 的位置） |
| NOTLOWER (STRING, 6) | 6（"2" 的位置） |

## 程序 1.13：演示 "NOT" 字符函数

```
**Primary functions: NOTALNUM, NOTALPHA, NOTDIGIT, NOTUPPER, and
NOTLOWER;
data negative;
   input String $5.;
   Not_alpha_numeric = notalnum(String);
   Not_alpha = notalpha(String);
   Not_digit = notdigit(String);
   Not_upper = notupper(String);
   Not_lower = notlower(String);
datalines;
ABCDE
abcde
abCDE
12345
:#$%&
ABC
;
title "Listing of Data Set NEGATIVE";
proc print data=negative noobs;
run;
```

### 说明

这个简单的程序演示了每个 "NOT" 字符函数。与大多数字符函数一样，要注意尾随空格。请注意，最后一个观测值（"ABC"）仅包含三个字符，但由于 STRING 是使用 $5. 格式读取的，因此字母 "ABC" 后面有两个尾随空格。这就是为什么除了 NOTDIGIT 和 NOTLOWER 之外的所有函数都返回 4 的原因（第一个字符既不是数字也不是小写字符）。接下来显示了数据集 NEGATIVE 的列表：

| 字符串 | Not_alpha_numeric | Not_alpha | Not_digit | Not_upper | Not_lower |
|---|---|---|---|---|---|
| ABCDE | 0 | 0 | 1 | 0 | 1 |
| abcde | 0 | 0 | 1 | 1 | 0 |
| abcDE | 0 | 0 | 1 | 1 | 4 |
| 12345 | 0 | 1 | 0 | 1 | 1 |
| :#$%& | 1 | 1 | 1 | 1 | 1 |
| ABC | 4 | 4 | 1 | 4 | 1 |

## FIND, FINDC, 和 FINDFW

这组函数与 INDEX, INDEXC, 和 INDEXW 函数有一些相似之处。FIND 和 INDEX 都在字符串中搜索给定的子字符串。FINDC 和 INDEXC 都搜索单个字符。FINDW 和 INDEXW 都搜索 "单词"（由分隔符界定的字符串）。但是，所有 FIND 函数都比其对应函数具有额外的功能。例如，FIND 函数集可以声明搜索的起始位置、设置搜索方向，并忽略大小写或尾随空格。

### 函数：FIND

### 用途：

在字符串中定位子字符串。通过可选参数，您可以定义搜索的起始点、设置搜索方向，并忽略大小写或尾随空格。

### 语法：FIND (character-value, find-string <, 'modifiers'> <,start>)

character-value 是任何 SAS 字符值。

find-string 是一个字符变量或字符串常量，包含一个或多个要搜索的字符。该函数返回 character-value 中包含 find-string 的第一个位置。如果未找到 find-string，则该函数返回 0。

以下 *修饰符*（大写或小写），放在单引号或双引号中，可与 FIND 一起使用：

- i 忽略大小写。
- t 忽略字符变量和 find-string 中的尾随空格。

start 是一个可选参数，用于指定开始搜索的字符串位置。如果省略，搜索从字符串的开头开始。如果它是非零值，搜索将从字符串中该数字绝对值对应的位置开始（从字符串最左侧位置开始计算）。如果 start 值为正，搜索从左向右进行；如果值为负，搜索从右向左进行。大于字符串长度的负值会导致从字符串末尾开始从右向左扫描。如果 start 的值是一个大于字符串长度的正数，或者为 0，则该函数返回 0。

注意：您可以交换 start 和 修饰符 的位置，函数的工作方式相同。您也可以不使用另一个参数而单独使用其中任何一个参数（作为函数的第三个参数）。

### 示例

对于这些示例，STRING1 = "Hello hello goodbye" 和 STRING2 = "hello"。

| 函数 | 返回值 |
|---|---|
| FIND(STRING1, STRING2) | 7（hello 中 "h" 的位置） |
| FIND(STRING1, STRING2, 'i') | 1（Hello 中 "H" 的位置） |
| FIND(STRING1, "bye") | 17（goodbye 中 "b" 的位置） |
| FIND("abcxyzabc", "abc", 4) | 7（第二个 "a" 的位置） |
| FIND(STRING1, STRING2, 'i', -99) | 7（hello 中 "h" 的位置） |





## 函数：FINDc

目的：在字符串中查找出现或未出现的字符。通过可选参数，您可以定义搜索的起始点、设置搜索方向、忽略大小写或尾随空格，或查找除列出的字符以外的字符。

语法：FINDc(character-value, find-characters <, 'modifiers'> <, start>)

character-value 是任何 SAS 字符值。

find-characters 是您要搜索的一个或多个字符的列表。

该函数返回 character-value 中包含 find-characters 之一的第一个位置。如果未找到任何字符，则该函数返回 0。通过可选参数，您可以使该函数返回字符串中不在 find-characters 列表中的字符的位置。

以下修饰符（大写或小写），放在单引号或双引号中，可与 FINDc 一起使用：

- i：忽略大小写。
- t：忽略字符变量和 find-characters 中的尾随空格。
- k：仅计算不在 find-characters 列表中的字符。
- o：仅在特定函数调用中处理一次修饰符和 find-characters。在后续调用中，对这些参数的更改将无效。如果 find-characters 是常量或文字，这可能会提高性能。
- a：将大写和小写字母添加到要查找的字符列表中。
- d：将数字添加到要查找的字符列表中。

start 是一个可选参数，用于指定开始搜索的字符串位置。如果省略，搜索将从字符串开头开始。如果它不为零，搜索将从字符串中该数字的绝对值位置开始（从字符串的最左侧位置开始）。如果 start 值为正，搜索从左到右进行；如果值为负，搜索从右到左进行。大于字符串长度的负值会导致从字符串末尾开始从右到左扫描。如果 start 的值是大于字符串长度的正数，或者为 0，则该函数返回 0。

注意：您可以交换 start 和 modifiers 的位置，函数的工作方式相同。您也可以不使用另一个参数而单独使用其中一个（作为函数的第三个参数）。

### 示例

| 函数 | 返回值 |
|---|---|
| FINDC(STRING1, STRING2) | 5 ("e" 在 Apples 中的位置) |
| FINDC(STRING1, STRING2, 'i') | 1 ("A" 在 Apples 中的位置) |
| FINDC(STRING1,"aple","ki") | 1 ("A" 在 Apple 中的位置) |
| FINDC("abcxyzabc", "abc", 4) | 7 (第二个 "a" 的位置) |

### 程序 1.14：使用 FIND 和 FINDC 函数搜索字符串和字符

```
**Primary functions: FIND and FINDC;
data find_vowel;
   input @1 String $20.;
   Pear = find(String,'pear');
   Pos_vowel = find(String,'aeiou','i');
   Upper_vowel = find(String,'AEIOU');
   Not_vowel = find(String,'aeiou','ik');
datalines;
XYZAbCabc
XYZ
Apple and Pear
;
title "Listing of Data Set FIND_VOWEL";
proc print data=find_vowel noobs;
run;
```

### 说明

FIND 函数返回变量 STRING 中字符 "Pear" 的位置。由于未使用 i 修饰符，搜索区分大小写。第一次使用 FINDC 函数查找字符串中的任何大写或小写元音（因为使用了 i 修饰符）。下一条语句未使用 i 修饰符，仅定位小写元音。最后，最后一个 FINDC 函数中的 k 修饰符反转搜索，以查找第一个不是元音的字符（由于使用了 i 修饰符，不区分大小写）。

以下是输出：

| String | Pear | Pos_vowel | Upper_vowel | Not_vowel |
| :--- | :--- | :--- | :--- | :--- |
| XYZABCabc | 0 | 4 | 4 | 1 |
| XYZ | 0 | 0 | 0 | 1 |
| Apple and Pear | 0 | 1 | 1 | 2 |

以下是另一个示例，FINDC 函数让乍一看可能是个难题的问题变得轻而易举。

### 程序 1.15：将混合单位（例如 kg 和 lbs）的数值转换为单一数值

```
***Primary functions: COMPRESS, FINDC, INPUT
***Other function: ROUND;

data heavy;
   input Char_wt $ 80;
   Weight = input(compress(Char_wt,, 'kd'),8.);
   if findc(Char_wt,'k','i') then Weight = 2.22 * Weight;
   Weight = round(Weight);
datalines;
60KG 155 82KG 54kg 98
;
title "Listing of Data Set HEAVY";
proc print data=heavy noobs;
   var Char_wt Weight;
run;
```

### 说明

数据行包含以千克为单位的数字，后跟缩写 KG，或以磅为单位的数字（未使用单位）。与大多数此类问题一样，在读取数字和字符的组合时，通常需要先将值读取为字符。这里使用 COMPRESS 函数从 WEIGHT 值中提取数字。INPUT 函数执行其常规的字符到数字转换工作。如果 FINDC 函数返回的值不是 0，则在字符串中找到了字母 K（大写或小写），并且 WEIGHT 值将从 KG 转换为磅。最后，使用 ROUND 函数将值四舍五入到最接近的磅。数据集 HEAVY 的列表如下：

| Char_wt | Weight |
|---|---|
| 60KG | 133 |
| 155 | 155 |
| 82KG | 182 |
| 54kg | 120 |
| 98 | 98 |

### 程序 1.16：在字符变量中搜索多个字符中的一个

```
***Primary function: FINDC;

data check;
   input Tag_number $ @8;
   ***If the Tag number contains an x, y, or z, it indicates
   an international destination, otherwise, the destination
   is domestic;
   if findc(tag_number,'xyz','i') then
      Destination = 'International';
   else Destination = 'Domestic';
   datalines;
T123 ty333 1357Z U2XY 888 ABC
;
title "Listing of Data Set CHECK";
proc print data=check noobs;
   id Tag_number;
   var Destination;
run;
```

### 说明

如果在变量 TAG_NUMBER 中找到 X、Y 或 Z（大写或小写），则该函数返回大于 0 的数字（真），并且 DESTINATION 将设置为 INTERNATIONAL。如下面的列表所示，FINDC 函数的这种用法按预期工作。

| Tag_number | Destination |
|---|---|
| T123 | 国内 |
| ty333 | 国际 |
| 1357Z | 国际 |
| U2XY | 国际 |
| 888 | 国内 |
| ABC | 国内 |

### 程序 1.17：使用 FINDC 演示 o 修饰符

```
**Primary function: FINDC;
data o_modifier;
   input String $15.;
   @16 Look_for $1.;
   Position = findc(String,Look_for,'io');
datalines;
Capital A here A
Lower a here X
Apple B
;
title "Listing of Data Set O_MODIFIER";
proc print data=o_modifier noobs heading=h;
run;
```

### 说明

o 修饰符通常用于略微提高程序效率，前提是查找字符作为常量或文字（即不更改）而非变量。

此程序演示了如果您尝试更改 _查找字符串_ 的值并使用 o 修饰符会发生什么。在 DATA 步骤的第一次迭代中，LOOK_FOR 的值是大写或小写 A。由于使用了 o 修饰符，在接下来的两个观测值中更改 LOOK_FOR 的值无效；该函数继续查找字母 A（大写或小写）。

请注意，此 DATA 步骤中 FINDC 的另一个用法不会受到先前使用 o 修饰符的影响，即使变量名（在此例中为 POSITION）相同。o 修饰符最有可能在循环处理多个字符串、使用相同的修饰符查找相同字符串时有助于缩短处理时间。数据集 O_MODIFIER 的以下列表显示，即使在第二个观测值中将 LOOK_FOR 值更改为 X，在第三个观测值中更改为 B，该函数仍继续搜索字母 A。

数据集 O_MODIFIER 的列表

| String | Look_for | Position |
|---|---|---|
| Capital A here | A | 2 |
| Lower a here | X | 7 |
| Apple | B | 1 |

## 函数：FINDW

目的：在字符串中搜索单词，单词定义为两端由单词边界（空格、字符串开头或字符串结尾）分隔的一组字母。请注意，标点符号不被视为单词边界。

### 语法：

```
FINDW(char-value, word <, delim> ) or
FINDW(char_value, word, delimiter<,modifier<,start>)
```

char-value 是任何 SAS 字符值。

word 是您要搜索的单词。

delim 指定用作分隔符的值。ASCII 中的默认分隔符为空格、! $ % & ( ) * +, - . / ; < ^ | 。在 EBCDIC 中，它们为空格、! $ % & ( ) * +, - . / ; < ¬ | 和 ¢。

modifier 是一个可选参数，用于更改搜索条件（最常用的修饰符是 i（忽略大小写）。如果您提供了修饰符，则必须


还需提供一个分隔符。（由于修饰符和分隔符均为字符值，如果您未为分隔符指定值，函数会假设您提供的是分隔符而非修饰符。）

start 指定搜索的起始位置。如果为负数，搜索将从右向左进行，起始位置为 start 的绝对值所对应的位置。

该函数返回 char-value 中包含该单词的第一个位置。如果未找到该单词，函数返回 0。FINDW 函数可能比较复杂，尤其是在使用某些修饰符或负起始位置时。我们建议您查看知识库中的产品文档，网址为 http://support.sas.com/documentation，以了解详情。

### 示例

| 函数 | 结果 |
|---|---|
| FINDW(STRING1,STRING2) | 7（单词 "hello"） |
| FINDW(STRING1,STRING2, ' ', 'i') | 1（单词 "Hello"） |
| FINDW(STRING1,"good") | 0（无单词边界） |
| FINDW("1 and 2 and 3","and",7) | 9（第 2 个 "and"） |
| FINDW("one:two:three","two",':') | 5（":" 已定义为分隔符） |

## 程序 1.18：使用 FINDW 函数搜索单词

```
**Primary functions: FIND and FINDW;

data find_word;
   input String $40. ;
   Position_w = findw(String,"the");
   Position = find(String,"the");
datalines;
there is a the in this line
ends in the
none in the.
;
title "Listing of Data Set FIND_WORD";
proc print data=find_word;
run;
```

### 说明

本程序演示了 FIND 和 FINDW 之间的区别。请注意，在下面的列表中，第一个观测值中，FIND 函数返回 1，因为字母 "the" 作为单词 "there" 的一部分位于字符串开头。由于 FINDW 函数需要字符串开头和结尾的空白来界定单词，因此它返回 12，即字符串中单词 "the" 的位置。第 3 个观测值强调了标点符号确实充当单词分隔符的事实。最后，由于字符串 "the" 在第 4 个观测值中未出现，两个函数均返回 0。以下是列表：

| 观测值 | String | Position_w | Position |
|---|---|---|---|
| 1 | there is a the in this line | 12 | 1 |
| 2 | ends in the | 9 | 9 |
| 3 | ends in the. | 9 | 9 |
| 4 | none here | 0 | 0 |

## INDEX、INDEXC 和 INDEXW

这组函数均用于在字符串中搜索一个或多个字符的子串。INDEX 和 INDEXW 相似，区别在于 INDEXW 查找的是单词（定义为由空格或字符串开头/结尾界定的字符串），而 INDEX 仅搜索指定的子串。INDEX 搜索一个或多个单个字符，且始终从左向右搜索。请注意，这三个函数均区分大小写。

这三个函数现已由 FIND、FINDC 和 FINDW 改进并替换。本书中仍包含这三个 INDEX 函数，因为它们在旧程序中被广泛使用。我们强烈建议，在任何新程序中，使用 FIND 函数组而非 INDEX 函数。FIND 函数可以完成旧 INDEX 函数的所有功能，并且还具有指定起始位置的优势，尤其重要的是可以使用修饰符（我最喜欢的是用于忽略大小写的 i 修饰符）。

## 函数：INDEX

### 用途：定位字符串中子串的起始位置。

### 语法：`INDEX( character-value, find-string)`

character-value 是任何 SAS 字符值。

find-string 是包含要搜索的子串的字符变量或字符串常量。

该函数返回 character-value 中包含 find-string 的第一个位置。如果未找到 find-string，函数返回 0。

### 示例

对于这些示例，STRING = "ABCDEFG"。

| 函数 | 返回值 |
|---|---|
| INDEX( STRING, 'C' ) | 3（"C" 的位置） |
| INDEX( STRING, 'DEF' ) | 4（"D" 的位置） |
| INDEX( STRING, 'X' ) | 0（字符串中无 "X"） |
| INDEX( STRING, 'ACE' ) | 0（字符串中无 "ACE"） |

## 函数：INDEXC

### 用途：在字符串中搜索一个或多个字符。INDEXC 函数的工作方式与 INDEX 函数类似，区别在于它可以用于搜索字符值列表中的任意一个字符。

### 语法：`INDEXC( character-value, 'char1', 'char2', 'char3', ...)`

或

`INDEXC(character-value, 'char1char2char3...')`

character-value 是任何 SAS 字符值。

char1、char2 等是您要在 character-value 中搜索的单个字符值。

INDEXC 函数返回字符串中 char1、char2 等任意值的首次出现位置。如果未找到任何字符，函数返回 0。

### 示例

对于这些示例，STRING = "ABCDEFG"。

| 函数 | 返回值 |
| :--- | :--- |
| INDEXC(STRING, 'F', 'C', 'G') | 3（"C" 的位置） |
| INDEXC(STRING, 'FCG') | 3（"C" 的位置） |
| INDEXC(STRING, 'X', 'Y', 'Z') | 0（STRING 中无 "X"、"Y" 或 "Z"） |

> 注意：无论您将搜索字符列为 'FCG' 还是 'F', 'C', 'G'，均无区别。

## 程序 1.19：读取混合格式的日期

```
***Primary function: INDEX
***Other function: INPUT;
***Note: SAS 9 has some enhanced date reading ability;
***Program to read mixed dates;
data mixed_dates;
   input @1 Dummy $15.;
   if index(dummy, '/'-':') then Date = input(Dummy,mmddyy10.);
   else Date = input(Dummy,date9.);
   format Date worddate.;
datalines;
10/21/1946
06JUN2002
5-10-1950
7:9:57
;
title "Listing of Data Set MIXED_DATES";
proc print data=mixed_dates noobs;
run;
```

### 说明

在这个略显牵强的示例中，日期以 mm/dd/yyyy 或 ddMONyyyy 形式输入。此外，除了斜杠外，还使用了短划线和冒号。任何包含斜杠、短划线或冒号的字符串都是需要 MMDDYY10. 格式的日期。否则，将使用 DATE9. 格式。

细心的读者会意识到，ANYDTDTE10. 格式（SAS®9）可以直接读取这些原始数据并创建 SAS 日期值。以下是数据集 MIXED_DATES 的列表：

| Dummy | Date |
|---|---|
| 10/21/1946 | 1946 年 10 月 21 日 |
| 06JUN2002 | 2002 年 6 月 6 日 |
| 5-10-1950 | 1950 年 5 月 10 日 |
| 7:9:57 | 1957 年 7 月 9 日 |

## 函数：VERIFY

### 用途：检查字符串是否包含任何不需要的值。

### 语法：VERIFY (character-value, verify-string)

character-value 是任何 SAS 字符值。

verify-string 是 SAS 字符变量或带引号的字符值列表。

该函数返回 character-value 中不存在于 verify-string 中的第一个字符的位置。如果 character-value 中不包含 verify-string 之外的任何字符，函数返回 0。使用此函数时，请特别注意尾随空格。如果您有一个 8 字节的字符变量，其值为 'ABC'（后跟五个空格），且验证字符串等于 'ABC'，则 VERIFY 函数返回 4，即第一个空格的位置（该空格不在验证字符串中）。因此，您可能需要对 character-value、verify-string 或两者同时使用 TRIM 函数。

### 示例

对于这些示例，STRING = "ABCXABD" 且 V = "ABCDE"。

| 函数 | 返回值 |
|---|---|
| VERIFY(STRING,V) | 4（"X" 不在验证字符串中） |
| VERIFY(STRING,"ABCDEXYZ") | 0（STRING 中无 "不良" 字符） |
| VERIFY(STRING,"ACD") | 2（"B" 的位置） |
| VERIFY("ABC ","ABC") | 4（第 1 个空格的位置） |
| VERIFY(TRIM("ABC "),"ABC") | 0（无无效字符） |

## 程序 1.20：使用 VERIFY 函数检查无效的字符数据值

```
***Primary function: VERIFY;
data very_fi;
   input ID $
      Answer $ 5-9;
   P = verify(Answer,'ABCDE');
   OK = P eq 0;
   datalines;
001 ACBED
002 ABXDE
003 12CCE
004 ABC E
;
;
   title "listing of Data Set VERY_FI";
   proc print data=very_fi noobs;
   run;
```

### 说明

在此示例中，ANSWER 的有效值仅为大写字母 A 到 E。只要存在一个或多个无效值，VERIFY 函数（变量 P）的结果将是 1 到 5 之间的数字。计算变量 OK 值的 SAS 语句需要进一步说明。首先，逻辑比较 P EQ 0 返回 true 或 false 值，相当于 1 或 0。然后将此值赋给变量 OK。因此，对于 ANSWER 的所有有效值，变量 OK 设置为 1；对于任何无效值，设置为 0。在某些数据清理应用中，使用 VERIFY 函数的这种方式非常方便。以下是数据集 VERY_FI 的列表：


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





## 程序 1.25：演示 SUBSTRN 函数的独特特性

```
**Primary function: SUBSTRN;

title "Demonstrating the SUBSTRN Function";
data hoagie;
   String = 'abcdefghij';
   length Result $5.;
   Result = substrn(String,2,5);
   Sub1 = substrn(String,-1,4);
   Sub2 = substrn(String,3,0);
   Sub3 = substrn(String,7,5);
   Sub4 = substrn(String,0,2);
   file print;
   put "Original string = " @25 String /
       "Substrn(string,2,5) = " @25 Result /
       "Substrn(string,-1,4) = " @25 Sub1 /
       "Substrn(string,3,0) = " @25 Sub2 /
       "Substrn(string,7,5) = " @25 Sub3 /
       "Substrn(string,0,2) = " @25 Sub4;
run;
```

### 说明

在数据集 HOAGIE（子字符串，明白吗？）中，变量 SUB1-SUB4 的存储长度都等于 STRING 的长度（即 10）。由于使用了 LENGTH 语句来定义 RESULT 的长度，因此其长度为 5。

请查看以下结果及其后的简要说明。

| 项目 | 值 |
|------|-------|
| 演示 SUBSTRN 函数 | |
| 原始字符串 | abcdefghij |
| Substrn(string,2,5) | bcdef |
| Substrn(string,-1,4) | ab |
| Substrn(string,3,0) | |
| Substrn(string,7,5) | ghij |
| Substrn(string,0,2) | a |

SUBSTRN 函数的第一次使用（RESULT）产生与 SUBSTR 函数相同的结果。生成的子字符串从 STRING 的第二个位置（B）开始，长度为 5。如果使用 SUBSTR 函数而不是 SUBSTRN 函数，其余所有 SUBSTRN 函数都会导致错误。

起始位置为 -1 且长度为 4 时，结果为字符 "ab"。要理解这一点，请意识到你是从 -1 开始计数（-1, 0, 1, 2），结果是 STRING 中的前两个字符。

当 LENGTH 为 0 时，结果是长度为 0 的字符串。

当你从位置 7 开始且长度为 5 时，会超过字符串的末尾，因此结果被截断，结果为 "ghij"。

最后，当起始位置为 0 且长度为 2 时，你会得到 STRING 中的第一个字符 "a"。

### 函数：CHAR

用途：从字符串中提取单个字符。使此函数独特的是，结果的默认长度为 1 字节。除此功能外，此函数与 SUBSTR（或 SUBSTRN）函数类似，只是第三个参数（长度）的值设置为 1。

### 语法：CHAR(character-value, position)

character-value 是任何 SAS 字符值。

position 是要返回的字符的位置。如果此值为 0、负数或大于 character-value 的长度，CHAR 返回缺失值（长度为 1）。如果 position 具有缺失值，则 CHAR 返回长度为 0 的字符串。

### 示例

在此示例中，STRING = "ABC123"。

| 函数 | 返回值 |
|---|---|
| CHAR(STRING,2) | "B" |
| CHAR(STRING,7) | " " |
| CHAR(STRING,5) | "2" |

## 程序 1.26：演示 CHAR 函数

```
**Primary function: CHAR;
**Other functions: LENGTHC;
data char;
String = 'ABC123';
First = char(String,1);
Length = lengthc(First);
Second = char(String,2);
Beyond = char(String,9);
L_Beyond = length(Beyond);
run;
title "Demonstrating the CHAR function";
proc print data=char noobs;
run;
```

### 说明

CHAR 函数的主要优点是，它省去了使用 LENGTH 语句来定义结果长度的麻烦。以下是数据集 CHAR 的列表。请注意，结果的存储长度为 1。

| 字符串 | 首字符 | 长度 | 第二个字符 | 超出 | L_Beyond |
|---|---|---|---|---|---|
| ABC123 | A | 1 | B | | 1 |

### 函数：FIRST

用途：从字符串中提取第一个字符。此函数类似于 CHAR 函数，只是位置参数设置为 1。与 CHAR 函数一样，如果结果值之前未定义，其默认长度等于 1。

### 语法：FIRST(character-value)

character-value 是任何 SAS 字符值。

如果 character-value 是缺失值，FIRST 函数返回一个空格。

### 示例

在此示例中，STRING = "ABC123"。

| 函数 | 返回值 |
|---|---|
| FIRST(STRING) | "A" |
| FIRST("XYZ") | "X" |
| FIRST(" ") | " " |

如果在前面的程序中用 FIRST(STRING) 替换 CHAR(STRING,1)，你将获得相同的输出。

以下是另一个示例：

## 程序 1.27：演示 FIRST 函数

```
**Primary function: FIRST;
data names;
   input (First Middle Last) (:$10.,);
   Initials = first(First) || first(Middle) || first(Last);
   datalines;
Brian Page Watson
Sarah Ellen Washington
Nelson W. Edwards
;
title "Listing of data set NAMES";
proc print data=names noobs;
run;
```

### 说明

虽然本示例中可以使用 SUBSTR 或 CHAR 函数，但 FIRST 函数使解决方案非常优雅。请注意，此处不需要 LENGTH 语句：FIRST 函数默认返回长度为 1 的字符串。此外，由于使用了连接运算符而不是 CAT 函数之一，变量 INITIALS 的长度为 3，即三个参数长度之和。（请记住，如果未事先指定结果变量的长度，CAT 函数返回长度为 200 的字符串）。还请注意，在本示例中，每个人都有名、中间名（或首字母）和姓。

以下是列表：

| 名 | 中间名 | 姓 | 首字母缩写 |
|---|---|---|---|
| Brian | Page | Watson | BPW |
| Sarah | Ellen | Washington | SEW |
| Nelson | W. | Edwards | NWE |

## 连接两个或多个字符串的函数

有三个 CALL 例程和五个函数用于连接字符串。虽然你可以将连接运算符 (||) 与 STRIP、TRIM 或 LEFT 函数结合使用，但这些例程和函数使将字符串拼合在一起变得容易得多，并且如果需要，可以在字符串之间放置一个或多个分隔符字符。

除了去除空格和添加分隔符外，使用 "CAT" 函数还有两个其他优点：其一，你可以以 BaseN-BaseM 的形式提供变量列表（从而允许连接大量值）；其二，你可以使用数值作为这些函数的参数（日志中不会出现字符到数值转换消息）。

首先讨论三个 CALL 例程，然后是五个连接函数。

## CALL 例程

这三个 CALL 例程用于连接两个或多个字符串。请注意，还有五个连接函数（CAT、CATS、CATT、CATX 和 CATQ）。这些例程之间的区别在于前导和/或尾随空格的处理以及连接字符串之间的间距。传统的连接运算符 (||) 仍然有用，但有时在执行连接操作之前需要额外的工作来去除前导和尾随空格（LEFT 和 TRIM 函数，或新的 STRIP 函数）。这些 CALL 例程很方便，你可能希望用它们取代旧形式的连接。下一节将介绍相应的连接函数。

使用 CALL 例程而非相应函数的一个优点是性能更好。例如，CALL CATS(R, X, Y, Z) 比 R = CATS(R, X, Y, Z) 更快。

我们将介绍所有三个 CALL 例程，并随后提供一个演示所有三个例程的程序。

### 函数：CALL CATS

### 用途：

连接两个或多个字符串，在连接发生之前去除前导和尾随空格。为了帮助你记住这个 CALL 例程是在连接之前去除前导和尾随空格的那个，请将 CATS 末尾的 S 视为 "strip blanks"。

注意：要叫我们的三只猫，我通常只是大声吹口哨。

### 语法：

```
CALL CATS(result, string-1 <,string-n>)
```

result 是连接后的字符串。它可以是一个新变量，或者如果它是现有变量，其他字符串将被添加到它。请确保 result 的长度足够长以容纳连接后的结果。如果不够，结果字符串将被截断，并且你会在日志中看到错误消息。

string-1 和 string-n 是要连接的字符串。在连接之前将去除前导和尾随空格。

### 示例

在此示例中，

```
A = "Bilbo" (no blanks)
B = " Frodo " (leading blanks)
C = "Hobbit " (trailing blanks)
D = " Gandalf " (leading and trailing blanks)
```

注意：在调用 CALL 例程之前，需要将 result 定义为字符变量（也许使用 LENGTH 语句）。





| 函数 | 返回值 |
| --- | --- |
| CALL CATS (RESULT, A, B) | "BilboFrodo" |
| CALL CATS (RESULT, B, C, D) | "FrodoHobbitGandalf" |
| CALL CATS (RESULT, "Hello", D) | "HelloGandalf" |

## 函数：CALL CATT

**目的：** 将两个或多个字符串连接起来，仅在连接发生前删除尾随空格。为了帮助你记住这一点，可以将 CATT 结尾的 T 视为“尾随空格”或“修剪空格”。

### 语法：CALL CATT (result, string-1 <,string-n>)

`result` 是连接后的字符串。它可以是一个新变量，或者，如果它是现有变量，其他字符串将被添加到它中。请确保 **`result` 的长度足够长，以容纳连接后的结果**。否则，程序将终止，并且你会在日志中看到错误消息。

`string-1` 和 `string-n` 是要连接的字符串。在连接之前将删除尾随空格。

### 示例

- 对于这些示例，
- A = "Bilbo"（无空格）
- B = " Frodo"（前导空格）
- C = "Hobbit "（尾随空格）
- D = " Gandalf "（前导和尾随空格）

> **注意：** `result` 需要在调用 CALL 例程之前定义为字符变量（也许使用 LENGTH 语句）。

| 函数 | 返回值 |
| --- | --- |
| CALL CATT (RESULT, A, B) | "Bilbo Frodo" |
| CALL CATT (RESULT, B, C, D) | " FrodoHobbit Gandalf" |
| CALL CATT (RESULT, "Hello", D) | "Hello Gandalf" |

## 函数：CALL CATX

**目的：** 将两个或多个字符串连接起来，在连接发生前同时删除前导和尾随空格，并在每个字符串之间放置一个空格，或你选择的一个或多个字符。为了帮助你记住这一点，可以将 CATX 结尾的 X 视为“添加额外空格”。

### 语法：CALL CATX(separator, result, string-1 <,string-n>)

separator 是一个或多个字符，放在单引号或双引号中，用于分隔字符串。

result 是连接后的字符串。它可以是一个新变量，或者，如果它是现有变量，其他字符串将被添加到它中。请确保 result 的长度足够长，以容纳连接后的结果。否则，程序将终止，并且你会在日志中看到错误消息。

string-1 和 string-n 是要连接的字符串。在连接之前将删除前导和尾随空格，并在字符串之间放置一个空格。

### 示例

- 对于这些示例，
- A = "Bilbo"（无空格）
- B = " Frodo"（前导空格）
- C = "Hobbit "（尾随空格）
- D = " Gandalf "（前导和尾随空格）

**注意：** result 需要在调用 CALL 例程之前定义为字符变量（也许使用 LENGTH 语句）。

| 函数 | 返回值 |
| --- | --- |
| CALL CATX(" ", RESULT, A, B) | "Bilbo Frodo" |
| CALL CATX(" ", RESULT, B, C, D) | "Frodo Hobbit Gandalf" |
| CALL CATX(":", RESULT, "Hello", D) | "Hello:Gandalf" |
| CALL CATX(", ", RESULT, "Hello", D) | "Hello, Gandalf" |
| CALL CATX("***", RESULT, A, B) | "Bilbo***Frodo" |

## Program 1.28: 演示三个连接 CALL 例程

```
**Primary functions: CALL CATS, CALL CATT, CALL CATX;
data call_cat;
   String1 = "ABC";      * no spaces;
   String2 = "DEF ";     * three trailing spaces;
   String3 = " GHI";     * three leading spaces;
   String4 = " JKL ";    * three leading and trailing spaces;
   length Result1 - Result4 $ 20;
   call cats(Result1,String2,String4);
   call catt(Result2,String2,String1);
   call catx("*",Result3,String1,String3);
   call catx(",",Result4,String3,String1);
run;
title "Listing of Data Set CALL_CAT";
proc print data=call_cat noobs;
run;
```

## 说明

三个连接 CALL 例程各自执行连接操作。CATS CALL 例程删除前导和尾随空格；CATT CALL 例程在执行连接之前删除尾随空格；CATX CALL 例程与 CALL CATS 例程类似，只不过它在每个连接后的字符串之间插入一个分隔符字符（指定为第一个参数）。

根据 SAS 文档，使用 CALL 例程比将连接运算符与 TRIM 和 LEFT 函数结合使用更高效。例如：

```
RESULT5 = TRIM(STRING2) || ' ' || TRIM(LEFT(STRING3));
```

RESULT5 将为："DEF GHI"

以下是数据集 CALL_CAT 的列表：

| 字符串1 | 字符串2 | 字符串3 | 字符串4 | 结果1 | 结果2 | 结果3 | 结果4 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ABC | DEF | GHI | JKL | DEFJKL | DEFABC | ABC GHI | GHI,JKL |

## “CAT” 函数（CAT、CATS、CATT、CATX 和 CATQ）

这五个连接函数与之前描述的连接 CALL 例程非常相似。但是，由于它们是函数而不是 CALL 例程，你需要在等号左侧命名要创建的新字符变量，并在等号右侧放置函数及其参数。与连接 CALL 例程一样，我们将一起描述这五个函数，然后使用单个程序来演示它们。

所有这些函数的一个非常有用的特性是，要连接的项目可以是字符或数值。而且，如果你包含数值项目，它们将被视为实际字符值，并且日志中不会打印转换消息。

## 函数：CAT

**目的：** 连接（合并）两个或多个字符串或数值，保留前导和/或尾随空格不变。此函数完成与连接运算符（||）相同的任务。但是，重要的是要意识到 CAT 函数和连接运算符在结果的默认长度上有所不同：使用运算符时，结果的默认长度是正在连接的字符串长度之和；使用 CAT 函数时，结果的默认长度是 200。这与许多 SAS®9 函数的默认长度一致。

### 语法：

```
CAT (item-1 , item-2 < ,item-n>)
```

item-1、item-2 < ,item-n> 是要连接的字符串或数值。这些参数也可以写成 CAT (OF C1-C5)，其中 C1-C5 表示变量列表。

**注意：** 在使用任何连接函数之前，使用 LENGTH 语句或其他方法设置结果字符串的长度非常重要。否则，结果字符串的长度将默认为 200。当你使用连接运算符时，结果字符串的长度是正在连接的值的长度之和。

### 示例

对于这些示例，
A = "Bilbo"（无空格）
B = " Frodo "（前导空格）
C = "Hobbit "（尾随空格）
D = " Gandalf "（前导和尾随空格）
C1-C5 是五个字符变量，其值分别为 'A'、'B'、'C'、'D' 和 'E'。

| 函数 | 返回值 |
| --- | --- |
| CAT(A, B) | "Bilbo Frodo" |
| CAT(B, C, D) | " FrodoHobbit Gandalf " |
| CAT("Hello", D) | "Hello Gandalf " |
| CAT(OF C1-C5) | "ABCDE" |
| CAT(830, 634, 7229) | "8306347229"（SAS 日志中没有数值到字符转换消息） |

## 函数：CATS

**目的：** 连接（合并）两个或多个字符串或数值，删除字符值上的前导和尾随空格。

### 语法：CATS (item-1, item-2 <,item-n>)

item-1、item-2 和 item-n 是要连接的字符串或数值。这些参数也可以写成 CATS (OF C1-C5)，其中 C1-C5 表示变量列表。

> **注意：** 在调用任何连接函数之前，使用 LENGTH 语句或其他方法设置结果字符串的长度非常重要。否则，结果字符串的长度将默认为 200。

### 示例

对于这些示例，

```
A = "Bilbo" (no blanks)
B = " Frodo " (leading blanks)
C = "Hobbit " (trailing blanks)
D = " Gandalf " (leading and trailing blanks)
C1-C5 are five character variables, with the values of 'A', 'B', 'C', 'D', and 'E' respectively.
```

| 函数 | 返回值 |
| --- | --- |
| CATS (A, B) | "BilboFrodo" |
| CATS (B, C, D) | "FrodoHobbitGandalf" |
| CATS ("Hello", D) | "HelloGandalf" |
| CATS (OF C1-C5) | "ABCDE" |
| CATS (830, 634, 7229) | "8306347229"（SAS 日志中没有数值到字符转换消息） |

## 函数：CATT

### 目的：

连接（合并）两个或多个字符串或数值，仅删除字符值上的尾随空格。

### 语法：

```
CATT (item-1, item-2 <,item-n>)
```

item-1、item-2 和 item-n 是要连接的字符串或数值。这些参数也可以写成 CATT (OF C1-C5)，其中 C1-C5 表示变量列表。

> 注意：在调用任何连接函数之前，使用 LENGTH 语句或其他方法设置结果字符串的长度非常重要。否则，结果字符串的长度将默认为 200。





## 示例

对于这些示例，
A = "Bilbo"（无空格）
B = " Frodo"（前导空格）
C = "Hobbit "（尾随空格）
D = " Gandalf "（前导和尾随空格）
C1-C5 是五个字符变量，其值分别为 'A'、'B'、'C'、'D' 和 'E'。

| 函数 | 返回值 |
| :--- | :--- |
| CATT(A, B) | "Bilbo Frodo" |
| CATT(B, C, D) | " FrodoHobbit Gandalf" |
| CATT("Hello", D) | "Hello Gandalf" |
| CATT(OF C1-C5) | "ABCDE" |
| CATT(830, 634, 7229) | "8306347229" (SAS 日志中无数值转字符转换消息) |

## 函数：CATX

### 用途：

连接（合并）两个或多个字符串或数值，去除字符值的前导和尾随空格，并在字符串之间插入一个或多个分隔字符。

### 语法：

```
CATX(separator, item-1, item-2 <,item-n>)
```

separator 是一个或多个字符，用单引号或双引号括起来，用作连接字符串之间的分隔符。

item-1、item-2 和 item-n 是要连接的字符串或数值。这些参数也可以写成 CATX(" ",OF C1-C5)，其中 C1-C5 表示变量列表。

> **注意：** 在调用任何连接函数之前，使用 LENGTH 语句或其他方法设置结果字符串的长度非常重要。否则，结果字符串的长度将默认为 200。

## 示例

对于这些示例，
A = "Bilbo"（无空格）
B = " Frodo"（前导空格）
C = "Hobbit "（尾随空格）
D = " Gandalf "（前导和尾随空格）
C1-C5 是五个字符变量，其值分别为 'A'、'B'、'C'、'D' 和 'E'。

| 函数 | 返回值 |
| :--- | :--- |
| CATX(" ", A, B) | "Bilbo Frodo" |
| CATX(":", B, C, D) | "Frodo:Hobbit:Gandalf" |
| CATX("***", "Hello", D) | "Hello***Gandalf" |
| CATX("*", OF C1-C5) | "A,B,C,D,E" |
| CATX("-", 830, 634, 7229) | "830-634-7229" (SAS 日志中无数值转字符转换消息) |

## 函数：CATQ

### 用途：

该函数与 CATX 函数类似，因为它连接字符串或数值，并允许您在每个字符串之间选择分隔符。如果要连接的任何字符串包含分隔符，则会在该字符串周围放置单引号或双引号。与 CATX 不同，CATQ 不会自动去除前导和尾随空格，除非您使用 s 修饰符。此外，使用 a 修饰符，您可以在所有连接的字符串周围放置引号。与其他 "CAT" 函数一样，参数可以是字符或数值。

### 语法：

```
CATQ (modifiers,<delimiter,>,item-1,item-2 <, item-n>)
```

modifiers 是影响函数操作的字符常量、变量或表达式。可用修饰符数量众多，此处仅列出较常用的几个。有关这些修饰符的完整列表，请参阅知识库中的产品文档，网址为 http://support.sas.com/documentation。

修饰符可以是大写或小写。

以下修饰符（用单引号或双引号括起来）可与 CATQ 一起使用：

- a 在每个要连接的字符串周围放置引号。
- 1 使用单引号。
- 2 使用双引号。
- d 将下一个参数视为分隔符。
- s 去除前导和尾随空格。
- m 在第一个项目后添加分隔符，即使该项目是缺失值。

delimiter 是一个或多个字符，用单引号或双引号括起来，用作连接字符串之间的分隔符。如果指定任何分隔符，则必须指定 d 修饰符（分隔符）。

item-1、item-2、... item-n 是要连接的字符串或数值。这些参数也可以写成 CATQ ( " ", OF C1-C5)，其中 C1-C5 表示变量列表。

注意：在调用任何连接函数之前，使用 LENGTH 语句或其他方法设置结果字符串的长度非常重要。否则，结果字符串的长度将默认为 200。

## 示例

对于这些示例，
A = "Single"
B = "Blank Between"
C = " Lead-and-trail " 

| 函数 | 返回值 |
|---|---|
| CATQ( " ", A,B) | Single "Blank Between" |
| CATQ( "a", A,B) | Single "Blank Between" |
| CATQ( "d", " ", A,B) | Single:Blank Between |
| CATQ( " ", 12, 34, 56) | 12 34 56 |
| CATQ( "a", 12, 34, 56) | "12" "34" "56" |
| CATQ ( "1a", 12, 34, 56) | "12" "34" "56" |
| CATQ( "a", A, C) | Single " Lead-and-trail " |
| CATQ( "as", A, C) | "Single" "Lead-and-trail" |

## 程序 1.29：演示五个连接函数

```
***Primary functions: CAT, CATS, CATT, CATX, CATQ;
title "Demonstrating the CAT functions";
data file1;
file print;
String1 = "ABC"; * no spaces;
String2 = "DEF "; * three trailing spaces;
String3 = " GHI "; * three leading spaces;
String4 = " JKL "; * three leading and trailing spaces;
length Join1 -- Join10 $ 20;
Join1 = cat(String2,String3);
Join2 = cats(String2,String4);
Join3 = cats(12,34,56);
Join4 = cat(String1,String2,String3);
Join5 = catx(" ",String1,String3);
Join6 = catx("*",String3,String4);
Join7 = catx("-",908,782,6562);
Join8 = catq(" ",String1,String3);
Join9 = catq("a's",String1,String3);
Join10 = catq("as",String1,String3);
S1 = ':' || String1 || ':' ;
S2 = ':' || String2 || ':' ;
S3 = ':' || String3 || ':' ;
S4 = ':' || String4 || ':' ;
put / String1 S1 /
"String 2 " S2 /
"String 3 " S3 /
"String 4 " S4 /
Join1 =
Join2 =
Join3 =
Join4 =
Join5 =
Join6 =
Join7 =
Join8 =
Join9 =
Join10 = ;
run;
```

## 说明

请注意，每个 STRING 变量在前导和尾随空格方面都有所不同。CAT 函数与 || 运算符相同（结果的默认长度除外）。CATS 函数去除前导和尾随空格，相当于 TRIM (LEFT (STRING2)) || TRIM (LEFT (STRING4))。CATT 函数仅去除尾随空格。CATX 函数去除前导和尾随空格。CATX 函数与 CATS 函数类似，但在要连接的每个字符串之间添加一个或多个分隔字符（指定为第一个参数）。请注意，CATX 函数仅在使用 s 修饰符时才去除前导和尾随空格，如果要在所有连接的字符串周围加引号，则需要包含 a 修饰符。

将四个 STRING 变量两侧用分号连接，以便您可以在列表中看到前导和/或尾随空格。检查以下列表将有助于澄清所有这些内容：

```
Demonstrating the CAT functions
String 1 :ABC:
String 2 :DEF :
String 3 : GHI:
String 4 : JKL :
Join1=DEF GHI
Join2=DEFJKL
Join3=123456
Join4=DEFABC
Join5=ABC GHI
Join6=GHI*JKL
Join7=908-782-6562
Join8="ABC " GHI"
Join9="ABC " " GHI"
Join10="ABC" "GHI"
```

"CAT" 函数与 FIND 或 COUNT 等函数结合使用（有关此函数的描述请参见本章后面），提供了一种非常紧凑的方法来在多个变量中搜索特定值或计算值在多个变量中出现的次数。例如，假设您有一个包含变量 Q1-Q10 的数据集，其中每个变量要么是 "Y"，要么是 "N"。如果您想知道 10 个值中是否有任何一个等于 "Y"，可以使用以下行：

```
AnyOne = findc(cat(of q1-q10), 'y', 'i') gt 0;
```

如果您想计算这 10 个变量中 Y 的数量，可以编写：

```
Number = countc(cat(of q1-q10), 'y', 'i');
```

感谢 Mike Zdeb 提出这个巧妙的建议。

## 从字符串中删除空格的函数

有时您想从字符串的开头或结尾删除空格。LEFT 和 RIGHT 这两个函数只是将字符分别移动到字符串的开头或结尾。当您想要连接字符串时，TRIM、TRIMN 和 STRIP 函数很有用（尽管连接函数会为您完成此操作）。

## LEFT 和 RIGHT

这两个函数用于左对齐或右对齐文本。请记住，使用这两个函数时，字符变量的长度不会改变。如果有前导空格，LEFT 函数会将第一个非空格字符移动到第一个位置，并将多余的空格移到末尾；如果有尾随空格，RIGHT 函数会将非空格文本移到右侧，并将多余的空格移到左侧。

## 函数：LEFT

### 用途：

左对齐文本值。一个微妙但重要的点：LEFT 不会删除前导空格；它将它们移动到字符串的末尾。因此，它不会改变变量的存储长度，即使您将 LEFT 的结果赋给新变量也是如此。如果值是使用 $CHAR 格式读取的（该格式保留前导空格），则 LEFT 函数特别有用。请注意，STRIP 函数会从字符串中删除前导和尾随空格。

### 语法：

```
Syntax: LEFT(character-value)

character-value is any SAS character value.
```

### 示例

在这些示例中，STRING = " ABC"。

| 函数 | 返回值 |
| :--- | :--- |
| LEFT(STRING) | "ABC " |
| LEFT(" 123 ") | "123 " |





## Program 1.30: 使用 $CHAR 输入格式从变量中读取文本值的左对齐

```sas
***Primary function: LEFT;

data lead_on;
   input String $char15.;
   Left_string = left(String);
   datalines;
ABC
XYZ
Ron Cody
;
title "Listing of Data Set LEAD_ON";
proc print data=lead_on noobs;
   format String Left_string $quote.;
run;
```

## 说明

如果要处理字符值，通常首先要删除任何前导空格。$CHARw. 输入格式与 $w. 输入格式不同。$CHARw. 保留前导空格；$w. 将文本左对齐。涉及字符变量的程序有时无法正常工作，因为没有仔细注意前导或尾随空格。当然，如果你不想要前导空格并且正在读取原始数据，你会使用 $15. 输入格式而不是 $char15. 输入格式——但我们想演示 LEFT 函数如何将字符值左对齐。

请注意 PRINT 过程中 $QUOTE 格式的使用。该格式在字符值周围添加双引号。这在调试涉及字符变量的程序时特别有用，因为它允许你轻松识别字符值中的前导（但不是尾随）空格。

数据集 LEAD_ON 的列表如下。请注意，原始变量 STRING 包含前导空格。LEFT_STRING 的长度也是 15。

| String | Left_string |
|---|---|
| "ABC" | "ABC" |
| "XYZ" | "XYZ" |
| " Ron Cody" | "Ron Cody" |

## 函数：RIGHT

用途：将文本字符串右对齐。请注意，如果字符变量的长度之前已定义且包含尾随空格，RIGHT 函数将字符移动到字符串末尾，并在开头添加空格，以便变量的最终长度保持不变。

语法：RIGHT (character-value)

character-value 是任何 SAS 字符值。

## 示例

在这些示例中，STRING = "ABC "。

| 函数 | 返回值 |
|---|---|
| RIGHT (STRING) | " ABC" |
| RIGHT (" 123 ") | " 123" |

## Program 1.31: 将文本值右对齐

```sas
***Primary function: RIGHT;
data right_on;
   input String $char10.;
   Right_string = right(String);
datalines;
ABC
   123 456
Ron Cody
;
title "Listing of Data Set RIGHT_ON";
proc print data=right_on noobs;
   format String Right_string $quote.;
run;
```

## 说明

数据行一和二都包含三个前导空格；行一和三包含尾随空格。

请注意 PRINT 过程中 $QUOTE 格式的使用。该格式在字符值周围添加双引号。这在调试涉及字符变量的程序时特别有用，因为它允许你轻松识别字符值中的前导（但不是尾随）空格。

请注意在以下列表中，值是右对齐的，并且空格被移动到字符串开头：

```
Listing of Data Set RIGHT_ON

String          Right_string
" ABC"          " ABC"
" 123 456"      " 123 456"
"Ron Cody"       " Ron Cody"
```

## TRIM、TRIMN 和 STRIP

这组函数修剪尾随空格（TRIM 和 TRIMN）以及前导和尾随空格（STRIP）。

两个函数 TRIM 和 TRIMN 类似：它们都从字符串中删除尾随空格。这些函数的工作方式相同，除非参数仅包含空格。在这种情况下，TRIM 返回一个空格（长度为 1），而 TRIMN 返回长度为 0 的空字符串。STRIP 函数删除前导和尾随空格。

## 函数：TRIM

**用途：** 从字符值中删除尾随空格。当你想要将多个字符串连接在一起且每个字符串可能包含尾随空格时，这特别有用。

**语法：** `TRIM(character-value)`

`character-value` 是任何 SAS 字符值。

> **重要说明：** TRIM 函数返回的变量长度将与参数长度相同，除非该变量的长度之前已定义。如果将 TRIM 函数的结果赋给比修剪后的参数更长的变量，则生成的变量将用空格填充。

## 示例

在这些示例中，STRING1 = "ABC " 且 STRING2 = " XYZ"。

| 函数 | 返回值 |
|---|---|
| TRIM(STRING1) | "ABC" |
| TRIM(STRING2) | " XYZ" |
| TRIM("A B C ") | "A B C" |
| TRIM("A ") || TRIM("B ") | "AB" |
| TRIM(" ") | " " (length = 1) |

## Program 1.32: 创建一个程序，将名、中间名和姓连接到单个变量中

```sas
**Primary function: TRIM;
data put_together;
    length Name $ 45;
    informat Name1-Name3 $15.;
    infile datalines missover;
    input Name1 Name2 Name3;
    Name = trim(Name1) || ' ' || trim(Name2) || ' ' || Name3;
    Without = Name1 || Name2 || Name3;
    keep Name Without;
datalines;
Ronald Cody
Julia Child
Henry Ford
The Harvey Oswald
;
title "Listing Of Data Set PUT_TOGETHER";
proc print data=put_together noobs;
run;
```

## 说明

请注意，使用连接函数或 CALL 例程，此程序会简单得多。但是，使用此方法是为了演示 TRIM 函数。

此程序读取三个姓名，每个长度最多 15 个字符。请注意 INFILE 选项 MISSOVER 的使用。当只有两个姓名时，此选项将 NAME3 的值设置为缺失值。

要将姓名连接在一起，你使用连接运算符 (||)。TRIM 函数用于在将单词（均为 15 字节长度）连接在一起之前修剪每个单词的尾随空格。如果没有 TRIM 函数，每个姓名之间会有额外的空格（请参阅变量 WITHOUT）。以下列表证明该程序按预期工作。

| Name | Without |
|---|---|
| Ronald Cody | Ronald   Cody |
| Julia Child | Julia    Child |
| Henry Ford | Henry    Ford |
| The Harvey Oswald | The   Harvey   Oswald |

## 函数：TRIMN

用途：从字符值中删除尾随空格。当你想要将多个字符串连接在一起且每个字符串可能包含尾随空格时，这特别有用。TRIM 和 TRIMN 之间的区别在于，TRIM 函数对空字符串返回一个空格，而 TRIMN 返回一个空字符串（零个空格）。

## 语法：TRIMN(character-value)

character-value 是任何 SAS 字符值。

重要说明：TRIMN 函数返回的变量长度将与参数长度相同，除非该变量的长度之前已定义。如果将 TRIMN 函数的结果赋给比修剪后的参数更长的变量，则生成的变量将用空格填充。

## 示例

在这些示例中，STRING1 = "ABC " 且 STRING2 = " XYZ"。

| 函数 | 返回值 |
| :--- | :--- |
| TRIM(STRING1) | "ABC" |
| TRIM(STRING2) | " XYZ" |
| TRIM("A B C ") | "A B C" |
| TRIM("A ") || TRIM("B ") | "AB" |
| TRIM(" ") | "" (length = 0) |

## Program 1.33: 演示 TRIM 和 TRIMN 函数之间的区别

```sas
**Primary functions: TRIM, TRIMN, and LENGTHC
**Other function: COMPRESS;

data all_the_trimings;
  A = "AAA";
  B = "BBB";
  Length_ab = lengthc( A || B);
  Length_ab_trim = lengthc( trim(A) || trim(A) );
  Length_ab_trim = lengthc(trim( A ) || trim( B ));
  Length_null = lengthc(compress( A,"A" ) || compress( B, "B")) ;
  Length_null_trim = lengthc(trim(compress( A,"A" )) ||
                         trim(compress( B,"B"))) ;
  Length_null_trim = lengthc(trim(compress( A,"A" )) ||
                         trim( compress( B,"B"))) ;
  put A= B= /
      Length_ab= Length_ab_trim= Length_ab_trim= /
      Length_null= Length_null_trim= Length_null_trim=;
run;
```

## 说明

首先，请记住 LENGTHC 函数返回其参数的长度，包括尾随空格。如下面 SAS 日志中的列表所示，当不涉及空字符串时，两个函数 TRIM 和 TRIMN 产生相同的结果。当你从变量 A 中压缩 "A"，或从变量 B 中压缩 "B" 时，结果为空。请注意，当你修剪这些压缩后的值或连接结果时，长度为 2（1 + 1）；当你使用 TRIMN 函数时，长度为 0。以下是写入 SAS 日志的行：

```
A=AAA B=BBB
Length_ab=6 Length_ab_trim=6 Length_ab_trim=6
Length_null=0 Length_null_trim=2 Length_null_trim=0
```





## 函数：STRIP

用途：从字符变量或字符串中删除前导和尾随空格。STRIP(CHAR) 等效于 TRIMN(LEFT(CHAR))，但更方便。

语法：STRIP(character-value)

character-value 是任何 SAS 字符值。

如果使用 STRIP 函数创建新变量，则该新变量的长度将等于 STRIP 函数参数的长度。如果删除了前导或尾随空格，则会在结果中添加尾随空格以根据需要填充长度。在使用连接运算符时，STRIP 函数非常有用。但是，请注意，有几个新的连接函数和 CALL 例程在连接前也执行修剪操作。

### 示例

对于这些示例，STRING = " abc "。

| 函数 | 返回值 |
|---|---|
| STRIP(STRING) | "abc"（如果结果之前已分配长度为三，否则将添加尾随空格） |
| STRIP( " LEADING AND TRAILING " ) | "LEADING AND TRAILING" |

### 程序 1.34：使用 STRIP 函数从字符串中删除前导和尾随空格

```
**Primary function: STRIP;
data _null_;
One = " ONE "; ***note: three leading and trailing blanks;
Two = " TWO "; ***note: three leading and trailing blanks;
Cat_no_strip = ":" || One || "|" || Two || ":";
Cat_strip = ":" || strip(One) || "|" || strip(Two) || ":";
put One= Two= / Cat_no_strip / Cat_strip=;
run;
```

### 说明

如果不使用 STRIP 函数，则连接字符串中会保留前导和尾随空格。STRIP 函数正如其所宣称的那样，删除了前导和尾随空格。以下行已写入 SAS 日志：

```
One=ONE Two=TWO
Cat_no_strip=: ONE | TWO :
Cat_strip=:ONE|TWO:
```

## 比较字符串的函数（精确和“模糊”比较）

本节中的函数使您能够比较完全相同（除了大小写之外相似）或接近（不完全匹配）的字符串。程序员发现后一组函数在匹配不同文件中可能拼写不同的名称时很有用。

## 函数：COMPARE

### 用途：

比较两个字符串。当与一个或多个修饰符一起使用时，此函数可以忽略大小写、删除前导空格、将较长字符串截断为较短字符串的长度，并从 SAS n-文字中删除引号。虽然所有这些任务都可以使用各种 SAS 函数来完成，但使用 COMPARE 函数可以简化字符比较。

### 语法：

```
COMPARE (string-1, string-2 <,'modifiers'>)
```

string-1 是任何 SAS 字符值。

string-2 是任何 SAS 字符值。

modifiers 是一个或多个修饰符，放在单引号或双引号中，如下所示：

- i 或 I 忽略大小写。
- l 或 L 删除前导空格。
- n 或 N 从任何为 n-文字的参数中删除引号并忽略大小写。n-文字是后跟 'n' 的带引号字符串，用于非有效的 SAS 名称。
- :（冒号）将较长字符串截断为较短字符串的长度。请注意，默认情况下是在比较前用空格填充较短字符串；这类似于 =: 比较运算符。

请注意，修饰符的顺序很重要。请参见以下示例。

当两个字符串匹配（应用任何修饰符后）时，该函数返回 0。如果两个字符串不同，则返回非零结果。如果 string-1 在排序序列中位于 string-2 之前，则返回值为负，否则为正。该值的大小是两个字符串中第一个不同位置的位置。

### 示例

对于这些示例，string1 = "AbcC"，string2 = " ABC"，string3 = " 'ABC'n"，string4 = "ABCXYZ"。

| 函数 | 返回值 |
|---|---|
| COMPARE(string1,string4) | 2（“B” 在 “b” 之前） |
| COMPARE(string4,string1) | -2 |
| COMPARE(string1,string2,'i') | 1 |
| COMPARE(string1,string4,':I') | 0 |
| COMPARE(string1,string3,'n1') | 4 |
| COMPARE(string1,string3,'ln1') | 1 |

### 程序 1.35：使用 COMPARE 函数比较两个字符串

```
**Primary function: COMPARE
**Other Function: UPCASE;

data compare;
   input @1 String1 $char3.
         @5 String2 $char10.;
   if upcase(String1) = upcase(String2) then Equal = 'Yes';
   else Equal = 'No';
   if upcase(String1) =: upcase(String2) then Colon = 'Yes';
   else Colon = 'No';
   Compare = compare(String1,String2);
   Compare_il = compare(String1,String2,'i');
   Compare_il_colon = compare(String1,String2,'i:');
   datalines;
   Abc   ABC
   abc ABCDEFGH
   123   311
   ;
   title "Listing of Data Set COMPARE";
   proc print data=compare noobs;
   run;
```

### 说明

前两个变量 EQUAL 和 COLON 在进行比较之前使用 UPCASE 函数将所有字符转换为大写。等号后面的冒号修饰符（变量 COLON）是一条指令，用于在比较之前将较长变量截断为较短变量的长度。请在此处小心。如果变量 STRING1 是使用 $CHAR10. 格式读取的，那么 '=' 比较运算符将不会产生匹配。长度截断是基于变量的存储长度进行的，这可能包括尾随空格。

三个 COMPARE 函数演示了使用带有多个修饰符的此函数的编码效率。不使用修饰符使用此函数，与使用等号进行简单的相等性测试相比，没有任何优势。使用 il 和冒号修饰符使您能够比较两个字符串，忽略大小写、删除前导空格，并将两个字符串截断为长度为 3（STRING1 的长度）。请注意，第三个观测值中 COMPARE_IL_COLON 的值为 -1，因为在 ASCII 排序序列中，“I” 在 “3” 之前。以下是 PROC PRINT 的输出：

| String1 | String2 | Equal | Colon | Compare | Compare_il | Compare_il_colon |
|---|---|---|---|---|---|---|
| Abc | ABC | No | No | 1 | 0 | 0 |
| abc | ABCDEFGH | No | Yes | 1 | -.4 | 0 |
| 123 | 311 | No | No | -.1 | -.1 | -.1 |

## CALL COMPCOST、COMPGED 和 COMPLEV

两个函数 COMPGED 和 COMPLEV 都用于确定两个字符串之间的相似性。COMPCOST CALL 例程使您在使用 COMPGED 函数时可以自定义评分系统。

COMPGED 计算一个称为广义编辑距离的量，这对于匹配拼写不完全相同的名称很有用。值越大，两个字符串越不相似。COMPLEV 执行类似的功能，但使用一种称为 Levenshtein 编辑距离的方法。它比广义编辑距离更高效，但在名称匹配方面可能不那么有用。有关模糊合并的讨论和详细编程示例，请参见 SPEDIS 函数。

## 函数：CALL COMPCOST

用途：使用一种称为广义编辑距离的方法来确定两个字符串之间的相似性。成本是根据两个字符串之间的差异计算的。例如，用一个字母替换另一个字母被分配一个成本，而交换两个字母可以分配另一个成本。由于 COMPGED 使用的每个操作都有默认成本，因此您可以完全不使用 COMPCOST 来使用该函数。您只需在 DATA 步骤中调用此函数一次。由于这是一个非常高级和复杂的例程，只会解释其使用的几个示例。有关操作和成本的完整列表，请参见知识库中的产品文档，网址为 http://support.sas.com/documentation。

### 语法：

```
CALL COMPCOST( 'operation-1', cost-1 <, 'operation-2', cost-2 ...>)
```

operation 是一个关键字，放在引号中。此处列出了几个关键字以供说明，但有关操作的完整列表，请参见产品文档：

- 操作的部分列表：
- DELETE=
- REPLACE=
- SWAP=
- TRUNCATE=

cost 是与操作关联的值。cost 的有效值范围从 -32,767 到 +32,767。

> 注意：本书中参数的措辞可能与产品文档中参数的措辞不同。

### 示例

```
CALL COMPCOST ( 'REPLACE=', 100, 'SWAP=', 200 );
CALL COMPCOST ( 'SWAP=', 150 );
```

> 注意：操作可以是大写或小写。

要了解 CALL COMPCOST 和 COMPGED 如何一起使用，请参见程序 1.38。

## 函数：COMPGED

### 用途：

使用一种称为广义编辑距离的方法来计算两个字符串之间的相似性。由于此函数与 SPEDIS 函数具有相似的用途，请参阅 SPEDIS 函数的讨论和示例，以了解如何使用 COMPGED 函数。

如果您想更改每种拼写错误类型的默认成本，可以将此函数与 CALL COMPCOST 结合使用。





## 语法

```
COMPGED (string-1, string-2 <,maxcost> <,'modifiers'>)
```

string-1 是任何 SAS 字符值。

string-2 是任何 SAS 字符值。

maxcost（如果指定）是 COMPGED 函数将返回的最大成本。如果成本计算结果大于 maxcost，则将返回 maxcost 的值。

以下修饰符（放在单引号或双引号中）可与 COMPGED 一起使用：

- i 或 I 忽略大小写。
- l 或 L 删除前导空格。
- n 或 N 从任何参数（如果是 n-文字）中删除引号并忽略大小写。
- n-文字是带引号的字符串，后跟一个 'n'，用于非有效的 SAS 名称。
- :（冒号）将较长的字符串截断为较短字符串的长度。

注意：如果使用多个修饰符，则修饰符的顺序很重要。它们将按照出现的顺序应用。

## 示例

| 字符串1 | 字符串2 | 函数 | 返回值 |
|---|---|---|---|
| SAME | SAME | COMPGED (STRING1, STRING2) | 0 |
| case | CASE | COMPGED (STRING1, STRING2) | 500 |
| case | CASE | COMPGED (STRING1, STRING2, 'I') | 0 |
| case | CASE | COMPGED (STRING1, STRING2, 999, 'I') | 0 |
| Ron | Run | COMPGED (STRING1, STRING2) | 100 |

## 程序 1.36：将 COMPGED 函数与 SAS n-文字一起使用

```
***Primary function: COMPGED;
options validvarname=any;
data n_literal;
  String1 = 'Invalid#n';
  String2 = 'Invalid';
  Comp1 = compged(String1,String2);
  Comp2 = compged(String1,String2,'n');
run;
title "Listing of Data Set N_LITERAL";
proc print data=n_literal noobs;
run;
```

## 说明

此程序演示了如何将 COMPGED 函数与 SAS n-文字一起使用。从 SAS 7 开始，SAS 变量名可以包含 SAS 名称中通常不允许的字符。系统选项 VALIDVARNAME 设置为 ANY，名称放在引号中，后跟字母 N。使用 n 修饰符（从字符串中删除引号和 'n'）和冒号修饰符（将较长的字符串截断为较短字符串的长度）会使变量 COMP2 的值为 0。请参见以下列表：

数据集 N_LITERAL 的列表：

| 字符串1 | 字符串2 | Comp1 | Comp2 |
|---|---|---|---|
| 'Invalid#n' | Invalid | 310 | 0 |

## 函数：COMPLEV

### 目的：

使用一种称为 Levenshtein 编辑距离的方法计算两个字符串之间的相似性。它与 COMPGED 函数类似，但使用的计算机资源较少，但可能无法很好地匹配拼写错误的名称。

### 语法：

```
COMPLEV(string-1, string-2 <,maxcost>
<,'modifiers'>)
```

string-1 是任何 SAS 字符值。

string-2 是任何 SAS 字符值。

maxcost（如果指定）是 COMPLEV 函数将返回的最大成本。如果成本计算结果大于 maxcost，则将返回 maxcost 的值。

modifiers（放在单引号或双引号中）：

- i 或 I 忽略大小写。
- l 或 L 删除前导空格。
- n 或 N 从任何参数（如果是 n-文字）中删除引号并忽略大小写。n-文字是带引号的字符串，后跟一个 'n'，用于非有效的 SAS 名称。
- :（冒号）将较长的字符串截断为较短字符串的长度。

注意：如果使用多个修饰符，则修饰符的顺序很重要。它们将按照出现的顺序应用。

## 示例

| 字符串1 | 字符串2 | 函数 | 返回值 |
|---|---|---|---|
| SAME | SAME | COMPLEV(STRING1, STRING2) | 0 |
| case | CASE | COMPLEV(STRING1, STRING2) | 4 |
| case | CASE | COMPLEV(STRING1, STRING2, 'I') | 0 |
| case | CASE | COMPLEV(STRING1, STRING2, 999, 'I') | 0 |
| Ron | Run | COMPLEV(STRING1, STRING2) | 1 |

## 程序 1.37：广义编辑距离（COMPGED）和 Levenshtein 编辑距离（COMPLEV）函数的演示

```
***Primary Functions: COMPGED and COMPLEV;
title "Demonstrating COMPGED and COMPLEV functions";
data _null_;
   input @1 String1 $char10.
      @11 String2 $char10.;
file print;
put "Function COMPGED";
Distance = compged(String1, String2);
Ignore_case = compged(String1, String2, 'i');
Lead_blanks = compged(String1, String2, 'l');
Case_trunc = compged(String1, String2, ':i');
Max = compged(String1, String2, 250);
put String1= String2= /
    Distance= Ignore_case= Lead_blanks= Case_trunc= Max= /;
put "Function COMPLEV";
Distance = complev(String1, String2);
Ignore_case = complev(String1, String2, 'i');
Lead_blanks = complev(String1, String2, 'l');
Case_trunc = complev(String1, String2, ':i');
Max = complev(String1, String2, 3);
put String1= String2= /
    Distance= Ignore_case= Lead_blanks= Case_trunc= Max= /;
datalines;
SAME, SAME
CASE, case
Longer, Long
abcdef, xyz
lead, lead
;
```

## 说明

在此程序中，所有默认成本都已使用，因此无需调用 COMPCOST。请注意，字符串是使用 $CHAR. 格式读入的，以便保留前导空格。如果要使用修饰符，必须将其放在引号中，并按希望修改操作进行的顺序输入。仔细检查以下 SAS 日志，可演示 COMPGED 和 COMPLEV 函数以及修饰符和 maxcost 参数的效果。

## 程序 1.37 的输出

```
Demonstrating COMPGED and COMPLEV functions
Function COMPGED
String1=SAME String2=SAME
Distance=0 Ignore_case=0 Lead_blanks=0 Case_trunc=0 Max=0
Function COMPLEV
String1=SAME String2=SAME
Distance=0 Ignore_case=0 Lead_blanks=0 Case_trunc=0 Max=0
Function COMPGED
String1=CASE String2=case
Distance=200 Ignore_case=0 Lead_blanks=200 Case_trunc=0 Max=200
Function COMPLEV
String1=CASE String2=case
Distance=2 Ignore_case=0 Lead_blanks=2 Case_trunc=0 Max=2
Function COMPGED
String1=Longer String2=Long
Distance=100 Ignore_case=100 Lead_blanks=100 Case_trunc=100 Max=100
Function COMPLEV
String1=Longer String2=Long
Distance=2 Ignore_case=2 Lead_blanks=2 Case_trunc=2 Max=2
Function COMPGED
String1=abcdef String2=xyz
Distance=550 Ignore_case=550 Lead_blanks=550 Case_trunc=550 Max=250
Function COMPLEV
String1=abcdef String2=xyz
Distance=6 Ignore_case=6 Lead_blanks=6 Case_trunc=6 Max=3
Function COMPGED
String1=lead String2=lead
Distance=320 Ignore_case=320 Lead_blanks=0 Case_trunc=320 Max=250
Function COMPLEV
String1=lead String2=lead
Distance=3 Ignore_case=3 Lead_blanks=0 Case_trunc=3 Max=3
```

以下程序演示了如何将 CALL COMPCOST 与 COMPGED 结合使用以及由此产生的差异。

## 程序 1.38：更改对 COMPGED 结果的 CALL COMPCOST 调用的影响

```
***Primary functions: CALL COMPCOST and COMPGED;
title "Program without Call to COMPCOST";
data _null_;
   input @1 String1 $char10.
      @11 String2 $char10.;
   Distance = compged(String1, String2);
   put String1= String2= /
      Distance=;
datalines;
Ron   Run
ABC   AB
;
title "Program with Call to COMPCOST";
data _null_;
   input @1 String1 $char10.
      @11 String2 $char10.;
   if _n_ = 1 then call compcost('append=1',33);
   Distance = compged(String1, String2);
   put String1= String2= /
      Distance=;
datalines;
Ron   Run
ABC   AB
;
```

## 说明

第一个 DATA_NULL_ 程序是使用 COMPGED 函数将 STRING1 与 STRING2 进行简单比较。第二个 DATA_NULL_ 程序在使用 COMPGED 函数之前调用 COMPCOST（注意使用 _N_ = 1）。在以下 SAS 日志中，您可以看到第一个程序中第二个观测值的距离为 50，而在第二个程序中为 33。这是因为将追加错误的默认值 50 点覆盖并将其设置为 33。

## 未调用 CALL COMPCOST 的程序的 SAS 日志

```
String1=Ron String2=Run
Distance=100
String1=ABC String2=AB
Distance=50
```

## 调用 CALL COMPCOST 的程序的 SAS 日志

```
String1=Ron String2=Run
Distance=100
String1=ABC String2=AB
Distance=33
```

## 函数：SOUNDEX

SOUNDEX 函数创建文本字符串的语音等效形式，以便进行模糊匹配。您可以在知识库的产品文档中研究 SOUNDEX 算法的详细信息，网址为 http://support.sas.com/documentation。简而言之，此算法使所有元音相等，以及发音相同的字母（例如 C 和 K）。此算法的一个特点是两个单词的首字母必须相同，才能获得语音匹配。

对于对模糊匹配主题感兴趣的读者，有一种称为 NYSIIS 的算法，类似于 SOUNDEX 算法，它保留元音位置信息并允许首字母不匹配。实现 NYSIIS 算法的宏副本可在此书的作者页面上找到，网址为 http://support.sas.com/authors。（从作者列表中选择 Ron Cody，找到 Functions 图书，然后单击链接 Example Code and Data。NYSIIS 宏包含为您可以下载的文件之一。）

此外，请参见 SPEDIS、COMPGED 和 COMPLEV 函数，以及 COMPCOST CALL 例程，以了解替代匹配算法。

### 目的：

创建文本字符串的语音等效形式。通常用于尝试匹配可能存在一些轻微拼写差异的名称。

### 语法：

`SOUNDEX(character-value)`

`character-value` 是任何 SAS 字符值。




## 程序 1.39：使用 SOUNDEX 函数对名称进行模糊匹配

```
***Primary function: SOUNDEX
***Prepare data sets FILE_1 and FILE_2 to be used in the match;
data file_1;
input @1 Name $10.
     @11 X 1.;
Sound_1 = soundex(Name);
datalines;
Friedman 4
Shields 1
MacArthur 7
ADAMS 9
Jose 5
Lundquist 9
;
```

```
data file_2;
input @1 Name $10.
     @11 Y 1.;
Sound_2 = soundex(Name);
datalines;
Freidman 5
Freidman 9
Shields 2
McArthur 7
Adams 6
Jones 3
Lundquist 9
;
```

***PROC SQL 用于创建笛卡尔积，即一个数据集中的所有名称与另一个数据集中的所有名称的组合。

如果您不熟悉笛卡尔积，请运行不带 WHERE 子句的以下 PROC SQL 代码。请注意，生成的表的大小是一个表中的行数乘以另一个表中的行数。对于“真实”数据集，生成的表很可能非常大。;

```
proc sql;
create table possible as
select file_1.name as Name1, X,
file_2.name as Name2, Y
from file_1, file_2
where Sound_1 eq Sound_2;
quit;
```

```
title "Possible Matches between two files";
proc print data=possible nobs;
run;
```

## 说明

两个 SAS 数据集（FILE_1 和 FILE_2）均包含名称、数据和名称的 SOUNDEX 值。将一个文件中的每个名称与另一个文件中的每个名称进行比较的一种方法是创建所谓的笛卡尔积。由于 FILE_1 中有六个观测值，FILE_2 中有七个观测值，因此笛卡尔积将包含 6 × 7 = 42 个观测值。要准确了解其工作原理，以下列表显示了数据集 FILE_1 和 FILE_2 的笛卡尔积（不带子集 WHERE 子句）。

| 名称1 | X | 名称2 | Y | Sound_1 | Sound_2 |
|---|---|---|---|---|---|
| Friedman | 4 | Friedman | 5 | F6355 | F6355 |
| Friedman | 4 | Freidman | 9 | F6355 | F6355 |
| Friedman | 4 | Shields | 2 | F6355 | S432 |
| Friedman | 4 | McArthur | 7 | F6355 | M2636 |
| Friedman | 4 | Adams | 3 | F6355 | A352 |
| Friedman | 4 | Jones | 6 | F6355 | J52 |
| Friedman | 4 | Lundquist | 9 | F6355 | L532223 |
| Shields | 1 | Freidman | 5 | S432 | F6355 |
| Shields | 1 | Friedman | 9 | S432 | F6355 |
| Shields | 1 | Shields | 2 | S432 | S432 |
| Shields | 1 | McArthur | 7 | S432 | M2636 |
| Shields | 1 | Adams | 3 | S432 | A352 |
| Shields | 1 | Jones | 6 | S432 | J52 |
| Shields | 1 | Lundquist | 9 | S432 | L532223 |
| MacArthur | 7 | Friedman | 5 | M2636 | F6355 |

在实际中，此数据集永远不会被创建（因为它可能太大）。相反，子集 WHERE 子句将生成的数据集限制为名称的 SOUNDEX 相等的观测值。

您现在只需要做的是选择所有名称的 SOUNDEX 等效值相等的观测值（SQL 术语中的行）。结果如下：

| 名称1 | X | 名称2 | Y |
| :--- | :--- | :--- | :--- |
| Friedman | 4 | Friedman | 5 |
| Friedman | 4 | Freidman | 9 |
| Shields | 1 | Shields | 2 |
| MacArthur | 7 | McArthur | 7 |
| ADAMS | 9 | Adams | 3 |
| Lundquist | 9 | Lundquist | 9 |

## 函数：SPEDIS

SPEDIS 函数计算两个单词之间的“拼写距离”。如果两个单词相同，则拼写距离为 0；对于每种类型的拼写错误，SPEDIS 会分配惩罚点。例如，如果两个单词的首字母不匹配，则会有相对较大的惩罚。如果两个字母被颠倒（例如用 'ie' 代替 'ei'），则惩罚较小。最终的拼写距离还基于被匹配单词的长度。长单词中的错误字母得分比短单词中的错误字母更小。

请看两个与 SPEDIS 函数类似的新函数（COMPGED 和 COMPLEV）。COMPGED 函数甚至有一个关联的 CALL 例程（COMPCOST），可让您调整各种拼写错误类别的成本。

SPEDIS、COMPGED 和 COMPLEV 函数有一些非常有趣的应用。接下来描述的一种应用可让您匹配拼写不完全相同的名称。您可能希望用每个备选函数尝试此同一程序，以比较匹配能力和计算机效率。

## 目的：

计算两个单词之间的拼写距离。两个单词越相似，得分越低。得分为 0 表示精确匹配。

## 语法：SPEDIS (word-1, word-2)

word-1 是任何 SAS 字符值。

word-2 是任何 SAS 字符值。

该函数返回两个单词之间的拼写距离。零表示单词相同。较高的得分表示单词越不相似。请注意，SPEDIS 是非对称的；被比较值的顺序会产生影响。该函数返回的值按要比较的字符串长度的百分比计算。因此，两个短单词中的错误返回的值大于两个长单词中相同错误的值。

以下表格列出了操作及其成本。这将让您了解不同类型拼写错误的严重程度。交换（互换）两个字母的惩罚小于插入一个字母，并且涉及字符串中第一个字符的错误比涉及字符串中间字母的错误惩罚更大。

| 操作 | 成本 | 说明 |
| :--- | :--- | :--- |
| MATCH | 0 | 无更改 |
| SINGLET | 25 | 删除双字母中的一个 |
| DOUBLET | 50 | 将一个字母加倍 |
| SWAP | 50 | 颠倒两个连续字母的顺序 |
| TRUNCATE | 50 | 从末尾删除一个字母 |
| APPEND | 35 | 在末尾添加一个字母 |
| DELETE | 50 | 从中间删除一个字母 |
| INSERT | 100 | 在中间插入一个字母 |
| REPLACE | 100 | 替换中间的一个字母 |
| FIRSTDEL | 100 | 删除第一个字母 |
| FIRSTINS | 200 | 在开头插入一个字母 |
| FIRSTREP | 200 | 替换第一个字母 |

## 示例

对于这些示例，WORD1="Steven"，WORD2 = "Stephen"，WORD3 = "STEVEN"。

| 函数 | 返回值 |
|---|---|
| SPEDIS(WORD1,WORD2) | 25 |
| SPEDIS (WORD2,WORD1) | 28 |
| SPEDIS (WORD1,WORD3) | 83 |
| SPEDIS (WORD1,"Steven") | 0 |

## 程序 1.40：使用 SPEDIS 函数匹配相同或仅略有不同的社会安全号码

```
**Primary function: SPEDIS;
data first;
   input ID_1 : $2. SS : $11.;
   datalines;
1A 123-45-6789
2A 111-45-7654
3A 999-99-9999
4A 222-33-4567
;
data second;
   input ID_2 : $2. SS : $11.;
   datalines;
1B 123-45-6789
2B 111-44-7654
3B 899-99-9999
4B 989-99-9999
5B 222-22-5467
;
let Cutoff = 10;
title "Output from SQL when CUTOFF is set to &CUTOFF";
proc sql;
   select ID_1,
          First.SS as First_SS,
          ID_2,
          Second.SS as Second_SS
   from first, second
   where spedis(First.SS, Second.SS) le &Cutoff;
quit;
```

## 说明

在此示例中，您希望匹配两个文件之间的社会安全号码，这两个号码可能略有不同（例如一位数字更改或两位数字互换）。尽管社会安全号码由数字组成，但您可以将这些值视为任何其他字母字符。该程序首先在 CUTOFF 值设置为 10 时运行，结果如下所示：

```
Output from SQL when CUTOFF is set to 10

ID_1   First_SS      ID_2   Second_SS

1A     123-45-6789   1B     123-45-6789
2A     111-45-7654   2B     111-44-7654
3A     999-99-9999   4B     989-99-9999
```

当您使用 CUTOFF 值设置为 20 运行同一程序时，您将获得一个额外的匹配——号码 3A 和 3B。这两个号码在第一位数字上不同，这导致了更大的惩罚。以下是 CUTOFF 设置为 20 时的列表：

```
Output from SQL when CUTOFF is set to 20

ID_1   First_SS      ID_2   Second_SS

1A     123-45-6789   1B     123-45-6789
2A     111-45-7654   2B     111-44-7654
3A     999-99-9999   3B     899-99-9999
3A     999-99-9999   4B     989-99-9999
```

## 程序 1.41：使用拼写距离（SPEDIS）函数对名称进行模糊匹配

```
***Primary function: SPEDIS
***Other function: PROPCASE;

data file1;
   input @1  Name $10.
       @11 X     1.;

datalines;
Friedman   4
Shields    1
MacArthur  7
ADAMS      9
Jose       5
Lundquist  9
;
```




```
data file_2;
   input @1 Name $10.
         @11 Y 1.;
datalines;
Freedman   5
Friedman   9
Schields   2
McArthur   7
Adams      3
Jones      6
Londquest  9
;
***PROC SQL is used to create a Cartesian product, combinations of all
   the names in one data set against all the names in the other.;
proc sql;
   create table possible as
   select file_1.name as Name1, X,
          file_2.name as Name2, Y
   from file_1, file_2
   where 0 lt spedis(propcase(Name1),propcase(Name2)) le 15;
quit;
title "Possible Matches between two files";
proc print data=possible nobs;
run;
```

此程序与前面的（SOUNDEX）示例类似。与在每个数据集中创建一个新变量（该变量为名称的 SOUNDEX 值）不同，此程序使用 PROC SQL 创建笛卡尔积（一个数据集中的每个观测值与第二个数据集中的每个观测值的组合）。WHERE 子句用于测试两个名称之间的拼写距离是否小于或等于 15。此外，通过指定拼写距离必须大于零来删除精确匹配。另外，PROPCASE 函数用于处理两个被匹配名称之间可能存在的大小写差异。（注：COMPGED 和 COMPLEV 函数允许使用修饰符在比较时忽略大小写。）

从以下列表可以看出，这种模糊匹配方法生成的匹配列表与使用 SOUNDEX 函数生成的列表不同。

| Name1 | X | Name2 | Y |
|---|---|---|---|
| Friedman | 4 | Friedman | 5 |
| Friedman | 4 | Friedman | 9 |
| Shields | 1 | Schields | 2 |
| MacArthur | 7 | MacArthur | 7 |

## 将字符串分为“单词”的函数

这些非常有用的函数和 CALL 例程可以将字符串分为单词。单词可以是由空格或您指定的其他分隔符分隔的字符。

### SCAN

SCAN 函数是可分隔字符值各部分的首要函数。至少就本人而言，此函数最常见的用途是当名、中间名和姓都存储在单个变量中时提取它们（你难道不讨厌这种情况吗？）。凭借定义分隔符的能力以及添加修饰符（SAS 9.2），此函数功能更加强大。

本书第一版包含了对 SCANQ 函数的讨论。由于 SCANQ 的所有功能都可以通过使用添加到 SCAN 函数中的新（SAS 9.2）修饰符（尤其是 `q` 和 `s` 修饰符）来复制，因此本版本删除了该函数。

```
Function: SCAN
Purpose: Extracts a specified word from a character value, where word is defined as the characters separated by a set of specified delimiters. The length of the returned variable is 200, unless previously defined.
Syntax: SCAN(char-value, n <,'delimiters'<'modifiers'>>)
```

char-value 是任何 SAS 字符值。

n 是字符串中的第 n 个“单词”。如果 n 大于单词数量，SCAN 函数返回缺失值。如果 n 为负数，则从右到左扫描字符值。零是无效值。

delimiters 是可选参数。如果省略，ASCII 环境（用于 PC 和 UNIX 机器）中的默认分隔符如下：

```
blank . < ( + & ! $ * ) ; ^ - / , % |
```

对于 EBCDIC 环境（主要用于大型机计算机），默认分隔符如下：

```
blank . < ( + | & ! $ * ) ; ¬ - / , % | ¢
```

如果指定任何分隔符，则仅这些分隔符生效。第一个单词之前的分隔符无效。两个或多个相邻分隔符被视为一个。

修饰符（在 SAS 9.2 中添加）是预定义字符的可选列表，用于将字符类（例如所有数字）添加到分隔符列表中，或反转分隔符的解释方式（特别是 k 修饰符）。如果要指定修饰符，还必须提供分隔符列表。除 k 和 i 修饰符外，修饰符指定的字符类将被解释为除了您在分隔符列表中提供的分隔符之外的分隔符。

您还可以使用 m 修饰符来更改连续分隔符以及字符串开头或结尾处分隔符的解释方式。如果没有 m 修饰符，多个连续分隔符被视为单个分隔符，并且字符串开头或结尾处的分隔符会被忽略。使用 m 修饰符将连续分隔符视为分隔长度为零的字符串。有关 m 和其他修饰符的更多详细信息，请参阅知识库中的产品文档，网址为 http://support.sas.com/documentation。

请注意，修饰符是在 SAS 9.2 中添加的。

- a 包含所有大写和小写字母。
- c 包含控制字符。
- d 包含所有数字。
- h 包含水平制表符。
- i 忽略大小写。
- k 使用不在分隔符列表中的字符作为分隔符。
- l 包含小写字符。
- m 对多个连续分隔符采用不同的处理方式（请参阅前面的说明）。
- p 包含所有标点符号。
- s 包含所有空格字符（空格、制表符、垂直制表符和水平制表符）。
- u 包含大写字符。

## 示例

对于这些示例，

```
STRING1 = "ABC DEF"
STRING2 = "ONE?TWO THREE+FOUR|FIVE"
STRING3 = "abc1def2ghi"
STRING4 = "123, 456"
```

这是 ASCII 示例。

| 函数 | 返回值 |
|---|---|
| SCAN(STRING1,2) | "DEF" |
| SCAN(STRING1,-1) | "DEF" |
| SCAN(STRING1,3) | 缺失值 |
| SCAN(STRING2,4) | "FIVE" (? 不是默认分隔符) |
| SCAN(STRING2,2," ") | "THREE+FOUR|FIVE" |
| SCAN(STRING1,0) | SAS 日志中出现错误 |
| SCAN(STRING3,2," ","d") | "def" |
| SCAN(STRING3,2," ","ka") | "def" |
| SCAN(STRING4,2," ") | "456" |
| SCAN(STRING4,2," ","m") | 缺失值（2 个逗号被视为两个分隔符） |

## 程序 1.42：使用 SCAN 函数将带分数转换为小数值的新方法

```
**Primary function: SCAN
**Other function: INPUT;

data prices;
   input @85 Mixed $6.;
   Integers = scan(Mixed,1,' / ');
   Numerator = scan(Mixed,2,' / ');
   Denominator = scan(Mixed,3,' / ');
   if missing(Numerator) then Value = input(Integer,8.);
   else Value = input(Integer,8.) +
      (input(Numerator,8.) / input(Denominator,8.));
   keep Stock Mixed Value;
   datalines;
   ABC 14 3/8
   XYZ 8
   TWW 5 1/8
   ;
   title "Listing of Data Set PRICES";
   proc print data=prices noobs;
   run;
```

### 说明

SCAN 函数除了从文本表达式中提取选定单词之外，还有许多其他用途。在此程序中，您希望将诸如 23 5/8 之类的数字转换为小数值（23.675）。实现此目的的一种优雅方法是使用 SCAN 函数将带分数分为三部分：整数、分数的分子和分母。完成此操作后，您只需使用 INPUT 函数将每个部分转换为数值，并将整数部分与小数部分相加即可。如果正在处理的数字没有小数部分，SCAN 函数将为变量 NUMERATOR 和 DENOMINATOR 返回缺失值。以下是列表：

| 股票 | 混合数 | 值 |
|---|---|---|
| ABC | 14 3/8 | 14.375 |
| XYZ | 8 | 8.000 |
| TWW | 5 1/8 | 5.125 |

## 程序 1.43：读取制表符分隔文件的程序

```
***Primary function: SCAN;

data read_tabs;
   infile 'c:\\books\\functions\\tab_file.txt' pad;
   input @1 String $20.;
   Length Middle $ 12;
   First = scan(String,1, ' ', 'h');
   Middle = scan(String,2, ' ', 'h');
   Last = scan(String,3, ' ', 'h');
   drop String;
run;

title "Listing of Data Set READS_TABS";
proc print data=read_tabs noobs;
run;
```

### 说明

此程序读取由制表符分隔的值。虽然可以使用 INFILE 选项 DLM='09'X（制表符的 ASCII 十六进制值，EBCDIC 则为 '05'X）来读取此文件，但带 h 修饰符（水平制表符）的 SCAN 函数提供了一种简便的替代方法。如果您从其他系统导入了文件，并且各个值包含制表符或其他不可打印的空白字符，则此方法尤其有用。

| 名 | 中间名 | 姓 |
|---|---|---|
| Ron | P. | Cody |
| Ralph | Waldo | Emerson |
| Alfred | E. | Newman |

## 程序 1.44：当名称字段包含名、可能的中间名首字母和姓时，按姓字母顺序列表

```
***Primary function: SCAN;

data first_last;
   input @1 Name $20.
      @21 Phone $13.;
   ***extract the last name from name;
   Last_name = scan(Name,-1,' '); /* scans from the right */
   datalines;
Jeff W. Snoker      (908)782-4382
```




Raymond Albert (732)235-4444
Steven J. Foster (201)567-9876
Jose Romero (516)593-2377

```
title "Names and Phone Numbers in Alphabetical Order (by Last Name)";
proc report data=first_names last nowd;
columns Name Phone Last_name;
define Last_name / order noprint width=20;
define Name / display 'Name' left width=20;
define Phone / display 'Phone Number' width=13 format=$13.;
run;
```

## 解释

使用 -1 作为 SCAN 函数的第二个参数，可以轻松提取姓氏。该参数的负值会导致从右到左扫描。以下是 REPORT 过程的输出：

| 姓名 | 电话号码 |
| --- | --- |
| Raymond Albert | (732)235-4444 |
| Steven J. Foster | (201)567-9876 |
| Jose Romero | (516)593-2377 |
| Jeff W. Snooker | (908)782-4382 |

## CALL SCAN

CALL SCAN 例程与 SCAN 函数类似。CALL 例程返回第 n 个单词的位置和长度（也许可用于后续的 SUBSTR 函数），而不是返回单词本身。

### 函数：CALL SCAN

**目的：** 将字符串拆分为单词，其中**单词**定义为由一组指定分隔符分隔的字符，并返回第 n 个单词的起始位置和长度。

从 SAS 9.2 开始，CALL 例程允许您提供修饰符（与函数使用的相同）。

### 语法：

```
CALL SCAN(char-value, n, position, length
<, 'delim' ><,'modifiers'>)
```

char-value 是任何 SAS 字符值。

n 是字符串中的第 n 个“单词”。如果 n 大于单词数量，
SCAN CALL 例程将 position 和 length 的值设为 0。
如果 n 为负数，扫描将从右到左进行。

position 是返回第 n 个单词在 char-value 中起始位置的数值变量名称。

length 是返回第 n 个单词长度的数值变量名称。

delim 是一个可选参数，表示要视为分隔符的字符或字符列表。如果省略，ASCII 环境中的默认分隔符如下：

```
blank . < ( + & ! $ * ) ; ^ - / , % |
```

对于 EBCDIC 环境，默认分隔符如下：

```
blank . < ( + | & ! $ * ) ; ¬ - / , % | ¢
```

如果指定了任何分隔符，则仅这些分隔符生效。ASCII II 和 EBCDIC 系统中的分隔符略有不同。

modifiers 是一个字符值，用于指定一个或多个修饰符。修饰符列表及其含义与 SCAN 函数使用的相同。

某些修饰符只是将分隔符添加到列表中（例如所有小写字母）。某些修饰符会更改函数的工作方式。例如，m 修饰符指定将多个分隔符以及字符串开头或结尾的分隔符视为单独的分隔符。

### 示例

对于这些示例，STRING1 = "ABC DEF GHI" 且
STRING2 = "ONE?TWO THREE+FOUR|FIVE"。

| 函数 | 位置 | 长度 |
| :--- | :--- | :--- |
| CALL SCAN(STRING1,2,POSITION,LENGTH) | 5 | 3 |
| CALL SCAN(STRING1,-1,POSITION,LENGTH) | 9 | 3 |
| CALL SCAN(STRING1,3,POSITION,LENGTH) | 0 | 0 |
| CALL SCAN(STRING2,1,POSITION,LENGTH) | 1 | 7 |
| CALL SCAN(STRING2,4,POSITION,LENGTH) | 20 | 4 |
| CALL SCAN(STRING2,2,POSITION,LENGTH," ") | 9 | 15 |
| CALL SCAN(STRING1,0,POSITION,LENGTH) | 缺失 | 缺失 |

## 程序 1.45：演示 SCAN CALL 例程

```
**Primary function: CALL SCAN;
data words;
   input String $40.;
   Delim = 'Default';
   N = 2;
   call scan(String,N,Position,Length);
   output;
   N = -1;
   call scan(String,N,Position,Length);
   output;
   Delim = '#';
   N = 2;
   call scan(String,N,Position,Length,'#');
   output;
datalines;
ONE TWO THREE
One#Two#Three#Four
;
title "Listing of Data Set WORDS";
proc print data=words noobs;
run;
```

### 解释

本程序中调用了三次 SCAN 例程，两次使用默认分隔符，一次使用井号（#）作为分隔符。请注意，使用负参数会导致从右到左扫描。此程序的输出如下所示：

| 字符串 | 分隔符 | N | 位置 | 长度 |
|---|---|---|---|---|
| ONE TWO THREE | 默认 | 2 | 5 | 3 |
| ONE TWO THREE | 默认 | -1 | 9 | 5 |
| ONE TWO THREE | # | 2 | 0 | 0 |
| One#Two Three*Four | 默认 | 2 | 5 | 4 |
| One#Two Three*Four | 默认 | -1 | 16 | 4 |
| One#Two Three*Four | # | 2 | 6 | 35 |

## 程序 1.46：使用 CALL SCAN 统计字符串中的单词数

```
**Primary function: CALL SCAN;
data count;
   input String $40.;
   do i = 1 to 99 until (Length eq 0);
      call scan(String,i,Position,Length);
   end;
   Num_words = i-1;
   drop Position Length i;
datalines;
ONE TWO THREE
ONE TWO
ONE
;
title "Listing of Data Set COUNT";
proc print data=count noobs;
run;
```

### 解释

请注意，COUNTW 函数可以直接完成此任务——此处使用 CALL SCAN 仅为说明此 CALL 例程的工作原理。

当 CALL SCAN 例程中第二个参数的值大于字符串中的单词数量时，位置和长度值均设置为 0。在此，CALL 例程位于 DO 循环中，该循环一直迭代直到例程返回长度为 0。因此，单词数比该数字少 1。以下是列表：

| 字符串 | 单词数 |
| :--- | :--- |
| ONE TWO THREE | 3 |
| ONE TWO | 2 |
| ONE | 1 |

## 在字符串中替换字母或单词的函数

TRANSLATE 可在字符串中将一个字符替换为另一个字符。TRANWRD 可将一个单词或多个单词替换为一个或多个单词。TRANWRD 在地址标准化等任务中特别有用。

### 函数：TRANSLATE

**目的** 交换一个字符值为另一个字符值。例如，您可能希望将值 1-5 更改为值 A-E。

**语法：** `TRANSLATE (character-value, to-1, from-1 <,... to-n, from-n>)`

`character-value` 是任何 SAS 字符值。

`to-n` 是单个字符或字符值列表。

`from-n` 是单个字符或字符列表。

`from-n` 中列出的每个字符都将更改为 `to-n` 中的相应值。如果字符值未在 `from-n` 中列出，则不受影响。（大多数 SAS 程序员认为后两个参数（`from` 和 `to`）的顺序是颠倒的。）

### 示例

在这些示例中，CHAR = "12X45"，ANS = "Y"。

| 函数 | 返回值 |
|---|---|
| TRANSLATE (CHAR,"ABCDE","12345*") | "ABXDE" |
| TRANSLATE (CHAR,'A','1','B','2','C','3','D','4','E','5') | "ABXDE" |
| TRANSLATE (ANS,"10","YN") | "1" |

## 程序 1.47：将值 '1'、'2'、'3'、'4' 和 '5' 分别转换为 'A'、'B'、'C'、'D' 和 'E'

```
**Primary function: TRANSLATE;

data multiple ;
   input Ques : $1. @8;
   Ques = translate(Ques,'ABCDE','12345*');
datalines;
1 4 3 2 5
5 3 4 2 1
;
title "Listing of Data Set MULTIPLE";
proc print data=multiple noobs;
run;
```

### 解释

在此示例中，您希望将字符值 1-5 转换为字母 A-E。本文作者认为该函数中的两个参数似乎是颠倒的。您可能期望顺序为“from-to”而不是反过来。我想 SAS 的其他人也有同样的感受，因为较新的函数 TRANWRD（下一个示例）对其参数使用“from-to”顺序。虽然您可以使用格式结合 PUT 函数来执行此转换，但 TRANSLATE 函数在此类情况下更加紧凑且易于使用。数据集 MULTIPLE 的列表如下：

| 问题 |
|------|
| A |
| D C |
| B C B E |
| E C D B |
| A |

## 程序 1.48：将值 "Y" 和 "N" 转换为 1 和 0

```
***Primary functions: TRANSLATE, UPCASE
***Other functions: INPUT;

data yes_no;
   length Char $ 1;
   Input Char @@;
   x = input(
      translate(
         upcase(Char),'01','NY'),1.);
datalines;
N Y n y A B 0 1
;
title "Listing of Data Set YES_NO";
proc print data=yes_no noobs;
run;
```

### 解释

这个相当愚蠢的程序主要是为了演示 TRANSLATE 和 UPCASE 函数。几个 IF 语句结合 DATA 步骤中的 UPCASE 函数可能会更直接。在此程序中，UPCASE 函数将 "n" 和 "y" 的小写值转换为其大写等效值。然后 TRANSLATE 函数将 N 和 Y 分别转换为字符 "0" 和 "1"。最后，INPUT 函数执行字符到数值的转换。请注意，数据值 "1" 和 "0" 不会被转换，但会被转换为数值。如下列表所示，该程序确实完成了任务。




数据集 YES_NO 的列表

| 字符 | x |
|---|---|
| N | 0 |
| Y | 1 |
| n | 0 |
| y | 1 |
| A | . |
| B | . |
| 0 | 0 |
| 1 | 1 |

## 函数：TRANWRD

**目的：** 将字符串中的一个或多个单词替换为替换单词或单词。它的工作方式类似于大多数字处理器的查找和替换功能。

**语法：** TRANWRD(character-value, find, replace)

character-value 是任何 SAS 字符值。

find 是你在 character-value 中搜索并希望用 replace 值中的字符或字符替换的一个或多个字符。

replace 是替换整个 find 值的一个或多个字符。

此处类比大多数字处理器的查找和替换功能，find 表示你要搜索的字符串，replace 表示将替换找到的值的字符串。请注意，此函数中 find 和 replace 的顺序与 TRANSLATE 函数中的顺序相反（对本文作者来说更合乎逻辑）。

如果 replace 值比 find 值长，结果可能会被截断。请确保结果的长度足够。

### 示例

对于这些示例，STRING = "123 Elm Road"，FIND = "Road"，REPLACE = "Rd"。

| 函数 | 返回值 |
|---|---|
| TRANWRD(STRING,FIND,REPLACE) | "123 Elm Rd." |
| TRANWRD ("Now is the time","is","is not") | "Now is not the time" |
| TRANWRD ("one two three","four","4") | "one two three" |
| TRANWRD ("Mr. Rogers","Mr.", "") | " Rogers" |
| TRANWRD ("ONE TWO THREE","ONE TWO","A B") | "A B THREE" |

### 程序 1.49：将地址中的 Street 等单词转换为 St. 等缩写

```
**Primary function: TRANWRD;
data convert;
input address $20.;
** Convert Street, Avenue and Road to their abbreviations;
Address = tranwrd(Address,'Street','St.');
Address = tranwrd (Address,'Avenue','Ave.');
Address = tranwrd (Address,'Road','Rd.');
datalines;
89 Lazy Brook Road
123 River Rd.
12 Main Street
;
title 'Listing of Data Set CONVERT';
proc print data=convert;
run;
```

### 说明

TRANWRD 是一个非常有用的函数。此示例使用它来帮助标准化邮寄列表，用缩写替换完整单词。此函数的另一个用途是将替换字符串设为空白，从而允许你从地址中删除 Jr. 或 Mr. 等单词。转换后的地址显示在以下列表中：

数据集 CONVERT 的列表

| 观测值 | 地址 |
|---|---|
| 1 | 89 Lazy Brook Rd. |
| 2 | 123 River Rd. |
| 3 | 12 Main St. |

## 计算字符串长度的函数

以下四个函数用于计算字符值的长度。LENGTH 函数（其中最古老的一个）在计算时不计算尾随空格。LENGTHN 函数与 LENGTH 函数相同，只有一个例外：如果存在空字符串（严格来说，由全空格组成的字符串），LENGTH 函数返回值为 1，而 LENGTHN 函数返回值为 0。我建议将 LENGTH 函数用作通用长度函数，以取代较旧的 LENGTH 函数。LENGTHC 函数的操作方式与 LENGTH 函数类似，但它在计算中会计算尾随空格。最后，LENGTHM 函数计算用于在内存中存储该变量的长度。在大多数应用程序中，LENGTH 和 LENGTHC 函数返回相同的值。使用宏变量时，你可能会看到一些差异。LENGTHC 函数是确定字符变量存储长度的有用方法（例如，而不是使用 PROC CONTENTS）。

### 函数：LENGTH

Purpose: 确定字符值的长度，不计算尾随空格。空参数返回值为 1。

语法: LENGTH (character-value)

character-value 是任何 SAS 字符值。

### 示例

对于这些示例，CHAR = "ABC " 。

| 函数 | 返回值 |
|---|---|
| LENGTH("ABC") | 3 |
| LENGTH(CHAR) | 3 |
| LENGTH(" ") | 1 |

### 函数：LENGTHC

Purpose: 确定字符值的长度，包括尾随空格。

语法: LENGTHC(character-value)

character-value 是任何 SAS 字符值。

### 示例

对于这些示例，CHAR = "ABC "。

| 函数 | 返回值 |
|---|---|
| LENGTHC("ABC") | 3 |
| LENGTHC(CHAR) | 6 |
| LENGTHC(" ") | 1 |

### 函数：LENGTHM

Purpose: 确定内存中字符变量的长度。

语法: LENGTHM(character-value)

character-value 是任何 SAS 字符值。

### 示例

对于这些示例，CHAR = "ABC "。

| 函数 | 返回值 |
|---|---|
| LENGTHM("ABC") | 3 |
| LENGTHM(CHAR) | 6 |
| LENGTHM(" ") | 1 |

### 函数：LENGTHN

Purpose: 确定字符值的长度，不计算尾随空格。空参数返回值为 0。

语法: LENGTHN(character-value)

character-value 是任何 SAS 字符值。

### 示例

对于这些示例，CHAR = "ABC "。

| 函数 | 返回值 |
|---|---|
| LENGTHN("ABC") | 3 |
| LENGTHN(CHAR) | 3 |
| LENGTHN(" ") | 0 |

### 程序 1.50：演示 LENGTH、LENGTHC、LENGTHM 和 LENGTHN 函数

```
**Primary functions: LENGTH, LENGTHC, LENGTHM, LENGTHN;
data length_func;
file print;
Notrail = "ABC";
Trail = "DEF "; * Three trailing blanks;
Null = "";
length_notrail = length(Notrail);
Length_trail = length(Trail);
length_null = length(Null);
Lengthc_notrail = lengthc(Notrail);
Lengthc_trail = lengthc(Trail);
Lengthc_null = lengthc(Null);
Lengthm_notrail = lengthm(Notrail);
Lengthm_trail = lengthm(Trail);
Lengthm_null = lengthm(Null);
Lengthn_notrail = lengthn(Notrail);
Lengthn_trail = lengthn(Trail);
Lengthn_null = lengthn(Null);
put "Trail:" Trail /
    "Notrail:" Notrail /
    "Null:" Null /
    (Length:) (=) /25*'-' /
    (Lengthc:) (=) /
    (Lengthm:) (=) /
    (Lengthn:) (=) ;
run;
```

### 说明

LENGTH 和 LENGTHN 函数返回字符变量的长度，**不计算尾随空格**。LENGTH 和 LENGTHN 函数之间的唯一区别是，LENGTH 函数对空字符串返回值为 1，而 LENGTHN 函数返回值为 0。LENGTHC 函数在其计算中**计算尾随空格**。最后，LENGTHM 函数返回用于存储该变量的内存字节数。请注意，在此程序中，LENGTHM 和 LENGTHC 函数产生相同的值。请查看以下列表，以确保你理解这些函数之间的差异：

```
Notrail:ABC
Trail:DEF
Null:
.........+....1.......+....2.......+....3.......+....4.......+....5.......+....6.......+....7.......+....8
Length_notrail=3 Length_trail=9 Length_null=1
Lengthc_notrail=3 Lengthc_trail=6 Lengthc_null=1
Lengthn_notrail=3 Lengthn_trail=3 Lengthn_null=0
```

## 计算字符串中字母或子字符串数量的函数

COUNT 函数统计给定子字符串在字符串中出现的次数。COUNTC 函数统计特定字符在字符串中出现的次数。最后，COUNTW 函数统计字符值中“单词”（即由分隔符分隔的字符）的数量。

### 函数：COUNT

**目的：** 统计给定子字符串在字符串中出现的次数。使用修饰符可以忽略大小写。如果未找到子字符串的任何出现，该函数返回 0。

**语法：** `COUNT(character-value, find-string <,'modifiers'>)`

_字符值_ 是任何 SAS 字符值。

_查找字符串_ 是要计数的字符变量或 SAS 字符串字面量。以下 _修饰符_ 放在单引号或双引号中，可与 COUNT 一起使用：

- i 或 I 忽略大小写。
- t 或 T 忽略字符值和查找字符串中的尾随空格。

### 示例

对于这些示例，STRING1 = "How Now Brown COW" 且 STRING2 = "ow"。

| 函数 | 返回值 |
|---|---|
| COUNT(STRING1, STRING2) | 3 |
| COUNT(STRING1,STRING2,'I') | 4 |
| COUNT(STRING1, "XX") | 0 |
| COUNT("ding and dong","g ") | 1 |
| COUNT("ding and dong","g ","T") | 2 |

### 程序 1.51：使用 COUNT 函数统计字符串中单词 "the" 出现的次数

```
**Primary Function: COUNT;

data dracula;
    input String $char60.;
    Num = count(String,"the");
    num_no_case = count(String,"the",'i');
datalines;
The number of times "the" appears is the question
This line
None on this line!
There is the map
;
title "Listing of Data Set DRACULA";
proc print data=dracula noob;
run;
```

### 说明

在此程序中，COUNT 函数与和不带 i（忽略大小写）修饰符一起使用。在第一个观测值中，第一个 "The" 具有大写 T，因此它不匹配子字符串，且未针对变量 NUM 计数。但当使用 i 修饰符时，它会计数。第二个观测值也是如此。当没有子字符串出现时，如第三个观测值所示，该函数返回 0。第四行数据演示了 COUNT 在搜索字符串时忽略单词边界。以下是数据集 DRACULA 的列表：



数据集 DRACULA 的列表

| 字符串 | 数量 | 不区分大小写的数量 |
|---|---|---|
| "the" 出现的次数是问题 | 2 | 3 |
| THE the | 1 | 2 |
| 此行没有！ | 0 | 0 |
| 那里有地图 | 1 | 2 |

## 函数：COUNTCT

**用途：** 统计字符串中出现或未出现的单个字符的数量。使用修饰符可以忽略大小写。另一个修饰符允许您统计字符串中未出现的字符。如果未找到指定字符，该函数返回 0。

**语法：** COUNTCT(character-value, characters <,'modifiers'>)

character-value 是任何 SAS 字符值。

characters 是要计数的一个或多个字符。它可以是字符串字面量（带引号的字母）或字符变量。

以下修饰符（放在引号中）可与 COUNTCT 一起使用：

- i 或 I 忽略大小写。
- o 或 O 仅处理一次字符或字符及修饰符。

如果在同一 DATA 步中使用 COUNTCT 函数，则使用先前的字符和修饰符值，当前值将被忽略。

- t 或 T 忽略 character-value 或 characters 中的尾随空格。请注意，当查找空格或使用 v 修饰符时，此修饰符尤其重要。

- v 或 V 仅计算 character-value 中未出现的字符。请记住，除非使用 t 修饰符，否则此计数将包括尾随空格。

## 示例

对于这些示例，STRING1 = "How Now Brown COW" 且 STRING2 = "wo"。

| 函数 | 返回值 |
| :--- | :--- |
| COUNTTC("AaBbbCDE","CBA") | 3 |
| COUNTTC("AaBbbCDE","CBA",'i') | 6 |
| COUNTTC(STRING1, STRING2) | 6 |
| COUNTTC(STRING1,STRING2,'i') | 8 |
| COUNTTC(STRING1, "XX*") | 0 |
| COUNTTC("ding and dong","g ") | 4 (2 个 g 和 2 个空格) |
| COUNTTC("ding and dong","g ","t*") | 2 (已修剪空格) |
| COUNTTC("ABCDEabCde","BCD",'vi') | 4 (A、E、a 和 e) |

## 程序 1.52：演示 COUNTTC 函数以查找一个或多个字符或检查字符串中是否不存在字符

```
***Primary Function: COUNTTC;
data count_char;
   input String $20.;
   Num_A = countc(String,'A');
   Num_Aa = countc(String,'a','i');
   Num_A_or_B = countc(String,'AB');
   Not_A = countc(String,'a','v');
   Not_A_trim = countc(String,'a','v','t');
   Not_Aa = countc(String,'A','iv');
datalines;
UPPER A AND LOWER a
abAB
BBBbb
;
```

```
title "Listing of Data Set COUNT_CHAR";
proc print data=count_char;
run;
```

## 说明

此程序演示了 COUNTC 函数的几个特性。函数的第一种用法仅查找字符串中大写字母 A 出现的次数。接下来，通过添加 `i` 修饰符，统计大写或小写 A 的数量。接下来，当列表中放置多个字符时，函数返回列出字符的总数。`v` 修饰符很有趣。第一次使用时，COUNTC 统计字符串中不是大写字母 A 的字符数量。请注意，在以下列表中，此计数包括尾随空格。但是，在程序的下一条语句中，当 `v` 和 `t` 修饰符一起使用时，尾随空格不被计数。

| 观测值 | 字符串 | Num_A | Num_Aa | Num_A_or_B | Not_A | Not_A_trim | Not_Aa |
|---|---|---|---|---|---|---|---|
| 1 | UPPER A AND LOWER a | 2 | 3 | 2 | 18 | 17 | 17 |
| 2 | abAB | 1 | 2 | 2 | 19 | 3 | 18 |
| 3 | BBBbbb | 0 | 0 | 3 | 20 | 6 | 20 |

## 函数：COUNTW

**用途：** 统计字符值中的单词数量。通过使用修饰符，您可以更改此函数的操作方式。如果您不指定分隔符，则有一组默认分隔符，具体取决于您使用的是 ASCII 还是 EBCDIC（因此，我们建议您在使用此函数时指定分隔符）。如果未找到子字符串的出现，该函数返回 0。

**语法：** `COUNTW(character-value <,delim> <,'modifiers'>)`

`character-value` 是任何 SAS 字符值。

`delim` 是分隔符列表。请注意，如果您使用 `k` 修饰符，此列表表示不是分隔符的字符。

如果省略此参数，ASCII 环境（用于 PC 和 UNIX 机器）的默认分隔符如下：

```
blank . < ( + & ! $ * ) ; ^ / - , % |
```

对于 EBCDIC 环境（主要用于大型机计算机），默认分隔符如下：

```
blank . < ( + | & ! $ * ) ; - / , % |
```

modifiers 是一个或多个字符值，用于定义修饰符类（例如所有标点符号）或修改函数的操作方式（请参见以下列表）。如果您提供自己的分隔符列表，则由修饰符定义的任何分隔符都将添加到您的列表中。如果您要提供修饰符，还必须指定分隔符列表。

以下修饰符（放在单引号或双引号中）可与 COUNTW 一起使用：

- a 包含字母字符（大写或小写）。
- c 包含控制字符。
- d 包含数字。
- h 包含水平制表符。
- i 忽略大小写。
- k 将不在您的分隔符列表或由修饰符定义中的所有字符视为分隔符。
- l 包含小写字符。
- m 影响多个分隔符的处理方式。不使用此修饰符时，多个分隔符被视为单个分隔符，并且字符串开头或结尾的分隔符被忽略。使用 'm' 修饰符会导致多个分隔符分隔长度为零的单词。此外，字符串开头或结尾的分隔符也分隔长度为零的单词。
- o 仅处理一次修饰符列表（即使它们的值发生变化）。这可能使此函数运行得更快。
- p 包含所有标点符号。
- q 忽略引号内的分隔符。
- s 包含空格字符（空格、制表符、水平和垂直换行符）。

- t 从 character-value 和分隔符参数中修剪尾随空格。
- u 包含大写字符。
- w 包含可打印字符。
- x 包含十六进制数字。

## 示例

```
For these examples,
STRING1 = "How Now Brown COW"
STRING2 = "one,two,three,four"
STRING3 = "one,,two,,three"
```

| 函数 | 返回值 |
| --- | --- |
| COUNTW(STRING1) | 4 |
| COUNTW(STRING1, ' ') | 4 |
| COUNTW(STRING2) | 4 |
| COUNTW(STRING2, ' ') | 1 |
| COUNTW(STRING3) | 3 |
| COUNTW(STRING3, ' ', 'm') | 5 |

## 程序 1.53：演示 COUNTW 函数

```
***Primary function: COUNTW;
data count_words;
input String $40.;
Words = countw(String, 'sp');
datalines;
One two three four
One, and 3,4,5
oneword
;
title "Listing of data set COUNT_WORDS";
proc print data=count_words noobs;
run;
```

## 说明

在此程序中，使用修饰符 `s`（空格字符）和 `p`（标点符号）来选择单词分隔符。请记住，第一个参数和修饰符之间需要两个逗号。如果只有一个逗号，函数将把字母 `s` 和 `p` 视为分隔符。以下是输出：

数据集 COUNT_WORDS 的列表

| 字符串 | 单词数 |
| :--- | :--- |
| One two three four | 4 |
| One, and 3,4,5 | 5 |
| oneword | 1 |

## 其他字符串函数

不要被标题中的“其他”所吓倒。这些函数中的许多都非常有用；它们只是没有整齐地归类。

## 函数：CHOOSEC

## 用途：从字符值列表中选择一个字符值（作为函数的第 2 到第 n 个参数提供）

## 语法：`CHOOSEC(item-number, value-1<, value-2, ...>)`

`item-number` 选择要从值列表中返回的哪个项目。如果值为负数，则从列表末尾开始计数。`value-n` 是可供选择的字符值。

如果未定义结果字符值的长度，则将其分配长度为 200。

## 示例：

对于这些示例，Name1 = "Fred"，Name2 = "Harriet"，Name3 = "Joyce"。





| 函数 | 返回值 |
|---|---|
| CHOOSEC(1,Name1,Name2,Name3) | Fred |
| CHOOSEC(2,Name1,Name2,Name3) | Harriet |
| CHOOSEC(4,Name1,Name2,Name3) | 缺失值 (_error_ = 1) |
| CHOOSEC(-1,Name1,Name2,Name3) | Joyce |

## 程序 1.54：使用 CHOOSEC 函数为每个候选人（编号 1 到 n）随机选择三位评审员中的一位

```
***Primary function: CHOOSEC;
***Other functions: CEIL, RANUNI;

data Reviewer;
   do Candidate = 1 to 10;
      Name = choosec(ceil(ranuni(0)*3),"Fred","Mary","Xi");
      output;
   end;
run;

title "Listing of data set REVIEWER";
proc print data=reviewer noobs;
run;
```

### 说明

首先，感谢 Mike Zdeb 提出此示例以及演示 CHOOSEN 的示例（稍后介绍）。

在此示例中，您希望在每位候选人到达时，随机分配三位面试官中的一位来面试。CHOOSEC 函数的第一个参数是一个数值，用于指定在随后的参数列表中选择哪个字符值。生成 1 到 n 之间随机整数的一种方法是，首先使用 RANUNI 函数生成 0 到 1 之间的随机值。接下来，将此值乘以 n，生成 0 到 n 之间的随机数。最后，CEIL 函数将正数向上舍入到下一个最高整数。例如，如果随机函数生成的值为 .1，则 3 乘以 .1 等于 .3。将其向上舍入到下一个最高整数，即得到 1。生成 1 到 n 之间随机整数的另一种表达式是 (int(ranuni(0) * 3) + 1)。有关随机函数的用法，可参阅第 9 章“随机数函数”。

一旦生成了 1 到 3 之间的随机整数，CHOOSEC 函数将返回与该选择对应的名称。

以下是列表：

数据集 REVIEWER 的列表

| 候选人 | 姓名 |
|-----------|------|
| 1 | Xi |
| 2 | Xi |
| 3 | Fred |
| 4 | Mary |
| 5 | Fred |
| 6 | Fred |
| 7 | Mary |
| 8 | Mary |
| 9 | Fred |
| 10 | Fred |

## 函数：CHOOSEN

用途：从数值列表中选择一个数值（这些数值作为函数的第 2 到第 n 个参数提供）。

注意：这并非真正的字符函数，但在 CHOOSEC 函数之后将其包含在此处也有些道理。

### 语法：CHOOSEN(item-number, value-1<, value-2, ...>)

item-number 选择要从值列表中返回的哪个项目。如果该值为负数，则从列表末尾开始计数。

value-n 是可供选择的数值。

### 示例：

| 函数 | 返回值 |
|---|---|
| CHOOSEN(1,x,y,z) | 4 |
| CHOOSEN(2,x,y,z) | 7 |
| CHOOSEN(4, Name1, Name2, Name3) | 缺失值 (_error_ = 1) |
| CHOOSEN(-1, x, y, z) | -9 |

## 程序 1.55：使用 CHOOSEN 为每个 n 名候选人随机选择一位评审员（按编号）

```
***Primary function: CHOOSEN;
***Other functions: CEIL, RANUNI;
data reviewer;
   do Candidate = 1 to 10;
      Number= choosen(ceil(ranuni(0)*3), 850, 620, 103);
      output;
   end;
run;

title "Listing of data set REVIEWER";
proc print data=reviewer noobs;
run;
```

### 说明

此程序与前一个程序几乎相同，区别在于您希望随机选择三个数字中的一个，而不是随机选择的名称。由于您希望返回数值，因此需要使用 CHOOSEN（N 代表 numeric）函数。

以下是列表：

数据集 REVIEWER 的列表

| 候选人 | 编号 N |
|---|---|
| 1 | 850 |
| 2 | 620 |
| 3 | 103 |
| 4 | 103 |
| 5 | 850 |
| 6 | 850 |
| 7 | 620 |
| 8 | 103 |
| 9 | 103 |
| 10 | 850 |

## 函数：MISSING

**用途：** 确定参数是否为缺失值（字符或数值）。这是一个很实用的函数，因为您不需要知道正在测试的变量是字符型还是数值型。如果值为缺失值，则函数返回 1（真），否则返回 0（假）。

### 语法：`MISSING(variable)`

`variable` 是字符或数值变量或表达式。

### 示例：

在此示例中，NUM1 = 5，NUM2 = .，CHAR1 = "ABC"，CHAR2 = " "。

| 函数 | 返回值 |
|---|---|
| MISSING(NUM1) | 0 |
| MISSING(NUM2) | 1 |
| MISSING(CHAR1) | 0 |
| MISSING(CHAR2) | 1 |

## 程序 1.56：确定数据集中所有变量是否存在缺失值

```
**Primary function: MISSING
**Other function: DIM;
**First, create a data set for testing;
data test_miss;
    input @1 (X Y Z) (1.)
          @4 (A B C D) ($1.);
datalines;
123ABCD
.7  FF
987RONC
;
title "Count of Missing Values";
data find_miss;
    set test_miss end=Last;
    array nums[*] _numeric_;
    array chars[*] _character_;
    do i = 1 to dim(nums);
        if missing(nums[i]) then NN + 1;
    end;
    do i = 1 to dim(chars);
        if missing(chars[i]) then NC + 1;
    end;
    file print;
    if Last then put NN "numeric and " NC "character values missing";
run;
```

### 说明

请注意，MISSING 函数可以接受数值或字符参数。在此程序中，由于您需要为字符变量和数值变量分别建立数组，因此同样可以使用标准句点和空格来表示缺失值。由于 SET 语句中的 END= 选项，程序在处理数据集 TEST_MISS 的最后一个观测值时输出计数。以下是此程序的输出：

| 缺失值计数 |
|---|
| 2 个数值和 1 个字符值缺失 |

MISSING 函数的另一个特性是，对于所有数值缺失值（即额外的 27 个数值缺失值 A、B、... Z 和 _），它都返回“真”值。由于某些程序员可能不熟悉这些替代缺失值，我包含了另一个示例，该示例使用 .A 和 .B 值来跟踪调查中两种不同类型的缺失值（不适用；未回答）。以下是该程序：

## 程序 1.57：使用 .A、.B 等数值演示 MISSING 函数

```
***Primary function: MISSING;
*Create a data set with alternate missing values:
Code of 888 means "Not applicable
Code of 999 means "Did not answer";
proc format;
invalue readit 888 = .A
        999 = .B
        other = _same_;
value miss
 .A = "Not applicable"
 .B = "Did not answer";
run;
data alternate_missing;
   input Value : readit. @@;
   format Value miss.;
   *Count total number of missing values;
   if missing(Value) then Miss_count + 1;
datalines;
100 200 . 888 300 999 999 600
;
title "Listing of data set ALTERNATE_MISSING";
proc print data=alternate_missing noobs;
run;
```

### 说明

如您从用户定义的输入格式中所见，代码 888 用于表示问题为“不适用”，而代码 999 用于表示受访者“未回答”。在 DATA 步骤中，MISSING 函数会增加缺失值的计数，即使这些值等于 .A 或 .B。以下是此程序的输出：

数据集 ALTERNATE_MISSING 的列表

| 值 | 缺失值计数 |
|---|---|
| 100 | 0 |
| 200 | 0 |
| . | 1 |
| 不适用 | 2 |
| 300 | 2 |
| 未回答 | 3 |
| 未回答 | 4 |
| 600 | 4 |

## 函数：COALESCEC

用途：从字符值列表中选择第一个非缺失字符值。

如果未事先定义，返回变量的长度将为 200。

### 语法：COALESCEC (<of> Char-1 <, Char-n>)

Char-1 和 Char-n 是字符值列表。该函数返回列表中的第一个非缺失值。如果所有值均为缺失值（长度为零或全由空格组成），则函数返回缺失值。如果使用 VAR1-VARN 形式的列表，则必须在列表前加上单词 "of"。

### 示例

在此示例中，Name1= " "，Name2="Hugo"，Name3="Elvis"。

| 函数 | 返回值 |
|---|---|
| COALESCEC(Name1,Name2,Name3) | "Hugo" |
| COALESCEC(" ","B","C") | "B" |
| COALESCEC(" "," "," "," ") | 缺失值 |
| COALESCEC(of Name1-Name3) | "Hugo" |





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





```
ABCDEFG
x
1234567890
;
title "Listing of Data Set BACKWARDS";
proc print data=backwards noobs;
run;
```

### 说明

重要的是要意识到，如果不指定结果的长度，其长度将与 REVERSE 函数的参数相同。另外，如果原始字符串中有尾随空格，则反转后的字符串中会有前导空格。请特别查看以下列表中的最后两个观测值，以了解这种情况。

| 字符串 | Gnirts |
|---|---|
| Ron Cody | ydoc noR |
| XYZ | ZYX |
| ABCDEFG | GFEDCBA |
| x | x |
| 1234567890 | 0987654321 |

## 函数：NLITERAL

### 用途：

如果字符串不是有效的 V7 变量名，则将其转换为名称常量。

当系统选项 VALIDVARNAME 设置为 V7 时，有效的 SAS 变量名遵循以下规则：

- 必须以字母或下划线开头。
- 其余字符为字母、数字或下划线。
- 长度不得超过 32 个字符。
- 不允许使用保留名称，例如 _N_、_numeric_、_character_、_all_ 和 _error_。

如果系统选项 VALIDVARNAME 设置为 ANY，则名称常量可用作变量名。名称常量放在单引号或双引号中，后跟大写或小写的 N。它们可以包含空格和特殊字符，但长度不得超过 32 个字符。

### 语法：

```
NLITERAL(character-value)
```

character-value 是任何 SAS 字符值。

如果 character-value 包含 & 或 % 符号，NLITERAL 函数将把其放在单引号中。另外，如果 character-value 中的双引号多于单引号，则也会将其放在单引号中。如果不满足上述任一条件，则结果将放在双引号中。

### 示例

在此示例中，STRING1 = "Valid123" 且 STRING2 = 'Black&White'。

| 函数 | 返回值 |
|---|---|
| NLITERAL(STRING1) | Valid123 |
| NLITERAL(STRING2) | 'Black&White'N |
| NLITERAL("The % Sign") | 'The % Sign'N |

### 程序 1.63：演示 NLITERAL 函数

```
**Primary function: NLITERAL;
data literal;
   input @1 Varname $32. Value;
      SASName = nliteral(Varname);
datalines;
Valid123        100
In valid        200
Black&White     300
'Single Quotes' 400
"Double Quotes" 500
Contains%       600
;
```

```
title "Listing of data set LITERAL";
proc print data=literal noobs;
run;
```

### 说明

请注意，有效的 V7 变量名保持不变。其他变量名均转换为名称常量，结果放在单引号或双引号中的决定基于之前说明的规则。以下是列表：

| 变量名 | 值 | SAS 名称 |
|---|---|---|
| Valid123 | 100 | Valid123 |
| In valid | 200 | 'In valid'N |
| Black&White | 300 | 'Black&White'N |
| 'Single Quotes' | 400 | "'Single Quotes'"N |
| Double Quotes | 500 | "Double Quotes"N |
| Contains% | 600 | 'Contains%'N |

## 函数：NVALID

### 用途：

确定字符值是否符合 V7 或 ANY 命名约定。它返回 true 或 false 值。

### 语法：

NVALID (*字符值* <,*有效变量名*>)

*字符值* 是任何 SAS 字符值。

*有效变量名* 是一个可选参数，可以是 'ANY'、'V7' 或 'NLITERAL'。如果将其设置为 'ANY' 且 *字符值* 包含 32 个或更少字符（包括空格），则它将返回 'true' 值。如果将其设置为 'V7'，则仅接受符合 V7 约定的名称作为有效名称（请参见以下段落）。如果将其设置为 'NLITERAL'，则仅接受 V7 名称或名称常量作为有效名称。

如果不包含 *有效变量名* 选项，则函数的执行将取决于系统选项 VALIDVARNAME 的值（V7、ANY 或 UPPER）。

当系统选项 VALIDVARNAME 设置为 V7 时，有效的 SAS 变量名遵循以下规则：

- 必须以字母或下划线开头。
- 其余字符为字母、数字或下划线。
- 长度不得超过 32 个字符。
- 不允许使用保留名称，例如 _N_、_numeric_、_character_、_all_ 和 _error_。

### 示例

在此示例中，STRING1 = "Valid123" 且 STRING2 = "Black&White"。系统选项 VALIDVARNAME 设置为 V7。

| 函数 | 返回值 |
|---|---|
| NVALID(STRING1) | True |
| NVALID(STRING2) | False |
| NVALID("The % Sign") | False |

### 程序 1.64：演示 NVALID 函数

```
***Primary function: NVALID;
options validvarname=v7;
data valid_names;
   input @1 Vname $32.;
   if nvalid(Vname) then Result_def = 'OK' ;
   else Result_def = 'Not OK';
   if nvalid(Vname, 'V7') then Result_V7 = 'OK' ;
   else Result_V7 = 'Not OK';
   if nvalid(Vname,'ANY') then Result_ANY = 'OK' ;
   else Result_ANY = 'Not OK';
   if nvalid(Vname, 'NLITERAL') then Result_nlit = 'OK' ;
   else Result_nlit = 'Not OK';
datalines;
Valid123
Contains blank
Black&White
;
title "Listing of data set VALID_NAMES";
title2 "Validvarnames set equal to V7";
proc print data=valid_names noobs;
run;
```

```
options validvarname=ANY;
data valid_names;
input @1 Vname $32.;
if nvalid(Vname) then Result_def = 'OK ';
else Result_def = 'Not OK';
if nvalid(Vname,'V7') then Result_V7 = 'OK ';
else Result_V7 = 'Not OK';
if nvalid(Vname,'ANY') then Result_ANY = 'OK ';
else Result_ANY = 'Not OK';
if nvalid(Vname,'NLITERAL') then Result_nlit = 'OK ';
else Result_nlit = 'Not OK';
datalines;
Valid123
Contains blank
Black&White
;
title1 "Listing of data set VALID_NAMES";
title2 "Validvarnames set equal to ANY";
proc print data=valid_names noobs;
run;
```

### 说明

该程序首先在系统选项 VALIDVARNAME 设置为 V7 时运行，第二次则将此选项设置为 ANY。以下是列表：

数据集 VALID_NAMES 的列表
Validvarnames 设置为 V7

| 变量名 | Result_def | Result_V7 | Result_ANY | Result_nlit |
|---|---|---|---|---|
| Valid123 | OK | OK | OK | OK |
| Contains blank | Not OK | Not OK | OK | OK |
| Black&White | Not OK | Not OK | OK | OK |

数据集 VALID_NAMES 的列表
Validvarnames 设置为 ANY

| 变量名 | Result_def | Result_V7 | Result_ANY | Result_nlit |
|---|---|---|---|---|
| Valid123 | OK | OK | OK | OK |
| Contains blank | OK | Not OK | OK | OK |
| Black&White | OK | Not OK | OK | OK |

下一个程序展示了如何使用 NVALID 函数来测试从 Microsoft Excel 电子表格导入的 SAS 数据集中的变量名。在此示例中，系统选项 VALIDVARNAME 首先设置为 ANY。如果它被设置为 V7，则导入向导将把所有变量名转换为有效的 V7 名称（通过将所有无效字符替换为下划线）。以下是该程序：

### 程序 1.65：使用 NVALID 函数统计数据集中有效 V7 和无效 V7 变量名的数量

```
**Primary function: NVALID;
*Note:The system option VALIDVARNAME was set to ANY before
the Import Wizard imported the data;
options validvarname=any;
title "Listing of imported spreadsheet";
title2 "With VALIDVARNAME set to ANY";
proc print data=import_xls;
run;
proc contents data=import_xls out=cont_out noprint;
run;
title "Listing of data set CONT_OUT (Name only)";
proc print data=cont_out(keep=Name);
run;
title "Report on Variable Names";
data _null_;
file print;
set cont_out(keep=Name) end=last;
if nvalid(Name,'v7') then Name_V7 + 1;
else Name_any + 1;
if last then put //
"There are " Name_V7 "variables with V7 names" /
"There are " Name_any "variables with non-V7 names";
run;
```

我们将首先显示数据集 IMPORT_XLS 的列表以及 PROC CONTENTS 生成的输出数据集（仅包含变量 Name）。

已导入电子表格的列表
VALIDVARNAME 设置为 ANY

| 观测值 | Valid123 | Black&White | Blank Blank | Ron's Var | N_123 |
|---|---|---|---|---|---|
| 1 | 100 | 200 | 300 | 400 | 500 |
| 2 | 101 | 102 | 103 | 104 | 105 |

数据集 CONT_OUT 的列表（仅名称）

| 观测值 | NAME |
|---|---|
| 1 | Black&White |
| 2 | Blank Blank |
| 3 | N_123 |
| 4 | Ron's Var |
| 5 | Valid123 |

最后，以下是由 DATA _Null_ 程序生成的报告：

```
Report on Variable Names

There are 2 variables with V7 names
There are 3 variables with non-V7 names
```





## Chapter 2
### Perl Regular Expressions

- 简介 143
- Perl 正则表达式简要教程 144
- 定义正则表达式的函数 150
- PRXPARSE 150
- 查找文本模式的函数 152
- PRXMATCH 152
- CALL PRXSUBSTR 156
- CALL PRXPOSN 160
- CALL PRXNEXT 164
- PRXPAREN 166
- 用一个字符串替换另一个字符串的函数 168
- CALL PRXCHANGE 168
- 释放正则表达式所用内存的函数 171
- CALL PRXFREE 171

## Introduction

Perl 正则表达式在 SAS®9 中添加。SAS 正则表达式（与 Perl 正则表达式类似，但使用不同的语法来指示文本模式）实际上自 SAS 6.12 起就已存在，但许多 SAS 用户对 SAS 或 Perl 正则表达式都不熟悉。SAS 正则表达式（RX 函数）和 Perl 正则表达式（PRX 函数）都能让你在文本字符串中查找模式。例如，你可以编写一个正则表达式来查找三个数字、一个连字符、两个数字、一个连字符，后跟四个数字（社会安全号码的一般形式）。SAS 和 Perl 正则表达式的语法都允许你搜索字符类（数字、字母、非数字等）以及特定字符值。

既然 SAS 已经拥有如此强大的字符串函数集，你可能会问为什么还需要正则表达式。许多字符串处理任务可以使用传统字符函数或正则表达式来完成。但是，正则表达式有时可以为复杂的字符串操作任务提供更紧凑的解决方案。正则表达式对于读取高度非结构化的数据流特别有用。例如，你可能有一个大文本文件，想要提取所有电子邮件地址。另一个示例是从地址文件中提取邮政编码。一旦找到模式，你可以获取模式的位置、提取子字符串或替换字符串。

本书第一版介绍了 Perl 和 SAS 正则表达式，但出于多种原因，较旧的 SAS 正则表达式函数（全部以 RX 开头）未包含在第二版中。首先，更多人可能已经熟悉 Perl 正则表达式。其次，据说 SAS 中 Perl 正则表达式的实现更高效。最后，与较旧的 SAS 正则表达式相比，Perl 正则表达式函数集更为广泛。这两组函数的语法和用法不同，同时使用两者会令人困惑。如果你是正则表达式的新手，我建议你专门使用 Perl 正则表达式。

我没有试图在这本书中提供 Perl 正则表达式的完整描述。希望这能是一个良好的开端，但要成为专家，你需要获取一本关于 Perl 或其他正则表达式文档的书。

## A Brief Tutorial on Perl Regular Expressions

我听人说过 Perl 正则表达式是“只写”的。这意味着，经过一些练习，你可以变得相当擅长编写正则表达式，但阅读它们，即使是你自己写的，也相当困难。我强烈建议你对编写的任何正则表达式添加注释，以便将来能够更改或纠正你的程序。

PRXPARSE 函数用于创建正则表达式。由于此表达式已编译，它通常放置在 DATA 步骤中，紧跟在类似 IF _N_ = 1 then .... 的语句之后。由于该语句只执行一次，你还需要保留 PRXPARSE 函数返回的值。如果 PRXPARSE 函数的第一个参数是常量，SAS 不会在 DATA 步骤的每次迭代中重新编译正则表达式。但是，使用 PRXPARSE 函数时，使用带 _N_ 的 RETAIN 语句仍被视为良好的编程实践。那么，让我们来看看最简单的正则表达式类型，即精确文本匹配。

注意：本教程之后，本章相应部分将详细介绍这些函数中的每一个。

## Program 2.1: Using a Perl regular expression to locate lines with an exact text match

```
title "Perl Regular Expression Tutorial - Program 1";
data _null_;

if _n_ = 1 then Pattern_num = prxparse("/cat/");
*exact match for the letters 'cat' anywhere in the string;
retain Pattern_num;

input String $30.;
Position = prxmatch(Pattern_num,String);
file print;
put Pattern_num= String= Position=;
datalines;
there is a cat in this line.
does not match dog
cat in the beginning
at the end, a cat
cat
;
```

## Explanation

你将 Perl 正则表达式作为 PRXPARSE 函数的参数编写。在此示例中，正则表达式是一个常量，因此你需要将其放在单引号或双引号中。或者，你可以将正则表达式分配给字符变量，并使用该字符变量作为 PRXPARSE 函数的参数。

PRXPARSE 函数的参数是标准 Perl 正则表达式。在此示例中，你使用正斜杠 (/) 作为正则表达式的分隔符。你可以选择其他字符作为分隔符，只要表达式以相同的分隔符开始和结束即可。正斜杠最常用作正则表达式的分隔符。

每次编译正则表达式时，SAS 都会为生成的表达式分配顺序编号。使用 PRXPARSE 函数返回的模式标识符，在使用其他“PRX”函数（如 PRXMATCH、PRXCHANGE、PRXNEXT、PRXSUBSTR、PRXPAREN 或 PRXPOSN）执行搜索时，需要用来标识模式。因此，此程序中 PATTERN_NUM 的值为 1。如果你在同一 DATA 步骤中执行另一个 PRXPARSE 函数，该函数将返回 2。

在此简单示例中，PRXMATCH 函数用于返回每个字符串中单词 "cat" 的位置。PRXMATCH 函数的两个参数是来自 PRXPARSE 函数的模式标识符和要搜索的字符串。你可以将 PRXMATCH 函数视为类似于 FIND 函数；而不是查找精确匹配，你还可以搜索文本模式。PRXMATCH 函数返回 String 中找到 "cat" 的第一个位置。如果没有匹配项，PRXMATCH 函数返回 0。让我们看看以下输出。

```
Perl Regular Expression Tutorial - Program 1
Pattern_num=1 String=there is a cat in this line. Position=12
Pattern_num=1 String=does not match dog Position=0
Pattern_num=1 String=cat in the beginning Position=1
Pattern_num=1 String=cat at the end, a cat Position=15
Pattern_num=1 String=cat Position=1
```

请注意，每个观测值中 PATTERN_NUM 的值均为 1，POSITION 的值是每个字符串中 "cat" 中字母 "c" 的位置。（如果你在此 DATA 步骤中第二次调用 PRXPARSE，返回的值将是 2。）在输出的第二行中，POSITION 的值为 0，因为该字符串中不存在单词 "cat"。

小心。空格也算。例如，如果你将 PRXPARSE 行更改为：

```
if _n_ = 1 then Pattern_num = prxparse("/ cat /");
```

那么输出将是：

```
Perl Regular Expression Tutorial - Program 1
Pattern_num=1 String=there is a cat in this line. Position=11
Pattern_num=1 String=does not match dog Position=0
Pattern_num=1 String=cat in the beginning Position=0
Pattern_num=1 String=cat at the end, a cat Position=14
Pattern_num=1 String=cat Position=0
```

请注意，第 3 行和第 5 行中的字符串不再匹配，因为正则表达式在单词 "cat" 前后都有空格。（第四个观测值中存在匹配的原因是 STRING 的长度为 30，且单词 "cat" 后面有尾随空格。）

Perl 正则表达式使用特殊字符（称为元字符）来表示字符类（以威尔·罗杰斯命名：“我从未遇见过我不喜欢的字符。”）在介绍 Perl 正则表达式元字符表之前，介绍几个更有用的元字符是有益的。表达式 \d 指任何数字（0–9），\D 指任何非数字，\w 指任何单词字符（A–Z、a–z、0–9 和 _）。三个重复字符 *、+ 和 ? 特别有用，因为它们为正则表达式添加了计数。例如，* 匹配前面的子表达式零次或多次；+ 匹配前面的子表达式一次或多次，而 ? 匹配前面的表达式零次或一次。因此，以下是使用这些字符的几个示例：

PRXPARSE("/\d\d\d/") 匹配任意连续三个数字。
PRXPARSE("/\d+/") 匹配一个或多个数字。
PRXPARSE("/\w\w\w*/") 匹配任意两个或更多字符的单词，后跟一个空格。
PRXPARSE("/\w\w? +/") 匹配一个或两个单词字符（如 x、xy 或 _X），后跟一个或多个空格。
PRXPARSE("/(\w\w) +(\d)+/") 匹配两个单词字符，后跟一个或多个空格，后跟一个单个数字，后跟一个或多个空格。请注意，两个单词字符的表达式 (\w\w) 放在括号中。以这种方式使用括号创建了所谓的捕获缓冲区。第二组括号（围绕 \d）创建第二个捕获缓冲区。Perl 正则表达式函数中的几个可以利用这些捕获缓冲区来提取和/或替换字符串的特定部分。例如，可以使用 PRXPOSN 函数获取两个单词字符或单个数字的起始位置。

由于反斜杠、正斜杠、括号和其他几个字符在正则表达式中具有特殊含义，你可能会想，如何搜索包含 \、( 或 ) 等字符的字符串？你可以通过在这些特殊字符前加上 \ 字符（在 Perl 术语中称为转义字符）来实现这一点。因此，要匹配字符串中的 \，你可以这样编写两个反斜杠：\\。要匹配左括号，你使用 \( 。

下表描述了正则表达式中使用的几个通配符和元字符：



| Metacharacter | Description | Examples |
|---|---|---|
| . (period) | 匹配恰好一个字符 | r.n 匹配 "ron", "run", 和 "ran" |
| \d | 匹配 0 到 9 的数字 | \d\d\d 匹配任意三位数字 |
| \D | 匹配非数字 | \D\D 匹配 "xx", "ab" 和 "%%" |
| ^ | 匹配字符串的开头 | ^cat 匹配 "cat" 和 "cats"，但不匹配 "the cat" |
| $ | 匹配字符串的结尾 | cat$ 匹配 "the cat"，但不匹配 "cat in the hat" |
| [xyz] | 匹配方括号中的任意一个字符 | ca[tr] 匹配 "cat" 和 "car" |
| [a-e] | 匹配 a 到 e 范围内的任意一个字母 | [a-e]D+ 匹配 "adam", "edam", 和 "car" |
| [a-eA-E] | 匹配 a 到 e 或 A 到 E 的字母 | [a-eA-E]+w 匹配 "Adam", "edam", 和 "B13" |
| [^abcxyz] | 匹配除 abcxyz 以外的任意字符 | [^8]\d\d 匹配 "123" 和 "999"，但不匹配 "800" |
| x\|y | 匹配 x 或 y | c(a\|o)t 匹配 "cat" 和 "cot" |
| \s | 匹配空白字符，包括空格或制表符 | \d+\s+\d+ 匹配一个或多个数字，后跟一个或多个空格，后跟一个或多个数字，例如 "123•••4"。注：•=空格 |
| \w | 匹配任意单词字符（大写和小写字母、数字和下划线） | \w\w\w 匹配任意三个单词字符 |
| \( | 匹配字符 ( | \(\d\d\d\) 匹配括号中的三个数字，例如 "(123)" |
| \) | 匹配字符 ) | |
| \\ | 匹配字符 \ | a\\b 匹配 a\\b |
| \. | 匹配字符 . | Mr\. 匹配 Mr. |

这不是 Perl 元字符的完整列表，但足以让你入门。SAS 产品文档（http://support.sas.com/documentation）或任何 Perl 编程图书都将为你提供更多详细信息。本章中每个“PRX”函数的示例也将帮助你理解如何编写这些表达式。

注：本书中参数的措辞可能与 SAS 产品文档中的措辞不同。

正则表达式语法包括重复运算符。这些运算功能极其强大，因为它们使你能够指定一个表达式重复给定次数。例如，\d 表示任意数字。如果在该表达式后跟一个星号（*），则表示零个或多个数字的规范。同样，\d+ 表示一个或多个数字的规范。下表描述了这些重复运算符：

| Repetition Operators | Description | Examples |
| :--- | :--- | :--- |
| * | 匹配前一个子表达式零次或多次 | cat* 匹配 "cat", "cats", "catanddog"；c(at)* 匹配 "c", "cat", 和 "catat" |
| + | 匹配前一个子表达式一次或多次 | \d+ 匹配一个或多个数字 |
| ? | 匹配前一个子表达式零次或一次 | hello? 匹配 "hell" 和 "hello" |
| {n} | 匹配前一个子表达式 n 次 | \d{4} 匹配四个数字 |
| {n,m} | 匹配前一个子表达式 n 次或更多次，但不超过 m 次 | \w{3,5} 匹配 "abc", "abcd" 和 "abcde" |

## 定义正则表达式的函数

**函数：** PRXPARSE

**用途：** 此函数返回一个模式标识符，该标识符稍后由其他 Perl 正则表达式函数或 CALL 例程使用。标识符编号从 1 开始，每次调用此函数时，标识符编号加 1。

**语法：** PRXPARSE (*Perl-regular-expression*)

*Perl-regular-expression* 是 Perl 正则表达式。有关示例，请参见本章中的简要教程和示例程序。如果 *Perl-regular-expression* 是常量，则 Perl 正则表达式仅编译一次。后续对 PRXPARSE 的调用不会导致重新编译，而是返回已编译正则表达式的正则表达式 ID。你可以选择仅执行一次 PRXPARSE 函数，方法是使用代码 `if _n_ = 1 then . . .`，在这种情况下，你需要 RETAIN 返回的值。（参见以下示例。）

正斜杠 (/) 是默认分隔符。但是，你可以使用任何非字母数字字符代替 /。匹配的括号也可用作分隔符。请参阅以下最后几个示例，了解如何使用其他分隔符。

如果要使搜索不区分大小写，可以在最后一个分隔符后跟字母 i。例如，PRXPARSE ("/cat/i") 将匹配 Cat、CAT 或 cat（参见第四个示例）。

### Examples

| Function | Matches | Does Not Match |
|---|---|---|
| PRXPARSE("/cat/") | "The cat is black" | "cots" |
| PRXPARSE("/cat/") | "cat on the roof" | "The cat" |
| PRXPARSE("/cat$/") | "There is a cat" | "cat in the house" |
| PRXPARSE("/cat/i") | "The Cat" | "no dogs allowed" |
| PRXPARSE("/r[aeiou]t/") | "rat", "rot", "rut" | "rt", "rxt", and "riot" |
| PRXPARSE("/\d\d\d /") | "345 " and "999 " (three digits followed by a space) | "1234" and "99" |
| PRXPARSE("/\d\d\d?/") | "123" and "12" (any two or three digits) | "1", "1AB", "1 9" |
| PRXPARSE("/\d\d\d+/") | "123" and "12345" (three or more digits) | "12X" |
| PRXPARSE("/\d\d\d*/") | "123", "12", "12345" (two or more digits) | "1" and "xyz" |
| PRXPARSE("/[\d\|x]\d/") | "56" and "x9" | "9x" and "xx" |
| PRXPARSE("/[^a-e]/") | "FX", "9 ", "AA" | "aa", "99", "b8", "d9" |
| PRXPARSE("/\/\/ /") | "//sysin dd *" | "the // is here" |
| PRXPARSE("/\/\/ (\|[\|]*)/") | a "//" or "/*" in cols 1 and 2 | "123 /*" |
| PRXPARSE("%/#/") | "//" | "/*" |
| PRXPARSE("/\/\/ /") | "//" (equivalent to previous expression) | "/*" |
| PRXPARSE("[\d\d]") | any two digits | "ab" |
| PRXPARSE("<cat>") | "the cat is black" | "cots" |

## 查找文本模式的函数

### 函数：PRXMATCH

用途：定位字符串中找到正则表达式匹配的位置。PRXMATCH 返回找到模式的起始位置。如果未找到该模式，则该函数返回 0。（此函数类似于 FIND 函数，但它匹配的不是字符串，而是由正则表达式描述的模式。）

语法：PRXMATCH(pattern-id 或 regular-expression, string)

pattern-id 是 PRXPARSE 函数返回的值。

regular-expression 是放在引号中的 Perl 正则表达式（SAS 9.1 及更高版本）。注：如果使用 pattern-id，则必须先使用 PRXPARSE 函数。如果将正则表达式（带引号）直接放在 PRXMATCH 函数中，则不使用 PRXPARSE 函数。

string 是字符变量或字符串字面量。

### Examples

| Regular Expression | String | Returns | Does Not Match (Returns 0) |
| :--- | :--- | :--- | :--- |
| /cat/ | "The cat is black" | 5 | "cots" |
| /^cat/ | "cat on the roof" | 1 | "The cat" |
| /cat$/ | "There is a cat" | 12 | "cat in the house" |
| /cat/i | "The Cat" | 5 | "no dogs allowed" |
| /r[aeiou]t/ | "rat", "rot", "rut" | 1 | "rt", "rxt", "root" |
| /\d\d\d/ | "345" and "999" | 1 | "1234" and "99" |
| /\d\d\d?/ | "123" and "12" | 1 | "1", "1AB", "1 9" |
| /\d\d\d+/ | "123" and "12345" | 1 | "12" |
| /\d\d\d*/ | "123", "12", "12345" | 1 | "1" and "xyz" |
| /r.n/ | "ron", "ronny", ".9n", "r n" | 1 | "rn" |

| Regular Expression | String | Returns | Does Not Match (Returns 0) |
|---|---|---|---|
| /[1-5]\d[6-9]/ | "299", "106", "337" | 1 | "666", "919", "111" |
| /(\d\|x)\d/ | "56" and "x9" | 1 | "9x" and "xx" |
| /[^a-e]\D/ | "fX", "9 ", "AA" | 1 | "aa", "99", "b8" |
| /^\/\/ / | "//sysin dd *" | 1 | "the // is here" |
| /^\/\\(/\|\*)/ | a "//" or "/*" in cols 1 and 2 | 1 | "123 /*" |

不使用 PRXPARSE 的 PRXMATCH 示例：

STRING = "The cat in the hat"。

| Function | Returns |
|---|---|
| PRXMATCH("/cat/",STRING) | 4 |
| PRXMATCH("/\d\d\d/","AB123") | 3 |

### 程序 2.2：使用正则表达式在字符串中查找电话号码

```
data phone;
   input String $char40.;
   if _n_ = 1 then Pattern = prxparse("/( \d\d\d)\d?\d\d-\d\d\d\d(\d{4})/");
   retain Pattern;
   if prxmatch(Pattern,String) then output;
   ****Regular expression will match any phone number in the form:
   (nnn)nnn-nnnn or (nnn) nnn-nnnn;
   /*
   (\d matches a left parenthesis
   \d\d\d matches any three digits
   [blank]? matches zero or one blank
   \d\d\d matches any three digits
   - matches a dash
   \d{4} matches any four digits
   */
   datalines;
   One line (123)333-4444
   Two here:(800)234-2222 and (908) 444-2344
   None here
   ;
   title "Listing of Data Set Phone";
   proc print data=phone noobs;
   run;
```





## 解释

要搜索左括号，请使用 \ (。三个 \d 指定任意三位数字。右括号写作 \)。空格后跟 ? 表示零个或一个空格。随后是任意三位数字和一个连字符。连字符后是任意四位数字。记法 \d{4} 是编写 \d\d\d\d 的简写方式。花括号中的数字表示重复前一个子表达式的次数。由于您只执行一次 PRXPARSE 函数，请记住使用 RETAIN 语句来保留函数返回的值。

由于 PRXMATCH 函数返回匹配的第一个位置，任何包含一个或多个有效电话号码的行都将返回大于零的值。接下来显示 PROC PRINT 的输出：

| 字符串 | 模式 |
|---|---|
| 一个号码 (123)333-4444 | 1 |
| 这里有两个：(800)234-2222 和 (908) 444-234 | 1 |

## 程序 2.3：修改程序 2.2 以搜索免费电话号码

```
***Primary functions: PRXPARSE, PRXMATCH;
data toll_free;
  if _n_ = 1 then
    re = prxparse("/(\(8(00|77|87)\)) ?\d\d\d-\d{4}\b/");
    ****regular expression looks for phone numbers of the form:
    (nnn)nnn-nnnn or (nnn) nnn-nnnn. In addition the first
digit of the area code must be an 8 and the next two
digits must be either a 00, 77, or 87.;
  retain re;
  input String $char80.;
  Position = prxmatch(re,String);
  if Position then output;
datalines;
One number on this line (877)234-8765
No numbers here
No toll free, one not:(908)782-6354 and (800)876-3333 xxx
Two toll free:(800)282-3454 and (887) 858-1234
No toll free here (609)848-5999 and (908) 345-2222
;
title "Listing of Data Set TOLL_FREE";
proc print data=toll_free noobs;
run;
```

## 解释

与前一个程序相比，此程序添加了几项内容。首先，正则表达式现在搜索以 (800)、(877) 或 (887) 开头的号码。这是通过在第一个位置放置 "8"，然后使用 OR 运算符（|）来选择 00、77 或 87 作为接下来两位数字来实现的。此表达式与前一程序中使用的表达式之间的另一个区别是，数字后面跟着一个单词边界（空格或行尾：\b）。希望您现在开始看到正则表达式的强大功能。以下是数据集 TOLL_FREE 的列表：

| 观测值 | 字符串 | 位置 |
|---|---|---|
| 1 | 此行上有一个号码 (877)234-8765 | 25 |
| 1 | 一个免费电话，一个不是：(908)782-6354 和 (800)876-3333 xxx | 42 |
| 1 | 两个免费电话：(800)282-3454 和 (887) 858-1234 | 15 |

## 程序 2.4：不使用 PRXPARSE 使用 PRXMATCH（在函数中直接输入正则表达式）

```
**Primary program: PRXMATCH;
data match_it;
   input @1 String $20.;
   Position = prxmatch("/\d\d\d/","String");
   datalines;
LINE 345 IS HERE
NONE HERE
ABC1234567
;
title "Listing of Data Set MATCH_IT";
proc print data=match_it noobs;
run;
```

## 解释

在此程序中，用于搜索三位数字的正则表达式直接放置在 PRXMATCH 函数中，而不是 PRXPARSE 的返回代码。（请注意，许多其他 PRX 函数和 CALL 例程不允许将正则表达式作为参数。）输出如下：

| 字符串 | 位置 |
|---|---|
| LINE 345 IS HERE | 6 |
| NONE HERE | 0 |
| ABC1234567 | 4 |

此输出的最后一行很好地说明了 Jason Secosky（正则表达式 SAS 专家）所称的“假阳性”。您正在查找三位数字，但未指定三位数字后面的内容。因此，即使字符串 "123" 后面还有更多数字，该模式仍然匹配。如果您不希望此字符串被正则表达式选中，可以在正则表达式末尾添加一个单词边界（/\d\d\d\b/）。单词边界是空格或行的开头或结尾。如果您这样做，最后一条观测值中 POSITION 的值将为 0。

## 函数：CALL PRXSUBSTR

**用途：** 与 PRXPARSE 函数配合使用，用于定位字符串中模式的起始位置和长度。PRXSUBSTR CALL 例程与 PRXMATCH 函数的用途大致相同，此外还返回匹配的长度和起始位置。

**语法：** CALL PRXSUBSTR(pattern-id, string, start <,length>)

- pattern-id 是 PRXPARSE 函数的返回代码。
- string 是要搜索的字符串。
- start 是分配模式起始位置的变量名。
- length 是（如果指定）分配子字符串长度的变量名。如果未找到子字符串，则 length 的值为零。

**注意：** 在调用 PRXSUBSTR 后，使用 SUBSTRN 函数（而不是 SUBSTR 函数）特别有用，因为将零长度作为 SUBSTRN 函数的参数会导致字符缺失值而不是错误。

## 示例

对于这些示例，RE = PRXPARSE( "/\d+/" )。

| 函数 | 字符串 | 起始位置 | 长度 |
|---|---|---|---|
| CALL PRXSUBSTR(RE, STRING, START, LENGTH) | "ABC 1234 XYZ" | 5 | 4 |
| CALL PRXSUBSTR(RE, STRING, START, LENGTH) | "NO NUMBERS HERE" | 0 | 0 |
| CALL PRXSUBSTR(RE, STRING, START, LENGTH) | "123 456 789" | 1 | 3 |

## 程序 2.5：在地址列表中定位所有 5 位或 9 位邮政编码

这是一个展示正则表达式强大功能的有趣问题。您有一个邮寄列表。有些地址有三行，有些有四行，其他地址可能更多或更少。有些地址有邮政编码，有些没有。邮政编码要么是五位数字，要么是九位数字，后跟一个连字符和四位数字（邮政编码 + 4）。遍历文件并提取所有有效的邮政编码。

```
***Primary functions: PRXPARSE and CALL PRXSUBSTR
***Other function: SUBSTRN;

data zipcode;
  if _n_ = 1 then RE = prxparse( "/\d{5}(-\d{4})?/" );
  retain RE;
  /*
    Match a blank followed by 5 digits followed by
    either nothing or a dash and 4 digits

    \d{5}   matches 5 digits
    -       matches a dash
    \d{4}   matches 4 digits
    ?       matches zero or one of the preceding subexpression
  */

  input String $80.;
  length Zip_code $ 10;
  call prxsubstr(RE,String,Start,Length);
  if Start then do;
    Zip_code = substr(String,Start + 1,Length - 1);
    output;
  end;
  keep Zip_code;
datalines;
John Smith
12 Broad Street
Flemington, NJ 08822
Philip Judson
Apt #1, Building 7
777 Route 730
Kerrville, TX 78028
Dr. Roger Alan
44 Commonwealth Ave.
Boston, MA 02116-7364
;
title "Listing of Data Set ZIPCODE";
proc print data=zipcode noobs;
run;
```

## 解释

正则表达式查找一个空格，后跟五位数字，然后是零个或一个连字符和四位数字的出现。PRXSUBSTR CALL 例程检查字符串中是否找到此模式。如果找到（START 大于零），则 SUBSTRN 函数从字符串中提取邮政编码。请注意，此函数中的起始位置是 START + 1，因为模式以空格开头。此外，由于 SUBSTRN 函数仅在 START 大于零时有条件地执行，因此 SUBSTR 函数是等效的。以下是邮政编码列表：

| 邮政编码 |
|---|
| 08822 |
| 78028 |
| 02116-7364 |

## 程序 2.6：从文本字符串中提取电话号码

```
**Primary functions: PRXPARSE, CALL PRXSUBSTR
**Other functions: SUBSTR, COMPRESS;

data extract;
if _n_ = 1 then
   Pattern = prxparse("/(\d\d\d) ?\d\d\d-\d{4}/");
   retain Pattern;
length Number $ 15;
input String $char80.;
call prxsubstr(Pattern,String,Start,Length);
if Start then do;
   Number = substr(String,Start,Length);
   Number = compress(Number, "");
   output;
end;
keep number;
datalines;
THIS LINE DOES NOT HAVE ANY PHONE NUMBERS ON IT
THIS LINE DOES: (123)345-4567 LA DI LA DI LA
ALSO VALID (123) 999-9999
TWO NUMBERS HERE (333)-444-5555 AND (800)123-4567
;
title "Extracted Phone Numbers";
proc print data=extract noobs;
run;
```

## 解释

此程序与程序 2.2 类似。您使用相同的正则表达式来测试是否找到电话号码，使用 PRXMATCH 函数。对 PRXSUBSTR 的调用会为您提供电话号码的起始位置和长度（请记住，长度可能会因区号后可能存在空格而有所不同）。从 PRXSUBSTR 函数获得的值随后用于 SUBSTR 函数，以从文本字符串中提取实际号码。最后，COMPRESS 函数从字符串中删除任何空格。请参见以下列表以了解结果（请注意，如果一行上有多个号码，此程序仅提取该行上的第一个电话号码）。

## 提取的电话号码

| 号码 |
|---|
| (123)345-4567 |
| (123)999-9999 |
| (333)444-5555 |





## 函数：CALL PRXPOSN

**目的：** 返回捕获缓冲区（正则表达式中定义的子表达式）的位置和长度。与 PRXPARSE 以及 PRX 搜索函数之一（例如 PRXMATCH）配合使用。

**语法：** `CALL PRXPOSN(pattern-id, capture-buffer-number, start <,length>)`

pattern-id 是 PRXPARSE 函数的返回值。

capture-buffer-number 是一个数字，指示要评估哪个捕获缓冲区。

start 是变量名，该变量被赋予从第 n 个捕获缓冲区的模式在字符串中找到的第一个位置的值。

length 是（如果指定）变量名，该变量被赋予找到的模式的长度。

在介绍示例和示例程序之前，让我们花点时间讨论一下捕获缓冲区。编写 Perl 正则表达式时，可以使用括号进行模式分组。例如，模式：/(\d+) * ([a-zA-Z]+) / 有两个捕获缓冲区。第一个匹配一个或多个数字；第二个匹配一个或多个大写或小写字母。这两个模式之间由零个或多个空格分隔。

### 示例

对于这些示例，提交了以下 SAS 代码行：

```
PATTERN = PRXPARSE( "/\d+ * ([a-zA-Z]+) /" );
MATCH = PRXMATCH (PATTERN, STRING) ;
```

| 函数 | 字符串 | 起始位置 | 长度 |
|---|---|---|---|
| CALL PRXPOSN(PATTERN,1,START,LENGTH) | "abc123 xyz4567" | 4 | 3 |
| CALL PRXPOSN(PATTERN,2,START,LENGTH) | "abc123 xyz4567" | 8 | 3 |
| CALL PRXPOSN(PATTERN,1,START,LENGTH) | "XXXXYYYYZZZ" | 0 | 0 |

## 程序 2.7：使用 PRXPOSN CALL 例程从电话号码中提取区号和交换机代码

```
***Primary functions: PRXPARSE, PRXMATCH, CALL PRXPOSN
***Other function: SUBSTR;

data pieces;
   if _n_ then RE = prxparse("/^\(?(\d\d\d)\)? ?(\d\d\d)-\d{4}/");
   /*
   \(     matches an open parenthesis
   \d\d\d matches three digits
   \)     matches a closed parenthesis
   Blank? matches zero or more blanks
   \d\d\d matches three digits
   -     matches a dash
   \d{4}  matches four digits
   */
   retain RE;

   input Number $char80.;
   Match = prxmatch(RE,Number);
   if Match then do;
      call prxposn(RE,1,Area_start);
      call prxposn(RE,2,Ex_start,Ex_length);
      Area_code = substr(Number,Area_start,3);
      Exchange = substr(Number,Ex_start,Ex_length);
   end;
   drop RE;
   datalines;
THIS LINE DOES NOT HAVE ANY PHONE NUMBERS ON IT
THIS LINE DOES: (123)345-4567 LA LA DI LA DI LA
ALSO VALID (609) 999-9999
TWO NUMBERS HERE (333)444-5555 AND (800)123-4567
;;
title "Listing of Data Set PIECES";
proc print data=pieces noobs heading=h;
run;
```

### 说明

此程序中的正则表达式与程序 2.2 中的类似。这里我们在标识区号的表达式 \d\d\d 和标识交换机代码的表达式 \d\d\d 周围添加了一组括号。如果匹配成功，PRXMATCH 函数返回起始位置，否则返回 0。第一次调用 PRXPOSN 请求第一个捕获缓冲区起始位置的位置。由于我们知道长度为 3，因此不需要在调用序列中包含长度参数。下一个函数调用请求交换机代码（区号后的前三个数字或区号后的空格）的起始位置和长度（虽然我们不需要长度）。请注意，我们也不需要交换机代码的长度，但它被包含在内以说明如何获取长度。然后 SUBSTR 函数提取子字符串。以下是生成的数据集列表：

数据集 PIECES 的列表

编号

THIS LINE DOES NOT HAVE ANY PHONE NUMBERS ON IT
THIS LINE DOES: (123)345-4567 LA DI LA DI LA
ALSO VALID (609) 999-9999
TWO NUMBERS HERE (333)-444-5555 AND (800)123-4567

| 匹配 | 区号起始位置 | 交换机起始位置 | 交换机长度 | 区号 | 交换机 |
|---|---|---|---|---|---|
| 0 | . | . | . | . | . |
| 17 | 18 | 22 | 3 | 123 | 345 |
| 12 | 13 | 18 | 3 | 609 | 999 |
| 18 | 19 | 23 | 3 | 333 | 444 |

## 程序 2.8：使用正则表达式读取非常非结构化的数据

```
***Primary functions: PRXPARSE, PRXMATCH, CALL PRXPOSN
***Other functions: SUBSTR, INPUT

***This program will read every line of data and, for any line
that contains two or more numbers, will assign the first
number to X and the second number to Y;

data read_num;
***Read the first number and second numbers on line;
if _n_ = 1 then ret = prxparse('/(\d+) +\D+(\d+)/');
/*
\d+ matches one or more digits
blank+ matches one or more blanks
\D+ matches zero or more non-digits
\d+ matches one or more digits
*/
retain ret;

input String $char40.;
Pos = prxmatch(ret,String);
if Pos then do;
    call prxposn(ret,1,Start1,Length1);
    if Start1 then X = input(substr(String,Start1,Length1),9.);
    call prxposn(ret,2,Start2,Length2);
    if Start2 then Y = input(substr(String,Start2,Length2),9.);
    output;
end;
keep String X Y;
datalines;
XXXXXXXXXXXXXXXXXX 9 XXXXXXX       123
This line has a 6 and a 123 in it
456 789
None on this line
Only one here: 77
;
title "Listing of Data Set READ_NUM";
proc print data=read_num noobs;
run;
```

### 说明

此示例展示了如何使用强大的正则表达式来读取非常非结构化的数据。这里的任务是读取每一行数据，定位包含两个或更多数字的行，然后将第一个值赋给 X，第二个值赋给 Y。（有关此问题的更通用解决方案，请参见 PRXNEXT 函数下的程序示例。）INPUT 函数用于执行字符到数值的转换（有关此函数的更多详细信息，请参见第 10 章“特殊函数”）。

READ_NUM 的以下列表显示该程序按预期工作。变量 STRING 被保留在数据集中，以便您可以在列表中查看原始数据和提取的数字。

| 字符串 | X | Y |
| :--- | :--- | :--- |
| XXXXXXXXXXXXXXXXXXXX 9 XXXXXXX | 9 | 123 |
| This line has a 6 and a 123 in it | 6 | 123 |
| 456 789 | 456 | 789 |

## 函数：CALL PRXNEXT

**目的：** 在字符串中定位 PRXPARSE 函数定义的模式的第 n 次出现。每次调用 PRXNEXT 例程时，都会识别模式的下一次出现。

**语法：** `CALL PRXNEXT(pattern-id, start, stop, position, length)`

pattern-id 是 PRXPARSE 函数返回的值。

start 是开始搜索的起始位置。

stop 是搜索中字符串的最后位置。如果 stop 设置为 –1，则使用字符串中最后一个非空白字符的位置。

position 是变量名，该变量被赋予模式第 n 次出现的起始位置或 start 之后的第一次出现的位置。

length 是变量名，该变量被赋予模式的长度。

### 示例

对于这些示例，发出了以下语句：

```
RE = PRXPARSE("/\d+/");
***Look for 1 or more digits;
STRING = "12 345 ab 6 cd";
START = 1;
STOP = LENGTH(STRING);
```

| 函数 | 第 1 次调用返回 | 第 2 次调用返回 | 第 3 次调用返回 |
| :--- | :--- | :--- | :--- |
| CALL PRXNEXT(RE, START, STOP, POS, LENGTH) | START = 3 STOP = 14 POS = 1 LENGTH = 2 | START = 7 STOP = 14 POS = 4 LENGTH = 3 | START = 12 STOP = 14 POS = 11 LENGTH = 1 |

## 程序 2.9：使用 CALL PRXNEXT 在输入字符串的随机位置查找数字

```
**Primary functions: PRXPARSE, CALL PRXNEXT
**Other functions: LENGTHN, INPUT;

data find_num;
   if _n_ = 1 then ret = prxparse("/\d+/");
   * Look for one or more digits in a row;
   retain ret;

   input String $40.;
   Start = 1;
   Stop = lengthn(String);
   call prxnext(ret,Start,Stop,String,Position,Length);
   array x[5];
   do i = 1 to 5 while (Position gt 0);
      x[i] = input( substr(String,Position,Length),9.);
      call prxnext(ret,Start,Stop,String,Position,Length);
   end;
   call x1-x5(String);

datalines;
THIS 45 LINE 98 HAS 3 NUMBERS
NONE HERE
12 34 78 90
;
title "Listing of Data Set FIND_NUM";
proc print data=find_num noobs;
run;
```

### 说明

正则表达式 `/\d+/` 表示在字符串中查找一个或多个数字。START 的初始值设置为 1，STOP 设置为字符串的长度（不计尾随空格）。调用 PRXNEXT 函数，START 的值设置为第一个位置后的空格位置，STOP 的值设置为字符串的长度。POSITION 是第一个数字的起始位置，LENGTH 是数字中的数字个数。SUBSTR 函数提取数字，INPUT 函数执行字符到数值的转换。此过程持续进行，直到不再找到数字（POSITION = 0）。请参见以下列表，以确认程序按预期工作。





```
Listing of Data Set FIND_NUM
String x1 x2 x3 x4 x5
THIS 45 LINE 98 HAS 3 NUMBERS 45 98 3 . .
NONE HERE . . . . .
12 34 78 90 12 . 34 78 90 .
```

### 函数：PRXPAREN

**用途：** 返回一个值，指示找到匹配的最大捕获缓冲区编号。当 Perl 正则表达式包含多个备选匹配时，请使用 PRXPAREN。您可能希望将此函数与 PRXPOSN 函数一起使用。此函数与 PRXPARSE 和 PRXMATCH 配合使用。

**语法：** `PRXPAREN(pattern-id)`
`pattern-id` 是 PRXPARSE 函数返回的值。

### 示例

在此示例中，RETURN = PRXPARSE("/(one)|(two)|(three)/") 且 POSITION = PRXMATCH(RETURN,STRING)。

| 函数 | 字符串 | 返回值 |
|---|---|---|
| PRXPAREN(RETURN) | "three two one" | 3 |
| PRXPAREN(RETURN) | "only one here:" | 1 |
| PRXPAREN(RETURN) | "two one three" | 2 |

### 程序 2.10：演示 PRXPAREN 函数

```
**Primary functions: PRXPARSE, PRXMATCH, PRXPAREN;
/* Orders are identified by a numeric type: 1= Retail 2=Catalog
3=Internet
Use the sale description to identify the type of sale and set
OrderType /;
data paren;
if _n_ = 1 then
Pattern = prxparse("/(Retail|Store) | (Catalog) | (Internet|Web)/i");
/**look for order type in Description field;
retain Pattern;
input Description $char30.;
Position = prxmatch(Pattern, Description);
if Position then OrderType = prxparen(Pattern);
datalines;
Order placed on Internet
Retail order
Store 123: Retail purchase
Spring catalog order
Order from specialty catalog
Internet order
Web order
San Francisco store purchase
;
title "Listing of Data Set PAREN";
proc print data=paren noobs;
run;
```

### 说明

感谢 SAS 的 Jason Secosky 提供此示例。在此，您正在检查描述以确定订单类型。为了更有趣，Retail 或 Store 订单为类型 1，Catalog 订单为类型 2，Internet 或 Web 订单为类型 3。由于这些描述均放在括号中（前面没有 \\），每个描述都定义了一个捕获缓冲区——Retail 或 Store = 1，Catalog = 2，Internet 或 Web = 3。PRXPAREN 函数返回匹配的捕获缓冲区的值（1、2 或 3）。

以下是输出：

| 模式 | 描述 | 位置 | 订单类型 |
|---|---|---|---|
| 1 | Order placed on Internet | 17 | 3 |
| 1 | Retail order | 1 | 1 |
| 1 | Store 123: Retail purchase | 1 | 1 |
| 1 | Spring catalog order | 8 | 2 |
| 1 | Order from specialty catalog | 22 | 2 |
| 1 | internet order | 1 | 3 |
| 1 | Web order | 1 | 3 |
| 1 | San Francisco store purchase | 15 | 1 |

## 将一个字符串替换为另一个字符串的函数

### 函数：CALL PRXCHANGE

**用途：** 将一个字符串替换为另一个字符串。使用 PRXCHANGE 而非 TRANWRD 的一个优点是，您可以使用通配符搜索字符串。请注意，您需要在正则表达式中使用替换（s）运算符来指定搜索和替换表达式（请参见程序后的说明）。

**语法：** CALL PRXCHANGE(pattern-id 或 regular-expression, times, old-string <, new-string <, result-length <, truncation-value <, number-of-changes>>>>);
pattern-id 是 PRXPARSE 函数返回的值。
regular-expression 是放在引号中的 Perl 正则表达式。
times 是搜索并替换字符串的次数。值为 –1 将替换所有匹配的模式。
old-string 是您要替换的字符串。如果未指定 new-string，替换将在 old-string 中进行。
new-string（如果指定）命名用于保存替换后文本的变量。如果未指定 new-string，更改将作用于 old-string。
result-length 是变量名称，如果指定，将被赋予表示替换后字符串长度的值。请注意，old-string 中的尾随空格不会复制到 new-string。
truncation-value 是变量名称，如果指定，将被赋予 0 或 1 的值。如果生成的字符串长度超过 new-string 的长度，则值为 1；否则为 0。此值可用于测试字符串是否因替换导致长度超过原始指定长度而被截断。
number-of-changes 是变量名称，如果指定，将被赋予表示所进行替换总次数的值。

### 程序 2.11：演示 CALL PRXCHANGE 函数

```
**Primary functions: PRXPARSE, CALL PRXCHANGE;
data cat_and_mouse;
   input Text $char40.;
   length New_text $ 80;
   if _n_ = 1 then Match = prxparse("s/[Cc]at|Mouse/");
   *replace "Cat" or "cat" with Mouse;
   retain Match;
   call prxchange(Match,-1,Text,New_text,R_length,Trunc,N_of_changes);
   if Trunc then put "Note: New_text was truncated";
   datalines;
   The Cat in the hat
   There are two cat cats in this line
   ;
   title "Listing of CAT_AND_MOUSE";
   proc print data=cat_and_mouse noobs;
   run;
```

### 说明

正则表达式和替换字符串在 PRXPARSE 函数中指定，使用替换运算符（第一个 / 前面的 s）。在此示例中，要搜索的正则表达式是 /[Cc]at/。它匹配字符串中任何位置的 "Cat" 或 "cat"。替换字符串是 "Mouse"。由于 NEW_TEXT 的长度设置为 80，即使将 "cat"（或 "Cat"）替换为 "Mouse" 会导致字符串变长，新长度也不超过 80。因此，不会发生截断。–1 表示您希望将每个出现的 "Cat" 或 "cat" 替换为 "Mouse"。如果您未提供 NEW_TEXT 变量，替换将作用于原始字符串。以下是 PROC PRINT 的输出：

```
Listing of CAT_AND_MOUSE

Text
The Cat in the hat
There are two cat cats in this line

New_text       Match  R_length  Trunc  N_of_changes
The Mouse in the hat   1       42      0      1
There are two Mouse Mouses in this line 1 44 0 2
```

### 程序 2.12：演示将捕获缓冲区与 PRXCHANGE 一起使用

```
**Primary functions: PRXPARSE, CALL PRXCHANGE;
data capture;
if _n_ = 1 then Return = prxparse("s/(\w+) (\w+)/$2 $1/");
retain Return;
input String $20.;
call prxchange(Return,-1,String);
datalines;
Ron Cody
Russell Lynn
;
title "Listing of Data Set CAPTURE";
proc print data=capture noobs;
run;
```

### 说明

正则表达式指定一个或多个单词字符，后跟一个或多个空格（第一个捕获缓冲区），再后跟一个或多个单词字符（第二个捕获缓冲区）。在正则表达式的替换部分，$1 和 $2 表达式分别引用第一个和第二个捕获缓冲区。因此，通过将 $2 放在 $1 之前，两个单词被反转，如下所示。

```
Listing of Data Set CAPTURE

Return   String
1        Cody Ron
1        Lynn Russell
```

## 释放正则表达式所用内存的函数

### 函数：CALL PRXFREE

**用途：** 释放分配给 Perl 正则表达式的资源（通常与文件结束测试一起使用）。如果不调用 PRXFREE，则在 DATA 步骤结束时将释放所用资源。

**语法：** CALL PRXFREE (pattern-id)
pattern-id 是 PRXPARSE 函数返回的值。

### 示例

在此示例中，语句 PATTERN = PRXPARSE (" /\d/ ") 在调用 PRXFREE 之前执行。

| 函数 | 返回值 |
|---|---|
| PRXFREE (PATTERN) | 将 PRXPARSE 返回的值设置为缺失值 |

### 程序 2.13：使用 PRXPARSE 和 CALL PRXFREE 的数据清洗示例

```
***Primary functions: PRXPARSE, PRXMATCH, CALL PRXFREE;

data invalid;
   ***Valid ID's are 1 to 3 digits with possible leading blanks;
   infile 'c:\books\functions\slnums.dat' end=last;
   if _n_ = 1 then Valid = prxparse("/\d\d\d/|\d\d/|\d/");
   /*

   /\d\d\d/   matches three digits
   (single blank)\d\d  matches a blank followed by two digits
   (two blanks)\d   matches two blanks followed by one digit

   */
```





```
retain Valid;
input $1 ID $char3.;
Pos = prxmatch(Valid,ID);
if Pos = 0 then output invalid;
if last.ID then call prxfree(Valid);
drop Valid;
run;
```

### 说明

在此示例中，有效 ID 为字符值，可以是三位数字、一个空格后跟两位数字，或两个空格后跟一位数字。INFILE 语句选项 END=LAST 创建逻辑变量（LAST），在从文件读取最后一条记录时为真。因此，当 LAST 为真时，会调用 PRXFREE 释放正则表达式使用的资源。请注意，$CHAR3. 格式用于读取 ID 变量，因为您希望保留任何前导空格。

## 第 3 章

### 排序函数

- 简介 173
- 对数值进行排序的函数 174
- CALL SORTN 174
- 对字符值进行排序的函数 176
- CALL SORTC 176

### 简介

两个 CALL 例程，CALL SORTN 和 CALL SORTC，可对其参数的值进行排序。它们常与 SAS 数组一起使用，以将数组元素的所有值按升序排列。

这两个 CALL 例程包含在 SAS 9.1.3 中，但当时仍被视为实验性功能。从 SAS 9.2 开始，它们被视为完全支持的例程。

本文作者记得多年前编写过一个 SAS 程序，该程序使用冒泡排序来执行 CALL SORTN 例程的操作。随着 ORDINAL 函数的引入，此过程变得容易得多。最后，有了这些 CALL 例程，在 SAS 观测值内对值进行排序变得微不足道。

### 对数值进行排序的函数

**函数：** CALL SORTN

**用途：** 按升序对其数值参数的值进行排序。

**语法：** `CALL SORTN(<of> Var-1 <, ... Var-n>)`

Var-n 是数值变量。如果您使用形式为 Var1-Varn 的变量列表，请在列表前加上单词 "of"。

CALL SORTN 例程的参数不能是常量。您也可以将数组引用用作此例程的参数（请参见以下示例）：

### 示例

对于这些示例，x1=8, x2=2, x3=., x4=1, a=9, b=7, c=8。另外，定义了一个数组：array nums[4] x1-x4；

| 调用例程 | 返回值 |
|---|---|
| CALL SORTN(of x1-x4) | x1=., x2=1, x3=2, x4=8 |
| CALL SORTN(of nums[*]) | x1=., x2=1, x3=2, x4=8 |
| CALL SORTN(a,b,c) | a=7, b=8, c=9 |

### 程序 3.1：用于给测验打分并删除两个最低测验分数的程序（使用 CALL SORTN）

```sas
**Primary function: CALL SORTN;
**Other function: MEAN;
data quiz_scores;
   input Name : $15.Quiz1-Quiz10;
   call sortn(of Quiz1-Quiz10);
   Grade = mean(of Quiz3-Quiz10);
datalines;
George 78 90 90 95 88 . 100 98 95 90
Susan 100 100 100 100 100 . . . . .
Maxwell 50 50 90 90 95 88 87 86 84 90
;
title "Listing of data set QUIZ_SCORES";
proc print data=quiz_scores noobs heading=h;
run;
```

### 说明

在调用 CALL SORTN 之前，QUIZ1–QUIZ10 的值是从输入数据读取时的测验分数顺序。调用后，QUIZ1–QUIZ10 的值是按升序排列的测验分数。因此，要删除两个最低测验分数，您需要计算 QUIZ3 到 QUIZ10 的平均值。请注意，如果缺失的测验分数超过 2 个，GRADE 的值是 QUIZ3 到 QUIZ10 中非缺失值的平均值。还要注意，CALL 例程在变量列表前使用关键字 "of"（否则，SAS 将用 QUIZ10 的值减去 QUIZ3 的值，CALL 例程只有一个参数。以下是生成的数据集列表：

QUIZ_SCORES 数据集列表

| Name | Quiz1 | Quiz2 | Quiz3 | Quiz4 | Quiz5 |
|---|---|---|---|---|---|
| George | . | 78 | 88 | 90 | 90 |
| Susan | . | . | . | . | 100 |
| Maxwell | 50 | 50 | 84 | 86 | 87 |

| Quiz6 | Quiz7 | Quiz8 | Quiz9 | Quiz10 | Grade |
|---|---|---|---|---|---|
| 90 | 95 | 95 | 98 | 100 | 93.25 |
| 100 | 100 | 100 | 100 | 100 | 100.00 |
| 88 | 90 | 90 | 90 | 95 | 88.75 |

### 程序 3.2：使用数组元素作为参数的 CALL SORTN 的另一个示例

```sas
**Primary function: CALL SORTN;
data top_scores;
   input Name : $15. Score1-Score8;
   array Score{8};
   call sortn(of Score[*]);
datalines;
King   8 4 6 7 9 9 9 4
Weisenbaum 9 9 8 . . 7 8 8
Chien  9 8 7 6 7 8 9 9
;
title "Listing of TOP_SCORES";
proc print data=top_scores;
   id Name;
run;
```

### 说明

此示例展示了如何将数组引用用作 CALL 例程的参数。请注意，使用数组引用时也需要关键字 "of"。调用后，八个分数按升序排列。以下是列表：

| Name | Score1 | Score2 | Score3 | Score4 | Score5 | Score6 | Score7 | Score8 |
|---|---|---|---|---|---|---|---|---|
| King | 4 | 4 | 6 | 7 | 8 | 9 | 9 | 9 |
| Weisenbaum | . | . | 7 | 8 | 8 | 8 | 9 | 9 |
| Chien | 6 | 7 | 7 | 8 | 8 | 9 | 9 | 9 |

### 对字符值进行排序的函数

### 函数：CALL SORTC

**用途：** 按升序对其字符参数的值进行排序。

**语法：** `CALL SORTC (<of> Char-1 <, ... Char-n>)`

Char-n 是字符变量。如果您使用形式为 Var1-Varn 的变量列表，请在列表前加上单词 "of"。

CALL SORTC 例程的参数不能是常量。您也可以将数组引用用作此例程的参数（请参见以下示例）：

### 示例

对于这些示例，c1='bad', c2='good', c3=' ', a1='b', a2='B', a3='a', a4='A'。另外，定义了一个数组：array chars[3] c1-c3；

| 调用例程 | 返回值 |
| :--- | :--- |
| CALL SORTC(of c1-c3) | c1=' ', c2='bad', c3='good' |
| CALL SORTC(of chars[*]) | c1=' ', c2='bad', c3='good' |
| CALL SORTC(of a1-a4) | a1='A', a2='B', a3='a', a4='b' |

### 程序 3.3：演示 CALL SORTC 例程

```sas
**Primary function: CALL SORTC;
data names;
   input (Name1-Name5) (: $12.);
   call sortc(of Name1-Name5);
datalines;
Charlie Able Hotel Golf Echo
Zemlachenko Cody Lane Lubsen Veneziale
Bbb BBB aaa aaa ZZZ
;
title "Listing of data set NAMES";
proc print data=names noobs;
run;
```

### 说明

首先，请注意，尽管此 CALL 例程对字符值进行操作，但仍需要关键字 "of"。另一个需要注意的特点是，字母排序区分大小写；在排序序列中，大写字母排在小写字母之前。以下是输出：

| NAMES 数据集列表 | | | | |
| :--- | :--- | :--- | :--- | :--- |
| Name1 | Name2 | Name3 | Name4 | Name5 |
| Able | Charlie | Echo | Golf | Hotel |
| Cody | Lane | Lubsen | Veneziale | Zemlachenko |
| BBB | ZZZ | aaa | aaa | bbb |

## 第 4 章

### 日期和时间函数

简介 180

### 创建 SAS 日期、日期时间和时间值的函数

- MDY 180 TODAY 184
- DHMS 183 DATETIME 185
- HMS 184 TIME 185
- DATE 184

### 从 SAS 日期中提取年份、月份、日期等的函数

- YEAR 188 WEEK 190
- QTR 189 WEEKDAY 191
- MONTH 189 DAY 191

### 从 SAS 日期时间和时间值中提取小时、分钟和秒的函数

- HOUR 193
- MINUTE 193
- SECOND 194

### 从 SAS 日期时间值中提取日期或时间的函数

- DATEPART 195
- TIMEPART 196

### 处理日期、日期时间和时间间隔的函数

- INTCK 197
- INTNX 205
- YRDIF 209

### 计算标准节假日日期的函数

- HOLIDAY 212

### 处理儒略日期的函数

- DATEJUL 214
- JULDATE 215
- JULDATE7 216

### 简介

在开始使用 SAS 日期和时间函数之前，请记住，SAS 日期值是 1960 年 1 月 1 日与指定日期之间的天数。1960 年 1 月 1 日之后的日期存储为正数；1960 年 1 月 1 日之前的日期存储为负数。SAS 时间值是当天午夜与另一个时间值之间的秒数。SAS 日期时间值是 1960 年 1 月 1 日午夜与指定日期和时间之间的秒数。一些更常用的日期函数从 SAS 日期值中提取星期几、月份或年份。

其他函数处理间隔，即两个日期之间的间隔数，或在给定数量的间隔过去后的日期。您甚至可以计算两个日期之间的工作日数量（默认周六和周日为非工作日）。HOLIDAY 函数使此计算更加有用，给定年份，它返回许多主要节假日的日期。

在只有月份、日期和年份值但没有 SAS 日期的情况下，MDY 函数可以在给定月份、日期和年份值时创建 SAS 日期值。现在让我们开始。

### 创建 SAS 日期、日期时间和时间值的函数

此组函数中的前三个函数从组成部分（月份、日期、年份、小时、分钟、秒）创建 SAS 日期值、日期时间值和时间值。DATE 和 TODAY 函数等效，两者都返回当前日期。DATETIME 和 TIME 函数分别用于创建 SAS 日期时间值和时间值。

**函数：** MDY

**用途：** 从月份、日期和年份创建 SAS 日期。

**语法：** MDY (month, day, year)

month 是表示一年中的月份（1 到 12 之间的数字）的数值变量或常量。





day 是一个数值变量或常量，表示月份中的天数（一个从 1 到 31 的数字）。

year 是一个数值变量或常量，表示年份。

month、day 和 year 的值如果不构成有效日期，则会导致缺失值，并且错误消息会写入 SAS 日志。

### 示例

| 函数 | 返回值 |
| :--- | :--- |
| MDY(M,D,Y) | 16024 (15NOV2003 – 格式化值) |
| MDY (10,21,1980) | 7599 (21OCT1980 – 格式化值) |
| MDY (1,1,1950) | -3652 (01JAN1950 – 格式化值) |
| MDY (13,01,2003) | 数值缺失值 |

## 程序 4.1：从分别表示日期的天、月和年的变量中创建 SAS 日期值

```
***Primary function: MDY;

data funndate;
   input @1 Month 2.
         @7 Year 4.
         @13 Day 2. ;
Date = mdy(Month,Day,Year);
format Date mmddyy10.;
datalines;
05 2000 25
11 2001 02
;
title "Listing of FUNNYDATE";
proc print data=funndate noobs;
run;
```

### 说明

在此示例中，月、日和年的值不采用任何标准日期输入格式可用的形式。因此，将月、日和年值读入单独的变量，并使用 MDY 函数创建 SAS 日期。请参见以下列表：

| 月 | 年 | 日 | 日期 |
|---|---|---|---|
| 5 | 2000 | 25 | 05/25/2000 |
| 11 | 2001 | 2 | 11/02/2001 |

## 程序 4.2：读取日期的程序，如果日期中的日缺失，则将月份中的天数设置为 15

```
***Primary function: MDY;
***Other functions: SCAN, INPUT, MISSING;
data missing;
   input @1 Dummy $10.;
   Day = scan(Dummy,2,'/');
   if not missing(Day) then Date = input(Dummy,mmddyy10.);
   else Date = mdy(input(scan(Dummy,1,'/'),2.),
                   15,
                   input(scan(Dummy,3,'/'),4.));
   format Date date9.;
datalines;
10/21/1946
1/ /2000
01/ /2002
;
title "Listing of MISSING";
proc print data=missing noobs;
run;
```

### 说明

该程序读取日期，当月份中的天数缺失时，使用该月的 15 日。如果日期已作为字符串存储在 SAS 数据集中，则此方法效果良好。

首先将整个日期作为字符串读入变量 DUMMY。接下来，执行 SCAN 函数，以斜杠字符 (/) 作为“单词”分隔符。第二个单词是月份。如果该值不缺失，则使用 INPUT 函数将字符串转换为 SAS 日期。

如果 DAY 缺失，则使用 MDY 函数创建 SAS 日期，其中值 15 表示月份中的天数。列表如下：

| Dummy | 天 | 日期 |
|---|---|---|
| 10/21/1946 | 21 | 21OCT1946 |
| 1/ /2000 | | 15JAN2000 |
| 01/ /2002 | | 15JAN2002 |

## 函数：DHMS

### 用途

从 SAS 日期值和小时、分钟、秒的值创建 SAS 日期时间值。

### 语法

`DHMS (date, hour, minute, second)`

`date` 是 SAS 日期值，可以是变量或日期常量。

`hour` 是一天中的小时数值。如果 hour 大于 24，函数将返回相应的日期时间值。

`minute` 是分钟数值。

`second` 是秒数值。

无效的日期值会导致缺失值，并且错误消息会写入 SAS 日志。

### 示例

对于这些示例，DATE = '02JAN1960'D，H = 23，M = 15，S = 30。

| 函数 | 返回值 |
|---|---|
| DHMS (DATE,H,M,S) | 170130 (02JAN60:23:15:30 - 格式化) |
| DHMS ('04JUN2003'd,25,12,12) | 1370394732 (05JUN03:01:12:12 - 格式化) |
| DHMS ('01JAN1960'd,0,70,0) | 4200 (01JAN60:01:10:00 - 格式化) |

请参见程序 4.3。

## 函数：HMS

### 用途

从小时、分钟和秒创建 SAS 时间值。

### 语法

`HMS (hour, minute, second)`

`hour` 是对应小时数的值。

`minute` 是对应分钟数的值。

`second` 是对应秒数的值。

### 示例

对于这些示例，`H = 1`，`M = 30`，`S = 15`。

| 函数 | 返回值 |
|---|---|
| HMS (H, M, S) | 5415 (1:30:15 – 格式化值) |
| HMS (0, 0, 23) | 23 (0:00:23 – 格式化值) |

请参见程序 4.3。

## 函数：DATE 和 TODAY（等效函数）

### 用途

返回当前日期。

### 语法

`DATE ()` 或 `TODAY ()`

请注意，尽管这些函数不接受任何参数，但仍需要括号。

(TODAY 函数对 MEAN 函数说了什么？“别给我任何参数！”)

### 示例

注意：此函数于 2003 年 6 月 4 日运行。

| 函数 | 返回值 |
|---|---|
| DATE() | 15860 (04JUN2003 – 格式化) |
| TODAY() | 15860 (04JUN2003 – 格式化) |

请参见程序 4.3。

## 函数：DATETIME

### 用途

返回当前日期和时间的日期时间值。

### 语法

`DATETIME ()`

### 示例

注意：此函数于 2004 年 6 月 4 日晚上 8:10 运行。

| 函数 | 返回值 |
|---|---|
| DATETIME () | 1370376600 (04JUN03:20:10:00 – 格式化) |

请参见程序 4.3。

## 函数：TIME

### 用途

返回运行程序时的一天中的时间。

### 语法

`TIME ()`

### 示例

注意：此函数于晚上 8:10 运行。

| 函数 | 返回值 |
|---|---|
| TIME () | 72600 (20:10:00 – 格式化) |

## 程序 4.3：确定日期、日期时间值和一天中的时间

```
**Primary functions: DHMS, HMS, TODAY, DATETIME, TIME, YRDIF
**Other functions: INTF;

data test;
   Date = today();
   DT = datetime();
   Time = time();
   DT2 = dhms(Date,8,15,30);
   Time2 = hms(6,15,30);
   DOB = '01jan1960'd;
   Age = int(yrdif(DOB, Date,'actual'));
   format Date DOB date9. DT DT2 datetime. Time Time2 time.;
run;

title "Listing of Data Set TEST";
proc print data=test noobs;
run;
```

### 说明

该程序在 2009 年 11 月 10 日上午运行，因此日期、日期时间和时间值对应该日期和时间。

变量 DT2 是从当前日期和指定的小时、分钟、秒值创建的 SAS 日期时间值。TIME2 是从三个小时、分钟、秒值创建的 SAS 时间值。

最后，使用 YRDIF 函数计算了年龄。（有关 YRDIF 函数的详细信息和重要说明，请参见本章后面。）使用 INT 函数计算截至上次生日的年龄（它会丢弃小数点右侧的所有数字）。请参见以下列表：

数据集 TEST 的列表

| 日期 | DT | 时间 | DT2 |
|---|---|---|---|
| 10JUL2009 | 10JUL09:09:09:06 | 9:09:06 | 10JUL09:08:15:30 |

| 时间2 | DOB | 年龄 |
|---|---|---|
| 8:15:30 | 01JAN1960 | 49 |

## 创建数据集以演示其他日期函数

运行程序 4.4 创建名为 DATES 的 SAS 数据集。该数据集的列表如下。

## 程序 4.4：创建 DATES 数据集的程序

```
data dates;
    informat Date1 Date2 date9.;
    input Date1 Date2;
    format Date1 Date2 date9.;
    datalines;
    01JAN1960 15JAN1960
    02MAR1961 18FEB1962
    25DEC2000 03JAN2001
    01FEB2002 31MAR2002
    ;
    title "Listing of Data Set DATES";
    proc print data=dates noobs;
    run;
```

### 说明

虽然这不是一个函数示例程序，但应解释一个特性：由于 INPUT 语句读取列表输入（即数据值之间有一个或多个空格），并且需要提供输入格式以便将值读取为 SAS 日期值，因此 INFORMAT 语句位于 INPUT 语句之前，指示两个变量 DATE1 和 DATE2 应使用 DATE9. 输入格式读取。

数据集 DATES 的列表

| Date1 | Date2 |
|---|---|
| 01JAN1960 | 15JAN1960 |
| 02MAR1961 | 18FEB1962 |
| 25DEC2000 | 03JAN2001 |
| 01FEB2002 | 31MAR2002 |

## 从 SAS 日期中提取年、月、日等的函数

此组函数接受 SAS 日期值并返回日期的各个部分，例如年份、月份或星期几。由于这些函数在单个程序中演示，因此我们提供语法和示例。

### 函数：YEAR

### 用途

从 SAS 日期中提取年份。

### 语法

`YEAR(date)`

date 是 SAS 日期值。

### 示例

| 函数 | 返回值 |
|---|---|
| YEAR('16AUG2002'd) | 2002 |
| YEAR('16AUG02'd) | 2002 |

请参见程序 4.5。





## Function: QTR

**Purpose:** 从 SAS 日期中提取季度（1月–3月 = 1，4月–6月 = 2，等等）。

**Syntax:** `QTR(date)`

`date` 是 SAS 日期值。

### Examples

| 函数 | 返回值 |
|---|---|
| QTR('05FEB2003'd) | 1 |
| QTR('01DEC2003'd) | 4 |

参见 Program 4.5。

## Function: MONTH

**Purpose:** 从 SAS 日期中提取年份中的月份（1 = 一月，2 = 二月，等等）。

**Syntax:** `MONTH(date)`

`date` 是 SAS 日期值。

### Examples

| 函数 | 返回值 |
|---|---|
| MONTH('16AUG2002'd) | 8 |

参见 Program 4.5。

## Function: WEEK

**Purpose:** 从 SAS 日期中提取年份中的周数（周数值为 0 到 53 或 1 到 53 的数字，具体取决于可选修饰符）。

**Syntax:** `WEEK(date <, 'modifier'>)`

`date` 是 SAS 日期值。如果省略 date，WEEK 函数返回当前日期的周数。

`modifier` 是一个可选参数，用于确定周数值的计算方式。如果省略 modifier，则年份的第一个星期日为第 1 周。对于早于此日期的日期，WEEK 函数返回 0。各种修饰符提供了几种不同的方法来计算 WEEK 函数返回的值。大多数用户可能希望在不使用任何修饰符的情况下使用此函数。有关修饰符的详细信息，请参阅知识库中的产品文档，网址为 http://support.sas.com/documentation。

### Examples

| 函数 | 返回值 |
|---|---|
| WEEK('16AUG2002'd) | 32 |
| WEEK('01JAN1960'd) | 0 |
| WEEK('03JAN1960'd) | 1 |
| WEEK('01JAN1960'd, 'V') | 53 |

有关示例，请参见 Program 4.5。

## Function: WEEKDAY

**Purpose:** 从 SAS 日期中提取星期几（1 = 星期日，2 = 星期一，等等）。

**Syntax:** `WEEKDAY(date)`

`date` 是 SAS 日期值。

### Examples

| 函数 | 返回值 |
|---|---|
| WEEKDAY('16AUG2002'd) | 5（星期四） |

## Function: DAY

**Purpose:** 从 SAS 日期中提取月份中的日期，即 1 到 31 之间的数字。

**Syntax:** `DAY(date)`

`date` 是 SAS 日期值。

### Examples

| 函数 | 返回值 |
|---|---|
| DAY('16AUG2002'd) | 16 |

参见 Program 4.5。

## Program 4.5: 演示 YEAR、QTR、MONTH、WEEK、DAY 和 WEEKDAY 函数

```
***Primary functions: YEAR, QTR, MONTH, WEEK, DAY, and WEEKDAY;
data date_functions;
   set dates(drop=date2);
   Year = year(Date1);
   Quarter = qtr(Date1);
   Month = month(Date1);
   Week = week(Date1);
   Day_of_month = day(Date1);
Day_of_week = weekday(Date1);
run;
title "Listing of Data Set DATE_FUNCTIONS";
proc print data=data_functions nobs;
run;
```

## 说明

这些基本日期函数非常简单直接。它们都以 SAS 日期作为唯一参数，并返回年份、季度、月份、周数、月份中的日期或星期几。请记住，WEEKDAY 函数返回星期几，而 DAY 函数返回月份中的日期（很容易混淆这两个函数）。DATE_FUNCTIONS 的列表如下：

| 日期1 | 年份 | 季度 | 月份 | 周 | 月份中的日期 | 星期几 |
|---|---|---|---|---|---|---|
| 01JAN1960 | 1960 | 1 | 1 | 0 | 1 | 6 |
| 02MAR1961 | 1961 | 1 | 3 | 9 | 2 | 5 |
| 25DEC2000 | 2000 | 4 | 12 | 52 | 25 | 2 |
| 01FEB2002 | 2002 | 1 | 2 | 4 | 1 | 6 |

## 从 SAS 日期时间和时间值中提取小时、分钟和秒的函数

HOUR、MINUTE 和 SECOND 函数处理 SAS 日期时间或时间值的方式，与 MONTH、YEAR 和 WEEKDAY 函数处理 SAS 日期值的方式大致相同。

## Function: HOUR

**Purpose:** 从 SAS 日期时间或时间值中提取小时。

**Syntax:** `HOUR(time or dt)`

`time or dt` 是 SAS 时间或日期时间值。

### Examples

对于这些示例，DT = '02JAN1960:5:10:15'dt，T = '5:8:10'T。

| 函数 | 返回值 |
|---|---|
| HOUR(DT) | 5 |
| HOUR(T) | 5 |
| HOUR(HMS(5, 8, 9)) | 5 |

参见 Program 4.6。

## Function: MINUTE

**Purpose:** 从 SAS 日期时间或时间值中提取分钟值。

**Syntax:** `MINUTE(time or dt)`

`time or dt` 是 SAS 时间或日期时间值。

### Examples

对于这些示例，DT = '02JAN1960:5:10:15'dt，T = '5:8:10'T。

| 函数 | 返回值 |
|---|---|
| MINUTE(DT) | 5 |
| MINUTE(T) | 5 |
| MINUTE(HMS(5, 8, 9)) | 5 |

参见 Program 4.6。

## Function: SECOND

**Purpose:** 从 SAS 日期时间或时间值中提取秒值。

**Syntax:** `SECOND(time or dt)`

`time or dt` 是 SAS 时间或日期时间值。

### Examples

对于这些示例，DT = '02JAN1960:5:10:15'dt，T = '5:8:10'T。

| 函数 | 返回值 |
|---|---|
| SECOND(DT) | 15 |
| SECOND(T) | 10 |
| SECOND(HMS(5, 8, 9)) | 9 |

## Program 4.6: 演示 HOUR、MINUTE 和 SECOND 函数

```
*** Primary functions: HOUR, MINUTE, and SECOND;
data time;
   DT = '01jan1960:5:15:30'dt;
   T = '10:05:23't;
   Hour_dt = hour(DT);
   Hour_t = hour(T);
   Minute_dt = minute(DT);
   Minute_t = minute(T);
   Second_dt = second(DT);
   Second_t = second(T);
   format DT datetime.;
run;
title "Listing of Data Set TIME";
proc print data=time noobs heading=h;
run;
```

## 说明

变量 DT 是 SAS 日期时间值（作为 SAS 日期时间常量计算），T 是 SAS 时间值（作为 SAS 时间常量计算）。该程序演示了 HOUR、MINUTE 和 SECOND 函数可以将 SAS 日期时间或时间值作为参数。列表如下：

```
Listing of Data Set TIME

DT             T      Hour_dt  Hour_t  Minute_dt  Minute_t  Second_dt  Second_t
01JAN60:05:15:30 36323  5        10      15         5         30         23
```

## 从 SAS 日期时间值中提取日期或时间的函数

DATEPART 和 TIMEPART 函数从 SAS 日期时间值中提取日期或时间（即从 1960 年 1 月 1 日开始的秒数）。

## Function: DATEPART

**Purpose:** 从 SAS 日期时间值计算 SAS 日期。

**Syntax:** `DATEPART(date-time-value)`

`date-time-value` 是 SAS 日期时间值。

### Examples

对于这些示例，DT = '02JAN1960:5:10:15'dt。

| 函数 | 返回值 |
|---|---|
| DATEPART(DT) | 1（01JAN1960 – 已格式化） |
| DATEPART('4JUN2003:20:48:15'DT) | 15860（04JUN2003 – 已格式化） |

参见 Program 4.7。

## Function: TIMEPART

**Purpose:** 提取 SAS 日期时间值的时间部分。

**Syntax:** `TIMEPART(date-time-value)`

`date-time-value` 是 SAS 日期时间值。

### Examples

对于这些示例，DT = '02JAN1960:5:10:15'dt。

| 函数 | 返回值 |
|---|---|
| TIMEPART(DT) | 18615（5:10:15 – 已格式化） |
| TIMEPART('4JUN2003:20:48:15'DT) | 74895（20:48:15 – 已格式化） |

## Program 4.7: 提取 SAS 日期时间值的日期部分和时间部分

```
***Primary functions: DATEPART and TIMEPART;
data pieces_parts;
   DT = '01Jan1960:5:15:30'dt;
   Date = datepart(DT);
   Time = timepart(DT);
   format DT datetime. Time time. Date date9.;
run;
title "Listing of Data Set PIECES_PARTS";
proc print data=pieces_parts noobs;
run;
```

## 说明

DATEPART 和 TIMEPART 函数分别从日期时间值中提取日期和时间。当您从其他来源导入数据时，这两个函数特别有用。（在 SAS 8 中，在 Microsoft Excel 中格式化为日期的导入电子表格列最终会成为 SAS 数据集中的日期值。）您可以使用这两个函数从该值中分离日期和时间。请参见以下列表：

```
Listing of Data Set PIECES_PARTS

DT             Date       Time
01JAN60:05:15:30 01JAN1960  5:15:30
```

## 使用日期、日期时间和时间间隔的函数

此组中的函数用于处理日期或时间间隔。INTCK 函数在与日期或日期时间值一起使用时，可以确定两个日期之间跨越的间隔边界数量。在与 SAS 时间值一起使用时，它可以确定两个时间值之间的小时、分钟或秒边界数量。

INTNX 函数在与 SAS 日期或日期时间值一起使用时，用于确定经过给定数量的间隔后的日期。在与 SAS 时间值一起使用时，它计算经过给定数量的时间间隔单位后的时间。

您可以在 SAS Language Reference: Concepts 或以下技术说明中找到这两个函数的出色描述：

```
http://support.sas.com/techsup/technote/ts668.html
```

注意：本书中参数的措辞可能与 http://support.sas.com 上的产品文档中的参数措辞不同。

## Function: INTCK

**Purpose:** 返回两个日期、两个时间或两个日期时间值之间的间隔数量。更准确地说，INTCK 函数计算从第一个值到第二个值跨越边界的次数。

例如，如果间隔为 YEAR，起始日期为 2002 年 1 月 1 日，结束日期为 2002 年 12 月 31 日，则该函数返回 0。原因是 YEAR 的边界是 1 月 1 日，并且即使


虽然起始日期位于边界上，但在从第一个日期到第二个日期的过程中并未跨越任何边界。使用相同的逻辑，从 2002 年 12 月 31 日到 2003 年 1 月 1 日确实跨越了年份边界并返回 1。即使在第一种情况中，两个日期之间相隔 364 天，而在后一种情况中仅相隔一天，这一点依然成立。

这些间隔可以原样使用，也可以与乘数（例如两年间隔）一起使用，并且可以进行偏移，使边界例如为一年中的第七个月（7 月），而不是 1 月 1 日。

当与多间隔和偏移间隔一起使用时，INTCK 函数可能会变得非常复杂。关于 INTCK 函数的细节讨论将在语法和示例之后进行。

```
Syntax: INTCK( ' interval<Multiple>.<shift>' , start-value, end-value)
```

间隔可以是日期单位：

| Interval | Description |
|---|---|
| DAY | 天 |
| WEEK | 周 |
| WEEKDAY | 每个工作日（周一至周五，或您选择的任意日期集合） |
| TENDAY | 十天周期 |
| SEMIMONTH | 两周周期 |
| MONTH | 月 |
| QTR | 季度（1 月 - 3 月 = 1，4 月 - 6 月 = 2，等等） |
| SEMIYEAR | 半年 |
| YEAR | 年 |

间隔可以是时间单位：

| Interval | Description |
|---|---|
| SECOND | 秒 |
| MINUTE | 分钟 |
| HOUR | 小时 |

间隔可以是日期时间单位：

| Interval | Description |
|---|---|
| DTDAY | 天 |
| DTWEEK | 周 |
| DTWEEKDAY | 每个工作日（周一至周五） |
| DTTENDAY | 十天周期 |
| DTSEMIMONTH | 两周周期 |
| DTMONTH | 月 |
| DTQTR | 季度（1 月 - 3 月 = 1，4 月 - 6 月 = 2，等等） |
| DTSEMIYEAR | 半年 |
| DTYEAR | 年 |

`interval` 是前面列表中的一项，并放在引号中。

`multiple` 是间隔中的可选修饰符。您可以指定间隔的倍数。例如，MONTH2 指定两个月的间隔；DAY50 指定 50 天的间隔。

`.shift` 是一个可选参数，用于确定间隔中的起始点。例如，YEAR.4 指定年度间隔，从 4 月 1 日开始。单个间隔的偏移值如下表所示：

SAS 日期和日期时间值的偏移值：

| Interval | Shift Value |
|---|---|
| YEAR | 月 |
| SEMIYEAR | 月 |
| QTR | 月 |
| MONTH | 月 |
| SEMIMONTH | 半月* |
| TENDAY | 十天 |
| WEEKDAY | 天 |
| WEEK | 天 |
| DAY | 天 |

SAS 时间间隔的偏移值：

| Interval | Shift Value |
|---|---|
| HOUR | 小时* |
| MINUTE | 分钟* |
| SECOND | 秒* |

*仅这些间隔的多间隔可以进行偏移。

对于除 WEEK 之外的所有多单位间隔，SAS 会从 1960 年 1 月 1 日开始创建一个间隔。多间隔均按与非多间隔相同的单位进行偏移（参见上述列表）。因此，YEAR4.24 指定四年间隔，其间隔边界位于第二年的开始（1962 年 1 月 1 日、1966 年 1 月 1 日等）。MONTH4.2 表示四个月的间隔，其边界为第二个月的第一天。有关间隔乘数和偏移间隔的讨论见下文。

以下是间隔的一些示例：

| Interval | 解释 |
|---|---|
| YEAR | 每年 |
| YEAR2 | 每两年 |
| YEAR.4 | 每年 4 月 |
| YEAR4.11 | 每四年 11 月 |
| MONTH | 每月 |
| MONTH4 | 每四个月 |
| MONTH6.3 | 每六个月，边界在 3 月和 9 月 |
| WEEK | 每周 |
| WEEK2 | 每两周 |
| WEEK.4 | 每周，从周三开始 |
| WEEK2.4 | 每两周，从周三开始 |
| WEEKDAY | 五天工作周，周末为周六和周日 |
| WEEKDAY1W | 六天工作周，周末为周日 |
| WEEKDAY12W | 五天工作周，周末为周日和周一 |
| HOUR | 每小时 |
| HOUR4 | 每四小时 |
| HOUR8.7 | 每八小时，边界为上午 6 点、下午 2 点和晚上 10 点 |
| DTMONTH | 每月（用于日期时间值） |

start-value 是 SAS 日期、时间或日期时间值。

end-value 是 SAS 日期、时间或日期时间值。

## 示例

| Function | Returns |
|---|---|
| INTCK ( 'WEEK', '16AUG2002'd, '24AUG2002'd) | 1 |
| INTCK ( 'YEAR', '01JAN2002'd, '31DEC2002'd) | 0 |
| INTCK ( 'YEAR', '01JAN2002'd, '02JAN2003'd) | 1 |
| INTCK ( 'YEAR', '31DEC2002'd, '01JAN2003'd) | 1 |
| INTCK ( 'QTR', '01JAN2002'd, '01AUG2002'd) | 2 |
| INTCK ( 'MONTH3', '01JAN2002'd, '15APR2002'd) | 1 |
| INTCK ( 'YEAR.7', '05MAY2002'd, '15JUL2002'd) | 1 |
| INTCK ( 'HOUR', '06:01:00't, '07:23:15't) | 1 |

参见程序 4.9。

## 间隔乘数和偏移间隔讨论

间隔乘数的一些应用非常直接。例如，如果您使用 YEAR2 作为间隔，则间隔将每两年一次。以下值为

```
INTCK ( 'YEAR2', '15JAN2000'd, '21JAN2003'd)
```

等于 1（从 2000 年 1 月 15 日到 2002 年 1 月 21 日跨越了一个边界，即 2002 年 1 月 1 日）。2002 年 1 月 1 日之所以是边界，是因为边界计数追溯到 1960 年 1 月 1 日，而那是一个偶数年份。因此，边界将是偶数年份。

您可以偏移某些单个间隔。例如，YEAR.7 表示年度间隔，其边界为每年的 7 月 1 日。对于 YEAR、SEMIYEAR 和 QTR 间隔，偏移量以月为单位。例如，以下值为

```
INTCK ( 'YEAR.7', '01JUN2000'd, '03JUL2002'd)
```

等于 3（跨越了 2000 年 7 月 1 日、2001 年 7 月 1 日和 2002 年 7 月 1 日的边界）。

使用乘数的间隔偏移也类似。例如，YEAR2.12 表示两年间隔，其边界位于每个间隔的第二年：1961 年 1 月 1 日、1963 年 1 月 1 日等。即，每个奇数年。例如，以下值为

```
INTCK('YEAR2.12', '15JAN2000'd, '21JAN2003'd)
```

等于 2（跨越了 2001 年 1 月 1 日和 2003 年 1 月 1 日的边界）。

多月间隔按月偏移，而非按周偏移（因为一个月不包含整数个周）。MONTH4.2 表示四个月的间隔，其边界为每个四个月周期的第二个月。顺便说一句，.2 并不表示“将边界偏移 2 个月”。它表示边界是每个间隔的第二个月。正如 Charley Mullin 在其技术说明中所说：“边界是偏移到一个间隔，而不是按间隔偏移。”

以下值为

```
INTCK('MONTH4.2', '28JAN2003'd, '03JUL2003'd)
```

等于 2（跨越了 2003 年 2 月 1 日和 2003 年 6 月 1 日的边界）。

WEEK 和多周间隔存在一个特殊问题。例如，您可能期望以下值为

```
INTCK(WEEK, '01JAN1960'd, '04JAN1960'd)
```

等于 0。然而，它等于 1。问题在于，每次跨越周日时都会计算周间隔，而 1960 年 1 月 1 日是星期五。SAS 决定解决此问题的方式是从 1960 年 1 月 1 日所在周的周日（即 1959 年 12 月 27 日）开始计数。从 1960 年 1 月 1 日到 1960 年 1 月 4 日跨越了一个边界（周日，1 月 3 日）。在处理多周间隔时，情况会更加复杂。

默认情况下，WEEKDAY 间隔将周六和周日视为前一天的一部分。例如，以下值为

```
INTCK ( 'WEEKDAY', '01JUN2003'd, '30JUN2003'd )
```

等于 21。2003 年 6 月 1 日是星期日，6 月 30 日是星期一。跨越的边界（工作日）次数为 21 次。（有关 WEEKDAY 间隔的进一步讨论，请参见本章稍后 2009 年 6 月日历下方。）

您可以指定周六和周日以外的日期作为周末日。例如，如果您实行六天工作制，周日为休息日，则可以将间隔指定为 WEEKDAY1W。因此，以下值为

```
INTCK ( 'WEEKDAY1W', '01JUN2003'd, '30JUN2003'd )
```

等于 25（四周的周一至周六，加上 6 月 30 日周一）。

如果您从事餐饮业且餐厅周日和周一休息，则会使用间隔 WEEKDAY12W 来计算两个日期之间的工作日天数。

在计算两个日期之间的工作日天数时，了解起始日期是否为工作日非常重要。例如，请查看 2009 年 6 月的以下日历：

| S | M | T | W | T | F | S |
|---|---|---|---|---|---|---|
| | 1 | 2 | 3 | 4 | 5 | 6 |
| 7 | 8 | 9 | 10 | 11 | 12 | 13 |
| 14 | 15 | 16 | 17 | 18 | 19 | 20 |
| 21 | 22 | 23 | 24 | 25 | 26 | 27 |
| 28 | 29 | 30 | | | | |




表达式 INTCK('weekday', '08jun2009'd, '12jun2009'd) 返回 4，尽管该周有 5 个工作日。请记住，您正在计算从日期 1 到日期 2 跨越了多少个边界。在此，您在 6 月 9 日、10 日、11 日和 12 日跨越边界（共 4 个边界）。

现在，看看如果您从 6 月 7 日而不是 6 月 8 日开始会发生什么。表达式 INTCK('weekday', '07jun2009'd, '12jun2009'd) 返回 5，因为您从周日到周一跨越了一个边界。顺便说一句，如果您计算从 6 月 6 日到 6 月 12 日的间隔，结果也将是 5。

请注意，结束日期是否为工作日并不重要。例如，INTCK('weekday', '08jun2009'd, '13jun2009'd) 或 INTCK('weekday', '08jun2009'd, '14jun2009'd) 仍然返回值 4。

## 函数：INTNX

### 用途：
在经过指定数量的间隔后返回日期。

### 语法：
INTNX('interval', start-date, increment <, 'alignment'>)

interval 是与 INTCK 函数一起使用的相同值之一（放在引号中）。

start-date 是 SAS 日期。

increment 是开始日期与函数返回的日期之间的间隔数。

alignment 是可选参数，其值为 BEGINNING (B)、MIDDLE (M)、END (E) 或 SAMEDAY(S)。默认值为 BEGINNING。例如，如果间隔为 WEEK，则从 1960 年 1 月 1 日开始，增量为 1 且使用默认值，将返回日期 1960 年 1 月 3 日（星期日，即边界的开始）。相同的日期和间隔，使用 MIDDLE 对齐方式，将返回日期 1960 年 1 月 6 日（星期三，即间隔的中间）。

## 示例

对于这些示例，DT1 = '01JAN1960:7:5:12'DT。

注意：Returns 列中括号内的值为格式化后的值。

| Function | Returns |
|---|---|
| INTNX('WEEK','01JAN1960'd,1) | 2 (星期日，1960 年 1 月 3 日) |
| INTNX('WEEK','01JAN1960'd,1,'MIDDLE') | 5 (星期三，1960 年 1 月 6 日) |
| INTNX('WEEK.4','01JAN1960'd,1) | 5 (星期三，1960 年 1 月 6 日) |
| INTNX('WEEK2','01JAN1960'd,1) | 9 (星期日，1960 年 1 月 10 日) |
| INTNX('QTR','01JAN2003'd,1) | 15796 (星期二，2003 年 4 月 1 日) |
| INTNX('YEAR.3','01JAN2003'd,1) | 15765 (星期六，2003 年 3 月 1 日) |
| INTNX('YEAR.3','01JAN2003'd,2) | 16131 (星期一，2004 年 3 月 1 日) |
| INTNX('YEAR','01JUN2003'd,1) | 16071 (星期四，2004 年 1 月 1 日) |
| INTNX('YEAR','01JUN2003'd,2) | 16437 (星期六，2005 年 1 月 1 日) |
| INTNX('YEAR4.11','01JAN2003'd,1) | 16376 (星期一，2004 年 11 月 1 日) |
| INTNX('DTMONTH',DT1,3) | 7862400 (01APR06:00:00:00) |
| INTNX('HOUR','9:15:09'T,2) | 39600 (11:00:00) |
| INTNX('YEAR','15JAN1960'D,-1) | -365 (1959 年 1 月 1 日) |

## 演示 SAMEDAY 对齐方式的一些示例

Date = '10May2005'd（星期二）。返回值已格式化。

| Function | Returns |
|---|---|
| INTNX('week',Date,1,'sameday') | 17May2005 (星期二) |
| INTNX('month',Date,1,'sameday') | 10Jun2005 (星期五) |
| INTNX('year',Date,1,'sameday') | 10May2006 (星期三) |
| INTNX('weekday','7May2005'd,1,'sameday')。注意：这是星期六 | 09May2005 (星期一) |

## 程序 4.8：演示 INTNX 函数（使用 SAMEDAY 对齐方式）

```
**Primary functions: INTNX, WEEKDAY;
**Other functions: RANUNI, CEIL;

*A dentist wants to see each of his patients in six months for a followup
visit. However, if the date in six months falls on a Saturday or Sunday,
he wants to pick a random day in the following week.;

Data dental;
   input Patno : 5. Visit_date : mmddyy10.;
   format Visit_date weekday.;
   datalines;
001 1/14/2009
002 1/14/2009
003 1/18/2009
004 1/19/2009
005 1/19/2009
006 1/20/2009
007 1/11/2009
008 1/17/2009
;
title "Listing of data set DENTAL";
proc print=data=dental nobs;
run;

data followup;
   set dental;
   Six_months = intnx('month',Visit_date,6,'sameday');
   *Check if weekend;
   DayofWeek = weekday(six_months);
   *Keep track of actual day for testing purposes;
   Actual = Six_months;
   *If Sunday add random integer between 1 and 5;
   if DayofWeek = 1 then
      Six_months = Six_months + ceil(ranuni(0)*5);
   *If Saturday, add a random integer between 2 and 6;
   else if DayofWeek = 7 then
      Six_months = Six_months + ceil(ranuni(0)*5 + 1);
run;
title "Six Month Appointment Dates";
proc report data=followup nowd headline;
   columns Patno Visit_date Actual Six_months;
   define Patno / display "Patient Number" width=7;
   define Visit_date / display "Initial Date" width=15 format=weekdate.;
   define Actual / display "Actual Day" width=15 format=weekdate.;
   define Six_months / display "Six Month Appt." width=15
      format=weekdate.;
run;
quit;
```

## 说明

引入 SAMEDAY 对齐方式大大增强了 INTNX 函数的实用性。如果您在前面的程序中使用 INTNX 函数而不使用 SAMEDAY 对齐方式，那么牙医的所有患者都将在每月的第一天来就诊！这不是一个好计划。通过使用 SAMEDAY 对齐方式，该函数返回六个月后的日期，但同月同日。由于该日期可能是星期六或星期日，因此需要进行调整。在此程序中，决定如果六个月后的日期是星期六或星期日，则在接下来的一周中随机选择一天。

表达式 ceil(ranuni(0)*5) 生成 1 到 5 之间的随机整数；表达式 ceil(ranuni(0)*5 + 1) 生成 2 到 6 之间的随机整数。为了说明目的，实际就诊日期六个月后的日期未从数据集中删除，以便您可以看到如果随访日期是星期六或星期日会发生什么。以下是列表：

| 患者编号 | 初始日期 | 实际日期 | 六个月预约日期 |
| :--- | :--- | :--- | :--- |
| 001 | 周三, 1月 14, 09 | 周二, 7月 14, 09 | 周二, 7月 14, 09 |
| 002 | 周六, 1月 17, 09 | 周五, 7月 17, 09 | 周五, 7月 17, 09 |
| 003 | 周日, 1月 18, 09 | 周五, 7月 18, 09 | 周二, 7月 21, 09 |
| 004 | 周一, 1月 19, 09 | 周日, 7月 19, 09 | 周三, 7月 22, 09 |
| 005 | 周一, 1月 19, 09 | 周日, 7月 19, 09 | 周五, 7月 24, 09 |
| 006 | 周二, 1月 20, 09 | 周一, 7月 20, 09 | 周一, 7月 20, 09 |
| 007 | 周日, 1月 11, 09 | 周六, 7月 11, 09 | 周一, 7月 13, 09 |
| 008 | 周六, 1月 17, 09 | 周五, 7月 17, 09 | 周五, 7月 17, 09 |

## 使用 INTNX 函数确定多天间隔的起始边界

对于年份、季度和月份等间隔，间隔边界非常明确。但是，假设您想要创建 12 天的间隔。从 2004 年 1 月 1 日到 2004 年 1 月 11 日，有多少个 12 天的间隔？您跨越了多少个边界？这里的问题是，您必须意识到，从 1960 年 1 月 1 日开始计算 12 天间隔，以确定边界在哪里。查看计算开始日期的简单方法是：像这样使用 INTNX 函数：

```
START_INTERVAL = INTNX('DAY12', '01JAN2004'd, 1)
```

该值为 2004 年 1 月 10 日（星期六）。因此，从 2004 年 1 月 1 日到 2004 年 1 月 11 日，您跨越了一个边界（2004 年 1 月 10 日）。要验证这一点，请注意

```
INTCK('DAY12', '01JAN2004'd, '11JAN2004'd)
```

等于 1。

## 函数：YRDIF

### 用途：
返回两个日期之间的年份差（包括年份的小数部分）。

### 重要说明：
在本书即将送印时，发现 YRDIF 函数有时会对某些日期间隔返回偏差一天的值。此错误似乎与闰年有关。然而，作者认为，即使存在此错误，使用 YRDIF 函数计算年龄（或任何年份差异）仍然比将年份差除以 365.25 的旧方法更准确。未来的 SAS 版本预计将解决 YRDIF 的此错误。如果您需要计算精确的年份差，并且使用的 SAS 版本没有更新的功能，则可以使用 INTCK 函数来实现您的目标（参见本节中的示例）。

## 语法：YRDIF(start-date, end-date, 'basis')

start-date 是 SAS 日期值。

end-date 是 SAS 日期值。





basis 是一个控制 SAS 如何计算结果的参数。第一个值用于指定一个月的天数；第二个值（斜杠之后）用于指定一年的天数。

值为 'ACT/ACT'（别名 'ACTUAL'）使用一个月的实际天数和一年的实际天数（365 或 366 天，具体取决于是否涉及闰年）。对于某些行业，尤其是金融机构，您可以指定一个月的天数和一年的天数。这通常用于债券和其他商品的利息计算。basis 的其他选项有：

- '30/360' 在计算中使用 30 天的月份和 360 天的年份。
- 'ACT/365' 使用两个日期之间的实际天数，但使用 365 天的年份，即使间隔中包含闰年。
- 'ACT/360' 使用两个日期之间的实际天数，但使用 360 天的年份。

### 示例

| 函数 | 返回值 |
|---|---|
| YRDIF('01JAN2002'd,'01JAN2003'd,'ACTUAL') | 1 |
| YRDIF('01JAN2002'd,'01FEB2002'd,'ACT/ACT') | .0849 |
| YRDIF('01FEB2002'd,'01MAR2003'd,'ACTUAL') | 1.9767 |
| YRDIF('01JAN2002'd,'01JAN2003'd,'ACT/365') | 1.0139 |

### 程序 4.9：演示日期间隔函数的程序

```
***Primary functions: INTCK, INTNX, YRDIF;
data period;
   set dates;
   Interval_month = intck('month',Date1,Date2);
   Interval_year = intck('year',Date1,Date2);
   Year_diff = yrdif(Date1,Date2,'actual');
   Interval_qtr = intck('qtr',Date1,Date2);
   Next_month = intnx('month',Date1,1);
   Next_year = intnx('year',Date1,1);
   Next_qtr = intnx('qtr',Date1,1);
   Six_month = intnx('month',Date1,6);
   format Next: Six_month date9.;
run;

title "Listing of Data Set PERIOD";
proc print data=period heading=h;
 id date1 date2;
run;
```

### 说明

在讨论本程序中的日期函数之前，我要指出 PROC PRINT 的 ID 语句将 DATE1 和 DATE2 都列为 ID 变量。这样可以在列表的下半部分重复这些值。

间隔函数可能有些令人困惑。请记住，INTCK 函数计算从开始日期到结束日期跨越边界的次数。列表如下：

数据集 PERIOD 的列表

| 日期1 | 日期2 | 月份间隔 | 年份间隔 | 年份差 | 季度间隔 | 下个月 |
|---|---|---|---|---|---|---|
| 01JAN1960 | 15JAN1960 | 0 | 0 | 0.03825 | 0 | 01FEB1960 |
| 02MAR1961 | 18FEB1962 | 11 | 1 | 0.96712 | 4 | 01APR1961 |
| 25DEC2000 | 03JAN2001 | 1 | 1 | 0.02461 | 1 | 01JAN2001 |
| 01FEB2002 | 31MAR2002 | 1 | 0 | 0.15890 | 0 | 01MAR2002 |

| 日期1 | 日期2 | 下一年 | 下一季度 | 六个月后 |
|---|---|---|---|---|
| 01JAN1960 | 15JAN1960 | 01JAN1961 | 01APR1960 | 01JUL1960 |
| 02MAR1961 | 18FEB1962 | 01JAN1962 | 01APR1961 | 01SEP1961 |
| 25DEC2000 | 03JAN2001 | 01JAN2001 | 01JAN2001 | 01JUN2001 |
| 01FEB2002 | 31MAR2002 | 01JAN2003 | 01APR2002 | 01AUG2002 |

## 计算精确年龄

如果您使用的 SAS 版本未修正 YRDIF 函数中可能存在的错误，可以使用以下 SAS 语句精确计算 AGE（由我的朋友 Mike Zdeb 提交）：

```
Age_exact = floor((intck('month',DOB,Date) - (day(Date) < day(DOB))) / 12);
```

## 计算标准节假日日期的函数

函数：HOLIDAY

用途：给定节假日名称和年份，返回 SAS 日期。

语法：HOLIDAY (holiday, year)

holiday 是节假日名称（请参见下方列表）。

year 是表示年份的数值变量或常量。

- 节假日部分列表：
- Christmas 圣诞节（12 月 25 日）
- Columbus 哥伦布日（10 月的第 2 个星期一）
- Easter 复活节星期日
- Fathers 父亲节（6 月的第 3 个星期日）
- Halloween 万圣节
- Labor 劳动节（9 月的第 1 个星期一）
- MLK 马丁·路德·金日（在星期一庆祝）
- Memorial 阵亡将士纪念日（5 月的第 1 个星期一）
- Mothers 母亲节（5 月的第 2 个星期日）
- Newyear 元旦（1 月 1 日）
- Thanksgiving 感恩节（11 月的第 4 个星期四）
- USIndependence 7 月 4 日假期
- USPresidents 总统日（2 月的第 3 个星期一）
- Veterans 退伍军人节（11 月 11 日）
- VeteransUSG 退伍军人节（美国政府）

### 示例

| 函数 | 返回值 |
|---|---|
| HOLIDAY ('Christmas', 2009) | 12/25/2009 (星期五) |
| HOLIDAY ('USIndependence', 2009) | 7/4/2009 (星期六) |
| HOLIDAY ('VeteransUSG', 2009) | 11/11/2009 (星期三) |
| HOLIDAY ('Easter', 2009) | 4/12/2009 (星期日) |
| HOLIDAY ('MLK', 2009) | 1/19/2009 (星期一) |
| HOLIDAY ('Thanksgiving', 2009) | 11/26/2009 (星期四) |

## 程序 4.10：演示 HOLIDAY 函数

```
***Primary function: HOLIDAY;
***Other functions: WEEKDAY(), INTCK;
data salary;
   H1 = holiday('Newyear',2005);
   if weekday(H1) = 1 then H1 = H1 + 2;
   else if weekday(H1) = 1 then H1 = H1 + 1;
   H2 = holiday('MLK',2005);
   H3 = holiday('USPresidents',2005);
   H4 = holiday('Easter',2005)-2;
   array H[4];
   First = '01Jan2005'd; *Saturday;
   Second = '31Mar2005'd; *Thursday;
   Work = intck('weekday',First,Second);
   /* If holiday falls between the First and Second date,
      decrement number of working days */
   do i = 1 to 4;
      if first le H[i] le Second then Work = Work - 1;
   end;
   Salary = 500 * Work;
   format First Second mmddyy10. Salary dollar10.;
   keep First Second Work Salary;
run;
title "Listing of SALARY";
proc print data=SALARY noobs;
run;
```

### 说明

在本程序中，您需要计算 2005 年 1 月 1 日（星期六）和 2005 年 3 月 31 日之间的工作天数。

带有 WEEKDAY 间隔的 INTCK 函数计算从一个日期到另一个日期跨越工作日边界的次数（默认工作日为周一至周五）。

注意：由于起始日期是星期六，您不需要将返回值加 1，因为从周末到周一会跨越一个边界。如果起始日期不是周末，则需要向变量 WORK 加 1。（请参见本章前面关于 2009 年 6 月日历的说明。）

接下来，您需要测试任何节假日（元旦、马丁·路德·金生日、总统日或复活节）是否落在该区间内。此外，由于元旦可能落在一周中的任何一天，您使用 WEEKDAY 函数来测试该节假日是否落在星期六或星期日。如果是，您的公司会给员工放下一个星期一的假。复活节总是在星期日，因此员工会放前一个星期五（圣周五）的假。

创建一个数组来保存四个非工作日。最后，您测试这四个非工作日中的每一个是否落在给定区间内。如果是，则递减由 INTCK 函数计算的工作天数。

以下是列表：

SALARY 的列表

| 开始 | 结束 | 工作天数 | 薪水 |
|---|---|---|---|
| 01/01/2005 | 03/31/2005 | 60 | $30,000 |

## 使用儒略日期的函数

此组函数涉及儒略日期。儒略日期常用于计算机应用程序，表示为两位或四位年份，后跟一年中的三位天数（1 到 365 或 366，如果是闰年）。例如，2003 年 1 月 3 日的儒略记法可以是 2003003 或 03003。2003 年 12 月 31 日（非闰年）可以是 2003365 或 03365。

### 函数：DATEJUL

用途：将儒略日期转换为 SAS 日期。

语法：DATEJUL(jul-date)

jul-date 是表示儒略日期的数值，形式为 dddyy 或 dddyyyy。

### 示例

对于这些示例，JDATE = 1960123。

| 函数 | 返回值 |
| :--- | :--- |
| DATEJUL(1960001) | 0 (01JAN1960 格式化) |
| DATEJUL(2003365) | 16070 (31DEC2003 格式化) |
| DATEJUL(JDATE) | 122 (02MAY1960 格式化) |

请参见程序 4.11。

### 函数：JULDATE

用途：将 SAS 日期转换为儒略日期。

语法：JULDATE (date)

date 是 SAS 日期。

### 示例

对于这些示例，DATE = '31DEC2003'D。

| 函数 | 返回值 |
| :--- | :--- |
| JULDATE(DATE) | 3365 |
| JULDATE('01JAN1960'D) | 60001 |
| JULDATE(122) | 60123 |

请参见程序 4.11。





## 函数：JULDATE7

### 用途
将 SAS 日期转换为七位数的儒略日期。

### 语法
JULDATE7 (date)

date 是 SAS 日期。

### 示例

对于这些示例，DATE = '31DEC2003'D。

| 函数 | 返回值 |
|---|---|
| JULDATE7(DATE) | 2003365 |
| JULDATE7('01JAN1960'D) | 1960001 |
| JULDATE7(122) | 1960123 |

## 程序 4.11：演示三个儒略日期函数

```
**Primary functions: DATEJUL, JULDATE, and JULDATE7.;
**Note: option YEARCUTOFF set to 1920;
options yearcutoff = 1920;
data julian;
   input Date : date9. Jdate;
   Jdate_to_sas = datejul(Jdate);
   Sas_to_Jdate = juldate(Date);
   Sas_to_date7 = juldate7(Date);
   format Jdate_to_sas date9.;
   datalines;
01JAN1960 2003365
15MAY1901 1905001
21OCT1946 5001
;
title "Listing of Data Set JULIAN";
proc print data=julian noobs;
   var Date Sas_to_Jdate Sas_to_jdate7 Jdate Jdate_to_sas;
run;
```

## 说明

重要的是要认识到，没有四位年份的儒略日期将根据 YEARCUTOFF 系统选项的值转换为 SAS 日期。为避免任何问题，最好使用七位数的儒略日期。列表如下所示：

| Date | Sas_to_Jdate | Sas_to_jdate7 | Jdate | Jdate_to_sas |
|---|---|---|---|---|
| 01/01/1960 | 60001 | 1960001 | 2003365 | 12/31/2003 |
| 05/15/1901 | 1901135 | 1901135 | 1905001 | 01/01/1905 |
| 10/21/1946 | 46294 | 1946294 | 5001 | 01/01/2005 |

## 第 5 章

### 数组函数

- 简介 219
- DIM 219
- HBOUND 223
- LBOUND 223

### 简介

虽然只有三个数组函数，但如果您在程序中使用数组，很可能需要使用其中一些或全部函数。它们都用于确定 SAS 数组中的元素个数，或其上界和下界。

### 函数：DIM

定义数组时，可以在数组名后的括号中（或方括号或花括号中）输入数组的元素个数，也可以使用星号 (*) 来表示不关心元素个数（也许您是“计数有障碍”）。当变量列表很长，或使用 _数值型_ 或 _字符型_ 等关键字代替变量列表时，SAS 程序员经常使用星号代替数组元素个数。但是，当您想要使用 DO 循环处理数组的所有元素时，需要知道元素个数。这时 DIM 函数就很有用了。它以数组名为参数，返回数组中的元素个数。

**用途：** 确定数组中的元素个数。

**语法：** DIM(array-name<,dimension>)
或
DIMn(array-name)，其中 n 是多维数组的一个维度
array-name 是要确定其元素个数的 SAS 数组的名称。

### 示例

对于这些示例，定义了四个数组，如下所示：

```
ARRAY ONE[*] X1-X3;
ARRAY TWO[3:6] A1 A2 A3 A4;
ARRAY THREE[2, 3] X1-X6;
ARRAY MULT (5, 3) M1-M15;
```

| 函数 | 返回值 |
|---|---|
| DIM (ONE) | 3 |
| DIM (TWO) | 4 |
| DIM (THREE) | 2（第 1 维的元素个数） |
| DIM (MULT) | 5（第 1 维的元素个数） |
| DIM (MULT, 2) | 3（第 2 维的元素个数） |
| DIM2 (MULT) | 3（第 2 维的元素个数） |

## 程序 5.1：将所有数值为 999 的项设置为缺失值，并将所有字符值为 'NA' 的项设置为缺失值

```
***Primary function: DIM;
***Other function: UPCASE;

data mixed;
   input X1-X5 A $ B $ Y Z;
datalines;
1 2 3 4 5 A B 6 7
2 999 6 5 3 NA C 999 10
5 4 3 2 1 na B 999 999
;
data array_1;
   set mixed;
   array nums{*} _numeric_;
   array chars{*} _character_;
   do i = 1 to dim(nums);
      if nums[i] = 999 then nums[i] = .;
   end;

   do i = 1 to dim(chars);
      if upcase(chars(i)) = 'NA' then chars(i) = ' ';
   end;
   drop i;
run;

title "Listing of Data Set ARRAY_1";
proc print data=array_1 nobs;
run;
```

## 说明

该程序的关键在于两个关键字 _数值型_ 和 _字符型_。它们分别指 DATA 步中此时定义的所有数值变量和字符变量。由于两个 ARRAY 语句位于 SET 语句之后，_数值型_ 关键字将代表 MIXED 数据集中的所有数值变量。同样，_字符型_ 将代表 MIXED 数据集中的所有字符变量。（请记住，数组必须全部由字符变量或全部由数值变量组成。）请注意，如果将这两个 ARRAY 语句放在 SET 语句之前，则这两个数组将没有元素。由于星号 (*) 用于表示两个数组中的元素个数（因为获取这些数字可能不方便，或者这些数字可能会发生变化），因此使用 DIM 函数来确定这个数字非常方便。

第一个 DO 循环从 1 开始，到 MIXED 数据集中的数值变量个数结束。在循环内部，检查值是否等于 999，如果是，则将值设置为 SAS 缺失值。同样，下一个 DO 循环从 1 开始，到数据集 MIXED 中的字符变量个数结束。请注意使用 UPCASE 函数将任何小写值转换为大写值。这样，任何大写或小写的 'NA' 都将被设置为缺失值。以下是数据集 ARRAY_1 的列表：

| X1 | X2 | X3 | X4 | X5 | A | B | Y | Z |
|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 3 | 4 | 5 | A | b | 6 | 7 |
| 2 | . | 6 | 5 | 3 | C | . | . | 10 |
| 5 | 4 | 3 | 2 | 1 | B | . | . | . |

## 程序 5.2：创建一个宏来计算并打印 SAS 数据集中数值变量和字符变量的个数

```
***Primary function: DIM;
%macro count(Dsn= /*Data set name */);
    title "*** statistics for data set &dsn ***";
    data _null_;
    if 0 then set &Dsn;
    array nums{*} _numeric_;
    array chars{*} _character_;
    n_nums = dim(nums);
    n_chars = dim(chars);
    file print;
    put / "There are " n_nums variables and "
    n_chars "character variables";
    stop;
    run;
%mend count;
```

## 说明

该宏使用了一个有趣的技巧来确定 SAS 数据集中数值变量和字符变量的个数——即外观奇怪的条件 SET 语句。SET 语句位于一个永远为假的 IF 语句（IF 0）之后，因此永远不会读取数据值。您可能认为这样的语句不会产生任何有用的结果。但是，在编译阶段，SAS 会执行某些操作，其中之一是对 SET 语句中列出的数据集中的数值变量和字符变量列表进行求值。（经验丰富的 SAS 程序员经常使用条件 SET 语句的技巧，通过在 SET 语句中使用 NOBS= 选项来确定 SAS 数据集中的观测值个数。）因此，尽管 SET 语句在执行阶段永远不会被执行，但由 _数值型_ 和 _字符型_ 关键字定义的两个数组已被正确赋值，DIM 函数确定了这两个数组中各自的元素个数。要测试此宏，可以这样调用它：

```
%COUNT(Dsn=array_1)
```

结果如下所示：

```
*** statistics for data set array_1 ***
There are 7 numeric variables and 2 character variables
```

## 将 DIM 函数用于多维数组

将 DIM 函数与多维数组一起使用时，有两种选择：

首先，可以将要检查的维度编号附加到函数名上。例如，可以使用 DIM2(array-name) 来确定数组中第二个维度的元素个数。

其次，可以将数组维度作为 DIM 函数的第二个参数输入。例如，可以使用 DIM(Mult, 2) 来确定数组中第二个维度的元素个数。

## 函数：HBOUND 和 LBOUND

### 用途：
确定数组的下界和上界，前提是数组边界不从 1 到 n。

### 语法：
HBOUND(array-name) 或 LBOUND(array-name)

array-name 是之前定义的任何 SAS 数组的名称。

当从数字 1（默认值）开始为数组编制索引时，DIM 函数工作正常。但是，如果您显式将下标设置为从 1 以外的数字开始（在数组名后的括号中使用冒号分隔数组的下界和上界），则 HBOUND 和 LBOUND 函数非常有用。请记住，DIM 函数返回的是元素个数，而不是上界。

## 程序 5.3：确定数组的下界和上界，其中数组边界不从 1 开始

```
***Primary functions: LBOUND and HBOUND;
data array_2;
   array Income[1990:1995] Income1990-Income1995;
   array Tax[1990:1995] Tax1990-Tax1995;
   array Income1990 - Income1995;
   Input Income _temporary_ to hbound(Income);
   Go To Lbound(Income) to hbound(Income);
      Tax[Year] = .25 * Income[year];
   end;
   format Income : Tax: dollar8.;
   drop Year;
```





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

### 截断函数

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





## 示例

对于这些示例，X = 5，Y = .，Z = 7，X1 = 1，X2 = 2，X3 = 3，X4 = 。

| 函数 | 返回值 |
|---|---|
| NMISS(X,Y,Z) | 1 |
| NMISS(OF X1-X4) | 1 |
| NMISS(10,20,. ,30,40,50) | 1 |
| NMISS(OF X1-X4,Y,Z) | 2 |

## 程序 7.2：仅在没有缺失值时计算变量列表的 SUM 和 MEAN

```
***Primary functions: NMISS, MEAN and SUM
***Other function: N;
data nomiss;
   input X1-X3 Y Z;
   if nmiss(of X1-X3,Y,Z) eq 0 then do;
   ***An alternative statement is:
   if n(of X1-X3,Y,Z) eq 5 then do;
   Sum_vars = sum(of X1-X3,Y,Z);
   Average = mean(of X1-X3,Y,Z);
   end;
datalines;
1 2 3 4 5
9 . 8 7 6
8 8 8 8 8
;
title "Listing of Data Set NOMISS";
proc print data=nomiss nobs;
run;
```

## 说明

在此示例中，您希望仅在变量列表中没有缺失值时计算 SUM 和 MEAN。如果 NMISS 函数返回 0，则表示您的数值列表中没有缺失值，您可以计算这些数值的总和和平均值。如果存在任何缺失值，NMISS 将大于 0，SUM_VARS 和 AVERAGE 的值将保持缺失。或者，您可以使用常规赋值语句来计算 SUM 和 MEAN，但如果变量列表很长，这可能会很繁琐。接下来显示了数据集 NOMISS 的列表：

| X1 | X2 | X3 | Y | Z | Sum_vars | Average |
|---|---|---|---|---|---|---|
| 1 | 2 | 3 | 4 | 5 | 15 | 3 |
| 9 | . | 8 | 7 | 6 | . | . |
| 8 | 8 | 8 | 8 | 8 | 40 | 8 |

## 计算总和、平均值和中位数的函数

### 函数：MEAN

**用途：** 计算数值列表中非缺失值的平均值（平均数）。

**语法：** MEAN (<of> numeric-values)

numeric-values 可以是数值列表（数值变量或数字），用逗号分隔，也可以是 BASE_n-BASE_m 形式的变量列表（例如 X1-X5）。如果使用后一种样式，必须在列表前放置单词 "of"。请注意，此函数仅计算列表中非缺失值的平均值。如果列表中的所有数值均为缺失值，则结果为缺失值。

## 示例

对于这些示例，X = 5，Y = .，Z = 7，X1 = 1，X2 = 2，X3 = 3，X4 = 。

| 函数 | 返回值 |
|---|---|
| MEAN (X, Y, Z) | 6 |
| MEAN (OF X1-X4) | 2 |
| MEAN (10, 20, ., ., 30, 40, 50) | 30 |
| MEAN (OF X1-X4, Y, Z) | 3.25 |

有关示例，请参见程序 7.3。

### 函数：MEDIAN

**用途：** 计算数值列表中非缺失值的中位数。

**语法：** MEDIAN (<of> numeric-values)

numeric-values 可以是数值列表（数值变量或数字），用逗号分隔，也可以是 BASE_n-BASE_m 形式的变量列表（例如 X1-X5）。如果使用后一种样式，必须在列表前放置单词 "of"。请注意，此函数仅计算列表中非缺失值的中位数。如果列表中的所有数值均为缺失值，则结果为缺失值。

## 示例

对于这些示例，X = 5，Y = .，Z = 7，X1 = 1，X2 = 2，X3 = 3，X4 = 。

| 函数 | 返回值 |
|---|---|
| MEDIAN (X, Y, Z) | 6 |
| MEDIAN (OF X1-X4) | 2 |
| MEDIAN (10, 20, ., ., 30, 40, 50) | 30 |
| MEDIAN (OF X1-X4, Y, Z) | 2.5 |

有关示例，请参见程序 7.3。

### 函数：SUM

**用途：** 计算数值列表中非缺失值的总和。

**语法：** SUM (<of> numeric-values)

numeric-values 可以是数值列表（数值变量或数字），用逗号分隔，也可以是 BASE_n-BASE_m 形式的变量列表（例如 X1-X5）。如果使用后一种样式，必须在列表前放置单词 "of"。请注意，此函数仅计算列表中非缺失值的总和。如果列表中的所有数值均为缺失值，则结果为缺失值。一个有用的技巧是，如果希望在所有值均为缺失时函数返回 0，可以在数值列表中添加一个 0。例如：TOTAL = SUM(0, OF COST1-COST5)。

## 示例

对于这些示例，X = 5，Y = .，Z = 7，X1 = 1，X2 = 2，X3 = 3，X4 = 。

| 函数 | 返回值 |
| :--- | :--- |
| SUM(X,Y,Z) | 12 |
| SUM(OF X1-X4) | 6 |
| SUM(10,20,. ,30,40,50) | 150 |
| SUM(0,Y,X4) | 0 |

## 程序 7.3：仅在至少有六个非缺失值时计算八个变量的平均值、中位数和总和

```
***Primary functions: N, MEAN, MEDIAN, SUM;

data score;
   input #1 (Item1-Item8) (1.);
   if n(of Item1-Item8) ge 6 then do;
      Mean = mean(of Item1-Item8);
      Median = median(of Item1-Item8);
      Sum = sum(of Item1-Item8);
   end;

datalines;
12345678
1.3.5678
1....5678
1.....5678
. . . . . . . .

title "Listing of SCORE";
proc print data=score noobs;
run;
```

## 说明

N 函数与多个描述性统计函数的组合特别有用。由于 MEAN、MEDIAN 和 SUM 函数会忽略缺失值，您可能希望使用 N 函数来确定在进行计算之前是否存在最小数量的值。在前面的程序中，仅当非缺失值的数量为六个或更多时，才会计算平均值、中位数和总和。以下是生成的数据集的列表。请注意，第三个观测值中的平均值、中位数和总和具有缺失值。

```
Listing of SCORE
Item1 Item2 Item3 Item4 Item5 Item6 Item7 Item8 Mean Median Sum
1 2 3 4 5 6 7 8 4.5 4.5 36
1 . 3 . 5 6 7 8 5.0 5.5 30
1 . . . 5 6 7 8 . . .
```

## 计算数据值分布或离散程度的函数

### 函数：RANGE

**用途：** 计算数值列表中范围（最高值和最低值之间的距离）。

**语法：** `RANGE (<of> numeric-values)`

`numeric-values` 可以是数值列表（数值变量或数字），用逗号分隔，也可以是 `BASEn-BASEm` 形式的变量列表（例如 X1-X5）。如果使用后一种样式，必须在列表前放置单词 "of"。这样做的原因是，如果没有单词 "of"，SAS 会将 X1-X5 这样的列表解释为 X1 的值减去 X5 的值。

## 示例

对于这些示例，X = 5，Y = .，Z = 7，X1 = 1，X2 = 2，X3 = 3，X4 = 。

| 函数 | 返回值 |
|---|---|
| RANGE (X,Y,Z) | 2 |
| RANGE (OF X1-X4) | 2 |
| RANGE (10, 20, ., 30, 40, 50) | 40 |
| RANGE (OF X1-X4,Y,Z) | 6 |

有关示例，请参见程序 7.4。

### 函数：IQR

**用途：** 计算数值列表中四分位距（第 25 个百分位数和第 75 个百分位数之间的距离）。

**语法：** IQR (<of> numeric-values)

numeric-values 可以是数值列表（数值变量或数字），用逗号分隔，也可以是 BASE_n-BASE_m 形式的变量列表（例如 X1-X5）。如果使用后一种样式，必须在列表前放置单词 "of"。这样做的原因是，如果没有单词 "of"，SAS 会将 X1-X5 这样的列表解释为 X1 的值减去 X5 的值。

## 示例

对于这些示例，X = 5，Y = .，Z = 7，X1 = 1，X2 = 2，X3 = 3，X4 = 。

| 函数 | 返回值 |
|---|---|
| IQR (X, Y, Z) | 2 |
| IQR (OF X1-X4) | 2 |
| IQR (10, 20, ., ., 30, 40, 50) | 20 |
| IQR (OF X1-X4, Y, Z) | 3.5 |

有关示例，请参见程序 7.4。

### 函数：STD

**用途：** 计算单个观测值中一系列变量的标准偏差。

**语法：** STD (<of> numeric-values)

numeric-values 可以是数值列表（数值变量或数字），用逗号分隔，也可以是 BASE_n-BASE_m 形式的变量列表（例如 X1-X5）。如果使用后一种样式，必须在列表前放置单词 "of"。请注意，此函数仅使用列表中的非缺失值计算标准偏差。如果列表中非缺失值少于两个，则结果为缺失值。

## 示例

对于这些示例，X = 5，Y = .，Z = 7，X1 = 1，X2 = 2，X3 = .，X4 = 。

| 函数 | 返回值 |
|---|---|
| STD(X,Y,Z) | 1.414 |
| STD(OF X1-X4) | 1 |
| STD(10, 20, ., 30, 40, 50) | 15.811 |
| STD(OF X1-X4, Y, Z) | 2.630 |

## 程序 7.4：为每个主题计算范围、四分位距和标准偏差

```
***Primary functions: RANGE, IQR, and STD;
data home_on_the_range;
   input Subject X1-X10;
   Range = range(of X1-X10);
   IQR = iqr(of X1-X10);
   SD = std(of X1-X10);
datalines;
1 1 2 3 4 5 6 7 8 9 10
2 9 7 4 1 5 0 . 2 7 4
3 1 3 5 7 9 11 13 15 20 100
;
title "Listing of Data Set HOME_ON_THE_RANGE";
proc print data=home_on_the_range;
   id Subject;
run;
```

## 说明

此程序为每个主题计算范围（RANGE）、四分位距（IQR）和样本标准偏差（STD）。请注意，这三个范围措施之间的差异差异很大，尤其是当数据中存在异常值时，如主题三（值为 100）。在这种情况下，包含异常值会极大地膨胀范围和标准偏差，但对 IQR 没有影响。注意：如果将值 100 替换为 1000，IQR 将不会改变。





| 主题 | X1 | X2 | X3 | X4 | X5 | X6 | X7 | X8 | X9 | X10 | 范围 | 四分位距 | 标准差 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 9 | 5 | 3.0277 |
| 2 | 9 | 7 | 4 | 1 | 15 | 0 | . | 2 | 7 | 4 | 15 | 5 | 4.6667 |
| 3 | 1 | 3 | 5 | 7 | 9 | 11 | 13 | 15 | 20 | 100 | 99 | 10 | 29.2392 |

## 决定数据值排序的函数

### 函数：MIN

**用途：** 确定数值列表中最小的非缺失值。

**语法：** `MIN(<of> numeric-values)`

numeric-values 是数值列表（数值变量或数字），用逗号分隔，或形如 BASE_n-BASE_m 的变量列表（例如 X1-X5）。如果使用后一种样式，必须在列表前放置单词 "of"。

如果所有参数均为缺失值，该函数将返回缺失值。

### 示例

对于这些示例，X = 5，Y = .，Z = 7，X1 = 1，X2 = 2，X3 = 3，X4 = 。

| 函数 | 返回值 |
|---|---|
| MIN(X, Y, Z) | 5 |
| MIN (OF X1-X4) | 1 |
| MIN (10, 20, . , 30, 40, 50) | 10 |
| MIN (OF X1-X4, Y, Z) | 1 |

示例请参见程序 7.5。

### 函数：MAX

用途：确定数值列表中最大的非缺失值。

语法：MAX (<of> numeric-values)

numeric-values 是数值列表（数值变量或数字），用逗号分隔，或形如 BASE_n-BASE_m 的变量列表（例如 X1-X5）。如果使用后一种样式，必须在列表前放置单词 "of"。

如果所有参数均为缺失值，该函数将返回缺失值。

### 示例

对于这些示例，X = 5，Y = .，Z = 7，X1 = 1，X2 = 2，X3 = 3，X4 = 。

| 函数 | 返回值 |
|---|---|
| MAX (X,Y,Z) | 7 |
| MAX (OF X1-X4) | 3 |
| MAX (10, 20, ., ., 30, 40, 50) | 50 |
| MAX (OF X1-X4,Y,Z) | 7 |

### 程序 7.5：读取每小时温度并确定每日最低和最高温度的程序

```
***Primary functions: MIN and MAX;

data min_max_temp;
   informat Date mmddyy10.;
   input Date;
   input Temp1-Temp24;
   Min_temp = min(of Temp1-Temp24);
   Max_temp = max(of Temp1-Temp24);
   keep Min_temp Max_temp Date;
   format Date mmddyy10.;
datalines;
05/31/2002
38 38 39 40 41 42 55 58 60 60 59 62 66 70 75 77 60 59 58 57 54 52 51 50
05/02/2002
41 39 40 41 46 57 59 63 . 59 62 64 72 79 80 78 62 62 62 60 50 55 55
;
```

### 说明

此处，您拥有当天每小时的温度，并希望确定当天的最小值和最大值。请注意，第二个日期中的一个缺失值不会导致最小值或最大值为缺失值。以下是输出列表：

数据集 MIN_MAX_TEMP 的列表

| 日期 | 最低温度 | 最高温度 |
|---|---|---|
| 05/01/2002 | 38 | 77 |
| 05/02/2002 | 36 | 80 |

### 关于 SMALLEST 和 LARGEST 函数的一句话

这些函数与本章中描述的其他函数有些不同。给定一个变量列表，这些函数可以返回列表中第 n 大或第 n 小值的值。这些函数可以被视为 MIN 和 MAX 的广义版本。这两个函数在计算中都忽略缺失值（MIN 和 MAX 也是如此）。

### 函数：SMALLEST

**用途：** 确定数值列表中第 n 小值的值。此排序忽略缺失值。

**语法：** `SMALLEST (N, <of> numeric-values)`

N 是 1 到列表中数值最大数量之间的数字。如果 N 大于值的数量，函数将返回缺失值，并向 SAS 日志写入错误。如果 N 小于值的数量但大于非缺失值的数量，函数将返回缺失值，但不会向 SAS 日志写入错误。

`numeric-values` 是数值列表（数值变量或数字），用逗号分隔，或形如 BASE_n-BASE_m 的变量列表（例如 X1–X5）。如果使用后一种样式，必须在列表前放置单词 "of"。

> 注意：SMALLEST (1, numeric-values) 等效于 MIN(numeric-values)。

### 示例

对于这些示例，X = 5，Y = .，Z = 7，X1 = 1，X2 = 2，X3 = 3，X4 = 。

| 函数 | 返回值 |
|---|---|
| SMALLEST (1, X, Y, Z) | 5 |
| SMALLEST (2, X, Y, Z) | 7 |
| SMALLEST (3, X, Y, Z) | . (缺失值) |
| SMALLEST (3, OF X1-X4) | 3 |
| SMALLEST (1, 10, 20, ., ., 30, 40, 50) | 10 |

### 程序 7.6：计算每位球员的三个最低高尔夫得分（使用 SMALLEST 函数）

```
***Primary function: SMALLEST;
data golf;
   infile datalines missover;
   input ID $ Score1-Score8;
   Lowest = smallest(1 , of Score1-Score8);
   Next_lowest = smallest(2, of Score1-Score8);
   Third_lowest = smallest(3, of Score1-Score8);
datalines;
001 100 98 . 96 93
002 90 87 99 103 106 110
003 110 120
;
title "Listing of Data Set GOLF";
proc print data=golf noobs heading=h;
run;
```

### 说明

首先，简要说明 INFILE 语句。由于数据值跟随 DATALINES 语句，因此在 INFILE 语句中使用特殊文件引用 DATALINES，以便您可以使用 MISSOVER 选项。需要该选项是因为一些数据行包含少于八个得分。

接下来，使用 SMALLEST 函数提取三个最低的非缺失得分。列表如下：

| ID | Score1 | Score2 | Score3 | Score4 | Score5 | Score6 | Score7 | Score8 | Lowest | Next_lowest | Third_lowest |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 001 | 100 | 98 | . | . | 96 | 93 | . | . | 93 | 96 | 98 |
| 002 | 90 | 5 | 7 | 99 | 103 | 106 | 110 | . | 5 | 7 | 90 |
| 003 | 110 | 120 | . | . | . | . | . | . | 110 | 120 | . |

### 函数：LARGEST

用途：确定数值列表中第 n 个最高值的值。此排序忽略缺失值。

语法：LARGEST (N, <of> numeric-values)

N 是 1 到列表中数值最大数量之间的数字。如果 N 大于值的数量，函数将返回缺失值，并向 SAS 日志写入错误。如果 N 小于值的数量但大于非缺失值的数量，函数将返回缺失值，但不会向 SAS 日志写入错误。

numeric-values 是数值列表（数值变量或数字），用逗号分隔，或形如 BASE_n-BASE_m 的变量列表（例如 X1–X5）。如果使用后一种样式，必须在列表前放置单词 "of"。

注意：LARGEST(1, numeric-values) 等效于 MAX(numeric-values)。

### 示例

对于这些示例，X = 5，Y = .，Z = 7，X1 = 1，X2 = 2，X3 = 3，X4 = 。

| 函数 | 返回值 |
|---|---|
| LARGEST(1,X,Y,Z) | 7 |
| LARGEST (2, X,Y,Z) | 5 |
| LARGEST (3, X,Y,Z) | . (缺失值) |
| LARGEST (3, OF X1-X4) | 1 |
| LARGEST (1, 10, 20, ., ., 30, 40, 50) | 50 |

### 程序 7.7：根据五个最高分计算成绩

```
***Primary function: LARGEST, N;

***This program will compute a grade based on the 5 highest
(out of 9) scores.  If there are fewer than 5 non-missing scores,
a missing value will be returned;

data high_5;
   input Score1-Score9;
   array Score[9];
   if n(of Score1-Score9) lt 5 then return;
   Sum = 0;
   do i = 1 to 5;
      Sum = Sum + largest(i,of Score1-Score9);
   end;
   Grade = Sum / 5;
   drop i;
datalines;
90 100 89 88 10 . . 29 77
. . . . 100 99 98 97
10 20 30 40 50 60 70 80 90
;
title "Listing of Data Set HIGH_5";
proc print data=high_5 noobs;
run;
```

### 说明

此处使用 LARGEST 函数来选择五个最高分。如果非缺失得分少于五个，GRADE 将为缺失值。以下 HIGH_5 的列表明示该程序按预期工作：

| Score1 | Score2 | Score3 | Score4 | Score5 | Score6 | Score7 | Score8 | Score9 | Sum | Grade |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 90 | 100 | 89 | 88 | 10 | . | . | 29 | 77 | 444 | 88.8 |
| . | . | . | . | . | 100 | 99 | 98 | 97 | . | . |
| 10 | 20 | 30 | 40 | 50 | 60 | 70 | 80 | 90 | 350 | 70 |

## 丢弃一个或多个最低分后对测试分数求平均值的宏

为本书中的任何教师，我包含了我自己的一个宏，用于对任意数量的测试分数求平均值，其中从计算中丢弃最低分或多个最低分。当学生参加的测验少于最低数量时，此程序不会给学生零分。相反，它计算实际参加的测验数量的平均值。您可能希望修改此程序，以惩罚参加少于最低数量测验的学生。我认为，如果在一两次考试中得分不佳，丢弃最低分的做法有助于保持学生的积极性。

请注意，使用 SAS 9.2 时，CALL SORTN 例程使此问题更加简单（参见程序 3.1）。

### 程序 7.8：计算 n 个分数平均值的宏，其中丢弃最低的 m 个分数

```
***Primary functions: N, MIN, LARGEST;
*
| Macro: DROP_N
| Purpose: Takes the average of "n" scores by dropping the
| lowest "m" scores from the calculation.
| Arguments: The data set variable name holding scores
| Base Base variable name
| N Total number of scores
| n_drop Number of scores to drop
| Vname The name of the variable to hold the
| average
| Note: The average variable is added to the original
| data set.
Example: %macro drop_n(Roster=,
Quiz=,
N=12,
N_drop=2,
Vname=Average);
;
```



%macro drop_n(Dsn=, Base=, N=, N_drop=, Varname=);
data &Dsn;
set &Dsn;
N_of_scores = n(of &Base.1-&Base&N);
Min = min(N_of_scores,%eval(&N - &N_drop));
Sum = 0;
do i = 1 to Min;
   Sum = Sum + largest(i,of &Base.1-&Base&N);
end;
Varname = Sum / Min;
* replace min with %eval(&N - &N_drop) to penalize
students taking fewer than the minimum number of quizzes;
drop i N_of_scores Sum Min;
run;
%mend drop_n;

## 说明

与本书中的其他宏一样，此处仅提供简要说明。N 函数用于确定非缺失测验分数的数量。MIN 函数用于确定平均值计算中包含的测验数量：要么是测验总数减去要丢弃的数量，要么是非缺失测验分数的数量，取两者中较小者。LARGEST 函数的第一个参数是第 n 大的值。假设共有 9 次测验，且你想丢弃两个最低分。如果学生参加了全部 9 次，则 9 和 7 的最小值为 7，DO 循环将累加 7 个最高分。如果学生参加了 8 次测验，DO 循环同样累加 7 个最高分（因此只丢弃一个分数）。最后，对于参加 7 次或更少测验的任何学生，平均分仅为所有参加测验的平均分。

> 注意：若要在学生参加的测验少于最低要求次数时给予零分，只需将 VARNAME 语句的分母由 MIN 替换为 %EVAL (&N - &N_DROP) 即可。

要测试此宏，请使用以下简短的 DATA 步骤创建 SAS 数据集（ROSTER）。然后调用该宏，使用 9 次测验成绩进行计算。在此示例中，将丢弃最低的 2 次测验成绩。

```
data roster;
   input ID Quiz1-Quiz9;
   datalines;
1 6 7 8 9 8 7 6 7 8
2 6 8 8 8 8 8 8 8 .
3 7 8 9 . . . . . .
4 9 9 1 9 9 9 9 . .
;
```

计算测验平均分（丢弃最低 2 次得分）的调用序列为：

```
%drop_n(Dsn=roster, Base=Quiz, N=9, N_drop=2, Varname=Quiz_ave)
```

最后，使用 PRINT 过程列出 ROSTER 数据集的内容，现在包含新变量 QUIZ_AVE。

```
title1 "Listing of Data Set QUIZ";
title2 "After running macro DROP_N";
proc print data=roster noobs;
run;
```

| ID | Quiz1 | Quiz2 | Quiz3 | Quiz4 | Quiz5 | Quiz6 | Quiz7 | Quiz8 | Quiz9 | Quiz_ave |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 6 | 7 | 8 | 9 | 8 | 7 | 6 | 7 | 8 | 7.71429 |
| 2 | 6 | 8 | 8 | 8 | 8 | 8 | 8 | 8 | . | 8.00000 |
| 3 | 7 | 8 | 9 | . | . | . | . | . | . | 8.00000 |
| 4 | 9 | 9 | 1 | 9 | 9 | 9 | . | . | . | 7.85714 |

## 函数：PCTL

### 目的：

确定变量列表中对应于给定百分位数的值。例如，在第 25 个百分位数时，四分之一的分数将低于此值。此排序忽略缺失值。PCTLN 函数使用 SAS 标准的第五个定义来计算百分位数。默认值（PCTL）为定义五。在实践中，定义之间的差异在列表中的值较少且存在相同值时更为明显。

### 语法：PCTL<n>(percentile, <of> numeric-values)

n 是百分位数定义（1 到 5）。如果省略 n，则使用定义五。

percentile 是 0 到 100 之间的数字，指定要返回的百分位数。

numeric-values 可以是数值列表（数值变量或数字），用逗号分隔，也可以是 BASEm-n 形式的变量列表（例如，X1-X5）。如果使用后一种样式，必须在列表前放置单词 "of"。

### 示例

对于这些示例，X1=10, X2=12, X3=15, X4=17, X5=20, 且 X6=。

| 函数 | 返回值 |
|---|---|
| PCTL(20, OF X1-X6) | 11 |
| PCTL2(20, OF X1-X6) | 10 |
| PCTL(75, 3,5,4,6,5,7,6,8,7,8,...) | 7 |

### 程序 7.9：使用 PCTL 函数确定一组值中的第 25、50 和 75 个百分位数

```
***Primary function: PCTL
***Other functions: RAND;
***Generate data set for testing;
data temperatures;
   array T[24]; ****temperature for each hour;
   do Day = 1 to 5;
      ***T values normally distributed with mean = 70 and
      standard deviation = 10;
      do Hour = 1 to 24;
         T[Hour] = rand('normal',70,10);
      end;
      output;
   end;
   keep T1-T24 Day;
run;
```

```
data percentile;
   set temperatures;
   P25 = pctl(25, of T1-T24) ;
   P50 = pctl(50, of T1-T24) ;
   P75 = pctl(75, of T1-T24) ;
   IQR = p75 - p25;
   label P25 = "25th Percentile"
         P50 = "Median"
         P75 = "75th Percentile"
         IQR = "Inter-quartile range";
run;

title "Listing of Data Set PERCENTILE";
proc print data=percentile nobs label;
   id Day;
   var P25 P50 P75 IQR;
run;
```

### 说明

第一个 DATA 步骤为五天中的每一天创建包含 24 个温度值的测试数据集。下一个 DATA 步骤计算第 25、50（中位数）和 75 个百分位数，以及第 25 和 75 个百分位数之间的差值，即四分位距（IQR）。

| 天 | 第 25 个百分位数 | 中位数 | 第 75 个百分位数 | 四分位距 |
|---|---|---|---|---|
| 1 | 66.2169 | 73.6732 | 80.1367 | 13.9198 |
| 2 | 64.8195 | 72.4530 | 76.5298 | 11.7103 |
| 3 | 65.7105 | 70.0485 | 75.2977 | 9.5872 |
| 4 | 63.1399 | 69.7068 | 75.5965 | 12.4565 |
| 5 | 65.1751 | 68.2329 | 79.8730 | 14.6979 |

## 函数：ORDINAL

此函数与本章前面描述的函数有些不同。给定一组数值，此函数可以返回第 n 个最小值的值。与 MIN、MAX、LARGEST 和 SMALLEST 函数不同，ORDINAL 函数在其计算中包含缺失值。

### 目的：

确定数值列表中第 n 个最小值的值。此排序包含缺失值。

### 语法：ORDINAL(ordinality, <of> numeric-values)

ordinality 是 1 到列表中数值最大数量之间的数字。

numeric-values 可以是数值列表（数值变量或数字），用逗号分隔，也可以是 BASEm-n 形式的变量列表（例如，X1-X5）。如果使用后一种样式，必须在列表前放置单词 "of"。

### 示例

对于这些示例，X = 5, Y = ., Z = 7, X1 = 1, X2 = 2, X3 = 3, X4 = 。

| 函数 | 返回值 |
|---|---|
| ORDINAL(1, X, Y, Z) | .（缺失值） |
| ORDINAL(2, X, Y, Z) | 5 |
| ORDINAL(3, X, Y, Z) | 7 |
| ORDINAL(3, OF X1-X4) | 2 |
| ORDINAL(1, 10,20, . , 30,40,50) | .（缺失值） |

### 程序 7.10：根据参加的测验数量，计算不丢弃、丢弃一个或丢弃两个最低测验得分的测验成绩的程序

```
***Primary function: ORDINAL
***Other functions: N, MEAN, and SUM;
data quiz_ave;
   input ID $ Quiz1-Quiz9;
   N_of_quizzes = n(of Quiz1-Quiz9);
   if N_of_quizzes = 9 then
      Quiz_ave = (sum(of Quiz1-Quiz9) -
         ordinal(1,of Quiz1-Quiz9) -
         ordinal(2,of Quiz1-Quiz9))/7;
   else if N_of_quizzes = 8 then
      Quiz_ave = (sum(of quiz1-quiz9) - ordinal(2,of Quiz1-Quiz9))/7;
   else Quiz_ave = mean(of Quiz1-Quiz9);
datalines;
001 6 7 8 9 8 7 6 7 8
002 6 8 9 8 8 8 8 8 .
003 7 8 9 . . . . . .
004 9 9 1 . . 9 9 . .
;
title "Listing of Data Set QUIZ_AVE";
proc print data=quiz_ave noobs heading=h;
run;
```

### 说明

在讨论此程序之前，我应该指出 CALL SORTN 例程使此问题变得非常简单（参见程序 3.1）。此外，LARGEST 函数也能提供更简单的解决方案。然而，我决定包含这个更复杂的程序，以演示如何使用 ORDINAL 函数。

此示例是为我在新泽西州医学与牙科大学公共卫生学院教授的一门课程开发的成绩计算而设计的。我的生物统计学课程学生每周参加测验。如果他们参加了所有测验，我会丢弃两个最低分。如果他们错过一次测验，则可以丢弃最低分。如果错过两次或更多测验，则不丢弃任何分数。使用 ORDINAL 函数极大地帮助解决了此问题。术语 ORDINAL (1, OF QUIZ1-QUIZ9) 返回最低（或缺失）的测验得分，而语句 ORDINAL (2, OF QUIZ1-QUIZ9) 返回第二低的测验得分（包括缺失值）。

因此，如果参加了全部 9 次测验，则测验平均分为所有 9 个得分的总和减去两个最低分，再除以 7。如果只参加了 8 次测验，则从总和中减去第二低的测验得分（在这种情况下，ORDINAL (1, OF QUIZ1-QUIZ9) 的值将为缺失值），再除以 7。最后，如果非缺失测验得分的数量不是 8 或 9，则使用 MEAN 函数计算非缺失测验得分的平均值。您可以查看以下列表，以验证此程序按预期工作：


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




## 解释

由于每组值都位于单个观测值中，SAS自动变量_N_允许您确定正在读取的是第一行还是第二行数据。三个描述性统计函数N、MEAN和STD分别计算非缺失值的数量、均值和标准差。在为第二组计算这些值后，将执行计算t值的步骤。SQRT函数对其参数取平方根。ABS函数对差值取绝对值，因此我们的t值始终为正。最后，为了打印双尾p值（所有研究者都希望小于.05的著名p值），使用了PROBT函数。该函数计算t分布下的累积概率。以下是该程序的输出。

```
T-Test Calculation
Group A: N = 7 Mean = 6.000 SD = 1.4142
Group B: N = 9 Mean = 8.222 SD = 1.4814
Difference = -.222 T = 3.0349 P(2-tail) = 0.0089
```

## 第 8 章

### 数学和数值函数

- 简介 267
- 常用数学函数 268
- CONSTANT 268
- MOD 270
- ABS 273
- SQRT 275
- 指数和对数函数 276
- EXP 276
- LOG 277
- LOG10 277
- 阶乘和伽马函数 279
- FACT 279
- GAMMA 281
- 其他函数 282
- IFN 282
- COALESCE 284

### 简介

本章中的大多数函数执行基本数学任务，例如对值取对数或指数。MOD函数是个例外。尽管它用于数学表达式，但还有其他常被忽略的用途，将在此介绍。

### 常用数学函数

### 函数：CONSTANT

用途：计算数值常数（pi、e和欧拉常数），并确定各种机器常数（n字节中存储的最大整数、最大双精度数、最小双精度数（其对数和平方根）、机器精度常数）。此外，还计算最后三个常数的对数和平方根。

```
Syntax: CONSTANT ('constant' <,parm>)
```

constant（放在引号中）是以下之一：

### 数学常数

- e是自然对数的底数。
- EULER是欧拉常数。
- PI是圆周率π。

### 机器常数

- EXACTINT是n字节中存储的最大整数（由parm = 2到8指定）。
- BIG是计算机上8字节中存储的最大双精度数。
- LOGBIG是BIG的对数。默认底数为E，但可以使用parm指定底数。
- SQRTBIG是BIG的平方根。
- SMALL是计算机上8字节中存储的最小双精度数。
- LOGSMALL是SMALL的对数（由parm指定底数）。
- SQRTSMALL是SMALL的平方根。

### 机器精度

- MACEPS是机器精度常数。该数字用于确定一个数字是否大于另一个数字。
- LOGMACEPS是MACEPS的对数（由parm指定底数）。
- SQRTMACEPS是MACEPS的平方根。

### 示例

| 函数 | 返回值 |
| :--- | :--- |
| CONSTANT('PI') | 3.1415926536 |
| CONSTANT('EXACTINT', 3) | 8192 |
| CONSTANT('EXACTINT', 4) | 2097152 |
| CONSTANT('EXACTINT', 8) | 9.0071993E15 |
| CONSTANT('BIG') | 1.797693E308 |
| CONSTANT('SMALL') | 2.22507E-308 |
| CONSTANT('MACEPS') | 2.220446E-16 |

### 程序8.1：使用CONSTANT函数确定数学常数和机器常数

```
**Primary function: CONSTANT;
title;
data _null_;
    file print;
    Pi = constant('pi');
    e = constant('e');
    put "Mathematical Constants" /
        "pi = " Pi /
        "e = " e //;
        "Largest Integers stored in 'n' bytes:";
    do Bytes = 3 to 8;
        Int = constant('exactint',Bytes);
        put #5 "Largest integer stored in " Bytes "bytes is " Int;
    end;
    Large = constant('big');
    Small = constant('small');
    Precision = constant('maceps');
    put / "Mathematical Constants"
        "Largest 8 Byte Value is: " Large /
        "Smallest 8 Byte Value is: " Small /
        "Precision constant is: " Precision;
run;
```

### 解释

此处使用CONSTANT函数列出一些数学和机器常数。如果您打算更改数值的默认长度8，使用CONSTANT函数来确定您在所选字节数中可以精确存储的最大整数将是个绝妙的主意。以下是该程序的输出（在Windows平台上运行）：

```
Mathematical Constants
Pi = 3.1415926536
e = 2.7182818285

Largest Integers stored in 'n' bytes:
Largest integer stored in 3 bytes is: 8192
Largest integer stored in 4 bytes is: 2097152
Largest integer stored in 5 bytes is: 536870912
Largest integer stored in 6 bytes is: 137438953472
Largest integer stored in 7 bytes is: 3.5184372E13
Largest integer stored in 8 bytes is: 9.0071993E15

Machine Constants
Largest 8 Byte Value is: 1.797693E308
Smallest 8 Byte Value is: 2.22507E-308
Precision constant is: 2.220446E-16
```

### 函数：MOD

您可能需要回忆起九年级才能想起什么是模运算。MOD函数返回一个数除以另一个数后的余数。例如，5 mod 3是2；15 mod 3是0，16 mod 3是1，依此类推。这里介绍了MOD函数的两个应用：一个是从SAS数据集中选择每第n个观测值，另一个是将MOD函数用作切换开关的编程技巧，使您可以交替进行两项活动。

**用途：** 执行模运算。也可用于选择或处理每第n个观测值。

**语法：** MOD (numeric-value, modulo)

numeric-value是数值变量或表达式。

modulo是常数或数值变量。该函数返回numeric-value除以modulo后的余数。

### 示例

| 函数 | 返回值 |
| :--- | :--- |
| MOD(15, 4) | 3 |
| MOD(4, 15) | 4 |
| MOD(7, 2) | 1 |

### 程序8.2：使用MOD函数从SAS数据集中选择每第n个观测值

```
***Primary function: MOD
***Other functions: INT, RANUNI;

***Create test input data set;
data big;
   do Subj = 1 to 20;
      x = int(10*ranuni(0)); /* Random integers from 0 to 9 */
      output;
   end;
run;

%let n = 4; /* Every 4th observation will be selected */

data every_n;
   set big;
   if mod(_n_, &n) = 1;
   /* Selects every nth observation, starting with the 1st */
run;

title "Listing of data set EVERY_N";
proc print data=every_n noobs;
run;
```

### 解释

第一个DATA步骤（数据集BIG）用于生成包含20个受试者的测试数据集。选择每第n个观测值的关键是子集IF语句，使用MOD函数提供条件。当自动变量_N_的值为1、5、9等时，条件为真，观测值将添加到数据集EVERY_N。以下简短列表证明该程序按预期工作。

| 受试者 | x |
|---|---|
| 1 | 5 |
| 5 | 7 |
| 9 | 8 |
| 13 | 8 |
| 17 | 1 |

### 程序8.3：使用MOD函数作为切换开关，交替分配组

```
***Primary function: MOD;
***In this program, we want to assign every other subject into
group A or group B;

data switch;
   do Subj = 1 to 10;
      if mod(Subj,2) eq 1 then Group = 'A';
      else Group = 'B';
      output;
   end;
run;

title "Listing of data set SWITCH";
proc print data=switch noobs;
run;
```

### 解释

由于MOD函数的第二个参数是2，该函数将交替返回1或0。这是一个有用的功能，可用于任何需要交替执行两项不同活动的程序中。以下是PROC PRINT的输出：

数据集SWITCH的列表

| 受试者 | 组 |
|------|-------|
| 1 | A |
| 2 | B |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | B |
| 7 | A |
| 8 | B |
| 9 | A |
| 10 | B |

### 函数：ABS

**用途：** 对其参数取绝对值（即，如果有负号则去掉）。

**语法：** ABS (numeric-value)

numeric-value是数字、数值变量或表达式。

### 示例

| 函数 | 返回值 |
|----------|---------|
| ABS (-15) | 15 |
| ABS (8) | 8 |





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




### 说明

由于 GAMMA 函数不仅限于整数，该程序计算从 1 到 5、增量为 .05 的 GAMMA 函数值。GPLOT 过程用于显示此图。

![](img/19a00b98cdaf1315f5049f842ec24c13_308_0.png)

## 其他函数

### 函数：IFN

**用途：** 根据逻辑表达式为真、假或缺失来选择一个数值。（有关处理字符数据的相应函数 IFC 的说明，请参见第 1 章“字符函数”。）

**语法：** **IFN** (*逻辑表达式*, *如果为真*, *如果为假*, *<如果缺失>*)

*逻辑表达式* 是一个数值常量、值或表达式。请记住，任何不为零或非缺失的 SAS 数值都被视为真。

### 示例

对于这些示例，X=100，Y = .（缺失）。

| 函数 | 返回值 |
|---|---|
| IFN(X gt 90,5,6) | 5 |
| IFN(X lt 90,5,6) | 6 |
| IFN(Y,1,2,3) | 3 |

### 程序 8.9：演示 IFN 函数

```
***Primary function: IFN;
***Other function: MISSING;
data bonus;
   input Name : $10. Sales;
   if not missing(Sales) then Bonus = ifn(Sales > 5000, 200, 100);
   datalines;
   Ron 6000
   John 4000
   Fred .
   ;
   title "Listing of data set BONUS";
   proc print data=bonus noobs;
run;
```

### 说明

当 SALES 的值大于 5,000（使表达式为真）时，BONUS 设置为 200。对于小于 5,000 的非缺失 SALES 值，BONUS 等于 100。如果不测试 SALES 的缺失值，则对于缺失的 SALES 值，IFN 函数将返回 100 的 BONUS 金额，因为该表达式将被评估为假。IFN 函数中的最后一个（可选）参数仅在逻辑表达式的值为缺失时被选中。

### 函数：COALESCE

**用途：** 在数值参数列表中选择第一个非缺失值。此函数类似于接受字符参数的 COALESCEC 函数。

**语法：** `COALESCE (<of> Num-1 <,Num-2, ...>)`

_数值 1_ , _数值 n_ 是数值或表达式。COALESCE 函数返回第一个非缺失参数的值。如果所有参数都有缺失值，则该函数返回缺失值。如果您使用 Var1–Varn 形式的变量列表，则需要在列表前加上单词 "of"。

### 示例

对于这些示例，X=100，Y = .（缺失），Z = 300
Ques1 = .，Ques2 = 5，Ques3 = 8

| 函数 | 返回值 |
|---|---|
| COALESCE(X,Y,Z) | 100 |
| COALESCE(Y,Z,X) | 300 |
| COALESCE(of Ques1-Ques3) | 5 |

### 程序 8.10：演示 COALESCE 函数

```
***Primary Function: COALESCE
data weigh_in;
   input Name $ Time1-Time3;
   Weight = coalesce(of Time1-Time3);
   datalines;
John 180 . .
Fred . 250
Gary . . 350
Peter 200 . .
;
title "Listing of data set WEIGH_IN";
proc print data=weigh_in noobs;
run;
```

### 说明

在此示例中，每个受试者在时间 1、时间 2 或时间 3 称重。与其使用逻辑表达式来测试每个值以找到第一个非缺失值，不如使用 COALESCE 函数，这是一个更优雅的解决方案。以下是列表：

```
Listing of data set WEIGH_IN

Name       Time1   Time2   Time3   Weight
John       180     .       .       180
Fred       .       250     .       250
Peter      200     .       .       200
```

## 第 9 章

### 随机数函数

- 简介 287
- 生成均匀随机数的函数 290
  - RANUNI 290
  - CALL RANUNI 302
- 生成正态分布数的函数 303
  - RANNOR 303
  - CALL RANNOR 308
- 从多种概率分布生成随机数的函数 310
  - RAND 310

### 简介

本章重点介绍随机数函数——即根据特定分布生成伪随机值的函数。（由于计算机无法生成真正的随机数，因此伪随机数一词是对任何计算机生成的数字序列在技术上正确的描述。但是，在本章中，我们将直接称这些数字为随机数。）

在此处描述的众多较旧的随机数函数中，只有两个，以及新的（SAS 9）RAND 函数，RAND 函数可以生成遵循许多广为人知的概率分布（如均匀分布、正态分布、二项分布和泊松分布）的随机数。随着 RAND 函数的引入，大多数较旧的随机数函数已不再需要。RAND 函数也被认为优于较旧的函数，因为它生成具有长周期（序列重复的位置）和良好统计特性的随机数。如果您想阅读这些较旧函数的说明，请参见知识库中的产品文档，网址为 http://support.sas.com/documentation。

注意：本书中参数的措辞可能与产品文档中参数的措辞不同。

虽然大多数程序侧重于统计应用程序，但无论您是统计学家还是非统计学家，都可能发现随机抽取 SAS 数据集的子集或随机生成测试数据集很有用。

### 关于随机数种子的说明

理解 SAS 如何使用随机数函数和 CALL 例程生成一系列随机数非常重要。这里存在一些重要差异。

所有随机数函数共享一组通用的种子。随机数函数可以使用您提供的种子（在这种情况下，每次运行相同的 DATA 步骤时，您都会得到相同的随机数系列），或者使用 0（或任何负值种子），在这种情况下，第一个种子是使用计算机时钟生成的。无论您为 DATA 步骤中随后使用的任何随机函数指定什么种子，在随机数函数中，只有第一个种子才重要。

如果您选择使用随机数 CALL 例程之一，您可以随时选择新的种子值。此外，您可以为程序中的多个随机数生成器分别设置种子流。

为了澄清种子值如何影响一系列随机数，请查看以下两个程序：

### 程序 9.1：演示随机函数和 CALL 例程之间的差异（函数示例）

```
****Primary function: RANUNI;
data ran_function;
   do n = 1 to 3;
      x = ranuni(1234);
      y = ranuni(0);
      output;
   end;
run;

title "Listing of data set RAN_FUNCTION - First run";
proc print data=ran_function noobs;
run;
```

```
title "Listing of data set RAN_FUNCTION - Second run";
proc print data=ran_function noobs;
run;
```

### 说明

此程序演示种子值如何影响随机数函数的结果。请注意，在以下列表中，当此程序运行两次时，X 和 Y 都会得到相同的随机数系列，即使您为 Y 的种子使用了值 0。

```
Listing of data set RAN_FUNCTION - First run

n   x   y
1   0.24381   0.089475
2   0.38319   0.097928
3   0.25758   0.088250

Listing of data set RAN_FUNCTION - Second run

n   x   y
1   0.24381   0.089475
2   0.38319   0.097928
3   0.25758   0.088250
```

### 程序 9.2：演示随机函数和 CALL 例程之间的差异（CALL 例程示例）

```
data ran_call;
   Seed1 = 1234;
   Seed2 = 0;
   do n = 1 to 3;
      call ranuni(Seed1,x);
      call ranuni(Seed2,y);
      output;
   end;
run;
```

```
title "Listing of data set RAN_CALL - First run";
proc print data=ran_call noobs;
run;
```

```
title "Listing of Data Set RAN_CALL - Second Run";
proc print data=ran_call noobs;
run;
```

### 说明

请注意，在此示例中，Y 的随机数系列每次运行程序时都不同。这演示了使用随机数 CALL 例程而不是随机数函数的一个优势：您可以完全控制种子值。如果您仔细查看以下列表中 X 的值，您会注意到，前三个观测值中的三个 X 值对应于程序 9.1 中生成的前三个随机数（观测值 1 中的 X；观测值 1 中的 Y；观测值 2 中的 X）。

```
Listing of data set RAN_CALL - First run

Seed1      Seed2      n    x        y

523580480  911504187  1    0.24381  0.42445
192146343  1784774646 2    0.08948  0.83110
822902235  166306989  3    0.38319  0.07744

Listing of Data Set RAN_CALL - Second Run

Seed1      Seed2      n    x        y

523580480  911504187  1    0.24381  0.42445
192146343  1784774646 2    0.08948  0.83110
822902235  166306989  3    0.38319  0.07744
```

### 生成均匀随机数的函数

### 函数：RANUNI

**用途：** 生成一个随机数，其中每个值的可能性均等。该函数生成 0 到 1 之间的均匀随机数（请注意，值 0 和 1 永远不会出现）。通过适当的缩放，您可以生成所选范围内的任何随机数。

**注意：** UNIFORM 是此函数的另一个名称。

**语法：** RANUNI ( 种子 )

种子是小于 2,147,483,647 (2^31 - 1) 的数字。每个随机数函数都需要以一个种子开始，该种子用于生成第一个随机数，并在下次执行函数时生成一个新种子。如果种子小于或等于 0，您将获得不同的系列

每次运行程序时生成随机数（它使用计算机时钟生成种子）。如果您提供一个正种子，每次运行程序时，它都会生成同一系列随机数。

## 示例

| 函数 | 返回值 |
|---|---|
| RANUNI (0) | 0 到 1 范围内的随机数（时钟生成的种子） |
| RANUNI (1357) | 0 到 1 范围内的随机数（用户指定的种子） |

## 程序 9.3：选择近似 n% 的随机样本

```
**Primary function: RANUNI;

**This first DATA step generates a test data set;
data big;
   do Subj = 1 to 1000;
   output;
   end;
run;

**This DATA step demonstrates how to select a random subset;
data random1;
   set big (where=(ranuni (456) le .10));
run;
```

## 说明

首先，需要指出的是，本章中大多数用于选择随机子集或将受试者分配到组的程序的工作可以使用 PROC SURVEYSELECT（SAS/STAT 软件的一部分）来完成。但是，这些程序对于演示如何使用 SAS 随机函数很有用。

第二个 DATA 步骤每次迭代时，RANUNI 函数都会生成 0 到 1 之间的随机数。由于提供了非零种子，该程序每次运行时都会生成同一系列随机数（因此也是同一子集）。由于 0 到 1 之间的所有随机数出现的概率相同，因此大约 10% 的随机数将小于或等于 .10，从而选择近似 10% 的样本。

下一个程序演示了如何选择一个随机样本，该样本恰好包含较大数据集中 10% 的观测值。请注意，此程序需要排序，不适合用于大型数据集。如果您有大型数据集并想要一个随机子集，可以使用上面的程序来获取近似子集，或使用 PROC SURVEYSELECT。

## 程序 9.4：选择恰好包含 n 个观测值的随机样本

```
***Primary function: RANUNI;

data random2;
   set big;
   Shuffle = ranuni(0);
run;

proc sort data=random2;
   by Shuffle;
run;

data exact_n;
   set random2(drop=Shuffle obs=100);
run;
```

## 说明

第一个 DATA 步骤复制原始数据集（BIG），并向每个观测值添加一个均匀随机数。按随机数对数据集进行排序，实际上会打乱观测值的顺序。最后，通过使用 OBS= 数据集选项，您可以选取前 100 个观测值（或您选择的任何数量）来创建恰好包含 n 个观测值的子集。

## 程序 9.5：模拟掷两个骰子的随机投掷

```
***Primary function: RANUNI
***Other function: CEIL;

data dice;
   do i = 1 to 1000; /* generate 1000 throws */
      Die_1 = ceil(ranuni(0)*6);
      Die_2 = ceil(ranuni(0)*6);
      Throw = Die_1 + Die_2;
      output;
   end;
run;

title "Frequencies of dice throws";
proc freq data=dice;
   tables Die_1 Die_2 Throw / nocum nopercent;
run;
```

## 说明

本程序的主要目的是演示如何在给定范围内生成均匀随机整数——在此示例中为 1 到 6。RANUNI 函数返回 0 到 1 之间的随机数。因此，当您将 RANUNI 函数乘以 6 时，结果值介于 0 到 6 之间。CEIL 函数返回下一个最大整数（即向上取整）。因此，CEIL (RANUNI (0) * 6) 会为您提供 1 到 6 的整数。最好不要在类似的程序中使用 ROUND 函数，因为您需要采取额外预防措施，以确保每个结果值出现的概率相同。

FREQ 过程的以下清单显示，您正在生成适当范围内的整数：

骰子投掷频数

FREQ 过程

| Die_1 | 频数 |
|---|---|
| 1 | 162 |
| 2 | 178 |
| 3 | 158 |
| 4 | 176 |
| 5 | 159 |
| 6 | 167 |

| Die_2 | 频数 |
|---|---|
| 1 | 184 |
| 2 | 179 |
| 3 | 170 |
| 4 | 151 |
| 5 | 171 |
| 6 | 145 |

| Throw | 频数 |
|---|---|
| 2 | 28 |
| 3 | 63 |
| 4 | 89 |
| 5 | 105 |
| 6 | 137 |
| 7 | 184 |
| 8 | 149 |
| 9 | 99 |
| 10 | 74 |
| 11 | 49 |
| 12 | 23 |

## 程序 9.6：将 n 个受试者随机分配到两个组：方法 1——每组受试者的近似数量

```
***Primary function: RANUNI;
data assign1;
   do Subj = 1 to 12;
      if ranuni(123) lt .5 then Group = 'A';
      else Group = 'B';
      output;
   end;
run;

title "List of random assignments";
proc print data=assign1 noobs;
run;
```

## 说明

DO 循环生成 12 个受试者编号（SUBJ）。由于 RANUNI 函数在 0 到 1 的范围内生成均匀随机数，该函数大约有一半的时间会返回小于 .5 的值。发生这种情况时，GROUP 设置为 'A'。如果数字大于或等于 .5，GROUP 将设置为 'B'。顺便说一句，不必担心程序使用小于运算符（LT）将受试者分配到组 A，而将所有其他受试者分配到组 B。返回恰好等于 .5 的值的概率非常小，可以忽略不计。使用这种随机分配方法时，不能保证将相同数量的受试者分配到组 A 和组 B。如果这对您很重要，请使用下一个程序中的逻辑。

| Subj | Group |
|---|---|
| 1 | B |
| 2 | A |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | A |
| 7 | B |
| 8 | A |
| 9 | A |
| 10 | A |
| 11 | B |
| 12 | A |

## 程序 9.7：将 n 个受试者随机分配到两个组：方法 2——每组受试者数量相等

```
***Primary function: RANUNI;
proc format;
value grpfmt 0 = 'A' 1 = 'B';
run;
data assign2;
do Subj = 1 to 12;
Group = ranuni(123);
output;
end;
run;
proc rank data=assign2 out=random groups=2;
var Group;
run;
title "Random assignment of subjects, equal number in each group";
proc print data=random noobs;
id Subj;
var Group;
format Group grpfmt.;
run;
```

## 说明

DATA 步骤创建一个包含 12 个观测值的数据集。每个观测值都有一个受试者编号和一个名为 GROUP 的变量，该变量是 0 到 1 之间的随机数。本程序的核心是 PROC RANK。该过程通常用于用排名替换数据值。最小值为排名 1，次小值为排名 2，依此类推。当您向 PROC RANK 添加 GROUPS= 选项时，该过程会将所有观测值放入您指定的组数中。在本程序中，我们编码了 GROUPS=2，因此 GROUP 的所有低于中位数的值都将被赋值为 0，所有高于中位数的值都将被赋值为 1。（如果没有 GROUPS= 选项，PROC RANK 从 1 开始计数；使用 GROUPS= 选项时，组从 0 开始。）

因此，PROC RANK 创建的输出数据集现在有一个名为 GROUP 的变量，其值为 0 和 1。PRINT 过程将用户定义的格式 GRPFFMT 应用于 GROUP 变量，因此列表由 A 和 B 组成。只要受试者数量为偶数，此程序即可用于将受试者随机分配到两个组，且每组的受试者数量相同。

| Subj | Group |
|---|---|
| 1 | B |
| 2 | A |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | A |
| 10 | A |
| 11 | B |
| 12 | B |

## 程序 9.8：将 n 个受试者随机分配到两个组：方法 3——每组四个受试者的区块内每组受试者数量相等

```
** Primary function: RANUNI;
data assign3;
   do Block = 1 to 3;
      do i = 1 to 4;
         Subj + 1;
         Group = ranuni(123);
         output;
      end;
   end;
   drop i;
run;
proc rank data=assign3 out=random groups=2;
   by Block;
   var Group;
run;
title "Random assignment of subjects, blocks of four";
proc print data=random noobs;
   id Subj;
   var Group;
   format Group grpfmt.;
run;
```

## 说明

在将受试者分配到随机组时，偶然性可能会给您带来一些奇怪的结果。您可能会发现连续有多个受试者都在同一组。有时您希望避免这种情况。此程序为每组四个受试者的区块分配随机组。因此，要将 12 个受试者随机分配到两个组，您需要生成三个包含 4 个受试者的区块。使用此方法，您可以确保不会有太多受试者连续被分配到同一组。




### 受试者随机分配，每个区块四个

| 受试者 | 组 |
|------|-------|
| 1 | B |
| 2 | A |
| 3 | A |
| 4 | B |
| 5 | A |
| 6 | A |
| 7 | B |
| 8 | B |
| 9 | A |
| 10 | A |
| 11 | B |
| 12 | B |

## 将 n 个受试者分配到 k 个组的两个宏

为那些需要为实验目的提供受试者随机分配的人，下面介绍了两个宏。第一个宏执行简单的随机分配，每组的受试者数量相等（前提是受试者总数是组数的倍数）。第二个宏执行相同的功能，但更进一步，在区块内随机分配受试者，以试图避免长时间将受试者分配到同一组。由于这些宏仅作为需要执行此功能的人的便利工具包含在内，因此不包含解释。

## 程序 9.9：将 n 个受试者分配到 k 个组的宏

```
**Primary function: RANUNI;

**Macro to assign n subjects into k groups;
*
* Macro Name: ASSIGN
* Purpose: Random assignment of k treatments for n subjects
* Arguments= Dsn : Data set to hold output
*           n   : Number of subjects
*           k   : Number of groups
*           Seed: Random number seed, seed is 0 if omitted
*           Report= NO if no report is desired
*
* Example: %assign (Dsn=mydata, n=100, k=4)
*          will assign 100 subjects into 4 equal groups
* Example: %assign (Dsn=mydata, n=100, k=4, seed=12345,
*                   Report=NO)
*          will assign 100 subjects into 4 equal groups
*          Seed is 123 and no report is desired
*;
%macro assign(Dsn=,      /* Data set to hold output     */
              n=,        /* Number of subjects          */
              k=,        /* Number of groups            */
              Seed=0,    /* Random number seed, 0 for random */
              Report=YES /* Set to NO for no report     */);

data _temp_;
   do Subj = 1 to &n;
      Group = ranuni(&Seed);
      output;
   end;
run;

proc rank data=_temp_ out=&Dsn groups=&k;
   var Group;
run;

****increment group so group numbers start with 1;
data &Dsn;
   set &Dsn;
   Group = Group + 1;
run;

%if %upcase(&Report) eq YES then %do;
   title "&n of subjects randomly assigned to &k groups";
   proc report data=&Dsn nowd panels=99;
      column Subj Group;
      define Subj / Group width=4 right format=4.0 'Subj';
      define Group / Group display width=5 center format=2. 'Group';
   run;
%end;
```

```
proc datasets library=work;
    delete _temp_;
    run;
    quit;
%mend assign;
```

为演示此宏，我提供以下调用序列，以创建名为 RANDOM 的 SAS 数据集，其中 100 个受试者被分配到四个组。此外，该序列使用用户选择的种子 12345 并生成报告，列出受试者编号和组分配。

```
%assign (Dsn=mydta, n=100, k=4, seed=12345, Report=yes)
```

以下是该程序的部分输出：

| 受试者 | 组 | 受试者 | 组 | 受试者 | 组 | 受试者 | 组 |
|---|---|---|---|---|---|---|---|
| 1 | 2 | 14 | 2 | 27 | 1 | 40 | 1 |
| 2 | 3 | 15 | 2 | 28 | 1 | 41 | 4 |
| 3 | 4 | 16 | 4 | 29 | 4 | 42 | 4 |
| 4 | 1 | 17 | 2 | 30 | 1 | 43 | 3 |
| 5 | 1 | 18 | 1 | 31 | 3 | 44 | 1 |
| 6 | 3 | 19 | 1 | 32 | 1 | 45 | 2 |
| 7 | 1 | 20 | 1 | 33 | 4 | 46 | 3 |
| 8 | 3 | 21 | 2 | 34 | 4 | 47 | 3 |
| 9 | 3 | 22 | 3 | 35 | 2 | 48 | 4 |
| 10 | 4 | 23 | 2 | 36 | 1 | 49 | 1 |
| 11 | 2 | 24 | 4 | 37 | 2 | 50 | 4 |
| 12 | 1 | 25 | 3 | 38 | 1 | 51 | 1 |
| 13 | 1 | 26 | 2 | 39 | 4 | 52 | 4 |
| 等等 | | | | | | | |

## 程序 9.10：将 n 个受试者分配到 k 个组的宏，每个区块包含 b 个受试者

```
***Primary function: RANUNI;
%macro assign_balance(
    Dsn=,    /* Data set to hold the output   */
    n=,      /* Number of subjects            */
    k=,      /* Number of groups              */
    b=,      /* Number of subjects per block  */
    Seed=0,  /* Seed value, 0 is default      */
    report=yes /* Set to NO if no report wanted */);

/* Example: */
/* %assign_balance(Dsn=mydata, n=100, k=2, b=10) */
/* assign 100 subjects into two groups Blocked */
/* every 10 subjects */

data _temp_;
%if %seval(&seed) ne 0 %then %do;
    file print;
    put "The number of subjects per group (&b) is not"/
        "evenly divisible by the number of groups (&k)";
    stop;
%end;
%let n_blocks = %seval(&n/&b,floor);
do Block = 1 to &n_blocks;
    do j = 1 to &b;
        Subj + 1;
        Group = ranuni(&seed);
        output;
    end;
end;
run;
proc rank data=_temp_ out=&Dsn groups=&k;
    by Block;
    var Group;
run;
***increment group so group numbers start with 1;
data &Dsn;
    set &Dsn(drop = Block);
    Group = Group + 1;
run;
%if %upcase(&report) eq YES then %do;
    title1 "&n subjects randomly assigned to &k groups";
    title2 "Equal number of subjects in each group of &b subjects";
```

```
proc report data=&Dsn nowd panels=99;
   column Subj Group;
   define Subj / display width=4 right format=4.0 'Subj';
   define Group / display width=5 center format=2. 'Group';
run;
%end;
proc datasets library=work;
   delete _temp_;
run;
quit;
%mend assign_balance;
```

## 函数：CALL RANUNI

### 目的：

生成一个或多个随机数，其中每个值的可能性相等。该函数在 0 到 1 的范围内生成均匀随机数。通过适当的缩放，您可以生成任意范围的随机数。

### 语法：

```
CALL RANUNI (seed, value)
```

seed 是小于 2,147,483,647（2^31 - 1）的整数。如果种子小于或等于 0，则每次运行程序时都会获得不同的随机数系列（它使用计算机时钟生成种子）。如果提供正种子，则每次运行程序时都会生成相同的随机数系列。您需要在首次调用 RANUNI 之前初始化种子——它不能是常量。

value 是将保存均匀随机数的变量名。

### 示例：

| 函数 | 返回值 |
|---|---|
| CALL RANUNI (SEED1, X) | X 的一个值，范围为 0 到 1（时钟生成的种子） |
| CALL RANUNI (SEED2, Y) | Y 的一个值，范围为 0 到 1（用户指定的种子） |

有关 RANUNI 调用例程的示例，请参见程序 9.2。

## 生成正态分布随机数的函数

### 函数：RANNOR

### 目的：

生成服从正态分布的随机数。该函数生成来自均值为 0、标准差为 1 的分布的随机数。您可以轻松地对其进行缩放，以生成任何正态分布的值。例如，要生成均值为 100、标准差为 10 的正态分布数字，请将 RANNOR 函数的结果乘以 10 并加上 100。

### 语法：

```
RANNOR ( seed)
```

seed 可以是 0，在这种情况下，每次运行程序时都会获得不同的正态分布随机数系列（它使用计算机时钟生成种子），也可以是您选择的一个数字，在这种情况下，每次运行程序时都会生成相同的随机数系列。

### 示例：

| 函数 | 返回值 |
|---|---|
| RANNOR(0) | 来自正态分布（均值 = 0，标准差 = 1）的随机数（机器生成的种子） |
| RANNOR(1234) | 来自正态分布（均值 = 0，标准差 = 1）的随机数（用户定义的种子） |
| 10*RANNOR(0) + 100 | 来自正态分布（均值 = 100，标准差 = 10）的随机数（机器生成的种子） |

以下程序使用 RANNOR 函数演示如何使用 SAS 运行蒙特卡洛模拟。定义了两组，各自具有均值、标准差和样本量。然后，该程序生成 1,000 组两个样本，对 1,000 个样本运行 1,000 次 t 检验，并使用输出传递系统 (ODS) 捕获这 1,000 个样本中每个样本的 p 值。由此，可以确定 t 检验的效力。此技术也可用于其他分布或其他统计检验。

## 程序 9.11：演示使用蒙特卡洛模拟确定 t 检验效力

```
/*Primary function: RANNOR;
/********************************************************************************
Group 1:mean = 100 n = 8 standard deviation = 10
Group 2:mean = 115 n = 6 standard deviation = 12
Scores are normally distributed in each group.
This program generates 1000 samples;
********************************************************************************/
data generate;
do Block = 1 to 1000;
do Group = 'A', 'B';
if group = 'A' then do Subj = 1 to 6;
x = rannor(123)*10 + 100;
output;
end;
else if group = 'B' then do subj = 1 to 8;
x = rannor(123)*12 + 115;
output;
end;
end;
end;
run;
/*"Test the distributions;
title "Mean and Standard Deviation of the 1000 Samples";
proc means data=generate n mean std;
class Group;
var x;
run;
/*run 1000 t-tests and capture the p-values;
ods listing close;
ods output ttests=work.p_values;
```





```
proc ttest data=generate;
   by Block;
   class Group;
   var X;
   runs output close;
   ods listing;

***Examine the results;
   data power_t;
      set p_values;
      if Probt le .05 then result = 'Power';
      else Result = 'Beta';
   run;

   title "Power of a t-test for assumptions of equal or unequal variance";
   proc tabulate data=power_t;
      class Variables Result;
      tables Variables , (Result all)*pctn<Result all>=' ' ;
   run;

   title "Power of a t-test with equal variances";
   proc chart data=p_values;
      where Variances = 'Equal';
      vbar Probt / midpoints = 0 to .7 by .05;
   run;

   quit;
```

## 说明

第一个 DATA 步骤生成 1,000 个样本（数据集 BLOCKS）。请记住，DO 循环可以使用字符值，也可以使用数值。这里，GROUP 首先设置为 'A'。然后生成六个 X 值，其中 X 的均值为 100，标准差为 10。下一次进入此内部循环时，GROUP 设置为 'B'，并生成八个 X 值，其中 X 的均值为 115，标准差为 12。

为确保此 DATA 步骤正常工作，运行了 PROC MEANS 以确定 GROUP 'A' 和 GROUP 'B' 的 1,000 个样本的均值和标准差。输出如下所示：

### 1000 个样本的均值和标准差

MEANS 过程

分析变量：x

| 组 | 观测数 | N | 均值 | 标准差 |
|---|---|---|---|---|
| A | 6000 | 6000 | 99.6789555 | 10.0285852 |
| B | 8000 | 8000 | 115.0191877 | 11.9847446 |

请注意，这些值接近指定值。

接下来，提交了两条 ODS 语句。第一条关闭列表文件，以便输出窗口不会被填满。下一条 ODS 语句创建一个名为 P.VALUES 的 SAS 数据集，包含 t 检验输出中 p 值的部分内容。要确定此数据集中包含的内容，您需要知道每个过程的各种输出对象的名称。为此，您可以运行所需的过程一次，并在其前加上带有 ON 参数的 ODS TRACE 语句，以获取该过程的输出对象列表。对于 PROC TTEST，您需要的输出对象称为 TTESTS。您需要对此数据集运行 PROC PRINT 以查看其确切外观。

完成此操作后，您会发现每个 1,000 次 t 检验的 p 值存储在名为 PROBT 的变量中。因此，对于每个 p 值小于或等于 .05 的样本，变量 RESULT 被赋值为 Power。否则将其设置为 Beta。运行一个简单的 PROC FREQ 步骤即可确定 RESULT 等于 Power（检验的功效）或 Beta（β 错误）的样本百分比。在此示例中，使用了 PROC TABULATE 的更精美列表来制作更漂亮的列表。如下所示：

### 假设方差相等或不等的 t 检验功效

| | 结果 | | |
|---|---|---|---|
| | Beta | Power | 合计 |
| 方差 | | | |
| 相等 | 35.40 | 64.60 | 100.00 |
| 不相等 | 34.60 | 65.40 | 100.00 |

最后，通过运行 PROC CHART 显示功效曲线。

```
Power of a T-Test with Equal Variances
Frequency
500 **
**
**
**
400 **
**
**
**
300 **
**
**
**
200 ** **
** **
** **
** **
** **
100 ** **
** ** **
** ** ** **
** ** ** ** **
** ** ** ** ** ** **
** ** ** ** ** ** ** ** ** **
< 0 0 0 0 0 0 0 0 0 0 0 0 0 0
. 0 1 . 1 . 2 . 3 . 4 . 5 . 6 . 7 .
0 0 5 0 5 0 5 0 5 0 5 0 5 0 5 0 5 0
0 5 0 0 0 0 0 0 0 0 0 0 0 0 0 0
1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0
Pr > |t|
```

## 函数：CALL RANNOR

目的：生成服从正态分布的随机数。此 CALL 例程生成来自均值为 0、标准差为 1 的分布的随机数。您可以轻松地对其进行缩放，以生成任何正态分布的值。例如，要生成均值为 100、标准差为 10 的正态分布数字，您需要将 RANNOR 函数的结果乘以 10 并加上 100。

语法：CALL RANNOR(seed, value)

seed 可以是 0，在这种情况下，每次运行程序时都会获得不同的正态分布随机数系列（它使用计算机时钟生成 seed），也可以是您选择的数字，在这种情况下，seed 每次运行程序时都会生成相同的随机数系列。

value 是保存正态分布随机数的变量的名称。

### 示例

对于这些示例，SEED1 = 0 且 SEED2 = 1234567。

| 函数 | 返回值 |
|---|---|
| CALL RANNOR(SEED1, X) | 来自均值为 0、标准差为 1 的正态分布的 X 值（时钟生成的 seed） |
| CALL RANNOR(SEED2, Y) | 来自均值为 0、标准差为 1 的正态分布的 Y 值（用户指定的 seed） |

## 程序 9.12：生成正态分布心率随机值的程序

```
**Primary function: RANNOR;
**Other function: ROUND;

data generate;
   Seed = 0;
   do Subj = 1 to 100;
      call rannor(Seed, HR);
      HR = round(15*HR + 70);
      output;
   end;
run;

options ps=16;
title "Listing of Data Set GENERATE";
proc report data=generate panels=99 nowd;
   columns Subj HR;
   define Subj / display width=4;
   define HR / display width=4 format=4.0;
run;
```

### 说明

心率 (HR) 的值是从均值为 70、标准差为 15 的正态分布中生成的。由于 seed 设置为 0，每次运行程序时都会获得不同的心率系列。PROC REPORT 与 PANELS 选项一起使用，以便输出可以以多列格式显示。列表如下所示：

| 数据集 GENERATE 的列表 |
| :--- |
| SUBJ HR SUBJ HR SUBJ HR SUBJ HR |
| 53 82 66 67 79 66 92 70 |
| 54 78 67 69 80 59 93 85 |
| 55 61 68 79 81 72 94 86 |
| 56 56 69 79 82 58 95 112 |
| 57 79 70 73 83 80 96 75 |
| 58 60 71 56 84 66 97 69 |
| 59 99 72 85 85 65 98 88 |
| 60 47 73 88 86 83 99 79 |
| 61 101 74 75 87 87 100 66 |
| 62 95 75 77 88 64 |
| 63 56 76 45 89 92 |
| 64 88 77 79 90 42 |
| 65 60 78 66 91 44 |

## 从多种概率分布中生成随机数的函数

函数：RAND

目的：从几十种概率分布中生成随机数，包括均匀分布、正态分布和二项分布（请参见以下完整列表）。

此函数可以执行 RANUNI 和 RANNOR 以及其他概率分布的所有操作。您可能希望使用此函数而不是这两个替代方案之一，因为 SAS Institute 的开发人员认为它比其前身更擅长生成随机值。根据《SAS 9.2 语言参考：词典，第二版（2009）》：

RAND 函数使用由 Matsumoto 和 Nishimura (1998) 开发的梅森旋转随机数生成器 (RNG)。该随机数生成器具有非常长的周期 (219937 – 1) 和非常良好的统计特性。

### 重要说明

如果要使用 RAND 函数获得可重现的随机数系列，必须在使用前通过调用 STREAMINIT（带有正整数参数）来设置它。例如：

`call streaminit(132435);`

仅在 DATA 步骤中 RAND 函数的第一次使用之前放置此调用一次。

CALL STREAMINIT(0)（或负值）将生成随机值，其中 CPU 时钟用于生成第一个 seed 值（因此每次运行程序时都会生成不同的随机数系列）。如果您不调用 STREAMINIT，则这是默认操作。

### 语法：

```
RAND (distribution-name <,parameters>)
```

distribution-name 是从以下列表中选择的概率分布的名称：

| 分布 | 函数中的第 1 个参数 |
|---|---|
| 伯努利 | BERNOULLI |
| 贝塔 | BETA |
| 二项分布 | BINOMIAL |
| 柯西 | CAUCHY |
| 卡方 | CHISQUARE |
| 爱朗格 | ERLANG |
| 指数分布 | EXPONENTIAL |
| F | F |
| 伽马分布 | GAMMA |
| 几何分布 | GEOMETRIC |
| 超几何分布 | HYPERGEOMETRIC |
| 对数正态分布 | LOGNORMAL |
| 负二项分布 | NEGBINOMIAL |
| 正态分布 | NORMAL(GAUSSIAN) |
| 泊松分布 | POISSON |
| T | T |
| 表格分布 | TABLE |
| 三角分布 | TRIANGLE |
| 均匀分布 | UNIFORM |
| 韦伯分布 | WEIBULL |





某些分布允许您提供参数。我们仅介绍一些更常用分布的参数。有关完整列表，请参阅知识库中的产品文档，网址为 http://support.sas.com/documentation。

### 分布：Uniform
**可选参数：** 无
**示例：** RAND( 'Uniform' ) 在 0 和 1 之间生成均匀随机数。

### 分布：Normal
**可选参数：** m（均值），s（标准差）
**示例：** RAND( 'Normal', 100, 5 ) 生成均值为 100、标准差为 5 的正态分布随机数。

### 分布：Bernoulli
**可选参数：** p（成功概率（0 <= p <= 1））
**示例：** RAND( 'Bernoulli', .4 ) 生成 0 和 1，其中 1 的概率等于 .4。

### 分布：Binomial
**可选参数：** p（成功概率），n（伯努利试验次数）
**示例：** RAND( 'Binomial', .2, 5 ) 生成随机数，表示在成功概率为 .2 的大小为 'n' 的样本中成功次数。

### 分布：Poisson
**可选参数：** m（均值）
**示例：** RAND( 'Poisson', 5 ) 生成随机整数，表示当泊松分布的均值为 5 时的成功次数。

### 分布：T
**可选参数：** df（自由度）
**示例：** RAND( 'T', 10 ) 生成来自具有 10 自由度的 t 分布的随机数。

### 程序 9.13：使用 RAND 函数生成一系列正态分布值

```
***Primary function: RAND;
data normal;
call streaminit(13245);
do i = 1 to 10;
   x = rand('Normal',100,5);
   output;
end;
drop i;
run;

title "Listing of data set NORMAL";
proc print data=normal nobs;
run;
```

该程序生成 10 个均值为 100、标准差为 5 的正态分布数字。如果您第二次运行相同的 DATA 步骤，将获得同一系列随机值。

| NORMAL 数据集列表 |
|---|
| x |
| 85.149 |
| 101.819 |
| 98.728 |
| 98.176 |
| 93.499 |
| 99.093 |
| 101.969 |
| 97.594 |
| 101.149 |
| 104.345 |

## 参考文献

Matsumoto, M., 和 T. Nishimura。1998。“梅森旋转：一种 623 维等分布均匀伪随机数生成器。” ACM Transactions on Modeling and Computer Simulation 8: 3–30.

SAS Institute Inc. 2009. SAS 9.2 语言参考：词典，第二版。Cary, NC: SAS Institute Inc. 可于 http://support.sas.com/documentation 查阅。

## 第 10 章 特殊函数

- 简介 315
- 从前一观察值获取值的函数 315
- LAG 和 LAGn 316
- DIF 和 DIFn 318
- 执行字符到数值或数值到字符转换的函数 321
- INPUT 321
- INPUTC 324
- INPUTN 326
- PUT 327
- PUTC 329
- PUTN 331
- 将变量值设置为 SAS 缺失值的函数 333
- CALL MISSING 333

### 简介

本章的标题可能会让您认为这些函数有些深奥或不重要。事实上，这些函数是 SAS 工具箱中最常用的函数之一——它们只是不容易归入 SAS 函数的其他任何类别。

### 从前一观察值获取值的函数

由于这两个函数的应用相似，因此将它们归为一组。LAG 函数返回其参数上次执行函数时的值。如果在 DATA 步骤的每次迭代中执行 LAG 函数，则可以将 LAG 函数的结果解释为其参数在前一观察值中的值。实际上，存在一整类 LAG 和 DIF 函数——LAG1、LAG2 等——它们返回 DATA 步骤上一次迭代、再上一次迭代等的值。DIF 函数家族的每个函数的操作方式与 LAG 函数家族类似，只是返回当前值与先前值之间的差。例如，DIF(X) 返回 X 的当前值减去 DIF 函数上次执行时的 X 的值。因此，DIF 非常有助于确定当前观察值中的值与前一观察值中的值之间的差。

### 函数：LAG 和 LAGn

**用途：** 获取前一观察值或当前观察值之前 n 个观察值中变量的值。

**注意：** LAG 和 LAGn 函数的此应用要求您在 DATA 步骤的 **每次** 迭代中执行该函数。如果您有条件地执行 LAGn 函数，则获得的结果可能是意外且不希望的。

**语法：** LAG(_value_)
LAGn(_value_)

_value_ 是任何数值变量。

_n_ 是滞后值的数量。LAG 和 LAG1 等效。

### 示例

对于这些示例，当前观察值中 X 的值为 9，前一观察值中 X 的值为 7，再前一观察值中 X 的值为 5。

| 函数 | 返回值 |
| :--- | :--- |
| LAG (X) | 7 |
| LAG2 (X) | 5 |
| LAG3 (X) | 缺失值 |

### 程序 10.1：使用 LAGn 函数计算移动平均

```
**Primary functions: LAG and LAG2
**Other function: MEAN;
***Program to compute a moving average, based on three observations;
data moving;
    input x @@;
    x1 = lag(x);
    x2 = lag2(x);
    Moving = mean(x, x1, x2);
    if _n_ ge 3 then output;
datalines;
1 3 9 5 7 10
;
proc print data=moving noobs;
run;
```

### 说明

在 DATA 步骤的第一次迭代中，X 的值为 1；X1 和 X2 均为缺失值。在 DATA 步骤的第二次迭代中，X 的值为 3，X1 等于 1，X2 为缺失值。最后，在 DATA 步骤的第三次迭代中，X 等于 9，X1 等于 3，X2 等于 1。由于 _N_ 现在等于 3，因此执行 OUTPUT 语句，并将数据集 MOVING 中的第一个观察值写出。请参见以下列表：

| x | x1 | x2 | Moving |
|---|---|---|---|
| 9 | 3 | 1 | 4.33333 |
| 5 | 9 | 3 | 5.66667 |
| 7 | 5 | 9 | 7.00000 |
| 10 | 7 | 5 | 7.33333 |

### 函数：DIF 和 DIFn

**用途：** 计算当前观察值中的值与一个或多个先前观察值中的值之间的差。请注意，DIF (X) 等效于 X – LAG (X)。

**语法：** DIF (value) DIFn (value)

value 是任何数值变量。

n 是滞后值的数量。LAG 和 LAG1 等效。

### 示例

对于这些示例，当前观察值中 X 的值为 9，前一观察值中 X 的值为 7，再前一观察值中 X 的值为 5。

| 函数 | 返回值 |
|---|---|
| DIF (X) | 2 |
| DIF2 (X) | 4 |
| DIF3 (X) | .(缺失值) |

### 程序 10.2：计算两次就诊之间的血压变化

```
***Primary function: DIF;
***Create a test data set of patient visits;

data visits;
   input ID Visit_date : mmddyy10. SBP DBP @@;
   format Visit_date date9.;
   label SBP = "systolic blood pressure"
         DBP = "diastolic blood pressure";
datalines;
1 02/01/2003 180 110   1 03/02/2003 178 100   1 04/01/2003 170 90
2 03/03/2003 170 100   2 04/01/2003 172 100
3 04/01/2003 130 80    3 06/01/2003 128 82    3 08/01/2003 128 78
;
proc sort data=visits;
   by ID Visit_date;
run;
```

```
**Program to compute changes between visits;
data change;
   set visits;
   by ID;
**Delete any subject with only one visit;
   if first.ID and last.ID then delete;
Diff_SBP = dif(SBP);
Diff_DBP = dif(DBP);
if not first.ID then output;
run;
title "Listing of Data Set CHANGE";
proc print data=change noobs;
run;
```

### 说明

请注意，DIF 函数在 DATA 步骤的每次迭代期间都会执行。对于受试者一的第一次就诊（VISITS 中的第一个观察值），DIF 函数的值将为缺失值（当前值减去缺失值）。对于第二次就诊，DIF 函数将取 SBP 的当前值 (178) 减去上次就诊的值 (180) 并返回 -2。那么，当 DATA 步骤达到第二个受试者的第一次就诊时会发生什么呢？它实际上是在计算 SBP 的当前值 (170) 与上一个受试者的 SBP 值之间的差！这是可以接受的。您需要为 DATA 步骤的每次迭代执行 DIF 函数。但是，由于 IF NOT FIRST.ID 语句（子集 IF 语句），当处理每个患者的第一次就诊时，DATA 步骤不会输出观察值。您需要删除只有一次就诊的任何受试者，否则您将计算其值与上一个受试者的最后一个值之间的差。请注意，以下列表中缺少每个患者第一次就诊的值。（要了解有关 FIRST. 和 LAST. 变量的更多信息，请查阅本书作者的《纵向数据与 SAS：程序员指南》。)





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





## Function: INPUTN

### 目的
与 INPUT 函数类似，但数值格式可以在运行时赋值。

### 语法
INPUTN(value, num-informat)

value 是字符变量或字符表达式。

num-informat 是 SAS 或用户定义的格式。

### 示例
对于这些示例，DATE1 = "10/21/1980"，DATE2 = "21OCT1980"，INFOR1 = "MMDDYY10."，INFOR2 = "DATE9."。

| 函数 | 返回值 |
|---|---|
| INPUTN(DATE1, INFOR1) | 7599 |
| INPUTN(DATE2, INFOR2) | 7599 |

### 程序 10.6：使用 INPUTN 函数读取混合格式的日期

```
* Primary function: INPUTN
* Other function: PUT;

proc format;
   value which 1 = 'mmddyy10.'
         2 = 'date9.';
run;

data mixed_dates;
   input Which_one Dummy : $10.;
   Date = input(Dummy, put(Which_one, which.));
   format Date Date weekday.;
datalines;
1 10/21/1980
2 21OCT1980
1 01/01/1960
2 03NOV2003
;
title "Listing of Data Set MIXED_DATES";
proc print data=mixed_dates noobs;
run;
```

## Function: PUT

### 目的
执行数值到字符的转换，或从用户定义的格式创建字符变量。PUT 函数的结果始终是字符值。

注意：VVALUE 函数（返回变量的格式化值）可以作为 PUT 函数的替代方案。有关此函数的描述，请参阅第 15 章“变量信息函数”。

### 语法
```
PUT (value, format)
```

value 是字符或数值 SAS 变量或表达式。

format 是 SAS 或用户定义的格式。

### 示例
对于这些示例，X = 3（数值），DATE = "21OCT1980"。

| 函数 | 返回值 |
|---|---|
| PUT(X, 3.) | "3" (字符) |
| PUT(7599, MMDDYY10.) | "10/21/1980" |
| PUT(INPUT(DATE, DATE9.), MMDDYY10.) | "21OCT1980" |
| PUT(X, WEEKDATE3.) | "Mon" |

### 程序 10.7：使用格式和 PUT 函数执行表查找

```
* Primary functions: PUT, INPUT;
proc format;
   value item
      1 = 'APPLE'
      2 = 'PEAR'
      3 = 'GRAPE'
      other = 'UNKNOWN';
   value $cost
      'A' - 'C' = '44.45'
      'D' = '125.'
      other = ' .';
run;
data table;
   input Item_no Code $ @8;
   Item_name = put(Item_no, item.);
   Amount = input(put(Code, $cost.), 9.);
datalines;
1 B 2 D 3 X 4 C
;
title "Listing of Data Set TABLE";
proc print data=table noobs;
run;
```

### 说明
为了将项目名称与项目编号关联，PUT 函数获取项目编号的格式化值并将其赋给字符变量 ITEM_NAME。对变量 CODE 使用 PUT 函数的结果是由 $COST 格式定义的字符值。由于 PUT 函数的结果始终是字符值，为了以数值获取金额，INPUT 函数执行字符到数值的转换。在以下列表中，变量 AMOUNT 是数值。

| Item_no | Code | Item_name | Amount |
|---|---|---|---|
| 1 | B | APPLE | 44.45 |
| 2 | D | PEAR | 125.00 |
| 3 | X | GRAPE | . |
| 4 | C | UNKNOWN | 44.45 |

## Function: PUTC

与 INPUTC 和 INPUTN 函数一样，此组中的最后两个函数（PUTC 和 PUTN）分别允许您在运行时指定字符格式或数值格式。

### 目的
与 PUT 函数类似，但字符格式可以在运行时赋值。

### 语法
```
PUTC(value, char-format)
```

value 是字符变量或字符表达式。
char-format 是 SAS 或用户定义的字符格式。

### 示例
对于这些示例，FOR1 = "$GENDER."，FOR2 = "$YESNO."，VALUE1 = "1"，VALUE2 = "2"（$GENDER 和 $YESNO 是用户定义的字符格式）。

| 函数 | 返回值 |
|---|---|
| PUTC(VALUE1, FOR1) | "Male" |
| PUTC(VALUE2, FOR2) | "Yes" |

### 程序 10.8：使用 PUTC 函数在运行时为字符变量赋值

```
* Primary function: PUTC
* Other function: PUT;
proc format;
   value $tool '1' = 'Hammer'
            '2' = 'Pliers'
            '3' = 'Saw';
   value $supply '1' = 'Paper'
            '2' = 'Pens'
            '3' = 'Paperclips';
   value type 1 = '$TOOL.'
            2 = '$SUPPLY.';
run;
data tools_supplies;
   input Type Value $;
   length Name $ 10;
   Format = put(Type, type.);
   Name = putc(Value, Format);
datalines;
1 1
2 1
1 2
2 3
;
title "Listing of Data Set TOOLS_SUPPLIES";
proc print data=tools_supplies noobs;
run;
```

### 说明
在此程序中，PUTC 函数连同一个格式，将适当的值赋给变量 FORMAT。随后，这在 PUTC 函数中用于提供要在 PUTC 函数中使用的适当字符格式（$TOOL 或 $SUPPLY）。数据集 TOOLS_SUPPLIES 的列表如下：

### 数据集 TOOLS_SUPPLIES 的列表

| Type | Value | Name | Format |
|---|---|---|---|
| 1 | 1 | Hammer | $TOOL. |
| 2 | 1 | Paper | $SUPPLY. |
| 1 | 2 | Pliers | $TOOL. |
| 2 | 3 | Paperclips | $SUPPLY. |

## Function: PUTN

### 目的
与 PUT 函数类似，但数值格式可以在运行时赋值。

### 语法
```
PUTN(value, numeric-format)
```

value 是数值变量或表达式。

numeric-format 是 SAS 或用户定义的数值格式。

### 示例
对于这些示例，FOR1 = "GENDER."，FOR2 = "YESNO."，VALUE1 = 1，VALUE2 = 2（GENDER 和 YESNO 是用户定义的数值格式）。

| 函数 | 返回值 |
|---|---|
| PUTN(VALUE1, FOR1) | "Male" |
| PUTN(VALUE2, FOR2) | "Yes" |

### 程序 10.9：使用 PUTN 函数在运行时为字符变量赋值

```
* Primary function: PUTN;

proc format;
   value tool 1 = 'Hammer'
             2 = 'Pliers'
             3 = 'Saw';
   value supply 1 = 'Paper'
                2 = 'Pens'
                3 = 'Paperclips';
run;

data tools_supplies;
   input Type $ Value;
   Name = putn(Value, Type);
datalines;
TOOL. 1
SUPPLY. 1
TOOL. 2
SUPPLY. 2
;
title "Listing of Data Set TOOLS_SUPPLIES";
proc print data=tools_supplies noobs;
run;
```

### 说明
为了使此程序非常简单，实际格式（TOOL 或 SUPPLY）被读入变量 TYPE。然后将此值用于 PUTN 函数，以将数值转换为工具列表或物资列表之一。TOOLS_SUPPLIES 的列表如下所示：

### 数据集 TOOLS_SUPPLIES 的列表

| Type | Value | Name |
|---|---|---|
| TOOL. | 1 | Hammer |
| SUPPLY. | 1 | Paper |
| TOOL. | 2 | Pliers |
| SUPPLY. | 2 | Pens |

## 将变量值设置为 SAS 缺失值的函数

CALL MISSING 是一个非常有用的 CALL 例程，它将其参数的值设置为 SAS 缺失值。它接受数值和字符变量。

当您编写的程序中某些变量被保留，并且需要在 DATA 步骤的不同时间将其值初始化为缺失值时，此 CALL 例程最有用。

## Function: CALL MISSING

### 目的
将其所有参数（数值或字符）设置为 SAS 缺失值。

### 语法
CALL MISSING (<of> Variable-1 <, Variable-n>)

Variable 是数值或字符变量。

如果使用任何形式的变量列表，如 x1-x3、_NUMERIC_、_CHARACTER_ 或 _ALL_，则需要在变量列表前加上关键字 "of"。

### 示例
对于这些示例，x1=9，x2=8，x3=.，c1='Ron'，c2='Cody'。

还定义了一个数组语句：array x[3]；

| 函数 | 返回值 |
|---|---|
| CALL MISSING (x1,x2,x3) | x1=., x2=., x3=. |
| CALL MISSING (of x1-x3) | x1=., x2=., x3=. |
| CALL MISSING (of x[*]) | x1=., x2=., x3=. |
| CALL MISSING (of _numeric_) | x1=., x2=., x3=. |
| CALL MISSING (of _all_) | x1=., x2=., x3=., c1=' ', c2=' ' |





## 程序 10.10: 演示 CALL MISSING 例程

```
**Primary function: CALL MISSING;
title;
data null;
   input x1-x3 (Char1-Char3) ( : $5.);
   file print;
   put "Values before the CALL:" /
       "(x1-x3) = ( 4.) /
       (Char1-Char3) = ($5.)/;
   call missing(of x1-x3,of Char1-Char3);
   put "Values after the CALL:" /
       "(x1-x3) = ( 4.) /
   datalines;
   1 2 3 a b c
   100 . 200 One Two Three
;
```

从以下输出可以看出，此 CALL 例程将其所有参数的值设置为 SAS 缺失值。

```
Values before the CALL:
x1= 1 x2= 2 x3= 3
Char1=a Char2=b Char3=c
Values after the CALL:
x1= . x2= . x3= .
Char1= Char2= Char3=
Values before the CALL:
x1=100 x2= . x3=200
Char1=One Char2=Two Char3=Three
Values after the CALL:
x1= . x2= . x3= .
Char1= Char2= Char3=
```

## 第 11 章

### 州和邮政编码函数

- 简介 335
- 转换 FIPS 代码的函数 336
- FIPNAME 336
- FIPNAMEL 336
- FIPSTATE 337
- 转换州代码的函数 339
- STFIPS 339
- STNAME 339
- STNAMEL 340
- 转换邮政编码的函数 341
- ZIPFIPS 342
- ZIPNAME 342
- ZIPNAMEL 343
- ZIPSTATE 344
- 计算地理距离的函数 346
- GEODIST 346
- ZIP CITYDISTANCE 347

### 简介

此函数组允许您在 FIPS（联邦信息处理标准）代码、邮政编码、两位数字州邮政代码以及州名称和缩写之间进行转换。例如，这些函数让您存储邮政编码并打印出从代码计算得出的州名称或缩写。

SAS 9.2 中添加的两个函数 GEODIST 和 ZIP CITYDISTANCE，分别计算两组经纬度之间或两个邮政编码之间的距离。

### 转换 FIPS 代码的函数

此函数组以 FIPS 代码作为参数，生成大写州名称、混合大小写州名称或两个字符的标准州缩写。

### 函数：FIPNAME

### 用途

将 FIPS 代码转换为大写州名称。

### 语法

`FIPNAME (FIPS-code)`

_FIPS-code_ 是表示标准 FIPS 代码的数值变量或表达式。

### 示例

对于这些示例，`FIPS1 = 27, FIPS2 = 2.`

| 函数 | 返回值 |
|---|---|
| FIPNAME (FIPS1) | MINNESOTA |
| FIPNAME (FIPS2) | ALASKA |
| FIPNAME (34) | NEW JERSEY |
| FIPNAME (999) | 错误写入 SAS 日志 |

有关示例程序，请参见程序 11.1。

### 函数：FIPNAMEL

### 用途

将 FIPS 代码转换为混合大小写州名称。

### 语法

`FIPNAMEL (FIPS-code)`

_FIPS-code_ 是表示标准 FIPS 代码的数值变量或表达式。

### 示例

对于这些示例，FIPS1 = 27, FIPS2 = 2.

| 函数 | 返回值 |
|---|---|
| FIPNAMEL(FIPS1) | Minnesota |
| FIPNAMEL(FIPS2) | Alaska |
| FIPNAMEL(34) | New Jersey |
| FIPNAMEL(999) | 错误写入 SAS 日志 |

有关示例程序，请参见程序 11.1。

### 函数：FIPSTATE

### 用途

将 FIPS 代码转换为两个字符的州代码。

### 语法

FIPSTATE (FIPS-code)

FIPS-code 是表示标准 FIPS 代码的数值变量或表达式。

### 示例

对于这些示例，FIPS1 = 27, FIPS2 = 2.

| 函数 | 返回值 |
|---|---|
| FIPSTATE(FIPS1) | MN |
| FIPSTATE(FIPS2) | AL |
| FIPSTATE(34) | NJ |
| FIPSTATE(999) | 错误写入 SAS 日志 |

## 程序 11.1: 将 FIPS 代码转换为州名称和缩写

```
**Primary functions: FIPNAME, FIPNAMEL, and FIPSTATE;

data fips;
   input Fips @0;
   Upper_state = fipname(Fips);
   Mixed_state = fipnamel(Fips);
   Abbrev = fipstate(Fips);
datalines;
1 2 3 4 5 34 . 50 95 99
;
title "Listing of Data Set FIPS";
proc print data=fips noobs;
run;
```

### 说明

此简单程序将每个 FIPS 代码转换为大写和混合大小写的州名称以及两个字符的州缩写。当这些函数的参数不是有效的 FIPS 代码（截至撰写本文时，范围为 1 到 95）时，州名称为 "INVALID CODE"（大写或混合大小写）或州缩写为两个破折号（例如，FIPS 代码 3）。导致美国境外位置的 FIPS 代码会将领土名称作为值，州缩写的值为 –（例如，FIPS 代码 95）。缺失值会导致所有三个值均为空白。大于有效 FIPS 代码数量的值会导致错误消息打印到日志，并且所有三个函数都会产生缺失值。您可以通过检查以下列表来验证这一点：

### 数据集 FIPS 的列表

| Fips | Upper_state | Mixed_state | Abbrev |
| :--- | :--- | :--- | :--- |
| 1 | ALABAMA | Alabama | AL |
| 2 | ALASKA | Alaska | AK |
| 3 | INVALID CODE | Invalid Code | -- |
| 4 | ARIZONA | Arizona | AZ |
| 5 | ARKANSAS | Arkansas | AR |
| 34 | NEW JERSEY | New Jersey | NJ |
| . | | | |
| 50 | VERMONT | Vermont | VT |
| 95 | PALMYRA ATOLL | Palmyra Atoll | -- |
| 99 | | | |

### 转换州代码的函数

此函数组均以两个字符的州代码作为输入，并返回 FIPS 代码或州名称。

### 函数：STFIPS

### 用途

将两个字符的州代码（例如，'NJ'）转换为 FIPS 代码。

### 语法

STFIPS (state-code)

state-code 是两个字符的标准州缩写。这可以是 SAS 字符变量、表达式或字符常量，可以是大写或小写。

### 示例

对于这些示例，STATE1 = 'NJ' 和 STATE2 = 'nc'。

| 函数 | 返回值 |
|---|---|
| STFIPS(STATE1) | 34 |
| STFIPS(STATE2) | 37 |
| STFIPS('TX') | 48 |
| STFIPS('XX') | 缺失值 |

有关示例程序，请参见程序 11.2。

### 函数：STNAME

### 用途

获取两个字符的州代码（例如，'NJ'）并返回大写字母的州名称。

### 语法

STNAME (state-code)

state-code 是两个字符的标准州缩写。这可以是 SAS 字符变量、表达式或字符常量，可以是大写或小写。

### 示例

对于这些示例，STATE1 = 'NJ' 和 STATE2 = 'nc'。

| 函数 | 返回值 |
|---|---|
| STNAME (STATE1) | NEW JERSEY |
| STNAME (STATE2) | NORTH CAROLINA |
| STNAME ('TX') | TEXAS |

有关示例程序，请参见程序 11.2。

### 函数：STNAMEL

### 用途

将两个字符的州代码（例如，NJ）转换为混合大小写的州名称。

### 语法

STNAMEL (state-code)

state-code 是两个字符的标准州缩写。这可以是 SAS 字符变量、表达式或字符常量，可以是大写或小写。

### 示例

对于这些示例，STATE1 = 'NJ' 和 STATE2 = 'nc'。

| 函数 | 返回值 |
|---|---|
| STNAMEL (STATE1) | New Jersey |
| STNAMEL (STATE2) | North Carolina |
| STNAMEL ('TX') | Texas |

## 程序 11.2: 将州缩写转换为 FIPS 代码和州名称

```
**Primary functions: STFIPS, STNAME, and STNAMEL;
data state_to_other;
    input State $2. @@;
    Fips = stfips(State);
    Upper_name = stname(State);
    Mixed_name = stnamel(State);
datalines;
NY NJ nj NC AL
;
title "Listing of Data Set STATE_TO_OTHER";
proc print data=state_to_other noobs;
run;
```

### 说明

此程序使用三个 ST 函数，获取两个字母的州缩写（大写或小写）并输出 FIPS 代码或州名称。请参见以下列表：

| State | Fips | Upper_name | Mixed_name |
|---|---|---|---|
| NY | 36 | NEW YORK | New York |
| NJ | 34 | NEW JERSEY | New Jersey |
| nj | 34 | NEW JERSEY | New Jersey |
| NC | 37 | NORTH CAROLINA | North Carolina |
| AL | 1 | ALABAMA | Alabama |

### 转换邮政编码的函数

这四个函数以字符或数值邮政编码作为输入，并返回 FIPS 代码、州名称（大写或混合大小写）和州缩写。

### 函数：ZIPFIPS

### 用途

将邮政编码（字符或数值）转换为两位数 FIPS 代码（数值）。

### 语法

`ZIPFIPS (zip-code)`

`zip-code` 是数值变量、表达式或常量（对于以 0 开头的邮政编码，不需要前导 0）或字符变量、表达式或常量。

### 示例

对于这些示例，ZIPN = 12345, ZIPC = '08822'。

| 函数 | 返回值 |
| :--- | :--- |
| ZIPFIPS (ZIPN) | 36 |
| ZIPFIPS (ZIPC) | 34 |
| ZIPFIPS (2*12222) | 51 |

有关示例程序，请参见程序 11.3。

### 函数：ZIPNAME

### 用途

将邮政编码（字符或数值）转换为州名称（大写）。

### 语法

`ZIPNAME (zip-code)`

`zip-code` 是数值变量、表达式或常量（对于以 0 开头的邮政编码，不需要前导 0）或字符变量、表达式或常量。





## 示例

对于这些示例，ZIPN = 12345，ZIPC = '08822'。

| 函数 | 返回值 |
|---|---|
| ZIPNAME(ZIPN) | "NEW YORK" |
| ZIPNAME(ZIPC) | "NEW JERSEY" |
| ZIPNAME(2*12222) | "VIRGINIA" |

示例程序请参见程序 11.3。

## 函数：ZIPNAMEL

### 用途：

将邮政编码（字符或数值）转换为州名称（混合大小写）。

### 语法：

ZIPNAMEL(zip-code)

zip-code 是数值变量、表达式或常量（对于以 0 开头的邮政编码，前导 0 不是必需的）或字符变量、表达式或常量。

### 示例

对于这些示例，ZIPN = 12345，ZIPC = '08822'。

| 函数 | 返回值 |
|---|---|
| ZIPNAMEL(ZIPN) | "New York" |
| ZIPNAMEL(ZIPC) | "New Jersey" |
| ZIPNAMEL(2*12222) | "Virginia" |

示例程序请参见程序 11.3。

## 函数：ZIPSTATE

### 用途：

将邮政编码（字符或数值）转换为标准的两个字符州缩写。

### 语法：

ZIPSTATE(zip-code)

zip-code 是数值变量、表达式或常量（对于以 0 开头的邮政编码，前导 0 不是必需的）或字符变量、表达式或常量。

### 示例

对于这些示例，ZIPN = 12345，ZIPC = '08822'。

| 函数 | 返回值 |
|---|---|
| ZIPSTATE(ZIPN) | "NY" |
| ZIPSTATE(ZIPC) | "NJ" |
| ZIPSTATE(2*12222) | "VA" |

## 程序 11.3：将邮政编码转换为 FIPS 代码、州名称和州缩写

```
**Primary functions: ZIPFIPS, ZIPNAME, ZIPNAMEL, and ZIPSTATE;
data zip_to_other;
   input Zip @6;
   Fips = zipfips(Zip);
   State_caps = zipname(Zip);
   State_mixed = zipnamel(Zip);
   State_abbre = zipstate(Zip);
   format Zip z5.;
datalines;
12345 08822 98765
;
title "Listing of Data Set ZIP_TO_OTHER";
proc print data=zip_to_other noobs;
run;
```

### 说明

此程序对邮政编码使用数值（请记住，这些函数也可以接受字符参数），并返回 FIPS 代码、州名称（大写和混合大小写）以及标准州缩写。请参见以下列表：

数据集 ZIP_TO_OTHER 的列表

| Zip | Fips | State_caps | State_mixed | State_abbre |
|---|---|---|---|---|
| 01234 | 25 | MASSACHUSETTS | Massachusetts | MA |
| 12345 | 36 | NEW YORK | New York | NY |
| 08822 | 34 | NEW JERSEY | New Jersey | NJ |
| 98765 | 53 | WASHINGTON | Washington | WA |

## 程序 11.4：向仅包含城市和邮政编码的地址添加州缩写

```
**Primary function: ZIPSTATE;
data address;
   input #1 Name $30.
         #2 Street $40.
         #3 City & $20. Zip;
   State = zipstate(Zip);
   file print;
   **Create Mailing list;
   put Name
       Street /
       City +(-1) ", " State Zip z5.//;
datalines;
Mr. James Joyce
123 Sesame Street
East Rockaway 11518
Mrs. Deborah Goldstein
87 Hampton Corner Road
Flemington 08822
;
```

### 说明

此程序读取地址的三行。请注意，在第三行中，仅输入了城市和邮政编码。该程序使用 ZIPSTATE 函数获取两个字符的州缩写并将其插入地址中。请注意 INPUT 语句第三行上和号 informat 修饰符的用法。这会导致分隔符为两个或多个空格，以便可以正确读取包含空格的城市名称。请注意，城市名称和邮政编码之间至少有两个空格。然后使用 PUT 语句将地址发送到输出设备（请参见以下列表）。

```
Listing of Data Set ZIP_TO_OTHER
Mr. James Joyce
123 Sesame Street
East Rockaway, NY 11518

Mrs. Deborah Goldstein
87 Hampton Corner Road
Flemington, NJ 08822
```

## 计算地理距离的函数

## 函数：GEODIST

**用途：** 计算两组纬度和经度坐标之间的直线距离（“直线飞行距离”）。默认情况下，距离以千米计算。如果您希望值以英里计算，请务必使用 m 选项。

```
**语法：** `GEODIST(latitude-1, longitude-1, latitude-2, longitude-2 <,options>)`
```

`latitude` 是相对于赤道的南北距离（以度或弧度为单位，默认为度）。赤道以北的位置为正值；赤道以南的位置为负值。`latitude` 的值必须在 0 到 90 或 0 到 -90 之间（以度为单位）或在 -π 到 +π 之间（以弧度为单位）。`longitude` 是相对于本初子午线的东西距离。本初子午线以东的位置为正值；本初子午线以西的位置为负值。`longitude` 的值必须在 0 到 180 或 0 到 -180 之间（以度为单位）或在 -2 π 到 +2 π 之间（以弧度为单位）。

### 选项

- m 指定以英里计算距离。
- k 指定以千米计算距离（默认）。
- d 指定纬度和经度值以度为单位（默认）。
- r 指定纬度和经度值以弧度为单位。

### 示例

对于这些示例，LAT1 = 40，LONG1 = -74，LAT2 = 30，LONG2 = -99。

| 函数 | 返回值 |
| :--- | :--- |
| GEODIST(LAT1, LONG1, LAT2, LONG2, 'm') | 1569.71（四舍五入） |
| GEODIST(LAT1, LONG1, LAT2, LONG2) | 2525.67（四舍五入） |
| GEODIST(45, -90, 46, -91, 'md') | 84.44（四舍五入） |

## 函数：ZIPCITYDISTANCE

### 用途：

计算两个邮政编码之间的直线距离（以英里为单位）。此函数使用邮政编码的中心点进行计算。

### 语法：

```
ZIPCITYDISTANCE(zip-1, zip-2) ;
```

zip 是五位数的美国邮政编码。

注意：要使用此函数，您必须有一个包含美国邮政编码坐标的文件。您可以通过运行以下内容来检查是否有此文件：

```
proc contents data=SASHELP.ZIPCODE;
run;
```

如果您没有邮政编码文件或想确保拥有该文件的最新版本，可以从以下网站下载包含邮政编码信息的传输文件：

http://support.sas.com/rnd/datavisualization/maponline/html/misc.html.

从名称列中选择 Zipcode Dataset 以开始下载过程。下载并解压缩数据集后，必须执行 CIMPORT 过程。

以下是使用 PROC CIMPORT 的示例：

```
proc cimport infile='c:\zipcodes\zipcode_jan09.cpt'
data=sashelp.zipcode;
run;
```

其中 zipcode_jan09.cpt 是从 SAS 网站下载的文件名。

### 示例

对于这些示例，zip1 = 08822 和 zip2 = 78010。

| 函数 | 返回值 |
|---|---|
| ZIPCITYDISTANCE(ZIP1,ZIP2) | 1542.1 |
| ZIPCITYDISTANCE(08822,78010) | 1542.1 |
| ZIPCITYDISTANCE(78010,08822) | 1542.1 |

## 程序 11.5：测量两个坐标或两个邮政编码之间的距离

```
***Primary functions: GEODIST ZIPCITYDISTANCE;
data distance;
*Three Bridges New Jersey: N 40 31.680 W 74 47.968
Camp Verde Texas: N 29 54.597, W 99 04.242;
*See the explanation below to understand the calculations
In the next four lines of code;
ThreeBridges_N = 40 + 31.680/60;
ThreeBridges_W = -(74 + 47.968/60);
CampVerde_N = 29 + 54.597/60;
CampVerde_W = -(99 + 04.242/60);
Distance_Geo = geodist(ThreeBridges_N, ThreeBridges_W,
CampVerde_N, CampVerde_W, 'MD');
Distance_Zip = zipcitydistance(08822, 78010);
run;
title "Distance in Miles between Three Bridges NJ and "
"Camp Verde TX";
proc print data=distance noobs;
run;
```

### 说明

第一个注释中的纬度和经度以度、分和十进制分钟给出，这是大多数 GPS 设备的标准。其他可能的坐标系统是度、分、秒和 UTM（由地质调查图和军队使用）。有几个网站可以在这些不同格式之间进行转换。

如果您以度为单位向 GEODIST 函数提供坐标，则需要将度、分和十进制分钟转换为度。由于每度有 60 分钟，您需要将度数加上分钟值的 1/60。出于兴趣，可能除了作者之外没人关心，这两个地点是作者在新泽西州和德克萨斯州的住所。

请记住，GEODIST 函数的默认结果以千米为单位，因此如果您希望结果以英里为单位，请务必使用 `m` 选项。ZIPCITYDISTANCE 函数的两个邮政编码分别是新泽西州 Three Bridges 和德克萨斯州 Camp Verde 的相应邮政编码。以下是输出：



## 三桥（新泽西）与坎普维德（德克萨斯）之间的英里距离

| 三桥_北纬 | 三桥_西经 | 坎普维德_北纬 | 坎普维德_西经 | 地理距离 | 邮编距离 |
|---|---|---|---|---|---|
| 40.528 | -74.7995 | 29.9100 | -99.0707 | 1548.93 | 1542.1 |

距离的微小差异是由于 SAS 在计算中使用邮编的中心点，而给定的坐标是我两处住所的实际坐标。

## 第 12 章

### 三角函数

- 简介 351
- 三种基本三角函数 351
  - COS 352
  - SIN 352
  - TAN 353
- 三种反三角函数 355
  - ARCCOS 355
  - ARSIN 356
  - ATAN 357

### 简介

与其涵盖所有三角函数，我决定只演示三种基本函数及其反函数。其余三角函数的工作原理基本相同，其使用留给读者作为“练习”。处理三角函数时需要记住的要点是，角度始终以弧度表示。

### 三种基本三角函数

以下语法和示例中的单个程序演示了所有三个函数。

### 函数：COS

用途：计算角度的余弦（以弧度表示）。

语法：COS (_角度_)

_角度_ 是以弧度表示的角度。

注意：将角度（度数）乘以 π/180 可转换为弧度。例如，60 度（1.0472 弧度）的余弦等于 0.5。

### 示例

| 函数 | 返回值 |
|---|---|
| COS (0) | 1 |
| COS (.5236) | .8660 |

注意：.5236 弧度 = 30 度。

### 函数：SIN

用途：计算角度的正弦（以弧度表示）。

语法：SIN (_角度_)

_角度_ 是以弧度表示的角度。

注意：将角度（度数）乘以 π/180 可转换为弧度。例如，30 度（.5236 弧度）的正弦等于 0.5。

### 示例

| 函数 | 返回值 |
|---|---|
| SIN (0) | 0 |
| SIN (.5236) | .5 |

注意：.5236 弧度 = 30 度。

### 函数：TAN

用途：计算角度的正切（以弧度表示）。

语法：TAN (角度)

角度 是以弧度表示的角度。

注意：将角度（度数）乘以 π/180 可转换为弧度。例如，45 度（.7854 弧度）的正切等于 1。

### 示例

| 函数 | 返回值 |
|---|---|
| TAN(0) | 0 |
| TAN(.5236) | .5774 |

注意：.5236 弧度 = 30 度。

### 程序 12.1：创建三角函数表

```
***Primary functions: COS, SIN, TAN
***Other function: CONSTANT;

data trig_table;
   if _n_ = 1 then Pi = constant('pi');
   retain Pi;

do Angle = 0 to 360 by 10;
   Radian = Pi*Angle/180;
   Sin = sin(Radian);
   Cos = cos(Radian);
   Tan = tan(Radian);
   output;
end;

drop Pi Radian;
run;

options ls=72 missing='- ';
title "Table of Basic Trig Functions";
proc report data=trig_table nowd panels=99;
   columns angle sin cos tan;
   define angle / display 'angle' width=5 format=4.;
   define sin / display 'Sin' width=6 format=6.4;
   define cos / display 'Cos' width=6 format=6.4;
   define tan / display 'Tan' width=6 format=6.2;
run;
```

### 说明

CONSTANT 函数是获取 π 准确值的一种便捷方式。出于效率考虑，你意识到不希望在 DATA 步的每次迭代中都计算此值。IF-THEN 语句（IF _N_ = 1）确保计算仅执行一次，而 RETAIN 语句确保在 DATA 步迭代时该值不会被缺失值替换。

在此程序中，为了使输出更简洁，我设置三角函数表以每隔 10 度显示一次数值。为了使输出比标准 PROC PRINT 输出更美观，并在单页上打印多列，我使用了 PROC REPORT。我使用 PROC REPORT 的主要原因之一（因为我很少进行花哨的报告制作）是使用 PANELS 选项。如果将值设置为较大的数字（例如 99），PROC REPORT 会在页面上尽可能多地放置面板，前提是输出行数大于页面大小值（本程序中 PAGESIZE 设置为 22）。以下是该报告生成的漂亮表格：

基本三角函数表

| 角度 | 正弦 | 余弦 | 正切 | 角度 | 正弦 | 余弦 | 正切 |
|---|---|---|---|---|---|---|---|
| 0 | 0.0000 | 1.0000 | 0.00 | 190 | -.1736 | -.9848 | 0.18 |
| 10 | 0.1736 | 0.9848 | 0.18 | 200 | -.3420 | -.9397 | 0.36 |
| 20 | 0.3420 | 0.9397 | 0.36 | 210 | -.5000 | -.8660 | 0.58 |
| 30 | 0.5000 | 0.8660 | 0.58 | 220 | -.6428 | -.7660 | 0.84 |
| 40 | 0.6428 | 0.7660 | 0.84 | 230 | -.7660 | -.6428 | 1.19 |
| 50 | 0.7660 | 0.6428 | 1.19 | 240 | -.8660 | -.5000 | 1.73 |
| 60 | 0.8660 | 0.5000 | 1.73 | 250 | -.9397 | -.3420 | 2.75 |
| 70 | 0.9397 | 0.3420 | 2.75 | 260 | -.9848 | -.1736 | 5.67 |
| 80 | 0.9848 | 0.1736 | 5.67 | 270 | -1.0000 | .0000 | . |
| 90 | 1.0000 | 0.0000 | . | 280 | -.9848 | 0.1736 | -5.67 |
| 100 | 0.9848 | -.1736 | -5.67 | 290 | -.9397 | 0.3420 | -2.75 |
| 110 | 0.9397 | -.3420 | -2.75 | 300 | -.8660 | 0.5000 | -1.73 |
| 120 | 0.8660 | -.5000 | -1.73 | 310 | -.7660 | 0.6428 | -1.19 |
| 130 | 0.7660 | -.6428 | -1.19 | 320 | -.6428 | 0.7660 | -0.84 |
| 140 | 0.6428 | -.7660 | -0.84 | 330 | -.5000 | 0.8660 | -0.58 |
| 150 | 0.5000 | -.8660 | -0.58 | 340 | -.3420 | 0.9397 | -0.36 |
| 160 | 0.3420 | -.9397 | -0.36 | 350 | -.1736 | 0.9848 | -0.18 |
| 170 | 0.1736 | -.9848 | -0.18 | 360 | -.0000 | 1.0000 | -0.00 |
| 180 | 0.0000 | -1.0000 | -0.00 | | | | |

### 三种反三角函数

这些函数计算三种基本三角函数的反函数。给定一个值，这些函数计算一个角度（以弧度表示）。

### 函数：ARCOS

用途：计算反余弦（arccosine）。所得角度以弧度表示。要将弧度转换为度数，请乘以分数 (180/π)。例如，.5 的反余弦为 1.0472，等于 60 度。

语法：ARCOS ( value )

value 是 -1 到 +1 之间的数值。

### 示例

| 函数 | 返回值 |
|---|---|
| ARCOS (.5) | 1.0472 (60 度) |
| ARCOS (1) | 0 |

示例程序请参见程序 12.2。

### 函数：ARSIN

用途：计算反正弦（arcsine）。所得角度以弧度表示。要将弧度转换为度数，请乘以分数 (180/pi)。例如，.5 的反正弦为 0.5236，等于 30 度。

语法：ARSIN( value )

value 是 -1 到 +1 之间的数值。

### 示例

| 函数 | 返回值 |
|---|---|
| ARSIN( .5) | .5236 (30 度) |
| ARSIN(1) | 1.5708 (90 度) |

### 程序 12.2：计算反余弦和反正弦

```
***Primary Functions: ARCOS and ARSIN
***Other function: CONSTANT;

data arc_d_triumph;
   if _n_ = 1 then Pi = constant('pi');
   retain Pi;
   drop Pi;

   do Value = 0 to 1 by .1;
      Cos_radian = arcos(Value);
      Cos_angle = Cos_radian * 180/Pi;
      Sin_radian = arsin(Value);
      Sin_angle = Sin_radian * 180/Pi;
      output;
   end;
run;

title "Listing of data set Arc_D_Triumph";
proc print data=arc_d_triumph noobs;
run;
```

### 说明

对于 0 到 1 之间的每个值，该程序计算对应的反余弦和反正弦值的弧度和度数角度。以下是列表：

| 值 | 余弦弧度 | 余弦角度 | 正弦弧度 | 正弦角度 |
|---|---|---|---|---|
| 0.0 | 1.57080 | 90.0000 | 0.00000 | 0.0000 |
| 0.1 | 1.47063 | 84.2608 | 0.10017 | 5.7392 |
| 0.2 | 1.36944 | 78.4630 | 0.20136 | 11.5370 |
| 0.3 | 1.26610 | 72.5424 | 0.30469 | 17.4576 |
| 0.4 | 1.15928 | 66.4218 | 0.41152 | 23.5782 |
| 0.5 | 1.04720 | 60.0000 | 0.52360 | 30.0000 |
| 0.6 | 0.92730 | 53.1301 | 0.64350 | 36.8699 |
| 0.7 | 0.79540 | 45.5730 | 0.77540 | 44.4270 |
| 0.8 | 0.64350 | 36.8699 | 0.92730 | 53.1301 |
| 0.9 | 0.45103 | 25.8419 | 1.11977 | 64.1581 |
| 1.0 | 0.00000 | 0.0000 | 1.57080 | 90.0000 |

### 函数：ATAN

用途：计算反正切（arctangent）。所得角度以弧度表示。要将弧度转换为度数，请乘以分数 (180/π)。例如，.5 的反正切为 .4646。

语法：ATAN (value)

value 是一个数值。

### 示例

| 函数 | 返回值 |
|---|---|
| ATAN(99999) | 1.5708 (89.9999 度) |
| ATAN(1) | .7854 (45 度) |
| ATAN(10) | 1.47113 (84.2842 度) |





## 程序 12.3：计算反正切

```
**Primary function: ATAN;
**Other function: CONSTANT;

data on_a_tangent;
    if _n_ = 1 then pi = constant('pi');
    retain pi;
    drop Pi;

    do Value = 0 to 10;
        Tan_radian = atan(Value);
        Tan_angle = Tan_radian * 180/pi;
        output;
    end;

run;

title "Listing of Data Set ON_A_TANGENT";
proc print data=on_a_tangent noobs;
run;
```

### 说明

本程序与程序 12.2 类似，只是数值范围为 0 到 10。输出如下：

ON_A_TANGENT 数据集列表

| Value | Tan_radian | Tan_angle |
|---|---|---|
| 0 | 0.00000 | 0.0000 |
| 1 | 0.78540 | 45.0000 |
| 2 | 1.10715 | 63.4349 |
| 3 | 1.24905 | 71.5651 |
| 4 | 1.32582 | 75.9638 |
| 5 | 1.37340 | 78.6901 |
| 6 | 1.40565 | 80.5377 |
| 7 | 1.42890 | 81.8699 |
| 8 | 1.44644 | 82.8750 |
| 9 | 1.46014 | 83.6598 |
| 10 | 1.47113 | 84.2894 |

## 第 13 章 宏函数

- 简介 359
- CALL SYMPUT 360
- CALL SYMPUTX 360
- RESOLVE 363
- CALL EXECUTE 365
- SYMGET 368

### 简介

本章仅介绍在 DATA 步执行期间可使用的宏函数。即使是这些函数也仅作简要讨论。如果要了解这些函数及宏语言中使用的大量函数的更多信息，请参阅当前可用的众多优秀书籍和参考资料。特别是，Michele Burlew 编著的 _SAS 宏编程轻松掌握，第二版_、Art Carpenter 编著的 _Carpenter 的 SAS 宏语言完全指南，第二版_ 以及 _SAS 9.2 宏语言：参考_ 均强烈推荐。

宏 CALL 例程 CALL SYMPUT 和 CALL SYMPUTX 两个用于在 DATA 步执行期间将 DATA 步变量的值赋给现有宏变量。它们还可以在 DATA 步执行期间创建新宏变量并为其赋值。CALL SYMPUT 与 CALL SYMPUTX 之间存在多个差异，如下所示。

CALL SYMPUTX 会对两个参数均执行左对齐并删除尾随空格。CALL SYMPUT 不会对参数执行左对齐，且仅从第一个参数中删除尾随空格。

CALL SYMPUTX 会获取数值，并在将其放入宏变量之前使用 BEST32. 格式对其进行格式化。CALL SYMPUT 使用 12 个字符的字段宽度。

当第二个参数为数值时，CALL SYMPUTX 不会向 SAS 日志写入注释。CALL SYMPUT 会向日志写入注释，说明数值已转换为字符值。

CALL SYMPUTX 允许您指定存储宏变量的符号表；CALL SYMPUT 不允许。

### 函数：CALL SYMPUT

目的：在 DATA 步执行期间为宏变量赋值。

语法：CALL SYMPUT (macro-var, value)

macro-var 是新建或现有宏变量的名称。它可以是带引号的字符常量、字符变量或字符表达式。

value 是字符常量、数值或字符变量，或 DATA 步表达式。请注意，如果 value 为数值，SAS 将执行数值到字符的转换，并向 SAS 日志写入注释。

### 示例

| Function | Returns |
|---|---|
| CALL SYMPUT(CHAR, STRING) | 宏变量 BIGMAC 的值为字符串 HELLO |
| CALL SYMPUT("MAC", STRING) | 宏变量 MAC 的值为字符串 HELLO |
| CALL SYMPUT("MAC", "Goodbye") | 宏变量 MAC 的值为字符串 Goodbye |

### 函数：CALL SYMPUTX

目的：在 DATA 步执行期间为宏变量赋值。在将值赋给宏变量之前，会删除值中的前导和尾随空格。

### 语法：CALL SYMPUTX (macro-var, value <,symbol-table>)

macro-var 是新建或现有宏变量的名称。它可以是带引号的字符常量、字符变量或字符表达式。

value 是字符常量、数值或字符变量，或 DATA 步表达式。

symbol-table 是字符常量、变量或表达式。symbol-table 中的第一个非空字符指定存储宏变量的符号表。以下值作为 symbol-table 中的第一个非空字符是有效的：

- G 将宏变量存储在全局符号表中。
- L 将宏变量存储在当前存在的最局部符号表中。
- F 将宏变量存储在宏变量存在的最局部符号表中；如果宏变量不存在，则将其存储在最局部符号表中。

注意：如果省略 symbol-table，或 symbol-table 为空白，CALL SYMPUTX 将宏变量存储在与 CALL SYMPUT 例程相同的符号表中。

### 示例

| Function | Returns |
| :--- | :--- |
| CALL SYMPUTX(CHAR, STRING) | 宏变量 BIGMAC 的值为字符串 HELLO |
| CALL SYMPUTX("MAC", STRING) | 宏变量 MAC 的值为字符串 HELLO |
| CALL SYMPUTX("MAC"," Goodbye ") | 宏变量 MAC 的值为字符串 Goodbye |

## 程序 13.1：在 DATA 步执行期间使用 SYMPUT 和 SYMPUTX CALL 例程为宏变量赋值

```
**Primary functions: SYMPUT and SYMPUTX;
data test;
   input String $char10.;
   call symput("Notx",String);
   call symputx("Yesx",String);
   datalines;
abc
;
data _null_;
   Nostrip = " " || "&Notx" || " .";
   Strip = " " || "&Yesx" || ".";
   put "Value of Nostrip is " Nostrip;
   put "Value of Strip is " Strip;
run;
```

### 说明

STRING 的值为三个空格，后跟字母 abc，再后跟四个空格。使用 CALL SYMPUT 将此值赋给宏变量 NOTX 时，前导和尾随空格均包含在值中；使用 CALL SYMPUTX 时，前导和尾随空格会被删除。要验证这一点，请查看 DATA _NULL_ 步的结果。它会在宏变量的开头和结尾连接冒号，以便可视化空格。以下是发送到 SAS 日志的两行：

```
Value of Nostrip is : abc :
Value of Strip is :abc:
```

## 程序 13.2：使用由 CALL SYMPUT 和 CALL SYMPUTX 创建的宏变量在步骤之间传递 DATA 步值

```
**Primary functions: SYMPUT and SYMPUTX
**Other functions: STRIP and PUT;
data sum;
   infile "c:\\books\\functions\\data.dta" end=last;
   input n @@;
   sum + n;
   count + 1;
   if last then do;
   call symput("Sum_of_n",strip(put(Sum,3.)));
   call symputx("Number",put(Count,3.));
   end;
run;

title "Listing of Data Set NEXT";
title2 "Summary data: There were &NUMBER values";
title3 "The sum was &SUM_OF_N.";
proc print data=sum noobs;
    var n;
run;
```

### 说明

在此示例中，您希望将 DATA 步中计算的汇总信息放在随后的 PROC PRINT 步的标题中。同时使用 SYMPUT 和 SYMPUTX 以演示它们之间的差异。在第一次调用 SYMPUT 时，需要使用 STRIP 函数从值 SUM 中删除前导和尾随空格，然后再将其赋给宏变量 SUM_OF_N。下一次调用 SYMPUTX 展示了使用此 CALL 例程的优势：宏变量 NUMBER 不包含任何前导或尾随空格。PROC PRINT 的输出如下所示：

| NEXT 数据集列表 |
| 汇总数据：共有 6 个值 |
| 总和为 29 |
| |
| n |
| |
| 1 |
| 6 |
| 3 |
| 4 |
| 8 |
| 7 |

### 函数：RESOLVE

RESOLVE 执行宏表达式。表达式可以是宏变量或宏本身。如果表达式是宏，则返回宏生成的文本。

RESOLVE 和 SYMGET 函数之间存在一些相似之处。SYMGET 在执行期间获取宏变量的当前值。如果在执行期间使用 SYMPUT 修改了宏变量的值，然后调用 SYMGET，则会检索新值。

这两个函数均具有动态特性，因为它们都会在 DATA 步执行期间与宏进行交互。

这是一个超出本书范围的复杂主题。如果要了解 SYMGET 和 RESOLVE 之间差异的更多信息，请参阅知识库中的 [SAS 9.2 宏语言：参考](http://support.sas.com/documentation)。

### 目的：在 DATA 步执行期间将文本表达式中的值返回到 DATA 步变量。

### 语法：`RESOLVE(character-value)`

`character-value` 是带单引号的字符常量、SAS 字符变量的名称，或 DATA 步将其解析为宏文本表达式或 SAS 语句的字符表达式。

### 示例

对于这些示例，CHAR = '&MAC' 且 X=3。请注意此处使用单引号，以便宏处理器不解析参数。&MAC 的值为 "Hello"，&&MAC3 的值为 "Goodbye"。

| Function | Returns |
|---|---|
| RESOLVE (CHAR) | "Hello" |
| RESOLVE ("&MAC" || LEFT (PUT (X,3.))) | "Goodbye" |

## 程序 13.3：在 DATA 步执行期间使用 RESOLVE 将 DATA 步值传递给宏变量

```
***Primary function: RESOLVE;
%let x1 = 10;
%let x2 = 100;
%let x3 = 1000;
data test;
input n @@;
```





```
Value = resolve('&x' || left(put(n,3.)));
put _all_;
datalines;
1 3 2 1
;
```

### 说明

在 DATA 步执行期间，N 的第一个值（1）与值 '&X' 连接，结果为值 '&X1'，进而解析为宏变量 X1 的值，即 10。DATA 步的后续迭代为 RESOLVE 函数的参数赋予不同值。结果是变量 VALUE 的各种值，如 SAS 日志中的以下四行所示。

```
n=1 Value=10 _ERROR_=0 _N_=1
n=3 Value=1000 _ERROR_=0 _N_=2
n=2 Value=100 _ERROR_=0 _N_=3
n=1 Value=10 _ERROR_=0 _N_=4
```

## 函数：CALL EXECUTE

### 用途：

此函数允许你在 DATA 步内执行宏。例如，基于 DATA 步变量的数据值，你可以有条件地执行宏。由于 CALL EXECUTE 在 DATA 步的执行阶段执行，并且宏值在 DATA 步执行前即需要，因此在开始之前，请参阅 Knowledge Base 中的文档 http://support.sas.com/documentation 或专门介绍宏编程的书籍之一，以获取提示。

CALL EXECUTE 生成的 SAS 代码在 DATA 步完成时执行。也就是说，如果你使用 CALL EXECUTE 生成 PROC 调用，则 PROC 要在 DATA 步完成后才执行。

### 语法：

```
CALL EXECUTE (character-value)
```

character-value 是带引号的字符常量、SAS 字符变量的名称，或 DATA 步解析为宏文本表达式或 SAS 语句的字符表达式。

### 示例

对于这些示例，NAME = "%MYMACRO"。

| 函数 | 结果 |
| :--- | :--- |
| CALL EXECUTE ( '%MYMACRO' ) | 执行名为 MYMACRO 的宏 |
| CALL EXECUTE(NAME) | 执行名为 MYMACRO 的宏 |
| CALL EXECUTE ( '%MAC (DSN)' ) | 执行名为 MAC 的宏，并将参数 DSN 传递给该宏 |

### 程序 13.4：使用 CALL EXECUTE 有条件地执行宏

```
***Primary function: CALL EXECUTE;

%macro simple(Dsn=);
   title "Simple listing - today is &sysday";
   proc print data=&Dsn noobs;
   run;
%mend simple;

%macro complex(Dsn=);
   proc means data=&Dsn n mean std clm maxdec=2;
   title "Complex statistics - Friday";
   run;
%mend complex;

data test;
   input x y @@;
   datalines;
   7 5 1 2 3 4 9 8
   ;
   data _null_;
   if "&Sysday" ne "Friday" then call execute("%simple(Dsn=Test)" );
   else call execute("%Complex(Dsn=Test)" );
   run;
```

### 说明

SIMPLE 和 COMPLEX 两个宏分别生成简单的 PROC PRINT 列表或 PROC MEANS 数据汇总。在此示例中，数据集 TEST 包含两个变量 X 和 Y，该数据集在下一个 DATA _NULL_ 步中使用。最后，程序测试自动宏变量 &SYSDAY 的值。如果值不是 "Friday"，则执行 SIMPLE 宏；如果 &SYSDAY 的值是 "Friday"，则执行 COMPLEX 宏。以下列表是在星期二运行此程序时生成的：

```
Simple listing - today is Tuesday

x   y
7   5
1   2
3   4
9   8
```

在星期五运行此程序会生成以下列表：

```
Complex statistics - Friday

The MEANS Procedure

Variable      N     Mean       Std Dev   Lower 95%   Upper 95%
                              CL for Mean CL for Mean

x             4     5.00       3.65      -0.81       10.81
y             4     4.75       2.50      0.77        8.73
```

### 程序 13.5：CALL EXECUTE 的非宏示例

```
***Primary function: CALL EXECUTE;
data execute;
  String = 'proc print data=execute noobs;';
  title 'Listing of data set EXECUTE'; run;";
  drop String;
  infile 'c:\\books\\functions\\data2.dat' end=Last;
  input x;
  if Last then call execute(String);
run;
```

### 说明

此程序演示了 CALL EXECUTE 如何与任何 SAS 代码一起工作。在此示例中，CALL EXECUTE 在 DATA 步读取最后一个数据值后执行存储在 STRING 中的代码。运行此程序的结果仅是 PROC PRINT 的输出，如下所示：

```
Listing of data set EXECUTE
x
2
3
4
7
6
5
```

## 函数：SYMGET

### 用途：

在 DATA 步执行期间获取宏变量的值。

### 语法：

SYMGET (character-value)
character-value 是带引号的字符常量、SAS 字符变量的名称，或 DATA 步解析为宏变量名称的字符表达式。

### 注意：

此参数不包含和号 (&)。

### 示例

对于这些示例，已在开放代码中提交了语句 %LET M = Monday。另外，
语句 CHARVAR = "M"; 是 DATA 步的一部分。

| 函数 | 返回值 |
|---|---|
| SYMGET ( 'M' ) | Monday |
| SYMGET (CHARVAR) | Monday |

### 程序 13.6：使用 SYMGET 函数将宏值分配给 DATA 步变量

```
***Primary function: SYMGET
****Other Function: CATS;

%let x1 = 5;
%let x2 = 10;
%let x3 = 15;
data test;
   Input Type $ Value @@;
   Mult = symget(cats('x',Type));
   New_value = Mult * Value;
   datalines;
   1 5 2 5 3 5
   ;
   title "Listing of Data Set TEST";
   proc print data=test;
   run;
```

### 说明

TYPE 的值从输入数据中读取。CATS 函数连接字符 "X" 和 TYPE，并去除前导和尾随空格。（有关详细信息，请参见第 1 章“字符函数”。）因此，在 DATA 步的第一次迭代中，SYMGET 函数的参数为 "X1"，宏变量 X1 的值为 5。因此，变量 MULT 在第一个观测值中被赋值为 5。数据集 TEST 的以下列表显示，MULT 在三个观测值中分别取值 5、10 和 15。

| 观测值 | Type | Value | Mult | New_value |
|-----|------|-------|------|-----------|
| 1 | 1 | 5 | 5 | 25 |
| 2 | 2 | 5 | 10 | 50 |
| 3 | 3 | 5 | 15 | 75 |

## 第 14 章

### SAS 文件 I/O 函数

- 简介 371
- 确定 SAS 数据集是否存在以及打开和关闭文件的函数 373
- EXIST 373
- OPEN 374
- CLOSE 375
- 返回 SAS 数据集特征的函数 375
- ATTRC 375
- ATTRN 377
- DSNAME 379
- 返回变量信息的函数 381
- VARFMT 381
- VARLABEL 382
- VARLEN 383
- VARNAME 384
- VARNUM 385
- VARTYPE 386

### 简介

本章的函数涉及 SAS 数据集。有函数可用于确定数据集中的观测值数量、字符变量和数值变量的数量，以及与每个变量关联的格式和标签。使用这些函数，你可以轻松获得 PROC CONTENTS 产生的大部分相同信息。

如果需要获取 SAS 变量信息，V 函数也可用，并且可能更方便使用。请参见第 15 章“变量信息函数”。

### 创建测试数据集

本章使用两个 SAS 数据集 TEST 和 MISS 来演示许多函数。以下两个 SAS 程序创建这两个数据集：

```
Program 14.1: Program to create two SAS data sets, TEST and MISS

data test(label="This is the data set label");
   length X3 4;
   input @1 Subj $char3.
       @4 DOB      mmddyy10.
       @14 (X1-X3) (.)
       @18 F_name   $char10.
       @27 L_name   $char15.;
   label Subj = 'Subject'
       DOB  = 'Date of Birth'
       X1   = 'The First X'
       X2   = 'Second X'
       X3   = 'Third X'
       F_name = 'First Name'
       L_name = 'Last Name';
   format DOB mmddyy10. X3 roman.;
   datalines;
00110/21/1946123George   Hincappie
00211/05/1956987Pincus   Zukerman
00701/01/19903..Jose     Juarez
;
data miss;
   input X Y A$ Z1-Z3;
   datalines;
1 2 abc 4 5 6
999 5 xyz 999 4 5
999 999 xxx 9 8 999
2   8 ZZZ 999 999 999
;
proc sort data=test;
   by subj;
run;
title "Listing of Data Set TEST";
proc print data=test noobs label;
run;
title "Listing of Data Set MISS";
proc print data=miss noobs;
run;
```





以下显示了由 PROC PRINT 输出的这两个数据集的列表：

```
Listing of Data Set TEST

                 Third       Date of     The     Second   First
                  X   Subject   Birth     first   X        Name      Last Name
                                                                     X

III               001   10/21/1946        1       2        George    Hincappie
VII               002   11/05/1956        9       8        Pincus    Zukerman
.                 007   01/01/1990        3       .        Jose      Juarez

Listing of Data Set MISS

 X   Y   A   Z1  Z2  Z3

1   2   abc 4   5   6
999 5   xyz 999 4   5
999 999 xxx 9   8   999
2   8   ZZZ 999 999 999
```

## 判断 SAS 数据集是否存在，以及打开和关闭文件的函数

### 函数：EXIST

用途：用于确定 SAS 数据集是否存在。在打开数据集并尝试确定数据集属性之前，这很有用。如果数据集存在，该函数返回 1，否则返回 0。

```
Syntax: EXIST(member-name <,type>)
```

member-name 是 SAS 数据集名称、视图或 SAS 目录。

type 为 data（默认值）或 view。

注意：有关其他数据类型的列表，请参阅 Knowledge Base 中的文档，网址为 http://support.sas.com/documentation。

### 示例

对于这些示例，TEST="MYLIB.MYDATA"。

| 函数 | 返回值 |
|---|---|
| EXIST ( 'MYLIB.MYDATA' ) | 1（如果数据集存在），否则为 0 |
| EXIST ( TEST, VIEW ) | 1（如果数据视图存在），否则为 0 |

有关 EXIST 函数的示例，请参见程序 14.2。

### 函数：OPEN

用途：打开 SAS 数据集并返回数据集 ID。本章中许多函数都需要 ID。如果无法打开数据集，OPEN 返回 0。

语法：OPEN (data-set-name < , 'mode'>)

data-set-name 是形式为 libref.data-set-name 的 SAS 数据集名称。

mode 是一个可选参数，用于指定访问类型。

- I 是默认值，如果可用，则使用随机访问打开文件以供输入。
- IN 使用顺序访问打开文件，允许您重新访问观测值。
- IS 使用顺序访问打开文件，但不允许您重新访问观测值。

### 示例

对于这些示例，TEST="MYLIB.MYDATA"。

| 函数 | 结果 |
|---|---|
| OPEN ( TEST ) | 使用随机访问打开 MYLIB.MYDATA |
| OPEN ( TEST, "IN" ) | 使用顺序访问打开 MYLIB.MYDATA |
| OPEN ( 'MYLIB.FRED' ) | 使用随机访问打开永久 SAS 数据集 MYLIB.FRED |

有关 OPEN 函数的示例，请参见程序 14.2 和 14.3。

### 函数：CLOSE

**用途：** 在使用 OPEN 函数打开 SAS 数据集后将其关闭。最好尽快关闭数据集。

**语法：** CLOSE (dsid)

dsid 是由 OPEN 函数返回的数据集 ID。

### 示例

对于此示例，之前已提交语句 DSID = OPEN("TEST") ；。

| 函数 | 返回值 |
|---|---|
| CLOSE (DSID) | 0（如果操作成功） |

有关 CLOSE 函数的示例，请参见程序 14.2 和 14.3。

## 返回 SAS 数据集特征的函数

ATTRC 和 ATTRN 函数返回有关 SAS 数据集的信息。在函数中，不使用 SAS 数据集名称作为参数之一，而是使用 SAS 数据集 ID (DSID)。该 ID 的值由 OPEN 函数返回。然后可以将此值用作这些函数所需的 DSID 参数。

### 函数：ATTRC

**用途：** 返回有关 SAS 数据集的各种信息。函数名称中的 "C" 指的是 "character"（字符）。原因是该函数可获取的各种信息均为字符值。该函数返回的一些更有用的属性包括数据集标签、用于访问数据集的引擎以及存储数据集的 SAS 库的 LIBREF。

### 语法：ATTRC(dsid, 'attribute')

dsid 是由 OPEN 函数返回的数据集 ID。

attribute 是以下之一，并放在引号中。

> 注意：这不是完整列表。有关完整列表，请参阅 Knowledge Base 中的文档，网址为 http://support.sas.com/documentation。

- charset：返回创建数据集的机器的字符集值。可能的值为 ASCII、EBCDIC、ANSI（OS/2 ANSI 标准 ASCII）和 OEM（OS/2 OEM 代码格式）。
- encrypt：根据数据集是否加密，返回 "YES" 或 "NO"。
- engine：返回访问数据集所需的 SAS 引擎名称。
- label：返回 SAS 数据集标签。
- lib：返回数据集所在的 SAS 库的 LIBREF。
- sorted by：返回 BY 变量的名称。如果数据集未排序，该函数返回空字符串。

### 示例

对于这些示例，已发出语句 DSID = OPEN(TEST) ；。

| 函数 | 返回值 |
|---|---|
| ATTRC(DSID, 'LABEL') | 这是数据集标签 |
| ATTRC(DSID, 'ENGINE') | V9 |
| ATTRC(DSID, 'CHARSET') | ANSI |
| ATTRC(DSID, 'ENCRYPT') | NO |
| ATTRC(DSID, 'SORTEDBY') | SUBJ（如果数据集已排序） |

有关示例程序，请参见程序 14.3。

### 函数：ATTRN

**用途：** 返回有关 SAS 数据集的各种信息。函数名称中的 "N" 指的是该函数返回有关 SAS 数据集的数值信息。该函数返回的一些更有用的属性包括数据集中是否有任何观测值或变量、观测值的数量和变量的数量，以及数据集是否受密码保护。

```
**Syntax:** `ATTRN(dsid, 'attribute')`
```

`dsid` 是由 OPEN 函数返回的数据集 ID。

`attribute` 是以下之一，并放在引号中。

**注意：** 这不是完整列表。有关完整列表，请参阅 Knowledge Base 中的文档，网址为 http://support.sas.com/documentation。

- **any**：指示数据集是否有观测值和/或变量。
- **-1**：指示没有观测值且没有变量。
- **0**：指示没有观测值。
- **1**：指示数据集同时具有观测值和变量。
- **crdte**：是 SAS 数据集的创建日期（作为日期时间变量）。
- **modte**：是数据集最后修改的日期（也是日期时间值）。
- **nlobs**：是逻辑观测值的数量（不包括标记为删除的观测值），且不受可能处于活动状态的任何 WHERE 子句的影响。这是您可能会使用的属性，而不是接下来的两个属性。
- `nlobs`：是逻辑观测值的数量（不包括标记为删除的观测值），包括 FIRSTOBS=、OBS= 和可能生效的任何 WHERE 语句的影响。请注意，此选项会强制系统读取每个观测值，并可能消耗大量计算机资源。
- `nobs`：是物理观测值的数量（包括标记为删除的观测值）。
- `Nvars`：返回数据集中的变量数量。
- `pw`：如果数据集受密码保护，则返回 1，否则返回 0。

### 示例

对于这些示例，已发出语句 `DSID = OPEN (TEST) ；`。

| 函数 | 返回值 |
|---|---|
| ATTRN(DSID, 'ANY') | 1 |
| ATTRN(DSID, 'NOBS') | 3 |
| ATTRN(DSID, 'NOBS') | 3 |
| ATTRN(DSID, 'NVARS') | 7 |

## 程序 14.2：确定 SAS 数据集中观测值数量的宏

```
***Primary functions: OPEN, EXIST, ATTRN, CLOSE;
%macro nobs(Dsn=/ *Data set name * /);
if exist(%dsn) then do;
Dsid = open("&dsn","i");
Nobs = attrn(Dsid,"Nobs");
end;
else Nobs=. ;
rc = close(Dsid);
%mend nobs;
```

```
Using the macro:
data uselt;
   %nobs(Dsn=test);
   put Nobs=;
run;
```

## 说明

这个简短的宏首先使用 EXIST 函数检查数据集是否存在。如果存在，则打开数据集并使用 ATTRN 函数确定观测值的数量。如果数据集不存在，NOBS 将设置为缺失值。最后，CLOSE 函数关闭数据集。您可能希望使用此值创建一个宏变量（使用 CALL SYMPUT），以便根据 SAS 数据集中的观测值数量有条件地执行 SAS 代码。此程序将以下单行写入 SAS 日志：

Nobs=3

有关其他示例程序，请参见程序 14.3。

### 函数：DSNAME

**用途：** 返回与 SAS 数据集 ID（由 OPEN 函数返回）关联的 SAS 数据集名称。

**语法：** `DSNAME (dsid)`

dsid 是由 OPEN 函数返回的 SAS 数据集 ID。

### 示例

对于此示例，之前已提交语句 OSCAR = OPEN ("TEST") ；。

| 函数 | 返回值 |
|---|---|
| DSNAME (OSCAR) | TEST |





## 程序 14.3：使用 SAS I/O 函数确定 SAS 数据集的观测数、变量数及其他特征

```
**Primary functions: OPEN, ATTRC, ATTRN, CLOSE;
title;
data _null_;
   Dsid = open ('test');
   Any = attrn(Dsid,'Any');
   NOBS = attrn(Dsid,'NOBS');
   Nvars = attrn(Dsid,'Nvars');
   Label = attrc(Dsid,'Label');
   Engine = attrc(Dsid,'Engine');
   Charset = attrc(Dsid,'Charset');
   Dsn = dsname(Dsid);
   RC = close(Dsid);
   put "Characteristics of Data Set Test" /
       40*'-' /
       "Dsid =" @11 Dsid /
       "Any =" @11 Any /
       "NOBS =" @11 NOBS /
       "Nvars =" @11 Nvars /
       "Label =" @11 Label /
       "Engine =" @11 Engine /
       "Charset =" @11 Charset /
       "Dsn =" @11 Dsn /
       "RC =" @11 RC;
run;
```

### 说明

OPEN 函数返回一个数据集 ID，该 ID 与 ATTRC 和 ATTRN 函数一起用于标识您想要获取信息的数据集。三个 ATTR 函数返回关于 SAS 数据集的非常有用的信息：是否存在任何变量和/或观测值、观测值的数量以及变量的数量。ATTRC 函数用于确定 SAS 数据集的其他信息，这些信息在大型系统中可能很重要，因为数据集是在不同平台上创建的，并可能使用不同的编码（例如 ANSI、ASCII 或 EBCDIC）来存储字符变量。完成后关闭数据集很重要。在 DATA 步骤中打开的数据集会自动关闭，但尽快关闭任何数据集是一个好习惯。该程序生成的清单如下：

```
Characteristics of Data Set Test
--------------------------------------
Dsid = 1
Any = 1
NOBS = 3
Nvars = 7
Label = This is the data set label
Engine = V9
Charset = ANSI
Dsn = WORK.TEST.DATA
RC = 0
```

## 返回变量信息的函数

有关使用 V 函数获取变量信息的替代方法，请参见第 15 章“变量信息函数”。

### 函数：VARFMT

**用途：** 确定分配给 SAS 数据集变量的格式。如果生成的变量之前未指定长度，则长度将设置为 200。

**语法：** VARFMT(dsid, var-number)

dsid 是由 OPEN 函数返回的 SAS 数据集 ID。

var-number 是反映变量在 SAS 数据集中顺序的数字。该数字由 VARNUM 函数返回。您也可以查看 PROC CONTENTS 的输出。

### 示例

在此示例中，语句 `DSID = OPEN("TEST");` 已事先提交。

| 函数 | 返回值 |
| :--- | :--- |
| VARFMT(DSID, 3) | 标识符为 DSID 的数据集中第 3 个变量的格式：MMDDYY10。 |
| VARFMT(DSID, VARNUM(DSID, "DOB")) | 标识符为 DSID 的数据集中变量 DOB 的格式：MMDDYY10。 |

有关示例程序，请参见程序 14.4。

### 函数：VARLABEL

**用途：** 确定分配给 SAS 数据集变量的标签。如果生成的变量之前未指定长度，则长度将设置为 200。

**语法：** `VARLABEL(dsid, var-number)`

`dsid` 是由 OPEN 函数返回的 SAS 数据集 ID。

`var-number` 是反映变量在 SAS 数据集中顺序的数字。该数字由 VARNUM 函数返回。您也可以查看 PROC CONTENTS 的输出。

### 示例

在此示例中，语句 `DSID = OPEN("TEST") ;` 已事先提交。

| 函数 | 返回值 |
|---|---|
| VARLABEL(DSID, 3) | 标识符为 DSID 的数据集中第 3 个变量分配的标签：Date of Birth。 |
| VARLABEL(DSID, VARNUM(DSID, "DOB")) | 标识符为 DSID 的数据集中变量 GENDER 分配的标签：Date of Birth。 |

有关示例程序，请参见程序 14.4。

### 函数：VARLEN

**用途：** 确定 SAS 数据集变量的存储长度。

**语法：** `VARLEN (dsid, var-number)`

`dsid` 是由 OPEN 函数返回的 SAS 数据集 ID。

`var-number` 是反映变量在 SAS 数据集中顺序的数字。该数字由 VARNUM 函数返回。您也可以查看 PROC CONTENTS 的输出。

### 示例

在此示例中，语句 `DSID = OPEN("TEST") ;` 已事先提交。

| 函数 | 返回值 |
|---|---|
| VARLEN(DSID, 6) | 标识符为 DSID 的数据集中第 6 个变量的长度格式：10。 |
| VARLEN(DSID, VARNUM(DSID, "F_NAME")) | 标识符为 DSID 的数据集中变量 F_NAME 的长度：10。 |

## 程序 14.4：使用 VARFMT、VARLEN 和 VARNUM 函数确定变量的格式、标签和长度属性

```
***Primary functions: OPEN, VARFMT, VARNUM, VARLABEL, VARLEN, CLOSE;
data _null_;
   length Format Label $ 32;
   Dsid = open("test");
   Order = varnum(Dsid,"X3");
   Format = varfmt(Dsid,Order);
   Label = varlabel(Dsid,Order);
   Length = varlen(Dsid,Order);
   RC = close(Dsid);
   put Order= Format= Label= Length=;
run;
```

### 说明

OPEN 函数打开数据集 TEST 并分配一个数据集标识符 (DSID)。VARNUM 函数确定数据集中变量 X3 的顺序 (1)。

注意：创建数据集 TEST 时，LENGTH 语句被放置在 DATA 步骤的顶部，为变量 X3 分配长度，从而使其成为数据集数据描述符中的第一个变量（参见以下输出）。

VARFMT 函数还返回变量 X3 的格式 (ROMAN)。VARLABEL 函数返回标签 "Third X"，VARLEN 函数返回 4，即 DATA 步骤中上述 LENGTH 语句为变量 X3 分配的长度。该程序将以下行打印到 SAS 日志：

Order=1 Format=ROMAN. Label="Third X" Length=4

### 函数：VARNAME

**用途：** 根据 SAS 数据集中的顺序返回 SAS 变量的名称。该数字由 VARNUM 函数返回。您也可以查看 PROC CONTENTS 的输出。

**语法：** VARNAME (dsid, var-number)

dsid 是由 OPEN 函数返回的 SAS 数据集 ID。

var-number 是反映变量在 SAS 数据集中顺序的数字。该数字由 VARNUM 函数返回。您也可以查看 PROC CONTENTS 的输出。

### 示例

在此示例中，语句 `DSID = OPEN("TEST");` 已事先提交。

| 函数 | 返回值 |
| :--- | :--- |
| VARNAME(DSID, 3) | 标识符为 DSID 的数据集中第 3 个变量的变量名：DOB。 |

有关示例程序，请参见程序 14.5。

### 函数：VARNUM

**用途：** 根据变量名返回 SAS 变量在 SAS 数据集中的位置。该函数基本上是 VARNAME 函数的逆函数。

**语法：**

```
VARNUM(dsid, varname)
```

dsid 是由 OPEN 函数返回的 SAS 数据集 ID。

varname 是标识符为 dsid 的 SAS 数据集中的一个变量名。

### 示例

在此示例中，语句 `DSID = OPEN("TEST");` 已事先提交，且 `V = "DOB".`

| 函数 | 返回值 |
| :--- | :--- |
| VARNUM(DSID,"DOB") | 标识符为 DSID 的 SAS 数据集中名为 "DOB" 的变量的位置：3。 |
| VARNUM(DSID, V) | 标识符为 DSID 的 SAS 数据集中名为 "DOB" 的变量的位置：3。 |

## 程序 14.5：根据 SAS 数据集中变量的位置确定变量名，反之亦然

```
**Primary functions: OPEN, VNAME, VARNUM, CLOSE;
data _null_;
   ID = open("test");
   Var_name = VARNAME(ID,1);
   Var_pos = varnum(ID,"DOB");
   RC = close(ID);
   put "The name of the 1st variable in data set test is: " Var_name /
       "The position of variable DOB is: " Var_pos;
run;
```

### 说明

使用 OPEN 函数打开数据集 TEST，并将数据集标识符赋给名为 ID 的变量。VARNAME 函数返回数据集 TEST 中第一个变量的变量名，VARNUM 函数返回数据集 TEST 中变量 DOB 的位置。以下两行写入 SAS 日志：

> 数据集 test 中第 1 个变量的名称是：X3
> 变量 DOB 的位置是：3

### 函数：VARTYPE

**用途：** 确定 SAS 数据集变量是字符型还是数值型。对于字符变量，该函数返回 "C"；对于数值变量，它返回 "N"。

**语法：** VARTYPE (dsid, var-number)

dsid 是由 OPEN 函数返回的 SAS 数据集 ID。

var-number 是反映变量在 SAS 数据集中顺序的数字。该数字由 VARNUM 函数返回。您也可以查看 PROC CONTENTS 的输出。





## 示例

对于本示例，语句 DSID = OPEN ("TEST"); 之前已提交。

| 函数 | | 返回值 |
|---|---|---|
| VARTYPE(DSID, 1) | (变量 X3) | "N" |
| VARTYPE(DSID, 6) | (变量 F_NAME) | "C" |
| VARTYPE(DSID, 3) | (变量 DOB) | "N" |

## 程序 14.6：用于显示数据集属性（如观测数、变量数、变量列表、变量类型、格式、标签等）的通用宏

```
***Primary functions: EXIST, OPEN, ATTRN, ATTRC, VARNAME, VARTYPE,
VARLEN, VARFMT, VARLABEL, and CLOSE;

%macro dsn_info(Dsn= /* Data set name */);
title;
data _null_;
  file print;
  if not exist("&dsn") then do;
    put "Data set &dsn does not exist";
    stop;
  end;

  Dsid = open("&dsn","i");
  Nvars = attrn(Dsid,"Nvars");
  Nobs = attrn(Dsid,"Nobs");
  Charset = attrc(Dsid,"Charset");
  Engine = attrc(Dsid,"Engine");
  Encrypt = attrc(Dsid,"Encrypt");
  Label = attrc(Dsid,"Label");
  Sort = attrc(Dsid,"Sortedby");

  put "Information for Data Set &dsn" /
      "72*'-'" //;
  if not missing(Label) then put "Data set Label is: " Label;
  put "Data set created with engine: " Engine /
      "Data set used: " Charset;
  if Encrypt = "YES" then put "Data set is encrypted";
  else put "Data set is not encrypted";
  if Sort = " " then put "Data set is not sorted";
  else put "Data set is sorted by: " Sort /;
  put
      "Number of Observations: " Nobs /
      "Number of Variables: " Nvars /;

@72 '-' //;
***** Variable Information ****** //
@1 "Variable Name"
@20 "Type"
@26 "Length"
@34 "Format"
@47 "Label"/
@72 '-' //;
do i = 1 TO Nvars;
   Name = varname(Dsid,i);
   Type = vartype(Dsid,i);
   if Type = "C" then Type = "Char,";
   else if Type = "N" then Type = "Num,";
   Length = varlen(Dsid,i);
   Fmt = varfmt(Dsid,i);
   Label = varlabel(Dsid,i);
   put @1 Name
       @20 Type
       @26 Length
       @34 Fmt
       @47 Label;
end;
RC = close(Dsid);
run;
%mend dsn_info;
```

### 说明

这个相当长的宏使用了本章中描述的大多数函数，以生成 PROC CONTENTS 的非常紧凑的等效物。您可以对其进行自定义，以仅生成您认为有用的信息。VARTYPE 函数用于确定变量是字符型还是数值型。

调用宏 %dsn_info(Dsn=Test) 将生成以下输出：

| 关于数据集 test 的信息 |
| --- |
| 数据集标签为：这是数据集标签 |
| 数据集使用的引擎为：V9 |
| 使用的字符集：ANSI |
| 数据集未加密 |
| 数据集按以下内容排序：Subj |
| 观测数：3 |
| 变量数：7 |
| ***** 变量信息 ***** |
| 变量名 | 类型 | 长度 | 格式 | 标签 |
| --- | --- | --- | --- | --- |
| X3 | Num | 4 | ROMAN. | 第三个 X |
| Subj | Char | 3 | | 主题 |
| DOB | Num | 8 | MMDDYY10. | 出生日期 |
| X1 | Num | 8 | | 第一个 X |
| X2 | Num | 8 | | 第二个 X |
| F_name | Char | 10 | | 名 |
| L_name | Char | 15 | | 姓 |

## 第 15 章

### 变量信息函数

- 简介 391
- 确定 SAS 变量信息的函数 392
- VTYPE 392
- VTYPEX 393
- VLENGTH 394
- VNAME 396
- VLABEL 399
- CALL VNEXT 399
- VVALUE 402

- 确定格式信息的函数 403
- VFORMAT 404
- VFORMATD 404
- VFORMATN 405
- VFORMATW 405

- 确定 informat 信息的函数 406
- VINFORMAT 406
- VINFORMATD 407
- VINFORMATN 407
- VINFORMATW 408

## 简介

本章中的所有函数都返回有关 SAS 变量的信息。例如，VNAME 在给定数组引用的情况下返回变量的名称。VTYPE 用于确定变量是字符型还是数值型。与上一章列出的 VAR 函数相比，这些函数的优势在于获取变量信息不需要 OPEN 函数。

## 确定 SAS 变量信息的函数

### 函数：VTYPE

用途：确定变量是字符型还是数值型。

语法：VTYPE( variable )

variable 是 SAS 变量的名称。

注意：默认情况下，此函数的结果是长度为 1 的字符变量。分别对字符型和数值型变量返回值 "C" 或 "N"。

### 示例

| 函数 | 返回值 |
|---|---|
| VTYPE (NUM) 其中 NUM 是数值型变量 | "N" |
| VTYPE (CHAR) 其中 CHAR 是字符型变量 | "C" |

有关示例，请参见程序 15.2。

### 函数：VTYPEX

用途：确定变量是字符型还是数值型。

语法：VTYPEX (expression)

expression 是求值为 SAS 变量名称的表达式。

注意：默认情况下，此函数的结果是长度为 1 的字符变量。分别对字符型和数值型变量返回值 "C" 或 "N"。

### 示例

| 函数 | 返回值 |
| :--- | :--- |
| VTYPEX ('X' || '1') 其中 X1 是数值型变量 | "N" |
| VTYPEX ('CH' || 'AR') 其中 CHAR 是字符型变量 | "C" |

## 程序 15.1：创建用于大多数 V 函数的测试数据集

```
proc format;
   value yesno 1='yes' 0='no';
   invalue read 0-5 = 777
         6-9 = 888
         other = 999;
run;
data var;
   informat Char $char1. y read2. z 3.2 Money dollar5.;
   input #1 x @1
         @2 Char $char1.
         @3 y read2.
         @5 z 3.2
         @8 Money dollar5.
         @13 (a1-a1) (1.)
         @16 Date mmddyy10.;
   format x yesno. Money dollar8.2 z 7.4;
   label x = 'The x variable'
         y = 'Pain scale'
         Money = 'Housing cost';
   array oscar[3] a1-a3;
   datalines;
   IB 31231,765987
   ON 86543,123234
   ;
```

## 程序 15.2：使用 VTYPE 和 VTYPEX 确定变量的类型（数值型或字符型）

```
**Primary functions: VTYPE, VTYPEX;
data Char_num;
   set var;
   Type_x = vtype(x);
   Type_char = vtype(Char);
   Type_a1 = vtype('a1' || put(3-2.1,1.));
run;

title "Listing of Data Set CHAR_NUM";
proc print data=char_num noobs;
run;
```

### 说明

由于变量 X 和 A1 均为数值型，VTYPE 和 VTYPEX 函数返回 "N"。请注意，TYPE_A1 的表达式求值为 "A1"，这是一个数值型变量的名称。同一表达式不能用作 VTYPE 的参数。TYPE_CHAR 是字符型变量，VTYPE 函数返回 "C"。请注意，无需预定义生成的字符变量的长度——默认长度设置为 1。以下是输出列表：

| Char | y | z | Money | x | a1 | a2 | a3 | Date | Type_x | char | Type_char |
|---|---|---|---|---|---|---|---|---|---|---|---|
| B | 777 | 1.2300 | $1765.00 | yes | 9 | 8 | 7 | . | N | C | N |
| N | 888 | 6.5400 | $9123.00 | no | 2 | 3 | 4 | . | N | C | N |

### 函数：VLENGTH

### 用途：

返回变量的存储长度（在编译时确定）。有关用途类似的函数，请参见第 1 章“字符函数”中的 LENGTH 函数。

### 语法：

```
VLENGTH(variable)
```

variable 是 SAS 变量的名称。

### 示例

这些示例中的变量取自程序 15.1。

| 函数 | 返回值 |
|---|---|
| VLENGTH (CHAR) | 1 |
| VLENGTH (Y) | 8 |
| VLENGTH (MONEY) | 8 |

## 程序 15.3：确定字符型和数值型变量的存储长度

```
***Primary function: VLENGTH;

data _null_;
length y 4 Name $ 20;
x = 123;
y = 123;
Char = 'abc';
Long = 'this is a long character variable';
Pad = 'a'; ****a followed by 4 blanks;
Name = 'Frank';

L_x = vlength(x);
L_y = vlength(y);
L_char = vlength(Char);
L_long = vlength(Long);
L_pad = vlength(Pad);
L_name = vlength(Name);

put L_x = /
L_y = /
L_char = /
L_long = /
L_pad = /
L_name = ;

run;
```





## 说明

VLENGTH 函数用于确定 SAS 数据集中变量的存储长度。接下来显示了发送到 SAS 日志的部分输出。请特别注意，PAD 的长度（5）是存储长度，而不是 LENGTH 函数返回的值。

```
L_x=8
L_y=4
L_char=3
L_long=33
L_pad=5
L_name=20
```

## 函数：VNAME

**用途：** 返回 SAS 变量的名称。当您想确定特定数组元素引用的是哪个变量时，它最有用。请注意，还有一个同名的 CALL 例程可完成相同的任务。

**语法：** `VNAME (variable-reference)`

`variable-reference` 通常是一个数组元素。您应使用 LENGTH 语句来保存此函数的结果。否则，结果将是一个长度为 200 的字符变量。

## 示例

对于这些示例，之前已提交语句 ARRAY NUMS[*] X2-X3 Y Z;。

| 函数 | 返回值 |
|---|---|
| VNAME (NUMS[4]) | "Y" |
| VNAME (NUMS[2]) | "X2" |

## 程序 15.4：将所有数值 999 替换为 SAS 缺失值，并提供更改所在变量名称列表的程序

```
**Primary functions: VNAME, SYMPUTX
**Other functions: DIM, MISSING;
**This data step determines the number of numeric
variables in the data set and assigns it to a macro variable (N);
```

```
data _null_;
set miss;
array nums{*} numeric_;
call symputx('n',dim(nums));
stop;
run;
```

```
data _null_;
set miss end=Last;
file print;
array nums{*} numeric_;
length Names1-Names&n $ 32;
array names{&n};
array howmany{&n};
retain Names1-Names&n;
do i = 1 to dim(nums);
if nums[i] = 999 then do;
nums[i] = .;
names[i] = vname(nums[i]);
howmany[i] + 1;
end;
end;
if Last then do i = 1 to &n;
if not missing(Names[i]) then
put howmany[i] "Values of 999 converted to missing for variable "
Names[i];
end;
run;
```

## 说明

第一个 DATA _NULL_ 数据步骤使用特殊名称 _NUMERIC_ 来引用 MISS 数据集中的所有数值变量。DIM 函数确定此数量，对 SYMPUTX 的调用将此值赋给宏变量 N。

下一个数据步骤设置一个名为 NUMS 的数组来表示 'N' 个数值变量，以及另一个名为 NAMES 的数组来保存这些变量的变量名。请注意，NAMES 的长度直接在 ARRAY 语句中设置（32），因此不需要 LENGTH 语句。随着 DO 循环的执行，每个数值变量都会被测试是否存在值 999，如果是，则该值将转换为 SAS 缺失值，并且计数器（HOWMANY[I]）会递增以跟踪进行了多少次替换。该程序生成的列表如下：

```
Listing of Data Set CHAR_NUM
2 Values of 999 converted to missing for variable X
1 Values of 999 converted to missing for variable Y
2 Values of 999 converted to missing for variable Z1
1 Values of 999 converted to missing for variable Z2
2 Values of 999 converted to missing for variable Z3
```

## 程序 15.5：编写一个通用宏，将特定值（例如 999）的所有出现替换为 SAS 缺失值，并生成显示每个变量替换次数的报告

```
;***Primary functions: VNAME, CALL SYMPUT
****Other functions: DIM, LEFT, PUT, MISSING;
%macro replace_missing (
    Dsn=, /* the sas data set name */
    Miss_value= /* the value of the missing value */
    );
title "Report on data set &Dsn";
data _null_;
    set &Dsn;
    array nums(*) _numeric_;
    call symput('n',dim(nums));
    stop;
run;
data _null_;
    set &Dsn end=Last;
    file print;
    array nums(*) _numeric_;
    array names{&n} $ 32 _temporary_ ;
    array howmany[&n] $ 32 _temporary_ ;
    do i=1 to dim(nums);
        if nums(i) = &Miss_value then do;
            nums(i) = .;
            Names[i] = vname(nums(i));
            howmany[i] + 1;
        end;
    end;
    if Last then do i = 1 to &n;
        if not missing(Names[i]) then
            put howmany[i]
        "Values of &Miss_value converted to missing for variable " names[i];
    end;
run;
%mend replace_missing;
```

## 说明

此宏基本上与前一个程序相同。唯一的区别是，数据集名称和要替换的值作为调用参数传递给宏。为了确保其正常工作，我这样调用了宏（注意：数据集 MISS 是在程序 14.1 中创建的）：

```
%replace_missing(Dsn=miss,Miss_value=999)
```

并生成了与前一个列表相同的输出。

## 函数：VLABEL

**用途：** 返回与 SAS 变量关联的标签。如果变量未关联标签，则该函数返回变量名。如果保存标签的变量未指定长度，则默认长度为 200。

**语法：** VLABEL (_变量_)

_变量_ 是 SAS 变量的名称。VLABEL 不接受用于变量名的表达式。为此目的请使用 VLABELX。

## 示例

对于这些示例，VAR1 = 'X' 且 VAR2 = 'Z'。

| 函数 | 返回值 |
|---|---|
| VLABEL(VAR1) | "The X variable" |
| VLABEL(VAR2) | "Z" |
| VLABEL ('X') | "The X variable" |

有关示例，请参见程序 15.8。

## 函数：CALL VNEXT

**用途：** 确定一个或多个数据步骤变量的名称、类型和长度。对该例程的每次连续调用都会返回 SAS 数据集中下一个变量的信息。

**语法：** CALL VNEXT (_名称_ <, _类型_ <,_长度_>>)

名称 是将保存变量名的变量的名称。您应在调用该例程之前使用 LENGTH 语句设置此变量的长度。如果 名称 的值为空白，或者该例程在数据步骤中第一次被调用，则 名称 将被替换为 SAS 数据集中第一个变量的名称。在后续调用中，名称 将按变量在 SAS 数据集中的顺序，依次获得每个变量的名称。在所有名称都返回后，VNEXT 将向 名称 返回一个空白值。

类型 是一个可选参数。如果包含，它是将保存变量类型的变量的名称（'C' = 字符，'N' = 数值）。在调用该例程之前，将此变量的长度设置为 1。

长度 是一个可选参数。如果包含它，则还必须提供一个变量名来保存类型值。此变量将是一个数值变量，并将是该变量的存储长度。

## 示例

这些示例中的变量取自程序 15.1。

| 函数 | 名称 | 类型 | 长度 |
| :--- | :--- | :--- | :--- |
| CALL VNEXT (NAME, TYPE, LENGTH) 第 1 次调用 | X | N | 8 |
| CALL VNEXT (NAME, TYPE, LENGTH) 第 2 次调用 | CHAR | C | 1 |

## 程序 15.6：确定 SAS 数据集中所有变量的名称、类型和长度

```
***Primary function: CALL VNEXT;

data var_info;
   if 0 then set var;
   length Var_name $ 32 Var_type $ 1;
   do until (missing(Var_name));
      call vnext(Var_name,Var_type,Var_length);
      if not missing(Var_name) then output;
   end;
   keep Var_;
run;

title "Listing of Data Set VAR_INFO";
proc print data=var_info noobs;
run;
```

## 说明

使用 IF 0（永远为假）的技巧使您可以在不实际读取数据集中任何数据值的情况下确定变量信息。在编译 SET 语句时，会打开数据集，并将数据集中的变量添加到数据步骤 PDV 中。在执行期间，SET 语句永远不会执行。但是，PDV 包含数据集的所有变量，因此我们现在可以使用 CALL VNEXT 枚举所有变量。

请注意，VAR_NAME 和 VAR_TYPE 在调用 VNEXT 之前都已分配长度。由于 VNEXT 在没有更多变量可读时，会向第一个参数中命名的变量返回一个空白值，因此它被用作测试，以确定何时停止 DO 循环的执行。以下是 VAR_INFO 的列表：

数据集 VAR_INFO 的列表

| Var_name | Var_type | Var_length |
| :--- | :--- | :--- |
| Char | C | 1 |
| y | N | 8 |
| z | N | 8 |
| Money | N | 8 |
| x | N | 8 |
| a1 | N | 8 |
| a2 | N | 8 |
| a3 | N | 8 |
| Date | N | 8 |
| Var_name | C | 32 |
| Var_type | C | 1 |
| Var_length | N | 8 |
| _ERROR_ | N | 8 |
| _N_ | N | 8 |





## 函数：VVALUE

### 目的
获取变量的格式化值。此函数与 PUT 函数有一定相似之处。例如，如果您在 DATA 步中为变量关联了格式，则 VVALUE 函数将返回一个值，类似于 PUT 函数，其中 PUT 函数的第二个参数是相关格式。如果您之前未为结果变量定义长度，则将其赋予长度 200。相比之下，使用 PUT 函数创建的变量的长度将是最长的格式化值。

### 语法
VVALUE (variable)

`variable` 是字符型或数值型变量的名称。

### 示例

在此示例中，Gender 的值为 'M'，并格式化为 "Male"。Date 为 2009 年 5 月 1 日，并使用 DATE9. 格式进行格式化。x 的值为 23，且未格式化。

| 函数 | 返回值 |
|---|---|
| VVALUE(Gender) | "Male" |
| VVALUE(Date) | "01May2009" |
| VVALUE(x) | "23" |

请注意，除非之前已分配长度，否则每个返回值的长度将为 200。

### 程序 15.7：演示 VVALUE 函数

```
***Primary functions: VVALUE, PUT;
proc format;
   value $gender 'M'='Male';
                  'F'='Female';
   value age   low-20='Group 1'
               21-30 = 'Group 2';
run;

data test_vvalue;
   input _gender : $1. age date : mmddyy10.;
   length V_Date $ 9 V_Age $ 8;
   format Gender $gender. Age. Date date9.;
   V_Gender = vvalue(Gender);
   V_Age = vvalue(Age);
   V_Date = vvalue(Date);
   **** the storage length of V_Gender is 200;
   V_Age = vvalue(Age);
   V_Date = vvalue(Date);
   Put_Gender = put(Gender,$gender.);
   **** the storage length of Put_Gender is 6;
   datalines;
   M 23 10/21/1946
   F 77 11/23/2009
   x 2 9/16/2001
   ;
   title "Listing of TEST_VVALUE";
   proc print data=test_vvalue noobs;
   run;
```

### 说明

GENDER 使用 $GENDER 格式进行格式化。AGE 使用 AGE 格式进行格式化。请注意，结果始终为字符值，除非之前已定义长度，否则长度为 200。如果您比较 V_Gender 和 Put_Gender 的值，它们相同，只是存储长度不同。

以下是输出：

| 性别 | 年龄 | 日期 | V_Date | V_Age | V_Gender | Put_Gender |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Male | Group 2 | 21OCT1946 | 21OCT1946 | Group 2 | Male | Male |
| Female | 77 | 23NOV2009 | 23NOV2009 | 77 | Female | Female |
| x | Group 1 | 16SEP2001 | 16SEP2001 | Group 1 | x | x |

## 确定格式信息的函数

此组相关函数也具有相应的 VnameX 函数（VFORMATX、VFORMATNX 等）。它们都返回有关格式的信息。

## 函数：VFORMAT

### 目的
返回与变量关联的格式名称。如果格式与字符型变量关联，则名称包含 $；如果包含宽度，则名称也包含宽度。对于数值型变量，名称还包括小数点右侧的值。例如，可能的返回值为 $CHAR15 和 DOLLAR8.2。

### 语法
VFORMAT(variable)

variable 是 SAS 变量名。

### 示例

这些示例中的变量取自程序 15.1。

| 函数 | 返回值 |
|---|---|
| VFORMAT (CHAR) | $CHAR. |
| VFORMAT (MONEY) | DOLLAR8.2 |

有关示例，请参见程序 15.8。

## 函数：VFORMATD

### 目的
返回与变量关联的格式小数位数值。

### 语法
VFORMATD(variable)

variable 是 SAS 变量名。

### 示例

这些示例中的变量取自程序 15.1。

| 函数 | 返回值 |
|---|---|
| VFORMATD (Z) | 4 |
| VFORMATD (MONEY) | 2 |

有关示例，请参见程序 15.8。

## 函数：VFORMATN

### 目的
返回与变量关联的格式名称。如果格式为字符型变量，则名称包含 $，但不包括小数位数的宽度。

### 语法
VFORMATN(variable)

variable 是 SAS 变量名。

### 示例

这些示例中的变量取自程序 15.1。

| 函数 | 返回值 |
|---|---|
| VFORMATN(CHAR) | $CHAR |
| VFORMATN(MONEY) | DOLLAR |

有关示例，请参见程序 15.8。

## 函数：VFORMATW

### 目的
返回与变量关联的格式宽度。

### 语法
VFORMATW(variable)

variable 是 SAS 变量名。

### 示例

这些示例中的变量取自程序 15.1。

| 函数 | 返回值 |
|---|---|
| VFORMATW(CHAR) | 1 |
| VFORMATW(MONEY) | 8 |

有关示例，请参见程序 15.8。

## 确定输入格式信息的函数

此组函数与前一节中描述的 VFORMAT 函数类似，不同之处在于它们返回输入格式信息。

## 函数：VINFORMAT

### 目的
返回与变量关联的输入格式名称。如果输入格式与字符型变量关联，则名称包含 $；如果包含宽度，则名称也包含宽度。对于数值型变量，名称还包括小数点右侧的值。例如，可能的返回值为 $CHAR15 和 DOLLAR8.2。

### 语法
VINFORMAT (variable)

variable 是 SAS 变量名。

### 示例

这些示例中的变量取自程序 15.1。

| 函数 | 返回值 |
|---|---|
| VINFORMAT (Y) | READ2. |
| VINFORMAT (MONEY) | DOLLAR5. |
| VINFORMAT (CHAR) | $CHAR1. |

有关示例，请参见程序 15.8。

## 函数：VINFORMATD

### 目的
返回与变量关联的输入格式小数位数值。

### 语法
VINFORMATD (variable)

variable 是 SAS 变量名。

### 示例

这些示例中的变量取自程序 15.1。

| 函数 | 返回值 |
|---|---|
| VINFORMATD (Z) | 2 |
| VINFORMATD (MONEY) | 0 |

有关示例，请参见程序 15.8。

## 函数：VINFORMATN

### 目的
返回与变量关联的输入格式名称。如果输入格式与字符型变量关联，则名称包含 $，但不包括小数位数的宽度。

### 语法
VINFORMATN (variable)

variable 是 SAS 变量名。

### 示例

这些示例中的变量取自程序 15.1。

| 函数 | 返回值 |
|---|---|
| VINFORMATN (Y) | READ |
| VINFORMATN (MONEY) | DOLLAR |

有关示例，请参见程序 15.8。

## 函数：VINFORMATW

### 目的
返回与变量关联的输入格式宽度。

### 语法
VINFORMATW(variable)

variable 是 SAS 变量名。

### 示例

这些示例中的变量取自程序 15.1。

| 函数 | 返回值 |
|---|---|
| VINFORMATW(Z) | 3 |
| VINFORMATW(MONEY) | 5 |

有关示例，请参见程序 15.8。

### 程序 15.8：演示多种 SAS V 函数

```
***Primary functions: VFORMAT, VFORMATD, VFORMATN, VFORMATW, VINFORMAT,
***VINFORMATD, VINFORMATN, VINFORMATW, VLABEL;
data vfunc;
   set varf(obs=1);
   length Vformat_x Vformat_y Vformat_char Vformat_money
         Vformatn_x Vformatn_y Vformatn_char Vformatn_money $8.
         Vinformat_x Vinformat_y Vinformat_char Vinformat_money $8.
         Vlabel_x Vlabel_y Vlabel_char Vlabel_money $ 40;

****primary functions;
Vformat_x = vformat(x);
Vformat_y = vformat(y);
Vformat_char = vformat(Char);
Vformat_money = vformat(Money);
Vformatn_x = vformatn(x);
Vformatn_y = vformatn(y);
Vformatn_char = vformatn(Char);
Vformatn_money = vformatn(Money);
Vformatw_x = vformatw(x);
Vformatw_y = vformatw(y);
Vformatw_char = vformatw(Char);
Vformatw_money = vformatw(Money);
Vformatd_x = vformatd(x);
Vformatd_y = vformatd(y);
Vformatd_char = vformatd(Char);
Vformatd_money = vformatd(Money);

****informat functions;
Vinformat_x = vinformat(x);
Vinformat_y = vinformat(y);
Vinformat_char = vinformat(Char);
Vinformat_money = vinformat(Money);
Vinformatn_x = vinformatn(x);
Vinformatn_y = vinformatn(y);
Vinformatn_char = vinformatn(Char);
Vinformatn_money = vinformatn(Money);
Vinformatw_x = vinformatw(x);
Vinformatw_y = vinformatw(y);
Vinformatw_char = vinformatw(Char);
Vinformatw_money = vinformatw(Money);
Vinformatd_x = vinformatd(x);
Vinformatd_y = vinformatd(y);
Vinformatd_char = vinformatd(Char);
Vinformatd_money = vinformatd(Money);

****Label information;
Vlabel_x = vlabel(x);
Vlabel_y = vlabel(y);
Vlabel_char = vlabel(Char);
Vlabel_money = vlabel(Money);

run;

title "Listing of Data Set VFUNC";
proc print data=vfunc noobs heading=h;
   var V;
run;
```

### 说明

此程序非常简单。每个 V 函数都用于数据集 VAR 中的四个变量。数值型变量的输入格式名称为 F，除非使用了显式 INFORMAT 语句。字符型变量的小数位数值为 0。检查以下列表将帮助您澄清这一组 V 函数。





```
Listing of Data Set VFUNC
Vformatn_ Vformatn_ Vformatn_ Vformatn_ Vformatn_ Vformatn_ Vformatn_
x y char money x y char
YESNO3. BEST12. $1. DOLLAR8. YESNO BEST $
Vformatn_ Vformatn_ Vformatn_ Vformatn_ Vformatn_ Vformatn_
money x y char money x
DOLLAR F. READ2. SCHAR1. DOLLARS5. F
Vinformatn_ Vinformatn_ Vinformatn_ Vlabel_x Vlabel_y Vlabel_
y char money Char
READ SCHAR DOLLAR The x variable Pain scale Char
Vformatw_ Vformatw_ Vformatw_ Vformatw_ Vformatw_ Vformatd_
Vlabel_money x y char money x y
Housing cost 3 12 1 8 0 0
Vformatd_ Vformatd_ Vformatw_ Vformatw_ Vformatw_ Vformatw_
char money x y char money
0 2 0 2 1 5
Vformatd_ Vformatd_ Vformatd_ Vformatd_
x y char money
0 0 0 0
```

## 第 16 章
### 位逻辑函数

- 简介 411
- BNOT 412
- BAND 413
- BOR 414
- BXOR 414

### 简介

我怀疑你在日常编程中不会发现这些位操作函数有任何常规用途。不过，它们很有趣，我认为编写一个简短的程序来演示四个逻辑函数（AND、NOT、OR、异或）会很有趣。我省略了其余两个函数，它们用于将位向右或向左移动。我决定包含这四个位函数的一个原因是，异或函数（BXOR）在密码中有应用，而我长期以来一直对代码和密码感兴趣。

此函数集合对位字符串执行逻辑操作。作为快速复习，请记住：当 A 和 B 都为真时，A AND B 为真；NOT A 会反转值（0 变 1 或 1 变 0）；当 A 或 B 为真，或 A 和 B 都为真时，A OR B 为真；当 A 或 B 为真但不同时为真时，A XOR（异或）B 为真。下表总结了这些规则：

| 操作 | A | B | 结果 |
|---|---|---|---|
| 非 A | 1 | | 0 |
| | 0 | | 1 |
| A 与 B | 0 | 0 | 0 |
| | 0 | 1 | 0 |
| | 1 | 0 | 0 |
| | 1 | 1 | 1 |
| A 或 B | 0 | 0 | 0 |
| | 0 | 1 | 1 |
| | 1 | 0 | 1 |
| | 1 | 1 | 1 |
| A 异或 B | 0 | 0 | 0 |
| | 0 | 1 | 1 |
| | 1 | 0 | 1 |
| | 1 | 1 | 0 |

描述之后是演示这些函数的程序。

### 函数：BNOT

**目的：** 对参数取反，即 1 变为 0，反之亦然。

**语法：** `BNOT (numeric-value)`

_numeric-value_ 是一个数值，为 0 或正数，且不缺失。

### 示例

对于这些示例，X = 5（二进制为 0101），Y = 12（二进制为 1100）。

| 函数 | 返回值 |
|---|---|
| BNOT (X) | 二进制中最右侧 4 位为 1010，其余位为 1。（等于 4294967290） |
| BNOT (Y) | 二进制中最右侧 4 位为 0011，其余位为 1（等于 4294967283） |

### 函数：BAND

**目的：**

对两个位字符串执行逻辑与操作。作为复习，请记住，两个逻辑变量之间的与操作仅在两个参数都为真时才为真（1），否则为假（0）。

**语法：**

```
BAND (numeric-value-one, numeric-value-two)

numeric-value-one is a numeric value that is zero or positive and is not missing.

numeric-value-two has the same properties as numeric-value-one.
```

**示例**

对于这些示例，X = 5（二进制为 0101），Y = 12（二进制为 1100）。

```
X = 0 1 0 1 = 5
Y = 1 1 0 0 = 12
BAND (X, Y) = 0 1 0 0 = 4
```

| 函数 | 返回值 |
|---|---|
| BAND (X, Y) | 4（二进制为 0100） |

### 函数：BOR

Purpose: 对两个位字符串执行逻辑或操作。作为复习，请记住，两个逻辑变量之间的或操作在任一或两个参数为真时为真（1），否则为假（0）。

**语法：** BOR (numeric-value-one, numeric-value-two)

numeric-value-one is a numeric value that is 0 or positive and is not missing.
numeric-value-two has the same properties as numeric-value-one.

**示例**

对于这些示例，X = 5（二进制为 0101），Y = 12（二进制为 1100）。

```
X = 0 1 0 1 = 5
Y = 1 1 0 0 = 12
BOR (X, Y) = 1 1 0 1 = 13
```

| 函数 | 返回值 |
|---|---|
| BOR (X, Y) | 13（二进制为 1101） |

### 函数：BXOR

Purpose: 对两个位字符串执行逻辑异或操作。作为复习，请记住，两个逻辑变量之间的异或操作在一个（但不是两个）参数为真时为真（1），否则为假（0）。（实际上，异或只是一个住在高档社区的或。）

> 注：使用异或函数对文本消息进行编码和解码有一些有趣的应用。这些内容将在加密和解密程序之后讨论。

**语法：**

`BXOR(numeric-value-one, numeric-value-two)`

numeric-value-one is a numeric value that is 0 or positive and is not missing.

numeric-value-two has the same properties as numeric-value-one.

**示例**

对于这些示例，X = 5（二进制为 0101），Y = 12（二进制为 1100）。

```
X = 0 1 0 1 = 5
Y = 1 1 0 0 = 12
BXOR (X, Y) = 1 0 0 1 = 9
```

| 函数 | 返回值 |
| :--- | :--- |
| BXOR (X, Y) | 9（二进制为 1001） |

### 程序 16.1：演示位逻辑函数

```
***Primary functions: BAND, BNOT, BOR, BXOR;
title "Demonstrating the Bitwise Logical Functions";
data _null_;
file print;
input;
@1 x binary4. /
@1 y binary4. /
@1 Afraid binary8.;
And = band(x,y);
Not = bnot(Afraid); ***'get it, be not afraid?';
Or = bor(x,y);
Xor = bxor(x,y);
format x y And Or Xor binary8.
put x = Afraid= Not= binary8. /
And= Afraid= / 60*'-' //
x= Or= Xor= Not=;
datalines;
0101
1100
11110000
;
```

### 说明

虽然位逻辑函数适用于任何数值参数，但当以二进制字符串读取或输出数字时更有意义。在此程序中，X 和 Y 的值使用 BINARY4. 输入格式读入，而变量 AFRAID 使用 BINARY8. 输入格式读入。同样，函数生成的值也使用 BINARY 格式输出。以下是输出清单：

```
Demonstrating the Bitwise Logical Functions
x=0101 y=1100 Afraid=11110000
...........................................
And=0100 Or=1101 Xor=1001 Not=00001111
```

### 程序 16.2：使用密钥对文本进行加密和解密

```
***Primary functions: BXOR, RANK, BYTE
***Other functions: SUBSTR (used on both sides of the equal sign), DIM;
data encode;
array l[5] $ 1;
array num[5];
array xor[5];
retain Key 173;
Input String $char5.;
do i = 1 to dim(l);
l[i] = substr(String,i,1);
num[i] = rank(l[i]);
xor[i] = bxor(num[i],Key);
end;
keep Xor1-Xor5;
datalines;
ABCDE
Help
;
title "Encoded Message";
proc print data=encode noobs;
var Xor1-Xor5;
run;
data decode;
array l[5] $ 1;
array num[5];
array xor[5];
retain Key 173;
length String $ 5;
set encode;
do i = 1 to dim(l);
num[i] = bxor(xor[i],Key);
l[i] = byte(num[i]);
substr(String,i,1) = l[i];
end;
drop i;
run;

title "Decoding output";
proc print data=decode noobs;
    var String;
run;
```

### 说明

此程序是将异或函数应用于密码学的一个有趣示例。首先，让我解释一下为什么异或在这里非常有用。假设你有一个二进制字符串 11010010 和一个密钥 10101010。如果在这两个字符串之间使用异或，你将得到：01111010。有趣的是，你可以通过再次对编码字符串和密钥使用异或来**反转**此过程。因此，结果 01111010 与密钥 10101010 的异或是原始二进制字符串 11010000。

由于这只是一个演示程序，文本字符串的长度被设置为 5。显然，你可以将其扩展为任何你喜欢的长度。如果你愿意，也可以使用更长的密钥。顺便说一句，RETAIN 语句既用于在整个程序期间将 KEY 值保留在 PDV（程序数据向量）中，也用于将其初始（且唯一）值设置为 173。

在开始将文本转换为代码之前，你使用 SUBSTR 函数将原始字符串中的每个字母放入数组的元素中，每个变量一个字符。由于你想将文本转换为代码，而位逻辑函数仅适用于数值参数，因此你使用 RANK 函数将一个数字（ASCII 或 EBCDIC 排序序列）与每个字母关联。例如，大写 A 等于 65，大写 B 等于 66，依此类推。BXOR 函数用于对每个数值和 KEY 执行异或操作。因此，如果你想当间谍，可以将 ENCODE 数据集发送给某人，并确保收件人拥有密钥。编码后的文本如下：

| 加密消息 |
|---|
| xor1 | xor2 | xor3 | xor4 | xor5 |
| 236 | 239 | 238 | 233 | 232 |
| 229 | 200 | 193 | 221 | 141 |





程序的解码部分与编码部分类似。对每个编码值和密钥执行异或运算。得到的字母是原始文本，并使用等号左侧的 SUBSTR 函数将它们放置在新字符串的适当位置。这种用法（参见第 1 章）允许您将单个字符放置在字符变量的任何位置。解码后的文本被还原为原始消息，如下所示：

```
Decoding output
String
ABCDE
Help
```

## 加密和解密宏

接下来的两个宏是通用加密和解密宏，它们使用异或函数（BXOR）和均匀随机数函数。加密时不使用单个密钥，密钥实际上是一个随机数种子，进而生成一整套密钥，每个待加密文档中的字符对应一个密钥。事实证明，如果你拥有一个与要加密的文档长度相同的真正随机密钥，那么该加密在理论上是无法破解的！在间谍行业，高安全性消息可以使用“一次性密码本”来传输（据我所闻）。这种系统的问题是，加密消息的接收者需要将密钥副本保存在某个地方，可能放在保险箱里，但可能会被盗或以其他方式泄露。

## 程序 16.3：编写通用加密和解密宏

```
**Primary functions: BXOR, RANK, BYTE
**Other functions: SUBSTR (used on the left-hand side of the equal sign), DIM, RANUNI;
%macro encode(Dsn=,
 File_name=, /* Name of the SAS data set to hold the encrypted message */
 /* The name of the raw data file that holds the plain text */,
Key=
/* A number of your choice which will be the
seed for the random number generator. A
large number is preferable */);
%let len = 80;
data &dsn;
array l(&len) $ 1 _temporary_; /* each element holds a character
of plain text */
array num(&len) _temporary_; /* a numerical equivalent for each
letter */
array xor(&len);
retain key &key;
infile "&file" name= pad;
input @1 @1 Scharlen..;
do i = 1 to dim(l);
l[i] = substr(string,i,1);
num[i] = rank(l[i]);
xor[i] = bxor(num[i],ranuni(key));
end;
keep xor1-xor&len;
run;
%mend encode;
```

```
%macro decode;
/* Name of the SAS data set to hold the
encrypted message */,
Key=
/* A number that must match the key of
the enciphered message */);
%let len = 80;
data decode;
array l(&len) $ 1 _temporary_;
array num(&len) _temporary_;
retain key &key;
set &dsn;
do i = 1 to dim(l);
num[i] = bxor(xor[i],ranuni(Key));
l[i] = byte(num[i]);
substr(string,i,1) = l[i];
end;
drop i;
run;
title "Decoding Output";
proc print data=decode noobs;
var String;
run;
%mend decode;
```

下面是示例调用序列：

```
%encode (Dsn=code, File_name=c:\books\functions\plaintext.txt,
key=17614353)
%decode (Dsn=code, Key=17614353)
```

## 说明

调用参数是将保存加密消息的输出 SAS 数据集的名称；原始明文消息的完整路径和文件名；以及一个密钥值（实际上是随机数函数的种子）。

为了使程序更易于适应，我将每行文本的最大长度分配给了一个宏变量（LEN）。如果需要，您可以将宏中的 &LEN 值替换为固定值，例如 80。

L 数组存储明文消息中的每个单个字符。NUM 数组使用 RANK 函数为每个字符值分配一个数值等效值。BXOR 函数在每个数值等效值与使用 RANUNI 函数生成的随机数（并使用 KEY 值作为种子）之间执行异或运算。由于您不需要数据集中的任何 L 或 NUM 变量，因此这些数组定义为 _临时_ 以使程序更高效。

生成的数据集就是您可以传输给间谍朋友的内容。希望您已安排他或她知道密钥的值。也许密钥值可以以某种方式从日期计算得出。

解密宏只是反转该过程。在这里，您为随机数函数使用相同的种子，因此生成相同的随机数系列。我怀疑随机系列可能取决于系统，因此您可能需要确保您和您的间谍朋友都在使用 PC 或大型机等系统。此外，您需要确保两个系统使用相同的编码系统（ASCII 或 EBCDIC）。

一旦 DECODE 宏为每个字母重新计算了数值，BYTE 函数（RANK 函数的逆函数）将这些数字转换回明文字母。最后，SUBSTR 函数将这些字符中的每一个放置在 STRING 变量的适当位置。我不知道 NSA 及其超级计算机是否能轻松破解此代码。但是，如果他们的机器上未运行 SAS，他们将会遇到很多麻烦！

无论如何，我希望您喜欢这种对 BXOR 函数的新颖用法。编写它时我玩得很开心！

## 函数列表

| 函数 | 页码 |
|----------|------|
| ABS | 273 |
| ANYALNUM | 17 |
| ANYALPHA | 18 |
| ANYDIGIT | 19 |
| ANYLOWER | 23 |
| ANYPNCT | 20 |
| ANYSPACE | 21 |
| ANYUPPER | 22 |
| ARCOS | 355 |
| ARSIN | 356 |
| ATAN | 357 |
| ATTRC | 375 |
| ATTRN | 377 |
| BAND | 413 |
| BNOT | 412 |
| BOR | 414 |
| BXOR | 414 |
| CALL SORTC (call routine) | 176 (SAS 9.2) |
| CALL SORTN (call routine) | 174 (SAS 9.2) |
| CAT | 62 |
| CATQ | 66 (SAS 9.2) |
| CATS | 63 |
| CATS (call routine) | 58 |
| CATT | 64 |
| CATT (call routine) | 59 |
| CATX | 65 |
| CATX (call routine) | 60 |
| CEIL | 226 |
| CHAR | 54 (SAS 9.2) |
| CHOOSEC | 121 |
| CHOOSEN | 123 |
| CLOSE | 375 |
| COALESCE | 284 |
| COALESCEC | 128 |
| COMPARE | 78 |
| COMPBL | 11 |
| COMPCOST (call routine) | 81 |
| COMPGED | 82 |
| COMPLEV | 84 |
| COMPRESS | 12 |
| CONSTANT | 268 |
| COS | 352 |
| COUNT | 114 |
| COUNTC | 116 |
| COUNTW | 118 (SAS 9.2) |
| DATE | 184 |
| DATEJUL | 214 |
| DATEPART | 195 |
| DATETIME | 185 |
| DAY | 191 |
| DHMS | 183 |





| 函数 | 页码 |
|------|------|
| DIF | 318 |
| DIFn | 318 |
| DIM | 219 |
| DSNAME | 379 |
| EXECUTE (调用例程) | 365 |
| EXIST | 373 |
| EXP | 276 |
| FACT | 279 |
| FIND | 32 |
| FINDDC | 34 |
| FINDW | 39 (SAS 9.2) |
| FIPNAME | 336 |
| FIPNAMEL | 336 |
| FIPSTATE | 337 |
| FIRST | 55 (SAS 9.2) |
| FLOOR | 227 |
| GAMMA | 281 |
| GEODIST | 346 (SAS 9.2) |
| HBOUND | 223 |
| HMS | 184 |
| HOLIDAY | 212 |
| HOUR | 193 |
| IFC | 129 |
| IFN | 282 |
| INDEX | 42 |
| INDEXC | 42 |
| INDEXW | 41 |
| INPUT | 321 |
| INPUTC | 324 |
| INPUTN | 326 |
| INT | 229 |
| INTCK | 197 |
| INTNX | 205 |
| IQR | 245 |
| JULDATE | 215 |
| JULDATE7 | 216 |
| LAG | 316 |
| LAGn | 316 |
| LARGEST | 251 |
| LBOUND | 223 |
| LEFT | 70 |
| LENGTH | 111 |
| LENGTHC | 112 |
| LENGTHM | 112 |
| LENGTHN | 113 |
| LOG | 277 |
| LOG10 | 277 |
| LOWCASE | 7 |
| MAX | 248 |
| MDY | 180 |
| MEAN | 241 |
| MEDIAN | 242 |
| MIN | 247 |
| MINUTE | 193 |
| MISSING | 125 |
| MISSING (调用例程) | 333 |
| MOD | 270 |
| MONTH | 189 |
| N | 238 |
| NLITERAL | 136 |
| NMISS | 239 |
| NOTALNUM | 26 |
| NOTALPHA | 27 |
| NOTDIGIT | 28 |
| NOTLOWER | 30 |
| NOTUPPER | 29 |
| NVALID | 138 |
| OPEN | 374 |
| ORDINAL | 257 |
| PCTL | 255 |
| PROPCASE | 9 |
| PRXCHANGE (调用例程) | 168 |
| PRXFREE (调用例程) | 171 |
| PRXMATCH | 152 |
| PRXNEXT (调用例程) | 164 |
| PRXPAREN | 166 |
| PRXPARSE | 150 |
| PRXPOSN (调用例程) | 160 |
| PRXSUBSTR (调用例程) | 156 |
| PUT | 327 |
| PUTC | 329 |
| PUTN | 331 |
| QTR | 189 |
| RAND | 310 |
| RANGE | 244 |
| RANK | 132 |
| RANNOR | 303 |
| RANNOR (调用例程) | 308 |
| RANUNI | 290 |
| RANUNI (调用例程) | 302 |
| REPEAT | 133 |
| RESOLVE | 363 |
| REVERSE | 135 |
| RIGHT | 72 |
| ROUND | 230 |
| SCAN | 97 |
| SCAN (调用例程) | 102 |
| SECOND | 194 |
| SIN | 352 |
| SMALLEST | 249 |
| SOUNDEX | 89 |
| SPEDIS | 92 |
| SQRT | 275 |
| STD | 245 |
| STFIPS | 339 |
| STNAME | 339 |
| STNAMEL | 340 |
| STRIP | 77 |
| SUBSTR | 46 |
| SUBSTRN | 52 |
| SUM | 242 |
| SYMGET | 368 |
| SYMPUT (调用例程) | 360 |
| SYMPUTX (调用例程) | 360 |
| TAN | 353 |
| TIME | 185 |
| TIMEPART | 196 |
| TODAY | 184 |
| TRANSLATE | 106 |
| TRANWRD | 109 |
| TRIM | 73 |
| TRIMN | 75 |
| TRUNC | 234 |
| UPCASE | 6 |
| VARFMT | 381 |
| VARLABEL | 382 |
| VARLEN | 383 |
| VARNAME | 384 |
| VARNUM | 385 |
| VARTYPE | 386 |
| VERIFY | 44 |
| VFORMAT | 404 |
| VFORMATD | 404 |
| VFORMATN | 405 |
| VFORMATW | 405 |
| VINFORMAT | 406 |
| VINFORMATD | 407 |
| VINFORMATN | 407 |
| VINFORMATW | 408 |
| VLABEL | 399 |
| VLENGTH | 394 |
| VNAME | 396 |
| VNEXT (调用例程) | 399 |
| VTYPE | 392 |
| VTYPEX | 393 |
| VVALUE | 402 |
| WEEK | 190 |
| WEEKDAY | 191 |
| YEAR | 188 |
| YRDIF | 209 |
| ZIPCITYDISTANCE | 347 (SAS 9.2) |
| ZIPFIPS | 342 |
| ZIPNAME | 342 |
| ZIPNAMEL | 343 |
| ZIPSTATE | 344 |

## 索引

### A

- 缩写，将单词转换为 110-111
- ABS 函数 266, 273-274
- 地址列表，在其中定位邮政编码 157-158
- AGE 格式 403
- 年龄
  - 计算 186, 211, 228-230
  - 分组 232-233
- 按姓氏字母顺序列表 101-102
- 与符号 (&) 346, 368
- AND 函数 411, 413
- ANYALNUM 函数 17-18
- ANYALPHA 函数 18-19, 24
- ANYDIGIT 函数 19-20, 24-25
- ANYDTDTE10. 输入格式 44
- ANYDTDTE 输入格式 327
- ANYLOWER 函数 23
- ANYPUNCT 函数 20-21
- ANYSPACE 函数 21-22, 25
- ANYUPPER 函数 22
- ARCOS 函数 355
- 区号，从电话号码中提取 161-162
- 数组
  - 背景信息 219
  - 计算数据集中的变量数量 222
  - 确定数组边界 223-224
  - 设置缺失值 220-221
- 数组引用，作为 CALL 例程的参数 176
- ARRAY 语句
  - DIM 函数和 221
  - RANK 函数和 132
  - 用缺失值替换数值 397
  - SET 语句 221
  - SUBSTR 函数和 49

### 数组

- 确定元素数量 219-220
- 多维 223
- 排序函数和 173, 175-176
- ARSIN 函数 356-357
- 星号 (*) 219, 221
- ATAN 函数 357-358
- ATTRC 函数
  - 数据集 ID 和 376, 380
  - 显示数据集属性 387
  - 功能 375-376
- 属性，数据集 387-389
- ATTRN 函数
  - 数据集 ID 和 377, 380
  - 显示数据集属性 387
  - 功能 375, 377-379
- 移动平均 317
- 平均测试分数 253-255

### B

- 逆向书写 135-136
- BAND 函数 413, 415
- 伯努利分布 312
- BEST32. 格式 359
- BINARY4. 输入格式 416
- BINARY8. 输入格式 416
- 二进制分布 312
- 位逻辑函数 411-420
- 空格
  - CALL 例程处理 57-58
  - 将多个转换为单个 11-12
  - 从字符串中删除 70-78
- 血压，计算变化 318-321
- BNOT 函数 412-413, 415
- BOR 函数 414-415
- 冒泡排序算法 262
- BXOR 函数
  - 背景信息 411





- BXOR 函数（续）
- 使用密钥对文本进行加密 416-417
- 加密和解密宏 418-420
- 功能 414-415
- BYTE 函数 420

### C
- CALL CATS 例程 58-59, 61
- CALL CATT 例程 59, 61
- CALL CATX 例程 60-61
- CALL COMPCOST 例程
  - COMPGED 函数和 88-89
  - 功能 81-82
  - 模糊匹配和 89
- CALL EXECUTE 例程 365-368
- CALL MISSING 例程 333-334
- CALL PRXCHANGE 例程 168-170
- CALL PRXFREE 例程 171-172
- CALL PRXNEXT 例程 164-166
- CALL PRXPOSN 例程 160-163
- CALL PRXSUBSTR 例程 156-159
- CALL RANNOR 例程 308-310
- CALL RANUNI 例程 302
- CALL 例程
  - 作为参数的数组引用 176
  - 串联字符串 57-58, 61
  - DO 循环和 105
  - 处理空白 57-58
  - LENGTH 函数和 58
  - LENGTH 语句和 58-60
  - Perl 正则表达式和 155
  - PRXPARSE 函数和 150
  - 随机函数和 288-290
  - 正则表达式和 155
  - 排序值 173-177
- CALL SCAN 例程 102-106
- CALL SORTC 例程
  - 背景信息 173
  - 常量和 176
  - 功能 176-177
  - 在观测值内排序值 261
- CALL SORTN 例程
  - 背景信息 173
  - 通过丢弃最低分计算成绩 253, 259
  - 功能 174-176
  - 在观测值内排序值 261, 263
- CALL STREAMINIT 例程 311, 313
- CALL SYMPUT 例程 359-363, 379
- CALL SYMPUTX 例程 359-363, 397
- CALL VNEXT 例程 399-401
- 在字符串中大写字母 5-10
- 捕获缓冲区 147, 160, 170
- 笛卡尔积 91, 96
- 大小写
  - 另请参阅 UPCASE 函数
  - 更改 5-10
  - 忽略 96
- CAT 函数
  - 串联运算符 (||) 和 62
  - COUNT C 函数和 69
  - 例程之间的差异 57, 68
  - FIND C 函数和 69
  - 功能 62-63
  - LENGTH 语句和 62-65, 67
- CATQ 函数 57, 66-67, 69
- CATS 函数 57, 63-64, 68-69, 369
- CATT 函数 57, 64-65, 68
- CATX 函数 10, 57, 65-66, 69
- CEIL 函数
  - 演示 233-234
  - 功能 122, 226-227
  - INT 函数和 227
  - 模拟随机掷骰子 293
- CEILIZ 函数 225
- CHAR 函数 54-56
- $CHAR. 输入格式 70-71, 86
- $CHAR3. 输入格式 172
- $CHAR10. 输入格式 80
- $CHAR15. 格式 404
- $CHAR15. 输入格式 71, 406
- 字符函数
  - 更改大小写 5-10
  - 比较字符串 78–97
  - 计算字符串长度 111–114
  - 计算字符串中的字母或子字符串 114–121
  - 将字符串分为单词 97–106
  - 提取字符串的部分 46–57
  - 连接多个字符串 10, 57–69
  - 其他字符串函数 121–142
  - 从字符串中删除空白 70–78
  - 从字符串中删除字符 11–16
  - 搜索字符 16–46
  - 字符变量的存储长度 3–5
  - 在字符串中替换字母或单词 106–111
- _CHARACTER_ 关键字 221–222
- 字符到数值转换 14–15, 321–332
- 字符值
  - 设置为缺失值 220–221
  - 排序 176–177
  - 变量和 322
- 字符变量
  - 在运行时分配值 330–332
  - 字符值和 322
  - 计算数量 222
  - 确定 392–403
  - 格式和 404
  - 输入格式和 406
  - 存储长度 3–5, 111, 395–396
  - 数据集中的变量信息 400–401
- CHART 过程 307
- $CHARw. 输入格式 71
- 带 Yates 校正的卡方 274
- CHOOSEC 函数 121–123
- CHOOSEN 函数 123–125
- CIMPORT 过程 348
- 数据清洗 171–172
- CLOSE 函数
  - 数据集 ID 和 375
  - 确定变量名 386
  - 功能 375, 379
- COALESCE 函数 284–285
- COALESCEC 函数 128–129, 284
- 冒号 (:) 44, 224
- COMMA11. 输入格式 15
- COMPARE 函数 78–81
- 比较
  - 常量 234–236
  - 字符串 78–97
- 比较运算符 (=) 80
- COMPBL 函数 11–12
- COMPGED 函数
  - CALL COMPCOST 例程和 88–89
  - 演示 86–87
  - 功能 81–84
  - 模糊匹配和 89
  - 广义编辑距离方法和 82
  - 忽略大小写 96
  - n-文字和 83
  - SPEDIS 函数和 92
  - VALIDVARNAME 系统选项和 84
- COMPLEV 函数
  - 演示 86–87
  - 功能 81, 84–85
  - 模糊匹配和 89
  - 忽略大小写 96
  - Levenshtein 编辑距离方法和 84
  - n-文字和 85
  - SPEDIS 函数和 92
- COMPRESS 函数
  - 转换混合单位的数值 37
  - 从字符串中提取电话号码 159
  - 功能 12–16
- 连接多个字符串 10, 57–69
- 串联运算符 (||)
  - CALL 例程和 57–58, 61
  - CAT 函数和 62
  - TRIM 函数和 57, 61, 75
- 条件 SET 语句 222
- CONSTANT 函数 268-270, 354
- 常量
  - CALL SORTIC 例程和 176
  - 比较 234-236
  - 计算 268-270
  - 欧拉常数 268
  - 机器 268-269
  - 机器精度 268
  - 数学 268-269
  - 引号和 4
- CONTENTS 过程
  - 文件 I/O 函数和 371
  - LENGTH 函数和 111
  - NVALID 函数和 141
  - 字符变量的存储长度 4-5
  - VARFMT 函数和 381
  - VARLABEL 函数和 382
  - VARLEN 函数和 380
  - VARNAME 选项 4
  - VARTYPE 函数和 386, 388
- 转换
  - 字符大小写 5-10
  - 字符到数值 14-15, 321-332
  - 日期值 214-217
  - FIPS 代码 336-338, 339, 341, 342
  - 混合数转小数 100
  - 多个空白转单个 11-12
  - 数值到字符 321-332
  - 混合单位的数值 36-37
  - 社会安全号码 14-15
  - 州代码 337-341, 344
  - 单词转缩写 110-111
  - ZIP 代码 341-346
- COS 函数 352-353
- $COST 格式 328
- COUNT 函数 114-116
- COUNTC 函数
  - CAT 函数和 69
  - 功能 114, 116-118
  - 修饰符和 116-117
- 计数
  - 字符串中的字母或子字符串 114-121
  - 字符字符串中的数字位数 15-16
  - 字符串中的单词 105-106
- COUNTW 函数
  - 计算字符串中的单词 105
  - 分隔符 118-119
  - 演示 120-121
  - 功能 114, 118-120
  - 修饰符和 119-120

### D
- 短横线 (-) 13-14, 44
- 数据清洗 171-172
- 数据集 ID (DSID)
  - ATTRC 函数和 376, 380
  - ATTRN 函数和 377, 380
  - CLOSE 函数和 375
  - 定义 374
  - DSNAME 函数和 379-381
  - OPEN 函数和 374-375
- 数据集
  - 选择每第 n 个观测值 271-272
  - 关闭 380
  - 计算其中的变量数量 222-223
  - 创建 187, 372-373, 393-394
  - 确定是否存在 373-374
  - 确定其中的变量信息 400-401
  - 显示属性 387-389
  - 列出内容 255
  - 返回特征 375-381
- DATA 步
  - 关闭数据集 380
  - 执行宏 365-368
  - 释放资源 171
  - 获取宏变量值 368-369
  - 传递值 362-365
- 字符变量的存储长度 3-4
- DATALINES 语句 250
- DATE 函数 180, 184-185
- 日期值
  - 计算假期 212-214
  - 计算离散度 244-247
  - 转换 214-217
  - 创建 180-188
  - 定义 180
  - 演示函数 187-188
  - 确定顺序 247-266
  - 提取部分 188-192
  - 儒略日期 214-217
  - 以混合格式读取 43-44, 326-327
  - 使用间隔 197-211
- DATE9. 输入格式 44, 187
- DATEJUL 函数 214-215
- DATEPART 函数 195-196
- DATETIME 函数 180, 185
- 日期时间值
  - 创建 180-188
  - 定义 180
  - 提取部分 192-197
  - 使用间隔 197-211
- DAY 函数 191-192
- 小数，将混合数转换为 100
- 解密文本 416-418
- 解密宏 418-420
- 分隔符
  - CALL SCAN 例程和 103
  - COUNTW 函数和 118-119
  - FINDW 函数和 39
  - 读取制表符分隔的文件 101-102
  - SCAN 函数和 98
  - 斜杠作为 145, 150
- 描述性统计函数
  - 背景信息 238
  - 基于最高分计算成绩 252
  - 通过丢弃最低分计算成绩 258-260
  - 计算最低高尔夫分数 250-251
  - 计算数据值的离散度 244-247
  - 计算和、均值、中位数 241-244
  - 确定变量列表中的缺失值数量 238-241
  - 确定数据值的顺序 247-266
  - 执行 t 检验 264-266
- DHMS 函数 183
- 骰子，模拟随机掷掷 293
- DIF 函数 316, 318-321
- DIFn 函数 316, 318-321
- 数字，在字符串随机位置中查找 165
- DIM 函数
  - ARRAY 语句和 221
  - 计算数据集中的变量数量 222
  - 使用密钥对文本进行加密 416
  - 对宏进行编码和解码 419
  - 功能 219-220
  - 多维数组和 223
  - 将数值设置为缺失值 220-221
- 距离
  - ZIP 代码之间 335, 347-348
  - 地理 346-350
- 将字符串分为单词 97-106
- DLM 选项，INFILE 语句 101
- DO 循环
  - CALL 例程和 105
  - 处理数组元素 219, 221
  - RANK 函数和 133
  - 在观测值内排序值 261-262
  - SUBSTR 函数和 49
- 美元符号 ($) 404, 406
- DOLLAR8.2 格式 404
- DOLLAR8.2 输入格式 406





- DSID
  - 参见数据集 ID

- DSNAME 函数 379–381

### E

- ELSE IF 语句 232

- 加密文本 416–418

- 加密宏 418–420

- END= 选项
  - INFILE 语句 172
  - SET 语句 126

- 欧拉常数 268

- EXIST 函数
  - 确定数据集中的观测数 379
  - 显示数据集属性 387
  - 功能 373–374

- EXP 函数 276–279

- 幂运算 276–279

- 表达式
  - 另请参阅 Perl 正则表达式
  - 逻辑 129–131
  - 宏 363–365
  - 正则表达式 143–149

- 提取
  - 从电话号码中提取区号 161–162
  - 从日期值中提取部分 188–192
  - 从日期时间值中提取部分 192–197
  - 从字符串中提取部分 46–57
  - 从时间值中提取部分 192–195
  - 从字符串中提取电话号码 159

### F

- FACT 函数 279–280

- 阶乘和伽马函数 279–282

- 假阳性 156

- 联邦信息处理标准
  - 代码
    - 参见 FIPS 代码

- $15. 输入格式 71

- 文件 I/O 函数
  - 背景信息 371
  - CONTENTS 过程和 371
  - 创建测试数据集 372–373
  - 确定数据集是否存在 373–374
  - 打开和关闭文件 374–375
  - 返回数据集特性 375–381
  - 返回变量信息 381–389

- FIND 函数
  - 功能 32–33
  - INDEX 函数和 41
  - PRXMATCH 函数和 146
  - 搜索字符串和字符 35–36

- FINDW 函数
  - CAT 函数和 69
  - 功能 34–39
  - INDEXC 函数和 32, 41
  - 修饰符和 38–39

- FINDW 函数 32, 39–41

- FIPNAME 函数 336, 338

- FIPNAMEL 函数 336–338

- FIPS 代码
  - 从州代码转换 339, 341
  - 从邮政编码转换 342
  - 转换为州代码 337
  - 转换为州名称 336–338
  - 定义 335

- FIPSTATE 函数 337–338

- FIRST 函数 55–57

- FIRST. 变量 319

- FIRSTOBS= 系统选项 378

- FLOOR 函数
  - 演示 233–234
  - 功能 227–228
  - INT 函数和 230

- FLOORZ 函数 225

- FORMAT 语句 224

- 格式
  - 另请参阅特定格式
  - 字符变量和 404
  - 美元符号和 404
  - 确定信息的函数 403–405
  - 数值变量和 404

- 正斜杠 (/)
  - 作为分隔符 145, 150
  - 在日期格式中 44
  - 在正则表达式中 145, 147

- 释放资源 171

- FREQ 过程 293, 306

- 函数
  - 另请参阅字符函数
  - 另请参阅描述性统计函数
  - 另请参阅特定函数
  - 数组 219–224
  - 位逻辑 411–420
  - 确定格式信息 403–405
  - 确定格式信息 406–410
  - 阶乘和伽马 279–282
  - 文件 I/O 371, 372–389
  - 宏 359–369
  - 数学 267, 268–285
  - 随机数 122, 287–313
  - 排序 174–177
  - 三角函数 351–358
  - 截断 225, 226–236
  - 变量信息 391–410

- 模糊测试结果 225

- 模糊匹配 81, 89–92, 95–97

### G

- GAMMA 函数 279, 281–282

- 伽马函数 279–282

- $GENDER 格式 403

- 广义编辑距离方法
  - COMPGED 函数和 82
  - 定义 81
  - 演示 86–88

- GEODIST 函数 335, 346–347, 349–350

- 计算地理距离 346–350

- 计算最低高尔夫得分 250–251

- GPLOT 过程 282

- 成绩
  - 平均测试得分 253–255
  - 基于最高得分计算 252
  - 通过丢弃最低得分计算 253, 258–260
  - 为测验评分 174–175
  - 四舍五入 231–232

- 分组
  - 对年龄分组 232–233
  - 将值放入分组 225, 232–233
  - 随机分配分组 298–302
  - 随机分配受试者 294–302
  - GROUPS= 选项，RANK 过程 296

### H

- HBOUND 函数 223–224

- HMS 函数 184

- HOLIDAY 函数 180, 212–214

- HOUR 函数 192–193, 195

- 连字符 (-) 13–14, 44

### I

- I/O 函数
  - 参见文件 I/O 函数

- ID 语句，PRINT 过程 211

- IF 语句 232

- IF-THEN 语句 354

- IFC 函数 129–131

- IFN 函数 282–283

- 从电子表格导入数据 196

- INDEX 函数 32, 41–42

- INDEXC 函数 32, 41–44

- INDEXW 函数 32, 41

- INFILE 语句
  - DATALINES 语句和 250
  - DLM 选项 101
  - END= 选项 172
  - MISSOVER 选项 74, 250

- INFORMAT 语句 187, 409

- 输入格式
  - 另请参阅特定输入格式
  - 与符号修饰符 346
  - 在运行时分配 324–326
  - 字符变量和 406
  - 美元符号和 406
  - 确定信息的函数 406–410
  - 数值变量和 406

- INPUT 函数
  - ?? 修饰符 323
  - 将字符值转换为数值 108, 322–323
  - 将带分数转换为小数 100
  - 将 SSN 转换为数值形式 15
  - 创建数据集 187
  - 提取字符值的部分 47
  - 在字符串随机位置查找数字 165
  - 在字符串中查找第一个数字 26
  - 功能 321–322
  - PUT 函数和 321
  - 读取非结构化数据 163
  - 解包字符串 49

- INPUTC 函数 324–325, 329

- INPUTN 函数 324, 326–327, 329

- INT 函数
  - CEIL 函数和 227
  - 演示 233–234
  - FLOOR 函数和 230
  - 功能 186, 229–230

- INTCK 函数
  - 计算节假日 213–214
  - 演示 210–211
  - 功能 197–198
  - 支持的间隔 198–205, 213
  - YRDIF 函数和 209

- 间隔 197–211
  - INTCK 函数和 198–205, 213
  - INTNX 函数和 206, 208–209
  - 多天 208–209
  - 乘数 202–205
  - 移位 202–205
  - YRDIF 函数和 210

- INTNX 函数
  - 演示 206–208, 210
  - 功能 205
  - 支持的间隔 206, 208–209

- INTZ 函数 225

- 反三角函数 355–358

- IQR 函数 245–246

### J

- 连接多个字符串 10, 57–69

- JULDATE 函数 215–216

- JULDATE7 函数 216–217

- 儒略日期 214–217

### K

- 使用密钥加密文本 416–417

### L

- l 修饰符 99

- LAG 函数 315–317, 320–321

- LAGn 函数 316–317

- LARGEST 函数
  - 计算平均测试得分 253–254
  - 通过丢弃最低得分计算成绩 259
  - 功能 251–253
  - 缺失值和 257

- 按姓氏字母顺序列表 101–102

- LAST. 变量 319

- LBOUND 函数 223–224

- LEFT 函数 57, 61, 70–71

- 长度
  - 字符变量的长度 3–5, 111
  - 字符串长度，计算 111–114
  - 字符变量的存储长度 3–5, 111, 395–396

- LENGTH 函数
  - CALL 例程和 58
  - CONTENTS 过程和 111
  - 演示 113–114
  - 函数间的差异 16, 111, 114
  - 在字符串随机位置查找数字 165
  - 功能 111
  - 宏变量和 111
  - SUBSTR 函数和 48, 51
  - SUBSTRN 函数和 53–54
  - VLENGTH 函数和 396

- LENGTH 语句
  - CALL 例程和 58–60
  - CALL VNEXT 例程和 400
  - CAT 函数和 62–65, 67
  - CHAR 函数和 55
  - COALESCEC 函数和 129
  - 确定变量属性 384
  - 用缺失值替换数值 397
  - SUBSTR 函数和 51
  - SUBSTRN 函数和 53–54

- LENGTHC 函数 76, 111, 112, 113–114

- LENGTHM 函数 111, 112, 113–114

- LENGTHN 函数 16, 111, 113–114

- 字母
  - 更改大小写 5–10
  - 在字符串中计数 114–121
  - 在字符串中替换 106–111

- 莱文斯坦编辑距离方法
  - COMPLEV 函数和 84
  - 定义 81
  - 演示 86–88

- 具有精确文本匹配的行 145–147

- 按姓氏字母顺序的列表 101–102

- 字面量
  - 参见 n-字面量

- LOG 函数 277–279

- LOG10 函数 277–279

- 对数 276–279

- 计算逻辑表达式 129–131

- LOWCASE 函数 7–9

- SLOWCASE 输入格式 8

- 小写转换 5–10

### M

- 机器常数 268–269

- 机器精度常数 268

- 宏表达式 363–365

- 宏函数 359–369

- 宏变量
  - 赋值 360–363
  - LENGTH 函数和 111
  - 宏表达式和 363
  - 获取值 368–369
  - 传递值 364–365
  - &SYSSDAY 自动宏变量 366

- 宏
  - 平均测试得分 253–255
  - 计算数据集中的变量数 222
  - 显示数据集属性 387–389
  - 加密和解密 418–420
  - 执行 365–368
  - 宏表达式和 363
  - 随机分配分组 298–302
  - 替换特定值 398–399
  - 对观测内的值排序 263–264

- 匹配社会安全号码 94–95

- 数学常数 268–269

- 数学函数
  - 背景信息 267
  - 常用 268–276
  - 阶乘和伽马函数 279–282
  - 用于幂运算和对数 276–279
  - 其他 282–285

- MAX 函数 248–249, 257

- MDY 函数 180–183

- 计算平均值 241–244

- MEAN 函数
  - 背景信息 238
  - 计算测验得分 259
  - 示例 240, 243
  - 功能 241
  - 执行 t 检验 266

- MEANS 过程 305, 366

- 计算中位数 241–244

- MEDIAN 函数 242–243





memory, releasing 171–172

Mersenne-Twister random number generator 310

metacharacters 147–149

Microsoft Excel 196

### MIN 函数
- 计算平均分 253–254
- 计算测验分 260–261
- 功能 247
- 与缺失值 257
- 与 SMALLEST 函数 249

MINUTE 函数 192–193, 195

MISSING 函数 125–128, 387

### 缺失值
- 在数值列表中确定 239–241
- 在变量列表中确定 238–241
- 与 LARGEST 函数 257
- 与 MIN 函数 257
- 与 ORDINAL 函数 257
- 用缺失值替换数值 396–398
- 设置 220–221
- 将参数设置为 333–334
- 与 SMALLEST 函数 249

MISSOVER 选项，INFILE 语句 74, 250

混合单位，转换数值 37

MMDDYY10. 格式 322

MMDDYY10. 输入格式 44

### MOD 函数
- 作为切换开关 272–273
- 背景信息 267
- 选择每第 m 个观测值 271–272
- 功能 270–271

### 修饰符
- ?? 修饰符 322
- & 修饰符 346
- 与 CALL SCAN 例程 103
- 与 COUNTc 函数 116–117
- 与 COUNTW 函数 119–120
- 与 FINDc 函数 38–39
- 用于输入格式 346
- 与 INPUT 函数 323
- p 修饰符 99
- 与 PRXPARSE 函数 150
- 与 SCAN 函数 98–99, 101

蒙特卡洛模拟 304–307

MONTH 函数 189, 191–192

移动平均，计算 317

多天间隔 208–209

多维数组 223

## N

_N_ 自动变量 144, 266

### N 函数
- 计算平均测试分 253–254
- 计算测验分 260–261
- 功能 238–239
- 执行 t 检验 266

### n 字面量
- 与 COMPARE 函数 78
- 与 COMPGED 函数 83
- 与 COMPLEV 函数 85
- 定义 79, 85
- NLITERAL 函数 136–138

NMISS 函数 239–241

NOBS= 选项，SET 语句 222

正态分布 303–310, 312

NOT 函数 411

NOTALNUM 函数 26–27

NOTALPHA 函数 27–28

NOTDIGIT 函数 28–29, 31

NOTLOWER 函数 30–31

NOTUPPER 函数 29–30

_NUMERIC_ 关键字 221–222

数值到字符转换 321–332

### 数值
- 计算离散程度 244–245
- 转换混合单位的数值 37
- 确定最大值 248–249, 251–253
- 确定缺失值数量 239–241
- 确定最小值 247–251
- 用缺失值替换 396–398
- 返回 234–236
- 四舍五入和截断 226–234
- 设置为缺失 220–221
- 排序 174–176, 261–264
- 与变量 322

### 数值变量
- 计算数量 222
- 确定 392–403
- 与格式 404
- 与输入格式 406
- 设置其中的值 220–221
- 存储长度 395–396
- 数据集中的变量信息 400–401

NVALID 函数 138–142

NYSIIS 算法 89

### O

OBS= 系统选项 378

观测值，选择每第 n 个 271–272

ODS (输出传递系统) 304, 306

ODS TRACE 语句 306

### OPEN 函数
- 与数据集 ID 374–375
- 确定变量名 386
- 显示数据集属性 387
- 功能 374–375, 386
- 与变量信息函数 391

### 运算符
另请参阅 连接运算符 (||)
- 比较运算符 (:=) 80
- 重复运算符 147, 149

OR 函数 411, 414

### ORDINAL 函数
- 背景信息 173
- 计算测验分 258–261
- 功能 257–258
- 与缺失值 257
- 对观测值内的值进行排序 261–264

输出传递系统 (ODS) 304, 306

### P

p 修饰符 99

p 值 304, 306

PAGESIZE 选项，REPORT 过程 354

PANELS 选项，REPORT 过程 275–276, 309, 354

### 括号 ( )
- 与数组元素 219
- 与正则表达式 147
- 从电话号码中移除 13–14

PCTL 函数 255–257

### Perl 正则表达式
- 与 ANY 函数 24
- 背景信息 143–144
- 与 CALL 例程 155
- 定义 150–151
- 从电话号码中提取区号 161–162
- 从字符串中提取电话号码 159
- 在字符串随机位置查找数字 165–166
- 定位具有精确文本匹配的行 145–147
- 定位文本模式 152–167
- 在地址列表中定位邮政编码 157–158
- 读取非结构化数据 162–163
- 释放其使用的内存 171–172
- 在字符串中搜索电话号码 153–155
- 用一个字符串替换另一个 168–170
- 教程 144–149

### 电话号码
- 从中提取区号 161–162
- 从字符串中提取 159
- 移除连字符和括号 13–14
- 在字符串中搜索 153–155

泊松分布 312

井号 (#) 104

### PRINT 过程
- ID 语句 211
- 列出数据集内容 255
- SQUOTE 格式 71, 73

概率分布 287, 310–313

PROBCHI 函数 274

PROBT 函数 266

PROPCASE 函数 9–10, 96

PRX 函数 143–144, 149, 155

PRXCHANGE 函数 145

### PRXMATCH 函数
- 与 CALL PRXPOSN 例程 160–161
- 与 CALL PRXSUBSTR 例程 156
- 从字符串中提取电话号码 159
- 与 FIND 函数 146
- 功能 152–156
- 与 PRXPAREN 函数 166
- 与 PRXPARSE 函数 152–153, 155–156
- 教程 145–146

### PRXPARSE 函数
- 与 CALL PRXCHANGE 例程 168–169
- 与 CALL PRXNEXT 例程 164
- 与 CALL PRXPOSN 例程 160
- 与 CALL PRXSUBSTR 例程 156
- 与 CALL 例程 150
- 数据清洗示例 171–172
- 功能 150–151
- 与修饰符 150

PRXPOSN 函数 145, 147, 166

PRXSUBSTR 函数 52, 145

### PUT 函数
- 在运行时赋值 330
- 功能 327–328
- 与 INPUT 函数 321
- 与 INPUTN 函数 327
- 执行表查找 328
- 与 ROUND 函数 232
- 与 TRANSLATE 函数 107
- 与 VVALUE 函数 327, 402

PUTN 函数 329, 331–332

## Q

QTR 函数 189, 191–192

### 测验
- 计算分数 258–261
- 评分 174–175

### 引号
- ?? 修饰符 323
- 与字符常量 4
- 与 SQQUOTE 格式 71, 73

SQQUOTE 格式 71, 73

### R

RAND 函数 287, 310–313

模拟随机掷骰子 293

### 随机数函数
- 背景信息 122, 287–288
- 与 CALL 例程 288–290
- 生成正态分布数 303–310
- 生成均匀随机数 290–302
- 与概率分布 310–313
- 随机数种子 288–290
- 随机样本 291–292
- 随机分配组 298–302
- 随机分配受试者 294–302

RANGE 函数 244, 246

### RANK 函数
- 与 ARRAY 语句 132
- 与 DO 循环 133
- 使用密钥对文本进行加密 416–417
- 加密和解密宏 419–420
- 功能 132–133

RANK 过程 296

RANNOR 函数 303–307, 310

### RANUNI 函数
- 背景信息 122
- 加密和解密宏 418–420
- 功能 290–291
- 与 RAND 函数 310
- 随机分配组 294–302
- 选择随机样本 291–292
- 模拟随机掷骰子 292–294

### 读取
- 混合格式中的日期值 43–44, 326–327
- 制表符分隔文件 101–102
- 非结构化数据 162–163

### 正则表达式
另请参阅 Perl 正则表达式
- 背景信息 143–144
- 与 CALL 例程 155
- 创建 144
- 教程 144–149
- 与通配符 147–149

释放内存 171–172

### 移除
- 从字符串中移除空格 70–78
- 从电话号码中移除连字符 13–14
- 从电话号码中移除括号 13–14
- 从字符值中移除指定字符 12–16

RENAME= 数据集选项 322

REPEAT 函数 5, 133–135

重复运算符 147, 149

### REPORT 过程
- PAGESIZE 选项 354
- PANELS 选项 275–276, 309, 354

RESOLVE 函数 363–365

释放资源 171

### RETAIN 语句
- 使用密钥对文本进行加密 417
- 与 _N_ 自动变量 144
- 与 PRXPARSE 函数 150
- 与三角函数 354

REVERSE 函数 135–136

RIGHT 函数 72–73

Rogers, Will 147

### ROUND 函数
- 演示 233–234
- 功能 37, 230–232
- 将值分组 225, 232–233
- 与 PUT 函数 232
- 模拟随机掷骰子 293
- 对数值进行四舍五入 226–234

ROUNDZ 函数 225

RX 函数 143–144

### S

SCAN 函数 97–102, 182

SCANQ 函数 97

### 搜索
- 查找字符 16–46
- 在字符串中查找电话号码 153–155
- 字符串和字符 35–36

SECOND 函数 192, 194–195

### SET 语句
- 与 ARRAY 语句 221
- 与 CALL VNEXT 例程 401
- 条件 222
- END= 选项 126
- NOBS= 选项 222

移位间隔 202–205

SIN 函数 352–353

斜杠作为分隔符 145, 150

SMALLEST 函数 249–251, 257

### 社会安全号码
- 转换 14–15
- 匹配 94–95

排序算法，冒泡 262



排序函数
- 作为参数的数组元素 173, 175–176
- 给测验打分 174–175
- 排序字符值 176–177
- 排序数值 174–176
- 排序值 173–177
- 字符值 176–177
- 在观测值内 261–264

- SOUNDEX 算法 89
- SOUNDEX 函数 89–92, 96–97

### SPEDIS 函数
- 与 COMPGED 函数 92
- 与 COMPLEV 函数 92
- 功能 92–97
- 与模糊匹配 81, 89–92
- 单词间的拼写距离 92–97

- 计算数据值的分布 244–247
- 从电子表格导入数据 196
- SQRT 函数 266, 275–276
- 平方根 275–276

### 州代码
- 添加到地址 345
- 从 FIPS 代码转换 337–338
- 从 ZIP 代码转换 344
- 转换为 FIPS 代码 339, 341
- 转换为州名称 339–341

### 州名称
- 从 FIPS 代码转换 336–338
- 从州代码转换 339–341
- 从 ZIP 代码转换 342–345

- 统计 参见描述性统计函数

### STD 函数
- 背景信息 238
- 功能 245–246
- 执行 t 检验 264–266

- STFIPS 函数 339, 341
- STNAME 函数 339–341
- STNAMEL 函数 340–341

### 存储长度
- 字符变量的 3–5, 111, 395–396
- 数值变量的 395–396

### 字符串
- 更改字符大小写 5–10
- 比较 78–97
- 计算长度 111–114
- 连接 10, 57–69
- 将多个空格转换为单个空格 11–12
- 计算字母数 114–121
- 计算数字个数 15–16
- 计算子字符串数 114–121
- 计算单词数 105–106
- 划分为单词 97–106
- 提取部分 46–57
- 从中提取电话号码 159
- 在随机位置查找数字 165–166
- 查找第一个数字 26
- 连接多个 10, 57–69
- 杂项函数 121–142
- 删除空格 70–78
- 删除字符 11–16
- 查找字符 16–46
- 查找电话号码 153–155
- 替换字母或单词 106–111
- 相互替换 168–170
- 解包 49–50

### STRIP 函数
- 与 ANY 函数 17
- 与连接运算符 57
- 功能 70, 73, 77–78
- 与 NOT 函数 17
- 与 TRIMN 函数 77

- 受试者，随机分配 294–302

### 替换
- 字符串中的字母或单词 106–111
- 用一个字符串替换另一个 168–170

### SUBSTR 函数
- 与 ARRAY 语句 49
- 与 CALL PRXPOSN 例程 162
- 与 CHAR 函数 54
- 与 DO 循环 49
- 使用密钥加密文本 417–418
- 加密和解密宏 419–420
- 从字符串中提取电话号码 159
- 在字符串的随机位置查找数字 165
- 与 FIRST 字符串 56
- 功能 5, 25–26, 46–50
- 与 LENGTH 函数 48, 51
- 与 LENGTH 语句 51
- 在列表中定位 ZIP 代码 158
- 与 SUBSTRN 函数 52, 54, 156
- 在字符串中计算子字符串 114–121

### SUBSTR 函数
- 功能 52–54
- 与 LENGTH 函数 53–54
- 与 LENGTH 语句 53–54
- 在列表中定位 ZIP 代码 158
- 与 PRXSUBSTR 函数 52
- 与 SUBSTR 函数 52, 54, 156

### SUM 函数 240, 242–244
- 计算总和 241–244

- SURVEYSELECT 过程 291–292
- SYMGET 函数 364, 368–369
- &SYSDAY 自动宏变量 366

## T

- t 分布 312
- t 检验 264–266, 304–307
- 读取制表符分隔文件 101–102
- 表查找 328
- TABULATE 过程 306
- TAN 函数 353–354
- 电话号码 参见电话号码
- 创建测试数据集 372–373
- 平均测试分数 253–255
- 文本加密和解密 416–418
- 定位包含文本匹配的行 145–147
- 定位文本模式 152–167
- TIME 函数 180, 185–187

### 时间值
- 创建 180–188
- 定义 180
- 提取部分 192–195
- 使用间隔 197–211

- TIMEPART 函数 195–197
- TODAY 函数 180, 184–185
- 切换开关，MOD 函数用作 272–273
- TRANSLATE 函数 106–109
- TRANWRD 函数 106, 109–111, 168

### 三角函数
- 背景信息 351
- 基本 351–354
- 反三角函数 355–358
- 与 RETAIN 语句 354

### TRIM 函数
- 与 ANY 函数 17
- 与连接运算符 57, 61, 75
- 功能 73–75
- 与 NOT 函数 17
- 与 TRIMN 函数 73, 75–76
- 与 VERIFY 函数 44

### TRIMN 函数
- 功能 75–76
- 与 STRIP 函数 77
- 与 TRIM 函数 73, 75–76

- TRUNC 函数 225, 234–236

### 截断函数
- 背景信息 225
- 返回数值 234–236
- 四舍五入和截断数值 226–234

- TTEST 函数 264, 306

### U

- 均匀分布 290–302, 312
- UNIFORM 函数 参见 RANUNI 函数
- 解包字符串 49–50
- 读取非结构化数据 162–163

### UPCASE 函数
- 与 COMPARE 函数 80
- 功能 6–7, 221
- 与 TRANSLATE 函数 108
- $UPCASE 格式 8
- 大写转换 5–10

- UTM 坐标系统 349

### V

### VALIDVARNAME 系统选项
- 与 COMPGED 函数 84
- 与 NLITERAL 函数 136–137
- 与 NVALID 函数 138–141

### VARFMT 函数
- 与 CONTENTS 过程 381
- 确定变量属性 384
- 显示数据集属性 388
- 功能 381–382

### 变量信息函数
- 背景信息 391–392
- 确定格式信息 403–405
- 确定格式信息 406–410
- 确定信息 392–403
- 与 OPEN 函数 391

### 变量
- 参见字符变量
- 参见宏变量
- 参见数值变量

### VARLABEL 函数
- 与 CONTENTS 过程 382
- 确定变量属性 384
- 显示数据集属性 388
- 功能 382–383

### VARLEN 函数
- 与 CONTENTS 过程 383
- 确定变量属性 384
- 显示数据集属性 388
- 功能 383

### VARNAME 函数
- 平均测试分数 254
- 确定变量名 386
- 显示数据集属性 388
- 功能 384–385

### VARNUM 函数
- 确定变量属性 384
- 确定变量名 386
- 功能 385
- 与 VARFMT 函数 381
- 与 VARLABEL 函数 382
- 与 VARLEN 函数 383

- VARNUM 选项，CONTENTS 过程 384
- VARTYPE 函数 386–388
- VERIFY 函数 44–46
- VFORMAT 函数 404, 408
- VFORMATD 函数 404, 408–409
- VFORMATN 函数 405, 408
- VFORMATTX 函数 403
- VFORMATW 函数 405, 408
- VFORMATX 函数 403
- VINFORMAT 函数 406, 409
- VINFORMATD 函数 407, 409
- VINFORMATN 函数 407, 409
- VINFORMATW 函数 408
- VLABEL 函数 399, 409
- VLABELX 函数 399

### VLENGTH 函数
- 演示 395–396
- 功能 394
- 与 LENGTH 函数 396

- VNAME 函数 391–392, 396–399
- VTYPE 函数 391–392, 394
- VTYPEX 函数 392, 393–394
- VVALUE 函数 327, 402–403

### W

- $w. 格式 71
- WEEK 函数 190–192
- WEEKDAY 函数 191–192, 214
- WHERE 子句 91, 96, 377–378
- WHICH 格式 327

### 通配符
- 与 FORMAT 语句 224
- 与正则表达式 147–149

### 单词
- 更改大小写 5–10
- 转换为缩写 110–111
- 在字符串中计数 105–106
- 定义 97
- 将字符串划分为 97–106
- 查找 40–41
- 之间的拼写距离 92–97
- 在字符串中替换 106–111
- 倒序书写 135–136

### X

- XOR 函数 411

### Y

- Yates 校正，卡方检验中 274
- YEAR 函数 188, 191–192
- YEARCUTOFF 系统选项 217

### YRDIF 函数
- 计算精确年龄 186, 211, 228, 230
- 演示 210–211
- 功能 209–210
- 支持的间隔 210

### Z

### ZIP 代码
- 计算之间的距离 335, 347–348
- 转换为 FIPS 代码 342
- 转换为州代码 344
- 转换为州名称 342–345
- 在地址列表中定位 157–158

- ZIPCITYDISTANCE 函数 335, 347–350
- ZIPFIPS 函数 342, 344
- ZIPNAME 函数 342–344
- ZIPNAMEL 函数 343–344
- ZIPSTATE 函数 344–346

## 符号

- & (and 符号) 346, 368
- * (星号) 219, 221
- : (冒号) 44, 224
- := 比较运算符 80

### || (连接运算符)
- 与 CALL 例程 57–58, 61
- 与 CAT 函数 62
- 与 TRIM 函数 75

- - (连字符) 13–14, 44
- $ (美元符号) 404, 406

### / (正斜杠)
- 作为分隔符 145, 150
- 在日期格式中 44
- 在正则表达式中 145, 147

### () (括号)
- 与数组元素 219
- 与正则表达式 147
- 从电话号码中删除 13–14

- # (井号) 104
- ?? 修饰符 323




