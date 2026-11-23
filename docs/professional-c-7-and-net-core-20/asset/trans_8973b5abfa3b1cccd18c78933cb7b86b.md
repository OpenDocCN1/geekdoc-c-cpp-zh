

## 显示结果

在本节中，你将编写 RegularExpressionsPlayground 示例，以了解正则表达式的工作原理。

示例的核心是一个名为 WriteMatches 的方法，它以更详细的格式写出 MatchCollection 中的所有匹配项。对于每个匹配项，它显示匹配项在输入字符串中找到的索引、匹配项的字符串，以及一个稍长的字符串，该字符串由匹配项加上输入文本中最多 10 个周围字符组成——匹配项前最多 5 个字符和匹配项后最多 5 个字符。（如果匹配项出现在距输入文本开头或结尾 5 个字符以内，则少于 5 个字符。）换句话说，当从 RegularExpressionsPlayground 示例开始时，如果在之前引用的输入文本末尾附近出现对单词 applications 的匹配，则会显示 was application。（匹配项前后各 5 个字符），但如果在最后一行的某个位置出现对最终单词的匹配，则只会显示 application（匹配项前 5 个字符），因为那是字符串的末尾。这个更长的字符串使你能够更清楚地看到正则表达式定位匹配项的位置（代码文件 RegularExpressionsPlayground/Program.cs）：

```
public static void WriteMatches(string text, MatchCollection matches)
{
    Console.WriteLine($"Original text was: {@"\n{text}\n"}");
    Console.WriteLine($"{matches.Count} of matches:");
    foreach (Match match in matches)
    {
        int index = match.Index;
        string result = match.ToString();
        int charsBefore = (index < 5 ? index : 5);
        int charsToDisplay = result.Length + charsBefore + 5;
        int charAfter = (text.Length - index - result.Length < 5 ? text.Length - index - result.Length : 5);
        Console.WriteLine($"Index: {index}, \tString: {result}, \t{text.Substring(index - charsBefore, charsToDisplay)}");
    }
}
```

此方法中大部分处理工作都用于确定在不超出输入文本开头或结尾的情况下，可以在较长子字符串中显示多少个字符。请注意，你使用 Match 对象上的另一个属性 Value，它包含为匹配项标识的字符串。除此之外，RegularExpressionsPlayground 仅包含一些名为 Find1、Find2 等等的方法，它们根据本节中的示例执行一些搜索。例如，Find2 查找任何包含在单词开头处有 a 且在结尾处有 ure 的字符串：

```
public static void Find2(string text)
{
    string pattern = @"\ba\w*ure\b";
    MatchCollection matches = Regex.Matches(text, pattern,
        RegexOptions.IgnoreCase);
    WriteMatches(text, matches);
}
```

与此一起的是一个简单的 Main 方法，你可以编辑它以选择其中一个 Find<n> 方法：

```
public static void Main()
{
    Find1();
    Console.ReadLine();
}
```

该代码还需要使用 RegularExpressions 命名空间：

```
using System;
using System.Text.RegularExpressions;
```

使用之前所示的 Find2 方法运行示例会产生以下结果：

```
No. of matches: 1
Index: 506, String: architecture, f C# architecture and
```

## 匹配、组和捕获

正则表达式的一个不错的功能是你可以对字符进行分组。它的工作方式与 C# 中的复合语句相同。在 C# 中，你可以通过将任意数量的语句放在花括号中来对它们进行分组，结果被视为一个复合语句。在正则表达式模式中，你可以对任何字符（包括元字符和转义序列）进行分组，结果被视为一个单字符。唯一的区别是你使用括号而不是花括号。生成的序列称为组。

例如，模式 (an)+ 定位序列 an 的任何出现。+ 量词仅应用于前一个字符，但因为你已将字符分组在一起，它现在应用于将 an 视为一个单元的重复。这意味着，如果你将 (an)+ 应用于输入文本 bananas came to Europe late in the annals of history，则会识别出 bananas 中的 anan；但是，如果你写 an.，程序会选择 annals 中的 ann，以及 bananas 中的两个独立的 an 序列。表达式 (an)+ 识别 an、anan、ananan 等等的出现，而表达式 an+ 识别 an、ann、annn 等等的出现。

> 注释 你可能会想知道，为什么在前面的示例中 (an)+ 从单词“banana”中选取了 anan，但没有识别出同一单词中的两个 an 出现。规则是匹配项不能重叠。如果有几种可能性会重叠，则默认情况下会匹配最长的可能序列。

组比这更强大。默认情况下，当你将模式的一部分形成一个组时，你也要求正则表达式引擎记住仅针对该组的任何匹配，以及针对整个模式的任何匹配。换句话说，你将组视为一个要匹配并独立返回的模式。如果你想将字符串拆分为组件部分，这可能非常有用。

例如，URI 的格式为 protocol://<address>:<port>，其中端口是可选的。示例为 http://www.wrox.com:80。假设你想从 URI 中提取协议、地址和端口，而 URI 后面可能有空白字符（但没有标点符号）。你可以使用以下表达式来实现：

```
\b(https?)://([\w.]+)([\a-z]+)([\d]{2,5})?\b
```

以下是该表达式的工作原理：首先，开头和结尾的 \b 序列确保你只考虑完整单词的文本部分。在此基础上，第一个组 (https?) 识别 http 或 https 协议。s 字符后的 ? 指定该字符可能出现 0 次或 1 次，因此允许 http 和 https。括号导致协议作为一个组存储。

第二个组是一个简单的 ://。它只是按顺序指定字符 ://。

第三个组 ([\w]+) 更有趣。这个组包含一个括号表达式，即 . 字符（点）或由 \w 指定的任何字母数字字符。这些字符可以重复任意次，因此匹配 www.wrox.com。

第四个组 ([:\a-z]+) 是一个较长的表达式，包含一个内部组。此组内的第一个括号表达式允许由 \a 指定的空白字符或冒号。内部组使用 \d 指定一个数字。表达式 (2,5) 指定前一个字符（数字）至少出现两次且不超过五次。完整表达式在内部组后跟随指定数字允许出现 0 次或 1 次的 ?。使此组可选非常重要，因为 URI 中并不总是指定端口号；事实上，它通常缺失。

让我们定义一个字符串来运行此表达式（代码文件 RegularExpressionsPlayground/Program.cs）：

```
string line = "Hey, I've just found this amazing URI at " +
    "http://what was it - oh yes https://www.wrox.com or * " +
    "*http://www.wrox.com:80*";
```

使用此表达式进行匹配的代码与之前使用的 Matches 方法类似。区别在于，你遍历 Match.Groups 属性中的所有组对象，并将每个组的生成索引和值写入控制台：

```
string pattern = @"\b(https?)://((\w+)([:\.]|([\d]{2,4}))?)\b";
var r = new Regex(pattern);
MatchCollection mc = r.Matches(line);
foreach (Match m in mc)
{
    Console.WriteLine($@"Match: {m}");
    foreach (Group g in m.Groups)
    {
        if (g.Success)
        {
            Console.WriteLine($@"group index: {g.Index}, value: {g.Value}");
        }
    }
    Console.WriteLine();
}
```

运行程序，会找到以下组和值：

```
Match https://www.wrox.com
group index 70, value: https://www.wrox.com
group index 70, value: https
group index 76, value: //
group index 78, value: www.wrox.com
group index 90, value:
Match http://www.wrox.com:80
group index 94, value: http://www.wrox.com:80
group index 94, value: http
group index 98, value: //
group index 101, value: www.wrox.com
group index 113, value: :80
group index 114, value: 80
```

这样一来，文本中的 URI 被匹配，URI 的不同部分被很好地分组。但是，分组提供更多功能。某些组（例如协议和地址之间的分隔）可以被忽略，并且组也可以命名。

将正则表达式更改为命名每个组并忽略一些组。在组的开头指定 ?<name> 可命名一个组。例如，正则表达式中协议、地址和端口的组相应地命名。你使用 ?: 在组的开头忽略组。不要被组内的 ?: // 混淆。你正在搜索 /；通过在该字符前面放置 ? 来忽略该组：

```
string pattern = @"\b(?<protocol>https?)://(?<address>([\w]+)([:\.]|([\d]{2,4}))?)\b";
```

要从正则表达式获取组，Regex 类定义了方法 GetGroupNames。在代码片段中，所有组名称都与每个匹配项一起使用，以使用 Groups 属性和索引器写入组名称和值：

```
Regex r = new Regex(pattern, RegexOptions.ExplicitCapture);
MatchCollection mc = r.Matches(line);
foreach (Match m in mc)
```

