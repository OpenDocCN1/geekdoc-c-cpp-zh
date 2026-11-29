

![](img/05f0b38c2e0ae151aa45ed17b07ef887_276_0.png)

### 图 6-7 生成安全审核策略

将文件用作目标时，执行以下步骤：

- 1. 为 SQL Server 服务帐户配置对文件的读取和写入权限。
- 2. 分配了审核管理员角色的用户需要对文件具有读取和写入权限。
- 3. 分配了审核读取者角色的用户必须对文件具有读取权限。

Microsoft 建议将审核数据发送到与正在审核的实例分离的实例，以最大限度地降低被审核实例的管理员篡改结果的可能性。配置目标实例，使只有审核管理员和审核读取者可以访问。审核最重要的功能之一是提供管理员活动的记录。通过使用单独的实例，可以最大限度地降低重要数据库引擎实例的管理员篡改审核数据的可能性。

> **更多信息** SQL SERVER AUDIT
> 可以在 http://msdn.microsoft.com/en-us/library/cc280386(SQL.110).aspx 上了解有关使用 SQL Server Audit 的更多信息。

## 创建服务器审核

在实例或数据库级别创建审核规范之前，必须先创建服务器审核，这涉及指定以下项目：

- **审核名称** 服务器审核的名称。
- **队列延迟** 审核操作必须处理前的延迟时间（以毫秒为单位）。默认值为 1,000 毫秒。
- **审核日志失败时** 发生审核日志失败时要执行的操作。选项包括：操作继续、关闭数据库引擎实例，或审核简单失败且不写入任何事件。
- **审核目标** 使您能够指定应用程序日志、安全日志或文件目标。如果指定文件目标，则必须指定文件路径、最大文件数和最大文件大小。

创建服务器审核，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，右键单击安全节点下的 Audits 节点，然后选择新建审核。这将打开创建审核对话框。
- 2. 在创建审核对话框中（如图 6-8 所示），指定审核的设置。

![](img/05f0b38c2e0ae151aa45ed17b07ef887_277_0.png)

### 图 6-8 创建服务器审核

可以使用 CREATE SERVER AUDIT Transact-SQL 语句创建服务器审核。例如，要创建名为 BETA-AUDIT 的服务器审核，将事件写入应用程序日志，队列延迟为 1,000 毫秒，并在审核失败时关闭数据库引擎实例，请从 MASTER 数据库执行以下 Transact-SQL 语句：

```
CREATE SERVER AUDIT [BETA-AUDIT]
TO APPLICATION_LOG
WITH
(QUEUE_DELAY = 1000
,ON_FAILURE = SHUTDOWN
)
```

可以通过右键单击审核并选择启用来启用审核。

如果“审核日志失败时”选项设置为关闭，审核失败将导致数据库引擎实例关闭。实例关闭后，除非使用 -f 选项从命令行启动它，否则数据库引擎实例可能无法启动，这使您可以覆盖审核触发的关闭。您还可以在单用户模式下启动由 SQL Server Audit 关闭的实例。这是因为，在单用户模式下，配置了关闭选项的服务器审核的行为就像您设置了继续选项一样。以这种方式绕过审核时，数据库引擎会将 MSG_AUDIT_SHUTDOWN_BYPASSED 消息写入错误日志。

> **更多信息** CREATE SERVER AUDIT
> 可以在 http://msdn.microsoft.com/en-us/library/cc280448.aspx 上了解有关 CREATE SERVER AUDIT 语句的更多信息。

## SQL Server 审核操作组和操作

创建服务器审核规范（如图 6-9 所示）或数据库审核规范时，您可以选择操作组和操作，这些操作组和操作决定 SQL Server Audit 记录的操作类型。

![](img/05f0b38c2e0ae151aa45ed17b07ef887_278_0.png)

### 图 6-9 服务器级审核操作类型

配置服务器审核规范时，可以从以下选项中选择：

- **APPLICATION_ROLE_CHANGE_PASSWORD_GROUP** 审核应用程序角色密码更改。
- **AUDIT_CHANGE_GROUP** 审核审核规范的创建和修改。
- **BACKUP_RESTORE_GROUP** 审核备份和还原操作。
- **BROKER_LOGIN_GROUP** 审核服务代理传输安全操作。
- **DATABASE_CHANGE_GROUP** 审核数据库的创建、修改或删除。
- **DATABASE_LOGOUT_GROUP** 审核包含数据库用户的注销。
- **DATABASE_MIRRORING_LOGIN_GROUP** 审核数据库镜像传输安全。
- **DATABASE_OBJECT_ACCESS_GROUP** 审核数据库访问。此类型可能导致审核记录很大。
- **DATABASE_OBJECT_CHANGE_GROUP** 审核用于数据库对象的 CREATE、ALTER 或 DROP 语句。
- **DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP** 审核数据库内对象所有权更改。
- **DATABASE_OBJECT_PERMISSION_CHANGE_GROUP** 审核数据库内权限更改。
- **DATABASE_OPERATION_GROUP** 审核数据库检查点和订阅操作。
- **DATABASE_OWNERSHIP_CHANGE_GROUP** 审核使用 ALTER AUTHORIZATION 语句修改数据库所有权。
- **DATABASE_PERMISSION_CHANGE_GROUP** 审核使用 GRANT、REVOKE 或 DENY 语句修改数据库权限。
- **DATABASE_PRINCIPAL_CHANGE_GROUP** 审核数据库安全主体的创建、删除和修改。
- **DATABASE_PRINCIPAL_IMPERSONATION_GROUP** 审核使用 EXECUTE AS 或 SETPRINCIPAL 语句。
- **DATABASE_ROLE_MEMBER_CHANGE_GROUP** 审核数据库角色的修改。
- **DBCC_GROUP** 审核 DBCC 命令的使用。
- **FAILED_DATABASE_AUTHENTICATION_GROUP** 审核包含数据库的身份验证失败。
- **FAILED_LOGIN_GROUP** 审核实例身份验证失败。
- **FULLTEXT_GROUP** 审核全文事件。
- **LOGIN_CHANGE_PASSWORD_GROUP** 审核登录密码更改。
- **LOGOUT_GROUP** 审核实例级注销。
- **SCHEMA_OBJECT_ACCESS_GROUP** 审核架构内对象权限的使用。
- **SCHEMA_OBJECT_CHANGE_GROUP** 审核实例上任何数据库中任何架构的 CREATE、ALTER 或 DROP 操作。
- **SCHEMA_OBJECT_OWNERSHIP_CHANGE_GROUP** 审核实例上任何数据库中任何架构的任何架构对象的所有权更改。
- **SCHEMA_OBJECT_PERMISSION_CHANGE_GROUP** 审核实例上任何数据库中任何架构的任何架构对象的权限更改。
- **SERVER_OBJECT_CHANGE_GROUP** 审核服务器对象的创建、修改或删除。
- **SERVER_OBJECT_OWNERSHIP_CHANGE_GROUP** 审核任何服务器对象的所有权更改。
- **SERVER_OBJECT_PERMISSION_CHANGE_GROUP** 审核任何服务器对象的权限更改。
- **SERVER_OPERATION_GROUP** 审核服务器级别设置、资源、外部访问或授权的修改。
- **SERVER_PERMISSION_CHANGE_GROUP** 审核服务器级别权限的分配。
- **SERVER_PRINCIPAL_CHANGE_GROUP** 审核服务器主体的创建、修改或删除。
- **SERVER_PRINCIPAL_IMPERSONATION_GROUP** 审核服务器级别 EXECUTE AS 语句的使用。
- **SERVER_ROLE_MEMBER_CHANGE_GROUP** 审核固定服务器角色的更改。
- **SERVER_STATE_CHANGE_GROUP** 审核 SQL Server 服务的更改。
- **SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP** 审核包含数据库的成功身份验证。
- **SUCCESSFUL_LOGIN_GROUP** 审核成功的实例登录。
- **TRACE_CHANGE_GROUP** 审核 ALTER TRACE 权限的使用。
- **USER_CHANGE_PASSWORD_GROUP** 审核包含数据库用户的密码更改。
- **USER_DEFINED_AUDIT_GROUP** 审核由 sp_audit_write Transact-SQL 语句生成的事件。

如果您使用的是 SQL Server 2012 Enterprise 版，还可以在数据库级别配置审核规范。这样做的优势是，您可以针对特定数据库配置审核，而不是针对所有数据库配置审核。如果在实例级别配置某些审核操作组，SQL Server 会记录对所有数据库（而不仅仅是特定数据库）执行的操作。您可以将审核操作组和审核操作与数据库一起使用

