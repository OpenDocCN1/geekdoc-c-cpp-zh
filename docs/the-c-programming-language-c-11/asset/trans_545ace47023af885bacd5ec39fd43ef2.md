

## 36.4 建议

- [1] 使用字符分类，而不是手工编写的字符范围检查；§36.2.1。
- [2] 如果你实现类字符串抽象，请使用 character_traits 来实现字符操作；§36.2.2。
- [3] basic_string 可用于创建任何类型的字符串；§36.3。
- [4] 将字符串用作变量和成员，而不是基类；§36.3。
- [5] 优先使用字符串操作，而不是 C 风格字符串函数；§36.3.1。
- [6] 按值返回字符串（依赖移动语义）；§36.3.2。
- [7] 使用 string::npos 表示“字符串的其余部分”；§36.3.2。
- [8] 不要将 nullptr 传递给期望 C 风格字符串的字符串函数；§36.3.2。
- [9] 字符串可根据需要增长和收缩；§36.3.3。
- [10] 当需要范围检查时，请使用 at() 而不是迭代器或 []；§36.3.3, §36.3.6。
- [11] 当需要优化速度时，请使用迭代器和 [] 而不是 at()；§36.3.3, §36.3.6。
- [12] 如果你使用字符串，请在某处捕获 length_error 和 out_of_range；§36.3。
- [13] 仅在不得不使用时，才使用 c_str() 生成字符串的 C 风格字符串表示；§36.3。
- [14] 字符串输入是类型敏感的且不会溢出；§36.3.4。
- [15] 优先使用 stringstream 或通用值提取函数（如 to<X>），而不是直接使用 str + 数值转换函数；§36.3.5。
- [16] 使用 find() 操作在字符串中定位值（而不是编写显式循环）；§36.3.7。
- [17] 直接或间接地，使用 substr() 读取子字符串，使用 replace() 写入子字符串；§36.3.8。

## 正则表达式

> > 如果代码和注释不一致，
> > 那么两者很可能都有误。
> > —— Norm Schryer

- 正则表达式
- 正则表达式表示法
- regex
- 匹配结果；格式化
- 正则表达式函数
- regex_match(); regex_search(); regex_replace()
- 正则表达式迭代器
- regex_iterator; regex_token_iterator
- regex_traits
- 建议

### 37.1 正则表达式

在 <regex> 中，标准库提供正则表达式：

- regex_match(): 将正则表达式与字符串（已知大小）进行匹配。
- regex_search(): 在（任意长度的）数据流中搜索与正则表达式匹配的字符串。
- regex_replace(): 在（任意长度的）数据流中搜索与正则表达式匹配的字符串并替换它们。
- regex_iterator: 遍历匹配项和子匹配项。
- regex_token_iterator: 遍历非匹配项。

regex_search() 的结果是一组匹配项，通常表示为 smatch：

```cpp
void use()
{
    ifstream in("file.txt"); // input file
    if (!in) cerr << "no file\n";

    regex pat(R"(\w\w\s=\d{5}(-\d{4})?)"); // U.S. postal code pattern

    int lineno = 0;
    for (string line; getline(in,line);) {
        ++lineno;
        smatch matches; // matched strings go here
        if (regex_search(line, matches, pat)) {
            cout << lineno << ": " << matches[0] << "\n"; // the complete match
            if (1 < matches.size() && matches[1].matched)
                cout << "\t: " << matches[1] << "\n"; // submatch
        }
    }
}
```

此函数读取文件以查找美国邮政编码，例如 TX77845 和 DC 20500-0001。smatch 类型是正则表达式结果的容器。在此，matches[0] 是整个模式，matches[1] 是可选的四位子模式。我使用了原始字符串（§7.3.2.1），它特别适合正则表达式，因为正则表达式通常包含大量反斜杠。如果我使用常规字符串，模式定义将如下：

```cpp
regex pat("(\\w\\w\\s=\\d{5}(-\\d{4})?)"); // U.S. postal code pattern
```

正则表达式语法和语义的设计目的是使正则表达式可以编译为状态机以实现高效执行 [Cox,2007]。regex 类型在运行时执行此编译。

### 37.1.1 正则表达式表示法

regex 库可以识别多种正则表达式表示法变体（§37.2）。在此，我首先介绍所使用的默认表示法，即用于 ECMAScript（更常被称为 JavaScript）的 ECMA 标准的一个变体。

正则表达式语法基于具有特殊含义的字符：

| 字符 | 含义 | 字符 | 含义 |
|---|---|---|---|
| . | 任意单个字符（通配符） | \\ | 下一个字符具有特殊含义 |
| [ | 开始字符类 | * | 零个或多个 |
| ] | 结束字符类 | + | 一个或多个 |
| { | 开始计数 | ? | 可选（零个或一个） |
| } | 结束计数 | \| | 替换（或） |
| ( | 开始分组 | ^ | 行首；否定 |
| ) | 结束分组 | $ | 行尾 |

例如，我们可以这样指定一行：以零个或多个 A 开头，后跟一个或多个 B，再跟一个可选的 C：

```
'A*B+C?'
```

### 匹配的示例：

```
AAAAAAAAAAAAABBBBBBBBBC
BC
B
```

### 不匹配的示例：

```
AAAAA    // no B
AAAAABC  // initial space
AABBCC   // too many Cs
```

如果模式的一部分用括号括起来，则它被视为子模式（可以从 smatch 中单独提取）。

通过添加后缀，模式可以是可选的或可重复的（默认是恰好一次）：

| | 重复 |
|---|---|
| { n } | 恰好 n 次 |
| { n, } | n 次或更多 |
| { n,m } | 至少 n 次且至多 m 次 |
| * | 零个或多个，即 {0,} |
| + | 一个或多个，即 {1,} |
| ? | 可选（零个或一个），即 {0,1} |

### 例如：

```
A(3)B(2,4)C*
```

### 匹配的示例：

```
AAABBC
AAABBB
```

### 不匹配的示例：

```
AABBC    // too few As
AAABC    // too few Bs
AAAABBBBCCCC // too many Bs
```

在任何重复表示法后加上后缀 ? 会使模式匹配器变得“惰性”或“非贪婪”。也就是说，在查找模式时，它会查找最短匹配而不是最长匹配。默认情况下，模式匹配器始终查找最长匹配（类似于 C++ 的 Max Munch 规则；§10.3）。考虑：

```
ababab
```

模式 (ab)+ 匹配整个 ababab。但是，(ab)+? 仅匹配第一个 ab。

最常见的字符分类有名称：

| 字符类 |
|---|
| alnum | 任何字母数字字符 |
| alpha | 任何字母字符 |
| blank | 任何不是行分隔符的空白字符 |
| cntrl | 任何控制字符 |
| d | 任何十进制数字 |
| digit | 任何十进制数字 |
| graph | 任何图形字符 |
| lower | 任何小写字符 |
| print | 任何可打印字符 |
| punct | 任何标点字符 |
| s | 任何空白字符 |
| space | 任何空白字符 |
| upper | 任何大写字符 |
| w | 任何单词字符（字母数字字符加下划线） |
| xdigit | 任何十六进制数字字符 |

多个字符类支持简写表示法：

| 字符类缩写 |
|---|
| \d | 十进制数字 | [:digit:] |
| \s | 空格（空格、制表符等） | [:space:] |
| \w | 字母（a-z）或数字（0-9）或下划线（_） | [:alnum:] |
| \D | 非 \d | [:digit:] |
| \S | 非 \s | [:space:] |
| \W | 非 \w | [:alnum:] |

此外，支持正则表达式的语言通常提供：

| 非标准（但常见）字符类缩写 |
|---|
| \l | 小写字符 | [:lower:] |
| \u | 大写字符 | [:upper:] |
| \L | 非 \l | [:lower:] |
| \U | 非 \u | [:upper:] |

为保证可移植性，请使用字符类名称，而不是这些缩写。

例如，考虑编写描述 C++ 标识符的模式：下划线或字母，后跟可能为空的字母、数字或下划线序列。为了说明其中的微妙之处，我列出几个错误尝试：

```
[:alpha:][:alnum:]*    // wrong: characters from the set "alpha" followed by ...
[[:alpha:]][:alnum:]+   // wrong: doesn't accept underscore (_ is not alpha)
[[:alpha:]][_[:alnum:]]* // wrong: underscore is not part of alnum either
```

