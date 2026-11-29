

3. 以下哪条 Transact-SQL 语句可从 Person.Address 表中删除 Sydney_Users 角色的 INSERT 权限？

A. GRANT INSERT ON [Person].[Address] to [Sydney_Users]
B. GRANT SELECT ON [Person].[Address] to [Sydney_Users]
C. DENY INSERT ON [Person].[Address] to [Sydney_Users]
D. REVOKE INSERT ON [Person].[Address] to [Sydney_Users]

4. 若要确保安全主体无法添加、修改或删除数据库中用户表存储的任何数据，应将其添加到哪个固定数据库角色？

A. db_datawriter
B. db_denydatawriter
C. db_denydatareader
D. db_owner

## Lesson 2: Troubleshooting SQL Server Security

## 第 2 课：排查 SQL Server 安全性问题

Troubleshooting SQL Server security involves ensuring that the security settings configured for an instance or database match the security requirements for that instance or database. In this lesson, you learn how to configure security settings for authentication and learn the catalog views and Transact-SQL statements you can use to resolve problems with SQL Server security.

排查 SQL Server 安全性问题涉及确保为实例或数据库配置的安全设置与该实例或数据库的安全要求相匹配。在本课中，你将学习如何配置身份验证的安全设置，并了解可用于解决 SQL Server 安全性问题的目录视图和 Transact-SQL 语句。

After this lesson, you will be able to:

完成本课后，你将能够：

- Troubleshoot authentication.
- Troubleshoot certificates and keys.
- Troubleshoot endpoints.

- 排查身份验证问题。
- 排查证书和密钥问题。
- 排查终结点问题。

Estimated lesson time: 60 minutes

预计课程时间：60 分钟

### Troubleshooting Authentication

### 排查身份验证问题

![](img/05f0b38c2e0ae151aa45ed17b07ef887_266_0.png)

The most common authentication problem is a security principal being unable to access the Database Engine instance, or a specific database in the case of contained databases, because of a forgotten password. Forgotten passwords must be reset, which is usually triggered by a call to the service desk.

最常见的身份验证问题是安全主体因密码遗忘而无法访问数据库引擎实例（或在包含数据库的情况下无法访问特定数据库）。必须重置遗忘的密码，这通常由服务台呼叫触发。

When SQL Server authentication is enabled, Group Policy controls how long an account is locked out, how many failed logins trigger a lockout, and the duration over which the logins must occur to trigger a lockout. These factors depend on the configuration of the following three Group Policy items, found in the Computer Configuration\Policies\Windows Settings\Security Settings\Account Policies\Account Lockout Policy Group Policy node:

启用 SQL Server 身份验证时，组策略控制账户被锁定的时间、触发锁定所需的失败登录次数以及必须发生登录的持续时间以触发锁定。这些因素取决于以下三个组策略项的配置，位于 Computer Configuration\Policies\Windows Settings\Security Settings\Account Policies\Account Lockout Policy 组策略节点中：

- **Account Lockout Duration** The length of time an account is locked out
- **Account Lockout Threshold** The number of failed logins that must occur to trigger a lockout
- **Reset Account Lockout Counter After** The duration in which the failed logins must occur to trigger a lockout

- **账户锁定时长** 账户被锁定的时间长度
- **账户锁定阈值** 触发锁定所必须发生的失败登录次数
- **重置账户锁定计数器后** 失败登录必须发生的持续时间以触发锁定

The default configuration of Active Directory does not define an account lockout policy. If some connections can be established while others cannot be established, check the Status page of the login’s properties, as shown in Figure 6-4, to verify the following:

Active Directory 的默认配置未定义账户锁定策略。如果某些连接可以建立而其他连接无法建立，请检查登录属性的“状态”页（如图 6-4 所示），以验证以下内容：

- Does the login have permission to connect to the Database Engine?
- Is the login disabled?
- If the login uses SQL Server authentication, has the login been locked out?

- 登录是否有权连接到数据库引擎？
- 登录是否已禁用？
- 如果登录使用 SQL Server 身份验证，登录是否已被锁定？

![](img/05f0b38c2e0ae151aa45ed17b07ef887_267_0.png)

FIGURE 6-4 Check login status

图 6-4 检查登录状态

You can query the sys.server_principals catalog view to determine whether a login is disabled.

可以查询 sys.server_principals 目录视图以确定登录是否已禁用。

You can use the ALTER LOGIN Transact-SQL statement with the MUST_CHANGE parameter to force a password change the next time a SQL Server-authenticated login is used to connect to the Database Engine instance. You can use the ALTER LOGIN Transact-SQL statement with the UNLOCK parameter to unlock a locked SQL Server-authenticated login.

可以使用带有 MUST_CHANGE 参数的 ALTER LOGIN Transact-SQL 语句，强制在下次使用 SQL Server 身份验证登录连接到数据库引擎实例时更改密码。可以使用带有 UNLOCK 参数的 ALTER LOGIN Transact-SQL 语句来解锁被锁定的 SQL Server 身份验证登录。

> **MORE INFO ALTER LOGIN**
> You can learn more about the ALTER LOGIN statement at http://msdn.microsoft.com/en-us/library/ms189828.aspx.

> **有关 ALTER LOGIN 的详细信息**
> 可在 http://msdn.microsoft.com/en-us/library/ms189828.aspx 上了解有关 ALTER LOGIN 语句的详细信息。

### Using Authentication Modes

### 使用身份验证模式

SQL Server 2012 supports two authentication modes: Windows authentication mode and mixed authentication mode. When Windows authentication mode is enabled, as shown in Figure 6-5, SQL Server authentication is disabled and cannot be used. If mixed authentication mode is enabled, both forms of authentication are used. If you choose to enable mixed authentication mode during setup, you must provide a strong password for the built-in SQL Server system administrator account, sa. If you choose Windows authentication mode, the sa account is created but disabled. If you choose to switch to mixed mode and enable the sa account, you must also configure the account with a strong password.

SQL Server 2012 支持两种身份验证模式：Windows 身份验证模式和混合身份验证模式。启用 Windows 身份验证模式时（如图 6-5 所示），SQL Server 身份验证处于禁用状态且不可用。如果启用混合身份验证模式，则同时使用两种身份验证形式。如果在安装过程中选择启用混合身份验证模式，则必须为内置的 SQL Server 系统管理员帐户 sa 提供强密码。如果选择 Windows 身份验证模式，则会创建 sa 帐户但将其禁用。如果选择切换到混合模式并启用 sa 帐户，还必须为该帐户配置强密码。

![](img/05f0b38c2e0ae151aa45ed17b07ef887_268_0.png)

FIGURE 6-5 Windows Authentication mode

图 6-5 Windows 身份验证模式

> **MORE INFO AUTHENTICATION MODES**
> 
> You can learn more about authentication modes at http://msdn.microsoft.com/en-us/library/ms144284.aspx.

> **有关身份验证模式的详细信息**
> 
> 可在 http://msdn.microsoft.com/en-us/library/ms144284.aspx 上了解有关身份验证模式的详细信息。

**Quick Check**

**快速检查**

- Which Transact-SQL statement can you use to unlock a locked-out login?

- 可以使用哪条 Transact-SQL 语句来解锁被锁定的登录？

**Quick Check Answer**

**快速检查答案**

- Use the ALTER LOGIN statement to unlock a locked-out login.

- 使用 ALTER LOGIN 语句来解锁被锁定的登录。

### Resolving Client Connection Problems

### 解决客户端连接问题

In some cases, authentication issues are not related to login and password but are caused by the client being unable to connect to a named instance because the SQL Server Browser service is disabled or is stopped, as shown in Figure 6-6. The browser service helps clients connect to instances that are not using fixed ports. You can resolve this problem by ensuring that the SQL Server Browser service is running.

在某些情况下，身份验证问题与登录名和密码无关，而是由于客户端无法连接到命名实例，原因是 SQL Server Browser 服务已禁用或已停止（如图 6-6 所示）。浏览器服务可帮助客户端连接到未使用固定端口的实例。可以通过确保 SQL Server Browser 服务正在运行来解决此问题。

![](img/05f0b38c2e0ae151aa45ed17b07ef887_269_0.png)

FIGURE 6-6 Browser service

图 6-6 浏览器服务

### Troubleshooting Certificates and Keys

### 排查证书和密钥问题

A common cause of problems related to keys is that the certificate used in key generation might have expired. You must also ensure that keys and certificates are regularly backed up because encrypted data must be unrecoverable if keys or certificates become corrupt. You can use the following security catalog views to view information about certificates and keys at the instance and database levels:

与密钥相关的问题的常见原因是用于密钥生成的证书可能已过期。还必须确保定期备份密钥和证书，因为如果密钥或证书损坏，加密数据将无法恢复。可以使用以下安全性目录视图查看实例和数据库级别的证书和密钥信息：

- **sys.asymmetric_keys** Provides information about each asymmetric key, including how the key is encrypted, how the private key is encrypted, the key length, and the algorithm used.
- **sys.certificates** Provides information on each certificate stored in the database, including certificate name, how the private key is encrypted, certificate serial number, certificate login security identifier (SID), certificate expiration, and the date when the private key was last backed up.
- **sys.key_encryptions** Provides information about each symmetric encryption specification when using the CREATE SYMMETRIC KEY statement with the ENCRYPTION BY parameter. Options include encryption by symmetric key, password, certificate, asymmetric key, and master key.
- **sys.symmetric_keys** Provides information for every symmetric key that has been created by using the CREATE SYMMETRIC KEY statement, including the database principal who owns the key, key length, and key generation algorithm.

- **sys.asymmetric_keys** 提供有关每个非对称密钥的信息，包括密钥的加密方式、私钥的加密方式、密钥长度以及使用的算法。
- **sys.certificates** 提供有关数据库中存储的每个证书的信息，包括证书名称、私钥的加密方式、证书序列号、证书登录安全标识符 (SID)、证书过期时间以及上次备份私钥的日期。
- **sys.key_encryptions** 在使用带有 ENCRYPTION BY 参数的 CREATE SYMMETRIC KEY 语句时，提供每个对称加密规范的信息。选项包括通过对称密钥、密码、证书、非对称密钥和主密钥进行加密。
- **sys.symmetric_keys** 提供使用 CREATE SYMMETRIC KEY 语句创建的每个对称密钥的信息，包括拥有该密钥的数据库主体、密钥长度和密钥生成算法。

> **MORE INFO SYS.CERTIFICATES**
> You can learn more about the sys.certificates catalog view at http://technet.microsoft.com/en-us/library/ms189774(SQL.110).aspx.

> **有关 SYS.CERTIFICATES 的详细信息**
> 可在 http://technet.microsoft.com/en-us/library/ms189774(SQL.110).aspx 上了解有关 sys.certificates 目录视图的详细信息。

### Troubleshooting Endpoints

### 排查终结点问题

The first step in troubleshooting endpoints is to understand the precise configuration of the endpoint that is causing the issue you must resolve. You can query the following catalog views to determine more about the configuration of endpoints configured on a Database Engine instance:

排查终结点问题的第一步是了解导致必须解决的问题的终结点的精确配置。可以查询以下目录视图以了解有关数据库引擎实例上配置的终结点的更多配置信息：

- **sys.database_mirroring_endpoints** Provides information on endpoints used for database mirroring and AlwaysOn Availability Groups. You can use this catalog view to determine the connection authentication type and the properties of any certificate used to secure the endpoint.
- **sys.endpoints** Provides information about each endpoint created on the instance. Includes information on endpoint protocol, payload type, and endpoint state.
- **sys.http_endpoints** Provides information on each endpoint that uses the HTTP protocol. Enables you to determine whether Secure Sockets Layer (SSL) is in use and the type of authentication method that has been configured for the endpoint.
- **sys.service_broker_endpoints** Provides information on service broker endpoints, including authentication configuration, encryption algorithm, and the identifier of any certificate used for authentication.
- **sys.tcp_endpoints** Provides information about the TCP endpoints in the system, including port number, IP address, and whether the port is dynamic.

- **sys.database_mirroring_endpoints** 提供用于数据库镜像和 AlwaysOn 可用性组的终结点的信息。可以使用此目录视图来确定连接身份验证类型以及用于保护终结点的任何证书的属性。
- **sys.endpoints** 提供实例上创建的每个终结点的信息。包括终结点协议、有效负载类型和终结点状态的信息。
- **sys.http_endpoints** 提供使用 HTTP 协议的每个终结点的信息。可用于确定是否正在使用安全套接字层 (SSL) 以及为终结点配置的身份验证方法类型。
- **sys.service_broker_endpoints** 提供服务代理终结点的信息，包括身份验证配置、加密算法以及用于身份验证的任何证书的标识符。
- **sys.tcp_endpoints** 提供系统中 TCP 终结点的信息，包括端口号、IP 地址以及端口是否为动态端口。

> **MORE INFO ENDPOINT CATALOG VIEWS**
> You can learn more about endpoint catalog views at http://msdn.microsoft.com/en-us/library/ms180076.aspx.

> **有关终结点目录视图的详细信息**
> 可在 http://msdn.microsoft.com/en-us/library/ms180076.aspx 上了解有关终结点目录视图的详细信息。

When troubleshooting the security endpoint, you might need to alter the authentication or encryption settings. It is also possible that the endpoint is in a stopped state. You can configure an existing endpoint by using the ALTER ENDPOINT Transact-SQL statement. For example:

排查安全终结点问题时，可能需要更改身份验证或加密设置。终结点也可能处于停止状态。可以使用 ALTER ENDPOINT Transact-SQL 语句配置现有终结点。例如：

- To start a stopped endpoint, use the ALTER ENDPOINT statement with the STATE parameter.
- You can change the endpoint authentication by using the ALTER ENDPOINT statement with the AUTHENTICATION parameter.
- You can enable, disable, or require encryption by using the ALTER ENDPOINT statement with the ENCRYPTION parameter.

- 若要启动已停止的终结点，请使用带有 STATE 参数的 ALTER ENDPOINT 语句。
- 可以使用带有 AUTHENTICATION 参数的 ALTER ENDPOINT 语句更改终结点身份验证。
- 可以使用带有 ENCRYPTION 参数的 ALTER ENDPOINT 语句启用、禁用或要求加密。

