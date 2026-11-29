

同样，要初始化它，可以传递字符序列的起始和结束位置以及一个正则表达式。此外，你可以指定一个整数值列表，这些值代表“标记化”的元素。

- -1 表示你关心匹配的正则表达式（标记分隔符）之间的所有子序列。
- 0 表示你关心所有匹配的正则表达式（标记分隔符）。
- 任何其他值 n 表示你关心正则表达式内匹配的第 n 个子表达式。

现在考虑以下示例：

```cpp
// regex/regex_token_iterator.cpp
#include <string>
#include <regex>
#include <iostream>
#include <algorithm>
using namespace std;
int main()
{
    string data = "<person>\n"
                  " <first>Nico</first>\n"
                  " <last>Josuttis</last>\n"
                  "</person>\n";
    regex reg("<(.*)>(.*)</(\\1)>");
    // iterate over all matches (using a regex_token_iterator):
    sregex_token_iterator pos(data.cbegin(), data.end(), // sequence
                              reg, // token separator
                              {0,2}); // 0: full match; 2: second substring
    sregex_token_iterator end;
    for ( ; pos!=end; ++pos ) {
        cout << "match: " << pos->str() << endl;
    }
    cout << endl;
}
```

```cpp
string names = "nico, jim, helmut, paul, tim, john paul, rita";
regex sep("[ \t\n]*[,;.!][ \t\n]*"); // separated by , or . and spaces
sregex_token_iterator p(names.cbegin(), names.end(), // sequence
                        sep, // separator
                        {-1}); // -1: values between separators
sregex_token_iterator e;
for ( ; p!=e ; ++p ) {
    cout << "name: " << *p << endl;
}
}
```

该程序的输出如下：

```
match: <first>Nico</first>
match: Nico
match: <last>Josuttis</last>
match: Josuttis
```

```
name: nico
name: jim
name: helmut
name: paul
name: tim
name: john paul
name: rita
```

这里，针对字符串的正则标记迭代器（前缀 s）由字符序列 data、正则表达式 reg 和两个索引的列表（0 和 2）初始化：

```cpp
sregex_token_iterator pos(data.begin(), data.end(), // sequence
                          reg, // token separator
                          {0,2}); // 0: full match, 2: second substring
```

我们感兴趣的索引列表定义了我们关心所有匹配项以及每个匹配项的第二个子字符串。

这种正则标记迭代器的常见应用演示了下一次迭代。这里，我们有一个名称列表：

```cpp
string names = "nico, jim, helmut, paul, tim, john paul, rita";
```

现在一个正则表达式定义了分隔这些名称的内容。这里，它是逗号或分号或句点，周围可带有可选空白（空格、制表符和换行符）：

```cpp
regex sep("[ \t\n]*[,.;][ \t\n]*"); // separated by ; , or . and spaces
```

或者，你可以使用以下正则表达式（参见第 14.8 节，第 738 页）：

```cpp
regex sep("[[:space:]]*[,.;][[:space:]]*"); // separated by ; , or . and spaces
```

因为我们只关心这些标记分隔符之间的值，所以程序处理列表中的每个名称（已删除空格）。

请注意，regex_token_iterator 的接口允许你以多种方式指定感兴趣的标记：

- 你可以传递一个整数值。
- 你可以传递一个整数值的初始化列表（参见第 3.1.3 节，第 15 页）。
- 你可以传递一个整数值的 vector。
- 你可以传递一个整数值的数组。

## 14.5 替换正则表达式

最后，让我们看看允许你替换与正则表达式匹配的字符序列的接口。考虑以下示例：

```cpp
// regex/regex_replace.cpp

#include <string>
#include <regex>
#include <iostream>
#include <iterator>
using namespace std;

int main()
{
    string data = "<person>\n"
        " <first>Nico</first>\n"
        " <last>Josuttis</last>\n"
        "</person>\n";

    regex reg("<(.*)>(.*)</(\\1)>");

    // print data with replacement for matched patterns
    cout << regex_replace (data,
                           reg,
                           "<$1 value=\"$2\"/>")
         << endl;

    // same using sed syntax
    cout << regex_replace (data,
                           reg,
                           "<\\1 value=\"\\2\"/>",
                           regex_constants::format_sed)
         << endl;

    // use iterator interface, and
    // - format_no_copy: don't copy characters that don't match
    // - format_first_only: replace only the first match found
    string res2;
    regex_replace (back_inserter(res2), // destination
                   data.begin(), data.end(), // source range
                   reg,
                   "<$1 value=\"$2\"/>", // replacement
                   regex_constants::format_no_copy
                   | regex_constants::format_first_only);

    cout << res2 << endl;
}
```

这里我们再次使用正则表达式来匹配带 XML/HTML 标签的值。但这次，我们将输入转换为以下输出：

```
<person>
<first value="Nico"/>
<last value="Josuttis"/>
</person>
```

```
<person>
<first value="Nico"/>
<last value="Josuttis"/>
</person>
```

```
<first value="Nico"/>
```

为此，我们指定一个替换字符串，其中可以使用字符 $ 引用匹配的子表达式（参见表 14.1）。这里，我们使用 $1 和 $2 来在替换中引用找到的标签和值：

```
<$1 value="$2"/> // replacement using default syntax
```

同样，我们可以通过使用原始字符串来避免转义引号：

```
R"(<$1 value="$2"/>)" // replacement using default syntax
```

通过传递正则常量 `regex_constants::format_sed`，你可以改用 UNIX 命令 sed 的替换语法（参见表 14.1 的第二列）：

```
"<\1 value="\2"/>" // replacement using sed syntax
```

同样，通过使用原始字符串，我们可以避免转义反斜杠：

```
R"(<\1 value="\2"/>)" // replacement using sed syntax specified as raw string
```

| 默认模式 | sed 模式 | 含义 |
|---|---|---|
| `&` | `&` | 匹配的模式 |
| `$n` | `\n` | 第 n 个匹配的捕获组 |
| $\` | | 匹配模式的前缀 |
| `$'` | | 匹配模式的后缀 |
| `$$` | | 字符 $ |

表 14.1. 正则替换符号

## 14.6 正则标志

我们已经介绍了一些可用于影响正则接口行为的正则常量：

```cpp
regex reg3("<\\((.+)>).*<\\/\\1>", regex_constants::grep); // use grep grammar
regex_replace(data, reg,
              string("<\\1 value=\"\\2\"/> "),
              regex_constants::format_sed); // use sed replacement syntax
```

但还有更多。表 14.2 列出了正则库提供的所有正则常量及其可用位置。原则上，它们始终可以作为可选的最后参数传递给正则构造函数或正则函数。

下面是一个演示某些标志用法的小程序：

```cpp
// regex/regex4.cpp
#include <string>
#include <regex>
#include <iostream>
using namespace std;

int main()
{
    // case-insensitive find LaTeX index entries
    string pat1 = R"(\(.*\index\{([^}]*)\})")"; // first capture group
    string pat2 = R"(\(.*\index\{(.*)\(.*\})")"; // 2nd and 3rd capture group
    regex pat(pat1 + "|" + pat2,
              regex_constants::egrep | regex_constants::icase);

    // initialize string with characters from standard input:
    string data((istreambuf_iterator<char>(cin)),
                istreambuf_iterator<char>());

    // search and print matching index entries:
    smatch m;
    auto pos = data.cbegin();
    auto end = data.cend();
    for (; regex_search(pos, end, m, pat); pos = m.suffix().first) {
        cout << "match: " << m.str() << endl;
        cout << " val: " << m.str(1) << m.str(2) << endl;
        cout << " see: " << m.str(3) << endl;
    }
}
```

| regex_constants | 含义 |
|---|---|
| **正则语法：** | |
| ECMAScript | 使用 ECMAScript 语法（默认）。 |
| basic | 使用 POSIX 的基本正则表达式（BRE）语法。 |
| extended | 使用 POSIX 的扩展正则表达式（ERE）语法。 |
| awk | 使用 UNIX 工具 awk 的语法。 |
| grep | 使用 UNIX 工具 grep 的语法。 |
| egrep | 使用 UNIX 工具 egrep 的语法。 |
| **其他创建标志：** | |
| icase | 忽略大小写。 |
| nosubs | 不在匹配结果中存储子序列。 |
| optimize | 针对匹配速度而非正则创建速度进行优化。 |
| collate | 形式为 [a-b] 的字符范围应受区域设置影响。 |
| **算法标志：** | |
| match_not_null | 空序列不应匹配。 |
| match_not_bol | 第一个字符不应匹配行首（模式 ^）。 |
| match_not_eol | 最后一个字符不应匹配行尾（模式 $）。 |
| match_not_bow | 第一个字符不应匹配单词首（模式 \b）。 |
| match_not_eow | 最后一个字符不应匹配单词尾（模式 \b）。 |
| match_continuous | 表达式仅应匹配以第一个字符开头的子序列。 |
| match_any | 如果可能多个匹配，任何匹配均可接受。 |
| match_prev_avail | 第一个字符之前的位置是有效位置（忽略 match_not_bol 和 match_not_bow）。 |
| **替换标志：** | |
| format_default | 使用默认（ECMAScript）替换语法。 |
| format_sed | 使用 UNIX 工具 sed 的替换语法。 |
| format_first_only | 仅替换第一个匹配项。 |
| format_no_copy | 不复制不匹配的字符。 |

表 14.2. 命名空间 std::regex_constants 的正则常量

目标是查找 [E]x 索引条目，这些条目可能带有一个或两个参数。此外，条目可能使用小写或大写模式。因此，我们需要查找以下两种情况之一：

- 一个反斜杠，后跟一些字符和 index（小写或大写），然后是用大括号括起来的索引条目，例如：
  - `\INDEX{STL}%`
  - `\MAININDEX{standard template library}%`
- 一个反斜杠，后跟一些字符和 index（小写或大写），然后是索引条目和一个“另见”条目，均用大括号括起来，例如：
  - `\SEEINDEX{standard template library}{STL}%`

