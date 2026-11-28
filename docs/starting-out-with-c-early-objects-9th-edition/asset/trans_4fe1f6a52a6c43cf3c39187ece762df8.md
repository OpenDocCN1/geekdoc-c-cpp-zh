

由于 C-字符串比字符串对象更难处理，你可能会想知道为什么要学习它们。有两个原因。首先，你很可能会遇到使用它们的旧程序，因此你需要理解它们。其次，尽管在大多数情况下字符串现在可以声明为字符串对象，但仍然有时只有 C-字符串才能工作。本书后面将向你介绍其中的一些情况。

## 为 C-字符串赋值

使用 C-字符串与使用字符串对象的第一个区别在于，除了在定义时初始化它之外，不能使用赋值运算符为其赋值。例如，在程序 3-24 中，我们不能用以下代码行替换 cin 语句。

```
name = "Sebastian"; // Wrong!
```

相反，要为 C-字符串赋值，我们必须使用一个名为 strcpy（发音为 string copy）的函数，将一个字符串的内容复制到另一个字符串中。在以下代码行中，Cstring 是接收值的变量名，value 可以是字符串字面量或另一个 C-字符串变量的名。

```
strcpy(Cstring, value);
```

### 程序 3-25

```
// This program uses the strcpy function to copy one C-string to another.
#include <iostream>
using namespace std;

int main()
{
   const int SIZE = 12;
   char name1[SIZE],
           name2[SIZE];

   strcpy(name1, "Sebastian");
   cout << "name1 now holds the string " << name1 << endl;

   strcpy(name2, name1);
   cout << "name2 now also holds the string " << name2 << endl;

   return 0;
}
```

### 程序输出

```
name1 now holds the string Sebastian
name2 now also holds the string Sebastian
```

## 跟踪 C-字符串能容纳多少内容

使用 C-字符串与使用字符串对象的另一个关键区别涉及为其分配的内存。使用字符串对象时，你不必担心内存不足以容纳你想要放入其中的字符串。如果分配给字符串对象的存储空间太小，字符串类函数会确保为其分配更多内存。C-字符串则不是这样。预留用于容纳 C-字符串的内存单元数量保持在定义语句中最初设置的大小。程序员的工作是确保放入其中的字符数不超过存储空间。如果程序员使用 cin 将值读入 C-字符串，而用户输入的字符数超过其容量，cin 仍然会存储所有字符。不合适的字符会溢出到后续内存单元中，覆盖之前存储的内容。这种错误称为缓冲区溢出，可能导致严重问题。

防止这种情况发生的一种方法是使用 setw 流操纵符。我们之前用于格式化输出的这个操纵符，也可以用于控制 cin >> 在下一次读取时输入的字符数，如下所示：

```
char word[5];
cin >> setw(5) >> word;
```

实现相同目的的另一种方法是使用 cin 的 width 函数。

```
char word[5];
cin.width(5);
cin >> word;
```

在这两种情况下，指定的字段宽度为 5，cin 最多会读取比这个数少一个字符，为末尾的空字符留出空间。程序 3-26 说明了将 setw 操纵符与 cin 一起使用，而程序 3-27 使用其 width 函数。两个程序产生相同的输出。

### 程序 3-26

```
// This program uses setw with the cin object.
#include <iostream>
#include <iomanip> // Header file needed to use stream manipulators
using namespace std;

int main()
{
   const int SIZE = 5;
   char word[SIZE];

   cout << "Enter a word: ";
   cin >> setw(SIZE) >> word;
   cout << "You entered " << word << endl;
   return 0;
}
```

### 程序 3-27

```
// This program uses cin's width function.
#include <iostream>
#include <iomanip> // Header file needed to use stream manipulators
using namespace std;

int main()
{
   const int SIZE = 5;
   char word[SIZE];

   cout << "Enter a word: ";
   cin.width(SIZE);
   cin >> word;
   cout << "You entered " << word << endl;
   return 0;
}
```

### 程序 3-26 和 3-27 的程序输出（示例输入以粗体显示）

Enter a word: Eureka[回车]
你输入了 Eure

在程序 3-27 中，cin 只读取并存储四个字符到 word 中。如果未指定字段宽度，cin 会将整个单词 “Eureka” 写入内存，溢出用于容纳 word 的空间。图 3-8 说明了内存将受到这种影响的方式。阴影区域是分配给 C-字符串的 5 字节内存。

### 图 3-8

![](img/b0fd593dc94af7459b788a558d2ae110_162_0.png)

关于 cin 处理字段宽度的方式，有三点需要记住：

- 字段宽度仅适用于用户输入的下一个项目。
- 为 ‘\0’ 字符留出空间，读取和存储的最大字符数将比指定大小少一个。
- 如果 cin 在读取指定数量的字符之前遇到空白字符，它将停止读取。

## 读取一行输入

使用 C-字符串与使用字符串对象的另一个区别在于，使用它们时必须使用一组不同的函数。例如，要读取一行输入，必须使用 cin.getline 而不是 getline。这两个名称非常相似，但它们是两个不同的函数，不能互换。与 getline 类似，cin.getline 允许你读取包含空格的字符串。它将继续读取，直到读取了指定的最大字符数，或直到按下 [Enter] 键。以下是其用法示例：

```
cin.getline(sentence, 20);
```

getline 函数接受用逗号分隔的两个参数。第一个参数是将存储字符串的数组名。第二个参数是数组的大小。当 cin.getline 语句执行时，cin 将读取最多比这个数少一个字符，为空终止符留出空间。这消除了使用 setw 操纵符或 width 函数的需要。上述语句将读取最多 19 个字符。空终止符将自动放置在数组中最后一个字符之后。程序 3-28 展示了使用 getline 函数读取最多 80 个字符的句子。

```
// This program demonstrates cin's getline function
// to read a line of text into a C-string.
#include <iostream>
using namespace std;

int main()
{
   const int SIZE = 81;
   char sentence[SIZE];

   cout << "Enter a sentence: ";
   cin.getline(sentence, SIZE);
   cout << "You entered " << sentence << endl;
   return 0;
}
```

```
Enter a sentence: To be, or not to be, that is the question. [Enter]
You entered To be, or not to be, that is the question.
```

后续章节将更多地介绍 C-字符串及其与字符串对象的区别。

### 检查点

3.24 以下字符串字面量能否适合为 name 分配的空间？为什么或为什么不？
char name[4] = "John";

3.25 如果程序包含定义 string name；请指示以下每个带字母的程序语句是合法还是非法。
A) cin >> name;
B) cin.getline(name, 20);
C) cout << name;
D) name = "John";

3.26 如果程序包含定义 char name[20]；请指示以下每个带字母的程序语句是合法还是非法。
A) cin >> name;
B) cin.getline(name, 20);
C) cout << name;
D) name = "John";

## 3.9 更多数学库函数

概念：C++ 运行时库提供用于执行复杂数学运算的函数。

本章前面你学习了使用 pow 函数将一个数提升到幂。C++ 库有许多其他执行专业数学运算的函数。这些函数在科学和特殊用途程序中很有用。表 3-13 显示了一些最常见的函数。它们都需要 cmath 头文件。

| 函数 | 示例 | 描述 |
| :--- | :--- | :--- |
| abs | y = abs(x); | 返回参数的绝对值。参数和返回值均为整数。 |
| cos | y = cos(x); | 返回参数的余弦。参数应为以弧度表示的角度。返回类型和参数均为双精度浮点数。 |
| exp | y = exp(x); | 计算参数的指数函数，即 x。返回类型和参数均为双精度浮点数。 |
| fmod | y = fmod(x, z); | 以双精度浮点数形式返回第一个参数除以第二个参数的余数。其工作方式类似于取模运算符，但参数为双精度浮点数。（取模运算符仅适用于整数。）注意不要将零作为第二个参数传递。这样做会导致除以零。 |

