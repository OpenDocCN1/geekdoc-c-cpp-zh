
Visual Basic 1.0 在亚特兰大、佐治亚州的 Comdex 世界贸易展览会上发布，并立即取得了巨大成功。

## 20 世纪 90 年代的 Visual Basic

Visual Basic 不仅是一种单一语言，也是一个开发环境。要了解该语言是如何发展的，必须了解影响语言和开发环境演进的技术趋势和背景。

Visual Basic 所代表的概念取得了巨大成功，推动了该产品的发展，微软在 1998 年之前发布了五个主要版本。下一个版本 Visual Basic 2.0 于 1992 年 11 月发布。它没有为语言添加新概念，但其编程环境比前代版本更易于使用，速度也有所提升。虽然 Visual Basic 1.0 使用静态窗体，但 2.0 允许对其实例化。

1992 年 11 月，在创建了一个面向大众的 Windows 开发工具后，微软发布了 Microsoft Access 1.0 作为另一种可视化工具——用于数据库开发——并于 1993 年 5 月发布了包含 Access Basic 编程语言的 Access 1.1。

Visual Basic 3.0 是一个新版本，随附 Standard 和 Professional 两个版本。该版本于 1993 年 7 月发布，主要主题是使用 Microsoft Jet 数据库引擎进行数据库编程。该引擎与 Access 1.1 中使用的相同，并且因为它包含在安装包中，Visual Basic 3.0 可以读取和写入 Access 数据库。

当 Windows 95（Windows 操作系统的第一个 32 位版本）于 1995 年 8 月推出时，下一个 Visual Basic 即 4.0 版（与 Windows 95 在同一个月发布）已准备好创建 32 位和 16 位应用程序。拥有能够创建 32 位程序的开发工具是 Windows 95 成功的重要因素。

不幸的是，Visual Basic 4.0 有多个发布版本，并引入了一些兼容性问题。虽然早期版本使用 VBX 控件，但 Visual Basic 4.0 后来开始使用 OLE 控件（即文件名以 .OCX 扩展名结尾的控件）。该版本还转向面向对象原则——它允许创建非 GUI 类以实现组件对象模型 (COM) 接口，并封装数据和功能。虽然它与 .NET 当今提供的面向对象方式不同，但不可否认，这是一个重要步骤。

Visual Basic 5.0 于 1997 年 2 月发布，成为专用 32 位版本，可将 16 位 Visual Basic 4.0 程序转换到新平台。与早期版本编译和执行中间代码 (P-code) 不同，此版本能够编译本机 Windows 可执行代码。这种新的编译模型显著提升了计算密集型应用程序的性能。

版本 5.0 的另一个主要主题是组件化。开发人员可以创建在 Microsoft Transaction Server (MTS，后来重命名为 COM+) 中运行的业务组件（中间件层组件），并开始向三层分布式应用程序发展。该版本还附带免费的控件创建版，用于开发 ActiveX 控件（OLE 控件已重命名为 ActiveX 控件）。

面向 Windows 32 位平台的最后一个 Visual Basic 版本是 1998 年 6 月发布的 6.0 版。该语言和开发环境配备了功能，可用于创建具有数据库支持的真正分布式多层企业应用程序，以及创建 COM+ 中间件组件、厚客户端和 Web UI 的能力。图 21-2 显示了开发人员可以随 Visual Basic 6.0 直接使用的项目类型。

![](img/82380937858cf194794c233587bd3c1e_1027_0.png)

图 21-2：Visual Basic 6.0 中的项目类型

为了强调 Visual Basic 的这一新定位，除了 Standard 和 Professional 版本外，6.0 版还拥有 Enterprise 版本——这是一种针对 1995 年诞生的 Java 语言和平台的替代方案。

Visual Basic 6.0 是一款生命周期很长的产品。即使在今天，仍有使用 Visual Basic 6.0 开发的业务应用程序（包含许多 COM+ 组件）在生产环境中使用。微软对该应用程序的支持直到 2008 年 3 月，但 Enterprise 版本仍可从 MSDN 下载。

## .NET 框架中的 Visual Basic

Visual Basic 6.0 发布后，过了很长时间才宣布该语言的新版本。与此同时，微软正在开发其公共对象运行时平台，该平台于 2000 年 7 月在佛罗里达州奥兰多举行的专业开发者大会 (PDC) 上宣布为 .NET Framework。该 PDC 专注于 .NET Framework，并凸显了新的 C# 编程语言。但很明显，Visual Basic 拥有庞大的开发者群体，微软无法忽视。

当 .NET Framework 1.0 于 2002 年 2 月作为 Visual Studio.NET 的一部分发布时，新的 Visual Basic 7.0（即 Visual Basic.NET）诞生了。对编程语言的这一变化至少与 20 世纪 80 年代中期从非结构化 BASIC 到结构化 BASIC 的跨越一样重要。

## 设计目标与争论

Visual Basic 语言最重要的目标是将其转变为真正的面向对象 (OO) 语言，摆脱常见的编程缺陷。虽然微软将 .NET 之前的版本宣传为面向对象的，但只有封装原则被微软完全实现，而继承和多态性非常差——对象类可以实现 COM 接口。

.NET Framework 的公共类型系统 (CTS) 规定了语言设计人员必须考虑的功能。真正的问题不是实现哪些 CTS 功能，而是哪些功能可以从语言中省略。除了这种范式转变之外，另一个合理的设计目标是在尽可能实现的最佳向后兼容性水平下更改语言语法和语义。

该设计导致了一种与早期版本不向后兼容的语言。它包含重大的破坏性更改。虽然方法体具有相同的结构和指令（当然，添加了一些新指令，例如支持结构化异常处理的指令），但命名空间和类型嵌套等其他结构对 Visual Basic 开发人员来说完全陌生。

发布几个月后，开发者社区内出现了分歧。许多开发者认为 Visual Basic.NET 是一种新语言，因为该语言被添加了一些为 .NET 调整的不寻常事物。拥有相对较小 Visual Basic 代码库的公司正在权衡是学习新的 Visual Basic 版本，还是转向 C#。其中许多人决定学习 C#。尽管围绕 Visual Basic.NET 存在争论，但过去八年里，Visual Basic 已成为一种现代多范式语言，被大量社区成功用于使用 .NET Framework 开发应用程序。

## Visual Basic .NET (7.0) 和 .NET 2003 (7.1)

微软在关于 Visual Basic .NET 是否为新语言的争论中的观点，可以从其使用的连续版本号 (7.0) 中清楚地看出。下一个语言版本 (7.1) 通常称为 Visual Basic .NET 2003（或简称 Visual Basic 2003），并未更改该语言。

新语言比其 .NET 之前的版本稍微冗长一些。如果要实现一个简单的“你好，用户”应用程序，以显示在文本框中输入的用户名（如图 21-3 所示），则必须使用 Visual Basic.NET (2003) 的以下代码：

![](img/82380937858cf194794c233587bd3c1e_1028_0.png)

图 21-3：“你好，用户”应用程序 UI

```
Public Class Form1
    Private Sub CommandBtn_Click(ByVal sender As System.Object,
        ByVal e As System.EventArgs) _
        Handles CommandBtn.Click
        WelcomeLabel.Text = "Welcome, " & NameBox.Text & "!"
    End Sub
End Class
```

使用 Visual Basic 6.0 时，设置标签文本的语句周围更精简：

```
Private Sub CommandBtn_Click()
    WelcomeLabel.Caption = "Welcome, " & NameBox.Text & "!"
End Sub
```

比较这两段代码片段，可以看到几个特征 .NET 版本的要点：

- 使用了 .NET 事件机制，并且允许传递事件参数。
- 事件及其相关响应方法不再通过名称连接。
- 窗体是显式类。
- 标签的 Caption 属性在 .NET 中已重命名为 Text。
