

## 使用注释

虽然注释在构成游戏、应用程序甚至整个操作系统的众多代码行中可能看起来是一个次要元素，但实际上它们可能是最重要的因素之一。

### 注释的重要性

代码中的注释基本上是人类可读的描述，详细说明代码在特定点正在做什么。它们听起来可能不太重要，但没有注释的代码是编程中许多令人沮丧的领域之一，无论你是专业人士还是初学者。

简而言之，所有代码都应该以有效描述一行、一节或单个元素的目的的方式进行注释。你应该养成尽可能多地注释的习惯，想象一下，一个对编程一无所知的人可以拿起你的代码，仅通过阅读你的注释就理解它将要做什么。

在专业环境中，注释对代码的成功以及最终公司的成功至关重要。在一个组织中，许多程序员与工程师、其他开发人员、硬件分析师等一起在团队中工作。如果你是为公司编写定制软件的团队的一员，那么当出问题时，你的注释可以帮助节省大量时间，另一名团队成员可以接手并跟踪线索以定位问题。

设身处地地想，你的工作是找出程序哪里出了问题。该程序包含超过800,000行代码，分布在多个不同的模块中。你很快就会意识到，需要原始程序员以良好注释的形式提供一点帮助。

![](img/e4c13757d4e90165bf028d9da386af01_109_0.png)

最好的注释总是简洁明了，并逻辑地关联代码，详细说明程序到达这一行或这一节时会发生什么。你不需要对每一行都加注释。例如：if x==0 这种情况不需要你注释“如果x等于零，则执行某事”，这对读者来说是显而易见的。但是，如果x等于零会对用户的程序产生重大影响，例如，他们已经没有生命值了，那么这当然需要加注释。

即使代码是你自己的，你也应该像要公开与他人分享一样编写注释。这样，你可以回到该代码，并始终理解你做了什么、哪里出错了，或者哪里表现出色。

注释是良好的实践，一旦你了解在需要的地方如何添加注释，你很快就会像本能一样去做。

```
DEFB	26h, 30h, 32h, 26h, 30h, 32h, 0, 0, 32h, 72h, 73h, 32h, 72h, 73h, 32h
DEFB	60h, 61h, 32h, 4Ch, 4Dh, 32h, 4Ch, 99h, 32h, 4Ch, 4Dh, 32h, 4Ch, 4Dh
DEFB	32h, 4Ch, 99h, 32h, 5Bh, 5Ch, 32h, 5Bh, 57h, 32h, 33h, 0CDh, 32h, 33h
DEFB	34h, 32h, 33h, 34h, 32h, 33h, 0CDh, 32h, 40h, 41h, 32h, 66h, 67h, 64h
DEFB	66h, 67h, 32h, 72h, 73h, 64h, 4Ch, 4Dh, 32h, 56h, 57h, 52h, 60h, 0CBh
DEFB	19h, 80h, 0, 19h, 80h, 81h, 32h, 80h, 0CBh, 0FFh

T858C:
DEFB	80h, 72h, 66h, 60h, 56h, 66h, 56h, 56h, 51h, 60h, 51h, 51h, 56h, 66h
DEFB	56h, 56h, 80h, 72h, 66h, 60h, 56h, 66h, 56h, 56h, 51h, 60h, 51h, 51h
DEFB	56h, 56h, 56h, 56h, 80h, 72h, 66h, 60h, 56h, 66h, 56h, 56h, 51h, 60h
DEFB	51h, 51h, 56h, 66h, 56h, 56h, 80h, 72h, 66h, 60h, 56h, 66h, 56h, 40h
DEFB	56h, 66h, 80h, 60h, 66h, 56h, 56h, 56h, 56h

;	Game restart point
;
START:	XOR	A
	LD	(SHEET), A
	LD	(KEMP), A
	LD	(DEMO), A
	LD	(8845B), A
	LD	(854B), A	;Initial lives count
	LD	(NOMEN), A
	LD	HL, T45SC
	SET	0, (HL)
	LD	HL, SCREEN
	LD	DE, SCREEN+1
	LD	BC, 17FFh	;Clear screen image
	LD	(HL), 0
	LDIR
	LD	HL, 0A000h	;Title screen bitmap
	LD	DE, SCREEN
	LD	BC, 4096
	LDIR
	LD	HL, SCREEN + 800h + 1*32 + 29
	LD	DE, MANDAT+64
	LD	C, 0
	CALL	DRWFIX
	LD	HL, 0FC00h	;Attributes for the last room
	LD	DE, ATTR	;(top third)
	LD	BC, 256
	LDIR
	LD	HL, 09E00h	;Attributes for title screen
	LD	BC, 512	;(bottom two-thirds)
	LDIR
	LD	BC, 31
	XOR	A

R8621:
IN	E, (C)
OR	E
DJNZ	R8621	;$-03
AND	20h
JR	NZ, R862F	;+$07
LD	A, 1
LD	(KEMP), A

R862F:
LD	IY, T846E
CALL	C92DC
JP	NZ, 18684
XOR	A
LD	(EUGHST), A
```

## C++ 注释

在C++中，注释涉及使用双正斜杠'/'，或正斜杠和星号'/*'。你已经看过一些简短的示例，但这就是它们的工作方式。

### 步骤 1

以Hello World代码为例，你可以使用双正斜杠轻松注释代码的不同部分：

```
//My first C++ program
cout << "Hello, world!\n";
```

![](img/e4c13757d4e90165bf028d9da386af01_110_0.png)

### 步骤 4

注释时要小心，尤其是块注释。很容易忘记添加结束星号和正斜杠，从而使注释块内的任何代码失效。

![](img/e4c13757d4e90165bf028d9da386af01_110_1.png)

### 步骤 2

不过，你也可以在代码行末尾添加注释，以更好地描述正在发生的事情：

```
cout << "Hello, world!\n"; //This line outputs the words 'Hello, world!'. The \n denotes a new line.
```

注意，你不必在注释末尾加分号。这是因为它是编译器会忽略的代码行。

![](img/e4c13757d4e90165bf028d9da386af01_110_2.png)

### 步骤 5

显然，如果你尝试构建和执行代码，它会报错，抱怨缺少结束代码块的花括号'}'。如果你犯过几次这个错误，那么回去修正会很费时。幸运的是，Code::Blocks中的颜色编码有助于区分注释和代码。

![](img/e4c13757d4e90165bf028d9da386af01_110_3.png)

### 步骤 3

你可以使用正斜杠和星号来注释掉多行：

```
/* This comment can
cover several lines
without the need to add more slashes */
```

只需记住用相反的星号和正斜杠结束块注释。

![](img/e4c13757d4e90165bf028d9da386af01_110_4.png)

### 步骤 6

如果你使用块注释，在C++中最好在注释块的每一行新行上添加一个星号。这也有助于你在继续编写代码之前记住关闭注释块：

```
/* This comment can
* cover several lines
* without the need to add more slashes */
```

![](img/e4c13757d4e90165bf028d9da386af01_110_5.png)

## 变量

使用C++时，变量与Python略有不同。在Python中，你可以简单地说明‘a’等于10，然后变量就被赋值了。然而，在C++中，变量在使用前必须声明其类型。

### 变量声明

你可以通过代码中的语句声明C++变量。你可以声明几种不同类型的变量。其工作原理如下。

### 步骤 1

打开一个新的空白C++文件，输入通常的代码头：

```cpp
#include <iostream>
using namespace std;
int main()
{
}
```

![](img/e4c13757d4e90165bf028d9da386af01_111_0.png)

### 步骤 3

你可以构建和运行代码，但它除了将值10和5存储到整数a和b之外，不会做太多事情。要输出变量的内容，请添加：

```cpp
cout << a;
cout << "\n";
cout << b;
```

cout << "\n"; 部分只是在10和5的输出之间放置一个新行。

![](img/e4c13757d4e90165bf028d9da386af01_111_1.png)

### 步骤 2

先从简单开始，创建两个变量a和b，一个值为10，另一个值为5。你可以使用数据类型int来声明这些变量。在花括号内，输入：

```cpp
int a;
int b;
a = 10;
b = 5;
```

![](img/e4c13757d4e90165bf028d9da386af01_111_2.png)

### 步骤 4

当然，你可以声明一个新变量，将其命名为result，并输出一些简单的算术：

```cpp
int result;
result = a + b;
cout << result;
```

按照屏幕截图将上述内容插入代码中。

![](img/e4c13757d4e90165bf028d9da386af01_111_3.png)

### 步骤 5

你可以在声明变量的同时为其赋值。你输入的代码可以如下所示：

```
int a = 10;
int b = 5;
int result = a + b;
cout << result;
```

![](img/e4c13757d4e90165bf028d9da386af01_112_0.png)

### 步骤 8

上一步创建了变量StartLives，它是一个全局变量。例如，在游戏中，玩家的生命值会根据表现好坏而增加或减少。当玩家重新开始游戏时，StartLives会恢复到默认状态：3。这里我们分配了3条生命，然后减去1，还剩下2条生命。

![](img/e4c13757d4e90165bf028d9da386af01_112_1.png)

### 步骤 6

特定于C++，你还可以使用以下方法在声明变量时立即为其赋值：

```
int a (10);
int b (5);
```

然后，从C++ 2011标准开始，使用花括号：

```
int result {a+b};
```

![](img/e4c13757d4e90165bf028d9da386af01_112_2.png)

### 步骤 9

现代C++编译器比大多数程序员所认为的要智能得多。虽然有许多可为变量声明的数据类型，但你实际上可以使用auto功能：

```
#include <iostream>
using namespace std;
auto pi = 3.141593;
```

```
int main()
{
    double area, radius = 1.5;
    area = pi * radius * radius;
    cout << area;
}
```

![](img/e4c13757d4e90165bf028d9da386af01_112_3.png)

### 步骤 7

你可以创建全局变量，即在任何函数外部声明并在整个代码中任何函数内使用的变量。你迄今使用的是局部变量：在函数内使用的变量。例如：

```
#include <iostream>
using namespace std;
int StartLives = 3;
int main ()
{
    startLives = StartLives - 1;
    cout << StartLives;
}
```

![](img/e4c13757d4e90165bf028d9da386af01_112_4.png)

### 步骤 10

这里有几个新元素：首先，除非你进入Settings > Compiler并勾选标记为'Have G++ follow the C++11 ISO C++ Language Standard [-std=c++]'的框，否则auto不会起作用。然后，新数据类型double，即双精度浮点值。启用C++11，然后构建和运行代码。结果应为7.06858。

![](img/e4c13757d4e90165bf028d9da386af01_112_5.png)

