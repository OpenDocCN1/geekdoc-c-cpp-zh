

| 操作 | 效果 |
| :--- | :--- |
| constructors | 创建或复制字符串 |
| destructor | 销毁字符串 |
| =, assign() | 赋予新值 |
| swap() | 交换两个字符串的值 |
| +=, append(), push_back() | 追加字符 |
| insert() | 插入字符 |
| erase(), pop_back() | 删除字符（pop_back() 自 C++11 起） |
| clear() | 移除所有字符（清空字符串） |
| resize() | 改变字符数量（在末尾删除或追加字符） |
| replace() | 替换字符 |
| + | 连接字符串 |
| ==, !=, <, <=, >, >=, compare() | 比较字符串 |
| empty() | 返回字符串是否为空 |
| size(), length() | 返回字符数量 |
| max_size() | 返回可能的最大字符数量 |
| capacity() | 返回在不重新分配的情况下可容纳的字符数量 |
| reserve() | 为一定数量的字符预留内存 |
| shrink_to_fit() | 缩减当前字符数量的内存（自 C++11 起） |
| [], at() | 访问字符 |
| front(), back() | 访问第一个或最后一个字符（自 C++11 起） |
| >>, getline() | 从流中读取值 |
| << | 将值写入流 |
| stoi(), stol(), stoll() | 将字符串转换为有符号整型值（自 C++11 起） |
| stoul(), stoll() | 将字符串转换为无符号整型值（自 C++11 起） |
| stof(), stod(), stold() | 将字符串转换为浮点型值（自 C++11 起） |
| to_string(), to_wstring() | 将整型/浮点型值转换为字符串（自 C++11 起） |
| copy() | 将内容复制或写入字符数组 |
| data(), c_str() | 以 C-字符串或字符数组形式返回值 |
| substr() | 返回某个子串 |
| find functions | 搜索某个子串或字符 |
| begin(), end() | 提供普通迭代器支持 |
| cbegin(), cend() | 提供常量迭代器支持（自 C++11 起） |
| rbegin(), rend() | 提供反向迭代器支持 |
| crbegin(), crend() | 提供常量反向迭代器支持（自 C++11 起） |
| get_allocator() | 返回分配器 |

表 13.1. 字符串操作

## 13.2.2 操作概述

表 13.1（见前一页）列出了字符串提供的所有操作。

### 字符串操作参数

提供了许多用于操作字符串的操作。特别是，操作字符串值的操作有多个重载版本，使用一个、两个或三个参数来指定新值。所有这些操作都使用表 13.2 的参数方案。

| 参数 | 解释 |
| :--- | :--- |
| `const string& str` | 整个字符串 `str` |
| `const string& str, size_type idx, size_type num` | 最多，从索引 `idx` 开始的 `str` 的前 `num` 个字符 |
| `const char* cstr` | 整个 C-字符串 `cstr` |
| `const char* chars, size_type len` | 字符数组 `chars` 的 `len` 个字符 |
| `char c` | 字符 `c` |
| `size_type num, char c` | `num` 个字符 `c` 的出现 |
| `const_iterator beg, const_iterator end` | 范围 `[beg,end)` 中的所有字符 |
| `initlist` | `initlist` 中的所有字符（自 C++11 起） |

表 13.2. 字符串操作参数方案

请注意，只有单参数版本 `const char*` 将字符 `'\0'` 视为终止字符串的特殊字符。在所有其他情况下，`'\0'` 都不是特殊字符：

```
std::string s1("nico"); // initializes s1 with: 'n' 'i' 'c' 'o'
std::string s2("nico",5); // initializes s2 with: 'n' 'i' 'c' 'o' '\0'
std::string s3(5,'\0'); // initializes s3 with: '\0' '\0' '\0' '\0' '\0'
```

```
s1.length() // yields 4
s2.length() // yields 5
s3.length() // yields 5
```

因此，一般来说，字符串可能包含任何字符。特别是，字符串可能包含二进制文件的内容。

将空指针作为 `cstr` 传递会导致未定义行为。

请参见表 13.3，了解哪个操作使用哪种参数的概览。所有运算符都可以将表对象作为单个值处理。因此，要赋值、比较或追加字符串或 C-字符串的一部分，必须使用具有相应名称的函数。

| | 整个字符串 | 字符串的一部分 | C-字符串 (char*) | 字符数组 | 单个字符 | num 个字符 | 迭代器范围 | 初始化列表 |
|---|---|---|---|---|---|---|---|---|
| constructors | Yes | Yes | Yes | Yes | — | Yes | Yes | Yes |
| = | Yes | — | Yes | — | Yes | — | — | Yes |
| assign() | Yes | Yes | Yes | Yes | — | Yes | Yes | Yes |
| += | Yes | — | Yes | — | Yes | — | — | Yes |
| append() | Yes | Yes | Yes | Yes | — | Yes | Yes | Yes |
| push_back() | — | — | — | — | Yes | — | — | — |
| insert() for idx | Yes | Yes | Yes | Yes | — | Yes | — | — |
| insert() for iter. | — | — | — | — | Yes | Yes | Yes | Yes |
| replace() for idx | Yes | Yes | Yes | Yes | — | Yes | — | — |
| replace() for iter. | Yes | — | Yes | Yes | — | Yes | Yes | Yes |
| find functions | Yes | — | Yes | Yes | Yes | — | — | — |
| + | Yes | — | Yes | — | Yes | — | — | — |
| ==, !=, <, <=, >, >= | Yes | — | Yes | — | — | — | — | — |
| compare() | Yes | Yes | Yes | Yes | — | — | — | — |

表 13.3. 具有字符串参数的可用操作

### 未提供的操作

C++ 标准库的字符串类并不能解决每一个可能的字符串问题。事实上，它们对正则表达式和文本处理没有提供直接解决方案。不过，正则表达式由 C++11 引入的单独库覆盖（参见第 14 章）。对于文本处理（大小写转换、不区分大小写的比较），请参见第 13.2.14 节，第 684 页，了解一些示例。

## 13.2.3 构造函数和析构函数

表 13.4 列出了字符串的所有构造函数和析构函数。

不能用单个字符初始化字符串。相反，必须使用其地址、额外的出现次数或初始化列表格式（自 C++11 起）：

```
std::string s('x'); // ERROR
std::string s(1, 'x'); // OK, creates a string that has one character 'x'
std::string s({'x'}); // OK, ditto (since C++11)
```

这意味着从 const char* 类型到 string 类型有自动类型转换，但从 char 类型到 string 类型没有。

由迭代器指定的范围初始化在第 13.2.14 节，第 684 页中有描述。

| 表达式 | 效果 |
| :--- | :--- |
| string s | 创建空字符串 s |
| string s(str) | 拷贝构造函数；创建现有字符串 str 的副本作为字符串 |
| string s(ruStr) | 移动构造函数；创建字符串并将 ruStr 的内容移动到其中（之后 ruStr 具有未定义值的有效状态） |
| string s(str, stridx) | 创建由字符串 str 从索引 stridx 开始的字符初始化的字符串 s |
| string s(str, stridx, strlen) | 创建由字符串 str 从索引 stridx 开始的最多 strlen 个字符初始化的字符串 s |
| string s(cstr) | 创建由 C-字符串 cstr 初始化的字符串 s |
| string s(chars, charslen) | 创建由字符数组 chars 的 charslen 个字符初始化的字符串 s |
| string s(num, c) | 创建具有 num 个字符 c 出现次数的字符串 |
| string s(beg, end) | 创建由范围 [beg,end) 中的所有字符初始化的字符串 |
| string s(initlist) | 创建由 initlist 中的所有字符初始化的字符串（自 C++11 起） |
| s.~string() | 销毁所有字符并释放内存 |

表 13.4. 字符串的构造函数和析构函数

## 13.2.4 字符串和 C-字符串

在标准 C++ 中，字符串字面量的类型已从 char* 改为 const char*。但是，为了提供向后兼容性，它们对 char* 存在隐式但已弃用的转换。因为字符串字面量不具有 string 类型，所以 string 类对象与普通 C-字符串之间存在强关系：在几乎所有将字符串与其他类字符串对象组合的情况下（比较、追加、插入等），都可以使用普通 C-字符串。特别是，从 const char* 到字符串存在自动类型转换。但是，从字符串对象到 C-字符串没有自动类型转换。这是出于安全考虑。它防止导致奇怪行为（char* 类型通常具有奇怪行为）和歧义的意外类型转换。例如，在组合 string 和 C-字符串的表达式中，可能将 string 转换为 char* 反之亦然。相反，有几种方法可以在 C-字符串中创建或写入/复制。特别是，c_str() 提供用于生成字符串值作为 C-字符串（即以 '\0' 作为最后一个字符的字符数组）。通过使用 copy()，可以将值复制或写入现有的 C-字符串或字符数组。

请注意，字符串不对字符 '\0' 提供特殊含义，该字符在普通 C-字符串中用作特殊字符以标记字符串的结束。字符 '\0' 可以像其他任何字符一样成为字符串的一部分。

还请注意，如果使用旧式空指针（NULL）而不是 nullptr（参见第 3.1.1 节，第 14 页）或 char* 参数，会导致奇怪行为。原因是 NULL 具有整型类型

