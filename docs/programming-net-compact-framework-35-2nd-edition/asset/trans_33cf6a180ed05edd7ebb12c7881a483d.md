

.NET Framework 被排除在 Compact Framework 之外。因此，Compact Framework 不支持任何服务器端功能。因此，创建以下内容将需要依赖 Win32 API。

- Web 服务器：谁会想到 Windows Mobile（或 Windows Embedded CE）可能充当 Web 服务器很有用？事实上，有第三方解决方案可以实现此支持。此外，你可以编写自己的 Web 服务器，但这需要大量代码，包括所有网络管道代码。
- Web 服务服务器：Compact Framework 帮助你创建 Web 服务客户端，但不支持构建 Web 服务器。你必须改用 Win32 API 和本机套接字库编写自己的支持。

总之，某些情况需要 Win32 API，包括设备驱动程序、扩展操作系统时以及构建服务器端代码。否则，托管代码就足够了。

## 1.1.1.2 Win32 的弱点

Windows 编程作者 Charles Petzold 将 Win32 称为 Windows 的“汇编语言”。与 CPU 级机器语言类似，Win32 提供了一组低级原语。这些原语并非旨在对程序员友好，而是为了使操作系统功能可供应用程序使用。Win32 API 臭名昭著地古怪且不一致。

其古怪之处之一是缺乏对面向对象编程（OOP）的内在支持。大多数程序员都会同意 OOP 是一件好事。OOP 的封装、继承和多态概念为代码提供结构并增强纪律性。虽然 OOP 如今无处不在，但在构建第一个 Windows 版本时并非如此。Win32 及其 Win16 前身是在 OOP 工具广泛面向 PC 程序员之前创建的。这就是 Win32 API 是过程式编程接口而非面向对象编程接口的主要原因。虽然有人可能会争辩说 Win32 是基于对象的——带有对象创建 API 及其关联句柄——但该 API 没有通常与 OOP 关联的任何功能。

Win32 API 最显著的弱点在于，程序员在创建和销毁操作系统对象时必须非常小心。在这方面的失败会导致内存泄漏。任何系统上的内存泄漏都不是好事。在内存有限（与桌面系统相比）的电池供电设备上，内存泄漏可能是非常糟糕的事情。如果置之不理，内存泄漏可能导致系统崩溃并需要频繁重启。有可用的工具来帮助检测和消除内存泄漏，例如 Entrek Software 提供的工具。4 另请参阅附录 B，Windows API 分配和清理函数，以获取所有 Win32 分配及其关联清理函数的完整列表。

## 1.1.2 .NET Compact Framework

Microsoft 首先为桌面和服务器系统创建了 .NET Framework，然后构建了 .NET Compact Framework 作为一个更小、面向客户端的框架。两个框架有很多共同之处，包括支持的数据类型以及命名空间、类、属性、方法和事件的一组通用名称。这些共同元素旨在帮助程序员从桌面和服务器编程过渡到设备编程。通用架构还使桌面和设备编程之间可以共享代码。

事实上，编写可在桌面或服务器系统上运行的 Compact Framework 代码非常容易。几个因素使这成为可能，包括源级兼容性和二进制兼容性。在源代码级别，Compact Framework 与完整 .NET Framework 具有相同的命名方案。反之亦然——将完整 .NET Framework 在 .NET Compact Framework 上运行——则更具挑战性，因为设备框架仅支持完整框架的子集。

要同时为桌面和设备开发，请创建单独的 Visual Studio 项目。Visual Studio 工具集提供的支持很少，原因很简单：很少有开发人员表达过对这种开发支持的需求。我们预计需求会增长，尤其是当开发人员构建可在设备、桌面、服务器系统上运行，并最终在 Microsoft Azure 云操作系统上运行的通用代码库时。

在二进制兼容性级别，两个框架共享通用 (PE) 文件格式和通用机器级指令集 (MSIL)。这意味着，例如，单个托管代码二进制文件可以部署到桌面系统（例如 Windows Vista）以及 Windows Mobile 设备。这里的关键是它可以部署，但对二进制兼容性的支持存在障碍。

一个障碍涉及从托管代码到 Win32 的调用，这些调用通过 P/Invoke 启用。虽然桌面和设备系统都支持 Win32，但底层 DLL 的名称不同。例如，MessageBox 函数在桌面上部署在 USER32.DLL 中，在 Windows Mobile 中部署在 COREDLL.DLL 中。这是一个很小的差异，但因为 P/Invoke 功能需要硬编码的 DLL 名称，任何对 Win32 函数的调用都会破坏二进制兼容性。

另一个障碍涉及支持的 .NET 命名空间和类集。引用不支持的属性、方法或事件会导致异常。因此，在尝试构建部署到不同平台的二进制文件时，合并异常处理很有帮助。这将允许你识别并希望修复引用不支持元素的那些情况。解决此问题的一种方法是首先针对 .NET Compact Framework 进行开发，因为其支持的类、方法和属性集比桌面 .NET Framework 中的要小。编写代码后，你可以针对完整框架进行开发，以验证你实际上已经构建了可支持二进制可移植性的可执行文件。在此过程中，你要确保避免调用任何特定于 .NET Compact Framework 的托管库。可移植 DLL 和命名空间以“System”开头（例如 System.Windows.Forms），而不可移植 DLL 和命名空间通常以“Microsoft”开头（例如 Microsoft.WindowsMobile.dll）。

### 1.1.2.1 Compact Framework 的优势

什么时候应该使用 .NET Compact Framework 开发软件？当你构建任何利用 .NET Compact Framework 优势的东西时，都应该这样做。这些优势的亮点包括以下内容。

- 数据窗体：Compact Framework 拥有一组丰富的用户界面控件，例如标签、文本框、菜单等。为了支持最广泛的目标设备范围，请针对标准设备而非专业设备进行开发，因为标准设备支持的控件数量较少。

- 可移植性：如前所述，托管代码既支持源级兼容性，也支持二进制兼容性。Win32 提供源级兼容性，但不提供可执行文件的二进制兼容性。换句话说，二进制可移植性允许单个托管 DLL 在桌面系统和设备上部署和运行。本机 DLL 不允许二进制可移植性，但支持源级可移植性。换句话说，使用 Win32 API 时，你必须为桌面系统构建 x86 DLL，为设备构建单独的 ARM DLL。

- 字符串处理：托管代码在字符串处理方面表现尤为出色。两个字符串类提供了良好的起点（String 和 StringBuilder）。正则表达式提供了一组丰富的字符串解析功能（请参阅 System.Text.RegularExpressions 命名空间）。

- 数据处理：Compact Framework 通过 ADO.NET 类为读取和写入关系数据提供了丰富的支持。支持包括访问存储在本地数据库（SQL Mobile）以及远程数据库（SQL Server 2005/SQL Server 2008）中的数据。

- XML：Compact Framework 为处理 XML 提供了一组丰富的服务，例如解析和序列化 XML 格式的数据。

- Web 服务客户端：作为基于客户端的运行时库，Compact Framework 提供了两种不同的机制来连接 Web 服务器：传统的 .NET Web 服务接口以及较新的 Windows Communication Foundation (WCF) 方法。

- Web 浏览器客户端：通过对 WebBrowser 控件的支持，Compact Framework 支持创建自定义的 Internet 浏览器体验。

### 1.1.2.2 Compact Framework 的弱点

对于经验丰富的 .NET Framework 程序员，Compact Framework 最大的问题是适应受支持的子集。虽然这听起来很简单，但我们使用“碰到脚趾”这个短语来指代当任何熟悉的桌面 API 部分在设备上不存在时典型的挫败感。在这种情况下，最好深呼吸一下，并记住其紧凑的尺寸是 Compact Framework 魅力的一部分。而且，完成大多数任务总有其他方法。部分挫败感来自于当你认为只剩下一行代码要写时，突然发现你心中那一行涉及一个不存在的方法或属性。于是，一行代码变成了一周重复造轮子的时间。

不那么令人沮丧，但同样重要的是，Compact Framework 中缺少的桌面 .NET Framework 功能集。缺少的一个领域是对服务器端代码的支持。例如，你不能将 Compact Framework 用于 ASP.NET 风格的 Web 服务器。而且，

