

```cpp
using const_iterator = implementation-defined;
using iterator = const_iterator;
using difference_type =
typename iterator_traits<BidirectionalIterator>::difference_type;
using size_type =
typename allocator_traits<Allocator>::size_type;
using allocator_type = Allocator;
using char_type =
typename iterator_traits<BidirectionalIterator>::value_type;
using string_type = basic_string<char_type>;
```

```cpp
// 28.10.1, construct/copy/destroy
explicit match_results(const Allocator& a = Allocator());
match_results(const match_results& m);
match_results(match_results&& m) noexcept;
match_results& operator=(const match_results& m);
match_results& operator=(match_results&& m);
~match_results();
```

```cpp
// 28.10.2, state
bool ready() const noexcept;
```

```cpp
// 28.10.3, size
size_type size() const;
size_type max_size() const;
bool empty() const;
```

```cpp
// 28.10.4, element access
difference_type length(size_type sub = 0) const;
difference_type position(size_type sub = 0) const;
string_type str(size_type sub = 0) const;
const_reference operator[](size_type n) const;

const_reference prefix() const;
const_reference suffix() const;
const_iterator begin() const;
const_iterator cbegin() const;
const_iterator end() const;
const_iterator cend() const;
```

```cpp
// 28.10.5, format
template <class OutputIterator>
OutputIterator
format(OutputIterator out,
       const char_type* fmt_first, const char_type* fmt_last,
       regex_constants::match_flag_type flags = regex_constants::format_default) const;
template <class OutputIterator, class ST, class SA>
OutputIterator
format(OutputIterator out,
       const basic_string<char_type, ST, SA>& fmt,
       regex_constants::match_flag_type flags = regex_constants::format_default) const;
template <class ST, class SA>
basic_string<char_type, ST, SA>
format(const basic_string<char_type, ST, SA>& fmt,
       regex_constants::match_flag_type flags = regex_constants::format_default) const;
string_type
format(const char_type* fmt,
       regex_constants::match_flag_type flags = regex_constants::format_default) const;

// 28.10.6, allocator
allocator_type get_allocator() const;

// 28.10.7, swap
void swap(match_results& that);

}
```

## 28.10.1 match_results 构造函数 [re.results.const]

- 1 在所有 match_results 构造函数中，Allocator 参数的副本将用于构造函数或成员函数在对象生命周期内执行的任何内存分配。

```cpp
match_results(const Allocator& a = Allocator());
```

- 2 效果：构造 match_results 类的一个对象。

- 3 后置条件：ready() 返回 false。size() 返回 0。

```cpp
match_results(const match_results& m);
```

- 4 效果：构造 match_results 类的一个对象，作为 m 的副本。

```cpp
match_results(match_results&& m) noexcept;
```

- 5 效果：从 m 移动构造 match_results 类的一个对象，满足表 134 中相同的后置条件。此外，存储的 Allocator 值从 m.get_allocator() 移动构造。

- 6 抛出：无。

```cpp
match_results& operator=(const match_results& m);
```

- 7 效果：将 m 赋值给 *this。此函数的后置条件在表 134 中指示。

```cpp
match_results& operator=(match_results&& m);
```

- 8 效果：将 m 移动赋值给 *this。此函数的后置条件在表 134 中指示。

## 表 134 — match_results 赋值运算符效果

| 元素 | 值 |
|---|---|
| ready() | m.ready() |
| size() | m.size() |
| str(n) | m.str(n) 对于所有整数 n < m.size() |
| prefix() | m.prefix() |
| suffix() | m.suffix() |
| (*this)[n] | m[n] 对于所有整数 n < m.size() |
| length(n) | m.length(n) 对于所有整数 n < m.size() |
| position(n) | m.position(n) 对于所有整数 n < m.size() |

## 28.10.2 match_results 状态 [re.results.state]

```cpp
bool ready() const;
```

- 1 返回：如果 *this 具有完全建立的结果状态，则返回 true，否则返回 false。

## 28.10.3 match_results 大小 [re.results.size]

```cpp
size_type size() const;
```

返回：如果 *this 表示一次成功匹配的结果，则为已匹配正则表达式中标记子表达式的数量加一。否则返回 0。[ 注：match_results 对象的状态只能通过将该对象传递给 regex_match 或 regex_search 来修改。章节 28.11.2 和 28.11.3 指定了这些算法对其 match_results 参数的影响。——结束注 ]

```cpp
size_type max_size() const;
```

返回：*this 可以存储的 sub_match 元素的最大数量。

```cpp
bool empty() const;
```

返回：size() == 0。

## 28.10.4 match_results 元素访问 [re.results.acc]

```cpp
difference_type length(size_type sub = 0) const;
```

要求：ready() == true。

返回：(*this)[sub].length()。

```cpp
difference_type position(size_type sub = 0) const;
```

要求：ready() == true。

返回：从目标序列起始位置到 (*this)[sub].first 的距离。

```cpp
string_type str(size_type sub = 0) const;
```

要求：ready() == true。

返回：string_type((*this)[sub])。

```cpp
const_reference operator[](size_type n) const;
```

要求：ready() == true。

返回：对表示与标记子表达式 n 匹配的字符序列的 sub_match 对象的引用。如果 n == 0，则返回对表示与整个正则表达式匹配的字符序列的 sub_match 对象的引用。如果 n >= size()，则返回表示未匹配子表达式的 sub_match 对象。

```cpp
const_reference prefix() const;
```

要求：ready() == true。

返回：对表示从被匹配/搜索字符串的起始位置到找到的匹配的起始位置的字符序列的 sub_match 对象的引用。

```cpp
const_reference suffix() const;
```

要求：ready() == true。

返回：对表示从找到的匹配的结束位置到被匹配/搜索字符串的结束位置的字符序列的 sub_match 对象的引用。

```cpp
const_iterator begin() const;
const_iterator cbegin() const;
```

返回：一个起始迭代器，用于枚举 *this 中存储的所有子表达式。

```cpp
const_iterator end() const;
const_iterator cend() const;
```

- 14 返回：一个终止迭代器，用于枚举 *this 中存储的所有子表达式。

## 28.10.5 match_results 格式化 [re.results.form]

```cpp
template <class OutputIterator>
OutputIterator format(
OutputIterator out,
const char_type* fmt_first, const char_type* fmt_last,
regex_constants::match_flag_type flags = regex_constants::format_default) const;
```

- 1 要求：ready() == true 且 OutputIterator 应满足输出迭代器的要求（[24.2.4]）。

- 2 效果：将字符序列 [fmt_first, fmt_last) 复制到输出迭代器 out。将复制范围中的每个格式说明符或转义序列替换为它所代表的字符或 *this 中它所引用的字符序列。flags 中指定的位掩码确定识别哪些格式说明符和转义序列。

- 3 返回：out。

```cpp
template <class OutputIterator, class ST, class SA>
OutputIterator format(
OutputIterator out,
const basic_string<char_type, ST, SA>& fmt,
regex_constants::match_flag_type flags = regex_constants::format_default) const;
```

- 4 效果：等效于：
- return format(out, fmt.data(), fmt.data() + fmt.size(), flags);

```cpp
template <class ST, class SA>
basic_string<char_type, ST, SA> format(
const basic_string<char_type, ST, SA>& fmt,
regex_constants::match_flag_type flags = regex_constants::format_default) const;
```

- 5 要求：ready() == true。

- 6 效果：构造类型为 basic_string<char_type, ST, SA> 的空字符串结果并调用：
- format(back_inserter(result), fmt, flags);

- 7 返回：result。

```cpp
string_type format(
const char_type* fmt,
regex_constants::match_flag_type flags = regex_constants::format_default) const;
```

- 8 要求：ready() == true。

- 9 效果：构造类型为 string_type 的空字符串结果并调用：
- format(back_inserter(result), fmt, fmt + char_traits<char_type>::length(fmt), flags);

- 10 返回：result。

## 28.10.6 match_results 分配器 [re.results.all]

```cpp
allocator_type get_allocator() const;
```

- 1 返回：传递给对象构造函数的 Allocator 的副本，或者如果该分配器已被替换，则返回最近替换项的副本。

