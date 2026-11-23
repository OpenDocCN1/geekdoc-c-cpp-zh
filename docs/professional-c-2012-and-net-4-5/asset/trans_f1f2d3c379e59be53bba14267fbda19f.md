

## FormattableVector 示例

现在你知道格式字符串是如何构建的，本节扩展了第 7 章“运算符和强制类型转换”中的 Vector 示例，以便你可以以多种方式格式化向量。你可以从 www.wrox.com 下载此示例的代码；文件名是 FormattableVector.cs。现在你已经掌握了相关原理，你会发现实际编码相当简单。你只需要实现 IFormattable 并提供该接口定义的 ToString() 重载的实现即可。

你将要支持的格式说明符如下：

- N — 应解释为提供称为向量范数（Norm）的量的请求。这只是其分量平方的和，对于数学爱好者来说，这恰好等于向量长度的平方，通常显示在双竖线之间，如下所示：|| 34.5 ||。
- VB — 应解释为以科学格式显示每个分量的请求，就像说明符 E 应用于 double 时所指示的（2.3E+01, 4.5E+02, 1.0E+00）。
- IJK — 应解释为以 23i + 450j + 1k 的形式显示向量的请求。
- 任何其他内容都应简单地返回向量的默认表示形式（23, 450, 1.0）。

为了保持简单，你不会实现任何选项以组合 IJK 和科学格式显示向量。但是，你将以不区分大小写的方式测试说明符，因此允许使用 ijk 而不是 IJK。请注意，你使用哪些字符串来指示格式说明符完全取决于你。

要实现此功能，你首先修改 Vector 的声明，使其实现 IFormattable：

```
struct Vector: IFormattable
{
    public double x, y, z;

    // Beginning part of Vector
```

现在你添加两参数 ToString() 重载的实现：

```
public string ToString(string format, IFormatProvider formatProvider)
{
    if (format == null)
    {
        return ToString();
    }

    string formatUpper = format.ToUpper();

    switch (formatUpper)
    {
        case "N":
            return "|" + Norm().ToString() + "|";
        case "VB":
            return String.Format("{0: 0.0E}, {1: 0.0E}, {2: 0.0E}", x, y, z);
        case "IJK":
            StringBuilder sb = new StringBuilder(x.ToString(), 30);
            sb.Append("i + ");
            sb.AppendFormat("{0:ToString()}");
            sb.AppendFormat("j + ");
            sb.AppendFormat("{0: k}");
            sb.AppendFormat(z.ToString());
            return sb.ToString();
        default:
            return ToString();
    }
}
```

这就全部完成了！请注意，你在调用此参数的任何方法之前，都会谨慎地检查 format 是否为 null —— 你希望此方法尽可能健壮。所有原始类型的格式说明符都不区分大小写，因此其他开发人员也会期望你的类具有此行为。对于格式说明符 VB，你需要将每个分量格式化为科学计数法，因此你只需再次使用 `String.Format()` 即可实现此目的。字段 x、y 和 z 都是 double。对于 IKR 格式说明符的情况，需要向字符串添加相当多的子字符串，因此你使用 `StringBuilder` 对象来提高性能。

为了完整性，你还重现之前开发的无参数 `ToString()` 重载：

```
public override string ToString()
{
    return "(" + x + ", " + y + ", " + z + ")";
}
```

最后，你需要添加一个 `Norm()` 方法来计算向量的平方（范数），因为你在开发 `Vector` 结构体时并未实际提供此方法：

```
public double Norm()
{
    return x*x + y*y + z*z;
}
```

现在你可以使用一些合适的测试代码来试用你的可格式化向量：

```
static void Main()
{
    Vector v1 = new Vector(1.32,5);
    Vector v2 = new Vector(845.4, 54.3, -7.8);
    Console.WriteLine("In IKR format, v1 is {0,30:IKR} v2 is {1,30:IKR}",
        v1, v2);
    Console.WriteLine("In default format, v1 is {0,30} v2 is {1,30}", v1, v2);
    Console.WriteLine("In IKR format, v1 is {0,30:IKR} v2 is {1,30:VB}", v1, v2);
    Console.WriteLine("Norms are: v1 is {0,20:N} v2 is {1,20:N}", v1, v2);
}
```

运行此示例的结果如下：

```
FormattableVector
In IKR format,
v1 is   1 + 32 j + 5 k
v2 is   845.4 i + 54.3 j + -7.8 k

In default format,
v1 is   ( 1, 32, 5 )
v2 is   ( 845.4, 54.3, -7.8 )

In VB format
v1 is [ 1.00000E+000, 3.200000E+001, 5.000000E+000 ]
v2 is [ 8.454000E+002, 5.430000E+001, -7.800000E+000 ]

Norms are:
v1 is   || 1050 ||
v2 is   || 717710.49 ||
```

这表明你的自定义说明符已被正确识别。

## 正则表达式

正则表达式是那些在广泛程序中都非常有用的小型技术辅助工具之一。你可以将正则表达式视为一种具有特定目的的微型编程语言：在大型字符串表达式中定位子字符串。这不是一项新技术；它起源于 UNIX 环境，并常与 Perl 编程语言一起使用。Microsoft 将其移植到 Windows，此前它主要用于脚本语言。今天，正则表达式由若干 .NET 类支持，使用 System.Text.RegularExpressions 命名空间。你也可以在 .NET Framework 的各个部分找到正则表达式的用法。例如，它们在 ASP.NET 验证服务器控件中被使用。

如果你不熟悉正则表达式语言，本节将介绍正则表达式及其相关的 .NET 类。如果你熟悉正则表达式，你可能只想快速浏览本节，以找出对 .NET 基类的引用。你可能想知道，.NET 正则表达式引擎设计为与 Perl 5 正则表达式大部分兼容，尽管它有一些额外功能。

### 正则表达式简介

正则表达式语言专门为字符串处理而设计。它包含两个功能：

一组用于识别特定字符类型的转义代码。你会熟悉在 DOS 表达式中使用 * 字符来表示任何子字符串。（例如，DOS 命令 Dir Re* 列出名称以 Re 开头的文件。）正则表达式使用许多这样的序列来表示诸如任意单个字符、单词分隔符、一个可选字符等项目。

- 在搜索操作期间对子字符串部分和中间结果进行分组的系统

使用正则表达式，你可以对字符串执行非常复杂和高级的操作。例如，你可以完成以下所有操作：

- 识别（并可能标记或删除）字符串中所有重复的单词（例如，将“The computer books books”转换为“The computer books”）
- 将所有单词转换为标题大小写（例如，将“this is a Title”转换为“This Is A Title”）
- 将所有长度超过三个字符的单词转换为标题大小写（例如，将“this is a Title”转换为“This Is a Title”）
- 确保句子大小写正确
- 分离 URI 的各个元素（例如，给定 http://www.wrox.com，提取协议、计算机名、文件名等）

当然，所有这些任务都可以在 C# 中使用 System.String 和 System.Text.StringBuilder 上的各种方法来完成。但是，在某些情况下，这需要编写相当多的 C# 代码。使用正则表达式，此代码通常可以压缩到仅几行。基本上，你实例化一个 System.Text.RegularExpressions.Regex 对象（或者，更简单地，调用静态 Regex() 方法，传入要处理的字符串，并传入一个正则表达式（包含正则表达式语言指令的字符串），然后就完成了。

正则表达式字符串乍一看很像普通字符串，但中间夹杂着转义序列和其他具有特殊含义的字符。例如，序列 \b 表示单词的开头或结尾（单词边界），因此如果你想指示你正在查找单词开头的字符 th，你将搜索正则表达式 \bth（即单词边界-\b 序列）。如果你想搜索单词结尾处的所有 th 出现，你将编写 th\b（th-单词边界序列）。但是，正则表达式比这要复杂得多（并且包括例如在搜索操作中存储找到的文本部分的功能）。本节仅触及正则表达式强大功能的表面。

