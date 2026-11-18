

## 24.3.3.7 operator>> [string.op.>>]

```
template<class charT, class traits, class Allocator>
bool operator>>(const basic_string<charT, traits, Allocator>& lhs,
const basic_string<charT, traits, Allocator>& rhs) noexcept;
```

- 1 返回：lhs.compare(rhs) > 0.

```
template<class charT, class traits, class Allocator>
bool operator>>(const charT* lhs, const basic_string<charT, traits, Allocator>& rhs);
```

- 2 返回：rhs.compare(lhs) < 0.

```
template<class charT, class traits, class Allocator>
bool operator>>(const basic_string<charT, traits, Allocator>& lhs,
const charT* rhs);
```

- 3 返回：lhs.compare(rhs) > 0.

## 24.3.3.8 swap [string.special]

```
template<class charT, class traits, class Allocator>
void swap(basic_string<charT, traits, Allocator>& lhs,
basic_string<charT, traits, Allocator>& rhs)
noexcept(noexcept(lhs.swap(rhs)));
```

- 1 作用：等效于：lhs.swap(rhs);

## 24.3.3.9 插入符和提取符 [string.io]

```
template<class charT, class traits, class Allocator>
basic_istream<charT, traits>&
operator>>(basic_istream<charT, traits>& is, basic_string<charT, traits, Allocator>& str);
```

- 1 作用：表现为格式化输入函数（30.7.4.2.1）。构造哨兵对象后，如果哨兵转换为 true，则调用 str.erase()，并从 is 提取字符并追加到 str，仿佛调用了 str.append(1, c)。如果 is.width() 大于零，则追加的字符最大数 n 为 is.width()；否则 n 为 str.max_size()。字符被提取并追加，直到发生以下任一情况：

  - (1.1) 已存储 n 个字符；
  - (1.2) 输入序列出现文件结束；
  - (1.3) 对下一个可用输入字符 c，isspace(c, is.getloc()) 为 true。

- 2 提取最后一个字符（如果有）后，调用 is.width(0) 并销毁哨兵对象。

- 3 如果函数未提取任何字符，则调用 is.setstate(ios::failbit)，这可能抛出 ios_base::failure（30.5.5.4）。

- 4 返回：is。

```
template<class charT, class traits, class Allocator>
basic_ostream<charT, traits>&
operator<<(basic_ostream<charT, traits>& os,
const basic_string<charT, traits, Allocator>& str);
```

- 5 作用：等效于：return os << basic_string_view<charT, traits>(str);

```
template<class charT, class traits, class Allocator>
basic_istream<charT, traits>&
getline(basic_istream<charT, traits>& is,
basic_string<charT, traits, Allocator>& str,
charT delim);
template<class charT, class traits, class Allocator>
basic_istream<charT, traits>&
getline(basic_istream<charT, traits>&& is,
basic_string<charT, traits, Allocator>& str,
charT delim);
```

- 6 作用：表现为非格式化输入函数（30.7.4.3），但不影响后续对 basic_istream<>::gcount() 调用所返回的值。构造哨兵对象后，如果哨兵转换为 true，则调用 str.erase()，并从 is 提取字符并追加到 str，仿佛调用了 str.append(1, c)，直到发生以下任一情况：

  - (6.1) 输入序列出现文件结束（在这种情况下，getline 函数调用 is.setstate(ios_base::eofbit)）。
  - (6.2) 对下一个可用输入字符 c，traits::eq(c, delim) 为真（在这种情况下，c 被提取但不被追加）（30.5.5.4）
  - (6.3) 已存储 str.max_size() 个字符（在这种情况下，函数调用 is.setstate(ios_base::failbit)）（30.5.5.4）

- 7 按所示顺序测试条件。在任何情况下，提取最后一个字符后，销毁哨兵对象。

- 8 如果函数未提取任何字符，则调用 is.setstate(ios_base::failbit)，这可能抛出 ios_base::failure（30.5.5.4）。

- 9 返回：is。

```
template<class charT, class traits, class Allocator>
basic_istream<charT, traits>&
getline(basic_istream<charT, traits>&& is,
basic_string<charT, traits, Allocator>& str);
```

- 10 返回：getline(is, str, is.widen('\n')).

## 24.3.4 数值转换

```
int stoi(const string& str, size_t* idx = nullptr, int base = 10);
long stol(const string& str, size_t* idx = nullptr, int base = 10);
unsigned long stoul(const string& str, size_t* idx = nullptr, int base = 10);
long long stoll(const string& str, size_t* idx = nullptr, int base = 10);
unsigned long long stoull(const string& str, size_t* idx = nullptr, int base = 10);
```

- 1 作用：前两个函数调用 strtol(str.c_str(), ptr, base)，最后三个函数分别调用 strtoul(str.c_str(), ptr, base)、strtoll(str.c_str(), ptr, base) 和 strtoull(str.c_str(), ptr, base)。每个函数返回转换结果（如果有）。参数 ptr 指向函数内部的一个对象，用于确定存储在 *idx 处的内容。如果函数未抛出异常且 idx != 0，则函数在 *idx 中存储 str 的第一个未转换元素的索引。

- 2 返回：转换结果。

- 3 抛出：如果 strtol、strtoul、strtoll 或 strtoull 报告无法执行任何转换，则抛出 invalid_argument。如果 strtol、strtoul、strtoll 或 strtoull 将 errno 设置为 ERANGE，或转换值超出返回类型可表示的范围，则抛出 out_of_range。

```
float stof(const string& str, size_t* idx = nullptr);
double stod(const string& str, size_t* idx = nullptr);
long double stold(const string& str, size_t* idx = nullptr);
```

- 1 作用：这些函数分别调用 strtof(str.c_str(), ptr)、strtod(str.c_str(), ptr) 和 strtold(str.c_str(), ptr)。每个函数返回转换结果（如果有）。参数 ptr 指向函数内部的一个对象，用于确定存储在 *idx 处的内容。如果函数未抛出异常且 idx != 0，则函数在 *idx 中存储 str 的第一个未转换元素的索引。

- 2 返回：转换结果。

- 3 抛出：如果 strtof、strtod 或 strtold 报告无法执行任何转换，则抛出 invalid_argument。如果 strtof、strtod 或 strtold 将 errno 设置为 ERANGE，或转换值超出返回类型可表示的范围，则抛出 out_of_range。

```
string to_string(int val);
string to_string(unsigned val);
string to_string(long val);
string to_string(unsigned long val);
string to_string(long long val);
string to_string(unsigned long long val);
string to_string(float val);
string to_string(double val);
string to_string(long double val);
```

- 返回：每个函数返回一个 string 对象，其中包含其参数值的字符表示形式，该形式将通过调用 sprintf(buf, fmt, val) 生成，格式说明符分别为 "%d"、"%u"、"%ld"、"%lu"、"%lld"、"%llu"、"%f"、"%f" 或 "%Lf"，其中 buf 指向足够大小的内部字符缓冲区。

```
int stoi(const wstring& str, size_t* idx = nullptr, int base = 10);
long stol(const wstring& str, size_t* idx = nullptr, int base = 10);
unsigned long stoul(const wstring& str, size_t* idx = nullptr, int base = 10);
long long stoll(const wstring& str, size_t* idx = nullptr, int base = 10);
unsigned long long stoull(const wstring& str, size_t* idx = nullptr, int base = 10);
```

- 1 作用：前两个函数调用 wcstol(str.c_str(), ptr, base)，最后三个函数分别调用 wcstol(str.c_str(), ptr, base)、wcstoll(str.c_str(), ptr, base) 和 wcstoull(str.c_str(), ptr, base)。每个函数返回转换结果（如果有）。参数 ptr 指向函数内部的一个对象，用于确定存储在 *idx 处的内容。如果函数未抛出异常且 idx != 0，则函数在 *idx 中存储 str 的第一个未转换元素的索引。

- 2 返回：转换结果。

- 3 抛出：如果 wcstol、wcstoul、wcstoll 或 wcstoull 报告无法执行任何转换，则抛出 invalid_argument。如果转换值超出返回类型可表示的范围，则抛出 out_of_range。

```
float stof(const wstring& str, size_t* idx = nullptr);
double stod(const wstring& str, size_t* idx = nullptr);
long double stold(const wstring& str, size_t* idx = nullptr);
```

- 1 作用：这些函数分别调用 wcstof(str.c_str(), ptr)、wcstod(str.c_str(), ptr) 和 wcstold(str.c_str(), ptr)。每个函数返回转换结果（如果有）。参数 ptr 指向函数内部的一个对象，用于确定存储在 *idx 处的内容。如果函数未抛出异常且 idx != 0，则函数在 *idx 中存储 str 的第一个未转换元素的索引。

