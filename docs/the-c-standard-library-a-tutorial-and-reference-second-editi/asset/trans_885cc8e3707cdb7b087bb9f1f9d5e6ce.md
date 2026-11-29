

| Character Class | Shortcut | Esc. | Effect |
|---|---|---|---|
| `[[:alnum:]]` | | | 一个字母或数字（等同于 `[[:alpha:][:digit:]]`） |
| `[[:alpha:]]` | | | 一个字母 |
| `[[:blank:]]` | | | 一个空格或制表符 |
| `[[:cntrl:]]` | | | 一个控制字符 |
| `[[:digit:]]` | | `\d` | 一个数字 |
| | | `\D` | 非数字（等同于 `[^[:digit:]]`） |
| `[[:graph:]]` | | | 一个可打印的非空格字符（等同于 `[[:alnum:][:punct:]]`） |
| `[[:lower:]]` | | | 一个小写字母 |
| `[[:print:]]` | | | 一个可打印字符（包括空白字符） |
| `[[:punct:]]` | | | 一个标点字符（即，它是可打印的，但不是空格、数字或字母） |
| `[[:space:]]` | | `\s` | 一个空格字符 |
| | | `\S` | 非空格字符（等同于 `[^[:space:]]`） |
| `[[:upper:]]` | | | 一个大写字母 |
| `[[:xdigit:]]` | | | 一个十六进制数字 |
| | | `\w` | 一个字母、数字或下划线（等同于 `[[:alpha:][:digit:]_]`） |
| | | `\W` | 非字母、数字或下划线（等同于 `[^[:alpha:][:digit:]_]`） |

表 14.4. 字符类及对应的转义序列（ECMAScript）

### 14.9 其他语法

除了默认的 ECMAScript 语法外，C++ 标准库还支持另外五种语法，你可以通过使用相应的 regex 常量来指定（参见第 14.6 节，第 732 页）。因此，你可以从以下中选择：

- ECMAScript：默认的 ECMAScript 语法
- basic：POSIX 的基本正则表达式（BRE）语法
- extended：POSIX 的扩展正则表达式（ERE）语法
- awk：UNIX 工具 awk 的语法
- grep：UNIX 工具 grep 的语法
- egrep：UNIX 工具 egrep 的语法

表 14.5 列出了这些语法之间的主要差异。如你所见，ECMAScript 语法远为强大。它不支持的唯一特性是使用换行符来用“或”分隔多个模式（如 grep 和 egrep 所提供），以及 awk 指定八进制转义序列的能力。

| Feature | ECMAScript | basic | extended | awk | grep | egrep |
|---|---|---|---|---|---|---|
| 用于分组的字符 | ( ) | \( \) | ( ) | ( ) | \( \) | ( ) |
| 用于重复的字符 | { } | \{ \} | { } | { } | \{ \} | { } |
| ? 表示“零个或一个” | 是 | - | 是 | 是 | - | 是 |
| + 表示“至少一个” | 是 | - | 是 | 是 | - | 是 |
| [ 表示 "[" | 是 | - | - | - | - | 是 |
| \n 分隔备选模式 | - | - | 是 | - | 是 | 是 |
| \n 引用第 n 个分组 | 是 | 是 | - | - | 是 | - |
| 单词边界（\b 和 \B） | 是 | - | - | - | - | - |
| 十六进制和 Unicode 转义序列 | 是 | - | - | - | - | - |
| 字符类转义序列 | 是 | - | - | - | - | - |
| \n, \t, \f, \r, \v | 是 | - | - | 是 | - | - |
| \a（警报）和 \b（退格） | - | - | - | 是 | - | - |
| \ooo 用于八进制值 | - | - | - | 是 | - | - |

表 14.5. 正则语法差异

### 14.10 基本正则签名详解

表 14.6 列出了基本正则操作 regex_match()（参见第 14.1 节，第 717 页）、regex_search()（参见第 14.1 节，第 717 页）和 regex_replace()（参见第 14.5 节，第 730 页）的签名。如你所见，始终有重载可用于操作字符串，这些字符串既可以是 basic_string<> 类的对象，也可以是普通的 C 字符串（如字符串字面量），以及指定要处理的字符序列的开始和结束的迭代器。此外，你始终可以将格式标志作为可选的最后一个参数传递。

如果找到匹配，regex_match() 和 regex_search() 都返回 true。它们还允许你可选地传递一个参数 matchRet，用于返回找到的（子）匹配的详细信息。这些类型为 std::match_results<>（在第 14.2 节，第 721 页中介绍）的参数必须针对与字符类型对应的迭代器类型实例化：

- 对于 C++ 字符串，它是相应的 const 迭代器。对于 string 和 wstring 类型，定义了相应的类型 match 和 wsmatch：
  - typedef match_results<string::const_iterator> smatch;
  - typedef match_results<wstring::const_iterator> wsmatch;

- 对于包括字符串字面量在内的 C 字符串，它是相应的指针类型。对于 char 和 wchar_t 字符的 C 字符串，定义了相应的类型 cmatch 和 wcmatch：
  - typedef match_results<const char*> cmatch;
  - typedef match_results<const wchar_t*> wcmatch;

对于 regex_replace()，你必须将替换规范 repl 作为字符串传递（同样，它既重载用于 basic_string<> 类的对象，也重载用于普通的 C 字符串，如字符串字面量）。字符串版本返回带有相应替换的新字符串。迭代器版本返回第一个参数 outPos，它必须是一个输出迭代器，指定写入替换内容的位置。

| Signature | Effect |
|---|---|
| `bool regex_match(str, regex)`<br>`bool regex_match(str, regex, flags)`<br>`bool regex_match(beg, end, regex)`<br>`bool regex_match(beg, end, regex, flags)` | 检查正则的完全匹配 |
| `bool regex_match(str, matchRet, regex)`<br>`bool regex_match(str, matchRet, regex, flags)`<br>`bool regex_match(beg, end, matchRet, regex)`<br>`bool regex_match(beg, end, matchRet, regex, flags)` | 检查并返回正则的完全匹配 |
| `bool regex_search(str, regex)`<br>`bool regex_search(str, regex, flags)`<br>`bool regex_search(beg, end, regex)`<br>`bool regex_search(beg, end, regex, flags)` | 搜索正则匹配 |
| `bool regex_search(str, matchRet, regex)`<br>`bool regex_search(str, matchRet, regex, flags)`<br>`bool regex_search(beg, end, matchRet, regex)`<br>`bool regex_search(beg, end, matchRet, regex, flags)` | 搜索并返回正则匹配 |
| `strRes regex_replace(str, regex, repl)`<br>`strRes regex_replace(str, regex, repl, flags)`<br>`outPos regex_replace(outPos, beg, end, regex, repl)`<br>`outPos regex_replace(outPos, beg, end, regex, repl, flags)` | 根据正则替换匹配项 |

表 14.6. 正则操作签名

最后，请注意，为了避免歧义，不提供从字符串或字符串字面量到 regex 类型的隐式类型转换。因此，你始终必须显式地将任何持有正则表达式的字符串转换为 std::regex 类型（或 std::basic_regex<>）。

## 第 15 章 使用流类进行输入/输出

输入/输出类构成了 C++ 标准库的重要部分；没有输入/输出的程序用处不大。C++ 标准库中的输入/输出类不仅限于文件或屏幕和键盘，而是构成了一个可扩展的框架，用于格式化任意数据和访问任意“外部表示”。

输入/输出类（称为 IOStream 库）是 C++ 标准库中在 C++98 标准化之前广泛使用的唯一部分。早期的 C++ 系统发行版附带了一组在 AT&T 开发的类，这些类确立了输入/输出的事实标准。尽管这些类经历了多次更改，以便与 C++ 标准库保持一致并满足新需求，但 IOStream 库的基本原则保持不变。

本章首先对最重要的组件和技术进行了总体概述，然后详细演示了如何在实践中使用 IOStream 库。其用途从简单的格式化到集成新的外部表示，这是一个经常被不当处理的主题。

本章不试图详细讨论 IOStream 库的所有方面；做到这一点本身就需要一整本书。如需在此处找不到的详细信息，请参阅专门介绍 I/O 流库的书籍之一或 C++ 标准库的参考手册。

特别感谢 Dietmar Kühl，他是 C++ 标准库中输入/输出和国际化方面的专家，提供了宝贵的反馈并编写了本章的初始部分。

### C++11 的最近更改

C++98 规定了 IOStream 库的几乎所有功能。以下是 C++11 添加的最重要功能列表：

- 引入了几个新的操纵符：`hexfloat` 和 `defaultfloat`（参见第 15.7.6 节，第 788 页），以及 `get_time()` 和 `put_time()`（参见第 16.4.2 节，第 890 页）和 `get_money()` 和 `put_money()`（参见第 16.4.2 节，第 882 页）。

- 为了提供更多关于异常的信息，异常类现在派生自 `std::system_error`，而不是直接派生自 `std::exception`（参见第 15.4.4 节，第 762 页）。

