

```csharp
Dictionary dictionary = new Dictionary()
{
    ["apple"] = "A particularly delicious pomaceous fruit of the genus Malus.",
    ["broccoli"] = "The 7th most flavorless vegetable on the planet."
    // ...
};
```

这会被翻译为直接使用索引器，因此上面的代码可以像下面的代码一样编写，而无需使用索引初始化器语法：

```csharp
Dictionary dictionary = new Dictionary();
dictionary["apple"] = "A particularly delicious pomaceous fruit of the genus Malus.";
dictionary["broccoli"] = "The 7th most flavorless vegetable on the planet."
// ...
```

因为只要类型定义了索引器，就可以使用索引初始化器语法，而且很多类都定义了索引器，所以这可以用在很多地方。

与我们讨论过的许多其他事情一样，有时索引初始化器语法更易读，有时则不然。你应该让代码的可读性来决定它是否是正确的选择。

## 扩展方法

![](img/f8c658c2bf3b68fbf00736bc7c8cd94b_246_0.png)

### 概要

- 扩展方法让你定义一个感觉属于你无法控制的类的方法。
- 扩展方法定义为静态类中的静态方法。方法的第一个参数是你想要添加扩展方法的类的类型，并且必须用 **this** 关键字标记：`public static class StringExtensions { public static string ToRandomCase(this string text) { /* implementation here... */ }`。
- 创建扩展方法后，你可以像调用类的一部分一样调用它：`string text = "Hello World!"; randomCaseText = text.ToRandomCase();`。
- 扩展方法是语法糖，用于让你的代码看起来更整洁。C# 编译器将其重写为对静态方法的直接调用。

假设你正在使用别人制作的类。也许是 .NET Framework 自带的类之一，比如 `string` 类型。

如果你正在使用该类型，并希望它有一个它没有的方法怎么办？特别是，如果你没有修改它的能力？如果是你自己的类，你可以直接添加。但如果是无法修改的类，那该怎么办？

`string` 类型有 `ToUpperCase()` 方法和 `ToLowerCase()` 方法，但如果我们想创建一个方法将其转换为随机大小写，使每个字母随机选择为大写或小写，该怎么办？（SomeEtHIng LiKe THIs。）编写这个方法相对容易，但如果我们能像使用 `myString.ToUpperCase()` 一样使用 `myString.ToRandomCase()`，那该多好啊？如果没有访问该类的权限，我们通常无法将我们的 `ToRandomCase()` 方法作为新方法添加到类中。

通常情况下。但在 C# 中有一种方法。它被称为 *扩展方法*。基本上，我们将在静态类中创建一个静态方法，并使用 **this** 关键字，我们可以创建一个看起来像原始类成员的方法，尽管从技术上讲它不是。

### 创建扩展方法

创建扩展方法就像我刚才描述的那样简单；我们将创建一个 **static** 类，并在其中放入一个 **static** 方法来执行扩展方法所需的操作。

我们首先向项目中添加一个新的类文件（参见第 18 章）。虽然不是必须的，但如果我为 **string** 类创建扩展方法，我通常会将类命名为类似 *StringExtensions* 的东西；如果为 **Point** 类创建扩展方法，则命名为 *PointExtensions*。

此外，我们想在类上加上 **static** 关键字，使整个类成为静态类。因此，开始时，我们的类看起来会像这样：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace ExtensionMethods
{
    public static class StringExtensions
    {
    }
}
```

要定义我们的实际扩展方法，我们只需在此处创建一个 **static** 方法。第一个参数必须是我们要为其创建扩展方法的对象类型（**string**，在我们的情况中），并用 **this** 关键字标记：

```csharp
public static string ToRandomCase(this string text)
{
    // The method implementation will go here in a second...
}
```

我们可以指定返回类型，除了第一个用 **this** 关键字标记的参数外，还可以有任何我们想要的其他参数。

就像运算符重载和索引一样，这基本上只是语法糖。C# 编译器会重新处理我们调用扩展方法的任何位置。完成后，我们就可以这样写：

```csharp
string title = "Hello World!";
string randomCaseTitle = title.ToRandomCase();
```

但编译器会将上面的代码重新处理成如下形式：

```csharp
string title = "Hello World!";
string randomCaseTitle = StringExtensions.ToRandomCase(title);
```

扩展方法看起来更好，而且感觉像是 **string** 类的真实方法，这是一件好事。

但这可能是一把双刃剑。该方法 *感觉* 就像是原始类的一部分，但官方上它不是。例如，你可能从一个项目转到另一个项目，只发现你原本以为是原始类一部分的东西，结果是别人编写的扩展方法，而你不再能使用它。

另外，如果你的扩展方法与原始类在不同的命名空间中，你可能会遇到 *实际* 类型被识别，但找不到扩展方法的问题。为了让所有部分都能协同工作，你可能需要添加多个 **using** 指令（第 26 章）。

只需了解扩展方法的局限性即可。

我们现在可以通过完成 ToRandomCase 方法的主体来结束我们的示例：

```csharp
string result = "";

for (int index = 0; index < text.Length; index++)
{
    if (random.Next(2) == 0) // We still need to create the random object.
        result += text.Substring(index, 1).ToUpper();
    else
        result += text.Substring(index, 1).ToLower();
}

return result;
```

这会逐个字符遍历原始字符串，选择一个随机数（0 或 1），如果是 0，则将其转换为大写；如果是 1，则将其转换为小写。最终我们得到一组随机的大写和小写字母，从而得到所需的结果。

因此，扩展方法类的完整代码如下：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace ExtensionMethods
{
    public static class StringExtensions
    {
        private static Random random = new Random();

        public static string ToRandomCase(this string text)
        {
            string result = "";

            for (int index = 0; index < text.Length; index++)
            {
                if (random.Next(2) == 0)
                    result += text.Substring(index, 1).ToUpper();
                else
                    result += text.Substring(index, 1).ToLower();
            }

            return result;
        }
    }
}
```

如前所述，如果你的程序知道扩展方法，你现在可以这样做：

```csharp
string message = "I'm sorry, Dave. I'm afraid I can't do that.";
Console.WriteLine(message.ToRandomCase());
```

我们现在可以像使用原始类型的一部分一样使用扩展方法。

### 试一试！

**单词计数。** 为 **string** 类创建一个扩展方法，用于计算 **string** 中单词的总数。你可以使用 **Split** 方法，其工作原理如下：`text.Split(' ')`。这将返回一个 **strings** 数组，使用传入的字符作为拆分点将字符串拆分成片段。

为了获得分数，进一步拆分所有空白字符，包括空格 (' ')、换行符 ('\n')、回车符 ('\r') 和制表符 ('\t')。为了获取更多分数，请确保长度为 0 的单词不被计入。

### 试一试！

**句子和段落计数。** 参照上面的单词计数问题，创建其他扩展方法来计算字符串中的句子数和段落数。你可以假设句子由句点 (. ) 符号分隔（结束/分隔），段落由回车符 ('\n') 分隔。

为了获取大量额外分数，编写一个简单的程序来读取文本文件（参见第 28 章），并打印出文件中包含的单词数、句子数和段落数。

### 试一试！

**代码行数。** 更进一步，让我们编写一个程序来计算程序的代码行数。

了解特定程序的大小通常很有趣。衡量这一点的一种方法是查看其包含的总代码行数。（关于这到底有多有用存在一些争议，但了解并观察你的程序越来越大总是很有趣。）

编写一个简单的程序，给定特定文件，计算其代码行数。为了获得分数，忽略空行。

如果你想接受一个真正的大挑战，修改你的程序，从特定目录开始，搜索其中的所有源代码文件 (*.cs)，并将它们全部加起来，看看整个项目有多大。

