

## 使用 NO RECOVERY 进行恢复

在开始镜像会话之前，必须在镜像实例上使用 NO RECOVERY 选项还原数据库。为此，需要镜像数据库的完整备份。可以使用 SQL Server Management Studio（如图 7-2 所示）创建完整备份，也可以使用 BACKUP DATABASE Transact-SQL 语句。

![](img/59f8a99a90772f125fba7c8bc5614a94_308_0.png)

**图 7-2** 完整数据库备份

例如，要将 AdventureMirror 数据库完整备份到 c:\backup\adventuremirror.bak 位置并覆盖任何现有备份文件，请执行以下语句：

```
BACKUP DATABASE [AdventureMirror] TO DISK = 'c:\backup\adventuremirror.bak' WITH FORMAT ;
```

然后必须在镜像实例上使用 NO RECOVERY 选项还原数据库备份。可以在还原数据库对话框的选项页面上配置此选项。也可以使用带有 WITH NORECOVERY 选项的 RESTORE DATABASE Transact-SQL 语句执行此操作。例如，要使用 WITH NORECOVERY 选项从 c:\backup\adventuremirror.bak 备份文件还原 AdventureMirror 数据库，请执行以下语句：

```
RESTORE DATABASE AdventureMirror FROM DISK = 'c:\backup\adventuremirror.bak' WITH NORECOVERY
GO
```

执行这些步骤后，返回主数据库并执行事务日志备份。可以从 SQL Server Management Studio 执行此操作，也可以使用 BACKUP LOG 语句。例如，要将 AdventureMirror 数据库的事务日志备份到 c:\backup\adventuremirror.trn 位置，请执行以下语句：

```
BACKUP LOG AdventureMirror
TO DISK = 'c:\backup\adventuremirror.trn'
GO
```

然后必须在还原实例上将此事务日志备份应用到使用 WITH NORECOVERY 选项还原的数据库。可以使用 SQL Server Management Studio 执行此操作，也可以使用带有 WITH NORECOVERY 选项的 RESTORE LOG 语句。例如，要使用 WITH NORECOVERY 选项将 c:\backup\adventuremirror.trn 事务日志备份文件还原到 AdventureMirror 数据库，请执行以下语句：

```
RESTORE LOG AdventureMirror
FROM DISK = 'c:\backup\adventuremirror.trn'
WITH FILE=1, NORECOVERY
GO
```

还必须还原在启用镜像之前创建的任何其他事务日志备份。有关备份和恢复的详细信息，请参阅第 11 章，“SQL Server Agent、备份和还原”。

### 详细信息 准备用于镜像的镜像数据库
可以在 http://msdn.microsoft.com/en-us/library/ms189047(SQL.110).aspx 上了解有关准备用于镜像的镜像数据库的更多信息。

## 终结点防火墙规则

配置镜像会话时，必须配置防火墙规则以允许终结点上的流量。例如，要支持图 7-3 所示的镜像配置，有必要允许 TCP 端口 7024 上的流量。

![](img/59f8a99a90772f125fba7c8bc5614a94_310_0.png)

图 7-3 用于终结点的 TCP 端口 7024

### 快速检查
- 在镜像数据库之前，数据库必须设置为使用哪种恢复模型？

### 快速检查答案
- 在镜像数据库之前，数据库必须设置为使用完整恢复模型。

## 使用 Windows 身份验证配置镜像

如果主服务器、镜像服务器和见证服务器上的 SQL Server 服务帐户是同一 Active Directory 域或受信任域的成员，则可以使用基于 Windows 的身份验证配置镜像。可以使用 SQL Server Management Studio 或 Transact-SQL 使用基于 Windows 的身份验证配置镜像。

如果在每个实例上为 SQL Server 服务使用单独的域帐户，则必须在 master 数据库中为与其他实例关联的帐户创建登录名。例如，如果在服务器 SQL-A 上的 SQL Server 服务中使用 SQL-A-SVC 域帐户，并且要将 SQL-B 配置为镜像实例，则必须在实例 SQL-B 上为 SQL-A-SVC 创建登录名。还必须在实例 SQL-A 上为与 SQL-B 的 SQL Server 服务关联的任何域帐户创建登录名。

要使用见证服务器和 Windows 身份验证配置高安全性模式下的镜像，请执行以下步骤：

- 1. 确保已执行先决条件步骤，包括在镜像实例上使用 WITH NORECOVERY 选项还原数据库和事务日志的备份。

- 2. 确保如果为将参与镜像的每个实例上的 SQL Server 服务使用不同的域帐户，则已创建必要的登录名。还必须在见证服务器上执行此步骤。

- 3. 在 SQL Server Management Studio 中，连接到主实例，右键单击要镜像的数据库，选择“任务”，然后选择“镜像”。

- 4. 在数据库属性的镜像页面上，单击“配置安全性”以打开配置数据库镜像安全性向导。单击“下一步”。

- 5. 在包含见证服务器页面上，选择“是”并单击“下一步”。

- 6. 在选择要配置的服务器页面上，选择是否在见证服务器实例上保存安全配置信息。默认情况下，安全配置信息保存在主服务器和镜像服务器实例上。

- 7. 在主服务器实例页面上（如图 7-4 所示），接受默认侦听器端口或配置备用端口。也可以接受默认终结点名称或配置备用终结点名称。

![](img/59f8a99a90772f125fba7c8bc5614a94_311_0.png)

图 7-4 主服务器实例

- 8. 在镜像服务器实例页面上，单击“连接”以打开连接到服务器对话框。必须使用具有 CREATE ENDPOINT 权限或在镜像实例上是 sysadmin 固定服务器角色成员的登录名或帐户连接到镜像实例。如有必要，请记下并更改分配的侦听器端口和终结点名称，然后单击“下一步”。

- 9. 在见证服务器实例页面上（如图 7-5 所示），选择第三个实例作为见证服务器。单击“连接”以打开连接到服务器对话框。与连接到镜像服务器一样，必须使用具有 CREATE ENDPOINT 权限或是见证实例上 sysadmin 固定服务器角色成员的帐户进行连接。

![](img/59f8a99a90772f125fba7c8bc5614a94_312_0.png)

图 7-5 见证设置

- 10. 在服务帐户页面上（如图 7-6 所示），输入每个实例上 SQL Server 服务使用的域服务帐户。单击“下一步”，然后单击“完成”以完成向导。

![](img/59f8a99a90772f125fba7c8bc5614a94_312_1.png)

图 7-6 镜像服务帐户

## 使用证书身份验证配置镜像

在配置实例之间的镜像且未使用基于域的帐户作为 SQL Server 服务帐户时，使用基于证书的身份验证。不能使用 SQL Server Management Studio 为镜像配置基于证书的身份验证；必须使用 Transact-SQL 执行此操作。

在以下示例中，AdventureMirror 数据库被镜像，SQL-A 作为主实例，SQL-B 作为镜像实例。AdventureMirror 数据库已配置为使用完整恢复模型，并且数据库已在 SQL-A 上备份并在 SQL-B 上使用 NO RECOVERY 还原。然后在 SQL-A 实例上创建了事务日志备份，并使用 NO RECOVERY 在 SQL-B 实例上还原了该日志备份。

查询 sys.symmetric_keys 目录视图以确定是否存在数据库主密钥。如果不存在密钥，请使用以下 Transact-SQL 语句在 SQL-A 和 SQL-B 上创建数据库主密钥：

```
USE master;
CREATE MASTER KEY ENCRYPTION BY PASSWORD = 'Pa$$w0rd';
GO
```

在每个实例上存在主密钥后，使用它在该实例上为每个实例创建证书。以下 Transact-SQL 语句在 SQL-A 实例上为 SQL-A 实例创建名为 SQL_A_cert 的证书：

```
USE master;
CREATE CERTIFICATE SQL_A_cert
WITH SUBJECT = 'SQL_A certificate';
GO
```

在每个实例上为每个实例创建证书后，在每个实例上创建使用刚刚创建的证书进行身份验证的终结点。可以为镜像选择任何可用的 TCP 端口。以下 Transact-SQL 语句在实例 SQL-A 上执行时，将创建名为 Endpoint_Mirroring 的终结点，该终结点使用端口 7024 和证书 SQL_A_cert 进行身份验证：

```
CREATE ENDPOINT Endpoint_Mirroring
STATE = STARTED
AS TCP
( LISTENER_PORT =7024
)
FOR DATABASE_MIRRORING (
AUTHENTICATION = CERTIFICATE SQL_A_cert
```
