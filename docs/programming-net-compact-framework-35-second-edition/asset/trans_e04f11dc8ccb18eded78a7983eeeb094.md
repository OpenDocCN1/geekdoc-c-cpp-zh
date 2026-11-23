

## 表 1.2：移动和嵌入式 API 宇宙

| 厚客户端 API | Internet API | 托管衍生物 | 旧版 / 已弃用 |
| :--- | :--- | :--- | :--- |
| Win32 API (Win32) | Internet Explorer Mobile 中的基于浏览器的应用程序 | .NET Micro Framework | Microsoft Mobile Foundation Class (MFC) |
| .NET Compact Framework (NETCF) | 富 Internet 应用程序 (RIAs) | XNA Framework | eMbedded Visual Basic |
| | Live Mesh (Mesh 操作环境，或 MOE) | | |
| | 云计算 (Azure 操作系统) | | |

从 .NET Compact Framework 代码调用本机 DLL（参见第 3 章，平台调用）。

对于在连接场景中运行的客户端/服务器应用程序，有四个 API 值得考虑：基于浏览器的应用程序、富 Internet 应用程序 (RIAs)、Live Mesh 和 Azure 云服务操作系统。截至本文撰写时，只有第一项——基于 Web 浏览器的应用程序——可在当今的 Windows Mobile 设备上完全使用和部署。对于构建 RIAs，当今您的选择很少：Adobe 的 Flash Lite 是唯一可用的主流产品；此外，Microsoft 已宣布其 Silverlight 产品的 Windows Mobile 版本，这将为开发者带来第二个 RIA 选项。Live Mesh 允许桌面与 Windows Mobile 设备之间进行数据同步。最后，还有名为 Microsoft Azure 的云计算平台，本书付印时该平台仍处于测试阶段。虽然 Azure 主要是一种服务器端技术，但 Windows Mobile 系统可以以 Web 服务客户端或通过 Windows Communication Foundation (WCF) 客户端的形式使用此类“云计算”服务。

我们将托管衍生物列入此列表，因为它们体现了 Microsoft 对托管代码的承诺。.NET Micro Framework 是一种单线程嵌入式操作系统，完全在托管代码上运行。与此运行时关联的最知名产品是 SPOT (Smart Personal Objects Technology) 手表，最早于 2004 年初推出。虽然 SPOT 手表已停产，但底层的微型操作系统可供希望构建比 Windows Embedded CE 目标更小占用空间的嵌入式系统的开发者使用。

XNA Framework 是一种用于游戏开发的托管代码 API。XNA 源自早期版本的 .NET Compact Framework。截至本文撰写时，Microsoft 已随附更新版本的 XNA Game Studio（带有 XNA 插件的 Visual Studio）发布了 XNA 3.0 版。虽然 XNA 尚未能够面向 Windows Mobile，但可从共享代码库面向的设备列表包括 Windows XP、Windows Vista、Xbox 360 和 Microsoft Zune 媒体播放器。

我们列出了两种旧且已过时的技术：使用 C++ 编写的 MFC 应用程序和 eMbedded Visual Basic 应用程序。Microsoft 不打算对这两种工具进行任何新投资，因此它们不适合新项目。值得提及的是，它们在早期版本的 Windows Mobile 中受到支持，您可能在讨论组中遇到它们，或在较旧的博客文章中读到它们。

对于某些读者，您可能继承了使用这些旧 API 之一的 Windows Mobile 项目。虽然我们不鼓励在新项目中使用它们，但我们也不建议您自动删除使用这些 API 编写的代码。由于开发——甚至移植——代码总是有成本的，在考虑如何支持您可能负责的任何此类代码时，您希望考虑所有选项。有关我们对此主题的看法，请参见侧边栏“重写还是不重写”。

## 重写还是不重写

何时应该重写旧代码？当旧代码是使用旧的“已过时”工具编写时，这个问题尤其相关。您应该重写旧代码还是让它保持原样？我们的默认答案是，您应避免重写现有代码，因为编写、调试、测试和部署代码都有成本。如果您有可用的代码，为什么要替换它？

企业中每个人的工作——从总裁到工程部门的每个人——都应集中于让最终用户满意。我们喜欢引用 Amazon 创始人 Jeff Bezos 的话，他说最终用户体验最重要。您必须问自己，重写代码是否比做其他会对最终用户产生重大影响的事情更重要。也许两者是一回事，这会增加您证明重写合理性的能力。

请记住，您的工作是将时间和精力用于对业务产生积极影响，而不是为了技术本身甚至出于个人好奇心而进行技术项目。繁荣的企业建立在让客户满意的基础上。做任何其他事情都会威胁企业的健康，这也直接威胁您长期就业的前景。

这个问题——重写还是不重写——更多是一个业务问题，而非技术问题。优先处理您的工程需求，并做对客户重要的事情。正如 Tom Peters 在其著作 *追求卓越* 中所建议的，请务必与您的客户交谈。以下是一些帮助您做出良好决策的指南。

- 不要替换可用的代码。这很明显吗？我们认为是的。然而，我们听说过开发者拥有可用代码却希望替换它的故事。我们听到的不良理由之一是，用托管代码替换本机代码，因为托管代码似乎更好。我们不建议采用这种方法。现有的可用本机代码总是优于尚未编写的新托管代码。

- 不要仅仅因为您没有编写代码就替换它。开发者喜欢编写新代码，而不太喜欢维护他人编写的代码。您是否患有“非本土发明”(Not-Invented-Here, NIH) 综合征？您是否是项目新成员，发现原作者已不在项目中？也许您应该与原作者交谈，了解他试图做什么，而不是直接重写他的代码。

- 重写代码应有充分理由。充分的理由包括添加新功能、提供更好的性能，以及将以前由操作系统或硬件完成的工作卸载。不良理由包括“因为托管代码比本机代码更好”和“因为我们想了解这个新 API”。

Microsoft Office 套件（Word、Excel 等）的开发者采取非常保守的重写政策。Word（最初于 1988 年发布）包含有 20 年历史的 C 代码。而这是一个每年产品销售额超过 100 亿美元的业务部门。

我们确实听说过一次推动托管代码却适得其反的努力。在 Microsoft，曾有一股将尽可能多的托管代码放入 Windows Vista 的浪潮。这比任何其他因素都更导致了 Vista 发布的延迟。而更糟糕的是：由于托管代码的性能损耗，Vista 中的大部分托管代码不得不被替换为本机代码。

> > 移植现有代码时总会有隐藏成本。没有银弹，也没有免费的午餐。当您决定重写现有代码时，请确保有充分的理由。

## 1.1.1 Win32 API

Win32 API 的全称是“Windows 32 位 API”。编写此 API 的代码也称为本机代码和非托管代码。后一术语略带贬义，可能暗示难以管理。此术语常用于将 Win32 代码与 .NET 代码相对比，.NET 代码通常称为托管代码。其含义是 .NET 代码提供了更好的可管理性。此说法成立的一种方式是，.NET 代码提供自动内存管理，我们将在本章后面更详细地介绍这一点。

Win32 API 构成了 Windows Mobile（以及 Windows Embedded CE）的核心和基础。.NET Compact Framework 的大部分核心功能都来自 Win32 API 提供的功能。这在应用程序堆栈的最低（内核）级别上当然是正确的。在应用程序堆栈的更高层级上，.NET Compact Framework 确实添加了大量自己的“秘密配方”，我们将在本章后面讨论 NETCF 时进行描述。

即使是针对 Compact Framework 的开发者，了解 Win32 API 也很重要。几乎总会出现这样的情况：Compact Framework 程序需要访问底层操作系统中存在但 Compact Framework 不支持的功能。在这种情况下，开发者需要使用 Compact Framework 中称为平台调用 (P/Invoke) 的功能来调用底层 DLL 中的 Win32 函数（参见第 3 章，平台调用）。

Microsoft 并非为其移动和嵌入式平台发明了 Win32，而是从其桌面和服务器操作系统上使用的核心 API 中采用了它。Microsoft 移动和嵌入式策略的优势之一在于大量借鉴了桌面技术，这意味着程序员——以及一些代码——可以从桌面和服务器系统过渡到使用 Microsoft 移动和嵌入式产品的项目中。

与桌面的一个区别是，在 Windows CE 上，Win32 API 仅使用 Unicode 字符集。另一个区别是，仅可用桌面 API 的一个子集——主要是支持客户端功能的那些 API。例如，Windows Mobile 有一个 Web

