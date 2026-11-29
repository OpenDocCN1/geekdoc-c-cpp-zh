

## 用户定义的服务器角色

用户定义的服务器角色是 SQL Server 2012 的新功能。当现有服务器角色之一不适合您的特定要求时，可以使用用户定义的服务器角色来创建自定义服务器角色。创建用户定义的服务器角色涉及执行以下步骤：

- 创建用户定义的服务器角色
- 向角色授予服务器级权限
- 将 SQL Server 登录名添加到角色

可以使用 SQL Server Management Studio 创建用户定义的服务器角色，并执行以下步骤：

- 1. 在 SQL Server Management Studio 中，右键单击“安全\服务器角色”节点，然后单击“新建服务器角色”。

- 2. 在“新建服务器角色”对话框中（如图 5-5 所示），输入服务器角色名称。展开要分配给用户定义的服务器角色的可保护资源，然后选择要分配的权限。

![](img/05f0b38c2e0ae151aa45ed17b07ef887_228_0.png)

图 5-5 创建用户定义的服务器角色

- 3. 在“成员”页上，单击“添加”。在“选择服务器登录名或角色”对话框中，单击“浏览”以浏览可以添加到用户定义的服务器角色的 SQL 登录名。

可以使用 CREATE SERVER ROLE 语句创建用户定义的服务器角色。例如，要创建名为 Modify_Databases 的新用户定义的服务器角色，请执行此语句：

```
CREATE SERVER ROLE Modify_Databases;
```

使用 CREATE SERVER ROLE 语句并带有 AUTHORIZATION 选项时，将使用 AUTHORIZATION 子句指定的主体授予服务器角色的所有权。如果不使用 AUTHORIZATION 子句，该角色将由执行 CREATE SERVER ROLE 语句的安全主体拥有。

可以使用 GRANT 语句向用户定义的服务器角色授予权限。例如，要向 Modify_Databases 角色授予 ALTER ANY DATABASE 权限，请执行以下 Transact-SQL 语句：

```
GRANT ALTER ANY DATABASE TO Modify_Databases;
```

可以使用 DENY 语句向用户定义的服务器角色应用 DENY 权限。可以使用 REVOKE 语句从用户定义的服务器角色中删除 GRANT 或 DENY 权限。可以使用 ALTER SERVER ROLE 语句修改服务器角色的成员是哪些登录名。可以使用 ADD MEMBER 选项添加服务器主体，并使用 DROP MEMBER 选项删除服务器主体。

## 凭据

凭据存储有助于连接到数据库引擎实例外部资源的身份验证信息。可以将单个凭据映射到多个 SQL 登录名，但只能将单个 SQL 登录名映射到一个凭据。

可以在 SQL Server Management Studio 中通过导航到“安全”节点、右键单击“凭据”节点并选择“新建凭据”来创建凭据。在“新建凭据”对话框中（如图 5-6 所示），输入凭据名称、凭据标识和与凭据关联的密码，并选择是否将凭据与特定加密提供程序关联。

也可以使用 CREATE CREDENTIAL Transact-SQL 语句创建凭据。例如，要创建名为 RemoteFTP、使用 FTP_Login 标识和密码 Pa$$w0rd 的凭据，请执行以下语句：

```
CREATE CREDENTIAL RemoteFTP with IDENTITY = 'FTP_Login', SECRET = 'Pa$$w0rd';
```

更多信息：凭据 您可以在 http://msdn.microsoft.com/en-us/library/ms161950(SQL.110).aspx 上了解有关凭据的更多信息。

![](img/05f0b38c2e0ae151aa45ed17b07ef887_230_0.png)

图 5-6 新建凭据

## 实践 SQL Server 登录名和服务器角色

在此实践中，您将创建同时使用 Windows 身份验证和 SQL Server 身份验证的 SQL Server 登录名，将 SQL 登录名添加到固定服务器角色，并创建用户定义的服务器角色。

### 练习 1 创建 SQL 登录名

在此练习中，您将创建使用各种身份验证方法的不同 SQL 登录名。要完成此练习，请执行以下步骤：

- 1. 在 SQL-A 上使用计算机管理控制台创建名为 local_group_b 的本地安全组。
- 2. 使用计算机管理控制台创建名为 local_account_b 的本地用户帐户，并为该帐户分配密码 Pa$$w0rd。
- 3. 在域控制器 (DC) 上使用“Active Directory 用户和计算机”控制台在 Users 容器中创建名为 domain_group_b 的全局安全组。
- 4. 在域控制器上使用“Active Directory 用户和计算机”控制台在 Users 容器中创建名为 domain_user_b、密码为 Pa$$w0rd 的用户帐户。
- 5. 使用 SQL Server Management Studio 创建名为 sql_user_b 的 SQL Server 身份验证登录名。
- 6. 使用 SQL Server Management Studio 基于 local_account_b 和 domain_group_b 安全主体创建 Windows 身份验证登录名。
- 7. 使用 Transact-SQL 语句创建名为 sql_user_c 的 SQL Server 身份验证登录名。
- 8. 使用 Transact-SQL 语句基于 local_group_b 本地组和 domain_user_b 域帐户创建 Windows 身份验证登录名。

### 练习 2 服务器角色

在此练习中，您将配置和验证固定服务器角色的成员身份。要完成此练习，请执行以下步骤：

- 1. 使用 SQL Server Management Studio 将 sql_user_b 登录名添加到 setupadmin 固定服务器角色。
- 2. 使用 Transact-SQL 将 domain_group_b 登录名添加到 bulkadmin 固定服务器角色。
- 3. 使用适当的存储过程验证在步骤 1 和 2 中配置的角色成员身份。

### 练习 3 用户定义的服务器角色

在此练习中，您将创建用户定义的服务器角色。要完成此练习，请执行以下步骤：

- 1. 使用 SQL Server Management Studio 创建名为 Login_Manager 的用户定义的服务器角色。
- 2. 向 Login_Manager 用户定义的服务器角色授予 Alter Any Login 权限。
- 3. 将 contoso\domain_group_b SQL 登录名添加到此用户定义的服务器角色。
- 4. 使用 Transact-SQL 创建名为 Database_Creator 的用户定义的服务器角色。
- 5. 使用 Transact-SQL 向 Database_Creator 用户定义的服务器角色授予 Create Any Database 权限。
- 6. 使用 Transact-SQL 将与 domain_user_b 关联的登录名添加到 Database_Creator 用户定义的服务器角色。

## 课程摘要

- SQL Server 登录名允许在实例级别进行访问。您可以创建映射到本地或基于域的用户帐户或本地或基于域的安全组的 SQL Server 登录名。您还可以创建由 SQL Server 身份验证或使用证书或非对称密钥进行身份验证的 SQL Server 登录名。

- 九个固定服务器角色与 SQL Server 2012 数据库引擎实例相关联。您不能更改其中八个角色分配的权限，但可以修改这些角色的成员身份。

- 您可以更改分配给 public 固定服务器角色的权限，但不能修改 public 固定服务器角色的成员身份。

- 用户定义的服务器角色是 SQL Server 2012 中的新功能。您可以向用户定义的服务器角色分配自定义权限。

- 您可以根据 SQL Server 登录名授予或拒绝访问权限。

## 课程复习

回答以下问题以测试您对本课信息的掌握情况。您可以在本章末尾的“答案”部分找到这些问题的答案以及解释每个答案选项正确或错误的原因。

- 1. 安全主体必须在实例级别拥有以下哪项权限才能创建 SQL 登录名？

- A. ALTER ANY LOGIN
- B. ALTER ANY CREDENTIAL
- C. ALTER ANY ENDPOINT
- D. ALTER SETTINGS

- 2. 您正在管理安装在名为 SQL-SYD 的服务器上的 SQL Server 2012 实例。您想要创建映射到 CONTOSO 域中 Research 安全组的 SQL Server 登录名。应使用以下哪条语句来实现此目标？

- A. CREATE LOGIN [Research] WITH PASSWORD = 'Pa$$w0rd'
- B. CREATE USER [Research] WITH PASSWORD = 'Pa$$word'
- C. CREATE LOGIN 'CONTOSO\Research' FROM WINDOWS
- D. CREATE USER 'CONTOSO\Research'

- 3. 您想要在服务器 SQL-A 上创建名为 Development 的实例级安全主体。此安全主体应使用密码 Pa$$w0rd 并由 SQL Server 2012 实例进行身份验证。应使用以下哪条 Transact-SQL 语句来实现此目标？

- A. CREATE LOGIN 'SQL-A\Development' FROM WINDOWS
- B. CREATE USER 'SQL-A\Development'
- C. CREATE LOGIN [Development] WITH PASSWORD = 'Pa$$w0rd'
- D. CREATE USER [Development] WITH PASSWORD = 'Pa$$word'

- 4. 遵循最小权限原则，如果希望用户能够删除和还原数据库，应将 SQL Server 登录名添加到以下哪个固定服务器级角色？

- A. sysadmin
- B. securityadmin
- C. setupadmin
- D. dbcreator

