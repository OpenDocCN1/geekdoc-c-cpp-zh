
# 37.3.2 `regex_search()`

若要在序列的一部分（例如文件）中查找模式，请使用 `regex_search()`：

| 操作 | 描述 | 默认参数 |
| :--- | :--- | :--- |
| `regex_search(b,e,pat,flags)` | 输入 **[b,e)** 是否包含 `regex` 模式 `pat` 的匹配？将结果放入 `match_results m`；使用选项 `flags` | `regex_search(b,e,m,pat,regex_constants::match_default)` |
| `regex_search(b,e,pat)` | 输入 **[b,e)** 是否包含 `regex` 模式 `pat` 的匹配？使用选项 `flags` | `regex_search(b,e,m,pat,regex_constants::match_default)` |
| `regex_search(x,m,pat,flags)` | 输入 `x` 是否包含 `regex` 模式 `pat` 的匹配？`x` 可以是 `basic_string` 或 C 风格字符串；将结果放入 `match_results m`；使用选项 `flags` | `regex_search(x,m,pat,regex_constants::match_default)` |
| `regex_search(x,m,pat)` | 输入 `x` 是否包含 `regex` 模式 `pat` 的匹配？`x` 可以是 `basic_string` 或 C 风格字符串 | `regex_search(x,m,pat,regex_constants::match_default)` |
| `regex_search(x,pat,flags)` | 输入 `x` 是否包含 `regex` 模式 `pat` 的匹配？`x` 可以是 `basic_string` 或 C 风格字符串；使用选项 `flags` | `regex_search(x,pat,regex_constants::match_default)` |
| `regex_search(x,pat)` | 输入 `x` 是否包含 `regex` 模式 `pat` 的匹配？`x` 可以是 `basic_string` 或 C 风格字符串 | `regex_search(x,pat,regex_constants::match_default)` |

*注意：匹配由 `match_flag_type` 选项控制（§37.3）。*

例如，我可以用下面的方式查找我名字中一些更常见的拼写错误：

```cpp
regex pat {"[Ss]tro?u?v?p?stra?o?u?p?b?"};

smatch m;
for (string s; cin>>s;)
    if (regex_search(s,m,pat))
        if (m[0]=="stroustrup" || m[0]=="Stroustrup")
            cout << "Found: " << m[0] << '\n';
```

给定合适的输入，这将输出 Stroustrup 的拼写错误，例如：

```text
Found: stroustrup
Found: Stroustrup
Found: stroustrup
Found: Stroustrup
```

请注意，即使模式“隐藏”在其他字符中，`regex_search()` 也能找到它。例如，它会在 `abstrustrub` 中找到 `strustrub`。如果希望将模式与输入字符串中的每个字符进行匹配，请使用 `regex_match`（§37.3.1）。

### 37.3.3 `regex_replace()`

若要对序列的一部分（例如文件）中的模式进行简单替换，请使用 `regex_replace()`：

| 操作 | 描述 | 默认参数 |
| :--- | :--- | :--- |
| `out=regex_replace(out,b,e,pat,fmt,flags)` | 将 [b:e) 复制到 `out`，查找 `regex` 模式 `pat`；当找到 `pat` 的匹配时，使用由 `flags` 控制的格式 `fmt` 将其复制到 `out`；`fmt` 可以是 `basic_string` 或 C 风格字符串 | `out=regex_replace(out,b,e,pat,fmt, regex_constants::match_defaults)` |
| `out=regex_replace(out,b,e,pat,fmt)` | 将 [b:e) 复制到 `out`，查找 `regex` 模式 `pat`；当找到 `pat` 的匹配时，使用格式 `fmt` 将其复制到 `out` | `out=regex_replace(out,b,e,pat,fmt, regex_constants::match_defaults)` |
| `s=regex_replace(x,pat,fmt,flags)` | 将 `x` 复制到 `s`，查找 `regex` 模式 `pat`；当找到 `pat` 的匹配时，使用由 `flags` 控制的格式 `fmt` 将其复制到 `s`；`x` 可以是 `basic_string` 或 C 风格字符串；`fmt` 可以是 `basic_string` 或 C 风格字符串 | `s=regex_replace(x,pat,fmt, regex_constants::match_defaults)` |
| `s=regex_replace(x,pat,fmt)` | 将 `x` 复制到 `s`，查找 `regex` 模式 `pat`；当找到 `pat` 的匹配时，使用格式 `fmt` 将其复制到 `s` | `s=regex_replace(x,pat,fmt, regex_constants::match_defaults)` |

*注意：匹配由 `match_flag_type` 选项控制（§37.3）。*

复制格式是使用 `regex` 的 `format()`（§37.2.2）完成的，采用 `$` 前缀表示法，例如，匹配使用 `$&`，第二个子匹配使用 `$2`。下面是一个小编程示例，它接受单词和数字对的字符串，并以每行一个 `{word,number}` 的形式输出它们：

```cpp
void test1()
{
    string input {"x 1 y2 22 zaq 34567"};
    regex pat {"(\\w+)\\s(\\d+)"};    // 单词 空格 数字
    string format {"{$1,$2}\\n"};

    cout << regex_replace(input,pat,format);
}
```

输出为：

```text
{x,1}
{y2,22}
{zaq,34567}
```

注意行首那些令人讨厌的“多余”空格。默认情况下，`regex_replace()` 将未匹配的字符复制到其输出中，因此 `pat` 未匹配的两个空格会被打印出来。

要消除这些空格，我们可以使用 `format_no_copy` 选项（§37.2.2）：

```cpp
cout << regex_replace(input,pat,format,regex_constants::format_no_copy);
```

现在我们将得到：

```text
{x,1}
{y2,22}
{zaq,34567}
```

子匹配不必按顺序输出：

```cpp
void test2()
{
    string input {"x 1 y 2 z 3"};
    regex pat {"(\\w+)\\s(\\d+)"}; // 单词 空格 数字
    string format {"$2: $1\\n"};

    cout << regex_replace(input,pat,format,regex_constants::format_no_copy);
}
```

现在我们将得到：

```text
1: x
2: y
3: z
```

## 37.4 正则表达式迭代器

`regex_search()` 函数允许我们在数据流中找到模式的单个出现。如果我们想要找到并处理所有这些出现该怎么办？如果数据被组织为易于识别的行或记录序列，我们可以遍历它们并对每个使用 `regex_match()`。如果我们要对模式的每个出现进行简单替换，可以使用 `regex_replace()`。如果我们想遍历字符序列并对模式的每个出现执行某些操作，我们就使用 `regex_iterator`。

### 37.4.1 `regex_iterator`

`regex_iterator` 是一个双向迭代器，当递增时，它会在序列中搜索模式的下一个匹配：

```cpp
template<class BI,
         class C = typename iterator_traits<BI>::value_type,
         class Tr = typename regex_traits<C>::type>
class regex_iterator {
public:
    using regex_type = basic_regex<C,Tr>;
    using value_type = match_results<BI>;
    using difference_type = ptrdiff_t;
    using pointer = const value_type*;
    using reference = const value_type&;
    using iterator_category = forward_iterator_tag;
    // ...
};
```

`regex_traits` 在 §37.5 中描述。

提供了一组常用的别名：

```cpp
using cregex_iterator = regex_iterator<const char*>;
using wcregex_iterator = regex_iterator<const wchar_t*>;
using sregex_iterator = regex_iterator<string::const_iterator>;
using wsregex_iterator = regex_iterator<wstring::const_iterator>;
```

`regex_iterator` 提供了一组最小的迭代器操作：

| 操作 | 描述 |
| :--- | :--- |
| `regex_iterator p {};` | p 是序列末尾 |
| `regex_iterator p {b,e,pat,flags};` | 遍历 [b:e)，使用选项 flags 查找 pat 的匹配 |
| `regex_iterator p {b,e,pat};` | p 初始化为 {b,e,pat,regex_constants::match_default} |
| `regex_iterator p {q};` | 拷贝构造函数（无移动构造函数） |
| `p=q` | 拷贝赋值（无移动赋值） |
| `p==q` | p 是否指向与 q 相同的 sub_match？ |
| `p!=q` | !(p==q) |
| `c=p` | c 是当前 sub_match |
| `x=p->m` | x=(*p).m |
| `++p` | 使 p 指向 p 的模式的下一次出现 |
| `q=p++` | q=p，然后 ++p |

`regex_iterator` 是一个双向迭代器，因此我们不能直接遍历 `istream`。

作为一个例子，我们可以输出 `string` 中所有由空白分隔的单词：

```cpp
void test1()
{
    string input = "aa as; asd +4+asdf asdfg";
    regex pat (R"(\s*(\w++))");
    for (sregex_iterator p(input.begin(),input.end(), pat); p!=sregex_iterator(); ++p)
        cout << (*p)[1] << '\n';
}
```

输出为：

```text
as
asd
asdfg
```

请注意，我们漏掉了第一个单词，**aa**，因为它前面没有空白。如果我们将模式简化为 `R"(\w++)"`，我们会得到

```text
aa
as
asd
e
asdf
asdfg
```

你不能通过 `regex_iterator` 写入，且 `regex_iterator()` 是唯一可能的序列末尾。

### 37.4.2 `regex_token_iterator`

`regex_token_iterator` 是 `regex_iterator` 的适配器，它遍历找到的 `match_results` 中的 `sub_matches`：

```cpp
template<class Bi,
         class C = typename iterator_traits<Bi>::value_type,
         class Tr = typename regex_traits<C>::type>
class regex_token_iterator {
public:
    using regex_type = basic_regex<C,Tr>;
    using value_type = sub_match<Bi>;
    using difference_type = ptrdiff_t;
    using pointer = const value_type*;
    using reference = const value_type&;
    using iterator_category = forward_iterator_tag;
    // ...
};
```

`regex_traits` 在 §37.5 中描述。

提供了一组常用的别名：

```cpp
using cregex_token_iterator = regex_token_iterator<const char*>;
using wcregex_token_iterator = regex_token_iterator<const wchar_t*>;
using sregex_token_iterator = regex_token_iterator<string::const_iterator>;
using wsregex_token_iterator = regex_token_iterator<wstring::const_iterator>;
```

`regex_token_iterator` 提供了一组最小的迭代器操作：

