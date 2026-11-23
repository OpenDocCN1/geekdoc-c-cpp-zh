

- John Vlissides. *模式孵化：设计模式应用*. Addison-Wesley Professional, 1998. ISBN: 0-201-43293-5.

  GoF 书籍的配套读物，解释如何实际应用模式。

- Eric Freeman, Bert Bates, Kathy Sierra, and Elisabeth Robson. *头脑第一：设计模式*. O'Reilly Media, 2004. ISBN: 0-596-00712-4.

  一本不仅仅列出设计模式的书。作者展示了使用模式的好坏示例，并为每个模式提供了扎实的推理依据。

- Wikipedia contributors. *软件设计模式*. Wikipedia, The Free Encyclopedia, `en.wikipedia.org/wiki/Design_pattern_(computer_science)` (2023 年 8 月 15 日访问).

  包含大量用于计算机编程的设计模式的描述。

## 操作系统

- Abraham Silberschatz, Peter B. Galvin, and Greg Gagne. *操作系统概念*, 10th ed. Wiley, 2018. ISBN: 1-119-45633-9.

  关于操作系统的精彩讨论，包括死锁和竞态条件等多线程问题。

## 多线程编程

- Anthony Williams. *C++ 并发编程实战*, 2nd ed. Manning Publications, 2019. ISBN: 1-617-29469-1.

  一本关于实用多线程编程的优秀书籍，包括 C++ 线程库。

- Cameron Hughes and Tracey Hughes. *专业多核编程：C++ 开发者的设计与实现*. Wrox, 2008. ISBN: 0-470-28962-7.

  一本面向各种技能水平的开发者的书籍，他们正在转向多核编程。

- Maurice Herlihy and Nir Shavit. *多处理器编程艺术*. Morgan Kaufmann, 2012. ISBN: 0-123-97337-6.

  一本关于为多处理器和多核系统编写代码的优秀书籍。

## 标准库头文件

C++23 标准库的接口由 107 个头文件组成，其中 21 个提供 C 标准库。从 C++23 开始，你只需导入名为 std 的模块即可访问整个标准库，就像本书中所有示例所做的那样。不再需要显式导入或包含单个头文件，除非某些不可导入的头文件，例如 <cassert>。但是，如果你的编译器尚不支持 C++23 std 名称模块，那么你需要导入或包含适当的头文件。在这种情况下，通常很难记住源代码中需要包含哪些头文件，因此本附录按八个类别对每个头文件最有用的功能进行了简要描述：

- C 标准库
- 容器
- 算法、迭代器、范围和分配器
- 通用实用工具
- 数学实用工具
- 异常
- I/O 流
- 线程支持库

### C 标准库

C++ 标准库包含几乎整个 C 标准库。头文件通常相同，除了以下两点：

- 头文件名为 <cname> 而不是 <name.h>。
- 在 <cname> 头文件中声明的所有名称都在 std 命名空间中。

注意 如果需要，你仍然可以包含 <name.h>，但这会将名称放入全局命名空间而不是 std 命名空间。此外，直到 C++23，使用 <name.h> C 标准库头文件已被弃用。从 C++23 开始，它们的使用不再被弃用，但不鼓励使用。

注意 C 标准库头文件不保证可以使用 import 语句导入。因此，请使用 #include <cname> 而不是 import <name>;。当然，使用 import std; 也会使 C 标准库中的所有内容在 std 命名空间中可用，但 <cassert> 中的 assert() 等宏除外。

下表列出了所有 C 标准库头文件，并概述了其最有用的功能。建议尽可能避免使用 C 功能，而是使用等效的 C++ 特性：

| 头文件 | 内容 |
| :--- | :--- |
| <cassert> | assert() 宏。 |
| <cctype> | 字符判断和操作函数，例如 isspace() 和 tolower()。 |
| <cerrno> | 定义 errno 表达式，一个用于获取某些 C 函数最后错误号的宏。 |
| <cfenv> | 支持浮点环境，例如浮点异常、舍入等。 |
| <cfloat> | 与浮点算术相关的 C 风格定义，例如 FLT_MAX。 |
| <cinttypes> | 定义若干宏，用于与 printf()、scanf() 及类似函数配合使用。此头文件还包含一些用于处理 intmax_t 的函数。 |
| <climits> | C 风格限制定义，例如 INT_MAX。建议改用 <climits> 中的 C++ 等效项。 |
| <clocale> | 几个本地化宏和函数，例如 LC_ALL 和 setlocale()。另请参见 <locale> 中的 C++ 等效项。 |
| <cmath> | 数学实用工具，包括三角函数 sqrt()、fabs() 和其他函数。 |
| <csetjmp> | setjmp() 和 longjmp()。在 C++ 中永远不要使用这些！ |
| <csignal> | signal() 和 raise()。在 C++ 中避免使用这些。 |
| <cstdarg> | 用于处理可变长度参数列表的宏和类型。 |
| <cstddef> | 重要常量，例如 NULL，以及重要类型，例如 size_t 和 byte。 |
| <cstdint> | 定义若干标准整数类型，例如 int8_t、int64_t 等。它还包含指定这些类型最小值和最大值的宏。 |
| <cstdio> | 文件操作，包括 fopen() 和 fclose()。格式化 I/O：printf()、scanf() 及系列。字符 I/O：getc()、putc() 及系列。文件定位：fseek() 和 ftell()。建议改用 C++ 流。（参见本附录后面的“I/O 流”部分。） |
| <cstdlib> | 带有 rand() 和 srand() 的随机数（自 C++11 起弃用；改用 C++ <random> 功能）。此头文件包括 abort() 和 exit() 函数，应避免使用；C 风格内存分配函数 calloc()、malloc()、realloc() 和 free()；C 风格搜索和排序 qsort() 和 bsearch()；字符串转数字转换：atoi()、atof()、atol()；以及一组与多字节/宽字符串操作相关的函数。 |
| <cstring> | 低级内存管理函数，包括 memcpy() 和 memmove()。此头文件包括 C 风格字符串函数，例如 strcpy() 和 strcmp()。 |
| <ctime> | 时间相关函数，包括 time() 和 localtime()。 |
| <cuchar> | 定义若干与 Unicode 相关的宏，以及 mbrtoc16() 等函数。 |
| <cwchar> | 面向宽字符的字符串、内存和 I/O 函数的版本。 |
| <cwctype> | <cctype> 中函数的宽字符版本：iswspace()、towlower() 等。 |

自 C++20 起，以下 C 标准库头文件已被移除：

| 头文件 | 内容 |
|---|---|
| <complex> | 仅包含 <complex>。 |
| <ciso646> | 在 C 中，<iso646.h> 文件定义 and、or 等宏。在 C++ 中，这些是关键字，因此此头文件为空。 |
| <cstdalign> | 与对齐相关的宏 __alignas_is_defined。 |
| <cstdbool> | 与布尔类型相关的宏 __bool_true_false_are_defined。 |
| <ctgmath> | 仅包含 <complex> 和 <cmath>。 |

### 容器

标准库容器的定义可在 16 个头文件中找到：

| 头文件 | 内容 |
| :--- | :--- |
| <array> | 数组类模板 |
| <bitset> | 位集类模板 |
| <deque> | 双端队列类模板 |
| <flat_map> | flat_map 和 flat_multimap 类模板 |
| <flat_set> | flat_set 和 flat_multiset 类模板 |
| <forward_list> | 单向列表类模板 |
| <list> | 列表类模板 |
| <map> | map 和 multimap 类模板 |
| <mdspan> | mdspan 类模板（从技术上讲不是容器，而是对存储在其他地方的连续元素序列的多维视图） |
| <queue> | queue 和 priority_queue 类模板 |
| <set> | set 和 multiset 类模板 |
| <span> | span 类模板（从技术上讲不是容器，而是对存储在其他地方的连续元素序列的视图） |
| <stack> | 栈类模板 |
| <unordered_map> | unordered_map 和 unordered_multimap 类模板 |
| <unordered_set> | unordered_set 和 unordered_multiset 类模板 |
| <vector> | vector 类模板和 vector<bool> 特化 |

这些头文件中的每一个都包含使用指定容器所需的所有定义，包括它们的迭代器。第 18 章“标准库容器”详细介绍了这些容器。

### 算法、迭代器、范围和分配器

以下头文件定义了可用的标准库算法、迭代器和分配器，以及范围库：

| 头文件 | 内容 |
| :--- | :--- |
| <algorithm> | 标准库中大多数算法的原型，以及 min()、max()、minmax() 和 clamp()。参见第 20 章“掌握标准库算法”。 |

