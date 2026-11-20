

如果在主副本上使用异步提交模式，或者唯一可用的副本使用异步提交模式。

若要使用 SQL Server Management Studio 执行手动故障转移，请执行以下步骤：

- 1. 连接到承载你要设为主副本的可用性组的从副本的服务器实例。
- 2. 右键单击可用性组，然后单击“故障转移”。这将启动“故障转移可用性组”向导。
- 3. 在“选择新主副本”页（如图 8-17 所示）上，选择要执行故障转移的实例，然后单击“下一步”。

![](img/59f8a99a90772f125fba7c8bc5614a94_375_0.png)

图 8-17 手动故障转移

你可以在要设为主实例的副本实例上使用带有 FAILOVER 选项的 ALTER AVAILABILITY GROUP 语句。例如，要执行 AG-Alpha 可用性组的手动故障转移，请执行以下语句：

```
ALTER AVAILABILITY GROUP AG-Alpha FAILOVER;
```

你可以使用 Switch-SqlAvailabilityGroup PowerShell cmdlet 执行手动故障转移。例如，要将可用性组 AG-Alpha 手动故障转移到 SQL-D\AlwaysOn 实例，请执行以下命令：

```
Switch-SqlAvailabilityGroup -Path SQLSERVER:\SQL\<SQL-D\AlwaysOn\AvailabilityGroups\AG-Alpha
```

若要使用 SQL Server Management Studio 执行强制故障转移，请执行以下步骤：

- 1. 连接到承载你要设为主副本的可用性组的从副本的服务器实例。
- 2. 右键单击可用性组，然后单击“故障转移”。这将启动“故障转移可用性组”向导。
- 3. 在“选择新主副本”页上，选择要执行故障转移的实例。
- 4. 在“确认潜在数据丢失”页（如图 8-18 所示）上，选择“单击此处确认带有潜在数据丢失的故障转移”，然后单击“下一步”。

![](img/59f8a99a90772f125fba7c8bc5614a94_376_0.png)

图 8-18 确认潜在数据丢失

你可以在要设为主实例的副本实例上使用带有 FORCE_FAILOVER_ALLOW_DATA_LOSS 选项的 ALTER AVAILABILITY GROUP 语句来强制故障转移。例如，要强制 AG-Alpha 可用性组故障转移，请执行以下语句：

```
ALTER AVAILABILITY GROUP AG-Alpha FORCE_FAILOVER_ALLOW_DATA_LOSS;
```

你可以使用带有 AllowDataLoss 选项的 Switch-SqlAvailabilityGroup PowerShell cmdlet 来强制故障转移。例如，要将可用性组 AG-Alpha 强制故障转移到 SQL-D\AlwaysOn 实例，请执行以下命令：

```
Switch-SqlAvailabilityGroup -Path SQLSERVER:\SQL-D\AlwaysOn\AvailabilityGroups\AG-Alpha -AllowDataLoss
```

如果你不希望收到提示（例如在脚本中使用命令时），也可以在上述 PowerShell 命令中使用 Force 选项。

**更多信息 故障转移模式**
你可以在 http://msdn.microsoft.com/en-us/library/hh213151.aspx 上了解有关故障转移模式的更多信息。

## 配置可读的从副本

可读的从副本可以处理数据库访问的只读请求，从而使你能够将只读工作负载从主副本卸载。你可以从“可用性组属性”对话框中将从副本配置为可读，如图 8-19 所示。配置可读的从副本时有三个选项：否、是和仅读取意向。是与读取意向之间的区别在于，当你配置读取意向时，仅允许对从副本上的从数据库建立只读连接。当你配置“是”时，允许所有连接到从副本上的从数据库，但仅限于读取访问。

![](img/59f8a99a90772f125fba7c8bc5614a94_377_0.png)

图 8-19 可读的从副本

你可以使用带有 SECONDARY_ROLE 选项的 ALTER AVAILABILITY GROUP Transact-SQL 语句为副本配置可读的从副本属性。

更多信息 可读的从副本

你可以在 http://msdn.microsoft.com/en-us/library/ff878253.aspx 上了解有关可读的从副本的更多信息。

## 快速检查

- 当副本位于地理位置分散的站点时，哪种可用性模式更合适？

## 快速检查答案

- 异步提交模式更适合分布在地理位置分散拓扑中的可用性副本。

## 部署 AlwaysOn 可用性组

即使你已在 Windows Server 故障转移群集上部署所需的实例，部署 AlwaysOn 可用性组也涉及按顺序执行多项任务。这些任务如下：

- 创建镜像终结点
- 启用 AlwaysOn
- 创建可用性组
- 创建可用性组侦听器
- 添加从副本

## 创建 AlwaysOn 终结点

除非你为每个 SQL Server 服务使用基于域的帐户，否则必须在创建 AlwaysOn 可用性组之前创建镜像终结点。如果你为将参与可用性组的所有 SQL Server 服务使用基于域的帐户，数据库引擎可以在可用性组创建过程中自动创建适当的镜像终结点。

在创建终结点之前，请检查实例上是否已有终结点，因为一个实例上只能有一个镜像终结点。你可以通过查询 sys.database_mirroring_endpoints 目录视图来检查实例上是否存在任何镜像终结点。

**注意 镜像终结点**

如果你使用 SQL Server 服务帐户的域帐户形式，则只能使用采用 Windows 身份验证的镜像终结点。如果你将本地帐户与 SQL Server 服务一起使用，则应配置基于证书的身份验证。你在第 7 章中了解了如何创建镜像终结点。

你可以从 SQL Server PowerShell 模块使用 New-SqlHadrEndpoint cmdlet 创建终结点。例如，要在实例 SQL\A\ALTERNATE 上创建名为 AlwaysOnEndpoint 且使用 TCP 端口 7028 的终结点，请发出以下命令：

```
$endpoint = New-SqlHadrEndpoint AlwaysOnEndpoint -Port 7028 -Path SQLSERVER:\SQL\SQL-A\ALTERNATE
```

创建终结点后，必须启动该终结点。你可以使用 Set-SqlHadrEndpoint cmdlet 执行此操作。例如，要启动前面示例中创建的终结点，请发出以下命令：

```
Set-SqlHadrEndpoint -InputObject $endpoint -State "Started"
```

**更多信息 创建 AlwaysOn 终结点**

你可以在 http://msdn.microsoft.com/en-us/library/hh510204.aspx 上了解有关为 AlwaysOn 创建镜像终结点的更多信息。

## 启用 AlwaysOn 可用性组

在创建 AlwaysOn 可用性组之前，必须在实例级别启用 AlwaysOn 可用性组功能。若要在实例上启用 AlwaysOn 可用性组，请执行以下步骤：

- 1. 在 SQL Server 配置管理器中，导航到 SQL Server 服务节点。
- 2. 右键单击与要在其上启用 AlwaysOn 可用性组的实例相关的 SQL Server 服务。
- 3. 在“AlwaysOn 高可用性”选项卡上，选择“启用 AlwaysOn 可用性组”，如图 8-20 所示。

此选项卡还应显示节点所属的故障转移群集的名称。

![](img/59f8a99a90772f125fba7c8bc5614a94_380_0.png)

图 8-20 启用 AlwaysOn

- 4. 现在必须重新启动 SQL Server 服务才能启用 AlwaysOn。启用 AlwaysOn 可用性组时，应一次只启用一个实例。然后应等待 SQL Server 服务重新启动后，再在将参与可用性组的其他实例上启用 AlwaysOn。

你还可以使用 SQL Server PowerShell 和 Enable-SqlAlwaysOn cmdlet 启用 AlwaysOn。例如，要在服务器 SQL-B 上的 ALTERNATE 实例上启用 AlwaysOn，请发出以下命令：

```
Enable-SqlAlwaysOn -Path SQLSERVER:\SQL\SQL-B\ALTERNATE
```

如果你选择在数据库引擎实例上禁用 AlwaysOn（无论是使用 Disable-SqlAlwaysOn PowerShell cmdlet 还是使用 SQL Server 配置管理器），都必须重新启动关联的 SQL Server 服务。

**更多信息 启用 AlwaysOn**

你可以在 http://msdn.microsoft.com/en-us/library/ff878259.aspx 上了解有关启用 AlwaysOn 的更多信息。

## 创建可用性组

在数据库引擎实例级别启用 AlwaysOn 后，你可以创建可用性组。若要使用 SQL Server Management Studio 创建可用性组，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，在承载主副本的实例上，展开 AlwaysOn 高可用性节点。
- 2. 右键单击可用性组，然后单击新建可用性组向导。

