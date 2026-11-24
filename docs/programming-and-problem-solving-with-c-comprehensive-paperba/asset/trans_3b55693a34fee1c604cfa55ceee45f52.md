
表达式的结果是，关系表达式的类型始终是 bool——值为 true 或 false。下面是一个表格，描述了在 C++ 中将一个简单类型的值提升到另一个类型的结果：

| 从 | 到 | 提升结果 |
| :--- | :--- | :--- |
| double | long double | 相同的值，占用更多内存空间 |
| float | double | 相同的值，占用更多内存空间 |
| 整型 | 浮点型 | 整数值的浮点等效值；小数部分为零 |
| 整型 | 其无符号对应类型 | 如果原数非负，则相同的值；如果原数为负，则是一个截然不同的正数 |
| 有符号整型 | 更长的有符号整型 | 相同的值，占用更多内存空间 |
| 无符号整型 | 更长的整型（有符号或无符号） | 相同的非负值，占用更多内存空间 |

注意：将 char 提升到 int 的结果取决于编译器。有些编译器将 char 视为 unsigned char，因此提升总是产生非负整数。而其他编译器将 char 视为 signed char，因此对负值的提升会产生负整数。

表格底部的注释暗示，如果你试图编写可移植的 C++ 程序，可能会出现潜在问题。如果你仅使用 char 类型来存储字符数据，则没有问题。C++ 保证，机器字符集（如 ASCII）中的每个字符都表示为非负值。使用字符数据时，从 char 到 int 的提升在任何机器上使用任何编译器都会给出相同的结果。但是，如果你试图通过使用 char 类型来操作小的有符号整数以节省内存，那么将这些值提升到 int 类型在不同机器上可能会产生不同的结果！也就是说，一台机器可能将负的 char 值提升为负的 int 值，而同一台机器可能将负的 char 值提升为正的 int 值。教训是：除非你在内存空间上捉襟见肘，否则不要使用 char 来操作小的有符号数字；仅使用 char 来存储字符数据。

7.6.1 执行以下语句后，y 和 z 的值是多少？（第 325 页）

```
int x = 5;
    int y = ++x;
    int z = x++;
```

7.6.2 举出与赋值表达式相关的常见问题的一个示例。（第 325 页）

7.6.4 && 运算符和 & 运算符有什么区别？（第 325–326 页）

## 问题解决案例研究

## 富有的叔叔

### 问题
你的富有的叔叔刚刚去世，在他的书桌里你发现了两份遗嘱。其中一份日期为几个月前，将他财产的很大一部分留给你和你的亲戚；另一份日期为上周，将一切都留给他的隔壁邻居。你怀疑第二份遗嘱是伪造的，因此决定编写一个程序来分析书写风格并比较这两份遗嘱。该程序读取并分类每个字符。读取整个文件后，它会打印一张汇总表，显示数据文件中大写字母、小写字母、十进制数字、空格和句末标点符号的百分比。输入和输出文件的名称从键盘读取。输入文件的名称应在输出中打印。

### 输入
从键盘读取名称的文件中的文本。

### 输出
一张表格，列出每个类别的名称及其在从键盘读取名称的文件中所占总量的百分比。

### 讨论
手动完成这项任务会很繁琐，但相当直接。你会设置五个位置来做记号，每个位置对应要计数的符号类别之一。然后你会逐字符读取文本，确定每个字符属于哪个类别，并在相应位置做记号。你可以通过为大写字母、小写字母、数字、空格和句末标点符号使用分支，在程序中模拟“查看”。大写字母定义为介于 ‘A’ 和 ‘Z’ 之间（包含两端）的字符；小写字母定义为介于 ‘a’ 和 ‘z’ 之间（包含两端）的字符。但是等等：在开始编写识别这些类别的算法之前，你不应该先查看库中是否已存在这些功能吗？果然，头文件 <cctype> 包含用于识别大写字母、小写字母和数字的函数。另一个函数用于识别空白字符。这能用于计算空格吗？函数 isspace 在字符为空格、换行符、制表符、回车符或换页符时返回 true。问题指定了计算空格的数量。换行符可能像空格一样充当单词的结束，但问题不要求计算单词数量；它要求计算空格数量。有一个函数用于识别标点符号，但没有用于识别句末标点。问题没有说明句末标记是什么。有哪些类型的句子？以句号结束的常规句子；以问号结束的疑问句；以及以感叹号结束的感叹句。下面是我们将使用的 <cctype> 中函数的摘要：

- isupper() 如果其参数是大写字母，则返回 1
- islower() 如果其参数是小写字母，则返回 1
- isdigit() 如果其参数是数字，则返回 1

这些函数不返回布尔值。它们如何用于布尔表达式？它们返回一个 int 值，该值非零（在 if 或 While 条件中强制转换为 true）或 0（在 if 或 While 条件中强制转换为 false）。我们将在第 9 章中详细介绍这些函数。

### 假设
文件不为空。

| 主模块 | 第 0 层 |
| --- | --- |
| 打开文件进行处理 | |
| 如果文件未成功打开 | |
| 写入错误消息 | |
| return 1 | |
| 获取一个字符 | |

```
DO
Increment appropriate character count
Get a character
WHILE (more data)
Print table
```

几个计数器根据函数的结果递增；其他计数器则基于字符本身。对于组字符，我们必须使用 if 语句，但对于单个字符，可以使用 Switch 语句。

### 递增计数器

```
IF (isupper(character))
Increment uppercaseCounter
ELSE IF (islower(character))
Increment lowercaseCounter
ELSE IF (isdigit(character))
Increment digitCounter
SWITCH (character)
Case '.' : Increment punctuationCounter
Case '!' : Increment punctuationCounter
Case '?' : Increment punctuationCounter
```

此时你意识到，说明中未指明百分比是基于读取的字符总数（包括不属于任何类别的字符），还是基于属于五个类别的字符总数。你决定假设所有字符都应被计数。因此，你向该模块添加一个 Else 分支，用于递增一个计数器（名为 allElseCounter），以计算不属于五个类别之一的所有字符。此假设需要添加到程序中。此计数可以放在 Switch 语句的 default 选项中。

### 计算并打印百分比

```
Set Total to sum of 6 counters
Print "Percentage of uppercase letters:", uppercaseCounter / Total * 100
Print "Percentage of lowercase letters:", lowercaseCounter / Total * 100
Print "Percentage of decimal digits:", digitCounter / Total * 100
Print "Percentage of blanks:", blankCounter / Total * 100
Print "Percentage of end-of-sentence punctuation:", punctuationCounter / Total * 100
```

## 问题解决案例研究

## 模块结构图

![](img/072322c3be4443731901ac3fb2a79d1a_361_0.png)

// Rich Uncle Program
// Percentage of characters in the file that belong to five categories:
// uppercase characters, lowercase characters, decimal digits, blanks,
// and end-of-sentence punctuation marks
// Assumptions: Input file is not empty and percentages are based
// on total number of characters in the file
////////////////////////////////////////////////////////////////////////////////
#include <fstream>
#include <iostream>
#include <iomanip>
#include <cctype>
using namespace std;
int main()
{
   // Prepare files for reading and writing
   ifstream text;
   char character;

   // Declare and initialize counters
   int uppercaseCounter = 0;   // Number of uppercase letters
   int lowercaseCounter = 0;   // Number of lowercase letters
   int blankCounter = 0;       // Number of blanks
   int digitCounter = 0;       // Number of digits
   int punctuationCounter = 0; // Number of end-of-sentence punctuation: '.', '?', '!'
   int allElseCounter = 0;     // Remaining characters

   string inFileName;          // User-specified input file name
   cout << "Enter the name of the file to be processed" << endl;
   cin >> inFileName;
   text.open(inFileName.c_str());
   if (!text)
   {
      cout << "File did not open successfully." << endl;
      return 1;
   }
}
