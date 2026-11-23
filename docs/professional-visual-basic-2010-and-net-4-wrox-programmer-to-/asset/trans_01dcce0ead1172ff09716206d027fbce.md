

### 表 5-3: XAML 指令

| XAML 指令 | 描述和示例 |
| :--- | :--- |
| x:Code | 使您能够将 Visual Basic 代码直接嵌入到 XAML 文件中。但是，虽然您可以这样做，但不应该这样做：这被认为是一种非常糟糕的编码实践——不仅因为它将代码与代码隐藏文件隔离开来，还因为这种代码使 XAML 依赖于特定语言进行编译，并且该代码是隔离的，更难以调试和维护。但是，有时您可能希望嵌入代码，并且最好将任何嵌入的代码进一步嵌套在 CDATA 块中的 `<x:Code>` 块内，如下示例所示，以便 XAML 解析引擎不会尝试解析代码。因此，代码块将类似于这样：`<object><x:Code> <![CDATA[ 'VB code can be enclosed by a CDATA directive Sub MyMethod() End Sub ]]></x:Code></object>` |
| x:Data | 您可能希望在 XAML 文档中嵌入的第二个非标准 XAML 项目是另一个 XML 文档。例如，您可能希望显示已转换为 XML 的电子邮件消息或 Word 文档，因此您可能希望此数据直接位于 XAML 中。关键点是您不希望此数据直接由 XAML 解析。`x:Data` 标签告诉 XAML 解析器忽略您的 XAML。因此，您需要提供一个包含根数据节点的 `x:Data` 指令，该节点包含您的自定义数据。请注意，在大多数情况下，此示例中的对象节点将是 `System.Windows.Data.XMLDataProvider`，而不是 Window 或其他对象。此示例如下所示：`<object><x:XData> <dataItems xmlns="yourNamespace">...</dataItems><elementDataRoot </x:XData></object>` |

如所示，您将在 XAML 文件中看到的 XML 定义的范围并不复杂。您可能在想，我们在实际操作中看到的所有控件、窗口甚至应用程序对象在哪里。这些项目虽然定义为 WPF 实现的一部分，但并不属于核心 XAML 语言定义。它们是 WPF 扩展，也是您向 Presentation 文件夹添加第二个命名空间引用的原因。您在 XAML 中看到的属于此第二类的其他所有内容，也可从 .NET 应用程序中引用。

## 使用 XAML 声明工作流

在 .NET 3.0 和 3.5 中，XAML 与 WPF 耦合度相当高。从 .NET 4.0 及更高版本开始，Microsoft 将重点放在解耦这两个项目，并让 XAML 语法用于多个不同领域，例如 WPF、WF 和 WCF。毕竟，还有什么比创建定义 WCF 终结点关键界面元素的 XAML 标记，或在绑定到数据服务时定义元数据，更能说明复杂工作流或界面的方法呢？

使用 .NET Framework 4 时，工作流中使用的 XAML 已标准化为与 WPF 使用的相同库。为了说明这一点，请打开 Visual Studio 并选择“文件” > “新建项目”。然后，在显示的“新建项目”对话框中（如图 5-3 所示），选择“工作流控制台应用程序”项目类型，并为新项目命名为 ProVB_WF.xaml。

![](img/855329d412afe94041d9d66af91073f1_306_0.png)

### 图 5-3

创建此新项目后，您将回到 Visual Studio，查看当前空工作流的默认图形视图。因为创建自定义工作流不是本章的目标，请关闭该视图，并在解决方案资源管理器中右键单击 Workflow1.xaml。选择“代码”视图，您将看到如图 5-4 所示的原始 XAML。

![](img/855329d412afe94041d9d66af91073f1_306_1.png)

### 图 5-4

虽然此 XAML 显然与您之前创建窗口时看到的不同，但非常相似。请注意，在顶层，您不是拥有引用窗口的应用程序，而是拥有一个活动。如下一个清单所示，它随后引用了类和一个新库，Microsoft.VisualBasic.Activities：

```
<p:Activity x:Class="Workflow1" mva:VisualBasic.Settings=
"Assembly references and imported namespaces serialized as XML namespaces"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
mva:VisualBasic.VisualBasicSettings=""
xmlns:p="http://schemas.microsoft.com/netfx/2009/xaml/activities"
xmlns:s="clr-namespace:System;assembly=mscorlib"
xmlns:sad="clr-namespace:System.Activities.Debugger;assembly=System.Activities"
xmlns:sap="clr-namespace:System.Activities.Presentation;assembly=System.Activities.Presentation"
xmlns:sav="clr-namespace:System.Activities.Presentation.View;assembly=System.Activities.Presentation"
xmlns:s1="clr-namespace:System;assembly=System"
xmlns:s2="clr-namespace:System;assembly=System.Xml"
xmlns:s3="clr-namespace:System;assembly=System.Core"
xmlns:scg="clr-namespace:System.Collections.Generic;assembly=System"
xmlns:sco="clr-namespace:System.Collections.ObjectModel;assembly=System"
xmlns:sd="clr-namespace:System.Data;assembly=System.Data"
xmlns:sda="clr-namespace:System.Data;assembly=System.Data.DataSetExtensions"
xmlns:sx="clr-namespace:System.Xml.Linq;assembly=System.Xml.Core"
xmlns:sit="clr-namespace:System.Text;assembly=mscorlib"
xmlns:ss="http://schemas.microsoft.com/winfx/2006/xaml/presentation">
</p:Activity>
```

来自 workflow1 的代码片段

.NET 4 中与工作流相关的新功能之一是，它们包含一些与 Visual Basic 相关的应用程序特定功能。您可能需要知道的是，此同一 Visual Basic 库也从 C# 工作流中引用。此功能在第 27 章中有更详细的介绍。

但是，除了此差异之外，您应该注意，工作流的默认 XAML 主要与用于窗口的 XAML 类似。这当然就是重点；通过创建通用的声明性语法，并扩展该语法以支持必要的核心语言功能，Microsoft 正在提供一种标准方法来创建由功能需求驱动的界面。

## 摘要

本章向您介绍了声明性编程的概念，以及 XAML 作为声明性编程语言的实现。如本章所述，XAML 侧重于信息和实现结果所需的转换，而 Visual Basic 更侧重于实现算法和用于状态更改的自定义逻辑。XAML 用于定义您想要什么，而不是让您定义系统应该做什么以及如何做。在用户界面设计的新元素上下文中，XAML 描述它是什么、它关联什么，以及应用于正确显示关联项的任何转换。作为本章的一部分，您了解了以下内容：

- 声明性编程与命令式编程
- Visual Basic 对声明性编程的原生支持
- 使用 XAML 定义窗口和简单用户界面元素
- XAML 语法
- 使用 XAML 定义工作流程

XAML 的设计旨在与命令式语言环境并行工作。当您深入研究第 17 章至第 20 章中的 WPF 和 Silverlight 以及第 26 章中涵盖的 WPF 时，您将把 XAML 绑定到 .NET Framework 类以及自定义应用程序 .NET 类。XAML 绑定的底层实现全是原生 .NET 类和实现，因此在命令式和声明性实现之间不需要跨越任何边界。在运行时，您的应用程序只是在公共语言运行时 (CLR) 中运行。

事实上，一本早期的 WPF 书籍通过直接使用 C# 实现整个 WPF 界面，突出了这种对 .NET Framework 实现的依赖。相关代码晦涩难懂，但它以几乎痛苦的方式向初次接触 XAML 的读者说明了 XAML 的“如何”。尽管理论上您可以仅使用 VB 或 C# 访问 Silverlight、WPF 或 Workflow 中的所有内容，但这样做容易出错、困难且耗时。XAML 被引入作为处理您需要解决的一些更复杂界面和工作流任务的更好方法。

如您所见，一旦您掌握了 XAML 在任何常见用途中的基础知识，您将拥有声明性语法，这是一种请求所需内容的方式，类似于 T-SQL 的声明性 Select、Insert、Update 和 Delete 语句。但是，使用 XAML 时，您的声明性语句将用于跨不同环境和技术工作。

