

- 23.2 #include <iterator> . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 138
  - 23.2.1 前向迭代器 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 139
  - 23.2.2 双向迭代器 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 139
  - 23.2.3 随机访问迭代器 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 140
- 23.3 #include <vector> . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 140
- 23.4 #include <map> . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 141
- 23.5 延伸阅读 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 143

## 许可协议

![](img/2ce6f85dcc7178c5bc64eefc344b248b_12_0.png)

Jeremy A. Hansen (jeremyhansen@acm.org) 的这部作品根据知识共享署名-非商业性使用-相同方式共享 3.0 非移植版协议进行许可，详情见

http://creativecommons.org/licenses/by-nc-sa/3.0/legalcode

## 主要参与者

**责任编辑：**

Jeremy A. Hansen，博士，CISSP

**技术编辑与排版：**

Jeremy A. Hansen
Matt Jadud，博士
Craig D. Robbins
Theodore M. Rolle， Jr.
Levi Schuck

**媒体与对外联络：**

Matthew E. Russo

**封面艺术与平面设计：**

Allyson E. Lefebvre

**内容作者：**

Tyler Atkinson, Troy M. Dundas, Connor J. Fortune, Jeremy A. Hansen, Scott T. Heimann, Benjamin J. Jones, Michelle Kellerman, Michael E. Kirl, Zachary LeBlanc, Allyson E. Lefebvre, Gerard O. McEleney, Phung P. Pham, Megan Rioux, Alex Robinson, Kyle R. Robinson-O'Brien, Jesse A. Rodimon, Matthew E. Russo, Yosary Silvestre, Dale R. Stevens, Ryan S. Sutherland, James M. Verderico, Christian J. Vergnes, Rebecca Weaver, Richard Z. Wells, 和 Branden M. Wilson.

**资金与支持：**

Peter Stephenson，博士，VSM，CISSP，CISM，FICAF，LPI，诺里奇大学高级计算与数字取证中心
Andrew Pedley，Depot Square Pizza 餐厅

## Kickstarter 支持者：

Nathan Adams, Chris Aldrich, Jay Anderson, Kent Archie, Erik Arvesand, Astrolorg, Pophe Ayers, Papa Joe Barr, Julia Benson-Slaughter, Georgia Perimeter College, Patrick Berthon, Francis Bolduc, Greg Borenstein, Patrick Breen, Igor Bronstein, ValdeMar Bucilic, Ross Buckley, Nikita Burstse, Jakob Byesvik, David Camara, Dave M. Campbell, Brian V. Campbell III, S. Canoer, Serge Canizareis, Andrew Carlberg, Casey B. Cessum, Winston Chow, W. Jesse Clemens, Greg Crawford, Sean Cristofori, Jordan G Cundiff, Michael David, Joseph Davies, Ashley Davis, David C. Dean, DJS, Carlton Doc Dodd, Phil Dodds, Dominic, Sankar Dorai, dryack, Matt DuHarte, Brandon Duong, Van Van Duong, Daniel Egger, Chris Fabian, Jorge F. Falcon, Tek Francis, Fuchsi, Steve Gannon, Michael Gaskins, Gavil, Adam Gibson, Russell E. Gibson, Goldenwynarm, James Green, Brian J. Green, Casey Grooms, Vitalik Grunkevskiy, Vegas Guldal, Felix Gutbrodt, Jereen, Tyy B. Hahn, Paul R. Harms - Norwich 1975, Corey H. Hart, MIBA, Aaron A. Hayward, Josh Heffner, Greg Holland, Henry Howard, Mark V Howe, Ivaliy Ivanov, Matt Jadud, Joseph Jaoudi, Tim R. Johnson, Bii-Wan Kentoji, MARK King, Mitchell Kogut III, Sigmond Kopperud, Michael Korolev, Jamie Korta, Aria Kraft, Alexander Tyyr Kristjanson, Richard Kutchser, Eric Laberge, John Lagerquist, Philip Lawrence, Mark Brent Lee, John and Nancy LeFebvre, Nevin :-) Liber, Jonathan Lindquist, Thomas Lockney, Stuart A. MacGillvray, Dr. Pedro Maciel, Troels Heinlet Madsen, William Marone, Fred Mastroaspqua, Miles Mawyer, michael mazzello, Ryan McDonough, Matt McCadden, John McIntosh II, Sean McNamea, mdasarawan, Brandon Meskimen, Andrew Mike, G.F. Miller IV, Marcus Milin, Salvador Torres Morales, Danny Morgan, Ken Moulton, Aaron Murray, niv, Jon Nabenluft, Philip K. Nicholson, charrienselens, Pontus Nilsson, Mike Noble, Aleksander R. Nordgarden-Radner, Greg O'Hanlon, Doug Otto, Randy Padawer, Ph.D., J Palmer, Tasos Papastylianoa, Paul, James Pearson-Kirk, Matthew Peterson, Gregory Petrow, mezmalno, Joachim Pileborg, Kyle Pinches, pgh, Mary Purdey, Marshall Reeves, Matthew Ringman, Craig D. Robbins, Antonio Rodriguez, Armando Emanuel Roggio, Victor Suarez Rovere, Christian Sandberg, Jaymes Sattler, Paolo Scalia, Patrick Scheld, Daniel Schmitt, Levi Schuck, Raman Sharma, Himankali, Michael Shashova, Daniel Shiffman, Clay Shirky, sillygoatgic, Kevin J. Sronka, Brian Smith, Hazel Smith & Rebecca Twigg, Andy Speelwover, Kasper Sorens, Derek A. Spangler, Speckman, Kellan St Louis, Nick Stefanou, Steve, Andrew Steward, Jeremy Stuvivant, Cyrille Tabary, Adam T. Tannir, M Taylor, Telecat Productions, Aron Tennial, Mitchell Tibbrook, Nathan Tolbert, Devin M. Tomlinson - Vermont Born, Todd Trimble, Michael von Slobbe, James A. Velez, Marco Verdechia, David Walter, Lother Werzinger, Wayne West, Sean Whealy '05 & M'08, Mark Wheeler, Tommy Widenflycht, Dylan Widis, Tony Williams, Adam M. Williams, Stephen D. Wilson, Dylan Wilson, Wesley Wiser, wizzy, Sam Wright, Janet Hong Yam, 和 Jay Yaworski.

## 第 1 章

### 历史

C++ 由 Bjarne Stroustrup 开发，已成为世界上最流行的编程语言之一。最初，它是作为对由贝尔实验室开发的 C 语言的改进而设计的。C 语言开发于 20 世纪 70 年代初，其名称源自 B 编程语言，而 B 语言又源自 BCPL 语言。C 语言获得了大量的追随者，部分原因在于它被用于开发 UNIX 操作系统。由于其普及程度和市场上存在的多个版本，美国国家标准学会（ANSI）于 1982 年成立了一个委员会，旨在制定 C 语言的标准，该标准于 1989 年被采纳。

Stroustrup 从“面向对象编程将是 C 语言的重要补充”这一理念出发，创建了 C with Classes。1983 年，Stroustrup 的贡献正式被称为 C++，其名称源于 C 语言加上 ++（自增）运算符。直到 1998 年，C++ 的国际标准才得以确立。

自那以后，大多数变更都是微小的。2005 年，ISO 发布了一份报告，列出了计划纳入下一版 C++ 的特性。这些特性的早期版本被称为 C++0x，直到 2011 年 ISO 发布 C++11 标准。

在本书中，我们将倾向于使用较旧的技术，即 C++11 之前的技术。当讨论 C++11 特性时，我们会特别指出。虽然并非所有新特性都会得到讨论，但我们将尽力在行文过程中进行解释。

## 第 2 章

### 变量

变量对每位程序员都至关重要——无论你使用什么编程语言，它们都将是你的编程工具包中的关键组成部分。简而言之，变量是内存中可用于存储一定范围值的空间。表 2.1 中展示了一些基本数据类型。关于数据类型的深入讨论，请参考第 9 章。

|  |  |
|---|---|
| `int` | 整数（integer）的缩写；存储整数 |
| `char` | 字符（character）的缩写；存储单个字母、数字或符号 |
| `bool` | 布尔值（Boolean）的缩写；存储 `true` 或 `false` |
| `float` | 浮点数（floating point number）的缩写；存储带有小数部分的数字 |
| `double` | 双精度浮点数（double precision floating point number）的缩写；存储比 `float` 更大、小数部分位数更多的数字 |

表 2.1：几种基本数据类型

### 2.1 我该如何决定需要哪种数据类型？

你可以对变量进行的操作取决于它们包含的数据类型。例如，你不能在 char 中存储数字 100000，因为 char 仅存储字符数据。要存储 100000，程序员应使用 int。如果你认为要处理的是带有小数部分的数字，你至少需要一个 float。通常，你希望使用能够完成工作所需的最小变量类型。简而言之，如果是整数，int 就足够了；如果是真或假，使用 bool；如果是字母，使用 char；如果是小数，使用 float；如果是很大的数字或小数点后有很多位数的数字，使用 double。

### 2.2 标识符

现在我们对程序中使用的变量类型有了一些了解。如何让程序区分多个 int、char 或 double？我们必须给它们命名！我们给变量起的名称赋予了它一个身份，因此被称为标识符。标识符几乎可以是您想要的任何东西，前提是标识符不以数字或符号开头。¹ 请记住，变量名只能是一个单词长。如果您愿意，可以使用下划线来替代空格，并注意 C++ 是区分大小写的。也就是说，testresults、TestResults 和 Test_Results 都是不同的标识符。

### 2.3 声明变量

创建变量的那行代码称为声明。声明是程序告诉计算机“为我保留一块具有此名称的内存空间。”

一个名为 myVariable 的整数变量的声明如下所示：

```
int myVariable;
```

在声明变量时，遵循特定的语法——即该语言的语法规则集——是很重要的。注意，第一部分（int）是变量的数据类型。第二部分是标识符（myVariable），即变量名。最后一部分是分号（;），它标志着语句的结束。你可以将 C++ 中的分号理解为等同于句子末尾的句号。

¹有几个例外，包括那些描述数据类型的单词（如上表所示）以及诸如 if 和 while 等其他关键字，这些将在后面的章节中介绍。

