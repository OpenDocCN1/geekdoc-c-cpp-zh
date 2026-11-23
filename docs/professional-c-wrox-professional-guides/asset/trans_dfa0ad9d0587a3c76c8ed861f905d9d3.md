

| 头文件名 | 内容 |
|---|---|
| `<cstdlib>` | 带有 `rand()` 和 `srand()` 的随机数。`abort()` 和 `exit()` 函数，应避免使用。C 风格内存分配函数：`calloc()`、`malloc()`、`realloc()`、`free()`。C 风格搜索和排序，使用 `qsort()` 和 `bsearch()`。字符串转数字转换：`atof()`、`atoi()` 等。 |
| `<cstring>` | 低级内存管理函数，包括 `memcpy()` 和 `memset()`。C 风格字符串函数，例如 `strcpy()` 和 `strcmp()`。安全版本，例如 `strcpy_s()`。还定义了 `NULL` 和 `size_t`。 |
| `<ctgmath>` | 仅包含 `<complex>` 和 `<cmath>`。 |
| `<ctime>` | 时间相关函数，包括 `time()` 和 `localtime()`。 |
| `<cuchar>` | 定义许多与 Unicode 相关的宏，以及 `mbrtoc16()` 等函数。 |
| `<cwchar>` | 面向宽字符的字符串、内存和 I/O 函数版本。 |
| `<cwctype>` | `<ctype>` 中函数的宽字符版本：`iswspace()`、`towlower()` 等等。 |

## 容器

STL 容器的定义可在 12 个头文件中找到：

| 头文件名 | 内容 |
|---|---|
| `<array>` | 数组类模板。 |
| `<bitset>` | 位集类模板。 |
| `<deque>` | 双端队列类模板。 |
| `<forward_list>` | 前向列表类模板。 |
| `<list>` | 列表类模板。 |
| `<map>` | 映射和多重映射类模板。 |
| `<queue>` | 队列和优先队列类模板。 |
| `<set>` | 集合和多重集合类模板。 |
| `<stack>` | 栈类模板。 |
| `<unordered_map>` | 无序映射和无序多重映射类模板。 |
| `<unordered_set>` | 无序集合和无序多重集合类模板。 |
| `<vector>` | 向量类模板和 vector<bool> 特化版。 |

每个头文件都包含使用指定容器所需的所有定义，包括迭代器。第 12 章详细介绍了这些容器。

## 算法、迭代器和分配器

STL 的“其余部分”可在五个不同的头文件中找到：

| 头文件名 | 内容 |
| :--- | :--- |
| `<algorithm>` | STL 中大多数算法的原型。 |
| `<functional>` | 定义内置函数对象、否定器、绑定器和适配器。 |
| `<iterator>` | `iterator_traits`、迭代器标记、`iterator`、`reverse_iterator`、插入迭代器（如 `back_inserter`）和流迭代器的定义。 |
| `<memory>` | 定义默认分配器、用于处理容器中未初始化内存的一些实用函数，以及重要的 C++11 `shared_ptr` 和 `unique_ptr` 智能指针类模板。 |
| `<numeric>` | 一些数值算法的原型：`accumulate()`、`inner_product()`、`partial_sum()`、`adjacent_difference()` 等。 |

## 通用实用程序

标准库在多个不同的头文件中包含一些通用实用程序：

| 头文件名 | 内容 |
| :--- | :--- |
| C++11 `<chrono>` | 定义 Chrono 库。参见第 16 章。 |
| C++11 `<codecvt>` | 为各种字符编码提供代码转换方面。 |
| C++11 `<initializer_list>` | 定义 `initializer_list` 类。参见第 9 章。 |
| `<limits>` | 定义 `numeric_limits` 类模板，以及大多数内置类型的特化。参见第 11 章。 |
| `<locale>` | 定义 `locale` 类、`use_facet()` 和 `has_facet()` 模板函数，以及各种方面家族。参见第 14 章。 |
| `<new>` | 定义 `bad_alloc` 异常和 `set_new_handler()` 函数。`operator new` 和 `operator delete` 的所有六种形式的原型。参见第 18 章。 |
| C++11 `<random>` | 定义随机数生成库。参见第 16 章。 |
| C++11 `<ratio>` | 定义 Ratio 库，用于处理编译时有理数。参见第 16 章。 |
| `<regex>` | 定义正则表达式库。参见第 14 章。 |
| `<string>` | 定义 `basic_string` 类模板以及 `string` 和 `wstring` 的 `typedef` 实例化。 |
| `<system_error>` | 定义错误类别和错误代码。 |
| `<tuple>` | 定义 `tuple` 类模板，作为 `pair` 类模板的泛化。参见第 16 章。 |
| `<type_traits>` | 定义用于模板元编程的类型特征。参见第 20 章。 |
| `<typeindex>` | 定义 `type_info` 的简单包装器，可用作关联容器和无序关联容器中的索引类型。 |
| `<typeinfo>` | 定义 `bad_cast` 和 `bad_typeid` 异常。定义 `type_info` 类，其对象由 `typeid` 运算符返回。有关 `typeid` 的详细信息，请参见第 8 章。 |
| `<utility>` | 定义 `pair` 类模板。参见第 12 章。 |

## 数学实用程序

C++ 提供了一些用于数值处理的设施。本书未详细描述这些功能；有关详细信息，请参阅注释参考书目中列出的标准库参考资料之一。

| 头文件名 | 内容 |
|---|---|
| `<complex>` | 定义用于处理复数的 `complex` 类模板。 |
| `<valarray>` | 定义 `valarray` 及相关类和类模板，用于处理数学向量和矩阵。 |

## 异常

第 10 章介绍了异常和异常支持。两个头文件提供了大部分所需的定义，但其他领域的一些异常在该领域的头文件中定义。

| 头文件名 | 内容 |
|---|---|
| `<exception>` | 定义 `exception` 和 `bad_exception` 类，以及 `set_unexpected()`、`set_terminate()` 和 `uncaught_exception()` 函数。 |
| `<stdexcept>` | 未在 `<exception>` 中定义的非特定领域异常。 |

### I/O 流

下表列出了 C++ 中与 I/O 流相关的所有头文件。但是，通常您的应用程序只需包含 `<fstream>`、`<iomanip>`、`<iostream>`、`<istream>`、`<ostream>` 和 `<sstream>`。有关详细信息，请参阅第 15 章。

| 头文件名 | 内容 |
| :--- | :--- |
| `<fstream>` | 定义 basic_filebuf、basic_ifstream、basic_ofstream 和 basic_fstream 类。声明 filebuf、wfilebuf、ifstream、wifstream、ofstream、wofstream、fstream 和 wfstream typedef。 |
| `<iomanip>` | 声明未在其他地方声明的 I/O 操纵器（大部分在 <ios> 中）。 |
| `<ios>` | 定义 ios_base 和 basic_ios 类。声明大多数流操纵器。您很少需要直接包含此头文件。 |
| `<iosfwd>` | 其他 I/O 流头文件中模板和 typedef 的前置声明。您很少需要直接包含此头文件。 |
| `<iostream>` | 声明 cin、cout、cerr、clog 及其宽字符对应物。请注意，它不仅仅是 <istream> 和 <ostream> 的组合。 |
| `<istream>` | 定义 basic_istream 和 basic_iostream 类。声明 istream、wistream、iostream 和 wiostream typedef。 |
| `<ostream>` | 定义 basic_ostream 类。声明 ostream 和 wostream typedef。 |
| `<sstream>` | 定义 basic_stringbuf、basic_istringstream、basic_ostringstream、basic_stringstream 类。声明 stringbuf、wstringbuf、istringstream、wistringstream、ostringstream、wostringstream、stringstream 和 wstringstream typedef。 |
| `<streambuf>` | 定义 basic_streambuf 类。声明 streambuf 和 wstreambuf typedef。您很少需要直接包含此头文件。 |
| `<strstream>` | 已弃用。 |

### C++11 线程库

C++11 包含一个线程库，允许您编写与平台无关的多线程应用程序。有关详细信息，请参见第 22 章。线程库由以下头文件组成：

| 头文件名 | 内容 |
|---|---|
| `<atomic>` | 定义原子类型、atomic<T> 和原子操作。 |
| `<condition_variable>` | 定义 `condition_variable` 和 `condition_variable_any` 类。 |
| `<future>` | 定义 future、promise、packaged_task 和 async()。 |
| `<mutex>` | 定义不同的互斥体和锁类，以及 call_once()。 |
| `<thread>` | 定义 thread 类。 |

