

如果参数已经是大写字母，toupper 将其原样返回。以下语句会显示字符 z：

```
cout << toupper('Z');
```

传递给 toupper 的任何非字母参数都将原样返回。以下每条语句都会不做任何更改地显示 toupper 的参数：

- `cout << toupper('*'); // Displays *`
- `cout << toupper('&'); // Displays &`
- `cout << toupper('8'); // Displays 8`

toupper 和 tolower 并不会实际改变字符参数，它们只是返回参数的大写或小写等效字符。例如，在以下程序段中，变量 letter 被设置为值 'A'。tolower 函数返回字符 'a'，但 letter 仍然包含 'A'。

```
char letter = 'A';
cout << tolower(letter) << endl;
cout << letter << endl;
```

这些语句将显示以下内容：

a
A

程序 10-3 在输入验证循环中演示了 toupper 函数。

## 程序 10-3

```
1 // This program calculates the area of a circle. It asks the user
2 // if he or she wishes to continue. A loop that demonstrates the
3 // 'toupper' function repeats until the user enters 'y', 'Y',
4 // 'n', or 'N'.
5 #include <iostream>
6 #include <cctype>
7 #include <iomanip>
8 using namespace std;
9
10 int main()
11 {
12 const double PI = 3.14159; // Constant for pi
13 double radius; // The circle's radius
14 char goAgain; // To Hold Y or N
15
16 cout << "This program calculates the area of a circle.\n";
17 cout << fixed << setprecision(2);
18
19 do
20 {
21 // Get the radius and display the area.
22 cout << "Enter the circle's radius: ";
23 cin >> radius;
24 cout << "The area is " << (PI * radius * radius);
25 cout << endl;
26
27 // Does the user want to do this again?
28 cout << "Calculate another? (Y or N) ";
29 cin >> goAgain;
30
31 // Validate the input.
32 while (toupper(goAgain) != 'Y' && toupper(goAgain) != 'N')
33 {
34 cout << "Please enter Y or N: ";
35 cin >> goAgain;
36 }
37
38 } while (toupper(goAgain) == 'Y');
39 return 0;
40 }
```

> **程序输出（示例输入以粗体显示）**
> 
> 此程序计算圆的面积。
> 输入圆的半径：**10 [Enter]**
> 面积是 314.16
> 要再计算一次吗？(Y 或 N) **b [Enter]**
> 请输入 Y 或 N **y [Enter]**
> 输入圆的半径：**1 [Enter]**
> 面积是 3.14
> 要再计算一次吗？(Y 或 N) **n [Enter]**

在第 28 行和第 29 行，系统提示用户输入 Y 或 N，以指示是否要计算另一个面积。我们不希望程序如此挑剔，以至于只接受大写 Y 或大写 N。小写 y 或小写 n 也是可以接受的。输入验证循环必须编写成只拒绝 'Y'、'y'、'N' 或 'n' 以外的任何内容。实现此目的的一种方法是用四个关系表达式测试 goAgain 变量，如下所示：

```
while (goAgain != 'Y' && goAgain != 'y' &&
       goAgain != 'N' && goAgain != 'n')
```

虽然这段代码没有问题，但我们可以使用 toupper 函数获取 goAgain 的大写等效字符，并只进行两次比较。第 32 行采用的就是这种方法：

```
while (toupper(goAgain) != 'Y' && toupper(goAgain) != 'N')
```

另一种方法是使用 tolower 函数获取 goAgain 的小写等效字符。示例如下：

```
while (tolower(goAgain) != 'y' && tolower(goAgain) != 'n')
```

这两种方法都会产生相同的结果。

## 检查点

myprogramminglab www.myprogramminglab.com

10.1 为以下每个函数编写简短描述：
isalpha
isalnum
isdigit
islower
isupper
isprint
ispunct
isspace
toupper
tolower

10.2 编写一条语句，将 char 变量 big 的内容转换为小写。转换后的值应赋给变量 little。

10.3 编写一个 if 语句，如果变量 ch 包含数字字符，则显示单词“数字”。否则，应显示“不是数字。”

10.4 以下语句的输出是什么？
cout << toupper(tolower('R'));

10.5 编写一个循环，询问用户“要重复程序还是退出？(R/Q)”。循环应重复，直到用户输入 R 或 Q（不区分大小写）。

## 10.3 C-字符串

概念：在 C++ 中，C-字符串是存储在连续内存位置并以空字符结尾的字符序列。

字符串是描述任何连续字符序列的通用术语。单词、句子、人名和歌曲标题都是字符串。在 C++ 语言中，字符串在内存中存储有两种主要方式：作为 string 对象或作为 C-字符串。您已经了解过 string 类，并且目前为止已编写过多个使用 string 对象的程序。在本节中，我们将使用 C-字符串，这是存储和处理字符串的另一种方法。

C-字符串是字符存储在连续内存位置，后跟空字符（或空终止符）的字符串。回顾第 2 章，空字符或空终止符是保存 ASCII 码 0 的字节。以这种方式存储的字符串称为 C-字符串，因为这是 C 语言中处理字符串的方式。

在 C++ 中，所有字符串字面量都作为 C-字符串存储在内存中。回顾一下，字符串字面量（或字符串常量）是程序中字符串的直接表示形式。在 C++ 中，字符串字面量用双引号括起来，例如：

```
"Bailey"
```

### 图 10-1

![](img/cb50af9c16179642c9b2f83307a76847_576_0.png)

> **注意：** 请记住，\0（“斜杠零”）是表示空终止符的转义序列。它代表 ASCII 码 0。

空终止符的作用是标记 C-字符串的末尾。没有它，程序将无法知道 C-字符串的长度。

### 关于字符串字面量的更多内容

字符串字面量或字符串常量用一组双引号（"）括起来。例如，以下是五个字符串字面量：

- "祝您愉快。"
- "您叫什么名字？"
- "John Smith"
- "请输入您的年龄： "
- "零件编号 45G1789"

程序中的所有字符串字面量都作为 C-字符串存储在内存中，并自动追加空终止符。例如，请参阅程序 10-4。

### 程序 10-4

```
// This program contains string literals.
#include <iostream>
using namespace std;

int main()
{
   char again;

   do
   {
      cout << "C++ programming is great fun!" << endl;
      cout << "Do you want to see the message again? ";
      cin >> again;
   } while (again == 'Y' || again == 'y');

   return 0;
}
```

此程序包含两个字符串字面量：

- "C++ 编程太有趣了！"
- "您想再次看到该消息吗？ "

第一个字符串占用 30 字节内存（包括空终止符），第二个字符串占用 39 字节。它们在内存中以以下形式出现：

```
C + +   p r o g r a m m i n g   i s   g r e a t   f u n ! \0
D o   y o u   w a n t   t o   s e e   t h e   m e s s a g e
e   a g a i n ? \0
```

重要的是要意识到，字符串字面量有自己的存储位置，就像变量或数组一样。当字符串字面量出现在语句中时，C++ 使用的实际上是其内存地址。请看以下示例：

```
cout << "Do you want to see the message again?";
```

在此语句中，字符串字面量 "Do you want to see the message again?" 的内存地址被传递给 cout 对象。cout 显示该地址处找到的连续字符。在遇到空终止符时停止显示字符。

### 存储在数组中的 C-字符串

C 语言不提供像 C++ 那样的 string 类。在 C 语言中，所有字符串都被视为 C-字符串。当 C 程序员想要在内存中存储字符串时，必须创建一个足够大的 char 数组，以容纳字符串，并额外多一个元素用于空字符。

您可能会想，这对学习 C++ 的人有什么关系。您需要了解 C-字符串，原因如下：

- string 类并非一直存在于 C++ 语言中。几年前，C++ 将字符串存储为 C-字符串。作为专业程序员，您可能会遇到使用 C-字符串的旧版 C++ 代码（称为遗留代码）。
- 有些 C++ 库函数仅适用于 C-字符串。例如，当您使用文件流对象打开文件时，open 成员函数接受用于文件名的 C-字符串参数。
- 在工作场所，C++ 程序员使用用 C 编写的专用库并不罕见。C 库处理的任何字符串都将是 C-字符串。

如前所述，如果要在内存中存储 C-字符串，必须定义一个足够大的 char 数组，以容纳字符串，并额外多一个元素用于空字符。示例如下：

```
const int SIZE = 21;
char name[SIZE];
```

此代码定义了一个包含 21 个元素的 char 数组，因此足够容纳长度不超过 20 个字符的 C-字符串。

您可以使用字符串字面量初始化 char 数组，如下所示：

```
const int SIZE = 21;
char name[SIZE] = "Jasmine";
```

此代码执行后，name 数组将创建 21 个元素。前 8 个元素将用字符 'J'、'a'、's'、'm'、'i'、'n'、'e' 和 '\0' 初始化。空字符会自动作为最后一个字符添加。您可以通过用字符串字面量初始化 char 数组来隐式设置其大小，如下所示：

```
char name[] = "Jasmine";
```

