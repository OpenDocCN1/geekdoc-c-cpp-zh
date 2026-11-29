

```
// #define an output operator
// because the traits type is different from that for std::ostream
inline
std::ostream& operator << (std::ostream& strm, const icstring& s)
{
    // simply convert the icstring into a normal string
    return strm << std::string(s.data(), s.length());
}

#endif // ICSTRING_HPP
```

输出运算符的定义是必要的，因为标准仅为使用相同字符类型和 traits 类型的流定义了 I/O 运算符。但这里的 traits 类型不同，因此我们必须定义自己的输出运算符。对于输入运算符，也会出现同样的问题。

The following program demonstrates how to use these special kinds of strings:

```
// /string/icstring1.cpp
#include "icstring.hpp"

int main()
{
    using std::cout;
    using std::endl;

    icstring s1("hallo");
    icstring s2("otto");
    icstring s3("hAllo");

    cout << std::boolalpha;
    cout << s1 << " == " << s2 << " : " << (s1==s2) << endl;
    cout << s1 << " == " << s3 << " : " << (s1==s3) << endl;

    icstring::size_type idx = s1.find("All");
    if (idx != icstring::npos) {
        cout << "index of \"All\" in \"" << s1 << "\": " << idx << endl;
    } else {
        cout << "\"All\" not found in \"" << s1 << endl;
    }
}
```

The program has the following output:

```
hallo == otto : false
hallo == hAllo : true
index of "All" in "hallo": 1
```

See Chapter 16 for more details about internationalization.

### 13.2.16 性能

As usual, the standard does *不* specify *如何* the string class is to be implemented but instead specifies only the interface. There may be important differences in speed and memory usage, depending on the concept and priorities of the implementation.

Note that since C++11, reference counted implementations are not permitted any longer. The reason is that an implementation that lets strings share internal buffers doesn't work in multithreaded contexts.

### 13.2.17 字符串和向量

Strings and vectors behave similarly. This is no surprise because both are containers that are typically implemented as dynamic arrays. Thus, you could consider a string as a special kind of a vector that has characters as elements. In fact, you can use a string as an STL container (see Section 13.2.14, page 684). However, considering a string as a special kind of vector is dangerous because there are many fundamental differences between the two. Chief among these are their two primary goals:

- 1. The primary goal of vectors is to handle and to manipulate the elements of the container, not the container as a whole. Thus, vector implementations are optimized to operate on elements inside the container.

- 2. The primary goal of strings is to handle and to manipulate the container (the string) as a whole. Thus, strings are optimized to reduce the costs of assigning and passing the whole container.

These different goals typically result in completely different implementations. For example, strings are often implemented by using reference counting: vectors never are. Nevertheless, you can also use vectors as ordinary C-strings. See Section 7.3.3, page 278, for details.

## 13.3 字符串类详解

In this section, *字符串* stands for the corresponding string class: `string`, `wstring`, `u16string`, `u32string`, or any other specialization of class `basic_string<>`. Type `char` stands for the corresponding character type, which is `char` for `string`, `wchar_t` for `wstring`, `char16_t` for `u16string`, or `char32_t` for `u32string`. Other types and values in italic type have definitions that depend on individual definitions of the character type or traits class. The details about traits classes are provided in Section 16.1.4, page 853.

### 13.3.1 类型定义和静态值

- `string::traits_type`
  - 字符特性的类型。
  - 类 `basic_string` 的第二个模板参数。
  - 对于类型 `string`，它等效于 `char_traits<char>`。

- `string::value_type`
  - 字符的类型。
  - 它等效于 `traits_type::char_type`。
  - 对于类型 `string`，它等效于 `char`。

- `string::size_type`
  - 用于大小值和索引的无符号整型类型。
  - 它等效于 `allocator_type::size_type`。
  - 对于类型 `string`，它等效于 `size_t`。

- `string::difference_type`
  - 用于差值的有符号整型类型。
  - 它等效于 `allocator_type::difference_type`。
  - 对于类型 `string`，它等效于 `ptrdiff_t`。

- `string::reference`
  - 字符引用的类型。
  - 它等效于 `allocator_type::reference`。
  - 对于类型 `string`，它等效于 `char&`。

- `string::const_reference`
  - 常量字符引用的类型。
  - 它等效于 `allocator_type::const_reference`。
  - 对于类型 `string`，它等效于 `const char&`。

- `string::pointer`
  - 字符指针的类型。
  - 它等效于 `allocator_type::pointer`。
  - 对于类型 `string`，它等效于 `char*`。

- `string::const_pointer`
  - 常量字符指针的类型。
  - 它等效于 `allocator_type::const_pointer`。
  - 对于类型 `string`，它等效于 `const char*`。

- `string::iterator`
  - 迭代器的类型。
  - 确切类型由实现定义。
  - 对于类型 `string`，它通常是 `char*`。

- `string::const_iterator`
  - 常量迭代器的类型。
  - 确切类型由实现定义。
  - 对于类型 `string`，它通常是 `const char*`。

- `string::reverse_iterator`
  - 反向迭代器的类型。
  - 它等效于 `reverse_iterator<iterator>`。

- `string::const_reverse_iterator`
  - 常量反向迭代器的类型。
  - 它等效于 `reverse_iterator<const_iterator>`。

- `static const size_type string::npos`
  - 一个特殊值，表示“未找到”或“所有剩余字符”。
  - 它是一个由 -1 初始化的无符号整型值。
  - 使用 `npos` 时要小心。有关详细信息，请参见第 13.3.12 节，第 680 页。

### 13.3.2 创建、复制和销毁操作

- `string::string()`
  - 默认构造函数。
  - 创建一个空字符串。

- `string::string(const string& str)`
  - 拷贝构造函数。
  - 创建 `str` 的副本作为新字符串。

- `string::string(string&& str)`
  - 移动构造函数。
  - 使用现有字符串 `str` 的元素初始化新字符串。
  - 之后 `str` 的内容未定义。
  - 自 C++11 起可用。

- `string::string(const string& str, size_type str_idx)`
- `string::string(const string& str, size_type str_idx, size_type str_num)`
  - 创建一个新字符串，该字符串由 `str` 从索引 `str_idx` 开始的最多前 `str_num` 个字符初始化。
  - 如果省略 `str_num`，则使用从 `str_idx` 到 `str` 结尾的所有字符。
  - 如果 `str_idx > str.size()`，则抛出 `out_of_range`。
  - 如果结果大小超过最大字符数，则抛出 `length_error`。

- `string::string(const char* cstr)`
  - 创建一个由 C 字符串 `cstr` 初始化的字符串。
  - 字符串由 `cstr` 的所有字符初始化，直到但不包括 `'\0'`。
  - 请注意，传递空指针（`nullptr` 或 `NULL`）会导致未定义行为。
  - 如果结果大小超过最大字符数，则抛出 `length_error`。

- `string::string(const char* chars, size_type chars_len)`
  - 创建一个由字符数组 `chars` 的 `chars_len` 个字符初始化的字符串。
  - 请注意，`chars` 至少必须有 `chars_len` 个字符。字符可以有任意值。因此，`'\0'` 没有特殊含义。
  - 如果 `chars_len` 等于 `string::npos`，则抛出 `length_error`。
  - 如果结果大小超过最大字符数，则抛出 `length_error`。

- `string::string(size_type num, char c)`
  - 创建一个由 `num` 个字符 `c` 的出现初始化的字符串。
  - 如果 `num` 等于 `string::npos`，则抛出 `length_error`。
  - 如果结果大小超过最大字符数，则抛出 `length_error`。

- `string::string(InputIterator beg, InputIterator end)`
  - 创建一个由范围 `[beg,end)` 中的所有字符初始化的字符串。
  - 如果结果大小超过最大字符数，则抛出 `length_error`。

