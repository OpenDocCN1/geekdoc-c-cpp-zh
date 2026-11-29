

![](img/05f0b38c2e0ae151aa45ed17b07ef887_108_0.png)

图 2-12 实例配置页面

- 12. 审查磁盘空间要求，然后单击“下一步”。
- 13. 审查服务帐户和排序规则设置，然后单击“下一步”。
- 14. 在“数据库引擎配置”页面上，选择身份验证模式以及哪些用户将担任 SQL Server 管理员角色。您还可以指定实例数据目录的选项以及是否为实例启用 FILESTREAM。
- 15. 单击两次“下一步”，然后单击“安装”。单击“关闭”以关闭安装向导。

要从命令行安装其他实例（无论是在带有传统 GUI 的受支持主机上，还是在 Windows Server 2008 R2 的兼容 Server Core 安装上），请使用带有 /Action=Install 和 /Features=SQLEngine 选项的 Setup.exe 命令。例如，要安装名为 Alternate 的数据库引擎其他实例，并将 Contoso\Kim_Akers 用户帐户设置为担任 SQL Server 管理员角色，请使用以下命令：

```
Setup.exe /qs /Action=Install /Features=SQL Engine /InstanceName=Alternate /
SQLSYSADMINACCOUNTS="Contoso\Kim_Akers" /IAcceptSQLServerLicenseTerms
```

> **考试提示**
> 
> 虽然可以更改默认排序规则，但此过程需要大量精力，通常添加具有不同默认排序规则的新实例更简单。您可以使用 CREATE DATABASE 语句的 COLLATE 子句创建具有不同排序规则的数据库，与默认排序规则无关。

## 快速检查

- 在故障转移群集上可以安装多少个 SQL Server 2012 实例？

## 快速检查答案

- 在故障转移群集上最多可以安装 25 个 SQL Server 2012 实例。

## 部署软件更新和修补程序管理

在已部署单个 SQL Server 2012 实例的计算机上，软件更新部署和修补程序管理非常简单：您可以配置 Windows Update 从 Microsoft Update 或组织的本地 Windows Server Update Services (WSUS) 服务器检索 SQL Server 2012 更新，也可以手动下载和部署更新。在已安装多个 SQL Server 2012 实例的主机计算机上部署更新更为复杂，因为每个实例都有自己的独立程序文件。部署更新时，请考虑以下事项：

- 必须同时更新与 SQL Server 2012 实例关联的所有功能。例如，如果在实例中部署了与数据库引擎一起的分析服务，则必须同时更新两者。

- 共享功能（如管理工具和集成服务）必须更新到最新更新。如果在同一主机上有两个实例的部署并且只想更新其中一个，则必须确保更新适用于共享功能。

- 安装实例时，可以将 SQL Server 指向包含更新文件的文件夹，或让安装过程从 Microsoft Update 服务器或本地 WSUS 服务器检索更新。还可以将更新集成到 SQL Server 2012 安装介质中。

在部署更新之前，应执行以下操作：

- 备份 master、msdb 和 model 数据库，以确保在出现问题时可以回滚到之前的配置。

- 备份分析服务数据库、配置文件和存储库。

- 验证系统数据库是否有足够的可用空间（如果未配置自动增长）。每个系统数据库应有 500 KB 或更多可用空间。可以在 master 和 msdb 数据库上运行 sp_spaceused 存储过程来确定可用空间的大小。

- 停止与 SQL Server 2012 建立连接的服务和应用程序，例如 SQL Server Management Studio 和 SQL Server Data Tools。

请记住，服务器上的每个实例都有自己的独立程序文件。这意味着，如果在同一主机服务器上部署了多个 SQL Server 2012 实例，则在应用更新和服务包时必须小心。您需要选择是更新所有实例还是仅更新特定实例。可以使用数据库的图形安装程序控制要更新的实例。图 2-13 显示了在存在两个数据库引擎实例时，将服务包 1 应用于 SQL Server 2008 R2 部署的情况。SQL Server 2012 很可能使用相同的界面。

![](img/05f0b38c2e0ae151aa45ed17b07ef887_110_0.png)

### 图 2-13 SQL Server 2008 R2 服务包 1

您还可以通过从命令行启动更新来管理要更新的实例。要更新单个 SQL Server 2012 实例及所有共享组件，请使用 InstanceName 参数或 InstanceID 参数。例如，要更新实例 ALTERNATE，请使用：

```
<package_name>.exe /qs /IAcceptSQLServerLicenseTerms /Action=Patch /InstanceName=ALTERNATE
```

要更新主机计算机上所有 SQL Server 2012 实例及所有共享组件，请使用以下命令：

```
<package_name>.exe /qs /IAcceptSQLServerLicenseTerms /Action=Patch /AllInstances
```

要仅更新 SQL Server 共享组件而不更新特定数据库实例，请使用以下命令：

```
<package_name>.exe /qs /IAcceptSQLServerLicenseTerms /Action=Patch
```

您还可以使用命令行从特定实例及所有共享组件中删除更新。例如，要从实例 ALTERNATE 中删除更新，请使用：

```
<package_name>.exe /qs /IAcceptSQLServerLicenseTerms /Action=RemovePatch /InstanceName=ALTERNATE
```

删除更新时，请确保以应用更新的相反顺序删除更新。例如，如果按 A、B 然后 C 的顺序应用了更新，则需要按 C、B 然后 A 的顺序删除它们。

### 更多信息：安装更新

您可以在 http://msdn.microsoft.com/en-us/library/dd638066.aspx 上了解有关安装更新的更多信息。

## 配置资源调控器

资源调控器是 SQL Server 2012 功能，可让您在 SQL Server 2012 数据库引擎实例内对 CPU 和内存资源的消耗设置限制。资源调控器有以下限制：

- 仅可将其与 SQL Server 数据库引擎配合使用。不能使用资源调控器来管理分析服务、集成服务或报表服务的系统资源。
- 不能使用资源调控器在 SQL Server 数据库引擎实例之间执行工作负载监视或工作负载管理。
- 资源调控器仅适用于 SQL Server 2012 数据库引擎管理的 CPU 带宽和内存。
- 联机事务处理 (OLTP) 查询通常很短，且不会使用 CPU 足够长的时间以使资源调控器约束适用。

可以使用以下方法启用资源调控器：

- 在 SQL Server Management Studio 中，展开“管理”节点，编辑资源调控器属性，并选择“启用资源调控器”，如图 2-14 所示。

![](img/05f0b38c2e0ae151aa45ed17b07ef887_111_0.png)

图 2-14 启用资源调控器

- 使用以下 Transact-SQL 语句：

```
ALTER RESOURCE GOVERNOR RECONFIGURE;
GO
```

要使用 SQL Server Management Studio 禁用资源调控器，请编辑资源调控器属性，并在“资源调控器属性”对话框中清除“启用资源调控器”复选框。也可以使用以下 Transact-SQL 语句禁用资源调控器：

```
ALTER RESOURCE GOVERNOR DISABLE;
GO
```

### 更多信息：资源调控器

您可以在 http://msdn.microsoft.com/en-us/library/hh933866(v=SQL.110).aspx 上了解有关资源调控器的更多信息。

## 资源池

资源池表示可用于 SQL Server 2012 数据库引擎实例的物理资源子集。每个资源池可以托管一个或多个工作负载组。当会话开始时，资源调控器分类器会将会话分配给工作负载组。会话通过资源池使用分配给工作负载组的资源运行。SQL Server 有两个内置资源池：内部资源池和默认资源池。可根据需要添加其他用户定义的资源池。内部资源池和默认资源池具有以下功能：

- 内部池表示 SQL Server 实例使用的资源。不能更改内部池，且内部池的资源消耗不受限制。内部池中的工作负载对服务器功能至关重要。资源调控器使内部池能够对其他池施加压力，即使这意味着违反为这些池设置的限制。

- 默认池是第一个预定义用户池。可以修改默认组以添加更多用户定义的组，但不能删除默认组。

资源池有两个组件。第一个组件是独占的，不与其他池重叠。这允许为每个资源池进行最小资源预留。第二个组件与其他池共享，用于定义最大资源消耗。通过为处理器和内存资源指定最小值 (MIN) 或最大值 (MAX) 来分配资源。所有资源池中 MIN 值的总和不能超过服务器资源的 100%。MAX 值必须大于 MIN 值，最高可达 100%。如果为任何资源池分配了 MIN 值，则其他池的 MAX 值不能超过所有其他池的 MIN 值总和从 100% 中减去的值。例如，如果将默认池和内部池的 MIN 值设置为 10%，则第三个池的 MAX 值将自动调整为服务器资源的 80%。

