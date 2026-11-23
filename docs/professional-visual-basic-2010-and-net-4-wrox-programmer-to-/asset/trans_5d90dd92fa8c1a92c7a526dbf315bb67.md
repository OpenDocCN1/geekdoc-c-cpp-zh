

## SUMMARY

应用程序必须部署后才有用。单个应用程序应如何部署，高度取决于具体情况。在选择合适的策略时，必须考虑应用程序的地理分布、复杂性以及更新频率等因素。

部署的主要可能性如下：

- XCOPY 部署
- 通过 Windows Installer 进行安装
- 无触摸部署
- ClickOnce 部署
- IIS Web 部署工具（有时称为一键部署）
- 使用其他技术进行部署，例如 InstallShield 或您自己编写的自定义部署程序

本章已介绍了上述前五种方式，并讨论了它们的适用性。了解所有这些选项将有助于您为单个应用程序的部署做出适当的决策。

另一方面，例如，如果您要部署一个简单的实用程序，可能只需通过复制文件来安装它。另一方面，依赖大量基于 COM 的组件的复杂独立应用程序通常会使用 Windows Installer 技术。依赖 Web 服务获取数据的应用程序通常最适合使用 ClickOnce 部署。在安装过程中对安全性有特殊需求，或需要为多个用户安装一次应用程序的企业应用程序，可能更适合使用自定义部署技术。许多 Web 应用程序通常可以通过使用 IIS Web 部署工具进行发布来安装，但复杂的应用程序可能需要 Web 部署项目。

您还应了解，这些选项并非互斥。您可能有一个带有 COM 依赖项的应用程序，需要使用 .msi 文件进行初始安装，但通过 ClickOnce 获取应用程序的其余部分和未来更新。无论您的应用程序是什么，.NET 应用程序可用的大量应用程序部署技术意味着您应该能够找到适合您需求的选项或组合。

## Visual Basic 编译器

首次推出 .NET Framework 时，Visual Basic 开发者的一大便利是包含了一个独立的语言编译器。这意味着构建 Visual Basic 应用程序不再需要安装 Visual Studio .NET 2002 IDE。事实上，您可以从 Microsoft 网站免费获取 .NET Framework，然后使用诸如记事本之类的文本编辑器，非常简单地构建 Web 应用程序、类、模块等。随后，您可以使用 Visual Basic 编译器编译完成的文件。

Visual Basic 编译器随默认的 .NET Framework 安装一起提供。框架的每个版本都有一个新编译器。事实上，请注意，虽然 .NET 3.5 版的核心仍在 .NET Framework 2.0 上运行，但 .NET Framework 3.5 版包含适用于 Visual Basic 和 C# 语言的新编译器。同样，.NET Framework 4 版本也随附新编译器。.NET Framework 2.0 的编译器是 vbc.exe，位于 C:\WINDOWS\Microsoft.NET\Framework\v2.0.50727\vbc.exe

.NET Framework 4 的编译器也称为 vbc.exe，位于 C:\WINDOWS\Microsoft.NET\Framework\v4.0.xxxx\vbc.exe

请注意，在 64 位系统上，您实际上会在 C:\Windows\Microsoft.NET\Framework64\v4.0 下找到框架文件夹。此版本的编译器在 64 位内存空间中运行，但请记住，面向 .NET 4.0 仍然是 32 位应用程序。这种不匹配是部分原因，即如果您想在 Visual Studio 2010 中启用“编辑并继续”调试，则需要面向编译器的 x86 版本。

关于未来，微软在 2008 年专业开发者大会 (PDC) 上宣布，正在使用 .NET 重写语言编译器。目标是随着 V.Next（2010 之后的一个版本）的发布，语言编译器将拥有 64 位版本。就 Visual Basic 而言，下一版编译器将主要使用 Visual Basic 编写。

### VBC.EXE.CONFIG 文件

除了 vbc.exe 文件外，该目录中还有一个 vbc.exe.config 文件。此 XML 文件用于指定编译器应针对哪些 .NET Framework 版本构建应用程序。现在我们的应用程序可用的 .NET Framework 有三个版本，因此了解此配置文件的实际工作原理非常重要。

安装 .NET Framework 3.5 后，您会发现 vbc.exe.config 文件的结构如下：

```xml
<?xml version="1.0"?>
<configuration>
<startup>
<supportedRuntime version="v2.0.50727" safemode="true"/>
<requiredRuntime version="v2.0.50727" safemode="true"/>
</startup>
</configuration>
```

尽管您使用的是 .NET Framework 3.5，但可以看到编译器将代码编译为在框架的 2.0 版上运行。这对 .NET Framework 3.0 和 .NET Framework 3.5 都适用。这两个版本都利用了 .NET Framework 2.0 核心库。但是，使用 .NET Framework 4 时，此配置文件已更新为引用 version="v4.0"，并且默认修改为仅显示受支持的运行时。请注意，由于本附录在最终 RTM 版本发布前完成，因此最终出现的生成号已被 * 替换。

```xml
<?xml version="1.0"?>
<configuration>
<startup>
<supportedRuntime version="v4.0.*" />
</startup>
</configuration>
```

此 .config 文件 vbc.exe.config 基本上是一个典型的 .NET Framework 配置文件，包含默认的配置根元素。在 <configuration> 元素内，需要放置一个 <startup> 元素。这是 vbc.exe 配置文件中唯一可能的子元素。

在 <startup> 元素内，可以使用两个可能的元素：<supportedRuntime> 和 <requiredRuntime>。

<requiredRuntime> 元素仅在应用程序将在 .NET Framework 1.0（.NET Framework 的第一个版本）上运行时才实际需要。如果应用程序将从此版本运行，则按如下方式构建 vbc.exe.config 文件：

```xml
<?xml version="1.0"?>
<configuration>
<startup>
<requiredRuntime version="v1.0.3705" safemode="true"/>
</startup>
</configuration>
```

目前，使用三个不同版本的 .NET Framework 时，您可能希望使用 Visual Basic 编译器编译应用程序，以便它们明确面向多个框架版本。为此，可以使用 <supportedRuntime> 元素：

```xml
<?xml version="1.0"?>
<configuration>
<startup>
<supportedRuntime version="v2.0.50727" safemode="true"/>
<supportedRuntime version="v1.1.4322" safemode="true"/>
</startup>
</configuration>
```

此结构表明，应用程序应首先尝试在 .NET Framework 2.0.50727 版上运行；如果找不到此版本的 .NET Framework，则编译对象应使用的下一个首选框架版本是 1.1.4322 版。

使用此类结构时，需要在 XML 文件中按顺序排列框架版本，使您希望使用的最首选框架版本位于最上方，而最不首选的框架版本出现在节点列表的最后。

请记住，这与您在 Visual Studio 中选择面向 .NET Framework 版本时会自动为您执行的操作类似。如第 1 章所述，您可以选择让应用程序面向 .NET 2.0、.NET 3.0、.NET 3.5 或 .NET 4。为了在编译器层面利用此面向功能，您需要确保库引用与您打算支持的框架目标匹配。试图支持 .NET 2.0 同时引用 WPF 库之类的内容是行不通的。

<supportedRuntime> 元素适用于 .NET Framework 1.1 及更高版本。如果您打算使用 .NET Framework 1.0 版，则应使用 <requiredRuntime> 元素。

<supportedRuntime> 元素包含两个可能的属性：version 和 safeMode。这两个属性均为可选。version 属性允许您指定应用程序要运行的特定版本，而 safeMode 指定是否应搜索注册表以查找特定的框架版本。safeMode 属性采用布尔值，默认值为 false，表示不检查框架版本。

最后，请注意，要利用此设置，您需要针对这些不同的 .NET 版本测试应用程序。

### 编译的简单步骤

为了以最简单的方式展示 Visual Basic 编译器的工作原理，我们可以先了解如何编译单个类文件。

1. 创建名为 MyModule.vb 的模块文件。我们将保持模块简单，因为本示例旨在向您展示如何使用 vbc.exe 编译器编译项目：

```vbnet
Module Module1
    Sub Main()
        Console.WriteLine("Howdy there!")
        Console.ReadLine()
    End Sub
End Module
```

2. 文件就位后，即可使用 Visual Basic 编译器。如果计算机上安装了 Visual Studio，则可以打开 Visual Studio 命令提示符（位于“开始” ➤“所有程序” ➤“Microsoft Visual Studio 2010” ➤“Visual Studio 工具” ➤“Visual Studio 命令提示符 (2010)”。打开后，只需导航到文件位置，然后针对该文件运行编译器（即将展示）。

3. 在大多数情况下，您可能会在未安装 Visual Studio 的计算机上使用 Visual Basic 编译器。在这种情况下，一种选择是将 vbc.exe、vbc.exe.config 和 vbc.rsp 文件复制并粘贴到要编译的类文件所在的文件夹中。然后，可以通过从“开始”菜单选择“运行”并在文本框中键入 cmd 来打开命令提示符。另一种选择是将编译器添加到路径本身。方法是在命令提示符下键入以下内容：

```text
path %path%;C:\WINDOWS\Microsoft.NET\Framework\v4.0.*
```

现在，您可以正常进行编译，vbc.exe 编译器将从任何文件夹可用。您也可以从 Windows 文件夹进行编译，使用对要编译文件的显式引用。但是，不鼓励使用此选项，因为您可能会在 .NET Framework 文件夹层次结构中开始创建特定于项目的文件。

4. 打开命令提示符后，导航到包含需要编译的类文件的文件夹。从此位置，在命令提示符下键入以下命令：

```text
vbc.exe MyModule.vb
```

使用 Visual Basic 编译器可以以多种方式编译项目，但这是编译此模块的最简单方法。此命令编译 .vb 文件，以便您的应用程序可以使用它。运行上述命令会产生以下结果：

```text
C:\CoolStuff\vbc.exe MyModule.vb
Microsoft (R) Visual Basic Compiler version 10.0.*
Copyright (c) Microsoft Corporation. All rights reserved.
```

