
string::string(initializer-list)
- 使用 `initializer-list` 的字符创建一个新字符串。
- 自 C++11 起可用。
- 如果结果大小超过最大字符数，则抛出 `length_error`。

~string()
- 析构函数。
- 销毁所有字符并释放内存。

大多数构造函数允许您传递一个分配器作为额外参数（参见第 13.3.13 节，第 715 页）。

## 13.3.3 大小和容量操作

### 大小操作

`bool string::empty() const`
- 返回字符串是否为空（不包含任何字符）。
- 它等价于 `string::size() == 0`，但可能更快。

`size_type string::size() const`
`size_type string::length() const`
- 两个函数都返回当前字符数。
- 它们等价。
- 要检查字符串是否为空，应使用 `empty()`，因为它可能更快。

`size_type string::max_size() const`
- 返回字符串可能包含的最大字符数。
- 只要某个操作导致字符串长度大于 `max_size()`，该类就会抛出 `length_error`。

### 容量操作

`size_type string::capacity() const`
- 返回字符串在不重新分配的情况下可以包含的字符数。

`void string::reserve()`
`void string::reserve(size_type num)`
- 第一个形式是非绑定的收缩到适配请求。
- 第二个形式为至少 num 个字符预留内部内存。
- 如果 num 小于当前容量，则该调用被视为收缩容量的非绑定请求。
- 如果 num 小于当前字符数，则该调用被视为将容量收缩到适合当前字符数的非绑定请求（等价于第一个形式）。
- 容量永远不会减少到低于当前字符数。
- 此操作可能使对字符的引用、指针和迭代器失效。但是，保证在调用 reserve() 后直到插入操作会使大小大于 num 之前发生的插入操作期间不会进行重新分配。因此，reserve() 可以提高速度并帮助保持引用、指针和迭代器有效（有关详细信息，参见第 13.2.5 节，第 670 页）。

`void string::shrink_to_fit()`
- 将内部内存减少到适合当前字符数。
- 它与 reserve(0) 的效果相同。
- 该调用被视为允许特定于实现的优化的非绑定请求。
- 此操作可能使对字符的引用、指针和迭代器失效。
- 自 C++11 起可用。

## 13.3.4 比较

`bool comparison(const string& str1, const string& str2)`
`bool comparison(const string& str, const char* cstr)`
`bool comparison(const char* cstr, const string& str)`
- 第一个形式返回两个字符串比较的结果。
- 第二个和第三个形式返回字符串与 C 字符串比较的结果。
- comparison 可能是以下任意之一：
  - operator ==
  - operator !=
  - operator <
  - operator >
  - operator <=
  - operator >=
- 值按字典顺序比较（参见第 13.2.7 节，第 673 页）。

`int string::compare(const string& str) const`
- 将字符串 *this 与字符串 str 进行比较。
- 返回
  - 0 如果两个字符串相等
  - 小于 0 的值 如果 *this 按字典顺序小于 str
  - 大于 0 的值 如果 *this 按字典顺序大于 str
- 对于比较，使用 traits::compare()（参见第 16.1.4 节，第 854 页）。
- 有关详细信息，参见第 13.2.7 节，第 673 页。

`int string::compare(size_type idx, size_type len, const string& str) const`
- 将字符串 *this 从索引 idx 开始的最多 len 个字符与字符串 str 进行比较。
- 如果 idx > size()，则抛出 out_of_range。
- 比较按前面为 compare(str) 描述的方式执行。

`int string::compare(size_type idx, size_type len, const string& str, size_type str_idx, size_type str_len) const`
- 将字符串 *this 从索引 idx 开始的最多 len 个字符与字符串 str 从索引 str_idx 开始的最多 str_len 个字符进行比较。
- 如果 idx > size()，则抛出 out_of_range。
- 如果 str_idx > str.size()，则抛出 out_of_range。
- 比较按前面为 compare(str) 描述的方式执行。

`int string::compare(const char* cstr) const`
- 将字符串 *this 的字符与 C 字符串 cstr 的字符进行比较。
- 比较按前面为 compare(str) 描述的方式执行。

`int string::compare(size_type idx, size_type len, const char* cstr) const`
- 将字符串 *this 从索引 idx 开始的最多 len 个字符与 C 字符串 cstr 的所有字符进行比较。
- 比较按前面为 compare(str) 描述的方式执行。
- 注意，传递空指针（nullptr 或 NULL）会导致未定义行为。

`int string::compare(size_type idx, size_type len, const char* chars, size_type chars_len) const`
- 将字符串 *this 从索引 idx 开始的最多 len 个字符与字符数组 chars 的 chars_len 个字符进行比较。
- 比较按前面为 compare(str) 描述的方式执行。
- 注意，chars 必须至少有 chars_len 个字符。字符可以有任意值。因此，'\0' 没有特殊含义。
- 如果 chars_len 等于 string::npos，则抛出 length_error。

## 13.3.5 字符访问

`char& string::operator[](size_type idx)`
`const char& string::operator[](size_type idx) const`
- 两种形式都返回索引 idx 的字符（第一个字符的索引为 0）。
- length() 或 size() 是有效索引，运算符返回字符类型默认构造函数生成的值（对于 string 为 '\0'）。在 C++11 之前，length() 或 size() 对于非常量字符串是无效索引值。
- 传递无效索引会导致未定义行为。
- 对于非常量字符串返回的引用可能因字符串修改或重新分配而失效（有关详细信息，参见第 13.2.6 节，第 672 页）。
- 如果调用者无法确保索引有效，应使用 at()。

`char& string::at(size_type idx)`
`const char& string::at(size_type idx) const`
- 两种形式都返回索引为 idx 的字符（第一个字符的索引为 0）。
- 对于所有字符串，值为 length() 的索引都是无效的。
- 传递无效索引（小于 0 或大于或等于 length() 或 size()）会抛出 out_of_range 异常。
- 对于非常量字符串返回的引用可能因字符串修改或重新分配而失效（有关详细信息，参见第 13.2.6 节，第 672 页）。
- 通过确保索引有效，调用者可以使用 operator []，它更快。

`char& string::front()`
`const char& string::front() const`
- 两种形式都返回第一个字符。
- 对空字符串调用 front() 返回字符类型默认构造函数生成的值（对于 string 为 '\0'）。
- 对于非常量字符串返回的引用可能因字符串修改或重新分配而失效（有关详细信息，参见第 13.2.6 节，第 672 页）。

`char& string::back()`
`const char& string::back() const`
- 两种形式都返回最后一个字符。
- 对空字符串调用 back() 会导致未定义行为。
- 对于非常量字符串返回的引用可能因字符串修改或重新分配而失效（有关详细信息，参见第 13.2.6 节，第 672 页）。

## 13.3.6 生成 C 字符串和字符数组

`const char* string::c_str() const`
`const char* string::data() const`
- 将字符串内容作为字符数组返回，包括尾随的字符串结束字符 '\0'。因此，这对于字符串来说是一个有效的 C 字符串。
- 返回值由字符串拥有。因此，调用者既不能修改也不能释放或删除返回值。
- 返回值仅在字符串存在且仅对其调用常量函数期间有效。
- 在 C++11 之前，data() 的返回值保证包含字符串的所有字符，没有任何尾随 '\0' 字符。因此，data() 的返回值不是有效的 C 字符串。

`size_type string::copy(char* buf, size_type buf_size)`
`size_type string::copy(char* buf, size_type buf_size, size_type idx) const`
- 两种形式都将字符串的最多 buf_size 个字符（如果传递了 idx，则从索引 idx 开始）复制到字符数组 buf 中。
- 它们返回复制的字符数。
- 不追加空字符。因此，调用后 buf 的内容可能不是有效的 C 字符串。
- 调用者必须确保 buf 有足够的内存；否则，调用会导致未定义行为。
- 如果 idx > size()，则抛出 out_of_range。

## 13.3.7 修改操作

### 赋值

`string& string::operator=(const string& str)`
`string& string::assign(const string& str)`
- 复制赋值运算符。
- 两个操作都将字符串 str 的值赋给当前字符串。
- 它们返回 *this。

`string& string::operator=(string&& str)`
`string& string::assign(string&& str)`
- 移动赋值运算符。
- 将 str 的内容移动到 *this。
- 之后 str 的内容未定义。
- 返回 *this。
- 自 C++11 起可用。
