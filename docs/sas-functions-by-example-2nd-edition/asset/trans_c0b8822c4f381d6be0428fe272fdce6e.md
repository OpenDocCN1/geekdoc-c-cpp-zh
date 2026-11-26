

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

