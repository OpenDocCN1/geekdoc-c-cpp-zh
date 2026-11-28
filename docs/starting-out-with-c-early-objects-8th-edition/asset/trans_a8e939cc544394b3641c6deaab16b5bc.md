

- 一个成员函数，接受四个参数，每个参数被假定为一个季度的销售额。参数的值应被复制到保存销售数据的数组中。四个参数的总和应添加到保存年度公司总销售额的静态变量中。
- 一个函数，接受一个 0 到 3 范围内的整数参数。该参数将用作分区季度销售数组的下标。函数应返回具有该下标的数组元素的值。

编写一个程序，创建六个 `DivSales` 对象的数组。程序应提示用户为每个分区输入四个季度的销售额。数据输入后，程序应显示一个表格，显示每个分区每个季度的销售额。然后程序应显示当年的公司总销售额。

## 8. 有理数运算 I

一个 *有理数* 是两个整数的商。例如，12/5、12/-4、-3/4 和 4/6 都是有理数。如果一个有理数的分母为正且其分子和分母除了 1 以外没有公约数，则称该有理数为 *最简形式*。例如，上述有理数的最简形式分别为 12/5、-3/1、-3/4 和 2/3。

编写一个名为 `Rational` 的类，带有构造函数 `Rational(int, int)`，接受两个整数（分子和分母），并将这两个值以最简形式存储在相应的私有成员中。该类应有一个私有成员函数 `void reduce()`，用于完成转换为最简形式。该类应有一个重载的插入运算符 `<<`，用于输出该类的对象。

## 9. 有理数运算 II

修改编程挑战 8 中的类 `Rational`，添加重载运算符 `+`、`-`、`*` 和 `/`，分别用于加法、减法、乘法和除法。通过从键盘（或文件）读取并处理一系列有理数表达式来测试该类，例如

```
2 / 3 + 2 / 8
2 / 3 * - 2 / 8
2 / 3 - 2 / 8
2 / 3 / 2 / 8
```

为了方便输入的解析，你可以假设数字和算术运算符由空白字符分隔。

## 10. 姓名和分数的 HTML 表格

编写一个类，其构造函数接受一个 `student` 对象的向量，其中每个 `student` 都有一个类型为 `string` 的名称和一个类型为 `int` 的分数。该类在内部存储传递给其构造函数的数据。该类应有一个重载的输出运算符，以 HTML 表格的形式输出其数据。编造合适的输入并用它来测试你的类。

## 第 12 章

### 关于 C 字符串和 string 类的更多内容

| 12.1 C 字符串 | 12.5 关于 C++ string 类的更多内容 |
|---|---|
| 12.2 用于处理 C 字符串的库函数 | 12.6 创建你自己的 String 类 |
| 12.3 数字与字符串之间的转换 | 12.7 高级软件企业案例研究 |
| 12.4 编写你自己的 C 字符串处理函数 | 12.8 总结：程序执行环境 |

### 12.1 C 字符串

> 概念：C 字符串是存储在连续内存位置并以空字符结尾的字符序列。

在 C++ 中，C 字符串是存储在连续内存位置并以空字符结尾的字符序列。回顾，空字符是 ASCII 码为 0 的字符。在程序中，空字符通常写作 `'\0'`。在程序中，也常使用整数 0 或常量 NULL 来表示空字符。因此，以下所有语句都将空字符存储到字符变量中：

```
char ch1, ch2, ch3;
ch1 = '\0';
ch2 = 0;
ch3 = NULL;
```

因为数组是存储相同类型值的连续内存位置序列，所以 C 字符串实际上是一个以空字符结尾的字符数组。C 字符串在程序中可以以三种形式之一出现：

- “硬编码”字符串字面量
- 程序员定义的字符数组
- 字符指针

无论 C 字符串在程序中以哪种形式出现，它始终是一个以空字符结尾的字符数组，并在程序中由指向数组中第一个字符的指针表示。换句话说，C 字符串的类型是

```
char *
```

也就是说，C 字符串的类型是指向 char 的指针。

### 字符串字面量

字符串字面量，也称为字符串常量，直接写入程序中，作为用双引号括起来的字符序列：例如，

```
"What is your name?"
"Bailey"
```

都是字符串字面量。

当编译器遇到诸如 "Bailey" 之类的字符串字面量时，它会分配一个包含七个字符的数组，将 "Bailey" 的六个字符存储在数组的前六个条目中，然后将空字符存储在最后一个条目中，如图 12-1 所示。然后编译器将数组第一个字符的地址（类型为 char *）作为字符串字面量的值。

### 图 12-1

![](img/34e6087a6b084e502c9233c5b61bc3ee_816_0.png)

### 程序 12-1

```
//This program demonstrates that string literals
//are pointers to char.
#include <iostream>
using namespace std;

int main()
{
```

### 程序 12-1（续）

```
// Define variables that are pointers to char
const char *p, *q;
// Assign string literals to the pointers to char
p = "Hello ";
q = "Bailey";
// Print the pointers as C-strings!
cout << p << q << endl;
// Print the pointers as C-strings and as addresses
cout << p << " is stored at " << int(p) << endl;
cout << q << " is stored at " << int(q) << endl;
// A string literal can be treated as a pointer!
cout << "String literal stored at " << int("literal");
return 0;
}
```

### 程序输出

Hello Bailey
Hello 存储于 4206692
Bailey 存储于 4206699
字符串字面量存储于 4206721

程序 12-1 的前两个赋值表明，字符串字面量是指向 char 的指针，方法是将它们赋给类型为 char * 的变量。指针 p 和 q 随后保存这两个字符串字面量的地址。通过将指针强制转换为 int，我们可以看到字符串字面量在内存中的存储位置。请注意，在这种情况下，编译器已将程序中的所有字符串字面量存储在连续内存位置中。

### 程序员定义的字符数组

字符串字面量只能保存硬编码到程序中的 C 字符串。要拥有从键盘或文件读取字符的 C 字符串，必须显式定义一个数组来保存 C 字符串的字符。这样做时，应确保在数组中为终止空字符额外分配一个条目。例如，如果你的 C 字符串最长为 19 个字符，则需要分配一个包含 20 个字符的数组，如下所示：

```
const int SIZE = 20;
char company[SIZE];
```

与字面量的情况一样，编译器将用字符串第一个字符的地址（在此例中为数组标识符）来表示 C 字符串。回顾第 8 章，没有方括号的数组标识符会被编译器解释为数组第一个条目的地址。

作为数组定义的 C 字符串可以通过用字符串字面量初始化它、从键盘或文件读取字符到其中，或逐个字符地将字符复制到数组中来赋值。以下是一些初始化示例：

```
const int SIZE = 20;
char company[SIZE] = "Robotic Systems, Inc.";
char corporation[] = "C. K. Graphics";
```

以这种方式用字符串字面量初始化数组时，数组定义中的数组大小是可选的。如果未指定，编译器将把大小设置为初始化字面量字符串中的字符数加一（从而为空终止符预留空间）。

如第 3 章所述，作为数组定义的 C 字符串可以使用输入和输出流类的各种对象、运算符和成员函数进行读取和写入。存储为程序员定义数组的 C 字符串可以使用标准下标表示法进行处理。程序 12-2 是一个示例。它一次输出一个字符，并在找到空终止符时停止。它使用第 3 章介绍的 getline 成员函数来读取要输出的字符串。

### 程序 12-2

```
// This program cycles through a character array, displaying
// each element until a null terminator is encountered.
#include <iostream>
using namespace std;

int main()
{
    const int LENGTH = 80; // Maximum length for string
    char line[LENGTH]; // Array of char

    // Read a string into the character array
    cout << "Enter a sentence of no more than "
         << LENGTH-1 << " characters:\n";
    cin.getline(line, LENGTH);
    cout << "The sentence you entered is:\n";

    // Loop through the array printing each character
    for(int index = 0; line[index] != '\0'; index++)
    {
        cout << line[index];
    }
    return 0;
}
```

### 程序输出（示例输入以粗体显示）

输入一个不超过 79 个字符的句子：
C++ is challenging but fun![Enter]
你输入的句子是：
C++ is challenging but fun!

