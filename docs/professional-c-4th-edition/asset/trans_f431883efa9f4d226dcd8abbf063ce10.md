
字符类用于字符集中；例如，英语中的 [[:alpha:]]* 与 [a-zA-Z]* 含义相同。

由于匹配数字等某些概念非常常见，因此有针对它们的简写模式。例如，[:digit:] 和 [:d:] 与 [0-9] 含义相同。某些类使用转义记法 \ 具有更短的模式。例如，\d 表示 [:digit:]。因此，要识别一个或多个数字的序列，可以编写以下任一模式：

- [0-9]+
- [[:digit:]]+
- [[:d:]]+
- \d+

下表列出了字符类可用的转义记法。

| 转义记法 | 等同于 |
|---|---|
| \d | [[:d:]] |
| \D | [^[:d:]] |
| \s | [[:s:]] |
| \S | [^[:s:]] |
| \w | [[:w:]] |
| \W | [^[:w:]] |

以下是一些示例：

- Test [5-8] 匹配 Test5、Test6、Test7 和 Test8。
- [[[:lower:]]] 匹配 a、b 等，但不匹配 A、B 等。
- [^[[:lower:]]] 匹配除小写字母（如 a、b 等）之外的任何字符。
- [[:lower:]5-7] 匹配任何小写字母（如 a、b 等）以及数字 5、6 和 7。

## 单词边界

单词边界可以指以下含义：

- 如果源字符串的第一个字符是单词字符（即字母、数字或下划线），则为源字符串的开头。对于标准 C 语言环境，这等同于 [A-Za-z0-9_]。默认启用对源字符串开头的匹配，但可以禁用它（regex_constants::match_not_bow）。
- 如果源字符串的最后一个字符是单词字符，则为源字符串的结尾。默认启用对源字符串结尾的匹配，但可以禁用它（regex_constants::match_not_eow）。
- 单词的第一个字符，即单词字符，而其前一个字符不是单词字符。
- 单词的结尾，即非单词字符，而其前一个字符是单词字符。

可以使用 \b 匹配单词边界，使用 \B 匹配除单词边界以外的任何内容。

## 后向引用

后向引用允许你在正则表达式内部引用捕获组：\n 指第 n 个捕获组（n > 0）。例如，正则表达式 (\d+).*-.*\1 匹配具有以下格式的字符串：

- 在捕获组中捕获的一个或多个数字 (\d+)
- 后跟一个连字符 -
- 后跟零个或多个字符 . *
- 后跟另一个连字符 -
- 后跟第一个捕获组捕获的完全相同的数字 \1

该正则表达式匹配 123-abc-123、1234-a-1234 等，但不匹配 123-abc-1234、123-abc-321 等。

## 前瞻

正则表达式支持正向前瞻（使用 ?=pattern）和负向前瞻（使用 ?!pattern）。前瞻后面的字符必须匹配（正向）或不匹配（负向）前瞻模式，但这些字符尚未被消耗。

例如：模式 (?!b) 包含一个负向前瞻，用于匹配后面不跟 b 的字母 a。模式 a (?=b) 包含一个正向前瞻，用于匹配后面跟 b 的字母，但 b 未被消耗，因此不会成为匹配的一部分。

以下是一个更复杂的示例。该正则表达式匹配由至少一个小写字母、至少一个大写字母、至少一个标点字符组成，且长度至少为八个字符的输入序列。例如，这样的正则表达式可用于强制密码满足某些标准。

```
(?=.*[[:lower:]]) (?=.*[[:upper:]]) (?=.*[[:punct:]]).{8,}
```

## 正则表达式与原始字符串字面量

如前几节所示，正则表达式经常使用在普通 C++ 字符串字面量中应转义的特殊字符。例如，如果在正则表达式中写入 \d，它匹配任意数字。但是，因为 \ 是 C++ 中的特殊字符，你需要在正则表达式字符串字面量中将其转义为 \\d，否则，C++ 编译器会尝试解释 \d。如果你希望正则表达式匹配单个反斜杠字符 \，情况会更加复杂。因为 \ 本身也是正则表达式语法中的特殊字符，你需要将其转义为 \\。

\\ 字符在 C++ 字符串字面量中也是特殊字符，因此你需要在 C++ 字符串字面量中将其转义，结果变为 \\\\。

可以使用原始字符串字面量，使复杂的正则表达式在 C++ 源代码中更易于阅读。（原始字符串字面量在第 2 章中讨论。）例如，请看以下正则表达式：

```
`" ( \\n|\\z|\\z\\\\\\ ) "`
```

该正则表达式匹配空格、换行符、回车符和反斜杠。如你所见，需要大量转义字符。使用原始字符串字面量，可以将其替换为以下更易读的正则表达式：

```
`R"( ( \\n|\\z|\\z\\\\\\ ) )"`
```

原始字符串字面量以 `R"(` 开头，以 `)"` 结尾。中间的所有内容都是正则表达式。当然，你仍然需要在末尾使用双反斜杠，因为反斜杠需要在正则表达式本身中转义。

至此，对 ECMAScript 语法的简要描述完毕。以下各节将解释如何在 C++ 代码中实际使用正则表达式。

## regex 库

正则表达式库的所有内容都在 `<regex>` 头文件和 `std` 命名空间中。正则表达式库定义的基本模板类型如下：

- **basic_regex**：表示特定正则表达式的对象。
- **match_results**：匹配正则表达式的子字符串，包括所有捕获组。它是 `sub_matches` 的集合。
- **sub_match**：包含指向输入序列的一对迭代器的对象。这些迭代器表示匹配的捕获组。该对由一个指向匹配捕获组第一个字符的迭代器和一个指向匹配捕获组最后一个字符之后位置的迭代器组成。它具有一个 `str()` 方法，可将匹配的捕获组作为字符串返回。

该库提供三个关键算法：`regex_match()`、`regex_search()` 和 `regex_replace()`。所有这些算法都有不同版本，允许你将源字符串指定为字符串、字符数组或 begin/end 迭代器对。迭代器可以是以下任意一种：

- `const char*`
- `const wchar_t*`
- `string::const_iterator`
- `wstring::const_iterator`

实际上，任何表现为双向迭代器的迭代器都可以使用。有关迭代器的详细信息，请参见第 17 章和第 18 章。

该库还定义了以下两种正则表达式迭代器类型，如果你想在源字符串中查找模式的所有出现，它们非常重要。

- regex_iterator：遍历源字符串中模式的所有出现。
- regex_token_iterator：遍历源字符串中模式所有出现的所有捕获组。

为了使库更易于使用，标准为上述模板定义了一些类型别名：

```
using regex = basic_regex<char>;
using wregex = basic_regex<wchar_t>;

using ssub_match = sub_match<const char*>;
using wcsub_match = sub_match<const wchar_t*>;
using ssub_match = sub_match<string::const_iterator>;
using wssub_match = sub_match<wstring::const_iterator>;

using cmatch = match_results<const char*>;
using wcmatch = match_results<const wchar_t*>;
using smatch = match_results<string::const_iterator>;
using wsmatch = match_results<wstring::const_iterator>;

using cregex_iterator = regex_iterator<const char*>;
using wcregex_iterator = regex_iterator<const wchar_t*>;
using sregex_iterator = regex_iterator<string::const_iterator>;
using wsregex_iterator = regex_iterator<wstring::const_iterator>;

using cregex_token_iterator = regex_token_iterator<const char*>;
using wcregex_token_iterator = regex_token_iterator<const wchar_t*>;
using sregex_token_iterator = regex_token_iterator<string::const_iterator>;
using wsregex_token_iterator = regex_token_iterator<wstring::const_iterator>;
```

以下各节将解释 regex_match()、regex_search() 和 regex_replace() 算法，以及 regex_iterator 和 regex_token_iterator 类。

## regex_match()

regex_match() 算法可用于将给定源字符串与正则表达式模式进行比较。如果模式匹配整个源字符串，则返回 true，否则返回 false。它非常易于使用。regex_match() 算法有六个接受不同参数的版本。它们都具有以下形式：

```
template<...>
bool regex_match(InputSequence{, MatchResults}, RegEx, Flags);
```

InputSequence 可以表示如下：

- 指向源字符串的起始迭代器和结束迭代器
- 一个 std::string
- 一个 C 风格字符串
