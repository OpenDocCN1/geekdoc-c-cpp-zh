

默认生成 (15.1, 15.4, 15.8)。实现是否为此类成员函数签名，或为可默认生成的虚析构函数提供显式定义，未指定。

2 出于说明目的，库条款有时会用 _[显式]_ 注释构造函数。此类构造函数有条件地声明为 explicit 或 non-explicit (15.3.1)。_[注：_ 这通常通过声明两个此类构造函数来实现，其中最多有一个参与重载解析。_--end 注_]_

## 20.4.2.3 私有成员 [objects.within.classes]

1 条款 21 至 33 及附录 D 不指定类的表示，并故意省略类成员的规范 (12.2)。实现可以根据需要定义静态或非静态类成员，或两者皆有，以实现条款 21 至 33 及附录 D 中指定的成员函数的语义。

2 出于说明目的，某些小节为满足类外部规范的类的私有成员提供了代表性声明和语义要求。此类成员的声明后跟一个以 _仅用于说明_ 结尾的注释，如：_streambuf\* sb; // 仅用于说明_

3 实现可以使用任何提供等效可观察行为的技术。

## 20.5 库范围要求 [requirements]

1 本小节指定适用于整个 C++ 标准库的要求。条款 21 至 33 及附录 D 指定库中各个实体的要求。

2 以线程间交互为术语指定的要求不适用于只有一个执行线程的程序。

3 在本小节中，20.5.1 描述库的内容和组织，20.5.2 描述格式正确的 C++ 程序如何访问库实体，20.5.3 描述与 C++ 标准库一起使用的类型和函数的约束，20.5.4 描述格式正确的 C++ 程序的约束，20.5.5 描述符合要求的实现的约束。

## 20.5.1 库内容和组织 [organization]

1 20.5.1.1 描述 C++ 标准库中定义的实体和宏。20.5.1.2 列出标准库头文件及对这些头文件的一些约束。20.5.1.3 列出 C++ 标准库独立实现的要求。

## 20.5.1.1 库内容 [contents]

1 C++ 标准库为 C++ 标准库头文件概要 (20.5.1.2) 中描述的实体和宏提供定义。

2 除 _operator new_ 和 _operator delete_ 外，所有库实体均定义在命名空间 `std` 或命名空间 `std` 内嵌套的命名空间中。<sup>166)</sup> 在特定命名空间中声明的名称是直接在该命名空间中声明，还是在该命名空间内的内联命名空间中声明，未指定。<sup>167)</sup>

3 每当提及标准库中定义的名称 `x` 时，除非另有明确说明，否则假定名称 `x` 的完全限定名为 ::`std`::`x`。例如，如果库函数 `F` 的 _Effects:_ 部分描述为调用库函数 `G`，则意指函数 ::`std`::`G`。

<sup>166)</sup> C 标准库头文件 (附录 D.5) 也在全局命名空间中定义名称，而 C 库设施的 C++ 头文件 (20.5.1.2) 也可能在全局命名空间中定义名称。
<sup>167)</sup> 这使实现者可以自由使用内联命名空间来支持库的多种配置。

## 20.5.1.2 头文件

1 C++ 标准库的每个元素均在头文件中声明或定义（视情况而定）。<sup>168)</sup>

2 C++ 标准库提供 C++ 库头文件，如表 16 所示。

表 16 — C++ 库头文件

| <algorithm> | <future> | <numeric> | <strstream> |
| <any> | <initializer_list> | <optional> | <system_error> |
| <array> | <iomanip> | <ostream> | <thread> |
| <atomic> | <ios> | <queue> | <tuple> |
| <bitset> | <iosfwd> | <random> | <type_traits> |
| <chrono> | <iostream> | <ratio> | <typeindex> |
| <codecvt> | <istream> | <regex> | <typeinfo> |
| <complex> | <iterator> | <scoped_allocator> | <unordered_map> |
| <condition_variable> | <limits> | <set> | <unordered_set> |
| <deque> | <list> | <shared_mutex> | <utility> |
| <exception> | <locale> | <sstream> | <valarray> |
| <execution> | <map> | <stack> | <variant> |
| <filesystem> | <memory> | <stdexcept> | <vector> |
| <forward_list> | <memory_resource> | <streambuf> | |
| <fstream> | <mutex> | <string> | |
| <functional> | <new> | <string_view> | |

3 C 标准库的设施在表 17 所示的其他头文件中提供。<sup>169)</sup>

表 17 — C 库设施的 C++ 头文件

| <cassert> | <cinttypes> | <csignal> | <cstdio> | <cwchar> |
| <ccomplex> | <ciso646> | <cstdalign> | <cstdint> | <cwctype> |
| <cctype> | <climits> | <cstdarg> | <cstring> | |
| <cerrno> | <clocale> | <cstdbool> | <ctgmath> | |
| <cfenv> | <cmath> | <cstddef> | <ctime> | |
| <cfloat> | <csetjmp> | <cstdint> | <cuchar> | |

4 除条款 20 至 33 及附录 D 中另有说明外，每个头文件 <cname> 的内容与 C 标准库 (条款 2) 中指定的相应头文件 name.h 的内容相同。然而，在 C++ 标准库中，声明（除在 C 中定义为宏的名称外）位于命名空间 std (6.3.6) 的命名空间作用域内。未指定这些名称（包括条款 21 至 33 及附录 D 中添加的任何重载）是首先在全局命名空间作用域内声明，然后通过显式 using-声明 (10.3.3) 注入到命名空间 std 中。

5 在 C 中定义为宏的名称应在 C++ 标准库中定义为宏，即使 C 允许将其实现为函数。[注：在 C 中定义为宏的名称包括以下内容：assert、offsetof、setjmp、va_arg、va_end 和 va_start。——end 注]

6 在 C 中定义为函数的名称应在 C++ 标准库中定义为函数。<sup>170)</sup>

<sup>168)</sup> 头文件不一定是源文件，头文件名中由 < 和 > 分隔的序列也不一定是有效的源文件名 (19.2)。
<sup>169)</sup> 故意没有为这些 C 头文件中的任何一个提供 C++ 头文件：<stdatomic.h>、<stdnoreturn.h>、<threads.h>。
<sup>170)</sup> 这不允许 C 中允许的除了函数原型之外还提供屏蔽宏的做法。在 C++ 中实现等效内联行为的唯一方法是提供 extern inline 函数的定义。

7 在 C++ 中是关键字或运算符的标识符不得在 C++ 标准库头文件中定义为宏。<sup>171)</sup>

D.5，C 标准库头文件，描述在 C++ 程序中使用 name.h (C 头文件) 形式的效果。<sup>172)</sup>

C 标准的附录 K 描述了大量函数，以及相关的类型和宏，这些函数“比许多传统的 C 库库函数促进更安全、更可靠的编程”。这些函数的名称带有后缀 _s；其中大部分提供与未加后缀名称的 C 库函数相同的服务，但通常会接受一个额外的参数，其值为结果数组的大小。如果包含任何 C++ 头文件，则这些名称中是否在全局命名空间中声明由实现定义。（它们中没有一个在命名空间 std 中声明。）

表 18 列出了可能在某些头文件中声明的附录 K 名称。这些名称也受 20.5.4.3.2 的限制。

| abort_handler_s | mbstowcs_s | strncat_s | vwscanf_s |
| :--- | :--- | :--- | :--- |
| asctime_s | memcpy_s | strncpy_s | vwprintf_s |
| bsearch_s | memmove_s | strtok_s | vwscanf_s |
| constraint_handler_t | memset_s | swprintf_s | wcstomb_s |
| ctime_s | printf_s | swscanf_s | wcscat_s |
| errno_t | qsort_s | tmpfile_s | wcscpy_s |
| fopen_s | RSIZE_MAX | TMP_MAX_S | wcsncat_s |
| fprintf_s | resize_t | tmpnam_s | wcsncpy_s |
| freopen_s | scanf_s | vfprintf_s | wcsnlen_s |
| fscanf_s | set_constraint_handler_s | vfscanf_s | wcstombs_s |
| fwprintf_s | snprintf_s | vfwprintf_s | wcstok_s |
| fscanf_s | snwprintf_s | vfwprintf_s | wcstombs_s |
| getenv_s | sprintf_s | vprintf_s | wctomb_s |
| gets_s | scanf_s | vscanf_s | wmemcpy_s |
| gmtime_s | strcat_s | vsnprintf_s | wmemmove_s |
| ignore_handler_s | strcpy_s | vsnwprintf_s | wprintf_s |
| l_tmpnam_s | strerror_s | vsscanf_s | wscanf_s |
| localtime_s | strerrorlen_s | vswprintf_s | |
| mbstowcs_s | strlen_s | vswprintf_s | vswprintf_s |

<sup>171)</sup> 特别是，包含标准头文件 <iso646.h> 或 <ciso646> 没有效果。
<sup>172)</sup> “.h” 头文件将所有名称都放入全局命名空间，而较新的形式则将名称保留在命名空间 std 中。因此，较新的形式是所有用途的首选形式，但旨在与 C 严格兼容的 C++ 程序除外。

## 20.5.1.3 独立实现 [compliance]

定义了两种实现：托管实现和独立实现 (4.1)。对于托管实现，本文档描述了可用头文件的集合。

独立实现具有一个由实现定义的头文件集合。该集合至少应包括表 19 所示的头文件。

提供的头文件 <cstdbool> 版本至少应声明函数 abort、atexit、at_quick_exit、exit 和 quick_exit (21.5)。表中列出的其他头文件应满足与托管实现相同的要求。

