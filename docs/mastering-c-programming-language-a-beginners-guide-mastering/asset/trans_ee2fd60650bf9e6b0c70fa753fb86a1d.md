

## 迭代器方法

- begin(): 此方法返回指向字符串第一个字符的迭代器。
- end(): 返回指向字符串末尾的迭代器。
- rbegin(): 此方法返回指向字符串末尾的反向迭代器。
- rend(): 此方法生成指向字符串开头的反向迭代器。

## 示例：

```cpp
// C++ code to demonstrate the working of
// begin(), end(), rbegin(), rend()

#include<iostream>
#include<string> // for string class
using namespace std;

int main()
{
    // Initializing string
    string str = "helloeveryone";

    // Declaring iterator
    std::string::iterator it;

    // Declaring reverse iterator
    std::string::reverse_iterator it1;

    // Displaying string
    cout << "String using forward iterators: ";
    for (it=str.begin(); it!=str.end();
    it++)
    cout << *it;
    cout << endl;

    // Displaying reverse string
    cout << "Reverse string using reverse iterators: ";
    for (it1=str.rbegin(); it1!=str.rend(); it1++)
    cout << *it1;
    cout << endl;

    return 0;
}
```

## 输出：

使用正向迭代器的字符串：
helloeveryone
使用反向迭代器的反向字符串：
enoyreveolleh

## 函数操作

- copy("char array", len, pos): 此方法从参数中指定的目标字符数组复制子字符串。它有三个参数：目标 char 数组、要复制的长度以及要从中复制的字符串中的起始点。

- swap(): 将一个字符串与另一个字符串交换。

## 示例：

```cpp
// C++ code to demonstrate the working
// of
// copy() and swap()
#include<iostream>
#include<string> // for string class
using namespace std;
int main()
{
    // Initializing 1st string
    string str1 = " everyone is for college ";
    // Declaring 2nd string
    string str2 = "everyone rocks";
    // Declaring character array
    char ch[80];
    // using copy() to copy elements into char array
    // copies "everyone"
    str1.copy(ch,13,0);
    // Displaying char array
    cout << "The new copied character array is : ";
    cout << ch << endl << endl;
    // Displaying strings before swapping
    cout << "The 1st string before swapping is : ";
    cout << str1 << endl;
    cout << "The 2nd string before swapping is : ";
    cout << str2 << endl;

    // using swap() to swap string content
    str1.swap(str2);

    // Displaying strings after swapping
    cout << "The 1st string after swapping is : ";
    cout << str1 << endl;
    cout << "The 2nd string after swapping is : ";
    cout << str2 << endl;

    return 0;
}
```

## 输出：

新复制的字符数组是：
everyone

交换前的第 1 个字符串是：
everyone is for college
交换前的第 2 个字符串是：
everyone rocks
交换后的第 1 个字符串是：
everyone rocks
交换后的第 2 个字符串是：
everyone is for college

## 格式化库

文本格式化库是 printf 例程的安全且灵活的替代品。它旨在与当前的 C++ I/O 流库协同工作，重用其结构的部分内容，例如用于用户定义类型的重载插入运算符。

## 示例：

```cpp
std::string message = std::format("The answer is {}.", 42);
```

## 格式化选项包括：

| format | 在新字符串中，保存参数的结构化版本 |
| format_to | 通过输出迭代器，生成其参数的格式化表示 |
| format_to_n | 输出迭代器生成不超过大小限制的其参数的格式化表示 |
| formatted_size | 指定保存参数的格式化表示所需的字符数 |

## 可扩展性支持和实现细节：

| vformat | std::format 非模板版本中的类型擦除参数表示 |
| vformat_to | 带有类型擦除参数表示的 std::format 非模板版本 |
| basic_format_arg | 一个类模板，使用户定义的格式化程序能够访问格式化参数 |
| formatter | 某种类型的格式化规则由一个类模板定义 |

| basic_format_ | 字符串解析器格式化的条件 |
|---|---|
| parse_context_format_ | |
| parse_contextwformat_ | |
| parse_context | |
| basic_format_ | 所有格式化参数和输出迭代器 |
| context_format_ | 包含在格式化状态中 |
| contextwformat_ | |
| context | |
| visit_format_arg | 对于用户定义的格式化程序，提供一个参数 |
| | 访问接口 |
| make_format_ | 将类型擦除对象转换为格式参数 |
| argsmake_ | 引用所有格式化参数 |
| wformat_args | |
| basic_format_ | 所有格式化参数均可通过 |
| argsformat_ | 此类访问 |
| argswformat_args | |
| format_error | 格式化问题会导致抛出此类型的 |
| | 异常 |

尽管图形和语音用户界面不断发展，文本仍然是人们与计算机系统交互的最常见方式之一，编程语言也提供了多种文本格式化方法。在学习新编程语言时，我们通常从构建一个输出简单格式化内容的 "Hello, World!" 程序开始。

从 C 继承的 printf 函数族和 I/O 流库都是 C++ 中执行格式化输出的标准 API（iostreams）。由于 iostreams 具有安全性和灵活性，通常是 C++ 中创建格式化输出的首选方式，但 print 提供了某些优势，例如更自然的函数调用 API、格式化消息与参数的分离，以及通常更少的源代码和二进制代码。

## 示例：

```cpp
string message = fmt::format("Answer is {}.", 32);
```

## 设计格式的字符串语法

printf 格式字符串语法可能是计算机语言中最广泛使用的语法，且 printf 继承自 C++。printf 语法的优势在于程序员广泛熟知。然而，它在当前状态下存在若干缺陷：

- 许多格式说明符，例如 hh、h、l、j 等，仅用于传达类型信息。在类型安全的格式化中，它们是不必要的，并且会使规范和解析变得过于困难。
- 对于用户定义的类型，没有扩展语法的标准机制。
- 各种实现之间存在细微差别。例如，某些系统不接受 POSIX 位置参数。
- 无法在自定义格式说明符中使用“百分号”，例如用于类似 put time 的时间格式化。

尽管在保持与原始 printf 格式高度相似的同时修复这些问题是可行的，但这将打破兼容性，并且可能比创建新语法更让用户感到困惑。

## 部分优势包括

- 一种一致且易于理解的微型语言，专注于格式化而非类型信息。

- 用户定义类型的可扩展性，并支持从某个位置自定义格式字符串参数。

- 支持区域特定和区域无关的格式。

- 格式化改进包括更好的对齐控制、填充字符和二进制格式。

该语法足够富有表现力，可以自动翻译大多数 printf 格式字符串。下表显示了 printf 与新语法之间的关系。

| printf | 新语法 |
|---|---|
| - | < |
| + | + |
| space | 空格 |
| # | # |
| 0 | 0 |
| hh | 未使用 |
| h | 未使用 |
| l | 未使用 |
| ll | 未使用 |
| j | 未使用 |
| z | 未使用 |
| t | 未使用 |
| L | 未使用 |
| c | c（可选） |
| s | s（可选） |
| d | d（可选） |
| i | d（可选） |
| o | o |
| x | x |
| X | X |
| u | d（可选） |
| f | f |
| F | F |
| e | e |
| E | E |
| a | a |
| A | A |
| g | g（可选） |
| G | G |
| n | 未使用 |
| p | p（可选） |

在 printf 和建议的语法中，宽度和精度的表达方式相似，区别在于前者由 * 提供运行时值，而后者则可能在括号内使用参数的索引。

大多数说明符都相同，这使得从 printf 过渡变得容易得多。对齐说明是一个显著的区别。建议的语法使用字符 `<`、`^` 和 `>` 提供左对齐、居中对齐和右对齐，这比 printf 语法更具表现力。

