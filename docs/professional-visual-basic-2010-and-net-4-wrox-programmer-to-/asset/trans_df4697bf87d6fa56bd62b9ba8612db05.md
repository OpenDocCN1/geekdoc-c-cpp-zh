

在开始之前，为表单启用本地化功能。请记住，如果您要将现有表单转换为支持多种语言，以下步骤也适用于已存在的表单。

在设计器中选择表单，转到“属性”窗口，将 Localizable 属性更改为 True。这样您就可以将多种语言应用于表单，并将特定区域性的元素存储在资源文件中。

将 Localizable 属性设置为 True 后，您可以为表单上的控件提供备用语言值。您当前分配给控件的属性是针对默认语言设置的。

与 ASP.NET 类似，如果区域性未确定或该区域性没有可用的资源文件，则将使用默认设置。要创建新的特定于语言的资源集，第一步是将表单的 Language 属性更改为所需语言。您可以在表单的 Language 属性中找到此设置，如图 27-18 所示。

请注意，属性窗口不仅列出了芬兰语作为选项，还列出了区域性特定的选项，例如芬兰语 (芬兰)。与 ASP.NET 类似，选择语言可以加快创建应用程序本地化版本的过程，而无需创建特定于国家/地区的资源。从图 27-18 所示的语言属性窗口中，选择芬兰语作为语言，然后按如下方式更改三个控件的值：

- Pattern1 Text: Miki & Mim
- Label1.Text: Äiti ja isi
- Label2.Text: Hei
- Miki äiti nini on?

![](img/855329d412afe94041d9d66af91073f1_967_0.png)

图 27-18

请注意，一旦更改 Language 属性的值，Visual Studio 中设计窗口的标题也会更新，以反映您正在查看芬兰语视图的设计。

接下来，您将为表单设置几个方法。首先，通过双击表单上的按钮，您将创建 Button1_Click 事件。在此事件中，您将添加代码，将 TextBox1.Text 属性的值分配给 Label2。此外，您将向表单添加一个构造函数，以便可以指定创建表单所在线程的当前区域性信息。此表单的代码隐藏文件如下：

```
Imports System.Threading
Imports System.Globalization

Public Class UsingResx
    Sub New()
        'Thread.CurrentThread.CurrentCulture = New CultureInfo("fi-FI")
        'Thread.CurrentThread.CurrentUICulture = New CultureInfo("fi-FI")
        ' This call is required by the designer.
        InitializeComponent()
        ' Add any initialization after the InitializeComponent() call.
    End Sub
    Private Sub Button1_Click(ByVal sender As System.Object,
        ByVal e As System.EventArgs) Handles Button1.Click
        Label2.Text = TextBox1.Text
    End Sub
End Class
```

来自 UsingResx.vb 的代码片段

前面的代码显示，您已添加两行代码，用于在处理表单之前指定当前线程的区域性信息。保留这两行注释状态，运行应用程序，并使用“打开 UsingResx”按钮打开 UsingResx 表单，将生成图 27-19 所示的输出。执行此操作后，取消注释这两行，这将模拟系统设置定义为芬兰语的用户。再次访问 UsingResx 表单时，显示将自动更改为图 27-20 所示的内容。

![](img/855329d412afe94041d9d66af91073f1_968_0.png)

图 27-19

![](img/855329d412afe94041d9d66af91073f1_968_1.png)

图 27-20

所有翻译存储在哪里？与 ASP.NET 类似，它们存储在该表单的资源文件中。使用解决方案资源管理器显示解决方案中的所有文件，您现在将找到 UsingResx.resx 文件和 UsingResx.fi.resx 文件，如图 27-21 所示。

打开 UsingResx.resx 文件将导致 Visual Studio 以允许您直接编辑其存储值的方式打开该文件。默认资源文件存储一些类型引用以及表单上控件的其他属性，如图 27-22 所示。

打开 UsingResx.fi.resx 文件则仅显示三个更改的属性和更新的页面标题。其余属性从默认资源文件读取。芬兰语资源文件的内容如图 27-23 所示。

![](img/855329d412afe94041d9d66af91073f1_969_0.png)

![](img/855329d412afe94041d9d66af91073f1_969_1.png)

![](img/855329d412afe94041d9d66af91073f1_969_2.png)

Visual Studio 2010 提供用于处理资源文件的编辑器。您已经看过资源编辑器中可用的一些视图。资源按资源的数据类型进行可视分类。本章仅介绍了字符串的处理，但还存在其他类别（例如图像、图标、音频文件、杂项文件和其他项目）。这些选项如图 27-24 所示。

![](img/855329d412afe94041d9d66af91073f1_970_0.png)

图 27-24

## 摘要

本章介绍了可用于您的一些本地化工具。它首先回顾了区域性类型以及如何确定线程或 Web 请求的首选区域性。它探讨了如何理解不同区域性可能以不同方式处理相同的日期或数字以供显示，同样重要的是，.NET 如何为您自动化此处理。它还研究了货币方面的差异，并警告在处理货币时需要转换值，而不仅仅是交换显示格式。本章随后探讨了 .NET 如何支持 Windows 窗体和 ASP.NET 使用多个资源文件，以提供对不同语言和区域性的支持。

虽然 .NET 提供了许多工具来帮助您完成此过程，但您应该牢记，这些工具仅在查看时才使过程更容易；当您想要本地化应用程序时，需要计划与熟悉您要针对的语言（理想情况下还熟悉区域性）的人合作。

除了进行本章中描述的许多更改之外，本地化是一个需要考虑多个不同时区、考虑从左到右阅读的信息与期望信息从右到左流动的区域性之间的差异，以及您所使用的工具范围之外的其他问题的过程。虽然这似乎很多，但您会注意到，Windows 窗体和 ASP.NET 之间存在相同的资源文件使用概念。

## COM-Interop

### 本章您将学习的内容

- COM 回顾
- 从 .NET 调用 COM
- 与 ActiveX 控件进行互操作
- 配置 .NET 程序集以供 COM 调用
- P/Invoke 简介

围绕 Microsoft 的组件对象模型 (COM) 存在着庞大的技术体系。多年来，该模型已成为众多与 Microsoft 相关的开发的基石，因此我们必须仔细审视如何将所有这些技术集成到 .NET 世界中。

本章首先简要回顾 COM，然后将其与 .NET 中组件交互的方式进行比较。它还探讨了 Microsoft 提供的用于帮助连接两者的工具。在了解理论后，您将通过构建几个示例应用程序来实践。首先，您将从 Visual Basic 2010 程序中运行一个旧版基本 COM 对象。然后，您将使用功能齐全的 ActiveX 控件重复此技巧。接下来，您将以 COM 对象的伪装运行一些 Visual Basic 代码。最后，本章将探讨与深入 COM 层以下并进入操作系统的 P/Invoke 层相关的一些工具。

> 本章中的 COM 相关示例仅适用于 32 位环境。在 64 位环境中尝试运行这些示例会导致运行时错误，除非您将项目设置重置为专门针对 32 位 (x86) 操作系统。

在考虑 COM 与 .NET 之间的差异时，请牢记一件事。COM 在很大程度上是 .NET 的来源。此外，考虑到在这项技术上投入的所有时间和资源，考虑如何既维护这些投资，又将其集成到您进行的新投资中，并随时间推移将组件迁移到基于 .NET 的实现以过渡到 64 位计算，这一点很重要。

