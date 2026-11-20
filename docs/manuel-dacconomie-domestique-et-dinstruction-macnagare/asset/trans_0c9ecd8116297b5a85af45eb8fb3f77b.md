
## 保护 SQL Server 2012

### 本章考试目标：

- 管理数据库权限。
- 排查安全问题。
- 审核 SQL Server 实例。

Microsoft SQL Server 2012 数据库存储着对组织至关重要的信息。数据库可以托管机密客户信息或不宜公开的组织信息。本章介绍如何设置数据库权限，以确保数据库主体拥有适当的权限。你将学习如何排查安全设置以确保可以进行适当的访问，以及如何使用 SQL Server Audit 跟踪实例和数据库级别上发生的特定操作。

### 本章课程：

- 课程 1：管理数据库权限 230
- 课程 2：排查 SQL Server 安全问题 241
- 课程 3：审核 SQL Server 实例 250

### 开始之前

要完成本章中的练习，请确保你已：

- 已完成本书简介中概述的安装计算机 DC、SQL-A、SQL-B 和 SQL-CORE 的设置任务。
- 已完成第 1 章“规划和安装 SQL Server 2012”至第 5 章“SQL Server 登录名、角色和用户”中课后练习概述的设置任务。

本章不需要其他配置。

### 课程 1：管理数据库权限

数据库权限使你能够控制安全主体在数据库级别可以和不可以执行哪些操作。配置数据库权限涉及了解数据库级别有哪些可用权限，以及如何授予、拒绝和撤销这些权限。

学完本课后，你将能够：

- 配置数据库安全性。
- 管理数据库级别权限。
- 保护数据库对象免遭修改。

预计课程时间：60 分钟

### 了解可保护对象

可保护对象是 SQL Server 中可以为其分配权限的项目。可保护对象可以包含在其他可保护对象中；这些嵌套层次结构的术语是范围。SQL Server 2012 在数据库范围内有以下可保护对象：

- 用户
- 数据库角色
- 应用程序角色
- 程序集
- 消息类型
- 路由
- 服务
- 远程服务绑定
- 全文目录
- 证书
- 非对称密钥
- 对称密钥
- 协定
- 架构

架构范围包含以下可保护对象：

- 类型
- XML 架构集合
- 对象

对象类具有以下成员：

- 聚合
- 函数
- 存储过程
- 队列
- 同义词
- 表
- 视图

当你在范围级别应用权限时，该权限会被该范围内的对象继承。

MORE INFO SECURABLES

你可以在 http://msdn.microsoft.com/en-us/library/ms190401.aspx 上了解有关可保护对象的更多信息。

特定关键字标识权限。保护数据库时配置的一些最常见权限包括：

- ALTER 提供修改可保护对象属性的功能；不允许更改可保护对象的所有权；授予更改、创建或删除范围内任何可保护对象的功能
- BACKUP/DUMP 备份或转储可保护对象的权限
- CONTROL 授予可保护对象上所有定义的权限；可以授予可保护对象的权限；授予范围内所有可保护对象上的 CONTROL 权限
- CREATE 创建可保护对象的权限
- DELETE 删除可保护对象的权限
- EXECUTE 执行可保护对象的权限
- IMPERSONATE 模拟可保护对象主体的权限
- INSERT 向可保护对象插入数据的权限
- RECEIVE 从服务代理接收消息的权限
- REFERENCE 引用可保护对象的权限
- RESTORE/LOAD 还原可保护对象的权限
- SELECT 查看可保护对象中数据的权限
- TAKE OWNERSHIP 获取可保护对象所有权的权限
- UPDATE 修改存储在可保护对象中的数据的权限
- VIEW DEFINITION 查看可保护对象定义的权限

**MORE INFO LIST OF DATABASE PERMISSIONS**

你可以在 http://msdn.microsoft.com/en-us/library/ms178569.aspx 上了解有关可在数据库级别授予的权限的更多信息。

### 分配对象权限

你使用 GRANT、DENY 和 REVOKE 语句来管理对象权限：GRANT 用于允许使用权限；DENY 用于阻止使用权限；REVOKE 用于删除现有的 GRANT 或 DENY 权限。

你可以使用 Transact-SQL 语句直接向对象分配权限。例如，要向 AdventureWorks2012 数据库中 Person.Address 表上的 Alpha-Role 角色授予 INSERT 权限，请发出以下 Transact-SQL 语句：

```
USE [AdventureWorks2012]
GO
GRANT INSERT ON [Person].[Address] TO [Alpha-Role]
GO
```

要拒绝向 Alpha-Role 角色授予 Person.Address 表上的 INSERT 权限，请发出以下 Transact-SQL 语句：

```
USE [AdventureWorks2012]
GO
DENY INSERT ON [Person].[Address] TO [Alpha-Role]
GO
```

要撤销 Alpha-Role 角色在 Person.Address 表上的 INSERT 权限，请发出以下 Transact-SQL 语句：

```
USE [AdventureWorks2012]
GO
REVOKE INSERT ON [Person].[Address] TO [Alpha-Role]
GO
```

**MORE INFO GRANTING OBJECT PERMISSIONS**

你可以在 http://msdn.microsoft.com/en-us/library/ms188371.aspx 上了解有关授予对象权限的更多信息。

### 快速检查

- 用于从可保护对象中删除 DENY 权限的 Transact-SQL 语句是什么？
- 使用 REVOKE 权限从可保护对象中删除 DENY 权限。

### 使用数据库角色管理权限

数据库角色简化了权限管理。你无需将可保护对象的权限分配给单个安全主体，而是可以将数据库用户添加到灵活的数据库级别角色，并将可保护对象的权限分配给该角色。SQL Server 2012 还包括分配了一组固定权限的固定数据库角色。你在第 5 章中了解了数据库用户和角色。

### 分配固定数据库角色

固定数据库角色提供了一种向数据库分配常用权限的简单方法。每个固定数据库角色都有一组特定的权限，这些权限不可更改。固定数据库角色如下：

- `db_owner` 角色成员可以在数据库上执行任何配置或维护活动。角色成员还可以删除数据库。
- `db_securityadmin` 角色成员可以修改角色成员身份并管理角色权限。此角色的成员可以提升其权限，因此你应将向此角色添加用户视为在生产环境中向 db_owner 角色添加用户在功能上类似的操作。
- `db_accessadmin` 角色成员可以为 Windows 登录名、Windows 组和 SQL Server 登录名添加或删除数据库访问权限。
- `db_backupoperator` 角色成员可以备份数据库。
- `db_ddladmin` 角色成员可以在数据库上运行任何数据定义语言 (DDL) 命令。
- `db_datawriter` 角色成员可以在所有用户表中添加、删除和更改数据。
- `db_datareader` 角色成员可以读取用户表中存储的所有数据。
- `db_denydatawriter` 角色成员被阻止添加、修改或删除用户表中存储的任何数据。
- `db_denydatareader` 角色成员被阻止读取用户表中存储的任何数据。

除了 Public 数据库角色外，你无法修改分配给固定数据库角色的权限。

你可以使用 sp_addrolemember 存储过程将安全主体（包括另一个角色）添加到数据库角色。例如，要将 Chicken 角色添加到 db_datawriter 固定数据库角色，请执行以下语句：

```
EXEC sp_addrolemember [db_datawriter], [Chicken];
```

你还可以使用 ALTER ROLE 语句实现相同目标。例如，要将 Egg 角色添加到 db_datawriter 固定数据库角色，请从相关数据库执行以下 Transact-SQL 语句：

```
ALTER ROLE [db_datawriter] ADD MEMBER [Egg];
```

你不能将 Public 角色以外的任何固定数据库角色添加到固定或灵活数据库角色中。

MORE INFO DATABASE ROLES

你可以在 http://msdn.microsoft.com/en-us/library/ms189121(SQL.110).aspx 上了解有关数据库角色的更多信息。

### 使用灵活数据库角色

灵活数据库角色使你能够使用具有自定义权限集的角色。你可以以类似于在 Active Directory 中嵌套安全组的方式嵌套灵活数据库角色。要使用 SQL Server Management Studio 创建灵活数据库角色并为该角色授予权限，请执行以下步骤：

- 找到要在其中创建灵活数据库角色的数据库。
- 右键单击 Roles 节点，然后单击 New Database Role。
- 在 Database Role 对话框的 General 页面上，为数据库角色提供名称并指定角色所有者。

角色所有者可以管理该角色。默认角色所有者是创建该角色的安全主体。你还可以选择角色拥有的架构和角色成员的主体。

- 在 Securables 选项卡上，单击 Search 以查找特定的可保护对象。

你可以搜索特定对象、指定对象类型（如图 6-1 所示），或选择特定架构中的所有对象。
