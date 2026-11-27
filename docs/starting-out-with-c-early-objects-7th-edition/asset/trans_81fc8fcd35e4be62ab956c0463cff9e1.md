

名为 endl 的操纵符（发音为 "end-line" 或 "end-L"）。程序 2.5 这样做。

## 程序 2.5

```cpp
// A well-adjusted printing program
#include <iostream>
using namespace std;

int main()
{
    cout << "The following items were top sellers" << endl;
    cout << "During the month of June" << endl;
    cout << "Computers" << endl;
    cout << "Coffee" << endl;
    cout << "Aspirin" << endl;
    return 0;
}
```

### 程序输出

以下商品是畅销商品
六月期间
电脑
咖啡
阿司匹林

![](img/c9f24889fd2f47832bbfd58a740f2229_105_0.png)

注意：endl 中的最后一个字符是小写字母 l，而不是数字 1。

每次 cout 遇到 endl 流操纵符时，它都会将输出推进到下一行的开头，以便后续打印。该操纵符可以插入发送到 cout 的字符流中的任何位置，位于双引号之外。请注意，endl 也用于输出的最后一行末尾。

使后续输出在新行开始的另一种方法是在正在输出的字符串中插入 \n。程序 2-6 这样做。

## 程序 2-6

```cpp
// This program demonstrates a printing program
#include <iostream>
using namespace std;

int main()
{
   cout << "The following lines were top sellers\n";
   cout << "during the month of June:\n";
   cout << "Computer games\n";
   cout << "Coffee\n";
   cout << "Aspirin\n";
   return 0;
}
```

```
Program Output
The following lines were top sellers
during the month of June:
Computer games
Coffee
Aspirin
```

这是转义序列的一个示例。转义序列写为反斜杠字符 (\) 后跟一个或多个控制字符，用于控制输出的显示方式。C++ 中有许多转义序列。换行转义序列 (\n) 只是其中之一。

当 cout 在字符串中遇到 \n 时，它不会在屏幕上打印它，而是将其解释为将输出光标推进到下一行的特殊命令。你可能已经注意到，插入转义序列比使用 endl 需要更少的敲击。这就是为什么一些程序员更喜欢它。

转义序列使你能够更好地控制程序输出信息的方式。表 2-2 列出了其中一些。

## 表 2-2 常见转义序列

| 转义序列 | 名称 | 描述 |
|---|---|---|
| \n | 换行 | 导致光标移到下一行，以便后续打印。 |
| \t | 水平制表符 | 导致光标跳到下一个制表位。 |
| \a | 警报 | 导致计算机发出蜂鸣声。 |
| \b | 退格 | 导致光标退格，或向左移动一个位置。 |
| \r | 回车 | 导致光标移到当前行开头，但不移到下一行。 |
| \\ | 反斜杠 | 导致打印一个反斜杠。 |
| \' | 单引号 | 导致打印一个单引号。 |
| \" | 双引号 | 导致打印一个双引号。 |

C++初学者常见的错误是，在尝试编写转义序列时使用正斜杠 (/) 而不是反斜杠 (\\)。这行不通。例如，请看下面这行代码：

```
cout << "This won't/work\nsee what I mean?"; // Error!
```

因为程序员不小心写成了 /n 而不是 \n，cout 只会在屏幕上显示 /n 字符，而不是开始新的一行输出。这段代码将产生以下输出：

```
This won't/work\nsee what I mean?
```

另一个常见的错误是忘记将 \n 放在引号内。例如，以下代码无法编译：

```
cout << "Good-bye" \\n;          // Error!
cout << "Good-bye\\n";         // This code will not compile.
```

我们可以通过将 \\n 序列放在字符串字面量内来纠正代码，如下所示：

```
cout << "Goodbye!";          // This will work.
```

cout << "Hello!";
总结，不要混淆反斜杠 (\) 与正斜杠 (/)。转义序列必须以反斜杠开头，放在引号内，并且反斜杠与控制字符之间不能有空格。

## 2.3 #include 指令

概念：#include 指令会将另一个文件的内容插入到程序中。

现在是扩大我们对 #include 指令讨论的好时机。以下行出现在每个示例程序的顶部附近。

```
#include <iostream>
```

任何使用 cout 对象的程序都必须包含头文件 iostream。这是因为 cout 不是 C++ 语言“核心”的一部分。具体来说，它是输入输出流库的一部分。头文件 iostream 包含描述 iostream 对象的信息。没有它，编译器将不知道如何正确编译使用 cout 的程序。

预处理器指令不是 C++ 语句。它们是发送给预处理器的命令，预处理器在编译器之前运行（因此得名“预处理器”）。预处理器的工作是以一种方便程序员的方式设置程序。

例如，任何使用 cout 对象的程序都必须包含 iostream 文件中发现的大量设置信息。程序员可以将所有这些信息键入程序，但这太耗时了。另一种方法是使用编辑器将信息“剪切并粘贴”到程序中，但这仍然效率低下。解决方案是让预处理器自动插入 iostream 的内容。

警告：不要在预处理器指令末尾使用分号。因为预处理器指令不是 C++ 语句，所以不需要分号。事实上，在许多情况下，如果预处理器指令以分号结尾，会导致错误。

#include 指令必须始终包含文件名。预处理器将在 #include 指令出现的位置将文件的全部内容插入到程序中。编译器实际上并不“看到” #include 指令。相反，它只看到预处理器插入的文本，就好像程序员在那里键入了它一样。

头文件中包含的代码是 C++ 代码。通常它描述像 cout 这样的复杂对象。稍后你将学习创建自己的头文件。

## 检查点

2.3 以下 cout 语句包含错误。

```
cout << "red" << "blue" << "green" << endl;
```

将其更正，以便显示一个颜色列表，每行一个项目。

2.4 以下代码行在屏幕上会显示什么输出？

"The works of Molière" 的代码包含
以下内容：
"La Tartuffe" 的代码是 "edi"
"The Misanthrope" 的代码是 "edi"
"The Miser" 的代码是 "edi"

2.5 在纸上编写一个程序，在第一行显示你的姓名，第二行显示你的街道地址，第三行显示你的城市、州和邮政编码，第四行显示你的电话号码。通过输入、编译和运行程序来测试你的程序。

## 2.4 标准 C++ 和预标准 C++

概念：在语言标准化之前编写的 C++ 程序可能与当今编写的程序略有不同。

C++ 现在是一种标准化的编程语言，但并非一直如此。多年来，该语言不断发展，因此，目前使用两种 C++ 风格：旧风格和新风格。编写 C++ 代码的风格。新风格是使用标准 C++ 编写程序的方式，而旧风格是通常使用预标准 C++ 编写程序的方式。尽管旧风格和新风格之间存在差异，但差异很微妙。你必须识别它们。当你作为计算机科学专业人士工作时，很可能会看到以旧风格编写的程序。

### 旧式头文件

在旧式 C++ 中，所有头文件都以 ".h" 扩展名结尾。例如，在预标准 C++ 程序中，包含 iostream 头文件的语句写作如下

```
#include <iostream.h>
```

