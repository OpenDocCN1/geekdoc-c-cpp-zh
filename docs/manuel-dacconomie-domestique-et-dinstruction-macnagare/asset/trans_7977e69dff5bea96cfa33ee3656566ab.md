

> **关于备份复制数据库的更多信息**
> 您可以在 http://msdn.microsoft.com/en-us/library/ms151152.aspx 上了解有关备份复制数据库的更多信息。

## 备份镜像数据库

创建镜像会话时，只能备份主数据库。不能在镜像会话中备份镜像数据库。在备份主数据库时，不能使用 BACKUP LOG WITH NORECOVERY 选项。

> **关于备份镜像数据库的更多信息**
> 您可以在 http://msdn.microsoft.com/en-us/library/ms191235.aspx 上了解有关备份镜像数据库的更多信息。

## 备份 AlwaysOn 副本

在 AlwaysOn 可用性组中备份副本的方式取决于在可用性组级别应用的自动备份首选项设置。配置可用性组备份首选项时，可以从以下选项中进行选择，如图 11-18 所示：

- **优先辅助副本** 这是默认设置。备份应仅在辅助副本上发生，这样如果主副本是唯一在线的副本，则可以在主副本上进行备份。
- **仅辅助副本** 所有自动备份都在辅助副本上发生。如果主副本是唯一在线的副本，则不应进行备份。
- **主副本** 备份应始终在主副本上进行。这样允许进行差异备份。
- **任意副本** 备份可以在可用性组中的任何副本上发生。自动备份在选择副本作为备份目标时，使用首选项中应用的备份优先级设置。

![](img/59f8a99a90772f125fba7c8bc5614a94_519_0.png)

### 图 11-18 AlwaysOn 备份首选项

可以通过将 AUTOMATED_BACKUP_PREFERENCE 选项与 ALTER AVAILABILITY GROUP 语句结合使用来更改备份首选项。例如，要将 AG_ALPHA 可用性组配置为仅在辅助副本上进行备份，请执行以下语句：

```
ALTER AVAILABILITY GROUP [AG_ALPHA] SET (
    AUTOMATED_BACKUP_PREFERENCE = SECONDARY_ONLY
);
```

在辅助副本上，仅完全支持 BACKUP LOG 操作。您还可以对数据库、文件或文件组执行仅复制完整备份。不能对活动的 AlwaysOn 辅助副本执行差异备份。只有在辅助副本能够与主副本通信且处于 SYNCHRONIZED 或 SYNCHRONIZING 状态时，才能在辅助副本上执行备份。

> **关于备份 AlwaysOn 辅助副本的更多信息**
> 您可以在 http://msdn.microsoft.com/en-us/library/hh245119.aspx 上了解有关备份 AlwaysOn 辅助副本的更多信息。

## 使用数据库检查点

数据库检查点将内存中所有修改的页写入磁盘，然后将该信息记录在事务日志中。数据库引擎会自动管理检查点；通常，每分钟发生一次检查点。

可以通过配置恢复间隔设置在实例级别更改数据库检查点的频率，如图 11-19 所示。还可以使用 sp_configure 存储过程和 recovery interval (min) 选项配置恢复间隔。可以通过将 SET TARGET_RECOVERY_TIME 参数与 ALTER DATABASE 语句结合使用来更改数据库级别的检查点频率。

![](img/59f8a99a90772f125fba7c8bc5614a94_520_0.png)

### 图 11-19 恢复间隔

> **关于数据库检查点的更多信息**
> 您可以在 http://msdn.microsoft.com/en-us/library/ms189573.aspx 上了解有关数据库检查点的更多信息。

## 使用备份设备

SQL Server 支持将备份写入本地卷、网络共享和兼容的磁带驱动器。可以通过执行以下步骤创建备份设备：

- 1. 在 SQL Server Management Studio 中，展开 Server Objects 文件夹。
- 2. 右键单击 Backup Devices 节点，然后选择 New Backup Device。
- 3. 在 Backup Device 页（如图 11-20 所示）上，提供设备名称。如果备份到文件位置，请提供文件名和路径。

![](img/59f8a99a90772f125fba7c8bc5614a94_521_0.png)

### 图 11-20 备份设备示例

> **注意 磁带驱动器**
> 仅在连接了磁带驱动器时，磁带驱动器选项才可用。

可以通过使用 sp_addumpdevice 存储过程从 Transact-SQL 创建备份设备。例如，要创建名为 Alpha-Backup 且使用文件 c:\backup\alpha-backup.bak 位置的新备份设备，请执行以下语句：

```
EXEC sp_addumpdevice 'disk', 'Alpha-Backup', 'c:\backup\alpha-backup.bak'
```

创建备份设备后，可以直接备份到该设备。例如，要将 AdventureWorks2012 数据库备份到前面代码示例中创建的备份设备，请执行以下语句：

```
BACKUP Database AdventureWorks2012 to [Alpha-Backup];
```

> **关于备份设备的更多信息**
> 您可以在 http://msdn.microsoft.com/en-us/library/ms179313.aspx 上了解有关备份设备的更多信息。

## 备份媒体集

媒体集可以包含单个文件、多个文件、一盘磁带或多盘磁带。单个媒体集最多可包含 32 个备份设备。通过将备份设备添加为目标来创建媒体集。媒体集不能是磁带和文件的组合。

镜像备份媒体集使您可以拥有媒体集的多个副本。镜像媒体集包含两到四个镜像。每个镜像中的相应卷存储相同的内容。镜像媒体集为备份提供冗余。如果一个备份设备失败，仍可以从镜像备份设备之一还原数据。

> **关于镜像备份媒体集的更多信息**
> 您可以在 http://msdn.microsoft.com/en-us/library/ms175053.aspx 上了解有关镜像备份媒体集的更多信息。

## 执行备份

可以使用 SQL Server Management Studio 执行一次性备份，或配置按计划运行的备份作业。

## 完整备份和差异备份

要使用 SQL Server Management Studio 执行数据库的一次性完整备份，请执行以下步骤：

- 1. 右键单击要备份的数据库，选择 Tasks，然后选择 Back Up。
- 2. 在 Back Up Database 对话框（如图 11-21 所示）中，验证 Backup Type 是否设置为 Full。为 Backup Set 指定名称。通过使用现有备份设备或创建新备份设备来指定目标。配置备份过期可使 SQL Server 备份在备份过期后覆盖备份。

![](img/59f8a99a90772f125fba7c8bc5614a94_523_0.png)

### 图 11-21 完整备份

- 3. 在 Options 页（如图 11-22 所示）上，选择是将备份追加到现有媒体集还是覆盖现有备份集。可以选择备份到新媒体集，擦除所有现有集。还可以选择验证备份，或在数据写入备份之前对数据执行校验和测试，以及在发生错误时是否继续备份操作。还可以在此处设置备份压缩设置。

![](img/59f8a99a90772f125fba7c8bc5614a94_524_0.png)

### 图 11-22 完整备份选项

可以使用 BACKUP DATABASE 语句执行完整备份和差异备份。例如，要将 AdventureWorks2012 数据库完整备份到 Alpha-Backup 备份设备，请执行以下语句：

```
BACKUP DATABASE [AdventureWorks2012] TO [Alpha-Backup];
```

默认选项是不覆盖现有媒体并保留现有备份集。要将 AdventureWorks2012 数据库差异备份到 Alpha-Backup 备份设备，请执行以下语句：

```
BACKUP DATABASE [AdventureWorks2012] TO [Alpha-Backup] WITH DIFFERENTIAL;
```

> **注意 企业备份**
>
> 在实际环境中，当管理大量实例时，您可能会使用企业备份解决方案（例如 System Center Data Protection Manager 或第三方产品），而不是 SQL Server 原生备份功能。企业产品提供更好的通知和报告功能。它们还提供用于执行备份和还原操作的优化接口。

