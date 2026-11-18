

## 结论

C# 11 添加了一系列有用的功能，使代码更易于阅读、编写和执行。其中一项功能是结构体中非可空字段的自动默认属性，这使我们能够减少代码的冗余，并在未显式设置结构体对象的任何属性时防止代码意外抛出错误。

另一项有用的功能是泛型属性类。此功能允许我们轻松确定与属性关联的确切类型。我们不再需要将类型存储在属性类的某个成员中。这使我们的代码更简洁且更易于使用。

除此之外，C# 11 还提供了新的序列模式匹配。这是一个强大的功能，提供了多种方式来在条件逻辑中使用各种集合类型。该功能适用于任何集合类型，包括 Span 和 ReadOnlySpan。

C# 11 还大幅改进了字符串的使用方式。首先，现在可以在插值字符串中使用多行。这使我们能够以更易于阅读的方式格式化代码。其次，有一种新的字符串字面量，不需要程序员使用转义字符。并且这种新的字符串字面量可以与插值字符串配合使用，也可以不配合使用。

在即将到来的章节中，我们将介绍 .NET 7 中新添加的功能，包括其基础 SDK、命令行界面及其核心库。

## 要点回顾

- 自动默认属性确保结构体数据类型中的非可空属性始终被设置。
- 泛型属性类允许将任何任意类型插入属性中。
- 序列模式匹配支持对集合进行模式匹配。
- 多行插值字符串允许程序员在插值字符串中使用多行表达式。
- 新的字符串字面量允许构建不需要转义特殊字符的字符串字面量。

## 选择题

- 1. 什么使自动默认属性有用？
  - a. 代码冗余更少
  - b. 防止错误被意外抛出
  - c. 无需使用构造函数
  - d. 以上都是

- 2. 什么使泛型属性有用？
  - a. 更容易确定与其关联的类型
  - b. 无需在专用类成员中存储类型
  - c. 以上两者皆是
  - d. 以上都不是

- 3. 使用不带插值的原始字符串字面量时，需要转义哪些字符？
  - a. 花括号
  - b. 换行符
  - c. 双引号
  - d. 以上都不是

- 4. 使用带插值的原始字符串字面量时，需要转义哪些字符？
  - a. 花括号
  - b. 换行符
  - c. 双引号
  - d. 以上都不是

## 答案

- 1. d
- 2. c
- 3. d
- 4. a

## 关键术语

- 自动默认属性：如果未显式设置，则设置为其数据类型默认值的非可空属性。
- 泛型属性类：可以使用泛型语法并可与任何任意类型关联的属性类。
- 原始字符串字面量：由三个双引号字符序列包围的字符串字面量。此类字符串字面量内部的字符均不需要转义。

## 加入我们书籍的 Discord 空间

加入本书的 Discord 工作区，获取最新动态、优惠、全球技术动态、新版本发布以及与作者的交流会议：

https://discord.bpbonline.com

![](img/265a42bff2d6586a2228a1507e329219_71_0.png)

## 第 3 章

## .NET 7 有哪些新功能？

## 简介

我们已经介绍了 C# 11 语言的核心变更。然而，.NET 7 平台不仅仅是 C#。平台本身还添加了一些令人兴奋的变更。

广义上讲，.NET 包含广泛的组件。这些组件包括构建工具、代码生成工具、代码分析工具、编译器等。但它还包括命令行界面 (CLI) 以及任何 .NET 兼容编程语言都可使用的各种核心库。

如您所见，.NET 平台是一个相当广泛的话题。本章旨在介绍其所有部分中引入的主要改进。

## 结构

在本章中，我们将讨论 .NET 7 的新功能，包括以下主题：

- SDK 和构建工具改进
- 系统和 Microsoft 库更新
- 可观测性改进
- .NET 7 的重大变更

## 目标

本章结束时，您将熟悉 .NET 平台第 7 版中新添加的功能。您还将了解哪些旧功能已被标记为弃用、移除或行为发生了变化。这样，您就可以将代码库迁移到 .NET 7，而不会破坏任何现有代码。

## 先决条件

要学习本章，您需要以下内容：

- 运行 Windows、MacOS 或 Linux 操作系统的计算机
- .NET 7 SDK
- 合适的 IDE 或代码编辑器
- 熟悉 C# 基础知识

如果您尚未安装上述列出的任何依赖项，请参阅第 1 章：熟悉 .NET 7 应用程序结构中提供的设置说明，该章节还回顾了 C# 基础知识。

## SDK 和构建工具改进

我们将从介绍 .NET 最基本的组件开始——即其 SDK 及其附带的构建工具。这也包括 CLI。

.NET 7 已进行了许多纯粹与性能相关的改进。但也有一些易于演示的功能性变更。而这正是我们现在要做的，从 CLI 改进开始。

## CLI 工具改进

.NET CLI 工具的一项重大改进是 dotnet --help 命令的输出。其输出比以前详细得多。执行此命令后得到的输出将类似于以下内容：

```
Usage: dotnet [runtime-options] [path-to-application] [arguments]
```

执行 .NET 应用程序。

```
runtime-options:
--additionalprobingpath <path> Path containing probing policy and assemblies to probe for.
--additional-deps <path> Path to additional deps.json file.
--depsfile Path to <application>.deps.json file.
--fx-version <version> Version of the installed Shared Framework to use to run the application.
--roll-forward <setting> Roll forward to framework version (LatestPatch, Minor, LatestMinor, Major, LatestMajor, Disable).
--runtimeconfig Path to <application>.runtimeconfig.json file.
```

path-to-application:
要执行的应用程序 .dll 文件的路径。

```
Usage: dotnet [sdk-options] [command] [command-options] [arguments]
```

执行 .NET SDK 命令。

```
sdk-options:
-d|--diagnostics Enable diagnostic output.
-h|--help Show command line help.
--info Display .NET information.
--list-runtimes Display the installed runtimes.
--list-sdks Display the installed SDKs.
--version Display .NET SDK version in use.
```

SDK 命令：

- add 向 .NET 项目添加包或引用。
- build 生成 .NET 项目。
- build-server 与生成启动的服务器进行交互。
- clean 清理 .NET 项目的生成输出。
- format 将样式偏好应用于项目或解决方案。
- help 显示命令行帮助。
- list 列出 .NET 项目的项目引用。
- msbuild 运行 Microsoft 生成引擎 (MSBuild) 命令。
- new 创建新的 .NET 项目或文件。
- nuget 提供其他 NuGet 命令。
- pack 创建 NuGet 包。
- publish 为部署发布 .NET 项目。
- remove 从 .NET 项目中移除包或引用。
- restore 还原 .NET 项目中指定的依赖项。
- run 生成并运行 .NET 项目输出。
- sdk 管理 .NET SDK 安装。
- sln 修改 Visual Studio 解决方案文件。
- store 将指定的程序集存储在运行时包存储中。
- test 使用 .NET 项目中指定的测试运行器运行单元测试。
- tool 安装或管理扩展 .NET 体验的工具。
- vstest 运行 Microsoft 测试引擎 (VSTest) 命令。
- workload 管理可选工作负载。

捆绑工具的其他命令：

- dev-certs 创建和管理开发证书。
- fsi 启动 F# 交互式 / 执行 F# 脚本。
- user-jwts 在开发中管理 JSON Web 令牌。
- user-secrets 管理开发用户机密。
- watch 启动文件监视器，在文件更改时运行命令。

运行 dotnet [command] --help 以获取有关命令的更多信息。

但这并非 .NET CLI 的唯一改进。还包括制表符补全功能。因此，在部分输入命令属性后按 Tab 键将为您补全该属性。这使 CLI 与其他 CLI 保持一致。

## NativeAOT 和启用库修剪

预先编译 (AOT) 是一种用于将代码编译为特定于特定平台的二进制文件的机制。应用程序与其运行的计算机之间不再有任何中间代码运行。该应用程序已预先编译为在具有特定操作系统和 CPU 架构的计算机上运行。因为运行时不需要解释任何中间代码，因此此类预编译应用程序的性能显著优于其 .NET 运行时对应物。而 NativeAOT 是 .NET 7 的一项功能，可在 .NET 上启用此类编译。

