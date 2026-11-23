

- ^\d{4}: 这将匹配字符串开头处的任意四位数字组合，例如 1234、2010 等等。

- (?:0?[1-9]|[1-2]): 正则表达式的这一子部分被包裹在括号内，以确保优先级正确。我们不需要任何捕获组，因此使用了 (?...)。内部表达式由 | 字符分隔的两部分组成的选择结构构成。

- 0?[1-9]: 这将匹配前面可选 0 的 1 到 9 之间的任意数字。例如，它将匹配 1、2、9、03、04 等等。它不会匹配 0、10、11 等等。

- [01-2]: 这将匹配 10、11 或 12，除此之外不匹配任何内容。

- (?:0?[1-9]|[1-2][0-9]|3[0-1]): 这一子部分同样被包裹在非捕获组内，由三部分组成的选择结构构成，后跟字符串结束符：

- 0?[1-9]: 这与上面解释的月份匹配器的第一部分相同。

- [1-2][0-9]: 这将匹配 10 到 29 之间的任意数字，除此之外不匹配任何内容。

- 3[0-1]: 这将匹配 30 或 31，除此之外不匹配任何内容。

示例随后进入一个无限循环，提示用户输入日期。输入的每个日期随后都会传递给 regex_match() 算法。当 regex_match() 返回 true 时，表示用户输入的日期与日期正则表达式模式匹配。

通过要求 regex_match() 算法在结果对象中返回捕获的子表达式，可以对本示例进行扩展。以下代码将年、月、日数字提取到三个独立的整数变量中。

要理解这段代码，你需要了解捕获组的作用。通过在调用 regex_match() 时指定类似 smatch 的 match_results 对象，当正则表达式与字符串匹配时，match_results 对象的元素会被填充。为了能够提取这些子字符串，你必须创建捕获组，因此尽管本示例中分组不需要括号，但括号被用来定义新的捕获组。

match_results 对象中的第一个元素 [0] 包含与整个模式匹配的字符串。使用 regex_match() 且找到匹配时，这是整个源序列。使用下一节将讨论的 regex_search() 时，这是源序列中与正则表达式匹配的子字符串。元素 [1] 是第一个捕获组匹配的子字符串，[2] 是第二个捕获组匹配的子字符串，以此类推。

修订示例中的正则表达式有一些小改动。匹配年份的第一部分被包裹在捕获组中，而月份和日期部分现在也变成了捕获组，而不是非捕获组。对 regex_match() 的调用包含一个 smatch 参数，它将包含匹配的组。以下是改编后的示例：

```
regex z("^(\\d{4})/(0?[1-9]|[1-2])/(0?[1-9]|[1-2][0-9]|3[0-1])$");
while (true) {
    cout << "Enter a date (year/month/day) (q=quit): ";
    string str;
    if (!getline(cin, str) || str == "q")
        break;
    smatch m;
    if (regex_match(str, m, z)) {
        int year = atoi(m[1].str().c_str());
        int month = atoi(m[2].str().c_str());
        int day = atoi(m[3].str().c_str());
        cout << " Valid date: Year=" << year
             << ", month=" << month
             << ", day=" << day << endl;
    } else {
        cout << " * Invalid date! * " << endl;
    }
}
```

代码片段来自 RegularExpressions/regex_match_dates_2.cpp

在本示例中，smatch 结果对象中有四个元素：完整匹配和三个捕获组：

- [0]: 与完整正则表达式匹配的字符串，在本示例中即完整日期
- [1]: 年份
- [2]: 月份
- [3]: 日期

执行本示例时，可以得到以下输出：

```
Enter a date (year/month/day) (q=quit): 2011/12/01
Valid date: Year=2011, month=12, day=1
Enter a date (year/month/day) (q=quit): 11/12/01
Invalid date:
```

> 这些日期匹配示例仅检查日期是否由年份（四位数字）、月份（1-12）和日期（1-31）组成。它们不会执行闰年等任何验证。如果需要此功能，你必须编写代码来验证由 regex_match() 提取的年份、月份和日期值。这种验证不是正则表达式的工作，因此此处未展示。

## regex_search()

上一节讨论的 regex_match() 算法，如果整个源字符串与正则表达式匹配则返回 true，否则返回 false。它不能用于在源字符串中查找匹配的子字符串。regex_search() 算法允许你在源字符串中搜索与特定模式匹配的子字符串。regex_search() 算法有六个版本。它们之间的区别在于参数类型，类似于 regex_match() 的六个版本。有关更多详细信息，请参阅网站上的标准库参考资源。

regex_search() 算法的一个版本接受指向要处理的字符串的 begin 和 end 迭代器。你可能会想在循环中使用这个版本的 regex_search()，通过为每次 regex_search() 调用操作这些 begin 和 end 迭代器，来查找源字符串中模式的所有出现。切勿这样做！当你的正则表达式使用锚点（`^` 或 `$`）、单词边界等时，这可能会导致问题。它还可能因空匹配而导致无限循环。使用本章后面将解释的 regex_iterator 或 regex_token_iterator，从源字符串中提取模式的所有出现。

> 切勿在循环中使用 regex_search() 来查找源字符串中模式的所有出现。相反，应使用 regex_iterator 或 regex_token_iterator。

## regex_search() 示例

regex_search() 算法可用于从输入字符串中提取匹配的子字符串。以下示例从输入行中提取代码注释。该正则表达式搜索以 `//` 开头、后跟一些可选空白 `\s*`、再后跟一个或多个字符的子字符串，这些字符被捕获在捕获组 `(.+)` 中。这个捕获组只会捕获注释子字符串。`smatch` 对象 `m` 将包含搜索结果。要获取第一个捕获组的字符串表示，可以像以下代码中那样写 `m[1]`，或者写 `m[1].str()`。你可以检查 `m[1].first` 和 `m[1].second` 迭代器，以查看子字符串在源字符串中的确切位置。

![](img/54b594caaf7430c479dc1b5dd490a4e6_566_0.png)

```
regex r("//\\s*(.+)");
while (true) {
    cout << "Enter a string (q=quit): ";
    string str;
    if (!getline(cin, str) || str == "q")
        break;
    smatch m;
    if (regex_search(str, m, r))
        cout << " Found comment: " << m[1] << endl;
    else
        cout << " No comment found!" << endl;
}
```

代码片段来自 RegularExpressions/regex_search_comments.cpp

该程序的输出可能如下所示：

```
Enter a string (q=quit): std::string str; // Our source string
Found comment 'Our source string'
Enter a string (q=quit): int a; // A comment with // in the middle
Found comment 'A comment with // in the middle'
Enter a string (q=quit): float f; // A comment with a    (tab) character
Found comment 'A comment with a    (tab) character'
```

match_results 对象还具有 prefix() 和 suffix() 方法，分别返回匹配之前或之后的字符串。

## regex_iterator

如前一节所述，你绝不应该在循环中使用 regex_search() 来从源字符串中提取模式的所有出现。相反，你应该使用 regex_iterator 或 regex_token_iterator。它们的工作方式类似于第 12 章中讨论的 STL 容器的迭代器。

在内部，regex_iterator 和 regex_token_iterator 都包含指向正则表达式的指针。因此，你不应使用临时 regex 对象来创建它们。

> 切勿尝试使用临时 regex 对象创建 regex_iterator 或 regex_token_iterator。

### regex_iterator 示例

以下示例提示用户输入一个源字符串，从该字符串中提取每个单词，并将其打印在引号之间。在此示例中，正则表达式是 `(\\w)+`，用于搜索一个或多个单词字母。本示例使用 `std::string` 作为源，因此迭代器使用 `sregex_iterator`。使用了标准迭代器循环，但在此情况下，结束迭代器的处理方式与普通 STL 容器的结束迭代器略有不同。通常，你会为特定容器指定一个结束迭代器，但对于 `regex_iterator`，只有一个“结束”值。你可以通过使用默认构造函数简单地声明一个 `regex_iterator` 类型来获取此结束迭代器；它将隐式初始化为结束值。

for 循环创建一个名为 it 的起始迭代器，它接受源字符串的 begin 和 end 迭代器以及正则表达式。循环体将针对每个找到的匹配项调用，在本示例中即每个单词。`sregex_iterator` 遍历所有匹配项。通过解引用 `sregex_iterator`，你会得到一个 `smatch` 对象。访问该 `smatch` 对象的第一个元素 `[0]`，即可获得匹配的子字符串：

```cpp
regex reg("(\\w)+");
while (true) {
    cout << "Enter a string to split (q=quit): ";
    string str;
    if (!(getline(cin, str)) || str == "q")
        break;
    const sregex_iterator end;
    for (sregex_iterator it(str.begin(), str.end(), reg); it != end; ++it) {
        cout << "\"" << (*it)[0] << "\"" << endl;
    }
}
```

