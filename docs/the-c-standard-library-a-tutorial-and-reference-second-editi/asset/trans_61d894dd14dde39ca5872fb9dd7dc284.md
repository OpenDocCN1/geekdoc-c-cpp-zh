

```
string& string::assign (const string& str, size_type str_idx, size_type str_num)
```
- 最多分配 str 从索引 str_idx 开始的 str_num 个字符。
- 返回 *this。
- 如果 str_idx > str.size()，则抛出 out_of_range。

```
string& string::operator= (const char* cstr)
string& string::assign (const char* cstr)
```
- 两个操作都分配 C 字符串 cstr 的字符。
- 它们分配 cstr 的所有字符，直到但不包括 '\0'。
- 两个操作都返回 *this。
- 注意，传递空指针（nullptr 或 NULL）会导致未定义行为。
- 如果结果大小超过最大字符数，两个操作都会抛出 length_error。

```
string& string::assign (const char* chars, size_type chars_len)
```
- 分配字符数组 chars 的 chars_len 个字符。
- 返回 *this。
- 注意，chars 必须至少有 chars_len 个字符。字符可以有任意值。因此，'\0' 没有特殊含义。
- 如果结果大小超过最大字符数，则抛出 length_error。

```
string& string::operator= (char c)
```
- 将字符 c 分配为新值。
- 返回 *this。
- 此调用后，*this 仅包含此单个字符。

```
string& string::assign (size_type num, char c)
```
- 分配字符 c 的 num 个出现。
- 返回 *this。
- 如果 num 等于 string::npos，则抛出 length_error。
- 如果结果大小超过最大字符数，则抛出 length_error。

```
string& string::assign (InputIterator beg, InputIterator end)
```
- 分配范围 [beg,end) 的所有字符。
- 返回 *this。
- 如果结果大小超过最大字符数，则抛出 length_error。

```
string& string::operator= (initializer-list)
string& string::assign (initializer-list)
```
- 两个操作都分配 initializer-list 的字符。
- 两个操作都返回 *this。
- 如果结果大小超过最大字符数，两个操作都会抛出 length_error。
- 自 C++11 起可用。

```
void string::swap (string& str)
```

```
void swap (string& str1, string& str2)
```

两种形式都交换两个字符串的值，即 *this 和 str，或 str1 和 str2。

- 如果可能，应优先使用这些函数而非复制赋值，因为它们更快。事实上，它们保证具有常数复杂度。有关详细信息，请参见第 13.2.8 节，第 674 页。

## 追加字符

```
string& string::operator+= (const string& str)
```

```
string& string::append (const string& str)
```
- 两个操作都追加 str 的字符。
- 它们返回 *this。
- 如果结果大小超过最大字符数，两个操作都会抛出 length_error。

```
string& string::append (const string& str, size_type str_idx, size_type str_num)
```
- 最多追加 str 从索引 str_idx 开始的 str_num 个字符。
- 返回 *this。
- 如果 str_idx > str.size()，则抛出 out_of_range。
- 如果结果大小超过最大字符数，则抛出 length_error。

```
string& string::operator+= (const char* cstr)
```

```
string& string::append (const char* cstr)
```
- 两个操作都追加 C 字符串 cstr 的字符。
- 它们返回 *this。
- 注意，传递空指针（nullptr 或 NULL）会导致未定义行为。
- 如果结果大小超过最大字符数，两个操作都会抛出 length_error。

```
string& string::append (const char* chars, size_type chars_len)
```
- 追加字符数组 chars 的 chars_len 个字符。
- 返回 *this。
- 注意，chars 必须至少有 chars_len 个字符。字符可以有任意值。因此，'\0' 没有特殊含义。
- 如果结果大小超过最大字符数，则抛出 length_error。

```
string& string::append (size_type num, char c)
```
- 追加字符 c 的 num 个出现。
- 返回 *this。
- 如果结果大小超过最大字符数，则抛出 length_error。

```
string& string::operator+= (char c)
```

```
void string::push_back (char c)
```
- 两个操作都追加字符 c。
- 运算符 += 返回 *this。
- 如果结果大小超过最大字符数，两个操作都会抛出 length_error。

```
string& string::append (InputIterator beg, InputIterator end)
```
- 追加范围 [beg,end) 的所有字符。
- 返回 *this。
- 如果结果大小超过最大字符数，则抛出 length_error。

```
string& string::operator+= (initializer-list)
```

```
void string::append (initializer-list)
```
- 两个操作都追加 initializer-list 的所有字符。
- 两个操作都返回 *this。
- 如果结果大小超过最大字符数，两个操作都会抛出 length_error。
- 自 C++11 起可用。

## 插入字符

```
string& string::insert (size_type idx, const string& str)
```
- 插入 str 的字符，使新字符从索引 idx 开始。
- 返回 *this。
- 如果 idx > size()，则抛出 out_of_range。
- 如果结果大小超过最大字符数，则抛出 length_error。

```
string& string::insert (size_type idx, const string& str, size_type str_idx, size_type str_num)
```
- 最多插入 str 从索引 str_idx 开始的 str_num 个字符，使新字符从索引 idx 开始。
- 返回 *this。
- 如果 idx > size()，则抛出 out_of_range。
- 如果 str_idx > str.size()，则抛出 out_of_range。
- 如果结果大小超过最大字符数，则抛出 length_error。

```
string& string::insert (size_type idx, const char* cstr)
```
- 插入 C 字符串 cstr 的字符，使新字符从索引 idx 开始。
- 返回 *this。
- 注意，传递空指针（nullptr 或 NULL）会导致未定义行为。
- 如果 idx > size()，则抛出 out_of_range。
- 如果结果大小超过最大字符数，则抛出 length_error。

```
string& string::insert (size_type idx, const char* chars, size_type chars_len)
```
- 插入字符数组 chars 的 chars_len 个字符，使新字符从索引 idx 开始。
- 返回 *this。
- 注意，chars 必须至少有 chars_len 个字符。字符可以有任意值。因此，'\0' 没有特殊含义。
- 如果 idx > size()，则抛出 out_of_range。
- 如果结果大小超过最大字符数，则抛出 length_error。

```
string& string::insert (size_type idx, size_type num, char c)
```

```
iterator string::insert (const_iterator pos, size_type num, char c)
```
- 分别在 idx 或 pos 指定的位置插入字符 c 的 num 个出现。
- 第一种形式插入新字符，使其从索引 idx 开始。
- 第二种形式在迭代器 pos 所指向的字符之前插入新字符。
- 第一种形式返回 *this。
- 第二种形式返回第一个插入字符的位置，如果未插入任何字符，则返回 pos。
- 注意，这两个函数的重载可能导致歧义。如果将 0 作为第一个参数传递，它可以被解释为索引（通常转换为无符号类型），也可以被解释为迭代器（通常转换为 char*）。在这种情况下，应使用其精确类型传递索引。例如：
```
std::string s;
...
s.insert(0, 1, ' '); // ERROR: ambiguous
s.insert(std::string::size_type(0), 1, ' '); // OK
```
- 如果 idx > size()，两种形式都会抛出 out_of_range。
- 如果结果大小超过最大字符数，两种形式都会抛出 length_error。
- 在 C++11 之前，pos 的类型为 iterator，第二种形式的返回类型为 void。

```
iterator string::insert (const_iterator pos, char c)
```
- 在迭代器 pos 所指向的字符之前插入字符 c 的副本。
- 返回插入字符的位置。
- 如果结果大小超过最大字符数，则抛出 length_error。
- 在 C++11 之前，pos 的类型为 iterator。

