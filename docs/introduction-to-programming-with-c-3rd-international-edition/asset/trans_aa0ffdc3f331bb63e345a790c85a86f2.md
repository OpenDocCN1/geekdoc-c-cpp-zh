

```cpp
cin >> radius;
// Step 2: Compute area
double area = radius * radius * 3.14159;
// Step 3: Display the area
cout << "The area is " << area << endl;
return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_57_0.png)

![](img/ee1edca5e149dc7b6a059a942086b278_57_1.png)

第 8 行向控制台显示字符串 "Enter a radius: "。这被称为提示，因为它指导用户输入内容。当程序期望从键盘获取输入时，应始终告诉用户输入什么。

第 9 行使用 cin 对象从键盘读取一个值。

![](img/ee1edca5e149dc7b6a059a942086b278_57_2.png)

注意：cin（发音为 see-in）代表控制台输入。>> 符号，称为流提取运算符，将输入赋值给变量。如示例运行所示，程序显示提示消息 "Enter a radius: "，然后用户输入数字 2，该数字被赋值给变量 radius。cin 对象会导致程序等待，直到在键盘上输入数据并按下 Enter 键。C++ 会自动将从键盘读取的数据转换为变量的数据类型。

> **注意**
> >> 运算符与 << 运算符相反。>> 表示数据从 cin 流向变量。<< 表示数据从变量或字符串流向 cout。你可以将流提取运算符 >> 视为指向变量的箭头，将流插入运算符 << 视为指向 cout 的箭头，如下所示：

```
cin >> variable; // cin -> variable;
cout << "Welcome "; // cout <- "Welcome";
```

可以使用单个语句读取多个输入。例如，以下语句将三个值读入变量 x1、x2 和 x3：

![](img/ee1edca5e149dc7b6a059a942086b278_58_0.png)

### 清单 2.3 ComputeAverage.cpp

```
#include <iostream>
using namespace std;

int main()
{ // Prompt the user to enter three numbers
  double number1, number2, number3;
  cout << "Enter three numbers: ";
  cin >> number1 >> number2 >> number3;

  // Compute average
  double average = (number1 + number2 + number3) / 3;

  // Display result
  cout << "The average of " << number1 << " " << number2
       << " " << number3 << " is " << average << endl;

  return 0;
}
```

![](img/ee1edca5e149dc7b6a059a942086b278_58_1.png)

![](img/ee1edca5e149dc7b6a059a942086b278_58_2.png)

第 8 行提示用户输入三个数字。第 9 行读取这些数字。你可以输入三个由空格分隔的数字，然后按 Enter 键，或者每输入一个数字后按 Enter 键，如本程序的示例运行所示。

> **注意**
> 本书早期章节中的大多数程序都执行三个步骤：输入、处理和输出，称为 IPO。输入是接收用户的输入，处理是使用输入生成结果，输出是显示结果。

2.2 如何编写语句以让用户从键盘输入一个整数和一个 double 值？

2.3 如果在执行以下代码时输入 2 2.5，输出是什么？

```
double width;
double height;
cin >> width >> height;
cout << width * height;
```

## 2.4 标识符

标识符是标识程序中变量和函数等元素的名称。

如清单 2.3 所示，main、number1、number2、number3 等是程序中出现的事物的名称。在编程术语中，这些名称称为标识符。所有标识符都必须遵守以下规则：

- 标识符是由字母、数字和下划线 (_) 组成的字符序列。
- 标识符必须以字母或下划线开头；不能以数字开头。
- 标识符不能是保留字。（有关保留字列表，请参见附录 A，“C++ 关键字”。）
- 标识符可以是任意长度，但你的 C++ 编译器可能会施加限制。使用 31 个字符或更少的标识符以确保可移植性。

例如，area 和 radius 是合法标识符，而 2A 和 d+4 是非法标识符，因为它们不遵循规则。编译器会检测非法标识符并报告语法错误。

> **注意**
> 由于 C++ 区分大小写。area、Area 和 AREA 都是不同的标识符。

> **提示**
> 标识符用于为程序中的变量、函数和其他事物命名。描述性标识符使程序易于阅读。避免为标识符使用缩写——使用完整的标识符更具描述性。例如，numberOfStudents 优于 numStuds、numOfStuds 或 numOfStudents。本文中我们为计算面积使用描述性名称。但是，为了简洁起见，我们偶尔会在代码片段中使用 i、j、k、x 和 y 等变量名。这些名称也为代码片段提供了一种通用风格。

2.4 以下哪些标识符是有效的？哪些是 C++ 关键字？

- miles, Test, ++, --, a, 4$R, $4, #44, apps
- main, double, int, x, y, radius

## 2.5 变量

变量用于表示程序中可能更改的值。

如前几节所示的程序，变量用于存储稍后在程序中使用的值。它们被称为变量是因为它们的值可以更改。

在清单 2.2 的程序中，`radius` 和 `area` 是双精度浮点类型的变量。你可以将任何数值赋给 `radius` 和 `area`，并且 `radius` 和 `area` 的值可以重新赋值。例如，在以下代码中，`radius` 最初为 `1.0`（第 2 行），然后更改为 `2.0`（第 7 行），area 设置为 `3.14159`（第 3 行），然后重置为 `12.56636`（第 8 行）。

```
1 // Compute the first area
2 radius = 1.0;
3 area = radius * radius * 3.14159;
4 cout << "The area is " << area << " for radius " << radius;
5
6 // Compute the second area
7 radius = 2.0;
8 area = radius * radius * 3.14159;
9 cout << "The area is " << area << " for radius " << radius;
```

变量用于表示某种类型的数据。要使用变量，你需要通过告诉编译器其名称以及它可以存储的数据类型来声明它。变量声明告诉编译器根据其数据类型为变量分配适当的内存空间。声明变量的语法是

```
datatype variableName;
```

以下是一些变量声明示例：

```
int count;    // Declare count to be an integer variable
double radius; // Declare radius to be a double variable
double interestRate; // Declare interestRate to be a double variable
```

这些示例使用了数据类型 `int` 和 `double`。稍后你将了解其他数据类型，例如 `short`、`long`、`float`、`char` 和 `bool`。

如果变量是同一类型，可以一起声明，如下所示：

```
datatype variable1, variable2, ..., variablen;
```

变量之间用逗号分隔。例如，

```
int i, j, k; // Declare i, j, and k as int variables
```

> **注意**
> 我们说“声明变量”，而不是“定义变量”。这里做了一个微妙的区别。定义定义所定义项是什么，但声明通常涉及为所声明项分配内存以存储数据。

> **注意**
> 按惯例，变量名使用小写。如果名称由多个单词组成，则将它们全部连接起来，并将除第一个单词外的每个单词的首字母大写。变量示例为 `radius` 和 `interestRate`。

变量通常有初始值。你可以在一步中声明变量并对其初始化。例如，考虑以下代码：

```
int count = 1;
```

这相当于以下两条语句：

```
int count;
count = 1;
```

你还可以使用简写来一起声明和初始化同一类型的变量。例如，

```
int i = 1, j = 2;
```

注意 C++ 允许声明和初始化变量的替代语法，如以下示例所示：

```
int i(1), j(2);
```

这相当于

```
int i = 1, j = 2;
```

> **提示**
> 变量必须在赋值之前声明。在函数中声明的变量必须赋值。否则，该变量称为未初始化，其值不可预测。只要可能，请在一步中声明变量并赋予其初始值。这将使程序易于阅读并避免编程错误。

每个变量都有作用域。变量的作用域是可以引用该变量的程序部分。定义变量作用域的规则将在本书后面逐步介绍。目前，只需知道变量必须在使用之前声明和初始化即可。

## 2.5 识别并修复以下代码中的错误：

```
1 #include <iostream>
2
3 using namespace std;
4
5 int Main()
6 {
7   int i = k + 1;
8   cout << i << endl;
9
10 int i = 1;
11 cout << i << endl;
12
13 return 0;
14 }
```

## 2.6 赋值语句和赋值表达式

赋值语句为变量指定一个值。赋值语句在 C++ 中可以用作表达式。

