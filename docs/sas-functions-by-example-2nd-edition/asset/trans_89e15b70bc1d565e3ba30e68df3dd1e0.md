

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

