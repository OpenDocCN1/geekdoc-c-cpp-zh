

假设你的应用程序需要将美国电话号码转换为国际格式。在美国，电话号码的格式如下：314-123-1234，通常写作 (314) 123-1234。在将此国家格式转换为国际格式时，你需要包含 +1（美国的国家代码）并在区号周围添加括号：+1 (314) 123-1234。就查找和替换操作而言，这并不太复杂。如果你打算为此目的使用 String 类，仍然需要编码工作（这意味着你将不得不编写 System.String 中可用的编码方法）。正则表达式语言允许你构建一个短字符串，以达到相同的结果。

本节仅旨在作为一个非常简单的示例，因此它专注于搜索字符串以识别某些子字符串，而不是修改它们。

## RegularExpressionsPlayground 示例

在本节的其余部分，你将开发一个名为 RegularExpressionsPlayground 的简短示例，该示例说明正则表达式的一些功能，以及如何在 C# 中使用 .NET 正则表达式引擎，通过执行并显示一些搜索的结果。你将用作示例文档的文本是一本关于 ASP.NET 的 Wrox Press 出版书籍的介绍（《使用 C# 和 VB 的专业 ASP.NET 4》，Wiley Publishing，2010 年，ISBN 978-0-4705-0220-4）。

```csharp
const string myText =
    @"This comprehensive compendium provides a broad and thorough investigation of all
    aspects of programming with ASP.NET. Entirely revised and updated for the fourth
    release of .NET, this book will give you the information you need to master ASP.NET and build a dynamic, successful, enterprise Web application.";
```

> 尽管有所有换行符，这段代码也是有效的 C# 代码。它很好地说明了以 @ 符号开头的逐字字符串的实用性。

此文本被称为输入字符串。为了熟悉环境并习惯 .NET 类的正则表达式，你从一个基本的纯文本搜索开始，该搜索不包含任何转义序列或正则表达式命令。假设你想查找字符串 ion 的所有出现。此搜索字符串被称为模式。使用正则表达式和先前声明的文本变量，你可以这样写：

```csharp
const string pattern = @"ion";
MatchCollection myMatches = Regex.Matches(myText, pattern,
    RegexOptions.IgnoreCase |
    RegexOptions.ExplicitCapture);
foreach (Match nextMatch in myMatches)
{
    Console.WriteLine(nextMatch.Index);
}
```

此代码使用 System.Text.RegularExpressions 命名空间中 Regex 类的静态方法 Matches()。该方法将一些输入文本、一个模式以及一组来自 RegexOptions 枚举的可选标志作为参数。在此示例中，你已指定所有搜索都应不区分大小写。另一个标志 ExplicitCapture 修改了匹配的收集方式，就你的目的而言，这使搜索更加高效——当你查看 MatchCollection 和 Match 类时，你就会明白为什么 Matches() 以一种不仅仅是返回匹配项的方式来收集匹配项。匹配是在表达式中找到模式实例的结果的技术术语。它由类 System.Text.RegularExpressions.Match 表示。因此，你返回一个包含所有匹配项的 MatchCollection，每个匹配项均由 Match 对象表示。在前面的代码中，你只需遍历集合并使用 Match 类的 Index 属性，该属性返回输入文本中找到匹配项的索引。运行此代码会产生三个匹配项。下表详细介绍了某些 RegexOptions 枚举。

| 成员名称 | 说明 |
|---|---|
| CultureInvariant | 指定忽略字符串的区域性。 |
| ExplicitCapture | 通过确保有效捕获是明确命名的那些，来修改匹配的收集方式。 |
| IgnoreCase | 忽略输入字符串的大小写。 |
| IgnorePatternWhitespace | 从字符串中删除未转义的空白字符，并启用使用磅号或井号指定的注释。 |
| Multiline | 更改字符 ^ 和 $，使其应用于每一行的开头和结尾，而不仅仅是整个字符串的开头和结尾。 |
| RightToLeft | 导致输入的字符串从右到左读取，而不是默认的从左到右（适用于某些按此方向阅读的亚洲及其他语言）。 |
| Singleline | 指定单行模式，其中点 (.) 的含义更改为匹配每个字符。 |

到目前为止，除了某些 .NET 基类之外，与前面的示例相比没有什么新内容。然而，正则表达式的强大之处确实来自该模式字符串。原因是模式字符串不必仅包含纯文本。如前所述，它还可以包含所谓的 *元字符*，即发出命令的特殊字符，以及转义序列，其工作方式与 C# 转义序列非常相似。它们是由反斜杠 (\) 引导的字符，并具有特殊含义。

例如，假设你想查找以 n 开头的单词。你可以使用转义序列 \b，它表示单词边界（单词边界只是字母数字字符前面或后面是空白字符或标点符号的点）。你会这样写：

```csharp
const string pattern = @"\bn";
MatchCollection myMatches = Regex.Matches(myText, pattern,
    RegexOptions.IgnoreCase |
    RegexOptions.ExplicitCapture);
```

请注意字符串前面的 @ 字符。你希望在运行时将 \b 传递给 .NET 正则表达式引擎——你不希望反斜杠被一位好心的 C# 编译器拦截，它认为这是一个供其自身使用的转义序列。如果你想查找以序列 ion 结尾的单词，你会这样写：

```csharp
const string pattern = @"\bion\b";
```

如果你想查找所有以字母 a 开头并以序列 ion 结尾的单词（在示例中，其唯一匹配项是单词 application），你需要在代码上多花点心思。你显然需要一个以 \ba 开头并以 ion\b 结尾的模式，但中间部分是什么？你需要以某种方式告诉应用程序，在 a 和 ion 之间可以有任意数量的字符，只要它们都不是空白字符。事实上，正确的模式如下所示：

```csharp
const string pattern = @"\ba\S*ion\b";
```

最终，使用正则表达式时，你会习惯看到像这样的奇怪字符序列。它实际上工作得相当合乎逻辑。转义序列 \S 表示任何不是空白字符的字符。* 称为量词。它表示前面的字符可以重复任意次数，包括零次。序列 \S* 表示任意数量的字符，只要它们都不是空白字符。因此，前面的模式将匹配任何以 a 开头并以 ion 结尾的单个单词。

下表列出了你可以使用的一些主要特殊字符或转义序列。它并不全面，但更完整的列表可在 MSDN 文档中找到。

| 符号 | 含义 | 示例 | 匹配 |
| :--- | :--- | :--- | :--- |
| ^ | 输入文本的开头 | ^B | B，但仅当它是文本中的第一个字符时 |
| $ | 输入文本的结尾 | X$ | X，但仅当它是文本中的最后一个字符时 |
| . | 除换行符 ( \n ) 之外的任何单个字符 | i.ation | isation, ization |
| * | 前面的字符可以重复零次或多次 | ra*t | rt, rat, raat, raaat，等等 |
| + | 前面的字符可以重复一次或多次 | ra+t | rat, raat, raaat 等等，但不包括 rt |
| ? | 前面的字符可以重复零次或一次 | ra?t | 仅 rt 和 rat |
| \s | 任何空白字符 | \sa | [空格]a, \t, \n（\t 和 \n 与 C# 中的含义相同） |
| \S | 任何不是空白字符的字符 | \SF | aF, rF, cF，但不包括 \tF |
| \b | 单词边界 | ion\b | 任何以 ion 结尾的单词 |
| \B | 任何不是单词边界的位置 | \BEX\B | 单词中间的任何 X |

如果你想搜索其中一个元字符，可以通过使用反斜杠转义相应的字符来实现。例如，.（单个句点）表示除换行符之外的任何单个字符，而 \. 表示一个点。

你可以通过将备选字符括在方括号中来请求包含备选字符的匹配。例如，[1c] 表示可以是 1 或 c 的一个字符。如果你想搜索单词 map 或 man 的任何出现，你会使用序列 ma[np]。在方括号内，你还可以指示一个范围，例如，[a-z]，表示任何单个小写字母。[A-E] 表示 A 到 E 之间的任何大写字母（包括字母 A 和 E 本身），或 [0-9] 表示一个数字。如果你想搜索整数（即仅包含字符 0 到 9 的序列），你可以写 [0-9]+。

> 使用 + 字符表示必须至少有一个这样的数字，但可能不止一个——因此这将匹配 9、83、854 等等。

## 显示结果

在本节中，你将编写 RegularExpressionsPlayground 示例，以便了解正则表达式的工作原理。

示例的核心是一个名为 WriteMatches() 的方法，它以更详细的格式写出 MatchCollection 中的所有匹配项。对于每个匹配项，它显示在输入字符串中找到匹配项的索引、匹配项的字符串，以及一个稍长的字符串，该字符串由匹配项加上输入文本中最多十个周围字符组成——匹配项之前最多五个字符和匹配项之后最多五个字符。（如果输入文本开始之前或结束之后少于五个字符，则显示的字符更少。）换句话说，对出现在前面引用的输入文本开头附近的单词 messaging 进行匹配将显示 and messaging of d（匹配项前后各五个字符），

