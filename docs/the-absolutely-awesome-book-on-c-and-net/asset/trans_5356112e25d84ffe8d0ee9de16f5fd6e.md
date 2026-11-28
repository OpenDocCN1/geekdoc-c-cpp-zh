
## 第一部分
### .NET 与公共语言运行时（CLR）

### Q1. 我可以使用 .NET 框架为哪些平台开发应用程序？

2002 年微软发布第一版 .NET 框架时，在其上开发的应用程序只能运行在安装了 .NET Framework 的 Windows 计算机上。直到今天，这一点仍未改变。使用完整 .NET 框架开发的应用程序仍然只能运行在 Windows 上。

然而，自那以后，微软发布了许多新的 .NET 实现，这些实现也面向其他平台，同时仍然允许使用 C# 进行开发，并提供非常相似的基类库。

第一个这样的替代 .NET 实现是 Silverlight，于 2007 年发布。

Silverlight 是适用于 Windows 和 macOS 浏览器的浏览器插件，类似于 Adobe Flash Player。开发人员可以使用 XAML 设计用户界面，就像 WPF 桌面应用程序一样。2008 年发布的第 2 版中，Silverlight 还包含了 .NET 框架类库的一个子集。这使得经验丰富的 .NET 开发人员可以轻松使用它来开发跨平台富互联网应用程序。然而，随着基于 HTML 和 JavaScript 的应用程序取代浏览器插件，其受欢迎程度下降。它的最后一个主要版本是 2011 年发布的 Silverlight 5。如今，Silverlight 应用程序仍然只在 Windows 上的 Internet Explorer 中受支持。

2010 年 Windows Phone 7 发布时，微软发布了一个基于 Silverlight 的新 .NET 实现。同样，使用 XAML 设计用户界面，并且该版本包含了 .NET 框架类库的一个子集。最终结果与 Silverlight 的相似度高于与完整 .NET 框架的相似度。Windows Phone Silverlight（现在如此称呼）是开发 Windows Phone 应用程序的主要框架，适用于 Windows Phone 8 及之前版本。在其上开发的应用程序仍然可以在最新版本的 Windows Phone 上运行，即 Windows 10 Mobile Fall Creators Update，但它们无法使用操作系统的新功能。

2012 年，Windows 8 引入了 Windows Runtime（简称 WinRT）——一套用于 Windows 应用程序的新 API，包括一个基于 XAML 的 UI 框架。从 C# 使用它时，也可以使用完整 .NET 框架类库的一个子集。用 WinRT 编写的应用程序可以运行在 Windows 8 或更高版本、Windows Phone 8.1、Windows 10 Mobile 上，以及现已停止支持的用于 ARM 设备的 Windows RT 操作系统上。即使在台式计算机上，它们也在沙盒环境中运行，限制了对文件系统的直接访问以及与其他应用程序的通信。它们通过 Microsoft Store（以前名为 Windows Store）分发，并且在发布之前需要经过审批流程。这个开发平台的当前名称是 Windows Store。

WinRT 的下一个版本被命名为通用 Windows 平台（UWP），并于 2015 年与 Windows 10 一起发布。在其上编写应用程序可以运行在更多平台上：Windows 10、Windows 10 Mobile、Windows 10 IoT Core（面向 Raspberry Pi 2 或 3 及类似设备）、Windows 10 Holographic（运行在 Microsoft HoloLens 和其他混合现实头显上）以及 Xbox One。UWP 基于 WinRT，支持越来越多的 .NET 类库子集，并支持使用 XAML 进行用户界面设计。应用程序仍然在沙盒中运行，并通过 Microsoft Store 分发。

微软最新的 .NET 实现是 .NET Core，首次发布于 2016 年。

.NET Core 是完整 .NET 框架的开源重新实现，可用于 Windows、macOS 和 Linux。它提供 .NET 类库的一个子集，该子集在 2017 年 .NET Core 2.0 版发布后大幅增长。它支持为所有受支持的操作系统开发控制台应用程序和基于 ASP.NET Core 的 Web 应用程序。.NET Core 3.0 版（计划于 2019 年发布）将增加对基于 Windows Forms 和 WPF 的 Windows 桌面应用程序的支持。Entity Framework 6.0 也将在 .NET Core 3.0 中受支持。

独立于微软，程序员 Miguel de Icaza（现在是微软的杰出工程师）为 Linux 开发了一个名为 Mono 的 .NET 框架开源实现。自 2004 年第 1 版发布以来，它一直在持续演进。如今，它支持 .NET 类库的一个较大部分，包括用于桌面应用程序开发的 Windows Forms 和用于 Web 应用程序开发的 ASP.NET。它运行在许多操作系统上，包括 Linux、macOS、Sun Solaris、BSD、Windows，甚至游戏主机，例如 Sony PlayStation 4 和 Xbox One。早期版本的 Mono 还提供对 Nintendo Wii 和 Sony PlayStation 3 的支持。Mono 中对游戏主机支持的一个重要补充是 MonoGame，它是被放弃的 Microsoft XNA Framework 游戏开发框架的开源重新实现，最初支持 Windows、Windows Phone 和 Xbox 360。借助 Mono，MonoGame 游戏现在可以运行在大多数计算机和操作系统上。

Xamarin 是一个基于 Mono 的 .NET 实现，支持为 iOS、Android 和 macOS 开发。它由 Miguel de Icaza 的同名公司开发。微软于 2016 年收购了 Xamarin。其开发模式基于 .NET 类库的一个子集，并结合了调用每个受支持平台原生 API 的能力。此外，Xamarin.Forms 是一个基于 XAML 的用户界面框架，可用于为 iOS、Android 和 Windows Mobile 应用程序开发通用用户界面。

Mono 也用于 Unity 3D，这是一个跨平台游戏开发引擎，目前支持 25 多个不同平台，包括移动、桌面、游戏主机、虚拟现实和增强现实平台。尽管游戏开发主要利用专有的 Unity 3D 游戏引擎，但推荐的脚本语言是 C#，并利用 .NET 类库的一个子集。

最新的 .NET 运行时是 Tizen.NET。它由三星开发，运行在三星基于 Linux 的 Tizen 操作系统上，用于智能手机、智能电视、可穿戴设备和其他类型的设备。它基于 .NET Core，但也利用 Xamarin.Forms 作为用户界面框架。

| 运行时 | Windows | macOS | Linux | Windows Phone | iOS | Android | Tizen | 游戏主机 | Windows Holographic | 备注 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| .NET Framework | 是 | | | | | | | | | 任意应用程序模型（Web、桌面……） |
| Silverlight | 是 | 是 | | | | | | | | 浏览器插件 |
| WP Silverlight | | | | 是 | | | | | | | 沙盒化应用程序 |
| Windows Store | 8+ | | | 8.1+ | | | | | | | 沙盒化应用程序 |
| UWP | 10+ | | | 10+ | | | | Xbox One | 是 | 沙盒化应用程序 |
| .NET Core | 是 | 是 | 是 | | | | | | | 仅 Web 和控制台应用程序（以及 3.x+ 中的 Windows 桌面应用程序） |
| Mono | 是 | 是 | 是 | | | | 是 | | | .NET 框架子集 |
| Xamarin | 是 | 是 | | 是 | 是 | | | | | 访问原生 API |
| Unity 3D | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 是 | 游戏引擎 |
| TinyCLR.NET | | | | | | 是 | | | | 智能设备应用程序 |

考虑到所有列出的实现，如今 .NET 框架可用于为大多数仍在积极开发的平台和操作系统开发至少某些类型的应用程序。

### Q2. .NET Core 与 .NET 框架有何不同？

谈到 .NET 时，人们首先想到的是 .NET Framework。然而，自 2016 年 .NET Core 1.0 发布以来，我们需要更具体地区分 .NET 框架（也称为完整 .NET 框架）和新的 .NET Core。

为了理解两者之间的差异，我们首先需要检查 .NET 框架的两个主要部分：公共语言运行时（CLR）和框架类库（FCL）。

公共语言运行时是 .NET 框架的虚拟机部分，负责运行应用程序。它提供多项服务，使以下内容成为可能：

- 即时（JIT）编译器将打包为程序集的 .NET 应用程序二进制文件中的已编译 IL（中间语言）代码转换为当前运行所在 CPU 的机器代码。
- 垃圾回收器（GC）负责内存管理。.NET 应用程序需要
