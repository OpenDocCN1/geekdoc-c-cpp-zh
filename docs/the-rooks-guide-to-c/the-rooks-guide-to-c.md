# C++ 入门指南






# 前言

你正在阅读的是我希望未来能不断完善的一系列的 C++ 教科书中的第一版。在一个全志愿的基础上，我们相当快地从灵感走向了出版，因此，如果我有无限的时间，我会添加和改变许多内容。绝大部分内容是由诺里奇大学（Norwich University）的 25 名学生（大多是新生！）在一个漫长的周末内、在不到 36 小时内写成的。有些内容是我写的，有些则是我们的技术编辑团队添加的，他们把我们因睡眠不足而语法糟糕的文字转化成了因睡眠不足而语法稍好的文字。

接下来的发展主要取决于你们！如果有缺失或需要澄清的部分，请花一点时间进行更改。如果你不想麻烦自己去 GitHub 仓库，可以直接把你的增补和修改发给我。

首先，我要感谢我的家人，感谢他们在我写作周末以及整个夏天进行编辑和排版时给予的包容，我并没有陪在他们身边。我保证明年夏天不会再这样了！

其次，我要感谢技术编辑和排版人员，没有他们，这本书会丑得多。感谢 Ted Rolle 构建了初始的 LaTeX 框架，感谢 Matt Jadud 在协作环境中如何管理排版文件堆方面提供了极其有用的指导。我还要感谢 Craig Robbins 和 Levi Schuck，他们在地球的不同两端，为将这本书变成现在的模样做出了大量贡献。如果我们有幸见面，我要请喝一杯啤酒或你当时正在喝的东西！

我也要感谢所有 Kickstarter 支持者，不仅感谢他们使这一切成为可能的资金，还感谢他们强化了这是一种对社区有益贡献的观念。Peter Stephenson 和 Andrew Pedley 还在教科书撰写黑客马拉松周末期间直接提供了食物，没有他们，我们就永远无法完成饱和脂肪酸配额！（给未来项目负责人的提示：没有什么比免费食物更能让一群对编程态度通常不温不火的大学学生去写教科书了。甚至食物是什么都无所谓。真的。）

感谢 Matt Russo 拍摄视频，并组织了与 Kickstarter 项目相关的媒体和社交网络工作，直到写作周末结束。

特别感谢 Allyson LeFebvre¹，感谢她提供的教科书摄影、若干图表，以及对半最终稿教科书的大量搜索，找出了我漏掉的一系列错误。

最后（也绝非最次要的）感谢所有亲自或数字方式到场的所有学生。而且，在不显得过于自大的情况下，你们提醒我们所有人，通过现身可以让世界变得更美好。继续现身吧！

杰里米
jeremyhansen@acm.org
2013年11月26日

¹ 读音是 "la-fave"，每个人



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

# 第 1 章

## 历史

C++ 由 Bjarne Stroustrup 开发，已成为世界上最流行的编程语言之一。最初，它是作为对由贝尔实验室开发的 C 语言的改进而设计的。C 语言开发于 20 世纪 70 年代初，其名称源自 B 编程语言，而 B 语言又源自 BCPL 语言。C 语言获得了大量的追随者，部分原因在于它被用于开发 UNIX 操作系统。由于其普及程度和市场上存在的多个版本，美国国家标准学会（ANSI）于 1982 年成立了一个委员会，旨在制定 C 语言的标准，该标准于 1989 年被采纳。

Stroustrup 从“面向对象编程将是 C 语言的重要补充”这一理念出发，创建了 C with Classes。1983 年，Stroustrup 的贡献正式被称为 C++，其名称源于 C 语言加上 ++（自增）运算符。直到 1998 年，C++ 的国际标准才得以确立。

自那以后，大多数变更都是微小的。2005 年，ISO 发布了一份报告，列出了计划纳入下一版 C++ 的特性。这些特性的早期版本被称为 C++0x，直到 2011 年 ISO 发布 C++11 标准。

在本书中，我们将倾向于使用较旧的技术，即 C++11 之前的技术。当讨论 C++11 特性时，我们会特别指出。虽然并非所有新特性都会得到讨论，但我们将尽力在行文过程中进行解释。

# 第 2 章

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





它标志着一个完整思想的结束。注意，你可以同时声明多个相同数据类型的变量。请看下面的例子：

```c
int x, y, z;
double a;
```

上面的例子创建了三个 int 类型的变量，分别命名为 x、y 和 z，以及一个 double 类型的变量 a。

### 2.4 初始化变量

在声明变量时就可以立即为其赋值。这称为**初始化**变量。做法是：在变量名后面跟一个等号（=，即**赋值运算符**）、值以及一个分号。请看下面的例子：

```c
int x = 20;
double a = 2.2;
```

注意，未初始化的变量如果在被赋值之前的任何地方使用，都可能导致问题。声明变量时，该变量所在的内存空间中原本的内容会保留下来，这会使变量的值不可预测。这意味着，在声明变量时将其初始化为某个合理的初始值通常是个好主意。

### 2.5 赋值语句

赋值语句是在变量声明之后为其赋值的一种方法。所有赋值语句的等号左侧都是被赋值的变量，右侧是要赋的值。注意，赋值号右侧的表达式可以包含乘法、除法、加法和减法等算术运算，甚至还可以包含其他变量。请看下面的例子：

```c
int a = 1, b = 2, x = 0, y = 0;
x = a + b;
y = x;
```

### 2.6 复习题

- 1. 声明两个 int 类型的变量，并将它们初始化为合适的值。
- 2. 声明三个整型变量：sum、a、b。将变量 a 和 b 初始化为合适的整数，并使用赋值语句将 a 加 b 的结果赋给 sum。
- 3. 声明一个名为 number 的 double 变量，并将其初始化为 13.6。
- 4. 编写一个声明了 3 个变量的程序。创建一个名为 myFloat 的 float、一个名为 myInt 的 int 和一个名为 myDouble 的 double。分别将它们初始化为 3.14、3 和 3.14159。

### 2.7 复习答案

- 1.
```c
int a = 6;
int b = 0;
```
- 2.
```c
int sum, a = 6, b = 0;
sum = a + b;
```
- 3.
```c
double number = 13.6;
```
- 4.
```c
int main()
{
    float myFloat = 3.14;
    int myInt = 3;
    double myDouble = 3.14159;

    return 0;
}
```

### 2.8 延伸阅读

- http://www.cplusplus.com/doc/tutorial/variables/
- http://www.tutorialspoint.com/cplusplus/cpp_variable_types.htm

## 第 3 章

### 字面量与常量

### 3.1 字面量

字面量是变量之外的值，例如 5、9、103 和 −21。它们每一个都是 int，但字面量可以是任何数据类型。关键在于，这些值是 C++ 编译器已经识别的，并且不能更改。换句话说，你无法让编译器把字面量 3 的值变成 4，因为 3 是常量。表 3.1 给出了几个例子。

### 3.2 声明的常量

我们把值不能改变的变量称为常量。声明常量之后，无论如何你都无法更改它。声明普通变量和声明常量的区别在于，我们只需在声明中的数据类型前加上关键字 const。这表明 const 后面跟随的变量和类型都将是常量，不能更改。由于它是常量，我们还需要在声明变量时初始化它的值。下面是一个例子（我们很快会在第 5 章中介绍 cout 对象）：

```c
const float pi = 3.14;
float radius = 5, area;

area = radius * radius * pi;
cout << area; // outputs 78.5
```

| 字面值 | 数据类型 |
| :--- | :--- |
| 123.45f | float |
| 13.8903 | double |
| -389283220.342423 | double |
| 49e-8 | double |
| 12 | int |
| 12u | unsigned int |
| 'x' | char |
| "text" | string |
| true | bool |
| false | bool |

表 3.1：几个字面量的示例

### 3.3 复习题

- 描述字面量和声明常量之间的区别。什么时候声明的常量比字面常量更有用？
- 普通变量和常量有什么区别？
- 用 C++ 编写一个程序，实现以下功能：
  - 声明一个名为 Feet 的 double 变量。将其初始化为你的身高。
  - 声明一个名为 MetersPerFoot 的 double 常量，值为 0.3048。
  - 声明一个名为 Meters 的 double 变量。将其设置为 Feet 乘以 MetersPerFoot。
- 编写一个程序，针对任意给定的半径显示圆的直径和面积。使用 const float 表示 π。

### 3.4 复习答案

- 字面量是未存储在变量中的值；常量是存储在变量中且不会改变的值。
- 普通变量可以被更改或覆盖；常量不能被更改或覆盖。
- 3.
```c
double Feet = 5.5;
const double MetersPerFoot = 0.3048;
double Meters = Feet * MetersPerFoot;
```
- 4.
```c
float radius = 5;
const float pi = 3.14159;
double diameter, area;
diameter = radius * 2;
area = pi * (radius * radius);
```

## 第 4 章

### 赋值

赋值是用户或程序员为变量赋值的一种方式。在 C++ 中为变量赋值的方式与我们在数学中的做法不同。在数学中，我们可以说 x = 3 或 3 = x，但在 C++ 中，把值 3 赋给 x 唯一可接受的方式是写 x = 3。表达式 x = 3 中的 = 称为**赋值运算符**。它允许程序根据变量的类型设置变量的值。下面是一些为不同类型的变量设置值的例子：

```c
int x = 4;
char alpha = 'A';
string word = "Alpha";
float y = 3.14;
```

我们可以使用赋值运算符声明变量并立即为这些变量赋值。当我们把字面值赋给 `char` 类型的变量时，该值必须用单引号括起来（例如 'A'）。当我们把值赋给 `string` 类型的变量时，字面值必须用双引号括起来（例如 "Alpha"）。不过，我们并不一定要初始化变量的值。我们可以在代码后面的位置这样设置它们：

```c
int myVal;
//some code
myVal = 0;
```

在本节所有使用赋值运算符为变量赋值的代码行中，“被赋予值的那个东西”称为**左值**，而*右侧*被存储到变量中的表达式称为右值。像 'A' 或 3 这样的字面量永远不能是左值。除字面量之外，右值还可以由其他变量组成，如下所示：

```c
myVal = myVal2;
```

尽管 myVal2 是一个变量，我们在这里只使用变量中存储的值，而不是变量本身。例如，如果 myVal2 的值是 6，那么使用上面的代码后，myVal 将被赋值为 6。

我们还可以像这样把算术表达式的结果存储在变量中：

```c
myVal = 5 + 6; // assigns myVal a value of 11
```

但我们不能写

```c
5 + 6 = myVal; // ERROR!
```

因为 5 + 6 并不指向一个可以存储值的位置。我们还可以像这样把算术表达式与变量组合作为右值：

```c
myVal2 = 6;
myVal = 4 + myVal2;
```

在这种情况下，变量 myVal 将被赋值为 10，因为变量 myVal2 被初始化为 6，而 4 + 6 等于 10。myVal2 的值保持不变。要确保变量 myVal、变量 myVal2 和字面量 4 是相同类型。例如，下面的代码会导致错误：

```c
int myValue = 4;
int yourVal;
string myString = "word";

yourVal = myValue + myString;
// Adding string to an int is
// probably not what you meant!
```

当我们尝试组合不同类型的变量时，编译器会非常生气。这条规则的一些例外情况是尝试组合 float、int 和 double。这些类型能够（在一定程度上）组合，因为它们都是数值。double 和 float 都可以保存带小数点的值，例如 -3.14、0.003 或 5.167289，而 int 只能保存整数值，例如 2、-18 或 100。有关数据类型之间转换的更多信息，请参阅第 9 章。





### 4.1 复习题

- 1. 下列哪一项是给类型为 **int** 的变量 x 赋值的不正确方式？

  (a) 7 = x;
  (b) **int** x = 7;
  (c) **int** x(7);
  (d) x = 7;

- 2. 下列哪一项是给类型为 **string** 的变量赋值的不正确方式？

  (a) **string** myString = "word";
  (b) **string** myString = 'word';
  (c) myString = "word";

- 3. 下面的代码不正确吗？如果不正确，为什么？如果正确，又为什么？

  ```cpp
  int x = 6, y;
  char myChar = 'x';
  y = myChar + x;
  ```

- 4. 编写一个程序，声明两个 **int** 变量和两个 **double** 变量。对你声明的每个整数变量分别加 5 和减 5。然后对你的 **double** 变量分别加 7.32 和减 7.32。然后把你的每个结果输出到屏幕上。

### 4.2 复习题答案

- 1. **a. 当我们把一个值存入变量时，变量位于赋值运算符的左边，而被存入该变量的值位于赋值运算符的右边。**

- 2. **b. 字符串字面量必须用双引号括起来，而不是单引号；单引号用于单个字符，例如 'b'。**

- 3. 这段代码不正确。它可能不会产生预期的结果；它试图把一个 **int** 和一个 **char** 相加，并把该值存储到类型为 **int** 的变量中。

# 第5章

## 输出

C++ 中的输出是通过 `cout` 对象（“console **输出**”）完成的。`cout` 对象把有用的信息打印到屏幕上供用户查看。例如，如果我们想用 *请输入你的名字* 来提示用户：我们就要使用 `cout`。当你刚开始学习 C++ 时，`cout` 极其重要，因为它让你能够显示任何变量的当前状态，并在程序的任何位置向用户提供反馈。让我们来编写一个向屏幕输出内容的程序：

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "Go Cadets!";
    return 0;
}
```

符号 `<<` 称为**插入运算符**，它必须位于 `cout` 和你想显示到屏幕上的内容之间。在这个例子中，我们显示的是一个字符串字面量 `"Go Cadets!"`。如你所知，C++ 中的每条语句都以分号结尾，这一条也不例外。

不过，如果我们想打印更多内容呢？

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "Go Cadets!";
    cout << "You can do it!";
    return 0;
}
```

试着编译并运行它。它能运行，但这并不是我们真正想要的输出。你会得到：

Go Cadets!You can do it!

我们如何让它们分别显示在不同的行上呢？其中一种方法是使用 `endl` 对象。`endl` 的意思是“结束行”，当你想要结束一行并在下一行重新开始时使用——它就像在键盘上按下回车键。你还需要在字符串字面量和 `endl` 之间再加一个插入运算符。把这些放在一起看起来像这样：

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "Go Cadets!" << endl;
    cout << "You can do it!";
    return 0;
}
```

这会打印：

Go Cadets!
You can do it!

这样就更符合预期了。另外，我们可以把使用 `cout` 的两行合并成一行，像这样：

`cout << "Go Cadets!" << endl << "You can do it!";`

另一种实现方式不需要额外的插入运算符，就是使用特殊字符 `'\n'`。`'\n'` 是换行符；它会打印一个新行，就像 `endl` 对象一样。

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "Go Cadets!\nYou can do it!";
    return 0;
}
```

这会打印：

Go Cadets!
You can do it!

我们可以与控制台输出对象一起使用的另一样东西是特殊字符 `'\t'`。打印这个字符等同于在键盘上按下 Tab 键，用于缩进和格式化。我们来看一个使用了换行符、制表符和一些文本的例子：

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "\tGo Cadets!\nYou can do it!";
    return 0;
}
```

这段代码打印：

    Go Cadets!
You can do it!

我们并不总是必须用 `cout` 向屏幕输出文字。我们还可以打印 `int`、`double` 和 `float` 类型的变量，并控制小数点后出现的位数。例如，如果我们有一个包含值 3.14159265 的变量，我们可能只关心小数点后的前两位数字，只想把 3.14 输出到屏幕上。我们使用 `precision()` 成员函数来实现这一点。这个函数调用会使后续的 `float` 或 `double` 变量按照指定的小数位数打印。在下面的代码中，位数被设置为 2：

```cpp
#include <iostream>
using namespace std;
int main()
{
    double num = 3.14159265;
    cout.precision(2);
    cout << num << endl;
}
```

这段代码打印：

3.14

为了以类似电子表格的方式显示数据，我们可以创建字符字段，并使用 `width()` 和 `fill()` 成员函数设置每个字段中的字符数量。注意下面代码中 `left` 标志的使用，它把输出定位在字段的左侧；默认情况下输出位于右侧：

```cpp
#include <iostream>
using namespace std;
int main()
{
    cout << "Norwich" << endl;
    cout.width(15);
    cout << "University" << endl;
    cout.fill('*');
    cout.width(20);
    cout << left << "Corps of Cadets" << endl;
}
```

上面的代码打印：

Norwich
    University
Corps of Cadets*****

### 5.1 复习题

- 1. 下列哪一项是向屏幕输出 Hello World 的正确方式？

  (a) output: "Hello World";
  (b) cout >> "Hello World";
  (c) cout << "Hello World";
  (d) console.output << "Hello World";

- 2. 下列哪一项是正确的方式，在一行输出 Hello!，并在下一行输出 Goodbye!？

  (a) cout >> "Hello!" >> "Goodbye!";
  (b) output: "Hello!\nGoodbye!";
  (c) cout << "Hello!" << \n << "Goodbye!";
  (d) cout << "Hello!" << '\n' << "Goodbye!";

- 3. 除了上一题的答案之外，再写出两种在屏幕上分两行打印 Hello! 和 Goodbye! 的替代方法。

- 4. 在 `main()` 中编写几行代码，使用 `width()` 和 `fill()` 函数在屏幕上打印 Programming!，并在其后打印 4 个 'x' 字符。

- 5. 编写代码，把值 124、12.376、z、1000000 和 strings! 作为彼此独立的值输出，并用空格分隔。

- 6. 下列程序的输出是什么？

  ```cpp
  #include <iostream>
  #include <string>
  using namespace std;
  int main()
  {
      string shirt = "maroon", pants = "blue";

      cout << shirt << " " << pants << endl;
      return 0;
  }
  ```

### 5.2 复习题答案

- 1. c.

- 2. d.

- 3. `cout << "Hello!" << endl << "Goodbye!";` 或 `cout << "Hello!\nGoodbye!";`

  （其他类似的答案也是可能的）

- 4. `cout.fill('x');`

  `cout.width(16);`

  `cout << left << "Programming!";`

- 5. `cout << 124 << " " << 12.376 << " z" << 1000000 << " strings!";`

- 6. maroon blue

### 5.3 延伸阅读

- http://java-samples.com/showtutorial.php?tutorialid=245
- http://www.cplusplus.com/doc/tutorial/basic_io
- http://www.cplusplus.com/reference/ostream/ostream/
- http://www.cplusplus.com/doc/tutorial/functions/

# 第6章

## 输入

当程序员希望用户输入数据（例如某件商品的价格）时，他或 she……他或她会在程序中使用 **cin** 对象（读作“see-in”），并结合 `>>`，即**提取运算符**。我们来看下面的代码：

```cpp
#include <iostream>
using namespace std;
int main()
{
    int x = 0;
    cout << "Please enter a value for x: " << endl;
    cin >> x;
    return 0;
}
```

当你编译并运行这段代码时，输出会像这样：

Please enter a value for x:

作为用户，你可能想要检查所输入的值。为此，只需



像这样添加一条额外的 cout 语句：

```cpp
#include <iostream>
using namespace std;
int main()
{
    int x = 0;
    cout << "Please enter a value for x: " << endl;
    cin >> x;
    cout << "The value of x is: " << x;
    return 0;
}
```

这段代码的输出是：

请输入 x 的值：

假设用户为 x 输入的值是 1，接下来的输出是：

x 的值是：1

如你所见，显示出来的值就是用户输入的那个值。在排查程序中各个变量的值时，这可能是一个非常实用的技巧。调试时不要害怕在程序中插入额外的 cout 语句来检查变量的值。这能对调试过程有所帮助，并加快发现错误的速度。

如果你想让用户输入不止一个值，只需为每个单独的变量重复这段代码：

```cpp
#include <iostream>
using namespace std;
int main()
{
    int x = 0;
    int y = 0;

    cout << "Please enter a value for x: " << endl;
    cin >> x;
    cout << "Please enter a value for y: " << endl;
    cin >> y;
    cout << "The value of x is: " << x << endl;
    cout << "The value of y is: " << y << endl;
    return 0;
}
```

我们不可能总是相信用户会向变量中输入正确的数据。例如，如果提示用户把一个年龄输入到 int 类型的变量中，但用户输入了字符 z，程序就无法正常运行，因为用户输入了错误的数据类型。我们可以通过在条件语句中使用 `cin.fail()` 函数来像这样检查不正确的输入。请看下面的代码：

```c
#include <iostream>
using namespace std;
int main()
{
    int x = 0;
    int y = 0;
    
    cout << "Please enter a value for x: " << endl;
    cin >> x;
    if (cin.fail())
    {
        cout << "That is not a valid data type!";
    }
}
```

这个关于 `cin` 语句的介绍只是一个开始。在我们介绍 `strings`（字符串）、数组和重载运算符之后，它们会稍微复杂一些。

### 6.1 复习题

-   下列编号的代码行中，哪些是合法的 `cin` 语句？

```c
#include <iostream>
using namespace std;
int main()
{
    int x = 0;
    int y = 0;
    cout << "Please enter a value for x: ";
    cin << x; // #1
    cin >> x; // #2
    cin >> x // #3
    cin x; // #4
    cin << x; // #5
    x >> cin; // #6
    return 0;
}
```

-   你必须总是把 `cin` 与 `cout` 一起使用吗？为什么？

-   什么是重定向运算符，它如何用于处理用户输入？

-   你能用 `cin` 把一个值存入一个已经有值的变量吗？

-   5. 编写代码，允许用户输入一个整数值并将其存储到一个变量中。你的代码应当提示用户、接收他们的输入，然后把输入的值回显给他们。

-   6. 为你在上一道练习题中编写的代码添加一些功能。添加两个新变量，一个 char 类型，一个 float 或 double 类型。为每个值恰当地提示用户。程序应当在各占一行的位置上打印出这些变量的值，并带有清晰的标签。

### 6.2 复习题答案

-   1. 只有 #2（cin >> x;）是正确的。

-   2. 你不需要把 cin 语句专门与 cout 语句一起使用，不过向用户提供充分的反馈是良好的做法。

-   3. 重定向运算符是 >>，它与 cin 配合使用：cin 在左边，右边是一个接收用户输入值的变量。

-   4. 可以，原来的值会被覆盖。

### 6.3 延伸阅读

-   http://www.cplusplus.com/reference/iostream

-   http://www.cplusplus.com/doc/tutorial/basic_io

# 第 7 章

## 算术运算

C++ 提供的最重要的能力之一就是做数学运算。计算机所看到的一切都是数字。对计算机来说，它做数学运算和处理数字的能力，就像呼吸对我们一样不可或缺。（向可能正在阅读本书的一切非生物致歉。）

C++ 中的运算符（+、-、*、/）与你二年级数学课上学到的略有不同。加法仍然是加号（+），减法仍然是减号（-）。另一方面，乘法变成了星号（*），除法变成了正斜杠（/）。把正斜杠看作*分之*，就像“5 over 9”（即 5 除以 9）等同于分数 5/9 或 \(\frac{5}{9}\)。

要在 C++ 中做数学运算，你要么需要一个变量来存储答案，要么把答案输出给用户。

下面的代码直接把答案输出给用户：

```
cout << 9 + 2; // Prints 11
```

这段代码展示了如何使用变量来存储答案：

```
int sum = 9 + 2; // sum now holds 11
```

注意，当你使用变量来存储答案时，变量必须写在等式的开头（等号之前），并且必须是等式左边的唯一内容。还有一些其他需要注意的地方。当你使用更复杂的等式时，可以使用括号来帮忙。C++ 使用一种我们熟悉的运算顺序（括号、指数、乘、除、加、减，即 PEMDAS），但不包含指数运算（这个主题在第 17 章讲解）。然而，与通常的算术不同，括号并不表示乘法。例如，(4)(3) 我们可能期望它表示“4 乘以 3”，但它与 4 * 3 的含义并不相同，后者才是正确的语法。表达式 (4)(3) 会导致语法错误，无法编译。编译器会返回类似这样的错误信息：

'error：'4' 不能用作函数。'

在 C++ 中，有若干方法可以缩短和简化你正在编写的代码。第一种是递增运算符（++），它就出现在这门语言的名称 C++ 中。这个运算符会把它所作用的变量的值增加 1。反之，递减（--）运算符会把值减少 1。

请记住，对于递增和递减运算符来说，顺序是很重要的。它们既可以用作前缀，也可以用作后缀，但你把运算符放在哪里会导致略有不同的行为。先说相同之处：C++ 和 ++C 都会把 C 的值增加 1。区别在于当另一个变量被设为这个递增后的值时，例如 B = C++。B 会在 C 递增之前被设为 C 的值。B = ++C 会使 B 被设为 C+1，类似于 B = 1 + C。

```cpp
int A;
A = 4;
A++;
//A contains 5
```

```cpp
int A;
A = 9;
A--;
//A contains 8
```

```cpp
int A, B;
B = 7;
A = B++;
//A contains 7, B contains 8
```

```cpp
int A, B;
B = 7;
A = ++B;
//A contains 8, B contains 8
```

```cpp
int A, B;
B = 3;
A = B--;
//A contains 3, B contains 2
```

| 表达式 | 等价于 |
| --- | --- |
| A *= 3; | A = A * 3; |
| B -= 5; | B = B - 5; |
| C /= 10; | C = C / 10; |

表 7.1：复合赋值更新的示例

```cpp
int A, B;
B = 3;
A = --B;
// A contains 2, B contains 2
```

复合赋值运算符可以减少你要键入的内容，并让你的代码更易读。这些运算符是 +=、-=、*= 和 /=。这些运算符的特别之处在于，它们会在运算中使用你想要改变的那个值。例如，X += 2 等价于 X = X + 2。

请记住所用的顺序，因为这在减法和除法中会变得很重要。被改变的变量等价于长写法表达式中最左边的两个变量。假设我们有 X 和 Y，想让 X 等于 Y 的值除以 X 的值。用这种方法是无法做到的，因为 X /= Y 等价于 X = X / Y，而 Y /= X 等价于 Y = Y / X。

下面是一些使用了本章所介绍概念的示例代码：

```cpp
#include <iostream>

using namespace std;

int main()
{
    int a = 5, b = 10, c = 15, d = 20;

    cout << "a + b = " << a + b << endl;
    cout << "d - c = " << d - c << endl;
    cout << "a * b = " << a * b << endl;
    cout << "d / a = " << d / a << endl;
}
```


这段代码的输出是：

a + b = 15
d - c = 5
a * b = 50
d / a = 4

### 7.1 复习题

- 1. 编写一条语句，声明两个整型变量 a 和 b，并分别将它们初始化为 6 和 3。

- 2. 在不更改最后一行的情况下，修改以下代码，使其输出为 12。

```cpp
int a = 4, b= 2;
a = a + 2 * b;
cout << a;
```

- 3. 以下代码的输出是什么？

```cpp
int a = 2, b = 5, c = 6;
a++;
b = b * a;
c = (c - a) + 3;
cout << a << endl;
cout << b << endl;
cout << c << endl;
```

- 4. 以下代码的输出是什么？

```cpp
int a, b, c;
a = 2;
b = 8;
c = 1;
c = b - b;
c = a + a;
c = b * 8;
b = b + b;
c = a + c;
b = a + b;
a = a * c;
b = a - c;
c = b + a;
cout << a << endl;
cout << b << endl;
cout << c << endl;
```

- 5. 以下代码的输出是什么？

```cpp
int a = 4, b = 2, c, d;
a = b + 3;
b++;
c = (b + 4) * 2;
c = c + 2;
d = a + b - 3;
a++;
a = -a + 2 - b;
b = b * 2;
cout << "a=" << a << endl;
cout << "b=" << b << endl;
cout << "c=" << c << endl;
cout << "d=" << d << endl;
```

- 6. 以下代码的输出是什么？

```cpp
int m = 3, n = 2, x, y;
x = m = 5;
m-= (m + 4) / 3;
y = n = 2 ;
m = m % n / 2;
m+=;
x = x * 2 - 3;
y = y + 2 ;
n = n++;
cout << "m=" << m << endl;
cout << "n=" << n << endl;
cout << "x=" << x << endl;
cout << "y=" << y << endl;
```

### 7.2 复习题答案

- 1. int a = 6, b = 3;

```cpp
int a = 4, b = 2;
a = (a + 2) * b;
cout << a;
```

- 2. int a = 4, b = 2;
  a = (a + 2) * b;
  cout << a;

```cpp
int a = 4, b = 2;
a = (a + 2) * b;
cout << a;
```

- 3
  3
  15
  5

- 4. 132
  66
  198

- 5. a=5
  b=6
  c=16
  d=5

- 6. m=5
  n=16
  x=13
  y=4

### 7.3 延伸阅读

- http://www.cplusplus.com/doc/tutorial/operators/
- http://www.sparknotes.com/cs/c-plus-plus-fundamentals/basiccommands/section1.html

# 第8章

## 注释

作为一名 C++ 程序员，注释会让你的生活更轻松。它们旨在作为笔记，不仅为你自己，也为任何可能尝试阅读你代码的人。为此，注释是对代码的简要说明。注释有两种：*单行注释* 和 *多行注释*。

单行注释通常出现在一行代码之后。对于单行注释，只需在行末输入双斜杠 //，然后在其后写上你喜欢的任何备注，最好说明该行代码的作用。或者，注释也可以从单独的一行开始。以下是一些示例：

```cpp
int count; // This variable was declared
           // to count something
count = count + 1; //Increments count by 1

//Variable declared , and initialized to pi
float length = 3.14159;
```

多行注释有时称为 *块注释*，用于当你有很多内容要说明时。它们以斜杠星号（/*）开始，以星号斜杠（*/）结束。以下是一个示例：

```cpp
/*
 *This is a
 *multi-line
 *comment
 */

/* This is also a comment */
```

块注释不需要在每一行的开头都加星号（如前一个示例所示），但许多程序员仍然会这样做，因为这更容易看出并理解“这仍然是注释，不要在这里写代码”。某些开发环境会自动为某些代码片段着色，因此注释可能是灰色的，例如，在这种情况下，每行开头的 * 可能是不必要的。然而，其他人可能使用不使用颜色的不同开发环境，因此星号仍然可以提高可读性。

在添加注释时，要记住，关键是要清晰简洁。尽可能准确地解释正在发生的事情，但尽量保持简短。在学习 C++ 时，使用注释来解释你正在做什么以及为什么这样做。你必须假设阅读你代码的人需要为每一行非显而易见的代码提供解释。

```cpp
//Commenting at the beginning of the file
//Allows you to give a summary of your program
#include <iostream>
using namespace std;

int main()
{
    // This cout statement outputs to the screen
    cout << "Hello world" << endl;
    cout << "What's the date?" << endl;

    // Comments should be used to explain things that may
    // not be obvious to someone other than you
    cin >> date; // Takes the date from the user

    /*
     * You can also use comments to remind yourself of
     * changes you want to make, e.g.
     * "debug code past this point"
     */
    return 0;
}
```

### 8.1 复习题

- 1. 为这段代码的每一行添加注释：

```cpp
#include <iostream>

using namespace std;

int main()
{
    int time;
    cout << "Enter time \n";
    cin >> time;
    int answer = (32 * time * time) / 2;
    cout << "The distance is ";
    cout << answer;
    cout << " seconds\n";
    return 0;
}
```

- 2. 通过删除或修改注释来修复这段代码，使其能够按预期运行和编译。

```cpp
/* #include <iostream> includes the iostream */

using namespace std;

int main()
{
    int time;                    // A place to store the time
    cout << "Enter time \n";     // Ask to enter the time
    cin >> time;                 // Takes user input
    int answer = (32 * time * time) / 2; // Calculates it
    cout << "The distance is ";  // Outputs
    cout << answer;              // the distance
    cout << " seconds\n";        // in seconds
    return 0;
}
```

- 3. 解释注释的用途。它如何帮助你？为什么其他人需要能够理解你的代码？

- 4. 编写并正确注释你自己的简单程序。

- 5. 回到你在上一个问题中编写的程序。添加更多注释来解释正在发生的事情，并将带有注释的代码分享给同学或朋友。问他们是否仅通过注释就能理解正在发生的事情。

- 6. 为以下代码添加注释。

注意：冰球中的扑救成功率显示到小数点后三位，并且不乘以 100：用 .900 而不是 90%。

```cpp
#include <iostream>
#include <cstdlib>
using namespace std;
int main()
{
    double shots, goals, saves, save_perc;
    char cont;

    do {
        cout.unsetf(ios::fixed);
        cout.unsetf(ios::showpoint);

        cout << "Enter the number of shots on goal:\t";
        cin >> shots;
        cout << "Enter the number of goals scored:\t";
        cin >> goals;
        cout << endl;

        saves = shots - goals;
        save_perc = (saves / shots);

        cout << "If there were " << shots << " shots and "
             << goals << " goals\n";
        cout << "then the goalie's save percentage was ";

        cout.setf(ios::fixed);
        cout.setf(ios::showpoint);
        cout.precision(3);

        cout << save_perc << endl << endl;

        cout << "Run again? Y/N\t";
        cin >> cont;
        cont = toupper(cont);
    } while (cont == 'Y');
    return 0;
}
```

### 8.2 复习题

- 1. 答案将各不相同

- 2.

```cpp
#include <iostream> // includes the iostream

using namespace std;

int main()
{
    int time;                 // A place to store the time
    cout << "Enter time \n";  // Ask to enter the time
    cin >> time;              // Takes user input
    int answer = (32 * time * time) / 2; // Calculates it
    cout << "The distance is ";          // Outputs
    cout << answer;                      // the distance
    cout << " seconds\n";                // in seconds
    return 0;
}
```

- 3. 注释可以帮助你检查自己是否清楚自己在做什么，并确保你完成了所有需要完成的事情。它们还可以帮助其他人理解你的代码，如果你的逻辑与他们的不同，这一点尤其有用。

- 4. 答案将各不相同。

- 5. 不断尝试，直到其他人仅通过注释就能理解代码。

- 6. 答案将各不相同。




# 第 9 章

## 数据类型与转换

假设你需要把两种产品运过农场：苹果和水。你选择的容器取决于产品是什么，以及你需要搬运多少产品。你可能会选择一个小手篮来装几个苹果，而选择一个大蒲式耳篮来装大量苹果。同样，你可以根据预期要搬运的水量，选择一加仑桶或五加仑桶。

类似地，我们选择数据类型来描述我们希望在变量中存储的数据类型，以及我们期望存储“多少”这样的数据。

每个变量都有一个**数据类型**，它描述可以存储在变量中的可能值的范围。C++ 语言定义了一些基本类型，其中一些在第 4 章中讨论过。这些类型、它们的大小（可能取决于操作系统）以及可能的取值范围可以在表 9.1 中找到。此外，C++11 标准提供了表 9.2 中所述的 `long long` `int` 数据类型。

几种整数类型有无符号版本，它们只能包含大于或等于零的值。**浮点类型**没有无符号版本，因为符号是定义这些变量在内存中如何表示的标准的一部分。

|  |  |  |
|---|---|---|
| bool | 1 字节 | true 或 false |
| char | 1 字节 | −128 到 127 |
| short int (short) | 2 字节 | −32,768 到 32,767 |
| int | 4 字节 | −2,147,483,648 到 2,147,483,647 |
| long int (long) | 4 字节 | −2,147,483,648 到 2,147,483,647 |
| float | 4 字节 | 参见下文“浮点类型” |
| double | 8 字节 | 参见下文“浮点类型” |
| long double | 8 字节¹ | 参见下文“浮点类型” |

表 9.1：常见数据类型及其取值范围

| 类型 | 大小 | 取值范围 |
|---|---|---|
| long long int (long long) | 8 字节 | −9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 |

表 9.2：C++11 的 long long int 数据类型

### 9.1 浮点类型

浮点类型用于表示不是整数的数字。例如：

```
float f = 3.35;
```

类型为 `float` 和类型为 `double` 的变量以类似科学计数法的组成部分存储这些数字，因此上述值可以表示为 335 × 10^−2。第一部分 335（有时称为*系数*或*尾数*）与第二部分 −2（称为*指数*）分开存储。

这些类型可以表示不同范围的尾数和指数，如表 9.4 所示。

¹ `long double` 可能以 80 位扩展精度类型存储，但这取决于编译器。此类型的变量至少与 `double` 一样大。

| 类型 | 大小 | 取值范围 |
| :--- | :--- | :--- |
| unsigned char | 1 字节 | 0 到 255 |
| unsigned short | 2 字节 | 0 到 65,535 |
| unsigned int | 4 字节 | 0 到 4,294,967,295 |
| unsigned long | 4 字节 | 0 到 4,294,967,295 |
| unsigned long long² | 8 字节 | 0 到 18,446,744,073,709,551,615 |

表 9.3：无符号类型

| 类型 | 指数范围 | 尾数范围 |
| :--- | :--- | :--- |
| float | 0 到 255 | 2²⁵，8,388,608 个可能值 |
| double | 0 到 2,048 | 2⁵²，4,503,599,627,370,496 个可能值 |
| long double | 0 到 2,048 | 2⁵²，4,503,599,627,370,496 个可能值 |

表 9.4：浮点类型

实际上，我们可以将科学计数法与浮点变量结合使用。前面为 f 赋值的代码也可以写成：

```
float f = 335e-2; // Sets f to 3.35
```

float 和 double 都包含一些特殊值，用于表示非数值结果，例如无穷大、负无穷大和 NaN（非数字）。

```
float g = 10.0 / 0.0; // g is set to infinity
float h = g * -1.0; // h is set to negative infinity
float i = g / h;
// Since infinity divided by negative infinity is
// undefined, the result of the division is not a
// number, and i is set to NaN
```

² 此数据类型可在 C++11 标准中找到。

### 9.2 C++11 引入的其他类型

C++11 提供了 `cstdint` 库，该库定义了一些可能很方便的额外类型。这些类型列于表 9.5 中。

| 类型 | 用途 | 无符号版本 |
| --- | --- | --- |
| `intmax_t` | 平台支持的最大大小的整数 | `uintmax_t` |
| `int8_t` | 恰好 8 位的整数 | `uint8_t` |
| `int16_t` | 恰好 16 位的整数 | `uint16_t` |
| `int32_t` | 恰好 32 位的整数 | `uint32_t` |
| `int64_t` | 恰好 64 位的整数 | `uint64_t` |

表 9.5：C++11 的 `cstdint` 库中的数据类型

提供这些类型的部分原因是，像 `int` 和 `short` 这样的基本类型不保证具有任何特定的大小，这可能会在不同的平台上编译相同代码时引起问题。

### 9.3 类型之间的转换

有时需要将一种类型的变量转换为另一种类型，可能是为了将该变量传递给不支持该变量原始类型的函数。下面是一个 `int` 类型的变量被（自动）转换为 `double` 的示例：

```cpp
int x = 2;
double y;
y = x;  // Type conversion: the integer 2 is converted
        // to the double 2.0
cout << "y = " << y << endl;  // This prints y = 2
```

这个示例演示了**扩展转换**，因为 `x` 的任何可能值都可以在 `y` 中表示。另一方面，我们可以进行反向转换：

```cpp
int x;
double y = 2.0;
x = y;  // Type conversion: the double 2.0 is converted
        // to the int 2
cout << "x = " << x << endl;  // This prints x = 2
```

此代码可以编译并运行，但编译器会产生以下警告：

警告：从 'double' 转换为 'int'

编译器发出此警告有充分的理由：并非 double 可以表示的所有可能值都能在 int 中表示。我们将其称为窄化转换。如果稍微更改代码，我们可以看到问题可能出现在哪里：

```cpp
int x;
double y = 2.9;
x = y; // Type conversion: the double 2.9 is converted
       // to the int 2
cout << "x = " << x << endl; // This prints x = 2
```

因为整数无法表示小数点后的数字，所以它们会被直接丢弃。这可能看起来违反直觉，因为我们可能期望值从 2.9 向上舍入为 3。幸运的是，C++11 在 ` <cmath> ` 库中提供了一个 round() 函数，该函数返回最接近所传递参数的整数：

```cpp
int x;
double y = 2.9;
x = round(y);
// round(y) returns the double 3.0 (the closest integer
// to the passed parameter) This double is then
// converted to the int 3
cout << "x = " << x << endl; // This prints x = 3
```

### 9.4 强制转换与显式转换

上一节中的示例依赖于编译器执行从 int 到 double 以及从 double 到 int 的转换。这种隐式的自动转换通常称为**强制转换**，可以在以下示例中找到：

```cpp
int z = 3.3 + 4.8; // z is set to the integer 8
                   // (coerced from the double 8.1)
```

编译器仍然会警告我们，它正在将 double 转换为 int。在这种情况下，我们知道我们想要一个整数值，因此我们可以使用*显式强制转换*告诉编译器将 double 显式转换为 int，如下所示：

```cpp
int z = (int)3.3 + (int)4.8; // z is set to 7
```

我们将“目标”类型括在括号中（在本例中为 int），并将其放在要转换的值或表达式之前。这样做可以消除编译器在将 double 强制转换为 int 时产生的警告。不过，上述代码仍然不完全是我们想要的，因为各个 double 分别被转换为 3 和 4。（请记住，从 double 转换为 int 会丢弃小数点后的部分，而不是舍入！）更好的做法是转换加法的结果，而不是各个值，如下所示：

```cpp
int z = (int)(3.3 + 4.8); // z is set to 8
```

### 9.5 C++11 中的自动类型

C++11 引入了 auto 数据类型，它将变量类型的确定留给编译器。在编译时，所赋值的数据类型决定替代 auto 类型的数据类型。下面第二行中的一些语法可能不熟悉——有关那里发生的情况的说明，请参阅第 19 章。

```cpp
auto myVar = 3;          // myVar is an int
auto myVar2 = &myVar;    // myVar2 is an int *
auto myVar3 = 'L';       // myVar3 is a char
```

decltype 运算符是另一个新特性，它从对象中提取类型，并且使用方式与 auto 类似：

```cpp
auto myVar = 3;              // myVar is an int
decltype(myVar) myVar4;      // myVar4 is an int
decltype(myVar < 1) myVar5;  // myVar5 is a bool
```

在这些示例中，很容易确定分配给变量的类型，但 auto 的强大之处在于与复杂类型结合使用，例如容器对象的迭代器，第 23 章将对此进行更多讨论。下面是一个示例：

```cpp
std::vector<int> v;  // Create a vector of integers
v.push_back(2);      // Add an element containing 2 to the vector
v.push_back(8);      // Add an element containing 8 to the vector
auto myIterator = v.begin();
// The above is equivalent to:
// std::vector<int>::iterator myIterator = v.begin();
```




### 9.6 复习题

- 1. 存储数字的各种数据类型之间有什么区别？为什么你会使用其中一种而不是另一种？
- 2. 如果你把一个 `int` 除以一个 `int` 的结果赋给一个 `float`（例如 `float num = 13/7;`），结果值可能会发生什么？
- 3. 声明一个名为 `sampleSize` 的变量，并将其设为 `14.58093`。
- 4. 编写代码，使 `sampleSize` 增加 `12.495`。

### 9.7 复习答案

- 1. `ints` 只存储整数。`floats` 和 `doubles` 可以存储带小数点的数字。`ints` 适用于任何不能有小数部分的场景，对于非常大的数字，你也可能会使用 `double`。
- 2. 小数部分被舍去。（在示例中 `num` 是 `1`）
- 3. `double sampleSize = 14.58093;`
- 4. `sampleSize += 12.495;`

### 9.8 延伸阅读

- http://www.cplusplus.com/reference/cstdint/
- http://en.wikipedia.org/wiki/Floating_point
- http://en.wikipedia.org/wiki/IEEE_floating_point
- http://learncpp.com/cpp-tutorial/25-floating-point-numbers/

## 第 10 章

### 条件语句

条件语句用于将程序引导到不同的代码部分。用通俗的话说，我们可能会有一个陈述“如果 X 大于 Y，就做这个……”条件语句根据比较结果引导程序表现出不同的行为。C++ 中使用的几个常见比较运算符如下：

| 符号 | 含义 |
|---|---|
| `==` | 等于 |
| `!=` | 不等于 |
| `>=` | 大于或等于 |
| `<=` | 小于或等于 |
| `>` | 大于 |
| `<` | 小于 |
| `&&`, `and` | 逻辑与：左侧的条件与右侧的条件都必须为真 |
| `\|\|`, `or` | 逻辑或：左侧的条件或右侧的条件必须为真 |

表 10.1：常用比较运算符

#### 10.1 if、else 和 else if

最常用的条件语句是 if 语句。if 语句如下所示：

```cpp
if(variable == variable2)
{
    // Code here executes only when
    // the value of variable is the same as variable2
}
```

关键字 `if` 用于开始该语句。圆括号用于包含条件表达式。如果括号内的表达式为真，则执行后面的表达式。

##### 10.1.1 关于表达式的一点题外话

注意，花括号只是将表达式包围起来，使其成为一个单一表达式。包围表达式的动作会创建一个代码块。然而，代码块中只有一个表达式，与不在代码块中是一样的。

```cpp
if (variable == variable2)
{
    cout << "Yes!";
}
```

与以下代码相同

```cpp
if (variable == variable2)
    cout << "Yes!";
```

不建议仅仅为了简洁而省略花括号，因为这样以后可能会出错。例如，假设你有一些烤面包的代码，如下所示。

```cpp
if (breadType == 10)
    ovenFanOn = true;
```

后来你被告知 10 号面包需要在 350 °F 下烘烤。于是你做了如下修改：

```cpp
if (breadType == 10)
    ovenFanOn = true;
    ovenTemp = 350;
```

![](img/2ce6f85dcc7178c5bc64eefc344b248b_64_0.png)

图 10.1：if 和 else 语句的执行流程

但这实际上与以下代码相同：

```cpp
if (breadType == 10)
    ovenFanOn = true;

ovenTemp = 350;
```

现在面包师很沮丧，因为除了 10 号面包外，每一个面包都烤错了！你真正想表达的是：

```cpp
if (breadType == 10)
{
    ovenFanOn = true;
    ovenTemp = 350;
}
```

这里还有另一个你很可能会踩到的陷阱：

```cpp
if (breadType == 9);
    ovenFanOn = true;
```

它仍然是有效语法，但 if 语句后面的表达式是一个空表达式。空表达式什么也不做，因此现在每种面包都会打开风扇，这并不是面包师想要的。

#### 10.1.2 使用 else

else 语句可以放在 if 语句之后，只要 if 后面括号内的表达式不为真，就执行 else 块内的代码。例如：

```cpp
if(var1 == var2)
{
    // Code here executes only when
    // the value of variable is the same as variable2
    a = 1;
}
else
{
    // Code here executes if they are not the same
    a = 2;
}
```

当 if 语句不为真时，你希望在其他任何情况下执行某些代码，这时就使用 else 语句。图 10.1 也展示了它是如何工作的示例。

else if 也可以放在 if 语句之后。else if 是一个额外的 if 语句，只在前一个 if 语句为假时检查。虽然 else if 是一个兜底分支，但 else if 将一个 if 链接起来以测试其他条件。可以使用多个 else if 语句，它们会按顺序依次检查；如有必要，可以在末尾包含一个 else 语句作为最终的兜底分支。请查看图 10.2 的流程图示例。

下面是这三个语句放在一起的样子：

```cpp
if(a == b)
{
    cout << "They are the same!" << endl;
}
else if(a > b)
{
    cout << "a is bigger!" << endl;
}
else
{
    cout << "a is smaller!" << endl;
}
```

注意，每个条件表达式都放在圆括号中。在 C++ 中，每个 `if` 后面必须跟 `( ... )`（括号内是布尔表达式）。条件表达式也出现在循环（在第 12 章中讨论）和 switch 语句中。

![](img/2ce6f85dcc7178c5bc64eefc344b248b_66_0.png)

图 10.2：if-else 链式结构如何工作

#### 10.2 switch 语句

switch 语句（有时也称为 switch-case 语句）会构成一组类似菜单的代码块。它能完成许多 if 语句所做的工作，但使用正确时可以简化工作。下面是一个例子：

```cpp
switch(variable)
{
    case 1:
        //code to execute when variable is equal to 1
        break;
    case 2:
        //code to execute when variable is equal to 2
        break;
    default:
        //code to execute when variable is neither 1 nor 2
        break;
}
// Resume here after a break
```

如果 variable 等于 1，则执行 `case 1:` 后面的代码。如果它等于 2，则执行 `case 2:` 后面的代码；如果它两者都不等于，则执行 `default:` 后面的代码。各个 case 由 `break` 语句分隔，`break` 会强制代码离开 switch 语句的代码块。这段代码：

```cpp
switch(variable)
{
    case 1:
        cout << "You picked case 1. Lame.";
        break;

    case 2:
        cout << "Case two is way better.";
        break;

    default:
        cout << "WRONG!";
        break;
}
```

等价于这段代码：

```cpp
if (variable == 1)
{
    cout << "You picked case 1. Lame.";
}
else if (variable == 2)
{
    cout << "Case two is way better.";
}
else
{
    cout << "WRONG!";
}
```

当只有少数几个 case 时，`if`、`else if` 和 `else` 语句通常更简单。然而，当 case 数量较多时，switch 语句会变得更简单。

在 switch 语句中，只要每个 case 后面都跟着 `break`，就只执行一个 case 的代码。否则，程序会继续执行，直到遇到 `break` 语句或 switch 块结束。对于 `if` 和 `else if`，只可能执行一个分支，并且只有当 `if` 中的条件为假时，才会计算 `else if` 中的条件。

下面是一些同时使用 switch 和 if 语句的代码。编译并运行以下代码，会得到表 10.2 中的输出。

| 用户输入 | 输出 |
|---|---|
| //程序开始 | <1> 加法<br><2> 减法<br><3> 比较<br>请输入你想要的选项编号：<br> |
| 1 | 这次加法的结果是 9.3 |
| 2 | 这次减法的结果是 0.9 |
| 3 | A 大于 B |
| //除 1、2 或 3 以外的任何内容 | 不是选项 |

表 10.2：示例程序的输出

```cpp
#include <iostream>
using namespace std;

int main() {
    int choice;
    double a = 5.1, b = 4.2;

    cout << "<1> Addition\n<2> Subtraction\n<3> Compare\n";
    cout << "Type the number of your desired option:\t";
    cin >> choice;

    switch(choice) {
        case 1:
            cout << "The result of this addition is "
                 << a + b << endl << endl;
            break;
        case 2:
            cout << "The result of this subtraction is "
                 << a - b << endl << endl;
            break;
        case 3:
            if (a > b)
                cout << "A is greater than B";
            else if (a < b)
                cout << "A is less than B";
            else //a == b
                cout << "A equals B";
            break;
        default:
            cout << "Not an option";
            break;
    }
    return 0;
}
```




#### 10.3 复习题

- 1. 以下代码的输出是什么？

```cpp
int a = 5;
int b = 10;

if(a > b)
    cout << "a is greater than b.";
else
    cout << "b is greater than a.";
```

- 2. 为什么 switch 语句是有用的？

- 3. 在 if 语句中什么时候需要使用大括号 ({})？

- 4. 编写一个程序，检查哪个数字比另一个数字大，并打印出相应的消息。该程序应使用 2 个变量、一个 if 语句和一个 else 语句。奖励题：重写它以检查这两个数字是否相等。

#### 10.4 复习答案

- 1. b 大于 a。

- 2. switch 语句对于为用户制作菜单很有用。（其他答案也是可能的）

- 3. 对于跟在 if 后面超过 2 行的任何代码，都需要使用大括号。

- 4.

```cpp
#include <iostream>
using namespace std;
int main()
{
    int input1, input2;
    cout << "enter a number: ";
    cin >> input1;
    cout << "enter a number to compare to the first: ";
    cin >> input2;
    if(input1 > input2)
        cout << input1 << " is greater than " << input2;
    else
        cout << input2 << " is greater than " << input1;
}
```

# 第 11 章 字符串

让我们来讨论一下 **字符串**。字符串是一种通常用于保存可打印字符集合的数据类型，例如单词、句子或更长的序列。为了在程序中使用字符串，你首先必须包含字符串库：

```cpp
#include <string>
using namespace std;
```

还要注意，为了便利性，字符串可以被视为单个字符的数组。

当我们声明类型为 string 的变量时，我们声明它们的方式与声明 int、float 或 double 的方式相同。我们可以通过这样做来创建一个名为 `myString` 的 string 类型变量：

```cpp
#include <string>
using namespace std;

string myString;
```

如果你选择不使用代码中的 `using namespace std;`，那么变量 `myString` 必须按如下方式声明：

```cpp
#include <string>

std::string myString;
```

然后我们可以将任何由字符组成的东西存储在该字符串中。当字面值被分配给字符串时，它应该用双引号括起来，例如 `"Hello":`

```cpp
#include <string>
string myString = "Hello";
```

如果我们存储的是用户输入的 `string` 值，用户不需要使用引号。我们可以通过以下操作在 `string` 中存储 `"Hello"`：

```cpp
string myString;
cin >> myString; // User types: Hello
                // myString is now "Hello"
```

也可以使用算术运算符 `+` 对字符串进行拼接（组合）操作。如果我们组合了一个包含 `"Hello"` 的 `string` 和另一个包含 `"World"` 的 `string`，那么连接后的字符串将读取为 `"HelloWorld"`。

```cpp
string v1 = "Hello",
       v2 = "World";
cout << v1 + v2 << endl;
// Output:
// HelloWorld
```

为了在两个单词之间有一个空格，其中一个字符串需要包含一个空格，如下所示：

```cpp
string v1 = "Hello ", v2 = "World";
//                      ^
cout << v1 + v2 << endl;
// Output:
// Hello World
```

或者可以表示为：

```cpp
string v1 = "Hello", v2 = "World";
//                  ^
cout << v1 + v2 << endl;
// Output:
// Hello World
```

或者，可以像这样添加空格：

```cpp
    string v1 = "Hello", v2 = "World";
    cout << v1 + " " + v2 << endl;
    //
    // Outputs:
    // Hello World
```

前两个将两个字符串拼接成一个包含 "Hello World" 的字符串，第三个将三个字符串拼接以产生相同的结果。

从 std::cin 读取字符串时，默认行为是收集所有字符，直到它在输入中找到第一个空白字符（制表符、空格或换行符）。例如，如果用户在以下代码中输入 "Hello World"，std::cin 会在第一个空白处停止读取，因此字符串将只包含 "Hello"。如果我们想读取整行文本，我们需要使用 getline() 函数，该函数会读取直到第一个换行符。使用 getline() 函数的方式如下：

```cpp
    string myString;
    getline(cin, myString);
```

这个函数调用将获取整行输入，包括所有空白字符，并将其存储在变量 myString 中。

我们还可以使用任何字符串对象的成员函数 length() 来找出字符串的长度。例如，如果我们想找出用户输入的字符串长度并将其存储在一个名为 stringLength 的变量中，我们可以这样做：

```cpp
    string myString;
    int stringLength;
    getline(cin, myString);
    stringLength = myString.length();
    cout << "The string you entered was "
         << stringLength
         << " characters long."
         << endl;
```

除了找出字符串的长度之外，我们还可以通过使用 find() 和 rfind() 成员函数在字符串中搜索特定字符。例如，如果我们想在名为 myString 且包含 "Hello World" 的字符串变量中找到一个单个空格，我们可以这样做：

```cpp
    string myString = "Hello World";
    int spot = myString.find(" ");
```

![](img/2ce6f85dcc7178c5bc64eefc344b248b_73_0.png)

图 11.1：将字符串视为数组

这段代码导致变量名为 spot 的变量存储值为 5，因为如果你将字符串视为数组，空格字符存储在索引 5，如图 11.1 所示。

请记住，我们从索引 0 开始，因此即使空格位于第六个位置，它在字符串中的索引也是 5。当一行文本存储在字符串中时，想象它存储在内存中的数组中，该数组的长度与字符串中的字符数相同。例如，字符串 "Hello World" 可以包含在具有 11 个槽位的数组中，因此空格字符将在 myString[5] 中找到。find() 函数还可以从某个任意起点（而不是从开头）在字符串中搜索：

```cpp
string myString = "Hello World";
int spot, spot2;
spot = myString.find(" "); // Found at index 5
// Starting from index 5, found at index 7
spot2 = myString.find("o", spot);
```

传递给函数的第二个参数（在此例中为 spot）是你想要开始搜索的索引。

我们还可以使用 rfind() 函数从字符串末尾或上述起点反向查找字符。如果我们想在空格之前找到单个字符字符串 "o"，我们可能会做类似这样的事情：

```cpp
string myString = "Hello World";
int spot, spot2;
spot = myString.rfind(" "); // found at index 5
// starting from index 5, found at index 4
spot2 = myString.rfind("o", spot);
```

这个对 rfind() 的函数调用使用了参数 "o" 和 spot。这存储了从 spot 存储的索引（包含 5）反向移动后遇到的第一个 "o" 的位置。最后一行等同于：

```cpp
// starting from index 5, found at index 4
spot2 = myString.rfind("o", 5);
```

这两个函数调用都将从字符串中的同一个位置（索引 5）开始反向搜索字符串 "o"。

有时你要搜索的字符串可能找不到，例如下面这个例子：

```cpp
string myString = "Hello World";
int spot = myString.find("Q");  // No Q in this string!
```

在这种情况下，find()（或者说是 rfind()）返回一个名为 string::npos 的特殊值。当我们使用 find() 或 rfind() 并且认为它们可能会失败时，我们应该验证字符串是否已找到，如下所示：

```cpp
string userInput;
int spot;
cin >> userInput;
spot = userInput.find("Z");

if (spot == string::npos)
    cout << "There was no Z in what you typed!" << endl;
else
    cout << "The first Z was in position " << spot << endl;
```

### 11.1 复习题

- 1. 编写代码来声明一个 `string` 并接受用户输入。
- 2. `string` 可以被视为字符数组吗？
- 3. 你什么时候使用 `string`？
- 4. 使用字符串所需的 `#include` 是什么？
- 5. 接受带有空格的输入时，你必须使用什么函数？
- 6. 编写代码接收 5 个单词并将每个单词输出 4 次。
- 7. 编写一个程序，接受至少两个长度相同的单词作为输入。然后该程序应该交换最后一个单词和第一个单词。




### 11.2 复习答案

- 1.

```cpp
string myString;
cout << "Please input a string: ";
getline(cin, myString);
// cin >> myString; is also acceptable
```

- 2. 是的

- 3. 当你需要存储一组可打印字符时，例如单词、句子或更长的序列。

- 4. #include <string>

- 5. getline

- 6.

```cpp
string myString;
cout << "Please input a string: ";
getline(cin, myString);
// cin >> myString; is also acceptable
```

### 11.3 进一步阅读

- http://www.harding.edu/fmccown/cpp_strings.pdf
- http://www.stanford.edu/class/cs106x/handouts/08-C++-Strings.pdf

# 第 12 章

## 循环

### 12.1 引言

好的，既然你已经知道如何进行一些编程，那么现在你需要能够处理那些极其重复繁琐的十几项操作。想象一下，你有一个程序需要允许输入关于你员工的数据。你真的希望为每一个单独的个体都要写出相应的代码吗？不——你希望以尽可能简洁的方式写出代码，而简单的复制粘贴是行不通的。我们需要做的是将相关代码写一次，然后让它根据需要重复执行多次。

为此，我们将使用一种称为**循环**的结构，它的功能正如你所预期的那样。循环允许你根据需要重复执行一段代码。当代码到达段落末尾时，它会返回到段落的开头，循环重新开始。在循环的每次重复（我们称之为**迭代**）之后，它会检查由程序员指定的**结束条件**。

### 12.2 编程的乐趣

我们要讲解的第一个循环是 `while` 循环，它可能是最简单且易于使用的循环。它被称为**前测循环**，因为它的设计是在循环重复执行之前先检查循环的结束条件。

在图 12.1 中，展示了**前测循环**的基本模型。使用菱形来表示必须做出决策的地方。在这种情况下，它是一个布尔表达式。如果表达式为真，控制权将传递给矩形，该矩形代表要执行的操作：代表循环体中的语句。

![](img/2ce6f85dcc7178c5bc64eefc344b248b_77_0.png)

图 12.1：while 循环的逻辑

正如我们之前所学的一切一样，语法很重要。其结构很简单，如下面的伪代码所示：

```
while (BooleanExpression)
{
    statement;
    statement;
    // whatever else needs to be done
}
```

这里要记住的重要一点是，务必确保你有一些语句最终能让循环退出。当布尔表达式为 `false` 时，请记住，循环就结束了。

另外请注意，与 `if` 语句类似，如果在带有 `while` 关键字和布尔表达式的行之后只有一条语句，则大括号不是必需的。建议即使只有一条语句也要使用大括号吗？为了你自己的理智以及阅读你代码的其他人的理智，是的。你有必要吗？不，但一些组织的编码标准可能另有规定，因为它使代码更易于阅读和编辑。所以记住，最好从一开始就养成良好的习惯。

让我们看一个 while 循环的实际例子。

```cpp
int i = 10; // initializes i at 10

cout << "T-minus ";
// while loop that is ended when i is less than 0
while(i>=0)
{
    //outputs the value of i, then moves to a new line
    cout << i << endl;
    //decreases the value of i by 1
    i--;
}

cout << "Lift Off!";
```

上述代码打印一个倒数：

10
9
8
7
6
5
4
3
2
1
起飞！

### 12.3 do-while 循环

还记得 while 循环被称为前测循环吗？嗯，do-while 循环被称为**后测循环**，原因类似。让我们看看图 12.2 中的流程图，并猜猜原因是什么。

后测循环在测试结束条件*之前*执行循环体中的语句。让我们看看这如何影响你实现循环时将使用的语法。

![](img/2ce6f85dcc7178c5bc64eefc344b248b_79_0.png)

图 12.2：do-while 循环的逻辑

```
do
{
    something;
    something;
    // whatever else needs to be done
} while (BooleanExpression)
```

while 循环和 do-while 循环的区别在于它们各自检查结束条件的位置。在这种情况下，带有 while 和结束条件的行位于主要代码段之后。在普通的 while 循环中，程序可能在进入循环体之前就可能满足结束条件，然后直接跳过它。在 do-while 循环中，程序在循环的每次迭代后检查条件，因此在循环结束之前至少会运行一次。

除了 while 循环部分已经提到的内容之外，没有太多其他可补充的了，所以这里有一个例子。

```
char cont; // Short for continue;
// continue is a key word and can't be used

do {
    cout << "Go Cadets!\n";
    cout << "Do you want to continue? Type Y for yes: \t";
    cin >> cont;
} while (cont == 'Y');
```

### 12.4 基于事件的循环与基于计数的循环

循环可以根据使用方式分为两类。如果希望执行特定次数的循环迭代（基于计数的循环），或者希望继续执行直到发生某个事件（如特定的用户输入）（基于事件的循环），则根据这两类定义。让我们看看代码示例来区分这两者。第一个例子展示了基于事件的 while 循环。

```
// Declares sum and temp. Initializes sum to 0.
int sum=0, temp;

cout << "Please give a number to add: ";
// User inputs into a temporary variable to add to sum
cin >> temp;

while (temp != 0)
{ // Sets sum equal to sum+temp at start of loop
    sum += temp;
    cout << "end = " << sum << endl;
    //asks user to input temp variable again
    cout << "Add another number? If yes, input "
    << "a nonzero integer. If no, input 0." << endl;
    cin >> temp;
}
```

这个例子展示了一个基于计数的 while 循环：

```
int counter = 1;

while(counter != 12)
{
    cout << counter << endl;
    counter++;
}
```

### 12.5 工作用循环还是娱乐用循环

考虑一下我们每个覆盖的循环所需的要素。我们需要初始化一个要检查的变量。我们还需要一个结束条件来测试该变量。最后，我们需要一种修改该变量以满足该结束条件的方法。在那之后，就是我们要放入的任何内容了。使用 for 循环时，我们将这三个元素放入循环头部，用分号（;）分隔。for 循环看起来像这样：

```cpp
for (Initialization ; Test ; Update)
{
    something;
    something;
    // whatever else you need
}
```

for 循环由于其特性而适合作为基于计数的循环。你使用这种循环来向上（或向下）计数每次迭代，直到达到指定的值。

让我们跟随下面的代码，看看 for 循环应该如何运行。假设一切正确，你会将第一个值初始化为某个东西，例如设置为 1 的 int 型计数器。TestExpression 将包含你在 while 和 do-while 循环中使用的相同布尔逻辑，所以让我们假设当 counter 小于或等于 5 时，循环将终止。最后，假设 counter++ 是更新表达式。在每次迭代中（除非你也决定从循环体中改变 counter），你将通过这个前测循环四次。

这段代码对应图 12.3 中的逻辑：

```cpp
for(int counter = 1; counter <= 5; counter++)
{
    cout << counter << endl;
}
```

...产生以下输出：

1
2
3
4
5

![](img/2ce6f85dcc7178c5bc64eefc344b248b_82_0.png)

图 12.3：`for` 循环的逻辑

### 12.6 选择循环

你使用哪种循环取决于你的偏好和需求。`for` 循环很好，但作为基于计数的循环更方便。如果你需要使用基于事件的循环，你可能更喜欢使用 `while` 或 `do-while` 循环。`for` 循环是一种将循环的初始化、结束条件和更新语句压缩成一行简短代码的好方法。在选择 `do-while` 和 `while` 循环时，你应该记住，使用 `do-while` 时它总是至少运行一次，而 `while` 循环可能运行零次或更多次。





### 12.7 嵌套循环

与 if 语句非常相似，循环也可以彼此嵌套。只需记住养成良好的格式习惯，以免代码过于混乱。看看下面的示例，然后我们一步步地讲解它。

```cpp
// a single day
for(int hours = 0; hours < 24; hours++)
{
    // a single hour
    for(int minutes = 0; minutes < 60; minutes++)
    {
        // a single minute
        for(int seconds = 0; seconds < 60; seconds++)
        {
            //outputs the current time
            cout << hours << ':' << minutes
            << ':' << seconds << endl;
        }
    }
}
```

那些认为这是一个时钟模拟的读者，你们是对的！我们的时间体系设定为一天有 24 小时，每小时是一个 60 分钟的循环，每分钟是一个 60 秒的循环。这段代码通过让秒数先推进 60 次再推进每一分钟来模拟这一点。60 分钟之后，小时计数器循环递增。每次外层循环开始新的一轮迭代时，内层循环中的变量都会被重置。

### 12.8 无限循环

记住要有某种方式向结束条件推进。如果你无法在循环内部达到那个结束条件，会发生什么？最可能出现的是一个无限循环，也就是一个无法自行停止的循环。根据循环的操作不同，你可能不知道发生了什么，而这个循环有可能造成灾难性的后果。我们来看一个陷入无限循环的 while 循环示例。

```cpp
int counter = 1;
while(counter != 12)
{
    cout << counter << endl;
    counter += 2;
}
```

因为 counter 的初始值为 1，并且每次循环执行时加 2，所以 counter 将始终是奇数，永远不会等于 12。因此，这个循环永远不会结束。

### 12.9 复习题

- 1. 创建一个 while 循环，将某个初始值为 0 的整型变量 x 每次增加 3，直到 x 的值达到 30。确保你先声明并初始化该变量！

- 2. 创建一个 do-while 循环，将用户给出的整数值读入初始化为 0 的整型变量 x，然后把这些值累加到某个名为 totalVal 的变量上，直到 totalVal 至少达到 20。

- 3. 创建一个 for 循环，在退出循环之前把你的名字输出到屏幕上 10 次。

- 4. 找出下面代码中的逻辑错误并改正它：

```cpp
for(int j = 10; j > 0; j--)
{
    cout << j << endl;
    if (j = 1)
    {
        cout << "BOOM!\n";
    }
}
```

- 5. 在上一题中，这个循环是事件控制循环还是计数控制循环？

### 12.10 复习答案

- 1.

```cpp
int x = 0;
while (x < 30)
{
    x += 3;
}
```

- 2.

```cpp
int x = 0;
int totalVal = 0;
do
{
    cout << "Type in a number: ";
    cin >> x;
    totalVal += x;
}
while (totalVal < 20);
```

- 3.

```cpp
for (int i = 0; i < 10; i++)
{
    cout << "Your name here\n";
}
```

- 4.

```cpp
for (int j = 10; j > 0; j--)
{
    cout << j << endl;
    if (j == 1)
    {
        cout << "BOOM!\n";
    }
}
```

- 5. 计数控制

### 12.11 进一步阅读

- http://www.cplusplus.com/doc/tutorial/control/
- http://www.cprogramming.com/tutorial/lesson3.html
- http://www.cprogramming.com/c++11/c++11-ranged-for-loop.html

# 第 13 章：数组

数组是一系列相同类型（`int`、`float`、`double`、`char` 等等）的变量。数组在计算机内存中以严格的线性序列存放。数组除了指定类型的元素之外不存放任何其他东西，所以你不能把一个 `float` 类型的数组赋值后还指望在里面存一个 `string`。这样做会导致“类型不匹配错误”，程序将无法编译。要创建一个数组，程序员会输入类似这样的内容：

```cpp
char Scott[5];
```

`char` 是数组中所有元素的数据类型。`Scott` 是数组的名称（名称你可以随意发挥创意），方括号内的 5 表示数组的大小。所以 `char Scott[5]` 可以容纳 5 个 `char` 类型的数据。

当你试图在脑海中想象数组时，可以把它想成一个被分割成若干块的矩形，块的数量等于数组能存放数据的位置数量。在图 13.1 中，这个矩形有五个空间，每个都是 `char` 类型，等待填入一些值。

为了引用数组中的各个元素，我们从数字 0 开始向上计数。我们用 `[0]` 访问数组中的第一个元素，`[1]` 表示第二个，`[2]` 表示第三个，依此类推。为了读取或写入数组的某些位置，我们写出数组的名称以及想要访问的元素。它应该像这样：

```cpp
Scott[3] = 'Q';
cout << Scott[3];
```

下面的图示描绘了计算机是如何解释这段代码的。

![](img/2ce6f85dcc7178c5bc64eefc344b248b_87_0.png)

图 13.1：名为 Scott 的数组有五个存放 char 数据的空间

![](img/2ce6f85dcc7178c5bc64eefc344b248b_87_1.png)

图 13.2：Scott 的第四个元素现在包含 'Q'

你也可以在声明数组时提前把值存进数组里。要做到这一点，你需要把相应类型的值用花括号括起来，并用逗号分隔各个值。下面是两个例子，一个是每个元素都是 char 类型的数组，另一个是每个元素都是 int 类型的数组。

```cpp
char Scott[5] = { 'S', 'c', 'o', 't', 't' };
int John[5] = {99, 5, 1, 22, 7};
```

注意，在 C 和 C++ 语言中，那些打算当作字符串来处理的字符数组必须包含一个称为空字符¹或空终止符的特殊字符。空终止符标记字符串的结束。在 C++ 中，它由特殊字符 '\0' 表示。因为空终止符会占用数组中的一个元素，所以任何打算用作可打印字符串的字符数组，其声明的大小必须比你期望存放的最长字符串多 1。初始化上面的字符数组实际上应该像下面这样（注意我们把数组的大小增加了一个元素）：

```cpp
char Scott[6] = { 'S', 'c', 'o', 't', 't', '\0' };
```

或者，你也可以像下面这样用字符串字面量来初始化字符数组。我们在第 3 章会更详细地讨论字符串字面量。

```cpp
char Scott[6] = "Scott";
```

当数组在声明的同时进行初始化时，也可以让计算机自己算出数组的合适长度。下面的代码产生的数组与上一个例子完全相同：

```cpp
char Scott[] = "Scott";
```

¹通常缩写为 NUL；注意这与 NULL 指针不是一回事

### 13.1 多维数组

二维数组（有些人可能称之为“矩阵”）本质上和数组是一回事，只是它是“数组的数组”。下面是一个二维的 3×3 数组：

```cpp
int Rich [3][3]; // 2D
```

使用类似的语法也可以声明更多维度的数组。下面是一个三维的 10 × 10 × 10 示例：

```cpp
int Sam [10][10][10]; // 3D
```

下面是一个四维的 10 × 10 × 10 × 10 数组。尽管很难想象，但这是可行的。

```cpp
int Travis [10][10][10][10]; // 4D
```

用户向多维数组输入值的方式与第 19 章中描述的一维数组类似。

```cpp
int neo[3][3] = {{1,2,3}, {4,5,6}, {7,8,9}};
cout << neo[0][0] << endl << endl; // first number, 1
cout << neo[2][2]; // last number, 9
```

三维和四维数组也遵循同样的逻辑，但在填充它们时要注意输入的顺序，这样当你想查看数组中的某些元素时才能正确地访问它们。

### 13.2 复习题

- 1. 声明一个名为 myInt、大小为 10 的整型数组。
- 2. 如果一个数组的大小是 20，那么数组中有多少个索引，它们分别是什么？
- 3. 声明一个名为 myArray、大小为 4 的字符数组，并把数组中的字符初始化为 'Z'、'a'、'c' 和 'h'。
- 4. 编写一个程序，其中声明一个名为 myArray、大小为 10 的整型数组。使用 for 循环提示用户为数组的每个索引存入一个值。数组被赋值之后，用 for 循环把数组的值输出到屏幕上。数组的每个值各占一行输出。

### 13.3 复习答案

- 1. `int myInt[10];`
- 2. 有 20 个：索引 0 到 19。
- 3. `char myArray[4] = {'Z', 'a', 'c', 'h'};`





4.

```cpp
#include <iostream>
using namespace std;
int main()
{
    int myArray[10];
    cout << "Enter 10 integers, press [ENTER] "
         << "after every integer.\n";
    for (int i = 0; i < 10; i++)
    {
        cin >> myArray[i];
    }
    for (int j = 0; j < 10; j++)
    {
        cout << myArray[j] << endl;
    }
    return 0;
}
```

### 13.4 扩展阅读

- http://www.cplusplus.com/doc/tutorial/arrays/
- http://www.cplusplus.com/forum/beginner/43663/
- http://msdn.microsoft.com/en-us/library/7wkxxx2e.aspx
- https://www.youtube.com/watch?v=SFGOAKYXiDo

# 第 14 章

## 代码块、函数与作用域

### 14.1 代码块

既然我们已经介绍了 **if** 语句和循环，让我们来更详细地了解包含在其中的代码。当需要包含多行代码时，我们展示了如何使用花括号。这些花括号会在代码中创建一个新的层级，其中的行会被分组为所谓的复合语句，有时也被称为代码块。

请查看下面的示例。这里有两个代码块：一个用于 **x** 小于 5 的情况，另一个用于 **x** 大于 5 的情况。请注意在每个代码块中声明的变量 **y** 和 **z**。当这些变量被声明时，它们只能在其被声明的代码块内使用。当该代码块结束时，它们对于程序的其余部分就“丢失”了。这是因为代码块内变量的作用域仅限于该代码块。我们将在本章末尾进一步讨论作用域。

```cpp
int x;
cin >> x;
if (x < 5)
{
    int y;       // 声明 y
    cin >> y;    // 用户输入存储在 y 中
    x += y;      // 将 x 设置为 x + y
}
else if (x > 5)
{
    int z;        // 声明 z
    cin >> z;     // 用户输入存储在 z 中
    x -= z;       // 将 x 设置为 x - z
}
cout << x;
```

### 14.2 C++ 中的基本函数

#### 14.2.1 什么是函数，为什么我们要使用它们？

函数是 C++ 编程的重要组成部分。没有它们，程序会变得令人困惑且难以排查错误。在编写程序时，它们倾向于被写成逻辑块，我们称之为子程序。在 C++ 中，这些子程序被称为函数，当在程序中调用它们时，可以执行程序员想要的任何操作。简而言之，函数就像是迷你程序，当它们组合在一起时，就构成了你正在尝试编写的实际程序。

#### 14.2.2 基本函数的组成部分

函数声明（有时也称为原型）通常位于代码中 main() 函数之前。这让编译器知道稍后将在程序中更详细地定义一个函数。对于基本函数，你的声明应以返回类型开头，如 double、int 等；这是你的函数将返回的数据类型。

在返回类型之后，需要写的下一项是函数的名称，它可以是你想要的几乎任何名称。请记住你稍后会在代码中再次使用它，因此最好让它简短且合乎逻辑，这样你可以记住它！既然你已经有了数据类型和函数名称，是时候定义零个或多个函数参数了。这些参数将写在紧跟在函数名称后面的圆括号内。每个参数依次由一个数据类型和一个名称组成，就像变量声明一样。逗号分隔函数参数，并且你的声明必须在右括号后以分号结束。以下是函数声明的一个示例：

![](img/2ce6f85dcc7178c5bc64eefc344b248b_94_0.png)

图 14.1：函数声明的结构

```cpp
//cost 和 price 是参数
double profit (int cost, double price);
```

使用函数看起来很像函数声明的缩写版本。函数调用负责告诉编译器何时以及如何执行函数。函数调用位于另一个函数（如 main()）中。通常，用户使用 cout 语句提示输入必要的数据，而他或她的响应通过 cin 收集。一旦收集了这些数据，程序就会保持这些数据，直到代码中的某处做出函数调用。一旦做出函数调用，编译器就会获取输入的数据，然后使用函数定义中的代码（我们稍后会详细讨论）来操作参数并返回值。对于你的函数调用，写你的函数名称，后跟你想传递的变量或值。在函数调用中，不需要指定数据类型，因为它们已经被理解。

以下是函数调用的一个示例：

```cpp
#include <iostream>
using namespace std;

// 函数声明（原型）
double profit (int cost, double price);

int main ()
{
    double a, b;
    int c;
    cout << "Enter the manufacturing cost of the item: ";
    cin >> c;
    cout << "Enter the retail price of the item: ";
    cin >> b;

    // 调用 profit 函数，cost = c 且 price = b
    a = profit (c, b);
    cout << a << endl;
    return 0;
}
```

你有了声明和函数调用。剩下的唯一事情就是函数定义内部的代码——**函数体**是最重要的一部分，因为它包含了编译器执行函数所需的代码。

函数定义通常比声明和函数调用有更多的代码。因此，定义和主体也比声明或调用更难编写。函数定义和主体通常放在你的 `main()` 函数之后。多个函数定义和主体可以放在你的 `main()` 之后，没有特定的顺序，但如果你使用与声明时相同的顺序，会使事情更少混淆。从你的**函数标题**开始你的函数定义，它看起来与你的函数声明完全相同，但没有分号。在标题之后，你需要你的函数体。通过在标题后面的行放置一个左开括号（`{`）来开始你的函数体。组成函数体的代码跟随在括号后面。在主体中的代码完成后，你用右闭括号（`}`）结束主体。注意标题后或右闭括号后都不需要分号。不过，函数体内部遵循标准的分号规则。函数体内部的内容完全取决于你想让函数做什么。你可以声明仅在函数中使用的变量，并随时使用 `return` 语句离开函数。

以下是函数定义的一个示例：

```cpp
// 函数定义
double profit (int cost, double price)
{
    double p; // 临时变量
    p = price - cost; // 计算利润
    return p; // 将结果返回给调用函数
}
```

很好，现在你已经掌握了基本函数的三个主要部分，我们可以继续学习其他相关材料！

我们刚才描述的函数被称为**程序员定义的函数**，因为程序员定义了这些函数。还有**预定义函数**供你方便使用。预定义函数是已经编写和定义的函数。为了使用预定义函数，程序员需要包含必要的库，然后在需要的地方调用函数。

在下面的示例中，我们将使用 sqrt() 函数来计算用户输入的数字的平方根。sqrt() 函数在第 17 章中有更详细的描述。

```cpp
#include <iostream>
#include <cmath>
using namespace std;
int main()
{
    double num;
    cout << "Please enter a number: ";
    cin >> num;
    cout << sqrt(num) << endl;
    return 0;
}
```

### 14.3 void 函数

**void 函数**是不返回值的函数。请注意，其他返回值的函数声明以其返回类型开头，如 double、int 等。void 函数的行为相同，只是不返回值。使用 void 函数的一个常见应用是将计算结果打印到屏幕上。计算可能在其他地方进行，但结果会使用 void 函数打印。void 函数的语法与正常函数工作方式相同，但关键字 void 写在


返回类型通常放在这里。void 函数的声明、函数调用和定义将遵循与其他函数相同的格式。注意，与其他函数一样，void 函数中不一定需要参数。下面是一个简单 void 函数声明的示例：

```
void displayMessage();
```

请记住，displayMessage() 的定义和调用将与任何其他函数相同，唯一的区别是 void 返回类型以及不返回任何值。下面是一个定义、声明以及该函数如何被调用的示例：

```cpp
#include <iostream>
using namespace std;

void displayMessage();

int main()
{
    int x = 2, y;
    y = x + 1;

    // This doesn't return anything
    displayMessage();

    return 0;
}

void displayMessage()
{
    cout << "Calculations are done!" << endl;
}
```

### 14.4 重载函数名

重载函数名允许在多个函数定义中使用相同的名称，但参数列表不同。可以使用此特性重复使用函数名。函数名重载消除了为具有类似目的的函数使用多个名称所关联的问题，并且可以使代码更易于理解，也更便于程序员编写。

下面是一个重载函数名的示例。注意，两个函数具有相同的名称，但参数类型不同。

```c
int plus(int num, int numr);
float plus(float num, float numr);
```

下面是一个不正确的函数重载示例。仅仅更改返回类型不起作用——参数必须不同！

```c
int plus(int num, int numr);
float plus(int num, int numr);
```

### 14.5 作用域

随着我们深入更复杂的程序，需要在代码的不同位置使用各种各样的变量。其中一些变量声明在单独的代码块内，例如在循环或条件语句内。另一些则完全声明在函数之外。我们在这里要看的两种主要变量类型是局部变量和全局变量。变量在代码中声明的位置会改变该变量可以如何使用。

局部变量声明在代码块内。局部变量从声明它的位置开始，直到该代码块结束，都可以被代码使用。一个简单的示例是在 `main()` 中声明的变量：

```c
int main()
{
    int games;
    return 0;
}
```

变量 **games** 是一个 **局部变量**，因为它只存在于局部函数 `main()` 中。如果不进行一些额外的工作（例如通过引用将其传递给函数），它不能在 `main()` 之外的任何地方使用。类似地，在其他函数中声明的变量也不能被 `main()` 中的代码使用。

```cpp
#include <iostream>
using namespace std;

void my_games();

int main()
{
    my_games();
    cout << games; // ERROR! No such variable here!
    return 0;
}

void my_games()
{
    int games = 10;
    cout << games;
}
```

在前面的示例函数中，main() 调用 my_games() 并输出 10。变量 games 是该函数的局部变量。如果 games 在该函数之外的任何地方被引用，程序将无法编译。

理解局部变量的一种简单方法是将其与你的邻居进行比较。住在你所在街道和周围的人都像变量，因为你们共享同一条街道，所以他们是局部的。相邻街道上的邻居可能住得离你很近，但由于他们不共享同一条街道，他们可能不被视为邻居。你可以把相邻街道上的这些邻居看作其他函数。虽然他们可能就在附近，但他们并不共享同一条街道。

全局变量与局部变量大不相同。全局变量可以在程序中的任何地方被代码使用。全局变量声明在任何函数之外。使用与上面示例类似的代码，我们将 games 变量设为全局变量：

```cpp
#include <iostream>
using namespace std;

int games;
void my_games();
void their_games();

int main()
{
    games = 5;
    my_games();
    their_games();
    return 0;
}

void my_games()
{
    cout << games << endl;
}

void their_games()
{
    cout << games << endl;
}
```

两个函数都打印同一个变量，导致程序产生以下输出：

5
5

总而言之，局部变量只在声明它的代码块内有效。全局变量声明在函数之外，可以在程序中的任何位置使用。

### 14.6 复习题

- 1. 函数的三个部分是什么？
- 2. void 函数可以返回值吗？
- 3. 一个程序可以有多少个函数？
- 4. 以下代码片段的输出是什么？

```cpp
#include <iostream>
using namespace std;

void example();

int main()
{
    return 0;
}
void example()
{
    cout << "Hello World";
}
```

- 5. 编写代码，使用至少一个函数，让用户猜一个 1 到 100 之间的“魔法”数字（由你选择），直到猜中为止。每次猜测后，程序应输出用户猜的数字比“魔法”数字高还是低。它还应该显示用户猜测了多少次，并循环直到猜中为止。

- 6. 使用至少一个函数，编写代码，提示用户输入行驶的英里数和小时数，然后计算用户的英里/小时速度。

### 14.7 复习答案

- 1. 返回类型、函数名、参数
- 2. 否
- 3. 想要多少就有多少
- 4. 没有输出
- 5.

```cpp
#include <iostream>
using namespace std;
void guessing_game();

int main() {
  guessing_game();
}

void guessing_game() {
  int guess, counter = 0, number = 5;
  bool found = false;
  do {
    cout << "Guess a number:\t";
    cin >> guess;
    if (guess > 100 or guess <= 0)
    {
      cout << "Number is between 1 and 100!\n";
      counter++;
    }
    else if (guess < number)
    {
      cout << "Too low. Guess again.\n\n";
      counter++;
    }
    else if (guess > number)
    {
      cout << "Too high. Guess again.\n\n";
      counter++;
    }
    else //guess == number
    {
      cout << "You got it!\n";
      found = true;
      counter++;
    }
  } while (!found);
  cout << "It took you " << counter << " guesses!\n";
  cout << "Thanks for playing!\n";
}
```

- 6.

```cpp
#include <iostream>
using namespace std;
double mph(double miles, double hours);

int main()
{
    double miles = 0, hours = 0, milesPerHour;
    cout << "Enter the number of miles traveled: ";
    cin >> miles;
    cout << "Enter the travel time in hours: ";
    cin >> hours;
    cout << "Your speed in miles per hour: "
         << mph(miles, hours);
    return 0;
}

double mph(double miles, double hours)
{
    return miles/hours;
}
```

### 14.8 延伸阅读

- http://www.cplusplus.com/doc/tutorial/functions/
- http://www.cplusplus.com/doc/tutorial/functions2/
- http://www.cprogramming.com/tutorial/lesson4.html

# 第 15 章

## 问题解决与故障排除

编程中的问题解决和故障排除通常被称为调试。你的程序无法编译吗？它没有达到预期效果吗？调试就是你的答案。而且，除非你是一个完美的程序员，否则你很可能会进行相当多的调试。调试的第一步是查找常见错误。

### 15.1 编译错误

这些错误发生在你点击编译后编译器返回错误消息时。这些消息通常会告诉你哪里出了问题，以及错误在哪一行，但一定要仔细检查所报告错误之前和之后的行。因为代码不正确，编译器只能猜测你的意图并给你一个提示。

例如，初学者程序员最常遇到的错误之一是忘记分号。在某些开发环境中（例如图 15.1 中的 NetBeans），这会导致错误不是报告在缺少分号的那一行，而是报告在下一行。





![](img/2ce6f85dcc7178c5bc64eefc344b248b_105_0.png)

图 15.1：NetBeans 开发环境中的语法错误

### 15.2 逻辑错误

逻辑错误往往比较隐蔽，并且发生在代码编译之后。然而，当代码执行时，结果却是错误的。当 +、-、* 和 / 等算术运算符被混用时，就可能发生这种情况。另一个常见问题是括号位置放错，因为放错位置的括号会在复杂表达式中引发问题。

### 15.3 无限循环

另一种特定的逻辑错误是无限循环。无限循环是一种常见错误，会导致程序一遍又一遍地重复执行同一段代码。

要发生无限循环，while、for 或 do-while 循环的条件表达式会一直为真。导致这种情况的方式有很多，例如误用 = 而不是 == 来比较两个数字，或者使用错误的运算符，比如在 < 的位置上使用了 >。

![](img/2ce6f85dcc7178c5bc64eefc344b248b_106_0.png)

图 15.2：NetBeans 开发环境中的无限循环

### 15.4 复习题

- 1. 考虑以下函数：

```cpp
double average (double s1, double s2, double s3, s4);
{
    retun s1+s2+s3+s4/4
}
```

- (a) 找出该函数中的语法错误。
- (b) 该函数中存在一个逻辑错误。它是什么？它如何影响代码的输出？

- 2. 下面的程序可以编译，但没有得到程序员想要的结果。为什么？

```cpp
int main()
{
    int shots, goals, saves;
    double save_perce;
    char cont;

    cout.unsetf(ios::fixed);
    cout.unsetf(ios::showpoint);
    cout << "Enter the number of shots on goal:\t";
    cin >> shots;
    cout << "Enter the number of goals scored:\t";
    cin >> goals;
    cout << endl;

    saves = shots - goals;
    // Hockey shows save % as decimal to three places
    save_perce = (saves / shots);
    cout << "if there were " << shots << " shots and "
         << goals << " goals, "
         << "then the goalie's save percentage was ";

    cout.setf(ios::fixed);
    cout.setf(ios::showpoint);
    cout.precision(3);

    cout << save_perce << endl << endl;
    return 0;
}
```

### 15.5 复习答案

- 1. (a) retun 应为 return。函数头末尾多了一个分号，而 return 语句后少了一个分号。
- (b) 加法周围没有括号，因此 s4 会先除以 4，然后加到 s1 + s2 + s3 上，而不是先把四个变量相加，再将总和除以 4。

- 2. 删除未使用的变量 cont 以及 cout.unsetf 行。因为 shots 和 goals 都是整数，程序会按照寻找 int 结果的方式执行数学运算，并且不存储小数部分，即使它把结果存储在一个 double 中。将 shots、goals 和 saves 的类型改为 double，程序就会按预期工作。

# 第 16 章

## 16. 预处理器

预处理指令是在代码开始编译之前执行的代码行。这些指令就像在开始一个项目之前把所有人召集到一个房间里，或者在赛跑之前做热身。最常用的预处理指令之一是 #include。

当我们想在代码中包含系统库或其他文件时，我们使用关键字 #include，后面跟上库名或文件名。我们分别用尖括号和引号来区分包含库和包含文件。例如，当我们想使用 cout 或 cin 这样的对象时，我们需要像这样包含 iostream 库：

```cpp
#include <iostream>
```

如果我们想包含一个文件，例如名为 myFile.h 的文件，我们可以写：

```cpp
#include "myFile.h"
```

然而，当我们包含文件时，这些文件必须与出现 #include 的文件位于同一目录中。我们在第 23 章中讨论标准模板库，并在表 16.1 中给出其他库的一个简短示例。

| 库 | 提供 | 一些常见用途 |
| --- | --- | --- |
| <iomanip> | 输入/输出操作 | setiosflags(), setfill(), setprecision() |
| <ctime> | 时间相关函数 | clock(), time() |
| <string> | string 类 | 参见第 11 章 |
| <fstream> | 文件输入和输出流 | 参见第 18 章 |

表 16.1：一些有用的库及其提供内容的示例

### 16.1 复习题

- 1. 以下哪些展示了 `#include` 语句的正确语法？（注意：其中一些可能在语法上是正确的，但不会做你期望的事情！）
  - (a) `#include <aFile.txt>`
  - (b) `#include <iostream>;`
  - (c) `include <iostream>`
  - (d) `#include myFile.txt;`
  - (e) `#include "MyFile.txt"`
  - (f) `#include <cmath>;`
  - (g) `include <cmath>`
  - (h) `include "cmath"`
  - (i) `#include <cmath>`
  - (j) `#include <iostream>;`
  - (k) `#include <iostream>`

- 2. 识别以下代码中的预处理语句：

```cpp
#include <cstdlib>
#include <iostream>
using namespace std;
int main(int argc, char *argv[])
{
    cout << "Included!" << endl;
    return 0;
}
```

- 3. 使用 cout 对象需要哪个库？
- 4. using namespace std; 是预处理指令吗？
- 5. 如果你想能够使用 pow() 函数，你需要哪个库？

### 16.2 复习答案

- 1. a、e、i 和 k。
- 2. 前两行是预处理指令。
- 3. iostream 库。
- 4. 不是。
- 5. cmath 库。

# 第 17 章

## 高级算术

C++ 中的高级算术包括不使用 <cmath> 库就无法在代码中使用的数学运算。这是超出基本运算的数学：加法 (+)、减法 (-)、乘法 (*) 和除法 (/)。正如我们之前所见，一些简单的算术可能如下所示：

```cpp
int x;
x = 1;
x += 5;
```

变量 x 被声明为整数。下一行将其设置为 1。+= 运算符将 5 加到 x 上，使 x 包含 6。执行这样的简单操作不需要任何特殊库或不寻常的命令。任何编译器看到一行代码中的 +、-、* 或 /，都能确切知道程序员期望发生什么。不过，有些数学运算需要一点额外帮助。在这种情况下，帮助就是 <cmath> 库。

<cmath> 是用于三角函数、双曲函数、指数函数、对数函数、舍入函数和绝对值函数所需的库。<cmath> 库旨在让你的生活更简单，并让 C++ 中的复杂数学更容易。在代码中使用 <cmath> 库就像在源代码文件顶部与其他库一起包含它一样简单。例如：

```cpp
#include <iostream>
#include <cmath>
```

包含 <cmath> 库之后，你可以在代码中使用某些数学函数，例如 pow(x, y)，它将参数 x 提升到参数 y 的幂，以及 sqrt(z)，它返回 z 的平方根。在你最初的几个 C++ 程序中，你可能不会使用 <cmath> 库中包含的更高级的数学函数，但有关 <cmath> 提供的函数的完整列表，请参阅本章末尾的“延伸阅读”。

### 17.1 示例

#### 17.1.1 pow()

当你想将一个值或变量提升到某个幂时，调用的就是 pow 函数。看看下面的代码，我们将逐行分解。

```cpp
int x, y;
x = 4;
y = pow(x + 1, 3) + 6;
```

首先，我们声明两个变量：x 和 y。之后我们将 x 设置为 4。现在我们来到一段更有趣的代码。我们要求编译器将 x 加 1 的值提升到 3 的幂，加上 6，然后将结果放入 y。要使用 pow 函数，你必须理解它的语法。以下是分解：

```
pow( starting value , power being raised )
```

在 pow(x + 1, 3) + 6 中，我们将起始值 x + 1 提升到 3 的幂。在应用 3 的幂之前，1 被加到 x 上。在这种情况下，就是简单的 4+1 运算，得到 5。得到 5 后，我们将其提升到 3 次方，得到值 125。达到值 125 后，我们就完成了 pow 函数，并恢复使用普通运算符，将 6 加到 125 上，得到最终值 131。

毫无疑问，pow 函数还有更复杂的用法，例如在同一个代码行中多次使用 pow。你可能会在计算使用勾股定理求三角形一边长度的代码中使用多个 pow 运算。看看下面的代码，看看你是否能弄清楚输出值会是多少：

```cpp
int x, y, z;
x = 3;
y = x + 1;
z = pow(x, 2) + pow(y, 2);
cout << z;
```

如果你得到 25，那么你就答对了！在初始化变量 x 和 y 并设置它们的值（x 为 3，y 为 x+1）之后，我们将每个值提升到


结果为

```cpp
z = 9 + 16;
```

Z 的值被设置为 25。pow 函数使用简单，可以从可读性的角度让程序更简洁。

#### 17.1.2 sqrt()

平方根是使用 sqrt 函数计算的。看看下面的示例，了解它在程序中是如何调用的：

```cpp
int a, b;
a = 25;
b = sqrt(a);
```

sqrt 比 pow 更简单，因为它只需要一个参数。由于 sqrt 返回 double 类型，通常应将结果赋值给 double 变量，但在这个例子中，sqrt 恰好返回 5，因此可以隐式转换为 int，不会有任何问题。

有些情况下会在同一个公式中同时使用 sqrt 和 pow，例如计算两点之间的距离。编写此类代码时，追踪括号并保持正确的语法非常重要。程序员常常犯的一个语法错误是认为 C++ 语法与代数语法相同。在 C++ 中并非如此！

```cpp
int x = (5)(pow(3, 3)); // 语法错误！
```

当编译器看到这段代码时，它不会将其视为乘法，而是（根据专家的说法）将其视为“函数把戏”。在 C++ 中明确使用数学符号非常重要。因此，不要使用上面的错误代码，而应使用：

```cpp
int x = 5 * (pow(3, 3));
```

作为一个例子，我们将使用代码来计算平面上点 (4, 4) 和 (6, 10) 之间的距离。

```cpp
int x1, x2, y1, y2;
float dist;
x1 = 4;
y1 = 4;
x2 = 6;
y2 = 10;

dist = sqrt(pow(x2 - x1, 2) + pow(y2 - y1, 2));
cout << dist;
```

计算执行后的最终答案大约是 6.3423555。如果没有高级算术运算的帮助，要得到这个结果将是一个困难、漫长且繁琐的过程。借助 `<cmath>` 库，`pow` 和 `sqrt` 是使生活更轻松的手函数。

#### 17.1.3 取模运算符

取模运算符（百分号：%）用于查找余数，即除法后剩下的部分。此程序使用*取模运算符*来查找 `int` 类型能容纳的所有素数（即除了 1 和自身以外，被任何数整除时余数都不为 0 的所有数字）。

```cpp
#include <iostream>
using namespace std;
int main()
{
    int divby, remainder;
    for(int test = 1; test < 2147483647; test++)
    {
        bool isprime = true;
        for(divby = 2; divby < test; divby++)
        {
            // 存储 testprime/divby 的余数
            remainder = test % divby;
            if(remainder == 0) // 如果该数字不是素数
            {
                isprime = false;
                break; // 跳出 for 循环
            }
        }
        if (isprime) // 如果通过测试，则为素数。
            cout << " " << testprime; // 打印素数
    }
    return 0;
}
```

### 17.2 复习题

- 需要使用哪个 #include 库才能使用高级算术运算符？
- 编写 C++ 代码计算 2^9。
- 编写一条语句，将 double 类型变量的值设置为 10001 的平方根。
- 补全下面的代码，找出直角三角形斜边的长度（记住 a^2 + b^2 = c^2），给定另外两边的长度。你代码的最终输出是什么？

```cpp
#include <iostream>
// 在此处添加必要的库

using namespace std;

int main()
{
    double a = 3.0, b = 4.0;
    double c;
    //
    // 完成程序...
    //
    cout << "The hypotenuse of the right triangle is "
         << c << endl;
}
```

### 17.3 复习答案

- 必须包含 #include <cmath> 才能使用高级运算符。
- pow(2, 9)
- double b = sqrt(10001);
- 

```cpp
#include <iostream>
#include <cmath>

using namespace std;

int main ()
{
    float a = 3.0 , b = 4.0;
    double c;

    a = pow(a, 2);
    b = pow(b, 2);
    c = sqrt(a+b);

    cout << "The hypotenuse of the right triangle is "
         << c << endl;
}
```

代码的最终输出为：
The hypotenuse of the right triangle is 5.0

### 17.4 延伸阅读

- http://pages.cpsc.ucalgary.ca/~jacob/Courses/Fall00/CPSC231/Slides/08-Arithmetic.pdf
- http://www.cplusplus.com/reference/cmath/

# 第 18 章

## 文件 I/O

**文件 I/O** 指的是文件输入和输出（I/O）。到目前为止，我们一直在使用 `cin` 从键盘获取输入，并使用 `cout` 向屏幕输出。就像可以将输出发送到屏幕一样，也可以将输出发送到文件。输入可以来自键盘或文件。在程序中，输入和输出通过称为**流**的对象来处理。本章将讨论如何从文件获取输入并将输出发送到同一文件或其他文件。

文件 I/O 很有用，因为文件提供了一种永久存储数据的方式。使用键盘输入和屏幕输出时，数据是临时的，程序结束后就会消失。而对于文件，数据一直存在，我们不必浪费时间反复输入。

### 18.1 I/O 流

如果数据流入程序，则称为**输入流**。如果数据流出程序，则称为**输出流**。实际上我们已经在同时使用这两种类型的流了！处理键盘数据流的 `cin` 是输入流，而产生屏幕数据流的 `cout` 是输出流。如果输入流对象连接到文件，程序就可以从该文件获取输入。同样，输出流对象可以将数据发送到屏幕或文件。文件可以同时打开用于读取和写入，在这种情况下，它可以通过输入流和输出流进行访问。

### 18.2 文件 I/O

当程序打开文件用于输入时，程序正在从文件读取。当程序打开文件用于输出时，程序正在向文件写入。C++ 提供了 `ifstream`、`ofstream` 和 `fstream` 类来读取和写入文件。所有这些类都通过 `fstream` 库提供，这意味着我们必须 `#include` 它才能在代码中使用它们：

```cpp
#include <fstream>
```

`ofstream` 类型（读作“输出文件流”）用于向文件写入数据。`ifstream` 类型（“输入文件流”）用于从文件读取数据。类型为 `fstream`（“文件流”）的对象可以结合 `ifstream` 和 `ofstream` 的行为，允许我们既从文件读取又向文件写入。

`cin` 和 `cout` 对象已经为你声明好了。然而，为了使用 `ifstream`、`ofstream` 和 `fstream` 对象，你必须像其他变量一样声明一个。声明这些对象看起来像这样：

```cpp
// 声明一个名为 input 的 ifstream 类型变量
ifstream inFile;
// 声明一个名为 output 的 ofstream 类型变量
ofstream outFile;
```

变量 `inFile` 将处理从文件获取输入，而变量 `outFile` 将处理向文件输出数据。

计算机上的每个文件都有自己的名称和位置（或**路径**）。文本文件的一个例子是 `TextFile.txt`，它在 Windows 操作系统中的位置可能是 `c:\storage\TextFile.txt`。在基于 UNIX 的操作系统中，相同的路径可能是 `/home/user1/TextFile.txt`。无论操作系统如何，我们需要知道文件的路径，以便告诉程序在哪里找到该文件。

### 18.3 打开和关闭文件

在我们甚至开始读取和写入文件之前，必须打开它。为了打开文件，你首先必须创建一个 `ifstream`、`ofstream` 或 `fstream` 类型的对象，就像我们之前所做的那样。我们使用名为 `open` 的成员函数来打开文件。`ofstream` 对象会在你要用于输出的文件不存在时为你创建文件。否则，如果文件已经存在，`open` 函数默认会擦除文件中的现有数据。以下示例演示了如何为输入和输出打开文件：



```cpp
#include <iostream> // For cin and cout
#include <fstream> // For ifstream and ofstream
using namespace std;
int main ()
{
    //Declares a variable of type ifstream called inFile
    ifstream inFile;
    //Declares a variable of type ofstream called outFile
    ofstream outFile;

    //Opens text file for input
    inFile.open("TextFile.txt");
    //Creates text file for output
    outFile.open("OutputTextFile.txt");

    return 0;
}
```

完成文件操作后，最好将其关闭。关闭文件会将其与程序断开连接，并防止程序继续从中读取或向其中写入。如果程序正常结束或崩溃，文件将被自动关闭。关闭文件甚至比打开文件更简单。你只需使用带空括号的 close 函数即可。例如，要同时关闭 inFile 和 outFile：

```cpp
inFile.close();
outFile.close();
```

### 18.4 从文件读取

我们使用 ifstream 类从文件中读取数据。现在不再让用户从键盘输入数据，而是从文件中输入数据。正如你在本书前面所回忆的，我们曾将 cin 与 >>（提取运算符）一起使用。这是我们希望从键盘获取输入时使用的运算符，它也用于 ifstream 对象。一旦我们声明了 ifstream 类型的变量并打开了一个文件，就可以使用它来输入数据。这与 cin 的使用非常相似，只是我们将 `cin` 替换为变量的名称。例如：

```cpp
#include <iostream>
#include <fstream>
using namespace std;
int main()
{
    int number = 5;
    ifstream inFile;

    inFile.open("TextFile.txt");

    inFile >> number;
    // The value 5 in number is overwritten
    // by the integer stored in the file

    return 0;
}
```

这将从文件中读取一个整数，并将其存储到变量 `number` 中。你可以输入各种不同类型的数据，包括字符、双精度浮点数和浮点数。总的来说，`ifstream` 对象与 `cin` 非常相似——你只需声明一个，并记得使用变量名而不是 `cin`。

### 18.5 将数据写入文件

我们使用 `ofstream` 类将数据输出到文件。`cout` 将数据输出到屏幕，而 `ofstream` 将数据存储在文件中。与 `cout` 一样，`ofstream` 对象使用 `<<`，即**插入运算符**。这与 `cout` 的使用非常相似，只是我们将 cout 替换为变量的名称。例如：

```cpp
#include <iostream>
#include <fstream>
using namespace std;
int main ()
{
    char letter = 'A';
    ofstream outfile;
    outfile.open("OutputTextFile.txt");
    outfile << letter; // Puts the letter 'A' into the file
    outfile.close();
    return 0;
}
```

此示例会将字母 'A' 写入我们创建的名为 OutputTextFile.txt 的文本文件。你也可以创建数值变量，并将它们输出到文件，如下所示：

```cpp
int num = 10;
outFile << num << endl;
```

此示例将输出数字 10，并在我们创建的文本文件中创建一个新行。

### 18.6 类和对象简介

我们将在第 21 章更详细地介绍类和对象，但在本节有必要简要回顾一下。cin 和 cout 都是对象。对象是内置了函数并且可能关联多个数据项的变量。ifstream 和 ofstream 是对象类型，它们定义了可以对对象执行哪些操作以及对象中存储哪些数据。例如，函数 open()（以及 close() 和许多其他函数）被认为是 ifstream 和 ofstream 的成员函数，这意味着它是与这两种类型的对象相关联的函数。再详细一点说，这些对象类型被定义为类的一部分。类是复杂数据类型的蓝图。我们已经知道整数、双精度浮点数和字符等数据类型，但使用类时，你将能够设计自己的数据类型。调用 open 或 close 函数时，你会注意到我们在对象名和函数之间使用了一个句点。我们将其称为点运算符，它用于引用类的成员函数和成员变量。

### 18.7 其他函数

`<fstream>` 库提供了许多函数，用于帮助测试事物是否正常工作。一个例子是 `fail()` 函数。我们使用此函数来确定文件是否成功打开。我们通常将该函数与 `if` 语句一起使用，这样如果文件未能正确打开，我们就可以警告用户。例如：

```cpp
inFile.open("TextFile.txt");
if (inFile.fail())
{
    cout << "Failed to open!";
}
```

如果文件未能正确打开，这将警告用户。如果文件确实正确打开，程序将继续运行，而不会打印错误消息。

下一个函数是 `eof()`（文件结束）函数。此函数用于测试流是否已到达文件末尾。为了知道何时停止从文件读取，此函数非常有用。例如：

```cpp
int number;
inFile.open("TextFile.txt");
while (!inFile.eof())
{
    inFile >> number;
}
```

此示例展示了如何在 `while` 循环中使用 `eof()` 函数。`while` 循环将从文件中读取整数，直到程序到达文件末尾。这对于收集一个文件中的所有数据非常有用。

`get()` 和 `put()` 函数分别用于读取和写入单个字符。函数 `get()` 允许程序将一个字符读入 `char` 类型的变量中。当我们使用 `>>` 运算符时，数据周围的空格、制表符和换行符——即空白字符——会被自动跳过。然而，使用 `get()` 时，不会自动执行任何操作，因此空白字符也可以被提取。成员函数 `get()` 在括号中接受一个参数，该参数必须是 `char` 变量。例如：

```cpp
char Character;
ifstream inFile;

cin.get(Character);
//or
inFile.get(Character);
```

这将读取键盘上键入的下一个字符或文件中的下一个字符。即使下一个字符是空格、制表符或换行符，程序也会将该字符存储在变量中。put() 函数用于输出一个字符。此函数在括号中接受一个 char 类型的参数。例如：

```cpp
char Character = '\n'; // newline character
ofstream outFile;

cout.put(Character);
// or
outFile.put(Character);
```

### 18.8 复习题

- 1. 我们称用于控制流入程序的数据的对象类型是什么？
- 2. 我们称用于控制流出程序的数据的对象类型是什么？
- 3. 要使用 ifstream 和 ofstream，你必须 #include 哪个头文件？
- 4. ifstream 和 ofstream 用于什么？
- 5. 如何声明一个名为 input 的 ifstream 对象和一个名为 output 的 ofstream 对象？
- 6. 如何使用名为 input 的 ifstream 对象打开名为 TextFile.txt 的文件？
- 7. 如何使用名为 output 的 ofstream 对象关闭名为 TextFile.txt 的文件？
- 8. eof() 函数是什么类型的函数，它做什么？
- 9. 使用文件进行输入和输出有什么好处？
- 10. 如果 c 是 char 类型，cin >> c; 和 cin.get(c); 有什么区别？
- 11. 编写一个程序，将某个文件的内容输出到屏幕。
- 12. 编写一个程序，读取一个文本文件，并打印到屏幕上字符 'e' 出现的次数。

### 18.9 复习题答案

- 1. 输入流
- 2. 输出流
- 3. 你需要 `#include <fstream>`
- 4. `ifstream` 用于从文件读取数据。`ofstream` 用于将数据写入文件。
- 5. `ifstream input;`
  `ofstream output;`
- 6. `input.open("TextFile.txt");`
- 7. `output.close();`
- 8. `eof()` 函数是一个成员函数。如果程序已到达文件末尾，它返回 `true`。
- 9. 文件输入和输出很有用，因为文件提供了一种永久存储数据的方式。使用键盘输入和屏幕输出时，数据是临时的，程序结束后就会消失。另一方面，存储在文件中的数据会保持不变，直到另一个程序更改它。此外，一个输入文件可以同时被许多程序使用，而无需存储多个副本或一遍又一遍地重新输入数据。
- 10. 第一个 `cin` 语句将下一个非空白字符读入 c，但 `cin.get()` 调用会将下一个字符存储在 c 中，无论它是否为空白字符。

### 18.10 延伸阅读

- http://www.cprogramming.com/tutorial/lesson10.html
- http://www.cplusplus.com/doc/tutorial/files/
- http://www.tutorialspoint.com/cplusplus/cpp_files_streams.htm





# 第19章

## 指针

指针的作用正如其名。它们指向内存中的某个空间，通常是被某个变量占据的位置。指针是内存中的一个地址。指针本身是一个变量，但它同时也引用另一个变量。它的声明方式是在数据类型后面加一个星号：

```cpp
int *ptr;
```

名为 ptr 的变量类型为 int *，即一个“整型指针”，它存储一个 int 类型变量的地址。

为了表明某个指针变量没有指向任何可用的数据，我们通常把它的值设为 NULL，当你 #include <cstdlib> 时，NULL 被定义为零：

```cpp
int *ptr = NULL;
```

C++11 提供了一个专门用于空指针的对象 nullptr，可以类似地使用：

```cpp
int *ptr = nullptr;
```

有两个运算符与指针配合使用。`*` 运算符除了用于乘法和指针声明之外，还充当解引用运算符。解引用运算符把指针转换为它所指向的值。它会“跟随”指针中存储的地址，并返回该位置上的任何内容。

`&` 运算符是引用运算符。引用运算符返回其后面变量的内存地址。你将用它来生成一个指向所指变量的指针。让我们声明一个指针 p 并使用它：

![](img/2ce6f85dcc7178c5bc64eefc344b248b_127_0.png)

图 19.1：第 1-3 行执行后各变量的状态

```cpp
int *p;           // Declare an int pointer
int var1 = 2;     // Declare an int, set it to 2
p = &var1;        // Take the address of var1 and store it in p
cout << *p;       // Go to the address stored in p;
                  // return the value; print it out
```

这段代码的输出是：

2

下面是一个稍长一些的例子：

```cpp
int *p;
int var1 = 2;
int var2 = 4;
p = &var1;  // Take the address of var1 and store it in p
*p = var2;  // Go to the address stored in p;
            // assign it the value stored in var2

// The preceding two lines are equivalent to var1 = var2
cout << *p << endl;
cout << var1 << endl;
cout << var2 << endl;
```

这段代码的输出是：

```text
4
4
4
```

![](img/2ce6f85dcc7178c5bc64eefc344b248b_128_0.png)

图 19.2：第 4 行执行后各变量的状态

![](img/2ce6f85dcc7178c5bc64eefc344b248b_128_1.png)

图 19.3：第 5 行执行后各变量的状态

图 19.1 展示了第二个例子中变量在声明并初始化之后（第 1-3 行）的状态。第四行执行后，p 将存储 var1 的地址。图 19.2 展示了各变量的状态。第五行代码执行后，p 所指向的位置被赋予 var2 中存储的值。由于 p 包含 var1 的地址，var1 得到了那个值。图 19.3 展示了各变量的状态。

声明指针时要小心。如果你要在同一行中声明多个指针，务必在每一个指针变量名之前加上 `*`。下面是一个正确声明两个指针的写法：

```cpp
int *p, *q;
```

这会得到一个名为 p 的整型指针和一个名为 q 的整型指针。对比下面的代码：

```cpp
int *p, q;
```

这会得到一个名为 p 的整型指针和一个名为 q 的整型变量。上面写法的等价形式是：

```cpp
int *q, *p;
```

### 19.1 复习题

- 1. 以下代码的输出是什么？

  ```cpp
  int *a, b, c;
  a = &b;
  b = 5;
  c = 1;
  b = b - b;
  c = b * b;
  *a = c - *a;
  a = &c;
  *a = c - 7;
  c = c + c;
  *a = *a + b;
  c = c + b;
  b = c - 3;
  c = *a - 7;
  cout << *a << endl;
  cout << b << endl;
  cout << c << endl;
  ```

- 2. 以下代码的输出是什么？

  ```cpp
  int a, b, *c;
  a = 7;
  b = 4;
  c = &a;
  a = *c - a;
  *c = *c + 4;
  a = b + a;
  c = &b;
  a = a - b;
  *c = b + a;
  *c = *c - 1;
  a = a ^ 1;
  a = b - *c;
  a = a - *c;
  cout << a << endl;
  cout << b << endl;
  cout << *c << endl;
  ```

### 19.2 复习答案

- 1.

  ```text
  -21
  -17
  -21
  ```

- 2.

  ```text
  -7
  7
  7
  ```

# 第20章

## 动态数据

到目前为止，我们只讨论过在编译时建立的变量。在编译时为变量分配空间在许多情况下是足够的，但偶尔程序需要在运行时为内存中的数据分配空间。请看下面的代码：

```cpp
int arraySize;
cout << "Enter the number of elements in your array: ";
cin >> arraySize;
// We want to create an array with arraySize elements
int myArray[arraySize]; // SYNTAX ERROR!
```

为了为 myArray 分配空间，编译器需要知道数组由多少个元素组成，这样内存中才有足够的空间容纳这个数组。遗憾的是，arraySize 的值在程序开始运行之后、用户在键盘上输入内容之前是未知的，因此编译器会返回一个语法错误。

在 C++ 中，指针用于跟踪动态分配的数据：

```cpp
float *fPtr = NULL;  // (1) Declare a pointer to a float,
                     // which currently points nowhere
```

为了动态分配一个 float 类型的对象，我们使用 new 运算符：

```cpp
fPtr = new float; // (2)
```

![](img/2ce6f85dcc7178c5bc64eefc344b248b_133_0.png)

图 20.1：指针的分配与解引用

所创建的 float 类型对象没有名字，因此 new 运算符返回一个 `float*`，可用于访问该对象。这个指针被存储在 `fPtr` 中。我们使用解引用运算符（`*`，也就是它）来访问数据：

```cpp
*fPtr = 2.2; // (3) Goes to address at fPtr & puts 2.2 there
cout << "Data at " << fPtr << ": " << *fPtr << endl;
// This outputs: Data at 0x200102b0: 2.2
// Note that the address listed may differ
// Also note the difference between printing fPtr and *fPtr
```

注意，当把值赋给 `fPtr` 时，被改变的是指针本身。当把值赋给 `*fPtr` 时（注意其中的解引用运算符），被改变的是 `fPtr` 中存储的地址上的那个浮点值。

![](img/2ce6f85dcc7178c5bc64eefc344b248b_134_0.png)

```cpp
float *fPtr;
fPtr = new float;
*fPtr = 2.2; // Goes to address at fPtr & puts 2.2 there
cout << "Data at " << fPtr << ": " << *fPtr << endl;
fPtr = new float; // (4) fPtr now holds address of
                  // a new float object
*fPtr = 3.3; // (5)
cout << "Data now at " << fPtr << ": " << *fPtr << endl;
// This outputs:
// Data at 0x200102b0: 2.2
// Data now at 0x200483c0: 3.3
```

在这个例子中，包含值 2.2 的那个 `float` 仍然驻留在内存中，但已经无法再访问到。这种情况称为**内存泄漏**，它会导致程序占用的内存超过其所需。为了正确地释放内存，我们使用 delete 运算符：

```cpp
float *fPtr;
fPtr = new float;
*fPtr = 2.2;  // (6) Goes to the address at fPtr and stores
              // 2.2 there
cout << "Data at " << fPtr << ": " << *fPtr << endl;
delete fPtr;  // (7) Frees up the dynamically-allocated
              // memory at the address stored in fPtr
```

在代码的这个位置，fPtr 可以被称为**悬空指针**，因为它所引用的内存位置已不再有效，而这个指针就“悬”在那里，指向任何有用的东西之外。

![](img/2ce6f85dcc7178c5bc64eefc344b248b_135_0.png)

图 20.3：释放内存与悬空指针

数组也可以动态分配：

```cpp
float *fPtr = new float[10];  // Allocate an array of ten
                              // floats and store their location in fPtr
```

数组必须以类似的方式删除，但语法略有变化：

```cpp
delete [] fPtr;  // Free up the entire array
```

### 20.1 复习题

- 1. 编写代码声明一个整型指针并动态分配一个整型变量。在下一行，把这个动态分配的整型变量赋值为 13。
- 2. 给定以下代码，编写几行代码来释放所有动态分配的内存，并把所有指针的值设为 NULL：

  ```cpp
  int *a = new int [24];
  int *b;
  int c;
  b = &c;
  ```

### 20.2 复习答案

- 1.

  ```cpp
  int *iPtr = new int;
  *iPtr = 13;
  ```

- 2.

  ```cpp
  delete [] a;
  a = NULL;
  b = NULL;
  ```

### 20.3 延伸阅读

- http://www.cplusplus.com/doc/tutorial/dynamic/





# 第 21 章

## 类与抽象

假设你正坐在汽车方向盘后面。你正在驾驶，但如果发动机没有发出刺耳的尖叫，你知道它工作正常吗？当转动方向盘时，你了解转向系统究竟是如何运作的吗？只要你能踩下油门前进并且转向操作正常，你很可能并不关心内部机制的具体细节。

**抽象数据类型** (ADTs) 是 C++ 中的汽车，也是 C++ 被称为 **面向编程语言** 的原因之一。它们的职责是为普通用户封装并隐藏信息，同时让他们的生活更加便利。ADT 可以被看作是一组不同类型的变量，它们作为一个整体来处理。例如，如果我们想要记录校园内所有学生的姓名、身份证号码、年龄、毕业日期和性别，我们可以创建一个名为 `Student` 的新数据类型，包含这些变量。在接下来的章节中，我们将向您展示如何使用和定义两种类型的 ADT：结构体（structs）和类（classes）。

### 21.1 struct

结构体的一个常见示例是 `Point`。点存储 `int`、`float` 或 `double` 类型的变量 x 和 y，它们代表 `Point` 在坐标系 X 轴和 Y 轴上的位置。这样一个 `struct` 可能看起来像这样：

```
struct Point
{
    double x;
    double y;
};
```

在示例中，关键字 `struct` 用于声明结构体定义，而标识符，即紧跟在 `struct` 右边的单词（`Point`），是结构体名称，也是新数据类型的名称。花括号的用法与我们定义函数时一样。但是，在右花括号之后，必须紧跟一个分号！

一旦结构体被定义，它就可以像 `int`、`char`、`string` 等数据类型一样被使用。例如，我们可能会像这样声明一个名为 `input` 的 `Point` 结构体：

```
Point input;
```

### 21.2 为成员变量赋值

任何类型为 `Point` 的变量（如上例所示）都是两个变量 `x` 和 `y` 的集合。`struct` 中包含的任何变量都可以通过组合结构体名称——在我们的例子中是 `input`——后跟一个称为 **点运算符**（句号 .）的符号以及成员变量的名称来访问。例如，如果我们想要设置 `input` 中的 `x`，我们会如下使用点运算符：

```
input.x = 5;
```

### 21.3 Class

`classes` 类似于 `structs`，除了 `classes` 既包含变量又包含函数，而 `structs` 仅包含变量。¹ 另外，在 `struct` 中，成员变量默认是 public 的，而 `class` 的所有成员默认是 private 的。我们稍后会更详细地讨论这一区别。首先，让我们看一下实际的 `class` 定义。

> ¹ 这是看待 `classes` 和 `structs` 的传统方式，但实际上两者之间的 *唯一* 区别在于 `struct` 的成员默认是 public 的，而 `class` 的成员默认是 private 的。

```
class Rectangle
{
public:
    Rectangle(); //默认构造函数
    //下面两行是修改器（mutators）
    void setBase(float length);
    void setHeight(float length);
    //下面两行是访问器（accessors）
    float getHeight();
    float getBase();
    //下面两行执行操作
    float findArea();
    float findPerimeter();
private:
    float Base;
    float Height;
};
```

注意其语法与 struct 类似。像 struct 一样，声明以 class 关键字开头，接着是类名，在右花括号之后是一个分号。注意定义中的 public: 和 private: 部分。要指示一组成员变量或函数是 private 的，我们使用 private 关键字后跟一个冒号。该关键字之后的所有内容都将被视为 private。我们将在下一节讨论这意味着什么。

另一方面，如果我们想指示一组成员变量或函数是 public 的，我们使用 public 关键字后跟一个冒号。该关键字之后的所有内容都将被视为 public。

### 21.4 公共变量和函数与私有变量和函数

类和结构体之间最大的区别是能够决定类内部数据的可访问程度。一般经验法则是将变量放在 private: 部分，在那里它们被称为私有成员变量，将相关函数放在 public: 部分，在那里它们被称为公共成员函数。私有成员只能由类的成员函数访问，而不能在其他地方访问，而公共成员可以像结构体的成员一样在任何地方使用。

在上述类定义中，我们有七个需要定义的成员函数。每个函数都有特定的用途，用于设置私有成员变量的值、返回私有成员变量的值，或者使用这些成员变量执行其他操作。

在上述代码中声明的、名称以单词 get 开头的函数将用于访问变量；这些函数被称为 **访问器**（accessors）。在上述代码中声明的、名称以单词 set 开头的函数将用于改变变量的值；这些函数被称为 **修改器**（mutators）。访问器和修改器的名称可以随意命名，但常见的约定是将它们命名为 get 或 set 加上您正在访问或修改的变量名称。

名称以 find 开头的函数使用变量执行操作，但不改变它们或直接返回它们的值。名为 Rectangle() 的函数被称为 **构造函数**。当创建 Rectangle 对象时，它将根据该构造函数中的代码进行初始化。到本章结束时，您将理解这些在面向编程中有多有用。

### 21.5 定义成员函数

我们现在描述如何使用具有私有成员变量的成员函数。当我们定义一个成员函数时，类中的所有成员变量对该函数都是可访问的。例如，我们可以像这样定义上面 Rectangle 中的成员函数 setBase()：

```cpp
void Rectangle::setBase(float length)
{
    Base = length;
}
```

在这段代码中，我们能够直接访问成员变量 Base，因为函数 setBase() 和成员变量 Base 都是类的一部分。由于我们没有向用户返回任何内容，因此该函数被定义为 void 函数。为了定义成员函数，我们必须使用一个称为 **作用域解析运算符**（::）的特殊运算符。函数通过使用返回类型、类名、作用域解析运算符，然后是使用参数列表（就像任何其他非类函数一样）的成员函数名称来定义。

### 21.6 使用成员函数

所有成员函数都可以直接访问成员变量，即使变量是私有的。我们使用修改器的原因是因为我们不希望用户直接访问类内部的任何变量——我们赋予它们间接访问权限。我们通过要求他们将值传递给修改器成员函数来设置成员变量，从而实现这一点。这可能看起来像这样：

```
int main()
{
    Rectangle r;
    float b;
    cout << "Please input the length of the base: ";
    cin >> b;
    r.setBase(b);
    return 0;
}
```

在上述代码中，我们首先创建一个名为 `r` 的 `Rectangle` 变量。在提示用户输入底边长度（存储在变量 `b` 中）之后，我们使用点运算符调用 `setBase()` 成员函数，并将 `b` 作为参数传递给函数。

我们能够将用户输入的变量值传递给 `setBase()` 函数，然后该函数将成员变量 `Base` 设置为传递的值。这就是我们如何使用公共成员函数在 `class` 中“修改”私有成员变量。

要检索成员变量的值，我们需要创建访问器函数。它们定义如下：

```
float Rectangle::getBase()
{
    return Base;
}
```

当涉及到使用访问器时，非常简单。只需匹配您想要访问的数据类型（在本例中是 `float`），并定义将返回该类型的成员函数。然后，为了访问变量，我们只需要使用关键字 `return` 后跟标识符即可。这使得我们可以在需要时访问私有变量。

### 21.7 类与结构体结合

如有必要，我们也可以结合使用 `structs` 和 `classes`。例如，如果我们想要获取三个点，我们可以创建一个 `Triangle` 类，包含这些点，这些点各自都是类型为 `Point` 的 `struct`，该 `struct` 包含 `x` 和 `y` 变量：



### 21.8 构造函数

为类中的变量赋值的另一种方式是通过构造函数。构造函数是一个与类同名的成员函数，不能被直接调用。在类首次创建时，我们用构造函数来初始化该类的变量。例如，如果我们想为一个名为 student 的类设置默认值，该类定义如下：

```cpp
class student
{
public:
    student(); // constructor
    // accessors
    // mutators
private:
    string name;
    int age;
    int grad_year;
    string id;
};
```

我们会有一个名为 student() 的默认构造函数，它没有任何返回类型。要通过构造函数初始化类中的变量，我们使用类似函数定义的语法：

```cpp
student::student()
{
    name = "N/A";
    age = 0;
    grad_year = 0;
    id = "A00000000";
}
```

### 21.9 重载成员函数

注意，与其他函数一样，你可以重载类中的任意函数。回到前面用过的 Rectangle 示例，请看下面的代码。

```cpp
class Rectangle
{
public:
    Rectangle(); // A default constructor
    // Overloaded constructor
    Rectangle(float userBase, float userHeight);
    void setBase(float length); //These two lines are mutators
    void setHeight(float length);
    float getHeight(); //These two lines are accessors
    float getBase();
    float findArea(); //These two lines perform operations
    float findPerimeter();
private:
    float Base;
    float Height;
};
```

注意第二个构造函数 `Rectangle(float userBase, float userHeight)`。我们定义它的方式与默认构造函数非常相似：

```cpp
Rectangle::Rectangle(float userBase, float userHeight)
{
    Base = userBase;
    Height = userHeight;
}
```

### 21.10 复习题

- 1. 给定下面的 `struct` 定义和一个全局变量：

```cpp
struct personInfo
{
    string name;
    int birth_year;
    int birth_month;
    int birth_day;
    int age;
};

personInfo pinfo;
```

下列哪一项使用点运算符的方式是不正确的？

- (a) `pinfo.age`
- (b) `personInfo.birth_year`
- (c) `information.name`
- (d) `pinfo.(string name)`
- (e) `birth_year.pinfo`

- 2. 创建一个名为 `Animal` 的 `class`，它能够存储动物园中动物的信息，并具有以下私有变量：

```cpp
string name;   // the name of the animal
int pounds;    // number of pounds of food eaten
char animalType; // the type of animal:
                 // 'h' for herbivore
                 // 'c' for carnivore
```

你应该有一些公有成员函数，用于获取和设置每个变量，以及一个名为 `print()` 的函数，用于打印该动物的全部信息。

- 3. 本题需要用到 `struct` 和 `class`。
编写一个能够计算直线斜率的程序。
你将有一个名为 `Point` 的 `struct`，它包含以下变量：

```cpp
double x, y;
```

然后你将有一个名为 `Line` 的类，它具有以下私有变量：

```cpp
Point a, b;
```

你的类应该具有访问器和修改器函数，一个计算并返回两个 `Point` 之间直线斜率（以 `double` 类型返回）的函数，以及一个名为 `print()` 的函数，用于向用户输出数据。

### 21.11 复习题答案

- 1. 只有 (a) 是正确的：(b) 到 (e) 都会导致语法错误。

```cpp
class Animal
{
public:
    Animal();
    string getName();
    void setName(string inputName);
    int getPounds();
    void setPounds(int inputPounds);
    char getType();
    void setType(char inputType);
    void print();

private:
    string name;      // the name of the animal
    int pounds;       // number of pounds of food eaten
    char animalType;  // the type of animal
};
```

### 21.12 延伸阅读

- http://pages.cpsc.ucalgary.ca/~jacob/Courses/Fall00/CPSC231/Slides/08-Arithmetic.pdf
- http://www.tutorialspoint.com/cplusplus/cpp_classes_objects.htm
- http://www.cprogramming.com/tutorial/lesson7.html

# 第 22 章

## 分离编译

分离编译是把一个 C++ 程序拆分成多个独立文件的过程，目的是改善组织结构。程序的各个部分可以分散到若干不同的文件中，这些文件随后被单独编译，再通过链接器*链接*起来，生成最终的、可运行的程序。当做出修改时，只需重新编译那些有改动的文件，其结果随后可以与先前已编译的文件重新链接。在大多数开发环境中，这个过程几乎是无形的，它们会自动重新编译并重新链接这些文件。当开发环境处理好了这些细节后，用户就只剩下在需要的地方进行修改这一项任务了。

分离编译最基础的应用之一出现在编写抽象数据类型时。回想第 21 章，`class` 中有声明部分和定义部分。声明部分包含类的函数和变量，既有公有的也有私有的；而定义部分则是函数定义和大部分实际代码所在的地方。分离编译的过程要求把这两个部分拆分到不同的文件中，每个文件分别编写和维护，之后再一起使用来创建一个可运行的程序。

声明会被放入**接口**或**头文件**中，后者通常以 `.h` 作为后缀。在初学者编写的大多数代码中，每个头文件里只有一个 `class` 声明。要在别处的代码中使用这个 `class`，你应该使用 `#include`，后面跟上用双引号括起来的文件名。下面是一个名为 `student.h` 的接口文件内容的示例。

```cpp
#include <string>
using namespace std;

class student
{
public:
    student();
    int getAge();
    void setAge(int update);
    int getID();
    void setID(int update);
    string getName();
    void setName(string update);
private:
    int age;
    int ID;
    string name;
};
```

要在其他源文件中使用 `student` 类，该文件应包含下面这一行：

```cpp
#include "student.h"
```

`student.h` 两侧的引号告诉编译器在与当前文件相同的目录中查找该头文件。

**实现**文件将包含 `student` 类的所有函数定义。实现文件可以取程序员想要的任何名字，但通常以 `.cpp` 作为后缀。例如，`student` 的实现文件很可能就是 `student.cpp`。

要确保新的实现文件被编译进你的程序，你不需要 `#include` 任何东西。不过，只要该实现文件已被添加到你的项目中，开发环境就会自动编译并链接它。你唯一应该 `#include` 的文件是头文件。

为避免链接器错误，你的文件应该有防护措施，以确保在同一个程序中类和函数不会被声明多次。这些防护措施很简单，并且应该包含在每一个头文件中。例如，我们在文件 `student.h` 的顶部放上下面两行：

```cpp
#ifndef STUDENT_H // STUDENT_H could be anything
#define STUDENT_H // as long as it is unique to this file
```





以下这行代码应放在同一文件的末尾：

```cpp
#endif //STUDENT_H — 关于上方 #ifdef 的提示
```

上述三行代码的作用如下：

- 1. 测试 STUDENT_H 是否已被 #defined（定义），通常是因为该头文件已在其他地方被 #included（包含）。
- 2. 如果尚未被 #defined，则现在将其 #define，并继续编译 #ifndef 和 #endif 之间的代码。
- 3. 关闭 #ifndef 代码块。如果 STUDENT_H 之前已被定义，则跳过本行之后的内容。

下面是一个示例，展示这些代码行与部分实际代码结合后的样子：

```cpp
#ifndef STUDENT_H
#define STUDENT_H

class student
{
    // 类声明，因为这是一个接口文件
};

#endif //STUDENT_H
```

这种预处理器指令的组合将确保 student 类只被定义一次。

### 22.1 复习题

- 1. 什么是头文件？
- 2. C++ 头文件通常使用什么文件扩展名？
- 3. C++ 实现文件通常使用什么文件扩展名？
- 4. 通常将抽象数据类型（ADT）的声明保存在哪个文件中？
- 5. 如何将一个名为 something.h 的头文件包含到名为 main.cpp 的文件中？
- 6. 你是否以同样的方式将实现文件集成到你的项目中？
- 7. 如何防止头文件中的 ADT 和函数被重复声明？

### 22.2 复习答案

- 1. 头文件存储 ADT 的接口
- 2. 头文件以 .h 结尾
- 3. 实现文件以 .cpp 结尾
- 4. 在接口文件中
- 5. 在 main.cpp 中，与其他 #include 语句一起添加 #include "something.h"。
- 6. 不，只要实现文件位于你的项目中，开发环境会自动编译并链接该实现文件。
- 7. 通过在头文件顶部添加类似于以下内容的行来防止重复声明：

```cpp
#ifdef SOMETHING_H
#define SOMETHING_H
```

然后在头文件的末尾添加以下内容：

```cpp
#endif // SOMETHING_H
```

### 22.3 延伸阅读

- http://elm.eeng.dcu.ie/e-ee402/ee402notes/html/ch03s14.html
- http://web-ext-u.aitu.ac.jp/fayolle/teaching/2012/C++/pdf/1-separate_compilation.pdf

# 第 23 章

## STL

标准模板库（STL）提供了一系列超越“基础” C++ 语言所具备的工具。虽然全面讨论 STL 的各项功能远远超出了本书的范围，但有几个库提供了极其重要的功能，你应该对此熟悉。注意：而不是假设每个代码示例顶部都有

```cpp
using namespace std;
```

因此，源自 STL 的每个数据类型、函数或变量都会带有 std:: 前缀。这样可以突出示例中哪些部分来自 STL，哪些部分来自语言本身。

### 23.1 #include <utility> #include <tuple> (C++11)

位于 <utility> 中的 pair 类将两个值关联在一起，这两个值可以是不同类型。C++11 中引入的 tuple 类则将任意数量的值关联在一起，这些值也可以是不同类型。例如，为了将一个学生的识别号码（整数）及其平均绩点（浮点数）关联起来，我们可以编写如下代码：

```cpp
std::pair<int, float> grades = { 11233, 3.81 };
```

我们稍后可以利用 make_pair 函数为 pair 分配不同的值：

```cpp
grades = std::make_pair(123450, 2.79);
```

first 和 second 成员用于提取 pair 的各个组成部分：

```cpp
std::cout << "ID: " << grades.first << " (GPA "
          << grades.second << ")" << std::endl;
// 输出如下：
// ID: 123450 (GPA 2.79)
```

如果我们想要将一组更复杂的值关联在一起，例如学生的姓名、识别号码、平均绩点和专业，我们可以构造以下内容：

```cpp
tuple<std::string, int, float, std::string> ethan =
    { "Ethan Allen", 802802, 3.15, "Engineering" };
```

不幸的是，tuple 类没有 first 或 second 成员。与 pair 对象相比，获取 tuple 的第一个和第二个元素的方式稍微复杂一些：

```cpp
std::cout << std::get<0>(ethan) << "'s major is "
          << std::get<3>(ethan) << std::endl;
// 输出如下：
// Ethan Allen's major is Engineering
```

在下面的代码中，get 函数返回 tuple ethan 的第三个元素（即 GPA）的引用，并将该值设置为 3.99：

```cpp
std::get<2>(ethan) = 3.99;
```

这些类型单独使用时可能并不那么有用，但它们经常与 vector 和 map 等容器类配合使用，这些容器类将在下文描述。

### 23.2 #include <iterator>

迭代器是指向容器对象（如 std::vector、std::map 和 std::array）内元素的对象，并允许遍历这些元素。迭代器的功能列表因容器类而异。虽然迭代器的具体细节有所不同，但大多数迭代器根据可对其执行的操作属于以下类别之一。

#### 23.2.1 前向迭代器

- 可以自增以在容器中向前移动到下一个元素
- 可以像指针变量一样解引用

```cpp
std::array<int, 5> myArray = { 5, 10, 15, 20, 25 };
std::array<int, 5>::iterator myIterator = myArray.begin();
std::array<int, 5>::iterator arrayEnd = myArray.end();

// 演示前向迭代
for (myIterator = myArray.begin();
     myIterator != arrayEnd;
     ++myIterator)
    std::cout << *myIterator << " ";
std::cout << std::endl << "The end!" << std::endl;

// 输出如下：
// 5 10 15 20 25
// The end!
```

#### 23.2.2 双向迭代器

- 具备前向迭代器的所有功能，并且：
- 可以自减以在容器中向后移动到上一个元素

```cpp
std::array<int, 5> myArray = { 5, 10, 15, 20, 25 };
std::array<int, 5>::iterator myIterator = myArray.begin();
std::array<int, 5>::iterator arrayBegin = myArray.begin();

// 演示反向迭代
for (myIterator = myArray.end();
     myIterator != arrayBegin;
     --myIterator)
    std::cout << *myIterator << " ";
std::cout << std::endl << "The beginning!" << std::endl;

// 输出如下：
// 25 20 15 10 5
// The beginning!
```

#### 23.2.3 随机访问迭代器

- 具备双向迭代器的所有功能，并且：
- 可以使用算术运算符一次性向前或向后移动指定数量的元素
- 允许比较迭代器以确定其在容器中的相对位置
- 可以使用数组式访问方式来访问容器中的元素

```cpp
// 创建一个包含 5 个整数的数组
std::array<int, 5> myArray = { 5, 10, 15, 20, 25 };
std::array<int, 5>::iterator myIterator, arrayEnd;
arrayEnd = myArray.end();
myIterator = myArray.begin();

// 演示随机访问
std::cout << myIterator[1] << " " << myIterator[3] << std::endl;

// 演示迭代器比较
if (myIterator < arrayEnd)
    std::cout << "Not at the end of the array yet!"
              << std::endl;

// 演示对迭代器的算术操作
for (myIterator = myArray.begin();
     myIterator != arrayEnd;
     myIterator += 2)
    std::cout << *myIterator << " ";
std::cout << std::endl << "The end!" << std::endl;

// 输出如下：
// 10 20
// Not at the end of the array yet!
// 5 15 25
// The end!
```

### 23.3 #include <vector>

vector 是类似数组的容器，其大小灵活且速度非常快。除了像上面那样使用迭代器外，我们还将 vector 视为类似于数组的对象。

```cpp
// 从 10 个元素开始，所有值均为 98.6
std::vector<float> temperatures(10, 98.6);

// 最后一个元素显示发烧，温度为 103.1 度！
temperatures[9] = 103.1;

for (int i = 0; i < temperatures.size(); i++)
{
    std::cout << "Patient " << i << "'s temperature is "
              << temperatures[i] << std::endl;
}
```

vector 类还提供了成员函数 front() 和 back()，它们分别返回 vector 中第一个元素和最后一个元素的引用。例如：

```cpp
std::cout << "The last patient's temperature is "
          << temperatures.back() << std::endl;
std::cout << "The first patient's temperature is "
          << temperatures.front() << std::endl;
```

不要将 back() 和 front() 函数与 end() 和 begin() 函数混淆。back() 和 front() 函数返回元素的引用，而 end() 和 begin() 返回指向这些元素的迭代器。

### 23.4 #include <map>

此库提供了 STL 中关联容器对象类之一。关联容器与数组的不同之处在于，数组中的元素是通过指示其在内存中位置的数字来引用的：

```cpp
int myArray[10];  // 一个包含十个整数的数组
myArray[0] = -5;  // 将数组中的第一个整数设置为 -5
```

另一方面，关联容器可以使用任何数据类型来引用容器中的元素。例如，你可能会选择使用字符串来引用一组 int 元素，以便根据姓名存储学生年龄列表：

```cpp
std::map<std::string,int> students;
```





![](img/2ce6f85dcc7178c5bc64eefc344b248b_157_0.png)

图 23.1：在 map 对象中配对字符串和整数

您可能希望创建带有初始值的对象：

```cpp
std::map<std::string, int> students =
  { {"John", 19},
    {"Max", 19},
    {"Christine", 20},
    {"Maria", 18} };
```

此代码生成的结构如图 23.1 所示。通过将这些名字和年龄配对，我们现在可以使用名字获取年龄。

```cpp
string name = "Christine";
std::cout << name << " is " << students[name]
          << " years old." << std::endl;

// 此代码打印：
// Christine is 20 years old.
```

也可以以以下方式添加新学生：

```cpp
students["June"] = 18;
students["Omar"] = 19;
```

map 类型的对象可以被迭代，在 C++11 中，其内容可以在基于范围的 for 循环中打印，正如我们这里简要演示的那样。std::map<std::string, int> 中的每个项都是 std::pair<std::string, int> 类型。

```cpp
for (auto& item : students) {
    std::cout << item.first << " is " << item.second << " years old." << std::endl;
}

// 此代码打印：
// John is 19 years old
// Max is 19 years old
// Christine is 20 years old
// Maria is 18 years old
// June is 18 years old
// Omar is 19 years old
```

### 23.5 延伸阅读

- http://en.wikipedia.org/wiki/Standard_Template_Library
- http://www.cplusplus.com/reference/stl/

# 索引

- 无返回值的函数，81
- 抽象数据类型，123
- 访问器，126
- 赋值运算符，5, 11
- 块注释，33
- 强制转换，43
- 类，107
- 系数，40
- 类型转换，43
- 构造函数，126, 128
- 计数控制，65
- 悬挂指针，120
- 数据类型，39
- 声明，4
- 解引用运算符，111
- 点运算符，107, 124
- 结束条件，61
- 事件控制，65
- 指数，40
- 提取运算符，21, 105
- 文件输入/输出，103
- 浮点类型，39
- 函数体，80
- 函数调用，79
- 函数声明，78
- 函数定义，79
- 函数头部，80
- 头文件，133
- 标识符，4
- 实现，134
- 初始化，5
- 输入流，103
- 插入运算符，15, 106
- 接口，133
- 迭代，61
- 链接，133
- 局部变量，83
- 循环，61
- l值，11
- 成员函数，107
- 内存泄漏，119
- 多行注释，33
- 变体器，126
- 窄化转换，43
- 空字符，72
- 空终止符，73
- 对象，107
- 面向对象编程语言，123
- 输出流，103
- 参数，78
- 路径，104
- 后测试循环，63
- 预定义函数，81
- 前测试循环，61
- 程序员定义函数，81
- 原型，78
- 引用运算符，111
- 返回类型，78
- r值，12
- 作用域解析运算符，126
- 尾数，40
- 单行注释，33
- 流，103
- 字符串，55
- 语法，4
- 宽化转换，42

