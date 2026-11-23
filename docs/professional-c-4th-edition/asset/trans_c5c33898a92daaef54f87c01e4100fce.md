

可选的 MatchResults 参数是对 match_results 的引用，用于接收匹配结果。如果 regex_match() 返回 false，则只允许调用 match_results::empty() 或 match_results::size()；其他任何操作均为未定义行为。如果 regex_match() 返回 true，则表示找到了匹配，你可以检查 match_results 对象以了解确切匹配了什么内容。这将在以下小节中通过示例说明。

Regex 参数是需要匹配的正则表达式。可选的 Flags 参数指定匹配算法的选项。在大多数情况下，你可以保留默认值。有关更多详细信息，请参阅标准库参考，参见附录 B。

## regex_match() 示例

假设你想编写一个程序，提示用户以 year/month/day 格式输入日期，其中 year 是四位数字，month 是 1 到 12 之间的数字，day 是 1 到 31 之间的数字。你可以结合使用正则表达式和 regex_match() 算法来验证用户输入，如下所示。正则表达式的详细信息将在代码之后解释。

```
regex r("\\d{4}/(?:0?[1-9]|1[0-2])/(?:0?[1-9]|[1-2][0-9]|3[0-1])");
while (true)
{
    cout << "Enter a date (year/month/day) (q=quit) : ";
    string str;
    if (!getline(cin, str) || str == "q")
        break;

    if (regex_match(str, r))
    {
        cout << " Valid date." << endl;
    }
    else
        cout << " Invalid date!" << endl;
}
```

第一行创建正则表达式。该表达式由正斜杠 (/) 分隔的三部分组成：一部分用于年份，一部分用于月份，一部分用于日期。以下列表解释了这些部分：

- \\d{4}: 匹配任意四位数字组合；例如，1234、2010 等等。
- (?:0?[1-9]|1[0-2]): 正则表达式的这一子部分被包裹在括号内，以确保优先级正确。你不需要捕获组，因此使用 (?...)。内部表达式由 | 字符分隔的两部分组成。
  - 0?[1-9]: 匹配 1 到 9 之间的任意数字，前面可选 0。例如，它匹配 1、2、9、03、04 等等。它不匹配 0、10、11 等等。
  - 1[0-2]: 匹配 10、11 或 12，且不匹配其他内容。
- (?:0?[1-9]|[1-2][0-9]|3[0-1]): 这一子部分也被包裹在非捕获组内，由三部分组成，中间用 | 分隔。
  - 0?[1-9]: 匹配 1 到 9 之间的任意数字，前面可选 0。例如，它匹配 1、2、9、03、04 等等。它不匹配 0、10、11 等等。
  - [1-2][0-9]: 匹配 10 到 29 之间（包含）的任意数字，且不匹配其他内容。
  - 3[0-1]: 匹配 30 或 31，且不匹配其他内容。

示例随后进入一个无限循环，提示用户输入日期。每次输入的日期都会传递给 `regex_match()` 算法。当 `regex_match()` 返回 true 时，表示用户输入的日期与日期正则表达式模式匹配。

可以稍微扩展此示例，要求 `regex_match()` 算法在结果对象中返回捕获的子表达式。首先，你需要了解捕获组的作用。在调用 `regex_match()` 时指定类似 `smatch` 的 `match_results` 对象，当正则表达式与输入字符串匹配时，`match_results` 对象的元素会被填充。要提取这些子字符串，必须使用括号创建捕获组。

`match_results` 对象中的第一个元素 [0] 包含与整个模式匹配的字符串。使用 `regex_match()` 且找到匹配时，这是整个源序列。使用下一节将讨论的 `regex_search()` 时，这是源序列中与正则表达式匹配的子字符串。元素 [1] 是第一个捕获组匹配的子字符串，[2] 是第二个捕获组匹配的子字符串，以此类推。要获取捕获组的字符串表示形式，可以编写 `m[i]`（如以下代码所示），或编写 `m[i].str()`，其中 i 是捕获组的索引，m 是 `match_results` 对象。

以下代码将年份、月份和日期数字提取到三个独立的整数变量中。修订示例中的正则表达式有一些小改动。匹配年份的第一部分被包裹在捕获组中，而月份和日期部分现在也改为捕获组，而不是非捕获组。对 `regex_match()` 的调用包含一个 `smatch` 参数，用于接收匹配的捕获组。以下是改编后的示例：

```cpp
regex r("(\\d{4})/(0?[1-9]|1[0-2])/(0?[1-9]|[1-2][0-9]|3[0-1])");
while (true) {
    cout << "Enter a date (year/month/day) (q=quit) : ";
    string str;
    if (!getline(cin, str) || str == "q")
        break;

    smatch m;
    if (regex_match(str, m, r)) {
        int year = stoi(m[1]);
        int month = stoi(m[2]);
        int day = stoi(m[3]);
        cout << " Valid date: Year=" << year
             << ", month=" << month
             << ", day=" << day << endl;
    } else {
        cout << " Invalid date!" << endl;
    }
}
```

在此示例中，smatch 结果对象中有四个元素：

- [0]: 与完整正则表达式匹配的字符串，在此示例中即为完整日期
- [1]: 年份
- [2]: 月份
- [3]: 日期

执行此示例时，可以得到以下输出：

```
Enter a date (year/month/day) (q=quit): 2011/12/01
Valid date: Year=2011, month=12, day=1
Enter a date (year/month/day) (q=quit): 11/12/01
Invalid date
```

> 注意 这些日期匹配示例仅检查日期是否由年份（四位数字）、月份（1–12）和日期（1–31）组成。它们不会对月份天数、闰年等进行任何验证。如果需要执行此操作，必须编写代码来验证 regex_match() 提取的年份、月份和日期值。如果在代码中验证年份、月份和日期，则正则表达式可以简化为仅匹配年份的 4 位数字、月份的 1 或 2 位数字以及日期的 1 或 2 位数字：
> regex r("(\\d{4})/(\\d{1,2})/(\\d{1,2})");

## regex_search()

前一节讨论的 regex_match() 算法，如果整个源字符串与正则表达式匹配则返回 true，否则返回 false。它不能用于查找匹配的子字符串。相反，你需要使用 regex_search() 算法，它允许你搜索与特定模式匹配的子字符串。regex_search() 算法有六个版本，它们都有以下形式：

```
template...
bool regex_search(InputSequence, MatchResults, RxEx, Flags);
```

所有变体在输入序列中某处找到匹配时返回 true，否则返回 false。参数与 regex_match() 的参数类似。

regex_search() 算法的两个版本接受 begin 和 end 迭代器作为要处理的输入序列。你可能会想在循环中使用此版本的 regex_search()，通过为每次 regex_search() 调用操作这些 begin 和 end 迭代器来查找源字符串中模式的所有出现。绝对不要这样做！当你的正则表达式使用锚点（^ 或 $）、单词边界等时，这可能会导致问题。它还可能因空匹配而导致无限循环。使用本章后面将解释的 regex_iterator 或 regex_token_iterator 来从源字符串中提取模式的所有出现。

> 警告 绝不要在循环中使用 regex_search() 来查找源字符串中模式的所有出现。相反，请使用 regex_iterator 或 regex_token_iterator。

## regex_search() 示例

regex_search() 算法可用于从输入序列中提取匹配的子字符串。以下示例从输入行中提取代码注释。正则表达式搜索以 // 开头、后跟一些可选空白 \s*、再后跟一个或多个字符（捕获在捕获组 (.+) 中）的子字符串。此捕获组仅捕获注释子字符串。smatch 对象 m 接收搜索结果。如果成功，m[1] 包含找到的注释。你可以检查 m[1].first 和 m[1].second 迭代器，以查看注释在源字符串中的确切位置。

```
regex r("//\\s*(.+)$");
while (true) {
    cout << "Enter a string with optional code comments (q=quit) : ";
    string str;
    if (!getline(cin, str) || str == "q")
        break;
    smatch m;
    if (regex_search(str, m, r))
        cout << " Found comment \"" << m[1] << "\"" << endl;
    else
        cout << " No comment found!" << endl;
}
```

```
Enter a string (q=quit): std::string str; // Our source string
Found comment "Our source string"
Enter a string (q=quit): int a; // A comment with // in the middle
Found comment "// A comment with // in the middle"
Enter a string (q=quit): float f; // A comment with a        (tab) character
Found comment "// A comment with a        (tab) character"
```

match_results 对象还具有 prefix() 和 suffix() 方法，分别返回匹配之前或之后的字符串。

## regex_iterator

如前一节所述，你绝不应该在循环中使用 regex_search() 来从源序列中提取模式的所有出现。相反，你应该使用 regex_iterator 或 regex_token_iterator。它们的工作方式与标准库容器的迭代器类似。

