

## Chapter 1

- 1.1 因为计算机可以被编程来执行许多不同的任务

- 1.2 中央处理器（CPU）、主内存（RAM）、二级存储设备、输入设备和输出设备

- 1.3 算术逻辑单元（ALU）和控制单元

- 1.4 取指：CPU 的控制单元从主内存中获取程序的下一条指令。
  译码：控制单元对指令进行译码，指令以数字形式编码。会产生一个电信号。
  执行：信号被路由到计算机的相应组件，导致设备执行操作。

- 1.5 内存地址是分配给内存中每个存储位置的唯一编号。其目的是允许定位存储在 RAM 中的数据。

- 1.6 程序指令和数据在程序运行时存储在主内存中。主内存是易失性的，当计算机断电时会丢失其内容。二级存储可以长时间保存数据——即使计算机没有电源。

- 1.7 操作系统和应用软件

- 1.8 操作系统

- 1.9 实用程序

- 1.10 应用软件或应用程序

- 1.11 执行任务或解决问题的一组明确定义的步骤

- 1.12 为了简化编程任务。程序可以用编程语言编写，然后转换为机器语言。

- 1.13 低级语言接近计算机的级别，类似于系统的数字机器语言。高级语言更接近人类可读性的级别，类似于自然语言。

- 1.14 程序可以在一种类型的计算机上编写，在另一种类型的计算机上运行

- 1.15 预处理器读取源文件，查找以 # 符号开头的命令。这些命令会导致预处理器以某种方式修改源文件。编译器将每条源代码指令翻译成相应的机器语言指令并创建目标文件。链接器将目标文件与必要的库例程组合以创建可执行文件。

- 1.16 源文件：包含程序员编写的程序语句。
  目标文件：包含编译器生成的机器语言指令。
  可执行文件：包含准备在计算机上运行的代码。包括目标文件中的机器语言和库例程中的必要代码。

- 1.17 一个包含文本编辑器、编译器、调试器和其他实用程序的编程环境，集成在一个包中

- 1.18 关键字具有特殊用途，并定义为编程语言的一部分。程序员定义的符号是由程序员定义的单词或名称。

- 1.19 运算符对一个或多个操作数执行操作。标点符号标记语句的开始或结束，或分隔列表中的项目。

- 1.20 行是程序主体中出现的单行。语句是导致计算机执行操作的完整指令。它可以写在 1 行或多行上。

- 1.21 因为它们的内容在程序运行时可能会更改。

- 1.22 它被新值覆盖。旧值“丢失”。

- 1.23 变量必须在声明中定义。

- 1.24 输入、处理和输出

- 1.25 程序的目的、要输入的信息、要进行的处理以及所需的输出。

- 1.26 想象程序运行时计算机屏幕的样子。这有助于定义输入和输出。

- 1.27 以层次结构描绘程序逻辑步骤的图表

- 1.28 一种介于人类语言和编程语言之间的“语言”，用于表达算法。

- 1.29 高级伪代码只列出程序必须执行的步骤。详细伪代码显示创建程序所需的变量、逻辑和计算。

- 1.30 它将每条源代码语句翻译成相应的机器语言语句。

- 1.31 导致程序产生错误结果的错误。当程序员希望程序做的事情与代码实际指示程序做的事情不匹配时，就会发生逻辑错误。

- 1.32 程序运行时发生的错误，此时系统被要求执行无法执行的操作。

- 1.33 程序员从头到尾逐条执行程序中的每条语句。记录变量的内容，并绘制屏幕输出。

## Chapter 2

```cpp
// A crazy mixed up program
#include <iostream>
using namespace std;

int main()
{
    cout << "In 1492 Columbus sailed the ocean blue.";
    return 0;
}
```

```cpp
// Insert current date here
#include <iostream>
using namespace std;

int main()
{
    cout << "Teresa Jones";
    return 0;
}
```

```cpp
cout << "red \\n" << "blue \\n" << "yellow \\n" << "green";
```

沃尔夫冈的作品包括以下内容：
土耳其进行曲
以及 G 小调第 40 号交响曲。

```cpp
#include <iostream>
using namespace std;

int main()
{
    cout << "Teresa Jones\\n";
    cout << "127 West 423rd Street\\n";
    cout << "San Antonio, TX  78204\\n";
    cout << "555-475-1212\\n";
    return 0;
}
```

只有语句 a 是合法的。赋值语句的左侧必须是变量，而不是字面量。

变量：little 和 big
字面量：2, 2000, "The little number is ", "The big number is", 0

小数字是 2
大数字是 2000

值是 number

99bottles：变量名不能以数字开头。
r&d：变量名只能使用字母、数字和下划线。

不。变量名区分大小写。

- 2.12 A) short 或 unsigned short
  B) int
  C) 它们使用相同的内存量。

- 2.13 unsigned short、unsigned int 和 unsigned long

- 2.14 int apples 20;

- 2.15 int xCoord = 2, yCoord = -4, zCoord = 6;

- 2.16 6.31E17

- 2.17 3

```cpp
#include <iostream>
using namespace std;

int main()
{
   int age;
   double weight;

   age = 26;
   weight = 168.5;
   cout << "My age is " << age << "and my weight is " << weight;
   cout << weight << " pounds.\n";
   return 0;
}
```

- 2.19 67, 70, 87

- 2.20 'B'

- 2.21 1 字节, 2 字节, 6 字节, 1 字节

- 2.22 字符串字面量“z”正在存储到字符变量 letter 中。

- 2.23 string

```cpp
// Substitute your name, address, and phone
// number for those shown in this program.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   string name, address, phone;
   name = "George Davis";
   address = "179 Ravenwood Lane";
   phone = "555-6767";
   cout << name << endl;
   cout << address << endl;
   cout << phone << endl;
   return 0;
}
```

- 2.25 无效。= 运算符左侧的值必须是左值，例如变量名。

- 2.26 变量 `critter` 在声明之前被赋值。可以通过将语句 `critter = 62.7;` 移到变量声明后面的一行来更正程序。

- 2.27 11, 5, 24, 2

- 2.28 整数除法。将显示值 5。

## Chapter 3

- 3.1 iostream

- 3.2 流提取运算符

- 3.3 控制台（或键盘）

- 3.4 真

- 3.5 3

- 3.6 `cin >> miles >> feet >> inches;`

- 3.7 包含一个或多个 `cout` 语句，说明用户应输入哪些值。

- 3.8
```cpp
#include <iostream>
using namespace std;

int main()
{
    double pounds, kilograms;

    cout << "Enter your weight in pounds: ";
    cin >> pounds;
    // The following line does the conversion.
    kilograms = pounds / 2.2;
    cout << "Your weight in kilograms is ";
    cout << kilograms << endl;
    return 0;
}
```

- 3.9 A) *
  B) 相同
  C) 相同

- 3.10 值
  21
  2
  31
  5
  24
  2
  69
  0
  30

```cpp
3.11 y = 6 * x;
a = 2 * b + 4 * c;
y = x * x * x;	or y = pow(x, 3);
g = (x + 2) / (z * z);	or g = (x + 2) / pow(z, 2);
y = (x * x) / (z * z);	or y = pow(x, 2) / pow (z, 2);
```

| 如果用户输入... | 程序显示... |
|---|---|
| 2 | 6 |
| 5 | 27 |
| 4.3 | 20.49 |
| 6 | 38 |

- 3.13
```cpp
#include <iostream>
#include <cmath>
using namespace std;

int main()
{
    double volume, radius, height;
    cout << "This program will tell you the volume of\n";
    cout << "a cylinder-shaped fuel tank.\n";
    cout << "How tall is the tank? ";
    cin >> height;
    cout << "What is the radius of the tank? ";
    cin >> radius;
    volume = 3.14159 * pow(radius, 2.0) * height;
    cout << "The volume of the tank is " << volume << endl;
    return 0;
}
```

- A) 2
- B) 17.0
- C) 2.0
- D) 2.4
- E) 2.4
- F) 2.4
- G) 4
- H) 27
- I) 30
- J) 27.0

大写字母的 ASCII 值为 65 - 90
小写字母的 ASCII 值为 97 - 122
输入一个字母，我会告诉你它的 ASCII 代码：B
B 的 ASCII 代码是 66

- 9
- 9.5
- 9

```cpp
const double E = 2.71828;
const double MIN_PER_YEAR = 5.256E5;
const double GRAV_ACC_FT_PER_SEC = 32.2;
const double GRAV_ACC_M_PER_SEC = 9.8;
const int METERS_PER_MILE = 1609;
```

