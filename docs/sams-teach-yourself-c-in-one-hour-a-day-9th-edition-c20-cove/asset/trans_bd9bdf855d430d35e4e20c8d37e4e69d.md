

第 7 行和第 12 行中的 `sizeof(...)` 表明，即使显示的数据发生了很大变化，数组的大小也未改变。

### 注意

> 如果在清单 4.5 中声明并初始化字符数组时忘记在第 5 行添加 `\0`，那么打印 "Hello World" 后，输出中可能会包含乱码字符。这是因为 `std::cout` 在打印数组时不会停止，直到遇到空字符为止，即使这意味着超出数组的边界。
>
> 此错误可能导致程序崩溃，在某些情况下，还可能危及系统的稳定性。

C 风格字符串充满危险。清单 4.6 演示了使用此类字符串所涉及的风险。

## 输入

## 清单 4.6 使用 C 风格字符串和用户输入的风险应用程序

```
#include<iostream>
#include<string.h>
using namespace std;
int main()
{
    cout << "Enter a word NOT longer than 20 characters:" << endl;

    char userInput [21];
    cin >> userInput;

   cout << "Length of your input was: " << strlen (userInput) << endl;

    return 0;
}
```

## 输出

Enter a word NOT longer than 20 characters:
Don'tUseThisProgram
Length of your input was: 19

## 分析

危险在输出中可见。程序恳请用户不要输入超过 20 个字符的数据。之所以这样做，是因为在第 7 行声明的用于存储用户输入的字符缓冲区具有固定的—静态的—21 个字符的长度。因为字符串中的最后一个字符需要是空终止符（`'\0'`），缓冲区存储的文本最大长度为 20 个字符。但是，`cin` 不会验证正在使用的字符数组 `userInput` 的长度，因此如果用户输入的单词长度为 21 个字符或更长，它将超出其边界。

### 提示

数组边界被越界的错误称为 *缓冲区溢出*。除了危及应用程序的稳定性之外，缓冲区溢出还被视为一种漏洞，会使您的 C++ 应用程序变得不安全。

请注意在第 10 行使用 `strlen()` 来计算字符串的长度。`strlen()` 遍历字符数组并计算跨过的字符数，直到到达指示字符串结束的空终止符。此空终止符已由 `cin` 插入到用户输入的末尾。`strlen()` 的这种行为使其变得危险，因为如果用户提供的文本超过了上述限制，它很容易越过字符数组的边界。解决此问题的一种方法是实现一个检查，确保不会越过字符缓冲区的限制。第 6 课中的清单 6.2 实现了这样的检查。

### 注意

用 C 语言（或由具有强大 C 语言背景的程序员使用 C++ 语言）编写的应用程序通常会使用字符串复制函数（如 `strcpy()`）、连接函数（如 `strcat()`）和 `strlen()` 来确定字符串的长度，以及其他此类函数。

这些函数以 C 风格字符串作为输入，并且很危险，因为它们会查找空终止符，并且如果程序员没有确保存在终止空字符，则可能会超出其正在使用的字符数组的边界。

但是，首选方法是避免对字符串操作使用字符数组。请改用 C++ 标准库类 `std::string`。

## C++ 字符串：使用 `std::string`

C++ 标准字符串是处理文本输入以及执行连接等字符串操作的一种高效且更安全的方法。`std::string` 的大小不像 C 风格字符串的 `char` 数组实现那样是静态的，在需要存储更多数据时可以动态扩展。清单 4.7 展示了使用 `std::string` 来操作字符串数据。

## 输入

## 清单 4.7 使用 std::string 初始化、存储用户输入、复制、连接并确定字符串长度

```
#include <iostream>
#include <string>
using namespace std;

int main()
{
  string greetString ("Hello std::string!");
  cout << greetString << endl;
  cout << "Enter a line of text: " << endl;
  string firstline;
  getline(cin, firstline);
  cout << "Enter another: " << endl;
  string secondLine;
  getline(cin, secondLine);
  cout << "Result of concatenation: " << endl;
  string concatString = firstline + " " + secondLine;
  cout << concatString << endl;
  cout << "Copy of concatenated string: " << endl;
  string aCopy;
  aCopy = concatString;
  cout << aCopy << endl;
  cout << "Length of concat string: " << concatString.length() << endl;
  return 0;
}
```

## 输出

Hello std::string!
Enter a line of text:
I love
Enter another:
C++ strings
Result of concatenation:

I love C++ strings
Copy of concatenated string:
I love C++ strings
Length of concat string: 18

## 分析

尝试理解输出，并将其与代码中的各个元素相关联。此时，不要让新的语法特征困扰您。程序首先显示在第 7 行初始化为“Hello std::string”的字符串。然后，它要求用户输入两行文本，这些文本分别存储在第 12 行和第 16 行的变量 `firstline` 和 `secondline` 中。实际的连接很简单，看起来像第 19 行中的算术加法，甚至在第一行中添加了一个空格。复制操作是在第 24 行进行的简单赋值。通过在第 27 行对字符串调用 `length()` 来确定字符串的长度。

### 注意

要使用 C++ 字符串，需要包含头文件 `string`：

`#include <string>`

这在清单 4.7 的第 1 行中也可见。

要详细了解 `std::string` 的各种函数，请快速查看第 16 课，“STL `string` 类”。由于您尚未学习类和模板，请忽略该课中看起来不熟悉的部分，专注于理解示例的要点。

## 总结

本课教您了解数组的基础知识：它们是什么以及可以在哪里使用。您学习了如何声明数组、初始化数组、访问数组中的元素以及向数组中的元素写入值。您了解了避免超过数组的限制（也称为 `bounds`）的重要性，以避免 `buffer overflows`。您还了解了在使用输入来索引元素之前确保检查输入的重要性，以确保不会越过数组的限制。

动态数组是程序员不需要在编译时担心修正数组最大长度的数组。如果使用量低于预期最大值，这些数组允许更好的内存管理。

您还了解到，C 风格字符串是 `char` 数组的一种特殊情况，字符串的末尾由空终止字符 ‘\0’ 标记。更重要的是，您了解到 C++ 提供了一个更好的选择 `std::string`，它提供了方便的实用函数，使您能够确定长度、连接并执行类似操作。

## 问答

### Q. 如果有选择，您会使用需要空终止符的 C 风格字符串吗？
A. 会，但前提是有人把枪抵在您的头上。C++ `std::string` 要安全得多，并提供了应该让任何优秀程序员远离使用 C 风格字符串的功能。

### Q. 字符串的长度是否包括末尾的空终止符？
A. 不包括。字符串 "Hello World" 的长度是 11，包括空格，但不包括标记末尾的（不可见的）空字符。

### Q. 好吧，我仍然想在定义的 `char` 数组中使用 C 风格字符串。我使用的数组大小应该是多少？
A. 使用 C 风格字符串的复杂之处之一在于此。数组的大小应比它将包含的最大字符串的大小大 1。这是必不可少的，以便它能容纳最长字符串末尾的空字符。如果 "Hello World" 是您的 `char` 数组将持有的最大字符串，那么数组的长度需要为 11 + 1 = 12 个字符。显然，这个数组不太适合包含用户输入，因为用户很容易超过其边界并导致缓冲区溢出。

## 工作坊

工作坊提供测验问题，以帮助您巩固对所学内容的理解，并提供练习，让您有机会使用所学内容。在查看附录 E 中的答案之前，请尝试回答测验和练习问题，并确保您理解答案后再继续下一课。

## 测验

- 1. 检查清单 4.1 中的数组 `myNumbers`。该数组中第一个和最后一个元素的索引是什么？
- 2. 如果需要允许用户输入字符串，您会使用 C 风格字符串吗？
- 3. 编译器在 `"\0"` 中看到多少个字符？
- 4. 您忘记在 C 风格字符串末尾添加空终止符。使用它时会发生什么？
- 5. 查看清单 4.4 中 `vector` 的声明，并尝试编写一个包含 `char` 类型元素的动态数组。

## 练习

- 1. 声明一个表示棋盘方格的数组；该数组应为一个 `enum`，用于定义可能占据方格的棋子。

提示：`enum` 将包含枚举项（`Pawn`、`Rook`、`Bishop` 等等），从而限制数组元素可以持有的可能值范围。不要忘记，单元格也可以是空的！

