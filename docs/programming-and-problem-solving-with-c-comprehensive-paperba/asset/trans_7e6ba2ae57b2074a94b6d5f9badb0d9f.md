

stream)。>> 运算符还负责在字符串末尾添加空字符。例如，假设我们有以下代码：

```cpp
char firstName[31]; // Room for 30 characters plus '\0'
char lastName[31];
cin >> firstName >> lastName;
```

如果输入流最初如下所示（其中 0 表示空格）：

```
00JohnSmith00025
```

然后我们的输入语句将 'J'、'o'、'h'、'n' 和 '\0' 存储到 firstName[0] 到 firstName[4]；将 'S'、'm'、'i'、't'、'h' 和 '\0' 存储到 lastName[0] 到 lastName[5]；并将输入流留作

```
00025
```

然而，>> 运算符有两个潜在缺点。

- 1. 如果数组不足以容纳输入字符序列（以及 '\0'），>> 运算符将继续将字符存储到数组末尾之后的内存中。
- 2. >> 运算符不能用于输入包含空格的字符串。（一旦遇到第一个空白字符，它就会停止读取。）

为了克服这些限制，我们可以使用 istream 类成员函数 get 的一个变体。我们已经使用过 get 函数来输入单个字符，即使它是空白字符：

```cpp
cin.get(inputChar);
```

get 函数也可用于输入 C 字符串，在这种情况下，函数调用需要两个参数。第一个是数组名，第二个是 int 表达式。

```cpp
cin.get(myStr, charCount + 1);
```

get 函数不会跳过前导空白字符，并继续读取，直到读取了 charCount 个字符或遇到换行符 '\n'，以先发生者为准。然后它在字符串末尾追加空字符。使用以下语句

```cpp
char oneLine[81]; // Room for 80 characters plus '\0'
cin.get(oneLine, 81);
```

get 函数读取并存储整个输入行（最多 80 个字符），包括嵌入的空格。如果行少于 80 个字符，读取在 '\n' 处停止但不消耗它。换行符现在是输入流中等待的第一个字符。要读取两个连续行的字符串，有必要消耗换行符：

```cpp
char dummy;
cin.get(string1, 81);
cin.get(dummy); // Consume newline before next "get"
cin.get(string2, 81);
```

第一个函数调用读取字符直到（但不包括）'\n'。如果省略 dummy 的输入，则 string2 的输入将不读取任何字符，因为 '\n' 将立即成为流中等待的第一个字符。

最后，ignore 函数与 get 函数配合使用很有用。语句

```cpp
cin.ignore(200, '\n');
```

表示最多跳过 200 个输入字符，但如果读取了换行符则停止。（换行符由此函数消耗。）如果程序从用户处输入一个长字符串但只想保留响应的前四个字符，以下是一种方法：

```cpp
char response[5]; // Room for 4 characters plus '\0'
cin.get(response, 5); // Input at most 4 characters
cin.ignore(100, '\n'); // Skip remaining chars up to and // including '\n'
```

最后一语句中的值 100 是任意的。任何“足够大”的数字都可以。

下表总结了读取 C 字符串时 >> 运算符与 get 函数之间的区别：

| 语句 | 是否跳过前导空白？ | 何时停止读取？ |
|---|---|---|
| `cin >> inputStr;` | 是 | 在第一个尾随空白字符处（该字符不被消耗） |
| `cin.get(inputStr, 21);` | 否 | 当读取了 20 个字符或遇到 `'\n'` 时（该字符不被消耗） |

某些库函数和系统提供类的成员函数要求以 C 字符串作为参数。一个例子是 ifstream 类的名为 open 的成员函数。要打开文件，我们将文件名作为 C 字符串（可以是常量或变量）传递：

```cpp
ifstream file1;
ifstream file2;
char fileName[51]; // Max. 50 characters plus '\0'
file1.open("students.dat");
cin.get(fileName, 51); // Read at most 50 characters
cin.ignore(100, '\n'); // Skip rest of input line
file2.open(fileName);
```

如果文件名包含在 string 类对象中，我们仍然可以使用 open 函数，前提是使用 string 类的名为 c_str 的成员函数将字符串转换为 C 字符串：

```cpp
ifstream inFile;
string fileName;
cin >> fileName;
inFile.open(fileName.c_str());
```

比较这两段代码，你可以观察到 string 类相对于 C 字符串的一个主要优势：string 类对象中的字符串长度无界，而 C 字符串的长度受数组大小限制，该大小在编译时固定。

## H.3 C 字符串库例程

通过头文件 <cstring>，C++ 标准库提供了大量 C 字符串操作。在本节中，我们讨论其中三个库函数：strlen，返回字符串长度；strcmp，使用小于、等于和大于关系比较两个字符串；以及 strcpy，将一个字符串复制到另一个字符串。以下是 strlen、strcmp 和 strcpy 的摘要：

| 头文件 | 函数 | 函数值 | 效果 |
|:---|:---|:---|:---|
| <cstring> | strlen(str) | str 的整数长度（不包括 '\0'） | 计算 str 的长度 |
| <cstring> | strcmp(str1, str2) | 如果 str1 < str2，则为小于 0 的整数<br>如果 str1 == str2，则为整数 0<br>如果 str1 > str2，则为大于 0 的整数 | 比较 str1 和 str2 |
| <cstring> | strcpy(toStr, fromStr) | toStr 的基址（通常被忽略） | 将 fromStr（包括 '\0'）复制到 toStr，覆盖原有内容；toStr 必须足够大以容纳结果 |

strlen 函数类似于我们之前编写的 StrLength 函数。它返回终止 '\0' 之前 C 字符串中的字符数。以下是函数调用示例：

```cpp
#include <cstring>
...
char subject[] = "Computer Science";
cout << strlen(subject); // Prints 16
```

strcpy 例程很重要，因为 C 字符串不允许使用 = 运算符进行聚合赋值。在以下代码片段中，我们展示了执行字符串复制的错误方式和正确方式。

```cpp
#include <cstring>
...
char myStr[100];
...
myStr = "Abracadabra"; // No
strcpy(myStr, "Abracadabra"); // Yes
```

在 strcpy 的参数列表中，目标字符串在左边，就像赋值操作将数据从右向左传输一样。调用者有责任确保目标数组足够大以容纳结果。

从技术上讲，strcpy 函数是一个返回值的函数；它不仅将一个 C 字符串复制到另一个字符串，还将目标数组的基址作为函数值返回。调用者想要使用此函数值的原因并不明显，我们在此不予讨论。程序员几乎总是忽略函数值，并简单地调用 strcpy，就像它是一个 void 函数一样（如我们上面所做）。你可能希望回顾第 9 章中标题为“忽略函数值”的背景信息框。

strcmp 函数用于比较两个字符串。该函数接收两个 C 字符串作为参数，并按字典顺序（即它们在字典中出现的顺序）比较它们——与比较 string 类对象时使用的顺序相同。给定函数调用 strcmp(str1, str2)，该函数返回以下 int 值之一：如果 str1 在字典顺序上小于 str2，则为负整数；如果 str1 == str2，则为值 0；如果 str1 > str2，则为正整数。负整数和正整数的精确值未指定。你只需测试结果是小于 0、等于 0 还是大于 0。以下是示例：

```cpp
if (strcmp(str1, str2) < 0) // If str1 is less than str2 . . .
```

我们只描述了标准库提供的三个字符串处理例程。这三个是最常需要的，但还有更多。如果你正在设计或维护大量使用 C 字符串的程序，你应该阅读 C++ 系统关于字符串的文档。

## H.4 string 类还是 C 字符串？

处理字符串数据时，应该使用类似 string 的类，还是应该使用 C 字符串？从清晰性、通用性和易用性的角度来看，没有可比性。使用 string 类。标准库 string 类提供无界长度字符串、聚合赋值、聚合比较、使用 + 运算符的连接等等。

然而，熟悉 C 字符串仍然很有用。在当前使用的成千上万个用 C 和 C++ 编写的软件产品中，大部分（但比例在下降）使用 C 字符串来表示字符串数据。在你下一个工作单位，如果被要求修改或升级此类软件，理解 C 字符串是必不可少的。

## 附录 I C++ char 常量

在 C++ 中，char 常量有两种不同的形式。第一种形式是由撇号（单引号）括起来的单个可打印字符：

```
'A' '8' ')' '+'
```

请注意，我们说的是可打印字符。字符集包括可打印字符和控制字符（或不可打印字符）。控制字符不打算打印。在计算机早期，包括 C 语言最初开发的时期，与计算机的主要接口通常是非常简单的打印机或显示屏。控制字符用于指导屏幕、打印机和其他硬件设备的操作。随着现代图形用户界面的出现，控制机制更加复杂，其介绍超出了本文的范围。然而，C++（和 C）仍然以向模拟旧式硬件的控制台窗口或终端程序进行输入和输出的形式保留了更简单的接口。

如果你查看附录 E 中的 ASCII 字符集列表，你会发现可打印字符是整数值为 32–126 的字符。其余字符（值为 0–31 和 127）是不可打印的控制字符。

