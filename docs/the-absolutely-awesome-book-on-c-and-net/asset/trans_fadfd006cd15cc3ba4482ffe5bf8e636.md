
不会自行分配和释放内存。垃圾回收器会自动从内存中释放所有未使用的对象。

- 线程管理允许应用程序使用多个线程来提高其可扩展性和性能。

- 异常处理提供了抛出异常所需的结构，以及在应用程序中分层处理异常所需的结构。

- 通用类型系统（CTS）是使用不同编程语言开发并编译为相同 IL 代码的组件之间实现互操作性的基础。

框架类库是有效构建 .NET 应用程序的工具集。其核心是基类库（BCL）——一组用于常见操作的低级类，例如数学、字符串操作、I/O 操作等。在它之上是其他框架，专门用于构建不同类型的应用程序：用于桌面应用程序的 Windows Forms 和 Windows Presentation Foundation（WPF），用于构建 Web 应用程序的 ASP.NET Web Forms 和 ASP.NET MVC，用于构建 Web 服务的 Windows Communication Foundation（WCF）和 ASP.NET Web API 等。

自 1.0 版本以来，公共语言运行时发布了三次更新（1.1、2.0 和 4.0），同时还发布了若干 .NET 框架更新（3.0、3.5、4.5……），这些更新没有自己的 CLR 版本，主要扩展和更新了框架类库。

.NET Core 是 .NET 框架的完整重新实现。Microsoft 在设计它时，与 .NET 框架相比有若干差异：

- 与仅为 Windows 操作系统构建的 .NET 框架不同，.NET Core CLR 是跨平台的，提供适用于 Windows、Linux 和 macOS 的实现。

- 它完全开源，采用 MIT 和 Apache 2 许可证。它在公开环境中开发，并接受外部贡献。这使它有潜力在未来支持更多操作系统和 CPU 架构。

- .NET 框架只能作为操作系统的组件安装，一台机器上只允许存在两个 .NET 框架版本（一个用于 CLR 2.0，一个用于 CLR 4.0）。对任何版本的更新都会影响所有已安装的 .NET 应用程序。另一方面，.NET Core 可以作为应用程序本身的一部分进行部署。这允许不同版本的 .NET Core 并排安装，使应用程序即使在运行时为其他应用程序更新后，仍能继续在相同版本的运行时上运行。

- .NET Core 的开发工具不与 Visual Studio 紧密绑定。所有操作都可以使用命令行工具执行。这使其他编辑器和集成开发环境（IDE）更容易为 .NET Core 开发提供某种程度的支持，也让开发者能够根据自己的需求和偏好，更好地控制开发过程中不同步骤的自动化。

- 运行时的性能特性受到大量关注。在微服务和容器的时代，小体积和快速启动时间比过去重要得多。出色的性能是 .NET Core 与 Node.js 或 Django 等其他框架竞争的前提。

尽管 .NET 框架公共语言运行时（CLR）与 .NET Core CLR 之间的程序集格式兼容，但 .NET Framework 应用程序仍然不能简单地直接在 .NET Core 下运行。不仅入口程序集需要重新编译以面向不同的运行时，类库也存在差异。

.NET Core 仅包含 .NET 框架的框架类库的一个子集。尽管类库大小在 .NET Core 2.0 中增加了一倍多，但它仍然主要仅限于 BCL。

.NET Core 仅包含数量非常有限的应用程序框架：

- ASP.NET Core 是 .NET 框架中 ASP.NET MVC 和 ASP.NET Web API 的重新实现。尽管基本概念仍然相同，但现有应用程序不能简单地迁移到新框架。它们需要重写。ASP.NET Core 也可用于 .NET 框架，因此使用它编写的应用程序理论上可以在任一运行时上运行。

- 目前唯一其他受支持的应用程序类型是控制台应用程序。旧的 .NET 框架控制台应用程序只要没有其他在 .NET Core 中不可用的依赖项，就可以无需更改地重新编译为 .NET Core。

- 当 .NET Core 3.0 于 2019 年发布时，将增加对基于 Windows Forms 或 Windows Presentation Foundation（WPF）的 Windows 桌面应用程序的支持。两种应用程序模型都将支持承载通用 Windows 平台（UWP）控件，包括现代浏览器和媒体播放器组件。所有三个 UI 框架的 .NET Core 实现都将开源，类似于 .NET Core 的其余部分。

| | .NET Framework | .NET Core |
|---|---|---|
| 支持的操作系统 | Windows | Windows、Linux、macOS |
| 许可证 | 闭源 | MIT、Apache 2 |
| 安装位置 | 系统范围 | 系统范围或作为应用程序的一部分 |
| 应用程序框架 | 控制台、ASP.NET Web Forms、ASP.NET MVC、WinForms、WPF、WCF…… | 控制台、ASP.NET Core（以及 v3.0+ 中 Windows 上的 WinForms、WPF） |

表 1：.NET 框架与 .NET Core 之间的差异

因此，.NET Core 的当前状态使其适合使用 ASP.NET Core 编写新的 Web 应用程序和 REST 服务。除非它们有非常特定的依赖项，这些依赖项在 .NET Core 中仍不受支持且无法移入独立服务，否则迁移到 .NET Core 的好处将是更好的性能，以及能够在 Windows 以外的操作系统上运行应用程序的能力。

控制台应用程序可能也是如此。但对于任何其他类型的桌面应用程序而言，.NET 框架仍然是唯一可用的选择。至少，在 .NET Core 3.0 发布之前是这样。

## 3

### Q3. 什么是 .NET Standard，它为什么对我很重要？

自 2002 年 .NET 框架首次发布以来，.NET 生态系统随着许多替代 .NET 运行时而扩展：.NET Core、通用 Windows 平台（UWP）、Xamarin、Unity 游戏引擎等。尽管这些运行时彼此相似，但它们的基类库（BCL）之间存在一些差异，这使得在不同运行时目标的项目之间共享代码变得困难。

Microsoft 解决此问题的第一次尝试是可移植类库（PCL），它允许构建无需重新编译即可用于多个运行时的程序集。可移植类库要求在创建库时选择目标运行时，并基于该选择计算可用 API 的交集。

随着运行时数量和不同版本的增加，这种方法变得越来越难以管理。因此，Microsoft 引入了 .NET Standard 作为更轻松的跨平台开发的替代方案。.NET Standard 采用相反的方法来确定可用的 API 集合。它不是根据目标运行时来计算这些 API，而是明确指定兼容运行时必须支持的 API。定义了多个不同版本的 .NET Standard，每个版本支持的 API 数量都在增加。

现在，任何类库作者都可以选择 .NET Standard 版本来作为其库的目标。面向特定 .NET Standard 版本的库将在任何实现该标准版本的平台工作。如果平台更新为支持更高版本的 .NET Standard，或者发布了新平台，所有面向新支持的 .NET Standard 版本的现有库都将自动与之兼容，其各自作者无需进行任何更改。

现有运行时的不同版本支持不同版本的 .NET Standard。

| 目标平台 | 1.0 | 1.1 | 1.2 | 1.3 | 1.4 | 1.5 | 1.6 | 2.0 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| .NET Core | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 1.0 | 2.0 |
| .NET Framework | 4.5 | 4.5 | 4.5.1 | 4.6 | 4.6.1 | 4.6.1 | 4.6.1 | 4.6.1 |
| Mono | 4.6 | 4.6 | 4.6 | 4.6 | 4.6 | 4.6 | 4.6 | 5.4 |
| Xamarin.iOS | 10.0 | 10.0 | 10.0 | 10.0 | 10.0 | 10.0 | 10.0 | 10.14 |
| Xamarin.Mac | 3.0 | 3.0 | 3.0 | 3.0 | 3.0 | 3.0 | 3.0 | 3.8 |
| Xamarin.Android | 7.0 | 7.0 | 7.0 | 7.0 | 7.0 | 7.0 | 7.0 | 8.0 |
| UWP | 10.0 | 10.0 | 10.0 | 10.0 | 10.0 | 10.0.16299 | 10.0.16299 | 10.0.16299 |
| Windows Store | 8.0 | 8.0 | 8.1 | | | | | |
| Windows Phone | 8.1 | 8.1 | 8.1 | | | | | |
| Windows Phone Silverlight | 8.0 | | | | | | | |

表 1：不同 .NET Standard 版本支持的运行时（UWP 10.0.16299 版本作为 2017 年 10 月 Windows 10 Fall Creators Update 的一部分发布）

从表格中可能不明显的是 .NET Standard 1.x 与 .NET Standard 2.0 之间的巨大差异。

与 .NET Standard 1.6 相比，.NET Standard 2.0 包含超过 20,000 个额外的 API。这些 API 已经是 .NET 框架的一部分，但此前一直缺失于 .NET Standard 中。

由于 .NET Standard 专注于跨平台兼容性，它仍然不包含所有 .NET 框架 API，而且永远不会包含。设计上，它排除了所有应用程序模型 API，例如 WPF、Windows Forms、ASP.NET 等。它还排除了 .NET 框架中包含的所有 Windows 特定 API，例如用于处理注册表和事件日志的 API。大多数不属于
