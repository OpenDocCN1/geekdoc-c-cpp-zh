

这可能是 0 或 1，具体取决于编译器定义 $ZEROBASEDSTRING。如果这是 ON，输出将是 0，如果这是 OFF，输出将是 1。鉴于此设置是为了向后兼容而引入的，移动编译器默认将其设置为 ON，而 Windows 编译器将其设置为 OFF。我们如何处理这种差异？有几种替代方案：

- 对于新应用程序，我的建议是为所有代码（在项目选项级别）启用基于零的字符串设置，包括桌面代码，并遵循大多数编程语言使用的标准方法。

- 如果您有经过测试和验证的现有代码，当前使用经典 Pascal 1-based 表示法，请通过为所有平台禁用编译器标志将其移植到移动端。

- 确保您的代码在两种情况下都能工作，方法是抽象索引，例如使用 Low(string) 作为第一个值的索引。这将根据字符串基数的本地编译器设置返回适当的值。然而，虽然这对于您希望无论编译器设置如何都能保持可读和可用的库（如 RTL 库）来说是有意义的，但它需要一些额外工作，这在应用程序级别并非真正需要。

实现第一和第二种策略相对简单，但实现无论此设置如何都能工作的代码需要一些努力。我在介绍 for 循环的章节中这样做了，例如，当我写下：

```
var
  s: string;
  I: Integer;
begin
  s := 'Hello world';
  for I := Low(s) to High(s) do
    Show(S[I]);
```

换句话说，字符串始终具有从对同一字符串应用的 Low 函数结果到 High 函数结果的元素。如果您想了解一般情况下哪个是活动编译器设置，可以使用：

`Low(s)`

这将根据活动选项返回 0 或 1。无论如何，请始终牢记，这只是一个本地编译器设置，它决定如何解释方括号内的索引。

> **注意** 字符串就是字符串，基于零的字符串的概念完全是错误的。内存中的数据结构没有任何不同，因此您可以将任何字符串传递给使用任何基值表示法的任何函数，根本没有问题。换句话说，如果您有一个使用基于零的表示法访问字符串的代码片段，您可以将该字符串传递给使用基于一的表示法设置编译的函数。

## 连接字符串

我已经提到过，与其他语言不同，Object Pascal 完全支持直接字符串连接，这实际上是一个相当快的操作。在本章中，我将展示一些字符串连接代码，同时进行一些速度测试。稍后，在第 18 章中，我将简要介绍 TStringBuilder 类，它遵循 .NET 表示法来从不同片段组装字符串。虽然有使用 TStringBuilder 的理由，但性能不是最相关的理由（如下例所示）。

那么，我们如何在 Object Pascal 中连接字符串？只需使用 + 运算符：

```
var
str1, str2: string;
begin
str1 := 'Hello, ';
str2 := ' world';
str1 := str1 + str2;
```

请注意，我如何在赋值的左右两边都使用了 str1 变量，即向现有字符串添加更多内容，而不是赋值给一个全新的字符串。两种操作都是可能的，但向现有字符串添加内容是您可以获得不错性能的地方。

这种连接也可以在循环中完成，如以下从 LargeString 应用程序项目中提取的示例：

```
uses
Diagnostics;

const
MaxLoop = 2000000; // two million

var
str1, str2: string;
i: Integer;
t1: TStopwatch;

begin
str1 := 'Marco ';
str2 := 'Cantù';

t1 := TStopwatch.StartNew;
for i := 1 to MaxLoop do
str1 := str1 + str2;

t1.Stop;
Show('Length: ' + str1.Length.ToString);
Show('Concatenation: ' + t1.ElapsedMilliseconds.ToString);
end;
```

运行此代码后，我在 Windows 虚拟机和 Android 设备上获得了以下计时（计算机快得多）：

```
// windows (in a VM)
Length: 12000006
Concatenation: 59
// Android (Nexus 4)
Length: 12000006
Concatenation: 991
```

该应用程序项目还包含基于 TStringBuilder 类的类似代码。虽然我不想深入该代码的细节（再次，我将在第 18 章中描述该类），但我想分享实际计时，以便与刚刚显示的普通连接计时进行比较。

```
// windows (in a VM)
Length: 12000006
StringBuilder: 79
// Android (Nexus 4)
Length: 12000006
StringBuilder: 1057
```

如您所见，连接可以安全地被认为是最快的选项。

## 字符串辅助操作

鉴于字符串类型的重要性，不足为奇的是，此类型的辅助程序有一个相当长的可执行操作列表。鉴于其重要性以及这些操作在大多数应用程序中的普遍性，我认为值得仔细浏览此列表。

我按逻辑对字符串辅助操作（其中大多数有许多重载版本）进行了分组，简要描述它们的功能，考虑到它们的名称通常相当直观：

- 复制或部分复制操作，如 Copy、CopyTo、Join 和 SubString
- 字符串修改操作，如 Insert、Remove 和 Replace
- 要将各种数据类型转换为字符串，可以使用 Parse 和 Format
- 尽可能将字符串转换为各种数据类型，可以使用 ToBoolean、ToInteger、ToSingle、ToDouble 和 ToExtended，而可以使用 ToCharArray 将字符串转换为字符数组
- 使用 PadLeft、PadRight 和 Create 的一个重载版本填充字符串空格或特定字符。相反，您可以使用 TrimRight、TrimLeft 和 Trim 删除字符串一端或两端的空格
- 字符串比较和相等性测试（Compare、CompareOrdinal、CompareText、CompareTo 和 Equals）——但请记住，您也可以在某种程度上使用相等运算符和比较运算符
- 使用 LowerCase 和 UpperCase、ToLower 和 ToUpper 以及 ToUpperInvariant 更改大小写
- 使用 Contains、StartsWith 和 EndsWith 等操作测试字符串内容。在字符串中搜索可以使用 IndexOf 来查找给定字符的位置（从开头或从给定位置开始），类似的 IndexOfAny（查找字符数组中的一个元素），LastIndexOf 和 LastIndexOfAny 操作从字符串末尾向后工作，以及特殊用途操作 IsDelimiter 和 LastDelimiter
- 使用 Length 等函数访问关于字符串的一般信息，Length 返回字符数，CountChars 也考虑代理对，GetHashCode 返回字符串的哈希值，以及各种“空”测试，包括 IsEmpty、IsNullOrEmpty 和 IsNullOrWhiteSpace
- 字符串特殊操作，如 Split，它根据特定字符将字符串拆分为多个字符串，以及使用 quotedString 和 Dequoted 在字符串周围删除或添加引号
- 最后，使用 Chars[] 访问单个字符，其中方括号内是字符串元素的数字索引。这只能用于读取值（而不能更改它），并且像所有其他字符串辅助操作一样使用基于零的索引。

事实上，需要注意的是，所有字符串辅助方法都是遵循许多其他语言使用的字符串约定构建的，其中包括字符串元素从零开始并一直到字符串长度减一的概念。换句话说，所有字符串辅助操作都使用基于零的索引作为参数和返回值。

> **注意** Split 操作对 Object Pascal RTL 来说相对较新。以前常见的方法是在设置特定行分隔符后将字符串加载到字符串列表中，然后再访问单个字符串或行。Split 操作效率更高且更灵活。

鉴于可以直接应用于字符串的大量操作，我本可以创建几个项目来演示这些功能。相反，我将坚持使用几个相对简单的操作，尽管它们非常常见。

