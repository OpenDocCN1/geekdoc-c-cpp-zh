

## 假设的基础知识

本书不涵盖 C 和 C++ 编程的基础知识。你应该已经能够使用循环、数组、`printf()` 和文本文件输出编写至少几个简单的 C 程序，并了解动态内存分配的基础知识。你应该知道

```
int* my_pointer = malloc( 16 * sizeof( int ) );
```

分配了足够存储 16 个整数的堆内存，并将该内存第一个字节的地址存储在 my_pointer 中。

编译器当然是最有用的 C 编程工具，但我期望你已经知道如何使用你选择的编译器编译和链接一个简单的程序，例如

```
gcc main.c
```

即使你使用的是带有不同设置和标志的不同编译器，了解 GCC 或 Clang 的基础知识也是一项有帮助的技能。GCC 和 Clang 在工业界到处都在使用，几乎到处都用于编译自由和开源软件；而这些软件又被非自由的工业软件广泛使用。你在职业生涯中肯定需要编译其中一些软件。

如果你对这些主题还不熟悉，那么我建议以下内容可能是一个有用的起点：

- 查找或借一本入门级 C 编程书籍。
- 参加短期课程或跟随视频教程（我在 YouTube 上浏览的前几个结果都相当不错）。
- 跟随一些在线教程，例如 https://www.cprogramming.com/ 上的教程，这些教程可以让你免费快速上手。
- 向经验丰富的 C 程序员寻求建议、代码审查或指导。

好消息是 C 是一种相当小的语言，学习起来不需要太长时间。如果你来自另一种编程语言，这应该是相当可行的。

## 代码示例

请放心，本书中描述的工具同样适用于 C 和 C++。为了使示例片段对两种语言的版本都相当通用，本书中的代码示例使用 C99 编写，不依赖任何与 C++ 不同的特性。这应该可以在大多数编译器上作为 C 或 C++ 编译，而不需要任何特殊的编译器标志，也不需要任何重大的代码更改。

如果你需要使用 C89，你可能已经知道如何更改单行注释和任意位置声明的变量以适应你的编译器。C++ 用户可能希望显式转换 malloc() 返回的指针类型，或者可能更喜欢使用 new 而不是 malloc。

```
int* my_pointer = malloc( 16 * sizeof( int ) );
```

```
int* my_pointer = (int*)malloc( 16 * sizeof( int ) );
```

```
int* my_pointer = new int [16];
```

学习时避免从书中示例复制粘贴代码——你最好自己用自己的风格全部重写一遍。要了解每个片段如何融入一个小而完整的程序，可以在 https://github.com/capnramses/pro_programming_tools_c_cpp 上找到代码示例仓库。

## 阅读推荐

如果你喜欢类似本书的简短、有用的编程书籍，但带有创意任务：

- Ray Tracing in One Weekend (Ray Tracing Minibooks Book 1)，作者：Peter Shirley。数字版。2016 年。

- Make Your Own Neural Network，作者：Tariq Rashid。CreateSpace，2016 年。ISBN-13：978-1530826605

我认为我最强烈的推荐必须是 Peter Shirley 的 Ray Tracing In One Weekend 迷你书系列。光线追踪是一种创建 3D 图形的方法。这些书很容易上手——你可以使用本书中描述的完全相同的工具和技术编写自己的 3D 图形创建光线追踪程序——不需要花哨的显卡或库。

如果你对深度学习热潮感兴趣，Make Your Own Neural Network 是一本相当容易的实用操作指南，用于编写手写识别程序。它是基于 Python 的，但我能够根据 Python 示例相当容易地编写一个 C 版本，该版本在我的 GitHub 上：https://github.com/capnramases/neural_net_handwriting。

关于 C 编程：

- The C Programming Language, 2nd Edition，作者：Brian W. Kernighan 和 Dennis M. Ritchie。Prentice-Hall，1978 年。ISBN：0131103628。

- Expert C Programming: Deep Secrets，作者：Peter van der Linden。Prentice Hall，1994 年。ISBN-13：978-0131774292。

- https://en.wikipedia.org/wiki/C99

这些书现在相当老旧了。我主要使用 C99，它比古老的 C89（又称 C90）多出几个方便的特性。C11 也被使用，但跨编译器的支持还不够广泛。我建议在上述书籍基础上，快速阅读一下 C99 和 C11 的新特性。幸运的是 C 语言相当小，所以这只需要几分钟的阅读时间！

## 1 使用断言进行自信编程

断言是对程序状态正确性的基本运行时测试，可以为你节省大量时间。如果给定一个解析为 false 的表达式，断言会打印失败调用的文件名和行号，并引发 SIGABRT。这会在 C 中故意崩溃程序，但也可以被调试器拦截，以帮助分析失败原因。如果表达式解析为 true，则什么也不做。

![](img/e8c4aeb22c450579dda99eec88c7a48b_15_0.png)

### 为什么使用断言

- 在编写代码时测试你的逻辑假设，并捕获不正确或意外的状态。
- 代码中的断言在编码期间编写起来非常节省时间且灵活。
- 如果程序崩溃，它会迫使你立即修复问题。在编写更多代码之前修复错误始终是工作质量的好习惯。
- 以失控状态继续运行程序可能会在后续执行中导致非常复杂的错误，这些错误需要更长时间来诊断。
- 在学习时它们尤其有帮助，用于测试你对事物实际工作原理的假设，在继续之前掌握每个概念。
- 可以从发布构建中删除。在 C 或 C++ 中定义 NDEBUG 以从构建中删除所有断言。
- 可以捕获代码中其他地方的意外更改，这些更改会在以后破坏你的代码。
- 当积极使用时，可以作为正式测试程序和测试驱动开发（TDD）的替代技术。这对于经常迭代和更改的代码中的测试非常有用，因为更新正式测试框架会拖慢你的速度。

### 如何以及何时使用断言

1. 包含 `<assert.h>`
2. 调用 `assert( your_boolean_variable_or_expression_here );`
3. 运行你的程序，并检查打印输出中的中止报告。
4. 使用调试器跟踪导致断言失败的函数调用堆栈和参数值。

一个好的策略是测试每个函数的输入是否有效，例如 `NULL` 指针，或者检查用于索引数组的值是否在范围内。作为经验法则，任何你认为...

"Argh！如果这个变量是负数 / NULL / 太大 / false，代码就会崩溃！"

...的地方都是使用断言进行保护的好地方。断言现在可能会通过，但如果你保留它，断言可以在以后捕获代码中的破坏性更改。

当你的程序应该优雅地处理问题并继续运行时，断言不合适。这通常包括尝试加载文件，或者向用户报告错误更合适的情况。

```
#include <string.h>
#include <stdio.h>
#include <assert.h>
```

```
/*
将字符串中的字符更改为空终止符。
如果超出范围则断言。
PARAMS
str - 一个 char 数组。不能是 NULL 指针。
str_len - 为 str 长度分配的最大字节数。
str_index - str 中要更改为 '\0' 的字节索引。
*/
```

```
void my_str_truncate( char* str, int str_len, int str_index ) {
// 如果 str 为 NULL 则中止程序。
assert( str );
// 如果 str_index 不在允许范围内则中止
assert( str_index >= 0 && str_index < str_len );

str[str_index] = '\0';
}
```

```
int main() {
char name[10];
strncpy( name, "anton", 10 );
int new_Length = 3; // 尝试更改为 >= 10 的数字
my_str_truncate( name, 10, new_Length );
// 应该打印 "ant"
printf( "truncated: %s\n", name );

return 0;
}
```

