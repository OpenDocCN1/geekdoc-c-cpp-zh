

```
istream& getline (istream& strm, string& str)
istream& getline (istream&& strm, string& str)
istream& getline (istream& strm, string& str, char delim)
istream& getline (istream&& strm, string& str, char delim)
```

- 将 strm 的下一行字符读入字符串 str。
- 包括前导空白在内的所有字符，在出现以下任一情况时被提取：
  - strm.good() 为 false（可能会引发适当的异常）
  - 提取了 delim 或 strm.widen('\n')
  - 已存储 str.max_size() 个字符
- 行分隔符被提取但不追加。
- 内部内存会相应地重新分配。
- istream 是根据字符类型的 istream 类型 basic_istream<char>（参见第 15.2.1 节，第 748 页）。
- 右值引用的重载自 C++11 起可用。

### 13.3.11 数值转换

```
int stoi (const string& str, size_t* idxRet = nullptr, int base = 10)
int stol (const string& str, size_t* idxRet = nullptr, int base = 10)
int stoul (const string& str, size_t* idxRet = nullptr, int base = 10)
int stoll (const string& str, size_t* idxRet = nullptr, int base = 10)
int stoul (const string& str, size_t* idxRet = nullptr, int base = 10)
int stof (const string& str, size_t* idxRet = nullptr, int base = 10)
int stod (const string& str, size_t* idxRet = nullptr, int base = 10)
int stold (const string& str, size_t* idxRet = nullptr, int base = 10)
```

- 将 str 转换为相应的返回类型。
- str 可能是 string 或 wstring 类型的字符串。
- 跳过前导空白。
- 如果 idxRet != nullptr，它将返回未用于转换的第一个字符的索引。
- base 允许你指定一个基数。
- 如果无法进行转换，可能会抛出 std::invalid_argument；如果转换后的值超出返回类型可表示值的范围，可能会抛出 std::out_of_range。

```
string to_string (Type val)
wstring to_wstring (Type val)
```

- 将 val 转换为 string 或 wstring。
- val 的有效类型为 int、unsigned int、long、unsigned long、long long、unsigned long long、float、double 或 long double。

### 13.3.12 生成迭代器

```
iterator string::begin ()
const_iterator string::begin () const
const_iterator string::cbegin ()
```

- 所有形式都返回指向字符串开头（即第一个字符的位置）的随机访问迭代器。
- 如果字符串为空，则该调用等效于 end() 或 cend()。

```
iterator string::end ()
const_iterator string::end () const
const_iterator string::cend ()
```

- 所有形式都返回指向字符串末尾（即最后一个字符之后的位置）的随机访问迭代器。
- 请注意，末尾处的字符未定义。因此，*s.end() 和 *s.cend() 会导致未定义行为。
- 如果字符串为空，则该调用等效于 begin() 或 cbegin()。

```
reverse_iterator string::rbegin ()
const_reverse_iterator string::rbegin () const
const_reverse_iterator string::crbegin ()
```

- 所有形式都返回用于对字符串进行反向迭代的开头（即最后一个字符的位置）的随机访问迭代器。
- 如果字符串为空，则该调用等效于 rend() 或 crend()。
- 有关反向迭代器的详细信息，参见第 9.4.1 节，第 448 页。

```
reverse_iterator string::rend ()
const_reverse_iterator string::rend () const
const_reverse_iterator string::crend ()
```

- 所有形式都返回用于对字符串进行反向迭代的末尾（即第一个字符之前的位置）的随机访问迭代器。
- 请注意，反向末尾处的字符未定义。因此，*s.rend() 和 *s.crend() 会导致未定义行为。
- 如果字符串为空，则该调用等效于 rbegin() 或 crbegin()。
- 有关反向迭代器的详细信息，参见第 9.4.1 节，第 448 页。

### 13.3.13 分配器支持

字符串提供带有分配器支持的类的通常成员。

- string : allocator_type
  - 分配器的类型。
  - 类 basic_string<> 的第三个模板参数。
  - 对于类型 string，它等效于 allocator<char>。

- allocator_type string::get_allocator() const
  - 返回字符串的内存模型。

字符串还提供所有带有可选分配器参数的构造函数。以下是根据标准的所有字符串构造函数，包括它们的可选分配器参数：¹

```
namespace std {
template <typename charT,
          typename traits = char_traits<charT>,
          typename Allocator = allocator<charT> >
class basic_string {
public:
// default constructor
explicit basic_string(const Allocator& a = Allocator());

// copy and move constructor (with allocator)
basic_string(const basic_string& str);
basic_string(basic_string&& str);
basic_string(const basic_string& str, const Allocator& a);
basic_string(basic_string&& str, const Allocator& a);

// constructor for substrings
basic_string(const basic_string& str,
             size_type str_idx = 0,
             size_type str_num = npos,
             const Allocator& a = Allocator());

// constructor for C-strings
basic_string(const charT* cstr,
             const Allocator& a = Allocator());

// constructor for character arrays
basic_string(const charT* chars, size_type chars_len,
             const Allocator& a = Allocator());

// constructor for num occurrences of a character
basic_string(size_type num, charT c,
             const Allocator& a = Allocator());

// constructor for a range of characters
template <typename InputIterator>
basic_string(InputIterator beg, InputIterator end,
             const Allocator& a = Allocator());

// constructor for an initializer list
basic_string(initializer_list<charT>,
             const Allocator& a = Allocator());
...
} );
```

带分配器的拷贝构造函数、移动构造函数和初始化列表构造函数自 C++11 起可用。

这些构造函数的行为如第 13.3.2 节（第 694 页）所述，但额外允许你传递自己的内存模型对象。如果字符串由另一个字符串初始化，分配器也会被复制。12 有关分配器的更多详细信息，请参见第 19 章。

12 原标准规定，在复制字符串时使用默认分配器。然而，这说不通，因此这是修复此行为的建议解决方案。

## 第 14 章

## 正则表达式

本章介绍正则表达式库。该库允许你使用通配符和模式在字符串中搜索和替换字符。

原则上，你可以使用正则表达式执行以下操作：

- 将整个输入与正则表达式匹配
- 搜索与正则表达式匹配的模式
- 根据指定为正则表达式的标记分隔符对字符进行标记化
- 替换第一个或所有匹配正则表达式的子序列

对于所有这些操作，你可以使用不同的语法，这些语法用于定义正则表达式。

本章首先介绍各种操作，然后讨论不同的语法，最后详细列出正则表达式操作。

### 14.1 正则表达式匹配和搜索接口

首先，让我们看看如何检查字符序列是否匹配或部分匹配特定的正则表达式：

```
// regex/regex1.cpp
#include <regex>
#include <iostream>
using namespace std;

void out (bool b)
{
    cout << ( b ? "found" : "not found") << endl;
}
```

```
int main()
{
    // find XML/HTML-tagged value (using default syntax):
    regex reg1("<.*>.*</.*>");
    bool found = regex_match ("<tag>value</tag>",     // data
                              reg1);                  // regular expression
    out(found);

    // find XML/HTML-tagged value (tags before and after the value must match):
    regex reg2("(<.*>).*(</\\1>)");
    found = regex_match ("<tag>value</tag>",          // data
                         reg2);                       // regular expression
    out(found);

    // find XML/HTML-tagged value (using grep syntax):
    regex reg3("<\\<(.*)\\>.*<\\/\\1>", regex_constants::grep);
    found = regex_match ("<tag>value</tag>",          // data
                         reg3);                       // regular expression
    out(found);

    // use C-string as regular expression (needs explicit cast to regex):
    found = regex_match ("<tag>value</tag>",          // data
                         regex("<(.*)>.*</\\1>")); // regular expression
    out(found);
    cout << endl;

    // regex_match() versus regex_search():
    found = regex_match ("XML tag: <tag>value</tag>",
                         regex("<(.*)>.*</\\1>"));  // fails to match
    out(found);
    found = regex_match ("XML tag: <tag>value</tag>",
                         regex(".*<(.*)>.*</\\1>.*")); // matches
    out(found);
    found = regex_search ("XML tag: <tag>value</tag>",
                          regex("<(.*)>.*</\\1>")); // matches
    out(found);
    found = regex_search ("XML tag: <tag>value</tag>",
                          regex(".*<(.*)>.*</\\1>.*")); // matches
    out(found);
}
```

首先，我们在 std 命名空间中包含必要的头文件和全局标识符：

```
#include <regex>
using namespace std;
```

