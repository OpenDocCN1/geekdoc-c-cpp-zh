

指令可用于恢复匹配。你也可以使用语法 #line default 将行恢复为默认行编号：

```
#line 164 "Core.cs" // We happen to know this is line 164 in the file
// Core.cs, before the intermediate
// package mangles it.
```

```
// later on
#line default // restores default line numbering
```

## #pragma

#pragma 指令可以抑制或恢复特定的编译器警告。与命令行选项不同，#pragma 指令可以在类或方法级别实现，从而可以精细控制抑制哪些警告以及何时抑制。以下示例禁用“未使用的字段”警告，然后在 MyClass 类编译后恢复它：

```
#pragma warning disable 169
public class MyClass
{
    int neverUsedField;
}
#pragma warning restore 169
```

# C# 编程指南

本章的最后一部分提供了编写 C# 程序时需要牢记的指南。

## 标识符规则

本节将探讨关于可以为变量、类、方法等使用什么名称的规则。请注意，本节中提出的规则不仅仅是指南：它们由 C# 编译器强制执行。

标识符是你为变量、用户定义的类型（如类和结构体）以及这些类型的成员所指定的名称。标识符区分大小写，因此，例如，名为 interestRate 和 InterestRate 的变量会被识别为不同的变量。以下是确定可以在 C# 中使用哪些标识符的几条规则：

- 必须以字母或下划线开头，尽管可以包含数字字符。
- 不能使用 C# 关键字作为标识符。

下表列出了 C# 保留关键字。

| abstract | event | new | struct |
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
| default | interface | sealed | volatile |
| delegate | internal | short | void |
| do | is | sizeof | while |
| double | lock | stackalloc | |
| else | long | static | |
| enum | namespace | string | |

如果你需要将其中一个词用作标识符（例如，如果你正在访问用其他语言编写的类），可以在标识符前加上 @ 符号，以向编译器指示后面的内容应被视为标识符，而不是 C# 关键字（因此 `abstract` 不是有效的标识符，但 `@abstract` 是）。

最后，标识符还可以包含 Unicode 字符，使用语法 \uXXXX 指定，其中 XXXX 是 Unicode 字符的四位十六进制代码。以下是一些有效标识符的示例：

- Name
- \berflu§
- _Identifier
- \u005fIdentifier

列表中的最后两项是相同且可互换的（因为 005F 是下划线字符的 Unicode 代码），因此显然这些标识符不能在同一作用域中同时声明。请注意，虽然在语法上允许在标识符中使用下划线字符，但在大多数情况下不建议这样做。这是因为它不遵循 Microsoft 编写的变量命名指南，以确保开发人员使用相同的约定，从而更容易阅读彼此的代码。

## 用法约定

在任何开发语言中，通常都会出现某些传统的编程风格。这些风格本身并不是语言的一部分，而是关于如何命名变量或如何使用某些类、方法或函数的约定。如果使用该语言的大多数开发人员遵循相同的约定，那么不同开发人员之间就更容易理解彼此的代码——这反过来通常有助于程序的可维护性。然而，约定确实取决于语言和环境。例如，在 Windows 平台上编程的 C++ 开发人员传统上使用前缀 `psz` 或 `lpsz` 来表示字符串——char *`pszResult`；char *`lpszMessage`——但在 Unix 机器上，更常见的是不使用任何此类前缀：char *Result；char *Message。

你会注意到，本书中的示例代码中，C# 的约定是不带前缀命名变量：string Result；string Message。

> > 变量名称前加上表示数据类型的字母的约定称为匈牙利命名法。这意味着阅读代码的其他开发人员可以立即从变量名称中得知变量表示的数据类型。在智能编辑器和 IntelliSense 的今天，匈牙利命名法被广泛认为是多余的。

然而，对于许多语言来说，用法约定只是随着语言的使用而自然演变的，但对于 C# 和整个 .NET Framework，Microsoft 编写了非常全面的用法指南，详细内容载于 .NET/MSDN 文档中。这意味着，从一开始，.NET 程序在开发人员能够理解代码方面将具有高度的互操作性。这些指南也受益于面向对象编程大约 20 年的回顾经验。根据相关新闻组的判断，这些指南经过了深思熟虑，并在开发者社区中受到欢迎。因此，这些指南非常值得遵循。

然而，应当注意的是，指南与语言规范不同。你应尽量遵循指南。尽管如此，如果你有充分的理由不遵循，也不会遇到问题——例如，你不会因为不遵循这些指南而得到编译错误。一般规则是，如果你不遵循用法指南，必须有令人信服的理由。偏离指南应该是一个积极的决定，而不仅仅是懒得去做。另外，如果你将指南与本书其余部分中的示例进行比较，你会注意到在众多示例中，我们选择不遵循约定。这通常是因为约定是为比我们的示例大得多的程序设计的，虽然它们在编写完整软件包时很棒，但对于小型 20 行独立程序来说并不太合适。在许多情况下，遵循约定会使我们的示例更难而非更容易遵循。

良好编程风格的完整指南非常广泛。本节仅限于描述一些更重要的指南，以及最可能让你感到惊讶的指南。如果你想绝对确定你的代码完全遵循用法指南，则需要参考 MSDN 文档。

## 命名约定

使程序易于理解的一个重要方面是你如何命名项目——这包括命名变量、方法、类、枚举和命名空间。

直觉上很明显，你的名称应该反映项目的目的，并且不应与其他名称冲突。.NET Framework 的一般哲学也是，变量的名称应该反映该变量实例的目的，而不是数据类型。例如，`height` 是变量的好名称，而 `integerValue` 则不是。然而，你可能会觉得这个原则是一个难以实现的理想。特别是在处理控件时，在大多数情况下，你可能会更愿意使用 `confirmationDialog` 和 `chooseEmployeeListBox` 这样的变量名，它们确实在名称中指示了数据类型。

以下各节将探讨在选择名称时需要考虑的一些事项。

## 名称的大小写

在许多情况下，你应该对名称使用 Pascal 大小写。Pascal 大小写意味着名称中每个单词的首字母大写：`EmployeeSalary`、`ConfirmationDialog`、`PlainTextEncoding`。你会注意到，基类中基本上所有命名空间、类和成员的名称都遵循 Pascal 大小写。特别是，不鼓励使用下划线字符连接单词的约定。因此，你应该尽量不要使用 `employee_salary` 这样的名称。在其他语言中，使用全大写表示常量名称也很常见。在 C# 中不建议这样做，因为这样的名称更难阅读——约定是始终使用 Pascal 大小写：

```
const int MaximumLength;
```

