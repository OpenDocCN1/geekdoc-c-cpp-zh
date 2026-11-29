

- 2. 在“高级安全 Windows 防火墙”节点的“入站规则”节点上，创建一条新的入站规则，允许所有网络配置文件上的 UDP 端口 137、138 和 1434 的流量。

- 3. 使用 Kim_Akers 用户帐户登录到服务器 SQL-A。

- 4. 在默认 SQL-A 实例上创建名为 **Neptune** 的数据库。

- 5. 使用备份和还原方法将数据库传输到 SQL-A\ALTERNATE 实例。

- 6. 在 SQL-A\Alternate 实例上创建映射到 contoso\kim_akers 帐户的凭据。创建一个新的 SSIS 包执行代理，将其映射到新的 contoso\kim_akers 凭据。

- 7. 使用复制数据库向导，将 AdventureWorks2012 数据库从 SQL-A 的默认实例复制到 SQL-A\ALTERNATE 实例。

## 练习 2 使用分离和附加迁移数据库

在本练习中，你将使用分离和附加方法，将数据库从同一服务器上的一个实例迁移到另一个实例。要完成本练习，请执行以下步骤：

- 1. 使用 Kim_Akers 用户帐户登录到服务器 SQL-A。

- 2. 在 SQL-A 上，创建 **C:\SpaceElevator** 目录。

- 3. 在 SQL Server Management Studio 中，连接到 SQL-A 上的默认实例并创建名为 **SpaceElevator** 的数据库。将数据库文件和事务日志文件存储在 **C:\SpaceElevator** 目录中。

- 4. 使用 Transact-SQL，从 SQL-A 实例分离 SpaceElevator 数据库。

- 5. 在 SQL Server Management Studio 中，连接到 SQL-A\Alternate 实例。

- 6. 使用 SQL Server Management Studio 将 SpaceElevator 数据库附加到 SQL-A\Alternate 实例。

## 练习 3 迁移登录名

在本练习中，你将从一个数据库引擎实例创建并迁移一个 Windows 身份验证的 SQL 登录名和一个 SQL 身份验证的 SQL 登录名到另一个实例。要完成本练习，请执行以下步骤：

- 1. 在域控制器上，创建名为 **Cassie_Hicks** 的新用户帐户。将密码设置为 **Pa$$w0rd**，并将其配置为既不过期也无需在下次登录时更改。

- 2. 在 SQL-A 的默认实例上，执行以下 Transact-SQL 语句以创建要迁移的两个 SQL 登录名。

```
CREATE LOGIN "CONTOSO\Cassie_Hicks" FROM WINDOWS;
CREATE LOGIN Ben_Andrews WITH PASSWORD = 'Pa$$w0rd';
```

- 3. 在 SQL Server Management Studio 中，使用“以脚本形式创建登录名”功能将两个登录名脚本化到新的查询窗口。

- 4. 在 SQL-A\ALTERNATE 实例上执行步骤 3 生成的脚本，将两个登录名迁移到 ALTERNATE 实例。

### 注意：密码复杂度

你可能需要更改脚本为 Ben_Andrews 登录名生成的随机密码，以确保其符合密码复杂度要求。

## 课程摘要

- 如果已应用相应的服务包，且在同一处理器架构内进行升级，并尝试受支持的版本升级路径，则可以从 SQL Server 2005、SQL Server 2008 和 SQL Server 2008 R2 升级。

- 可以使用分离和附加方法将数据库从一个实例迁移到另一个实例。不能分离正在镜像或复制或带有快照的数据库。

- 可以使用复制数据库向导或通过备份然后还原数据库的方式，将数据库复制到另一个实例。使用复制数据库向导的优点是，它还使你能够将数据库元数据（例如登录名）迁移到新实例。

- 可以使用 SQL Server Management Studio 中的“生成脚本”功能迁移 SQL 登录名。

## 课程复习

回答以下问题以测试你对本课信息的掌握情况。你可以在本章末尾的“答案”部分找到这些问题的答案，以及解释每个答案选项正确或错误的原因。

- 1. 以下哪些可以升级到 SQL Server 2012 Standard 版而无需应用其他服务包？（每个正确答案均为完整解决方案。全部选出。）

- A. 安装在带有服务包 2 的 Windows Server 2008 上的 SQL Server 2005 SP4 Standard 版

- B. 安装在 Windows Server 2003 R2 上的 SQL Server 2008 SP2 Standard 版

- C. 安装在 Windows Server 2008 R2 SP1 上的 SQL Server 2008 SP2 Enterprise 版

- D. 安装在 Windows Server 2008 R2 SP1 上的 SQL Server 2008 R2 SP1 Standard 版

- 2. 可以将 SQL Server 2008 R2 Datacenter 版 (x64) 升级到以下哪些 SQL Server 2012 版本和版本？（每个正确答案均为完整解决方案。全部选出。）

- A. SQL Server 2012 Enterprise 版 (x86)

- B. SQL Server 2012 Enterprise 版 (x64)

- C. SQL Server 2012 Business Intelligence 版 (x64)

- D. SQL Server 2012 Standard 版 (x64)

- 3. 如果未使用包含数据库，可以使用以下哪些工具将 Windows 身份验证的 SQL 登录名从 SQL Server 2012 的 x86 实例迁移到 x64 实例？（每个正确答案均为完整解决方案。全部选出。）

- A. 复制数据库向导

- B. 导入和导出向导

- C. 备份和还原数据库

- D. 生成脚本

- 4. 你想将一个数据库（包括登录名和用户定义的错误消息）从一个 SQL Server 2012 实例迁移到另一个实例。可以使用以下哪个工具来实现此目标？

- A. 复制数据库向导

- B. BACKUP DATABASE Transact-SQL 语句

- C. 导入和导出向导

- D. sp_detach_db 存储过程

- 5. 你想使用分离和附加方法将数据库迁移到另一个 SQL Server 2012 数据库引擎实例。该数据库当前已发布和复制。在从源实例分离数据库之前，必须执行以下哪些步骤？（每个正确答案均为完整解决方案的一部分。全部选出。）

- A. 删除数据库快照。

- B. 取消发布数据库。

- C. 创建格式文件。

- D. 创建数据库快照。

## 课程 2：导出和导入数据

有时，有必要将大量数据导入数据库或从数据库导出数据。大规模导入和导出操作称为大容量导入和导出操作。在本课中，你将了解可用于从 SQL Server 2012 实例中托管的数据库导入数据和向其导出数据的工具。

### 完成本课后，你将能够：

- 传输数据。

- 执行大容量复制操作。

- 执行大容量插入操作。

预计课程时间：60 分钟

## 复制和导出数据

SQL Server 2012 提供了多种工具，可用于执行大容量复制和大容量导出及导入操作。这些工具如下：

- 使用 bcp 命令将数据导出到文件或从文件导入数据。bcp 命令是一个命令行实用工具。

- 使用 BULK INSERT Transact-SQL 语句从存储在文件系统上的文件导入数据。可以在数据库引擎内部执行此语句。

- 使用 OPENROWSET(BULK) 函数从 OLE DB 数据源导入数据。

- 使用 Integration Services 导入和导出向导，从 SQL Server 和 OLE DB 提供程序（例如 Microsoft Access 和 Microsoft Excel）迁移数据。

- 使用 SELECT INTO 语句创建新表，并根据 SELECT 查询的结果填充数据。

你将在本课余下部分详细了解每种工具。

### 更多信息：在服务器之间复制数据

你可以在 http://msdn.microsoft.com/en-us/library/ms190923(SQL.110).aspx 上了解有关在服务器之间复制数据的更多信息。

## 使用 SQL Server 导入和导出向导

SQL Server 导入和导出向导 (DTSWizard.exe) 是 Integration Services 的一个组件。SQL Server 导入和导出向导使你能够从以下数据源向其中迁移数据：

- .NET Framework Data Provider for SQL Server

- 平面文件源

- Microsoft Access

- Microsoft Excel

- Microsoft OLE DB Provider for Analysis Services 11.0

- Microsoft OLE DB Provider for Oracle

- Microsoft OLE DB Provider for SQL Server

- SQL Server Native Client 11.0

导入和导出向导通过创建 Integration Services 包来工作。Integration Services 使你能够执行超出 70-462 考试范围的复杂数据转换任务。不过，Integration Services 包的优点是，你可以使用 SQL Server Data Tools 按定期计划运行它，并根据需要对其进行修改。

使用 SQL Server 导入和导出向导所需的权限如下：

- 从源数据库或文件读取的权限。

- 将数据写入目标数据库或文件的权限。

- 若要保存向导创建的 Integration Services 包，安全主体需要对 msdb 数据库具有 INSERT 权限。

- 如果有必要创建新数据库或表以完成向导，则目标数据库实例上需要相应的权限。

在运行 64 位操作系统的计算机上部署 Integration Services 时，Integration Services 会安装 SQL Server 导入和导出向导的 x64 版本。在某些情况下，当连接到使用 32 位提供程序（例如 32 位版本的 Microsoft Access）的数据源时，这可能会导致问题。要解决此问题，请在 SQL Server 安装过程中选择安装客户端工具或 SQL Server Data Tools (SSDT) 共享功能。

要使用 SQL Server 导入和导出向导从托管在 SQL Server 2012 数据库引擎实例上的数据库导出数据，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，右键单击要从中导出数据的数据库。选择“任务”，然后选择“导出数据”。这将启动 SQL Server 导入和导出向导。

- 2. 在“选择数据源”页面（如图 4-12 所示）中，选择要从中导出数据的数据源。如有必要，请提供备用身份验证凭据。

