

## for each 循环

我讨论过的所有循环语句都同样适用于 C++/CLI 程序，而 C++/CLI 语言还为你提供了一种名为 for each 循环的额外循环类型。此循环也适用于 Visual C++ 2010 中的原生 C++ 代码，尽管从形式上讲，for each 循环并不是 ISO/IEC 标准 C++ 语言的一部分。for each 循环专门用于遍历特定对象集合中的所有对象，由于你尚未学习这些内容，我在此仅简要介绍 for each 循环，并在本书稍后部分进一步详细阐述。

由于你对 String 对象（代表一组字符）已经略知一二，可以使用 for each 循环遍历字符串中的所有字符。让我们尝试一个示例。

### 尝试一下：使用 for each 循环访问字符串中的字符

创建一个名为 Ex3_17 的新 CLR 控制台程序项目，并将代码修改为以下内容：

![](img/285328c3dc38864544b261ce1963585c_202_0.png)

```
// Ex3_17.cpp : main project file.

// Analyzing a string using a for each loop

#include "stdafx.h"
using namespace System;

int main(array<System::String ^> ^args)
{
    int vowels(0), consonants(0);
    String^ proverb(L"A nod is as good as a wink to a blind horse.");

    for each(wchar_t ch in proverb)
    {
        if(Char::IsLetter(ch))
        {
            ch = Char::ToLower(ch);        // Convert to lowercase
            switch(ch)
            {
                case 'a': case 'e': case 'i': case 'o': case 'u':
                    ++vowels;
                    break;
                default:
                    ++consonants;
                    break;
            }
        }
    }

    Console::WriteLine(proverb);
    Console::WriteLine(L"The proverb contains {0} vowels and {1} consonants.", vowels, consonants);

    return 0;
}
```

本示例生成以下输出：

```
A nod is as good as a wink to a blind horse.
The proverb contains 14 vowels and 18 consonants.
```

### 工作原理

该程序统计 proverb 变量引用的字符串中元音和辅音的数量。程序通过使用 for each 循环遍历字符串中的每个字符来实现这一点。首先，你定义两个用于累计元音总数和辅音总数的变量。

```
int vowels(0), consonants(0);
```

在底层，两者均为 C++/CLI Int32 类型，用于存储 32 位整数。

接下来，你定义要分析的字符串。

```
String^ proverb(L"A nod is as good as a wink to a blind horse.");
```

proverb 变量的类型为 String^，描述为“String 句柄”类型；句柄用于存储由 CLR 管理的垃圾回收堆上对象的位置。当我们深入 C++/CLI 类类型时，你将了解更多关于句柄和 String^ 类型的内容；目前，只需知道这是用于存储字符串的 C++/CLI 变量的类型。

遍历 proverb 变量引用的字符串中字符的 for each 循环形式如下：

```
for each(wchar_t ch in proverb)
{
    // Process the current character stored in ch...
}
```

proverb 字符串中的字符是 Unicode 字符，因此你使用 wchar_t 类型（等效于 Char 类型）的变量来存储它们。循环会将 proverb 字符串中的字符依次存储在循环变量 ch 中，该变量为 C++/CLI Char 类型。该变量局限于循环内部——换句话说，它仅在循环块中存在。第一次迭代时，ch 包含字符串中的第一个字符；第二次迭代时，它包含第二个字符；第三次迭代时，它包含第三个字符，依此类推，直到所有字符都被处理完毕且循环结束。

在循环内部，你通过 if 表达式判断字符是否为字母：

```
if(Char::IsLetter(ch))
```

如果参数（在此例中为 ch）是字母，Char::IsLetter() 函数返回 true，否则返回 false。因此，仅当 ch 包含字母时，if 后面的块才会执行。这是必要的，因为你不希望将标点符号字符当作字母来处理。

在确定 ch 确实是字母后，你使用以下语句将其转换为小写：

```
ch = Char::ToLower(ch); // Convert to lowercase
```

这使用了 .NET Framework 库中的 `Char::ToLower()` 函数，该函数返回参数（在此例中为 `ch`）的小写等效字符。如果参数已经是小写，则函数只返回相同的字符代码。通过将字符转换为小写，你无需随后分别测试大写和小写元音。

你在 `switch` 语句中确定 `ch` 包含的是元音还是辅音。

```
switch(ch)
{
    case 'a': case 'e': case 'i': case 'o': case 'u':
    ++vowels;
    break;
    default:
    ++consonants;
    break;
}
```

对于 `ch` 为元音的五种情况中的任何一种，你递增 `vowels` 中存储的值；否则，你递增 `consonants` 中存储的值。这个 `switch` 会针对 `proverb` 中的每个字符执行，因此当循环结束时，`vowels` 包含字符串中的元音数量，而 `consonants` 包含辅音数量。然后你使用以下语句输出结果：

```
Console::WriteLine(proverb);
Console::WriteLine(L"The proverb contains {0} vowels and {1} consonants.",
vowels, consonants);
```

在最后一条语句中，`vowels` 的值替换字符串中的 "{0}"，`consonants` 的值替换 "{1}"。这是因为紧随第一个格式字符串参数之后的参数是通过从 0 开始的索引值来引用的。

## 摘要

在本章中，你学习了在 C++ 程序中进行决策所需的所有基本机制。比较值并更改程序执行流程的能力，正是计算机与简单计算器的区别所在。你需要对所讨论的所有决策语句感到熟悉，因为它们都被非常频繁地使用。你还学习了重复执行一组语句的所有设施。循环是一种基本的编程技术，你在编写的每个重要程序中都需要使用它。你会发现，在原生 C++ 中最常使用 `for` 循环，紧随其后的是 `while` 循环。C++/CLI 中的 `for each` 循环通常比其他循环形式更高效，因此请务必在可能的地方使用它。

## 练习

你可以从 www.wrox.com 下载本书中示例的源代码以及以下练习的解答。

- 1. 编写一个程序，从 `cin` 读取数字并对其求和，当输入 0 时停止。使用 `while`、`do-while` 和 `for` 循环构建此程序的三个版本。

- 2. 编写一个 ISO/IEC C++ 程序，从键盘读取字符并统计元音。当遇到 Q（或 q）时停止计数。使用不定循环获取字符，并结合 `switch` 语句进行计数。

- 3. 编写一个程序，按列打印从 2 到 12 的乘法表。

- 4. 假设在程序中，你希望根据两个属性设置“文件打开模式”变量：文件类型（可以是文本或二进制），以及你打算以读取、写入或追加数据的方式打开文件。使用位运算符（`&` 和 `|`）和一组标志，设计一种方法，允许单个整数变量设置为两个属性的任何组合。编写一个程序来设置此类变量，然后对其进行解码，针对属性的所有可能组合打印出其设置。

- 5. 将 Ex3_2 重写为 C++/CLI 程序——你可以使用 `Console::ReadKey()` 从键盘读取字符。

- 6. 编写一个 CLR 控制台程序，定义一个字符串（作为 `String*` 类型），然后分析字符串中的字符，以发现大写字母的数量、小写字母的数量、非字母字符的数量以及字符串中的字符总数。

