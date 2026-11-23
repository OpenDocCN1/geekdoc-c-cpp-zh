

#undef 正好相反，它会移除符号的定义：

```
#undef DEBUG
```

如果符号本身就不存在，那么 `#undef` 将没有任何效果。同样，如果符号已经存在，`#define` 也没有任何效果。

你需要将所有 `#define` 和 `#undef` 指令放在 C# 源文件的开头，位于任何声明要编译内容的代码之前。

`#define` 单独使用时用处不大，但当与其他预处理器指令（尤其是 `#if`）结合使用时，它会变得非常强大。

> 注意 顺便提一下，你可能会注意到与常规 C# 语法的一些变化。预处理器指令不以分号结束，而且通常一行只包含一条命令。这是因为对于预处理器指令，C# 放弃了通常要求用分号分隔命令的做法。如果编译器看到预处理器指令，它会假设下一条命令在下一行。

## #if、#elif、#else 和 #endif

这些指令告诉编译器是否编译一段代码。请看这个方法：

```
int DoSomeWork(double x)
{
    // do something
    #if DEBUG
        Console.WriteLine("x is * " + x);
    #endif
}
```

这段代码会正常编译，但 `#if` 子句中包含的 `Console.WriteLine()` 方法调用除外。只有当 `DEBUG` 符号之前已通过 `#define` 指令定义时，这一行才会被执行。当编译器发现 `#if` 指令时，它会检查相关符号是否存在，并且仅当该符号存在时才会编译 `#if` 子句中的代码。否则，编译器会简单地忽略所有代码，直到遇到匹配的 `#endif` 指令。典型的做法是在调试时定义 `DEBUG` 符号，并在 `#if` 子句中放置各种调试相关的代码。然后，当你即将发布时，只需注释掉 `#define` 指令，所有调试代码就会神奇地消失，可执行文件的大小会变小，最终用户也不会因看到调试信息而感到困惑。（显然，你还需要进行更多测试，以确保在未定义 `DEBUG` 的情况下代码仍然能正常工作。）这种技术在 C 和 C++ 编程中非常常见，被称为条件编译。

`#elif`（else if）和 `#else` 指令可以在 `#if` 块中使用，其含义直观易懂。也可以嵌套 `#if` 块：

```
#define ENTERPRISE
#define WZK
// further on in the file
#if ENTERPRISE
    // do something
#elif WZK
    // some code that is only relevant to enterprise
    // edition running on WZK
#elif PROFESSIONAL
// do something else
#else
// code for the leaner version
#endif
```

> 注意 与 C++ 的情况不同，使用 `#if` 并不是条件编译代码的唯一方式。C# 通过 `Conditional` 特性提供了一种替代机制，将在第 15 章“反射”中介绍。

`#if` 和 `#elif` 还支持有限的一组逻辑运算符，使用 `==`、`!=`、`!` 和 `||` 运算符。如果符号存在，则被视为 true；如果不存在，则被视为 false。例如：

```
#if W2K && (ENTERPRISE==false) // if W2K is defined but ENTERPRISE isn't
```

## #warning 和 #error

另外两个非常有用的预处理器指令是 `#warning` 和 `#error`。当编译器遇到它们时，分别会引发警告或错误。如果编译器看到 `#warning` 指令，它会将 `#warning` 后面出现的任何文本显示给用户，然后继续编译。如果遇到 `#error` 指令，它会将后续文本显示给用户，就像编译错误消息一样，然后立即放弃编译，因此不会生成 IL 代码。

你可以使用这些指令来检查自己是否在 `#define` 语句中做了什么蠢事；你也可以使用 `#warning` 语句来提醒自己做某事：

```
#if DEBUG && RELEASE
#error "You've defined DEBUG and RELEASE simultaneously!"
#endif
#warning "Don't forget to remove this line before the boss tests the code!"
Console.WriteLine("** I hate this Job.**");
```

## #region 和 #endregion

`#region` 和 `#endregion` 指令用于指示某段代码应被视为一个带有给定名称的单一块，如下所示：

```
#region Member Field Declarations
    int x;
    double d;
    Currency balance;
#endregion
```

单独来看，这似乎没什么用；它完全不影响编译过程。然而，真正的优势在于，某些编辑器（包括 Visual Studio .NET 编辑器）会识别这些指令。这些编辑器可以利用这些指令在屏幕上更好地布局你的代码。你将在第 17 章中了解其工作原理。

## #line

`#line` 指令可用于更改编译器在警告和错误消息中输出的文件名和行号信息。你可能不希望经常使用此指令。当你与另一个包一起编码时，它最有用，该包会在将代码发送到编译器之前修改你正在输入的代码。在这种情况下，编译器报告的行号或文件名可能与你正在编辑的文件中的行号或文件名不匹配。`#line` 指令可用于恢复匹配。你也可以使用 `#line default` 语法将行恢复到默认行号：

```
#line 164 "Core.cs" // We happen to know this is line 164 in the file
// Core.cs, before the intermediate
// package mangles it.
// later on
#line default // restores default line numbering
```

## #pragma

`#pragma` 指令可以抑制或恢复特定的编译器警告。与命令行选项不同，`#pragma` 指令可以在类或方法级别实现，从而能够精细控制抑制哪些警告以及何时抑制。以下示例禁用“未使用的字段”警告，然后在 `MyClass` 类编译后恢复它：

```
#pragma warning disable 169
public class MyClass
{
    int neverUsedField;
}
#pragma warning restore 169
```

## C# 编程准则

本章的最后一部分提供了编写 C# 程序时需要牢记的准则。这些是大多数 C# 开发人员会使用的准则。通过使用这些准则，其他开发人员使用你的代码会感到自在。

### 标识符规则

本节将探讨关于可以为变量、类、方法等使用什么名称的规则。请注意，本节中提出的规则不仅仅是准则；它们由 C# 编译器强制执行。

标识符是你为变量、用户定义的类型（如类和结构体）以及这些类型的成员所赋予的名称。标识符区分大小写，例如，名为 `interestRate` 和 `InterestRate` 的变量会被识别为不同的变量。以下是确定在 C# 中可以使用哪些标识符的几条规则：

- 必须以字母或下划线开头，尽管可以包含数字字符。
- 不能使用 C# 关键字作为标识符。

下表列出了 C# 保留关键字。

| abstract | event | new | struct |
| :--- | :--- | :--- | :--- |
| as | explicit | null | switch |
| base | extern | object | this |
| bool | false | operator | throw |
| break | finally | out | true |
| byte | fixed | override | try |
| case | float | params | typeof |
| catch | for | private | uint |
| char | foreach | protected | ulong |
| checked | goto | public | unchecked |
| class | if | readonly | unsafe |
| const | implicit | ref | ushort |
| continue | in | return | using |
| decimal | int | sbyte | virtual |
| default | interface | sealed | void |
| delegate | internal | short | volatile |
| do | is | sizeof | while |
| double | lock | stackalloc | |
| else | long | static | |
| enum | namespace | string | |

如果你需要将其中一个词用作标识符（例如，如果你正在访问用另一种语言编写的类），可以在标识符前加上 `@` 符号，以向编译器指示后面的内容应被视为标识符，而不是 C# 关键字（因此 `abstract` 不是有效的标识符，但 `@abstract` 是）。

最后，标识符还可以包含 Unicode 字符，使用 `\uXXXX` 语法指定，其中 XXXX 是 Unicode 字符的四位十六进制代码。以下是一些有效标识符的示例：

- Name
- \u006erflu5
- _Identifier
- \u005FIdentifier

列表中的最后两项是相同且可互换的（因为 `005f` 是下划线字符的 Unicode 代码），因此显然这些标识符不能在同一作用域中同时声明。请注意，虽然在语法上允许使用下划线字符作为标识符，但在大多数情况下不推荐这样做。这是因为它不遵循 Microsoft 编写的变量命名准则，以确保开发人员使用相同的约定，从而更容易阅读彼此的代码。

### 用法约定

在任何开发语言中，通常都会出现某些传统的编程风格。这些风格不是语言本身的一部分，而是约定——例如，变量如何命名，或某些类、方法或函数如何使用。如果使用一种语言的大多数开发人员遵循相同的约定，那么不同的开发人员就更容易理解彼此的代码——这反过来通常有助于程序的可维护性。然而，约定取决于语言和环境。例如，在 Windows 平台上编程的 C++ 开发人员传统上使用前缀 `psz` 或 `lpsz` 来表示字符串——char *`pszResult`; char *`lpszMessage`——但在 Unix 机器上，更常见的是不使用任何此类前缀：char *`Result`; char *`Message`;。

你会从本书的示例代码中注意到，C# 的约定是不带前缀命名变量：`string Result; string Message;`

> 注意 变量名称前加上表示数据类型的字母的约定被称为匈牙利命名法。这意味着阅读代码的其他开发人员可以立即从变量名称中得知变量表示什么数据类型。在智能编辑器和 IntelliSense 的今天，匈牙利命名法被广泛认为是多余的。

与许多语言的用法约定随着语言的使用而自然演变不同，对于 C# 和整个 .NET Framework，Microsoft 编写了非常全面的用法准则，详细内容载于 .NET/C# MSDN 文档中。这意味着，从一开始，.NET 程序在开发人员能够理解代码方面就具有很高的互操作性。这些准则

