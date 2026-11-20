

- C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD (BACKUP_RESTORE_GROUP)
- D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD (AUDIT_CHANGE_GROUP)

### 问题 15

您已在数据库上启用了包含的身份验证。您想跟踪数据库用户的失败登录。为了实现此目标，应将以下哪个审计操作组添加到现有的数据库审计规范中？

- A. FAILED_DATABASE_AUTHENTICATION_GROUP
- B. DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP
- C. DBCC_GROUP
- D. DATABASE_OWNERSHIP_CHANGE_GROUP

### 问题 16

您想跟踪固定服务器角色成员身份的更改。作为服务器审计规范的一部分，应配置以下哪个审计操作组？

- A. DATABASE_ROLE_MEMBER_CHANGE_GROUP
- B. SERVER_ROLE_MEMBER_CHANGE_GROUP
- C. SERVER_PRINCIPAL_CHANGE_GROUP
- D. DATABASE_PRINCIPAL_CHANGE_GROUP

### 问题 17

您将服务器审计规范配置为包含 SERVER_PRINCIPAL_CHANGE_GROUP 审计操作组。由于在服务器审计规范中包含了此审计操作组，将记录以下哪些事件？（全部适用的。）

- A. 使用 CREATE LOGIN 语句
- B. 使用 CREATE USER 语句
- C. 使用 CREATE SERVER ROLE 语句
- D. 使用 CREATE ROLE 语句

### 问题 18

您执行了案例研究代码。在审查审计日志后，您确定不再想要审计成功的包含数据库用户身份验证。应执行以下哪个语句来修改 SQL Server 审计，以便不再审计这些事件？

- A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP (DATABASE_CHANGE_GROUP)
- B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP (USER_CHANGE_PASSWORD_GROUP)
- C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] DROP (DATABASE_LOGOUT_GROUP)
- D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] DROP (SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP)

### 问题 19

您在托管 200 个数据库的实例上执行案例研究代码中的语句。您想要审计其中一些（但不是全部）数据库的备份和还原操作。应执行以下哪个 Transact-SQL 语句来实现此目标？

- A. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD (AUDIT_CHANGE_GROUP)
- B. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD (BACKUP_RESTORE_GROUP)
- C. ALTER SERVER AUDIT SPECIFICATION [INSTANCE_SPEC] ADD (BACKUP_RESTORE_GROUP)
- D. ALTER DATABASE AUDIT SPECIFICATION [DATABASE_SPEC] ADD (AUDIT_CHANGE_GROUP)

### 问题 20

您想要确保记录数据库对象所有权的更改。应将以下哪个审计操作组添加到数据库审计规范中以实现此目标？

- A. FAILED_DATABASE_AUTHENTICATION_GROUP
- B. DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP
- C. DBCC_GROUP
- D. DATABASE_OWNERSHIP_CHANGE_GROUP

## 案例研究 4

您正在配置将为组织新部署的数据库实例配置选项的 Transact-SQL 代码。代码如下：

```sql
01 EXEC sys.sp_configure 'show advanced options', 1;
02 GO
03 RECONFIGURE;
04 GO
05 EXEC sys.sp_configure 'min server memory', 1024;
06 GO
07 EXEC sys.sp_configure 'max server memory', 4096;
08 GO
09 sp_configure 'fill factor', 90;
10 GO
11 RECONFIGURE;
12 GO
13 USE [master]
14 GO
15 ALTER DATABASE [model] SET RECOVERY FULL WITH NO_WAIT
16 GO
17 sp_configure 'Database Mail XPs', 1;
18 GO
19 RECONFIGURE;
20 GO
21 EXECUTE msdb.dbo.sysmail_add_account_sp
22 @account_name = 'Litware2012 Administrator',
23 @email_address = 'litware2012@contoso.com',
24 @mailserver_name = 'smtp.contoso.com' ;
25 EXECUTE msdb.dbo.sysmail_add_profile_sp
26 @profile_name = 'Litware2012 Mail Profile',
27 @description = 'Profile used for administrative mail.' ;
28 EXECUTE msdb.dbo.sysmail_add_accountprofile_sp
29 @profile_name = 'Litware2012 Mail Profile',
30 @account_name = 'Litware2012 Administrator',
31 @sequence_number = 1 ;
32 EXECUTE msdb.dbo.sysmail_add_principalprofile_sp
33 @profile_name = 'Litware2012 Mail Profile',
34 @principal_id = 0,
35 @is_default = 1;
36 EXECUTE msdb.dbo.sp_set_sqlagent_properties @email_save_in_sent_folder=1,
37 @databasemail_profile='Litware2012 Mail Profile',
38 @use_database_mail=1;
```

### 问题

回答以下问题以测试您对本案例研究中信息的了解。根据需要参考代码示例。这些问题的答案以及每个选项正确或错误的原因解释，可在本章末尾的“答案”部分中找到。

### 问题 1

如果要增加可用于实例的最大内存量，应更改哪一行代码？

- A. 09
- B. 05
- C. 07
- D. 17

### 问题 2

在执行案例研究代码的第 36 至 38 行之前，必须执行以下哪个步骤？

- A. 启动 SQL Server Browser 服务。
- B. 停止 SQL Server Agent 服务。
- C. 启动 SQL Server Agent 服务。
- D. 停止 SQL Server Browser 服务。

### 问题 3

您想要修改 Litware2012 Administrator 数据库邮件帐户使用的 SMTP 邮件服务器地址。应修改以下哪一行代码来实现此目标？

- A. 34
- B. 23
- C. 24
- D. 37

### 问题 4

如果要更改分配给实例的最小内存量，应修改哪一行代码？

- A. 09
- B. 05
- C. 07
- D. 17

### 问题 5

将与 sp_configure 存储过程一起使用的以下哪个配置选项，用于设置数据库引擎实例用于处理任务的处理器内核？

- A. backup compression default
- B. affinity I/O mask
- C. affinity mask
- D. recovery interval

### 问题 6

如果要更改实例上将来创建的所有数据库的默认恢复模型，应修改哪一行代码？

- A. 15
- B. 17
- C. 09
- D. 38

### 问题 7

应修改哪一行代码以将主数据库邮件配置文件从公共更改为专用？

- A. 34
- B. 23
- C. 24
- D. 37

### 问题 8

如果要更改实例上索引使用的默认填充因子，应修改哪一行代码？

- A. 09
- B. 05
- C. 07
- D. 17

### 问题 9

将与 sp_configure 存储过程一起使用的以下哪个配置选项，用于设置实例级别自动检查点之间的最大时间？

- A. backup compression default
- B. affinity I/O mask
- C. affinity mask
- D. recovery interval

### 问题 10

您想要确保特定标准选项存在于每个新创建的数据库中。应配置以下哪个系统数据库来实现此目标？

- A. master
- B. model
- C. msdb
- D. tempdb

### 问题 11

哪一行代码启用了数据库邮件？

- A. 09
- B. 05
- C. 07
- D. 17

### 问题 12

应修改哪一行代码以更改与 Litware2012 Administrator 数据库邮件帐户关联的电子邮件地址？

- A. 34
- B. 23
- C. 24
- D. 37

### 问题 13

您想要在通过案例研究代码配置的实例上默认禁用备份压缩。以下哪个与 sp_configure 存储过程一起使用的配置选项将使您能够实现此目标？

- A. backup compression default
- B. affinity I/O mask
- C. affinity mask
- D. recovery interval

### 问题 14

您正在创建大量作业和警报。必须备份以下哪个系统数据库，以确保这些作业和警报的设置也得到备份？

- A. master
- B. msdb
- C. tempdb
- D. model

### 问题 15

之前的 DBA 配置了一个实例，使所有新数据库都配置为自动收缩以回收空间。您想要更改此选项。应将以下哪个选项与应用于 model 系统数据库的 ALTER DATABASE 语句一起配置？

- A. ALLOW_SNAPSHOT_ISOLATION
- B. ENCRYPTION
- C. AUTO_SHRINK
- D. AUTO_CLOSE

### 问题 16

您已创建大量登录名。应立即备份以下哪个系统数据库，以确保这些登录名也得到备份？

- A. master
- B. model

