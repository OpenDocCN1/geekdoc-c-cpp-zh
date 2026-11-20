# LET US C：C 语言编程语言权威指南 第 17 版





![](img/b89c7894022dcee44acd869c71d258b6_0_0.png)

2023 年由互联网档案馆数字化，资金由 Kahle/Austin 基金会提供

## 献给父亲

他未能在此见证这一天……

## 关于作者

通过他的著作以及关于 C、C++、数据结构、VC++、.NET、嵌入式系统等的在线 Quest 视频课程，亚尚万特·坎特卡在过去二十五年中创造、塑造并培养了大量的 IT 职业生涯。亚尚万特的书籍和在线课程在印度和国外培养顶尖 IT 人才方面做出了重大贡献。

亚尚万特的书籍在全球广受认可，数百万学生/专业人士从中受益。他的书籍已被翻译成印地语、古吉拉特语、日语、韩语和中文。他的许多书籍在印度、美国、日本、新加坡、韩国和中国出版。

亚尚万特是 IT 领域备受追捧的演讲者，曾在 TedEx、IIT、NIT、IIIT 以及全球软件公司举办研讨会/工作坊。

亚尚万特因其在创业、专业和学术方面的卓越成就，荣获印度理工学院坎普尔分校颁发的享有盛誉的“杰出校友奖”。该奖项授予过去 50 年中在其职业和社会改善方面做出重大贡献的印度理工学院坎普尔分校前 50 名校友。

在认可他对印度 IT 教育的巨大贡献方面，他连续 5 年获得微软颁发的“最佳 .NET 技术贡献者”和“最有价值专家”奖项。

亚尚万特持有孟买 VJTI 的工学学士学位和印度理工学院坎普尔分校的 M.Tech. 学位。他目前的任职包括担任 KICIT 私人有限公司董事。可以通过 kanetkar@kicit.com 或 http://www.kicit.com 联系他。

## 致谢

《让我们学 C》已成为我生活中重要的一部分。过去二十年来，我创作并培育了它。在此过程中，除了赞美之词，我还收到了来自学生、开发者、教授、出版商和作者的大量建议。他们的意见在很大程度上帮助我将本书推向第十七版，理应将他们的名字也印在封面上。

特别是，我感激曼尼什·贾因，他对这本书的构想深信不疑，相信我的写作能力，时常给予鼓励的话语，并不时提出有益的建议。我希望每位作者都能遇到像曼尼什这样合作、知识渊博且支持作者的出版商。

本书的前几版经历了多次更改和改版。在此期间，许多人帮助执行程序并发现错误。我相信，凭借他们的集体智慧，本书中的所有程序都能正确运行。我非常重视他们的工作。任何残留的错误、遗漏或不一致，唉，都是我的责任。

我感谢所有家人忍受深夜、键盘的敲击声，尤其是忍受了这场马拉松式的图书工作。

想出书封创意是一回事，将其付诸实践是另一回事。本版的封面创意由维奈·因多里亚实现。非常感谢他！

最后，我衷心感谢无数学生，他们让我深入探究 C 语言的每一个角落。我愿永远欠他们的情。正是因为他们，《让我们学 C》才得以在印度、新加坡、美国、日本、迪拜、韩国和中国以多种语言出版。

## 前言

多年来，《让我们学 C》一直是该国大多数工程和科学学院的学习和教学材料。去年左右，我收到多条建议，认为应适当精减其体积，因为许多在工程或科学课程中学习 C 语言的学习者对它已有一定了解。我很高兴满足这一请求。希望读者能欣赏当前版本的简洁风格。

在之前的一个版本中，我重新安排了章节，使得如果使用《让我们学 C》教授 C 编程课程，可以在 22 个一小时的讲座中完成，每章内容用于一节课。我很高兴许多读者喜欢这个想法，并报告说这使他们的学习之路更加顺畅。书中章末练习的更合理重组也受到欢迎。基于该反馈，我在第十五版中引入了另一项功能——KanNotes。这些是关于 C 编程的手工制作笔记。根据读者的电子邮件，我了解到它们在考试、口试或面试前一天帮助复习概念方面非常有用。

许多读者还告诉我，他们从包含面试常见问题解答章节中受益匪浅。我进一步改进了这一章。这一章的背景很简单——最终，所有《让我们学 C》的读者迟早都会进入面试室，需要回答关于 C 编程的问题。我现在有证据表明，这一章帮助使那段旅程变得顺利而富有成果。

在本版中，我在每章中添加了一个名为‘程序’的独立部分。它包含基于章节所涵盖主题的有趣程序。书中所有程序均以源代码形式在 www.kicit.com/books/letus/sourcecode 提供。您可以自由下载、改进、修改它们，随意处理。如果您希望获得书中练习的解答，它们可在另一本名为‘让我们学 C 解答’的书中找到。如果您想要更多练习题，它们可在名为‘探索 C’的书中找到。像往常一样，这两本书的新版本也已随《让我们学 C》第十七版一起推出。

如果您喜欢‘让我们学 C’，并想听我关于 C 语言（以及 C++、VC++、C#、Java、.NET、嵌入式系统等其他科目）的完整视频录制讲座，可以访问 http://quest.ksetindia.com 了解更多详情。

‘让我们学 C’既是您的书，也是我的书。所以，如果您觉得我本可以做得更好，或者您对下一版希望看到什么有任何建议，请发送邮件至 kanetkar@kicit.com 或 sales@bpbonline.com。

无数印度人近三十年来不懈努力，成功将“印度”确立为软件品牌。有时，我暗自高兴地看到，《让我们学 C》以自己的小方式为塑造众多职业生涯做出了贡献，这些职业生涯使“印度”品牌得以被接受。

最近，印度理工学院坎普尔分校授予我“杰出校友奖”。能入选包含纳拉扬·穆尔蒂（Infosys 首席导师）、D. 辅巴拉奥博士（前印度储备银行行长）、斯坦福大学的拉吉夫·莫特瓦尼博士、H. C. 维尔马教授、NASSCOM 主席索姆·米塔尔先生、哈佛大学的明瓦拉教授、前印度理工学院坎普尔分校院长桑贾伊·丹德博士、美国麻省理工学院的阿尔温德教授和苏尔教授以及印度理工学院马德拉斯分校的阿肖克·朱努朱纳瓦拉教授的名单，真是太好了。

我认为，《让我们学 C》在我的其他书籍中，主要促使我获得了“杰出校友”奖。有点令人惊讶的是，几乎所有在场的人都已经知道这本书，并想从我这里了解写一本销量数百万册的书需要什么。我的回答是——真诚地努力让读者理解你要表达的内容，并保持简单。我不知道这个答案有多令人信服，但好吧，这正是我在本书的前十六版中一直所做的。我也在本版中遵循了同样的原则。

祝一切顺利，编程愉快！

亚尚万特·坎特卡





# 入门

![](img/b89c7894022dcee44acd869c71d258b6_17_0.png)

> "开端即是一半..."

你不必在开始时就伟大，但必须开始才能变得伟大。所以起步很重要。本章将帮助你入门，然后再开始更艰辛的 C 语言之旅...

## 目录

- C 是什么？
- C 语言入门
  - 字母、数字和特殊符号
  - 常量、变量和关键字
  - C 常量的类型
  - 构造整型常量的规则
  - 构造实型常量的规则
  - 构造字符型常量的规则
  - C 变量的类型
  - 构造变量名的规则
  - C 关键字

- 第一个 C 程序
  - C 程序的形式
  - C 程序中的注释
  - main() 是什么？
  - 变量及其用法
  - printf() 及其用途
  - 编译与执行

- 接收输入
- 程序
- 习题
- KanNotes





在开始用C语言编写严肃程序之前，了解C语言究竟是什么、它是如何诞生的，以及它与其他编程语言相比如何，将会很有趣。本章将简要概述这些问题。

任何语言的四个重要方面是——它存储数据的方式、它操作数据的方式、它如何完成输入和输出，以及它如何让你控制程序中指令执行的顺序。本章将讨论这些构建块中的前三个。

## C语言是什么？

C语言是由丹尼斯·里奇于1972年在美国AT&T贝尔实验室开发的一种编程语言。C语言因其简单易用而流行。今天经常听到的一种观点是——“C语言已经被C++、C#和Java等语言取代，所以今天何必学习C语言”。我严重不同意这一观点。有几个原因。如下所示：

- (a) C++、C#或Java使用一种称为面向对象编程（OOP）的原则来组织程序，这提供了许多优势。在使用这种组织原则时，你需要基本的编程技能。因此，先学习C语言，然后再迁移到C++、C#或Java，更合理。虽然这种两步学习过程可能需要更多时间，但最终你一定会觉得值得。

- (b) Windows、UNIX、Linux和Android等流行操作系统的主要部分是用C语言编写的。此外，如果要扩展操作系统以支持新设备，需要编写设备驱动程序。这些程序完全使用C语言编写。

- (c) 微波炉、洗衣机和数码相机等常见消费设备正在变得越来越智能。这种智能来自于嵌入这些设备中的微处理器、操作系统和程序。这些程序需要快速运行并在有限的内存中工作。在构建此类操作系统和程序时，C语言是首选语言。

- (d) 你一定见过多款专业3D电脑游戏，用户在其中操控某个物体（例如飞船）并向入侵者发射子弹。所有此类游戏的核心都是速度。为了满足这种速度期望，游戏必须快速响应用户输入。用于创建此类游戏的流行游戏框架（如DirectX）是用C语言编写的。

我希望这些非常有说服力的理由能让你明白，为什么应该将C语言作为学习编程的第一步。

## C语言入门

学习英语和学习C语言之间存在着密切的类比关系。图1.1对此进行了说明。

![](img/b89c7894022dcee44acd869c71d258b6_20_0.png)

图1.1

## 字母、数字和特殊符号

图1.2显示了C语言允许的有效字母、数字和特殊符号。

| 字母 | A, B, ..., Y, Z a, b, ..., y, z |
| --- | --- |
| 数字 | 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 |
| 特殊符号 | ~ ' ! @ # % ^ & * ( ) _ - + = \\\| } { ] [ : ; " ' < > , . ? / $ |

图1.2

## 常量、变量和关键字

当字母、数字和特殊符号被正确组合时，形成常量、变量和关键字。常量是不变的实体，而变量是可能变化的实体。关键字是带有特殊含义的单词。在编程语言中，常量通常称为字面量，而变量称为标识符。让我们现在来看看C语言中存在哪些不同类型的常量和变量。

## C常量的类型

C语言中的常量可以分为两大类：

- (a) 主常量
- (b) 次常量

这些常量进一步分类如图1.3所示。

![](img/b89c7894022dcee44acd869c71d258b6_21_0.png)

图1.3

在本阶段，我们将讨论限制在主常量，即整型常量、实型常量和字符常量。构建这些不同类型常量的规则如下：

## 构建整型常量的规则

- (a) 整型常量必须至少包含一位数字。
- (b) 它不能包含小数点。
- (c) 它可以是零、正数或负数。如果整型常量前没有符号，则默认为正数。
- (d) 整型常量内不允许包含逗号或空格。
- (e) 整型常量的允许范围是-2147483648到+2147483647。

例：426 +782 -8000 -7605

老实说，整型常量的范围取决于编译器。对于Visual Studio、GCC等编译器，范围是-2147483648到+2147483647，而对于Turbo C或Turbo C++等编译器，范围是-32768到+32767。

## 构建实型常量的规则

实型常量通常称为浮点常量。实型常量可以用两种形式编写——小数形式和指数形式。构建以小数形式表示的实型常量时，必须遵守以下规则：

- (a) 实型常量必须至少包含一位数字。
- (b) 它必须包含小数点。
- (c) 它可以是正数或负数。默认符号为正。
- (d) 实型常量内不允许包含逗号或空格。

例：+325.34 426.0 -32.76 -48.5792

当常量的值太小或太大时，通常使用指数形式。然而，这并不以任何方式限制我们为其他实型常量使用指数形式。

在指数形式中，实型常量由两部分表示。'e'之前的部分称为尾数，'e'之后的部分称为指数。因此，0.000342可以写成指数形式3.42e-4（在普通算术中表示3.42 x 10^-4）。

构建以指数形式表示的实型常量时，必须遵守以下规则：

- (a) 尾数部分和指数部分应由字母e或E分隔。
- (b) 尾数部分可以带有正号或负号。默认符号为正。
- (c) 指数必须至少包含一位数字，可以是正整数或负整数。默认符号为正。
- (d) 以指数形式表示的实型常量范围是-3.4e38到3.4e38。

例：+3.2e-5 4.1e8 -0.2E+3 -3.2e-5

## 构建字符常量的规则

- (a) 字符常量是用单引号括起来的单个字母、单个数字或单个特殊符号。
- (b) 两个引号都应指向左侧。例如，'A'是有效的字符常量，而'A'不是。

## C变量的类型

特定类型的变量只能存储同类型的常量。例如，整型变量只能存储整型常量，实型变量只能存储实型常量，字符变量只能存储字符常量。因此，C语言中的变量类型数量与常量类型数量相同。

在任何C程序中都会进行许多计算。这些计算的结果存储在计算机内存的某些单元（位置）中。为了方便检索和使用这些值，内存单元被赋予名称。由于每个位置存储的值可能会改变，因此给这些位置的名称称为变量名。

构建不同类型常量的规则各不相同。然而，构建所有类型的变量名时，适用同一套规则。这些规则如下所示。

## 构建变量名的规则

- (a) 变量名是1到31个字母、数字或下划线的任意组合。某些编译器允许长度可达247个字符的变量名。不要创建不必要的长变量名，因为这会增加你的输入工作量。
- (b) 变量名的第一个字符必须是字母或下划线（ _ ）。

我们应该始终创建有意义的变量名。例如，在计算单利时，我们应该构建prin、roi、noy等变量名来表示本金、利率和年数，而不是使用a、b、c等任意变量。





为所有类型的主变量和次变量创建变量名的规则保持不变。因此，为了帮助区分变量，必须声明程序中希望使用的任何变量的类型。此类型声明如下所示。

```
int main()
float radius
char chosen
int count
```

## C 关键字

关键字是指其含义已向 C 编译器（或广义上的计算机）说明的单词。C 中仅有 32 个关键字。图 1.4 列出了这些关键字。

| auto | double | int | struct |
|------|--------|-----|--------|
| break | else | long | switch |
| case | enum | register | typedef |
| char | extern | return | union |
| const | float | short | unsigned |
| continue | for | signed | void |
| default | goto | sizeof | volatile |
| do | if | static | while |

图 1.4

关键字不应用作变量名。但是，某些 C 编译器允许构建与关键字完全相同的变量名。

编译器厂商除了图 1.5 给出的关键字外还提供更多关键字。尽管 ANSI 委员会建议每个此类编译器特定的关键字都应以两个下划线开头（如 __asm），但并非每个厂商都遵循此规则。

## 第一个 C 程序

掌握变量、常量和关键字的知识后，下一步逻辑是将它们组合成指令。不过，我们现在先编写第一个 C 程序。完成后，我们将详细查看它所使用的指令。

第一个程序非常简单。它计算一组表示本金、年数和利率的值的单利。

```
/* Calculation of simple interest */
/* Author getify Date: 28/03/2020 */
#include <stdio.h>
int main( )
{
    int p, n ;
    float r, si ;
    p = 1000 ;
    n = 3 ;
    r = 8.5 ;
    /* formula for simple interest */
    si = p * n * r / 100 ;
    printf ( "%f\n", si ) ;
    return 0 ;
}
```

现在让我们详细了解这个程序。

## C 程序的形式

C 程序的形式指示其编写方式。关于 C 程序形式的某些规则适用于所有 C 程序。这些规则如下：

- (a) C 程序中的每条指令都写成单独的语句。
- (b) 程序中的语句必须按我们希望它们执行的相同顺序出现。
- (c) 可在两个单词之间插入空格以提高语句的可读性。
- (d) 所有语句都应使用小写字母。
- (e) 每条 C 语句必须以分号（;）结尾。因此；充当语句终止符。
- (f) C 语句可以写在给定行的任何位置。这就是为什么它通常被称为自由格式语言。
- (g) 通常每行包含一条语句。但是，可以在一行中编写多条语句，前提是每条语句都以 ; 结尾。

## C 程序中的注释

注释用于在 C 程序中说明程序的目的或程序中某条语句的目的。以一条指明程序目的、作者及编写日期的注释开始程序是一种良好的做法。

以下是编写 C 程序注释的几个技巧：

- (a) 注释可以是小写、大写或组合。它们应括在 /* */ 内。因此，我们程序中的前两条语句是注释。

- (b) 有时程序中某条特定语句的作用并不明显。此时，可以使用注释来说明语句的目的。例如，

```
/* formula for simple interest */
si = p * n * r / 100 ;
```

- (c) 可以在程序的任何位置编写任意数量的注释。因此，注释可以写在语句之前、语句之后或语句内部，如下所示。

```
/* formula */ si = p * n * r / 100 ;
si = p * n * r / 100 ; /* formula */
si = p * n * r / /* formula */ 100 ;
```

- (d) 注释不能嵌套。这意味着不能将一个注释写在另一个注释内部。因此，以下注释无效。

```
/* Cal of SI /* Author: getify date: 25/03/2020 */ */
```

- (e) 注释可以跨多行，如，

```
/* This comment has
three lines
in it */
```

- (f) ANSI C 允许以另一种方式编写注释，如下所示：

```
// Calculation of simple interest
// Formula
```

## main() 是什么？

main() 是任何 C 程序中至关重要的部分。让我们了解其目的及其复杂之处。

- (a) main() 是一个函数。它是一组语句的容器。C 程序可以有多个函数。如果只包含一个函数，则其 main 必须是 main()。属于 main() 的所有语句都括在一对花括号 {} 内。

- (b) 就像计算器中的函数一样，C 中的函数也会返回一个值。main() 函数始终返回一个整数值，因此 main() 前面有 int。它被称为函数的返回类型。我们返回的整数值是 0。0 表示成功。如果 main() 中的语句未能完成其预期工作，我们可以从 main() 返回一个非零数。这将表示失败。

- (c) 查看 main() 返回值的方法因编译器而异，如下所示。

- (d) 某些编译器（如 Turbo C/C++）甚至允许我们从 main() 不返回任何内容。在这种情况下，应使用关键字 void 将其前置。但这是编写 main() 函数的非标准方式。我们将在第 8 章详细讨论函数及其工作原理。

## 变量及其用法

让我们参照我们的程序来理解常量和变量的重要性。

- (a) 程序中使用的任何变量必须在使用前声明。例如，

```
int p, r ;
/* declaration */
float si ;
/* declaration */
si = p * n * r / 100 ;
/* usage */
```

- (b) 在语句中，

* 和 / 是算术运算符。C 中可用的算术运算符有 +、-、* 和 /。

## printf() 及其用途

C 不包含任何用于在屏幕上显示输出的关键字。屏幕上的所有输出都通过使用现成的库函数（如 printf()）来实现。让我们参照我们的程序来理解这个函数。

- (a) 一旦 si 的值被计算出来，就需要在屏幕上显示。我们使用了 printf() 来实现此目的。

- (b) 要使用 printf() 函数，有必要在程序开头使用 #include <stdio.h>。#include 是预处理器指令。其目的将在第 8 章中说明。

- (c) printf() 函数的一般形式是，

```
printf ( "<format string>", <list of variables> );
```

<格式字符串> 可以包含，

%f 用于打印实数值
%d 用于打印整数值
%c 用于打印字符值

除了 %f、%d 和 %c 等格式说明符外，格式字符串还可以包含任何其他字符。执行 printf() 时，这些字符将按原样打印。

- (d) 以下是 printf() 函数的更多用法示例：

```
printf ( "%f", si );
printf ( "%d %d %f %f", p, n, r, si );
printf ( "Simple Interest = Rs. %f", si );
printf ( "Principal = %d\nRate = %f", p, r );
```

最后一条语句的输出将如下所示...

本金 = 1000
利率 = 8.500000

输出因换行符 '\n' 而分为两行。它将光标移至下一行。这是 C 中可用的多个转义序列之一。这些内容将在第 18 章中详细讨论。

- (e) printf() 可以打印变量的值以及表达式（如 3、3 + 2、c 和 a + b * c - d）的结果，如下所示。

```
printf("%d %d %d", 3, 3 + 2, c & b * c - d);
```

请注意，3 和 c 也表示有效的表达式。

## 编译与执行

编写程序后，需要将其输入并指示机器执行。为此需要另外两个程序——编辑器和编译器。编辑器让我们输入程序，而编译器将我们的程序转换为机器语言程序。这种转换是必要的，因为机器只能理解机器语言。

除此之外，还有其他程序可用于提高编程效率——预处理器、链接器和调试器。单独使用每个程序都是一项繁琐的工作。因此，通常将所有这些程序捆绑在一起，并在其上添加一层 GUI。GUI 使使用这些程序对您来说更加容易。此捆绑包通常称为集成开发环境（IDE）。

有许多 IDE 可用。每个 IDE 都针对不同的操作系统和微处理器。关于使用哪个 IDE、从哪里下载、如何安装和使用的详细信息载于附录 A。在尝试本书中的任何程序之前，请阅读此附录并在您的机器上安装合适的 IDE。

## 接收输入

在我们的第一个 C 程序中，我们假设 p、n 和 r 的值分别为 1000、3 和 8.5。每次运行程序时，我们都会得到相同的单利值。如果我们想计算其他一组值的单利，则需要将这些值纳入程序，并再次编译和执行它。这意味着我们的程序不够通用，无法在不修改程序的情况下计算任何一组值的单利。这不是一种良好的做法。




为了使程序具有通用性，程序本身应在执行期间通过键盘要求用户提供 p、n 和 r 的值。这可以通过名为 scanf( ) 的函数来实现。它帮助我们从键盘接收输入值。下面给出的程序对此进行了说明。

```c
/* Calculation of simple interest */
/* Author Kaka Date 25/01/01 20:20 */
/* Includes complex numbers */
main( )
{
    int p, n ;
    float r, si ;
    printf ( "Enter values of p, n, r" ) ;
    scanf ( "%d %d %f", &p, &n, &r ) ;
    si = p * n * r / 100 ;
    printf ( "%f\n", si ) ;
    return 0 ;
}
```

第一个 printf( ) 在屏幕上输出消息‘输入 p、n、r 的值’。这里我们在 printf( ) 中没有使用任何表达式，这意味着在 printf( ) 中使用表达式是可选的。

注意在 scanf( ) 函数中变量前使用符号 &。& 是‘地址运算符’。它给出变量在内存中使用的位置编号（地址）。当我们说 &a 时，我们是在告诉 scanf( ) 应该在哪个内存位置存储用户从键盘提供的值。& 运算符的详细工作原理将在第 9 章中讲解。

请注意，提供给 scanf( ) 的值之间必须用空格、制表符或换行符分隔。空格使用空格键创建，制表符使用 Tab 键，换行符使用 Enter 键。如下所示。

Ex.: Three values separated by blank:

1000 5 15.5

Ex.: Three values separated by tab:

1000 5 15.5

Ex.: Three values separated by newline:

## Problem 1.1

### Program

```c
/* Calculate Ramesh's gross salary */
#include <stdio.h>
int main( )
{
    float bp, da, hra, gross ;
    printf ( "\nEnter Basic Salary of Ramesh : " ) ;
    scanf ( "%f", &bp ) ;
    da = 0.4 * bp ;
    hra = 0.2 * bp ;
    gross = bp + da + hra ;
    printf ( "\nBasic Salary of Ramesh = %f\n", bp ) ;
    printf ( "Dearness Allowance = %f\n", da ) ;
    printf ( "House Rent Allowance = %f\n", hra ) ;
    printf ( "Gross Pay of Ramesh is %f\n", gross ) ;
    return 0 ;
}
```

### Output

请输入 Ramesh 的基本工资：1200.
Ramesh 的基本工资 = 1200.000000
生活津贴 = 480.000000
房租津贴 = 240.000000
Ramesh 的总薪资为 1920.000000

## Problem 1.2

### Program

```c
/* Conversion of distance */
#include <stdio.h>
int main( )
{
    float km, m, cm, ft, inch ;
    printf ( "\nEnter the distance in Kilometers: " ) ;
    scanf ( "%f", &km ) ;
    m = km * 1000 ;
    cm = m * 100 ;
    inch = cm / 2.54 ;
    ft = inch / 12 ;
    printf ( "Distance in meters = %f\n", m ) ;
    printf ( "Distance in centimeter = %f\n", cm ) ;
    printf ( "Distance in feet = %f\n", ft ) ;
    printf ( "Distance in inches = %f\n", inch ) ;
    return 0 ;
}
```

### Output

请输入以千米为单位的距离：3
距离（米） = 3000.000000
距离（厘米） = 300000.00
距离（英尺） = 9842.519531
距离（英寸） = 118110.234375

## Problem 1.3

### Program

```c
/* Calculation of aggregate & percentage marks */
#include <stdio.h>
int main( )
{
    int m1, m2, m3, m4, m5, aggr ;
    float per ;
    printf ( "\nEnter marks in 5 subjects: " ) ;
    scanf ( "%d %d %d %d", &m1, &m2, &m3, &m4, &m5 ) ;
    aggr = m1 + m2 + m3 + m4 + m5 ;
    per = aggr / 5 ;
    printf ( "Aggregate Marks = %d\n", aggr ) ;
    printf ( "Percentage Marks = %f\n", per ) ;
    return 0 ;
}
```

### Output

请输入 5 门科目的成绩：85 75 60 72 56
总分 = 348
百分制成绩 = 69.000000

![](img/b89c7894022dcee44acd869c71d258b6_33_0.png)

## [A] 以下哪些是无效的 C 常量，原因是什么？

- '3.15'      35,550      3.25e2
- 2e-3        'eLearning'   "show"
- 'Quest'     2^3           4 6 5 2

## [B] 以下哪些是无效的变量名，原因是什么？

- B'day       int         $hello
- #HASH       dot.        number
- total%Area  _main()     temp_in_Deg
- total%      1st         stack_queue
- variable name %name%    salary

## [C] 判断以下陈述是真是假：

- (a) C 语言由 Dennis Ritchie 开发。
- (b) Windows、UNIX、Linux 和 Android 等操作系统是用 C 编写的。
- (c) C 语言程序可以轻松与 PC / 笔记本电脑的硬件交互。
- (d) C 中的实型常量可以用分数形式和指数形式表示。
- (e) 字符变量一次只能存储一个字符。
- (f) 整型常量可以具有的最大值因编译器而异。
- (g) 通常所有 C 语句都用小写字母编写。
- (h) C 语句中两个单词之间可以插入空格。
- (i) 变量名中不能包含空格。
- (j) C 程序借助名为 Editor 的程序转换为机器语言。
- (k) 大多数开发环境提供一个用于输入 C 程序的 Editor 和一个用于将其转换为机器语言的 Compiler。
- (l) int、char、float、real、integer、character、char、main、printf 和 scanf 都是关键字。

## [10] 将以下各项配对：

- (a) \n (1) 字面量
- (b) 3.145 (2) 语句终止符
- (c) -6513 (3) 字符常量
- (d) 'D' (4) 转义序列
- (e) 4.25e-3 (5) 输入函数
- (f) main() (6) 函数
- (g) %f, %d, %c (7) 整型常量
- (h) ; (8) 地址运算符
- (i) 常量 (9) 输出函数
- (j) 变量 (10) 格式说明符
- (k) & (11) 指数形式
- (l) printf() (12) 实型常量
- (m) scanf() (13) 标识符

## [6] 指出以下程序中的错误（如果有）：

### (a)

```c
int main()
{
{
int a ; float b ; int c ;
a = 25 ; b = 3.24 ; c = a + b * b - 35 ;
}
```

```c
#include <stdio.h>
int main()
{
    int a = 35 ; float b = 3.24 ;
    printf ( "%d %f %d", a, b + 1.5, 235 ) ;
}
```

```c
#include <stdio.h>
int main()
{
    int a, b, c ;
    scanf ( "%d %d %d", a, b, c ) ;
}
```

```c
#include <stdio.h>
int main()
{
    int m1, m2, m3
    printf ( "Enter values of marks in 3 subjects" )
    scanf ( "%d %d %d", &m1, &m2, &m3 )
    printf ( "You entered %d %d %d", m1, m2, m3 )
}
```

## (f) 尝试回答以下问题：

### (a)
通过键盘输入某城市的华氏温度。编写一个程序将此温度转换为摄氏温度。

### (b)
通过键盘输入矩形的长和宽以及圆的半径。编写一个程序计算矩形的面积和周长，以及圆的面积和周长。

### (c)
A0 纸的尺寸为 1189 mm × 841 mm。每个后续尺寸 A(n) 定义为将 A(n-1) 沿其较短边平行方向对半切割。因此，A1 纸的尺寸为 841 mm × 594 mm。编写一个程序计算并打印纸张尺寸 A0、A1、A2、... A8。

- 学习 C 语言的 3 大理由：
  - 为以后学习 C++、C# 或 Java 打下良好基础
  - Unix、Linux、Windows、游戏框架均用 C 编写
  - 嵌入式系统程序用 C 编写

- 常量 = 字面量 -> 不可更改
- 变量 = 标识符 -> 可更改

- 变量和常量的类型：i) 基本类型 2) 次要类型

- 基本类型有 3 种：i) 整型 2) 实型（float）3) 字符型

- 范围：
  - 1) 2 字节整数：-32768 到 +32767
  - 2) 4 字节整数：-2147483648 到 +2147483647
  - 3) 浮点数：-3.4 x 10^38 到 +3.4 x 10^38

- 在字符常量中，两个引号都必须向左倾斜，如 'A'

- 变量有两种含义：
  - 1) 它是一个值可变的实体
  - 2) 它是内存中某个位置的名称

- 变量名区分大小写，且必须以字母开头

- 关键字总数 = 32。例如 char、int、float 等。

- printf() 是一个可以打印多个常量和变量的函数

- printf()、scanf() 中的格式说明符：int - %i，float - %f，char - %c

- main() 是一个必须始终返回整数值的函数：
  - 0 - 如果成功，1 - 如果遇到失败

- 在程序中使用 /* ..... */ 或 // 进行注释

- & 是‘地址运算符’，在 scanf() 中必须用在变量之前




# 2 C 指令

![](img/b89c7894022dcee44acd869c71d258b6_37_0.png)

> "就位，预备，开始..."

板球队队长的水平取决于他的团队。如果团队不够出色，仅靠队长一个人也无法做太多。C 语言编程也是如此。除非你了解它提供的指令，否则你几乎无法编写出优秀的程序。本章将讨论这些指令...

## Contents

- 指令类型
- 类型声明指令
- 算术指令
- 整型与浮点型转换
- 赋值中的类型转换
- 运算优先级
- 运算符结合性
- 控制指令
- 程序
- 习题
- KanNotes

A program is nothing but a set of instructions. Different instructions help us achieve different tasks in a program. In the last chapter we saw how to write simple C programs by using different instructions. In this chapter we would explore the instructions that we used in these programs.

程序无非是一组指令。不同的指令帮助我们在程序中完成不同的任务。在上一章中，我们学习了如何使用不同的指令来编写简单的 C 程序。在本章中，我们将探讨在这些程序中使用的指令。

## Types of Instructions

There are three types of instructions in C:

C 语言中有三种类型的指令：

- (a) Type Declaration Instruction – This instruction is used to declare the type of variables used in a C program.
- (b) Arithmetic Instruction – This instruction is used to perform arithmetic operations on constants and variables.
- (c) Control Instruction – This instruction is used to control the sequence of execution of various statements in a C program.

- (a) 类型声明指令 – 该指令用于声明 C 程序中使用的变量类型。
- (b) 算术指令 – 该指令用于对常量和变量执行算术运算。
- (c) 控制指令 – 该指令用于控制 C 程序中各种语句的执行顺序。

Let us now take a closer look at these instructions.

现在让我们仔细看看这些指令。

## Type Declaration Instruction

This instruction is used to declare the type of variables being used in the program. The type declaration statement is written at the beginning of main( ) function. A few examples are shown below.

该指令用于声明程序中使用的变量类型。类型声明语句写在 main( ) 函数的开头。下面显示了几个示例。

```
int i, j, k;
float rs, salary;
char name[20];
```

Here are a few subtle variations of the type declaration instruction...

以下是类型声明指令的一些微妙变体...

- (a) While declaring the type of variable, we can also initialize it as shown below.

- (a) 在声明变量类型的同时，也可以对其进行初始化，如下所示。

```
int i = 10, j = 25;
float a = 4.5, b = 6.789;
```

- (b) A variable must stand defined before using it. The following statement is illegal since we are using variable a before defining it.

- (b) 变量必须在使用之前定义。以下语句是非法的，因为我们在定义变量 a 之前就使用了它。

```
float b = a + 2;
```

- (c) The following statements would work

However, the following statement would not work

Once again we are trying to use b (to assign to a) before defining it.

- (c) 以下语句可以正常工作

然而，以下语句无法正常工作

我们再次尝试在定义 b 之前使用它（将其赋值给 a）。

## Arithmetic Instruction

An arithmetic instruction in C consists of a variable name on the left hand side of = and variable names and constants connected using operators on the right hand side of =.

C 语言中的算术指令由等号左侧的变量名以及等号右侧使用运算符连接的变量名和常量组成。

```
Ex.: int a;
     float kot, delta, alpha, beta, gamma ;
     a = 3260 ;
     kot = 0.0056 ;
     delta = alpha * beta / gamma + 3.2 * 2 / 5 ;
```

Here,
*, /, -, + are the arithmetic operators.
= is the assignment operator.
2, 5 and 3260 are integer constants.
3.2 and 0.0056 are real constants.
a is an integer variable.
kot, delta, alpha, beta, gamma are real variables.

这里，
*, /, -, + 是算术运算符。
= 是赋值运算符。
2、5 和 3260 是整型常量。
3.2 和 0.0056 是实型常量。
a 是整型变量。
kot、delta、alpha、beta、gamma 是实型变量。

The variables and constants together are called ‘operands’. While executing an arithmetic statement, the operands on right hand side are operated upon by the ‘arithmetic operators’ and the result is assigned, using the assignment operator, to the variable on left-hand side.

变量和常量合称为‘操作数’。在执行算术语句时，等号右侧的操作数由‘算术运算符’进行运算，结果使用赋值运算符赋值给等号左侧的变量。

An arithmetic statement in C could be of three types. These are as follows:

C 语言中的算术语句可分为三种类型。如下所示：

- (a) Integer mode arithmetic statement – In this statement, all operands are either integer variables or integer constants.

- (a) 整型模式算术语句 – 在该语句中，所有操作数均为整型变量或整型常量。

```
Ex.: int i, king, issac, noteit ;
     i = i + 1 ;
```

- (b) Real mode arithmetic statement – In this statement, all operands are either real constants or real variables.

- (b) 实型模式算术语句 – 在该语句中，所有操作数均为实型常量或实型变量。

```
Ex.: float a, b, c, d, si, prin, avg, roi ;
prin = amt * 1.125 / 6.4342 ;
si = p * n * r * t / 100.0 ;
```

- (c) Mixed mode arithmetic statement – In this statement, some operands are integers and some operands are real.

- (c) 混合模式算术语句 – 在该语句中，部分操作数为整型，部分操作数为实型。

```
Ex.: float si, prin, avg, roi ;
int a, b, c, num ;
si = prin * n * avg * roi / 100.0 ;
avg = 0.6 * a + 0.4 * b - num / 2 ;
```

Note the following points about Arithmetic instructions carefully:

请仔细注意关于算术指令的以下几点：

- (a) C allows only one variable on left-hand side of =. That is, z = k * l is legal, whereas k * l = z is illegal.

- (a) C 语言允许等号左侧只有一个变量。也就是说，z = k * l 是合法的，而 k * l = z 是非法的。

- (b) In addition to the division operator, C also provides a **modular division** operator. This operator returns the remainder on dividing one integer with another. Thus the expression 10 / 2 yields 5, whereas, 10 % 2 yields 0.

- (b) 除除法运算符外，C 语言还提供了一个**取模除法**运算符。该运算符返回一个整数除以另一个整数后的余数。因此，表达式 10 / 2 的结果为 5，而 10 % 2 的结果为 0。

Note that the modulus operator (%) cannot be applied on a float. Also note that on using %, sign of the remainder is always same as the sign of the numerator. Thus -5 % 2 yields -1, whereas, 5 % -2 yields 1.

请注意，取模运算符（%）不能应用于浮点数。还要注意，使用 % 时，余数的符号始终与被除数的符号相同。因此，-5 % 2 的结果为 -1，而 5 % -2 的结果为 1。

- (c) Arithmetic operations can be performed on **ints**, **floats** and **chars**. Thus the following statements are valid.

- (c) 算术运算可以在 **int**、**float** 和 **char** 上执行。因此，以下语句是有效的。

```
char x = 'a', y = 'b' ;
int z = x + y ;
```

ASCII codes are used to represent any character in memory. ASCII codes of 'a' and 'b' are 01100001 and 01100010. Their decimal equivalents are 97 and 98. The addition is performed on these decimal values and not on characters themselves.

ASCII 码用于在内存中表示任何字符。'a' 和 'b' 的 ASCII 码分别为 01100001 和 01100010。它们的十进制等效值为 97 和 98。加法是在这些十进制值上执行的，而不是在字符本身上执行。

- (d) No operator is assumed to be present. It must be written explicitly. In the following example, the multiplication operator after b must be explicitly written.

- (d) 不会假设存在任何运算符。必须显式编写。在以下示例中，b 后面的乘法运算符必须显式编写。

```
a = c.d.b(xy)
a = c * d * b * (x * y)
```

- (e) There is no operator in C to perform exponentiation operation. Exponentiation has to be carried out as shown below:

- (e) C 语言中没有用于执行幂运算的运算符。幂运算必须按以下方式执行：

```
float a;
a = pow( 3.0, 2.0 );
printf ( "%f", a );
```

Here pow( ) function is a standard library function. It is being used to raise 3.0 to the power of 2.0. The pow( ) function works only with real numbers, hence we have used 3.0 and 2.0.

这里 pow( ) 函数是一个标准库函数。它用于将 3.0 乘方为 2.0。pow( ) 函数仅适用于实数，因此我们使用了 3.0 和 2.0。

Note that for pow( ) to work, it is necessary to #include <math.h>. #include is a preprocessor directive. We would learn more about standard library functions in Chapter 8 and about preprocessor in Chapter 12.

请注意，为了使 pow( ) 工作，有必要 #include <math.h>。#include 是预处理器指令。我们将在第 8 章了解更多关于标准库函数的内容，在第 12 章了解预处理器。

You can explore other mathematical functions like abs( ), sqrt( ), sin( ), cos( ), tan( ), etc., declared in math.h on your own.

你可以自行探索 math.h 中声明的其他数学函数，如 abs( )、sqrt( )、sin( )、cos( )、tan( ) 等。

## Integer and Float Conversions

To effectively develop C programs, it is necessary to understand the rules used for implicit conversion of floating point and integer values. These are mentioned below. Note them carefully.

要有效地开发 C 程序，有必要了解用于浮点值和整数值隐式转换的规则。这些规则如下所述。请仔细记下。

- (a) An arithmetic operation between an integer and integer always yields an integer result.

- (a) 整数与整数之间的算术运算始终产生整数结果。

- (b) An operation between a real and real always yields a real result.

- (b) 实数与实数之间的运算始终产生实数结果。

- (c) An operation between an integer and real always yields a real result. In this operation, the integer is first promoted to a real and then the operation is performed. Hence the result is real.

- (c) 整数与实数之间的运算始终产生实数结果。在此运算中，整数首先被提升为实数，然后执行运算。因此结果为实数。

I think a few practical examples shown in Figure 2.1 would put the issue beyond doubt.

我认为图 2.1 中显示的几个实际示例可以消除疑虑。

| Operation | Result | Operation | Result |
|---|---|---|---|
| 5 / 2 | 2 | 2 / 5 | 0 |
| 5.0 / 2 | 2.5 | 2.0 / 5 | 0.4 |
| 5 / 2.0 | 2.5 | 2 / 5.0 | 0.4 |
| 5.0 / 2.0 | 2.5 | 2.0 / 5.0 | 0.4 |

| 操作 | 结果 | 操作 | 结果 |
|---|---|---|---|
| 5 / 2 | 2 | 2 / 5 | 0 |
| 5.0 / 2 | 2.5 | 2.0 / 5 | 0.4 |
| 5 / 2.0 | 2.5 | 2 / 5.0 | 0.4 |
| 5.0 / 2.0 | 2.5 | 2.0 / 5.0 | 0.4 |

## Type Conversion in Assignments

If the type of the expression on RHS and LHS of = are not same then the value of the expression on RHS is promoted or demoted depending on the type of the variable on left-hand side of =. For example, consider the following assignment statements:

如果 = 右侧和左侧表达式的类型不同，则右侧表达式的值将根据等号左侧变量的类型进行提升或降级。例如，考虑以下赋值语句：

```
int i;
float b;
i = 3.5;
b = 30;
```

Here in the first assignment statement, though 3.5 is a float, it cannot be stored in i since it is an int. Hence 3.5 (float) is demoted to 3 (int) and then stored in i. Opposite happens in the next statement. Here, 30 is promoted to 30.0 and then stored in b, since b being a float variable cannot hold anything except a float value.

在第一个赋值语句中，虽然 3.5 是浮点数，但它不能存储在 i 中，因为 i 是整型。因此，3.5（浮点数）被降级为 3（整型）并存储在 i 中。下一个语句则正好相反。在这里，30 被提升为 30.0 并存储在 b 中，因为 b 是浮点型变量，只能存储浮点值。

Instead of a simple expression used in the above examples, if a complex expression occurs, still the same rules apply. For example, consider the following program fragment.

与上述示例中使用的简单表达式不同，如果出现复杂表达式，仍然适用相同的规则。例如，考虑以下程序片段。

```
float a, b, c, s;
int k;
s = a * b * c / 100 + 32 / 4 - 3 * 1.1;
```

Here, in the assignment statement, some operands are ints whereas others are floats. As we know, during evaluation of the expression, the ints would be promoted to floats and the result of the expression would be a float. But when this float value is assigned to s, it is again demoted to an int and then stored in s.

在这里，在赋值语句中，一些操作数是整型，而另一些是浮点型。如我们所知，在表达式求值期间，整型会被提升为浮点型，表达式的结果将是浮点型。但是，当此浮点值赋给 s 时，它会再次被降级为整型并存储在 s 中。

Observe the results of the arithmetic statements shown in Figure 2.2. It has been assumed that k is an integer variable and a is a real variable.

观察图 2.2 中显示的算术语句的结果。假设 k 是整型变量，a 是实型变量。





| 算术指令 | 结果 | 算术指令 | 结果 |
| :--- | :--- | :--- | :--- |
| k = 2 / 9 | 0 | a = 2 / 9 | 0.0 |
| k = 2.0 / 9 | 0 | a = 2.0 / 9 | 0.222222 |
| k = 2 / 9.0 | 0 | a = 2 / 9.0 | 0.222222 |
| k = 2.0 / 9.0 | 0 | a = 2.0 / 9.0 | 0.222222 |
| k = 9 / 2 | 4 | a = 9 / 2 | 4.0 |
| k = 9.0 / 2 | 4 | a = 9.0 / 2 | 4.5 |
| k = 9 / 2.0 | 4 | a = 9 / 2.0 | 4.5 |
| k = 9.0 / 2.0 | 4 | a = 9.0 / 2.0 | 4.5 |

请注意，尽管以下语句给出相同的结果 0，但结果的获得方式不同。

```
k = 2 / 9;
k = 2 / 9.0;
```

在第一条语句中，由于 2 和 9 都是整数，结果为整数，即 0。随后将此 0 赋值给 k。在第二条语句中，9 被提升为 9.0 后再进行除法运算。除法结果为 0.222222。然而，由于 k 是 int 类型，该值无法存储在 k 中，因此会被降级为 0 后再存储到 k 中。

## 运算优先级

在求值算术语句时，可能会出现一些问题。例如，表达式 2 * x - 3 * y 是对应 (2x)-(3y) 还是 2(x-3y)？同样，A / B * C 是对应 A / (B * C) 还是 (A / B) * C？为了令人满意地回答这些问题，必须理解运算的“层次”。执行运算的优先级或先后顺序称为运算的层次。常用运算的层次如图 2.3 所示。

| 优先级 | 运算符 | 描述 |
| :--- | :--- | :--- |
| 第1级 | * / % | 乘法、除法、取模运算 |
| 第2级 | + - | 加法、减法 |
| 第3级 | = | 赋值 |

括号内遵循与图 2.3 中相同的层次。此外，如果有多组括号，则最内层括号内的运算将首先执行，接着是第二内层括号对内的运算，以此类推。

下面几个示例将进一步澄清此问题。

## 示例 2.1：确定运算层次并求值以下表达式，假设 i 是整型变量：

```
i=2*3/4+4/4+8-2+5/8
i=6/4+4/4+8-2+5/8      operation: *
i=1+4/4+8-2+5/8           operation: /
i=1+1+8-2+5/8             operation: /
i=1+1+8-2+0               operation: /
i=2+8-2+0                 operation: +
i=10-2+0                  operation: +
i=8+0                     operation: -
i=8                       operation: +
```

请注意，6 / 4 的结果是 1 而不是 1.5。之所以如此，是因为 6 和 4 都是整数，因此 6 / 4 必须求值为整数。同样，5 / 8 的结果为零，因为 5 和 8 都是整数，因此 5 / 8 必须返回整数值。

## 示例 2.2：确定运算层次并求值以下表达式，假设 kk 是浮点型变量：

```
kk = 3 / 2 * 4 + 3 / 8
kk = 1 * 4 + 3 / 8        operation: /
kk = 4 + 3 / 8            operation: *
kk = 4 + 0                operation: /
kk = 4                    operation: +
```

请注意，3 / 8 的结果为零，原因与前一个示例中提到的相同。

C 语言中的全部 45 个运算符均按其优先级排序。我们尚未接触其中许多运算符，因此在此不再深入探讨优先级问题。所有运算符及其优先级的完整列表见附录 B。

至此，我们已了解 C 语言中算术语句的求值方式。但如果不知道如何将一般代数表达式转换为 C 语句，我们的知识就不完整。图 2.4 展示了一些代数表达式及其等效的 C 表达式示例。

| 代数表达式 | C 表达式 |
| :--- | :--- |
| a xb - cx d | a * b - c * d |
| (m + n) (a + b) | (m + n) * (a + b) |
| 3x ^ 2x + 5 | 3 * x * x * 2 * x + 5 |
| (a + b + c) / (d + e) | (a + b + c) / (d + e) |
| d + e / 2BY / x / d + 1 / 3(z + y) | 2 * b * y / (d + 1) - x / (3 * (z + y)) |

图 2.4

## 运算符结合性

当表达式中包含两个优先级相同的运算符时，通过运算符的结合性来打破平局。C 语言中所有运算符要么具有从左到右的结合性，要么具有从右到左的结合性。让我们通过几个示例来理解这一点。

考虑表达式 a = 3 / 2 * 5 ;

这里存在同优先级运算符之间的平局，即 / 和 * 之间。通过 / 和 * 的结合性来打破平局。两者都享有从左到右的结合性。因此首先执行 / 运算，随后执行 *。

再考虑一个表达式。

这里，两个赋值运算符具有相同的优先级。因此运算顺序由 = 运算符的结合性决定。= 从右到左结合。因此，第二个 = 先于第一个 = 执行。

再考虑另一个表达式。

```
z = a * b / c / d.
```

这里 * 和 / 具有相同的优先级和相同的结合性（从左到右）。编译器可以根据需要自由执行 * 或 / 运算，因为无论先执行哪个，结果都相同。

附录 B 给出了 C 语言中所有可用运算符的结合性。请注意，所有运算符的优先级和结合性均是预先确定的，我们无法更改。

## 控制指令

控制指令控制程序中指令执行的顺序。换句话说，控制指令决定程序中的“控制流”。C 语言中有四种控制指令，即：

- (a) 顺序控制指令
- (b) 选择或判断控制指令
- (c) 重复或循环控制指令
- (d) 分支控制指令

顺序控制指令确保指令按照它们在程序中出现的相同顺序执行。选择和分支控制指令允许计算机决定接下来执行哪条指令。循环控制指令有助于重复执行一组语句。在接下来的章节中，我们将详细讨论这些指令。

![](img/b89c7894022dcee44acd869c71d258b6_47_0.png)

## 问题 2.1

如果通过键盘输入三角形的三边长度，编写一个程序来计算三角形的面积。

### 程序

```c
/* Program to find area of a triangle, given its sides */
#include <stdio.h>
#include<math.h> /* for sqrt() */
void main()
{
float a, b, c, sp, area ;
printf( "\nEnter sides of a triangle: " ) ;
scanf( "%f %f %f", &a, &b, &c ) ;
sp = ( a + b + c ) / 2 ;
area = sqrt( sp * ( sp - a ) * ( sp - b ) * ( sp - c ) ) ;
printf( "Area of triangle = %f\n", area ) ;
return 0 ;
}
```

### 输出

Enter sides of a triangle: 4 5 6
Area of triangle = 9.921567

## 问题 2.2

如果通过键盘输入一个五位数，编写一个程序来反转该数字。

### 程序

```c
/* Reverse digits of a 5-digit number */
#include <stdio.h>
int main( )
{
    int n, d5, d4, d3, d2, d1 ;
    long int revnum ;
    printf( "\nEnter a five digit number (less than 32767): " ) ;
    scanf( "%d", &n ) ;
    d5 = n % 10 ;        /* 5th digit */
    n = n / 10 ;         /* remaining digits */
    d4 = n % 10 ;        /* 4th digit */
    n = n / 10 ;         /* remaining digits */
    d3 = n % 10 ;        /* 3rd digit */
    n = n / 10 ;         /* remaining digits */
    d2 = n % 10 ;        /* 2nd digit */
    n = n / 10 ;         /* remaining digits */
    d1 = n % 10 ;        /* 1st digit */
    revnum = d5 * 10000 + d4 * 1000 + d3 * 100 + d2 * 10 + d1 ;
    /* specifier %ld is used for printing a long integer */
    printf ( "The reversed number is %d\n", revnum ) ;
    return 0 ;
}
```

### 输出

Enter a five digit number (less than 32767): 12345
The reversed number is 54321

## 问题 2.3

考虑一种货币系统，其中有七种面值的钞票，即 1 卢比、2 卢比、5 卢比、10 卢比、50 卢比、100 卢比。如果通过键盘输入一笔 N 卢比的金额，编写一个程序来计算组成 N 卢比所需的最少钞票数量。

### 程序

```c
#include <stdio.h>
int main( )
{
int amount, nohun, nofifty, noten, nofive, notwo, noone, total ;
printf ( "Enter the amount: " ) ;
scanf ( "%d", &amount ) ;
nohun = amount / 100 ;
amount = amount % 100 ;
nofifty = amount / 50 ;
amount = amount % 50 ;
noten = amount / 10 ;
amount = amount % 10 ;
nofive = amount / 5 ;
amount = amount % 5 ;
notwo = amount / 2 ;
amount = amount % 2 ;
noone = amount / 1 ;
amount = amount % 1 ;
total = nohun + nofifty + noten + nofive + notwo + noone ;
printf ( "Smallest number of notes = %d\n", total ) ;
return 0 ;
}
```





## 输出

Enter the amount: 570
Smallest number of notes = 8

## [A] 指出以下 C 语句中的错误（如果有）：

- (a) x = ( y + 3 ) ;
- (b) cir = 2 * 3.14159 * r ;
- (c) char = '3' ;
- (d) 4 / 3 * 3.14 * r * r * r = vol_of_sphere ;
- (e) volume = a^3 ;
- (f) area = 1 / 2 * base * height ;
- (g) si = p * r * n / 100 ;
- (h) area of circle = 3.14 * r * r ;
- (i) peri_of_tri = a + b + c ;
- (j) slope = ( y2 - y1 ) + ( x2 - x1 ) ;
- (k) 3 = b = 4 = a ;
- (l) count = count + 1 ;
- (m) char ch = '25 Apr 12' ;

## [B] 求值以下表达式并显示其层次结构。

- (a) ans = 5 * b * b * x - 3 * a * y * y - 8 * b * b * x + 10 * a * y ;
    (a = 3, b = 2, x = 5, y = 4 假设 ans 为 int 类型)
- (b) res = 4 * a * y / c - a * y / c ;
    (a = 4, y = 1, c = 3 假设 res 为 int 类型)
- (c) s = c + a * y * y / b ;
    (a = 2.2, b = 0.0, c = 4.1, y = 3.0 假设 s 为 float 类型)
- (d) R = x * x + 2 * x + 1 / 2 * x * x + x + 1 ;
    (x = 3.5 假设 R 为 float 类型)

## [C] 指出以下表达式的求值顺序：

- (a) g = 10 / 5 / 2 / 1 ;
- (b) b = 3 / 2 + 5 * 4 / 3 ;
- (c) a = b = c = 3 + 4 ;
- (d) x = 2 - 3 + 5 * 2 / 8 % 3 ;
- (e) z = 5 % 3 / 8 * 3 + 4
- (f) y = z = -3 % -8 / 2 + 7 ;

## [Q] 以下程序的输出将是什么

```c
(a) #include <stdio.h>
int main()
{
    int i = 2, j = 3, k, l ;
    float a, b ;
    k = i / j * j ;
    l = j / i * i ;
    a = i / j * j ;
    b = j / i * i ;
    printf ( "%d %d %f %f\n", k, l, a, b ) ;
    return 0 ;
}
```

```c
(b) #include <stdio.h>
int main()
{
    int a, b, c, d ;
    a = 2 % 5 ;
    b = -2 % 5 ;
    c = 2 % -5 ;
    d = -2 % -5 ;
    printf ( "a = %d b = %d c = %d d = %d\n", a, b, c, d ) ;
    return 0 ;
}
```

```c
(c) #include <stdio.h>
int main()
{
    float a = 5, b = 2 ;
    int c, d ;
    c = a % b ;
    d = a / 2 ;
    printf( "%d\n", d ) ;
    return 0 ;
}
```

```c
(d) #include <stdio.h>
int main()
{
printf( "\n \n\n \n\n" ) ;
printf( "\n \n \n nn" ) ;
return 0 ;
}
```

```c
(e) #include <stdio.h>
int main()
{
int a, b ;
printf( "Enter values of a and b" ) ;
scanf ( " % %d ", &a, &b ) ;
printf ( "a = %d b = %d", a, b ) ;
return 0 ;
}
```

## [E] 判断以下陈述是真是假：

- (a) * 或 /，+ 或 - 表示 C 中算术运算符的正确层次结构。
- (b) [ ] 和 { } 可用于算术指令。
- (c) 层次结构决定先使用哪个运算符。
- (d) 在 C 中，算术指令不能在 = 的左侧包含常量。
- (e) 在 C 中 ** 运算符用于幂运算。
- (f) % 运算符不能与浮点数一起使用。

## [F] 填空：

- (a) 在 y = 10 * x / 2 + z; ____ 运算将首先执行。
- (b) 如果 a 是整型变量，a = 11 / 2 ; 将在 a 中存储 ____。
- (c) 表达式 a = 22 / 7 * 5 / 3 ; 的求值结果为 ____。
- (d) 表达式 x = -7 % 2 - 8 的求值结果为 ____。
- (e) 如果 d 是浮点数，操作 d = 2 / 7.0 将在 d 中存储 ____。

## (f) 尝试以下问题：

- (a) 如果通过键盘输入一个五位数，编写一个程序计算其各位数字之和。（提示：使用取模运算符 '%'）
- (b) 编写一个程序，接收点的笛卡尔坐标 (x, y) 并将其转换为极坐标 (r, )。提示：r = sqrt ( x^2 + y^2 ) 和 = tan^-1 ( y / x )
- (c) 编写一个程序，接收地球上两个地点的纬度 (L1, L2) 和经度 (G1, G2)（以度为单位），并输出它们之间的距离（D）（以海里为单位）。海里距离公式为：D = 3963 cos^-1 ( sin L1 sin L2 + cos L1 cos L2 * cos ( G2 - G1 ) )
- (d) 风寒指数是由于风作用在裸露皮肤上感受到的空气温度。风寒温度始终低于空气温度，并按以下公式计算：wcf = 35.74 + 0.6215t + ( 0.4275t - 35.75 ) * v^0.16 其中 t 是温度，v 是风速。编写一个程序，接收 t 和 v 的值并计算风寒指数 (wcf)。
- (e) 如果通过键盘输入一个角度的值，编写一个程序打印其所有三角函数比值。
- (f) 两个数字通过键盘输入到位置 C 和 D 中。编写一个程序交换 C 和 D 的内容。

![](img/b89c7894022dcee44acd869c71d258b6_53_0.png)

- void main() 是错误的。正确形式是 int main()
- 每个编译器都针对特定的操作系统 + 微处理器组合。这种组合称为平台。为一个平台创建的编译器不能与其他平台一起使用
- 交换两个变量内容的标准步骤：

```
t = a; a = b; b = t;
```

(a) / 给出商，% 给出余数。在取 % 时，余数的符号与分子的符号相同。% 不适用于浮点数

- C 提供 3 种类型的指令：
  1) 类型声明 2) 算术 3) 控制

- 声明和赋值可以合并。示例：int a = 5 ;

- 3 种算术指令类型：
  1) 整数模式 2) 实数模式 3) 混合模式

- 算术指令规则：
  - 如果一个操作数是浮点数，结果是浮点数
  - 只有当两个操作数都是整数时，结果才是整数

- a = pow ( 2, 5 ) ; 将在 a 中存储 2^5。请记住 #include <math.h>

- 每个运算符都有 1) 优先级 2) 结合性

- 优先级是 * / %, + -, =。优先级可以使用 () 更改

- 当优先级无法决定先执行哪个操作时，结合性发挥作用。结合性要么是从左到右，要么是从右到左。+, -, *, /, % 具有从左到右的结合性，= 具有从右到左的结合性

- printf() 的格式字符串可以包含：
  1) 格式说明符 - %c, %d, %f
  2) 转义序列 - \n, \t，以及许多其他
  3) 任何其他字符

- scanf() 的格式字符串只能包含格式说明符

- 控制指令控制程序中指令执行的顺序

- 4 种控制指令类型：
  1) 顺序 2) 决策 3) 重复 4) 分支

# 3 决策控制指令

![](img/b89c7894022dcee44acd869c71d258b6_55_0.png)

在生活中，我们必须做出决策。同样，随着我们在 C 编程中取得进展并尝试实现复杂的逻辑，我们的程序也必须做出决策。但是怎么做呢？嗯，本章有答案...

### 内容

- if - else 语句
- if - else 中的多个语句
- 嵌套 if-else
- 注意事项
- 程序
- 练习
- KanNotes

我们都需要在面对变化的情况时改变我们的行为。如果天气好，我就去散步。如果高速公路很繁忙，我会绕道而行。如果你加入我们的 WhatsApp 群组，我会给你发送有趣的视频。你可以注意到，所有这些决策都取决于某些条件是否满足。

在 C 程序中也是如此，我们必须能够根据情况执行不同的操作集。在第 1 章和第 2 章中编写的程序中，我们使用了顺序控制指令，其中各种语句按顺序执行，即按它们在程序中出现的相同顺序。在许多编程情况下，我们希望在一种情况下执行一组指令，在另一种情况下执行另一组指令。在 C 编程中，这种情况使用决策控制指令来处理。

### if - else 语句

C 使用关键字 if 和 else 来实现决策控制指令。该语句的一般形式如下：

```
if ( this condition is true )
statement1 ;
else
statement2 ;
```

关键字 if 后面的条件始终用一对圆括号括起来。如果条件为真，则执行 statement1。如果条件不为真，则执行 statement2。条件使用 C 中的'关系'运算符来表示。这些运算符允许我们比较两个值。图 3.1 显示了它们的外观以及它们在 C 中的求值方式。

| 此表达式 | 为真时 |
|---|---|
| x == y | x 等于 y |
| x != y | x 不等于 y |
| x < y | x 小于 y |
| x > y | x 大于 y |
| x <= y | x 小于或等于 y |
| x >= y | x 大于或等于 y |

图 3.1





这里 == 是相等运算符，!= 是不等运算符。请注意，= 用于赋值，而 == 用于比较两个量。现在让我们通过一个示例来了解 if - else 和关系运算符在程序中的用法。

## 示例 3.1：购买某些物品时，如果购买数量超过 1000，则提供 10% 的折扣。如果通过键盘输入数量和每件价格，请编写一个程序来计算总费用。

下面给出了实现此逻辑的程序。

```
/* Calculation of total expenses */
#include <stdio.h>
int main( )
{
    int qty, dis ;
    float rate, tot ;
    printf( "Enter quantity and rate " ) ;
    scanf( "%d %f", &qty, &rate) ;
    if ( qty > 1000 )
        dis = 10 ;
    else
        dis = 0 ;
    tot = ( qty * rate ) - ( qty * rate * dis / 100 ) ;
    printf( "Total expenses = Rs. %f\n", tot ) ;
    return 0 ;
}
```

以下是与程序的一些示例交互。

```
Enter quantity and rate 1200 15.50
Total expenses = Rs. 16740.000000

Enter quantity and rate 200 15.50
Total expenses = Rs. 3100.000000
```

在程序的第一次运行中，条件评估为 true，因为 1200（qty 的值）大于 1000。因此，变量 dis 获得值 10。使用这个新值，计算并打印总费用。

在第二次运行中，条件评估为 false，因为 200（qty 的值）不大于 1000。因此，dis 这次获得值 0。因此，减号后面的表达式评估为零，从而不提供任何折扣。

注意 if 后面和 else 后面的语句是如何使用制表符缩进的。我们将在本书中采用这种样式。还要注意，如果在条件不成立时不希望执行任何操作，可以省略 else 及其所属的语句。

## if - else 中的多个语句

在程序中，可能会出现这种情况：当 if 后面的表达式满足时，我们希望执行多条语句。如果要执行这样的多条语句，则必须将它们放在一对花括号内，如下面的示例所示：

## 示例 3.2：在一家公司，员工的薪酬如下：

如果他的基本工资低于 1500 卢比，则 HRA = 基本工资的 10%，DA = 基本工资的 90%。如果他的工资等于或高于 1500 卢比，则 HRA = 500 卢比，DA = 基本工资的 98%。如果通过键盘输入员工的工资，请编写一个程序来计算他的总薪资。

实现此逻辑的程序如下所示。

```
/* Calculation of gross salary */
#include <stdio.h>
int main( )
{
    float bs, gs, da, hra ;
    printf( "Enter basic salary " ) ;
    scanf( "%f", &bs ) ;
    if ( bs < 1500 )
    {
        hra = bs * 10 / 100 ;
        da = bs * 90 / 100 ;
    }
    else
    {
        hra = 500 ;
        da = bs * 98 / 100 ;
    }
}
```

图 3.2 将帮助你理解程序中的控制流。

![](img/b89c7894022dcee44acd869c71d258b6_60_0.png)

## 图 3.2

关于该程序值得注意的几点...

- (a) if 之后直到（但不包括）else 之前的语句组称为“if 块”。同样，else 之后的语句构成“else 块”。
- (b) 注意，else 正好写在 if 的下方。if 块中的语句和 else 块中的语句都已向右缩进。本书贯穿遵循此格式约定，以便你更好地理解程序的工作原理。
- (c) 如果 if 块中只有一条语句要执行，else 块中也只有一条语句，我们本可以省略这对花括号。
- (d) if 和 else 的默认作用域是紧随其后的语句。要覆盖此默认作用域，必须使用一对花括号，如上例所示。

## 嵌套 if-else

在 if 块或 else 块中编写另一个 if-else 结构是完全可以的。这称为“嵌套”，如下面的代码片段所示：

```
if ( i == 1 )
    printf ( "You would go to heaven\n" ) ;
else
{
    if ( i == 2 )
        printf ( "Hell was created with you in mind\n" ) ;
    else
        printf ( "How about mother earth\n" ) ;
}
```

请注意，第二个 if-else 结构嵌套在第一个 else 块中。如果第一个 if 中的条件为 false，则检查第二个 if 中的条件。如果它也为 false，则执行第二个 else。

你可以观察到，每次将一个 if-else 结构嵌套在另一个 if-else 结构中时，它也会被缩进，以增加程序的清晰度。养成这种缩进习惯；否则，你最终会编写出没有人（包括你自己）在以后能轻松理解的程序。请注意，无论是否缩进程序，都不会改变程序中指令的执行流程。

在上述程序中，一个 if-else 出现在第一个 if 语句的“else 块”中。同样，在其他一些程序中，if-else 也可能出现在“if 块”中。if 和 else 嵌套的深度没有限制。

## 注意事项

虽然 if 语句中通常使用条件，但任何有效的表达式也可以。因此，以下所有 if 语句都是有效的。

```
if ( 5 )
    printf( "This works" ) ;
if ( a = 10 )
    printf( "Even this works" ) ;
if ( -5 )
    printf( "Surprisingly even this works" ) ;
```

请注意，在 C 语言中，非零值被视为 true，而 0 被视为 false。在第一个 if 中，表达式的值为 5，由于 5 是非零值，因此被视为 true。因此执行 printf( )。

在第二个 if 中，10 被赋值给 a，因此 if 现在简化为 if ( a ) 或 if ( 10 )。由于 10 是非零值，它为 true，因此 printf( ) 又开始工作。

在第三个 if 中，-5 是一个非零数，因此为 true。所以 printf( ) 又开始工作。即使将 -5 替换为像 3.14 这样的浮点数，也会被视为 true。因此问题不在于数字是整数还是浮点数，也不在于它是正还是负。问题在于它是零还是非零。

使用 if 语句时的另一个常见错误是在条件后写一个分号（;），如下所示。

```
scanf( "%d", &i ) ;
if ( i == 5 ) ;
    printf( "You entered 5\n" ) ;
```

分号会导致编译器将语句解释为如果你以如下方式编写：

```
if ( i == 5 ) ;
    printf( "You entered 5\n" ) ;
```

在这里，如果条件评估为 true，则 ;（空语句，执行时不做任何事情）会被执行，随后执行 printf( )。如果条件不成立，则直接执行 printf( )。因此，无论条件评估为 true 还是 false，**printf()** 都必定会被执行。请记住，编译器不会将其指出为错误，因为就语法而言，没有任何问题，但逻辑肯定已经出错。

![](img/b89c7894022dcee44acd869c71d258b6_63_0.png)

## 问题 3.1

如果通过键盘输入物品的成本价和售价，请编写一个程序来确定卖家是否盈利或亏损。同时确定他赚了多少利润或亏了多少。

### 程序

```
/* Calculate profit or loss */
#include <stdio.h>
int main( )
{
    int cp, sp ;
    printf ( "\nEnter cost price and selling price: " ) ;
    scanf ( "%f %f", &cp, &sp ) ;
    p = sp - cp ;
    l = cp - sp ;
    if ( p > 0 )
        printf ( "The seller made a profit of Rs. %f\n", p ) ;
    if ( p < 0 )
        printf ( "The seller incurred loss of Rs. %f\n", l ) ;
    if ( p == 0 )
        printf ( "There is no loss, no profit\n" ) ;
    return 0 ;
}
```

### 输出

```
Enter cost price and selling price: 25 15
The seller incurred loss of Rs. 10.000000
```

## 问题 3.2

通过键盘输入任意整数。编写一个程序来判断它是奇数还是偶数。

### 程序

```
/* Check whether a number is even or odd */
#include <stdio.h>
int main( )
{
    int n ;
    printf ( "\nEnter any number: " ) ;
    scanf ( "%d", &n ) ;
    if ( n % 2 == 0 )
        printf ( "The number is even\n" ) ;
    else
        printf ( "The number is odd\n" ) ;
    return 0 ;
}
```

### 输出

```
Enter any number: 45
The number is odd
```

## 问题 3.3

通过键盘输入任意年份。编写一个程序来确定该年份是否为闰年。

### 程序

```
/* Check whether a year is leap or not */
#include <stdio.h>
int main( )
{
    int yr ;
    printf ( "\nEnter a year: " ) ;
    scanf ( "%d", &yr ) ;
    if ( yr % 100 == 0 )
    {
```





if (yr % 400 == 0)
    printf("Leap year\n");
    printf("Not a Leap year\n");
}
else
{
    if (yr % 4 == 0)
    printf("Leap year\n");
    else
    printf("Not a leap year\n");
}
return 0;
}

## 输出

Enter a year: 2020
Leap year

![](img/b89c7894022dcee44acd869c71d258b6_65_0.png)

### [A] 以下程序的输出将是什么：

- (a) #include <stdio.h>
int main()
{
    int a = 300, b, c;
    if (a >= 400)
    b = 300;
    c = 200;
    printf("%d %d\n", b, c);
    return 0;
}

- (b) #include <stdio.h>
int main()
{
    int x = 10, y = 20;
    if (x == y) ;
    printf("%d %d\n", x, y);
    return 0;
}

- (c) #include <stdio.h>
int main()
{
    int x = 3;
    float y = 3.0;
    if (x == y)
        printf("x and y are equal\n");
    else
        printf("x and y are not equal\n");
    return 0;
}

- (d) #include <stdio.h>
int main()
{
    int x = 3, y, z;
    y = x = 10;
    z = x < 10;
    printf("x = %d y = %d z = %d\n", x, y, z);
    return 0;
}

- (e) #include <stdio.h>
int main()
{
    int i = 65;
    char j = 'A';
    if (i == j)
        printf("C is WOW\n");
    else
        printf("C is a headache\n");
    return 0;
}

### [B] 指出以下程序中的错误（如果有）：

- (a) #include <stdio.h>
int main()
{
    float a = 12.25, b = 12.52;
    if (a = b)
    printf("a and b are equal\n");
    return 0;
}

- (b) #include <stdio.h>
int main()
{
    int j = 10, k = 12;
    if (k == j)
    {
        k = j;
        j = k;
    }
    return 0;
}

- (c) #include <stdio.h>
int main()
{
    if ('X' < 'x')
        printf("Ascii value of X is smaller than that of x\n");
}

- (d) #include <stdio.h>
int main()
{
    int x = 10;
    if (x >= 2) then
        printf("%d\n", x);
    return 0;
}

- (e) #include <stdio.h>
int main()
{
    int x = 10, y = 15;
    if (x % 2 == y % 3)
        printf("Carpathians\n");
}

- (f) #include <stdio.h>
int main()
{
    int a, b;
    scanf("%d %d", &a, &b);
    if (a > b) ;
        printf("This is a game\n");
    else
        printf("You have to play it\n");
    return 0;
}

### [C] 判断以下陈述是正确还是错误：

- (a) ; 是一个有效的语句。
- (b) Ifs 可以嵌套。
- (c) 如果 if 或 else 块中有多个语句，它们应括在一对 { } 内。
- (d) If 可以出现在 if 块中，但不能出现在 else 块中。
- (e) 默认情况下，if 块中只有一个语句，else 块中也只有一个语句。
- (f) 执行空语句时什么都不会发生。

| 左列 | 右列 |
|------|------|
| (a) 多个语句 | (1) 赋值运算符 |
| (b) else 块 | (2) 比较运算符 |
| (c) ; | (3) 关系运算符 |
| (d) < > >= <= == != | (4) 可选 |
| (e) == | (5) { } |
| (f) + - * / % | (6) 算术运算符 |
| (g) = | (7) 空语句 |
| (h) 默认控制指令 | (8) if - else |
| (i) 决策控制指令 | (9) 顺序 |

### [E] 以下哪些是有效的 if

- (a) if (-25)
- (b) if (3.14)
- (c) if (a)
- (d) if (a + b)
- (e) if (a >= b)

### [F] 尝试以下问题。

- (a) 从键盘输入一个五位数。编写一个程序，获取反转后的数字，并确定原始数字和反转后的数字是否相等。

- (b) 如果从键盘输入 Ram、Shyam 和 Ajay 的年龄，编写一个程序来确定三人中最年轻的是谁。

- (c) 编写一个程序，检查三角形是否有效，当三角形的三个角从键盘输入时。如果所有三个角的和等于 180 度，则三角形有效。

- (d) 编写一个程序，求从键盘输入的数字的绝对值。

- (e) 给定矩形的长和宽，编写一个程序来判断矩形的面积是否大于其周长。例如，长 = 5 且宽 = 4 的矩形，其面积大于其周长。

- (f) 给定三个点 (x1, y1)、(x2, y2) 和 (x3, y3)，编写一个程序来检查这三个点是否都在一条直线上。

- (g) 给定圆心坐标 (x, y) 和半径，编写一个程序来确定一个点是否在圆内、在圆上或在圆外。（提示：使用 sqrt() 和 pow() 函数）

- (h) 给定一个点 (x, y)，编写一个程序来判断它是否在 X 轴上、Y 轴上或在原点上。

- (i) 根据公历，01/01/01 是星期一。如果从键盘输入任意年份，编写一个程序来找出该年 1 月 1 日是星期几。

程序中进行决策的三种方式：

- 1) 使用 if-else 语句
- 2) 使用条件运算符
- 3) 使用 switch 语句

决策控制指令的一般形式：

```
if (condition)
    statement1;
else
    statement2;
{ } 在这里是可选的
```

```
if (condition)
{
    statement1; statement2;
}
else
{
    statement3; statement4;
}
{ } 在这里是必要的
```

if 和 else 语句的默认作用域仅为下一条语句。因此，要执行多个语句，必须将它们写在一对花括号中。

条件是使用关系运算符 <, >, <=, >=, ==, != 构建的。

if 不必总是与 else 关联。但是，else 必须始终与 if 关联。

if-else 语句可以嵌套在另一个 if-else 语句中。

a = b 是赋值。a == b 是比较

在 if (a == b == c) 中，a == b 的结果与 c 进行比较

如果条件为真，它被替换为 1，如果为假，它被替换为 0

任何非零数都为真，0 为假

; 是空语句。执行时它不做任何事情

# 4 更复杂的决策制定

![](img/b89c7894022dcee44acd869c71d258b6_71_0.png)

> "生活是复杂的，生活中的决策也是如此..."

如果我在最后一年成绩好，并且我的 GRE 和 TOEFL 分数好，并且我获得良好的推荐，或者如果我没有找到前景好的工作并且我的家庭条件允许，那么我会考虑去美国读 MS。这样的复杂决策如何在 C 中实现？本章将向您展示...

## 目录

- 使用逻辑运算符 - 检查范围
  - else if 子句
- 使用逻辑运算符 - 是/否问题
- ! 运算符
- 运算符优先级回顾
- 条件运算符
- 程序
- 练习
- KanNotes

我们都会遇到这样的情况：我们采取的行动基于多个条件。例如，如果公司分配一个地铁位置，给我一份好薪水包，并允许 4 周的入职期，我将加入一家公司。在编程中，执行的操作也可能基于多个条件的结果。这种编程情况可以使用逻辑运算符优雅地处理。本章探讨逻辑运算符的使用以及另一种称为条件运算符的运算符。

## 使用逻辑运算符 - 检查范围

C 允许使用三个逻辑运算符，即 &&、|| 和 !。它们分别读作 'AND'、'OR' 和 'NOT'。其中，&& 和 || 运算符允许两个或多个条件。让我们看看它们在程序中如何使用。考虑以下示例：

示例 4.1：学生在 5 门不同科目中获得的分数通过键盘输入。学生根据以下规则获得等级：
百分比等于或高于 60 - 一等
百分比在 50 到 59 之间 - 二等
百分比在 40 到 49 之间 - 三等
百分比低于 40 - 不及格

编写一个程序来计算学生获得的等级。

编写此示例程序有两种方法。这些方法如下所示。

```c
/* Marks.c */
#include <stdio.h>
int main()
{
    int m1, m2, m3, m4, m5, per;
    printf("Enter marks in five subjects ");
    scanf("%d %d %d %d ", &m1, &m2, &m3, &m4, &m5);
    per = (m1 + m2 + m3 + m4 + m5) * 100 / 500;
    if (per >= 60)
    printf("First division\n");
    else
    if (per >= 50)
    printf("Second division\n");
```



else
if ( per >= 40 )
printf ( "Third division\n" ) ;
else
printf ( "Fail\n" ) ;
}

这是一个直截了当的程序。请注意，该程序使用了嵌套的 if-else。尽管程序运行正常，但它有三个缺点：

- (a) 随着条件数量的增加，缩进层级也在不断增加。结果，整个程序会不断向右延伸。以至于整个程序在屏幕上都无法完全显示。因此，如果程序出现问题，定位问题出在哪里就会变得困难。
- (b) 难以匹配对应的 if 和 else。
- (c) 难以匹配对应的花括号。

这三个问题都可以通过使用“逻辑运算符”来消除。下面的程序说明了这一点：

```
/* Method -- II */
# include <stdio.h>
int main( )
{
int m1, m2, m3, m4, m5, per ;
printf ( "Enter marks in five subjects " ) ;
scanf ( "%d %d %d %d %d", &m1, &m2, &m3, &m4, &m5 ) ;
per = ( m1 + m2 + m3 + m4 + m5 ) / 500 * 100 ;
if ( per >= 60 )
printf ( "First division\n" ) ;
if ( ( per >= 50 ) && ( per < 60 ) )
printf ( "Second division\n" ) ;
if ( ( per >= 40 ) && ( per < 50 ) )
printf ( "Third division\n" ) ;
if ( per < 40 )
printf ( "Fail\n" ) ;
```

在第二个 if 语句中，&& 运算符用于组合两个条件。只有当两个条件都求值为 true 时，才会打印“Second division”。

上述三个缺点在该程序中都已克服。然而，该程序也有负面的一面。即使第一个条件为 true，所有其他条件仍会被检查。这会增加程序的执行时间。可以使用下一节讨论的 else if 子句来避免这一问题。

## else if 子句

让我们现在使用 else if 块重写示例 4.1 的程序。

```
/* use if ladder demo */
if ( per >= 60 )
    printf ( "First division\n" );
else if ( per >= 50 )
    printf ( "Second division\n" );
else if ( per >= 40 )
    printf ( "Third division\n" );
else
    printf ( "Fail\n" );
```

使用 if - else if - else 可以减少语句的缩进。这里，最后的 else 仅在所有条件都不满足时才执行。此外，如果某个条件满足，则其下方的其他条件不会被检查。即使在 else if 链中，最后的 else 也是可选的。

## 使用逻辑运算符 - 是/否问题

逻辑运算符的另一个用处是，当我们想要编写处理复杂逻辑的程序，而这些逻辑最终只归结为两个答案——是或否时。下面的示例说明了这一点：

示例 4.2：一家公司在以下情况下为其驾驶员投保：

- 如果驾驶员已婚。
- 如果驾驶员未婚、男性且年龄超过 30 岁。
- 如果驾驶员未婚、女性且年龄超过 25 岁。

在所有其他情况下，驾驶员不投保。如果驾驶员的婚姻状况、性别和年龄为输入，请编写一个程序来确定驾驶员是否应该投保。

程序的最终结果是——要么驾驶员应该投保，要么驾驶员不应该投保。因此，可以使用逻辑运算符方便地编写该程序。为此，让我们先确定驾驶员应投保的情况。它们是——驾驶员已婚、驾驶员是年龄超过 30 岁的未婚男性、以及驾驶员是年龄超过 25 岁的未婚女性。由于所有这些情况都会导致驾驶员投保，因此可以使用 && 和 || 将它们组合在一起，如下面的程序所示。

```
/* Insurance of driver - using logical operators */
# include <stdio.h>
void main( )
{
   char sex, m_status ;
   int age ;
   printf ( "Enter age, sex, marital status " ) ;
   scanf ( "%d %c %c", &age, &sex, &m_status ) ;
   if ( ( m_status == 'M' ) || ( m_status == 'U' && sex == 'M' && age > 30 ) ||
       ( m_status == 'U' && sex == 'F' && age > 25 ) )
       printf ( "Driver should be insured\n" ) ;
   else
       printf ( "Driver should not be insured\n" ) ;
   return 0 ;
}
```

在此程序中，需要注意的是：

- 只有当括号内的条件之一求值为 true 时，驾驶员才会投保。
- 要使第二组括号中的表达式求值为 true，表达式中由 && 分隔的每个条件都必须求值为 true。
- 即使第二个括号中的某个条件求值为 false，整个表达式也会求值为 false。
- 上述最后两点同样适用于第三组括号。

在某些程序中，我们可以结合使用 if-else if-else 和逻辑运算符。下面的程序演示了这一点。

## 示例 4.3：编写一个程序，根据以下表格计算工资：

| 性别 | 服务年限 | 学历 | 工资 |
| :--- | :--- | :--- | :--- |
| 男性 | >= 10 | 研究生 | 15000 |
| 男性 | >= 10 | 本科 | 10000 |
| 男性 | < 10 | 研究生 | 10000 |
| 男性 | < 10 | 本科 | 7000 |
| 女性 | >= 10 | 研究生 | 12000 |
| 女性 | >= 10 | 本科 | 9000 |
| 女性 | < 10 | 研究生 | 10000 |
| 女性 | < 10 | 本科 | 6000 |

图 4.1

下面是程序...

```
# include <stdio.h>
int main()
{
 char g ;
 int yos, qual, sal = 0 ;
 printf ( "Enter Gender, Years of Service and Qualifications (0 = G, 1 = PG)." ) ;
 scanf ( "%c%d%d", &g, &yos, &qual ) ;
 if ( g == 'm' && yos >= 10 && qual == 1 )
 sal = 15000 ;
 else if ( ( g == 'm' && yos >= 10 && qual == 0 ) ||
 ( g == 'm' && yos < 10 && qual == 1 ) )
 sal = 10000 ;
 else if ( g == 'm' && yos < 10 && qual == 0 )
 sal = 7000 ;
 else if ( g == 'f' && yos >= 10 && qual == 1 )
 sal = 12000 ;
 else if ( g == 'f' && yos >= 10 && qual == 0 )
 sal = 9000 ;
 else if ( g == 'f' && yos < 10 && qual == 1 )
 sal = 10000 ;
 else if ( g == 'f' && yos < 10 && qual == 0 )
 sal = 6000 ;
 printf( "Salary = %d\n", sal );
 return 0 ;
}
```

希望你能自行理解这个程序的实现。

## ! 运算符

第三个逻辑运算符是 NOT 运算符，写作 !。该运算符会反转其作用表达式的结果。因此，如果表达式求值为 true，则对其应用 ! 运算符会得到 false。反之亦然，如果表达式求值为 false，则对其应用 ! 会使其变为 true。下面是一个展示 ! 运算符用法的示例。

```
if ( y < 10 )
```

如果 y 小于 10，结果将为 false，因为 ( y < 10 ) 为 true。

NOT 运算符常用于反转单个变量的逻辑值，如表达式所示

```
if ( ! flag )
```

这等同于说：

```
if ( flag == 0 )
```

图 4.2 总结了所有三个逻辑运算符的工作原理。

| x | y | !x | !y | x && y | x || y |
|---|---|---|---|---|---|
| 假 | 假 | 真 | 真 | 假 | 假 |
| 假 | 真 | 真 | 假 | 假 | 真 |
| 真 | 假 | 假 | 真 | 假 | 真 |
| 真 | 真 | 假 | 假 | 真 | 真 |

## 运算符优先级再探

既然我们现在已将逻辑运算符添加到已知运算符列表中，是时候回顾这些运算符及其优先级了。图 4.3 总结了我们迄今所见的运算符。运算符在表中的位置越高，其优先级越高。（运算符的完整优先级表见附录 B。）

| 运算符 | 类型 |
|---|---|
| ! | 逻辑非 |
| * / % | 算术和取模 |
| + - | 算术 |
| < > <= >= | 关系 |
| == != | 关系 |
| && | 逻辑与 |
| || | 逻辑或 |
| = | 赋值 |

图 4.3

## 条件运算符

条件运算符 ? 和 : 有时被称为三元运算符，因为它们接受三个参数。事实上，它们构成了一种简化的 if-then-else。其一般形式是，

```
expression 1 ? expression 2 : expression 3
```

这个表达式的意思是：“如果表达式 1 为 true，则返回的值将是表达式 2，否则返回的值将是表达式 3”。让我们通过几个示例来理解这一点。

- (a)
  ```
  int x, y;
  scanf ( "%d", &x );
  y = ( x > 5 ? 3 : 4 );
  ```

  如果 x 大于 5，该语句将 3 存储在 y 中，否则将 4 存储在 y 中。

- (b)
  ```
  char a;
  int y;
  scanf ( "%c", &a );
  y = ( a >= 65 && a <= 90 ? 1 : 0 );
  ```





如果 a >= 65 && a <= 90 的求值结果为 true，则 1 会被赋值给 y，否则 0 会被赋值给 y。

关于条件运算符，以下几点可供注意：

- (a) ? 或 : 后面的语句不一定只能是算术语句。以下示例对此进行了说明：

- (b) 条件运算符可以嵌套，如下所示。

- (c) 查看以下条件表达式：

这将报错 'Lvalue Required'。可以通过将 : 部分中的语句用一对括号括起来来克服此错误。如下所示。

在没有括号的情况下，编译器认为 b 被赋值为第二个 = 左侧表达式的结果。因此它会报错。

- (d) 条件运算符的局限在于，? 或 : 之后只能出现一个 C 语句。

![](img/b89c7894022dcee44acd869c71d258b6_80_0.png)

## 问题 4.1

从键盘输入一个年份，编写程序判断该年份是否为闰年。使用逻辑运算符 && 和 ||。

## Program

```c
/* Check whether a year is leap or not */
# include <stdio.h>
int main()
{
    int year ;
    printf ( "\nEnter year: " ) ;
    scanf ( "%d", &year ) ;
    if ( year % 400 == 0 || year % 100 != 0 && year % 4 == 0 )
        printf ( "Leap year\n" ) ;
    else
        printf ( "Not a leap year\n" ) ;
    return 0 ;
}
```

## 输出

输入年份：1900
不是闰年

## 问题 4.2

如果从键盘输入一个字符，编写程序判断该字符是大写字母、小写字母、数字还是特殊符号。

下表显示了各种字符的 ASCII 值范围：

| 字符 | ASCII 值 |
| :--- | :--- |
| A - Z | 65 - 90 |
| a - z | 97 - 122 |
| 0 - 9 | 48 - 57 |
| 特殊符号 | 0 - 47, 58 - 64, 91 - 96, 123 - 127 |

## Program

```c
/* Check type of character entered from the keyboard */
# include <stdio.h>
int main( )
{
    char ch ;
    printf( "\nEnter a character from the keyboard: " ) ;
    scanf( "%c", &ch ) ;
    if ( ch >= 65 && ch <= 90 )
        printf( "The character is an uppercase letter\n" ) ;
    if ( ch >= 97 && ch <= 122 )
        printf( "The character is a lowercase letter\n" ) ;
    if ( ch >= 48 && ch <= 57 )
        printf( "The character is a digit\n" ) ;
    if ( ( ch >= 0 && ch < 48 ) || ( ch > 57 && ch < 65 )
        || ( ch > 90 && ch < 97 ) || ch > 122 )
        printf( "The character is a special symbol\n" ) ;
    return 0 ;
}
```

## 输出

从键盘输入一个字符：A
该字符是大写字母

## 问题 4.3

如果从键盘输入三角形的三条边，编写程序检查三角形是否有效。如果两边之和大于三条边中最长的一边，则三角形有效。

## Program

```c
/* Check whether a triangle is valid or not */
# include <stdio.h>
int main( )
{
    int side1, side2, side3, largeside, sum ;
    printf( "\nEnter three sides of the triangle: " ) ;
    scanf( "%d %d %d", &side1, &side2, &side3 ) ;
    if ( side1 > side2 )
    {
        if ( side1 > side3 )
        {
            sum = side2 + side3 ; largeside = side1 ;
        }
        else
        {
            sum = side1 + side2 ; largeside = side3 ;
        }
    }
    else
    {
        if ( side2 > side3 )
        {
            sum = side1 + side3 ; largeside = side2 ;
        }
        else
        {
            sum = side1 + side2 ; largeside = side3 ;
        }
    }
    if ( sum > largeside )
        printf ( "The triangle is a valid triangle\n" ) ;
    else
        printf ( "The triangle is an invalid triangle\n" ) ;
    return 0 ;
}
```

## 输出

输入三角形的三条边：3 4 5
该三角形是有效三角形

![](img/b89c7894022dcee44acd869c71d258b6_83_0.png)

## [A] 如果 a = 10，b = 12，c = 0，求下表中表达式的值：

| 表达式 | 值 |
|---|---|
| a = 6 && b > 5 | 1 |
| a == 9 || b < 3 | |
| ! (a < 10) | |
| ! (a > 5 && c) | |
| 5 && c = 8 | |

## [6] 以下程序的输出将是什么：

- (a)

```c
# include <stdio.h>
int main()
{
int i = 4, z = 12 ;
if ( i = 5 || z > 50 )
printf ( "Dean of students affairs\n" ) ;
else
printf ( "Dosa\n" ) ;
return 0 ;
}
```

- (b)

```c
# include <stdio.h>
int main()
{
int i = 4, j = -1, k = 0, w, x, y, z ;
w = i || j || k ;
x = i && j && k ;
y = i || j && k ;
z = i && j || k ;
printf ( "w = %d x = %d y = %d z = %d\n", w, x, y, z ) ;
return 0 ;
}
```

- (c)

```c
# include <stdio.h>
int main()
{
int x = 20, y = 40, z = 45 ;
if ( x > y && x > z )
printf ( "biggest = %d\n", x ) ;
else if ( y > x && y > z )
printf ( "biggest = %d\n", y ) ;
else if ( z > x && z > y )
printf ( "biggest = %d\n", z ) ;
return 0 ;
}
```

- (d)

```c
# include <stdio.h>
int main()
{
int i = -4, j, num ;
j = ( num < 0 ? 0 : num * num ) ;
printf ( "%d\n", j ) ;
return 0 ;
}
```

- (e)

```c
# include <stdio.h>
int main()
{
int k, num = 30 ;
k = ( num > 5 ? ( num <= 10 ? 100 : 200 ) : 500 ) ;
printf ( "%d\n", num ) ;
return 0 ;
}
```

## [C] 指出以下程序中的错误（如果有）：

- (a)

```c
# include <stdio.h>
int main()
{
char spy = 'a', password = 'z' ;
if ( spy == 'a' or password == 'z' )
printf ( "All the birds are safe in the nest\n" ) ;
return 0 ;
}
```

- (b)

```c
# include <stdio.h>
int main()
{
int i = 10, j = 20 ;
if ( i = 5 ) && if ( j = 10 )
printf ( "Have a nice day\n" ) ;
return 0 ;
}
```

- (c)

```c
# include <stdio.h>
int main()
{
    int x = 10, y = 20 ;
    if ( x >= 2 && y <= 50 )
    printf ( "%d\n", x ) ;
    return 0 ;
}
```

- (d)

```c
# include <stdio.h>
int main()
{
    int x = 2 ;
    if ( x == 2 && x != 0 ) ;
    printf ( "Hello\n" ) ;
    else
    printf ( "Bye\n" ) ;
    return 0 ;
}
```

- (e)

```c
# include <stdio.h>
int main()
{
    int j = 65 ;
    printf ( "j >= 65 ? %d : %c\n", j ) ;
    return 0 ;
}
```

- (f)

```c
# include <stdio.h>
int main()
{
    int i = 10, j ;
    i >= 5 ? j = 10 : j = 15 ;
    printf ( "%d %d\n", i, j ) ;
    return 0 ;
}
```

- (g)

```c
# include <stdio.h>
int main()
{
    int a = 5, b = 6 ;
    ( a == b ? printf ( "%d\n", a ) ) ;
    return 0 ;
}
```

- (h)

```c
# include <stdio.h>
int main()
{
int n = 9 ;
( n == 9 ? printf ( "Correct\n" ) : printf ( "Wrong\n" ) ) ;
return 0 ;
}
```

## [D] 尝试回答以下问题：

- (a) 如果从键盘输入三角形的三条边，编写程序检查三角形是等腰三角形、等边三角形、不等边三角形还是直角三角形。

- (b) 在数字世界中，颜色以红绿蓝（RGB）格式指定，R、G、B 的值在 0 到 255 的整数范围内变化。在印刷出版中，颜色以青品红黄黑（CMYK）格式表示，C、M、Y、K 的值在 0.0 到 1.0 的实数范围内变化。编写一个程序，根据以下公式将 RGB 颜色转换为 CMYK 颜色：

- White = Max(Red / 255, Green / 255, Blue / 255)
- Cyan = (White − Red / 255) / White
- Magenta = (White − Green / 255) / White
- Yellow = (White − Blue / 255) / White
- Black = 1 − White
- 注意，如果 RGB 值全部为 0，则 CMY 值全部为 0，K 值为 1。

- (c) 某种钢材的等级根据以下条件评定：

- (i) 硬度必须大于 50
- (ii) 碳含量必须小于 0.7
- (iii) 抗拉强度必须大于 5600

如果满足所有三个条件，等级为 10

如果满足条件 (i) 和 (ii)，等级为 9

如果满足条件 (ii) 和 (iii)，等级为 8

如果满足条件 (i) 和 (iii)，等级为 7

如果只满足一个条件，等级为 6

如果没有满足任何条件，等级为 5

编写一个程序，要求用户输入所考虑钢材的硬度、碳含量和抗拉强度，并输出钢材等级。

- (d) 身体质量指数（BMI）定义为人的体重（千克）与身高（米）平方的比值。编写一个程序，接收体重和身高，计算 BMI，并根据以下表格报告 BMI 类别：

| BMI 类别 | BMI |
| :--- | :--- |
| 饥饿 | < 15 |
| 厌食 | 15.1 到 17.5 |
| 体重不足 | 17.6 到 18.5 |
| 理想 | 18.6 到 24.9 |
| 超重 | 25 到 25.9 |
| 肥胖 | 30 到 30.9 |
| 病态肥胖 | >= 40 |

## [E] 尝试回答以下问题：

- (a) 使用条件运算符确定：

- (1) 从键盘输入的字符是否为小写字母。

- (2) 从键盘输入的字符是否为特殊符号。

- (b) 编写一个使用条件运算符的程序，判断从键盘输入的年份是否为闰年。

- (c) 编写一个程序，找出从键盘输入的三个数中的最大数。使用条件运算符。





- (d) 编写一个程序，接收以度为单位的角度值，并检查该角度的正弦和余弦的平方和是否等于 1。
- (e) 使用条件运算符重写以下程序。

```c
#include <stdio.h>
int main()
{
    float sal;
    printf("Enter the salary ");
    scanf("%f", &sal);
    if (sal >= 25000 && sal <= 40000)
        printf("Manager\n");
    else
    {
        if (sal >= 15000 && sal < 25000)
            printf("Accountant\n");
        else
            printf("Clerk\n");
    }
    return 0;
}
```

- 可以使用逻辑运算符进行更复杂的决策判断
- 逻辑运算符是 &&、|| 和 !
- 逻辑运算符在 2 种情况下很有用：
  - 1) 检查范围  2) 解决是/否问题
- 决策控制指令的另一种形式是：

```c
if (condition1)
    statement1;
else if (condition2)
    statement2;
else if (condition3)
    statement3;
else
    statement4;
```

<- 如果所有 3 个 if 都失败，else 才会生效

- 优先级：
  - ! * / % + - < > <= >= == != || && =
- 一元运算符 - 只需要 1 个操作数。例如：! sizeof
- 二元运算符 - 需要 2 个操作数。例如：+ - * / % < > <= >= == != || &&
- sizeof 是一个运算符。它返回实体占用的字节数
- sizeof 运算符的用法：
  - a = sizeof ( int )
  - b = sizeof ( num ) ;
- !(a <= b) 等同于 (a > b)。!(a >= b) 等同于 (a < b)
- a = !b 不会改变 b 的值
- a = !a 的意思是，如果 a 是 1 则将其设为 0，如果 a 是 0 则将其设为 1
- "需要 lvalue" 错误意味着 = 号左侧有问题
- 条件运算符 ? : 是三元运算符。一般形式：
  - expression1 ? expression2 : expression3
- ? : 每个部分只能有 1 条语句
- ? : 可以嵌套
- ? : 必须始终成对出现。: 不是可选的
- 如果与 ? : 一起使用，请始终对赋值操作加括号

# 循环控制指令

![](img/b89c7894022dcee44acd869c71d258b6_91_0.png)

> "旋转木马..."

如果你想求 100 组三个数的平均值，你会真的运行 100 次程序吗？显然不会，总有更好的方法。本章将向你展示如何完成这个任务...

## C 内容

- 循环
- while 循环
  - 技巧与陷阱
  - 更多运算符
- 程序
- 练习
- KanNotes

迄今为止我们开发的程序使用的是顺序控制指令或决策控制指令。这些程序的性质有限，因为执行时，它们总是以同样的方式，完全相同地执行一系列动作，且只执行一次。在编程中，我们经常需要反复执行一个动作，每次细节往往都有所不同。满足这一需求的机制就是“循环控制指令”，而循环正是本章的主题。

## 循环

计算机的多功能性在于其能够重复执行一组指令。这涉及按指定次数重复程序的某部分，或直到满足特定条件为止。这种重复操作通过循环控制指令来完成。重复程序某部分有三种方法。它们是：

- (a) 使用 while 语句
- (b) 使用 for 语句
- (c) 使用 do-while 语句

让我们先从理解 while 循环开始。

### while 循环

while 循环非常适合我们希望重复执行某些指令固定次数的情况。例如，我们可能希望为 3 组本金、年数和利率的值计算单利。下面是可以实现这一点的程序...

```c
/* Calculation of simple interest for 3 sets of p, n and r */
#include <stdio.h>
int main()
{
    int p, n, count;
    float r, si;
    count = 1;
    while (count <= 3)
    {
        printf("\nEnter values of p, n and r ");
        scanf("%d %d %f", &p, &n, &r);
        si = p * n * r / 100;
        printf("Simple interest = Rs. %f\n", si);
        count = count + 1;
    }
    return 0;
}
```

下面是该程序执行时的交互示例。

```
Enter values of p, n and r 1000 5 13.5
Simple interest = Rs. 675.000000
Enter values of p, n and r 2000 5 13.5
Simple interest = Rs. 1350.000000
Enter values of p, n and r 3500 5 3.5
Simple interest = Rs. 612.500000
```

该程序执行 while 后面的所有语句 3 次。计算单利的逻辑写在这些语句中，并用一对花括号括起来。这些语句构成了 while 循环的“循环体”。while 后面的括号包含一个条件。只要该条件保持为真，while 循环体中的语句就会反复执行。起初，变量 count 被初始化为 1，每次执行单利逻辑时，count 的值都会加 1。变量 count 通常被称为“循环计数器”或“索引变量”。

while 循环的操作如图 5.1 所示。

![](img/b89c7894022dcee44acd869c71d258b6_94_0.png)

### 技巧与陷阱

关于 while，请注意以下几点...

- **while** 循环内的语句会一直执行，直到被测试的条件保持为真。当条件变为假时，控制权将传递给 **while** 循环体之后的第一条语句。

- 几乎总是，**while** 必须测试一个最终会变为假的条件，否则循环将永远无限期地执行下去。

```c
int i = 1;
while (i <= 10)
{
    sum = sum + i;
}
```

这是一个无限循环，因为 i 始终等于 1。正确的做法是在循环体中递增 i。

- 与其递增循环计数器，不如递减它，仍然可以让循环体反复执行。如下所示。

```c
int i = 10;
while (i > 0)
{
    printf("Make the counter iterate\n");
    i = i - 1;
}
```

- 循环计数器不一定非要是 int 类型，甚至可以是 float 类型。

```c
float a = 10.0;
while (a > 10.0)
{
    printf("Raindrops on roses...\n");
    printf("...so do whiskery kittens\n");
    a = a - 0.1;
}
```

- 即使是浮点型循环计数器也可以递减。同样，递增和递减可以是任何值，不一定是 1。

- 被测试的条件可以使用关系运算符或逻辑运算符，如以下示例所示：

```c
while (i >= 0)
while (i >= 10 && j <= 10)
while (i >= 10 || j <= 10 || k >= 99)
```

- 如果循环内只有一条语句，则 { } 为可选。

- 以下程序的输出将是什么：

```c
#include <stdio.h>
int main()
{
    int i = 1;
    while (i <= 10)
    {
        printf("%d\n", i);
    }
    return 0;
}
```

这是一个无限循环，而且根本没有任何输出。原因是，我们粗心地在 **while** 后面加了一个分号。这会使循环像这样工作...

```c
while (i <= 10)
;
{
    printf("%d\n", i);
}
```

由于 i 的值没有递增，控制权将永远在循环中旋转。请注意，将 **printf()** 和 **i = i + 1** 用一对花括号括起来并不是错误。事实上，我们可以用一对花括号括起任何单条语句或一组语句，而不会影响程序的执行。

### 更多运算符

有几个运算符经常与 while 一起使用。为了说明它们的用法，让我们考虑一个问题：在屏幕上打印 1 到 10 的数字。执行此任务的程序可以用 while 以以下不同方式编写：

- (a)

```c
#include <stdio.h>
int main()
{
    int i = 1;
    while (i <= 10)
    {
        printf("%d\n", i);
        i = i + 1;
    }
    return 0;
}
```

这是打印 1 到 10 数字最直接的方法。

- (b)

```c
#include <stdio.h>
int main()
{
    int i = 1;
    while (i <= 10)
    {
        printf("%d\n", i);
        i++;
    }
    return 0;
}
```

请注意，递增运算符 ++ 每次执行语句 i++ 时都会将 i 的值加 1。同样，要将变量的值减 1，也可以使用递减运算符 --。

但是，切勿使用 n+++ 将 n 的值加 2，因为 C 语言中不存在 +++ 运算符。

- (c)

```c
#include <stdio.h>
```



int main()
{
    int i = 1 ;
    while ( i <= 10 )
    {
        printf ( "%d\n", i ) ;
        i += 1 ;
    }
    return 0 ;
}

注意，+= 是复合赋值运算符。它将 i 的值递增 1。同样，j = j + 10 也可以写成 j += 10。其他复合赋值运算符有 -=、*=、/= 和 %=。

```
#include <stdio.h>
int main()
{
    int i = 0 ;
    while ( i++ < 10 )
        printf ( "%d\n", i ) ;
    return 0 ;
}
```

在语句 while ( i++ < 10 ) 中，首先执行 i 与 10 的比较，然后进行 i 的递增。由于 i 的递增发生在比较之后，这里的 ++ 运算符称为后递增运算符。当控制到达 printf( ) 时，i 已经被递增，因此 i 必须初始化为 0，而不是 1。

```
#include <stdio.h>
int main()
{
    int i = 0 ;
    while ( ++i <= 10 )
        printf ( "%d\n", i ) ;
    return 0 ;
}
```

在语句 while ( ++i <= 10 ) 中，首先进行 i 的递增，然后执行 i 与 10 的比较。由于 i 的递增发生在比较之前，这里的 ++ 运算符称为前递增运算符。

## 问题 5.1

编写一个程序，计算 10 名员工的加班费。加班费按每小时 12.00 卢比的费率支付，适用于超过 40 小时的每一小时工作时间。假设员工不会工作不足一小时的部分。

### 程序

```
/* Determine overtime pay of 10 employees. */
#include <stdio.h>
int main()
{
    float otpay ;
    int hour, i = 1 ;
    while ( i <= 10 ) /* Loop for 10 employees */
    {
        printf ( "\nEnter no. of hours worked: " ) ;
        scanf ( "%d", &hour ) ;
        if ( hour > 40 )
            otpay = ( hour - 40 ) * 12 ;
        else
            otpay = 0 ;
        printf ( "Hours = %d Overtime pay = Rs.%f\n", hour, otpay ) ;
        i++ ;
    }
    return 0 ;
}
```

### 输出

输入工作小时数：45
小时数 = 45 加班费 = Rs.60.000000

输入工作小时数：50
小时数 = 50 加班费 = Rs.120.000000

输入工作小时数：20
小时数 = 20 加班费 = Rs.0.000000

## 问题 5.2

编写一个程序，求从键盘输入的任意数字的阶乘值。

### 程序

```
/* Calculation of factorial value of a number */
#include <stdio.h>
int main( )
{
   int num, i, fact ;
   printf ( "Enter a number: " ) ;
   scanf ( "%d", &num ) ;
   fact = i = 1 ;
   while ( i <= num )
   {
      fact = fact * i ;
      i++ ;
   }
   printf ( "Factorial value of %d = %d\n", num, fact ) ;
   return 0 ;
}
```

### 输出

输入一个数字：14
14 的阶乘值 = 1278945280

## 问题 5.3

通过键盘输入两个数字。编写一个程序，求一个数字的另一个数字次方的值。

### 程序

```
/* Compute value of one number raised to another */
#include <stdio.h>
int main()
{
    float x, power ;
    int i, y ;
    printf( "\nEnter two numbers: " ) ;
    scanf( "%f %d", &x, &y ) ;
    power = i = 1 ;
    while ( i <= y )
    {
        power = power * x ;
        i++ ;
    }
    printf( "%f to the power %d is %f\n", x, y, power ) ;
    return 0 ;
}
```

### 输出

输入两个数字：2.5 3
2.500000 的 3 次方是 15.625000

## [A] 以下程序的输出将是什么：

```
#include <stdio.h>
int main()
{
    int i = 1 ;
    while ( i <= 10 ) ;
    {
        printf( "%d\n", i ) ;
        i++ ;
    }
    return 0 ;
}
```

```
#include <stdio.h>
int main()
{
    int x = 4, y, z ;
    y = -x ;
    z = x-- ;
    printf ( "%d %d %d\n", x, y, z ) ;
    return 0 ;
}
```

```
#include <stdio.h>
int main( )
{
int x = 4, y = 3, z ;
z = x -= - y ;
printf ( "%d %d %d\n", x, y, z ) ;
return 0 ;
}
```

```
#include <stdio.h>
int main( )
{
while ( 'a' < 'b' )
printf ( "malayalam is a palindrome\n" ) ;
return 0 ;
}
```

```
#include <stdio.h>
int main( )
{
int i ;
while ( i = 10 )
{
printf ( "%d\n", i ) ;
i = i + 1 ;
}
return 0 ;
}
```

```
#include <stdio.h>
int main( )
{
float x = 1.1 ;
while ( x == 1.1 )
{
printf ( "%f\n", x ) ;
x = x - 0.1 ;
}
return 0 ;
}
```

## [B] 尝试回答以下问题：

- (a) 编写一个程序，使用 while 循环打印所有 ASCII 值及其对应的字符。ASCII 值范围从 0 到 255。

- (b) 编写一个程序，打印 1 到 500 之间的所有阿姆斯特朗数。如果一个数的各位数字立方和等于该数本身，则该数称为阿姆斯特朗数。例如，153 = ( 1 * 1 * 1 ) + ( 5 * 5 * 5 ) + ( 3 * 3 * 3 )。

- (c) 编写一个计算机与用户之间进行的火柴棋游戏程序。你的程序应确保计算机总是获胜。游戏规则如下：

  - 共有 21 根火柴。

  - 计算机要求玩家拿 1、2、3 或 4 根火柴。

  - 人拿完后，计算机进行拿取。

  - 谁被迫拿走最后一根火柴，谁就输掉游戏。

- (d) 编写一个程序，一直输入数字直到用户不想输入为止。最后应显示输入的正数、负数和零的个数。

- (e) 编写一个程序，接收一个整数并求其八进制等价数。（提示：要获得整数的八进制等价数，不断将其除以 8，直到被除数不再为零，然后将得到的余数按逆序写出。）

- (f) 编写一个程序，求通过键盘输入的一组数字的极差。极差是列表中最小数和最大数之差。

![](img/b89c7894022dcee44acd869c71d258b6_103_0.png)

- 重复控制指令用于在程序中重复执行一组语句。

- 它使用以下方式实现：i) while 循环

- 2) for 循环

- 3) do-while 循环

- while 的一般形式：

```
i = 1; /* initialization of loop counter */
while ( i <= 10 ) /* testing of loop counter */
{
    statement1 ;
    statement2 ;
    i++ ; /* incrementation of loop counter */
}
```

- i++ 使值递增 1

- i-- 使 i 的值递减 1

- 不存在 **、// 和 %% 运算符

- 表达式 i = i + 1、i++ 和 ++i 完全相同

- j = ++i ; 先递增 i，然后将递增后的值赋给 j

- j = i++ ; 先将 i 的当前值赋给 j，然后递增 i

- while ( ++i < 10 ) 先递增 i，然后检查条件

- while ( i++ < 10 ) 先检查条件，然后递增 i

- i = i + 5 与 i += 5 相同

- 复合赋值运算符：+=、-=、*=、/= 和 %=

- 运行和与积使用以下方式实现：

```
s = 0 ;
p = 1 ;
while ( condition )
{
    /* calculate term */
    s = s + term ;
    p = p * term ;
}
```

# 6 更复杂的重复

> "穿过重重障碍..."

x 的取值范围是 1 到 10。对于每个 x，y 以 0.5 为步长从 0.5 取到 2.25，对于每个 y，z 以 0.5 为递减量从 100 取到 55，对于每个 z，m 从 4 开始以 4 的倍数递增。迷失在重重循环中了吗？好吧，本章将向你展示如何在 C 语言中实现这种复杂的重复...

## C 目录

- for 循环
  - 循环嵌套
  - for 循环中的多重初始化
- break 语句
- continue 语句
- do-while 循环
- 奇特循环
- 程序
- 练习
- 要点笔记

上一章的程序展示了如何使用 **while** 循环重复执行程序中的指令。本章探讨另外两种循环——**for** 和 **do-while**。循环不仅仅是重复指令。例如，如果我们希望突然终止循环，或在循环执行时跳过某些指令，或无限次重复某事，或重复未知次数，或仅重复一次，这些情况在本章中都有涉及。

## for 循环

**for** 循环允许我们在一行中指定循环的三个方面：

- (a) 将循环计数器设置为初始值。

- (b) 测试循环计数器，以确定其值是否已达到所需的重复次数。

- (c) 每次执行循环体后增加循环计数器的值。

**for** 循环的一般形式如下：

```
for ( initialise counter ; test counter ; increment counter )
{
    do this ;
    and this ;
}
```

现在让我们使用 **for** 编写单利程序。将此程序与我们使用 **while** 编写的程序进行比较。

```
/* Calculation of simple interest for 3 sets of p, n and r */
#include <stdio.h>
int main( )
{
    int p, n, count ;
    float r, si ;

    for ( count = 1 ; count <= 3 ; count = count + 1 )
    {
        printf ( "Enter values of p, n, and r" ) ;
        scanf ( "%d %d %f", &p, &n, &r ) ;
        si = p * n * r / 100 ;
        printf ( "Simple Interest = Rs.%f", si ) ;
    }
}





你可以观察到，循环结构所需的三个步骤——初始化、测试和递增——现在已全部合并在一条 for 语句中。

让我们来看看 for 语句是如何执行的：

- 当 for 语句第一次执行时，count 的值被设置为初始值 1。
- 接下来测试条件 count <= 3。由于 count 是 1，条件满足，循环体第一次执行。
- 当到达 for 的右花括号时，控制权返回到 for 语句，其中 count 的值加 1。
- 再次执行测试，以检查 count 的新值是否超过 3。
- 如果 count 的值小于或等于 3，则 for 花括号内的语句再次执行。
- for 循环体继续执行，直到 count 不再超过最终值 3。
- 当 count 达到值 4 时，控制权退出循环，并转移到 for 循环体之后的语句（如果有的话）。

需要注意的是，for 循环的初始化、测试和递增部分可以被任何有效表达式替换。因此，以下 for 循环都是完全正确的。

```
for (i = 0; i <= 9; i++)
printf("%d", i);
for (i = 4; i != 0; i--)
printf("%d", i);
for (i = 1; i <= 10; printf("%d", i++))
for (scanf("%d", &i); i <= 10; i++)
printf("%d", i);
```

让我们现在编写程序，以不同的方式打印 1 到 10 的数字。这次我们将使用 for 循环而不是 while 循环。

```
#include <stdio.h>
int main()
{
 int i;
 for ( i = 1 ; i <= 10 ; i = i + 1 )
   printf ( "%d\n", i );
 return 0 ;
}
```

除了 i = i + 1，也可以使用语句 i++ 或 i += 1。由于 for 循环体中只有一条语句，因此省略了一对花括号。与 while 一样，for 的默认作用域是 for 之后的紧邻语句。

```
#include <stdio.h>
int main()
{
 int i;
 for ( i = 1 ; i <= 10 ; )
 {
   printf ( "%d\n", i );
   i = i + 1 ;
 }
 return 0 ;
}
```

在这里，递增是在 for 循环体内完成的。尽管如此，条件后面的分号（;）是必要的。

```
#include <stdio.h>
int main()
{
 int i = 1 ;
 for ( ; i <= 10 ; i = i + 1 )
   printf ( "%d\n", i );
 return 0 ;
}
```

在这里，初始化是在声明语句本身中完成的，但条件前面的分号仍然是必要的。

```
#include <stdio.h>
int main()
{
    int i = 1 ;
    for ( ; i <= 10 ; )
    {
        printf ( "%d\n", i ) ;
        i = i + 1 ;
    }
    return 0 ;
}
```

在这里，初始化和递增都没有在 for 语句中完成，但两个分号仍然是必要的。

```
#include <stdio.h>
int main()
{
    int i ;
    for ( i = 0 ; i++ < 10 ; )
        printf ( "%d\n", i ) ;
    return 0 ;
}
```

在这里，比较和递增都是通过同一个表达式 i++ < 10 完成的。由于 ++ 运算符在 i 之后，先进行比较，然后进行递增。请注意，有必要将 i 初始化为 0。

```
#include <stdio.h>
int main()
{
    int i ;
    for ( i = 0 ; ++i <= 10 ; )
        printf ( "%d\n", i ) ;
    return 0 ;
}
```

在这里，比较和递增同样是通过同一个表达式 ++i <= 10 完成的。由于 ++ 在 i 之前，首先

## 循环嵌套

就像 if 语句可以嵌套一样，while 和 for 也可以嵌套。以下程序展示了嵌套循环的工作原理。

```
/* Demonstration of nested loops */
#include <stdio.h>
int main()
{
int r, c, sum ;
for ( r = 1 ; r <= 3 ; r++ ) /* outer loop */
{
for ( c = 1 ; c <= 2 ; c++ ) /* inner loop */
{
sum = r + c ;
printf ( "\nr = %d c = %d sum = %d\n", r, c, sum ) ;
}
}
return 0 ;
}
```

当你运行这个程序时，将得到以下输出：

```
r = 1 c = 1 sum = 2
r = 1 c = 2 sum = 3
r = 2 c = 1 sum = 3
r = 2 c = 2 sum = 4
r = 3 c = 1 sum = 4
r = 3 c = 2 sum = 5
```

在这里，对于 r 的每个值，内层循环都会循环两次，变量 c 取值从 1 到 2。当 c 的值超过 2 时，内层循环终止；当 r 的值超过 3 时，外层循环终止。

如你所见，外层 for 循环的循环体有缩进，内层 for 循环的循环体进一步缩进。这些多层缩进使程序更易于理解。

与其使用两条语句，一条用于计算 sum，另一条用于打印它，不如将它们合并为一条语句，如下所示：

```
printf ( "r = %d c = %d sum = %d\n", r, c, i = c );
```

就像这里嵌套了 for 循环一样，两个 while 循环也可以嵌套。不仅如此，for 循环可以出现在 while 循环中，或者 while 循环可以出现在 for 循环中。

## for 循环中的多重初始化

for 循环中的初始化表达式可以包含多个用逗号分隔的语句。例如，

```
for ( i = 1, j = 2; j <= 10; j++ )
```

for 循环中也可以进行多重递增。同样，测试表达式中允许有多个条件。这些条件应使用逻辑运算符 && 和/或 || 连接在一起。

## break 语句

我们经常会遇到这种情况：想要立即跳出循环，而不必等到回到条件判断处。关键字 break 允许我们做到这一点。当在任何循环中遇到 break 时，控制权会自动转移到循环后的第一条语句。break 通常与 if 一起使用。让我们考虑以下示例来理解它：

## 示例 6.1：编写一个程序来判断一个数是否为质数。如果一个数只能被 1 或它本身整除，则称为质数。

要测试一个数是否为质数，我们只需用从 2 到该数减一的所有数依次除它。如果这些除法中任何一个的余数为零，则该数不是质数。如果没有任何除法得到零余数，则该数是质数。以下程序实现了此逻辑：

```
#include <stdio.h>
#include <conio.h>
void main()
{
    int num, i ;
    printf ( "Enter a number" ) ;
    scanf ( "%d", &num ) ;

while ( i <= num - 1 )
{
    if ( num % i == 0 )
    {
        printf( "Not a prime number\n" );
        break ;
    }
    ++i ;
}
if ( i == num )
{
    printf( "Prime number\n" ) ;
}
```

在这个程序中，一旦 num % i 为零（即 num 能被 i 整除），就会打印消息“Not a prime number”，并且控制权跳出 while 循环。为什么程序在 while 循环后还需要一个 if 语句呢？嗯，控制权到达 while 循环外部有两种可能性：

- (a) 它跳出是因为该数被证明不是质数。
- (b) 循环结束是因为 i 的值变得等于 num。

在第二种情况下，当循环终止时，这意味着在 2 到 num - 1 之间没有数能整除 num。也就是说，num 确实是一个质数。如果为真，程序应打印消息“Prime number”。

关键字 break 只会从其所在的 while 循环中跳出控制权。考虑以下程序，它说明了这一事实：

```
#include <stdio.h>
int main()
{
    int i = 1, j = 1 ;
    while ( i++ <= 100 )
    {
        while ( j++ <= 200 )
        {
            if ( j == 150 )
                break ;
            else
printf ( "%d %d\n", i, j );
}
return 0 ;
```

在这个程序中，当 j 等于 150 时，**break** 只将控制权带出内层 **while**，因为它位于内层 **while** 内部。

## continue 语句

在某些编程场景中，我们希望将控制权转移到循环开头，跳过循环内尚未执行的语句。关键字 continue 允许我们做到这一点。当在任何循环中遇到 continue 时，控制权会自动转移到循环开头。

continue 通常与 if 一起使用。例如，让我们考虑以下程序：

```
#include <stdio.h>
int main()
{
    int i, j ;
    for ( i = 1 ; i <= 2 ; i++ )
    {
        for ( j = 1 ; j <= 5 ; j++ )
        {
            if ( j == i )
                continue ;
            printf ( "%d %d\n", i, j ) ;
        }
    }
    return 0 ;
}
```

上述程序的输出将是...

- 1 2
- 2 1


请注意，当 i 的值等于 j 的值时，continue 语句会将控制权转移到 for 循环（内层），跳过 for 循环（内层）中其余待执行的语句。

## do-while 循环

do-while 循环的形式如下：

```
do
{
    this;
    and this;
} while ( this condition is true );
```

while 和 do-while 循环的工作方式存在细微差别。这种差别在于条件测试的位置。while 循环会在执行 while 循环内的任何语句之前测试条件。与此相反，do-while 循环会在执行完循环内的语句后再测试条件。

这意味着，即使条件第一次就不成立，do-while 循环也会至少执行一次其语句。而 while 循环则相反，如果条件第一次就不成立，它将不会执行其语句。下面的程序更清楚地说明了这一差别：

```
#include <stdio.h>
int main( )
{
    while ( 4 == 5 )
    printf ( "Hello there\n" );
    return 0;
}
```

在这里，由于条件第一次就不成立，printf( ) 根本不会被执行。现在我们使用 do-while 循环来编写相同的程序。

```
#include <stdio.h>
int main( )
{
    do
    {
    printf ( "Hello there\n" );
    }
}
```

```
while (a <= 10) {
    return(0);
}
```

在这个程序中，**printf( )** 会被执行一次，因为先执行循环体，然后再测试条件。

**break** 和 **continue** 也可以与 **do-while** 循环一起使用。**break** 会跳过条件测试，将控制权移出 **do-while** 循环。**continue** 会将控制权直接发送到循环末尾的测试处。

## 奇特循环

迄今所用的循环都在其中执行有限次语句。但有时会遇到这种情况：事先不知道循环中的语句需要执行多少次。这种情况可以按如下方式编程。

```
#include <stdio.h>
void main( )
{
    int num ;
    for ( ; ; )
    {
        printf ( "Enter a number " ) ;
        scanf ( "%d", &num ) ;
        printf ( "square of %d is %d\n", num, num * num ) ;
        printf ( "Want to enter another number y/n " ) ;
        fflush ( stdin ) ;
        scanf ( "%c", &another ) ;
    } while ( another == 'y' ) ;
    return 0 ;
}
```

以下是示例输出...

Enter a number 5
square of 5 is 25
Want to enter another number y/n
Enter a number 7
square root of x Want to enter another number y/n

在这个程序中，只要用户继续回答 y，do-while 循环就会不断执行。一旦用户回答 n，循环就会终止，因为条件 ( another == 'y' ) 不成立。请注意，这个循环确保其中的语句至少执行一次。

你也许在纳闷，我们为什么要使用 fflush( ) 函数。其原因是为了消除 scanf( ) 的一个特性。在输入一个数字并按下回车键后，scanf( ) 会将数字赋值给变量 num，并将回车键留在键盘缓冲区中未读取。因此，当需要针对问题 'Want to enter another number (y/n)' 输入 Y 或 N 时，scanf( ) 会从缓冲区读取回车键，误以为用户输入了回车键。为避免此问题，我们使用 fflush( ) 函数。该函数旨在移除或“刷出”缓冲区中残留的任何数据。传递给 fflush( ) 的参数必须是我们要刷出的缓冲区。此处我们使用了 'stdin'，即与标准输入设备（键盘）相关的缓冲区。

虽然使用 do-while 循环编程此类要求更简单，但如果需要，相同的功能也可以使用 for 和 while 循环来实现。你可以尝试将此作为练习。

![](img/b89c7894022dcee44acd869c71d258b6_117_0.png)

## 问题 6.1

### 程序

```
/* Generate all prime numbers from 1 to 300 */
#include <stdio.h>
int main( )
{
    int num, i ;
    printf( "\nPrime numbers between 1 and 300 are :\n" ) ;
    for ( num = 1 ; num <= 300 ; num++ )
    {
        for ( i = 2 ; i <= num ; i++ )
        {
            if ( num % i == 0 )
                break ;
        }
        printf ( "%d\t", num ) ;
        return 0 ;
    }
}
```

### 输出

1 到 300 之间的素数如下：

| 1 | 2 | 3 | 5 | 7 | 11 | 13 | 17 | 19 | 23 |
|---|---|---|---|---|---|---|---|---|---|
| 29 | 31 | 37 | 41 | 43 | 47 | 53 | 59 | 61 | 67 |
| 71 | 73 | 79 | 83 | 89 | 97 | 101 | 103 | 107 | 109 |
| 113 | 127 | 131 | 137 | 139 | 149 | 151 | 157 | 163 | 167 |
| 173 | 179 | 181 | 191 | 193 | 197 | 199 | 211 | 223 | 227 |
| 229 | 233 | 239 | 241 | 251 | 257 | 263 | 269 | 271 | 277 |
| 281 | 283 | 293 | | | | | | | |

## 问题 6.2

使用 for 循环编写程序，计算以下级数的前七项之和。

1/1! + 2/2! + 3/3! + ......

### 程序

```
/* Sum of first seven terms of a series */
/* Include <stdio.h> */
int main( )
{
    int i = 1, j ;
    float fact, sum = 0.0 ;
    for ( i = 1 ; i <= 7 ; i++ )
    {
        fact = 1.0 ;
        for ( j = 1 ; j <= i ; j++ )
            fact = fact * j ;
        sum = sum + i / fact ;
    }
    printf ( "Sum of series = %f\n", sum );
    return 0 ;
}
```

### 输出

级数之和 = 2.718056

## 问题 6.3

使用 for 循环编写程序，生成 1、2 和 3 的所有组合。

### 程序

```
/* Generate all possible combinations of 1 2 3 */
#include <stdio.h>
int main()
{
int i, j, k;
for (i = 1; i <= 3; i++)
{
for (j = 1; j <= 3; j++)
{
for (k = 1; k <= 3; k++)
printf ( "%d %d %d\n", i, j, k );
}
}
return 0;
}
```

### 输出

1 1 1
1 1 2
.
.
.
2 1 1
.

## 回答以下问题：

(a) break 语句用于退出：

- 1. 一个 if 语句
- 2. 一个 for 循环
- 3. 一个程序
- 4. main( ) 函数

(b) 当我们希望循环内的语句必须被执行时，do-while 循环很有用：

- 1. 仅一次
- 2. 至少一次
- 3. 多次
- 4. 以上都不是

(c) 在 do-while 循环中，初始化、测试和循环体执行的顺序是什么？

- 1. 初始化、循环体执行、测试
- 2. 循环体执行、初始化、测试
- 3. 初始化、测试、循环体执行
- 4. 以上都不是

(d) 以下哪项不是无限循环？

- 1. int i = 1;
     while ( 1 )
     {
     i++ ;
     }
   
- 2. for ( ; ; );
   
- 3. int t = 0, f ;
     while ( t )
     {
     f = 1 ;
     }
   
- 4. int y, x = 0 ;
     do
     {
     y = x ;
     } while ( x == 0

(e) 对于以下程序，下列哪项陈述是正确的？

```
#include <stdio.h>
int main()
{
 int x=10, y = 100 % 90 ;
 for ( i = 1 ; i <= 10 ; i++ ) ;
 if ( x |= y ) ;
 printf ( "x = %d y = %d\n", x, y ) ;
 return 0 ;
}
```

- 1. printf() 函数被调用 10 次。
- 2. 程序将输出 x = 10 y = 10。
- 3. if ( x|=y ) 后面的 ; 不会产生错误。
- 4. 程序不会产生任何输出。
- 5. printf() 函数被调用无限次。

(f) 关于 C 程序中使用的 for 循环，下列哪项陈述是正确的？

- 1. for 循环比 while 循环执行更快。
- 2. 使用 for 循环能做的所有事情，也都可以使用 while 循环来完成。
- 3. for ( ; ; ) 实现一个无限循环。
- 4. 如果希望循环中的语句至少执行一次，可以使用 for 循环。
- 5. for 循环比 do-while 循环执行更快。

(g) 尝试回答以下问题：

(a) 编写程序，打印用户输入的数字的乘法表。乘法表应以以下形式显示：
29 * 1 = 29
29 * 2 = 58
...

(b) 根据一项研究，一个人的近似智力水平可以使用以下公式计算：
i = 2 + ( y + 0.5 * x )




编写一个程序，生成 i、y 和 x 的值表，其中 y 从 1 变化到 6，对于每个 y 值，x 从 5.5 变化到 12.5，步长为 0.5。

- (c) 当年利率为 r %、按年复利 q 次、持续 n 年时，本金 p 会按以下公式复利为金额 a：a = p (1 + r / q) ^nq。编写一个程序，读取 10 组 p、r、n 和 q，并计算相应的 a。

- (d) 自然对数可以用以下级数近似。
(x-1)/x + 1/2 ((x-1)/x)^2 + 1/3 ((x-1)/x)^3 + 1/4 ((x-1)/x)^4 + .....
如果 x 通过键盘输入，编写一个程序来计算该级数前七项的和。

- (e) 编写一个程序，生成所有边长小于或等于 30 的勾股三元组。

- (f) 某个城镇今天的人口为 100000。过去 10 年里，人口以每年 10% 的稳定速率增长。编写一个程序，确定过去十年中每年末的人口。

- (g) 拉马努扣数是可以表示为两个立方数之和的两种不同方式的最小数。编写一个程序，打印所有此类数字，直到一个合理的限制。

- (h) 编写一个程序，打印一天24小时，并加上适当的后缀，如 AM、PM、正午和午夜。

- (i) 编写一个程序，生成以下输出：

![](img/b89c7894022dcee44acd869c71d258b6_122_0.png)

### 3 种循环类型

- i) while
- ii) for
- iii) do - while

用一种循环可以完成的事情，总可以用另外两种循环完成。

### 通常用法

- while - 重复某事未知次数
- for - 重复某事固定次数
- do - while - 至少重复一次某事

| while 循环 | for 循环 | do-while 循环 |
|---|---|---|
| i = 1;<br>while (i <= 10)<br>{<br> statement1;<br> statement2;<br> i++;<br>} | for (i = 1; i <= 10; i++)<br>{<br> statement1;<br> statement2;<br>} | i = 1;<br>do<br>{<br> statement1;<br> statement2;<br> i++;<br>} while (i <= 10); |

for ( ; ; ) 是一个无限循环。while () 会导致错误。

for 循环中允许有多个初始化、条件和增量。示例：

```
for (i = 1, j = 2; i <= 10 && j <= 24; i++, j += 3 )
{
    statement1;
    statement2;
}
```

break - 终止循环的执行

continue - 放弃循环中其余的指令，进入循环的下一次迭代

通常 break 和 continue 以如下形式使用：

```
while ( condition1 )
{
    if ( condition2 )
        break ;
    statement1 ;
    statement2 ;
}
```

```
while ( condition1 )
{
    if ( condition2 )
        continue ;
    statement1 ;
    statement2 ;
}
```

# 7 分支控制指令

![](img/b89c7894022dcee44acd869c71d258b6_125_0.png)

> "多点开关"

选择正确的控制指令可以提高程序的效率和速度。因此，虽然针对变量 x 的 5 个不同值执行不同操作的情况可以使用 5 个 if 语句来实现，但这可能不是一种非常高效的做法。本章将向你展示以更好、更高效的方式实现这一点...

### 内容

- 使用 switch 进行决策
- 技巧与陷阱
- switch 与 if-else 阶梯
- goto 关键字
- 程序
- 练习
- KanNotes

在编程中，我们经常面临需要在多个选项中做出选择的情况，而不仅仅是一两个选项。C 提供了一种特殊的控制语句，允许我们有效地处理此类情况，而不是使用一系列 if 语句。这种控制指令是本章的主题。在本章结束时，我们还将学习一个名为 goto 的关键字，并理解为什么应该避免使用它。

### 使用 switch 进行决策

允许我们从多个选项中做出决策的控制指令称为 switch，或者更准确地说是 switch-case-default，因为这三个关键字共同构成控制语句。它们最常出现的形式如下：

```
switch( integer expression )
{
    case constant 1 :
        do this ;
    case constant 2 :
        do this ;
    case constant 3 :
        do this ;
    default :
        do this ;
}
```

关键字 switch 后面的整数表达式是任何会产生整数值的 C 表达式。关键字 case 后面跟着一个整数或字符常量。每个 case 中使用的常量必须与其他 case 中使用的常量不同。上述 switch 形式中的“do this”行表示任何有效的 C 语句。

当我们运行包含 switch 语句的程序时会发生什么？首先，计算关键字 switch 后面的整数表达式。然后，它给出的值将逐一与 case 语句后面的常量值进行匹配。当找到匹配项时，程序将执行该 case 后面的语句，以及所有后续的 case 和 default 语句。如果没有任何 case 语句匹配，则执行 default case 后面的语句。几个示例将展示这种控制指令的工作原理。

考虑以下程序：

```
# include <stdio.h>
int main( )
{
    int i = 2 ;
    switch ( i )
    {
        case 1 :
            printf ( "I am in case 1 \n" ) ;
            break ;
        case 2 :
            printf ( "I am in case 2 \n" ) ;
        case 3 :
            printf ( "I am in case 3 \n" ) ;
        default :
            printf ( "I am in default \n" ) ;
    }
}
```

该程序的输出将是：

```
I am in case 2
I am in case 3
I am in default
```

输出绝对不是我们预期的！我们没有预期到上述输出中的第二行和第三行。之所以得到它们，是因为一旦找到匹配的 case，所有后续的 case 和 default 也都会被执行。

如果你希望只执行 case 2，那么你需要使用 break 语句立即退出 switch。以下程序展示了如何做到这一点。请注意，default 后面不需要 break 语句，因为一旦到达 default case，控制权就会自动退出 switch。

```
# include <stdio.h>
int main( )
{
    int i = 2 ;
    switch ( i )
    {
        case 2 :
            printf ( "I am in case 2\n" ) ;
            break ;
        case 3 :
            printf ( "I am in case 3\n" ) ;
            break ;
        case 5 :
            printf ( "I am in case 5\n" ) ;
            break ;
        default :
            printf ( "I am in default\n" ) ;
    }
    return 0 ;
}
```

该程序的输出将是：

I am in case 2

### 技巧与陷阱

现在让我们了解一些关于 switch 用法的技巧以及一些应避免的陷阱。

- (a) 上一节的程序可能会让你觉得 switch 中的 case 必须按升序排列——1、2、3 和 default。事实上，你可以按任意顺序排列 case。

- (b) 即使每个 case 中有多个语句需要执行，也不需要将它们括在一对花括号内（与 if 和 else 不同）。

- (c) switch 中的每个语句必须属于某个 case。

- (d) 如果没有 default case，且没有任何 case 满足，则控制权会直接穿过整个 switch，并继续执行 switch 结束花括号后面的下一条指令（如果有的话）。

- (e) 有时我们可能希望为多个 case 执行一组通用的语句。以下示例展示了如何实现这一点：

```
# include <stdio.h>
int main( )
{
    int i ;
    printf( "Enter any one of the alphabets a, b or c " ) ;
    scanf( "%c", &ch ) ;
    switch( ch )
    {
    case 'A' :
    case 'a' :
        printf( "a as in ashar\n" ) ;
        break ;
    case 'b' :
    case 'B' :
        printf( "b as in brain\n" ) ;
        break ;
    case 'c' :
    case 'C' :
        printf( "c as in cookie\n" ) ;
        break ;
    default :
        printf( "wish you knew what are alphabets\n" );
    }
    return 0 ;
}
```

这里，我们利用了这样一个事实：一旦某个 case 满足，控制权就会直接穿过 switch，直到遇到 break 语句为止。这就是为什么，如果输入字母 a，case 'a' 会被满足，并且由于该 case 中没有要执行的语句，控制权会自动到达下一个 case，即 case 'A'，并执行该 case 中的所有语句。

- (f) switch 是 if 的替代品吗？是的，也不是。是的，因为与 if 相比，它提供了一种更好的编写程序的方式；不是，因为在某些情况下，我们别无选择，只能使用 if。switch 的缺点是，不能在 switch 中拥有如下形式的 case：

```
case i <= 20 :
```

在 case 后面，我们只能拥有一个 int 常量、一个 char 常量或一个求值为 int 常量的表达式。甚至不允许使用 float。





switch 相对于 if 的优势在于它能构建更结构化的程序，且缩进层级可控，尤其是当 switch 的每个 case 中包含多条语句时。

- (g) 我们可以在 switch 中检查任何表达式的值。因此，以下 switch 语句是合法的：

```
switch( i + j * k )
switch( 23 + 45 % 5 * 6 )
switch( j + 45 & 8 + 3 )
```

只要是常量表达式，也可以在 case 中使用表达式。因此，case 3 + 7 是正确的，然而，case a + b 是不正确的。

- (h) 在 switch 中使用 break 语句会将控制权转移到 switch 外部。然而，使用 continue 并不会将控制权转移到 switch 的开头，正如人们可能认为的那样。

- (i) 原则上，switch 可以嵌套在另一个 switch 中，但在实际中很少这样做。这种语句被称为嵌套 switch 语句。

- (j) 在编写菜单驱动程序时，switch 语句非常有用。switch 的这一方面在本章的程序部分有所说明。

## switch 与 if-else 阶梯的比较

有些事情你根本无法用 switch 完成。这些包括：

- (a) 不能使用 switch 来测试浮点表达式。

- (b) case 永远不能包含变量表达式，例如 case a + 3 :。

- (c) 多个 case 不能使用相同的表达式。因此，以下 switch 是非法的：

```
switch( a )
case 3:
case 4:
default:
break;
```

上述 (a)、(b) 和 (c) 可能会让你认为 switch 存在明显的缺点，尤其是 if-else 没有这样的限制。那么为什么还要使用 switch 呢？为了速度——switch 比等效的 if-else 阶梯运行更快。这是因为编译器在编译期间为 switch 生成跳转表。因此，在执行期间，它只需查阅跳转表来决定执行哪个 case，而不是实际检查哪个 case 满足。相比之下，if-else 更慢，因为其中的条件是在执行时求值的。请注意，跳转表的查找比条件求值更快，尤其是当条件复杂时。

## goto 关键字

避免使用 goto 关键字！使用 goto 很少有正当理由。它的使用是程序变得不可靠、难以阅读和难以调试的原因之一。然而，许多程序员仍然觉得 goto 很诱人。

在困难的编程情况下，使用 goto 将控制权转移到你想要的地方似乎很容易。然而，几乎总是有更优雅的方法，使用 if、for、while、do-while 和 switch 来编写相同的程序。这些结构更加合乎逻辑且易于理解。

goto 关键字的大问题是，当我们使用它时，永远无法确定自己是如何到达代码中的某个点的。它模糊了控制流。因此，尽可能避免使用它。你总是可以在不使用它的情况下完成工作。相信我，凭借良好的编程技能，goto 总是可以避免的。这是本书中第一次也是最后一次使用 goto。然而，为了本书的完整性，以下程序展示了如何使用 goto：

```
# include <stdio.h>

int main( )
{
    int goals ;
    printf( "Enter the number of goals scored against India" ) ;
    scanf( "%d", &goals ) ;
    if ( goals <= 5 )
        goto sos ;
printf ("About time soccer players learnt C\n" );
printf ("and said goodbye! adieu! to soccer\n" ) ;
exit ( 0 ) ; /* terminates program execution */
sos :
printf ("To err is human!\n" );
return 0 ;
```

以下是该程序的两个示例运行...

输入对印度队进球数 3
人非圣贤，孰能无过！
输入对印度队进球数？
是时候让足球运动员学习 C 语言了
并说再见！再会！别了足球！

以下关于程序的几点说明将使事情更加清晰。

- 如果条件满足，goto 语句将控制权转移到标签 sos，导致 sos 后面的 printf() 被执行。

- 标签可以单独占一行，也可以与其后的语句在同一行，例如，
    sos : printf ("To err is human!\n") ;

- 任意数量的 goto 都可以将控制权转移到同一个标签。

- exit() 是一个标准库函数，用于终止程序的执行。有必要使用此函数，因为我们不希望在 else 块执行后执行语句
    printf ("To err is human!\n" ) ;
    为了使 exit() 工作，我们需要 #include 文件 'stdlib.h'。

- 使用 goto 唯一有利的编程情况是，当我们想要将控制权从包含在多个其他循环中的循环中取出时。以下程序说明了这一点：

```
# include <stdio.h>
int main( )
{
    int i, j, k ;
    for ( i = 1 ; i <= 3 ; i++ )
    {
        for ( j = 1 ; j <= 3 ; j++ )
        {
            if ( i == 3 && j == 3 && k == 3 )
                goto out ;
            else
                printf ( "%d %d %d\n", i, j, k ) ;
        }
    }
    out :
        printf ( "Out of the loops at last!\n" ) ;
    return 0 ;
}
```

仔细阅读程序并找出它的工作原理。另外，编写一个不使用 goto 来实现相同逻辑的程序。

![](img/b89c7894022dcee44acd869c71d258b6_134_0.png)

## 问题 7.1

编写一个具有以下选项的菜单驱动程序：

- 1. 数的阶乘
- 2. 是否为质数
- 3. 奇数或偶数
- 4. 退出

选择菜单项后应执行相应操作，操作完成后菜单应重新出现。除非用户选择“退出”选项，否则程序应继续运行。

## 程序

```
/* Menu driven program */
# include <stdio.h>
# include <stdlib.h>
int main()
{
    int choice, num, i, fact ;
    while ( 1 )
    {
        printf ( "\n1. Factorial\n" ) ;
        printf ( "2. Prime\n" ) ;
        printf ( "3. Odd / Even\n" ) ;
        printf ( "4. Exit\n" ) ;
        printf ( "Your choice? " ) ;
        scanf ( "%d", &choice ) ;
        switch ( choice )
        {
            case 1 :
                printf ( "\nEnter number: " ) ;
                scanf ( "%d", &num ) ;
                fact = 1 ;
                for ( i = 1 ; i <= num ; i++ )
                    fact = fact * i ;
                printf ( "Factorial value = %d\n", fact ) ;
                break ;
            case 2 :
                printf ( "\nEnter number: " ) ;
                scanf ( "%d", &num ) ;
                for ( i = 2 ; i < num ; i++ )
                {
                    if ( num % i == 0 )
                    {
                        printf ( "Not a prime number\n" ) ;
                        break ;
                    }
                }
                if ( i == num )
                    printf ( "Prime number\n" ) ;
                break ;
            case 3 :
                printf ( "\nEnter number: " );
                scanf ( " %d", &num ) ;
                if ( num % 2 == 0 )
                    printf ( "Even number\n" ) ;
                else
                    printf ( "Odd number\n" ) ;
                    break ;
            case 4 :
                exit ( 0 ) ; /* Terminates program execution */
            default :
                printf ( "Wrong choice!\n" ) ;
        }
    }
    return 0 ;
}
```

## 输出

1. 阶乘
2. 质数
3. 奇数 / 偶数
4. 退出
你的选择？
1
输入数字：5
阶乘值 = 120

1. 阶乘
2. 质数
3. 奇数 / 偶数
4. 退出
你的选择？ 2
输入数字：13
质数

1. 阶乘
2. 质数
3. 奇数 / 偶数
4. 退出
你的选择？ 3
输入数字：13
奇数
1. 阶乘
2. 质数
3. 奇数 / 偶数
4. 退出
你的选择？ 4

## [A] 以下程序的输出将是什么：

```
# include <stdio.h>
int main()
{
    char suit = 3 ;
    switch ( suit )
    {
        case 1 :
            printf( "Diamond\n" ) ;
        case 2 :
            printf( "Spade\n" ) ;
        default :
            printf( "Heart\n" ) ;
    }
    printf( "I thought one wears a suit\n" ) ;
    return 0 ;
}
```

```
# include <stdio.h>
int main()
{
    int c = 3 ;
    switch ( c )
    {
        case '3' :
            printf( "You never win the silver prize\n" ) ;
            break ;
```



case 3 :
    printf ( "You always lose the gold prize\n" ) ;
    break ;
default :
    printf ( "Of course provided you win a prize\n" ) ;
}
return 0 ;
}

(c) # include <stdio.h>
int main()
{
    int i = 3 ;
    switch ( i )
    {
    case 0 :
        printf ( "Customers are dicey\n" ) ;
    case 1 + 0 :
        printf ( "Markets are pricey\n" ) ;
    case 4 / 2 :
        printf ( "Investors are moody\n" ) ;
    case 8 % 5 :
        printf ( "At least employees are good\n" ) ;
    }
    return 0 ;
}

(d) # include <stdio.h>
int main()
{
    int k ;
    float j = 2.0 ;
    switch ( k = j + 1 )
    {
    case 3 :
        printf ( "Trapped\n" ) ;
        break ;
default :
        printf ( "Caught!\n" ) ;
    }
    return 0 ;
}

```c
# include <stdio.h>
int main( )
{
    int ch = 'a' + 'b' ;
    switch ( ch )
    {
        case 'a' :
        case 'b' :
            printf ( "You entered b\n" ) ;
        case 'A' :
            printf ( "a as in ashar\n" ) ;
        case 'b' + 'a' :
            printf ( "You entered a and b\n" ) ;
    }
    return 0 ;
}
```

## [B] 指出以下程序中的错误（如有）：

```c
# include <stdio.h>
int main( )
{
    int suite = 1 ;
    switch ( suite ) ;
    {
        case 0 ;
            printf ( "Club\n" ) ;
        case 1 ;
            printf ( "Diamond\n" ) ;
    }
    return 0 ;
}
```

```c
# include <stdio.h>
int main( )
{
    int temp ;
    scanf ( "%d", &temp ) ;
    switch ( temp )
    {
        case ( temp <= 20 ) :
            printf ( "Oooooohhhh! Damn cool!\n" ) ;
        case ( temp > 20 && temp <= 30 ) :
            printf ( "Rain rain here again\n" ) ;
        case ( temp > 30 & temp <= 40 ) :
            printf ( "Wish I am on Everest\n" ) ;
        default :
            printf ( "Good old Nagpur weather\n" ) ;
    }
    return 0 ;
}
```

(c) # include <stdio.h>
int main()
{
    float a = 3.5 ;
    switch ( a )
    {
    case 0.5 :
        printf ( "The art of C\n" ) ; break ;
    case 1.5 :
        printf ( "The spirit of C\n" ) ; break ;
    case 2.5 :
        printf ( "See through C\n" ) ; break ;
    case 3.5 :
        printf ( "Simply C\n" ) ;
    }
    return 0 ;
}

(d) # include <stdio.h>
int main()
{
    int a = 3, b = 4, c ;
    c = b - a ;
    switch ( c )
    {
    case 1 | 2 :
        printf ( "God give me a chance to change things\n" ) ;
        break ;

    case a | | b :
        printf ( "God give me a chance to run my show\n" ) ;
        break ;
    }
    return 0 ;
}

## [C] 编写一个程序，使用 switch 计算学生的宽恕分数。用户应输入学生获得的班级以及他不及格的科目数量。使用以下逻辑：-

- 如果学生获得一等班，且不及格科目数量大于 3，则不获得任何宽恕分数。否则每科宽恕 5 分。
- 如果学生获得二等班，且不及格科目数量大于 2，则不获得任何宽恕分数。否则每科宽恕 4 分。
- 如果学生获得三等班，且不及格科目数量大于 1，则不获得任何宽恕分数。否则宽恕 5 分。
- 还可以使用 switch - case - default 进行另一种形式的决策处理
- 当需要判断变量或表达式是否等于几个可能值之一时，应使用此方法
- switch 不应用于检查范围或是非问题
- 一般形式：
```
switch ( expression ) → use constant or variable expression
{
case constant expression : → use only constant expression
...
case constant expression :
...
default :
...
}
```
- 如果某个 case 不匹配，控制权会跳转到下一个 case
- 如果某个 case 匹配，则从该处开始执行直到 switch 的 } 之前的所有语句
- 通常在每个 case 的语句末尾使用 break
- break 会将控制权移出 switch
- continue 不会将控制权移回 switch 开头
- case 编写的顺序无关紧要
- 默认 case 是可选的
- switch 中的 case 必须始终唯一
- switch 可用于 int、long int、char
- switch 不可用于 float、double
- switch 的执行速度比一系列 if 语句更快
- switch 常用于菜单驱动程序，用于检查用户选择了菜单中的哪个选项
- goto 关键字可以将控制权从函数内的任意位置转移到任何其他位置
- goto 应仅在希望跳出嵌套循环系统中最内层循环的情况下使用
- 尽可能避免使用 goto，因为当使用多个 goto 时，很难跟踪控制流
- exit() - 函数 - 终止程序执行
- 要使 exit() 工作，需 # include <stdlib.h>

# 8 函数

![](img/b89c7894022dcee44acd869c71d258b6_143_0.png)

> > 思考现代，思考函数...

如果你愿意，可以将程序中的所有语句都写在 main() 内。但这是一种愚蠢的编程方式。使用函数可以更聪明地进行编程。怎么做？本章将揭晓答案...

## 目录

- 什么是函数
  - 为什么使用函数
- 函数之间传递值
- 传递参数的顺序
- 使用库函数
- 一个棘手的问题
- 函数的返回类型
- 程序
- 练习
- KanNotes

计算机程序（最简单的程序除外）无法独自处理所有任务。相反，它会请求其他类似程序的实体——在 C 中称为“函数”——来完成其任务。在本章中，我们将学习这些函数。我们将从最简单的函数开始，逐步深入那些展示 C 函数强大功能的函数，探讨这些函数的各种特性。

## 什么是函数？

函数是一个自包含的语句块，用于执行某种连贯的任务。现在让我们来看一个简单的程序，它向我们介绍了 C 函数的概念

```
#include <stdio.h>
void message(); /* function prototype declaration */
int main()
{
    message(); /* function call */
    printf( "Cry, and you stop the monotony\n" );
    return 0;
}
void message() /* function definition */
{
    printf( "Smile, and the world smiles with you...\n" );
}
```

以下是输出...

微笑，世界与你同笑...
哭泣，你终止了单调！

在这里，我们定义了两个函数——main() 和 message()。事实上，我们在程序中三次使用了 message 这个词。让我们来理解每个用法的含义。

第一个是函数原型声明，写作如下：

```
void message();
```

这个原型声明表示 message() 是一个函数，执行完毕后不返回任何值。这个“不返回任何值”通过关键字 void 来表示。有必要声明程序中打算定义的每个函数的原型。

## message 的第二种用法是...

```
void message()
{
    printf("Smile, and the world smiles with you...\n");
}
```

这是函数定义。在这个定义中，目前只有 printf()，但我们也可以在其中使用 if、for、while、switch 等。

## message 的第三种用法是...

```
message();
```

在这里，main() 正在调用 message() 函数。当我们调用 message() 函数时，控制权会传递给 message() 函数。main() 的活动被暂时挂起；它进入休眠，而 message() 函数醒来并开始工作。当 message() 函数没有更多语句可执行时，控制权返回给 main()，main() 重新活跃起来，并从中断的地方继续执行其代码。因此，main() 成为“调用”函数，而 message() 成为“被调用”函数。

如果你已经掌握了“调用”函数的概念，那么你就准备好调用多个函数了。请看下面的示例：

```
#include <stdio.h>
void italy() ;
void brazil() ;
void argentina() ;
int main()
{
    printf ( "I am in main\n" ) ;
    italy() ;
    brazil() ;
    argentina() ;
    return 0 ;
}
void italy()
{
    printf ( "I am in italy\n" ) ;
}
void brazil()



```c
printf("I am in function");
}
void argument()
{
printf("I am in argument");
}
```

执行上述程序的输出如下：

```
I am in main
I am in by
I am in byby
I am in argument
```

从该程序可以得出以下结论：

- C程序是一个或多个函数的集合。
- 如果C程序只包含一个函数，则必须是main()。
- 如果C程序包含多个函数，则其中必须且只能有一个函数是main()。
- C程序中可能存在的函数数量没有限制。
- 程序中每个函数都按main()中函数调用指定的顺序被调用。
- 每个函数执行完毕后，控制权返回到main()。当main()没有更多语句和函数调用时，程序结束。

以下是关于函数的几条额外提示。

- (a) 程序执行总是从main()开始。除此之外，所有C函数都享有完全平等的地位。没有优先级，没有优先顺序，没有人是谁的老板。
- (b) 程序执行总是从main()开始。每个函数都直接或间接地从main()被调用。换句话说，main()函数驱动其他函数。
- (c) 任何函数都可以从任何其他函数调用。甚至main()也可以从其他函数调用。
- (d) 一个函数可以被调用任意次数。
- (e) 程序中函数定义的顺序与被调用的顺序不一定相同。但是，建议按调用顺序定义函数。这使得程序更易于理解。
- (f) 函数不能在另一个函数内定义。因此，下面的程序是错误的，因为`argentina()`是在另一个函数`main()`内部定义的：

```c
void main()
{
    printf ( "\nI am in main\n" );
    argentina();
    printf ( "\nI am in argentina()" );
}
```

- (g) 基本上有两种类型的函数：
  库函数 例如 `printf()`、`scanf()` 等。
  用户定义函数 例如 `argentina()`、`brazil()` 等。
  库函数是一组常用函数的集合，存储在磁盘上的库文件中。这个函数库随Turbo C、Visual Studio、GCC等开发环境现成提供。调用这两种函数的过程完全相同。

## 为什么使用函数？

为什么要编写独立的函数？为什么不把整个逻辑都挤进一个函数`main()`里？好吧，原因有以下两点。

- (a) 编写函数可以避免反复重写相同的代码。假设你的程序中有计算三角形面积的语句。如果程序后面需要计算另一个三角形的面积，再次编写相同的指令是不恰当的。相反，你更愿意跳转到计算面积的函数，然后跳回原来离开的地方。
- (b) 如果程序的操作可以分成独立的活动，并且每个活动放在不同的函数中，那么每个函数都可以或多或少独立地编写和检查。将代码分解为模块化函数也使程序更容易设计和理解。

所以不要试图把整个逻辑都塞进一个函数。相反，将程序分解为小单元，为每个独立的细分部分编写函数。不要犹豫编写只被调用一次的函数。重要的是，这些函数执行某些逻辑上独立的任务。

## 在函数之间传递值

迄今为止我们使用的函数不够灵活。我们调用它们，它们就执行其设计的功能。现在我们想要在“调用”函数和“被调用”函数之间进行通信。

与函数通信所使用的机制是“参数”。你在printf()和scanf()函数中不知不觉地使用了参数；这些函数括号内使用的格式字符串和变量列表就是参数。参数有时也被称为“形参”。

考虑下面的程序。在这个程序中，在main()里我们通过键盘接收a、b和c的值，然后输出它们的和。但是，sum是在函数calsum()中计算的。所以必须将a、b和c的值传递给calsum()。同样，一旦计算出sum，就必须将其返回到main()。简而言之，这就是通信。

```c
/* Sending and receiving values between functions */
#include <stdio.h>
int calsum ( int x, int y, int z );
int main( )
{
    int a, b, c, sum ;
    printf ( "Enter any three numbers " ) ;
    scanf ( "%d %d %d", &a, &b, &c ) ;
    sum = calsum ( a, b, c ) ;
    printf ( "Sum = %d\n", sum );
    return 0 ;
}
int calsum ( int x, int y, int z )
```

以下是程序的输出...

Enter any three numbers 10 20 30
Sum = 60

关于这个程序有几点需要注意：

- (a) 在调用时，通过在括号中提及a、b和c，将它们的值从main()传递到calsum()。

```c
sum = calsum( a, b, c );
```

在calsum()中，这些值被收集到三个变量x、y和z中：

```c
int calsum ( int x, int y, int z )
```

传递a、b、c的值是必要的，因为变量仅对定义它们的函数中的语句可用。

- (b) 变量a、b和c称为“实际参数”，而变量x、y和z称为“形式参数”。实际参数和形式参数的类型、顺序和数量必须始终相同。

我们本可以使用相同的变量名a、b和c，而不是x、y和z。但是编译器仍然会将它们视为不同的变量，因为它们位于不同的函数中。

- (c) 注意calsum()的函数原型声明。我们使用int而不是通常的void。这表明calsum()将返回int类型的值。在原型声明中使用变量名不是强制性的。因此，我们可以将原型写成：

```c
int calsum ( int, int, int );
```

在calsum的定义中，void也被替换为了int。

- (d) 在之前的程序中，一旦遇到被调用函数的右花括号（}），控制权就返回到调用函数。不需要单独的return语句来发回控制权。

如果被调用函数不需要向调用函数返回任何有意义的值，这种方法是可以的。但是，在我们的程序中，我们想要返回sum。因此，有必要使用return语句。它有两个用途：

- 1. 它将控制权转移回调用函数。
- 2. 它将return后括号中的值（在我们的程序中是d）返回到调用函数。

- (e) 函数中可以存在的return语句数量没有限制。此外，return语句不一定总是出现在被调用函数的末尾。下面的函数说明了这些事实：

```c
int fun ( int c )
{
    if ( c >= 10 )
        return ( c + 6 );
    else
        return ( c * c + c );
}
```

在这个函数中，根据c的值，将执行不同的return语句。

- (f) 当控制权从calsum()返回时，返回值通过下面的语句被收集到变量sum中：

```c
sum = calsum( a, b, c );
```

- (g) 以下所有都是有效的return语句。

```c
return ( 45 );   /* or return 45 ; */
return ( 28 );   /* or return 24 ; */
return;
```

在最后一条语句中，仅将控制权返回到调用函数。请注意，return后面的括号是可选的。

- (h) 一个函数一次只能返回一个值。因此，以下语句是无效的：

```c
return { a, b } ;
return ( x, 12 ) ;
```

有一种方法可以绕过这一限制，将在第9章中讨论。

- (i) 如果在被调用函数中更改了形式参数的值，相应的更改不会发生在调用函数中。例如，

```c
#include <stdio.h>
void fun( int );
int main( )
{
    int a = 30;
    fun( a ) ;
    printf( "%d\n", a ) ;
    return 0 ;
}
void fun ( int b )
{
    b = 30 ;
}
```

上述程序的输出将是：

```
60
30
```

因此，尽管在fun()中更改了b的值，main()中a的值保持不变。这意味着，当值传递给被调用函数时，实际参数中的值的副本会被复制到形式参数中。

## 传递参数的顺序

考虑下面的函数调用：

```c
fun( a, b, c, d ) ;
```



在此次调用中，参数是从左到右传递还是从右到左传递并不重要。然而，在某些函数调用中，参数传递的顺序成为一个重要的考虑因素。例如：

```c
int a = 1;
printf( "%d %d %d\n", a, ++a, a++ );
```

看起来这个 printf() 应该输出 1 2 2。

然而事实并非如此。令人惊讶的是，它输出 3 3 1。这是因为，在函数调用期间，参数是从右到左传递的。也就是说，首先通过表达式 a++ 传递 1，然后 a 递增到 2。接着传递 ++a 的结果。也就是说，a 递增到 3 然后被传递。最后，a 的最新值，即 3，被传递。因此，按从右到左的顺序，传递了 1、3、3。一旦 printf() 收集它们，它就会按照我们要求打印它们的顺序（而不是它们被传递的顺序）来打印它们。因此打印出 3 3 1。

需要注意的是，向函数传递参数的顺序并未由语言指定，因此取决于编译器。因此，任何忽略这一点编写的代码都必然会表现出不可预测的行为。例如，上述 printf() 示例在不同编译器下可能会给出不同的输出。

## 使用库函数

请考虑以下程序：

```c
#include <stdio.h>
#include <math.h>
int main()
{
float a = 0.5 ;
float w, x, y, z ;
w = sin ( a ) ;
x = cos ( a ) ;
y = tan ( a ) ;
z = pow ( a , 2 ) ;
printf( "%f %f %f %f\n", w, x, y, z ) ;
return 0 ;
}
```

在这里，我们调用了四个标准库函数——sin()、cos()、tan() 和 pow()。众所周知，在调用任何函数之前，我们必须声明其原型。这有助于编译器检查传递和返回的值是否符合原型声明。但由于我们没有定义库函数（只是调用了它们），我们不知道库函数的原型声明。因此，当提供函数库时，也会提供一组 ‘.h’ 文件。这些头文件包含库函数的原型声明。

库函数被分为不同的组，每组提供一个头文件。例如，所有输入/输出函数的原型都在文件 ‘stdio.h’ 中提供，所有数学函数（如 sin()、cos()、tan() 和 pow()）的原型都在文件 ‘math.h’ 中提供，等等。如果你打开头文件 ‘math.h’，原型将如下所示。

```c
double sin( double );
double cos( double );
double tan( double );
double pow( double, double );
```

这里 double 表示实数。我们将在第 11 章了解更多关于 double 的内容。

每当我们想要调用任何库函数时，都必须包含包含其原型声明的头文件。

## 一个棘手的问题

现在请考虑以下程序：

```c
#include <stdio.h>
int main( )
{
    int i = 10, j = 20 ;
    printf( "%d %d %d\n", i, j ) ;
    printf( "%d\n", i, j ) ;
    return 0 ;
}
```

该程序可以成功编译，尽管 printf() 中使用的格式说明符与变量列表不匹配。这是因为，printf() 接受可变数量的参数（有时是 2 个参数，有时是 3 个参数，等等），即使存在上述不匹配，该调用仍然与 'stdio.h' 中存在的 printf() 原型匹配。在运行时，当执行第一个 printf() 时，由于没有变量与最后一个说明符 %d 匹配，会打印一个垃圾整数。同样，在第二个 printf() 中，由于未提及 j 的格式说明符，其值不会被打印。

## 函数的返回类型

假设我们想要使用函数来获取浮点数的平方。一个简单的程序如下所示：

```c
#include <stdio.h>
float square ( float )
int main()
{
float a, b;
printf ( "Enter any number " );
scanf ( "%f", &a );
b = square ( a );
printf ( "Square of %f is %f\n", a, b );
return 0;
}
float square ( float x )
{
float y ;
y = x * x ;
return ( y ) ;
}
```

以下是该程序的三个示例运行...

```
Enter any number 3
Square of 3 is 9.000000
Enter any number 1.5
Square of 1.5 is 2.250000
Enter any number 2.5
Square of 2.5 is 6.250000
```

由于我们从该函数返回一个 float 值，我们在原型声明和函数定义中都将 square() 函数的返回类型指示为 float。如果我们从原型和定义中删除了 float，编译器将假设 square() 应该返回一个整数值。这是因为，任何函数的默认返回类型都是 int。

![](img/b89c7894022dcee44acd869c71d258b6_156_0.png)

## 问题 8.1

编写一个函数，计算通过键盘输入的任何整数的阶乘值。

### 程序

```c
/* Calculate factorial value of an integer using a function */
#include <stdio.h>
int fact ( int ) ;
int main( )
{
    int num ;
    int factorial ;
    printf ( "\nEnter a number: " ) ;
    scanf ( "%d", &num ) ;
    factorial = fact ( num ) ;
    printf ( "Factorial of %d = %d\n", num, factorial ) ;
    return 0 ;
}
int fact ( int num )
{
    int i ;
    int factorial = 1 ;
    for ( i = num ; i >= 1 ; i-- )
        factorial = factorial * i ;
    return ( factorial ) ;
}
```

### 输出

```
Enter a number: 6
Factorial of 6 = 720.
```

## 问题 8.2

编写一个函数 power(a, b)，用于计算 a 的 b 次幂的值。

### 程序

```c
/* Program to calculate power of a value */
#include <stdio.h>
float power ( float, int ) ;
int main( )
{
    float x, pow ;
    int y ;
    printf ( "\n\nEnter two numbers: " ) ;
    scanf ( "%f%d", &x, &y ) ;
    pow = power ( x, y ) ;
    printf ( "\n%f to the power %d = %f\n", x, y, pow ) ;
    return 0 ;
}
float power ( float x, int y )
{
    int i ;
    float p = 1 ;
    for ( i = 1 ; i <= y ; i++ )
        p = p * x ;
    return ( p ) ;
}
```

### 输出

```
Enter two numbers: 1.5 3
1.500000 to the power 3 = 3.375000
```

## 问题 8.3

编写一个通用函数，将给定的年份转换为其罗马数字等价形式。使用以下十进制数字的罗马数字等价形式：1 –I，5 –V，10 –X，50 –L，100 –C，500 –D，1000 –M。

### 示例：

1988 的罗马数字等价形式是 mdcccclxxxviii。
1525 的罗马数字等价形式是 mdxxv。

### 程序

```c
/* Convert given year into its roman equivalent */
#include <stdio.h>
int romanise ( int, int, char ) ;
int main( )
{
    int yr ;
    printf ( "\nEnter year: " ) ;
    scanf ( "%d", &yr ) ;
    yr = romanise ( yr, 1000, 'm' ) ;
    yr = romanise ( yr, 500, 'd' ) ;
    yr = romanise ( yr, 100, 'c' ) ;
    yr = romanise ( yr, 50, 'l' ) ;
    yr = romanise ( yr, 10, 'x' ) ;
    yr = romanise ( yr, 5, 'v' ) ;
    yr = romanise ( yr, 1, 'i' ) ;
    return 0 ;
}
int romanise ( int y, int k, char ch )
{
    int i, j ;
    j = y / k ;
    for ( i = 1 ; i <= j ; i++ )
        printf ( "%c", ch ) ;
    return ( y - k * j ) ;
}
```

### 输出

```
Enter year: 1988
mdccclxxxviii
```

![](img/b89c7894022dcee44acd869c71d258b6_158_0.png)

## [A] 指出以下程序中的错误（如果有）：

(a)
```c
#include <stdio.h>
int addmult ( int, int )
int main( )
{
int i = 3, j = 4, k, l ;
k = addmult ( i, j ) ;
l = addmult ( i, j ) ;
printf ( "%d %d\n", k, l ) ;
return 0 ;
}
int addmult ( int ii, int jj )
{
int kk, ll ;
kk = ii + jj ;
ll = ii * jj ;
return ( kk, ll ) ;
}
```

(b)
```c
#include <stdio.h>
int main()
{
int a ;
a = message() ;
return 0 ;
}
void message()
{
printf ( "Viruses are written in C\n" ) ;
return ;
}
```

(c)
```c
#include <stdio.h>
int main()
{
float a = 15.5 ;
char ch = 'C' ;
printf ( a, ch ) ;
return 0 ;
}
printf ( a, ch )
{
printf ( "%f %c\n", a, ch ) ;
}
```

(d)
```c
#include <stdio.h>
int main()
{
    let_us_c()
    {
        printf ( "C is a simple minded language !\n" ) ;
        printf ( "Others are of course no match !\n" ) ;
    }
    return 0 ;
}
```

## [B] 判断以下陈述是否正确：

- (a) C 函数中常用的变量对程序中的所有函数都可用。
- (b) 要将控制权返回给调用函数，必须使用关键字 return。
- (c) 相同的变量名可以在不同的函数中使用而不会发生冲突。
- (d) 每个被调用的函数都必须包含一个 return 语句。
- (e) 一个函数可以包含多个 return 语句。
- (f) 函数中的每个 return 语句可以返回不同的值。
- (g) 即使你不向函数传递任何参数且函数不返回任何值，该函数仍然可能很有用。
- (h) 相同的名称可以用于不同的函数而不会发生冲突。
- (i) 一个函数可以从任何其他函数中被调用多次。

## [C] 回答以下问题：

- (a) 通过键盘输入任意年份。编写一个函数来确定该年份是否为闰年。
- (b) 通过键盘输入一个正整数。编写一个函数来获取该数字的质因数。
- 例如，24 的质因数是 2、2、2 和 3，而 35 的质因数是 5 和 7。




- 函数是一组用于实现某个目标的指令
- 为什么创建函数：
  - 1) 更好地管理复杂性 - 易于设计，易于调试
  - 2) 提供重用机制 - 避免反复编写相同代码
- 函数类型：
  - 1) 库函数 – printf(), scanf(), pow()
  - 2) 用户自定义函数 – main()

构建两者的规则相同

- 创建函数时应完成三件事：
  - 1) 函数定义
  - 2) 函数调用
  - 3) 函数原型声明
- 一般形式：

```
return-type function-name ( type arg1, type arg2, type arg3 )
{
    statement1 ; statement2 ;
    return (variable/constant/expression) ; => can return only 1 value
}
```

- C程序是一个或多个函数的集合
- 如果C程序包含1个函数，其名称为main()
- 如果包含>1个函数，则其中必须有一个是main()
- 任何C程序的执行始终从main()开始
- 程序中的函数名必须唯一
- 任何函数可以调用任何其他函数
- 函数可以按任何顺序定义

- 函数调用越多，执行越慢
- 如果向函数传递值，函数在定义时必须接收它
- 传递给函数的参数称为实际参数
- 函数接收的参数称为形式参数
- 实际参数和形式参数必须在数量、顺序和类型上匹配
- 实际参数可以是常量 / 变量 / 表达式
- 形式参数必须是变量
- 嵌套调用是合法的。Ex : a = sin ( cos ( b ) );
- 表达式中的调用是合法的。Ex. : a = sin ( b ) + cos ( c );
- 错误“Unresolved external”通常意味着函数名拼写有误
- return ( s ) ; - 返回控制权和值
- return ; - 仅返回控制权
- 如果函数返回值，我们可以选择忽略它
- 为确保函数不返回值，请在函数定义及其原型声明中使用void作为返回类型
- 函数默认返回整数值。如果我们不特别返回整数值，则会返回一个垃圾整数值
- 函数可以返回非整数值。值的类型必须在函数定义及其原型声明中适当说明，如下所示：

```
float area ( float r ); /* function prototype declaration */
```

```
float area ( float r ) /* function definition */
```

```
{ .. }
```

# 9 指针

![](img/b89c7894022dcee44acd869c71d258b6_163_0.png)

> "了解指针，所向披靡..."

当你踏上旅程并到达一个重要里程碑时，你会去寺庙感谢上帝。指针是你学习C编程旅程中的这样一个里程碑。一旦你了解它，它将为你打开全新的视野。本章将向你展示如何...

### 内容

- 按值调用和按引用调用
- 指针简介
- 回到函数调用
- 结论
- 程序
- 练习
- KanNotes

C语言中哪个特性是初学者最难理解的？答案很简单：指针。其他语言也有指针，但很少有语言像C语言这样频繁使用它们。本章专门介绍指针及其在函数调用中的用法。让我们从函数调用开始。

### 按值调用和按引用调用

到目前为止，我们已经很熟悉如何调用函数。但是，如果你仔细观察，每当我们调用函数并传递某些内容时，我们总是将变量或表达式的“值”传递给被调用的函数。这种函数调用称为“按值调用”。按值调用的示例如下所示：

```
sum = calsum ( a, b, c );
f = factr ( a );
```

与其传递变量的值，不如将变量的位置号（也称为地址）传递给函数。这种调用称为“按引用调用”。要理解“按引用调用”及其实用性，我们必须首先掌握一种称为“指针”的概念知识。

### 指针简介

初学者在指针方面遇到的困难，与指针术语有关，而非实际概念。因此，在我们讨论指针时，将尝试用我们已经了解的编程概念来理解指针。

考虑声明，

```
int i = 3 ;
```

此声明告诉C编译器：

- (a) 在内存中保留空间以存储整数值。
- (b) 将名称i与此内存位置关联。
- (c) 在此位置存储值3。

我们可以用图9.1所示的内存映射来表示i在内存中的位置。我们可以看到，计算机已选择内存位置65524作为存储值3的位置。位置号65524不是一个可以依赖的数字，因为另一次计算机可能会为存储值3选择不同的位置。重要的是，i在内存中的地址是一个数字。

![](img/b89c7894022dcee44acd869c71d258b6_166_0.png)

图9.1

我们可以通过以下程序打印此地址号：

```
#include <stdio.h>
int main( )
{
    int i = 4 ;
    printf ( "\nAddress of i = %u", &i ) ;
    printf ( "\nValue of i = %d", i ) ;
    printf ( "\nValue of i = %d", *( &i ) ) ;
    return 0 ;
}
```

上述程序的输出将是：

```
Address of i = 65524
Value of i = 3
Value of i = 3
```

第一个printf()中使用的'&'是'地址运算符'。表达式&i返回变量i的地址，在此例中恰好是65524。由于65524表示一个地址，因此与符号关联的问题不存在。因此，它使用%u打印出来，%u是打印无符号整数的格式说明符。我们一直在scanf()语句中使用'&'运算符。

C语言中可用的另一个指针运算符是'*'，称为'值于地址'运算符。它在第三个printf()中使用。它给出存储在地址65524处的值，即3。'值于地址'运算符也称为'间接'运算符。

请注意，打印'*(&i)'的值与打印i的值相同。

表达式&i给出变量i的地址。可以通过以下方式将此地址收集在一个变量中，

```
j = &i;
```

图9.2显示了i和j的内存映射。

![](img/b89c7894022dcee44acd869c71d258b6_167_0.png)

图9.2

如你所见，i的值是3，j的值是i的地址。由于j是包含i地址的变量，因此它声明为，

```
int *j;
```

此声明告诉编译器，j将用于存储整数值的地址。换句话说，j指向一个整数。我们如何证明在此声明中使用*？为此，让我们根据*的含义来理解。它代表'值于地址'。因此，int *j的意思是，j中存储的地址处的值是一个int。以下是一个演示这些关系的程序。

```
#include <stdio.h>
main()
{
int i = 3 ;
int *j ;
j = &i ;
printf ( "Address of i = %u\n", &i ) ;
printf ( "Address of i = %u\n", j ) ;
printf ( "Address of j = %u\n", &j ) ;
printf ( "Value of j = %u\n", j ) ;
printf ( "Value of i = %d\n", i ) ;
printf ( "Value of i = %d\n", *( &i ) ) ;
printf ( "Value of i = %d\n", *j ) ;
return 0 ;
}
```

上述程序的输出将是：

```
Address of i = 65524
Address of j = 65524
Address of k = 65522
Value of i = 65524
Value of j = 3
Value of k = 3
Value of i = 3
```

请仔细研究上述程序，参考图9.2中显示的i和j的内存位置。此程序总结了我们迄今讨论的所有内容。如果你不理解程序的输出，或&i、&j、*i和*j（&i和&i）的含义，请重读最后几页。从这里开始，我们关于指针的所有内容都将取决于你对这些表达式的彻底理解。

请看以下声明：

```
int *alpha ;
float *ch ;
char *s ;
```

这里，alpha、ch和s被声明为指针变量，即保存地址的变量。请记住，地址（位置号）始终是整数，因此指针始终包含整数。

声明float *s并不意味着s将包含浮点值。它的意思是，s将包含浮点值的地址。同样，char *ch意味着ch将包含char值的地址。

指针的概念在以下程序中得到了进一步扩展。

```
#include <stdio.h>
int main( )
{
    int i = 3, *j, **k ;
    j = &i ;
    k = &j ;
}
```




printf ( "Address of i = %u\n", &i ) ;
printf ( "Address of i = %u\n", j ) ;
printf ( "Address of i = %u\n", *k ) ;
printf ( "Address of j = %u\n", &j ) ;
printf ( "Address of j = %u\n", k ) ;
printf ( "Address of k = %u\n", &k ) ;
printf ( "Value of j = %u\n", j ) ;
printf ( "Value of k = %u\n", k ) ;
printf ( "Value of i = %d\n", i ) ;
printf ( "Value of i = %d\n", * ( &i ) ) ;
printf ( "Value of i = %d\n", *j ) ;
printf ( "Value of i = %d\n", **k ) ;
return 0 ;
}

上述程序的输出将是：

Address of i = 65524
Address of i = 65524
Address of i = 65524
Address of j = 65522
Address of j = 65522
Address of k = 65520
Value of j = 65524
Value of k = 65522
Value of i = 3
Value of i = 3
Value of i = 3
Value of i = 3

图 9.3 将帮助您追踪程序如何打印上述输出。

![](img/b89c7894022dcee44acd869c71d258b6_169_0.png)

图 9.3

请记住，运行此程序时，打印出的地址可能与图 9.3 中显示的不同。但是，对于任何地址，i、j 和 k 之间的关系都保持不变。

观察变量 j 和 k 的声明方式，

```
int i, *j, **k;
```

这里，i 是一个普通的 int，j 是一个指向 int 的指针（通常称为整型指针），而 k 是一个指向整型指针的指针。

我们可以通过创建一个指向指向整型指针的指针的指针，将上述程序进一步扩展。同样，可以存在一个指向指向指向指针的指针的指针。扩展此定义没有限制，可能一直到我们能够理解它的那一点。而理解的那一点通常是一个指向指针的指针。超出这一点，很少需要扩展指针的定义。但以防万一...

## 返回函数调用

在初步接触指针之后，让我们现在回到我们最初要学习的内容——两种函数调用类型——按值调用和按引用调用。

在“按值调用”中，调用中每个实际参数的“值”会被复制到被调用函数的相应形式参数中。使用此方法，对被调用函数中的形式参数所做的更改不会影响调用函数中实际参数的值。以下程序说明了“按值调用”：

```
#include <stdio.h>
void swapv ( int x, int y );
int main( )
{
    int a = 10, b = 20 ;
    swapv ( a, b ) ;
    printf ( "a = %d b = %d\n", a, b ) ;
    return 0 ;
}
void swapv ( int x, int y )
{
    int t ;
    a = b ;
    *x = y ;
    y = *x ;
    printf( "%d %d %d", a, b, *x, *y );
}
```

上述程序的输出将是：

```
a = 20 b = 10
```

请注意，即使交换了 x 和 y 的值，a 和 b 的值也保持不变。

在“按引用调用”中，调用中实际参数的地址会被复制到被调用函数的形式参数中。这意味着，使用这些地址，我们可以访问实际参数，从而能够操纵它们。以下程序说明了这一事实：

```
#include <stdio.h>
void swapr( int *, int * );
int main( )
{
    int a = 10, b = 20 ;
    swapr( &a, &b );
    printf ( "\na = %d b = %d", a, b );
    return 0 ;
}
void swapr ( int *x, int *y )
{
    int t ;
    t = *x ;
    *x = *y ;
    *y = t ;
}
```

上述程序的输出将是：

```
a = 20 b = 10
```

请注意，该程序通过使用存储在 x 和 y 中的地址成功交换了 a 和 b 的值。

## 按引用调用的实用性

我们知道 return 语句一次只能从函数返回一个值。我们可以通过使用按引用调用来克服这一限制，如下面的程序所示。

```
#include <stdio.h>
void areaperi ( int, float *, float * ) ;
int main( )
{
    float radius ;
    printf( "Enter radius of a circle\n" ) ;
    scanf( "%f", &radius ) ;
    areaperi ( radius, &area, &perimeter ) ;
    printf ( "Area = %f\n", area ) ;
    printf( "Perimeter = %f\n", perimeter ) ;
    return 0 ;
}
void areaperi ( int r, float *a, float *p )
{
    *a = 3.14 * r * r ;
    *p = 2 * 3.14 * r ;
}
```

以下是输出...

```
Enter radius of a circle 5
Area = 78.500000
Perimeter = 31.400000
```

这里，我们进行的是混合调用，也就是说，我们传递了 radius 的值，但传递的是 area 和 perimeter 的地址。使用存储在 a 和 p 中的地址，我们可以更改 area 和 perimeter 的值。因此，当控制权从函数 areaperi() 返回时，我们可以输出 area 和 perimeter 的值。

## 结论

从我们在这里讨论的程序中，可以得出以下结论：

- (a) 如果我们希望实际参数的值在被调用函数中不被更改，请按值传递实际参数。
- (b) 如果我们希望实际参数的值在被调用函数中被更改，请按引用传递实际参数。
- (c) 如果函数需要一次返回多个值，则应通过按引用调用间接返回这些值。

![](img/b89c7894022dcee44acd869c71d258b6_173_0.png)

## 问题 9.1

编写一个函数，接收 5 个整数并返回这些数字的和、平均值和标准差。从 main() 调用此函数并在 main() 中打印结果。

### 程序

```
/* Function which returns sum, average and standard deviation */
#include <stdio.h>
#include <math.h>
void stats ( int *, int *, double * );
int main( )
{
    int sum, avg ;
    double stdev ;
    stats ( &sum, &avg, &stdev ); /* Function call by reference */
    printf( "Sum = %d \nAverage = %d \nStandard deviation = %f\n",
           sum, avg, stdev );
    return 0 ;
}
void stats ( int *sum, int *avg, double *stdev )
{
    int n1, n2, n3, n4, n5 ;
    printf( "\nEnter 5 numbers: " );
    scanf( "%d%d%d%d%d", &n1, &n2, &n3, &n4, &n5 ) ;
    *sum = n1 + n2 + n3 + n4 + n5 ; /* Calculate sum */
    *avg = *sum / 5 ; /* Calculate average */
    /* Calculate standard deviation */
    *stdev = sqrt ( ( pow ( ( n1 - *avg ), 2.0 ) + pow ( ( n2 - *avg ), 2.0 ) +
    pow ( ( n3 - *avg ), 2.0 ) + pow ( ( n4 - *avg ), 2.0 ) +
    pow( ( n5 - *avg ), 2.0) / 4 );
}
```

### 输出

请输入 5 个数字：10 20 30 40 50
和 = 150
平均值 = 30
标准差 = 15.811388

## 问题 9.2

编写一个函数，接收学生在 3 门科目中获得的分数，并返回这些分数的平均值和百分比。从 main() 调用此函数并在 main() 中打印结果。

### 程序

```
/* Function that returns average and percentage */
# include <stdio.h>
void result ( int, int, int, float *, float * ) ;
int main( )
{
    float avg, per ;
    int m1, m2, m3 ;
    printf ( "Enter marks in three subjects: " ) ;
    scanf ( " %d %d %d", &m1, &m2, &m3 ) ;
    result ( m1, m2, m3, &avg, &per ) ;
    printf ( "Average = %f\nPercentage = %f\n", avg, per ) ;
    return 0 ;
}
void result ( int m1, int m2, int m3, float *a, float *p )
{
    *a = *p = ( m1 + m2 + m3 ) / 3.0 ;
}
```

### 输出

请输入三门科目的分数：55 60 70
平均值 = 61.666668
百分比 = 61.666668

## 问题 9.3

编写一个 C 函数来计算级数
sin(x) = x - (x^3 / 3!) + (x^5 / 5!) - (x^7 / 7!) + ...
直到 5 位有效数字。

### 程序

```
/* Evaluation of a series */
# include <stdio.h>
# include <math.h>
float numerator ( float, int ) ;
float denominator ( int ) ;
int main( )
{
float x, n, d, term, sum, oddsum ;
int i, j ;
printf ( "\nEnter the number x: " ) ;
scanf ( "%f", &x ) ;
i = j = 1 ;
sum = 0 ;
while ( 1 )
{
n = numerator ( x, j ) ;
d = denominator ( j ) ;
term = n / d ;
oddsum = sum ;
( i % 2 == 0 ) ? sum = sum - term : ( sum = sum + term ) ;
if ( abs( sum - oddsum ) < 0.00001 )
break ;
i++ ;
j += 2 ;
}
printf ( "sum = %f\n", sum ) ;
return 0 ;
}
/* Calculate Power */
float numerator ( float y, int j )
{
float k = 1 ;





```c
for ( m = 1 ; m <= j ; m++ )
    
return ( k ) ;
}
/* Calculate factorial */
float denominator ( int j )
{
    int m ;
    float h = 1 ;
    for ( m = 1 ; m <= j ; m++ )
        h = h * m ;
    return ( h ) ;
}
```

## 输出

Enter the number x: 0.5
sum = 0.479426

![](img/b89c7894022dcee44acd869c71d258b6_176_0.png)

## [A] 以下程序的输出将是什么：

```c
#include <stdio.h>
void fun ( int, int ) ;
int main()
{
    int i = 5, j = 2 ;
    fun ( i, j ) ;
    printf ( " %d %d\n", i, j ) ;
    return 0 ;
}
void fun ( int i, int j )
{
    i = i * i ;
    j = j * j ;
}
```

```c
#include <stdio.h>
void fun ( int *, int * ) ;
int main()
{
    int i = 5, j = 2 ;
    fun ( &i, &j ) ;
    printf ( "%d %d\n", i, j ) ;
    return 0 ;
}
void fun ( int *i, int *j )
{
    *i = *i * *i ;
    *j = *j * *j ;
}
```

- (c) # include <stdio.h>
  int main()
  {
  float a = 13.5 ;
  float *b, *c ;
  b = &a ; /* suppose address of a is 1006 */
  c = b ;
  printf ( "%u %u %u\n", &a, b, c ) ;
  printf ( "%f %f %f %f %f\n", a, *(&a), a, *b, *c );
  return 0 ;
  }

## [8] 指出以下程序中的错误（如果有）：

- (a) # include <stdio.h>
  void jiaayjo ( int, int ) ;
  int main()
  {
  int p = 23, f = 24 ;
  jiaayjo ( &p, &f ) ;
  printf ( "%d %d\n", p, f ) ;
  return 0 ;
  }
  void jiaayjo ( int q, int g )
  {
  q = q + q ;
  g = g + g ;
  }

- (b) # include <stdio.h>
  void check ( int ) ;
  int main()
  {
      int k = 35, z ;
      z = check ( k ) ;
      printf ( "%d\n", z ) ;
      return 0 ;
  }
  void check ( m )
  {
      int m ;
      if ( m > 40 )
          return ( 1 ) ;
      else
          return ( 0 ) ;
  }

- (c) # include <stdio.h>
  void function ( int * ) ;
  int main()
  {
      int i = 35, *z ;
      z = function ( &i ) ;
      printf ( "%d\n", z ) ;
      return 0 ;
  }
  void function ( int *m )
  {
      return ( *m + 2 ) ;
  }

## [C] 尝试回答以下问题：

- (a) 给定三个变量 x、y、z，编写一个函数，将它们的值向右循环移位。换句话说，如果 x = 5、y = 8、z = 10，循环移位后 y = 5、z = 8、x = 10。使用变量 a、b、c 调用该函数以循环移位值。

- (b) 如果三角形的三边长分别用 a、b、c 表示，则三角形的面积由以下公式给出

area = \sqrt{S(S-a)(S-b)(S-c)}

其中，S = ( a + b + c ) / 2。编写一个函数来计算三角形的面积。

- (c) 编写一个函数来计算两点之间的距离，并使用它来开发另一个函数，该函数将计算顶点为 A(x1, y1)、B(x2, y2) 和 C(x3, y3) 的三角形的面积。使用这些函数来开发一个函数，如果点 (x, y) 位于三角形 ABC 内部，则该函数返回值 1，否则返回值 0。

- (d) 编写一个函数，根据欧几里得算法计算最大公约数，示例如下，J = 1980，K = 1617：

  - 1980 / 1617 = 1       1980 - 1 * 1617 = 363
  - 1617 / 363 = 4        1617 - 4 * 363 = 165
  - 363 / 165 = 2         363 - 2 * 165 = 33
  - 165 / 33 = 5          165 - 5 * 33 = 0

  因此，最大公约数是 33。

![](img/b89c7894022dcee44acd869c71d258b6_179_0.png)

- 调用函数的 3 种方式：

  - 1) 值调用 - 当值被传递给被调用函数时
  - 2) 引用调用 - 当地址被传递给被调用函数时
  - 3) 混合调用 - 当值和地址都被传递给被调用函数时

- 指针是保存其他变量地址的变量

- 地址、引用、内存位置、单元号是相同的

- & - 地址运算符，* - 地址处的值或间接运算符

- &、* - 指针运算符

- & 只能与变量一起使用

- * 可以与变量、常量或表达式一起使用

- 变量与 *&variable 相同

- * 指针用法示例：
  
  int i = 10 ; int *j ; int **k;
  j = &i ; k = &j ;
  printf ( "%d %d %d", i, *j, **k ) ;

  这里 j 是一个整型指针。k 是一个指向整型指针的指针

- * 即使 a 是一个 4 字节变量，&a 也给出这 4 字节中第一个字节的地址

- * 打印地址时使用 %u。使用 sizeof 运算符打印任何变量的大小时使用 %d

- * 使用整型指针 – 使用 * 访问整型

- * 使用指向整型指针的指针 – 使用 ** 访问整型

- * 值调用 - 形参的更改不影响实参

- * 引用调用：使用形参可以更改实参

- * 调用类型示例：
  
  1) swapv ( a, b ) ; - 值调用
  2) swapr ( &a, &b ) ; - 引用调用
  3) sumprod ( a, b, c, &s, &p ) ; - 混合调用

# 10 递归

![](img/b89c7894022dcee44acd869c71d258b6_181_0.png)

> "迭代是人类的，递归是神圣的..."

当涉及到实现可以自身形式表达的逻辑时，有两种方法。一种是使用循环的老方法；另一种是使用递归的聪明方法。本章将向您展示如何采用聪明的方法...

## 目录

- 递归
- 程序
- 练习
- KanNotes

递归是与 C 语言函数相关的重要特性。虽然有点难以理解，但它通常是编程复杂逻辑最直接的方法。本章详细探讨递归。

### 递归

在 C 语言中，函数可以调用自身。如果函数体内的语句调用同一个函数，则该函数称为“递归”。有时被称为“循环定义”，递归因此是用自身来定义某事物的过程。

让我们现在看一个递归的简单示例。假设我们希望计算一个整数的阶乘值。众所周知，4 的阶乘是 4 * 3 * 2 * 1。这也可以表示为 4! = 4 * 3!，其中“!”代表阶乘。因此，一个数的阶乘可以用自身的形式表示。因此，可以使用递归来编程此逻辑，如下面的程序所示。

```c
#include <stdio.h>
int main( )
{
    int fact( int ) ;
    printf ( "Enter any number " ) ;
    scanf ( "%d", &a ) ;
    fact = fact( a ) ;
    printf ( "Factorial value = %d\n", fact ) ;
    return 0 ;
}
int fact( int x )
{
    int f ;
    if ( x == 1 )
        return ( 1 ) ;
    else
        f = x * fact( x - 1 ) ;
    return ( f ) ;
}
```

以下是该程序三次运行的输出...

enter any number: 3

```
Factorial value = 1
Enter any number : 2
Factorial value = 2
Enter any number : 3
Factorial value = 120
```

让我们彻底理解这个递归阶乘函数。在第一次运行中，当通过 scanf() 输入的数字是 1 时，让我们看看 rec() 会采取什么操作。a 的值（即 1）被复制到 x。由于 x 变为 1，条件 if ( x == 1 ) 得到满足，因此 1（确实是 1 的阶乘值）通过 return 语句返回。

当通过 scanf() 输入的数字是 2 时，( x == 1 ) 测试失败，因此我们到达语句，

这就是我们遇到递归的地方。我们如何处理表达式 x * rec ( x - 1 )？我们将 x 乘以 rec ( x - 1 )。由于当前 x 的值是 2，我们应该计算值 ( 2 * rec ( 1 ) )。我们知道 rec ( 1 ) 返回的值是 1，因此表达式简化为 ( 2 * 1 )，或者简单地说是 2。因此，表达式 x * rec ( x - 1 ) 计算结果为 2，存储在变量 f 中，并返回到 main()，在那里被适当打印出来。

当 a 的值为 3 时，为了可视化控制如何从一个函数调用流向另一个，请看图 10.1。

![](img/b89c7894022dcee44acd869c71d258b6_184_0.png)

第一次从 main() 调用 `rec()` 时，x 收集 3。从此，由于 x 不等于 1，if 块被跳过，`rec()` 以参数 ( x – 1 )，即 2 再次被调用。这是一个递归调用。由于 x 仍然不等于 1，`rec()` 又以参数 (2 – 1) 被调用。这次由于 x 是 1，控制返回到前一个 `rec()`，值为 1，f 被计算为 2。同样，每个 `rec()` 从返回值计算其 f，最后 6 返回到 main()。通过遵循图 10.1 中显示的箭头，可以更好地理解序列。

必须清楚的是，在执行程序时，并不存在如此多的 `rec()` 函数副本。这些在图中显示只是为了帮助您跟踪连续递归调用期间控制如何流动。

递归乍一看可能显得奇怪和复杂，但它通常是编码算法最直接的方法，一旦您熟悉递归，它就是做到这一点的最清晰方式。

每当我们进行函数调用（递归或普通）时，参数和返回地址都存储在内存中称为栈的位置。当控制从被调用函数返回时，栈会被展开。因此，在每次递归函数调用期间，我们都使用一组全新的参数。

另外，请注意，在编写递归函数时，您必须在递归函数中的某个地方有一个 if 语句，以强制函数在不执行递归调用的情况下返回。如果您不这样做并调用函数，您将陷入无限循环，栈将在每次调用时不断填充参数和返回地址。栈很快就会填满，您将收到一个运行时错误，指示栈已满。这是编写递归函数时非常常见的错误。我的建议是在开发递归函数时大量使用 `printf()` 语句，以便您可以观察正在发生的事情。

![](img/b89c7894022dcee44acd869c71d258b6_185_0.png)

### 问题 10.1

通过键盘输入一个 5 位正整数，编写一个递归函数来计算该 5 位数字各位数字之和。





## 程序

```c
/* Calculate sum of digits of a five-digit number using recursion */
#include <stdio.h>
int sum(int);
int main()
{
    int num, sum;
    printf("Enter number ");
    scanf("%d", &num);
    sum = sum(num);
    printf("Sum of digits is %d\n", sum);
    return 0;
}
int sum(int n)
{
    int s, remainder;
    if (n != 0)
    {
        remainder = n % 10;
        s = remainder + sum(n / 10);
    }
    else
        return 0;
    return s;
}
```

## 输出

输入数字: 12345
数字之和是 15

## 问题 10.2

从键盘输入一个正整数，编写程序获取该数的质因数。适当修改函数以递归方式获取质因数。

## 程序

```c
/* Find Prime Factors of a number recursively */
#include <stdio.h>
void factorize(int, int);
int main()
{
    int num;
    printf("Enter a number: ");
    scanf("%d", &num);
    printf("Prime factors are: ");
    factorize(num, 2);
    return 0;
}
void factorize(int n, int i)
{
    /* ... */
    if (n % i == 0)
        printf("%d ", i);
    else
    {
        i++;
        factorize(n, i);
    }
}
```

## 输出

输入一个数字: 60
质因数是: 2 2 3 5

## 问题 10.3

编写一个递归函数，获取斐波那契数列的前25个数。在斐波那契数列中，两个连续项之和给出第三项。以下是斐波那契数列的前几项：

1 1 2 3 5 8 13 21 34 55 89...

## 程序

```c
/* Generate first 25 terms of a Fibonacci sequence using recursion */
#include <stdio.h>
void fibo(int, int, int);
int main()
{
    int old = 1, current = 1;
    printf("%d\t%d\t", old, current);
    fibo(old, current, 23);
    return 0;
}
void fibo(int old, int current, int terms)
{
    int newterm;
    if (terms >= 1)
    {
        newterm = old + current;
        printf("%d\t", newterm);
        terms = terms - 1;
        fibo(current, newterm, terms);
    }
}
```

## 输出

1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987 1597 2584 4181 6765
10946 17711 28657 46368 75025

![](img/b89c7894022dcee44acd869c71d258b6_188_0.png)

## [A] 以下程序的输出将是什么：

```c
(a) #include <stdio.h>
int main()
{
    printf("C to it that C survives\n");
    main();
    return 0;
}
```

```c
(b) #include <stdio.h>
#include <stdlib.h>
int main()
{
    int i = 0;
    i++;
    if (i <= 5)
    {
        printf("C adds wings to your thoughts\n");
        exit(0);
        main();
    }
    return 0;
}
```

## [8] 尝试以下问题：

(a) 从键盘输入一个正整数，编写一个函数来查找该数的二进制等效值：

- (1) 不使用递归
- (2) 使用递归

(b) 编写一个递归函数，求前25个自然数的和。

(c) 有三个标记为A、B和C的柱子。四个盘子放在柱子A上。最底部的盘子最大，盘子大小依次递减，最顶部的盘子最小。游戏的目标是将盘子从柱子A移动到柱子C，使用柱子B作为辅助柱。游戏规则如下：

- (1) 每次只能移动一个盘子，且必须是某个柱子上的顶部盘子。
- (2) 较大的盘子永远不能放在较小盘子的顶部。

编写一个程序，打印出盘子应该移动的顺序，使得柱子A上的所有盘子最终都转移到柱子C。

- 一个调用自身的函数称为递归函数
- 任何函数，包括 main() 都可以成为递归函数
- 递归调用总会导致无限循环。因此必须设法跳出这个无限循环
- 通过将递归调用放在 if 块或 else 块中来实现这一设法
- 如果递归调用在 if 块中，else 块应包含结束条件逻辑
- 如果递归调用在 else 块中，if 块应包含结束条件逻辑
- 每次函数调用期间都会诞生一组新的变量 - 无论是普通调用还是递归调用
- 当控制从函数返回时，变量会消失
- 递归函数可能有 return 语句，也可能没有
- 递归是可用自身形式表达的逻辑中循环的一种替代方案
- 递归调用比等效的 while / for / do-while 循环慢
- 如果你在纸上制作同一函数的多个副本，然后对程序进行干运行，理解递归函数的工作原理就会变得容易

# 数据类型再探

> "深入细节..."

能够在程序中使用数据类型是一回事，能够理解它们的行为及其行为原因则是完全不同的事情。本章讨论的是后者...

## 目录

- 整数—short, long, signed, unsigned
- 字符—signed, unsigned
- 实数—float, double, long double
- 其他一些问题...
- C中的存储类
  - 自动存储类
  - 寄存器存储类
  - 静态存储类
  - 外部存储类
  - 一些微妙的问题
  - 何时使用哪种
- 练习
- KanNotes

如第一章所示，基本数据类型可能有三种变体—char, int, 和 float。每种都有几个子类型。例如，char 可以是 unsigned char 或 signed char。本章将更仔细地研究这些基本数据类型的变体。

要完全定义一个变量，不仅需要提及其类型，还需要提及其存储类。本章还将探讨不同的存储类及其在 C 编程中的相关性。

## 整数—long, short, signed, unsigned

C 提供两种整数数据类型的变体—short 和 long。尽管它们的大小因编译器而异，但以下规则适用：

- (a) short 至少为 2 字节大
- (b) long 至少为 4 字节大
- (c) short 永远不会比 int 大
- (d) int 永远不会比 long 大

图 11.1 显示了基于所用编译器的不同整数的大小。

| 编译器 | short | int | long |
|---|---|---|---|
| 16位 (Turbo C/C++) | 2 | 2 | 4 |
| 32位 (Visual Studio, gcc) | 2 | 4 | 4 |

图 11.1

基于大小，它们可以存储的值的范围会有所不同。2 字节整数可以取 -32768 到 +32767 的值，而 4 字节整数可以取 -2147483648 到 +2147483647 的值。

这些整数中的每一种都有两种进一步的变体—signed 和 unsigned。在 signed 变体中，最高（最左侧）位存储数字的符号—0，如果数字为正，1，如果数字为负。

另一方面，在 **无符号** 中，所有位都用于存储数字的值。这些变量可以按如下方式声明。

```c
short signed int a;
short unsigned int b;
signed int i;
unsigned int j;
signed long int x;
unsigned long int y;
```

在这些声明中，**有符号** 和 **int** 可以省略。因此，以下声明将起到与上述声明相同的作用：

```c
short a;
short unsigned b;
int i;
unsigned j;
long int x;
unsigned long y;
```

根据编程情况，我们应该使用适当类型的整数。例如，如果一个变量只用于计数，那么我们可以将其声明为，

```c
unsigned int num_students;
```

这样一来，允许的整数值范围（对于 32 位编译器）将从 -2147483648 到 +2147483647 的范围转移到 0 到 4294967295 的范围。这使其可以取的最大可能值加倍，因为在 **无符号 int** 中，最左侧位不用于存储数字的符号，而是可用于存储数字的值。

## 字符—signed, unsigned

与整数类似，**字符** 也可以是 **有符号** 或 **无符号**。两者都占用一个字节，但范围不同。起初，char 如何能有符号可能看起来很奇怪。考虑语句

```c
signed char ch = 'A';
```





这里，‘A’的ASCII/Unicode值（即65的二进制）的二进制等效值存储在ch中。如果65的二进制可以存储，那么-54的二进制也可以存储。

与整数一样，signed是默认值。因此signed char与char相同，范围从-128到+127。同样，unsigned char的范围是0到255。

请注意，在为整数或char赋值时，如果超出上限，则会从范围的负侧分配相应的值。同样，如果超出下限，则会从范围的正侧分配值。以下程序说明了这一点：

```
main( )
{
    char ch = 128 ;
    ch++ ; ch++ ;
    printf( "%d %d\n", ch, ch ) ;
    return 0 ;
}
```

执行时，程序输出-128 124。由于ch被定义为char，它不能取大于+127的值。当我们尝试为其赋值128时，它超出了+127 1。因此，负侧的第一个值，即-128，被分配给ch。同样，-132超出-128 4，所以正侧的第4个数，即124，被分配给ch。

## 实数--float, double, long double

float在内存中占用四个字节，范围可从-3.4e38到+3.4e38。如果这不够，C提供了double数据类型，它在内存中占用8个字节，范围从-1.7e308到+1.7e308。double类型的变量可声明为，

```
double population ;
```

如果情况要求使用超出double数据类型范围的实数，则存在long double，其范围可从-1.7e4932到+1.7e4932。long double在内存中占用10个字节。

迄今为止我们学习的所有数据类型的要点已在图11.2中体现。

| 数据类型 | 范围 | 字节 | 格式 |
| :--- | :--- | :--- | :--- |
| signed char | -128到+127 | 1 | %c |
| unsigned char | 0到255 | 1 | %c |
| short signed int | -32768到+32767 | 2 | %d |
| short unsigned int | 0到65535 | 2 | %u |
| signed int | -2147483648到+2147483647 | 4 | %d |
| unsigned int | 0到4294967295 | 4 | %u |
| long signed int | -2147483648到+2147483647 | 4 | %ld |
| long unsigned int | 0到4294967295 | 4 | %lu |
| float | -3.4e38到+3.4e38 | 4 | %f |
| double | -1.7e308到+1.7e308 | 8 | %lf |
| long double | -1.7e4932到+1.7e4932 | 10 | %Lf |

注意：int、short和long的大小和范围取决于编译器。此图中的大小适用于32位编译器。

图11.2

## 还有几个问题...

在了解了基本类型的所有变体后，让我们来看看一些相关问题。

- (a) 在char和int的范围中，负侧多出一个数字。这是因为负数以其二进制的补码形式存储。例如，让我们看看-128是如何存储的。首先，计算128的二进制（10000000），然后得到其反码（01111111）。反码是通过将所有0变为1、所有1变为0得到的。最后，该数的补码，即10000000，被存储。补码是通过在反码上加1得到的。因此，对于-128，存储的是10000000。这是一个8位数，可以轻松容纳在char中。相比之下，+128无法存储在char中，因为其二进制010000000（最左侧的0表示正号）是一个9位数。然而，+127可以存储，因为其二进制01111111是一个8位数。

- (b) 当我们尝试在char中存储+128时会发生什么？负侧的第一个数，即-128，会被存储。这是因为从+128的9位二进制0100000000中，只有最右侧的8位被存储。但当存储10000000时，最左侧的位是1，被视为符号位。因此，该数的值变为-128，因为它确实是-128的二进制，如上文(a)所示。同样，你可以验证，尝试在char中存储+129会导致存储-127。一般来说，如果我们从正侧超出范围，就会落在负侧。反之亦然。如果我们从负侧超出范围，就会落在正侧。

- (c) 有时，我们会遇到这样的情况：常量足够小可以作为int，但我们仍希望将其视为long。在这种情况下，我们在数字末尾添加后缀'l'或'L'，例如23L。同样，3.14默认是double。要将其视为float，需要使用3.14f。

## C中的存储类

关于常量，我们已经该说的都说了，但关于变量我们还没有说完。要完全定义一个变量，不仅需要提及其'类型'，还需要提及其'存储类'。

在我们的程序中，没有提及所用变量的存储类。之所以能这样做，是因为存储类有默认值。如果在变量声明中未指定其存储类，编译器将根据变量定义的位置假设一个存储类。

变量的存储类告诉我们：

- (a) 变量将存储在哪里。
- (b) 变量的默认初始值是什么。
- (c) 变量的作用域是什么；即变量的值在哪些函数中可用。
- (d) 变量的生命周期是什么；即变量存在多久。

C中有四种存储类：

- (a) 自动存储类
- (b) 寄存器存储类
- (c) 静态存储类
- (d) 外部存储类

让我们逐一检查这些存储类。

## 自动存储类

自动存储类变量的特点如下：

| 特性 | 说明 |
|---|---|
| 存储 | 内存。 |
| 默认值 | 一个不可预测的值，通常称为垃圾值。 |
| 作用域 | 局限于定义变量的块。 |
| 生命周期 | 直到控制权留在定义变量的块内。 |

以下程序展示了如何声明自动存储类变量，以及如果变量未初始化，它包含一个垃圾值这一事实。

```
#include <stdio.h>
int main()
{
    auto int i, j ;
    printf( "%d %d\n", i, j ) ;
    return 0 ;
}
```

上述程序的输出可能是...

1211 : 221

其中，1211和221是i和j的垃圾值。当你运行此程序时，可能会得到不同的值，因为垃圾值是不可预测的。请注意，此存储类的关键字是auto，而不是automatic。

自动变量的作用域和生命周期在以下程序中说明。

```
# include <stdio.h>
main( )
{
    auto int i = 1 ;
    {
        auto int i = 2 ;
        {
            auto int i = 3 ;
            printf( "%d ", i ) ;
        }
        printf( "%d ", i ) ;
    }
    printf( "%d ", i ) ;
}
```

上述程序的输出将是3 2 1。请注意，编译器将这三个i视为完全不同的变量，因为它们定义在不同的块中。所有三个i对最内层的printf()都可用。这是因为最内层的printf()位于定义这三个i的所有三个块中（块是用{}括起来的所有语句）。这个printf()打印3，因为当所有三个i都可用时，最局部（离printf()最近）的那个优先级最高。

一旦控制权离开最内层块，值为3的变量i就会销毁，因此第二个printf()中的i指的是值为2的i。同样，当控制权离开下一个内层块时，第三个printf()指的是值为1的i。

## 寄存器存储类

寄存器存储类变量的特点如下：

- 存储：CPU寄存器。
- 默认值：垃圾值。
- 作用域：局限于定义变量的块。
- 生命周期：直到控制权留在定义变量的块内。

存储在CPU寄存器中的值始终比存储在内存中的值访问速度更快。因此，如果一个变量在程序中多处使用，最好将其存储类声明为register。经常使用的变量的一个好例子是循环计数器。我们可以将它们的存储类命名为register。

```
register int i;
for (i = 0; i <= 4; i++)
printf("%d\n", i);
```

尽管i是寄存器存储类，但我们不能肯定它的值一定会存储在CPU寄存器中。这是因为CPU寄存器的数量有限，它们可能正忙于执行其他任务。在这种情况下，i的行为就像其存储类是auto一样。

float值需要4个字节。因此，如果微处理器具有16位CPU寄存器，则无法将其存储在CPU寄存器中。在这种情况下，如果为float使用register存储类，你不会收到任何错误消息。相反，编译器会将其视为auto存储类变量。

## 静态存储类

静态存储类变量的特点如下：

| 特性 | 说明 |
| :--- | :--- |
| 存储 | 内存。 |
| 默认值 | 零。 |
| 作用域 | 局限于定义变量的块。 |
| 生命周期 | 变量的值在不同函数调用之间保持。 |

以下程序展示了静态存储类的作用：

```
#include <stdio.h>
void increment( );
int main( )
{
    increment( );
    increment( );
    increment( );
    return 0 ;
}
void increment( )





void increment( void )
{
static int i = 1;
int j = 1;
i = i + 1;
j = j + 1;
printf( "%d %d\n", i, j );
}

程序的输出如下...

```
2 1
2 1
2 1
```

无论我们调用 increment() 多少次，i 每次都会被初始化为 1，而 j 仅在第一次调用 increment() 时被初始化为 1。当控制权从 increment() 返回时，变量 i 就会销毁，而由于 j 是静态的，它会保留其最新值并继续存在。j 仅在程序执行结束时才会销毁。

## 外部存储类

外部存储类变量的特点如下：

- 存储：内存。
- 默认值：零。
- 作用域：全局。
- 生命周期：只要程序执行未结束。

外部变量与我们之前讨论过的变量不同，它们的作用域是全局的，而不是局部的。外部变量在所有函数之外声明，所有需要使用它们的函数都可以访问。下面是一个说明这一点的示例。

```
# include <stdio.h>
int i;
void increment( );
void decrement( );
int main( )
{
printf( "\n%d %d", i, i );
increment() ;
increment() ;
decrement() ;
decrement() ;
return 0 ;
}
void increment( )
{
i = i + 1 ;
printf ( "on incrementing i = %d\n", i ) ;
}
void decrement( )
{
i = i - 1 ;
printf ( "on decrementing i = %d\n", i ) ;
}
```

输出如下：

```
i = 0
on incrementing i = 1
on incrementing i = 2
on decrementing i = 1
on decrementing i = 0
```

从上面的输出显而易见，i 的值对 increment() 和 decrement() 函数都是可用的，因为 i 在所有函数之外声明了。

请看下面的程序。

```
#include <stdio.h>
int x = 21 ;
int main( )
{
extern int y ;
printf ( "%d %d\n", x, y ) ;
return 0 ;
}
int y = 31 ;
```

这里，x 和 y 都是全局变量。由于它们都在所有函数之外定义，因此都享有外部存储类。请注意下面两者的区别：

```
extern int x, y;
int y = 5;
```

这里第一条语句是声明，而第二条是定义。当我们声明一个变量时，不会为其保留空间；而当我们定义它时，内存中会为其保留空间。我们必须声明 y，因为它在 printf() 中被使用，此时其定义尚未出现。无需声明 x，因为它在使用之前已定义。还要记住，一个变量可以被声明多次，但只能定义一次。

另一个小问题——下面程序的输出会是什么？

```
#include <stdio.h>
int x = 10;
void display( );
int main( )
{
    int x = 20;
    printf( "%d\n", x );
    display( );
    return 0;
}
void display( )
{
    printf( "%d\n", x );
}
```

这里 x 在两个地方定义，一次在 main() 之外，一次在其内部。当控制权到达 main() 中的 printf() 时，会打印哪个 x？是局部变量 x，因为它优先于全局 x。因此 printf() 输出 20。当调用 display() 且控制权到达那里的 printf() 时，不存在这样的冲突。因此，这次将打印全局 x 的值，即 10。

## 几个微妙问题

现在让我们来看看关于存储类的一些微妙问题。

- (a) 在函数中定义的所有 **auto** 变量，每次调用函数时都会在栈上创建。当控制权从函数返回时，这些变量就会销毁。但是，如果函数内的变量定义为 **static**，则它们不会在栈上创建。相反，它们会在内存中称为“数据段”的位置创建。此类变量仅在程序执行结束时才会销毁。

- (b) **static** 变量也可以在所有函数之外声明。就实际用途而言，它将被视为 **extern** 变量。但是，该变量的作用域仅限于声明它的同一文件。这意味着，该变量对定义在变量所在文件以外的文件中的任何函数都不可用。

- (c) 如果一个变量在所有函数之外定义，那么它不仅可用于定义它的文件中的所有其他函数，也可用于在其他文件中定义的函数。在其他文件中，该变量应声明为 **extern**。下面的程序展示了这一点：

```
/* PR1.C */
#include <stdio.h>
#include <functions.c>
int i = 84 ;
void f1( ) ;
void f2( ) ;
int main( )
{
    printf ( "%d\n", i ) ;
    f1( ) ;
    f2( ) ;
    printf ( "%d\n", i ) ;
}
```

```
/* FUNCTIONS.C */
extern int i ;
```

程序的输出将是

- 35
- 36
- 35

- (d) 在下面的语句中，前三个是定义，最后一个是声明。

```
auto int m;
static int j;
register int k;
extern int l;
```

## 何时使用哪种

我们可以为不同编程场景下不同存储类的使用制定一些基本规则，旨在：

- (a) 节省变量占用的内存空间
- (b) 提高程序执行速度

规则如下：

- (a) 仅当希望变量在函数调用之间保持持久时，才使用 static 存储类。
- (b) 仅对程序中使用非常频繁的变量（如循环计数器）使用 register 存储类。
- (c) 仅对程序中几乎所有函数都使用的变量使用 extern 存储类。这样可以避免在函数调用时不必要地将这些变量作为参数传递。
- (d) 如果没有上述任何明确需求，请使用 auto 存储类。

![](img/b89c7894022dcee44acd869c71d258b6_206_0.png)

## [A] 下面程序的输出会是什么：

```
# include <stdio.h>
int i = 0 ;
void val( ) ;
int main( )
{
    printf ( "main's i = %d\n", i ) ;
    i++ ;
    val( ) ;
    printf ( "main's i = %d\n", i ) ;
    val( ) ;
    return 0 ;
}
void val( )
{
    i = 100 ;
    printf ( "val's i = %d\n", i ) ;
    i++ ;
}
```

```
# include <stdio.h>
int main( )
{
    static int count = 5 ;
    printf ( "count = %d\n", count-- ) ;
    if ( count != 0 )
        main( ) ;
    return 0 ;
}
```

```
# include <stdio.h>
void func( ) ;
int main( )
{
    func( ) ;
    func( ) ;
    return 0 ;
}
void func( )
{
    auto int i = 0 ;
    register int j = 0 ;
    static int k = 0 ;
    i++ ; j++ ; k++ ;
    printf ( "%d %d %d\n", i, j, k ) ;
}
```

```
# include <stdio.h>
int x = 10 ;
int main( )
{
    int x = 20 ;
    {
        int x = 30 ;
        printf ( "%d\n", x ) ;
    }
    printf ( "%d\n", x ) ;
    return 0 ;
}
```

### 请指出下面程序中的错误（如果有）：

```
# include <stdio.h>
int main( )
{
    long num = 2 ;
    printf ( "%d\n", num ) ;
    return 0 ;
}
```

```
# include <stdio.h>
int main()
{
    char ch = 200 ;
    printf( "%d\n", ch ) ;
    return 0 ;
}
```

```
(c) # include <stdio.h>
int main()
{
    long float a = 25.345e454 ;
    unsigned double b = 25 ;
    printf( "%%if %d\n", a, b ) ;
    return 0 ;
}
```

```
(d) # include <stdio.h>
static int y ;
int main()
{
    static int z ;
    printf( "%%d %d\n", y, z ) ;
    return 0 ;
}
```

## [C] 请判断下列陈述是真还是假：

- (a) 自动存储类变量的值在各次函数调用之间保持不变。
- (b) 如果 CPU 寄存器不可用，register 存储类变量将被视为 static 存储类变量。
- (c) register 存储类变量不能保存浮点值。
- (d) 如果尝试对浮点变量使用 register 存储类，编译器会报告错误消息。
- (e) 自动变量的默认值为零。
- (f) static 变量的生命周期持续到控制权留在其定义所在的块内。
- (g) 如果要定义全局变量，则其声明中需要 extern 关键字。





(h) 寄存器变量的地址不可访问。

![](img/b89c7894022dcee44acd869c71d258b6_209_0.png)

- 类型：
  - 整型 - short, long, signed, unsigned, int
  - 字符型 - signed, unsigned
  - 实型 - float, double, long double

- 数据类型的大小可能因编译器而异。例如，在 TC 中 int 为两个字节，在 Visual Studio 中为 4 个字节

- 对于所有编译器：sizeof(short) <= sizeof(int) <= sizeof(long)

- 在 signed 中，最高位是 0/1（正/负）。在 unsigned 中，所有位都参与值的表示

- 负整数以补码形式存储

- 没有小数点的数字默认为 int。使用合适的后缀可更改它：
  - 365 - int, 365u - unsigned int, 365L, 365l - long int, 365lu, 365ul - long unsigned

- 带有小数点的数字默认为 double。使用合适的后缀可更改它：
  - 3.14 - double, 3.14f - float, 3.14L - long double

- 要完全定义一个变量，需要两件事：
  1. 变量的类型
  2. 变量的存储类

- 类型表示变量中可以存储什么类型的值

- 存储类表示 4 件事：
  1. 存储 - 变量存储在哪里
  2. 默认值 - 如果未初始化，它将持有什么值
  3. 作用域 - 变量在哪里可用
  4. 生命周期 - 变量可用多长时间

- 自动存储类：
  - 默认值 - 垃圾值，存储 - 内存
  - 作用域 - 局部于块 ({})
  - 生命周期 - 直到控制在定义变量的块中

- 寄存器存储类：
  - 默认值 - 垃圾值，存储 - CPU 寄存器
  - 作用域 - 局部于块
  - 生命周期 - 直到控制在定义变量的块中

- 静态存储类：
  - 默认值 - 0，存储 - 内存
  - 作用域 - 局部于块
  - 生命周期 - 直到程序执行结束

- 外部存储类：
  - 默认值 - 0，存储 - 内存
  - 作用域 - 全局
  - 生命周期 - 直到程序执行结束

- CPU 寄存器 - 微处理器的内部内存

- 变量的定义保留空间，声明不保留

- 变量的重复声明是可以的，重复定义不可以

- int i; → 定义    extern int i; → 声明

- 同名局部变量优先于全局变量

- 在同名局部变量中，最局部的变量优先

- 用法：
  - 寄存器 - 用于频繁使用的变量
  - 静态 - 如果变量需要在函数调用之间保持
  - 外部 - 如果变量被所有函数所需
  - 自动 - 其他所有情况

# C 预处理器

![](img/b89c7894022dcee44acd869c71d258b6_211_0.png)

> “整洁如新……”

你是否认为当一家游戏公司为不同手机创建游戏时，它会为每种手机类型维护不同的程序？它做不到，因为对一个程序的更改将需要对所有其他程序进行更改。此外，由于周围有如此多的手机类型，这将是一个困难的命题。使用预处理器指令可以巧妙地处理这种情况。本章将向你展示如何做到……

## 目录

- C 预处理器的特性
- 宏展开
  - 带参数的宏
  - 宏与函数
- 文件包含
- 条件编译
- #if 和 #elif 指令
- 杂项指令
  - #undef 指令
  - #pragma 指令
- 构建过程
- 程序
- 练习
- KanNotes

C 预处理器是一个在程序传递给编译器之前处理我们程序的程序。我们可以在不了解预处理器或其设施的情况下编写 C 程序。但预处理器是如此的方便，以至于几乎所有 C 程序员都依赖它。本章探讨预处理器指令，并讨论在程序中使用它们的利弊。

## C 预处理器的特性

C 程序称为“源代码”。当源代码通过“预处理器”时，它会根据源代码中使用的预处理器指令创建“展开后的源代码”。每个预处理器指令都以 # 符号开头。源代码中可能使用以下预处理器指令：

- 宏展开
- 文件包含
- 条件编译
- 杂项指令

让我们逐一了解这些预处理器指令。

## 宏展开

请看以下程序：

```
#include <stdio.h>
#define PI 3.1428
int main()
{
    float r = 6.25, area;
    area = PI * r * r ;
    printf ( "Area of circle = %f\n", area ) ;
    return 0 ;
}
```

在语句中

```
#define PI 3.1428
```

PI 被称为'宏模板'，而 3.1428 被称为'宏展开'。在预处理期间，每个宏模板都会被替换为其对应的宏展开。通常宏模板用大写字母编写。这使得程序员在阅读程序时容易识别宏模板。

现在一个重要的问题——为什么要使用 #define 呢？假设常数 3.1428 在你的程序中出现多次。总有一天你可能希望用更精确的 3.142857 更改所有这些值。为此，你必须浏览程序并手动更改常数的每个出现。但是，如果你在 #define 指令中定义了 PI，你只需要将 #define 指令更改为：

```
#define PI 3.142857
```

完成后，更改将在预处理期间应用于 PI 的所有出现。这种便利性对于上面所示的小程序可能无关紧要，但对于大型程序，宏定义几乎是必不可少的。

你可能会觉得，如果我们使用变量 pi 而不是宏模板 PI，也可以达到同样的目的。但出于三个原因，这是个坏主意。

首先，这效率低下，因为编译器可以为常数生成比变量更快、更紧凑的代码。其次，将变量用于真正的常数会鼓励思维不严谨——如果某事永远不变，很难将其想象为变量。第三，变量总有可能在程序的某个地方被意外更改。因此，它不再是你认为的常数。

下面是一些更多的 #define 示例。

```
#define AND &&
#define ARANGE ( a > 25 AND a < 50 )
#define FOUND printf ( "The Yankee Doodle Virus\n" ) ;
```

## 带参数的宏

迄今为止我们使用的宏称为简单宏。宏可以有参数，就像函数一样。这里有一个程序说明了这一点。

```
#include <stdio.h>
#define AREA(x) ( 3.14 * x * x )
int main()
{
    float r1 = 6.25, r2 = 2.5, a ;
    a = AREA ( r1 ) ;
```

```
#include <stdio.h>
int main()
{
    float r;
    printf("Enter radius: ");
    scanf("%f", &r);
    printf("Area of circle = %f\n", 3.14 * r * r);
    printf("Area of circle = %f\n", AREA(r));
    return 0;
}
```

执行时，程序产生以下输出：

```
Area of circle = 314.000000
Area of circle = 314.000000
```

预处理器会将每个 AREA(x) 替换为 ( 3.14 * x * x )。在此过程中，x 将被宏中使用的参数替换。因此 AREA(r1) 将被替换为 a = ( 3.14 * r1 * r1 ))。

以下是带参数宏的更多示例：

```
#define ISDIGIT(x) ( (x) >= 48 && (x) <= 57 )
#define ISALPHA(ch) ( (ch) >= 'A' && (ch) <= 'Z' )
```

编写带参数的宏时，请记住以下几点：

- (a) 在 #define 中，宏模板及其参数之间不要留空格。例如，在定义 #define AREA(x) ( 3.14 * x * x ) 中，AREA 和 (x) 之间不应有空格。

- (b) 整个宏展开应用括号括起来。以下程序显示如果我们未能将宏展开括在括号内会发生什么。

```
#include <stdio.h>
#define SQUARE(n) n * n
int main()
{
    int j;
    j = 64 / SQUARE ( 4 );
    printf("j = %d\n", j);
    return 0;
}
```

上面的程序将输出 j = 64，而我们期望的是 j = 4。哪里出了问题？嗯，宏被展开为


这得出了 64。

- (c) 宏可以拆分为多行，每行末尾（最后一行除外）都有一个 '\'（反斜杠）。下面给出了这样一个多行宏的示例。

- (d) 如果你无法调试宏，应该查看程序的展开代码，以了解宏是如何展开的。如果你的源代码位于文件 PR1.C 中，那么展开后的源代码将存储在 PR1.I 中。你需要在命令提示符下通过以下命令生成此文件：

```
C> BCC PR1.C      - in Turbo C/C++
C> gcc -E PR1.C   in gcc
```

这些命令会调用 C 预处理器，它生成展开后的源代码并将其存储在名为 PR1.I 的文件中。现在你可以打开此文件并查看展开后的源代码。

## 宏与函数

在上面的示例中，使用了宏 AREA 来计算圆的面积。我们本可以编写一个函数 area( ) 来实现同样的功能。这就引出了一个问题——何时使用哪个？

如果使用宏，它将在预处理期间展开。相比之下，如果使用函数，在执行期间控制权和半径值将传递给 area( )，计算面积并返回。

因此，如果在程序中使用一百次宏，宏展开（公式）会出现在源代码的百个不同位置，从而增加程序大小。另一方面，如果使用函数，公式只会在函数中出现一次。需要此公式的百个位置将是函数调用。因此空间需求会减少。但是向函数传递参数并获取返回值确实需要时间，因此会减慢程序速度。使用宏可以避免这一问题，因为它们在编译前已经展开并放置在源代码中。因此，权衡在于内存空间和时间。

道理是——如果宏像我们的示例那样简单，它就能作为很好的简写，并避免与函数调用相关的开销。另一方面，如果我们有一个相当大的宏并且使用频繁，我们应该将其替换为函数。

## 文件包含

我们将要探讨的下一个预处理器指令是文件包含。它的形式如下：

```
# include "filename"
```

它会将 filename 的全部内容插入到使用 #include 的源代码位置。被包含的文件通常带有 .h 扩展名。这个扩展名代表“头文件”，因为其内容在被包含后会放置在程序的开头。

所有库函数的原型被分组到不同的类别中，然后存储在不同的头文件中。例如，所有与数学相关的函数的原型存储在文件 'math.h' 中，输入/输出函数的原型存储在文件 'stdio.h' 中，等等。

实际上，编写 #include 语句有两种方式。如下：

```
# include "filename"
# include <filename>
```

每种形式的含义如下。

- # include "mylib.h" - 此命令会在当前目录以及包含搜索路径中指定的目录列表中查找文件 mylib.h（如果已设置）。

- # include <mylib.h> - 此命令仅在指定的目录列表中查找文件 mylib.h。

包含搜索路径是一个目录列表，系统会在其中搜索要包含的文件。不同的 C 编译器设置搜索路径的方式不同。对于 Turbo C/C++ 编译器，可以通过从“选项”菜单中选择“目录”来设置搜索路径。这样做后，会出现一个对话框。在此对话框的“包含目录”项中，我们可以指定搜索路径。我们还可以用分号 ';'（分号）分隔多个包含路径，如下所示。

```
c:\tc\lib ; c:\mylib ; d:\libfiles
```

在 Visual Studio 中，可以通过在解决方案资源管理器中右键单击项目名称并从弹出的菜单中选择“属性”来设置项目的搜索路径。这将打开一个对话框。现在，你可以通过在“配置属性”选项卡中进入“包含目录”来设置搜索路径。

假设我们希望创建自己的函数库并分发给其他人。为此，函数应定义在“.c”文件中，相应的原型声明和宏应声明在“.h”文件中。然后可以将定义编译成库文件（机器语言）。在分发编译后的库文件时，应一并提供“.h”文件。希望使用你库的人需要链接你的库文件并包含你的头文件。这样，“.c”文件中的函数定义将保留在你这里，不会暴露给你库的用户。

## 条件编译

如果需要，我们可以通过插入预处理命令 #ifdef 和 #endif 来让编译器跳过部分源代码，其一般形式如下。

```
# ifdef macroname
    statement 1 ;
    statement 2 ;
    statement 3 ;
# endif
```

如果 macroname 已被 #define，则该代码块将照常处理；否则不处理。

#ifdef 在什么情况下有用？你希望只编译程序的一部分时会使用它？下面讨论了三种情况。

- (a) 如下所示，将当前不需要的一些代码行“注释掉”。

```
int main( )
```

```
#ifdef NOTNOW
    statement 1 ;
    statement 2 ;
#else
    statement 3 ;
    statement 4 ;
#endif
```

在这里，只有当宏 NOTNOW 已被定义时，语句 1 和 2 才会被编译，并且我们故意省略了该宏的定义。日后如果希望这些语句也被编译，可以删除 #ifdef 和 #endif 语句，或者在顶部添加 #define NOTNOW。

- (b) #ifdef 的一种更高级用法与使程序可移植有关，即使其能在配置不同的两台计算机上运行。你可以通过将每台机器必须不同的代码行隔离出来，并用 #ifdef 标记它们来实现，如下所示：

```
int main ()
{
    #ifdef INTEL
        code suitable for an Intel PC
    #else
        code suitable for a Motorola PC
    #endif
    code common to both the computers
}
```

当我们编译此程序时，由于宏 INTEL 未定义，它将只编译适用于 Motorola PC 的代码和通用代码。如果我们想在 Intel PC 上运行该程序，在重新编译之前，需要在顶部添加一条语句，即：

```
# define INTEL
```

有时，会使用 #ifndef 指令而不是 #ifdef。#ifndef（'if not defined'）的作用与 #ifdef 正好相反。

- (c) 理想情况下，我们应该只包含一个文件一次。但如果错误地包含了两次，它也应该只被包含一次。这可以使用 #ifndef 实现，如下所示：

```
#ifndef __myfile_h
   #include "myfile.h"
   #define __myfile_h
   /* some declarations */
   #endif
```

第一次包含文件 'myfile.h' 时，预处理器会检查名为 __myfile_h 的宏是否已定义。如果未定义，则会定义它并包含其余代码。下次尝试包含同一文件时，由于 __myfile_h 已定义，因此会阻止包含。

### #if 和 #elif 指令

#if 指令可用于测试表达式是否求得非零值。如果表达式结果非零，则直到 #else、#elif 或 #endif 之前的后续行会被编译，否则会被跳过。#if 指令的简单示例如下：

```
#if (mode)
   {
   # if TEST <= 5
   statement 1 ;
   # else
   statement 2 ;
   # endif
   }
```

如果表达式 TEST <= 5 求得 true，则编译语句 1，否则编译语句 2。除了表达式 TEST < 5，还可以使用其他表达式，例如 ( LEVEL == HIGH || LEVEL == LOW ) 或 ADAPTER == SVGA。如果需要，我们甚至可以使用嵌套的条件编译指令。

### 其他指令

还有另外两个预处理器指令可用，尽管它们不太常用。它们是：

- (a) #undef




## (b) #pragma

## #undef 指令

在某些情况下，可能希望使已定义的名称变为“未定义”。可以通过下面所示的 #undef 指令来实现：

```
#undef PENTIUM
```

这将导致 PENTIUM 的定义被移除。随后的所有 #ifdef PENTIUM 语句都将求值为 false。在实践中，很少需要取消宏的定义，但如果需要，那么你知道有东西可以作为后备。

## #pragma 指令

该指令用于打开或关闭某些功能。不同的构建工具对 pragma 的支持各不相同。有些 pragma 用于格式化源代码清单并在目标文件中放置注释。还有其他 pragma 允许我们屏蔽编译器生成的警告。下面将讨论其中的一些 pragma。

- (a) #pragma startup 和 #pragma exit：这些指令允许我们指定在程序启动时（main() 之前）或程序退出时（程序终止前）调用的函数。用法如下：

```
#include <stdio.h>
void fun1();
void fun2();
#pragma startup fun1
#pragma exit fun2
int main()
{
    printf("Inside main\n");
    return 0;
}
void fun1()
{
    printf("Inside fun1\n");
}
void fun2()
{
}
```

程序的输出如下。

```
Inside fun1
Inside main
Inside fun2
```

请注意，函数 fun1() 和 fun2() 不应接收也不应返回任何值。如果希望两个函数在启动时执行，则应按希望调用它们的相反顺序定义它们的 pragma。

- (b) #pragma warn：编译时，编译器会报告程序中的错误和警告（如果有）。必须更正错误。另一方面，警告为程序员提供提示或建议，表明某段代码可能存在问题。显示警告的两种最常见情况如下：

  - 如果你编写的代码被视为不良编程实践。例如，如果一个函数不返回值，且你没有将该函数的返回类型声明为 void。

  - 如果你编写的代码可能导致运行时错误，例如向未初始化的指针赋值。

#pragma warn 指令告诉编译器是否要屏蔽特定警告。该 pragma 的用法如下所示。

```
#include <stdio.h>
#pragma warn -rvl /* return value */
#pragma warn -par /* parameter not used */
#pragma warn -rch /* unreachable code */
int f1()
{
    int a = 5;
}
void f2(int x)
{
    printf("Inside f2\n");
}
```

```
int f1()
{
    int x = 0;
    return x;
}
int main()
{
    f1();
    f2(7);
    f3();
    f4(0, 0);
}
```

如果你浏览该程序，会立即注意到三个问题。这些问题如下：

- (a) 虽然承诺过，但 f1() 不返回值。
- (b) 传递给 f2() 的参数 x 在任何地方都未被使用。
- (c) 控制流永远无法到达 f3() 中的 x++。

如果编译该程序，我们应该会看到指示上述问题的警告。然而，这种情况不应该发生，因为我们已使用 #pragma 指令屏蔽了警告。

如果将 '-' 符号替换为 '+'，则编译时会显示这些警告。虽然屏蔽警告是不良实践，但有时屏蔽警告很有用。例如，在编译大型程序时，你可能希望先消除所有错误，然后再关注警告。在这种情况下，你可以屏蔽警告。消除所有错误后，可以打开警告并处理它们。

## 构建过程

将 C 程序转换为可执行形式涉及许多步骤。图 12.1 展示了这些不同的步骤以及每个阶段创建的文件。许多软件开发工具会向我们隐藏其中一些步骤。但是，如果你理解这些步骤，将会成为一名更好的程序员。

![](img/b89c7894022dcee44acd869c71d258b6_224_0.png)

## 图 12.1

图 12.2 总结了构建过程中每个程序所扮演的角色。

| 程序 | 输入 | 输出 |
| :--- | :--- | :--- |
| 编辑器 | 从键盘输入的程序 | 包含程序和预处理器命令的 C 源代码 |
| 预处理器 | C 源代码文件 | 处理预处理器命令后创建的扩展源代码文件 |
| 编译器 | 扩展源代码文件 | 汇编语言代码 |
| 汇编器 | 汇编语言代码 | 机器语言中的可重定位目标代码 |
| 链接器 | 我们程序的目标代码和库函数的目标代码 | 机器语言中的可执行代码 |

## 图 12.2

## 问题 12.1

为以下内容编写宏定义：

- 1. 测试字符是否为小写字母。
- 2. 测试字符是否为大写字母。
- 3. 测试字符是否为字母。使用上面在第 1 和 2 项中定义的宏。
- 4. 获取两个数中较大的一个。

### 程序

```
/* Macros ISUPPER, ISLOWER, ISALPHA, BIG */
#include <stdio.h>
#define ISUPPER(x) (x >= 65 && x <= 90 ? 1 : 0)
#define ISLOWER(x) (x >= 97 && x <= 122 ? 1 : 0)
#define ISALPHA(x) (ISUPPER(x) || ISLOWER(x))
#define BIG(x,y) (x > y ? x : y)
int main()
{
    char ch;
    int d, a, b;
    printf("\nEnter any alphabet/character: ");
    scanf("%c", &ch);
    if (ISUPPER(ch) == 1)
        printf("You entered a capital letter\n");
    if (ISLOWER(ch) == 1)
        printf("You entered a small case letter\n");
    if (ISALPHA(ch) == 1)
        printf("You entered character other than an alphabet\n");
    printf("Enter any two numbers: ");
    scanf("%d%d", &a, &b);
    d = BIG(a, b);
    printf("Bigger number is %d\n", d);
    return 0;
}
```

### 输出

请输入任意字母/字符：A

你输入了一个大写字母
请输入任意两个数字：10 20
较大的数是 20

## 问题 12.2

编写带参数的宏定义，用于计算三角形、正方形和圆的面积和周长。将这些宏定义存储在名为“areaperi.h”的文件中。在程序中包含此文件，并调用宏定义来计算不同正方形、三角形和圆的面积和周长。

### 程序

```
/* areaperi.h */
/* Storing the macro definitions of area and perimeter of circle, triangle and square in the “areaperi.h” header file */
#define PI 3.1415
#define PERIC(r) (2 * PI * r)
#define AREAC(r) (PI * r * r)
#define PERIS(x) (4 * x)
#define AREAS(x) (x * x)
#define PERIT(x, y, z) (x + y + z)
#define AREAT(b, h) (0.5 * b * h)
```

```
/* Program to use macros in header file “areaperi.h” */
#include <stdio.h>
#include "areaperi.h"
int main()
{
   int d, a, b;
   float sid1, sid2, sid3, sid, p_tri, p_cir, p_sqr, a_tri, a_cir, a_sqr;
   float r, base, height;
   printf("\nEnter radius of circle: ");
   scanf("%f", &r);
   p_cir = PERIC(r);
   printf("Circumference of circle = %f\n", p_cir);
   a_cir = AREAC(r);
   printf("Area of circle = %f\n", a_cir);
   printf("Enter side of a square: ");
   scanf("%f", &sid);
   p_sqr = PERIS(sid);
   printf("PERIMETER of square = %f\n", p_sqr);
   a_sqr = AREAS(sid);
   printf("Area of square = %f\n", a_sqr);
   printf("Enter length of 3 sides of triangle: ");
   scanf("%f %f %f", &sid1, &sid2, &sid3);
   p_tri = PERIT(sid1, sid2, sid3);
   printf("Perimeter of triangle = %f\n", p_tri);
   printf("Enter base and height of triangle: ");
   scanf("%f %f", &base, &height);
   a_tri = AREAT(base, height);
   printf("Area of triangle = %f\n", a_tri);
   return 0;
}
```

### 输出

请输入圆的半径：5
圆的周长 = 31.415001
圆的面积 = 78.537498
请输入正方形的边长：6
正方形的周长 = 24.000000
正方形的面积 = 36.000000
请输入三角形的3条边长：3 4 5
三角形的周长 = 12.000000
请输入三角形的底和高：4 6
三角形的面积 = 12.000000

![](img/b89c7894022dcee44acd869c71d258b6_227_0.png)

## [A] 回答以下问题：

### (a) 预处理器指令是：

- 1. 来自编译器向程序员的消息
- 2. 来自编译器向链接器的消息
- 3. 来自程序员向预处理器的消息
- 4. 来自程序员向微处理器的消息

### (b) 以下哪些是正确形成的 #define 语句：



#define INCH_PER_FEET 12
#define SQR(X) (X * X)
#define SQR(X) X * X
#define SQR(X) (X * X)

## (c) 判断正误：

- 1. 宏必须始终使用大写字母编写。
- 2. 宏应始终写在单行中。
- 3. 预处理后，当程序被送往编译时，宏已从展开的源代码中移除。
- 4. 不允许带参数的宏。
- 5. 在宏调用中，控制权被传递给宏。

## (d) 头文件是：

- 1. 包含标准库函数的文件
- 2. 包含定义和宏的文件
- 3. 包含用户定义函数的文件
- 4. 存在于当前工作目录中的文件

## (e) 程序中所有宏替换均在：

- 1. 程序编译之前
- 2. 编译之后
- 3. 执行期间
- 4. 以上都不是

## (f) 以下程序的输出将是什么：

## (a) #include <stdio.h>

```
#include <stdio.h>
int main()
{
int i = 2 ;
#ifdef DEF
i*=i;
#else
printf("%d\n", i) ;
#endif
return 0 ;
}
```

## (b) #include <stdio.h>

```
#include <stdio.h>
#define PRODUCT(X) (X * X)
int main()
{
 int i = 3, j, k, l ;
 j = PRODUCT( i + 1 ) ;
 k = PRODUCT( i++ ) ;
 l = PRODUCT ( ++i ) ;
 printf ( "%d %d %d %d\n", i, j, k, l ) ;
 return 0 ;
}
```

## (c) #include <stdio.h>

```
#include <stdio.h>
#define PI 3.14
#define AREA(x, y, z) (PI * x * x + y * z)
int main()
{
 float a = AREA ( 1, 5, 8 ) ;
 float b = AREA ( AREA ( 1, 5, 8 ), 4, 5 ) ;
 printf ( " a = %f\n", a ) ;
 printf ( " b = %f\n", b ) ;
 return 0 ;
}
```

## [C] 尝试回答以下问题：

- (a) 如果宏未按预期展开，你将如何发现预处理器是如何展开它的？

- (b) 为以下内容编写宏定义：
- 1. 求两个数的算术平均值。
- 2. 求一个数的绝对值。
- 3. 将大写字母转换为小写字母。
- 4. 求三个数中的最大值。

- (c) 编写带参数的宏定义，用于计算单利和金额。将这些宏定义存储在名为 "interest.h" 的文件中。在程序中包含此文件，并使用宏定义计算单利和金额。

![](img/b89c7894022dcee44acd869c71d258b6_229_0.png)

- 预处理器根据其中使用的预处理指令展开源代码。

- 4 种预处理器指令：
- 1) 宏展开
- 2) 文件包含
- 3) 条件编译
- 4) 杂项指令

- #include "stdio.h" - 在包含路径 + 当前目录中搜索文件
- #include <stdio.h> - 在包含路径中搜索文件

- 宏 - 每个模板都被其展开内容替换

- 宏具有全局效果

- #define PLANCK 6.634E-34 - 简单宏
- #define AREA(x) PI * x * x - 带参数的宏

- 宏可以接受多个参数 - #define CALC(a, b, c) (a + b * c / 3.14)

- 宏可以跨多行拆分。在每行末尾放置一个 \，最后一行除外

- 宏的优点 - 比函数快

- 函数的优点 - 占用空间更小

- 注意带参数宏的副作用
- #define SQUARE(y) y * y
- #define SQUARE(y) y * y
- 会将 z = SQUARE( 3 + 1 ) 展开为 z = 3 + 1 * 3 + 1

- 条件编译 - 仅当条件为真时编译代码

- 条件编译使用 #ifdef, #else, #endif, #ifndef, #if 实现

- 杂项指令：
- #undef - 取消定义已定义的宏
- #pragma inline - 用于编译使用汇编语言语句的程序

- 还有许多其他 #pragma 指令

# 13 数组

![](img/b89c7894022dcee44acd869c71d258b6_231_0.png)

> "使混乱有序..."

变量一次只能保存一个值。所以如果你有 100 个值，你需要多少个变量？嗯，答案不是 100。它是 1，那个变量是一个称为数组的特殊变量。本章将向你展示如何使用它...

## 目录

- 什么是数组
- 使用数组的简单程序
- 关于数组的更多内容
  - 数组初始化
  - 内存中的数组元素
  - 边界检查
  - 将数组元素传递给函数
- 指针和数组
  - 使用指针访问数组元素
  - 将数组传递给函数
- 灵活数组
- 程序
- 练习
- KanNotes

C 语言提供了一种功能，使用户能够设计一组相似的数据类型，称为数组。本章描述了如何在 C 语言中创建和操作数组。指针和数组关系非常密切。本章也讨论了这种关系。

## 什么是数组？

假设我们希望将 100 名学生获得的百分比成绩按升序排列。为此，我们可以构建 100 个变量，每个包含一个学生的成绩；或者构建一个能够存储或保存所有 100 个值的变量。显然，第二种选择更好，因为处理一个变量比处理 100 个变量更容易。这样的变量称为数组。

现在给出数组的正式定义——数组是一组相似元素的集合。这些相似元素可以是 100 名学生的百分比成绩，或 300 名员工的薪水，或 50 名员工的年龄。重要的是元素必须是“相似”的。我们不能有一个包含 10 个数字的数组，其中 5 个是 int，5 个是 float。通常，字符数组称为“字符串”，而 int 或 float 数组则简单称为数组。

## 使用数组的简单程序

让我们编写一个程序，计算 30 名学生班级在测试中获得的平均分。

```
#include <stdio.h>
int main()
{
    int avg, sum = 0 ;
    int i ;
    int marks[30] ; /* array declaration */
    for ( i = 0 ; i <= 29 ; i++ )
    {
        printf( "\nEnter marks " ) ;
        scanf( "%d", &marks[i] ) ; /* store data in array */
    }
    for ( i = 0 ; i <= 29 ; i++ )
        sum = sum + marks[i] ; /* read data from an array*/
    avg = sum / 30 ;
    printf ( "Average marks = %d\n", avg ) ;
    return 0 ;
}
```

这个程序包含大量新内容，因此让我们逐部分理解它。

## 数组声明

与其他变量一样，数组需要声明，以便编译器知道我们想要什么类型的数组以及数组有多大。在我们的程序中，我们通过以下语句完成了此操作：

```
int marks[30] ;
```

在这里，[ 30 ] 告诉编译器我们的数组中将有多少个 int 类型的元素。这个数字通常称为数组的“维度”。

## 访问数组元素

一旦数组被声明，其中的单个元素将使用 marks[ 0 ]、marks[ 1 ]、marks[ 2 ] 等来引用。[ ] 中使用的数字指定元素在数组中的位置。数组元素从第 0 个元素开始计数。因此，marks[ 2 ] 不是数组的第二个元素，而是第三个。0、1、2 通常称为下标，数组被称为下标变量。在我们的程序中，我们使用这种形式在两个语句中访问数组元素

```
scanf ( "%d", &marks[ i ] ) ; /* store data in array */
sum = sum + marks[ i ] ; /* read data from an array */
```

在第一个语句中，我们将 marks[ i ] 的地址传递给 scanf( ) 以在 marks[ i ] 中接收一个值。在第二个语句中，我们使用 marks[ i ] 来获取累加和。由于这两个语句都在循环中使用，每次循环时，i 都会取不同的值。因此，每次我们都在扫描或使用数组中的一个新元素。使用变量表示下标的能力正是数组如此有用的原因。当所有成绩都加完后，结果除以 30（即学生人数）以得到平均分。

## 关于数组的更多内容

现在让我们讨论使数组编程如此方便的特性。我们还将学习使用它们时可能遇到的陷阱。





## 数组初始化

查看以下数组声明：

```
int num[6] = { 2, 3, 4, 12, 45, 56 };
float press[] = { 1.3f, 9.0f, 3.6f, 7.2f };
float temp[5] = { 23.4f, 34.2f, -12.4f, -345.4f, 11.0f };
char name[] = "Bob";
```

这表明数组可以在声明时进行初始化。这样做时，提及数组的维度是可选的，如上述第 2 个和第 3 个示例所示。另外，请注意，数组具有自动存储类，如果未初始化，则包含垃圾值。如果将其声明为静态数组，所有元素都将设置为 0。

## 内存中的数组元素

考虑以下数组声明：

```
int arr[8];
```

这将在内存中为数组保留 32 字节，每个整数 4 字节。其中的值将是垃圾值。数组元素将占据相邻的内存位置，如图 13.1 所示。

![](img/b89c7894022dcee44acd869c71d258b6_235_0.png)

图 13.1

## 边界检查

考虑以下程序：

```
#include <stdio.h>
int main()
{
    int num[40];
    for (i = 0; i <= 40; i++)
        num[i] = i;
    return 0;
}
```

我们为 num[] 预留了 40 个槽位，而却试图向其中填充 100 个值。当 i 的值超过 39 时，这些值将被简单地放置在数组外部的位置。如果这些位置包含垃圾数据，则不会有任何损失。但如果它们包含有用数据，则会导致不可预测的结果。在某些情况下，计算机可能会直接挂起。

问题在于不会有错误消息警告我们正在超出数组大小。因此，确保不超出数组大小完全是程序员的责任，而不是编译器的责任。

## 将数组元素传递给函数

数组元素可以按值或按引用传递给函数。下面演示了这两种调用。

```
/* Demonstration of call by value & call by reference */
#include <stdio.h>
void display1 ( int ) ;
void display2 ( int * ) ;
int main( )
{
    int i ;
    int marks[ ] = { 55, 65, 75, 56, 78, 78, 90 } ;
    for ( i = 0 ; i <= 6 ; i++ )
        display1 ( marks[ i ] ) ;
    for ( i = 0 ; i <= 6 ; i++ )
        display2 ( &marks[ i ] ) ;
    return 0 ;
}
void display1 ( int m )
{
    printf ( "%d ", m ) ;
}
void display2 ( int *n )
{
    printf ( "%d ", *n ) ;
}
```

以下是输出...

```
55 65 75 56 78 78 90
```

在这里，向 display1() 传递的是数组元素的值，而向 display2() 传递的是数组元素的地址。由于一次只传递一个元素或其地址，因此该元素或其地址被收集在整型变量 m 或整型指针 n 中。由于 n 包含数组元素的地址，要打印出数组元素，我们使用“地址处的值”运算符 (*)。

## 指针与数组

为了了解指针与数组有什么关系，让我们先学习一些指针运算。考虑以下示例：

```
#include <stdio.h>
int main()
{
 int x = 3, *y;
 float j = 1.5, *y;
 struct k { int *i; };
 printf( "Value of i = %d\n", i );
 printf( "Value of j = %f\n", j );
 printf( "Value of k = %c\n", k );
 x = &i; y = &j; z = &k;
 printf( "Original address in x = %u\n", x );
 printf( "Original address in y = %u\n", y );
 printf( "Original address in z = %u\n", z );
 x++; y++; z++;
 printf( "New address in x = %u\n", x );
 printf( "New address in y = %u\n", y );
 printf( "New address in z = %u\n", z );
 return 0 ;
}
```

以下是程序的输出。

```
Value of i = 3
Value of j = 1.500000
Value of k = c
Original address in x = 65524
Original address in y = 65520
Original address in z = 65519
New address in x = 65528
New address in y = 65524
New address in z = 65520
```

观察输出的最后三行。65528 是 x 中原始地址加 4，65524 是 y 中原始地址加 4，65520 是 z 中原始地址加 1。之所以这样，是因为每次指针递增时，它都会指向其类型的紧邻下一个位置。因此，当整型指针 x 递增时，它指向当前位置之后四个位置的地址，因为 int 始终为 4 字节长（在 TC/TC++ 下，由于 int 为 2 字节长，x 中的新地址将是 65526）。同样，y 指向当前位置之后 4 个位置的地址，z 指向当前位置之后 1 个位置的地址。这是一个非常重要的结果，在将整个数组传递给函数时可以有效地使用它。

指针既可以递增，也可以递减，以指向早期位置。因此，可以对指针执行以下操作：

- (a) 将数字加到指针上。
- (b) 从指针中减去一个数字。
- (c) 一个指针减去另一个指针。
- (d) 比较两个指针变量。

下面给出的程序演示了这些操作。

```
#include <stdio.h>
int main( )
{
    int arr[] = { 10, 20, 30, 45, 67, 56, 74 } ;
    int i = 3 ;
    j = &i ;
    j = j + 9 ;    /* pointer plus number */
    k = &i ;
    k = k - 3 ;    /* pointer minus number */
    k = &arr[ 1 ] ;
    y = &arr[ 5 ] ;
    printf ( "%d\n", y - x ) ;
    j = &arr[ 4 ] ;
    k = ( arr + 4 ) ;
    if ( j == k )
        printf ( "The two pointers point to the same location\n" ) ;
    else
        printf ( "The two pointers point to different locations\n" ) ;
    return 0 ;
}
```

我们已经熟悉将数字加到指针上或从指针中减去数字的操作。这引出了第三个操作——指针相减。

x 和 y 已被声明为整型指针，分别保存数组第一个和第五个元素的地址。假设数组从位置 65502 开始，则 arr[1] 和 arr[5] 将分别位于位置 65506 和 65522，因为数组中的每个整数在内存中占用 4 字节。表达式 y - x 将打印值 4，因为 y 和 x 指向相隔 4 个整数的位置。

只要两个变量指向相同数据类型的对象，就可以比较指针变量。当两个指针变量都指向同一数组的元素时，这种比较很有用。比较可以测试相等或不等。此外，指针变量可以与零（通常表示为 NULL）进行比较。

除了上述 4 个操作外，不要对指针尝试任何其他操作……它们永远不会奏效。

## 使用指针访问数组元素

我们上面学习了以下两个事实：

- (a) 数组元素始终存储在连续的内存位置中。
- (b) 指针递增时始终指向其类型的下一个位置。

现在让我们将这两个事实相关联，并使用指针访问数组元素。

```
#include <stdio.h>
int main( )
{
    int num[ ] = { 24, 34, 12, 44, 56, 17 } ;
    int i, *j ;
    j = &num[ 0 ] ; /* j stores address of zeroth element */
    for ( i = 0 ; i <= 5 ; i++ )
    {
        printf ( "address = %u element = %d\n", j, *j ) ;
        j++ ; /* increment pointer to point to next location */
    }
}
```

该程序的输出如下：

```
address = 65512 element = 24
address = 65516 element = 34
address = 65520 element = 12
address = 65524 element = 44
address = 65528 element = 56
address = 65532 element = 17
```

要理解此输出，让我们先看看数组元素在内存中是如何排列的。如图 13.2 所示。

![](img/b89c7894022dcee44acd869c71d258b6_240_0.png)

图 13.2

在程序中，首先，我们使用语句将数组的基地址（第 0 个元素的地址）收集在变量 j 中，

```
j = &num[0] ; /* assigns address 65512 to j */
```

当我们第一次进入循环时，j 包含地址 65512，该地址处的值为 24。这些值使用以下语句打印，

```
printf ( "address = %u element = %d\n", j, *j ) ;
```

递增 j 后，它指向其类型的下一个内存位置（即位置 65516）。但是位置 65516 包含数组的第二个元素，因此当第二次执行 printf() 时，它会打印出数组的第二个元素及其地址（即 34 和 65516）……依此类推，直到数组的最后一个元素。

现在我们知道了如何使用下标和指针访问数组元素。显然，一个问题出现了：在什么情况下应该使用哪种方法？通过指针访问数组元素始终是



比通过下标访问它们更快。然而，从编程便利性的角度来看，我们应该遵循以下原则：

如果数组元素需要按固定顺序访问，例如从头到尾，或从尾到头，或每隔一个元素，或任何此类确定的逻辑，则应使用指针访问数组元素。

相反，如果访问元素没有固定逻辑，使用下标访问元素会更容易。

## 将数组传递给函数

我们已经知道如何将数组的单个元素或数组中单个元素的地址传递给函数。现在让我们看看如何将整个数组传递给函数。请考虑以下程序：

```c
/* Demonstration of passing an array to a function */
#include <stdio.h>
void display1( int * , int ) ;
void display2( int [], int ) ;
int main()
{
    int num[] = { 24, 34, 12, 44, 56, 17 } ;
    display1( &num[0], 6 ) ;
    display2( &num[0], 6 ) ;
    return 0 ;
}
void display1( int *j, int n )
{
    int i ;
    for ( i = 0 ; i <= n - 1 ; i++ )
    {
        printf( "element = %d\n", *j ) ;
        j++ ; /* increment pointer to point to next element */
    }
}
void display2( int j[], int n )
{
    int i ;
    for ( i = 0 ; i <= n - 1 ; i++ )
        printf( "element = %d\n", j[i] ) ;
}
```

在这里，第零个元素的地址和数组中的元素个数正在被传递给 display1() 函数。for 循环使用指针访问数组元素。请注意，必须传递数组中的元素总数，否则函数将不知道何时终止 for 循环。

相同的参数也正在被传递给 display2()。但它们以不同的形式接收

```c
void display2( int j[], int n )
```

在这里，尽管 j 仍然是一个整数指针，但数组表示法提供了使用表达式 j[i] 访问数组元素的便利，而无需对 j 执行任何指针运算。

请注意，第零个元素的地址（通常称为基地址）也可以通过仅传递数组名来传递。因此，以下两个函数调用是相同的：

```c
display1( &num[0], 6 );
display1( num, 6 );
```

## 真正的精髓

如果你已经掌握了数组元素在内存中的存储概念和指针运算，这里有一些真正值得深思的内容。再次考虑以下数组：

```c
int num[] = { 24, 34, 12, 44, 56, 17 };
```

我们知道，提及数组名时，我们会得到其基地址。因此，通过说 *num，我们就可以引用数组的第零个元素，即 24。可以轻松看出，*num 和 *( num + 0 ) 都引用 24。

同样，通过说 *( num + 1 )，我们可以引用数组的第一个元素，即 34。事实上，这就是 C 编译器在内部所做的。当我们说 num[i] 时，C 编译器在内部将其转换为 *( num + i )。这意味着以下所有表示法都是相同的：

```c
num[i]
*( num + i )
*( i + num )
i[ num ]
```

下面是一个程序来证明我的观点。

```c
/* Accessing array elements in different ways */
#include <stdio.h>
int main( )
{
    int num[ ] = { 24, 34, 12, 44, 56, 17 };
    int i ;
    for ( i = 0 ; i <= 5 ; i++ )
    {
        printf( "address = %u ", &num[i] ) ;
        printf( "element = %d %d %d %d \n", num[ i ] , *( num + i ) ,
        *( i + num ), i[num] ) ;
    }
    return 0 ;
}
```

该程序的输出将是：

```
address = 65512 element = 24 24 24 24
address = 65516 element = 34 34 34 34
address = 65520 element = 12 12 12 12
address = 65524 element = 44 44 44 44
address = 65528 element = 56 56 56 56
address = 65532 element = 17 17 17 17
```

## 灵活数组

在定义数组时，我们必须将其大小指定为正非零整数常量。不能使用变量。因此，以下声明是错误的：

```c
int max;
int arr[max ];
scanf( "%d", &max );
```

在编译期间，max 在 scanf() 中尚未提供值（我们在执行期间才有那个机会）。因此，编译器无法决定为数组分配多少空间。因此，它拒绝此声明。然而，以下声明有效：

```c
#define MAX 25
int arr[MAX ];
```

这是因为在预处理期间 MAX 被替换为 25。因此，编译器看到的声明是 int arr[25]，这是可以的。

有时，我们无法在编写程序时决定数组的大小。因此，我们必须将此推迟到执行时间。如果我们要在执行期间创建数组，就必须借助一个名为 malloc() 的函数。以下程序展示了如何使用它。

```c
#include <stdio.h>
void main( )
{
    int max = 10 ;
    printf( "Enter array size : " ) ;
    scanf( "%d", &max ) ;
    p = ( int * ) malloc( max * sizeof( int ) ) ;
    for ( i = 0 ; i <= max - 1 ; i++ )
    {
        p[ i ] = i ;
        printf( "%d ", p[ i ] ) ;
    }
    return 0 ;
}
```

向 malloc() 函数传递要在内存中分配的字节数。这样做后，它会分配字节并将分配块的基地址作为 void 指针返回。我们需要将 void 指针转换为 int 指针。此转换是必要的，因为无法对 void 指针执行操作。转换是使用类型转换操作完成的。在此操作中，目标类型应括在 ( ) 中。一旦此地址被赋给 p，就可以通过表达式 p[i] 将其用作普通数组。

![](img/b89c7894022dcee44acd869c71d258b6_244_0.png)

## 问题 13.1

编写一个程序，交换10个元素数组中奇数位置和偶数位置的元素。

### 程序

```c
/* Interchange adjacent elements of an array */
#include <stdio.h>
int main()
{
    int num[ ] = { 12, 4, 5, 1, 9, 13, 11, 19, 54, 34 };
    int i, t;
    for ( i = 0 ; i <= 9 ; i = i + 2 )
    {
        t = num [ i ] ;
        num [ i ] = num [ i + 1 ] ;
        num [ i + 1 ] = t ;
    }
    for ( i = 0 ; i <= 9 ; i++ )
        printf ( "%d\t", num [ i ] ) ;
    return 0 ;
}
```

### 输出

4 12 1 5 9 13 11 19 34 54

## 问题 13.2

编写一个程序，将5个整数元素数组的内容按逆序复制到另一个数组中。

### 程序

```c
/* Program to copy one array into another in reverse order */
#include <stdio.h>
int main()
{
    int arr1[ 5 ], arr2[ 5 ], i, j ;
    printf ( "\nEnter 5 elements of array:\n" ) ;
    for ( i = 0 ; i < 4 ; i++ )
        scanf ( "%d", &arr1[ i ] ) ;
    for ( i = 0, j = 4 ; i < 4 ; i++, j-- )
        arr2[ j ] = arr1[ i ] ;
    printf ( "\nElements in reverse order:\n" ) ;
    for(i = 0; i < 4; i++)
        printf ( "%d\n", arr2[i] );
    return 0;
}
```

### 输出

Enter 5 elements of array:
10 20 30 40 50
Elements in reverse order:
50 40 30 20 10

## 问题 13.3

一个数组包含10个整数。接收要在数组中搜索的数字作为输入。编写一个程序在数组中搜索此数字并显示它在数组中出现的次数。

### 程序

```c
/* Program to find a number and its frequency in array */
#include <stdio.h>
int main( )
{
    int num[ ] = { 7, 3, 5, 4, 6, 7, 2, 4, 6, 7 };
    int n, i, count ;
    printf ( "\nEnter an element to search: " );
    scanf ( "%d", &n );
    count = 0;
    for ( i = 0; i < 9 ; i++ )
    {
        if ( num[ i ] == n )
            count++;
    }
    printf ( "Number %d is found %d time(s) in the array\n", n, count );
    return 0;
}
```

### 输出

Enter an element to search: 7

## [A] 回答以下问题

- (a) 以下数组声明是否正确？
  `int a[25] ;`
  `int size = 10, b[ size ] ;`

- (b) 此表达式引用数组的哪个元素？
  `num[ 4 ]`

- (c) 这两个表达式中的 5 有什么区别？
  `int num[ 5 ] ;`
  `num[ 5 ] = 11 ;`

- (d) 如果在初始化数组时尝试放入过多值以至于超出数组大小，会发生什么？

- (e) 如果在初始化数组时放入的元素太少，会发生什么？

- (f) 如果给数组中下标超过数组大小的元素赋值，会发生什么？

- (g) 当将数组作为参数传递给函数时，实际传递的是什么？

- (h) 如果不初始化静态数组，元素将被设置为什么？

- (i) 如果 int s[ 5 ] 是一个一维整数数组，如何使用指针表示法引用数组中的第三个元素？

## [B] 尝试回答以下问题

- (a) 从键盘输入二十五个数字到数组中。编写一个程序来找出其中有多少个正数，多少个负数，多少个偶数和多少个奇数。

- (b) 如果数组 arr 包含 n 个元素，则编写一个程序来检查 arr[0] = arr[n-1]、arr[1] = arr[n-2] 等等。





(c) 使用指针编写一个程序，查找包含 25 个整数的数组中最小的数。

(d) 在一组 25 个数字上实现图 13.3 中所示的插入排序算法。

| 迭代 1 | 迭代 2 | 迭代 3 | 迭代 4 | 结果 |
|:---|:---|:---|:---|:---|
| 44 < | 33 | 33 < | 22 < | 0 11 |
| 33 | 44 | 44 | 33 | 1 22 |
| 55 | 55 | 55 | 44 | 2 33 |
| 22 | 22 | 22 | 55 | 3 44 |
| 11 | 11 | 11 | 11 | 4 55 |

(e) 编写一个程序，执行以下任务：

- 在 main( ) 中初始化一个包含 10 个元素的整数数组
- 将整个数组传递给函数 modify( )
- 在 modify( ) 中将数组的每个元素乘以 3
- 将控制权返回 main( )，并在 main( ) 中打印新数组元素

(f) 对以下样本数据集，计算标准差和均值。

-6, -12, 8, 13, 11, 6, 7, 2, -6, -9, -10, 11, 10, 9, 2

标准差的公式是

\(\sqrt{ \frac{ \sum (x_i - \bar{x})^2 }{ n } }\)

其中 $x_i$ 是数据项，$\bar{x}$ 是均值。

(g) 当已知三角形的两边及其夹角时，可根据正弦定理计算三角形面积。

Area = (1 / 2) ab sin ( angle )

给定以下 6 块三角形土地，编写程序计算它们的面积并确定哪块最大。

| 地块编号 | a | b | 角度 |
|:---|:---|:---|:---|
| 1 | 137.4 | 80.9 | 0.78 |
| 2 | 155.2 | 92.62 | 0.89 |
| 3 | 149.3 | 97.93 | 1.35 |
| 4 | 160.0 | 100.25 | 9.00 |
| 5 | 155.6 | 68.95 | 1.25 |
| 6 | 149.7 | 120.0 | 1.75 |

(h) 对以下 n 个数据点 (x, y) 集合，编写程序计算相关系数 r，公式如下

$r = \frac{\sum xy - \sum x \sum y}{\sqrt{[n \sum x^2 - (\sum x)^2][n \sum y^2 - (\sum y)^2]}}$

| x | y |
|:---|:---|
| 34.22 | 102.43 |
| 39.87 | 100.93 |
| 41.85 | 97.43 |
| 43.23 | 97.81 |
| 40.06 | 98.32 |
| 53.29 | 98.32 |
| 53.29 | 100.07 |
| 54.14 | 97.08 |
| 49.12 | 91.59 |
| 40.71 | 94.85 |
| 55.15 | 94.65 |

(i) 对以下给定的 (x, y) 点集，拟合一条直线 y = a + bx，其中

$a = \bar{y} - b\bar{x}$

$b = \frac{n \sum xy - \sum x \sum y}{[n \sum x^2 - (\sum x)^2]}$

| x | y |
|:---|:---|
| 3.0 | 1.5 |
| 4.5 | 2.0 |
| 5.5 | 3.5 |
| 6.5 | 5.0 |
| 7.5 | 6.0 |
| 8.5 | 7.5 |
| 8.0 | 9.0 |
| 9.0 | 10.5 |
| 9.5 | 12.0 |
| 10.0 | 14.0 |

(j) 通过键盘输入 10 个不同点的 X 和 Y 坐标。编写程序求最后一个点到第一个点的距离（相邻点之间距离之和）。

(k) 双端队列是一个有序元素集合，元素可以从任一端插入或检索。使用数组模拟字符双端队列及其操作：检索左端、检索右端、插入左端、插入右端。应指示双端队列已满或为空等异常情况。此模拟需要两个指针（即 left 和 right）。

## knp KnowMax

- 数组是一种一次可容纳超过 1 个值的变量
- 数组的两个基本属性：
  1) 相似性 - 所有数组元素彼此相似
  2) 邻接性 - 所有数组元素存储在相邻的内存位置
- 声明数组的 2 种方式：
  int ar[10 ]; /* 必须指定大小 */
  int num[] = { 23, 34, 54, 22, 33 }; /* 大小可选 */
- 数组元素始终从 0 开始计数。因此 ar[ 9 ] 是第 10 个元素
- 数组有存储类别。默认 - auto
- 数组元素可以被扫描或计算：
  scanf ( "%d %d %d", &ar[ 7 ], &ar[ 8 ], &ar[ 9 ] ) ;
  ar[ 5 ] = 3 + 7 % 2 ;
- 允许对数组元素进行算术运算：
  ar[ 6 ] = ar[ 1 ] + ar[ 3 ] / 16 ;
- 注意：数组边界检查是程序员的责任
- 逐个处理数组元素的典型方式：
  int arr[10] ;
  for (i = 0 ; i < 9 ; i++ )
  /* 处理 arr[i] */
- 获取数组第 0 个元素的地址，请使用：
  int arr[10] ; int *p ;
  p = arr ; /* 方法 1 */
  p = &arr[0] ; /* 方法 2 */
- 排序 = 将数组元素按升序/降序排列
- 冒泡排序 - 反复比较相邻元素
- 选择排序 - 将第 0 个元素与所有其他元素比较，第 1 个元素与其他元素比较，等等。
- 指针递增时，它始终指向其类型的下一个位置
  递增 float 指针时，它指向下一个 float，相距 4 字节
  递增 int 指针时，它指向下一个 int，相距 4 字节
  递增 char 指针时，它指向下一个 char，相距 1 字节
- 仅允许的指针运算：
  pointer + number -> pointer
  pointer - number -> pointer
  pointer - Pointer -> number
  pointer == pointer
- 使用指针访问数组元素的 5 种方式：
  - 建立一个保存数组基地址的指针：
    int arr[10] , *p ;
    p = arr ;
  - 在 for 循环中使用以下五种表达式之一：
    *p ; p++ ; 或
    *(p + i)   或   *(i + p)   或
    p[i]       或   i[p]
- 将数组传递给函数时，必须始终传递两样东西：
  i) 数组的基地址 2) 数组的大小
- 数组在程序执行期间既不能增长也不能缩小
- 我们不能使用 int arr[n] 声明数组，然后从键盘接收 n 的值
- 我们可以通过适当更改 MAX 的值来使数组大小灵活：
  #define MAX 20
  int arr[MAX] ;
- 要创建可变大小的数组，请使用以下方法：
  int *p ;
  p = (int *) malloc ( n * sizeof ( int ) ) ;
  然后要访问所有元素，可以使用 p[i]

# 14

### 多维数组

![](img/b89c7894022dcee44acd869c71d258b6_253_0.png)

> "数组越多，维度越多..."

多维个性总是令人印象深刻。多维数组也是如此。它们让你用很少的变量完成大量工作。本章将向你展示如何处理 2-D 数组及其其他“亲戚”...

## 目录

- 二维数组
  - 初始化 2-D 数组
  - 2-D 数组的内存映射
  - 指针与 2-D 数组
  - 数组指针
  - 将 2-D 数组传递给函数
- 指针数组
- 3-D 数组
- 程序
- 练习
- KanNotes

在上一章中，我们探讨了只有一个维度的数组。数组也可以有两个或更多维度。本章描述了如何在 C 语言中创建和操作多维数组。

## 二维数组

二维（2-D）数组也称为矩阵。让我们看看如何创建这个数组并处理它。下面是一个示例程序，它在矩阵中并排存储学生的学号和得分。

```c
#include <stdio.h>
main()
{
int stud[4][2];
int i, j;
for (i = 0; i <= 3; ++i)
{
printf("\nEnter roll no. and marks: ");
scanf("%d %d", &stud[i][0], &stud[i][1]);
}
for (i = 0; i <= 3; ++i)
printf("\n%d %d", stud[i][0], stud[i][1]);
return 0;
}
```

该程序分为两部分：第一部分通过一个 for 循环读入学号和分数的值，第二部分通过另一个循环打印出这些值。

请看第一个 for 循环中使用的 scanf() 语句：

```c
scanf("%d %d", &stud[i][0], &stud[i][1]);
```

在 stud[i][0] 和 stud[i][1] 中，变量 stud 的第一个下标是行号，对每个学生都会变化。第二个下标告诉我们在谈论两列中的哪一列——第 0 列包含学号，第 1 列包含分数。请记住，行和列的计数从零开始。因此，1234 存储在 stud[0][0] 中，56 存储在 stud[0][1] 中，以此类推。完整的数组排列如图 14.1 所示。

| | 第 0 列 | 第 1 列 |
|:---|:---|:---|
| 第 0 行 | 1234 | 56 |
| 第 1 行 | 1212 | 33 |
| 第 2 行 | 1434 | 80 |
| 第 3 行 | 1312 | 78 |

图 14.1

## 初始化 2-D 数组

我们如何初始化 2-D 数组？简单如下...

```c
int stud[ 4 ][ 2 ] = {
 { 1234, 56 }, { 1212, 33 }, { 1434, 80 }, { 1312, 78 }
};
```

或者这样也可以...

```c
int stud[ ][ 2 ] = { 1234, 56, 1212, 33, 1434, 80, 1312, 78 };
```

当然，可读性会相应降低。

在初始化 2-D 数组时，有必要提及第二个（列）维度，而第一个（行）维度是可选的。因此，以下声明完全可接受，

```c
int arr[ 2 ][ 3 ] = { 12, 34, 23, 45, 56, 45 };
```

```c
int arr[ ][ 3 ] = { 12, 34, 23, 45, 56, 45 };
```

而，

```c
int arr[ 2 ][ ] = { 12, 34, 23, 45, 56, 45 };
```

```c
int arr[ ][ ] = { 12, 34, 23, 45, 56, 45 };
```

永远无法工作。

## 2-D 数组的内存映射

图 14.1 中显示的数组排列仅在概念上是正确的。这是因为内存中不包含行和列。在内存中，



无论是一维数组还是二维数组，数组元素都存储在一个连续的链中。因此，二维数组在内存中实际排列如图 14.2 所示。由于空间有限，我将数组名改为 s。

| s[0][0] | s[0][1] | s[1][0] | s[1][1] | s[2][0] | s[2][1] | s[3][0] | s[3][1] |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1234 | 56 | 1212 | 33 | 1434 | 80 | 1312 | 78 |
| 65508 | 65512 | 65516 | 65520 | 65524 | 65528 | 65532 | 65536 |

图 14.2

我们可以轻松使用下标表示法引用第三个学生获得的分数，如下所示。

```
printf ( "Marks of third student = %d", s [ 2 ] [ 1 ] );
```

我们不能使用指针表示法引用同一个元素，就像我们在一维数组中所做的那样吗？答案是肯定的。只是过程稍微难以理解。所以，请继续阅读...

## 指针和二维数组

C 语言具有一种不同寻常但强大的能力——它可以将数组的部分视为数组。更具体地说，二维数组的每一行都可以看作是一个一维数组。

因此，声明，

```
int s[5][2];
```

可以被视为建立一个包含 5 个元素的数组，每个元素都是一个包含 2 个整数的一维数组。我们使用一个下标来引用一维数组的元素。同样，如果我们可以将 s 想象成一个一维数组，那么我们可以引用其第零个元素为 s [ 0 ]，下一个元素为 s [ 1 ]，依此类推。更具体地说，s [ 0 ] 给出第零个一维数组的地址，s [ 1 ] 给出第一个一维数组的地址，依此类推。以下程序可以证明这一点：

```
/* Demo: 2-D array is an array of arrays */
#include <stdio.h>
int main( )
{
    int s[ 4 ][ 2 ] = {
        { 1234, 56 }, { 1212, 33 }, { 1434, 80 }, { 1312, 78 }
    };

    int i;
    for ( i = 0; i < 3; i++ )
        printf( "Address of %d th 1-D array = %u\n", s, s[ i ] );
    return 0;
}
```

输出如下...

```
Address of 0 th 1-D array = 65508
Address of 1 th 1-D array = 65516
Address of 2 th 1-D array = 65524
Address of 3 th 1-D array = 65532
```

此输出与图 14.2 中显示的地址一致。每个一维数组比上一个开始位置多 8 字节。因此 s[ 0 ] 和 s[ 1 ] 将分别给出地址 65508 和 65516。

假设我们想使用指针引用元素 s[ 2 ][ 1 ]。我们知道 s[ 2 ] 将给出地址 65524，即第二个一维数组的地址。因此 ( s[ 2 ] + 1 ) 或 ( 65524 + 1 ) 将给出地址 65528。该地址处的值可以通过 *( s[ 2 ] + 1 ) 获得。我们在学习一维数组时已经知道 num[ i ] 与 *( num + i ) 相同。同样，*( s[ 2 ] + 1 ) 与 *( *( s + 2 ) + 1 ) 相同。因此，以下所有表达式都引用同一个元素：

```
s[ 2 ][ 1 ]
*( *( s + 2 ) + 1 )
```

使用这些概念，以下程序使用指针表示法打印二维数组的每个元素：

```
/* Pointer notation to access 2-D array elements */
#include <stdio.h>
int main( )
{
    int s[ 4 ][ 2 ] = {
        { 1234, 56 }, { 1212, 33 }, { 1434, 80 }, { 1312, 78 }
    };
    int i, j;
    for (i = 0; i <= 3; ++i)
        for (j = 0; j <= 3; ++j)
            printf("%d ", *(*(s + i) + j));
        printf("\n");
    return 0;
}
```

输出如下...

```
1234 56
1212 33
1434 80
1312 78
```

## 数组指针

如果我们可以有指向整数的指针、指向浮点数的指针、指向字符的指针，那么我们就不能有指向数组的指针吗？当然可以。以下程序展示了如何构建和使用它：

```
/* Usage of pointer to an array */
#include <stdio.h>
#include <conio.h>
int main()
{
    int s[4][2] = {
        { 1234, 56 }, { 1212, 33 }, { 1434, 80 }, { 1312, 78 }
    };
    int (*p)[2];
    int i, j, *pint;
    for (i = 0; i <= 3; ++i)
    {
        p = &s[i];
        printf(" \n");
        pint = (int *) p;
        printf(" \n");
        for (j = 0; j <= 1; ++j)
            printf(" %d ", *(pint + j));
    }
    return 0;
}
```

输出如下...

```
1234 56
1212 33
1434 80
1312 78
```

这里 p 是指向包含两个整数的数组的指针。请注意，p 声明中的括号是必要的。如果没有它们，p 将成为一个包含 2 个整数指针的数组。指针数组将在本章后面的章节中介绍。

在外层 for 循环中，每次我们都存储一个新一维数组的地址。因此，第一次循环时，p 将包含第零个一维数组的地址。然后将该地址赋给整数指针 pint。最后，在内层 for 循环中使用指针 pint，我们打印了 p 所指向的一维数组的各个元素。

但是，为什么我们要使用指向数组的指针来打印二维数组的元素呢？有没有什么情况能更好地体现其用途呢？当我们需要将二维数组传递给函数时，指向数组的指针非常有用。这将在下一节中讨论。

## 将二维数组传递给函数

以下程序展示了如何将二维数组传递给函数。

```
/* Passing 2-D array to a function */
#include <stdio.h>
void display ( int q[][4], int, int );
int main()
{
    int a[3][4] = {
        { 100, 101, 102, 103 },
        { 0, 1, 2, 3 },
        { 5, 6, 7, 8 }
    };
    display ( a, 3, 4 );
    return 0;
}
void display ( int q[][4], int row, int col )
{
    int i, j;
    for (i = 0; i < row; ++i)
    {
        for (j = 0; j < col; ++j)
            printf("%d ", *(*(q+i)+j));
        printf("\n");
    }
    printf("\n");
}
```

输出如下...

```
1 2 3 4
5 6 7 8
9 0 1 6
```

在 display() 函数中，我们将传递给它的二维数组的基地址收集在 q 中，其中 q 是指向包含 4 个整数的数组的指针。q 的声明如下：

```
int (*q)[4];
```

这与说 int ( * q)[ 4 ] 是相同的。使用 q[ ][ 4 ] 形式的唯一优势是，我们现在可以使用更熟悉的表达式 q[ i ][ j ] 来访问数组元素。

## 指针数组

就像可以有 int 数组或 float 数组一样，同样可以有指针数组。指针数组将是地址的集合。其中存在的地址可以是孤立变量的地址、数组元素的地址或任何其他地址。适用于普通数组的所有规则也适用于指针数组。我认为一个程序可以澄清这个概念。

```
#include <stdio.h>
int main( )
{
    int *arr[4]; /* array of integer pointers */
    int i = 31, j = 5, k = 19, l = 71, m;
    arr[ 0 ] = &i;
    arr[ 1 ] = &j;
    arr[ 2 ] = &k;
    for ( m = 0 ; m <= 3 ; m++ )
        printf ( "%d\n", * ( arr[m] ) );
    return 0 ;
}
```

图 14.3 显示了指针数组在内存中的内容和排列。如你所见，arr 包含孤立 int 变量 i、j、k 和 l 的地址。程序中的 for 循环获取 arr 中存在的地址并打印这些地址处的值。

![](img/b89c7894022dcee44acd869c71d258b6_262_0.png)

### 图 14.3

指针数组甚至可以包含其他数组元素的地址。以下程序将证明这一点：

```
#include <stdio.h>
int main()
{
    static int a[ ] = { 0, 1, 2, 3, 4 } ;
    int *p [ ] = { a, a + 1, a + 2, a + 3, a + 4 } ;
    printf ( "%u %u %d\n", p, *p, * ( *p ) ) ;
    return 0 ;
}
```

我将让你自己弄清楚这个程序的输出。

## 三维数组

我不会展示使用三维数组的编程示例。但是，一个初始化三维数组的示例将巩固你对数组的理解。

三维数组可以被视为数组的数组的数组。外层数组有三个元素，每个元素都是一个二维数组，包含四个一维数组，每个一维数组包含两个整数。图 14.4 可能会帮助你更好地可视化这种情况。

![](img/b89c7894022dcee44acd869c71d258b6_263_0.png)

图 14.4

再次记住，图 14.4 中显示的排列仅在概念上是正确的。在内存中，数组元素按线性存储，如图 14.5 所示。

| 0th 2-D Array | 1st 2-D Array | 2nd 2-D Array |
|---|---|---|
| 2 4 7 8 3 4 5 6 7 6 3 4 5 3 2 3 8 9 7 2 3 4 5 1 | | |
| 65478 | 65510 | 65542 |

你将如何引用上述数组中的元素 1？第一个下标应该是 [ 2 ]，因为该元素位于第三个二维数组中；第二个下标应该是 [ 3 ]，因为该元素位于二维数组的第四行；第三个下标应该是 [ 1 ]，因为该元素位于一维数组的第二个位置。因此，元素 1 可以称为 arr[ 2 ][ 3 ][ 1 ]。

请注意，即使对于三维数组，数组元素的计数也从零开始。我们也可以使用下面所示的指针表示法引用此元素。

![](img/b89c7894022dcee44acd869c71d258b6_264_0.png)

## 问题 14.1

编写一个程序，从 5 行 5 列的矩阵中选出最大的数字。

## 程序

```
/* Pick up largest number from 5 x 5 matrix */
#include <stdio.h>
int main( )
{
    int a[ 5 ][ 5 ] = {
        { 35, 1, 7, 8, 8 },
        { 16, 84, 96, 8, 8 },
        { 24, 48, 80, 22, 11 },
        { 14, 15, 17, 30, 10 },
        { 45, 3, 8, 8, 107 }
    };
    int i, j, big ;
```





big = a[ 0 ][ 0 ];
for ( i = 0 ; i < 4 ; i++ )
{
    for ( j = 0 ; j < 4 ; j++ )
    {
        if ( a[ i ][ j ] > big )
            big = a[ i ][ j ];
    }
}
printf ( "\nLargest number in the matrix is %d\n", big );
return 0 ;
}

### 输出

Largest number in the matrix is 89

## 问题 14.2

编写一个程序，获取 4 x 4 矩阵的转置。矩阵的转置是通过将每一行的元素与相应列的元素交换来获得的。

### 程序

```
/* Program to copy one array into another in reverse order */
#include <stdio.h>
int main( )
{
    int arr1[ 5 ], arr2[ 5 ], i, j;
    printf ( "\nEnter 5 elements of array:\n" );
    for ( i = 0 ; i < 4 ; i++ )
        scanf ( "%d", &arr1[ i ] );
    for ( i = 0, j = 4 ; i < 4 ; i++, j-- )
        arr2[ j ] = arr1[ i ];
    printf ( "\nElements in reverse order:\n" );
    for ( i = 0 ; i < 4 ; i++ )
        printf ( "%d\t", arr2[ i ] );
    return 0 ;
}
```

### 输出

原始矩阵：

```
1 2 2 1
7 5 4 1
1 -4 1 1
6 8 9 0
```

矩阵的转置为：

```
1 1 1 6
2 5 4 8
2 4 1 9
1 1 1 0
```

## [A] 以下程序的输出将是什么：

- (a)
  ```
  # include <stdio.h>
  int main()
  {
      int n [3] [3] = {
      {2, 4, 3}, {6, 8, 5}, {3, 5, 1}
      };
      printf ( "%d %d %d\n", *n, n [1] [1], n [2] [2] );
      return 0 ;
  }
  ```

- (b)
  ```
  # include <stdio.h>
  int main()
  {
      int n [3] [3] = {
      {2, 4, 3}, {6, 8, 5}, {3, 5, 1}
      };
      int i, *ptr ;
      ptr = &n [0] [0] ;
      for ( i = 0 ; i <= 8 ; i++ )
      printf ( "%d\n", * ( ptr + i ) ) ;
      return 0 ;
  }
  ```

```
# include <stdio.h>
int main()
{
    int n [3] [3] = {
        2, 4, 3, 6, 8, 5, 3, 5, 1
    };
    int i, j ;
    for (i = 0 ; i <= 2 ; i ++ )
        for (j = 0 ; j <= 2 ; j ++ )
            printf ( "%d %d\n", n [i] [j], * ( * ( n + i ) + j ) ) ;
    return 0 ;
}
```

## [B] 指出以下程序中的错误（如果有）：

```
# include <stdio.h>
int main()
{
    int twod [ ] [ ] = {
        2, 4, 6, 8
    };
    printf ( "%d\n", twod );
    return 0 ;
}
```

```
# include <stdio.h>
int main()
{
    int three [3] [ ] = {
        { 2, 4, 3 }, { 6, 8, 2 }, { 2, 3, 1 }
    };
    printf ( "%d\n", three [1] [1] ) ;
    return 0 ;
}
```

## [C] 尝试回答以下问题：

### (a) 你将如何初始化三维数组 threed [3] [2] [3]？你将如何引用该数组中的第一个和最后一个元素？

### (b) 根据以下程序片段进行匹配：

```
int i, j = 25 ;
int *pi, *pj = & j ;
```

/* more lines of program */
*pj = j + 5 ;
j = *pj + 5 ;
pj = pj ;
*pi = i + j ;

每个整数量占用 2 字节内存。变量 i 的值起始于（十六进制）地址 F9C，变量 j 的值起始于地址 F9E。将左侧量所表示的值与右侧进行匹配。

| 1. &i | a. 30 |
| --- | --- |
| 2. &j | b. F9E |
| 3. pj | c. 35 |
| 4. *pj | d. FA2 |
| 5. i | e. F9C |
| 6. pi | f. 67 |
| 7. *pi | g. unspecified |
| 8. ( pi + 2 ) | h. 65 |
| 9. (*pi + 2) | i. F9E |
| 10. * ( pi + 2 ) | j. F9E |
| | k. FA0 |
| | l. F9D |

### (c) 根据以下程序片段进行匹配：

```
int x[3][5] = {
    { 1, 2, 3, 4, 5 },
    { 6, 7, 8, 9, 10 },
    { 11, 12, 13, 14, 15 }
    }*n = &x;
```

| 1. *(*(x+2)+1) | a. 9 |
| --- | --- |
| 2. *(*x+2)+5 | b. 13 |
| 3. *(*[x+1]) | c. 4 |
| 4. *(*(x)+2)+1 | d. 3 |
| 5. * (*(x+1)+3) | e. 2 |
| 6. *n | f. 12 |
| 7. *(n +2) | g. 14 |
| 8. (*(n +3)+1 | h. 7 |
| 9. *(n+5)+1 | i. 1 |
| 10. ++*n | j. 8 |
| | k. 5 |
| | l. 10 |
| | m. 6 |

### (d) 根据以下程序片段进行匹配：

```
unsigned int arr[3][3] = {
 {2, 4, 6}, {9, 1, 10}, {16, 64, 5}
 };
```

| 1. **arr | a. 64 |
| --- | --- |
| 2. **arr < *(*arr + 2) | b. 18 |
| 3. *(arr + 2) / (*(*arr + 1) > **arr ) | c. 6 |
| 4. *(arr[1] + 1) \| arr[1][2] | d. 3 |
| 5. *(arr[0]) \| *(arr[2]) | e. 0 |
| 6. arr[1][1] < arr[0][1] | f. 16 |
| 7. arr[2][1] && arr[2][0] | g. 1 |
| 8. arr[2][2][1] && arr[0][1][0] | h. 11 |
| 9. arr[0][1] ^ arr[0][2] | i. 20 |
| 10. +**arr + -arr[1][1] | j. 2 |
| | k. 5 |
| | l. 4 |

- (e) 编写一个程序来判断方阵是否为对称矩阵。
- (f) 编写一个程序来相加两个 6 x 6 矩阵。
- (g) 编写一个程序来相乘任意两个 3 x 3 矩阵。
- (h) 给定一个数组 p[ 5 ]，编写一个函数将其循环左移两位。因此，如果原始数组为 { 15, 30, 28, 19, 61 }，则移位后将变为 { 28, 19, 61, 15, 30 }。对一个 4 x 5 矩阵调用此函数，并使其行左移。

## Kips Korner

- 二维数组是若干个一维数组的集合
- 如果二维数组在声明的同一位置进行初始化，则提及列维度是可选的
- 二维数组在内存中按行优先方式线性布局，即一行接一行
- 给定二维数组 int a[4][5];
  - a[2][3] == *a[2] + 3 == *(* (a + 2) + 3)
- int *p[4] ; - p 是 4 个整数指针的数组。p 的大小 = 16 字节
- int (*p)[4] ; - p 是指向包含 4 个整数的数组的指针。p 的大小 = 4 字节
- 二维数组的典型应用：
  - 所有矩阵和行列式运算
- 游戏中二维数组的应用：
  - 国际象棋、飞行棋、蛇梯棋、脑力宝、任何其他棋盘游戏
- 三维数组是若干个二维数组的集合
- 三维数组的大小是其所有元素大小之和
- 以下表达式引用第 2 个二维数组中第 1 行第 3 列的元素：
  - a[2][1][3]
  - * (a[2][1] + 3)
  - * (* (a[2] + 1) + 3)
  - * (* (* (a + 2) + 1) + 3)
- 对于三维数组：
  - a, *a, **a 将给出地址
  - ***a 将给出 a[0][0][0] 处的整数

# 15 字符串

![](img/b89c7894022dcee44acd869c71d258b6_271_0.png)

> > "操纵字符串..."

就像整数数组是若干整数的集合一样，字符数组是若干字符的集合。嗯，差不多。字符数组末尾存在的 0 使其与众不同。这个 0 有什么重要性，为什么它很重要，它提供了什么便利？嗯，本章包含所有这些答案以及更多内容...

## 目录

- 什么是字符串
- 关于字符串的更多内容
- 指针与字符串
- 标准库字符串函数
  - strlen()
  - strcpy()
  - strcat()
  - strcmp()
- 程序
- 练习
- KanNotes

在上一章中，我们学习了如何定义各种大小和维度的数组，如何初始化它们，如何将它们传递给函数等。有了这些知识，我们就可以处理字符串了，简单来说，字符串是一种特殊的数组。

### 什么是字符串？

就像一组整数可以存储在整数数组中一样，一组字符也可以存储在字符数组中。字符串是一个以空字符（'\0'）结尾的一维字符数组。例如，

```
char name[] = { 'H', 'A', 'E', 'S', 'L', 'E', 'R', '\0' };
```

'\0' 被称为空字符。请注意 `'\0'` 和 `'0'` 不相同。`'\0'` 的 ASCII 值为 0，而 `'0'` 的 ASCII 值为 48。图 15.1 显示了字符串在内存中的存储方式。请注意，字符串的元素存储在连续的内存位置中。

| H | A | E | S | L | E | R | \0 |
|---|---|---|---|---|---|---|---|
| 65518 | 65519 | 65520 | 65521 | 65522 | 65523 | 65524 | 65525 |

图 15.1

终止空字符 ('\0') 很重要，因为这是处理字符串的函数知道字符串在哪里结束的唯一方式。事实上，一个不以 '\0' 结尾的字符串不真正是一个字符串，而仅仅是一组字符。

C 承认你会非常频繁地使用字符串，因此提供了一种初始化字符串的快捷方式。例如，上面使用的字符串也可以这样初始化，

```
char name[] = "HAESLER";
```

请注意，在此声明中不需要 '\0'。C 会自动插入空字符。

### 关于字符串的更多内容

我们可以利用字符串末尾存在的 '\0' 在访问其元素时获得优势，如下所示：



```c
/* Program to demonstrate printing of a string */
#include <stdio.h>
int main()
{
    char name[] = "Klinsman";
    i = 0;
    while (name[i] != '\0')
    {
        printf("%c", name[i]);
        i++;
    }
    printf("\n");
    return 0;
}
```

以下是输出...

Klinsman

没什么大不了的。我们已初始化一个字符串，并使用 while 循环打印其元素。但与在 while 循环中将 i 从 0 改为 7 不同，我们一直打印字符串中的字符，直到遇到 '\0' 为止。

这里是同一程序的另一个版本；该版本使用指针来访问数组元素。

```c
#include <stdio.h>
int main()
{
    char name[] = "Klinsman";
    char *ptr;
    ptr = name; /* store base address of string */
    while (*ptr != '\0')
    {
        printf("%c", *ptr);
        ptr++;
    }
    printf("\n");
    return 0;
}
```

与整型数组一样，提及数组名即可获取数组的基址（即第零个元素的地址）。该基址存储在变量 ptr 中。一旦在 ptr 中获得基址，*ptr 将产生该地址处的值，并通过以下方式立即打印：

```c
printf("%c", *ptr);
```

然后，ptr 递增以指向字符串中的下一个字符。这源于两个事实：数组元素存储在连续内存位置中；递增指针时，它将指向其类型的紧邻下一位置。此过程持续进行，直到 ptr 指向字符串中的最后一个字符，即 '\0'。

实际上，字符数组元素的访问方式与整型数组元素完全相同。因此，以下所有表示法都引用同一个元素：

```c
name[i]
*(name + i)
*(i + name)
i[name]
```

虽然有很多方法（如上所示）来引用字符数组的元素，但很少使用其中任何一种。这是因为 printf() 函数有一种简单优雅的方法来完成此操作，如下所示。请注意，printf() 不会打印 '\0'。

```c
char name[] = "Kishore";
printf("%s", name);
```

printf() 中使用的 %s 是用于打印字符串的格式说明符。相同的说明符也可用于从键盘接收字符串，如下所示。

```c
char name[25];
printf("Enter your name: ");
scanf("%s", name);
```

使用 scanf() 输入字符串时，必须注意两点：

- (a) 字符串长度不应超过字符数组的维度。这是因为 C 编译器不对数组执行边界检查。因此，如果你不小心越界，存在覆盖重要内容的风险。
- (b) scanf() 无法接收多单词字符串。因此，诸如 ‘Debashish Roy’ 之类的名称将不可接受。绕过此限制的方法是使用 gets() 函数。gets() 函数及其对应函数 puts() 的用法如下所示。

```c
#include <stdio.h>
int main()
{
    char name[25];
    printf("Enter your full name: ");
    gets(name);
    puts("Hello ");
    puts(name);
    return 0;
}
```

以下是输出...

```c
Enter your full name: Debashish Roy
Debashish Roy
```

程序和输出不言自明，唯一需要注意的是，puts() 一次只能显示一个字符串（因此上述程序中使用了两个 puts()）。另外，在显示字符串时，与 printf() 不同，puts() 会将光标移至下一行。虽然 gets() 一次只能接收一个字符串，但 gets() 的优点在于它可以接收多单词字符串。

如果我们愿意费点周折，可以通过以下方式让 scanf() 接收多单词字符串：

```c
char name[25];
printf("Enter your full name ");
scanf("%[^\n]s", name);
```

这里，[%^n] 表示 scanf() 将继续向 name[] 接收字符，直到遇到 \n。虽然可行，但这并不是调用函数的最佳方式，你会同意的。

## 指针与字符串

假设我们想要存储 “Hello”。我们可以将其存储在字符串中，也可以请求 C 编译器将其存储在内存的某个位置，并将字符串的地址赋给一个 char 指针。如下所示。

```c
char str1[] = "Hello";
char *p = "Hello";
```

这两种形式的使用存在微妙差别。

在这里，str1 充当指向字符串的常量指针，而 p 充当指向常量字符串的指针。因此，观察哪些操作对它们是允许的，哪些是不允许的：

```c
str1 = "Adieu"; /* error, constant pointer cannot change */
str1 = str2; /* error, constant pointer cannot change */
str1++; /* error, constant pointer cannot change */
*str1 = 'Z'; /* works, because string is not constant */
p = "Adieu"; /* works, because pointer is not constant */
p = s; /* works, because pointer is not constant */
p++; /* works, because pointer is not constant */
*p = 'M'; /* error, because string is constant */
```

关键字 const 也可用于 int、float 等类型的普通变量，如下所示：

```c
const float pi = 3.14;
```

## 标准库字符串函数

每个 C 编译器都提供一大套有用的字符串处理库函数。图 15.2 列出了更常用的函数及其用途。

| Function | Use |
| :--- | :--- |
| strlen | 查找字符串长度 |
| strlwr | 将字符串转换为小写 |
| strupr | 将字符串转换为大写 |
| strcat | 将一个字符串追加到另一个字符串末尾 |
| strncat | 将一个字符串的前 n 个字符追加到另一个字符串末尾 |
| strcpy | 将一个字符串复制到另一个字符串 |
| strncpy | 将一个字符串的前 n 个字符复制到另一个字符串 |
| strcmp | 比较两个字符串 |
| strncmp | 比较两个字符串的前 n 个字符 |
| strcmpi | 忽略大小写比较两个字符串 |
| stricmp | 不区分大小写比较两个字符串（与 strcmpi 相同） |
| strnicmp | 不区分大小写比较两个字符串的前 n 个字符 |
| strdup | 复制一个字符串 |
| strchr | 查找字符串中给定字符的第一次出现 |
| strrchr | 查找字符串中给定字符的最后一次出现 |
| strstr | 查找另一个字符串中给定字符串的第一次出现 |
| strset | 将字符串的所有字符设置为给定字符 |
| strnset | 将字符串的前 n 个字符设置为给定字符 |
| strrev | 反转字符串 |

### 图 15.2

从图 15.2 给出的列表中，我们将讨论 strlen()、strcpy()、strcat() 和 strcmp() 函数，因为这些函数非常常用。这也将说明库函数通常如何处理字符串。让我们逐一研究这些函数。

### strlen()

此函数计算字符串中存在的字符数量。其用法在以下程序中说明：

```c
#include <stdio.h>
#include <string.h>
int main()
{
   char arr[] = "Bamboozled";
   int len1, len2;
   len1 = strlen("Bamboozled");
   len2 = strlen("Humpty Dumpty");
   printf("string = %s length = %d\n", arr, len1);
   printf("string = %s length = %d\n", "Humpty Dumpty", len2);
   return 0;
}
```

### 输出如下...

```c
string = Bamboozled length = 10
string = Humpty Dumpty length = 13
```

请注意，在调用 strlen() 函数时，我们传递的是字符串的基址。该函数返回字符串的长度。在计算长度时，它不计算 '\0'。

我们能否编写一个模仿标准库函数 strlen() 的 xstrlen() 函数？让我们试一下...

```c
/* A look-alike of the function strlen() */
#include <stdio.h>
int xstrlen(char *);
int main()
{
    char arr[] = "Bamboozled";
    int len1, len2;
    len1 = xstrlen(arr);
    len2 = xstrlen("Humpty Dumpty");
    printf("string = %s length = %d\n", arr, len1);
    printf("string = %s length = %d\n", "Humpty Dumpty", len2);
    return 0;
}
int xstrlen(char *s)
{
    int length = 0;
    while (*s != '\0')
    {
        length++;
    }
    return (length);
}
```





输出将是...

```
string = Bamboozled length = 10
string = Humpty Dumpty length = 15
```

xstrlen() 函数非常简单。它所做的就是不断计数字符，直到到达字符串的末尾，即直到 '\0'。

## strcpy( )

该函数将一个字符串的内容复制到另一个字符串中。应将目标字符串和源字符串的基地址提供给此函数。以下是 strcpy( ) 的示例...

```
#include <stdio.h>
...
int main( )
{
    char source[ ] = "Sayonara", target[ 20 ] ;
    strcpy( target, source ) ;
    printf( "source string = %s\n", source ) ;
    printf( "target string = %s\n", target ) ;
    return 0 ;
}
```

以下是输出...

```
source string = Sayonara
target string = Sayonara
```

提供基地址后，strcpy( ) 会将源字符串中的字符不断复制到目标字符串中，直到遇到源字符串的末尾 ('\0')。我们有责任确保目标字符串的大小足够，能够容纳被复制进去的字符串。因此，字符串是一段一段、一个字符一个字符地被复制到另一个字符串中。这没有捷径。现在，让我们尝试通过我们自己的字符串复制函数（我们将其命名为 xstrcpy( )）来模仿 strcpy( )。

```
#include <stdio.h>
void xstrcpy( char *, char * ) ;
int main( )
{
    char source[ ] = "Sayonara", target[ 20 ] ;
    xstrcpy( target, source ) ;
    printf("Enter source string :"); scanf("%s", source);
    printf("Enter target string :"); scanf("%s", target);
    return 0;
}
void xstrcpy( char *t, char *s )
{
while ( *t != '\0' )
t++;
while ( *t++ = *s++ );
}
```

程序的输出将是...

```
source string = Kayonara
target string = Sayonara
```

请注意，将整个源字符串复制到目标字符串后，有必要在目标字符串中放置一个 '\0' 来标记其末尾。

如果你查看 strcpy() 标准库函数的原型，它是这样的...

```
strcpy( char *t, const char *s );
```

在我们的 xstrcpy( ) 版本中没有使用 const 关键字，但函数仍然工作正常。那么 const 限定符有什么必要呢？

如果在 xstrcpy( ) 的 while 循环之前添加以下行，会发生什么？

```
*s = '\0';
```

这将把源字符串改为 "Kayonara"。我们可以通过以下方式更改定义，确保源字符串在 xstrcpy( ) 中甚至不会意外更改：

```
void xstrcpy ( char *t, const char *s )
{
/* copying code */
}
```

通过将 char *s 声明为 const，我们声明源字符串应保持不变（不应更改）。它还提醒阅读程序清单的任何人，该变量不打算更改。

## strcat()

该函数将源字符串连接到目标字符串的末尾。例如，"Bombay" 和 "Nagpur" 连接后将生成字符串 "BombayNagpur"。以下是 strcat( ) 的示例。

```
#include <stdio.h>
#include <string.h>
int main( )
{
    char source[ ] = "Folks!" , target[ 30 ] = "Hello" ;
    strcat ( target, source ) ;
    printf ( "source string = %s\n", source ) ;
    printf ( "target string = %s\n", target ) ;
    return 0 ;
}
```

以下是输出...

```
source string = Folks!
target string = HelloFolks!
```

请注意，目标字符串已足够大，可以容纳最终字符串。我留给你开发你自己的 xstrcat( )，参考 xstrlen( ) 和 xstrcpy( ) 的思路。

## strcmp()

该函数比较两个字符串，以确定它们是否相同或不同。两个字符串逐字符比较，直到出现不匹配或到达两个字符串的末尾，以先发生者为准。如果两个字符串相同，strcmp( ) 返回零。如果不同，它返回第一对不匹配字符的 ASCII 值之差。以下是使用 strcmp( ) 的程序。

```
#include <stdio.h>
#include <string.h>
main()
{
    ...
    printf(...)
    return 0;
}
```

以下是输出...

```
0 -4 32
```

在第一次调用 strcmp() 时，两个字符串相同——"Jerry" 和 "Jerry"——strcmp() 返回的值为零。在第二次调用中，"Jerry" 的第一个字符与 "Ferry" 的第一个字符不匹配，结果为 4，这是 'J' 的 ASCII 值与 'F' 的 ASCII 值之差。在第三次调用 strcmp() 时，"Jerry" 与 "Jerry boy" 不匹配，因为 "Jerry" 末尾的空字符与 "Jerry boy" 中的空格不匹配。返回的值为 -32，即空字符的值减去空格的 ASCII 值，也就是 '\0' 减去 ' '，等于 -32。

不匹配的精确值很少让我们关心。我们通常只想知道第一个字符串是否在字母顺序上位于第二个字符串之前。如果是，则返回负值；如果不是，则返回正值。尝试在用户定义的函数 xstrcmp() 中实现此逻辑。

![](img/b89c7894022dcee44acd869c71d258b6_283_0.png)

## 问题 15.1

编写一个程序，从指定位置提取给定字符串的一部分。例如，如果字符串是 "Working with strings is fun"，则从位置 3 开始提取 4 个字符，程序应返回字符串 "king"。

### 程序

```
/* To extract a substring from a string */
/* #include <stdio.h> */
#include <stdio.h>
/* #include <string.h> */
#include <string.h>
int main( )
{
    char str[ 20 ], news[ 20 ] ;
    char *s, *t ;
    int pos, n, i ;
    printf( "\nEnter a string: " ) ;
    scanf( "%s", str ) ;
    printf( "Enter position and no. of characters to extract: " ) ;
    scanf( "%d %d", &pos, &n ) ;
    s = str ;
    t = news ;
    if ( pos < 0 || pos > strlen( str ) )
    {
        printf( "Improper position value" ) ;
        exit( 1 ) ;
    }
    if ( n < 0 )
        n = 0 ;
    if ( n > strlen( str ) )
        n = n - strlen( str ) - 1 ;
    for ( i = 0 ; i < n ; i++ )
    {
        *t = *s ;
        s++ ;
        t++ ;
    }
    *t = '\0' ;
    printf( "The substring is: %s\n", news ) ;
    return 0 ;
}
```

### 输出

请输入字符串：Nagpur
请输入位置和要提取的字符数：3 10
子字符串是：pur

## 问题 15.2

编写一个程序，将类似 "124" 的字符串转换为整数 124。

### 程序

```
/* To convert a string to an integer */
/* #include <stdio.h> */
int main( )
{
    char str[ 6 ] ;
    int num = 0, i ;
    printf( "Enter a string containing a number: " ) ;
    scanf( " %s", str ) ;
    for ( i = 0 ; str [ i ] != '\0' ; ++i )
    {
        if ( str [ i ] >= 48 && str [ i ] <= 57 )
            num = num * 10 + ( str [ i ] - 48 ) ;
        else
        {
            printf( "Not a valid string\n" ) ;
            return 1 ;
        }
    }
    printf( "The number is: %d\n", num ) ;
    return 0 ;
}
```

### 输出

请输入包含数字的字符串：237
数字是：237

## 问题 15.3

编写一个程序，生成并打印阶数 0 到 5 的斐波那契单词。如果 f(0) = "a"，f(1) = "b"，f(2) = "ba"，f(3) = "bab"，f(4) = "babba"，等等。

### 程序

```
/* Generate Fibonacci words of order 0 through 5 */
#include <stdio.h>
#include <string.h>
int main( )
{
    char str[ 50 ] ;
    char lastbutoneterm[ 50 ] = "A" ;
    char lastterm[ 50 ] = "B" ;
    int i ;
    for ( i = 1 ; i <= 5 ; i++ )
    {
        strcpy ( str, lastterm ) ;
        strcat ( str, lastbutoneterm ) ;
        printf ( "%s\n", str ) ;
        strcpy ( lastbutoneterm, lastterm ) ;
        strcpy ( lastterm, str ) ;
    }
    return 0 ;
}
```

### 输出

BA
BAB
BABB
BABBAB
BABBABABBABBA

![](img/b89c7894022dcee44acd869c71d258b6_286_0.png)

### [A] 以下程序的输出将是什么：

```
(a) # include <stdio.h>
int main( )
{
    char c[2] = "A" ;
    printf ( "%c\n", c[0] ) ;
    printf ( "%s\n", c ) ;
```





return 0 ;
}

```c
#include <stdio.h>
int main()
{
    char s[] = "Get organized! Learn C!!" ;
    printf ( "%s\n", &s[ 2 ] ) ;
    printf ( "%s\n", s ) ;
    printf ( "%s\n", &s ) ;
    printf ( "%c\n", s[ 2 ] ) ;
    return 0 ;
}
```

```c
#include <stdio.h>
int main()
{
    char s[] = "No two viruses work similarly" ;
    int i = 0 ;
    while ( s[ i ] != 0 )
    {
        printf ( " %c %c\n", s[ i ], *( s + i ) ) ;
        printf ( " %c %c\n", i[ s ], *( i + s ) ) ;
        i++ ;
    }
    return 0 ;
}
```

```c
#include <stdio.h>
int main()
{
    char str1[] = { 'H', 'e', 'l', 'l', 'o', '\0' } ;
    char str2[] = "Hello" ;
    printf ( "%s\n", str1 ) ;
    printf ( "%s\n", str2 ) ;
    return 0 ;
}
```

```c
#include <stdio.h>
int main( )
{
    printf ( 5 + "Good Morning " ) ;
    printf ( "%c\n", "abcdefgh"[ 4 ] ) ;
}
```

return 0 ;
}

```c
#include <stdio.h>
int main()
{
printf ( "%d %d %d\n", sizeof ( '3' ), sizeof ( "3" ), sizeof ( 3 ) ) ;
return 0 ;
}
```

### [B] 填空题：

- (a) "A" 是一个 ________ 而 'A' 是一个 ________。
- (b) 字符串由一个 ________ 字符终止。
- (c) 数组 char name[ 10 ] 最多可包含 ________ 个字符。
- (d) 数组元素始终存储在 ________ 内存位置中。

### [C] 尝试以下问题：

(a) 如果将字符串 "Alice in wonder land" 输入到以下 scanf( ) 语句中，数组 str1、str2、str3 和 str4 的内容将是什么？
scanf ( "%s%s%s%s", str1, str2, str3, str4 ) ;

(b) 为唯一标识一本书，使用 10 位 ISBN（国际标准书号）。最右边的数字是校验码。该数字根据其他 9 位数字确定，条件是 d1 + 2d2 + 3d3 + ... + 10d10 必须是 11 的倍数（其中 di 表示从右数第 i 位数字）。校验码 d1 可以是 0 到 10 之间的任何值：ISBN 惯例是使用值 X 表示 10。编写一个程序，接收一个 10 位整数，计算校验码，并报告 ISBN 号是否正确。

(c) 信用卡号通常是一个 16 位数字。有效的信用卡号将满足下面用虚拟信用卡号—4567 1234 5678 9129 解释的规则。从最右边的倒数第二位数字开始，将每隔一位数字乘以 2。

```
4 5 6 7 1 2 3 4 5 6 7 8 9 1 2 9
8 12 2 6 10 14 18 4
```

然后对任何大于 10 的数字减去 9。这样我们得到：

```
8 3 2 6 1 5 9 4
```

将它们全部相加得到 38。

将所有其他数字（5、7、2、4、6、8、1、9）相加得到 42。

38 和 42 的和是 80。因为 80 能被 10 整除，所以信用卡号有效。

编写一个程序，接收一个信用卡号，并使用上述规则检查该信用卡号是否有效。

![](img/b89c7894022dcee44acd869c71d258b6_289_0.png)

- 字符串是以 '\0' 结尾的字符数组。'\0' 被称为字符串终止符。
- 其他数组不以 '\0' 结尾。
- ASCII 值：'0' = 48 '\0' = 0
- 输出字符串的方式：
  - char name[] = "Sanjay";
  - printf ("%s\n", name);
  - puts ( name );
- 输入字符串的方式：
  - char name[ 30 ];
  - scanf ( "%s", name );
  - gets ( name );
- 接收多词字符串：
  - scanf ( "%[^\n]s", name ); /* ^ means from beginning, \n means up to end */
  - gets ( name );
- 接收城市名优先使用 scanf()，接收姓名和姓氏优先使用 gets()
- 3 = 整数   3.0 = 双精度浮点数

- '3' = 字符   "3" = 以 '\0' 结尾的字符串
- 处理字符串的标准方式：
  ```c
  char str[] = "Blah blah blah" ; char *p ;
  p = str ;
  while ( *p != '\0' )
  {
      /* process current character given by *p */
      p++ ;
  }
  ```
- printf( "Hello") ; - 将字符串的基地址传递给 printf( )
- 有用的字符串函数：
  - int l = strlen ( str ) ; /* returns length of string str */
  - strcpy ( target, source ) ; /* copies source string to target string*/
  - strcat ( target, source ) ; /* appends source at the end of target*/
  - int l = strcmp ( str1, str2 ) ; /* returns 0 if strings are equal,
                                      nonzero if they are unequal */
  - strupr ( str ) ; /* converts string str to uppercase */
  - strlwr ( str ) ; /* converts string str to lowercase */
  - toupper ( ch ) ; /* converts character ch to uppercase */
  - tolower ( ch ) ; /* converts character ch to lowercase */
- #include <string.h> 用于库字符串函数的原型
- char p[] = "Nagpur" ;
  p 是指向字符串的常量指针
  p 不可更改
  Nagpur 可更改
- char *p = "Nagpur" ;
  p 是指向常量字符串的指针
  p 可更改
  Nagpur 不可更改

# 16

## 处理多个字符串

![](img/b89c7894022dcee44acd869c71d258b6_291_0.png)

> “更多木偶，更多字符串...”

与其创建多个整数数组，不如创建一个二维整数数组。与其创建多个字符数组，不如创建一个二维字符数组。嗯，别这么做。为什么？继续阅读，本章将提供答案...

### C 内容

- 字符二维数组
- 字符串指针数组
- 字符串指针数组的局限性
- 程序
- 练习
- KanNotes

在上一章中，我们学习了如何处理单个字符串。但通常我们需要处理一组字符串，而不是孤立的字符串。本章讨论了如何有效地处理此类情况。

### 字符二维数组

在第 14 章中，我们看到了几个二维整数数组的示例。现在让我们看一个类似的实体，但处理的是字符。我们的示例程序要求你输入姓名。当你这样做时，它会将你的姓名与主列表进行比对，以查看你是否有资格进入宫殿。以下是该程序...

```c
#include <stdio.h>
#include <string.h>
int main( )
{
    char masterlist[ 6 ][ 20 ] = {
        "akshay", "parag", "raman",
        "srinivas", "gopal", "rajesh"
    };

    int i ;
    char yourname[ 20 ] ;
    printf ( "Enter your name " ) ;
    scanf ( "%s", yourname ) ;
    for ( i = 0 ; i <= 5 ; i++ )
    {
        if ( strcmp ( &masterlist[ i ][ 0 ], yourname ) == 0 )
        {
            printf ( "Welcome, you can enter the palace\n" ) ;
            return 0 ;
        }
    }

    printf ( "Sorry, you are a trespasser" ) ;
    return 0 ;
}
```

以下是该程序两次示例运行的输出...

```
Enter your name dinesh
Sorry, you are a trespasser
Enter your name raman
Welcome, you can enter the palace
```

注意二维字符数组是如何初始化的。第一个下标给出数组中的名称数量，而第二个下标给出数组中每个项目的长度。

与其初始化名称，如果这些名称是从键盘提供的，程序段将如下所示...

```
for ( i = 0 ; i <= 5 ; i++ )
    scanf ( "%s", &masterlist[i][ 0 ] ) ;
```

在使用 strcmp( ) 比较字符串时，字符串的地址被传递给它。如果两个字符串匹配，strcmp( ) 将返回值 0，否则将返回非零值。

名称将如图 16.1 所示存储在内存中。请注意，每个字符串都以 '\0' 结尾。如您所见，这种排列方式与二维数值数组类似。

![](img/b89c7894022dcee44acd869c71d258b6_294_0.png)

图 16.1

这里，65454、65474 等是连续名称的基地址。如图 16.1 所示，有些名称并不占用为其保留的所有字节。例如，尽管为存储名称 "akshay" 保留了 20 个字节，但它只占用 7 个字节。因此，13 个字节被浪费了。同样，对于每个名称，都存在一定量的浪费。可以使用“字符串指针数组”来避免这种情况。

### 字符串指针数组

如我们所知，指针变量始终包含一个地址。因此，如果我们构建一个指针数组，它将包含多个地址。以下代码片段展示了如何使用指针数组存储名称。





在此声明中，names[] 是指针数组。它包含不同名称的基地址。如图 16.2 所示。

![](img/b89c7894022dcee44acd869c71d258b6_295_0.png)

图 16.2

在字符二维数组中，字符串占用 120 字节。相比之下，在指针数组中，字符串仅占用 41 字节，数组占用 24 字节——总共 65 字节。因此净节省了 55 字节。节省相当可观，你同意吧。

使用指针数组存储字符串的另一个优点是它允许轻松操作字符串。以下程序演示了这一点。第一个程序使用字符二维数组存储名称，而第二个程序使用指向字符串的指针数组。两个程序的目的非常简单。我们想交换名称“raman”和“srinivas”的位置。

```c
/* Exchanging names using & Array of pointers */
#include <stdio.h>
main( )
{
   char *names[ ] = { "akshay", "parag", "raman",
                      "srinivas", "gopal", "rajesh" };
   int i ;
   char t ;
   printf ( "Original: %s %s\n", &names[ 2 ][ 0 ], &names[ 3 ][ 0 ] ) ;
   for ( i = 0 ; i <= 19 ; i++ )
   {
       t = names[ 2 ][ i ] ;
       names[ 2 ][ i ] = names[ 3 ][ i ] ;
       names[ 3 ][ i ] = t ;
   }
   printf ( "New: %s %s\n", &names[ 2 ][ 0 ], &names[ 3 ][ 0 ] ) ;
   return 0 ;
}
```

以下是输出...

Original: raman srinivas
New: srinivas raman

请注意，在此程序中，要交换名称，我们需要交换两个名称的对应字符。实际上，交换两个名称需要 20 次交换。

让我们看看，使用指向字符串的指针数组是否可以减少交换次数。以下是程序...

```c
#include <stdio.h>
int main( )
{
    char *names[ ] = {
        "akshay", "parag", "raman",
        "srinivas", "gopal", "rajesh"
    };
    char *temp ;
    printf ( "Original: %s %s\n", names[ 2 ], names[ 3 ] ) ;
    temp = names[ 2 ] ;
    names[ 2 ] = names[ 3 ] ;
    names[ 3 ] = temp ;
    printf ( "New: %s %s\n", names[ 2 ], names[ 3 ] ) ;
    return 0 ;
}
```

以下是输出...

Original: raman srinivas
New: srinivas raman

输出与之前的程序相同。在此程序中，交换名称时，我们只是交换了指针数组中存储的地址。因此，只需进行一次交换，我们就能互换名称。这使得字符串处理非常方便。

因此，从内存使用效率和编程便利性的角度来看，指向字符串的指针数组无疑优于字符二维数组。

## 指向字符串的指针数组的局限性

要在字符二维数组中设置字符串，我们可以在声明时对其进行初始化，或使用 scanf() 函数接收字符串。与此不同，使用指向字符串的指针数组时，只能在声明期间初始化。因此，以下代码永远无法工作：

```c
char *name[ 6 ] ;
scanf( "%s", name[ 0 ] );
```

在此声明数组时，它包含垃圾地址。将其中一个垃圾地址发送到 scanf() 是不正确的。

为克服这一困难，我们应先使用 scanf() 在字符串中接收一个名称。然后使用 malloc() 分配容纳该名称所需的空间，并将名称复制到该空间中。如下所示。

```c
char *name[ 6 ], *str[ 50 ] ;
int i = 0 ;
char *p ;
scanf( "%s", str ) ;
while ( strcmp( str, "\0" ) )
{
    len = strlen( str ) ;
    p = ( char * ) malloc( len + 1 ) ;   /* +1 for accommodating '\0' */
    strcpy( p, str ) ;
    name[ i++ ] = p ;
}
```

malloc() 是用于在内存中分配空间的标准库函数。我们必须将要分配的字节数传递给 malloc()。它返回所分配内存块的基地址。返回的地址类型为 void *。void * 表示一个指针，它是合法地址，但不是 char、int 或任何其他数据类型的地址。因此，它已使用 C 语言特性（称为强制类型转换）转换为 char *。强制类型转换将在第 22 章中详细讨论。malloc() 的原型已在头文件 'stdlib.h' 中声明。

但为什么我们不使用数组来分配内存？这是因为使用数组时，我们必须在编写程序时确定数组的大小。此外，程序执行期间无法增加或减少数组大小。换句话说，使用数组时会发生静态内存分配。与此不同，使用 malloc()，我们可以在执行期间动态分配内存。传递给 malloc() 的参数可以是一个在执行期间值可变的变量。

此解决方案在性能上有所损失，因为对于通过键盘接收的每个名称，我们都需要分配内存，然后复制字符串。

![](img/b89c7894022dcee44acd869c71d258b6_298_0.png)

## 问题 16.1

编写一个程序，使用指向字符串的指针数组存储若干字符串。接收一个字符串并检查它是否存在于数组中。

### 程序

```c
/* Search a string in an array */
#include <stdio.h>
#include <string.h>
int main( )
{
    char *str[ ] = {
        "We will teach you how to...",
        "Move a mountain", "Level a building",
        "Erase the past", "Make a million",
        "...all through C!"
    };
    char str1[ 20 ], *p ;
    int i ;
    printf( "\nEnter string to be searched: " ) ;
    scanf ( "%s", str1 );
    p = NULL ;
    for ( i = 0 ; i < 6 ; i++ )
    {
        if ( strcmp ( str1, str[i] ) == 0 )
        {
            p = str[i];
            break ;
        }
    }
    if ( p != NULL )
    {
        printf ( "%s found in the array", str1 );
        return 0 ;
    }
    printf ( "%s not found in the array", str1 );
    return 0 ;
}
```

### 输出

Enter string to be searched: Million
Million not found in the array

## 问题 16.2

编写一个程序，按字母顺序对使用指向字符串的指针数组存储的一组名称进行排序。

### 程序

```c
/* Sort strings alphabetically */
#include <stdio.h>
#include <string.h>
int main()
{
    char *str[] = {
        "Rajesh", "Ashish", "Milind",
        "Pushkar", "Akash"
    };
    char *t ;
    int i, j ;
    for ( i = 0 ; i < 5 ; i++ )
    {
        for ( j = i + 1 ; j < 5 ; j++ )
        {
            if ( strcmp ( str[i], str[j] ) > 0 )
            {
                t = str[i];
                str[i] = str[j];
                str[j] = t;
            }
        }
    }
    for ( i = 0 ; i < 5 ; i++ )
        printf ( "%s\t", str[i] ) ;
    return 0 ;
}
```

### 输出

Akash Ashish Milind Pushkar Rajesh

## 问题 16.3

编写一个程序，反转存储在指向字符串的指针数组中的字符串：

### 程序

```c
/* Reverse strings stored in an array of pointers */
#include <stdio.h>
#include <string.h>
void xstrrev ( char *ss ) ;
int main( )
{
    char str[][ 35 ] = {
        "To ere is human...",
        "But to really mess things up...",
        "One needs to know C !!"
    } ;
    int i ;
    for ( i = 0 ; i < 2 ; i++ )
    {
        xstrrev ( str[i] ) ;
        printf ( "%s\n", str[i] ) ;
    }
    return 0 ;
}
```

```c
void absorb ( char *t )
{
    int i, j ;
    char *temp ;
    i = strlen ( t ) ;
    temp = t ;
    t = t + i - 1 ;
    for ( i = 0 ; i <= j ; i++ )
    {
        temp = *t ; *t = *j ; *temp ;
        j-- ;
    }
}
```

### 输出

...sum of ... of ...
...put ... from ... of ...
...C ... of ... end ...

![](img/b89c7894022dcee44acd869c71d258b6_301_0.png)

## [A] 回答以下问题：

- (a) 以下指向字符串的指针数组在内存中将占用多少字节？如果将相同的字符串存储在二维字符数组中，将需要多少字节？

```c
char *mess[] = {
    "Hammer and tongs", "Tooth and nail",
    "Spit and polish", "You and C"
};
```

- (b) 编写一个程序，从句子中删除所有元音。假设句子长度不超过 80 个字符。

- (c) 编写一个程序，读取一行并从中删除所有单词 'the' 的出现。

- (d) 编写一个程序，接受一组个人姓名，并将名和中间名缩写为首字母。





(e) 编写一个程序，统计一行文本中任意两个连续元音字母出现的次数。例如，在下列句子中：“Please read this application and give me gratuity” 这样的出现有 ea、ea、ui。

(f) 编写一个程序，接收一个整数（长度不超过九位数字），并将该数字以单词形式打印出来。例如，如果输入的数字是 12342，则输出应为 Twelve Thousand Three Hundred Forty Two。

![](img/b89c7894022dcee44acd869c71d258b6_302_0.png)

- 处理多个相关字符串的 2 种方法：
  - 1) 使用字符串的二维数组
  - 2) 使用指向字符串的指针数组

- 使用字符串二维数组的优缺点：
  优点：
  - 使用 2 个 for 循环和表达式 str[i][j] 易于处理
  缺点：
  - 导致宝贵内存空间的浪费
  - 导致数组元素处理繁琐

- 使用指向字符串的指针数组的优缺点：
  优点：
  - 易于处理
  - 节省空间
  缺点：
  - 无法更改字符串。它们在数组中的相对位置可以更改
  - 无法轻松从键盘接收字符串。可以通过为每个字符串使用 malloc() 分配空间，然后将 malloc() 返回的地址赋给数组元素来实现

# 17 结构体

![](img/b89c7894022dcee44acd869c71d258b6_303_0.png)

> "应对异构世界 ..."

想象一个铁路预订系统。其中的姓名、年龄、性别、地址、行程距离、出发站和目的站等数据各不相同。如何将这些不同类型的数据保存在一起？嗯，本章有答案...

### 目录

- 为何使用结构体
- 结构体数组
- 结构体的复杂之处
  - 结构体声明
  - 结构体元素的存储
  - 结构体元素的复制
  - 嵌套结构体
  - 传递结构体元素 / 结构体变量
  - 结构体元素的对齐
- 结构体的用途
- 程序
- 练习
- KanNotes

语言提供数组和字符串来让我们处理相似数据。但现实世界的数据通常各不相同。例如，一本书是标题、作者、出版社、页数、出版日期等项目的集合。为了处理此类数据，C 提供了一种称为“结构体”的数据类型，这是本章的主题。

### 为何使用结构体？

假设我们希望在内存中存储 3 本书的姓名（字符串）、价格（浮点数）和页数（整数）。为此，我们可以采用以下方法：

- (a) 构建 3 个数组，分别存储姓名、价格和页数。
- (b) 使用结构体变量。

让我们逐一考察这两种方法。为了编程方便，假设书名的长度为单个字符。以下是使用数组的程序。

```c
# include <stdio.h>
int main( )
{
    char name[ 3 ] ;
    float price[ 3 ] ;
    int pages[ 3 ], i ;
    printf( "Enter names, prices and no. of pages of 3 books\n" );
    for ( i = 0 ; i <= 2 ; ++i )
        scanf( "%c %f %d", &name[ i ], &price[ i ], &pages[ i ] ) ;
    printf( "And this is what you entered\n" );
    for ( i = 0 ; i <= 2 ; ++i )
        printf( "%c %f %d\n", name[ i ], price[ i ], pages[ i ] ) ;
    return 0 ;
}
```

以下是示例运行...

```
Enter names, prices and no. of pages of 3 books
A 100.00 354
C 256.50 682
F 233.70 512
And this is what you entered
A 100.000000 354
C 256.500000 682
```

虽然这种方法可行，但有以下局限性：

- (a) 它掩盖了我们正在处理与单个实体（即书）相关的特征这一事实。
- (b) 如果我们希望存储与书更多相关的项目（出版社、出版日期等），则需要创建更多数组。

可以通过采用第二种方法——使用一种称为结构体的特殊数据类型——来克服这些局限性。它允许我们将许多相似/不同的数据类型组合在一起。以下示例说明了这种数据类型的用法：

```c
# include <stdio.h>
int main( )
{
    struct book
    {
        char name ; float price ; int pages ;
    };
    struct book b1, b2, b3 ;
    printf( "Enter names, prices & no. of pages of 3 books\n" ) ;
    scanf( "%c %f %d", &b1.name, &b1.price, &b1.pages ) ;
    scanf( "%c %f %d", &b2.name, &b2.price, &b2.pages ) ;
    scanf( "%c %f %d", &b3.name, &b3.price, &b3.pages ) ;
    printf( "And this is what you entered\n" ) ;
    printf( "%c %f %d\n", b1.name, b1.price, b1.pages ) ;
    printf( "%c %f %d\n", b2.name, b2.price, b2.pages ) ;
    printf( "%c %f %d\n", b3.name, b3.price, b3.pages ) ;
    return 0 ;
}
```

以下是输出...

```
Enter names, prices and no. of pages of 3 books
A 100.00 354
C 256.50 682
F 233.70 512
And this is what you entered
A 100.000000 354
C 256.500000 682
F 233.700000 512
```

程序以声明一个名为 struct book 的用户定义数据类型开始，包含 3 个结构体元素——姓名、价格和页数。然后我们定义了 3 个类型为 struct book 的结构体变量 b1、b2、b3。这些变量中的每一个都包含一个名为 name 的字符变量、一个名为 price 的浮点变量和一个名为 pages 的整数变量。

然后我们使用 scanf() 向这些变量接收值，并使用 printf() 将其打印出来。请注意，要访问结构体变量的每个元素，我们使用了点（.）运算符，如 b1.name、b1.price 和 b1.pages。

你会同意，与之前使用数组的方法相比，这种第二种方法更好，因为它将书的不同但相关的特征（姓名、价格、页数）保持在一起。

### 结构体数组

在上面使用的第二种方法中，如果书的数量增加，我们不应该创建更多像 b4、b5、b6 等变量，而应该创建一个结构体数组，如以下程序所示：

```c
/* Usage of an array of structures */
#include <stdio.h>
void linkfloat( );
main( )
{
    struct book
    {
        char name ; float price ; int pages
    };
    struct book b[10] ;
    int i ;
    for ( i = 0 ; i < 10 ; i ++ )
    {
        printf( "Enter name, price and pages\n" ) ;
        scanf( "%c %f %d", &b[ i ].name, &b[ i ].price, &b[ i ].pages ) ;
        while ( getchar() != '\n' )
        ;
    }
    for ( i = 0 ; i < 10 ; i ++ )
    printf( "%c %f %d\n", b[ i ].name, b[ i ].price, b[ i ].pages ) ;
    return 0 ;
}

void linkfloat( );
...
```

请注意结构体数组的声明方式...

```
struct book b[10];
```

这个数组在内存中为 10 个类型为 struct book 的结构体提供空间。因此，通过使用一个数组，我们可以处理许多书，每本书都有许多数据项。

要引用第零本书的价格，我们使用 b[ 0 ].price，要引用第一本书的价格，我们使用 b[ 1 ].price，以此类推。

当我们向 enter() 提供第一条记录时，输入的值被分配给不同的结构体元素，但我们敲击的回车键仍留在键盘缓冲区中。如果我们不处理它，下一次对 scanf() 的调用就会获取这个回车并继续。为了防止这种情况发生，我们必须清空键盘缓冲区。这就是 scanf() 后面的 while 循环所实现的。有些教材可能使用 fflush ( stdin ) 代替 while 循环来达到相同的效果。但这不是清除输入缓冲区的可移植方式，可能无法与所有编译器一起使用。

如果我们不定义 linkfloat() 函数，某些 C 编译器可能会出现错误 "Floating-Point Formats Not Linked"。我们如何强制链接格式？这就是 linkfloat() 函数的用武之地。它强制将浮点仿真器链接到应用程序中。不需要调用此函数；我们只需要在程序中定义它即可。

### 结构体的复杂之处

我们现在知道如何声明结构体、如何创建结构体变量、如何创建结构体数组以及如何访问结构体元素。是时候探索结构体的复杂之处了。

#### 结构体声明

声明结构体不会在内存中保留任何空间。它所做的只是定义结构体的“形式”。





我们可以像下面所示，在一个语句中结合结构体类型的声明和结构体变量的定义。这样做时，提及结构体名称是可选的。

```
struct {
char name[10]; float price; int pages;
} b1, b2, b3;
```

与基本变量、指针、数组和字符串一样，结构体变量也可以在声明处进行初始化。所使用的格式与初始化数组的格式非常相似。

```
struct book
{
char name[10]; float price; int pages;
};
struct book b1 = {"Basic", 130.00, 550};
struct book b2 = {"Physics", 150.80, 800};
struct book b3 = {0};
```

如果将结构体变量初始化为值 { 0 }，则其所有元素都将设置为值 0，如上述 b3 所示。这是初始化结构体变量的一种便捷方式。如果没有这种方式，我们将需要将每个单独的元素初始化为值 0。

通常，结构体类型声明出现在源代码文件的顶部，在定义任何变量或函数之前。在非常大的程序中，它们被放在单独的头文件中，并且该文件会被 #include 到我们希望使用该结构体类型的程序中。

## 结构体元素的存储

结构体元素始终存储在连续的内存位置中。以下程序将说明这一点：

```
/* Memory map of structure elements */
#include <stdio.h>
int main()
{
struct book
{
char name ; float price ; int pages ;
};
struct book b1 = { 'B', 130.00, 550 } ;
printf( "Address of name = %u\n", &b1.name ) ;
printf( "Address of price = %u\n", &b1.price ) ;
printf( "Address of pages = %u\n", &b1.pages ) ;
return 0 ;
}
```

程序的输出如下...

名称的地址 = 65518
价格的地址 = 65519
页数的地址 = 65523

实际上，结构体元素在内存中的存储方式如图 17.1 所示。

![](img/b89c7894022dcee44acd869c71d258b6_310_0.png)

图 17.1

在结构体数组中，数组的所有元素都存储在相邻的内存位置中。

## 结构体元素的复制

结构体元素可以逐个复制，也可以一次性全部复制。以下示例展示了这两种方法：

```
# include <stdio.h>
# include <string.h>
int main( )
{
    struct employee
    {
        char name[ 10 ] ; int age ; float salary ;
    } ;
    struct employee e1 = { "Sanjay", 30, 5500.50 } ;
    struct employee e2, e3 ;
    /* piece-meal copying */
    strcpy( e2.name, e1.name ) ; /* e2.name = e1.name is wrong */
    e2.age = e1.age ;
    e2.salary = e1.salary ;
    /* copying all elements at one go */
    printf ( "%s %d %f\n", e1.name, e1.age, e1.salary ) ;
    printf ( "%s %d %f\n", e2.name, e2.age, e2.salary ) ;
    printf ( "%s %d %f\n", e3.name, e3.age, e3.salary ) ;
    return 0 ;
}
```

程序的输出将是...

```
Sanjay 30 5500.500000
Sanjay 30 5500.500000
Sanjay 30 5500.500000
```

如果要复制所有元素，则首选一次性全部复制；而如果我们只想复制其中一些元素，则需要采用逐个复制的方法。

## 嵌套结构体

一个结构体可以嵌套在另一个结构体中。利用此功能，可以创建复杂的数据类型。以下程序展示了嵌套结构体的工作原理：

```
#include <stdio.h>
int main( )
{
struct address
{
char phone[ 15 ] ; char city[ 25 ] ; int pin ;
};
struct emp
{
char name[ 25 ] ; struct address a ;
};
struct emp e = { "jeru", "531046", "nagpur", 10 };
printf ( "name = %s phone = %s\n", e.name, e.a.phone );
printf ( "city = %s pin = %d\n", e.a.city, e.a.pin );
return 0 ;
}
```

以下是输出...

```
name = jeru phone = 531046
city = nagpur pin = 10
```

请注意访问作为另一结构体一部分的结构体元素所使用的方法。为此，点运算符被使用了两次，如表达式 e.a.pin 或 e.a.city 所示。

嵌套结构体出奇地自描述，例如：

```
maruti.engine.bolt.large.qty
```

这清楚地表明，我们指的是适用于马鲁蒂汽车发动机的大型螺栓的数量。

## 传递结构体元素 / 结构体变量

我们可以将单个结构体元素或整个结构体变量传递给函数，如以下程序所示：

```
/* Passing individual structure elements */
# include <stdio.h>
struct book
{
    char name[ 25 ] ; char author[ 25 ] ; int pages ;
};
void display1 ( char * , char * , int ) ;
void display2 ( struct book ) ;
void display3 ( struct book * ) ;
int main( )
{
    struct book b1 = { "Let us C", "YPK", 643 } ;
    display1 ( b1.name, b1.author, b1.pages ) ;
    display2 ( b1 ) ;
    display3 ( &b1 ) ;
    return 0 ;
}
void display1 ( char *n, char *a, int pg )
{
    printf ( "%s %s %d\n", n, a, pg ) ;
}
void display2 ( struct book b )
{
    printf( "%s %s %d\n", b.name, b.author, b.pages );
}
void display3 ( struct book *pb )
{
    printf( "%s %s %d\n", pb->name, pb->author, pb->pages );
}
```

以下是输出...

```
Let us C YPK 643
Let us C YPK 643
Let us C YPK 643
```

请注意，在结构体声明中，name 和 author 是数组。因此，当我们使用以下方式调用 display1() 时，

```
display1( b1.name, b1.author, b1.pages );
```

我们传递了数组 name 和 author 的基地址，但传递的是 pages 中存储的值。因此，这是一种混合调用——既是引用传递，也是值传递。display1() 随后打印这两个字符串和整数。

结构体变量 b1 已按值传递给 display2()，按引用传递给 display3()。传递给 display2() 的 b1 被收集在类型为 struct book 的变量 b 中。同样，传递给 display3() 的 b1 的地址被收集在“结构指针”或“指向结构的指针” pb 中。（参见图 17.2）。

![](img/b89c7894022dcee44acd869c71d258b6_313_0.png)

图 17.2

由于 display2() 和 display3() 都需要 struct book，因此它已被全局声明。display2() 使用 '.' 运算符访问并打印 b 的元素。

请仔细观察，`printf()` 在 `display3()` 中是如何用于打印结构体元素的。我们不能使用 `pb.name` 或 `pb.pages`，因为 `pb` 不是结构体变量，而是指向结构体的指针。在这种情况下，C 提供了一个运算符 `->` 来引用结构体元素。请记住，在 `->` 运算符的左侧，必须始终是一个指向结构体的指针。

## 结构体元素的对齐

请考虑以下代码片段：

```
struct emp
{
   ...
}
struct emp e ;
printf ( " %u %u %u\n", &e.a, &e.ch, &e.s ) ;
```

如果使用 TC/TC++ 编译器运行此程序，我们得到的地址为：

```
65518 65520 65521
```

如预期，在内存中，char 紧随 int 之后开始，float 紧随 char 之后开始。

然而，如果使用 Visual Studio 编译器运行同一程序，输出将变为：

```
1245044 1245048 1245052
```

从该输出可以看出，float 并未存储在 char 之后的紧邻位置。实际上，char 之后有三个字节的空洞。让我们了解此原因。

Visual Studio 是一个 32 位编译器，面向生成针对 32 位微处理器的代码。该微处理器的架构使其能够比其他任何地址更快地获取位于四的倍数地址处的数据。因此，编译器将结构体的每个元素对齐到四的倍数地址。因此，char 和 float 之间有三个空洞。

然而，某些程序需要对数据放置的内存区域进行精确控制。例如，假设我们希望将引导扇区（硬盘上的第一个扇区）的内容读入结构体。为此，结构体元素的字节排列必须与磁盘引导扇区中各个字段的排列匹配。#pragma pack 指令提供了一种满足此要求的方法。该指令指定结构体成员的打包对齐方式。该 pragma 在遇到 pragma 后的第一个结构体声明处生效。

Visual Studio 编译器支持此功能，而 Turbo C/C++ 不支持。以下代码展示了如何使用此指令：

```
# pragma pack(1)
struct temp
{
    int a; char ch; float f;
};
# pragma pack()
struct temp e;
printf( "%d %d %d %d", &e.a, &e.ch, &e, &e.f );
```

这里，#pragma pack ( 1 ) 允许每个结构体元素从 1 字节边界开始，如以下程序的输出所示。

1245049 1110049 1245049

## 结构体的用途

结构体在数据库管理中非常有用，用于维护组织中员工、图书馆中书籍、商店中物品、公司中财务会计交易等数据。它们还用于许多其他目的，例如：

- (a) 更改光标大小
- (b) 清除屏幕内容
- (c) 将光标放置在屏幕上的适当位置
- (d) 在屏幕上绘制任何图形形状
- (e) 从键盘接收按键
- (f) 检查计算机的内存大小
- (g) 找出连接到计算机的设备列表
- (h) 格式化磁盘
- (i) 从目录中隐藏文件
- (j) 显示磁盘的目录
- (k) 将输出发送到打印机
- (l) 与鼠标交互





这无疑是一个非常令人印象深刻的列表！至少足够让你意识到结构作为一种数据类型有多么重要，如果你打算编程上述任何应用程序，就必须彻底掌握它。

![](img/b89c7894022dcee44acd869c71d258b6_316_0.png)

## 问题 17.1

栈是一种数据结构，其中新元素的添加或现有元素的删除总是在同一端进行，该端称为栈的'栈顶'（top）。编写一个程序，使用链表实现栈。

### 程序

```c
/* Implementation of stack using a linked list */
# include <stdio.h>
# include <stdlib.h>
struct node
{
    int data ; struct node *link ;
};

void push ( struct node **s, int item ) ;
int pop ( struct node **s ) ;
int main( )
{
    struct node *top ;
    int t, i, item ;
    top = NULL ;
    push ( &top, 45 ) ; push ( &top, 28 ) ;
    push ( &top, 63 ) ; push ( &top, 55 ) ;
    item = pop ( &top ) ;
    printf ("Popped : %d\n", item ) ;
    item = pop ( &top ) ;
    printf ("Popped : %d\n", item ) ;
    return 0 ;
}
void push ( struct node **s, int item )
{
    struct node *q ;
    q = ( struct node * ) malloc ( sizeof ( struct node ) ) ;
    q->data = item ;
    q->link = *s ;
    *s = q ;
}

int pop ( struct node **s )
{
    int item ;
    struct node *q ;
    if ( *s == NULL )
        printf ( "\nStack is empty\n" ) ;
    else
    {
        q = *s ;
        item = q -> data ;
        *s = q -> link ;
        free ( q ) ;
        return ( item ) ;
    }
}
```

### 输出

- 弹出：55
- 弹出：63

## 问题 17.2

在名为队列的数据结构中，新元素的添加在一端进行（称为队列的'队尾'（rear）），而删除在另一端进行（称为队列的'队首'（front））。编写一个程序，使用链表实现队列。

### 程序

```c
/* Implementation of a queue using linked list */
# include <stdio.h>
# include <stdlib.h>
struct queue
{
    int item ; struct queue *link ;
};
struct queue *rear, *front ;

void add ( int item);
int del_queue( );
int main()
{
    int item ;
    rear = front = NULL ;
    add ( 10 ) ; add ( 20 ) ; add ( 30 ) ;
    add ( 40 ) ; add ( 50 ) ; add ( 60 ) ;
    item = del_queue( ) ;
    printf ( "Deleted Item = %d\n", item ) ;
    item = del_queue( ) ;
    printf ( "Deleted Item = %d\n", item ) ;
    return 0 ;
}

void add ( int item )
{
    struct queue *q = ( struct queue * ) malloc ( sizeof ( struct queue ) ) ;
    q -> item = item ;
    q -> link = NULL ;
    if ( rear == NULL )
    {
        rear = q ; front = q ;
    }
    else
    {
        q -> link = rear ; rear = q ;
    }
}

int del_queue( )
{
    int item ;
    struct queue *q = rear ;
    if ( front == NULL )
    {
        printf ( "Queue is empty\n" ) ;
        return -1 ;
    }
    else
    {
        if ( front == rear )
        {
            item = front -> item ;
            front = rear = NULL ;
            free ( q ) ;
            return ( item ) ;
        }
        else
        {
            while ( q -> link -> link != NULL )
                q = q -> link ;
            item = q -> link -> item ;
            free ( q -> link ) ;
            front = q ;
            q -> link = NULL ;
        }
    }
    return item ;
}
```

### 输出

- 已删除项目：10
- 已删除项目：20

## 练习

### [A] 回答以下问题：

- (a) 给定语句，
  maruti.engine.bolts = 25 ;
  以下哪项为正确？
  - 1. 结构 bolts 嵌套在结构 engine 中
  - 2. 结构 engine 嵌套在结构 maruti 中
  - 3. 结构 maruti 嵌套在结构 engine 中
  - 4. 结构 maruti 嵌套在结构 bolts 中

- (b) struct time
  {
  int hours ; int minutes ; int seconds ;
  }t;
  struct time *pt ;
  pt = &t ;

参考上述声明，以下哪项正确引用 seconds：
- 1. pt.seconds
- 2. pt -> seconds
- 3. time.seconds
- 4. time->seconds

### 10) 尝试回答以下问题：

- (a) 创建一个名为 student 的结构，可包含以下数据：
  学号、姓名、系所、课程、入学年份
  假设学院学生不超过 450 人。
  - (1) 编写一个函数，打印在特定年份入学的所有学生的姓名。
  - (2) 编写一个函数，打印函数接收到学号的学生的数据。

- (b) 创建一个可包含银行客户数据的结构。需存储的数据为账号、姓名、账户余额。假设银行最多 200 名客户。
  - (1) 编写一个函数，打印每位余额低于 100 卢比的客户的账号和姓名。
  - (2) 如果客户请求取款或存款，表单包含以下字段：
    - 账号、金额、代码（1 表示存款，0 表示取款）
    - 编写一个函数，如果取款导致余额低于 100 卢比，则打印消息 "The balance is insufficient for the specified withdrawal"。

- (c) 一家汽车公司为发动机零件编有从 AA0 到 FF9 的序列号。零件的其他特性包括制造年份、材料和制造数量。
  - (1) 创建一个结构以存储零件的相关信息。
  - (2) 编写一个程序，检索序列号在 BB1 到 CC6 之间的零件信息。

- (d) 一条记录包含板球运动员的姓名、年龄、参加的测试赛场数以及每场测试赛的平均得分。创建一个结构数组以存储 20 名此类板球运动员的记录，然后编写一个程序读取这些记录并按平均得分升序排列。使用 qsort( ) 标准库函数。

- (e) 存在一个名为 **员工** 的结构，用于保存员工代码、姓名和入职日期等信息。编写一个程序创建结构数组并输入一些数据。然后要求用户输入当前日期。显示任职时间大于等于 3 年的员工姓名。

- (f) 创建一个名为 **图书馆** 的结构，用于保存入馆号、书名、作者姓名、图书价格以及指示图书是否已借出的标志。编写一个菜单驱动程序来实现图书馆的工作。菜单选项应为：
  - 1. 添加图书信息
  - 2. 显示图书信息
  - 3. 列出指定作者的所有图书
  - 4. 列出指定图书的书名
  - 5. 列出图书馆中的图书数量
  - 6. 按入馆号顺序列出图书
  - 7. 退出

- (g) 编写一个函数来比较两个给定的日期。存储日期时使用包含三个成员（即日、月、年）的结构。如果日期相等，函数应返回 0，否则应返回 1。

![](img/b89c7894022dcee44acd869c71d258b6_321_0.png)

结构是存储在相邻位置的通常不相同元素的集合

结构还称为 - 用户定义数据类型 / 二级数据类型 / 聚合数据类型 / 派生数据类型

术语：

```c
struct employee { char name; int age; float salary; };
struct employee e1, e2, e[10 ];
```

- struct - 关键字           employee - 结构名称 / 标签
- name, age, salary - 结构元素 / 结构成员
- e1, e2 - 结构变量
- e[] - 结构数组

结构元素存储在相邻内存位置

结构变量的大小 = 结构元素大小之和

复制结构元素的 2 种方式：
- struct emp e1 = { "Rahul", 23, 4000.50 };
- struct emp e2, e3 ;
- e2.n = e1.n ; e2.a = e1.a ; e2.s = e1.s ; -> 逐项复制
- e3 = e1 ; -> 一次性复制

结构可以嵌套：
- struct address { char city[ 20 ] ; long int pin ; } ;
- struct emp { char n[ 20 ] ; int age ; struct address a ; float s ; } ;
- struct emp e ;

要访问 city 和 pin，应使用 e.a.city 和 e.a.pin

使用结构变量访问结构元素时，使用 . 运算符，如
- struct emp e ; printf ( "%s %d %f", e.name, e.age, e.sal ) ;

使用结构指针访问结构元素时，使用 -> 运算符，如
- struct emp e ; struct emp *p ;
- p = &e ;
- printf ( "%s %d %f", p->name, p->age, p->sal ) ;

结构的用途：

| 数据库管理 | 字符显示 |
|---------------------|-----------------------|
| 打印机打印 | 鼠标编程 |
| 图形编程 | 所有磁盘操作 |





# 18 控制台输入/输出

![](img/b89c7894022dcee44acd869c71d258b6_323_0.png)

> 从键盘输入，输出到屏幕

我想在屏幕上打印 5 个人的姓名、年龄和薪水。姓名和年龄应左对齐，并上下适当对齐。薪水应按小数点对齐，且小数点后只打印两位数字。要实现所有这些，你需要格式化的控制台打印函数。本章将向你展示使用哪些函数以及如何使用……

## C 内容

- I/O 的类型
- 控制台 I/O 函数
  - 格式化控制台 I/O 函数
  - sprintf() 和 sscanf() 函数
  - 非格式化控制台 I/O 函数
- 练习
- KanNotes

C 语言没有提供从任何输入设备（如键盘、磁盘等）接收数据，或向任何输出设备（如显示器、磁盘等）发送数据的机制。那么我们如何管理 I/O 呢？嗯，这就是我们在本章中打算探讨的内容。

## I/O 的类型

虽然 C 没有执行 I/O 的关键字，但它当然必须在某个时刻进行处理。编写一个一直在跟自己说秘密的程序没什么用。

每个操作系统（OS）都有自己的设施，用于从文件和设备输入和输出数据。因此，定义了可以执行 I/O 的函数，同时考虑到特定操作系统的 I/O 设施。这些函数随后被编译，并以库的形式提供给用户。

由于 I/O 设施取决于操作系统，一个操作系统的 I/O 函数定义与另一个操作系统的定义不同，即使两个函数的行为相同。

有大量可用于 I/O 的库函数。这些函数可以分为两大类：

- (a) 控制台 I/O 函数 - 从键盘接收输入并将输出写入屏幕的函数。
- (b) 文件 I/O 函数 - 在磁盘上执行 I/O 操作的函数。

在本章中，我们将只讨论控制台 I/O 函数。文件 I/O 函数将在第 19 章中讨论。

## 控制台 I/O 函数

屏幕和键盘合称为控制台。控制台 I/O 函数可进一步分为两类——格式化和非格式化控制台 I/O 函数。

它们之间的基本区别在于，格式化函数允许从键盘读取的输入或显示在屏幕上的输出按照我们的要求进行格式化。例如，如果要在屏幕上显示平均分和百分比分的值，那么输出将出现在屏幕上的位置、两个值之间有多少空格、小数点后的位数等细节，都可以使用格式化函数来控制。这两类下各自可用的函数如图 18.1 所示。

## 控制台输入/输出函数

### 格式化函数

| 类型 | 输入 | 输出 |
|---|---|---|
| 字符型 | scanf( ) | printf( ) |
| 整型 | scanf( ) | printf( ) |
| 浮点型 | scanf( ) | printf( ) |
| 字符串 | scanf( ) | printf( ) |

### 非格式化函数

| 类型 | 输入 | 输出 |
|---|---|---|
| 字符型 | getchar( ) | putchar( ) |
| 整型 | - | - |
| 浮点型 | - | - |
| 字符串 | gets( ) | puts( ) |

## 图 18.1.

让我们现在详细讨论这些控制台 I/O 函数。

## 格式化控制台 I/O 函数

如图 18.1 所示，printf( ) 和 scanf( ) 函数属于格式化控制台 I/O 函数类别。这些函数允许我们以固定格式提供输入，并以指定格式获得输出。让我们逐一讨论这些函数。

printf( ) 的一般形式如下...

```
#include <stdio.h>
int main()
{
    int avg = 346 ;
    float per = 69.2 ;
```

程序的输出将是...

平均分= 346
百分比= 69.300000

在执行期间，printf() 函数从左到右检查格式字符串。直到它遇到 % 或 \ 之前，它会继续将遇到的字符显示在屏幕上。在此示例中，Average = 显示在屏幕上。当它遇到格式说明符时，它会获取变量列表中的第一个变量，并以指定格式打印其值。在此示例中，当遇到 %d 时，会获取变量 avg 并打印其值。同样，当遇到转义序列时，它会采取适当操作。在此示例中，当遇到 \n 时，它会将光标置于下一行的开头。此过程持续到到达格式字符串的末尾。

## 格式说明

printf() 中使用的 %d 和 %f 称为格式说明符。它们告诉 printf() 将 avg 的值作为十进制整数打印，将 per 的值作为浮点数打印。图 18.2 给出了可与 printf() 函数一起使用的格式说明符列表。

| 数据类型 | | 格式说明符 |
|---|---|---|
| 整型 | short 有符号 | %d 或 %i |
| | short 无符号 | %hu |
| | long 有符号 | %ld |
| | long 无符号 | %lu |
| | 无符号十六进制 | %x |
| | 无符号八进制 | %o |
| 实型 | float | %f |
| | double | %lf |
| | long double | %Lf |
| 字符型 | 有符号字符 | %c |
| | 无符号字符 | %c |
| 字符串 | | %s |

图 18.2

我们可以在格式说明中提供图 18.3 所示的可选说明符。

| 说明符 | 说明 |
| :--- | :--- |
| w | 指定字段宽度的数字 |
| . | 分隔字段宽度和精度的小数点（精度是指小数点后的位数） |
| d | 指定精度的数字 |
| - | 用于在指定字段宽度内左对齐输出的减号 |

字段宽度说明符告诉 printf() 在打印值时应使用屏幕上的多少列。例如，%10d 表示“在 10 列的字段中将变量作为十进制整数打印”。如果要打印的值恰好无法填满整个字段，则该值右对齐，并在左侧用空格填充。

如果在格式说明符中包含减号（如 %-10d），这意味着需要左对齐，并且值将在右侧用空格填充。

如果使用的字段宽度小于打印数字所需的宽度，则忽略字段宽度，并打印完整的数字。下面是一个说明所有这些功能的示例。

```
#include <stdio.h>
int main()
{
    int weight = 63 ;
    printf ( "weight is %d kg\n", weight ) ;
    printf ( "weight is %2d kg\n", weight ) ;
    printf ( "weight is %4d kg\n", weight ) ;
    printf ( "weight is %6d kg\n", weight ) ;
    printf ( "weight is %-6d kg\n", weight ) ;
    printf ( "weight is %1d kg\n", weight ) ;
    return 0 ;
}
```

程序的输出将如下所示 ...

列 0123456789012345678901234567890
重量是 63 kg
重量是 63 kg
重量是 63 kg
重量是 63 kg

指定字段宽度在创建数值表格时非常有用，可以使数字正确对齐，如下面的程序所示：

```
#include <stdio.h>
int main()
{
    printf( "%10.1f %10.1f %10.1f\n", 5.0, 13.5, 133.9 ) ;
    printf( "%10.1f %10.1f %10.1f\n", 305.0, 1200.9, 3005.3 ) ;
    return 0 ;
}
```

这将产生更好的输出...

012345678901234567890123456789012345678901
        5.0            13.5           133.9
    305.0          1200.9          3005.3

请注意，说明符 %10.1f 指定将浮点数在 10 列内右对齐打印，小数点后有一位。

格式说明符也可用于显示字符串。下面的程序将阐明这一点：

```
#include <stdio.h>
int main()
{
    char firstname1[ ] = "Sandy" ;
    char surname1[ ] = "Malya" ;
    char firstname2[ ] = "AjayKumar" ;
    char surname2[ ] = "Gurubaxani" ;
    printf( "%20s%20s\n", firstname1, surname1 ) ;
    printf( "%20s%20s\n", firstname2, surname2 ) ;
    return 0 ;
}
```





以下是输出...

```
01234567890123456789012345678901234567890
Sandy           Maly
AjayKumar       Gurubaxani
```

格式说明符 %20s 将字符串打印在这 20 列中并右对齐。这有助于正确对齐不同长度的名称。显然，格式 %-20s 会将字符串左对齐。如果我们使用 %20.10s，则意味着在 20 列中左对齐字符串，并且只打印字符串的前 10 个字符。

## 转义序列

我们知道，当将换行字符 \n 插入 printf() 的格式字符串中时，它会将光标移到下一行的开头。换行字符是一个“转义序列”，之所以这样称呼，是因为反斜杠符号（\）被视为“转义”字符——它导致从字符串的正常解释中“转义”，以便下一个字符被识别为具有特殊含义。

以下示例展示了 \n 和一个名为“Tab”的新转义序列 \t 的用法。80 列屏幕被分为 10 个打印区，每个区 8 列。使用 \t 会将光标移到下一个打印区的开头。例如，如果光标位于第 5 列，则打印一个 \t 会将光标移到第 8 列。以下程序展示了 \t 的作用。

```
# include <stdio.h>
int main( )
{
    printf ( "You\tmust\tbe\tcrazy\nto\t hate\tthis\tbook\n" ) ;
    return 0 ;
}
```

以下是输出...

```
01234567890123456789012345678901234567890
You   must   be   crazy
to    hate   this   book
```

\n 字符会在“crazy”之后开始新的一行。Tab 和换行可能是最常用的转义序列，但还有其他转义序列。图 18.4 列出了这些转义序列的完整列表。

| 转义序列 | 用途 | 转义序列 | 用途 |
|---|---|---|---|
| \n | 新行 | \t | 制表符 |
| \b | 退格 | \r | 回车 |
| \f | 换页 | \a | 警报 |
| \' | 单引号 | \" | 双引号 |
| \\ | 反斜杠 | | |

## 图 18.4

\b 将光标向左移动一个位置。\r 将光标移到当前所在行的开头。\a 通过发出计算机内部扬声器的声音来提醒用户。换页会将连接到打印机的计算机纸张推进到下一页的顶部。通常用作分隔符的字符……单引号、双引号和反斜杠可以通过在其前面加上反斜杠来打印。因此，语句，

```
printf( ' He said, "Let's go down" ' );
```

将打印...

```
He said, "Let's go down"
```

## 忽略字符

有时我们可能希望忽略输入中提供的某些字符。例如，在接收日期时，我们可能希望忽略像 ','、'/' 或 '-' 这样的分隔符。这可以使用 %*c 来完成。这意味着如果输入了 '*' 或 '/'，它将被匹配并忽略。* 确保输入的字符不会被分配给变量列表中的任何变量。

```
printf( "%d-%d-%d/mm/yy/yyyy dd.mm.yy or dd-mm-yy format\n" );
scanf( "%d%*c%d%*c%d", &mm, &yy );
printf( "%d/%d/%d\n", dd, mm, yy );
```

## 不匹配

假设我们使用的说明符与正在使用它打印的值的类型不匹配。当这种情况发生时，printf() 会尝试执行指定的转换，并尽力产生正确的结果。有时结果是荒谬的，例如当我们要求它使用 %d 打印字符串时。有时结果是有用的，例如当我们要求 printf() 使用 %d 打印字符的 ASCII 值时。有时结果是灾难性的，整个程序会崩溃。

以下程序展示了其中一些转换，有些合理，有些奇怪：

```
# include <stdio.h>
int main( )
{
    char ch = 'z' ;
    int i = 125 ;
    float a = 12.55 ;
    char s[ ] = "hello there !!" ;
    printf ( "%s %d\n", ch, ch, ch ) ;
    printf ( "%%d %d %%n", s, s, s ) ;
    printf ( "%%s %d %%n", j, j, i ) ;
    printf ( "%f %d\n", a, a ) ;
    return 0 ;
}
```

以下是输出...

```
: 123456789...
hello there ! 3280
...
12.550000 0
```

我留给你自己分析结果。你会发现其中一些转换相当合理。

现在让我们将注意力转向 scanf()。scanf() 函数允许我们以某种格式从键盘输入数据。

scanf() 语句的一般形式如下：

```
scanf ( "format string", list of addresses of variables ) ;
```

例如：

```
scanf ( "%d %f %c", &c, &a, &ch ) ;
```

请注意，我们正在向 scanf() 函数发送变量的地址。这是必要的，因为从键盘接收到的值必须被放入对应这些地址的变量中。通过键盘提供的值必须由空格、制表符或换行符分隔。不要在格式字符串中包含这些转义序列。我们在 printf() 函数中学到的所有格式说明也都适用于 scanf() 函数。

## sprintf() 和 sscanf() 函数

sprintf() 函数的工作方式与 printf() 函数类似，只有一个小区别。与 printf() 将输出发送到屏幕不同，此函数将输出写入字符数组。以下程序说明了这一点：

```
#include <stdio.h>
void main( )
{
    int i = 90 ;
    char ch = 'W' ;
    float a = 3.14 ;
    char str[30] ;
    sprintf ( str, "%d %c %f", i, ch, a ) ;
    printf ( "\n%s\n" , str ) ;
    printf ( "%d %c %f", i, ch, a ) ;
    return 0 ;
}
```

在此程序中，printf() 将 i、ch 和 a 的值打印到屏幕上，而 sprintf() 将这些值存储在字符数组 str 中。由于字符串 str 存在于内存中，使用 sprintf() 写入 str 的内容不会显示在屏幕上。一旦 str 构建完成，其内容就可以显示在屏幕上。在我们的程序中，这是通过第二个 printf() 语句实现的。

sprintf() 的对应函数是 sscanf() 函数。它允许我们从字符串中读取字符，并根据指定格式将其转换并存储在 C 变量中。sscanf() 函数对于内存中字符到值的转换非常有用。你可能会发现，从文件读取字符串，然后使用 sscanf() 从字符串中提取值很方便。sscanf() 的用法与 scanf() 相同，只是第一个参数是要读取的字符串。

## 非格式化控制台 I/O 函数

此类别下有几个标准库函数——一些可以处理单个字符，另一些可以处理字符串。首先，让我们看看一次处理一个字符的函数。

## getchar() 和 putchar()

getchar() 函数允许你读取从键盘输入的单个字符。输入的字符后面必须跟一个回车键。它的对应函数是 putchar()，用于在屏幕上显示一个字符。以下程序展示了它们的用法：

```
#include <stdio.h>
int main( )
{
    char ch ;
    printf( "\nType any alphabet" );
    ch = getchar( ) ; /* must be followed by enter key */
    printf( "You typed " ) ;
    putchar( ch ) ;
    return 0 ;
}
```

使用 getchar() 时，你需要按下回车键，函数才能处理你输入的内容。但是，我们可能希望有一个函数，在输入字符的瞬间就读取它，而无需等待回车键。没有标准函数可以实现这一点，不同的操作系统有不同的解决方案。

基于 MS-DOS 的编译器（如 Turbo C）和基于 Windows 的编译器（如 Visual Studio）提供名为 getch() 的函数来实现这一点。其原型位于 conio.h 文件中。该函数从键盘读取一个字符。但它不使用任何缓冲区，因此输入的字符会立即返回，无需等待回车键。在基于 Linux 的系统中，可以通过使用 stty 命令进行一些终端设置来获得相同的效果。

## gets() 和 puts()

gets() 从键盘接收一个字符串。当按下回车键时结束。因此，空格和制表符作为输入字符串的一部分是完全可以接受的。更准确地说，gets() 函数会获取一个换行符（\n）



从键盘读取终止的字符串，并将 \n 替换为 \0。

puts() 函数与 gets() 函数的作用正好相反。它将字符串输出到屏幕上。

下面是一个说明这些函数用法的程序。

```
#include <stdio.h>
int main()
{
    char footballer[40];
    puts("Enter name");
    gets(footballer); /* Passes base address of string */
    puts("Happy footballing!");
    puts(footballer);
    return 0;
}
```

以下是示例输出：

```
Enter name
Jonty Rhodes
Happy footballing!
Jonty Rhodes
```

为什么我们使用两个 puts() 函数来打印 “Happy footballing！”和 “Jonty Rhodes”？因为，与 printf() 不同，puts() 一次只能输出一个字符串。如果我们尝试使用 puts() 打印两个字符串，则只会打印第一个。同样，与 scanf() 不同，gets() 一次只能用于读取一个字符串。

需谨慎！在使用 gets() 时，如果输入字符串的长度大于传递给 gets() 的字符串大小，则可能会超出字符串的边界，这是危险的。可以使用下面所示的 fgets() 函数来避免此问题：

```
char str[20];
puts("Enter a string");
fgets(str, 20, stdin);
puts(str);
```

以下是与此代码片段的示例交互... 请注意，str 中只存储了 19 个字符，后面跟一个 '\0'。因此，未超出字符串的边界。这里 stdin 表示标准输入设备，即键盘。

## 练习

### [A] 以下程序的输出将是什么：

```
#include <stdio.h>
#include <ctype.h>
int main()
{
    char ch;
    ch = getchar();
    if (islower(ch))
        putchar(toupper(ch));
    else
        putchar(tolower(ch));
    return 0;
}
```

```
#include <stdio.h>
int main()
{
    int i = 2;
    float f = 2.5367;
    char str[] = "Life is like that";
    printf("%%4d%%3.3f(%4s\n", i, f, str);
    return 0;
}
```

```
#include <stdio.h>
int main()
{
    printf("More often than \\b\\b not \\ythe person who \\
    wins is the one who thinks he can\\n");
    return 0;
}
```

### [B] 指出以下程序中的错误（如果有）：

```
(a) #include <stdio.h>
int main()
{
    int i;
    char a[] = "Hello";
    while (a != '\0')
    {
        printf("%c", *a);
        a++;
    }
    return 0;
}
```

```
(b) #include <stdio.h>
int main()
{
    double dval;
    scanf("%f", &dval);
    printf("Double Value = %lf\n", dval);
    return 0;
}
```

```
(c) #include <stdio.h>
int main()
{
    int ival;
    scanf("%d\n", &n);
    printf("Integer Value = %d\n", ival);
    return 0;
}
```

```
#include <stdio.h>
int main()
{
    int dd, mm, yy;
    printf("Enter date in dd/mm/yy or dd-mm-yy format\n");
    scanf("%d*c%d*c%d", &dd, &mm, &yy);
    printf("The date is: %d - %d - %d\n", dd, mm, yy);
    return 0;
}
```

```
#include <stdio.h>
int main()
{
    char text;
    sprintf(text, "%4d%15.2f\n%s", 12, 3.452, "Merry Go Round");
    printf("%s\n", text);
    return 0;
}
```

```
#include <stdio.h>
int main()
{
    char buffer[50];
    int no = 97;
    double val = 2.34174;
    char name[10] = "Shweta";
    sprintf(buffer, "%d %lf %s", no, val, name);
    printf("%s\n", buffer);
    sscanf(buffer, "%d %d %2.1f %s", &no, &val, name);
    printf("%d %lf %s\n", no, val, name);
    return 0;
}
```

### 回答以下问题：

(a) 要将字符串 "We have got the guts, you get the glory!" 接收到数组 char str[ 100 ] 中，应使用以下哪个函数？

- 1. scanf ( "%s", str );
- 2. gets ( str );
- 3. getchar ( str );
- 4. fgetchar ( str );

(b) 如果要通过键盘输入一个整数，应使用哪个函数？

- 1. scanf()
- 2. gets()
- 3. getche()
- 4. getchar()

(c) printf() 函数的格式字符串可以包含以下哪些内容：

- 1. 字符、格式说明和转义序列
- 2. 字符、整数和浮点数
- 3. 字符串、整数和转义序列
- 4. 引号、百分号和反斜杠字符

(d) printf() 函数中字段宽度说明符的目的是：

- 1. 控制程序清单的页边距
- 2. 指定数字的最大值
- 3. 控制打印数字所用的字体大小
- 4. 指定打印数字将使用多少列

(e) 如果要正确对齐显示以下输出，应使用哪些格式说明符

| 书名 | 作者 | 价格 |
|---|---|---|
| 印度发现 | 贾瓦哈拉尔·尼赫鲁 | 425.50 |
| 我的真理实验 | 圣雄甘地 | 375.50 |
| 阳光岁月 | 孙尼尔·加瓦斯卡 | 95.50 |
| 再投一局 | 艾拉帕利·普拉萨纳 | 85.00 |

- 在 C 中，I/O 始终使用函数完成，而不使用关键字
- 所有 I/O 函数可分为 2 大类：
  - 1) 控制台 I/O 函数：a) 格式化 b) 非格式化
  - 2) 磁盘 I/O 函数
- 格式化控制台 I/O 函数可以强制用户以固定格式接收输入并以固定格式显示输出。
- 所有格式化控制台 I/O 都使用 printf() 和 scanf() 完成
- 格式化示例：
  - %20s - 在 20 列中右对齐字符串
  - %-10d - 在 10 列中左对齐整数
  - %12.4f - 在 12 列中右对齐浮点数，小数点后 4 位
- 转义序列：
  - \n - 将光标定位到下一行
  - \r - 将光标定位到同一行开头
  - 当我们按下回车时，会生成 \r 并将其转换为 \r\n 组合
  - \t - 将光标定位到下一个打印区开头。1 个打印区 = 8 列
  - \', \", \\ - 在输出中生成 ' " \
- scanf() 可以包含如 %10.2f 这样的格式说明符，但过于限制，因此很少使用
- 非格式化控制台 I/O 函数：
  - char - getchar() - 等待回车
  - int/ float - 无函数
  - string - gets(), puts()

# 文件输入/输出

![](img/b89c7894022dcee44acd869c71d258b6_341_0.png)

> > "将来需要的内容，保存到文件中 .."

一旦你知道如何从文件读取/写入数据，你就跨过了一个主要障碍。掌握这些知识后，你将能够编写许多有用的程序。本章将向你展示如何...

## 目录

- 文件操作
  - 打开文件
  - 从文件读取
  - 关闭文件
- 统计字符、制表符、空格等，...
- 文件复制程序
- 文件打开模式
- 文件中的字符串（行）I/O
- 文本文件和二进制文件
- 文件中的记录 I/O
  - 修改记录
- 低级文件 I/O
  - 低级文件复制程序
- 程序
- 练习
- KanNotes

数据通常非常大，无法全部存储在内存中，且只能在屏幕上显示有限的部分。此外，内存是易失性的，一旦程序终止，其内容就会丢失。在这种情况下，有必要将数据存储在磁盘上的“文件”中，以便以后可以部分或全部检索、使用和显示。本章讨论如何执行文件 I/O 操作。

## 文件操作

可以对文件执行不同的操作。这些操作包括：

- (a) 创建新文件
- (b) 打开现有文件
- (c) 从文件读取
- (d) 写入文件
- (e) 移动到文件中的特定位置（查找）
- (f) 关闭文件

让我们编写一个程序来读取文件并在屏幕上显示其内容。我们将先列出程序并展示其功能，然后逐行剖析。以下是程序清单...

```
/* Display contents of a file on screen. */
#include <stdio.h>
main()
{
FILE *fp;
char ch;
fp = fopen("POEM.TXT", "r");
while (1)
{
ch = fgetc(fp);
if (ch == EOF)
break;
printf("%c", ch);
}
fclose(fp);
return 0;
}
```






执行此程序时，它会在屏幕上显示文件 'PR1.C' 的内容。让我们现在来了解它是如何做到这一点的。

## 打开文件

该程序的基本逻辑如下：

- (a) 从文件中读取一个字符。
- (b) 在屏幕上显示读取的字符。
- (c) 对文件中的所有字符重复步骤 (a) 和 (b)。

每次想要从磁盘读取一个字符时都访问磁盘，效率会相当低。更明智的做法是在打开文件时将文件内容读入缓冲区，然后从缓冲区而非磁盘逐字符读取文件。如图 19.1 所示。

![](img/b89c7894022dcee44acd869c71d258b6_344_0.png)

图 19.1

同样的论点也适用于向文件写入信息。与一次一个字符地向磁盘上的文件写入字符相比，将字符写入缓冲区，最后再将缓冲区的内容传输到磁盘，效率更高。

在我们可以从磁盘上的文件中读取（或写入）信息之前，必须先打开文件。要打开文件，我们调用了函数 fopen()。它会以“读取”模式打开文件 'PR1.C'，这意味着我们将读取文件的内容。事实上，当以“r”模式打开文件时，fopen() 会执行三项重要任务：

- (a) 首先，它在磁盘上搜索要打开的文件。
- (b) 然后，它将文件从磁盘加载到缓冲区中。
- (c) 它设置一个指向缓冲区第一个字符的字符指针。
- (d) 它设置一个 FILE 结构并返回其地址。

让我们来了解 FILE 结构的用途。为了能够成功地从文件中读取，必须维护诸如打开模式、文件大小、文件中下一次读取操作将执行的位置等信息。由于所有这些信息都是相互关联的，因此 fopen() 会在名为 FILE 的结构中设置所有这些信息。fopen() 返回该结构的地址，我们将其收集在名为 fp 的结构指针中。我们声明 fp 如下：

```
FILE *fp ;
```

FILE 结构已在头文件“stdio.h”（即标准输入/输出头文件的缩写）中定义。

## 从文件读取

调用 fopen() 会设置一个指向缓冲区中第一个字符的指针。该指针是 fp 所指向的结构的一个元素（参见图 19.1）。

要从缓冲区读取文件内容，我们按如下方式调用了 fgetc()。

```
ch = fgetc ( fp ) ;
```

fgetc() 从当前指针位置读取字符，推进指针位置使其现在指向下一个字符，并返回读取的字符，我们将其收集在变量 ch 中。请注意，一旦文件被打开，我们就不再通过文件名引用文件，而是通过文件指针 fp。

我们在一个无限 while 循环中使用了函数 fgetc()。当文件中的所有字符都已读取时，我们应该跳出此循环。但我们如何知道这一点呢？嗯，一旦所有字符都已读取并且我们尝试再读取一个字符，fgetc() 就会返回宏 EOF（文件结束）。EOF 宏在文件“stdio.h”中定义。

## 关闭文件

当我们完成从文件读取后，需要关闭它。这是通过语句使用函数 fclose() 完成的，

```
fclose ( fp ) ;
```

一旦关闭文件，我们就无法再使用 fgetc() 从中读取。请注意，关闭文件时，我们不使用文件名，而是使用文件指针 fp。

关闭文件时，与文件关联的缓冲区将从内存中删除。

在本程序中，我们以读取方式打开了文件。假设我们打开一个文件，意图向其中写入字符。这次也会为其关联一个缓冲区。当我们尝试使用 `fputc()` 向此文件写入字符时，字符将被写入缓冲区。当我们使用 `fclose()` 关闭此文件时，将执行两个操作：

- (a) 缓冲区中的字符将被写入磁盘上的文件。
- (b) 缓冲区将从内存中删除。

您可以想象一种可能性，即在关闭文件之前缓冲区可能会填满。在这种情况下，缓冲区的内容将在填满的那一刻写入磁盘。所有这些缓冲区管理都由库函数为我们完成。

## 统计字符、制表符、空格，...

在理解了第一个文件 I/O 程序后，让我们编写一个程序，读取文件并统计其中有多少个字符、空格、制表符和换行符。下面是该程序...

```
/* Count chars, spaces, tabs and newlines in a file */
#include <stdio.h>
int main( )
{
    FILE *fp ;
    char ch ;
    int nol = 0, not = 0, nob = 0, noc = 0 ;
    fp = fopen ( "PR1.C", "r" ) ;
    while ( 1 )
    {
        ch = fgetc ( fp ) ;
        if ( ch == EOF )
            break ;
        noc++ ;
        if ( ch == ' ' )
            nob++ ;
        if ( ch == '\t' )
            not++ ;
        if ( ch == '\n' )
            nol++ ;
    }
    fclose ( fp ) ;
    printf ( "Number of characters = %d\n", noc ) ;
    printf ( "Number of blanks = %d\n", nob ) ;
    printf ( "Number of tabs = %d\n", not ) ;
    printf ( "Number of lines = %d\n", nol ) ;
    return 0 ;
}
```

以下是示例运行...

```
Number of characters = 125
Number of blanks = 25
Number of tabs = 11
Number of lines = 22
```

上述统计结果适用于我磁盘上的文件 "PR1.C"。您可以提供任何其他文件名并获得不同的结果。我相信该程序是自解释的。在本程序中，我们也以读取方式打开了文件，然后逐字符读取它。让我们现在尝试一个需要以写入方式打开文件的程序。

## 文件复制程序

我们已经使用了从文件读取字符的函数 fgetc()。它的对应函数是 fputc()，用于向文件写入字符。作为这些字符 I/O 函数的实际用途，我们可以将一个文件的内容复制到另一个文件，如下面的程序所示。该程序获取一个文件的内容并将其逐字符复制到另一个文件。

```
#include <stdio.h>
#include <conio.h>
int main( )
{
    FILE *fs, *ft ;
    char ch ;
    fs = fopen ( "pr1.c", "r" ) ;
    if ( fs == NULL )
    {
        puts ( "Cannot open source file" ) ;
        exit ( 1 ) ;
    }
    ft = fopen ( "pr2.c", "w" ) ;
    if ( ft == NULL )
    {
        printf( "Cannot open target file\n" );
        fclose( fs ); exit( 1 );
    }
    while ( 1 )
    {
        ch = fgetc( fs );
        if ( ch == EOF )
            break;
        else
            fputc( ch, ft );
    }
    fclose( fs ); fclose( ft );
    return 0 ;
}
```

当我们尝试使用函数 fopen() 打开文件时，文件可能无法打开。在以“r”模式打开文件时，这可能是因为要打开的文件在磁盘上根本不存在。而且，您显然无法读取不存在的文件。

同样，在以写入方式打开文件时，fopen() 可能会因多种原因失败，例如，磁盘空间可能不足以创建新文件，或者磁盘可能受写保护，或者磁盘已损坏等等。

如果 fopen() 无法打开文件，它将返回一个值 NULL（在“stdio.h”中定义为 #define NULL 0）。在本程序中，我们通过检查 fs 和 ft 是否设置为 NULL 来处理这种可能性。如果其中任何一个设置为 NULL，我们就调用 exit() 函数来终止程序的执行。

通常，如果程序正常终止，则向 exit() 传递值 0。非零值表示程序异常终止。如果程序中有多个退出点，则传递给 exit() 的值可用于找出程序执行在何处终止。

fputc() 函数将一个字符写入由 ft 指向的文件。写入过程将持续进行，直到源文件中的所有字符都写入目标文件，之后 while 循环终止。





请注意，此文件复制程序只能复制文本文件。要复制扩展名为 .EXE 或 .JPG 的二进制文件，我们需要以二进制模式打开文件，这将在后面的章节中详细介绍。

## 文件打开模式

以下是文件可以打开的模式列表，以及 fopen() 在打开文件时执行的任务。

- "r" 搜索文件。如果文件成功打开，fopen() 将其加载到内存中，并设置一个指向其第一个字符的指针。如果无法打开文件，fopen() 返回 NULL。

  可能的操作 - 从文件读取。

- "w" 搜索文件。如果文件存在，其内容将被覆盖。如果文件不存在，将创建一个新文件。如果无法打开文件，则返回 NULL。

  可能的操作 - 向文件写入。

- "a" 搜索文件。如果文件成功打开，fopen() 将其加载到内存中，并设置一个指向其最后一个字符的指针。如果文件不存在，将创建一个新文件。如果无法打开文件，则返回 NULL。

  可能的操作 - 在文件末尾添加新内容。

- "r+" 搜索文件。如果文件成功打开，fopen() 将其加载到内存中，并设置一个指向其第一个字符的指针。如果无法打开文件，则返回 NULL。

  可能的操作 - 读取现有内容，写入新内容，修改文件的现有内容。

- "w+" 搜索文件。如果文件存在，其内容将被覆盖。如果文件不存在，将创建一个新文件。如果无法打开文件，则返回 NULL。

  可能的操作 - 写入新内容，读取它们并修改文件的现有内容。

- "a+" 搜索文件。如果文件成功打开，fopen() 将其加载到内存中，并设置一个指向其第一个字符的指针。如果文件不存在，将创建一个新文件。如果无法打开文件，则返回 NULL。

  可能的操作 - 读取现有内容，将新内容追加到文件末尾。无法修改现有内容。

## 文件中的字符串（行）输入/输出

对于许多目的，字符输入/输出正是所需的。但是，在某些情况下，使用读取或写入整个字符串的函数可能更高效。这里有一个程序，它使用 fputs() 将字符串写入文件，然后使用 fgets() 将其读回。

```c
/* Receives strings from keyboard and writes them to file */
# include <stdio.h>
# include <stdlib.h>
# include <string.h>
int main( )
{
    FILE *fp ;
    char s[ 80 ] ;
    fp = fopen ( "POEM.TXT", "w" ) ;
    if ( fp == NULL )
    {
        puts ( "Cannot open file" ) ; exit ( 1 ) ;
    }
    printf ( "\nEnter a few lines of text:\n" ) ;
    while ( strlen ( gets ( s ) ) > 0 )
    {
        fputs ( s, fp ) ; fputs ( "\n", fp ) ;
    }
    fclose ( fp ) ;
    /* read the file back */
    printf ( "\nNow file contents are being read now...\n" , s ) ;
    fp = fopen ( "POEM.TXT", "r" ) ;
    if ( fp == NULL )
    {
        puts ( "Cannot open file" ) ; exit ( 2 ) ;
    }
    while ( fgets ( s, 79, fp ) != NULL )
        printf ( "%s", s ) ;
    fclose ( fp ) ;
}
```

以下是程序的示例运行...

```
Enter a few lines of text!
Shining and bright, they are forever,
so true about diamonds,
more so of memories,
especially yours!

File contents after being read now:
Shining and bright, they are forever,
so true about diamonds,
more so of memories,
especially yours!
```

执行期间，输入每个字符串后按 Enter。要终止循环的执行，请在行首按 Enter。这会创建一个长度为零的字符串，程序将其识别为结束循环的信号。

我们设置了一个字符数组来接收字符串；fputs() 函数将此数组的内容写入文件。由于 fputs() 不会自动在字符串末尾添加换行符，我们必须显式地这样做，以便更轻松地从文件中读回字符串。

读取文件时，函数 fgets() 接受三个参数。第一个是存储字符串的地址，第二个是字符串的最大长度。此参数可防止 fgets() 读取过长的字符串并溢出数组。第三个参数是结构 FILE 的指针。从文件读取一行时，字符串将包含行内容，后跟 '\n' 和 '\0'。因此，字符串由 fgets() 终止，我们无需专门终止它。当文件中的所有行都已读取后，我们尝试再读取一行，在这种情况下 fgets() 返回 NULL。

## 文本文件和二进制文件

本章目前为止编写的所有程序都处理文本文件。文本文件仅包含字母、数字和特殊符号等文本信息。文本文件的一个好例子是任何 C 程序，例如 PR1.C。

相比之下，二进制文件仅仅是字节的集合。这个集合可能是 C 程序的编译版本（例如 PR1.EXE），或者是存储在 MP4 文件中的音乐数据，或者是存储在 JPG 文件中的图片。

判断文件是文本文件还是二进制文件的一个非常简单的方法是用记事本打开该文件。如果打开文件后能看懂显示的内容，那么它是文本文件；否则，它是二进制文件。

从编程角度来看，文本模式和二进制模式文件主要有两个不同之处。如下所述。

## 文本模式与二进制模式：换行符

在文本模式下，换行符在写入文件之前会转换为回车-换行组合。同样，读取文件时，文件中的回车-换行组合会转换回换行符。如果以二进制模式打开文件，则不会进行这些转换。

## 文本模式与二进制模式：数字存储

使用 fprintf() 时，数字以字符串形式存储。因此，整数 12579 在内存中占用 4 个字节，但使用 fprintf() 写入文件时，它将占用 5 个字节，每个字符 1 个字节。同样，浮点数 1234.56 在文件中将占用 7 个字节。因此，位数更多的数字需要更多的存储空间。

因此，如果要在磁盘文件中存储大量数值数据，使用文本模式可能效率低下。解决方案是以二进制模式打开文件，并使用 fread() 和 fwrite() 函数，它们以二进制格式处理数字。结果，每个数字在磁盘上占用的字节数与在内存中占用的字节数相同。

## 文件中的记录输入/输出

假设我们希望从文件或向文件进行员工数据的输入/输出。为此，我们需要创建一个 struct employee，然后使用以下函数读取/写入员工数据。

以文本模式打开的文件 - fscanf() / fprintf()

以二进制模式打开的文件 - fread() / fwrite()

以下是展示如何使用这些函数的代码片段。您可以将注释替换为实际代码，以使其成为一个完全可工作的程序。

```c
/* Writes / Reads records to / from a file in text / binary mode */
# include <stdio.h>
int main ( )
{
    struct emp
    {
        char name [ 40 ] ; int age ; float bs ;
    } ;
    struct emp e ;
    fp = fopen ( "EMPLOYEE.DAT", "w" ) ;
    /* run a loop to repeat following statements */
    /* add code read a record from keyboard into e */
    /* write record to file */
    fprintf ( fp, "%s %d %f \n", e.name, e.age, e.bs ) ;
    fclose ( fp ) ;
}
```

```c
fp = fopen ( "EMPLOYEE.DAT", "r" ) ;
/* read records */
while ( fscanf ( fp, "%s %d %f ", e.name, &e.age, &e.bs ) != EOF )
    printf ( " %s %d %f \n", e.name, e.age, e.bs ) ;
fclose ( fp ) ;
```

```c
fp = fopen ( "EMP.DAT", "wb" ) ;
/* run a loop to repeat following statements */
/* add code read a record from keyboard into e */
/* write record to file */
fwrite ( &e, sizeof ( e ), 1, fp ) ;
fclose ( fp ) ;
```

```c
fp = fopen ( "EMP.DAT", "rb" ) ;
while ( fread ( &e, sizeof ( e ), 1, fp ) == 1 )
    printf ( " %s %d %f \n", e.name, e.age, e.bs ) ;
fclose ( fp ) ;
return 0 ;
```





请注意，我们已以"rb"和"wb"模式打开了二进制文件'EMP.DAT'。以文本模式打开文件时，可以使用"r"或"rt"，但由于文本模式是默认模式，我们通常省略't'。

要读取/写入文本模式文件中的记录，我们分别使用了 fscanf( ) 和 fprintf( )。它们的工作方式与 scanf( ) 和 printf( ) 相同，只是多了一个第一个参数 fp。该参数指示它们应当操作的文件。

要读取/写入二进制模式文件中的记录，我们分别使用了 fread( ) 和 fwrite( )。让我们来理解以下调用：

```
fwrite( &e, sizeof( e ), 1, fp );
```

假设 e 的地址是 400，大小为 48 字节。那么上述调用的意思是——从地址 400 开始，一次性写入接下来的 48 字节，写入由 fp 指向的文件中。

同样，调用

```
fread( &e, sizeof( e ), 1, fp );
```

其意思是——从 fp 指向的文件中，一次性读取 48 字节，并将其存储在从地址 400 开始的地址中。

基于文本文件的记录 I/O 有两个缺点：

- (a) 数字将占用更多字节，因为每个数字都作为字符串存储。
- (b) 如果结构体中的字段数量增加（例如，添加地址、房租津贴等），使用 fprintf( ) 写入结构体或使用 fscanf( ) 读取结构体将变得繁琐。

## 修改记录

我们知道如何从二进制模式文件中读取或写入记录。但是，如果我们要修改现有记录呢？好吧，当我们打开一个文件时，fopen( ) 返回一个指向结构体的指针。该结构体包含一个指针，指向文件中的第一条记录。fread( ) 始终读取指针当前所在位置的记录。同样，fwrite( ) 始终将记录写入指针当前所在位置。在使用 fread( ) 或 fwrite( ) 函数后，指针会移动到下一条记录的开头。关闭文件时，指针会被禁用。

rewind( ) 函数将指针放置在文件开头，无论它当前位于何处。fseek( ) 函数允许我们将指针从一条记录移动到另一条记录。以下代码中使用了这些函数来修改文件中的现有记录。

```
printf ("\nEnter name of employee to modify : ");
scanf (" %s", empname );
rewind ( fp );
while ( fread ( &e, recsize, 1, fp ) == 1 )
{
    if (strcmp ( e.name, empname ) == 0 )
    {
        printf ("\nEnter new name, age & bs : ");
        scanf (" %s %d %f", e.name, &e.age, &e.bs );
        fseek ( fp, -recsize, SEEK_CUR );
        fwrite ( &e, recsize, 1, fp );
        break;
    }
}
```

要将指针从当前位置移动到上一条记录，我们使用了以下函数：

```
fseek ( fp, -recsize, SEEK_CUR );
```

-recsize 将指针从当前位置向后移动 recsize 个字节。SEEK_CUR 是在“stdio.h”中定义的宏。

同样，如果我们希望将指针放置在文件最后一条记录之后，可以使用

```
fseek ( fp, 0, SEEK_END );
```

事实上，-recsize 或 0 只是偏移量，告诉编译器指针应从参考位置移动多少个字节。参考位置可以是 SEEK_END、SEEK_CUR 或 SEEK_SET。SEEK_END 表示从文件末尾移动指针，SEEK_CUR 表示相对于当前位置移动指针，SEEK_SET 表示从文件开头移动指针。

一旦指针被正确定位，我们就写入了一条新记录，该记录会覆盖现有记录。

如果我们想知道指针当前的位置，可以使用 ftell( ) 函数。它以 long int 类型返回该位置，该位置是相对于文件开头的偏移量。ftell( ) 的示例调用如下所示。

```
position = ftell( fp );
```

其中 position 是一个 long int。

## 低级文件 I/O

在低级文件 I/O 中，数据不能作为单个字符、字符串或格式化数据写入。在低级文件 I/O 函数中，写入或读取数据只有一种方式——作为一个充满字节的缓冲区。

写入一个充满数据的缓冲区类似于 fwrite( ) 函数。但是，与 fwrite( ) 不同，程序员必须为数据设置缓冲区，在写入前将适当值放入其中，并在写入后取出它们。因此，低级 I/O 函数中的缓冲区是程序的一部分，而不是像高级文件 I/O 函数中那样不可见。

低级文件 I/O 函数提供以下优势：

- (a) 由于这些函数与操作系统用于写入磁盘的方法相似，它们比高级文件 I/O 函数更高效。
- (b) 由于需要经过的例程层数更少，低级 I/O 函数的运行速度比其高级对应物更快。

现在让我们编写一个使用低级文件输入/输出函数的程序。

## 低级文件复制程序

此前我们编写过一个程序，用于按字符逐个将一个文件的内容复制到另一个文件。我们可以重写同一个程序，从源文件读取一块字节，然后将此块写入目标文件。在此过程中，该块会被读入缓冲区，然后从缓冲区写入文件。我们将自己管理缓冲区，而不是依赖库函数来完成。这就是该程序的低级之处。以下是一个展示如何实现这一点的程序。

```
/* File-copy program which copies text, .com and .exe files */
#include <fcntl.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <stdlib.h>
#include <stdio.h>
int main( )
{
	char buffer[ 512 ], source [ 128 ], target [ 128 ];
	int in, out, bytes ;
	printf ( "\nEnter source file name: " );
	gets ( source );
	in = open ( source, O_RDONLY | O_BINARY );
	if ( in == -1 )
	{
		puts ( "Cannot open file" ); exit ( 1 );
	}
	printf ( "\nEnter target file name: " );
	gets ( target );
	out = open ( target, O_CREAT | O_BINARY | O_WRONLY, S_IWRITE );
	if ( out == -1 )
	{
		puts ( "Cannot open file" );
		close ( in ); exit ( 2 );
	}
	while ( 1 )
	{
		bytes = read ( in, buffer, 512 );
		if ( bytes > 0 )
			write ( out, buffer, bytes );
		else
			break ;
	}
	close ( in ); close ( out );
	return 0 ;
}
```

## 声明缓冲区

你会注意到的这个程序中的第一个区别是，我们声明了一个字符缓冲区，

```
char buffer[ 512 ];
```

这是存放从文件读取的数据的缓冲区。该缓冲区的大小对于高效操作非常重要。根据操作系统的不同，某些大小的缓冲区处理效率比其他大小更高。

## 打开文件

在我们的程序中，我们打开了两个文件，一个是用于读取信息的源文件，另一个是用于写入从源文件读取的信息的目标文件。

与高级文件 I/O 一样，在访问文件之前必须先打开它。这是通过以下语句完成的，

```
in = open( source, O_RDONLY | O_BINARY );
```

像往常一样，我们需要向 open( ) 提供文件名以及我们想要打开文件的模式。可能的文件打开模式如下所示。

- O_APPEND - 以追加模式打开文件
- O_CREAT - 创建一个新文件用于写入（如果文件已存在则无效）
- O_RDONLY - 仅以读取模式打开新文件
- O_RDWR - 创建一个用于读取和写入的文件
- O_WRONLY - 创建一个仅用于写入的文件
- O_BINARY - 以二进制模式打开文件
- O_TEXT - 以文本模式打开文件

这些“O-标志”在文件'fcntl.h'中定义。因此，在使用低级文件 I/O 时，必须在程序中包含此文件。当两个或多个 O-标志一起使用时，它们使用按位 OR 运算符（|）组合。第 21 章详细讨论了按位运算符。

我们程序中用于打开文件的另一个语句是，

```
out = open( target, O_CREAT | O_BINARY | O_WRONLY, S_IWRITE );
```

请注意，由于目标文件在打开时不存在，我们使用了 O_CREAT 标志，并且由于我们想要写入文件，我们使用了 O_WRONLY。最后，由于我们想要以二进制模式打开文件，我们使用了 O_BINARY。




当使用 O_CREAT 标志时，必须向 open() 函数添加另一个参数，以指示要创建的文件的读/写状态。此参数称为“权限参数”。权限参数可以是以下任意一个：

- S_IWRITE - 允许写入文件
- S_IREAD - 允许从文件读取

要使用这些权限，"sys" 文件夹中存在的 "types.h" 和 "stat.h" 两个文件必须与 "fcntl.h" 一起在程序中 #include。

## 文件句柄

与 fopen() 返回 FILE 指针不同，在低级文件 I/O 中，open() 返回一个称为“文件句柄”的整数值。这是分配给特定文件的一个数字，之后用于引用该文件。如果 open() 返回 -1，则表示文件无法成功打开。

## 缓冲区与文件的交互。

以下语句读取文件或读取能放入缓冲区的尽可能多的内容：

```
bytes = read (innode, buffer, 512 );
```

这里第一个参数是文件句柄，第二个是缓冲区的地址，第三个是我们想要读取的最大字节数。

要复制文件，必须在 while 循环中同时使用 read() 和 write() 函数。read() 函数返回实际读取的字节数。这被赋给变量 bytes。此变量用于告诉 write() 从缓冲区向目标文件写入多少字节。

![](img/b89c7894022dcee44acd869c71d258b6_359_0.png)

## 问题 19.1

编写一个程序来读取文件并在每行前显示行号及其内容。

### 程序

```
/* Program to display a file with line numbers */
#include <stdio.h>
#include <stdlib.h>
int main( )
{
    FILE *fp ;
    char ch, source[ 67 ] ;
    int count = 1 ;
    printf( "\nEnter file name. " ) ;
    scanf( "%s", source ) ;
    fp = fopen( source, "r" ) ;
    if ( fp == NULL )
    {
        puts( "Unable to open the file." ) ; exit( 0 ) ;
    }
    printf( "\n%3d: ", count ) ;
    while ( ( ch = fgetc( fp ) ) != EOF )
    {
        count++ ;
        printf( "\n%3d: ", count ) ;
    }
    else
        printf( "%c", ch ) ;
    }
    fclose ( fp ) ;
    return 0 ;
}
```

### 输出

Enter the file name: Sample.txt
1: What is this life
2: if full of care
3: We have not time
4: to stand and stare!

## 问题 19.2

编写一个程序将一个文件的内容追加到另一个文件的末尾。

### 程序

```
/* Append contents of one file at the end of another */
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
int main( )
{
    FILE *fs, *ft ;
    char source[ 67 ], target[ 67 ], str[ 80 ] ;
    puts ( "Enter source file name : " ) ;
    gets ( source ) ;
    puts ( "Enter target file name : " ) ;
    gets ( target ) ;
    fs = fopen ( source, "r" ) ;
    if ( fs == NULL )
    {
        puts ( "Unable to open source file" ) ; exit ( 0 ) ;
    }
    ft = fopen ( target, "a" ) ;
    if ( ft == NULL )
    {
        fclose ( fs ) ;
        puts ( "Unable to open target file" ) ; exit ( 0 ) ;
    }
    while ( fgets ( str, 79, fs ) != NULL )
        fputs ( str, ft ) ;
    printf ( "Appending file completed!!" ) ;
    fclose ( fs ) ;
    fclose ( ft ) ;
    return 0 ;
}
```

### 输出

Enter source file name:
Sample.txt
Enter target file name:
NewSample.txt
Appending file completed!!

## [A] 回答以下问题：

- (a) FILE 结构在哪个文件中定义？
- (b) 如果文件包含行 "I am a boy\r\n"，则使用 fgets( ) 将此行读入数组 str[ ] 时，str[ ] 将包含什么？
- (c) 判断正误：
  - 1. 高级文件 I/O 函数的缺点是程序员必须管理文件缓冲区。
  - 2. 如果以读取方式打开文件，则该文件必须存在。
  - 3. 如果以写入方式打开的文件已存在，其内容将被覆盖。
  - 4. 以追加模式打开文件时，该文件必须存在。
- (d) 以读取方式打开文件时，将执行以下哪些活动：
  - 1. 在磁盘上搜索文件是否存在。
  - 2. 将文件读入内存。
  - 3. 设置一个指向文件中第一个字符的指针。
  - 4. 以上全部。
- (e) 以文本模式创建的文件是否必须始终以文本模式打开以进行后续操作？

## [B] 尝试回答以下问题：

- (a) 假设一个文件包含学生记录，每条记录包含学生的姓名和年龄。编写一个程序来读取这些记录并按姓名排序后显示。
- (b) 编写一个程序将一个文件的内容复制到另一个文件。在此过程中，将所有小写字符替换为其对应的大写字符。
- (c) 编写一个程序，从两个文件中交替合并行并将结果写入新文件。如果一个文件的行数少于另一个文件，则较大文件的剩余行应简单地复制到目标文件中。
- (d) 编写一个程序使用以下方法加密/解密文件：
  - (1) 偏移密码：在此密码中，源文件中的每个字符都与一个固定值进行偏移，然后写入目标文件。

    例如，如果从源文件读取的字符是 'A'，则将由 'A' + 128 表示的字符写入目标文件。
  - (2) 替换密码：在此密码中，从源文件读取的每个字符都将写入一个相应的预定义字符到目标文件。

    例如，如果从源文件读取字符 'A'，则将写入 '!' 到目标文件。同样，每个 'B' 都将被替换为 '5'，依此类推。
- (e) 在文件 'CUSTOMER.DAT' 中有 10 条记录，结构如下：

```
struct customer
{
 int accno ; char name[ 30 ] ; float balance ;
};
```

在另一个文件 'TRANSACTIONS.DAT' 中有若干条记录，结构如下：

```
struct trans
{
 int accno ; char trans_type ; float amount ;
};
```

元素 trans_type 包含 D/W，表示存款或取款金额。编写一个程序来更新 'CUSTOMER.DAT' 文件，即，如果 trans_type 是 'D'，则通过将 amount 加到相应 accno 的 balance 上来更新 'CUSTOMER.DAT' 的 balance。同样，如果 trans_type 是 'W'，则从 balance 中减去 amount。但是，在减去 amount 时，确保金额不会透支，即账户中至少应保留 100 卢比。

- (f) 一个文件中存在 10 条记录，结构如下：

```
struct date { int d, m, y ; };

struct employee
{
 int empcode[ 6 ] ; char empname[ 20 ] ;
struct date join_date ; float salary ;
};
```

编写一个程序来读取这些记录，按 join_date 升序排列，并将它们写入目标文件。

- (g) 一家医院保存着一个献血者文件，每条记录的格式如下：

| 姓名：20 列 | 地址：40 列 |
|---|---|
| 年龄：2 列 | 血型：1 列（类型 1、2、3 或 4） |

编写一个程序来读取文件并打印所有年龄低于 25 且血型为 2 的献血者名单。

- (h) 给定一个班级中学生姓名列表，编写一个程序将姓名存储在磁盘文件中。提供显示列表中第 n<sup>th</sup> 个姓名的功能，其中 n 从键盘读取。

- (i) 假设主文件包含两个字段：学号和学生姓名。学年末，一组学生加入班级，另一组学生离开。事务文件包含学号和适当的添加或删除学生的代码。
编写一个程序创建另一个文件，包含更新后的姓名和学号列表。假设主文件和事务文件均按学号升序排列。更新后的文件也应按学号升序排列。

- (j) 给定一个文本文件，编写一个程序创建另一个文本文件，删除单词 “a”、“the”、“an”，并将每个单词替换为一个空格。

![](img/b89c7894022dcee44acd869c71d258b6_364_0.png)

- 文件 I/O 函数：
  - a) 高级：
    - i) 文本模式 - (i) 格式化 (ii) 非格式化
    - ii) 二进制模式
  - b) 低级

高级文本模式格式化文件 I/O 函数：fprintf(), fscanf()

高级文本模式非格式化文件 I/O 函数：
char - fgetc(), fputc()




int, float - 无函数
string - fgets(), fputs()

- I/O 始终使用合适大小的缓冲区进行
- 高级文件 I/O 函数自行管理缓冲区
- 使用低级文件 I/O 函数时，我们需要自行管理缓冲区

- 打开和关闭文件的函数：
  - 高级 - fopen(), fclose()
  - 低级 - open(), close()

- `FILE *fp = fopen ( "temp.dat", "r" ) ;`
- FILE 是在 stdio.h 中声明的结构
- fopen() - 创建缓冲区，创建结构
- - 返回结构地址并赋给 fp

- `ch = fgetc ( fp ) ;` - 读取字符，将指针移至下一个字符
- 返回读取字符的 ASCII 值
- 如果没有字符可供读取，则返回 EOF

- 逐字符读取文件直到到达末尾：
  ```
  while ( ( ch = fgetc ( fp ) ) != EOF)
  ```

- 逐行读取文件直到到达末尾：
  ```
  char str[ 80 ] ;
  while ( fgets ( fp, str, 79 ) != NULL )
  ```

- EOF 和 NULL 是在 stdio.h 中定义的宏
  ```
  #define EOF -1
  #define NULL 0
  ```

- fopen()：
  - 以文本模式打开文件进行读取 - "rt" 或 "r"
  - 以文本模式打开文件进行写入 - "wt" 或 "w"
  - 以二进制模式打开文件进行读取 - "rb"
  - 以二进制模式打开文件进行写入 - "wb"

- 差异：
  - `fs = fopen ( s, "r" ) ;` - 如果文件不存在，则返回 NULL

如果存在，则返回 FILE 结构的地址
- `ft = fopen ( t, "w" ) ;` - 如果文件不存在，则创建新文件
- 如果存在，则覆盖文件
- `fclose ( fs ) ;` - 释放缓冲区
- `fclose ( ft ) ;` - 将缓冲区写入磁盘，释放缓冲区

- 以文本模式读取/写入文件记录：
  ```
  struct emp e = { "Ajay", 24, 4500.50 } ;
  fprintf ( fp, "%s %d %f\n", e.name, e.age, e.sal ) ;
  while ( fscanf ( fp, "%s %d %f\n", e.name, &e.age, &e.sal ) != EOF )
  ```

- 以二进制模式读取/写入文件记录：
  ```
  struct emp e = { "Ajay", 24, 4500.50 } ;
  fwrite ( &e, sizeof ( e ), 1, fp ) ;
  while ( fread ( &e, sizeof ( e ), 1, fp ) != EOF )
  ```

- 移动文件中的指针：
  ```
  fseek ( fp, 512L, SEEK_SET ) ;
  ```
  将指针从文件开头移动 512 字节

- 其他宏：
  - SEEK_END - 从文件末尾
  - SEEK_CUR - 从指针的当前位置

- 使用低级文件 I/O 函数读取/写入 512 字符的缓冲区：
  ```
  int in, out ; char buffer[ 512 ] ;
  out = open ( "trial.dat", O_WRONLY | O_BINARY | O_CREAT ) ;
  in = open ( "sample.dat", O_RDONLY | O_BINARY ) ;
  write ( out, buffer, 512 ) ;
  n = read ( in, buffer, 512 ) ; /* n - no. of bytes read successfully */
  ```

- 进行低级文件 I/O 时包含三个文件：
  ```
  #include <fcntl.h>
  #include <sys/stat.h>
  #include <sys/types.h>
  ```

# 输入/输出中的 20 个更多问题

![](img/b89c7894022dcee44acd869c71d258b6_367_0.png)

> 越多越好...

你是否曾好奇过，有些程序如何能直接在命令行接收输入？又是如何轻松地重定向输入和输出的？其实没什么了不起的，只要你读完本章就明白了...

## 目录

- 使用 argc 和 argv
- 检测读写错误
- 标准文件指针
- I/O 重定向
  - 重定向输出
  - 重定向输入
  - 同时双向重定向
- 练习
- KanNotes

在第 18 章和第 19 章中，我们了解了 C 语言中控制台 I/O 和文件 I/O 操作是如何进行的。还有与输入/输出相关的一些问题需要理解。这些问题有助于使 I/O 操作更加优雅。

### 使用 argc 和 argv

在执行第 18 章中的文件复制程序时，系统会提示输入源文件名和目标文件名。程序不应该提示我们输入这些文件名，而应能够在命令提示符下以如下形式提供它们：

filecopy PR1.C PR2.C

其中，‘filecopy’ 是我们 C 程序的可执行形式，‘PR1.C’ 是源文件名，‘PR2.C’ 是目标文件名。如果使用命令窗口，命令提示符为 C:\>；如果使用 Windows，则为 Windows；如果使用 Linux，则为 $ 提示符。

这种改进可以通过将源文件名和目标文件名传递给 main() 函数来实现。下面的程序对此进行了说明。

```
#include <stdio.h>
#include <conio.h>
int main(int argc, char *argv[])
{
    FILE *fs, *ft;
    char ch;
    if (argc != 3)
    {
        puts("Improper number of arguments\n");
        exit(0);
    }
    fs = fopen(argv[1], "r");
    if (fs == NULL)
    {
        puts("Cannot open source file\n");
        exit(2);
    }
    ft = fopen(argv[2], "w");
    if (ft == NULL)
    {
        puts("Cannot open target file\n");
    }
    while (1)
    {
        ch = fgetc(fs);
        if (ch == EOF)
            break;
        else
            fputc(ch, ft);
    }
    fclose(fs);
    fclose(ft);
    return 0;
}
```

我们在命令提示符下传递给 main() 的参数称为命令行参数。main() 函数可以有两个参数，传统上命名为 argc 和 argv。其中，argv 是指向字符串的指针数组，argc 是一个 int，其值等于 argv 指向的字符串数量。

程序执行时，命令行上的字符串会被传递给 main()。更准确地说，命令行上的字符串存储在内存中，第一个字符串的地址存储在 argv[0] 中，第二个字符串的地址存储在 argv[1] 中，依此类推。参数 argc 被设置为命令行上给出的字符串数量。例如，在我们的示例程序中，如果在命令提示符下输入：

```
mcopy PR1.C PR2.C
```

那么，

argc 将包含 3
argv[0] 将包含字符串 'filecopy' 的基地址
argv[1] 将包含字符串 'PR1.C' 的基地址
argv[2] 将包含字符串 'PR2.C' 的基地址

每当我们向 main() 传递参数时，检查是否传递了正确数量的参数是一个好习惯。在我们的程序中，这是通过以下方式完成的：

```
if ( argc != 3 )
    {
        printf ( "Command line argument error!\n" );
        exit ( 1 );
    }
```

程序的其余部分与之前的文件复制程序相同。

最后一点评论... 我们在程序中使用的 while 循环可以写成更紧凑的形式，如下所示。

```
while ( ( ch = fgetc ( fs ) ) != EOF )
    {
        fputc ( ch, ft );
    }
```

这样可以避免使用无限循环和 break 语句来退出循环。这里，首先 fgetc(fs) 从文件中获取字符，将其赋给变量 ch，然后将 ch 与 EOF 进行比较。请记住，有必要将表达式

```
ch = fgetc ( fs )
```

放在一对括号内，以便首先将读取的字符赋给变量 ch，然后再将其与 EOF 进行比较。

还有另一种编写 while 循环的方式，如下所示。

```
while ( !feof ( fs ) )
    {
        ch = fgetc ( fs );
        fputc ( ch, ft );
    }
```

这里，feof() 是一个宏，如果未到达文件末尾，则返回 0。因此我们使用 ! 运算符将此 0 取反为真值。当到达文件末尾时，feof() 返回非零值，! 将其变为 0，由于条件现在评估为假，while 循环终止。

请注意，以下三种打开文件的方法是相同的，因为在每种方法中，本质上都是将字符串的基地址（指向字符串的指针）传递给 fopen()。

```
fp = fopen ( "PR1.C", "r" );
```

### 检测读写错误

并非每次对文件执行读取或写入操作时都能成功。因此，必须有一种机制来测试我们的读写尝试是否成功。

标准库函数 `ferror()` 报告文件读写操作期间可能发生的任何错误。如果读写成功，它返回零；如果失败，则返回非零值。下面的程序说明了 `ferror()` 的用法：

```
#include <stdio.h>
int main( )
{
    FILE *fp;
    char ch;
    fp = fopen( "TRIAL", "w" );
    while ( !feof( fp ) )
    {
        ch = getc( fp );
        if ( ferror(fp) )
        {
            printf( "Error in reading file\n" );
            break;
        }
        else
            printf( "%c", ch );
    }
    fclose( fp );
    return 0 ;
}
```

在这个程序中，`fgetc()` 函数显然第一次就会失败，因为文件是以写入方式打开的，而 `fgetc()` 正在尝试从文件中读取。一旦发生错误，`ferror()` 返回非零值，`if` 块将被执行。我们可以不使用 `printf()` 打印错误消息，而是使用标准库函数 `perror()`，它打印编译器指定的错误消息。因此，在上面的程序中，`perror()` 函数可以如下使用。





if (fopen( ))
{
    printf ( "TRIAL" );
    fprintf;
}

当发生错误时，显示的错误消息为：

TRIAL: 权限被拒绝

这意味着我们可以用任意自选的消息置于系统错误消息之前。在我们的程序中，我们只是用文件名替换了错误消息。

## 标准文件指针

要对文件执行读取或写入操作，需要使用 fopen( ) 设置一个指向该文件的文件指针。大多数操作系统也预定义了三个标准文件的指针。要访问这些指针，无需使用 fopen( )。这些标准文件指针如图 20.1 所示。

| 标准文件指针 | 描述 |
| :--- | :--- |
| stdin | 标准输入设备（键盘） |
| stdout | 标准输出设备（显示器） |
| stderr | 标准错误设备（显示器） |

图 20.1

因此，如果使用语句 ch = fgetc ( stdin )，它将从键盘而非文件读取一个字符。可以使用此语句而无需调用 fopen( ) 或 fclose( ) 函数。

## I/O 重定向

大多数操作系统都集成了一个强大的功能，允许程序从文件读取和向文件写入，即使该功能未在程序中实现。这通过称为“重定向”的过程完成。

通常，C 程序从标准输入设备（假设为键盘）接收输入，并将输出发送到标准输出设备（假设为显示器）。换句话说，操作系统对输入应来自何处、输出应发往何处做出某些假设。重定向允许我们更改这些假设。

例如，使用重定向，程序通常发送到显示器的输出可以发送到磁盘或打印机，而无需在程序中真正为此做准备。这通常比在程序中提供单独的函数来写入磁盘或打印机更方便、更灵活。同样，重定向可用于将信息直接从磁盘文件读入程序，而不是从键盘接收输入。

要使用重定向功能，只需从命令提示符执行程序，在适当位置插入重定向符号。让我们借助一个程序来理解此过程。

### 重定向输出

让我们看看如何将程序的输出从屏幕重定向到文件。我们先考虑下面所示的简单程序。

```
* File name: util.c */
#include <stdio.h>
int main( )
{
    char ch ;
    while ( ( ch = getchar( ) ) != EOF )
        fputc ( ch, stdout ) ;
    return 0 ;
}
```

编译此程序后，将得到可执行文件 UTIL.EXE。通常，执行此文件时，`fputc( )` 函数会将我们输入的任何内容打印到屏幕上，直到输入 Ctrl-Z，此时程序将终止，如下面的示例运行所示。Ctrl-Z 字符通常称为文件结束字符。

```
C>UTIL.EXE
perhaps I had a wicked childhood,
perhaps I had a miserable youth,
but somewhere in my wicked miserable past,
must have been a moment of truth
```

现在让我们看看使用重定向以不同方式调用此程序时会发生什么：

```
C> POEM > POEM.TXT
```

这里我们将输出重定向到文件 POEM.TXT。我们能证明输出确实已进入文件 POEM.TXT 吗？可以，通过在任何编辑器中打开文件 POEM.TXT。你会看到我们输入的内容位于文件中。重定向运算符 '>' 会导致任何原本要发送到屏幕的输出被写入运算符后面跟随的文件名所指定的文件。

请注意，要重定向到文件的数据不需要由用户在键盘上输入；程序本身可以生成它。任何通常发送到屏幕的输出都可以重定向到磁盘文件。例如，考虑下面用于在屏幕上生成 ASCII 表的程序：

```
* Program to print ASCII table */
#include <stdio.h>
main()
{
    int i;
    for (i=0; i<=255; i++ )
    {
        printf("%c %d \n", i, i);
    }
    return 0;
}
```

编译此程序并在命令提示符下使用重定向运算符执行后，

```
C> ASCII.EXE > TABLE.TXT
```

输出将写入文件。每当你想要将输出捕获到文件而不是在屏幕上显示时，此功能都很有用。

### 重定向输入

我们也可以将输入重定向到程序，使程序从文件读取字符，而不是从键盘读取。让我们现在看看如何实现这一点。

要重定向输入，我们需要一个包含要显示内容的文件。假设我们使用名为 NEWPOEM.TXT 的文件，其中包含以下行：

```
Let's start at the very beginning.
A very good place to start!
```

我们假设使用某个文本编辑器已将这些行放入文件 NEWPOEM.TXT。现在，我们在文件前使用输入重定向运算符 '<'，如下所示。

```
C> type < NEWPOEM.TXT
Let's start at the very beginning.
A very good place to start!
```

这些行会打印到屏幕上，无需我们再做任何努力。

### 同时双向重定向

输入和输出的重定向可以同时进行；程序的输入可以通过重定向来自文件，同时其输出可以重定向到文件。这样的程序称为过滤器。以下命令演示了此过程：

```
C> UTIL.EXE < NEWPOEM.TXT > POETRY.TXT
```

在这种情况下，我们的程序从文件 NEWPOEM.TXT 接收重定向的输入，而不是将输出发送到屏幕，而是将其重定向到文件 POETRY.TXT。

使用这种多重重定向时，不要尝试将输出发送到正在接收输入的同一文件。这是因为输出文件在写入前会被擦除。因此，当我们设法从文件接收输入时，它已经被擦除了。

重定向是开发实用程序以检查或修改文件中数据的强大工具。另一个操作系统运算符可用于直接关联两个程序，使一个程序的输出直接馈入另一个程序，而无需涉及文件。这称为“管道”，使用运算符 ‘|’（称为 pipe）完成。我们不会深入探讨此主题，但你可以在操作系统帮助中阅读相关内容。

## 练习

### [A] 回答以下问题

### (a) 你将如何使用以下程序：

- 将一个文件的内容复制到另一个文件。
- 创建一个新文件并向其中添加一些文本。
- 显示现有文件的内容。

```
# include <stdio.h>
int main( )
{
    char ch, str[ 10 ] ;
    while ( ( ch = fgetc ( stdin ) ) != -1 )
        fputc ( ch, stdout ) ;
    return 0 ;
}
```

### (b) 判断正误：

- 1. 即使定义不带参数的 **main( )** 函数，也可以在命令行发送参数。
- 2. 使用标准文件指针时，无需使用 **fopen( )** 打开文件。
- 3. **argv** 数组的第零个元素始终是可执行文件的名称。

### (c) 编写一个使用命令行参数的程序，在文件中查找一个单词并将其替换为指定单词。程序的用法如下所示。

```
C> change <old word> <new word> <filename>
```

### (d) 编写一个可在命令提示符下用作计算实用程序的程序。程序的用法如下所示。

```
C> calc <switch> <n> <m>
```

其中，**n** 和 **m** 是两个整数操作数。**switch** 可以是任何算术运算符。输出应为操作的结果。

- C> 和 # 分别称为 Windows 和 Linux 中的命令提示符
- 命令行参数是从命令行提供给 main( ) 的参数
- 命令行参数在 main( ) 中通过变量 argc 和 argv 收集
  - argc - 参数计数
  - argv - 参数向量（数组）
  - 除 argc、argv 之外的任何变量名均可
- char *argv[] 是指向字符串的指针数组。因此所有参数都作为字符串接收，它们的地址存储在 argv[] 中
- 读取/写入文件时的错误可以使用 ferror( ) 检测并使用 perror( ) 报告：
  - ch = fgetc ( fp ) ;
  - if ( ferror( ) )
  - perror ( "ERROR while reading" ) ;
- 大多数操作系统为三个标准文件预定义指针：
  - stdin - 标准输入设备（键盘）
  - stdout - 标准输出设备 - 显示器
  - stderr - 标准错误设备 - 显示器
- 使用和释放这些指针时，无需使用 fopen( ) 和 fclose( )
- 语句 ch = fgetc ( stdin ) 将从键盘读取一个字符
- 如果程序使用 stdin，则在命令提示符下使用 < 可以将输入重定向为从文件接收
- 如果程序使用 stdout 和 stderr，则在命令提示符下使用 > 可以将输出和错误消息重定向到文件
- 运算符 < 和 > 称为重定向运算符





# 21 对位进行操作

![](img/b89c7894022dcee44acd869c71d258b6_379_0.png)

> "一位一位，我拿走一个字节..."

char 是一个字节长，char 是 C 程序中我们可以处理的最小实体。但是，有时我们可能想要访问或操作字节中的单个位。如何做到这一点？嗯，本章有答案...

## 目录

- 位编号与转换
- 位操作
- 取反运算符
- 右移和左移运算符
  - << 运算符的用途
- 按位 AND、OR 和 XOR 运算符
  - & 运算符的用途
  - | 运算符的用途
  - ^ 运算符的用途
- showbits() 函数
- 按位复合赋值运算符
- 程序
- 练习
- KanNotes

迄今为止，我们能够在内存中操作的最小元素是一个字节，即一个 char。然而，我们尚未尝试查看字节内部，看看它是如何由单个位构成的，以及这些位如何被操作。能够在位级别上进行操作，在编程中可能非常重要，尤其是当程序必须与硬件交互时。让我们现在深入字节内部，看看它是如何构建的，以及如何有效地操作它。

## 位编号与转换

位（Binary Digit 的缩写）是最基本的信息单位。它可以取值 0 或 1。4 个位组成一个半字节，8 个位组成一个字节，16 个位组成一个字，32 个位组成一个双字。位从零开始编号，从右到左递增，如图 21.1 所示。

C 语言理解十进制、八进制和十六进制编码系统。它不理解二进制编码系统。与此相反，硬件只理解二进制。因此，在为硬件编程时，我们经常需要将二进制数转换为十进制或十六进制数。让我们看看这种转换如何完成。图 21.1 显示了二进制值 10110110 和 00111100 如何转换为十进制数。

```
7 6 5 4 3 2 1 0
1 0 1 1 0 1 1 0
0 * 2^0 + 1 * 2^1 + 1 * 2^2 + 0 * 2^3 + 1 * 2^4 + 1 * 2^5 + 0 * 2^6 + 1 * 2^7
= 2 + 4 + 16 + 32 + 128
= 182
```

```
7 6 5 4 3 2 1 0
0 0 1 1 1 1 0 0
0 * 2^0 + 0 * 2^1 + 1 * 2^2 + 1 * 2^3 + 1 * 2^4 + 1 * 2^5 + 0 * 2^6 + 0 * 2^7
= 4 + 8 + 16 + 32
= 60
```

图 21.1

如您从图 21.1 中所见，二进制到十进制的转换过程涉及记住 2 的幂。如果二进制数是 8 位数，这还好，但如果是 16 位数，那么记住 2¹⁵、2¹⁴、2¹³ 等幂就很困难了。一个更简单的方法是将二进制数转换为十六进制数。在十六进制编码系统中，每个数字是由 0 到 9 和 A 到 F 的数字组合构建的。数字 A 到 F 是用于表示值 10 到 15 的符号。每个十六进制数字可以用一个 4 位半字节表示，如图 21.2 所示。

| 十六进制 | 二进制 | 十六进制 | 二进制 | 十六进制 | 二进制 | 十六进制 | 二进制 |
|----------|--------|----------|--------|----------|--------|----------|--------|
| 0 | 0000 | 4 | 0100 | 8 | 1000 | C | 1100 |
| 1 | 0001 | 5 | 0101 | 9 | 1001 | D | 1101 |
| 2 | 0010 | 6 | 0110 | A | 1010 | E | 1110 |
| 3 | 0011 | 7 | 0111 | B | 1011 | F | 1111 |

图 21.2

使用图 21.2，将二进制值转换为其等效的十六进制值非常容易。这在图 21.3 中显示。

![](img/b89c7894022dcee44acd869c71d258b6_382_0.png)

图 21.3

您会同意，与将二进制数表示为十进制相比，以十六进制表示是一种更简单的方法，因为它既不涉及乘法也不涉及加法。快来，二进制 1100 的十六进制是什么？没错——C。您已经掌握了窍门。稍加练习，即使是很长的数字也容易翻译成十六进制。因此，二进制 1100 0010 0011 1010 是十六进制 C53A。

## 位操作

现在我们已经了解了位编号和二进制到十六进制的转换过程，是时候访问和操作位了。以下是我们可能希望对位执行的一些操作示例：

- (a) 将位 3 设置为 0
- (b) 将位 5 设置为 1
- (c) 检查位 6 是 1（开）还是 0（关）

在 (a) 和 (b) 中，位正在被操作（写操作），而在 (c) 中，位正在被访问（读操作）。为了能够访问或操作单个位，C 语言提供了一组强大的运算符。这些运算符在图 21.4 中显示。

| 运算符 | 含义 |
|--------|------|
| ~ | 取反 |
| >> | 右移 |
| << | 左移 |
| & | 按位 AND |
| \| | 按位 OR |
| ^ | 按位 XOR（异或） |

这些运算符可以作用于 ints 和 chars，但不能作用于 floats 和 doubles。在我们检查这些运算符之前，让我向您介绍一个名为 showbits() 的函数。它的工作是显示它接收的值的二进制等效值。我们将在多个地方使用这个函数，但我们将在本章末尾才讨论其详细信息。让我们现在逐一探索各种按位运算符。

## 取反运算符

对一个数取反时，其中所有的 1 都变为 0，所有的 0 都变为 1。例如，65 的取反，即 01000001（65 的二进制等效值）的取反是 10111110。取反运算符由符号 ~（波浪号）表示。以下程序展示了取反运算符的作用：

```
#include <stdio.h>
int main( )
{
    unsigned int ch = 65 ;
    ...
    printf( "%c %d %d\n", ch );
    printf( "%c %d %d\n", ch );
    printf( "%c %d %d\n", ch );
    printf( "%c %d %d\n", ch );
    return 0 ;
}
```

执行时，程序产生以下输出：

```
ch = 222
~ch = df
~ch = 191
~ch = 0xDF
```

这里 ch 包含值 32，其二进制等效值为 00100000。对它取反，我们得到 11011111，十进制为 223。正如我们之前学到的，11011111 的十六进制等效值是 DF。如果我们使用 %x，十六进制等效值以小写打印；如果使用 %X，则以大写打印。#X 在十六进制数前打印 0x。

## 右移和左移运算符

右移运算符由 >> 表示。它需要两个操作数。因此，ch >> 3 将 ch 中的所有位向右移动三位。同样，ch >> 5 将所有位向右移动 5 位。如果 ch 包含位模式 11010111，那么 ch >> 1 将给出 01101011，ch >> 2 将给出 00110101。

请注意，当位向右移动时，左侧会产生空白。这些空白会被零填充。

左移运算符（<<）与右移运算符（>>）类似，唯一的区别是位向左移动，并且每移动一位，就在数字的右侧添加一个 0。

以下程序演示了 >> 和 << 运算符的用法：

```
#include <stdio.h>
void showbits( unsigned char )
int main()
{
    unsigned char num = 225, k;
    printf( "\nDecimal %d is same as binary ", num );
    showbits( num );
    k = num >> 1;
    printf( "\n\n%d right shift 1 gives ", num ); showbits( k );
    k = num >> 2;
    printf( "\n%d right shift 2 gives ", num ); showbits( k );
    k = num << 1;
    printf( "\n%d left shift 1 gives ", num ); showbits( k );
    k = num << 2;
    printf( "\n%d left shift 2 gives ", num ); showbits( k );
    return 0;
}

void showbits( unsigned char n )
{
    int i;
    unsigned char j, k, andmask;
    for ( i = 7 ; i >= 0 ; i-- )
    {
        j = i;
        andmask = 1 << j;
        k = n & andmask;
        k == 0 ? printf( "0" ) : printf( "1" );
    }
}
```

上述程序的输出将是...

```
Decimal 225 is same as binary 11100001
225 right shift 1 gives 01110000
225 right shift 2 gives 00111000
225 left shift 1 gives 11000010
225 left shift 2 gives 10000100
```

请注意，如果操作数是 2 的倍数，那么将操作数向右移动 1 位相当于将其除以 2 并忽略余数。因此，

```
64 >> 1 gives 32
64 >> 2 gives 16
128 >> 2 gives 32
```

但是，

```
27 >> 1 is 13
49 >> 1 is 24
```





同样，左移 1 位相当于乘以 2。

## 需要注意的事项

在表达式 a >> b 中，如果 b 为负数，则结果不可预测。如果 a 为负数，则其最左位（符号位）将为 1。对 a 进行右移时，将导致符号位扩展。例如，如果 a 包含 -5，则其二进制等效值为 11111011。将其右移 1 位后，最右位（即 1）会丢失；其他位向右移动一位，且符号位被扩展，即保留为 1。这将产生 11111101，其值等于 -3。下面的程序将帮助你清晰地了解这一点：

```
#include <stdio.h>
void showbits(unsigned char);
int main()
{
    char num = -5, j, k;
    printf("\nDecimal %d is same as binary ", num);
    showbits(num);
    for (j = 1; j <= 3; j++)
    {
        k = num >> j;
        printf("\n%d right shift %d gives ", num, j);
        showbits(k);
    }
    return 0;
}
```

```
void showbits(unsigned char n)
{
    int i;
    unsigned char j, k, andmask;
    for (i = 7; i >= 0; i--)
    {
        j = 1;
        andmask = 1 << i;
        k = n & andmask;
        k == 0 ? printf("0") : printf("1");
    }
}
```

上面程序的输出如下...

```
00001111
11111101
11111110
11111100
```

## << 运算符的用途

左移运算符常用于创建某个特定位被置为 1 的数字。例如，我们可以使用表达式 1 << 3 创建一个第 3 位被置为 1 的数字。1 的二进制值为 00000001。将其左移 3 位后得到 00001000。因此，我们能够创建一个第 3 位被置为 1 的值。在编写与硬件交互的程序，或构建嵌入式系统或 IoT 系统时，此类操作经常需要。因此，通常使用如下所示的宏来完成。

```
#define _BV(n) (1 << n)
```

_BV 宏代表位值（Bit Value）。其参数指示使用该宏时数字中哪一位将被置位。如你所料，在处理宏 _BV(3) 时，它将被展开为 1 << 3。

## 按位 AND、OR 和 XOR 运算符

这些运算符分别使用 &、| 和 ^ 表示。它们都作用于同一类型（char 或 int）的两个操作数。第二个操作数通常称为掩码。这些运算符对位对进行操作以生成结果位。决定结果位值的规则由图 21.5 所示的真值表给出。

![](img/b89c7894022dcee44acd869c71d258b6_387_0.png)

图 21.5

下面的示例展示了使用这些运算符时会发生什么。图 21.5 中给出的规则逐对应用于每一对位，以获得结果。请通读真值表，确认获得的结果确实正确。

```
10110101 Original Value      10110101      10110101
& 00100000 AND mask          | 00100000      ^ 00100000
00100000 Result              00100000      00100000
```

因此，必须清楚，操作是针对单个位执行的，对一对位执行的操作与对其他位对执行的操作完全独立。

## & 运算符的用途

& 运算符用于两种情况：

- (a) 检查操作数的某个特定位是开启还是关闭。
- (b) 关闭某个特定位。

以下示例将讨论这两种用法。

假设，从位模式 10101101（0xAD）中，我们想检查第 5 位是开启（1）还是关闭（0）。由于我们要检查第 5 位，AND 操作的第二个操作数应为 00100000。这个第二个操作数通常称为 AND 掩码。AND 操作如下所示。

```
10101101 Original bit pattern
00100000 AND mask
00100000 Resulting bit pattern
```

得到的结果值为 32（或 0x20），与第二个操作数的值相同。结果为 32（或 0x20）是因为第一个操作数的第 5 位是开启的。如果它是关闭的，则结果位模式中的第 5 位将计算为 0，完整的位模式将为 00000000。

因此，根据第一个操作数中要检查的位号，我们确定第二个操作数，对这两个操作数进行 AND 运算后，结果决定该位是开启还是关闭。如果位是开启（1），则结果值将是一个非零值，等于第二个操作数的值。如果位是关闭（0），则结果为零，如上所示。

现在让我们关注 AND 运算符的第二种用法。如你所见，在位模式 10101101（0xAD）中，第 3 位是开启的。要将其关闭，我们需要将第 3 位与 0 进行 AND 运算。在此过程中，模式中其他位的值不应受到干扰。为此，我们需要将其他位与 1 进行 AND 运算。此操作如下所示。

- 10101101 原始位模式
- 11110111 AND 掩码
- 10100101 结果位模式

下面的程序将此逻辑付诸实践：

```
#include <stdio.h>
void showbits(unsigned char);
int main()
{
    unsigned char num = 0xAD, j;
    printf("\nValue of num = ");
    showbits(num);
    j = num & 0x20;
    if (j == 0)
        printf("\nIts fifth bit is off");
    else
        printf("\nIts fifth bit is on");
    j = num & 0x08;
    if (j == 0)
        printf("\nIts third bit is off");
    else
    {
        printf("\nIts third bit is on");
        num = num & 0xF7;
        printf("\nNew value of num = ");
        showbits(num);
        j = num & 0x08;
        if (j == 0)
            printf("\nNow its third bit is turned off");
    }
    return 0;
}
void showbits(unsigned char n)
{
    int i;
    unsigned char j, k, andmask;
    for (i = 7; i >= 0; i--)
    {
        j = 1;
        andmask = 1 << i;
        k = n & andmask;
        k == 0 ? printf("0") : printf("1");
    }
}
```

以下是输出...

```
Value of num = 10101101
Its fifth bit is on
Its third bit is on
New value of num = 10100101
Now its third bit is turned off
```

请注意下面语句中 & 运算符的用法：

```
j = num & 0x20;
j = num & 0x08;
num = num & 0xF7;
```

乍一看，这些语句并未指明通过它们执行了什么操作。因此，更好的做法是使用如下所示的宏 _BV。

```
#define _BV(x) (1 << x)
j = num & _BV(5);
j = num & _BV(3);
num = num & ~_BV(3);
```

在最后一条语句中，_BV(3) 将产生 00001000，该数的按位取反将得到 11110111。

## | 运算符的用途

按位 OR 运算符通常用于将数字中的某个特定位置为开启。

让我们考虑位模式 11000011。如果我们想将第 3 位置为开启，则要使用的 OR 掩码应为 00001000。请注意，掩码中的所有其他位都设置为 0，只有我们希望在结果值中设置为开启的那一位被设置为 1。下面是实现此目的的代码片段。

```
void main()
{
    unsigned char num = 0xC3;
    num = num | _BV(3);
}
```

## ^ 运算符的用途

XOR 运算符用于切换（更改）位的开启或关闭状态。一个数与另一个数进行两次 XOR 运算后会得到原始数字。下面的程序展示了这一点：

```
#include <stdio.h>
int main()
{
    unsigned char b = 0x32; /* Binary 00110010 */
    b = b ^ 0x0C;
    printf("%#02x\n", b); /* this will print 0x3E */
    b = b ^ 0x0C;
    printf("%#02x\n", b); /* this will print 0x32 */
    return 0;
}
```

## showbits() 函数

在本章中，我们多次使用了这个函数。现在我们对按位运算符有了足够的了解，因此能够理解它。函数如下，随后是简要说明。

```
void showbits(unsigned char n)
{
    int i;
    unsigned char k, andmask;
    for (i = 7; i >= 0; i--)
    {
        andmask = 1 << i;
        k = n & andmask;
        k == 0 ? printf("0") : printf("1");
    }
}
```

该函数所做的一切是，使用 AND 运算符和变量 andmask，检查 n 的各个位的状态。如果位是关闭的，我们打印 0，否则打印 1。

第一次循环时，变量 andmask 将包含值 10000000，该值通过将 1 左移七位得到。如果 n 的最高位（最左位）的值为 0，则 k 将包含值 0，否则将包含非零值。如果 k 包含 0，则 printf() 将打印 0，否则将打印 1。

第二次循环时，i 的值递减，因此 andmask 的值发生变化，现在将为 01000000。这将检查下一个最高位是 1 还是 0，并相应地将其打印出来。相同的操作会对数字中的所有位重复。

## 按位复合赋值运算符

考虑以下按位运算：

```
unsigned char a = 0xFA, b = 0xA7, c = 0xFF, d = 0xA3, e = 0x43;
a = a << 1;
b = b >> 2;
c = c & 0x2A;
d = d | 0x4A;
e = e ^ 0x21;
```

这些操作可以按如下所示更优雅、更紧凑的方式编写。

```
unsigned char a = 0xFA, b = 0xA7, c = 0xFF, d = 0xA3, e = 0x43;
a <<= 1;
b >>= 2;
c &= 0x2A;
d |= 0x4A;
e ^= 0x21;
```





位运算复合赋值运算符 <<=、>>=、|=、&= 和 ^= 被称为位运算复合赋值运算符。注意不存在运算符 ~= 。这是因为 ~ 是一元运算符，只需要一个操作数。

![](img/b89c7894022dcee44acd869c71d258b6_393_0.png)

## 问题 21.1

编写一个函数，计算通过键盘输入的任何整数的阶乘值。

颜色信息将存储在名为 color 的 unsigned char 变量的位中。位号 0 到 6 分别代表彩虹的 7 种颜色，即位 0 代表紫色，1 代表靛青色，依此类推。编写一个程序，提示用户输入一个数字，并根据该数字报告该数字代表彩虹中的哪些颜色。

### 程序

```c
/* To determine the color */
#include <stdio.h>
#define _BV(x) (1 << x)
void showbits ( unsigned char n );
int main ( )
{
    unsigned char color, i;
    ...
    char *rbcolors[ ] = { "Violet", "Indigo", "Blue", "Green",
                         "Yellow", "Orange", "Red" } ;
    printf ( "\nEnter any number : " ) ;
    scanf ( "%d", &c ) ;
    color = ( unsigned char ) c ;
    printf ( "Colors represented are:\n" ) ;
    for ( i = 0 ; i < 6 ; i++ )
    {
        if ( ( color & _BV ( i ) ) == _BV ( i ) )
            printf ( "%s\n", rbcolors[i] ) ;
    }
    return 0 ;
}
```

## 问题 21.2

结构体中的时间字段长度为 2 字节。小时、分钟和秒的不同位分布如图 21.6 所示。编写一个函数，接收 2 字节的时间，并将小时、分钟和秒返回给调用函数。

![](img/b89c7894022dcee44acd869c71d258b6_394_0.png)

### 图 21.6

### 程序

```c
/* Program to display hour, minute, and seconds */
#include <stdio.h>
void display ( unsigned short int time ) ;
int main( )
{
    unsigned short int time ;
    puts ( "Enter any number less than 32767 : " ) ;
    scanf ( "%hu", &time ) ;
    display ( time ) ;
    return 0 ;
}
void display ( unsigned short int tm )
{
    unsigned short int hours, minutes, seconds, temp ;
    hours = tm >> 11 ;
    temp = tm << 5 ;
    minutes = temp >> 10 ;
    temp = tm << 11 ;
    seconds = ( temp >> 11 ) * 2 ;
    printf( "Total Seconds = %d\n", tm );
    printf( "Hours = %d\n", hours );
    printf( "Minutes = %d\n", minutes );
    printf( "Seconds = %d\n", seconds );
}
```

### 输出

```
Enter any number less than 32767 :
35000
Total Seconds = 35000
Hours = 9
Minutes = 36
Seconds = 40
```

## [A]：回答以下问题：

- (a) 在一项校际竞赛中，板球、篮球、足球、曲棍球、草地网球、乒乓球、卡罗和国际象棋等各种体育项目在不同学院之间进行。某特定学院赢得的比赛信息存储在名为 game 的整数变量的位号 0、1、2、3、4、5、6、7 和 8 中，分别对应各项目。赢得 5 场或更多比赛的学院将获得“全场冠军”奖杯。如果通过键盘输入一个表示上述位模式的数字，请编写一个程序，找出该学院是否获得了“全场冠军”奖杯，并列出该学院赢得的比赛名称。

- (b) 一种动物可能是犬科（犬、狼、狐狸等）、猫科（猫、猞猁、美洲豹等）、鲸目（鲸、独角鲸等）或有袋类（考拉、袋熊等）。某特定动物是犬科、猫科、鲸目还是有袋类的信息，分别存储在名为 type 的整数变量的位号 0、1、2 和 3 中。变量 type 的位号 4 存储该动物是食肉动物还是食草动物的信息。

对于以下动物，完成程序以确定该动物是食草动物还是食肉动物。同时确定该动物是犬科、猫科、鲸目还是有袋类。

```c
struct animal
{
    char name[ 30 ] ; int type ;
}
struct animal a = { "OCELOT", 18 } ;
```

- (c) 为了节省磁盘空间，学生信息存储在一个整数变量中。如果位号 0 为 1，则表示一年级学生；位号 1 到 3 分别存储二年级、三年级和四年级学生。位号 4 到 7 存储机械、化学、电子和计算机科学专业。其余位存储房间号。4 名学生的此类数据存储在以下数组中：

```c
int data[] = { 273, 548, 786, 1096 } ;
```

编写一个程序，使用此数据并显示学生的信息。

- (d) 以下程序的输出将是什么：

```c
#include <stdio.h>
int main( )
{
    int i = 32, j = 65, k, l, m, n, o, p ;
    k = i | 35 ;   l = 'k' ;   m = i & j ;
    n = j ^ 32 ;   o = j << 2 ;   p = i >> 5 ;
    printf( " k = %d l = %d m = %d\n", k, l, m ) ;
    printf( " n = %d o = %d p = %d\n", n, o, p ) ;
    return 0 ;
}
```

## (f)：回答以下问题：

- (a) 以下二进制数的十六进制等效值是什么：
  - 01011010       11000011
  - 1010101001110101   1111000001011010

- (b) 使用位运算复合赋值运算符重写以下表达式：
  - a = a | 3       a = a & 0x48      b = b ^ 0x22      c = c << 2

- (c) 考虑一个无符号整数，其中最右边的位编号为 0。编写一个函数 checkbits(x, p, n)，如果从位置 "p" 开始的所有 "n" 位都置为 1，则返回 true，否则返回 false。例如，如果数字 x 中的位 4、3 和 2 都是 1，则 checkbits(x, 4, 3) 将返回 true。

- (d) 编写一个程序，将一个 8 位数字扫描到变量中，并检查其第 3、第 6 和第 7 位是否为 1。

- (e) 编写一个程序，接收一个无符号 16 位整数，然后使用位运算符交换其 2 个字节的内容。

- (f) 编写一个程序，将一个 8 位数字接收到变量中，然后交换其高 4 位和低 4 位。

- (g) 编写一个程序，将一个 8 位数字接收到变量中，然后将其奇数位设置为 1。

- (h) 编写一个程序，将一个 8 位数字接收到变量中，然后检查其第 3 位和第 5 位是否为 1。如果发现这些位为 1，则将其置为 0。

- (i) 编写一个程序，将一个 8 位数字接收到变量中，然后检查其第 3 位和第 5 位是否为 0。如果发现这些位为 0，则将其置为 1。

- (j) 使用 _BV 宏重写本章中使用的 showbits() 函数。

![](img/b89c7894022dcee44acd869c71d258b6_397_0.png)

- 位 = 二进制数字 = 信息的基本单位
- 一位可以取值 0 或 1
- 单位：4 位 = 半字节 8 位 = 字节 16 位 = 字 32 位 = 双字
- 4 种编号系统：1) 二进制 - 0, 1 2) 八进制 - 0...7 3) 十进制 - 0...9 4) 十六进制 - 0...9, A...F
- PC/笔记本电脑仅理解二进制编号系统
- C/C++ 理解八进制、十进制、十六进制编号系统

- 始终尝试将二进制转换为十六进制而不是十进制，因为在转换为十六进制时，一个半字节可以替换为其等效的十六进制数字
- 位运算：
  - 将一位设置为值 0/1 → 写操作
  - 检查位 b 是 1（开）还是 0（关）→ 读操作
- 位运算符用途：
  - ~ - 将 0 转换为 1，将 1 转换为 0
  - << >> - 从左或右移出所需数量的位
  - & - 检查一位是开还是关。关闭特定位
  - | - 打开特定位
  - ^ - 切换一位
- <<= >>= &= |= ^= - 位运算复合赋值运算符
- a = a << 5 ; 与 a <<= 5 ; 相同
- 除了 ~，所有其他位运算符都是二元运算符
- 记住：
  - 任何数与 0 进行 AND 运算结果为 0
  - 任何数与 1 进行 OR 运算结果为 1
  - 1 与 1 进行 XOR 运算结果为 0
- printf ( "%#x", var ) ; 输出带 0x 前缀的十六进制值
- _BV(2) 宏准备值为 00001000 的掩码
- _BV(4) 宏准备值为 00100000 的掩码
- _BV 宏可以定义为 #define _BV(x) 1 << x

# 22 杂项功能

![](img/b89c7894022dcee44acd869c71d258b6_399_0.png)

> "区分成年人与少年的功能..."

你不需要它们。但你也不应回避它们。这是因为，一旦你知道如何使用它们，你就已经在成为明星 C 程序员的道路上了。本章将把你引上这条道路...



## C 内容

- 枚举数据类型
  - 枚举数据类型的用途
  - 枚举是否必要？
- 使用 typedef 重命名数据类型
- 类型转换
- 位字段
- 函数指针
- 返回指针的函数
- 带可变数量参数的函数
- 联合体
  - 联合体的实用性
- volatile 限定符
- 程序
- 练习
- KanNotes

本章讨论的主题要么过于庞大，要么与主流 C 编程相差太远，因此未收录在前面的章节中。这些主题提供了一些有用的编程特性，在某些编程策略中可能大有帮助。这些包括枚举数据类型、typedef 关键字、类型转换、位字段、函数指针、带可变数量参数的函数以及联合体。让我们逐一了解它们。

## 枚举数据类型

枚举数据类型让我们有机会发明自己的数据类型，并定义该类型变量可以取哪些值。这有助于使程序清单更易读，当程序变得复杂或有多个程序员参与开发时，这将是一个优势。使用枚举数据类型还可以帮助我们减少编程错误。

例如，可以发明一个名为 mar_status 的数据类型，它可以有四个可能的值——单身、已婚、离婚或丧偶。mar_status 的 enum 声明和 mar_status 类型变量的定义如下。

```
enum mar_status
{
    single, married, divorced, widowed
};
enum mar_status person1, person2 ;
```

现在可以给这些变量赋值了。

```
person1 = married ;
person2 = divorced ;
```

请记住，不能使用原始声明中不存在的值。

因此，以下表达式会导致错误：

```
person1 = unknown ;
```

在内部，编译器将枚举符视为整数。允许值列表中的每个值都对应一个整数，从 0 开始。因此，在我们的示例中，single 存储为 0，married 存储为 1，divorced 存储为 2，widowed 存储为 3。

程序员可以通过将枚举符初始化为不同的整数值来覆盖这种赋数方式，如下所示。

```
enum mar_status
{
    single = 100, married = 200, divorced = 300, widowed = 400
};
```

## 枚举数据类型的用途

枚举变量通常用于澄清程序的操作。例如，如果我们需要在工资单程序中使用员工部门，使用 Assembly、Manufacturing、Accounts 等值而不是 0、1、2 等整数值，会使清单更易读。以下程序说明了我想表达的观点：

```
# include <stdio.h>
# include <string.h>
int main( )
{
    enum department
    {
        assembly, manufacturing, accounts, stores
    };
    struct employee
    {
        char name[ 30 ] ; int age ; enum department dept ;
    };
    struct employee e ;
    strcpy( e.name, "Lothar Matthaeus" ) ;
    e.age = 28 ;
    e.dept = manufacturing ;
    printf( "Name = %s\n", e.name ) ;
    printf( "Age = %d\n", e.age ) ;
    printf( "Department = %d\n", e.dept ) ;
    if ( e.dept == accounts )
        printf( "%s is an accountant\n", e.name ) ;
    else
        printf( "%s is not an accountant\n", e.name ) ;
    return 0 ;
}
```

以下是程序的输出...

```
Name = Lothar Matthaeus
age = 28
Department = 1
Lothar Matthaeus is not an accountant
```

现在让我们剖析一下程序。我们首先定义了数据类型 **枚举 department** 并指定了四个可能的值，即 assembly、manufacturing、accounts 和 stores。然后我们在结构体中定义了类型为 **枚举 department** 的变量 **dept**。结构体 **employee** 还有另外两个包含员工信息的元素。

程序首先为结构体中的变量赋值。语句，

```
e.dept = manufacturing ;
```

将值 manufacturing 赋给 **e.dept** 变量。这比类似下面的语句对阅读程序的任何人来说都更有信息量，

```
e.dept = 1 ;
```

程序的下一部分展示了使用 **枚举** 变量的一个重要弱点……无法在输入/输出函数（如 **scanf( )** 和 **printf( )**）中直接使用枚举值。

**printf( )** 函数不够智能，无法执行翻译；部门会被打印为 1，而不是 manufacturing。当然，我们可以编写一个函数来打印正确的枚举值，使用 **switch** 语句，但这会降低程序的清晰度。尽管如此，在许多情况下，枚举变量都是天赐之物！

## 枚举是否必要？

我们不能通过使用如下宏来实现同样的便利性和可读性吗

```
# define ASSEMBLY 0
# define MANUFACTURING 1
# define ACCOUNTS 2
# define STORES 3
```

可以，但宏有一个严重的局限性——它们具有全局作用域，而 enum 的作用域可以是全局的（如果在所有函数之外声明）或局部的（如果在函数内部声明）。

## 使用 typedef 重命名数据类型

还有一种技术，在某些情况下可以帮助澄清 C 程序的源代码。这种技术是使用 typedef 声明。其目的是重新定义现有变量类型的名称。

例如，考虑以下语句，其中类型 unsigned long int 被赋予新名称 UTL：

```
typedef unsigned long int UTL;
```

现在我们可以通过编写以下内容来声明 unsigned long int 类型的变量，

```
UTL var1, var2;
```

而不是

```
unsigned long int var1, var2;
```

因此，typedef 提供了一个很好的快捷方式。通常，使用大写字母来明确我们正在处理重命名的数据类型。

虽然在这个示例中可读性的提升可能不大，但当特定数据类型的名称很长且笨拙时（这在结构体声明中很常见），其意义可能非常重大。例如，考虑以下结构体声明：

```
struct employee
{
    char name[30] ; int age ; float bs ;
};
struct employee e ;
```

当使用 typedef 重命名时，如下所示，此结构体声明可以更易于使用。

```
typedef struct employee EMP ;
EMP e1, e2 ;
```

因此，通过减少数据类型的长度和表面复杂度，typedef 可以帮助澄清源代码清单，并节省理解程序所花费的时间和精力。

上述 typedef 也可以写成

```
typedef struct employee
{
    char name[ 30 ]; int age; float bs ;
} EMP ;
EMP e1, e2 ;
```

typedef 还可以用于重命名指针数据类型，如下所示。

```
struct employee
{
    char name[ 30 ]; int age; float bs ;
};
typedef struct employee * PEMP;
PEMP p;
```

## 类型转换

有时我们需要强制编译器显式地将表达式的值转换为特定数据类型。以下示例将说明这一点：

```
# include <stdio.h>
int main( )
{
    float a, b ;
    int x = 6, y = 4 ;
    a = x / y ;
    printf( "Value of a = %f\n", a ) ;
    b = ( float ) x / y ;
    printf( "Value of b = %f\n", b ) ;
    return 0 ;
}
```

以下是输出...

```
Value of a = 1.000000
Value of b = 1.500000
```

结果是 1.000000 而不是 1.5。这是因为 6 和 4 都是整数，因此 6 / 4 得出 1。这个 1 存储在 a 中时转换为 1.000000。但是，如果我们不想让商被截断怎么办？一个解决方案是将 x 或 y 设为 float。假设程序的其他要求不允许我们这样做。在这种情况下，我们该怎么办？使用类型转换。这包括在目标数据类型名称周围加上一对括号。在这个程序中，我们说，

```
b = ( float ) x / y ;
```

表达式 ( float ) 导致变量 x 在用于除法操作之前从 int 类型转换为 float 类型。

## 位字段

假设我们想存储关于员工的以下数据。每个员工可以：

- (a) 是男性或女性
- (b) 是单身、已婚、离婚或丧偶
- (c) 拥有八种不同爱好中的一种
- (d) 可以从公司提出的十五种不同方案中任选一种来追求他的/她的爱好

这意味着我们需要 1 位来存储性别，2 位来存储婚姻状况，3 位来存储爱好，4 位来存储方案（其中一个值用于那些不希望使用任何方案的人）。因此，我们总共需要 10 位来存储这些数据。那么，当 10 位就足够时，为什么要浪费多个整数呢？在这种情况下，我们可以使用“位字段”将多个值存储在一个整数中。以下程序展示了如何使用位字段。

```
# include <stdio.h>
# define MALE 0 ;
# define FEMALE 1 ;
# define SINGLE 0 ;
# define MARRIED 1 ;
# define DIVORCED 2 ;
# define WIDOWED 3 ;
```





```c
int main()
{
    struct employee
    {
        unsigned int gender : 1; // unsigned means 0 or 1
        unsigned int marital_status : 2;
        unsigned int children : 3;
        unsigned int schema : 4;
    };
    struct employee e = 0;
    e.gender = MALE;
    e.marital_status = DIVORCED;
    e.children = 5;
    e.hobby = 9;
    e.schema = 9;
    printf( "Gender = %d\n", e.gender );
    printf( "Marital status = %d\n", e.marital_status );
    printf( "Bytes occupied by e = %d\n", sizeof( e ) );
    return 0;
}
```

以下是输出...

性别 = 0
婚姻状态 = 2
e 占用的字节数 = 4

观察 **struct employee** 的声明。声明中的冒号（:）告诉编译器我们正在讨论位字段，冒号后的数字告诉编译器为该字段分配多少位。一旦建立了位字段，我们就可以像引用其他结构元素一样引用它。

## 函数指针

与变量一样，函数也存储在内存中。因此它们也有地址。所以如果我们将函数的地址存储在一个变量中，它就是一个函数指针。函数指针提供了调用函数的另一种方式。让我们看看如何做到这一点。

```c
# include <stdio.h>
void display( );
int main( )
{
    void ( *ptr )( );
    ptr = display; /* assign address of function */
    printf ( "Address of function display is %u\n", ptr );
    ( *ptr ) ( ) ; /* invokes the function display( ) */
    display( ) ; /* usual way of invoking a function( ) */
    return 0;
}

void display( )
{
    printf ( "Long live excellence!!\n" );
}
```

程序的输出如下：

函数 display 的地址是 4198924
卓越万岁!!
卓越万岁!!

请注意，要获取函数的地址，我们只需提及函数名即可。这类似于提及数组名以获取其基地址。

我们已将 display() 的地址赋给 ptr。ptr 的声明表明它是指向不接收参数且不返回值的函数的指针。要使用 ptr 调用函数，我们只需编写以下语句，

```c
( *ptr ) ( ) ; /* or simply, ptr( ) ; */
```

函数指针有两种可能的用途：

- (a) 在实现 Windows 编程中广泛使用的回调机制。
- (b) 在 C++ 编程中在运行时动态绑定函数。

这些主题超出了本书的范围。如果您想进一步探索，可以参考 Yashavant Kanetkar 编写的 “Let Us C++” 或 “Test Your C++ Skills”。

## 返回指针的函数

函数甚至可以返回指针。这必须在原型声明和函数定义中明确说明。以下程序说明了这一点：

```c
int *fun( );
int main( )
{
int *func()
{
    ...
}
void *fun()
{
    static int i=0;
    return (&i);
}
```

这个程序只是说明如何从函数返回整型指针。除此之外，它没有任何实用价值。在处理字符串时可以运用这一概念。例如，一个函数可以将一个字符串复制到另一个字符串，并返回目标字符串的指针。尝试将此函数定义为练习。

## 带可变数量参数的函数

像 printf() 这样的函数在不同调用中可以接收不同数量的参数。我们如何定义此类函数？嗯，可以使用三个宏 va_start、va_arg 和 va_list 来实现。这些宏定义在文件 “stdarg.h” 中。

这些宏提供了一种方法，用于在函数接受固定数量参数后跟可变数量参数时访问函数的参数。固定数量的参数以常规方式访问，而可选参数则使用这些宏访问。在这些宏中，va_start 用于初始化指向可选参数列表开头的指针。另一方面，宏 va_arg 用于将指针推进到下一个参数。

让我们在程序中将这些概念付诸实践。假设我们希望定义一个函数 findmax()，它可以找出一组值中的最大值，而不考虑传递给它的值的数量。我们可以这样做...

```c
# include <stdio.h>
# include <stdarg.h>
int findmax ( int ... );
int main()
{
    int max;
    max = findmax ( 5, 23, 15, 1, 92, 50 );
    printf ( "maximum = %d\n", max );
    max = findmax ( 3, 100, 300, 29 );
    printf ( "maximum = %d\n", max );
    return 0;
}
int findmax ( int tot_num, ... )
{
    int max, count, num;
    va_list ptr;
    va_start ( ptr, tot_num );
    max = va_arg ( ptr, int );
    for ( count = 1 ; count < tot_num ; count++ )
    {
        num = va_arg ( ptr, int );
        if ( num > max )
            max = num;
    }
    return ( max );
}
```

请注意 findmax() 函数的声明方式。省略号（...）表示第一个参数之后的参数数量是可变的。

这里我们对 findmax() 进行了两次调用，第一次是从 5 个值中找最大值，第二次是从 3 个值中找最大值。请注意，每次调用中，第一个参数是紧随其后的参数的数量。传递给 findmax() 的第一个参数的值被收集在变量 tot_num 中。findmax() 以声明一个类型为 va_list 的指针 ptr 开始。请仔细观察下一条语句。

```c
va_start( ptr, tot_num );
```

该语句设置 ptr，使其指向列表中的第一个可变参数。如果我们考虑 findmax() 的第一次调用，ptr 现在将指向 23。语句 max = va_arg( ptr, int ) 将 ptr 指向的整数赋给 max。因此，23 将被赋给 max，ptr 现在开始指向下一个参数，即 15。程序的其余部分非常简单直接。我们只需不断选取列表中的连续数字，并将它们与 max 中的最新值进行比较，直到扫描完列表中的所有参数。然后将 max 中的最终值返回给 main()。

## 共用体

共用体是派生数据类型，使我们能够将内存中的同一空间视为多个不同的变量。让我们看一个说明这一点的简单程序。

```c
/* Demonstrates union working */
# include <stdio.h>
int main()
{
    union u
    {
        int i;
        char ch[2];
    };
    union u key;
    key.i = 512;
    printf( "key.i = %d\n", key.i );
    printf( "key.ch[0] = %d\n", key.ch[0] );
    printf( "key.ch[1] = %d\n", key.ch[1] );
    return 0;
}
```

以下是输出...

```
key.i = 512
key.ch[0] = 0
key.ch[1] = 2
```

首先，我们声明了数据类型 union u。然后定义了该类型的变量 key。接下来，打印共用体元素。与结构元素一样，共用体元素也使用 '.' 运算符访问。要理解程序的输出，我们首先需要了解 key 的样子。如图 22.1 所示。

![](img/b89c7894022dcee44acd869c71d258b6_412_0.png)

图 22-1

如您所见，key 在内存中占用 2 个字节。key.i 使用的相同内存位置也被 key.ch[0] 和 key.ch[1] 使用。这有什么用处呢？现在，我们可以使用 key.i 将 2 个字节作为一个整体访问，或者使用 key.ch[0] 和 key.ch[1] 分别访问相同的 2 个字节。

让我们现在来理解程序的输出。512 的二进制等效值为 00000010 00000000。因此，共用体元素 key.ch[0] 和 key.ch[1] 的输出应该分别为 2 和 0。但是，输出正好相反。为什么呢？因为，在遵循小端架构（例如 Intel CPU）的 CPU 中，当一个 2 字节数字存储在内存中时，低字节存储在高字节之前。这意味着，512 实际上会以 00000010 00000000 的形式存储在内存中。这些转换为十进制后分别为 2 和 0。在大端架构的 CPU 中，不会发生这种字节反转。

最后一点。我们不能同时为不同的共用体元素赋予不同的值。也就是说，如果给 key.i 赋值，它会自动赋给 key.ch[0] 和 key.ch[1]。反之亦然，如果给 key.ch[0] 或 key.ch[1] 赋值，它必然会赋给 key.i。

在进入下一节之前，让我们再次强调，共用体提供了一种以多种不同方式查看相同数据的方法。例如，假设我们按如下所示声明一个共用体。

```c
union b
{
    double d; float f[ 2 ]; long int l[ 1 ]; char c[ 8 ];
}
union b data ;
```

可以通过哪些不同的方式访问其中的数据？有时作为完整的 8 字节集合（data.d），有时作为两个 4 字节集合（data.f[0] 和 data.f[1]），有时作为四个 2 字节集合



(data.i[ 0 ], data.i[ 1 ], data.i[ 2 ] and data.i[ 3 ]) and sometimes as 8 individual bytes (data.ch[ 0 ], data.ch[ 1 ]...data.ch[ 7 ]).

还要注意，可能存在一个联合体，其每个元素的大小都不同。在这种情况下，联合体变量的大小将等于联合体中最长元素的大小。

## 联合体的实用性

假设我们希望存储组织中员工的信息。信息项目如下所示。

- 姓名、职级、年龄
- 如果职级 == HSK（高技能） - 爱好名称、信用卡号。
- 如果职级 == SSV（半技能） - 车辆编号、距公司距离。

由于这是不相关的信息，我们可以使用如下所示的结构体将其组合在一起。

```
struct employee
{
    char n[ 20 ] ; char grade[ 4 ] ; int age ; char hobby[ 10 ] ;
    int creditno ; char vehno[ 10 ] ; int dist ;
};
struct employee e ;
```

虽然从语法上讲，这个结构体声明是正确的，但它存在一个缺点。对于任何员工，取决于其职级，要么使用爱好和信用卡号这两个元素，要么使用车辆编号和距离这两个元素。两组元素永远不会同时被使用。这会导致我们创建的每个结构体变量都浪费内存，因为每个结构体变量除了姓名、职级和年龄之外，都会拥有所有四个字段。

可以通过在下面所示的这些元素集合之间创建一个联合体来避免这种情况。

```
union uinfo1
{
    char hobby[ 10 ] ; int creditno ;
};
```

```
struct info2
{
    char vehno[ 10 ] ; int dist ;
};
```

```
union info
{
struct info1 a ; struct info2 b ;
};
struct employee
{
char n[ 20 ] ; char grade[ 4 ] ; int age ; union info f ;
};
struct employee e
```

## volatile 限定符

当我们在函数中定义变量时，编译器可能会优化使用该变量的代码。也就是说，编译器可能会以最高效的方式编译代码。编译器通过使用CPU寄存器来存储变量的值，而不是将其存储在栈中，来实现这一点。

但是，如果我们将变量声明为 volatile，那么它就起到了警告编译器的作用，即不应优化包含该变量的代码。在这种情况下，每当我们使用该变量时，其值将从内存加载到寄存器，对其执行操作，并将结果写回分配给该变量的内存位置。

我们可以按如下方式声明 volatile 变量：

```
volatile float temperature ;
```

当变量不在程序控制范围内且可能从程序外部被修改时，我们可能希望阻止优化。

![](img/b89c7894022dcee44acd869c71d258b6_414_0.png)

## 问题 22.1

编写一个函数，计算通过键盘输入的任何整数的阶乘值。

关于颜色的信息将存储在名为 color 的 unsigned char 变量的位中。位号 0 到 6 分别代表彩虹的7种颜色，即，位 0 代表紫色，1 代表靛色，依此类推。

编写一个程序，提示用户输入一个数字，并根据该数字报告该数字代表彩虹中的哪些颜色。

## 程序

```
/* Call function using an array of function pointers */
# include <stdio.h>
float fun1 ( int, int ) ;
float fun2 ( int, int ) ;
float fun3 ( int, int ) ;
float fun1 ( int i, int j )
{
   printf ( "In fun1\n" ) ; return 1.0f ;
}
float fun2 ( int i, int j )
{
   printf ( "In fun2\n" ) ; return 2.0f ;
}
float fun3 ( int i, int j )
{
   printf ( "In fun3\n" ) ; return 3.0f ;
}
int main( )
{
   float ( *ptr[ 3 ] ) ( int, int ) ;
   float f ; int i ;
   ptr[ 0 ] = fun1 ; ptr[ 1 ] = fun2 ; ptr[ 2 ] = fun3 ;
   for ( i = 0 ; i < 3 ; i++ )
   {
      f = ( *ptr[ i ] ) ( 100, i ) ;
      printf ( "%f\n", f ) ;
   }
   return 0 ;
}
```

## 输出

In fun1
1.000000
In fun2
2.000000
In fun3
3.000000

## 问题 22.2

定义一个函数，可以求传递给它的参数的平均值。
请注意，在不同的调用中，函数可能接收不同数量的参数。

## 程序

```
# include <stdio.h>
# include <stdarg.h>
int findavg ( int ... );
int main( )
{
    int avg ;
    avg = findavg ( 5, 23, 15, 1, 92, 50 ) ;
    printf ( "avg = %d\n", avg ) ;
    avg = findavg ( 3, 100, 30, 29 ) ;
    printf ( "avg = %d\n", avg ) ;
    return 0 ;
}
int findavg ( int tot_num, ... )
{
    int avg, i, num, sum ;
    va_list ptr ;
    va_start ( ptr, tot_num ) ;
    sum = 0 ;
    for ( i = 1 ; i <= tot_num ; i++ )
    {
        num = va_arg ( ptr, int ) ;
        sum = sum + num ;
    }
    return ( sum / tot_num ) ;
}
```

## 输出

avg = 36
avg = 53

## [A] 以下程序的输出将是什么：

```
#include <stdio.h>
int main()
{
    enum status { pass, fail, atkt };
    enum status stud1, stud2, stud3 ;
    stud1 = pass ;
    stud2 = fail ;
    stud3 = atkt ;
    printf ( "%d %d %d\n", stud1, stud2, stud3 ) ;
    return 0 ;
}
```

```
#include <stdio.h>
int main()
{
    printf ( "%f\n", ( float ) ( ( int ) 3.5 / 2 ) ) ;
    printf ( "%d\n", ( int ) ( ( float ) 3 / 2 ) * 3 ) ;
    return 0 ;
}
```

## [B] 指出以下程序中的错误（如果有）：

```
#include <stdio.h>
int main()
{
    typedef struct patient
    {
        char name[ 20 ] ; int age ;
        int systolic_bp ; int diastolic_bp ;
    } ptt ;
    ptt p1 = { "anil", 23, 110, 220 } ;
    printf ( "%s %d\n", p1.name, p1.age ) ;
    printf ( "%d %d\n", p1.systolic_bp, p1.diastolic_bp ) ;
    return 0 ;
}
```

```
#include <stdio.h>
void show( ) ;
int main( )
{
void (*s) ();
s = show;
(*s) ();
s();
return 0;
}
void show()
{
printf ( "don't show off. It won't pay in the long run\n" );
}
```

```
(c) # include <stdio.h>
void show (int, float);
int main()
{
void (*s) [int, float];
s = show;
(*s) (10, 3.14);
return 0;
}
void show (int i, float f)
{
printf ( "%d %f\n", i, f );
}
```

## [C] 尝试以下内容：

- (a) 编写一个程序，在包含三个成员（日、月、年）的结构体中存储日期信息。使用位字段，日期号应存储在 day 的前5位中，月份号存储在 month 的4位中，年份存储在 year 的12位中。编写一个程序，读取10名员工的入职日期，并按年份升序显示它们。

- (b) 编写一个程序，读取并存储保单持有人的信息。信息包含性别、持有人是未成年人还是成年人、保单名称和保单期限等详细信息。使用位字段来存储这些信息。

- 我们可以编写不使用联合体、枚举等杂项特性的程序，但这不推荐。

- 我们经常需要处理有序的项目列表。例如，像红色、绿色、蓝色这样的颜色，或者像已婚、未婚或离婚这样的婚姻状态。与其将这些作为整数来处理，枚举是一种更好的方法。

- 枚举的用法：
  - enum color { red, green, blue };
  - enum color windowcolor, buttoncolor ;
  - windowcolor = green ; buttoncolor = blue ;
  - printf( "%d %d", windowcolor , buttoncolor ) ;

- typedef 声明可用于重新定义现有数据类型的名称，如下所示：
  - typedef unsigned long int ULL;
  - ULL var1, var2 ;

- 通常，使用大写字母来明确我们正在处理重命名的数据类型

- 类型转换可用于强制将表达式的值转换为特定的数据类型

- 可以使用位字段在一个字节中存储多个信息项
  - struct employee
  - {
  -     unsigned gender : 1; unsigned mar_stat : 2 ;
  - };
  - 冒号（:）后面的数字表示为该字段分配的位数

- void *p() : - 函数 p() 的原型，该函数不接收任何参数并返回一个 void *

- void ( *P)( ) ; - P 是指向不接收任何参数且不返回任何内容的函数的指针

- float * ( *p)( int, float ) ; - 指向接收 int 和 float 并返回 float* 的函数的指针

- 函数指针的用法：
  - void ( *p)( ) ;
  - P = display ;         /* 将 display 函数的地址存储在 p 中 */
  - ( *P )() ;            /* 调用 display() 的第一种方式 */
  - p( ) ;                /* 调用 display() 的另一种方式 */

- 我们可以使用 va_list、va_start、va_arg 宏编写一个接收可变数量参数的函数。

- 结构体的大小是其元素大小之和。元素使用点运算符访问。

- 联合体变量的大小是联合体中最大元素的大小。元素使用点运算符访问。

- 联合体的实用性 - 允许以多种方式访问相同的内存位置

- 用法：
  - union a
  - {
  - int i ; char ch[ 4 ] ;
  - } ;
  - union a z ;
  - z.i = 512 ;
  - printf( "%d %d %d %d ", z.i, z.ch[ 0 ], z.ch[ 1 ], z.ch[ 2 ], z.ch[ 3 ] ) ;

- 如果一个数是 ABCD，那么在小端架构中它将存储为 DCBA

- 小端 - 低字节先存储。大端 - 高字节先存储。字节序是方便的问题。因此两者都很好





# 23 个面试常见问题

![](img/b89c7894022dcee44acd869c71d258b6_421_0.png)

> "了解自己知道多少是件好事..."

当你去软件公司应聘程序员职位时，本书所学的一切都将接受考验。你可能知道问题的答案，但答案的呈现方式才是关键所在。本章将引导你了解典型 C 语言面试问题中那些"预期"的答案...

在面试室中，你将接受三项技能的考核——知识、解决问题的能力和社交技能。你可能会被引导相信，在面试室里重要的是你的个性、回答问题的机智程度、你的举止等等。事实上，事实远非如此。据我估计，所有这些只占 10% 的重要性。你的知识和解决问题的能力获得了更大的权重。只有在这些方面表现良好，面试官才会有兴趣考察你的社交技能。基于此，我下面列出了面试室中非常常见的问题。

### 问题 1

什么是编程范式？

### 答案

编程范式是指用于组织程序的原则。主要有两种编程范式，即结构化编程和面向对象编程（OOP）。C 语言使用结构化编程范式，而 C++、C#、VB.NET 或 Java 则使用 OOP。OOP 有很多优势。但即使使用这种组织原则，你仍然需要很好地掌握 C 语言的语言元素和基本编程技能。

### 问题 2

像 Windows、Linux 和 UNIX 这样的操作系统是用 C 编写的吗？

### 答案

像 Windows、UNIX、Linux 这样的流行操作系统的大部分至今仍用 C 编写。这是因为即使在今天，谈到性能（执行速度）时，没有什么能超越 C。此外，操作系统 API 暴露的函数可以通过任何语言轻松调用。

此外，如果要扩展操作系统以支持新设备，就需要编写设备驱动程序。这些程序完全使用 C 编写。

### 问题 3

什么是变量的作用域？变量可以有哪些不同类型的作用域？

### 答案

作用域表示变量声明生效的区域。四种作用域分别是——文件、函数、块和原型。

### 问题 4

下面哪条语句是声明，哪条是定义？

```
extern int i;
int i;
```

### 答案

第一条是声明，第二条是定义。

### 问题 5

声明和定义有什么区别？

### 答案

声明和定义之间有两个区别：

在变量的定义中，会为变量保留空间并给它赋予某个初始值，而声明仅标识变量的类型。因此，定义是创建变量或分配存储的地方，而声明是说明变量性质但不分配存储的地方。

其次，重复定义是错误，而重复声明不是错误。

### 问题 6

全局变量可以有多个声明，但只能有一个定义吗？（是/否）

### 答案

是

### 问题 7

函数可以有多个声明，但只能有一个定义吗？（是/否）

### 答案

是

### 问题 8

当我们提及函数的原型时，是在定义函数还是声明它？

### 答案

我们是在声明它。当提及函数及其所属的语句时，我们才是在定义函数。

### 问题 9

有些书籍建议以下定义前应加上 static 关键字。这是正确的吗？

```
int a[] = { 2, 3, 4, 12, 32 };
struct emp e = { "sandy", 23 };
```

### 答案

Pre-ANSI C 编译器有此要求。符合 ANSI C 标准的编译器没有此要求。

### 问题 10

如果要在多个源文件之间共享变量或函数，如何确保所有定义和声明保持一致？

### 答案

最佳安排是将每个定义放在相关的 '.c' 文件中。然后，在头文件（'.h' 文件）中放置一个外部声明，并在需要的地方使用 #include 引入该声明。包含定义的 '.c' 文件也应该包含该头文件，以便编译器可以检查定义是否与声明匹配。

### 问题 11

全局变量对所有函数都可用。是否存在一种机制，可以让我使其对某些函数可用而对另一些不可用？

### 答案

不。实现这一点的唯一方法是在 main() 中局部定义变量，而不是全局定义它，然后将其传递给需要它的函数。

### 问题 12

有哪些不同类型的链接？

### 答案

有三种不同的链接类型——外部链接、内部链接和无链接。外部链接表示全局非静态变量和函数，内部链接表示具有文件作用域的静态变量和函数，无链接表示局部变量。

### 问题 13

什么是 size_t？

### 答案

它是 sizeof 运算符结果的类型。size_t 用于表示某物的大小或其中的字符数。例如，它是你传递给 malloc() 以指示希望分配多少字节的类型。或者，它是 strlen() 返回的类型，用于指示字符串中的字符数。

每个实现都会为其 size_t 选择一种类型，如 unsigned int 或 unsigned long（或其他），具体取决于什么最合理。每个实现都会在多个头文件（如 'stdio.h'、'stdlib.h' 等）中发布其自身的 size_t 选择。在大多数实现中，size_t 定义为：

```
typedef unsigned int size_t;
```

这意味着在这个特定实现中，size_t 是 unsigned int。其他实现可能会做出其他选择。

重要的是，你不必担心特定实现中 size_t 的样子；你只需关心它是表示对象大小和计数的正确类型即可。

### 问题 14

switch 语句和 if-else 链哪个更高效？

### 答案

就效率而言，两者几乎没有区别，甚至可以说没有区别。如果 switch 中的 case 分布稀疏，编译器可能会在内部使用 if-else 链的等价物，而不是紧凑的跳转表。但是，应该在可能的地方使用 switch。这绝对是一种更整洁的编程方式，而且肯定不比 if-else 链效率低。

### 问题 15

可以使用 switch 语句来切换字符串吗？

### 答案

不可以。switch 中的 case 必须是整数常量或常量表达式。

### 问题 16

在 C 中，关系、算术、逻辑和赋值运算符的求值顺序是什么？

### 答案

算术、关系、逻辑、赋值

### 问题 17

为什么 C 标准说表达式

```
i = i++ & ++i,
```

是未定义的，而表达式

```
i = i++ && i++ ;
```

却完全合法？

### 答案

根据 C 标准，在两个序列点之间，对象的存储值只能被修改一次（通过表达式求值）。序列点出现在：

- 完整表达式的末尾（不是较大表达式中的子表达式的表达式）
- 在 &&、|| 和 ?: 运算符处
- 在函数调用处（在求值所有参数之后，实际调用之前）

由于在第一个表达式中，i 在两个序列点之间被修改了两次，因此该表达式是未定义的。此外，第二个表达式是合法的，因为在 && 处出现了一个序列点，并且 i 在这个序列点之前和之后各被修改一次。

### 问题 18

如果 a[j] = i++ 是未定义的，那么出于同样的原因 i = i + 1 也应该是未定义的。但事实并非如此。为什么？

### 答案

标准规定，如果对象在表达式内被修改，那么在同一表达式内对它的所有访问都必须是为了


计算要存储在对象中的值。表达式 a[i] = i++ 被禁止，因为对 i 的一次访问（即 a[i] 中的那次）与最终存储在 i 中的值无关。在这种情况下，编译器可能不知道访问应该在递增后的值存储之前还是之后进行。由于没有好的定义方式，标准将其声明为未定义。与此相反，表达式 i = i + 1 是允许的，因为 i 被访问以确定 i 的最终值。

## 问题 19

表达式 *p++ = c 会被编译器禁止吗？

### 回答

不会。因为这里即使 p 的值被访问了两次，它也是用于修改两个不同的对象 p 和 *p。

## 问题 20

为什么我应该使用函数？

### 回答

使用函数有两个原因：

- (a) 编写函数可以避免一遍又一遍地重写相同的代码。假设你的程序中有一段计算三角形面积的代码。如果程序稍后需要计算另一个三角形的面积，你肯定不希望再次编写相同的指令。相反，你更希望跳转到一段计算面积的“代码段”，然后跳回到你离开的地方。这段代码就是函数。

- (b) 使用函数可以更轻松地编写程序并跟踪它们的运行情况。如果程序的操作可以分为独立的活动，并且每个活动都放在不同的函数中，那么每个函数都可以相对独立地编写和检查。将代码分解为模块化函数也使程序更易于设计和理解。

所以，不要试图将所有逻辑都塞进一个函数中。这是一种非常糟糕的编程风格。相反，应将程序分解为小单元，并为每个独立的细分部分编写函数。不要犹豫，即使只调用一次的函数也要编写。重要的是，这些函数执行某些逻辑上独立的任务。

## 问题 21

库函数以何种形式提供？

### 回答

库函数从不以源代码形式提供。它们始终以编译后获得的目标代码形式提供。

## 问题 22

在以下声明中，变量 b 的类型是什么？

#define FLOATPTR float *
FLOATPTR a, b ;

### 回答

float，而不是指向 float 的指针，因为展开后声明变为：

`float *a, b ;`

## 问题 23

头文件是否必须带有 .h 扩展名？

### 回答

不是。但是，传统上它们被赋予 .h 扩展名，以将其与 .c 程序文件区分开来。

## 问题 24

头文件通常包含什么？

### 回答

头文件包含像 #define 这样的预处理器指令，以及结构、联合和枚举声明、typedef 声明、全局变量声明和外部函数定义。你不应该在头文件中编写实际代码（即函数体）或全局变量定义（即定义或初始化实例）。#include 指令应用于引入头文件，而不是其他 '.c 文件。

## 问题 25

如果头文件被包含两次，会导致错误吗？[是/否]

### 回答

会，除非头文件已确保如果已经包含，则不会再次包含。

## 问题 26

头文件如何确保不会被包含多次？

### 回答

所有声明都必须按以下方式编写。假设头文件的名称为 'funcs.h'。

```c
/* funcs.h */
#ifndef _FUNCS
#define _FUNCS
/* all declarations would go here */
#endif
```

现在，如果按以下方式两次包含此文件，它只会被包含一次。

```c
#include "funcs.h"
#include "funcs.h"
int main( )
{
    /* some code */
    return 0 ;
}
```

## 问题 27

使用 #include 时，头文件在哪里搜索？

### 回答

如果使用 < > 进行 #include，文件将在预定义的包含路径中搜索。可以更改预定义的包含路径。如果使用 " " 语法进行 #include，除了预定义的包含路径外，文件还会在当前目录中搜索（通常是调用编译器所在的目录）。

## 问题 28

能否将以下两条语句合并为一条？

```c
char *p ;
p = ( char * ) malloc ( 100 ) ;
```

### 回答

```c
char *p = ( char * ) malloc ( 100 );
```

注意，如果使用 gcc 编译器构建此程序，可以完全省略类型转换操作。

## 问题 29

表达式 *ptr++ 和 ++*ptr 是否相同？

### 回答

不同。*ptr++ 递增指针本身，而不是它所指向的值；而 ++*ptr 递增 ptr 所指向的值。

## 问题 30

能否编写另一个与 ++*ptr 完成相同工作的表达式？

### 回答

```c
( *ptr )++
```

## 问题 31

引用数组元素 a[i][j][k][l] 的等效指针表达式是什么？

### 回答

```c
* ( * ( * ( * ( a + i ) + j ) + k ) + l )
```

## 问题 32

可以在哪些地方考虑使用指针？

### 回答

有很多地方，其中包括：

- 访问数组或字符串元素
- 将数组、字符串和结构体等大型对象传递给函数
- 动态内存分配
- 按引用调用
- 实现链表、树、图以及许多其他数据结构

## 问题 33

如何声明一个包含三个函数指针的数组，其中每个函数接收两个 int 并返回 float？

### 回答

```c
float (*fp [3]) (int, int);
```

## 问题 34

NULL 指针与未初始化的指针是否相同？（是/否）

### 回答

否

## 问题 35

NULL 宏在哪个头文件中定义？

### 回答

在头文件 “stdio.h” 和 “stddef.h” 中定义。

## 问题 36

以下两条语句有什么区别吗？

```c
char *p = 0;
char *t = NULL;
```

### 回答

没有。NULL 在 ‘stdio.h’ 文件中被 #define 为 0。因此，p 和 t 都是空指针。

## 问题 37

什么是空指针？

### 回答

对于每种指针类型（例如 char 指针），C 都定义了一个特殊的指针值，该值保证不指向该类型的任何对象或函数。通常，用于表示空指针的空指针常量是整数 0。

## 问题 38

空指针、NULL 宏、ASCII NULL 字符和空字符串之间有什么区别？

### 回答

空指针是一个不指向任何位置的指针。

NULL 宏用于在源代码中表示空指针。它关联的值为 0。

ASCII NUL 字符的所有位均为 0，但与空指针没有任何关系。

空字符串只是空字符串 “” 的另一个名称。

## 问题 39

以下两条语句有什么区别吗？

```c
char *ch="Nagpur";
char ch[]="Nagpur";
```

### 回答

有。在第一条语句中，字符指针 ch 存储字符串 “Nagpur” 的地址。指针 ch 可以被指向其他字符串（甚至不指向任何地方）。相比之下，第二条语句指定分配 7 个字符的空间，且该位置的名称为 ch。因此，它指定了数组 ch 的大小以及字符的初始值。

## 问题 40

编译器在什么情况下将 char a[] 和 char *a 视为相同？

### 回答

在将它们用作定义函数时的形式参数时。

## 问题 41

以下声明有什么区别？

```c
char *p = "Samuel";
char a[] = "Samuel";
```

### 回答

在这里，a 是一个足够大的数组，可以容纳消息以及消息后面的 '\0'。数组中的单个字符可以更改，但数组的地址保持不变。

另一方面，p 是一个指针，初始化为指向字符串常量。指针 p 可以被修改为指向另一个字符串，但如果你尝试修改 p 所指向的字符串，结果是未定义的。

## 问题 42

处理字符串时，是否总是需要逐个字符处理，或者是否存在一种方法可以将整个字符串作为一个单元来处理？

### 回答

字符串只能逐个字符处理。

## 问题 43

结构体、联合体和枚举之间的相似之处是什么？

### 回答

它们都允许你定义新的数据类型。

## 问题 44

结构体可以包含指向自身的指针吗？

### 回答

当然可以。这样的结构被称为自引用结构。

## 问题 45

编译器如何实现结构体的传递和返回？

### 回答

当结构体作为参数传递给函数时，整个结构体会被压入栈中。对于大型结构体，这是额外的开销。可以通过传递结构体指针而不是实际结构体来避免这种开销。返回结构体时，编译器生成的隐藏参数会被传递给函数。该参数指向一个位置，返回的结构体会被复制到该位置。

## 问题 46

结构体和联合体有什么区别？

### 回答

联合体本质上是一种所有字段相互重叠的结构体。同一时间只能使用一个字段。我们可以向一个字段写入数据，并从另一个字段读取数据。




## Question 47

枚举与一组预处理器 #define 有什么区别？

### Answer

两者几乎没有区别，区别在于 #define 具有全局效果（贯穿整个文件），而枚举（如果需要）可以具有局部于块的效果。枚举的一些优点是数值会自动分配，而在 #define 中我们必须显式定义它们。枚举的一个缺点是我们无法控制枚举变量的大小。

## Question 48

有没有一种简单的方法可以符号化地打印枚举值？

### Answer

不行。你可以编写一个小函数（每个枚举一个）来将枚举常量映射到字符串，可以使用 switch 语句，也可以通过搜索数组来实现。

## Question 49

结构体声明中位段的用途是什么？

### Answer

位段用于在包含多个二进制标志或其他小字段的结构体中节省空间。请注意，用于指定字段以位为单位大小的冒号表示法仅在结构体（和联合体）中有效；不能使用此机制来指定任意变量的大小。

## Question 50

我们可以拥有位段数组吗？[是/否]

### Answer

否。

## Question 51

我们可以在 scanf() 格式字符串中指定可变字段宽度吗？[是/否]

### Answer

否。在 scanf() 中，格式字符串中 % 号后面的 * 用于抑制赋值。也就是说，当前输入字段会被扫描但不会被存储。

## Question 52

在 fgets() 和 gets() 之间，哪个函数使用更安全？

### Answer

fgets()，因为与 gets() 不同，fgets() 可以被告知将存储所提供字符串的缓冲区的大小。因此，缓冲区溢出的可能性始终存在。

## Question 53

二进制数 1011011111000101 可以轻松转换到哪种计数系统？

### Answer

十六进制，因为每 4 位二进制数代表一位十六进制数字。

## Question 54

哪个位运算符适合检查特定位是开启还是关闭？

### Answer

& 运算符。

## Question 55

哪个位运算符适合将数字中的特定位关闭？

### Answer

& 运算符。

## Question 56

哪个位运算符适合将数字中的特定位置位（打开）？

### Answer

| 运算符。

## Question 57

以下代码段中 compare 的类型是什么？

```c
typedef int (*functop)(char *, char *);
functop compare;
```

### Answer

它是一个指向函数的指针，该函数接收两个字符指针并返回一个整数。

## Question 58

在程序中使用 typedef 的优点是什么？

### Answer

使用 typedef 有三个主要原因：

- 它使编写复杂的声明变得容易得多。这有助于消除程序中的大量冗余。
- 它有助于实现程序的可移植性。也就是说，如果我们为依赖于机器的数据类型使用 typedef，那么在将程序移植到新的机器平台时，只需更改 typedef。
- 它有助于为程序提供更好的文档。例如，双向链表的一个节点更好地理解为 ptrtolist，而不是仅仅是指向复杂结构的指针。

## Question 59

以下原型表示什么意思？

```c
void strcpy ( char *target, const char *source )
```

### Answer

我们可以修改 source 和 target 指针本身。但是，source 指向的对象不能被修改。

## Question 60

以下原型表示什么意思？

```c
const char *change ( char *, int )
```

### Answer

函数 change() 接收一个 char 指针和一个 int，并返回一个指向常量 char 的指针。

## Question 61

什么是 const 正确性？

### Answer

如果程序从不更改常量对象（更常见的术语是 mutates），则该程序是“const 正确”的。

## Question 62

以下声明有什么区别？

```c
const char *p;
char *const p;
```

### Answer

没有区别。

## Question 63

对于 free()，我们只传递要释放的内存块的指针。那么 free() 如何知道应该释放多少字节？

### Answer

在大多数 malloc() 实现中，分配的字节数存储在分配块的相邻位置。因此，free() 很容易知道要释放多少字节。

## Question 64

假设我们使用 realloc() 将 20 个整数数组的分配空间增加到 40 个整数。它会在数组当前所在位置增加数组空间，还是会尝试为更大的数组寻找不同的位置？

### Answer

两者皆可。如果第一种策略失败，则它会采用第二种。如果第一种成功，它会返回你传递给它的同一个指针，否则它会为新分配的空间返回一个不同的指针。

## Question 65

重新分配内存时，如果有其他指针指向同一块内存，我们是否需要重新调整这些其他指针，还是它们会自动重新调整？

### Answer

如果 realloc() 在同一位置扩展分配的内存，则无需重新调整其他指针。但是，如果它在其他地方分配新区域，程序员必须重新调整其他指针。

## Question 66

malloc() 和 calloc() 函数有什么区别？

### Answer

与 malloc() 不同，calloc() 需要两个参数：要分配的元素数量和每个元素的大小。例如，

```c
p = ( int * ) calloc ( 10, sizeof ( int ) );
```

将为 10 个整数的数组分配空间。此外，calloc() 还会将每个元素设置为值 0。因此，上面对 calloc() 的调用等同于：

```c
p = ( int * ) malloc ( 10 * sizeof ( int ) );
memset ( p, 0, 10 * sizeof ( int ) );
```

## Question 67

应该使用哪个函数来释放由 calloc() 分配的内存？

### Answer

与 malloc() 使用的相同，即 free()。

## Question 68

在单次 malloc() 调用中最多可以分配多少内存？

### Answer

使用 malloc() 可以分配的最大块取决于主机系统——特别是物理内存的大小和操作系统实现。

理论上，可以分配的最大字节数应该是 size_t 可以容纳的最大值，这取决于实现。对于 TC/TC++ 编译器，可以分配的最大字节数等于 64 KB。

## Question 69

动态内存分配和静态内存分配有什么区别？

### Answer

在静态内存分配中，编译期间会进行安排以便在执行期间方便内存分配。实际分配仅在执行时进行。在动态内存分配中，编译期间不进行任何安排。内存分配在执行时进行。

## Question 70

使用 malloc() 和 calloc() 等函数动态分配内存时，应包含哪个头文件？

### Answer

stdlib.h

## Question 71

当我们动态分配内存时，有没有办法在运行时释放内存？

### Answer

可以。可以使用 free() 函数释放内存。

## Question 72

有必要对 malloc() 返回的地址进行强制类型转换吗？

### Answer

如果你使用 TC / TC++ / Visual Studio 编译器，则有必要进行类型转换。如果你使用 gcc，则无需对返回的地址进行类型转换。请注意，ANSI C 定义了 void 指针类型（malloc() 返回的类型）与其他指针类型之间的隐式类型转换。

## Question 73

请提及你使用过的任何可变参数列表函数及其原型。

### Answer

int printf ( const char *format, ... ) ;

## Question 74

%f 如何在 printf() 中同时用于 float 和 double 参数？

### Answer

在可变长度参数列表中，char 和 short int 类型会被提升为 int，float 会被提升为 double。

## Question 75

我们可以在运行时将可变参数列表传递给函数吗？[是/否]

### Answer

否。每个实际参数列表在编译时必须完全已知。从这个意义上说，它不是真正的可变参数列表。

## Question 76

被调用函数如何确定传递给它的参数数量？

### Answer

它不能。任何接受可变数量参数的函数都必须能够从参数本身确定参数的数量。例如，printf() 函数通过在格式字符串中查找格式说明符（% 等）来做到这一点。这就是为什么如果格式说明符和参数列表不匹配，此类函数会严重失败的原因。

如果传递的参数都是同一类型，我们可以在可变参数列表末尾传递一个哨兵值，如 -1 或 0 或 NULL 指针。或者，我们也可以传递可变参数的数量。

## Question 77

输入/输出函数原型和宏定义在哪个头文件中？

### Answer

stdio.h

## Question 78

stdin、stdout 和 stderr 是什么？

### Answer

标准输入、标准输出和标准错误流。





# 编译与执行

![](img/b89c7894022dcee44acd869c71d258b6_441_0.png)

> "工具提供便利..."

原则上，你不需要集成开发环境（IDE）来创建、编译、汇编和调试 C 程序。这就像说，嗯，你不需要飞机来横穿印度，你可以用牛车做到。现代需要现代的解决方案。IDE 是现代的解决方案。本章展示了如何使用它...

要理解 C 语言并获得使用它的信心，你需要输入本书中的程序，然后指示机器执行它们。要输入任何程序，你需要一个称为编辑器的另一个程序。一旦程序被输入，它需要在机器执行之前转换为机器语言（0 和 1）。为了进行此转换，我们需要另一个称为编译器的程序。编译器供应商提供集成开发环境（IDE），它由编辑器和编译器组成。本附录讨论了这些 IDE。

## IDE

有几个这样的 IDE 可用，每个都针对不同的处理器和操作系统组合。下面是流行 IDE 的简要描述，以及可以从中下载它们的链接。

## Windows 下的 Turbo C/C++

如果你希望使用 Turbo C/C++，它可在以下网址获取：

https://www.developerinsider.in/download-turbo-c-for-windows-7-8-8-1-and-windows-10-32-64-bit-full-screen/

它非常容易安装，并且适用于 Windows 7、8、8.1 和 Windows 10（32-64 位）的全屏/窗口模式。

## Windows 下的 NetBeans

NetBeans 不是编译器。它仅仅是一个 IDE。其 Windows 版本可从以下网址下载：

http://www.netbeans.org

在 Windows 下使用 NetBeans 开发 C 程序时，你还需要安装 Cygwin 软件。Cygwin 附带 GCC 编译器。它可在以下网址获取：

https://www.cygwin.com/

如果在设置 Cygwin 和 NetBeans 时遇到任何困难，以下链接有很好的教程：

https://netbeans.org/community/releases/80/cpp-setup-instructions.html

https://www.wikihow.com/Run-C/%2B%2B-Program-in-Netbeans-on-Windows

## Linux 下的 NetBeans

如果你打算在 Linux 下使用 NetBeans，你不需要 Cygwin，因为大多数 Linux 安装（比如说，Ubuntu）都预装了 GCC 编译器。因此，你只需下载并安装适用于 Linux 环境的 NetBeans 即可。

## Windows 下的 Visual Studio

如果你希望使用 Visual Studio Express，它可在以下网址获取：

https://www.visualstudio.com/vs/express/

你可以自由使用上述任何 IDE 来编译本书中的程序。如果你想知道我的个人选择，我更喜欢 NetBeans + Cygwin 或 Visual Studio Express 版。所有 IDE 都易于使用且免费。

## 编译与执行步骤

前一节中提到的每个 IDE 的编译和执行过程略有不同。因此，为了你的方便，我将下面列出每个 IDE 的这些步骤。

## 使用 Turbo C++ 进行编译和执行

执行以下步骤以使用 Turbo C++ 编译和执行程序：

- (a) 从 开始 | 所有程序 | Turbo C++ 启动 NetBeans。
- (b) 单击出现的对话框中的 'Start Turbo C++'。
- (c) 从菜单中选择 文件 | 新建。
- (d) 输入程序。
- (e) 使用 F2 在适当的名称下保存程序（比如说 Program1.c）。
- (f) 使用 Ctrl + F9 编译并执行程序。
- (g) 使用 Alt + F5 查看输出。

## 使用 NetBeans 进行编译和执行

执行以下步骤以使用 NetBeans 编译和执行程序：

- (a) 从 开始 | 所有程序 | NetBeans 启动 NetBeans。

- (b) 从 文件 菜单中选择 文件 | 新建项目...。在弹出的对话框中，将项目类别选择为 C/C++，将项目类型选择为 C/C++ 应用程序。单击 下一步 按钮。

- (c) 在 项目名称 文本框中输入合适的项目名称（比如说 Program1）。单击 完成。

- (d) 输入程序。

- (e) 使用 Ctrl + S 保存程序。

- (f) 使用 F6 编译并执行程序。

## 使用 Visual Studio Express 进行编译和执行

执行以下步骤以使用 Visual Studio Express 编译和执行程序：

- (a) 从 开始 | 所有程序 | Microsoft Visual C++ Express 启动 Visual Studio Express。

- (b) 从 文件 菜单中选择 文件 | 新建项目...。在弹出的对话框中，将项目类型选择为 Visual C++ | Win32 控制台应用程序。在 名称 文本框中输入合适的项目名称（比如说 Program1）。单击 确定 和 完成。

- (c) 输入程序。

- (d) 使用 Ctrl+S 保存程序。

- (e) 使用 Ctrl+F5 编译并执行程序。

当你使用 Visual Studio 为上述程序创建 Win32 控制台应用程序时，向导将默认插入以下代码：

```
#include <stdio.h>
int main( void args, _TCHAR* argv[] )
{
return 0;
}
```

你可以删除此代码，并在其位置输入你的程序。如果你现在使用 Ctrl+F5 编译程序，你将得到以下错误：

> 严重错误 C1010：
> 在查找预编译标头时遇到意外的文件末尾。
> 是否忘记将 '#include "stdafx.h"' 添加到你的源文件中？

如果你在程序顶部添加 #include "stdafx.h"，那么它将成功编译和运行。但是，包含此文件会使程序变得 Visual Studio 为中心，并且无法与其他编译器一起编译。这不好，因为程序不再保持可移植性。要消除此错误，你需要在 Visual Studio 中进行设置。要进行此设置，请执行以下步骤：

- (a) 转到 '解决方案资源管理器'。
- (b) 右键单击项目名称，并在弹出的菜单中选择 '属性'。这样做后，将出现一个名为 '属性页' 的对话框。
- (c) 从此对话框的左窗格中，首先选择 '配置属性'，然后选择 'C/C++'。
- (d) 选择 '预编译标头'。
- (e) 从此对话框的右窗格中，单击 '创建/使用预编译标头'。这样做后，此选项的值中将出现一个三角形。
- (f) 单击此三角形，将出现一个下拉列表框。
- (g) 从此列表框中选择 '不使用预编译标头'。
- (h) 单击 确定 按钮使设置生效。

除此之外，你还需要进行另一个设置。默认情况下，Visual Studio 认为你的程序是 C++ 程序而不是 C 程序。因此，通过进行设置，你需要告诉它你的程序是 C 程序而不是 C++ 程序。执行以下步骤以进行此设置：

- (a) 转到 '解决方案资源管理器' 窗口。

- (b) 右键单击项目名称，并在弹出的菜单中选择 '属性'。这样做后，将出现一个 '属性页' 对话框。

- (c) 从此对话框的左窗格中，首先选择 '配置属性'，然后选择 'C/C++'。

- (d) 在 C/C++ 选项中选择 '高级'。

- (e) 将 '编译为' 选项更改为 '作为 C 代码编译 (/TC)'。

一旦进行此设置，你现在可以使用 Ctrl+F5 编译程序。这次不会报告任何错误，程序将成功编译和执行。

## Linux 命令行下的编译与执行

C 程序甚至可以在命令行下编译和执行，即不使用任何 IDE。许多程序员更喜欢这种模式。在这种情况下，我们需要使用编辑器来输入程序，并使用编译器来编译它。例如，如果你希望在 Linux 命令提示符下编译和执行程序，那么你可以使用 vi 或 Vim 之类的编辑器和 GCC 之类的编译器。在这种情况下，你需要遵循以下步骤来编译和执行你的程序。

- (a) 输入程序，并在合适的名称下保存它，'hello.c'。

- (b) 在命令提示符下，使用 `cd` 命令切换到包含 'hello.c' 的目录。

- (c) 使用 GCC 编译器编译程序，如下所示。

```
$ gcc hello.c
```

- (d) 成功编译后，GCC 会生成一个名为 'a.out' 的文件。该文件包含程序的机器语言代码，现在可以执行。

- (e) 使用以下命令执行程序：

```
$ ./a.out
```





# 优先级表

![](img/b89c7894022dcee44acd869c71d258b6_447_0.png)

> “优先待遇...”

无论我们喜欢与否，我们都生活在一个不平等的世界。总有人比别人享有优先权。C 语言编程也不例外。既然有 45 个运算符，总得有人比其他运算符优先。本章展示了它们确切的优先顺序...

| 描述 | 运算符 | 结合性 |
| :--- | :--- | :--- |
| 函数表达式 | ( ) | 从左到右 |
| 数组表达式 | [ ] | 从左到右 |
| 结构运算符 | -> | 从左到右 |
| 结构运算符 | . | 从左到右 |
| 一元负号 | - | 从右到左 |
| 自增/自减 | ++ -- | 从右到左 |
| 按位取反 | ~ | 从右到左 |
| 逻辑非 | ! | 从右到左 |
| 取地址 | & | 从右到左 |
| 取值 | * | 从右到左 |
| 类型转换 | ( type ) | 从右到左 |
| 字节大小 | sizeof | 从右到左 |
| 乘法 | * | 从左到右 |
| 除法 | / | 从左到右 |
| 取模 | % | 从左到右 |
| 加法 | + | 从左到右 |
| 减法 | - | 从左到右 |
| 左移 | << | 从左到右 |
| 右移 | >> | 从左到右 |
| 小于 | < | 从左到右 |
| 小于或等于 | <= | 从左到右 |
| 大于 | > | 从左到右 |
| 大于或等于 | >= | 从左到右 |
| 等于 | == | 从左到右 |
| 不等于 | != | 从左到右 |
| 按位与 | & | 从左到右 |
| 按位异或 | ^ | 从左到右 |
| 按位或 | \| | 从左到右 |
| 逻辑与 | && | 从左到右 |
| 逻辑或 | \|\| | 从左到右 |
| 条件运算符 | \?: | 从右到左 |
| | = | 从右到左 |
| | *= | 从右到左 |
| 赋值 | += | 从右到左 |
| | -= | 从右到左 |
| | ^= | 从右到左 |
| | <<= >>= | 从右到左 |
| 逗号 | , | 从右到左 |

# 追踪 Bug

![](img/b89c7894022dcee44acd869c71d258b6_451_0.png)

> "跋涉在波涛汹涌的水域..."

C 程序员只有两种人：在编写程序时遇到问题的人，和从未编写过任何程序的人。本章面向第一类人。它突出了每个 C 程序员都会犯的一些常见错误...

关于程序调试次数是编写次数二十倍的恐怖故事不胜枚举。很多时候，程序不得不全部重写，因为其中的错误无法定位。那么，我们如何驱除它们呢？并没有万无一失的方法。我想，如果我列出一些更常见的编程错误，可能会有所帮助。它们没有按任何特定顺序排列。但我认为，这肯定会大有帮助！

### 错误 1

在 scanf() 使用的变量前省略取地址符 &。例如，

```
main( )
{
    int choice ;
    scanf( "%c", choice ) ;
    scanf( "%d", &choice ) ;
}
```

这里，变量 choice 前缺少 &。与 scanf() 相关的另一个常见错误是在格式字符串前后加上空格，就像上面第二个 scanf() 所示。请注意，这并不是错误，但在你彻底理解 scanf() 之前，这将会造成麻烦。安全的做法是消除空格。

### 错误 2

使用赋值运算符 = 而非相等运算符 ==。例如，下面的 while 循环会变成无限循环，因为每次它不是检查 i 与 10 的值，而是将 10 赋值给 i。由于 10 是非零值，条件将始终被视为真，从而形成无限循环。

```
int i = 10 ;
while ( i = 10 )
{
    printf( "got to get out" ) ;
}
```

### 错误 3

在循环末尾使用分号。观察下面的程序：

```
int j = 4 ;
while ( j <= 100 ) ;
{
    printf ( "\nCompguard" ) ;
    j++ ;
}
```

这里，我们不小心陷入了无限循环。原因是 while 后面的分号。编译器将此分号视为空语句，如下所示。

```
while ( j <= 100 )
```

这是一个无限循环，因为空语句会无限期地继续执行，而 j 永远不会递增。

### 错误 4

在 switch 语句的 case 末尾省略 break 语句。请记住，如果在 case 末尾不包含 break，则执行将继续进入下一个 case。

```
int ch = 1 ;
switch ( ch )
{
    case 1 :
        printf ( "\nGoodbye" ) ;
    case 2 :
        printf( "\nLieutenant" );
}
```

这里，由于 case 1 中 printf() 后没有 break，控制流会进入 case 2 并执行第二个 printf()。不过，这有时也会化险为夷。特别是，当我们希望多个 case 执行同一组语句时。

### 错误 5

在 switch 中使用 continue。错误地认为关键字 break 与循环和 switch 一起使用，同样关键字 continue 也可以与它们一起使用。请记住，continue 仅适用于循环，绝不适用于 switch。

### 错误 6

实际参数和形式参数在数量、类型和顺序上不匹配。考虑下面的调用：

```
yr = romanise( year, 100, ad );
```

这里，三个参数按 int、int 和 char 的顺序传递给 romanise()。当 romanise() 将这些参数接收到形式参数时，必须按相同顺序接收。粗心的不匹配可能会产生奇怪的结果。

### 错误 7

省略从函数返回非整数值的支持。如果我们进行如下函数调用，

```
area = area_circle( 1.5 );
```

那么，在程序后面定义 area_circle() 函数时，应注意使其能够返回浮点值。请注意，除非另有说明，编译器会假设该函数返回 int 类型的值。

### 错误 8

在宏定义末尾插入分号。这可能会如下所示造成问题。

```
# define UPPER 25;
```

如果在表达式中使用，例如：

```
if (counter == UPPER)
```

就会导致语法错误。这是因为预处理后，if 语句将变为

```
if (counter == 25 ;)
```

### 错误 9

在宏展开周围省略括号。考虑下面的宏：

```
# define SQRT(n) n * n
```

如果我们这样使用该宏，

```
int a;
a = 25 / SQRT (5);
```

我们期望 a 的值为 1，但实际上会是 25。这是因为预处理后，语句变为

```
a = 25 / 5 * 5;
```

### 错误 10

在宏模板和宏展开之间留下空格。

```
#define ABS(a) ((a) > 0 ? (a) : -(a))
```

这里，ABS 和 (a) 之间的空格会让预处理器认为你想将 ABS 展开为 (a)，这当然不是你想要的。

### 错误 11

在宏中使用具有副作用的表达式。考虑下面的宏：

```
#define TOTAL(a,b) (a + b)
int w, b = 5;
w = TOTAL(b++, b++);
```

预处理后，宏将展开为，

```
w = (b++) + (b++);
```

因此，与预期相反，b 将递增两次。

### 错误 12

混淆字符常量和字符串。在语句

```
ch = 'z'; dh = "z";
```

中，一个字符被赋值给 ch，而指向字符串 "z" 的指针被赋值给 dh。

请注意，它们的声明应为，

```
char ch; char *dh;
```

### 错误 13

忘记数组的边界。

```
int num[50] = {1};
for (i = 0; i <= 50; ++i)
    num[i] = i*i;
```

这里，数组 **num** 没有 **num[50]** 这样的元素，因为数组计数从 0 开始，而不是 1。如果程序越界，编译器不会发出警告。如果不加注意，在极端情况下，上述代码甚至可能导致计算机死机。

### 错误 14

忘记为字符串预留存放空终止符的额外位置。请记住，每个字符串都以 '\0' 结尾，因此其维度应足够大，既能容纳普通字符，也能容纳 '\0'。例如，如果要在数组 **word[]** 中存储字符串 "Jamboree"，则其维度应为 9。

### 错误 15

混淆各种运算符的优先级。

```
char ch;
FILE *fp;
fp = fopen("text.c", "r");
while ((ch = getc(fp)) != EOF)
    putch(ch);
fclose(fp);
```

这里，**getc()** 返回的值将首先与 EOF 进行比较，因为 != 的优先级高于 =。结果，赋给 **ch** 的值将是测试的真/假结果——如果 **getc()** 返回的值不等于 EOF，则为 1，否则为 0。上述 **while** 的正确形式为，



```c
while ( ( ch = getc ( fp ) ) != EOF )
putch ( ch ) ;
```

## Bug 16

引用结构体元素时，混淆运算符 -> 与运算符 .。在 . 运算符左侧应出现结构体变量，而在 -> 运算符左侧应出现指向结构体的指针。以下示例演示了这一点：

```c
struct emp { char name[ 35 ] ; int age ; } ;
struct emp e = { "Dubhashi", 40 } ;
struct emp *p ;
printf ( "\n%s%d", e.age ) ;
p = &e ;
printf ( "\n%d%d", p->age ) ;
```

## Bug 17

超出整型和字符的范围。请考虑以下代码片段：

```c
char ch ;
for ( ch = 0 ; ch <= 255 ; ch++ )
printf ( "\n%c%d", ch, ch )
```

这是一个无限循环。原因是，ch 被声明为 char 类型，其有效范围是 -128 到 +127。因此，当 ch 试图变为 128（通过 ch++）时，范围被超出。结果，-128 被赋值给 ch。因此条件满足，控制流留在循环内。

# ASCII 图表

![](img/b89c7894022dcee44acd869c71d258b6_459_0.png)

> "任何程序员的基本技能..."

当需要在内存中表示字母 A 时，无论是我按下还是你从键盘按下，都应使用相同的二进制。这需要一种表示它的标准方式。本章展示了该标准是什么...

PC 和笔记本电脑使用 256 个不同的字符。它们可以如图 D.1 所示分组。

| 字符类型 | 字符数量 |
| :--- | :--- |
| 大写字母 | 26 |
| 小写字母 | 26 |
| 数字 | 10 |
| 特殊符号 | 32 |
| 控制字符 | 34 |
| 图形字符 | 128 |
| | 总计 = 256 |

## 图 D.1

此 256 字符集列于以下页面。在 128 个图形字符中，可用于绘制单线和双线框的字符如图 D.2 所示。

![](img/b89c7894022dcee44acd869c71d258b6_460_0.png)

## 图 D.2

| 值 | 字符 | 值 | 字符 | 值 | 字符 | 值 | 字符 | 值 | 字符 | 值 | 字符 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | ⌂ | 22 | ¶ | 44 | , | 66 | B | 88 | X | 110 | n |
| 1 | ☺ | 23 | § | 45 | - | 67 | C | 89 | Y | 111 | o |
| 2 | ☻ | 24 | ↕ | 46 | . | 68 | D | 90 | Z | 112 | p |
| 3 | ♥ | 25 | ↓ | 47 | / | 69 | E | 91 | [ | 113 | q |
| 4 | ♦ | 26 | → | 48 | 0 | 70 | F | 92 | \\ | 114 | r |
| 5 | ♣ | 27 | ← | 49 | 1 | 71 | G | 93 | ] | 115 | s |
| 6 | ♠ | 28 | ↑ | 50 | 2 | 72 | H | 94 | ^ | 116 | t |
| 7 | • | 29 | ↓ | 51 | 3 | 73 | I | 95 | _ | 117 | u |
| 8 | ░ | 30 | ▲ | 52 | 4 | 74 | J | 96 | ` | 118 | v |
| 9 | ▒ | 31 | ▼ | 53 | 5 | 75 | K | 97 | a | 119 | w |
| 10 | ▓ | 32 | ! | 54 | 6 | 76 | L | 98 | b | 120 | x |
| 11 | ♂ | 33 | " | 55 | 7 | 77 | M | 99 | c | 121 | y |
| 12 | ♀ | 34 | # | 56 | 8 | 78 | N | 100 | d | 122 | z |
| 13 | ♪ | 35 | $ | 57 | 9 | 79 | O | 101 | e | 123 | { |
| 14 | ♫ | 36 | % | 58 | : | 80 | P | 102 | f | 124 | | |
| 15 | ☼ | 37 | & | 59 | ; | 81 | Q | 103 | g | 125 | } |
| 16 | ► | 38 | ' | 60 | < | 82 | R | 104 | h | 126 | ~ |
| 17 | ◄ | 39 | ( | 61 | = | 83 | S | 105 | i | 127 | ⌂ |
| 18 | ↕ | 40 | ) | 62 | > | 84 | T | 106 | j | 128 | Ç |
| 19 | ‼ | 41 | * | 63 | ? | 85 | U | 107 | k | 129 | ü |
| 20 | ¶ | 42 | + | 64 | @ | 86 | V | 108 | l | 130 | é |
| 21 | § | 43 | , | 65 | A | 87 | W | 109 | m | 131 | â |
| 132 | à | 154 | Ü | 176 | ° | 198 | ¶ | 220 | ■ | 242 | ≥ |
| 133 | â | 155 | ¢ | 177 | ÷ | 199 | ¦ | 221 | □ | 243 | ≤ |
| 134 | ä | 156 | £ | 178 | ¤ | 200 | ¸ | 222 | ■ | 244 | ¡ |
| 135 | ç | 157 | ¥ | 179 | ¿ | 201 | ¡ | 223 | ■ | 245 | ¬ |
| 136 | ê | 158 | ₧ | 180 | ´ | 202 | º | 224 | α | 246 | ÷ |
| 137 | ë | 159 | ƒ | 181 | ± | 203 | ³ | 225 | β | 247 | ≈ |
| 138 | ì | 160 | á | 182 | ¾ | 204 | ¶ | 226 | Γ | 248 | ° |
| 139 | î | 161 | í | 183 | ¶ | 205 | § | 227 | π | 249 | • |
| 140 | ï | 162 | ó | 184 | ¶ | 206 | ¶ | 228 | Σ | 250 | · |
| 141 | ñ | 163 | ú | 185 | § | 207 | ÷ | 229 | σ | 251 | √ |
| 142 | ò | 164 | ñ | 186 | ¶ | 208 | ▓ | 230 | µ | 252 | n |
| 143 | ô | 165 | Ñ | 187 | ¶ | 209 | ¶ | 231 | τ | 253 | ² |
| 144 | õ | 166 | ª | 188 | ¶ | 210 | ¶ | 232 | Φ | 254 | ■ |
| 145 | ö | 167 | º | 189 | ¶ | 211 | ¶ | 233 | θ | 255 | ■ |
| 146 | ÷ | 168 | ¿ | 190 | ¶ | 212 | ¶ | 234 | Ω | | |
| 147 | ø | 169 | ¬ | 191 | ¶ | 213 | ¶ | 235 | δ | | |
| 148 | ù | 170 | ¬ | 192 | ¶ | 214 | ¶ | 236 | ∞ | | |
| 149 | ú | 171 | ½ | 193 | ¶ | 215 | ¶ | 237 | ø | | |
| 150 | Û | 172 | ¼ | 194 | ¶ | 216 | ¶ | 238 | ε | | |
| 151 | Ù | 173 | ¡ | 195 | ¶ | 217 | ¶ | 239 | ∩ | | |
| 152 | Ý | 174 | « | 196 | ¶ | 218 | ¶ | 240 | ≡ | | |
| 153 | ¥ | 175 | » | 197 | ¶ | 219 | ■ | 241 | ± | | |

# 定期测试

![](img/b89c7894022dcee44acd869c71d258b6_463_0.png)

> "自信时，接受测试..."

当你没有准备好时，绝不应该参加测试。当你充分准备且自信时，绝不应该放弃接受测试的机会。本章将帮助你在准备就绪并充满信心后，检查你的优势和劣势...

## 定期测试 I

### （基于第 1 至 7 章）

时间：90 分钟
最高分：40 分

### [A] 填空：

- (1) 表达式 i++ 与 ______ 相同。
- (2) ______ 类型的值不能使用 switch-case 检查。
- (3) C 程序中的每条指令必须以 ______ 结尾。
- (4) int 数据类型的大小为 ______ 字节。
- (5) 在 ______ 循环中编写的语句即使条件为假也会执行一次。

### [B] 判断正误：

- (1) 语句 for ( ; ; ) 是一个有效语句。
- (2) 在 if - else if - else 语句中，如果所有 if 都失败，else 子句将生效。
- (3) ^ 运算符用于在 C 中执行幂运算。
- (4) C 在 = 运算符左侧只允许一个变量。
- (5) 条件运算符不能嵌套。

### [C] 以下程序的输出将是什么：

[5 分，每题 1 分]

```c
(a) # include <stdio.h>
int main( )
{
    int x = 5, y, z;
    y = x++ ;
    z = x-- ;
    printf( " %d %d %d", x, y, z ) ;
    return 0 ;
}
```

```c
(b) # include <stdio.h>
int main( )
{
int i = 65 ;
char ch = i ;
printf ( "%d %c", ch, i ) ;
return 0 ;
}
```

```c
(c) #include <stdio.h>
int main()
{
int i, j ;
for ( i = 1 ; i <= 2 ; i++ )
{
for ( j = 1 ; j <= 2 ; j++ )
{
if ( i == j )
break ;
printf ( "%d %d", i, j ) ;
}
}
return 0 ;
}
```

```c
(d) #include <stdio.h>
int main()
{
int x = 3, i = 1 ;
while ( i <= 2 )
{
printf ( "%d ", x *= x + 4 ) ;
i++ ;
}
return 0 ;
}
```

```c
(e) #include <stdio.h>
int main()
{
int a, b = 5 ;
a = !b ;
b = !a ;
printf ( "%d %d", a, b ) ;
return 0 ;
}
```

### [D] 指出以下程序中的错误（如有）：

[5 分，每题 1 分]

```c
(a) # include <stdio.h>
int main()
{
int i = 10, j = 20 ;
if ( i = 5) && if ( j = 10 )
printf( "Have a nice day" ) ;
return 0 ;
}
```

```c
(b) # include <stdio.h>
int main()
{
int x = 10 ;
if ( x >= 2 ) then
printf( "\n%d", x ) ;
return 0 ;
}
```

```c
(c) # include <stdio.h>
int main()
{
int x = 0, y = 5, z = 10, a ;
a = x > 1 ? y > 1 : z > 1 ? 100 : 200 : 300 ;
printf( "%d", a ) ;
return 0 ;
}
```

```c
(d) # include <stdio.h>
int main()
{
int x = 0, y = 5, z ;
float a = 1.5, b = 2.2, c ;
z = x || b ;
c = a && b ;
printf( "%d %f", z, c ) ;
return 0 ;
}
```

```c
(e) # include <stdio.h>
int main()
{
int a = 10, b = 5, c ;
c += a *= b ;
printf ( "%d %d %d" , a, b, c );
}
```

### [E] 尝试以下题目：[20 分，每题 5 分]

- (1) 编写程序计算以下级数的和：
  1!/2! + 2!/3! + 3!/4! + 4!/5! + ...... + 9!/10!

- (2) 编写程序，输入用户想要的数字，最后显示输入的正数、负数和零的个数。

- (3) 编写程序，找出通过键盘输入的一组数字的范围。范围是列表中最小数和最大数之差。

- (4) 如果通过键盘输入三个整数，编写程序判断它们是否构成勾股数。





## 周期测试 II
(基于第 8 至 12 章)

时间：90 分钟
最高分：40 分

### [A] 填空题：[5 分，每题 1 分]

- (1) _______ 函数用于清屏。
- (2) _______ 是变量，用于存储其他变量的地址。
- (3) _______ 被称为“取地址”运算符。
- (4) 用于为复杂公式赋予便捷名称的预处理指令称为 _______。
- (5) 以引用方式调用时，应向被调用函数传递变量的 _______。

### [B] 判断正误：[5 分，每题 1 分]

- (1) 一个函数一次可以返回多个值。
- (2) 每次调用函数时都会创建一组新的变量。
- (3) 所有类型的指针长度均为 4 字节。
- (4) 任何函数都可以变成递归函数。
- (5) 正确的构建顺序是：预处理 – 编译 – 汇编 – 链接。

### [C] 回答下列问题：[10 分，每题 2 分]

- (1) 为什么函数地址存储在栈上？
- (2) 我们如何决定变量应按值传递还是按引用传递？
- (3) 指针的大小不取决于其中存储的是谁的地址。请证明。
- (4) 有时结构体中可能存在空洞。它们存在的原因是什么？如何避免？
- (5) 递归调用应始终受 if 语句控制。为什么？请用示例说明。

### [D] 完成以下题目：[20 分，每题 5 分]

- (1) 定义一个函数，接收 4 个整数并返回这些整数的和、积和平均值。
- (2) 编写一个递归函数，打印从 main() 调用时接收的数字的质因数。
- (3) 编写宏，用于计算圆的面积、圆的周长、圆锥的体积和球的体积。
- (4) 编写一个程序，打印所有 char、int 和 real 类型的大小。

## 周期测试 III
(基于第 13 至 17 章)

时间：90 分钟
最高分：40 分

### [A] 填空题：[5 分，每题 1 分]

- (1) 提及数组名会得到数组的 _______。
- (2) C 允许我们超出数组的 _______ 和 _______ 界限。
- (3) 数组的大小是数组中各个元素大小的 _______。
- (4) 数组元素始终从 _______ 开始计数。
- (5) 结构体通常是 _______ 元素的集合。

### [B] 判断正误：[5 分，每题 1 分]

- (1) 如果数组很大，其元素可能存储在非相邻位置。
- (2) 所有字符串都以 '\0' 结尾。
- (3) 使用 #pragma pack 可以控制结构体元素在内存中的布局。
- (4) 二维数组的元素在内存中以行和列的形式存储。
- (5) 三维数组是若干个一维数组的集合。

### [C] 回答下列问题：[10 分，每题 2 分]

- (1) 如果超出数组界限，可能会发生什么？
- (2) 什么时候你更倾向于使用结构体而非数组来存储相似元素？请用示例说明。
- (3) 字符串指针数组的局限性是什么？如何克服？
- (4) 在二维数组 a[4][4] 中，为什么表达式 a 和 *a 都给出基地址？
- (5) 如何使用 scanf() 和 gets() 接收多单词字符串作为输入？

### [D] 完成以下题目：[20 分，每题 5 分]

- (1) 编写一个函数，接收一维数组、其大小和一个整数作为参数，并返回该整数在数组中出现的次数。
- (2) 创建一个包含 10 个城市名称的指针数组。编写一个程序，将城市按逆字母顺序排序并打印此逆序列表。
- (3) 声明一个名为 student 的结构体，包含姓名、年龄和地址。创建并初始化三个结构体变量。定义一个函数，将这些变量作为参数传递。该函数应将姓名转换为大写。打印结果结构体变量。
- (4) 编写一个程序，检查并报告 5 x 5 数组中第 i 行元素之和是否等于第 i 列元素之和。

## 周期测试 IV
(基于第 18 至 22 章)

时间：90 分钟
最高分：40 分

### [A] 填空题：[5 分，每题 1 分]

- (1) 0xAABB | 0xBBAA 的求值结果为 _______。
- (2) 枚举的值存储为 _______。
- (3) 可以使用 _______ 关键字为现有数据类型赋予新名称。
- (4) _______ 运算符可用于消除字符的 3 个最低有效位。
- (5) _______ 运算符用于反转字节中的位。

### [B] 判断正误：[5 分，每题 1 分]

- (1) 要检查字节中某个特定位是开启还是关闭，按位 | 运算符很有用。
- (2) 可以创建结构体的联合体。
- (3) 回调机制可以使用函数指针实现。
- (4) 对表达式 a ^= 5 求值时，a 的值会改变。
- (5) 按位运算符可用于 float 和 double。

### [C] 回答下列问题：[10 分，每题 2 分]

- (1) <<、>>、& 和 | 按位运算符的实用性是什么？
- (2) 定义 BV 宏。预处理器将如何展开涉及 BV 宏的以下表达式？
  int a = BV(5);
  int b = ~BV(5);
- (3) 以下表达式表示什么含义？
  long (*p[3])(int, float);
- (4) 建议一个合适的 printf()，可用于按以下格式打印杂货项目及其价格：
  - Tomato Sauce : Rs. 225.50
  - Liril Soap : Rs. 55.45
  - Pen Refill : Rs. 8.95
- (5) 什么时候有必要使用联合体？联合体变量的大小是多少？如何访问联合体变量的元素？

### [D] 完成以下题目：[20 分，每题 5 分]

- (1) 编写一个程序，使用按位运算符将两个整数相乘。
- (2) 编写一个程序，统计给定文本文件中的单词数量。
- (3) 编写一个程序，接收一组作为命令行参数的数字并打印它们的平均值。
- (4) 编写一个程序，通过按字节比较来检查两个文件的内容是否相同。

## 课程测试 I
(基于所有章节)

时间：150 分钟
最高分：70 分

### [A] 填空题：[5 分，每题 1 分]

- (1) 调用自身的函数称为 ______ 函数。
- (2) 预处理指令始终以 ______ 开头。
- (3) 指针表示法中表达式 a[i][j] 是 ______。
- (4) 字符串始终以字符 ______ 结尾。
- (5) 用于实现分支控制指令的关键字是 ______、______ 和 ______。

### [B] 连线配对：[5 分，每题 0.5 分]

| 描述 | 选项 |
|-------------|--------|
| 将位左移 | << |
| 将位转换为 0 | & |
| 复合赋值运算符 | *= |
| 将某位置 1 | \| |
| 类型转换运算符 | a = ( int ) b |
| 切换位 | ^ |
| 前自增运算符 | ++j |
| 比较运算符 | == |
| 取模运算符 | % |
| 条件运算符 | ?: |

### [C] 回答下列问题：[30 分，每题 3 分]

- (1) 为尺寸为 3 x 5 x 4 的三维数组分配空间。将该数组的每个元素设置为值 10。如果可用内存空间不足，则报告错误。
- (2) 创建一个字符串指针数组，用于存储 5 个人的姓名。这个数组的局限性是什么？
- (3) 创建一个数据结构来存储以下数据：
  水果名称
  水果颜色
  水果直径
  水果价格
  水果重量
- (4) 如果要调用一个函数，是否有必要提及其原型声明？如果是，为什么？
- (5) 对于由 FILE *fp 指向的文件，编写函数调用以执行以下操作：
  - 将指针设置在距文件开头第 5 个位置。
  - 将指针设置在距当前位置第 20 个位置。
  - 将指针设置在距文件末尾前第 15 个位置。
- (6) 假设存在一个名为 'myfunctions.h' 的用户定义文件。
  - 编写一条语句以在程序中包含此文件？
  - 你将在 'myfunctions.h' 中做出什么规定以防止它被包含两次？
- (7) argc 和 argv 与命令行参数分别代表什么？
- (8) 你将如何将类型 unsigned long int 重定义为 ULI，将 int ** 重定义为 DOUBLEPTR？typedef 语句的作用域是什么？
- (9) 指出以下代码片段中的任何错误：

```
int a ;
float b ;
char ch ;
scanf ( "%d %f %c", a, b, ch ) ;
printf ( "%d %f %c", a,&b, &ch ) ;
```

- (10) 以下代码片段的输出是什么？

```
int a = 10, b = 20, c = 0 ;
if ( a && b || c )
printf ( "Hello" ) ;
else
printf( "Hi" ) ;
if ( !a && !b )
printf ( "Good Morning!!!" ) ;
else





## [D] 尝试以下问题：[30 分，每题 6 分！]

- (1) 编写一个程序，定义一个名为 isalnum( ) 的函数。该函数应接收一个字符串，并检查其中所有字符是否为字母或数字。如果是，则返回 真，否则返回 假。针对以下字符串调用此函数：
  "ABCD1234"
  "Nagpur – 440010"

- (2) 定义一个枚举来表示红色、绿色、黄色、品红色和棕色。创建两个名为 Apple 和 Banana 的该枚举类型变量，并分别为它们赋予红色和黄色。打印这些颜色值，并说明它们会产生什么输出。

- (3) 定义一个名为 showbits( ) 的函数，用于显示其接收的 unsigned char 的所有位。针对值 45 和 30 调用此函数。说明 showbits( ) 对这些值会产生什么输出？

- (4) 编写一个程序，生成并打印数字 1、2、3 和 4 的所有唯一组合。

- (5) 编写一个迭代函数和一个递归函数，打印斐波那契数列的前十项。这两个函数中哪个运行得更快，为什么？

## 课程测试 II
（基于所有章节）

时间：150 分钟 最高分：70 分

## [A] 判断正误：[5 分，每题 1 分]

- (1) 任何函数都可以变成递归函数。

- (2) 宏展开指令可以用方便的模板替换复杂的公式。

- (3) 在表达式 * ( * ( a + i ) + j ) 中，变量 a 必须是二维数组。

- (4) char 数组不一定以 '\0' 结尾，但字符串必须以 '\0' 结尾。

- (5) 在表达式
  b = ( int * ) a ;
  ( int * ) 表示类型转换操作。

## [B] 将以下项目匹配：[5 分，每题 0.5 分]

| 描述 | 符号 |
|-------------|--------|
| 将位右移 | >> |
| 商 | / |
| 余数 | % |
| 检查位 1 或 0 | & |
| 后自增 | j++ |
| 三元运算符 | ?: |
| 地址处的值 | * |
| 地址 | & |
| 成员访问 | -> |
| 一元运算符 | Size of |
| 按位与 | & |
| >> | >> |

## [C] 回答以下问题：[30 分，每题 3 分]

- (1) 创建一个数据结构来存储以下数据：
  - 文档名称 – 传单 / 宣传单 / 小册子
  - 颜色数量 – 1 / 2 / 4 / 5
  - 尺寸 - 小 / 中 / 大
  - 纸张类型 – Maplitho / Bond / Artcard
  - 副本数量
  - 印刷数量 – 正片 / 负片

- (2) 为了存储一年中月份的名称，字符串数组和指向字符串的指针数组哪个更可取，为什么？

- (3) 考虑以下结构：

```c
struct Flower
{
    char name[ 20 ] ;
    int color ;
    int no_of_petals ;
} ;
struct Flower f[ 3 ] ;
```

编写语句，向数组 f[ ] 接收值并在屏幕上打印它们。

- (4) 给定两个矩阵 A[3][3] 和 B[3][3]，定义一个函数来检查矩阵 A 是否是矩阵 B 的转置。

- (5) 函数声明和函数定义有什么区别？在函数重定义和函数重复声明中，哪一个是错误，为什么？

- (6) 编写一段代码片段，执行以下操作：
  - 以二进制只读模式打开文件 'records.dat'。
  - 从文件开头跳过前 200 个字节。
  - 将接下来的 20 个字节读入数组 arr[ ]。

- (7) 使用命令行参数时，是否有必要使用变量 argc 和 argv？编写语句打印可执行文件的名称以及传递给程序的第一个和第二个参数。

- (8) 一旦使用 typedef 为类型赋予新名称，我们还能使用之前的类型吗？typedef 的效果能否也通过宏获得？如果是，如何实现？

- (9) 以下声明有什么区别？

```c
int * p[ 4 ] ;
int ( *q )[ 4 ] ;
```

- (10) 结构体和联合体在以下方面有什么区别：
  - 内存位置的共享
  - 大小
  - 元素访问

## [D] 尝试以下问题：[10 分，每题 5 分]

- (1) 考虑以下语句：

```c
int a = 20 ;
int *p ;
p = &a ;
```

仅使用 p 编写语句，以：
  - 在 a 中设置值 45。
  - 将 a 与 40 相乘并将结果存储在 a 中
  - 打印 a 的当前值

还要编写语句执行以下操作：
  - 递增 p
  - 递增后，如果变量 a 位于地址 4004，p 中将是什么？
  - 递增 p 会导致内存泄漏吗？

- (2) 编写一个程序，定义一个名为 isalpha( ) 的函数。该函数应接收一个字符串，并检查其中所有字符是否为字母。如果是，则返回 真，否则返回 假。针对以下字符串调用此函数：
  - "NambyPamby"
  - "Mumbai – 400010"

- (3) 定义一个枚举来表示一个人的婚姻状况——单身、已婚、离婚。创建两个名为 he 和 she 的该枚举类型变量，并分别为它们赋予单身和已婚的值。打印这些值，并说明它们会产生什么输出。

- (4) 定义函数 countzeros( ) 和 countones( )，用于计算其接收的 unsigned char 中 0 和 1 的数量。针对值 101 和 111 调用这两个函数。说明这些函数将返回什么值？

- (5) 编写一个程序，在单个语句中找出三个给定数中的最大值。使用此语句的优缺点是什么？

# 索引

![](img/b89c7894022dcee44acd869c71d258b6_481_0.png)

> “随机访问开始……”

有些人喜欢帮助，有些人不喜欢。但每个人都喜欢“快速”帮助。这个索引将帮助你跳转到那个快速帮助……

- \0, 257, 258
- l, 62
- I=, 41
- #define, 197, 198
- #elif, 204
- #else, 203
- #endif, 203, 204
- #if, 204
- #ifdef, 202, 203
- #ifndef, 203
- #include, 201, 202
- #pragma, 205, 206
- #pragma exit, 205
- #pragma pack, 299
- #pragma startup, 205
- #pragma warn, 206
- #undef, 205
- .., 291
- ->, 297
- %=, 82
- -, 367
- &, 57
- &&, 150, 371, 372
- *, 130
- *=, 82
- +, 81
- ++, 81
- +=, 82
- -=, 82
- /, 82
- <=, 41
- <, 41
- ==, 41
- >=, 41
- >>, 41
- >>, 368
- ?, 63
- ?, 63, 64
- |, 371
- ||, 57
- ^, 371
- ..., 394

### A
- 实际参数, 134
- 取地址运算符, 14
- 参数
- 实际, 134
- 形式, 134
- 算术指令, 24, 25
- argv, 353, 354
- argc, 353, 354
- argc, 353, 354
- 数组, 217, 218, 219
- 2-D, 239, 240
- 3-D, 247
- 使用指针访问数组元素, 223
- 访问元素, 218
- 边界检查, 219
- 声明, 218
- 初始化, 219
- 字符串指针数组的局限性, 281
- 内存映射, 219, 241
- char 类型, 257
- 传递二维数组, 241
- 传递给函数, 220
- 指针数组, 245
- 字符串指针数组, 278
- 结构体数组, 291
- 汇编器, 208
- 汇编, 208
- 结合性, 30
- auto, 182, 183

### B
- 二进制文件, 335
- 位段, 390
- 位编号, 365
- 位操作, 366
- 按位运算符, 367
- 边界检查, 219
- break, 96, 97
- 构建过程, 207

### C
- C 程序
- 形式, 9
- C++, 3
- 引用传递, 149, 154
- 值传递, 149, 154
- case, 111, 112, 113
- 字符常量, 7
- 有符号和无符号字符, 178
- close(), 341
- 命令行参数, 353, 354
- 注释, 10
- 编译, 13, 425
- 编译和执行, 13, 425
- Linux 命令行下的编译和执行, 430
- 步骤, 427
- 编译器, 14, 208, 425
- 32 位编译器, 178
- 复合赋值运算符, 82
- 条件编译, 202, 203
- 条件运算符, 63, 64
- 控制台 I/O, 309
- 控制台 I/O 函数, 309
- 格式化的控制台 I/O 函数, 310, 311
- 非格式化, 310, 318, 319
- const, 261
- 常量, 5, 6, 7
- continue, 98
- 控制指令
- case, 31
- 决策制定指令, 41
- 循环, 77

### D
- Dennis Ritchie, 3
- 数据类型
- enum, 385, 386
- 数据库管理, 299
- 决策控制指令
- switch, 111, 112
- default, 111, 112
- 错误检测, 356
- do-while, 99
- double, 179
- EOF, 327, 329
- 编辑器, 208
- 省略号, 394
- else, 41, 42
- enum, 385, 386, 387
- 读写错误, 356
- 转义序列, 310, 311, 314
- 执行, 13, 425
- 展开的源代码, 197, 200
- extern, 185, 186
- fclose(), 327
- fcntl.h, 342
- ferror(), 356, 357
- fflush(), 292
- fgetc(), 327, 329
- fgets(), 334, 335
- 文件 I/O, 309, 327
- 低级, 340
- 打开模式, 333
- 文件包含, 201
- 文件关闭, 329
- 文件复制, 340
- 文件句柄, 343
- 文件打开, 328
- 文件操作, 327
- 文件读取, 329
- float, 179
- 浮点模拟器, 292
- 向下取整, 327, 328
- for, 91, 97
- 形式参数, 134
- 格式说明, 310, 311
- 格式说明符, 12
- fprintf(), 336, 337
- fputc(), 330, 331
- fputs(), 334
- fread(), 336, 337
- fscanf(), 336, 337
- fseek(), 336, 337
- ftell(), 340
- 函数, 129, 130
- 被调用函数, 130
- 调用函数, 130
- 定义, 130
- 传递参数的顺序, 136
- 传递值, 133
- 返回类型, 139
- 从函数返回, 135
- 返回指针, 392
- 可变参数, 393
- fwrite(), 336, 337





## G

- GCC, 6, 426
- getchar( ), 318
- gets( ), 310, 318
- goto, 116

## H

- 运算符层次, 28

## I

- 集成开发环境 (IDE), 13
- I/O 重定向, 357
- 输入, 360
- 输入/输出, 360
- 输出, 358
- I/O 类型, 309
- if-else, 41
- 多条语句, 43
- 指令, 23, 24
- 指令
  - 算术指令, 24, 25
  - 控制指令, 31
  - 类型声明指令, 23
  - 类型, 23
- 整数和浮点数转换, 26
- 整数常量, 5
- 整数
  - short, long, signed, unsigned, 177, 178

## J

- Java, 3

## K

- 关键字, 4, 8

## L

- 库函数, 132

- 局限性，
  - 指向字符串的指针数组, 281
- linkfloat( ), 292
- 链接器, 208
- Linux 命令行, 430
- 逻辑运算符, 57, 59
- long, 177
- long double, 179
- 循环, 77
- 循环
  - do-while, 99, 100
  - for, 91, 92
  - 嵌套, 95
  - 奇异循环, 100
  - 技巧与陷阱, 79
  - while, 77
- 低级文件 I/O, 340

## M

- 宏展开, 197
- 宏与函数, 200
- 带参数的宏, 198, 199
- main( ), 12
- malloc( ), 228, 281

## N

- 负数, 180
  - 存储, 180
- 嵌套 if-else, 45
- 循环嵌套, 95
- Linux 下的 NetBeans, 427
- Windows 下的 NetBeans, 426

## O

- O_APPEND, 342
- O_BINARY, 342
- O_CREAT, 342
- O_RDONLY, 342
- O_RDWR, 342
- O_TEXT, 342, 343
- O_WRONLY, 342
- 目标代码, 208
- 运算符
  - 取地址, 14
  - 结合性, 30
  - 位运算, 367
  - 位与, 371, 372
  - 位或, 371, 372
  - 位异或, 371, 372
  - 位复合赋值, 376
  - 复合赋值, 82
  - 条件运算符, 63, 64
  - 层次, 28
  - 左移, 368
  - 逻辑运算符, 57, 59
  - 逻辑运算符, 367
  - 关系运算符, 41
  - 右移, 368
  - 取值, 150, 151
- 运算符, 13
- open( ), 342
- 传递参数的顺序, 136

## P

- perror( ), 356
- 指针, 149
- 指针
  - 与二维数组, 241
  - 与数组, 221
  - 与字符串, 261
  - 指向数组, 243
  - 指向函数, 391
- 预处理指令
  - 条件编译, 202, 203
  - 文件包含, 201
  - 宏展开, 197, 198
- 预处理器, 208
  - 特性, 197
- printf( ), 13, 14
- putchar( ), 310, 318
- puts( ), 310, 318

## R

- read( ), 341, 343
- 实数, 6, 7
- 实数—float, double, long double, 179
- 记录 I/O, 336, 337
- 递归, 167
- 重定向 I/O, 357
- register, 183
- 可重定位目标代码, 208
- 关系运算符, 41

- return, 133, 134, 135
- rewind( ), 338
- 字符常量规则, 7
- 整数常量规则, 5
- 实数常量规则, 6
- 变量命名规则, 7

## S

- SEEK_CUR, 339
- SEEK_END, 339
- SEEK_SET, 339
- S_IREAD, 343
- S_IWRITE, 341, 342, 343
- scanf( ), 15, 310, 316
- short, 177
- showbits( ), 375
- signed, 177
- sizeof( ), 337, 338
- sprintf( ), 317
- sscanf( ), 317
- 标准文件指针, 357
- 标准库函数, 137
- 标准库字符串函数, 261
- static, 184
- stdarg.h, 393
- stderr, 357
- stdin, 357
- stdout, 357
- 存储类, 181, 182
- 存储类
  - 自动, 182, 183
  - 外部, 185, 186
  - 寄存器, 183, 184
  - 静态, 184
  - 何时使用哪种, 189
- strcat( ), 262, 266
- strchr( ), 262
- strcmp( ), 262, 266
- strcmpi( ), 262
- strcpy( ), 262, 264
- strdup( ), 262
- strlen( ), 262
- 字符串 I/O, 317
- 字符串, 257
- 字符串
  - 边界检查, 260
  - strlen( ), 262, 263
  - strncat( ), 262
  - strncpy( ), 262
  - strncmp( ), 262
  - strnicmp( ), 262
  - strset( ), 262
  - strrev( ), 262
  - str( ), 262
  - strtok( ), 262

## T

- Turbo C/C++, 426
- 文本文件, 335
- 类型转换, 389
- typedef, 388
- 赋值中的类型转换, 27
- 类型声明指令, 23
- I/O 类型, 309
- 指令类型, 23

## U

- 联合体, 395, 396, 397
- unsigned, 177
- 结构体的用途, 299
- << 的用途, 371
- & 的用途, 372
- ? 的用途, 375
- 联合体的用途, 397

## V

- Visual Studio, 427
- va_arg, 393
- va_list, 393
- va_start, 393
- 取值运算符, 151
- 可变数量的参数, 393
- 变量, 11
- 类型, 7
- 用法, 11
- void, 129, 228, 281
- volatile, 398

## W

- 为什么使用函数, 132
- while, 77, 79
- write( ), 341, 343

## Yashavant Kanetkar

Yashavant Kanetkar 的 C、C++、Java、ASP.NET 和嵌入式系统编程图书及 Quest 视频课程已成为传奇。在过去二十五年中，他创造、塑造并培养了数以百万计的软件职业生涯。

为表彰他对软件社区的贡献，印度理工学院坎普尔分校（IIT Kanpur）授予他“杰出校友奖”。他还连续五年获得微软颁发的“最佳 .NET 技术贡献奖”和“最有价值专业人士奖”。

![](img/b89c7894022dcee44acd869c71d258b6_489_0.png)

## 第 17 版

## 《C 语言入门》

## C 编程语言权威指南

这本经典书籍的新版本已彻底改版，但始终忠实于使其成为全球学生、教师和软件专业人士最爱之作的原则。“简洁性”——这不仅是本书此前十六个英文版本的标志，也是其印地语、古吉拉特语、日语、韩语、中文和美版的标志。本书不假设读者有任何编程背景。它从基础开始，循序渐进，使读者在书末能轻松应对高级主题。每一章包含

- 对概念的清晰解释。
- 经过深思熟虑、完全可用的编程示例。
- 章末练习，帮助你练习本章所学技能。
- 每章末精心制作的“KanNotes”，帮助读者记忆和复习本章涵盖的概念。

## 销量超过 300 万册

## 本书的一些突出特点包括

- 数据类型
- 优先级与结合性
- 控制指令
- 函数
- 指针
- 递归
- 字符串
- 多维数组
- 指针数组
- 字符串
- 预处理指令
- 构建过程
- 结构体
- 联合体

- 枚举
- 控制台 I/O
- 文件 I/O
- 可变数量的参数
- typedef
- 类型转换
- 位运算符
- 位段
- 命令行参数
- 错误处理
- 使用不同 IDE 进行编译
- 典型 Bug
- 面试常见问题

