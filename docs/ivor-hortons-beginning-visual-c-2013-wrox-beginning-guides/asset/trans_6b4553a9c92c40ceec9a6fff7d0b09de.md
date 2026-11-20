

当嵌套循环结束时，执行以下语句：

```cpp
cout << "Average production per row is: " << setiosflags(ios::fixed) << setprecision(2) << endl;
```

这将输出一条消息以在平均值输出之前显示，并向流中写入两个操纵符。std::setiosflags() 操纵符用于设置影响输出呈现方式的标志。在此示例中，ios::fixed 出现在括号之间，这确保浮点值以定点表示法显示，而不是科学计数法。将 std::setprecision() 发送到流会导致后续浮点输出包含括号之间指定的小数位数。

平均值使用基于范围的 for 循环输出：

```cpp
int n = 0; // Row number
for (double ave : averages)
cout << "Row " << ++n << setw(10) << ave << endl;
```

循环变量 ave 将依次被赋值为 averages 数组中的每个值。你可以使用 auto 代替 double 类型。

## 使用 C 风格字符串

char 元素数组称为字符数组，通常用于存储 C 风格字符串。字符串是一系列字符，末尾附加一个特殊字符以指示字符串结束。该字符由转义序列 \0 定义。它被称为 null 或 NUL 字符，因为它是一个所有位都为零的字节。以 null 结尾的字符串被称为 C 风格字符串，因为它起源于 C 语言。

这不是字符串的唯一表示形式。在第 8 章中，你将遇到更安全的表示形式。你应避免在新代码中使用 C 风格字符串，但它们经常出现在现有程序中，因此你需要了解它们。

非 Unicode 字符串中的每个字符占用一个字节，因此加上终止 null 后，字符串占用的字节数比字符串中的字符数多一个。你可以定义一个字符数组，并用字符串字面量像这样初始化它：

```cpp
char movie_star[15] {"Marilyn Monroe"}; // 14 characters plus null
```

终止 '\0' 会自动提供。如果你在字符串字面量中显式包含一个，最终会得到两个。在指定数组维度时，必须为终止 null 预留空间。

你可以省略维度，让编译器自行推断：

```cpp
char president[] {"Ulysses Grant"};
```

编译器分配足够的元素来容纳字符串中的字符加上终止 null，因此该数组将有 14 个元素。当然，如果你以后使用该数组存储不同的字符串，新字符串（包括其终止 null 字符）不得超过 14 个字节。通常，确保数组足够大以容纳你存储在其中的任何字符串是你的责任。

你可以创建 Unicode 字符串，字符串中的字符类型为 wchar_t：

```cpp
wchar_t president [] { L"Ulysses Grant" };
```

L 前缀表示该字面量是宽字符串，因此每个字符（包括终止 null）将占用两个字节。当然，索引字符串引用的是字符而不是字节，因此 president [2] 对应字符 L'y'。

wchar_t 类型的 Unicode 编码是 UTF-16。还有其他编码，例如 UTF-8 和 UTF-32。在本书中，每当我只提到 Unicode 时，我指的是 UTF-16。

> 注意 你也可以在初始化列表前使用 = 来初始化字符数组，但不使用 = 的语法更受推荐。

## 字符串输入

iostream 头文件包含从键盘读取字符的函数定义。这里你将查看的是 getline() 函数，它从键盘读取一系列字符，并将其作为以 \0 结尾的字符串存储在数组中。你通常这样使用 getline()：

```cpp
const int MAX {80}; // Maximum string length including \0
char name[MAX]; // Array to store a string
cin.getline(name, MAX, '\n'); // Read input line as a string
```

这些语句定义了带有 MAX 个元素的 char 数组 name，然后使用 getline() 从 cin 读取字符。数据源 cin 按所示编写，用句点将其与函数名分隔开。句点表示 getline() 函数属于 cin 对象。当你学习类时，将了解更多关于此语法的内容。同时，暂且接受它。getline() 函数的每个参数的含义如图 4-3 所示。

![](img/a15a882028969bf2beb78a417e3d0eec_180_0.png)

数组元素存储在内存中连续的位置。

图 4-3

因为最后一个参数是 '\n'（换行符或行结束字符），第二个参数是 MAX，所以从 cin 读取字符，直到读取到 '\n' 字符，或读取了 MAX - 1 个字符，以先发生者为准。读取的最大字符数是 MAX - 1 而不是 MAX，以便为将 '\n' 字符追加到数组中存储的字符预留空间。当你按下 Return 键时会生成 '\n' 字符，因此它通常是结束输入最方便的字符。你可以通过更改最后一个参数来指定其他内容。'\n' 不存储在数组 name 中，但如前所述，'\0' 存储在数组中输入字符串的末尾。

## 试试吧：使用字符串进行编程

此程序从键盘读取一个字符串并统计其字符数。

```cpp
// Ex4_04.cpp
// Counting string characters
#include <iostream>
using std::cin;
using std::cout;
using std::endl;

int main()
{
   const int MAX(80);              // Maximum array dimension
   char buffer[MAX];               // Input buffer
   int count {};                   // Character count

   cout << "Enter a string of less than "
        << MAX << " characters:\n";
   cin.getline(buffer, MAX, '\n'); // Read a string until \n

   while (buffer[count] != '\0')    // Increment count as long as
      count++;                     // the current character is not null

   cout << endl
        << "The string \"" << buffer << "\" has " << count << " characters."
        << endl;
   return 0;
}
```

此程序的典型输出如下：

Enter a string of less than 80 characters:
Radiation fades your genes
The string "Radiation fades your genes" has 26 characters.

## 工作原理

此程序定义一个字符数组 buffer，在提示输入后从键盘读取一个字符串到其中。当用户按下 Enter 键，或读取了 MAX-1 个字符时，输入结束。

while 循环统计 `buffer` 中的字符数。只要 `buffer[count]` 中的字符不是 `'\0'`，循环就会继续。在遍历数组时检查当前元素的这种方法是一种常见技术。循环中唯一的操作是为每个非空字符递增 `count`。有一个库函数可以完成此循环所做的工作；你将在本章后面了解它。

最后，字符串和字符数由单个输出语句显示。注意使用转义序列 `\"` 来输出双引号。

## 字符串字面量

你已经看到，可以在双引号之间编写字符串字面量，并可以添加 `L` 作为前缀来指定 Unicode 字符串。你可以将长字符串分成多行，每个段落之间用双引号括起来。例如：

```cpp
"This is a very long string that "
"has been spread over two lines."
```

C++ 通过 `regex` 头文件支持使用 *正则表达式*。本书篇幅有限，无法详细介绍，但正则表达式通常涉及包含大量反斜杠字符的字符串。为每个反斜杠字符使用转义序列会使正则表达式难以正确输入，甚至更难以阅读。**原始字符串字面量**解决了这个问题。原始字符串字面量可以包含任何字符，而无需使用转义序列。以下是一个示例：

```cpp
R"(The "\t" escape sequence is a tab character.)"
```

作为普通字符串字面量，这将是：

```cpp
"The \\\t\" escape sequence is a tab character."
```

`R"("` 指示原始字符串字面量的开始，字符串由 `(` 和 `)` 分隔。分隔符之间的所有字符都是 `as is` —— 转义序列不被识别为转义序列。这立即引发了如何将 `)` 包含为原始字符串字面量一部分的问题。这不是问题。原始字符串字面量的分隔符通常可以是开头的 `char_sequence` 和结尾的 `char_sequence`。`char_sequence` 是一系列字符，两端必须相同，最多可为 16 个字符；它不得包含括号、空格、控制字符或反斜杠。以下是一个示例：

```cpp
R"**(*a = b*(c-d))**" is equivalent to "\*a = b*(c-d)\*"
```

原始字符串包含 `**`（和 `)**）之间的字符。你可以通过在 `R` 前加前缀 `L` 来定义宽字符原始字符串。

