

![](img/05f0b38c2e0ae151aa45ed17b07ef887_239_0.png)

图 5-9 新数据库角色

使用带有 AUTHORIZATION 选项的 CREATE ROLE 语句，可将角色的所有权授予由 AUTHORIZATION 子句指定的主体。如果不使用 AUTHORIZATION 子句，角色将由执行 CREATE ROLE 语句的安全主体拥有。例如，要在 AdventureWorks2012 数据库中创建名为 TableCreator 的灵活数据库角色，并将其所有权授予 contoso\kim_akers 数据库用户，请执行以下 Transact-SQL 语句：

```
USE [AdventureWorks2012];
GO
CREATE ROLE TableCreator AUTHORIZATION "contoso\\kim_akers";
GO
```

使用 SQL Server Management Studio 向角色授予权限，请编辑角色的属性，在“可保护资源”页面上，选择要为其配置权限的特定可保护资源，然后选择要授予的显式权限，如图 5-10 所示。

可以使用 GRANT 语句向灵活数据库角色授予权限。例如，要向 AdventureWorks2012 数据库中的 TableCreator 角色授予 CREATE TABLE 权限，请执行以下 Transact-SQL 语句：

```
USE [AdventureWorks2012];
GO
GRANT CREATE TABLE TO TableCreator;
GO
```

![](img/05f0b38c2e0ae151aa45ed17b07ef887_240_0.png)

图 5-10 授予数据库角色权限

使用 SQL Server Management Studio 将数据库用户分配给灵活数据库角色，请编辑角色属性。在“常规”页面的“此角色的成员”区域中，单击“添加”。在“选择数据库用户或角色”页面上，单击“浏览”。在“浏览对象”对话框中，选择要添加到角色的对象。单击三次“确定”。

也可以使用 sp_addrolemember 存储过程将主体添加到灵活数据库角色。例如，要将 contoso\domain_user_b 数据库登录名添加到 AdventureWorks2012 数据库中的 TableCreator 角色，请执行以下 Transact-SQL 语句：

```
USE [AdventureWorks2012];
GO
EXEC sp_addrolemember 'TableCreator', 'contoso\domain_user_b';
GO
```

> **考试提示**
> ALTER ROLE 语句仅允许更改灵活数据库角色的名称。
> 不能使用 ALTER ROLE 语句添加角色成员。

## msdb 角色

msdb 系统数据库除了九个固定数据库级角色外，还有一组特殊的数据库角色。这些角色使您能够分配与集成服务、数据收集器、服务器组、数据库镜像和基于策略的管理相关的权限。

- db_ssisadmin、db_ssisoperator 和 db_ssisltduser msdb 数据库角色使您能够为集成服务的主体分配权限。
- dc_admin、dc_operator 和 dc_proxy msdb 数据库角色使您能够为数据收集器的主体分配权限。
- ServerGroupAdministratorRole 和 ServerGroupReaderRole msdb 数据库角色使您能够为创建服务器组的主体分配权限。
- 使用数据库镜像监视器时，请使用 dbm_monitor msdb 数据库角色。在将数据库注册到数据库镜像监视器之前，此角色不存在。
- PolicyAdministratorRole msdb 数据库角色使您能够为管理基于策略的管理策略和条件的主体分配权限。
- SQLAgentOperatorRole、SQLAgentReaderRole 和 SQLAgentUser msdb 数据库角色使您能够为 SQL Server 代理的主体分配权限。

**更多信息** 数据库角色
可以在 http://msdn.microsoft.com/en-us/library/ms189121(SQL.110).aspx 上了解有关数据库级角色的更多信息。

## 用户和角色目录视图

可以使用以下安全目录视图来确定数据库级别的用户、角色和权限信息：

- sys.database_principals 此目录视图提供有关数据库主体的信息，包括数据库角色、应用程序角色、SQL 用户和 Windows 用户。
- sys.database_role_members 此目录视图提供有关角色及其成员的安全主体的信息。
- sys.database_permissions 此目录视图提供有关分配给数据库级别安全主体的权限的信息。

## 包含用户

包含数据库没有外部依赖项。包含数据库的主要优点是，您可以将其移动到另一个实例，甚至移动到配置适当的云提供商，而无需进行额外配置即可使数据库正常工作。包含数据库不使用 SQL 登录名，而是使用包含用户。包含用户是没有 SQL Server 登录名的数据库用户。包含用户可以通过在连接字符串中指定凭据来连接到包含数据库。

![](img/05f0b38c2e0ae151aa45ed17b07ef887_241_0.png)

只有在实例级别启用包含数据库身份验证后，才能创建包含用户。可以通过执行以下 Transact-SQL 语句来实现：

```
sp_configure 'show advanced', 1;
RECONFIGURE WITH OVERRIDE;
GO
sp_configure 'contained database authentication', 1;
RECONFIGURE WITH OVERRIDE;
GO
```

配置实例以支持包含数据库身份验证后，可以创建支持包含的数据库。SQL Server 2012 支持部分数据库包含。可以使用带有 CONTAINMENT = PARTIAL 选项的 CREATE DATABASE 语句创建部分包含数据库。例如，要创建名为 partially_contained_db 的部分包含数据库，请执行以下 Transact-SQL 语句：

```
CREATE DATABASE partially_contained_db
CONTAINMENT = PARTIAL;
```

创建部分包含数据库后，可以使用 CREATE USER Transact-SQL 语句而无需指定现有的 SQL Server 登录名。例如，要从部分包含数据库创建名为 contained_user 且使用 SQL Server 进行身份验证的部分包含数据库用户，请执行该语句：

```
CREATE USER contained_user WITH PASSWORD = 'Pa$$w0rd';
```

也可以创建使用 Windows 身份验证的部分包含用户。例如，要创建映射到 contoso\contained_user_a 域帐户的部分包含数据库用户，请执行该语句：

```
CREATE USER [contoso\contained_user_a];
```

连接到包含数据库时，必须在“连接到服务器”对话框的连接属性中指定数据库，如图 5-11 所示，或在连接字符串中指定。

![](img/05f0b38c2e0ae151aa45ed17b07ef887_242_0.png)

图 5-11 使用包含用户进行连接

**更多信息** 部分包含数据库
要了解有关部分包含数据库的更多信息，请参阅 http://msdn.microsoft.com/en-us/library/ff929071(v=SQL.110).aspx 上的文章。

## 最小特权

最小特权原则是一项信息安全原则，规定仅授予安全主体执行所需任务所必需的权限。在 SQL Server 2012 中应用此原则时，这意味着您不应使用内置的服务器和数据库角色（这些角色被授予了混合权限），而应确定每个安全主体所需的特定权限，仅授予这些权限，而不是通过将主体添加到固定角色来更笼统地应用权限。例如，您不应授予数据库用户向特定数据库中任何表插入数据的能力，而应仅授予对数据库中有限数量表的插入数据权限。正确应用最小特权原则需要深入了解每个安全主体必须执行的任务，并在实例级别和数据库级别定制角色，以仅允许执行这些任务。

**更多信息** 最小特权原则
要了解有关最小特权原则的更多信息，请参阅以下文章：http://msdn.microsoft.com/en-us/magazine/cc188938.aspx#57。

## 应用程序角色

应用程序角色使您能够向特定应用程序授予权限。例如，您可能有一个需要与后端 SQL Server 2012 实例上托管的数据库交互的 Web 应用程序。用户不使用数据库用户权限访问数据库，而是使用分配给应用程序角色的权限来访问数据。此过程的一般方式如下：

1. 用户使用其凭据与连接到实例的客户端应用程序进行交互。
2. 应用程序执行 sp_setapprole 存储过程，使用配置为由应用程序使用的密码进行身份验证。
3. 身份验证通过后，应用程序角色被启用，连接使用分配给应用程序角色的权限。

可以在 SQL Server Management Studio 中通过右键单击数据库的“安全\角色”节点下的“应用程序角色”节点，然后选择“新建应用程序角色”来创建新的应用程序角色。这将打开“应用程序角色 - 新建”对话框，如图 5-12 所示。

