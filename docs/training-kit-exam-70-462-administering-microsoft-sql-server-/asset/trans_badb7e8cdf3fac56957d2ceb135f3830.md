

5. 你希望配置 SQL Server，使数据库引擎实例能够自动对远程 FTP 服务器进行身份验证。为了实现此目标，你应该创建以下哪项？

- A. 数据库用户
- B. SQL 登录名
- C. 凭据
- D. 用户定义的服务器角色

## 第 2 课：管理用户和数据库角色

本课介绍在数据库级别管理安全主体，包括数据库用户帐户以及固定和灵活的数据库角色。你将了解如何配置包含的用户，这是 SQL Server 2012 的一项新功能，可以最小权限授予数据库访问权限，以及应用程序角色。

- 完成本课后，你将能够：
  - 管理数据库用户帐户。
  - 管理数据库角色。
  - 配置包含的用户。
  - 以最小权限授予数据库访问权限。

- 预计课程时间：60 分钟

## 数据库用户

数据库用户表示连接到数据库时 SQL Server 登录名的标识。除包含的数据库的特殊情况外，每个数据库用户都映射到一个 SQL Server 登录名。你将在本课后面了解有关包含的数据库的更多信息。你可以将数据库用户配置为与登录名使用相同的名称，以简化快速识别数据库用户与 SQL Server 登录名之间关系的过程。你可以将 SQL Server 登录名映射到每个数据库中的仅一个数据库用户。如果遵循“每个 SQL Server 登录名每个数据库一个数据库用户”的规则，你可以将单个登录名映射到不同数据库中的不同用户。你可以直接将数据库级权限分配给数据库用户。最佳做法是将数据库级权限分配给数据库级角色，然后将数据库用户添加到这些角色中。

安全主体需要在数据库上拥有 ALTER ANY USER 权限才能创建数据库用户。在存在现有 SQL Server 登录名的情况下，使用 SQL Server Management Studio 创建数据库用户，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中，展开要在其中创建数据库用户的数据库下的 Security 节点。
- 2. 右键单击 Users 节点，然后单击 New User。
- 3. 在 User Type 下拉菜单上，确保选中了 SQL User With Login。单击 Login Name 旁边的省略号 (...) 按钮，然后单击 Browse。在 Browse For Objects 对话框中，选择要映射到数据库用户的 SQL 登录名，然后单击 OK。再次单击 OK 以关闭 Select Login 对话框。
- 4. 在 Database User - New 对话框中（如图 5-7 所示），输入用户名，然后单击 OK。

![](img/05f0b38c2e0ae151aa45ed17b07ef887_235_0.png)

图 5-7 为 SQL 登录名创建新的数据库用户

你可以使用带有 FOR LOGIN 选项的 CREATE USER Transact-SQL 语句为现有 SQL 登录名创建数据库用户。例如，要为经过 Windows 身份验证的 SQL 登录名 contoso\domain_group_a 在 AdventureWorks2012 数据库中创建名为 contoso\domain_group_a 的数据库登录名，请执行以下语句：

```
USE [AdventureWorks2012]
GO
CREATE USER "contoso\domain_group_a" FOR LOGIN "contoso\domain_group_a";
GO
```

> **有关数据库用户的详细信息**
> 
> 你可以在 http://msdn.microsoft.com/en-us/library/aa337545(SQL.110).aspx 上了解有关创建数据库用户的更多信息。

你可以在 SQL Server Management Studio 中右键单击用户并单击 Delete 来删除数据库用户。你可以使用 DROP USER 语句删除数据库用户帐户。删除数据库用户帐户不会删除与用户关联的 SQL 登录名。

孤立用户是指其对应的 SQL 登录名已被删除，或者数据库已还原或附加到不同的 SQL Server 实例的数据库用户。你可以使用带有 @Action='Report' 选项的 sp_change_users_login 存储过程来检测数据库中的孤立用户。例如，要检查 AdventureWorks2012 数据库中的孤立用户，请执行以下 Transact-SQL 语句：

```
USE [AdventureWorks2012]
GO;
sp_change_users_login @Action='Report';
GO;
```

你可以使用 sp_change_users_login 存储过程将数据库用户与 SQL 登录名重新关联。

**有关孤立用户的详细信息**
你可以在 http://msdn.microsoft.com/en-us/library/ms175475(SQL.110).aspx 上了解有关孤立用户的更多信息。

- **快速检查**
  - 特定 SQL Server 登录名在数据库中最多可以存在多少个数据库用户？

- **快速检查答案**
  - 在任何特定数据库中，只能将一个数据库用户映射到 SQL Server 登录名。

## 数据库角色

数据库角色使你能够以集体方式向数据库用户分配权限。你不必向每个单独的数据库用户分配权限，而是向数据库角色分配权限，然后将数据库用户添加到这些角色中。共有九个固定的数据库级角色。所有数据库都使用这些固定的数据库级角色。你还可以创建自定义数据库级角色，称为灵活的数据库角色。

### 固定的数据库级角色

固定的数据库级角色分配有特定权限，这些权限不可更改。固定的数据库角色如下：

- **数据库所有者** 将此角色分配给需要执行所有数据库配置和管理任务的主体。角色成员可以删除数据库。
- **数据库安全管理员** 此角色的成员可以管理固定和灵活的数据库级角色的成员身份。此角色的成员可以将其权限提升到与 db_owner 角色功能等效的权限。
- **数据库访问管理员** 将此角色分配给需要管理登录名数据库访问权限的安全主体。
- **数据库备份操作员** 此角色的成员可以备份数据库。
- **数据库 DDL 管理员** 将主体添加到此角色后，即可在数据库中运行任何数据定义语言 (DDL) 命令。
- **数据库数据写入者** 当你希望使主体能够在数据库的用户表中插入、删除或修改数据时，分配此角色。
- **数据库数据读取者** 此角色的成员可以读取数据库中所有用户表的所有数据。
- **拒绝数据库数据写入者** 当你希望阻止主体从数据库的用户表中插入、更改或删除数据时，分配此角色。
- **拒绝数据库数据读取者** 当你希望阻止主体读取存储在数据库用户表中的数据时，分配此角色。

使用 SQL Server Management Studio 将数据库用户或角色添加到固定的数据库级角色，请执行以下步骤：

- 1. 右键单击该角色，然后单击 Properties。
- 2. 在 Database Role Properties 对话框的 General 页面上，在 Members Of This Role 部分中单击 Add。
- 3. 在 Select Database User Or Role 对话框中，单击 Browse。
- 4. 选择要添加到固定数据库级角色的数据库用户或角色，然后单击 OK。再次单击 OK 以关闭 Select Database User Or Role 对话框。
- 5. 在 Database Role Properties 对话框中（如图 5-8 所示），单击 OK。

![](img/05f0b38c2e0ae151aa45ed17b07ef887_237_0.png)

**图 5-8** 将数据库用户添加到固定的数据库角色

你还可以使用 sp_addrolemember 存储过程将数据库用户添加到固定的数据库角色。例如，要将 contoso\domain_user_b 数据库用户添加到 AdventureWorks2012 数据库中的 db_datawriter 角色，请执行以下 Transact-SQL 语句。

```
USE [AdventureWorks2012];
GO
EXEC sp_addrolemember 'db_datawriter', 'contoso\domain_user_b';
GO
```

你可以在 SQL Server Management Studio 中通过编辑该角色的属性、选择要删除的数据库用户，然后单击 Remove 来从数据库角色中删除用户。你也可以使用 sp_droprolemember 存储过程来实现相同的目标。

**有关固定的数据库级角色的详细信息**
你可以在 http://msdn.microsoft.com/en-us/library/ms189612(SQL.110).aspx 上了解有关分配给固定的数据库级角色的权限的更多信息。

### 灵活的数据库级角色

灵活的数据库级角色使你能够创建具有自定义数据库级权限的角色。如果某个固定的数据库级角色不适合你组织的情况，你可以使用它们将权限应用于数据库用户集合。要创建角色，主体需要在数据库上拥有 CREATE ROLE 权限，或者必须是 db_securityadmin 固定数据库角色的成员。

> **考试提示**
> 请记住，CREATE ROLE 语句用于创建灵活的数据库级角色，而 CREATE SERVER ROLE 语句用于创建用户定义的服务器角色。

使用 SQL Server Management Studio 创建灵活的数据库角色，请执行以下步骤：

- 1. 在 SQL Server Management Studio 中找到要为其创建灵活数据库角色的数据库，展开 Security 节点和 Roles 节点，然后右键单击 Database Roles 节点。单击 New Database Role。
- 2. 在 Database Role - New 对话框中（如图 5-9 所示），输入角色名称，然后单击 OK。

