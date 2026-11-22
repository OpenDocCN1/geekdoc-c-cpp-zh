
## Checkpoint

- 1. 为以下每个函数编写简短描述：
  - isalpha
  - isalnum
  - isdigit
  - islower
  - isprint
  - ispunct
  - isupper
  - isspace
  - toupper
  - tolower

- 2. 编写一条语句，将 char 变量 big 的内容转换为小写。转换后的值应赋给变量 little。

- 3. 编写一个 if 语句，如果变量 ch 包含数字字符，则显示单词“数字”，否则应显示“不是数字”。

- 4. 以下语句的输出是什么？
  `cout << toupper(tolower('A'));`

- 5. 编写一个循环，询问用户“要重复程序还是退出？(R/Q)”。循环应重复，直到用户输入 R 或 Q（不区分大小写）。

## C-字符串

概念：在 C++ 中，C-字符串是存储在连续内存位置并以空字符结尾的字符序列。

字符串是描述任何连续字符序列的通用术语。单词、句子、人名和歌曲标题都是字符串。在 C++ 语言中，字符串在内存中存储的两种主要方式是：作为字符串对象，或作为 C-字符串。字符串类型变量称为字符串对象。在本节中，我们将使用 C-字符串，这是存储和处理字符串的另一种方法。

C-字符串是字符存储在连续内存位置并后跟空字符（或空终止符）的字符串。空字符或空终止符是存放 ASCII 码 0 的字节。以这种方式存储的字符串称为 C-字符串，因为这是 C 编程语言中处理字符串的方式。

在 C++ 中，所有字符串字面量都作为 C-字符串存储在内存中。字符串字面量（或字符串常量）是程序中字符串的直接表示形式。在 C++ 中，字符串字面量用双引号括起来，例如：

```
"Bailey"
```

图 1 说明了字符串字面量“Bailey”在内存中作为 C-字符串的存储方式。

### 图 1

![](img/ea048bc65e8ee21d98a0fbb890f80641_558_0.png)

> **注意：**请记住，\0（“斜杠零”）是表示空终止符的转义序列。它代表 ASCII 码 0。

空终止符的目的是标记 C-字符串的末尾。没有它，程序将无法知道 C-字符串的长度。

### 关于字符串字面量的更多内容

字符串字面量或字符串常量用一组双引号（“ ）括起来。例如，这里有五个字符串字面量：

- "Have a nice day."
- "What is your name?"
- "John Smith"
- "Please enter your age:"
- "Part Number 45Q1789"

程序中的所有字符串字面量都作为 C-字符串存储在内存中，并自动追加空终止符。例如，请查看程序 4。

### 程序 4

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

该程序包含两个字符串字面量：

- "C++ programming is great fun!"
- "Do you want to see the message again? "

第一个字符串占用 30 字节内存（包括空终止符），第二个字符串占用 39 字节。它们在内存中以以下形式出现：

```
C + +   p r o g r a m m i n g   i s   g r e a t   f u n ! \0
```

```
D o   y o u   w a n t   t o   s e e   t h e   m e s s a g e
```

```
e   a g a i n   ? \0
```

需要认识到，字符串字面量有自己的存储位置，就像变量或数组一样。当字符串字面量出现在语句中时，C++ 实际使用的是其内存地址。请看以下示例：

```
cout << "Do you want to see the message again?";
```

在此语句中，字符串字面量“Do you want to see the message again?”的内存地址被传递给 cout 对象。cout 显示该地址处找到的连续字符。当遇到空终止符时，它将停止显示字符。

### 存储在数组中的 C-字符串

C 编程语言不提供像 C++ 那样的字符串类。在 C 语言中，所有字符串都被视为 C-字符串。当 C 程序员想要在内存中存储字符串时，必须创建一个足够大的 char 数组，以容纳字符串，并额外增加一个元素用于存放空字符。

你可能会想，这对学习 C++ 的人有什么关系。你需要知道 C-字符串，原因如下：

- 字符串类并非一直存在于 C++ 语言中。几年前，C++ 将字符串存储为 C-字符串。作为专业程序员，你可能会遇到使用 C-字符串的旧 C++ 代码（称为遗留代码）。
- 有些 C++ 库函数仅适用于 C-字符串。例如，当你使用文件流对象打开文件时，open 成员函数接受一个用于文件名的 C-字符串参数。
- 在工作场所，C++ 程序员使用用 C 编写的专用库并不罕见。C 库处理的任何字符串都将是 C-字符串。

如前所述，如果要在内存中存储 C-字符串，必须定义一个足够大的 char 数组，以容纳字符串，并额外增加一个元素用于存放空字符。以下是一个示例：

```
const int SIZE = 21;
char name[SIZE];
```

这段代码定义了一个包含 21 个元素的 char 数组，因此足以容纳长度不超过 20 个字符的 C-字符串。

可以使用字符串字面量初始化 char 数组，如下所示：

```
const int SIZE = 21;
char name[SIZE] = "Jasmine";
```

此代码执行后，name 数组将包含 21 个元素。前 8 个元素将用字符 'J'、'a'、's'、'm'、'i'、'n'、'e' 和 '\0' 初始化。空字符会自动作为最后一个字符添加。可以通过用字符串字面量初始化 char 数组来隐式确定其大小，如下所示：

```
char name[] = "Jasmine";
```

此代码执行后，name 数组将包含 8 个元素，用字符 'J'、'a'、's'、'm'、'i'、'n'、'e' 和 '\0' 初始化。

可以使用 cin 对象进行 C-字符串输入。例如，以下代码允许用户将字符串（不含空白字符）输入到 name 数组中：

```
const int SIZE = 21;
char name[SIZE];
cin >> name;
```

没有括号和下标的数组名会转换为数组的起始地址。在上述语句中，name 表示字符串要存储的内存地址。当然，cin 无法知道 name 有 21 个元素。如果用户输入 30 个字符的字符串，cin 会写入数组末尾之外。可以使用 cin 的 getline 成员函数来防止这种情况。假设程序中已定义以下数组：

```
const int SIZE = 80;
char line[SIZE];
```

以下语句使用 cin 的 getline 成员函数获取一行输入（包括空白字符）并将其存储在 line 数组中：

```
cin.getline(line, SIZE);
```

第一个参数告诉 getline 将字符串输入存储在何处。此语句将 line 数组的起始地址指定为字符串的存储位置。第二个参数指示字符串的最大长度，包括空终止符。在此示例中，SIZE 常量等于 80，因此 cin 将读取 79 个字符，或直到用户按下 [回车] 键，以先发生者为准。cin 会自动将空终止符追加到字符串末尾。

一旦字符串存储在数组中，就可以使用标准下标表示法进行处理。例如，程序 5 显示存储在数组中的字符串。它使用循环显示数组中的每个字符，直到遇到空终止符。

### 程序 5

// This program displays a string stored in a char array.

```
#include <iostream>
using namespace std;

int main()
{
    const int SIZE = 80; // Array size
    char line[SIZE]; // To hold a line of input
    int count = 0; // Loop counter variable

    // Get a line of input.
    cout << "Enter a sentence of no more than "
         << "(" << SIZE - 1 << ") characters:\n";
    cin.getline(line, SIZE);
```
