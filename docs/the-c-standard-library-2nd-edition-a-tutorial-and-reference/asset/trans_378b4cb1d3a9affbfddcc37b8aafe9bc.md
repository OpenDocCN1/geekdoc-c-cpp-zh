

std::string s = std::move(s1) + std::move(s2); // OK
// s1 and s2 have valid state with unspecified value
return s;
}

## 13.2.10 输入/输出运算符

通常的 I/O 运算符为字符串定义：

- 运算符 >> 从输入流读取一个字符串。
- 运算符 << 将一个字符串写入输出流。

这些运算符的行为与普通 C 字符串相同。特别是，运算符 >> 的操作如下：

- 如果设置了 skipws 标志（参见第 15.7.7 节，第 789 页），它将跳过前导空白。
- 它读取所有字符，直到发生以下任一情况：
  - 下一个字符是空白。
  - 流不再处于良好状态（例如，由于文件结束）。
  - 流的当前 width()（参见第 15.7.3 节，第 781 页）大于 0，并且已读取 width() 个字符。
  - 已读取 max_size() 个字符。
- 它将流的 width() 设置为 0。

因此，一般来说，输入运算符在跳过前导空白的同时读取下一个单词。空白是指 isspace(c, strm.getloc()) 为 true 的任何字符（isspace() 在第 16.4.4 节，第 895 页中解释）。

输出运算符也会考虑流的 width()。也就是说，如果 width() 大于 0，运算符 << 将写入至少 width() 个字符。

另请注意，自 C++11 起，运算符 << 和 >> 被声明为处理流的右值引用。例如，这允许你使用临时字符串流（有关详细信息，请参见第 15.10.2 节，第 806 页）。

## getline()

字符串类还提供了一个特殊的便利函数 std::getline() 用于逐行读取。该函数读取所有字符，包括前导空白，直到遇到行分隔符或文件结束。行分隔符被提取但不追加。默认情况下，行分隔符是换行字符，但你可以将自己的“行”分隔符作为可选参数传递。这样，你可以按任何任意字符分隔的标记逐个读取：

```
std::string s;
while (getline(std::cin,s)) { // for each line read from cin
    ...
}

while (getline(std::cin,s,';')) { // for each token separated by ';'
    ...
}
```

你不需要用 std:: 限定 getline()，因为在调用函数时，参数相关查找（ADL，也称为 Koenig 查找）将始终考虑定义参数类的命名空间。

请注意，如果按标记读取，换行字符不是特殊字符。在这种情况下，标记可能包含换行字符。

另请注意，自 C++11 起，getline() 已针对左值和右值流引用进行了重载，这允许使用临时字符串流：

```
void process (const std::string& filecontents)
{
    // process first line of passed string:
    std::string firstLine;
    std::getline(std::stringstream(filecontents), // OK since C++11
                firstLine);
    ...
}
```

有关字符串流的详细信息，请参见第 15.10 节，第 802 页。

## 13.2.11 搜索和查找

C++ 标准库提供了许多在字符串中搜索和查找字符或子串的功能。

- 通过使用**成员函数**，你可以搜索
  - 单个字符、字符序列（子串）或某个字符集中的一个字符
  - 向前和向后
  - 从字符串开头或内部的任何位置开始

- 通过使用**正则表达式库**（参见第 14 章），你可以搜索更复杂的字符序列模式。有关示例，请参见第 13.2.14 节，第 687 页。

- 通过使用**STL 算法**，你也可以搜索单个字符或特定字符序列（参见第 11.2.2 节，第 507 页）。请注意，这些算法允许你使用自己的比较准则（有关示例，请参见第 13.2.14 节，第 684 页）。

不要因为我写的是搜索“和”查找而感到困惑。它们几乎是同义词。搜索函数在名称中使用“find”。但是，不幸的是，它们不保证能找到任何东西。事实上，它们“搜索”某物或“尝试查找”某物。因此，我使用术语 *搜索* 来描述这些函数的行为，并使用 *查找* 来描述它们的名称。

## 用于搜索和查找的成员函数

所有搜索函数的名称中都包含单词 find。它们尝试根据作为参数传递的值查找字符位置。搜索的进行方式取决于 find 函数的确切名称。表 13.5 列出了字符串的所有搜索函数。

| 字符串函数 | 作用 |
| :--- | :--- |
| find() | 查找值的第一次出现 |
| rfind() | 查找值的最后一次出现（反向查找） |
| find_first_of() | 查找属于值的第一个字符 |
| find_last_of() | 查找属于值的最后一个字符 |
| find_first_not_of() | 查找不属于值的第一个字符 |
| find_last_not_of() | 查找不属于值的最后一个字符 |

## 表 13.5. 字符串搜索函数

所有搜索函数都返回与方案匹配的字符序列的第一个字符的索引。如果搜索失败，它们返回 npos。搜索函数使用以下参数方案：

- 第一个参数始终是要搜索的值。
- 第二个可选值表示在字符串中开始搜索的索引。
- 可选的第三个参数是要搜索的值的字符数。

不幸的是，此参数方案与其他字符串函数不同。对于其他字符串函数，起始索引是第一个参数，值及其长度是相邻参数。特别是，每个搜索函数都使用以下参数集进行重载：

- const string& value
  搜索字符串值的字符。
- const string& value, size_type idx
  搜索 value 的字符，从 *this 中的索引 idx 开始。
- const char* value
  搜索 C 字符串值的字符。
- const char* value, size_type idx
  搜索 C 字符串值的字符，从 *this 中的索引 idx 开始。
- const char* value, size_type idx, size_type value_len
  搜索字符数组 value 的前 value_len 个字符，从 *this 中的索引 idx 开始。因此，空字符 ('\0') 在 value 中没有特殊含义。
- const char value
  搜索字符值。
- const char value, size_type idx
  搜索字符值，从 *this 中的索引 idx 开始。

例如：

```
std::string s("Hi Bill, I'm ill, so please pay the bill");

s.find("ill")        // returns 4 (first substring "ill")
s.find("ill", 10)   // returns 13 (first substring "ill" starting from s[10])
s.rfind("ill")      // returns 37 (last substring "ill")
s.find_first_of("ill") // returns 1 (first char 'i' or 'l')
s.find_last_of("ill")  // returns 39 (last char 'i' or 'l')
s.find_first_not_of("ill") // returns 0 (first char neither 'i' nor 'l')
s.find_last_not_of("ill") // returns 36 (last char neither 'i' nor 'l')
s.find("hi")        // returns npos
```

请注意，STL 搜索算法的命名方案与字符串搜索函数不同（有关详细信息，请参见第 11.2.2 节，第 507 页）。

## 13.2.12 值 npos

如果搜索函数失败，它将返回 `string::npos`。请考虑以下示例：

```
std::string s;
std::string::size_type idx;   // be careful: don't use any other type!
...
idx = s.find("substring");
if (idx == std::string::npos) {
    ...
}
```

if 语句的条件当且仅当 "substring" 不是字符串 s 的一部分时才为真。

使用字符串值 `npos` 及其类型时要非常小心。当你想要检查返回值时，始终使用 `string::size_type` 作为返回值的类型，而不是 `int` 或 `unsigned`；否则，返回值与 `string::npos` 的比较可能不起作用。这种行为是由于设计决定 `npos` 被定义为 -1 而产生的：

```
namespace std {
    template <typename charT,
              typename traits = char_traits<charT>,
              typename Allocator = allocator<charT> >
    class basic_string {
    public:
        typedef typename Allocator::size_type size_type;
        ...
        static const size_type npos = -1;
        ...
    }; 
}
```

