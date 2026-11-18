


- 如果 (Mode & consume_header)，当读取多字节序列时，该 facet 应在存在初始头序列的情况下消耗它，以确定随后要读取的多字节序列的字节序。

- 如果 (Mode & generate_header)，当写入多字节序列时，该 facet 应生成一个初始头序列，以宣告随后要写入的多字节序列的字节序。

- 如果 (Mode & little_endian)，该 facet 应以小端序生成多字节序列，而非默认的大端序。

4 对于 facet codecvt_utf8：

- 该 facet 应在程序内在 UTF-8 多字节序列与 UCS2 或 UCS4（取决于 Elem 的大小）之间进行转换。

- 字节序不应影响多字节序列的读写方式。

- 多字节序列可以作为文本文件或二进制文件写入。

5 对于 facet codecvt_utf16：

- 该 facet 应在程序内在 UTF-16 多字节序列与 UCS2 或 UCS4（取决于 Elem 的大小）之间进行转换。

- 多字节序列的读写应根据上述设置的 Mode 标志进行。

- 多字节序列只能作为二进制文件写入。尝试写入文本文件会产生未定义行为。

6 对于 facet codecvt_utf8_utf16：

- 该 facet 应在程序内在 UTF-8 多字节序列与 UTF-16（一个或两个 16 位代码）之间进行转换。

- 字节序不应影响多字节序列的读写方式。

- 多字节序列可以作为文本文件或二进制文件写入。

另请参见：ISO/IEC 10646-1:1993。

## 22.6 C 库区域设置

1 表 93 描述了头文件 <locale>。

表 93 — 头文件 <locale> 概要

| 类型 | 名称 |
| :--- | :--- |
| 宏： | LC_ALL LC_COLLATE LC_CTYPE LC_MONETARY LC_NUMERIC LC_TIME |
| 结构体： | iconv |
| 函数： | localeconv setlocale |

2 内容与标准 C 库头文件 <locale.h> 相同。

3 对函数 setlocale 的调用可能与其他对 setlocale 的调用或与表 94 中列出的函数的调用引入数据竞争（17.6.5.9）。

另请参见：ISO C 第 7.4 条。

§ 22.6

表 94 — 潜在的 setlocale 数据竞争

| fprintf | isprint | iswdigit | localeconv | tolower |
| --- | --- | --- | --- | --- |
| fscanf | ispunct | iswgraph | mblen | toupper |
| isalnum | isspace | iswlower | mbstowcs | towlower |
| isalpha | isupper | iswprint | mbtowc | towupper |
| isblank | iswalnum | iswpunct | setlocale | wcscoll |
| iscntrl | iswalpha | iswspace | strcoll | wcstod |
| isdigit | iswblank | iswupper | strerror | wcstombs |
| isgraph | iswcntrl | iswxdigit | strtod | wcsxfrm |
| islower | iswctype | isxdigit | strxfrm | wctomb |

## 23 容器库

### 23.1 总则

1 本条款描述了 C++ 程序可用于组织信息集合的组件。

2 以下小节描述了容器要求，以及序列容器和关联容器的组件，如表 95 所总结。

| 小节 | 头文件 |
|---|---|
| 23.2 要求 | |
| 23.3 序列容器 | <array> <deque> <forward_list> <list> <vector> |
| 23.4 关联容器 | <map> <set> |
| 23.5 无序关联容器 | <unordered_map> <unordered_set> |
| 23.6 容器适配器 | <queue> <stack> |

### 23.2 容器要求

### 23.2.1 常规容器要求

1 容器是存储其他对象的对象。它们通过构造函数、析构函数、插入和擦除操作来控制这些对象的分配和释放。

2 本条款中的所有复杂度要求仅以对包含对象的操作次数来表述。[ 示例：类型 vector <vector<int> > 的拷贝构造函数具有线性复杂度，即使复制每个包含的 vector<int> 的复杂度本身也是线性。— 示例结束 ]

3 对于受本小节影响且声明 allocator_type 的组件，存储在这些组件中的对象应使用 allocator_traits<allocator_type>::construct 函数构造，并使用 allocator_traits<allocator_type>::destroy 函数销毁（20.6.8.2）。这些函数仅针对容器的元素类型调用，而不针对容器使用的内部类型调用。[ 注：这意味着，例如，基于节点的容器可能需要构造包含对齐缓冲区的节点，并调用 construct 将元素放入缓冲区。— 注释结束 ]

4 在表 96 和表 97 中，X 表示包含类型 T 对象的容器类，a 和 b 表示类型 X 的值，u 表示标识符，r 表示类型 X 的非 const 值，rv 表示类型 X 的非常量右值。

表 96 — 容器要求

| 表达式 | 返回类型 | 操作语义 | 断言/注释 前置/后置条件 | 复杂度 |
| :--- | :--- | :--- | :--- | :--- |
| `X::value_type` | `T` | | `Requires: T is Destructible` | `compile time` |
| `X::reference` | `lvalue of T` | | | `compile time` |
| `X::const_reference` | `const lvalue of T` | | | `compile time` |
| `X::iterator` | `iterator type whose value type is T` | | `any iterator category that meets the forward iterator requirements. convertible to X::const_iterator.` | `compile time` |
| `X::const_iterator` | `constant iterator type whose value type is T` | | `any iterator category that meets the forward iterator requirements.` | `compile time` |
| `X::difference_type` | `signed integer type` | | `is identical to the difference type of X::iterator and X::const_iterator` | `compile time` |
| `X::size_type` | `unsigned integer type` | | `size_type can represent any non-negative value of difference_type` | `compile time` |
| `X u;` | | | `post: u.empty()` | `constant` |
| `X()` | | | `post: X().empty()` | `constant` |
| `X(a)` | | | `Requires: T is CopyInsertable into X (see below). post: a == X(a).` | `linear` |
| `X u(a)<br>X u = a;` | | | `Requires: T is CopyInsertable into X (see below). post: u == a.` | `linear` |
| `X u(rv)<br>X u = rv` | | | `post: u shall be equal to the value that rv had before this construction` | `(Note B)` |
| `a = rv` | `X&` | `All existing elements of a are either move assigned to or destroyed` | `a shall be equal to the value that rv had before this assignment` | `linear` |
| `a.~X()` | `void` | | `note: the destructor is applied to every element of a; all the memory is deallocated.` | `linear` |

表 96 — 容器要求（续）

| 表达式 | 返回类型 | 操作语义 | 断言/注释 前置/后置条件 | 复杂度 |
|---|---|---|---|---|
| `a.begin()` | `iterator; const_iterator for constant a` | | | `constant` |
| `a.end()` | `iterator; const_iterator for constant a` | | | `constant` |
| `a.cbegin()` | `const_iterator` | `const_cast<X const&>(a).begin()` | | `constant` |
| `a.cend()` | `const_iterator` | `const_cast<X const&>(a).end()` | | `constant` |
| `a == b` | `convertible to bool` | `== is an equivalence relation. distance(a.begin(), a.end()) == distance(b.begin(), b.end()) && equal(a.begin(), a.end(), b.begin())` | `Requires: T is EqualityComparable` | `linear` |
| `a != b` | `convertible to bool` | `Equivalent to: !(a == b)` | | `linear` |
| `a.swap(b)` | `void` | | `exchanges the contents of a and b` | `(Note A)` |
| `swap(a, b)` | `void` | `a.swap(b)` | | `(Note A)` |
| `r = a` | `X&` | | `post: r == a.` | `linear` |
| `a.size()` | `size_type` | `distance(a.begin(), a.end())` | | `constant` |
| `a.max_size()` | `size_type` | `distance(begin(), end()) for the largest possible container` | | `constant` |
| `a.empty()` | `convertible to bool` | `a.begin() == a.end()` | | `constant` |

注：算法 equal() 在第 25 条中定义。标记为“(Note A)”或“(Note B)”的条目，对 array 具有线性复杂度，对所有其他标准容器具有常数复杂度。

5 成员函数 size() 返回容器中的元素数量。元素数量由构造函数、插入和擦除的规则定义。

6 begin() 返回指向容器中第一个元素的迭代器。end() 返回容器的尾后迭代器值。如果容器为空，则 begin() == end();

7 除非另有规定，本条款中定义的所有容器都使用分配器（参见 17.6.3.5）获取内存。这些容器类型的拷贝构造函数通过调用 allocator_traits<allocator_-

§ 23.2.1

