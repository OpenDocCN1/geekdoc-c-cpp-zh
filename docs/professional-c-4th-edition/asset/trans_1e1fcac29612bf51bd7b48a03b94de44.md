

regex_replace() 算法有六个版本。它们之间的区别在于参数的类型。其中四个版本的格式如下：

```
string regex_replace(InputSequence, RegEx, FormatString[, Flags]);
```

这四个版本在执行替换后返回结果字符串。InputSequence 和 FormatString 都可以是 std::string 或 C 风格字符串。RegEx 参数是需要匹配的正则表达式。可选的 Flags 参数指定替换算法的选项。

regex_replace() 算法的另外两个版本格式如下：

```
OutputIterator regex_replace(OutputIterator,
                             BidirectionalIterator first,
                             BidirectionalIterator last,
                             RegEx, FormatString[, Flags]);
```

这两个版本将结果字符串写入给定的输出迭代器，并返回该输出迭代器。输入序列以起始迭代器和结束迭代器的形式给出。其他参数与 regex_replace() 的其他四个版本相同。

## regex_replace() 示例

作为第一个示例，请参考以下 HTML 源字符串，

```
<body><h1>Header</h1><p>Some text</p></body>
```

以及正则表达式，

```
<h1>(.*)</h1><p>(.*)</p>
```

下表显示了不同的转义序列及其替换内容。

| 转义序列 | 替换为 |
|---|---|
| $1 | Header |
| $2 | Some text |
| $& | <h1>Header</h1><p>Some text</p> |
| $` | <body> |
| $' | </body> |

以下代码演示了 regex_replace() 的用法：

```
const string str("<body><h1>Header</h1><p>Some text</p></body>");
regex rx("<h1>(.*)</h1><p>(.*)</p>");

const string format("$H=$1 and P=$2"); // See above table
string result = regex_replace(str, rx, format);

cout << "Original string: '" << str << "'" << endl;
cout << "New string     : '" << result << "'" << endl;
```

该程序的输出如下：

```
Original string : '<body><h1>Header</h1><p>Some text</p></body>'
New string      : '<body>H1-Header and P-Some text</body>'
```

regex_replace() 算法接受许多可用于控制其工作方式的标志。下表列出了最重要的标志。

| 标志 | 描述 |
|---|---|
| format_default | 默认情况下替换模式的所有出现，并将不匹配模式的所有内容也复制到输出。 |
| format_no_copy | 替换模式的所有出现，但不将不匹配模式的任何内容复制到输出。 |
| format_first_only | 仅替换模式的第一个出现。 |

以下示例修改了前面的代码，以使用 format_no_copy 标志：

```
const string str("*<body><h1>Header</h1><p>Some text</p></body>*");
regex r("<h1>(.*)</h1><p>(.*)</p>");
const string format("<H1>$1 and P-$2");
string result = regex_replace(str, r, format,
regex_constants::format_no_copy);
cout << "Original string: " << str << "\n" << endl;
cout << "New string     : " << result << "\n" << endl;
```

输出如下。请将其与前一版本的输出进行比较。

```
Original string : '<body><h1>Header</h1><p>Some text</p></body>'
New string      : 'H1-Header and P-Some text'
```

另一个示例是获取输入字符串，并将每个单词边界替换为换行符，以便输出中每行只包含一个单词。以下示例演示了如何在不使用任何循环来处理给定输入字符串的情况下实现这一点。代码首先创建一个匹配单个单词的正则表达式。找到匹配项时，将其替换为 $1\n，其中 $1 将替换为匹配的单词。还要注意使用 format_no_copy 标志，以防止将源字符串中的空格和其他非单词字符复制到输出。

```
regex reg("(\\w+)");
const string format("$1\n");
while (true) {
    cout << "Enter a string to split over multiple lines (q=quit): ";
    string str;
    if (!(getline(cin, str)) || str == "q")
        break;
    cout << regex_replace(str, reg, format,
    regex_constants::format_no_copy) << endl;
}
```

该程序的输出可以如下所示：

```
Enter a string to split over multiple lines (q-quit): This is a test.
This
is
a
test
```

## 摘要

本章让你了解以本地化为目标进行编程的重要性。任何经历过本地化工作的人都会告诉你，如果提前做好计划，添加对新语言或新区域设置的支持会容易得多；例如，通过使用 Unicode 字符并注意区域设置。

本章的第二部分介绍了正则表达式库。一旦你了解正则表达式的语法，处理字符串就会容易得多。正则表达式允许你验证字符串、在输入序列中搜索子字符串、执行查找和替换操作等等。强烈建议你熟悉正则表达式，并开始使用它们，而不是编写自己的字符串处理例程。它们会让你的工作更轻松。

## 20

## 其他库实用程序

### 本章内容？

- 如何使用编译时有理数
- 如何使用时间
- 如何生成随机数
- 如何使用可选值
- 如何使用 variant 和 any 数据类型
- 元组是什么以及如何使用它们
- 如何使用文件系统支持库

### 本章的 WROX.COM 下载？

请注意，本章的所有代码示例均可在本书网站 www.wrox.com/go/proc++4e 的“下载代码”选项卡中，作为本章代码下载的一部分获得。

本章讨论了 C++ 标准库中可用的一些其他库功能，这些功能不自然地适合其他章节。

### 比率

Ratio 库允许你精确表示任何可在编译时使用的有理数。比率在下一节讨论的 std::chrono::duration 类中使用。所有内容均定义在 <ratio> 头文件中，并位于 std 命名空间中。

有理数的分子和分母表示为 `std::intmax_t` 类型的编译时常量，这是编译器支持的最大宽度的有符号整数类型。由于这些有理数的编译时特性，使用它们可能看起来有点复杂，与你习惯的不同。你不能像定义普通对象那样定义 `ratio` 对象，也不能在其上调用方法。相反，你需要使用类型别名。例如，以下行定义了表示分数 1/60 的有理编译时常量：

```
using r1 = ratio<1, 60>;
```

`r1` 有理数的分子和分母是编译时常量，可以按以下方式访问：

```
intmax_t num = r1::num;
intmax_t den = r1::den;
```

请记住，`ratio` 是一个 *编译时常量*，这意味着分子和分母需要在编译时已知。以下代码会生成编译错误：

```
intmax_t n = 1;
intmax_t d = 60;
using r1 = ratio<n, d>; // Error
```

将 `n` 和 `d` 设为常量可消除该错误：

```
const intmax_t n = 1;
const intmax_t d = 60;
using r1 = ratio<n, d>; // Ok
```

有理数始终被归一化。对于有理数 `ratio<n, d>`，会计算最大公约数 `gcd`，然后分子 `num` 和分母 `den` 定义如下：

- num = sign(n)*sign(d)*abs(n)/gcd
- den = abs(d)/gcd

该库支持对有理数进行加、减、乘和除运算。由于所有这些操作也在编译时进行，你不能使用标准算术运算符。相反，你需要将特定模板与类型别名结合使用。可用的算术比率模板有：`ratio_add`、`ratio_subtract`、`ratio_multiply` 和 `ratio_divide`。这些模板将结果计算为新的 `ratio` 类型。可以通过名为 `type` 的嵌入式类型别名访问该类型。例如，以下代码首先定义两个比率，一个表示 1/60，另一个表示 1/30。`ratio_add` 模板将这两个有理数相加，生成结果有理数，归一化后为 1/20。

```
using r1 = ratio<1, 60>;
using r2 = ratio<1, 30>;
using result = ratio_add<r1, r2>::type;
```

标准还定义了一些比率比较模板：`ratio_equal`、`ratio_not_equal`、`ratio_less`、`ratio_less_equal`、`ratio_greater` 和 `ratio_greater_equal`。与算术比率模板一样，所有比率比较模板都在编译时求值。

