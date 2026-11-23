

表存储是一种非常灵活的数据存储机制，对于记录型数据，它应被视为您的首选选项。不过，它确实存在一些限制。实体的最大大小为 1MB；实体上的属性最大数量为 252（所有实体都会添加三个系统属性）；并且属性名称区分大小写。可用的属性类型如下：

- 二进制
- 布尔值
- 日期时间
- 双精度浮点数
- 全局唯一标识符
- 32 位整数
- 64 位整数
- 字符串

如上所述，每个实体都会添加三个系统属性：

- PartitionKey — 这是一个用于在表中对实体进行分组的键值。您几乎可以将其视为表中的子集合或一种排序，因为具有相同 PartitionKey 的实体在表中会被逻辑地分组在一起。这是一个字符串值，最大为 1KB。开发人员负责创建和维护这些键值。
- RowKey — 另一个用于在分区内唯一标识实体的键值。开发人员负责创建和维护这些键值。与 PartitionKey 类似，这是一个字符串值，最大大小为 1KB。
- Timestamp — 每当实体被修改时，此值都会更新。

与 Blob 存储类似，您可以使用 ADO.NET Data Services 客户端访问表。访问给定实体的 URL 类似于以下内容：

```
http://(your account).table.core.windows.net/(your table)(PartitionKey='(value)', RowKeys='(value)')
http://127.0.0.1:10002/devstoreaccount1/(your table)(PartitionKey='(value)', RowKeys='(value)')
```

同样，第一个 URL 方案用于生产环境，第二个用于开发环境。如果您的存储需求需要更多空间，或者您更喜欢 SQL 接口，则应查看 SQL Azure 以进行数据存储（请参阅下一节关于 SQL Azure 的内容）。

## 队列

与 Blob 和表不同，Azure 的队列服务不用于直接存储项目。相反，它们用作通信机制，通常在 Web 角色与一个或多个辅助角色之间，或在两个辅助角色之间使用。队列的工作方式与 Microsoft 消息队列 (MSMQ) 非常相似，即您在一端提交消息，它保证会从另一端出来。但是，与 MSMQ 不同，消息不保证按提交的相同顺序出来。它们也不保证只被处理一次。因此，您的处理代码应对多次更改采取相当防御性的措施。

提交到队列的实际消息限制很少。它可以是字符串、一块数据，或指向存储在 Blob 或表存储中的项目的 URL。唯一的主要限制是其大小必须小于 8KB。

如果您有多个辅助角色（甚至多个辅助角色实例）在处理同一个队列，您可能担心消息会被多个实例读取。幸运的是，Azure 队列提供了一种非常简单的机制来防止这种情况。一旦辅助角色从队列中读取了消息，该消息在 30 秒内对所有其他辅助角色不可见。在此期间，辅助角色可以执行使用消息所需的任何处理。作为该处理的一部分，辅助角色应从队列中删除消息，以防止其他辅助角色在 30 秒后读取该消息。

与 Blob 和表存储一样，您使用 WCF Data Services 客户端来创建和访问队列。

```
http://your_account.queue.core.windows.net/(queue)/messages
http://127.0.0.1:10001/devstoreaccount1/(queue)/messages
```

## SQL Azure

在 Windows Azure 的最初几个预览版中，上述三种存储机制是唯一可用的。但是，许多开发人员更喜欢使用 SQL 数据库，因此 Azure 开发人员创建了 SQL Azure。这为您提供了熟悉的编程模型，使您能够使用 ADO.NET 和 LINQ 访问数据库，同时仍能实现云的可扩展性。基本上，使用 SQL Azure 而非其他存储服务的唯一缺点是，它比单纯的 Windows Azure 增加了额外费用。

但是，本地 SQL Server 与 SQL Azure 之间存在一些显著差异：

- 您无法访问数据库的物理配置。也就是说，您无法设置文件的存储位置或配置。此外，以文件作为参数的 T-SQL 命令（例如 sp_attach_db）不可用。
- 您无法访问数据库的备份或还原命令。
- SQL Server Profiler 不可与 SQL Azure 数据库一起使用。
- SQL Azure 不支持 CLR 用户定义类型。
- 您不能使用 text、ntext 或 image 数据类型。

您使用 SQL Azure 数据库的方式与使用其他 SQL Server 数据库相同。您可以使用命令行工具 sqlcmd 操作数据库，或者如果您更喜欢图形用户界面，可以使用 SQL Server Management Studio。

> 要使用 SQL Server Management Studio 访问数据库，您必须运行 SQL Server 2008 R2 November 2009 CTP（或更高版本）的工具。

此外，开发人员创建了许多工具来简化使用 SQL Azure。其中最有用的一个是 Microsoft Sync Framework Power Pack for SQL Azure（除了拥有微软越来越以之闻名的那些极长名称之外），它允许您将网络上的数据库与运行在 SQL Azure 中的数据库进行同步。这使用了您在使用 SQL Server Compact 时所见的同一 Sync Framework（请参阅第 12 章），并使您能够选择要同步的表（请参阅图 E-8）。

![](img/855329d412afe94041d9d66af91073f1_1255_0.png)

图 E-8

虽然 SQL Azure 为其他存储机制提供了熟悉且强大的替代方案，但请记住，它是按现有服务之外单独计费的。此外，您需要单独注册以申请 SQL Azure 应用程序密钥，与 Windows Azure 账户密钥分开。

## 计算服务

除了公共接口和数据存储之外，大多数应用程序还需要一些处理。当然，此处理可以包含在其他两个组件中。但是，有时您的应用程序需要更长时间运行或异步处理。例如，您可能需要对大量数据进行一些分析，例如对数据仓库进行销售分析，或将视频转换为其他格式。

或者，您的应用程序可能需要定期轮询外部数据源。在这种情况下，将此功能包含在用户界面中不是个好主意。相反，您可以使用 Azure 计算服务来执行这些操作。这提供了高度可扩展的处理，按实际使用量计费（即按 CPU 小时计费）。这就像为您的应用程序提供了一台高度可扩展的超级计算机。

如前所述，在队列部分中，您通过队列与辅助角色进行通信。由于计算服务完全由辅助角色组成，因此您使用队列与计算服务进行通信。您通过向队列添加消息来发送计算所需的数据。在计算服务中运行的辅助角色从队列中检索第一条可用消息并执行所需的处理，然后删除消息以防止其他辅助角色检索它。然后，辅助角色可以使用其他存储服务根据需要保存数据。

## Windows Azure Tools for Visual Studio

在使用 Windows Azure 创建解决方案之前，您必须先安装 Windows Azure Tools for Visual Studio。您可以通过单击 File → New Project（请参阅图 E-9）来访问此安装。选择 Enable Windows Azure Tools 选项将把您引导至 Microsoft 下载中心以下载这些工具的当前版本。

![](img/855329d412afe94041d9d66af91073f1_1256_0.png)

图 E-9

> 要运行 Windows Azure 的开发环境，您需要以管理员身份运行 Visual Studio 2010。否则，当您尝试运行应用程序时，将看到图 E-10 所示的错误消息。要在 Windows Vista 或 Windows 7 中以管理员身份运行 Visual Studio，请右键单击图标并选择以管理员身份运行。此时，您可能需要输入用户 ID 和密码。

此外，为了将应用程序部署到云端，您需要获取一个开发者密钥。此密钥也用于所有数据请求。目前，您可以通过访问 http://go.microsoft.com/fwlink/?LinkId=129453 来获取密钥。但是，使用 Windows Azure Tools for Visual Studio 进行开发不需要此密钥，只有在将应用程序部署到生产服务器时才需要。

![](img/855329d412afe94041d9d66af91073f1_1257_0.png)

您需要退出 Visual Studio 才能安装这些工具。运行安装程序后，您将看到创建 Azure 服务的选项（请参阅图 E-11）。

![](img/855329d412afe94041d9d66af91073f1_1257_1.png)

## 创建 Windows Azure 项目

要探索使用 Windows Azure 创建应用程序时可用的功能，请创建一个名为 CloudToDo 的新项目。

选择该选项后，将进入新建云服务项目对话框（请参阅图 E-12）。该对话框使您能够选择要创建的初始服务类型。当然，您可以稍后向项目中添加其他服务。

![](img/855329d412afe94041d9d66af91073f1_1257_2.png)

