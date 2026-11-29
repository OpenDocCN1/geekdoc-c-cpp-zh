

## 1.9 Microsoft 的 .NET

2000 年，Microsoft 宣布了其 .NET 计划 (www.microsoft.com/net)，这是一个关于在软件开发、工程、分发和使用中使用 Internet 和 Web 的广泛愿景。.NET 不强迫你使用单一编程语言，而是允许你使用任何 .NET 兼容语言（例如 C#、Visual Basic、Visual C++ 等）创建应用。该计划的一部分包括 Microsoft 的 ASP.NET 技术，用于构建基于 Web 的应用程序。

### 1.9.1 .NET Framework

.NET Framework 类库提供了许多功能，可帮助你快速轻松地构建大型 C# 应用程序。它包含数千个有价值的预构建类，这些类经过测试和调优以最大限度地提高性能。你将学习如何创建自己的类，但应尽可能重用 .NET Framework 类，以加快软件开发过程，同时提升所开发软件的质量和性能。

### 1.9.2 公共语言运行时

公共语言运行时 (CLR) 是 .NET Framework 的另一关键部分，用于执行 .NET 程序并提供功能，使其更易于开发和调试。CLR 是一个虚拟机 (VM)——即管理程序执行并向程序隐藏底层操作系统和硬件的软件。由 CLR 执行和管理的程序的源代码称为托管代码。CLR 为托管代码提供各种服务，例如

- 集成用不同 .NET 语言编写的软件组件，
- 此类组件之间的错误处理，
- 增强的安全性，
- 自动内存管理等。

非托管代码程序无法访问 CLR 的服务，这使得非托管代码更难编写。托管代码通过以下步骤编译为特定于机器的指令：

1. 首先，代码被编译为 Microsoft 中间语言 (MSIL)。从其他语言和源转换为 MSIL 的代码可以由 CLR 交织在一起——这允许程序员使用他们首选的 .NET 编程语言进行工作。应用组件的 MSIL 被放置在应用的可执行文件中——即导致计算机执行应用任务的文件。
2. 当应用执行时，CLR 中的另一个编译器（称为即时编译器或 JIT 编译器）将可执行文件中的 MSIL 转换为机器语言代码（针对特定平台）。
3. 机器语言代码在该平台上执行。

### 1.9.3 平台独立性

如果某平台上存在并安装了 .NET Framework，则该平台可以运行 *任何* .NET 程序。程序无需修改即可在多个平台上运行的能力称为平台独立性。一次编写的代码可以在无需修改的情况下用于另一种类型的计算机，从而节省时间和金钱。此外，软件可以面向更广泛的受众。以前，公司必须决定将其程序转换到不同平台（称为移植）的过程是否值得成本。使用 .NET，移植程序不再是问题，至少在 .NET 本身已在平台上可用后即不再是问题。

### 1.9.4 语言互操作性

.NET Framework 提供了高级别的语言互操作性。因为用不同 .NET 语言（例如 C# 和 Visual Basic）编写的软件组件都会编译为 MSIL，所以可以将这些组件组合起来创建单个统一的程序。因此，MSIL 使 .NET Framework 具有语言独立性。

.NET Framework 类库可供任何 .NET 语言使用。.NET 的最新版本包括 .NET 4.6 和 .NET Core：

- .NET 4.6 引入了许多改进和新功能，包括用于基于 Web 的应用程序的 ASP.NET 5、对当今高分辨率 4K 屏幕的改进支持等。
- .NET Core 是 .NET 的跨平台子集，适用于 Windows、Linux、OS X 和 FreeBSD。

### 1.10 Microsoft Windows® 操作系统

Microsoft Windows 是全球使用最广泛的个人计算机桌面操作系统。操作系统是使计算机对用户、开发人员和系统管理员更易于使用的软件系统。它们提供服务，允许每个应用与其他应用安全、高效且并发（即并行）地执行。其他流行的桌面操作系统包括 Mac OS X 和 Linux。智能手机和平板电脑中使用的移动操作系统包括 Microsoft Windows Phone、Google Android、Apple iOS（适用于 iPhone、iPad 和 iPod Touch 设备）以及 BlackBerry OS。图 1.7 展示了 Windows 操作系统的发展历程。

| 版本 | 描述 |
| :--- | :--- |
| 20 世纪 90 年代的 Windows | 20 世纪 80 年代中期，Microsoft 开发了基于带有按钮、文本框、菜单和其他图形元素的图形用户界面的 Windows 操作系统。20 世纪 90 年代发布的各个版本旨在用于个人计算。Microsoft 通过 1993 年发布的 *Windows NT* 进入企业操作系统市场。 |
| Windows XP 和 Windows Vista | Windows XP 于 2001 年发布，结合了 Microsoft 的企业和消费者操作系统产品线。在撰写本文时，它仍占据操作系统市场 10% 以上的份额 (https://www.netmarketshare.com/operating-system-market-share.aspx)。Windows Vista 于 2007 年发布，提供了吸引人的全新 Aero 用户界面、众多强大的增强功能和新应用以及增强的安全性。但 Vista 从未普及。 |
| Windows 7 | Windows 7 目前是世界上使用最广泛的桌面操作系统，占据操作系统市场 47% 以上的份额 (https://www.netmarketshare.com/operating-system-market-share.aspx)。Windows 对 Aero 用户界面进行了增强，缩短了启动时间，进一步完善了 Vista 的安全功能，增加了支持多点触控的触摸屏等功能。 |
| Windows 8（桌面和平板电脑） | Windows 8 于 2012 年发布，在包括个人计算机、智能手机、平板电脑和 Xbox Live 在线游戏服务在内的各种设备上提供了类似的平台（应用运行的底层系统）和用户体验。其全新外观和操作感采用了带有表示每个应用的磁贴的开始屏幕，类似于 Windows Phone——Microsoft 的智能手机操作系统。Windows 8 为触摸板和触摸屏设备提供了多点触控支持、增强的安全功能等。 |
| Windows 8 UI（用户界面） | Windows 8 UI（以前称为“Metro”）引入了简洁的外观和操作感，最大限度地减少了对用户的干扰。Windows 8 应用采用了无边框、无标题栏和菜单的无装饰窗口。这些元素被隐藏，允许应用填充整个屏幕——这对于平板电脑和智能手机等较小屏幕尤其有帮助。当用户按住鼠标按钮、沿滑动方向移动鼠标并释放鼠标按钮，或在触摸屏设备上使用手指滑动屏幕顶部或底部时，界面元素会显示在应用栏中。 |
| Windows 10 和通用 Windows 平台 | Windows 10 于 2015 年发布，是当前版本的 Windows，目前占据操作系统市场 15%（且不断增长）的份额 (https://www.netmarketshare.com/operating-system-market-share.aspx)。除了许多用户界面和其他更新外，Windows 10 还引入了通用 Windows 平台 (UWP)，旨在为所有 Windows 设备（包括个人计算机、智能手机、平板电脑、Xbox 甚至 Microsoft 全新的 HoloLens 增强现实全息头显）提供通用平台（应用运行的底层系统）和用户体验，所有设备均使用几乎相同的代码。 |

图 1.7 Windows 操作系统的发展历程。

### Windows 应用商店

你可以在 Windows 应用商店中出售应用或免费提供应用。在撰写本文时，成为注册开发者的费用为个人 19 美元、公司 99 美元。Microsoft 保留购买价格的 30%（某些市场比例更高）。有关更多信息，请参阅应用开发者协议：

```
https://msdn.microsoft.com/en-us/library/windows/apps/hh694058.aspx
```

Windows 应用商店提供了多种用于变现应用的商业模式。你可以在下载前按全价收取应用费用，起始价格为 1.49 美元。你还可以提供限时试用版或功能受限试用版，让用户在购买完整版之前试用应用，使用应用内购买出售虚拟商品（例如额外的应用功能）等等。要了解有关 Windows 应用商店和应用变现的更多信息，请访问

```
https://msdn.microsoft.com/windows/uwp/monetize/index
```

### 1.11 Visual Studio 集成开发环境

可以使用 Microsoft Visual Studio（即称为集成开发环境 (IDE) 的一组软件工具）创建 C# 程序。Visual Studio Community 版 IDE 可让你快速便捷地编写、运行、测试和调试 C# 程序。它还支持 Microsoft Visual Basic、Visual C++ 和 F# 编程语言等。本书的大多数示例均使用 Visual Studio Community 构建，该工具可在 Windows 7、8 和 10 上运行。本书的少数示例需要 Windows 10。

### 1.12 在 Visual Studio Community 中试用 Painter

你现在将使用 Visual Studio Community“试用”一个现有应用，该应用可让你使用鼠标在屏幕上绘图。Painter 应用允许你在多种画笔大小和颜色中进行选择。你在此应用中看到的元素和功能是你将在本教材中学习编程的典型示例。以下步骤将指导你试用该应用。在此次试用中，我们假设你已将本书的示例放在用户帐户的“文档”文件夹中名为 examples 的子文件夹内。

### 步骤 1：检查你的设置

阅读前言之后的“开始之前”部分，确认你已正确设置计算机和软件。

### 步骤 2：查找 Painter 应用的目录

打开文件资源管理器（Windows 8 和 10）或 Windows 资源管理器（Windows 7）窗口，导航至

```
C:\Users\yourUserName\Documents\examples\ch01
```

双击 Painter 文件夹以查看其内容（图 1.8），然后双击 Painter.sln 文件以在 Visual Studio 中打开应用的解决方案。应用的解决方案包含应用的所有代码文件、支持文件（例如图像、视频、数据文件等）和配置信息。我们将在下一章中更详细地讨论解决方案的内容。

