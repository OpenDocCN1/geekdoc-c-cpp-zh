

同样，要初始化它，可以传递字符序列的起始和结束位置以及一个正则表达式。此外，你可以指定一个整数值列表，它们表示“标记化”的元素：

- -1 表示你关心匹配正则表达式之间的所有子序列（标记分隔符）。
- 0 表示你关心所有匹配的正则表达式（标记分隔符）。
- 任何其他值 n 表示你关心正则表达式内匹配的第 n 个子表达式。

现在考虑以下示例：

```cpp
// regex/regextokeniter1.cpp

#include <string>
#include <regex>
#include <iostream>
#include <algorithm>

using namespace std;

int main()
{
    string data = "<person>\n"
                  "<first>Nico</first>\n"
                  "<last>Josuttis</last>\n"
                  "</person>\n";

    regex reg("(<.*>)(.*)(</\\1>)");

    // iterate over all matches (using a regex_token_iterator):
    sregex_token_iterator pos(data.cbegin(), data.cend(), // sequence
                              reg,                        // token separator
                              {0,2});                     // // 0: full match, 2: second substring
    sregex_token_iterator end;
    for ( ; pos!=end ; ++pos ) {
        cout << "match: " << pos->str() << endl;
    }
    cout << endl;
}
```

```cpp
string names = "nico, jim, helmut, paul, tim, john paul, rita";
regex sep("[ \t\n]*[,;][ \t\n]*");   // separated by , or ; and spaces
sregex_token_iterator p(names.cbegin(), names.cend(), // sequence
                        sep,                          // separator
                        -1);                          // -1: values between separators
sregex_token_iterator e;
for ( ; p!=e ; ++p ) {
    cout << "name: " << *p << endl;
}
}
```

程序的输出如下：

```
match: <first>Nico</first>
match: Nico
match: <last>Josuttis</last>
match: Josuttis

name: nico
name: jim
name: helmut
name: paul
name: tim
name: john paul
name: rita
```

在这里，针对字符串的正则标记迭代器（前缀 s）由字符序列 data、正则表达式 reg 和两个索引的列表（0 和 2）初始化：

```cpp
sregex_token_iterator pos(data.cbegin(), data.cend(), // sequence
                             reg,                          // token separator
                             {0, 2});                      // //0: full match, 2: second substring
```

我们感兴趣的索引列表定义了我们关心所有匹配项以及每个匹配项的第二个子字符串。

这种正则标记迭代器的常见应用演示了下一次迭代。在这里，我们有一个名称列表：

```cpp
string names = "nico, jim, helmut, paul, tim, john paul, rita";
```

现在一个正则表达式定义了分隔这些名称的内容。在这里，它是逗号、分号或句点，周围可带有可选空白字符（空格、制表符和换行符）：

```cpp
regex sep("[ \t\n]*[,.;][ \t\n]*"); // separated by , or . and spaces
```

或者，我们可以使用以下正则表达式（参见第 14.8 节，第 738 页）：

```cpp
regex sep("[[:space:]]*[,.;][[:space:]]*"); // separated by , or . and spaces
```

因为我们只关心这些标记分隔符之间的值，程序处理列表中的每个名称（已删除空格）。

请注意，regex_token_iterator 的接口允许你以多种方式指定感兴趣的标记：

- 你可以传递一个单个整数值。
- 你可以传递一个整数值的初始化列表（参见第 3.1.3 节，第 15 页）。
- 你可以传递一个整数值的 vector。
- 你可以传递一个整数值的数组。

## 14.5 替换正则表达式

最后，让我们看看允许你替换与正则表达式匹配的字符序列的接口。考虑以下示例：

```cpp
// regex/regexreplace1.cpp

#include <string>
#include <regex>
#include <iostream>
#include <iterator>

using namespace std;

int main()
{
    string data = "<person>\n"
        "<first>Nico</first>\n"
        "<last>Josuttis</last>\n"
        "</person>\n";

    regex reg("<(.*)>(.*)</(\1)>");

    // print data with replacement for matched patterns
    cout << regex_replace (data,
                           reg,
                           "<$1 value="$2"/>")
         << endl;

    // same using sed syntax
    cout << regex_replace (data,
                           reg,
                           "<\\1 value=\"\\2\"/>",
                           regex_constants::format_sed) // format flag
         << endl;

    // use iterator interface, and
    // - format_no_copy:   don't copy characters that don't match
    // - format_first_only: replace only the first match found
    string res2;
    regex_replace (back_inserter(res2),    // destination
                   data.begin(), data.end(), // source range
                   reg,                    // regular expression
                   "<$1 value="$2"/>",   // replacement
                   regex_constants::format_no_copy // format flags
                   | regex_constants::format_first_only);
}
cout << res2 << endl;
```

在这里，我们再次使用正则表达式来匹配带 XML/HTML 标签的值。但这次，我们将输入转换为以下输出：

```
<person>
  <first value="Nico"/>
  <last value="Josuttis"/>
</person>
<person>
  <first value="Nico"/>
  <last value="Josuttis"/>
</person>
<first value="Nico"/>
```

为此，我们指定一个替换字符串，其中可以使用字符 $ 引用匹配的子表达式（参见表 14.1）。在这里，我们使用 $1 和 $2 来在替换中引用找到的标签和值：

```
"$1 value=\"$2\"/>" // replacement using default syntax
```

同样，我们可以通过使用原始字符串来避免转义引号：

```
R"($1 value=\"$2\"/>" // replacement using default syntax
```

通过传递正则常量 regex_constants::format_sed，你可以改用 UNIX 命令 sed 的替换语法（参见表 14.1 的第二列）：

```
"<\\1 value=\"\\2\"/>" // replacement using sed syntax
```

同样，通过使用原始字符串，我们可以避免转义反斜杠：

```
R"(<\\1 value=\"\\2\"/>" // replacement using sed syntax specified as raw string
```

| 默认模式 | sed 模式 | 含义 |
|---|---|---|
| $& | & | 匹配的模式 |
| $n | \\n | 第 n 个匹配的捕获组 |
| $` | | 匹配模式的前缀 |
| $' | | 匹配模式的后缀 |
| $$ | | 字符 $ |

# 表 14.1. 正则表达式替换符号

## 14.6 正则表达式标志

我们已经介绍了一些可用于影响正则表达式接口行为的正则常量：

```cpp
regex reg3("(<)\\s*(.*)\\s*>\\s*<\\1>",regex_constants::grep); // use grep grammar

regex_replace (data, reg,
               string("<\\1 value=\"\\2\"/>"),
               regex_constants::format_sed) // use sed replacement syntax
```

但还有更多。表 14.2 列出了正则表达式库提供的所有正则常量及其可用位置。原则上，它们始终可以作为可选的最后参数传递给正则表达式构造函数或正则表达式函数。

下面是一个演示某些标志用法的小程序：

```cpp
// regex/regex2.cpp

#include <string>
#include <regex>
#include <iostream>
using namespace std;

int main()
{
    // case-insensitive find LaTeX index entries
    string pat1 = R"(\\index{([^}]*)})"; // first capture group
    string pat2 = R"(\\index{([^}]*)\\(.*)})"; // 2nd and 3rd capture group
    regex pat (pat1+"|"+pat2,
               regex_constants::egrep|regex_constants::icase);

    // initialize string with characters from standard input:
    string data((istreambuf_iterator<char>(cin)),
                istreambuf_iterator<char>());

    // search and printing matching index entries:
    smatch m;
    auto pos = data.cbegin();
    auto end = data.cend();
    for ( ; regex_search (pos,end,m,pat); pos=m.suffix().first) {
        cout << "match: " << m.str() << endl;
        cout << " val: " << m.str(1)<<m.str(2) << endl;
        cout << " see: " << m.str(3) << endl;
    }
}

