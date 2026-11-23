

![](img/4b094f2fedf2a850ca45ab75a3c83389_331_0.png)

## 图 9-10

与服务器资源管理器中的其他节点一样，每个服务都可以拖动到窗体的设计器曲面上。这会在窗体的非可视区域生成一个 `ServiceController` 组件。默认情况下，`ServiceName` 属性设置为你从服务器资源管理器拖过来的服务，但可以将其更改以访问信息和控制任何服务。同样，可以更改 `MachineName` 属性以连接到你有权访问的任何计算机。以下代码演示了如何使用 `ServiceController` 组件停止服务：

```c#
this.serviceController1.Refresh();
if (this.serviceController1.CanStop)
{
    if (this.serviceController1.Status ==
        System.ServiceProcess.ServiceControllerStatus.Running)
    {
        this.serviceController1.Stop();
        this.serviceController1.Refresh();
    }
}
```

### VB

```vb
Me.ServiceController1.Refresh()
If Me.ServiceController1.CanStop Then
    If Me.ServiceController1.Status =
        ServiceProcess.ServiceControllerStatus.Running Then
        Me.ServiceController1.Stop()
        Me.ServiceController1.Refresh()
    End If
End If
```

除了三个主要状态（Running、Paused 或 Stopped）之外，其他过渡状态包括 ContinuePending、PausePending、StartPending 和 StopPending。如果你即将启动一个服务，而该服务可能依赖于另一个处于这些过渡状态之一的服务，则可以调用 WaitForStatus 方法以确保服务正确启动。

## 数据连接

数据连接节点使你能够连接到数据库并执行大量管理功能。你可以连接到各种数据源，包括任何版本的 SQL Server、Microsoft Access、Oracle 或通用 ODBC 数据源。图 9-11 显示了连接到 SQL Server 数据库的服务器资源管理器。

![](img/4b094f2fedf2a850ca45ab75a3c83389_333_0.png)

## 图 9-11

服务器资源管理器提供对可视数据库的访问，可视数据库允许你对连接的数据库执行大量管理功能。你可以创建数据库；添加和修改表、视图和存储过程；管理索引、执行查询，以及更多操作。第 26 章“可视数据库工具”介绍了数据连接功能的相关方面。

## SharePoint 连接

Visual Studio 2017 的一个有用功能是能够使用服务器资源管理器连接到 Microsoft Office SharePoint Server。此功能允许你导航和查看许多 SharePoint 资源和组件。服务器资源管理器仅对 SharePoint 资源提供只读访问权限——例如，你无法创建或编辑列表定义。尽管如此，在开发 SharePoint 应用程序时，在 Visual Studio 中随时访问这些信息仍然很有用。与服务器节点下的许多组件一样，你还可以将某些 SharePoint 资源直接拖放到 SharePoint 项目的设计器曲面上。

## 摘要

在本章中，你学习了如何使用服务器资源管理器来管理和使用计算机资源和服务。第 26 章继续讨论服务器资源管理器，更详细地介绍数据连接节点。

## 第三部分

### 深入探讨

- 第 10 章：单元测试
- 第 11 章：项目和项模板
- 第 12 章：管理源代码

## 10 单元测试

### 本章内容

- 从现有代码生成测试框架
- 对代码行为进行断言
- 在测试生命周期事件期间执行自定义代码
- 创建数据驱动测试
- 测试私有成员
- 使用实时单元测试

### 本章 WROX.COM 代码下载

本章的 wrox.com 代码下载可通过在 www.wrox.com 上搜索本书的 ISBN 编号（978-1-119-40458-3）找到。代码及任何相关支持文件位于本章各自的文件夹中。

应用程序测试是编写软件最重要的部分之一。关于软件维护成本的研究表明，如果软件缺陷进入生产环境，修复成本可能比在开发期间发现时高出 100 倍（来自 IBM 系统科学研究所的一份报告）。同时，大量测试工作涉及重复、枯燥且容易出错的任务，每次更改代码库时都必须执行。应对这一问题的最简单方法是生成可重复的自动化测试，这些测试可以由计算机按需执行。本章探讨了一种特定的自动化测试类型，该类型专注于系统的单个组件或单元。拥有一套自动化单元测试，使你能够验证各个组件在进行重大更改后仍能按指定方式工作。

Visual Studio 2017 内置了用于编写、执行和报告测试用例的框架。本章重点介绍如何创建、配置、运行和管理单元测试套件，以及如何添加支持以从一组数据驱动测试。

### 你的第一个测试用例

编写测试用例不易实现自动化，因为测试用例必须反映所开发软件的功能。事实上，有充分的理由反对自动化所有但最简单的单元测试。然而，在流程的几个步骤中，可以通过工具生成代码桩。为了说明这一点，请从一段简单的代码开始，学习编写能够完全覆盖代码的测试用例。场景是一个 Subscription 类，带有一个名为 CurrentStatus 的公共属性，该属性以枚举值形式返回当前订阅的状态：

```vb
Public Class Subscription
    Public Enum Status
        Temporary
        Financial
        Unfinancial
        Suspended
    End Enum

    Public Property PaidUpTo As Nullable(Of Date)

    Public ReadOnly Property CurrentStatus As Status
        Get
            If Not Me.PaidUpTo.HasValue Then Return
            Status.Temporary
            If Me.PaidUpTo > Now Then
                Return Status.Financial
            Else
                If Me.PaidUpTo >= Now.AddMonths(-3) Then
                    Return Status.Unfinancial
                Else
                    Return Status.Suspended
                End If
            End If
        End Get
    End Property
End Class
```

### C#

```c#
public class Subscription
{
    public enum Status
    {
        Temporary,
        Financial,
        Unfinancial,
        Suspended
    }

    public DateTime? PaidUpTo { get; set; }

    public Status CurrentStatus
    {
        get
        {
            if (this.PaidUpTo.HasValue == false)
                return Status.Temporary;
            if (this.PaidUpTo > DateTime.Today)
                return Status.Financial;
            else
            {
                if (this.PaidUpTo >= DateTime.Today.AddMonths(-3))
                    return Status.Unfinancial;
                else
                    return Status.Suspended;
            }
        }
    }
}
```

从代码片段可以看出，CurrentStatus 属性有四条代码路径需要测试。要测试此属性，你需要在新测试项目中创建一个名为 SubscriptionTest 的独立测试类，并向其中添加一个测试方法，该方法包含实例化 Subscription 对象、设置 PaidUpTo 属性并检查 CurrentStatus 属性是否包含正确结果所需的代码。然后继续添加测试方法，直到通过 CurrentStatus 属性的所有代码路径都已执行并测试完毕。

Visual Studio 2017 包含一个可用于帮助为现有类创建单元测试的工具。它会创建一个测试项目，以及若干用于对类进行基本步骤运行的方法。这在本章后面的“IntelliTests”部分中有所描述。但是，即使有生成单元测试的工具，你仍需了解什么使特定方法成为单元测试。Visual Studio 提供了一个运行时引擎，可以运行测试用例、监控其进度并报告测试的任何结果。因此，你只需编写代码来测试相关属性即可。

要查看测试类的基本模板，请确保在解决方案资源管理器中选中测试项目，然后选择“项目” > “添加单元测试”。这将创建一个测试类和一个测试方法。单元测试模板仅包含一个基本单元测试类，其中只有一个方法，如下面的代码示例所示。在本示例中，测试类已更改为 SubscriptionTest（而非默认的 UnitTest1），以指示正在测试的类：

### VB

```vb
Imports Microsoft.VisualStudio.TestTools.UnitTesting
<TestClass()>
Public Class SubscriptionTest

    <TestMethod()>
    Public Sub TestMethod1()
    End Sub
End Class
```

### C#

```c#
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;
[TestClass]
public class SubscriptionTest
{
    [TestMethod]
    public void TestMethod1()
    {
    }
}
```

虽然有许多可用于编写

