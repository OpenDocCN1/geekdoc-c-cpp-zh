

docker-compose.yml 文件会自动创建。在 Docker Compose 版本号之后，services: 列出要构建的服务。服务名称 webappwithvs 需要与 CSPROJ 配置文件中定义的 <DockerServiceName> 元素的值匹配。CSPROJ 文件还列出了用于触发此项目的 Microsoft.Docker.Sdk。创建的镜像名称由 image 指定。你可以更改此镜像名称。镜像名称标记为 dev（用于 Debug 构建）和 latest（用于 Release 构建）（配置文件 WebAppWithVS/docker-compose/docker-compose.yml）：

```
version: '3'

services:
  webappwithvs:
    image: webappwithvs
    build:
      context: .
      dockerfile: WebAppWithVS/Dockerfile
```

使用调试和发布版本构建和运行项目现在会创建并运行名为 webappwithvs:dev 和 webappwithvs:latest 的镜像。虽然这已经是 Visual Studio 自动构建镜像的一项很棒的功能，但最棒的是，你可以在运行于 Windows 机器上的 Visual Studio 中设置断点、启动调试器，并调试运行于 Linux 上的 Docker 镜像——所有这些都在同一系统上！

## 摘要

本章探讨了 .NET 环境中最重要的编程工具之一：Visual Studio 2017。本章大部分内容探讨了该工具如何便于编写 C# 代码。

你已了解各种项目模板、解决方案资源管理器以及编辑器的各种功能。你还调试了代码。你已看到重构的实际应用，并了解了 Docker 的新集成。

本书的第一部分以本章结束。下一章将通过介绍库、程序集和 NuGet 包，开始深入探讨 .NET Standard 库。

## 第二部分

## .NET Core 和 Windows 运行时

- 第 19 章：库、程序集、包和 NuGet
- 第 20 章：依赖注入
- 第 21 章：任务和并行编程
- 第 22 章：文件和流
- 第 23 章：网络
- 第 24 章：安全性
- 第 25 章：ADO.NET 和事务
- 第 26 章：Entity Framework Core
- 第 27 章：本地化
- 第 28 章：测试
- 第 29 章：跟踪、日志和分析

## 库、程序集、包和 NuGet

### 本章内容

- 库、程序集、包之间的区别
- 创建库
- 使用 .NET Standard
- 使用共享项目
- 创建 NuGet 包

### 本章的 WROX.COM 代码下载

本章的 wrox.com 代码下载位于 www.wrox.com 的“下载代码”选项卡中。源代码也可在 https://github.com/ProfessionalCSharp/ProfessionalCSharp7 的 Libraries 目录中找到。

本章的代码分为以下几个主要示例：

- UsingLibs
- UsingLegacyLibs
- UsingASharedProject
- CreateNuGet

### 库的地狱

库使得在多个应用程序中重用代码成为可能。在 Windows 上，库有着悠久的历史，随着新技术的出现，架构指南也朝着不同的方向发展。在 .NET 出现之前，动态链接库（DLL）可以在不同的应用程序之间共享。这些 DLL 已安装在共享目录中。在同一系统上不可能拥有这些库的多个版本，但它们应该是向上兼容的。当然，情况并非总是如此。此外，还有应用程序安装的问题，这些安装未遵循指南，并用较旧的库替换了共享库。这就是 DLL 地狱。

.NET 尝试使用 *程序集* 来解决这个问题。程序集是可以共享的库。除了普通的 DLL 之外，程序集还包含关于库的可扩展元数据和版本号，并且可以在 *全局程序集缓存* 中并行安装多个版本。Microsoft 尝试修复版本问题，但这增加了另一层复杂性。

假设你的应用程序 X 使用库 A 和库 B（参见图 19-1）。应用程序 X 引用库 A 的版本 1.1 和库 B 的版本 1.0。问题是库 B 也引用库 A，但它引用的是不同的版本——版本 1.0。一个进程只能加载一个库的版本。库 A 的哪个版本会加载到进程中？如果先使用库 B，则版本 1.0 占优势。一旦应用程序 X 本身需要使用库 A，这就是一个大问题。

![](img/f39ef1cbdb002552be11a83e02969baf_610_0.png)

为避免此问题，你可以配置程序集重定向。你可以为应用程序 X 定义一个程序集重定向，以加载库 A 的版本 1.1。然后库 B 也需要使用库 A 的版本 1.1。如果库 A 是向上兼容的，这不应该是问题。

当然，兼容性并不总是存在，问题可能更复杂。组件发布者可以创建发布者策略，以在库本身中定义重定向。应用程序可以覆盖此重定向。这涉及大量复杂性，从而导致了程序集地狱。

> 注意 使用 .NET Core 时，不再像 .NET Framework 那样全局共享程序集。只有 .NET 运行时可以在不同的应用程序之间共享。

NuGet 包为库增加了另一层抽象。一个 NuGet 包可以包含一个或多个程序集的多个版本，以及其他内容，例如自动配置程序集重定向。

与其等待新的 .NET Framework 版本，不如通过 NuGet 包添加功能，这允许更快地更新包。NuGet 包是一种很好的分发载体。像 Entity Framework 这样的库已转向 NuGet，以实现比 .NET Framework 提供的更快更新。

然而，NuGet 存在一些问题。将 NuGet 包添加到项目中经常失败。NuGet 包可能与项目不兼容。当添加包成功时，可能会发生包对项目进行了一些错误配置的情况，例如错误的绑定重定向。这导致了 NuGet 包地狱的感觉。DLL 的问题已转移到不同的抽象层，并且确实有所不同。随着较新的 NuGet 版本和 NuGet 的进步，Microsoft 已尝试解决 NuGet 的问题。

.NET Core 架构的方向也发生了变化。使用 .NET Core 时，包已被拆分得更细。例如，在 .NET Framework 中，Console 类位于 mscorlib 程序集中，这是每个 .NET Framework 应用程序都需要的程序集。当然，并非每个 .NET 应用程序都需要 Console 类。在 .NET Core 1.0 中，存在一个名为 System.Console 的独立包，它包含 Console 类和一些相关类。目标是使更新和选择真正需要的包变得容易。在 .NET Core 1.0 的某些 Beta 版本中，项目文件包含大量包列表，这并没有让开发变得更容易。就在 .NET Core 1.0 发布之前，Microsoft 引入了元包（或引用包）。元包不包含代码，而是包含其他包的列表。

.NET Core 2.0 包含另一项简化。当你使用 .NET Core 1.1 创建“Hello, World!”控制台应用程序时，生成的 project.asset.json 文件大小为 313 KB。此文件（在 obj 目录中）显示依赖项树。使用 .NET Core 2.0 时，由于包更大且引用更少，文件大小减小到了 33 KB。

本章详细介绍了程序集和 NuGet 包，解释了如何使用 .NET Standard 库共享代码，还解释了与 Windows 运行时组件的区别。

### 程序集

程序集是包含附加元数据的库或可执行文件。使用 .NET Core 时，包含 Main 方法的应用程序被创建为扩展名为 .dll 的库。此 DLL 需要一个托管进程来加载该库，你可以使用 dotnet run，或者直接从运行时环境使用 dotnet 来完成。使用 .NET Core 创建独立应用程序时，会为每个平台创建不同的可执行文件来加载库。

让我们来看看在 ConsoleApp 目录中使用以下命令创建的一个简单的“Hello, World!”控制台应用程序：

```
dotnet new console
```

构建应用程序后，DLL 可以在 bin\debug\netcoreapp2.0 目录中找到。netcoreapp2.0 目录取决于 csproj 项目文件中列出的目标框架。

可以使用 ildasm.exe（IL 反汇编器）命令行实用程序读取程序集信息。Ildasm.exe 显示程序集的类型及其成员，并附带附加元数据，如图 19-2 所示。

![](img/f39ef1cbdb002552be11a83e02969baf_611_0.png)

图 19-2

单击 MANIFEST（参见图 19-2），将打开程序集的元数据信息，如图 19-3 所示。名为 ConsoleApp 的程序集引用了 System.Runtime 和 System.Console 程序集。你还可以看到几个已配置的程序集

