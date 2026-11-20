

## Python 初学者常见错误

Python 是一门相对容易上手的语言，初学者有充足的空间找到编程的感觉。然而，与其他任何编程语言一样，很容易犯一些会导致代码无法运行的常见错误。

### DEF 初学者(MISTAKES=10)

以下是大多数初学者容易犯的十个常见 Python 编程错误。能够识别这些错误将为你未来省去许多麻烦。

### 版本

这增加了初学者进入编程时已经面临的困惑，Python 有两个可供下载和使用的活跃语言版本。有 Python 2.7.x 版本和 Python 3.6.x 版本。3.6.x 版本是最新的，也是我们推荐开始学习的版本。但是，2.7.x 版本的代码并不总是与 3.6.x 版本的代码兼容，反之亦然。

![](img/e4c13757d4e90165bf028d9da386af01_159_0.png)

### 缩进、制表符和空格

Python 在显示代码时使用精确的缩进。缩进表示该部分的代码是上一条语句的一部分，而不是与代码的其他部分相关联的内容。使用四个空格来创建缩进，而不是 Tab 键。

```
MOVESPEED = 11
MOVE = 1
SHOOT = 15

# set up counting
score = 0

# set up font
font = pygame.font.SysFont('calibri', 50)

def makelayer():
    player = pygame.Rect(370, 635, 60, 25)
    return player

def maininvaders(invaders):
    y = 0
    for i in invaders:
        i = 0
        for j in range(11):
            invader = pygame.Rect(75+x, 75+y, 50, 20)
            i.append(invader)
            x += 60
        y += 60
    return invaders

def makewalls(walls):
    wall1 = pygame.Rect(60, 520, 120, 30)
    wall2 = pygame.Rect(246, 520, 120, 30)
    wall3 = pygame.Rect(432, 520, 120, 30)
    wall4 = pygame.Rect(618, 520, 120, 30)
    walls = [wall1, wall2, wall3, wall4]
```

### 互联网

每个程序员都曾在某个时候上网复制一些代码插入到自己的程序中。使用他人代码本身没有问题，但在盲目地在自己的电脑上运行之前，你需要知道代码是如何工作的以及它的作用是什么。

![](img/e4c13757d4e90165bf028d9da386af01_159_1.png)

### 注释

我们再次提到注释。它是编程中一个非常重要的因素，即使你是唯一会查看代码的人，你也需要添加注释来说明发生了什么。这是丢失生命的函数吗？写个注释来帮助你，或任何其他人，了解发生了什么。

```
# set up pygame
pygame.init()
mainClock = pygame.time.Clock()

# set up the window
width = 800
height = 700
screen = pygame.display.set_mode((width, height), 0, 32)
pygame.display.set_caption('caption')

# set up movement variables
moveLeft = False
moveRight = False
moveUp = False
moveDown = False

# set up direction variables
DOWNLEFT = 1
DOWNRIGHT = 3
```

### 计数循环

请记住，在 Python 中，循环不会计算 range 中指定的最后一个数字。因此，如果你希望循环从 1 计数到 10，则需要使用：

```
n = list(range(1, 11))
```

这将返回 1 到 10。

![](img/e4c13757d4e90165bf028d9da386af01_160_0.png)

### 冒号

初学者常忘在结构化语句末尾添加冒号，例如：

```
class Hangman:
def guess(self, letter):
```

诸如此类。冒号是分隔代码的标志，并创建后续代码所属的缩进。

![](img/e4c13757d4e90165bf028d9da386af01_160_1.png)

### 区分大小写

Python 是一种区分大小写的编程语言，因此你需要检查分配的任何变量。例如，Lives=10 是一个与 lives=10 不同的变量，在代码中调用错误的变量可能会导致意外结果。

![](img/e4c13757d4e90165bf028d9da386af01_160_2.png)

### 运算符

使用错误的运算符也是常见的错误。例如，在对两个值进行比较时，你需要使用相等运算符（双等号，==）。使用单个等号（=）是赋值运算符，它将值赋给变量（例如，lives=10）。

![](img/e4c13757d4e90165bf028d9da386af01_160_3.png)

### 括号

每个人都会忘记在语句末尾添加应该加上的那个额外括号。Python 依赖于程序中闭合括号与打开括号数量相等，因此代码中的任何错误都可能是由于你忘记数括号造成的；包括方括号。

![](img/e4c13757d4e90165bf028d9da386af01_160_4.png)

### 操作系统

为多个平台编写代码很困难，尤其是当你开始使用操作系统的外部命令时。例如，如果你的代码需要清除屏幕，那么在 Windows 上你会使用 cls，而在 Linux 上你需要使用 clear。你需要通过捕获错误并发出替代命令来解决这个问题。

![](img/e4c13757d4e90165bf028d9da386af01_160_5.png)

## C++ 初学者常见错误

C++ 开发者可能会遇到许多陷阱，尤其是因为这是一门更复杂且往往难以掌握的语言。初学者需要一步步学习 C++，并在继续之前消化所学内容。

### VOID(C++, 错误)

诚然，不仅仅是 C++ 初学者会犯我们在这些页面上概述的那种错误，即使是经验丰富的程序员也难免偶尔出错。以下是一些应尽量避免的常见问题。

### 未声明的标识符

一个常见的 C++ 错误，坦白说也是大多数编程语言的常见错误，就是当你尝试输出一个不存在的变量时。在屏幕上显示 x 的值没问题，但前提是你已经告诉编译器 x 的初始值是什么。

![](img/e4c13757d4e90165bf028d9da386af01_161_0.png)

### STD 命名空间

引用标准库在初学者的代码中很常见，但如果你漏掉了语句中的 std:: 元素，代码在编译时会出错。你可以通过添加来解决这个问题：

```
using namespace std;
```

放在 #include 部分下方，之后就可以直接使用 cout、cin 等等。

![](img/e4c13757d4e90165bf028d9da386af01_161_1.png)

### 分号

请记住，C++ 程序的每一行都必须以分号结尾。如果没有，编译器会将缺少分号的行与下一行带有分号的行视为同一行。这在尝试编译时会造成各种问题，所以不要忘记分号。

![](img/e4c13757d4e90165bf028d9da386af01_161_2.png)

### GCC 或 G++

如果你在 Linux 上编译，无疑会遇到 gcc 和 g++。简而言之，gcc 是 GNU 编译器集合（或曾经被称为 GNU C 编译器），而 g++ 是编译器的 GNU ++（C++ 版本）。如果你在编译 C++，则需要使用 g++，因为会使用不正确的编译器驱动程序。

![](img/e4c13757d4e90165bf028d9da386af01_161_3.png)

### 注释（再次）

确实，从不在代码中添加注释的错误又回来了。正如我们之前所抱怨的，代码中缺乏可读的标识符使得回顾代码的工作原理变得非常困难，无论是对你自己还是对他人。多使用注释。

```
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main()
{
	vector<double> v;
	double d;
	while((cin>>d) v.push_back(d); // read elements
	if (!cin.eof()) // check if input failed
		cerr << "Format error\n"; // error return
		return 1;
	}
	cout << "read " << v.size() << " elements\n";
	reverse(v.begin(),v.end());
	cout << "elements in reverse order\n";
	for (int i = 0; i<v.size(); ++i) cout << v[i] << '\n';
	return 0; // success return
}
```

### 引号

缺少引号是各级用户都容易犯的错误。请记住，引号需要将字符串以及任何将输出到屏幕或文件的内容括起来，例如。大多数编译器错误都是由于代码中缺少引号造成的。

![](img/e4c13757d4e90165bf028d9da386af01_162_0.png)

### 额外分号

虽然每行 C++ 代码末尾都需要分号，但这条规则也有例外。分号需要位于每个完整语句的末尾，但有些代码行不是完整语句。例如：

- #include
- if 语句
- switch 语句

如果听起来令人困惑，不用担心，编译器会告诉你哪里出错了。

```
// Program to print positive number entered by the user
// If user enters negative number, it is skipped

#include <iostream>
using namespace std;

int main()
{
	int number;
	cout << "Enter an integer: ";
	cin >> number;

	// checks if the number is positive
	if ( number > 0)
	{
		cout << "You entered a positive integer: " << number << endl;
	}

	cout << "This statement is always executed.";
	return 0;
}
```

### 过多的花括号

花括号，或称花括号，是代码块周围的开始和结束标记。因此，每个 { 都必须有一个 }。在编写代码时，很容易漏掉或多写其中一个对应的花括号；通常是在文本编辑器中编写时，因为 IDE 会自动为你添加它们。

```
#include <iostream>
using namespace std;

int main()
{
	int x;
	string mystring = "This is a string!\n";
	cout << "What's the value of x? ";
	cin >> x;
	cout << x;
	{
		cout << "\\n\\n";
		cout << mystring;
	}
}
```

### 初始化变量

在 C++ 中，变量默认不会初始化为零。这意味着如果你创建一个名为 x 的变量，它可能会被赋予 0 到 18,446,744,073,709,551,616 之间的随机数，这在方程中使用可能会很困难。创建变量时，先给它赋值为零：x=0。

```
#include <iostream>
using namespace std;

int main()
{
	int x;
	x=0;
	cout << x;
}
```

### A.OUT

在 Linux 上编译时的一个常见错误是编译后忘记为 C++ 代码命名。在终端中编译时，你输入：

```
g++ code.cpp
```

这会编译 code.cpp 文件中的代码并创建一个可以通过 ./a.out 执行的 a.out 文件。但是，如果 a.out 中已经有代码，它会被覆盖。使用：

```
g++ code.cpp -o nameofprogram
```

![](img/e4c13757d4e90165bf028d9da386af01_162_1.png)

