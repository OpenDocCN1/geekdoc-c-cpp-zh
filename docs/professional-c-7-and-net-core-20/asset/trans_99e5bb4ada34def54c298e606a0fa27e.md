

| NAMESPACE | DESCRIPTION |
|---|---|
| Windows.Services.Maps | 此命名空间包含用于位置服务和路由的类。 |
| Windows.Storage | 使用 Windows.Storage 及其子命名空间，可以访问文件和目录，以及使用流和压缩。 |
| Windows.System | Windows.System 命名空间及其子命名空间提供关于系统和用户的信息，但它们还提供一个用于启动其他应用的启动器。 |
| Windows.UI.Xaml | 在此命名空间中，您可以找到大量用于用户界面的类型。 |

## 使用 .NET Core CLI

在本书的许多章节中，您不需要 Visual Studio；可以使用任何编辑器和命令行。对于创建和编译应用程序，可以使用 .NET Core 命令行界面 (CLI)。让我们来看看如何设置系统以及如何使用此工具。

### 设置环境

如果您已安装带有最新更新的 Visual Studio 2017，可以立即开始使用 CLI 工具。如前所述，您可以在没有 Visual Studio 2017 的情况下设置系统。您也可以在 Linux 和 OS X 上使用大多数示例。要下载适用于您环境的应用程序，只需访问 https://dot.net 并单击“开始使用”按钮。从那里，您可以下载适用于 Windows、Linux 和 macOS 的 .NET SDK。

对于 Windows，您可以下载安装 SDK 的可执行文件。对于 Linux，您需要选择 Linux 发行版以获取相应的命令：

- 对于 Red Hat 和 CentOS，使用 yum 安装 .NET SDK。
- 对于 Ubuntu 和 Debian，使用 apt-get。
- 对于 Fedora，使用 dnf install。
- 对于 SLES/openSUSE，使用 zypper install。
- 要在 Mac 上安装 .NET SDK，可以下载 .pkg 文件。

在 Windows 上，不同版本的 .NET Core 运行时以及 NuGet 包被安装在用户配置文件中。使用 .NET 时，此文件夹的大小会增加。随着时间的推移，当您创建多个项目时，NuGet 包不再存储在项目本身中；它们存储在此用户特定的文件夹中。这样做的优点是，您不需要为每个不同的项目下载 NuGet 包。下载该 NuGet 包后，它就位于您的系统上。就像不同版本的 NuGet 包和运行时可用一样，所有不同的版本都存储在此文件夹中。不时检查此文件夹并删除不再需要的旧版本可能很有趣。

安装 .NET Core CLI 工具后，您将拥有 dotnet 工具作为启动所有这些工具的入口点。只需启动 dotnet --help 即可查看 dotnet 工具的所有不同选项。许多选项都有简写表示法。要获取帮助，可以键入

```
> dotnet -h
```

### 创建应用程序

dotnet 工具提供了一种简单的方法来创建“Hello World!”应用程序。只需输入此命令：

```
dotnet new console --output HelloWorld
```

此命令会创建一个新的 HelloWorld 目录，并添加源代码文件 Program.cs 和项目文件 HelloWorld.csproj。从 .NET Core 2.0 开始，此命令还包含 dotnet restore，其中会下载所有 NuGet 包。要查看应用程序使用的依赖项和库版本列表，可以检查 obj 子目录中的 project.assets.json 文件。如果不使用 --output 选项（或其简写 -o），文件将生成在当前目录中。

生成的源代码如下代码片段所示（代码文件 HelloWorld/Program.cs）：

```
using System;

namespace HelloWorld
{
    class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine("Hello World!");
        }
    }
}
```

自 20 世纪 70 年代 Brian Kernighan 和 Dennis Ritchie 编写《C 程序设计语言》一书以来，使用“Hello World!”应用程序开始学习编程语言一直是一种传统。使用 .NET Core CLI，此程序会自动生成。

让我们深入了解此程序的语法。Main 方法是 .NET 应用程序的入口点。CLR 在启动时调用静态 Main 方法。Main 方法需要放在一个类中。在这里，该类名为 Program，但您可以将其命名为任何名称。

Console.WriteLine 调用 Console 类的 WriteLine 方法。可以在 System 命名空间中找到 Console 类。您不需要编写 System.Console.WriteLine 来调用此方法；System 命名空间通过源文件顶部的 using 声明打开。

编写源代码后，需要编译代码才能运行它。

创建的项目配置文件名为 HelloWorld.csproj。与较旧的 csproj 文件相比，新项目文件已减少到几行并带有多个默认值：

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp2.0</TargetFramework>
  </PropertyGroup>
</Project>
```

使用项目文件时，OutputType 定义输出类型。对于控制台应用程序，这是 Exe。TargetFramework 指定用于生成应用程序的框架和版本。对于示例项目，应用程序使用 .NET Core 2.0 生成。您可以将此元素更改为 TargetFramework 并指定多个框架，例如 netcoreapp2.0;net47，以同时针对 .NET Framework 4.7 和 .NET Core 2.0 生成应用程序（项目文件 HelloWorld/HelloWorld.csproj）：

```
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>netcoreapp2.0;net47</TargetFramework>
  </PropertyGroup>
</Project>
```

Sdk 属性指定项目使用的 SDK。Microsoft 提供两个主要 SDK：用于控制台应用程序的 Microsoft.NET.Sdk，以及用于 ASP.NET Core Web 应用程序的 Microsoft.NET.Sdk.Web。

您不需要将源文件添加到项目中。同一目录及子目录中带有 .cs 扩展名的文件会自动添加以进行编译。带有 .resx 扩展名的资源文件会自动添加以嵌入资源。您可以更改默认行为并显式排除/包含文件。

您也不需要添加 .NET Core 包。通过指定目标框架 netcoreapp2.0，将自动包含引用许多其他包的元包 Microsoft.NETCore.App。

### 生成应用程序

要生成应用程序，需要将当前目录更改为应用程序目录并启动 dotnet build。针对 .NET Core 2.0 和 .NET Framework 4.7 进行编译时，您将看到类似以下的输出：

```
> dotnet build
Microsoft (R) Build Engine version 15.5.179.7964 for .NET Core
Copyright (C) Microsoft Corporation. All rights reserved.

  Restore completed in 19.8 ms for C:\procsharp\intro\HelloWorld\HelloWorld.csproj.
  HelloWorld -> C:\procsharp\intro\HelloWorld\bin\Debug\net47\HelloWorld.exe
  HelloWorld -> C:\procsharp\intro\HelloWorld\bin\Debug\netcoreapp2.0\HelloWorld.dll

Build succeeded.
    0 Warning(s)
    0 Error(s)

Time Elapsed 00:00:01.58
```

> 注意 dotnet new 和 dotnet build 命令现在包含还原 NuGet 包。您也可以使用 dotnet restore 显式还原 NuGet 包。

由于编译过程，您会在 bin\debug\netcoreapp2.0\net47 文件夹中找到包含 Program 类 IL 代码的程序集。如果将 .NET Core 的生成与 .NET 4.7 进行比较，您会发现带有 IL 代码的 DLL 用于 .NET Core，以及带有 IL 代码的 EXE 用于 .NET 4.7。为 .NET Core 生成的程序集依赖于 System.Console 程序集，而 .NET 4.7 程序集在 mscorlib 程序集中找到 Console 类。

要生成发布代码，需要指定选项 --Configuration Release（简写 -c Release）：

```
> dotnet build --configuration Release
```

以下章节中的一些代码示例使用 C# 7.1 或 C# 7.2 提供的功能。默认情况下，使用的编译器最新主版本是 C# 7.0。要启用较新版本的 C#，需要在项目文件中指定此设置，如以下项目文件部分所示。在此，配置了 C# 编译器的最新版本。

```
<PropertyGroup>
  <LangVersion>latest</LangVersion>
</PropertyGroup>
```

### 运行应用程序

要运行应用程序，可以使用 dotnet run 命令

```
> dotnet run
```

