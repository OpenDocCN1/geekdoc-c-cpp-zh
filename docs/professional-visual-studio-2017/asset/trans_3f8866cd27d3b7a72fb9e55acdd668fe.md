

```
Me.customerTableAdapter.Fill(this.cRMDataSet.Customer)
End Sub
```

### C#

```
private void LocalForm_Load(object sender, RoutedEventArgs e)
{
    this.customerTableAdapter.Connection.ConnectionString =
    QuickCRM.Properties.Settings.Default.LocalCRMConnectionString;
    this.customerTableAdapter.Fill(this.cRMDataSet.Customer);
}
```

此时，您可以运行应用程序。在简短的暂停（正在进行预配）后，MainWindow 将显示。单击“服务器数据”按钮以显示服务器窗体。在数据库中修改若干条记录。关闭窗体并单击“本地数据”按钮。修改后的数据可见。关闭本地窗体并再次单击“服务器数据”按钮。在服务器窗体中，更改现有记录。完成后，关闭窗体并重新打开本地窗体。您的更改不存在；但是，当您单击添加到工具栏的按钮（基本上执行刷新操作）时，新数据和更改后的数据将变得可见。

> 注意
> 如果在执行 Synchronize 方法时收到 SyncException，指示未注册 COM 类，则可能有几个原因。首先，如果您在 64 位平台上运行，请确保已安装 64 位版本的 Sync Framework。另外，如果您在 64 位平台上尝试为 32 位计算机创建应用程序，请确保已安装 32 位版本的 Sync Framework。

## 多层架构上的同步服务

到目前为止，整个同步过程都在客户端应用程序中通过与服务器的直接连接进行。偶尔连接应用程序的目标之一是通过任何连接同步数据，无论是企业内联网还是公共互联网。不幸的是，使用当前应用程序时，您需要公开 SQL Server 以便应用程序可以连接到它。这显然是一个安全漏洞，您可以通过采用更分布式的方法来解决它。Sync Services 在设计时就考虑到了这一点，使服务器组件可以隔离为可在同步期间调用的服务。

Sync Services 支持分离同步过程，以便可以在自定义提供程序中实现到任一端点的通信。从 N-Tier 应用程序的角度来看，提供程序的实际实现可以通过 WCF 服务（例如）来完成，而不是直接数据库连接。为此，您需要创建一个实现构成 Sync Service 的四个方法的 WCF 服务，如以下 IServicesCRMCacheSyncContract 接口所示：

```
VB
<ServiceContractAttribute()>
Public Interface IServicesCRMCacheSyncContract
    <OperationContract()>
    Function ApplyChanges(ByVal groupMetadata As
SyncKnowledge, _
        ByVal dataSet As DataSet, _
        ByVal syncSession As SyncSession)
    As SyncContext
    <OperationContract()>
    Function GetChanges(ByVal groupMetadata As SyncKnowledge,
_
        ByVal syncSession As SyncSession) As
    SyncContext
    <OperationContract()>
    Function GetSchema(ByVal tableNames As Collection(Of
String), _
        ByVal syncSession As SyncSession) As
    SyncSchema
    <OperationContract()>
    Function GetServerInfo(ByVal syncSession As SyncSession)
    As ServerInfo
End Interface
```

现在，创建一个从 SyncProvider 基类派生的自定义提供程序类。在自定义类中，您可以重写基类中的一些方法，并通过 WCF 服务代理调用相应的方法。构建类后，您可以将 Sync Orchestrator 上的远程提供程序设置为自定义 `SyncProvider` 类的新实例。现在，当您调用 `Synchronize` 时，Sync Services 使用远程提供程序来调用 WCF 服务上的方法。WCF 服务随后与服务器数据库通信以执行同步逻辑。

## 摘要

在本章中，您已了解如何使用 Microsoft Sync Framework 构建偶尔连接的应用程序。虽然构建此类应用程序时还有其他注意事项，例如如何检测网络连接，但您已了解如何同步数据和架构，以及如何将客户端和服务器组件分离到不同的应用程序层。有了这些知识，您可以开始使用此技术构建更丰富的应用程序，这些应用程序可以在任何使用位置继续工作。

## 第 25 章 SharePoint

### 本章内容

- 设置 SharePoint 开发环境
- 创建 SharePoint 项目
- 运行 SharePoint 应用程序

### 本章的 WROX.COM 代码下载

本章的 wrox.com 代码下载可通过在 www.wrox.com 上搜索本书的 ISBN 号（978-1-119-40458-3）找到。代码及任何相关支持文件位于本章各自的文件夹中。

SharePoint 是 Microsoft 最强大的产品线之一，是一组相关产品和技术，广泛服务于文档和内容管理、基于 Web 的协作以及搜索等领域。SharePoint 也是一个灵活的应用程序托管平台，使您能够开发和部署从单个 Web 部件到完整 Web 应用程序的所有内容。本章将讨论您可以期待的一些出色功能。

从开发角度来看，SharePoint 支持两种不同的应用程序模型。旧版模型涉及直接使用 SharePoint 的基本构建块，从而可以以编程方式创建和操作列表和项。但是存在第二种模型，即应用模型，它增加了开发人员可用的选项。您可以访问 SharePoint 的相同构建块（尽管是通过不同的界面），但您的应用程序可以托管在 SharePoint 之外。

在深入了解 Visual Studio 2017 中可用于支持 SharePoint 开发的内容之前，本章将花些时间查看选项。然后，您在 Visual Studio 中需要做出的选择将被置于适当的上下文中。

### SharePoint 执行模型

在创建 SharePoint 应用程序时，需要解决一个根本问题：我的代码将在哪里运行？有三种可能的答案，您的应用程序要求决定了正确的选择以及您希望面向的 SharePoint 版本。

### 场解决方案

场解决方案（也称为托管解决方案）部署在 SharePoint 环境的服务器端。换句话说，编译后的程序集和其他资源安装在 SharePoint 服务器上。当应用程序运行时，它在 SharePoint 工作进程本身（w3wp.exe）中执行。这使您的应用程序可以访问完整的 SharePoint 应用程序编程接口（API）。

部署本身可以采用两种形式之一。使用完全信任执行模型时，程序集安装到 SharePoint 服务器的全局程序集缓存（GAC）中。对于部分信任执行模型，程序集放置在 SharePoint 服务器 IIS 文件结构中的 bin 文件夹内。在这两种情况下，安装都在服务器本身上执行。

许多管理员对程序集部署在服务器上且应用程序在 SharePoint 内运行这一事实感到不安。由于与 SharePoint 紧密集成，开发不良的应用程序可能会严重（且负面地）影响整个 SharePoint 场。因此，一些公司禁止使用场解决方案。

### 沙盒解决方案

沙盒解决方案是为了回应管理员对场解决方案的顾虑而引入的。其最大的好处是，它不是部署到服务器上的 GAC 或 `bin` 文件夹，而是部署到 SharePoint 内部的专用库中。作为起点，这意味着不需要将可执行代码部署到 SharePoint 服务器。这也意味着您不再需要拥有 SharePoint 管理员权限才能部署应用程序。解决方案部署到站点集中，因此站点集上的管理员权限就足够了。但是，这种应用程序开发模式自 SharePoint 2016 起已被弃用。原因是引入第三种模式（即应用模型）提供了沙盒解决方案的优点（不部署到 GAC，应用程序不在 SharePoint 服务器本身上执行），同时避免了其局限性（仅可用 SharePoint 功能的子集）。因此，虽然 Visual Studio 确实包含适用于 SharePoint 2013 的沙盒解决方案模板，但建议使用第三种模式（即应用模型）来替代沙盒解决方案。

### 应用模型

SharePoint 2016（以及 SharePoint 2013）包含应用模型。作为执行模型，它与早期版本 SharePoint 支持的模型有显著不同。最大的变化是，应用程序中的任何代码都不会部署到 SharePoint 服务器。相反，您需要创建一个单独的 Web 应用程序，并将其托管在自己的服务器上。然后将该应用程序合并到 SharePoint 服务器页面中，使其看起来像是 SharePoint 站点的一部分。应用模型的核心是 SharePoint 应用用于与 SharePoint 通信的几个对象模型。有一个 JavaScript 版本（称为客户端对象模型或 CSOM）和一个服务器端版本（将在托管 Web 应用程序的服务器上运行，而不是在 SharePoint 服务器上）。这两种模型都使用 SharePoint 公开的基于 REST 的 API 来访问任何 SharePoint 数据或功能。但是，如果应用程序不在 SharePoint 服务器内运行，

