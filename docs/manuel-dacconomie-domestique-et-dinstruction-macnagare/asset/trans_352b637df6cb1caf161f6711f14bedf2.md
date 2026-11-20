

要配置在同一表上使用页压缩的压缩收益估计，请执行以下 Transact-SQL 语句：

```
USE AdventureWorks2012;
GO
EXEC sp_estimate_data_compression_savings 'HumanResources', 'Employee', NULL, NULL,
'PAGE';
GO
```

**更多信息 SP_ESTIMATE_DATA_COMPRESSION SAVINGS**

你可以在 http://msdn.microsoft.com/en-us/library/cc280574(v=sql.110).aspx 上了解如何估计压缩收益的更多信息。

## 使用透明数据加密加密数据库

透明数据加密 (TDE) 使你能够加密整个数据库。TDE 可保护数据库免遭未经授权的第三方访问存储数据库的硬盘或备份。TDE 使用存储在数据库启动记录中的数据库加密密钥 (DEK) 对数据库进行加密。DEK 反过来由数据库主密钥保护，而数据库主密钥又由服务主密钥保护。你可以使用 BitLocker 驱动器加密（Windows Server 2008 和 Windows Server 2008 R2 支持的全卷加密方法），但这不能确保数据库备份已加密。

**注意 TDE 和 tempdb**

如果实例上的任何数据库使用 TDE，则 tempdb 系统数据库也将被加密。

要使用 TDE 加密数据库，必须执行以下步骤：

- 1. 创建主加密密钥。
- 2. 创建由主密钥保护的证书。
- 3. 创建 DEK 并使用证书对其进行保护。
- 4. 加密数据库。

部署 TDE 的第一步是创建主加密密钥。你可以使用 CREATE MASTER KEY ENCRYPTION BY PASSWORD 语句来完成此操作。例如，可以使用以下查询来实现：

```
USE master;
GO
CREATE MASTER KEY ENCRYPTION BY PASSWORD = '<MasterKeyPasswordHere>';
GO
```

创建主加密密钥后，下一步是创建用于加密数据库的证书。你可以使用 CREATE CERTIFICATE 语句来完成此操作。例如，要创建名为 ServerCertificate 且使用主体名称 Server Certificate 的证书，请使用以下查询：

```
CREATE CERTIFICATE ServerCertificate WITH SUBJECT = 'Server Certificate';
GO
```

主密钥和证书就位后，可以为特定数据库创建 DEK。你可以使用 CREATE DATABASE ENCRYPTION KEY 语句来完成此操作。例如，以下查询为 AdventureWorks2012 数据库创建 DEK：

```
USE AdventureWorks2012;
GO
CREATE DATABASE ENCRYPTION KEY
WITH ALGORITHM = AES_128
ENCRYPTION BY SERVER CERTIFICATE ServerCertificate;
GO
```

所有相应的密钥和证书就位后，可以使用 ALTER DATABASE 语句加密数据库。例如，要加密 AdventureWorks2012 数据库，请使用以下查询：

```
ALTER DATABASE AdventureWorks2012
SET ENCRYPTION ON;
GO
```

使用 TDE 时，应在 master 数据库中创建服务器证书的备份。如果未备份此证书而丢失数据库服务器，则无法访问受 TDE 保护的数据库中的数据。你可以使用 BACKUP CERTIFICATE 语句创建证书和私钥的备份（证书恢复所需的两者）。私钥密码不必与数据库主密钥密码相同。例如，以下代码在 master 系统数据库中运行时，会将 ServerCertificate 证书备份到名为 ServerCertExport 的文件和名为 PrivateKeyFile 的私钥：

```
BACKUP CERTIFICATE ServerCertificate
TO FILE = 'ServerCertExport'
WITH PRIVATE KEY
(
    FILE = 'PrivateKeyFile',
    ENCRYPTION BY PASSWORD = '<PrivateKeyPasswordHere>'
);
GO
```

SQL Server 会将这些备份文件写入实例的 \\MSSQL\\DATA 目录中。

**更多信息 透明数据加密**
你可以在 http://msdn.microsoft.com/en-us/library/bb934049(SQL.110).aspx 上了解有关透明数据加密的更多信息。

### 快速检查

- 创建相应的密钥和证书后，使用哪个 Transact-SQL 语句来加密数据库？

### 快速检查答案

- 使用带有 SET ENCRYPTION ON 选项的 ALTER DATABASE。

## 分区索引和表

分区将索引和表数据分布到多个文件组中。数据被分区，以便将行组映射到单个分区。表或索引的所有分区必须位于同一数据库中。只能在 SQL Server 2012 的 Enterprise 和 Developer 版本中使用分区索引和表。SQL Server 2012 的 x64 版本支持最多 15,000 个分区。可以在 SQL Server 2012 的 x86 版本上创建超过 1,000 个分区，但 Microsoft 不支持此操作。

表和索引分区涉及以下概念：

- **分区函数** 根据分区列的值，定义索引或表的行如何映射到特定分区
- **分区方案** 将分区函数的分区映射到文件组集合
- **分区列** 分区函数用于对索引或表进行分区的索引或表的列
- **对齐索引** 使用与其所属表相同的分区方案的索引
- **非对齐索引** 与其所属表独立分区的索引
- **分区消除** 查询优化器仅访问满足查询筛选条件的相应分区的过程

创建分区表或索引时，请遵循以下一般步骤：

- 1. 创建将托管分区的文件组或文件组。
- 2. 创建分区函数，根据特定列的值将表或索引的行分配到分区。
- 3. 创建将分区映射到文件组的分区方案。
- 4. 创建或修改索引或表并指定分区方案。

分区表或索引需要以下权限：

- 若要创建分区表，用户需要数据库中的 CREATE TABLE 权限、正在其中创建表的架构上的 ALTER 权限，以及以下权限之一：
  - ALTER ANY DATASPACE 权限
  - 数据库上的 CONTROL 或 ALTER 权限
  - 实例上的 CONTROL SERVER 或 ALTER ANY DATABASE 权限

- 若要创建分区索引，用户需要托管索引的表或视图上的 ALTER 权限，以及以下权限之一：
  - ALTER ANY DATASPACE 权限
  - 数据库上的 CONTROL 或 ALTER 权限
  - 实例上的 CONTROL SERVER 或 ALTER ANY DATABASE 权限

要创建分区表，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，右键单击要分区的表，选择“存储”，然后选择“创建分区”。
- 2. 在“创建分区向导”的第一页上，单击“下一步”。
- 3. 在“选择分区列”页（如图 3-19 所示）上，选择要用于分区表的列。还可以启用以下选项：
  - 将此表与所选分区表共置 此选项可提高查询效率。
  - 将非唯一索引和唯一索引与索引分区列存储对齐 此选项使你能够更有效地将分区移入和移出分区表。

![](img/59f8a99a90772f125fba7c8bc5614a94_163_0.png)

图 3-19 选择分区列

- 4. 在“选择分区函数”页上，选择现有分区函数或指定新分区函数的名称。
- 5. 在“选择分区方案”页上，选择现有分区方案或输入新分区方案的名称。
- 6. 在“映射分区”页上，选择“左边界”或“右边界”以确定是否在每个文件组中包含最高或最低边界值。在“边界”列中，指定边界值（如图 3-20 所示）。如果要将日期值与分区列一起使用，也可以选择“设置边界”。这对于根据日期将表数据分离到文件组中很有用，但仅在分区列的类型为 date、datetime、smalldatetime、datetime2 或 datetimeoffset 时可用。

![](img/59f8a99a90772f125fba7c8bc5614a94_164_0.png)

图 3-20 映射分区

- 7. 在“选择输出选项”页上，在“创建脚本”或“立即运行”或按计划运行之间进行选择。
- 8. 在“查看摘要”页上，单击“完成”。

可以使用 CREATE PARTITION FUNCTION 语句创建分区函数。例如，要创建名为 PartFunction 且使用数字 50 将表分为两个分区的函数，请使用以下语句：

```
CREATE PARTITION FUNCTION PartFunction (int)
AS RANGE LEFT FOR VALUES (50);
```

可以使用 CREATE PARTITION SCHEME 语句创建分区方案。例如，要创建名为 PartScheme 且将分区函数 PartFunction 应用于文件组 FgOne 和 FgTwo 的分区方案，请使用以下查询：

```
CREATE PARTITION SCHEME PartScheme
AS PARTITION PartFunction
```

