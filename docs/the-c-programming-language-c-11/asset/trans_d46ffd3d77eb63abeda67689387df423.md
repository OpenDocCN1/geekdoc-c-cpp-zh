

[Stroustrup,2008] B. Stroustrup: 使用 C++ 进行编程——原理与实践. Addison-Wesley. 2009. ISBN 0-321-54372-6.

[Stroustrup,2010a] B. Stroustrup: C++11 常见问题解答. www.stroustrup.com/C++11FAQ.html.

[Stroustrup,2010b] B. Stroustrup: C++0x“移除概念”决定. Dr. Dobb’s Journal. 2009 年 7 月.

[Stroustrup,2012a] B. Stroustrup 和 A. Sutton: STL 的概念设计. WG21 技术报告 N3351==12-0041. 2012 年 1 月.

[Stroustrup,2012b] B. Stroustrup: 基础设施的软件开发. Computer. 2012 年 1 月. doi:10.1109/MC.2011.353.

[Sutton,2011] A. Sutton 和 B. Stroustrup: C++ 概念库设计. SLE 2011 论文集（软件语言工程国际会议）. 2011 年 7 月.

[Tanenbaum,2007] Andrew S. Tanenbaum: 现代操作系统，第三版. Prentice Hall. Upper Saddle River, New Jersey. 2007. ISBN 0-13-600663-9.

[Tsafrir,2009] Dan Tsafrir 等: 为更快更小的程序最小化泛型类内的依赖. ACM OOPSLA’09. 2009 年 10 月.

[Unicode,1996] Unicode 联盟: Unicode 标准，2.0 版. Addison-Wesley. Reading, Massachusetts. 1996. ISBN 0-201-48345-9.

[UNIX,1985] UNIX 分时系统: 程序员手册. 研究版，第十版. AT&T 贝尔实验室，Murray Hill, New Jersey. 1985 年 2 月.

[Vandevoorde,2002] David Vandevoorde 和 Nicolai M. Josuttis: C++ 模板：完整指南. Addison-Wesley. 2002. ISBN 0-201-73484-2.

[Veldhuizen,1995] Todd Veldhuizen: 表达式模板. C++ 报告. 1995 年 6 月.

[Veldhuizen,2003] Todd L. Veldhuizen: C++ 模板是图灵完备的. Indiana University Computer Science Technical Report. 2003.

[Vitter,1985] Jeffrey Scott Vitter: 带水库的随机采样. ACM Transactions on Mathematical Software, Vol. 11, No. 1. 1985.

[WG21] ISO SC22/WG21 C++ 编程语言标准委员会: 文档存档. www.open-std.org/jtc1/sc22/wg21.

[Williams,2012] Anthony Williams: C++ 并发编程实战——实用多线程. Manning Publications Co. ISBN 978-1933988771.

[Wilson,1996] Gregory V. Wilson 和 Paul Lu（编辑）: 使用 C++ 进行并行编程. The MIT Press. Cambridge, Mass. 1996. ISBN 0-262-73118-5.

[Wood,1999] Alistair Wood: 数值分析导论. Addison-Wesley, Reading, Massachusetts. 1999. ISBN 0-201-34291-X.

[Woodward,1974] P. M. Woodward 和 S. G. Bond: Algol 68-R 用户指南. Her Majesty’s Stationery Office. London. 1974.

## C++ 导览：基础

> 首先，我们要杀掉所有语言律师。
> ——《亨利六世》第二部

- 简介
- 基础
  - Hello, World!；类型、变量和算术；常量；测试和循环；指针、数组和循环
- 用户定义的类型
  - 结构体；类；枚举
- 模块化
  - 分离编译；命名空间；错误处理
- 后记
- 建议

### 2.1 简介

本章及接下来三章的目的是让你了解 C++ 是什么，而不深入大量细节。本章非正式地介绍 C++ 的表示法、C++ 的内存和计算模型，以及将代码组织成程序的基本机制。这些是 C 中最常见的、有时被称为过程式编程的风格所支持的语言设施。第 3 章接着介绍 C++ 的抽象机制。第 4 章和第 5 章给出了标准库设施的示例。

假设你之前有过编程经验。如果没有，请在继续阅读前考虑先读一本教材，例如《使用 C++ 进行编程——原理与实践》（Stroustrup,2009）。即使你之前有过编程经验，你使用的语言或编写的应用程序也可能与这里介绍的 C++ 风格截然不同。如果你觉得这个“闪电导览”令人困惑，请跳到从第 6 章开始的更系统的介绍。

这个 C++ 导览使我们免受严格自底向上介绍语言和库设施的束缚，即使在早期章节也能使用丰富的设施。例如，循环直到第 10 章才会详细讨论，但在那之前很久就会以明显的方式使用。同样，类、模板、自由存储使用和标准库的详细描述分布在许多章节中，但标准库类型，如 **向量**、 *字符串*、 **复数**、 **映射**、 **唯一指针** 和 *ostream*，会在需要时自由使用，以改进代码示例。

打个比方，可以把它想象成一次城市短途观光，例如哥本哈根或纽约。仅用几个小时，你就能快速浏览主要景点，听几个背景故事，并通常得到一些关于接下来该看什么的建议。这样的导览结束后，你并 *不* 了解这座城市。你并 *不* 理解你所看到和听到的一切。要真正了解一座城市，你必须在其中生活，通常要好几年。不过，运气好的话，你会获得一些概览，了解这座城市有什么特别之处，以及哪些内容可能对你有意思。导览结束后，真正的探索才刚刚开始。

这个导览将 C++ 呈现为一个整体，而不是分层蛋糕。因此，它不会将语言特性标记为存在于 C 中、属于 C++98 或 C++11 中的新特性。此类历史信息可以在 §1.4 和第 44 章中找到。

### 2.2 基础

C++ 是一种编译型语言。要使程序运行，其源代码必须经过编译器处理，生成目标文件，再由链接器将其组合成可执行程序。一个 C++ 程序通常由许多源代码文件组成（通常简称为 *源文件*）。

![](img/998771956065977f4779cce408a47b13_52_0.png)

可执行程序是为特定的硬件/系统组合创建的；它不可移植，例如，从 Mac 移植到 Windows PC。当我们谈论 C++ 程序的可移植性时，通常指的是源代码的可移植性；也就是说，源代码可以在各种系统上成功编译和运行。

ISO C++ 标准定义了两种实体：

- *核心语言特性*，例如内置类型（如 **字符型** 和 **整型**）和循环（如 *for* 语句和 *while* 语句）
- *标准库组件*，例如容器（如 **向量** 和 **映射**）和 I/O 操作（如 *<<* 和 *getline*）

标准库组件是每个 C++ 实现提供的完全普通的 C++ 代码。也就是说，C++ 标准库可以用 C++ 本身实现（并且确实如此，仅极少数使用机器码，例如用于线程上下文切换）。这意味着 C++ 足够富有表现力且高效，足以应对最苛刻的系统编程任务。

C++ 是一种静态类型语言。也就是说，每个实体（例如对象、值、名称和表达式）的类型必须在其使用点为编译器所知。对象的类型决定了适用于它的操作集合。

### 2.2.1 Hello, World！

最小的 C++ 程序是

```
int main() { } // the minimal C++ program
```

这定义了一个名为 main 的函数，它不接受参数且不执行任何操作（§15.4）。

花括号，{ }，在 C++ 中用于表达式分组。在这里，它们表示函数体的开始和结束。双斜杠，//，开始一个延续到行尾的注释。注释是给人类读者看的；编译器会忽略注释。

每个 C++ 程序必须恰好有一个名为 main() 的全局函数。程序通过执行该函数来启动。main() 返回的 int 值（如果有）是程序返回给“系统”的返回值。如果未返回任何值，系统将接收一个表示成功完成的值。main() 返回非零值表示失败。并非每个操作系统和执行环境都使用该返回值：基于 Linux/Unix 的环境通常会使用，但基于 Windows 的环境很少使用。

通常，程序会产生一些输出。下面是一个输出 Hello, World! 的程序：

```
#include <iostream>

int main()
{
    std::cout << "Hello, World!\n";
}
```

行 #include <iostream> 指示编译器包含 iostream 中的标准流 I/O 设施的声明。如果没有这些声明，表达式

```
std::cout << "Hello, World!\n";
```

将毫无意义。运算符 <<（“输出到”）将其第二个参数写入其第一个参数。在这里，字符串字面量 “Hello, World!\n” 被写入标准输出流 std::cout。字符串字面量是由双引号括起来的字符序列。在字符串字面量中，反斜杠字符 \ 后跟另一个字符表示一个单一的“特殊字符”。在这里，\n 是换行符，因此写入的字符是 Hello, World! 后跟一个换行符。

std:: 指定名称 cout 位于标准库命名空间中（§2.4.2，第 14 章）。讨论标准特性时，我通常省略 std::；§2.4.2 展示了如何在不显式限定的情况下使命名空间中的名称可见。

基本上所有可执行代码都放在函数中，并直接或间接从 main() 调用。例如：

```
#include <ostream>
using namespace std;        // make names from std visible without std:: (§2.4.2)

double square(double x)     // square a double precision floating-point number
{
    return x*x;
}
```

