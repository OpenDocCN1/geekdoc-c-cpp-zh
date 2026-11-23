

| HEADER | CONTENTS |
| --- | --- |
| `<bit>` | 定义 endian 类枚举，参见第 34 章“开发跨平台和跨语言应用程序”，并提供对位序列执行低级操作的函数原型，例如 `bit_ceil()`、`rotl()`、`countl_zero()` 等，参见第 16 章“C++ 标准库概述。” |
| `<execution>` | 定义用于标准库算法的执行策略类型。参见第 20 章。 |
| `<functional>` | 定义内置函数对象、否定器、绑定器和适配器。参见第 19 章“函数指针、函数对象和 Lambda 表达式。” |
| `<iterator>` | `iterator_traits`、迭代器标记、`iterator`、`reverse_iterator`、插入迭代器（例如 `back_insert_iterator`）和流迭代器的定义。参见第 17 章“理解迭代器和 Ranges 库。” |
| `<memory>` | 定义默认分配器和用于处理容器中未初始化内存的函数原型。还提供 `unique_ptr`、`shared_ptr`、`weak_ptr`、`make_unique()` 和 `make_shared()`，这些在第 7 章“内存管理”中介绍。 |
| `<memory_resource>` | 定义多态分配器和内存资源。参见第 25 章“自定义和扩展标准库。” |
| `<numeric>` | 一些数值算法的原型：`accumulate()`、`inner_product()`、`partial_sum()`、`adjacent_difference()`、`gcd()`、`lcm()` 和其他一些。参见第 20 章。 |
| `<ranges>` | 为 Ranges 库提供所有功能。参见第 17 章。 |
| `<scoped_allocator>` | 可用于嵌套容器（例如 `vector` 的 `strings` 或 `vector` 的 `maps`）的分配器。 |

## 通用实用程序

标准库在多个不同的头文件中包含一些通用实用程序：

| HEADER | CONTENTS |
| --- | --- |
| `<any>` | 定义 `any` 类。参见第 24 章“其他词汇类型。” |
| `<charconv>` | 定义 `chars_format` 枚举、`from_chars()` 和 `to_chars()` 函数以及相关的 `struct`。参见第 2 章“使用字符串和字符串视图。” |
| `<chrono>` | 定义 chrono 库。参见第 22 章“日期和时间实用程序。” |
| `<codecvt>` | 为各种字符编码提供代码转换方面。自 C++17 起，此头文件已弃用。 |
| `<compare>` | 提供支持三向比较的类和函数。参见第 1 章“C++ 和标准库速成课程”以及第 9 章“掌握类和对象。” |
| `<concepts>` | 提供标准概念，如 `same_as`、`convertible_to`、`integral`、`movable` 等。参见第 12 章“使用模板编写泛型代码。” |
| `<expected>` | 定义 `expected` 和 `unexpected` 类模板、`bad_expected_access` 异常以及 `unexpect_t` 和 `unexpect` 标记。参见第 24 章。 |
| `<filesystem>` | 定义所有可用于操作文件系统的类和函数。参见第 13 章“揭秘 C++ I/O。” |
| `<format>` | 为 format 库提供所有功能，例如 `format()`、`format_to()` 等。参见第 2 章。 |
| `<initializer_list>` | 定义 `initializer_list` 类模板。参见第 1 章。 |
| `<limits>` | 定义 `numeric_limits` 类模板以及大多数内置类型的特化。参见第 1 章。 |
| `<locale>` | 定义 `locale` 类、`use_facet()` 和 `has_facet()` 函数模板以及各种方面家族。参见第 21 章“字符串本地化和正则表达式。” |
| `<new>` | 定义 `bad_alloc` 异常和 `set_new_handler()` 函数。此头文件还定义了所有六种形式的 `operator new` 和 `operator delete` 的原型。参见第 15 章“重载 C++ 运算符。” |
| `<optional>` | 定义 `optional` 类模板。参见第 1 章。 |
| `<print>` | 定义 `print()`、`println()`、`vprint_unicode()` 和 `vprint_nonunicode()` 函数。参见第 1 章和第 2 章。 |
| `<random>` | 定义随机数生成库。参见第 23 章“随机数设施。” |
| `<ratio>` | 定义用于处理编译时有理数的 `ratio` 库。参见第 22 章。 |
| `<regex>` | 定义正则表达式库。参见第 21 章。 |
| `<source_location>` | 提供 `source_location` 类。参见第 14 章“处理错误。” |
| `<stacktrace>` | 提供 `stacktrace` 类。参见第 14 章。 |
| `<string>` | 定义 `basic_string` 类模板以及类型别名 `string` 和 `wstring`。参见第 2 章。 |
| `<string_view>` | 定义 `basic_string_view` 类模板以及类型别名 `string_view` 和 `wstring_view`。参见第 2 章。 |
| `<system_error>` | 定义错误类别和错误代码。 |
| `<tuple>` | 定义 `tuple` 类模板作为 `pair` 类模板的泛化。参见第 24 章。 |
| `<type_traits>` | 定义用于模板元编程的类型特征。参见第 26 章“高级模板。” |
| `<typeindex>` | 为 `type_info` 定义一个简单的包装器，可用作关联容器中的索引类型。 |
| `<typeinfo>` | 定义 `bad_cast` 和 `bad_typeid` 异常。定义 `type_info` 类，其对象由 `typeid` 运算符返回。有关 `typeid` 的详细信息，参见第 10 章“发现继承技术。” |
| `<utility>` | 定义 `pair` 类模板和 `make_pair()`（参见第 1 章）。此头文件还定义 `swap()`、`exchange()`、`move()`、`as_const()` 等实用函数。 |
| `<variant>` | 定义 `variant` 类模板。参见第 24 章。 |
| `<version>` | 提供你所使用的 C++ 标准库的实现相关信息，并公开所有标准库特性测试宏。参见第 16 章。 |

## 数学实用程序

C++ 提供了一些用于数值处理的设施。本书未详细描述这些功能；有关详细信息，请参阅附录 B“注释书目”中列出的标准库参考资料之一：

| HEADER | CONTENTS |
| --- | --- |
| `<complex>` | 定义用于处理复数的 `complex` 类模板。 |
| `<numbers>` | 提供多个数学常数，例如 pi、phi、log2e 等。 |
| `<stdfloat>` | 提供 `float16_t`、`float32_t`、`float64_t`、`float128_t` 和 `bfloat16_t` 定宽浮点类型。参见第 1 章。 |
| `<valarray>` | 定义 `valarray` 及相关类和类模板，用于处理数学向量和矩阵。 |

## 异常

异常在第 14 章中介绍。两个头文件提供了大部分所需的定义，但特定领域的一些异常在该领域的头文件中定义：

| HEADER | CONTENTS |
| --- | --- |
| `<exception>` | 定义 `exception` 和 `bad_exception` 类，以及 `set_terminate()` 和 `uncaught_exceptions()` 函数。 |
| `<stdexcept>` | 未在 `<exception>` 中定义的非特定领域异常。 |

## I/O 流

下表列出了 C++ 中与 I/O 流相关的所有头文件。但是，通常您的应用程序只需要包含 <fstream>、<iomanip>、<iostream>、<istream>、<ostream> 和 <sstream>。有关详细信息，请参阅第 13 章：

| HEADER | CONTENTS |
| --- | --- |
| `<fstream>` | 定义 basic_filebuf、basic_ifstream、basic_ofstream 和 basic_fstream 类。此头文件声明 filebuf、wfilebuf、ifstream、wifstream、ofstream、wofstream、fstream 和 wfstream 类型别名。 |
| `<iomanip>` | 声明未在其他地方声明的 I/O 操纵符（大多在 <ios> 中）。 |
| `<ios>` | 定义 ios_base 和 basic_ios 类。此头文件声明大多数流操纵符。您很少需要直接包含此头文件。 |
| `<iosfwd>` | 其他 I/O 流头文件中模板和类型别名的前置声明。您很少需要直接包含此头文件。 |

