

没有理由泄露不必要的细节。在命令行连接时推荐的最佳实践是使用 /nolog，如下所示：

```
sqlplus /nolog
```

以经过身份验证的用户连接后，可以使用以下语法切换为另一个用户工作，该语法会将您的密码泄露给屏幕，但不会泄露给会话窗口：

```
SQL> CONNECT some_otheruser/some_password
```

或者，您可以通过网络服务名连接，如下所示：

```
SQL> CONNECT some_otheruser@net_service_name/some_password
```

或者，您可以带或不带网络服务名进行连接，以避免显示您的密码：

```
SQL> CONNECT some_otheruser
```

与前面的初始授权示例一样，系统会提示您输入密码。以这种方式输入密码也能防止他人窥视。

如果尝试运行 sqlplus 可执行文件并出现找不到 sqlplus 可执行文件的错误消息，则必须纠正该问题。检查 $ORACLE_HOME\bin（Windows）或 $ORACLE_HOME/bin（Linux 或 Unix）是否位于相应的 %PATH% 或 $PATH 环境变量中。与 PATH 类似，ORACLE_HOME 也是操作系统环境变量。ORACLE_HOME 应指向您安装 Oracle 数据库的位置。

> **注意**
> 请确保您的 %PATH% 或 $PATH 变量包含位于 ORACLE_HOME bin 目录中的 Oracle 可执行文件。

您可以使用以下命令检查路径环境变量的内容。有关设置这些变量的说明，请参阅适用于您平台和版本的 Oracle Database 安装指南：

- Windows: echo %PATH%
- Linux 或 Unix: echo $PATH

连接到 SQL*Plus 后，您将看到 SQL> 提示符。

如果您尚未创建自己的用户，可以使用系统用户名和密码连接并创建一个。Oracle 的根帐户是 sys 用户，但 Oracle 建议您使用 system 用户，该用户共享大多数管理权限和特权。这提供了一层保障，防止您直接更新位于 SYS 架构中的数据字典。

您在安装 Oracle 数据库时设置了 sys 和 system 用户的密码。如果您是 Oracle 新手，请参阅本附录稍后的“创建默认 Oracle 用户”侧边栏以获取说明。如果您未安装数据库，可以请安装数据库的人为您创建用户名。

创建用户后，必须向用户授予权限。权限允许用户连接到数据库并执行运行时任务。您还可以将权限作为组授予。这是通过角色完成的，角色是权限的集合。角色的注意事项是它们在不同版本之间会发生变化。

在通过角色授予权限之前，了解角色的具体作用至关重要。例如，您应避免授予 CONNECT 和 RESOURCE 角色，因为 Oracle Database 10g 文档宣布它们将在未来版本中弃用。这些角色在 Oracle Database 12c 中仍然可用。

Oracle 计划弃用 CONNECT 和 RESOURCE 角色，并开始在 Oracle Database 10g 文档中向客户通知此更改。

CONNECT 和 RESOURCE 角色在许多示例数据库和一些生产数据库中被过度使用。旧版角色可能会通过向用户帐户传递超出必要权限的权限而创建不必要的漏洞。在授予角色之前，您应始终检查任何角色附带哪些权限，您将在本附录稍后的“安全权限”部分了解这一点。承认这一注意事项，角色优于直接授予权限，因为它们提供了一层抽象。

向用户授予 RESOURCE 角色会自动向该用户授予无限表空间，至少直到表空间的物理文件对其施加的物理大小限制为止。

角色中抽象的好处是增加了一层安全性。尽管用户应该了解自己能做什么和不能做什么，但黑客不应该能够查询管理视图并发现以该用户身份能做什么。例如，当黑客获得数据库用户访问权限时，他通常会查询众所周知的视图来确定他可以对系统施加多少控制。通过角色授予权限会阻碍黑客从 Oracle 数据库的 USER_SYS_PRIVS 管理视图查询权限的能力。黑客只能通过 USER_ROLE_PRIVS 管理视图看到他直接获得的角色。这迫使用户（或以非超级用户身份行事的黑客）在知道自己能做什么或不能做什么之前先尝试语法。这种延迟可能会限制黑客造成的损害。有时，权限会传达执行重载行为的权限。Oracle CREATE PROCEDURE 权限就是一个示例。它允许您创建函数或过程。函数和过程是存储的可执行代码块，将输出返回给调用进程（参见第 8 章和第 9 章）。尽管函数和过程之间存在许多差异，但显著的差异在于函数的输出可以分配给变量，而过程的输出不能。过程没有可以作为表达式或赋值右操作数的结果。

用户可以在 USER_SYS_PRIVS 管理视图中查看其权限。您可以在本附录稍后的“安全权限”部分了解有关角色和权限的更多信息。

## 在 SQL*Plus 环境中工作

与其他 SQL 环境不同，SQL*Plus 环境不仅仅局限于运行 SQL 语句。最初，它是作为 SQL 报告编写器编写的。这意味着 SQL*Plus 包含许多功能，使其更友好、更有用。（这就是 SQL*Plus 最初被称为高级友好界面 [AFI] 的原因。）这些更友好、更有用功能的示例包括一组设计良好的格式扩展，使您能够格式化和聚合结果集数据。SQL*Plus 还允许您从命令行交互式编辑文件。

## 创建通用 PDB Oracle 用户

在此示例代码中，您将创建一个具有最小权限集的 student PDB Oracle 用户/架构。在进行这些更改之前，您需要以 PDB 的 ADMIN 用户身份连接，或使用 ALTER SESSION 将上下文更改为作为容器 sysdba 帐户的 PDB。

您使用以下语法将上下文更改为标准示例数据库 pdborcl PDB：

```
SQL> ALTER SESSION SET container=pdborcl;
```

以下示例展示了如何创建具有最小权限集的 student Oracle 用户/架构。首先，创建 PDB student 帐户（或让您的 DBA 创建它）：

```
SQL> CREATE USER student IDENTIFIED BY student
2 DEFAULT TABLESPACE pdb_users QUOTA 50M ON pdb_users
3 TEMPORARY TABLESPACE temp;
```

这是一个受限帐户，因为您在用户表空间中只能消耗最多 50MB 的空间，该表空间在所有示例 Oracle 数据库中均可用。表空间是一个逻辑单元，可以包含一个或多个用户以及一个或多个物理数据文件，用户可以在这些文件中读取和写入数据。表空间可以包含一个到多个物理文件，表空间的大小受这些文件中可用空间的限制。您可以在 Oracle Database 12c DBA Handbook（Oracle Press，2014）中了解有关表空间的更多信息。

接下来，您应向 student PDB 用户授予多个权限。数据控制语言 (DCL) 提供 GRANT 命令来执行此任务。GRANT 命令使授权用户能够向其他用户分配角色和权限。以下示例使用以逗号分隔的列表形式提供的权限：

```
SQL> GRANT create cluster, create indextype, create operator
2 , create procedure, create sequence, create session
3 , create table, create trigger, create type
4 , create view, unlimited tablespace TO student;
```

该授予通过 CREATE SESSION 权限扩展了连接到数据库的权限。

本节解释了如何为每个连接动态配置环境以满足您的需求，配置 SQL*Plus 以记住每个连接的设置，通过交互式帮助菜单发现功能，以及退出或离开 SQL*Plus 环境。

## 配置 SQL*Plus 环境

您可以通过两种方式配置 SQL*Plus 环境。一种方式要求您每次启动会话时都进行配置（动态配置）。另一种方式要求您配置 glogin.sql 文件，该文件是用户经过身份验证并与数据库建立连接后首先运行的内容。修改 glogin.sql 文件的注意事项是，任何更改都会成为 Oracle 数据库安装中所有用户的通用设置。此外，只有 Oracle 帐户的所有者才能进行这些更改。

