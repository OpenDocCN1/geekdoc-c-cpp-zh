

实际处理程序在清单 8.14 中显示。我们接收到的 EventArgs 包含一个 Conflict 对象，而该对象又包含行被拒绝的原因以及行本身。Conflict.ConflictType 属性包含原因，而 Conflict.ClientChange 属性包含一个未类型化的数据表，其中保存了被拒绝的行。

清单 8.14：同步错误处理程序

```
void FormDataApplyChangeFailed(
    object sender,
    ApplyChangeFailedEventArgs e)
{
    MessageBox.Show(
    string.Format(
    "{1}({2}).{0}({0})" +
    "{3}" +
    "{4}({5}).{0}",
    Environment.NewLine,
    "Conflict Type:",
    e.Conflict.ConflictType.ToString(),
    "CustomerID:",
    e.Conflict.ClientChange.Rows[0]
    ["CustomerID"].ToString(),
    "CompanyName:",
    e.Conflict.ClientChange.Rows[0]
    ["CompanyName"].ToString()));
}
```

图 8.33 显示了在服务器上同时插入一行，而设备上插入具有相同主键的一行的场景的结果。

![](img/2f1aa64dd495785f02701c4a6de4cd61_484_0.png)

图 8.33：显示失败的行

![](img/2f1aa64dd495785f02701c4a6de4cd61_485_0.png)

图 8.34：智能设备应用程序

这结束了我们关于开发数据同步服务的简要演示。图 8.34 和 8.35 分别图示了我们生成的智能设备应用程序和数据同步服务。

## 8.6.2.5 关于数据同步服务的一些结束说明

当需要为解决方案添加功能（例如自动冲突解决或业务逻辑）时，可以通过多种方式实现，这里提到了其中三种。

- 将逻辑添加到客户端程序中，例如我们使用简单的冲突检测逻辑所做的那样。这对于仅适用于此客户端的逻辑是一个很好的解决方案。
- 将逻辑添加到服务程序中。这是一个稍微不稳定的解决方案，因为如果未来的修改是通过重新运行配置数据同步向导生成的，可能需要重新完成。
- 从 Microsoft.Synchronization 类派生包含您功能的类，并在服务中使用这些类。这是一个适用于必须应用于数据的逻辑（无论操作该数据的应用程序是什么）的良好解决方案。

总之，数据同步服务执行以下操作：

- 为偶尔连接的应用程序收集的数据同步提供完整的解决方案

从/到图 8.34

客户端数据更改
应用的结果
服务器端数据更改
HTTP
(SyncAgent.Synchronize)

服务器端数据更改
应用的结果
客户端数据更改
控制信息
(时间戳和客户端 ID)

较少频繁：
快照数据和
元数据

![](img/2f1aa64dd495785f02701c4a6de4cd61_486_0.png)

图 8.35：数据同步服务

- 允许智能设备应用程序处理同步失败
- 将同步基础架构功能封装在 SyncAgent 对象及其包含的对象中
- 提供比 RDA 更多的功能（尽管更复杂）
- 与合并复制不同，它们由开发人员而非数据库管理员控制，这允许更多地应用业务逻辑

## 8.7 结论

有经验在 Windows 桌面上构建 SQL 应用程序的开发人员会发现 SQL Server Windows CE 版中有许多熟悉的内容。也就是说，您可以使用许多老牌工具，例如 SQL 数据库语句以及 ADOCE 和 OLEDB CE 编程接口。新的是 SQL Server CE 提供的用于将移动数据合并到中央数据存储中的连接模型。构建过 Web 应用程序的开发人员也会在这里发现许多熟悉的内容。SQL Server CE 提供了一个功能强大、面向客户端的数据库引擎，可让您协调移动设备（偶尔连接）与中央数据存储之间的数据移动。当然，它也可以作为独立数据库很好地运行。

本页故意留空

## 9 远程 API

前一章讨论了将移动系统连接到桌面和服务器系统的选项。本章介绍了远程 API (RAPI)，这是连接设备到桌面系统的另一种选项。

本章介绍 RAPI，这是一个在桌面系统上运行的 Win32 API，用于访问基于 Windows CE 的设备。大多数 RAPI 函数访问设备的对象存储，而少数其他函数则允许您连接，以便从桌面系统访问 Windows CE 系统的有趣方式。RAPI 依赖于 Windows 的两个基于桌面的扩展之一：ActiveSync（适用于 Windows XP 及更早版本）和 Windows 设备中心（适用于 Windows Vista 及更高版本）。我们假设您已安装这两个包中的一个。

### 9.1 RAPI 基础知识

Windows CE RAPI 是一个远程过程调用 (RPC) 设施。桌面程序（包括本机和托管程序）调用 RAPI 函数以在设备上产生某些结果。它不是通用 RPC 机制，而是专用的，因为它支持可能可用的所有设备端函数的一个子集。

许多 RAPI 函数访问存储的数据。例如，使用 RAPI，桌面端程序可以打开文件并读取和写入其内容，就像该文件在桌面上一样。RAPI 允许桌面程序打开系统注册表中的节点并创建键，以及读取和写入现有键上的值。您可以完全访问对象存储中的属性数据库，因此可以创建数据库、删除数据库、添加或删除数据库记录，以及读取或写入单个属性值。

RAPI 函数名称带有 Ce 前缀，以区别于非 RAPI 函数。例如，Win32 文件打开函数是 CreateFile；其 RAPI 等效函数是 CeCreateFile。打开后，读取文件的 RAPI 函数是 CeReadFile，关闭文件的 RAPI 函数是 CeCloseHandle。

一些 RAPI 函数具有与其设备端对应物的分层名称。这对于已具有 Ce 前缀的 CE 特定函数也是如此。这意味着，例如，CeReadRecordProps 既是桌面端 RAPI 函数的名称，也是设备端函数的名称。

### 9.1.1 可用的 RAPI 函数

RAPI 函数位于 Windows XP 和 Windows Vista 的 rapi.dll 文件中，安装 ActiveSync 时会将其安装到桌面系统。在 Windows Vista 上，安装 Windows Mobile Device Manager 时会安装此库。

我们将 78 个 RAPI 函数分为以下八组：

- 1. RAPI 支持
- 2. 运行程序/加载 DLL
- 3. 文件系统
- 4. 注册表
- 5. CE 属性数据库
- 6. 对象存储查询
- 7. 系统信息
- 8. 远程窗口

表 9.1 提供了每组的详细信息。虽然大多数 RAPI 函数在 Windows CE 中都有等效的 Win32 函数，但少数 RAPI 函数没有 Win32 等效函数，例如用于 RAPI 管理和支持的函数。在两种情况下——CeFindAllFiles 和 CeFindAllDatabases——函数是专门为提高性能而创建的。这两个函数在查询中访问用户定义的子集，从而允许更快地查询可用文件或数据库。

### 9.1.2 构建 .NET ActiveSync 应用程序

因为 ActiveSync 应用程序在桌面上运行，所以在 Visual Studio .NET 中构建它们时，您不会创建智能设备应用程序。相反，您可以选择各种桌面项目类型之一。您可以将 ActiveSync 应用程序构建为托管 (.NET) 应用程序或非托管 (Win32) 应用程序。本书不涵盖 Win32 方法，因为它在其他地方有所介绍。1 本章相反专注于构建托管代码 ActiveSync 应用程序。

表 9.1：可用的 RAPI 函数

| RAPI 函数 | 描述 |
| :--- | :--- |
| 组 1：RAPI 支持 | |
| CeRapiInit | 是阻塞初始化函数 |
| CeRapiInitEx | 是非阻塞初始化函数，在连接完成时返回一个会被设置信号的 Win32 事件句柄 |
| CeRapiUninit | 为 CeRapiInit 和 CeRapiInitEx 进行清理 |
| CeRapiGetError | 查询 RAPI 特定错误 |
| CeGetLastError | 查询非 RAPI 设备端错误（等效于 GetLastError） |
| CeRapiFreeBuffer | 是释放由各种函数（包括 CeFindAllFiles 和 CeFindAllDatabases）分配的缓冲区 |
| 组 2：运行程序/加载 DLL | |
| CeCreateProcess | 启动在 Windows CE 设备上运行的程序 |
| CeRapiInvoke | 在 Windows CE 设备上调用命名 Win32 动态链接库 (DLL) 中的命名函数。不支持对 DLL 的通用 RPC，因为被调用的函数必须采用特定参数集 |
| 组 3：文件系统 | |
| CeCloseHandle | 关闭通过调用 CeCreateFile（或通过 CeOpenDatabaseEx 打开的数据库）打开的文件 |
| CeCopyFile | 将设备上的文件复制到设备上的另一个位置（不在设备和桌面系统之间复制） |

