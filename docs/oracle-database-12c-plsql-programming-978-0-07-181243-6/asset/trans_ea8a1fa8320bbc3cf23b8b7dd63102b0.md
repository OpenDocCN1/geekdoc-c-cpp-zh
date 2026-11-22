

## ALTER 语句

作为经验法则，仅在向调用者权限存储程序授予权限时才使用 PUBLIC 账户。附录 A 向您展示如何使用同义词定义和实现在定义者或调用者权限模型下运行的存储程序。

本节重点介绍如何使用 ALTER 语句更改您在数据库中创建的用户、数据库、表和索引，并探讨如何在 Oracle 中更改会话以满足您的需求。本节按以下主题组织：

- 用户
- 表
- 索引
- 对象类型

如前所述，在 Oracle 数据库中，用户与架构同义。数据库是私有工作区，对其所做的更改将保留，直到您再次删除或更改数据库。对数据库管理系统的连接是会话，会话仅在您连接到数据库架构的期间持续。当您通过注销或以另一用户身份连接到另一个数据库来断开连接时，对会话所做的任何更改都会丢失。除非您将表定义为临时表，否则表是永久结构。对表所做的更改（如数据库一样）将保留，直到您删除表、撤销更改或进行新更改。与表一样，索引存在的时间与其引用的表存在的时间一样长，除非您删除或更改表。虽然用户可以修改索引结构，但索引中的内容更改仅通过对引用表的更改发生。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_807_0.png)

> 注意 用户帐户在被授予配额和创建表的权限之前，在技术上并不拥有架构。

以下各节将讨论如何使用 Oracle ALTER 语句更改用户、表、索引和对象类型。您将了解开发人员在 Oracle 中使用这些结构所需的知识。您不会找到所有可对数据库执行或对其执行的操作的详尽列表，因为关于此主题已有整本书撰写，但我已尽力为您提供基础知识，以便在 Oracle 数据库中有效使用 ALTER 语句。

### 用户

在 Oracle DBMS 中，用户和架构是不可分割的。它们共享相同的名称，用户通常拥有架构上的所有定义者权限。这意味着您必须更改用户才能更改架构或数据库。更改数据库的命令实际上是在 Oracle 服务器上更改帐户。

Oracle 用户通常没有权限更改其用户或架构属性，除非已被授予超级用户权限。这意味着更改用户或架构的命令通常由系统用户运行。在大多数 Oracle 数据库中，删除用户是罕见的情况，但更改用户属性是常规操作。

ALTER USER 语句的原型允许您更改用户的属性，例如其角色、配置文件、存储、密码和帐户状态。ALTER USER 语句的通用原型如下所示：

```
ALTER USER user_name
  {IDENTIFIED
   {(BY current_password REPLACE new_password) |
    EXTERNALLY AS 'certificate_name' |
    (GLOBALLY AS 'directory_name')}
   [DEFAULT TABLESPACE tablespace_name]
   [TEMPORARY TABLESPACE tablespace_name | tablespace_group ]}
   [QUOTA {size_clause | UNLIMITED} ON tablespace_name
   [PROFILE profile_name]
   [DEFAULT ROLE {role_name | ALL EXCEPT role_name | NONE}]
   [PASSWORD EXPIRE]
   [ACCOUNT {LOCK | UNLOCK}]
   [{GRANT | REVOKE} CONNECT THROUGH
   {ENTERPRISE USERS |
    WITH {ROLE role_name | ALL EXCEPT role_name} |
    NO ROLES} [AUTHENTICATION REQUIRED])]
```

使用 ALTER USER 语句，您可以为用户配置三种不同的身份验证类型之一：密码、安全套接字层 (SSL) 证书和轻量目录访问协议 (LDAP) 证书。您还拥有过期密码（在终止员工时很有用）和锁定帐户的安全选项。

其他子句允许您更改默认或临时表空间，或配额、配置文件、角色或透传身份验证，这些操作都不常发生。开发人员也很少进行这些更改，因为这是 DBA 的职责。

如果用户丢失了密码，您可以像这样更改容器数据库 (CDB) 用户的密码：

```
ALTER USER student IDENTIFIED BY Polic3s;
```

然后您需要让用户知道新密码，并希望在用户登录以更改密码之前，没有人破解它。

更好的做法是，在更改密码后进一步使其过期。过期的密码会在用户登录时提示其输入新密码。您可以像这样使密码过期：

```
ALTER USER student PASSWORD EXPIRE;
```

用户将尝试像这样连接：

```
sqlplus student/Polic3s
```

然后将在 SQL*Plus 的命令行界面中看到以下消息和提示，用户将在其中输入新密码：

```
C:\data\oracle\sqlplus student/Polic3s
SQL*Plus: Release 12.1.0.0.2 Beta on Tue Mar 19 22:38:33 2013
Copyright (c) 1982, 2012, Oracle. All rights reserved.
Last Successful login time: Sun Mar 17 2013 00:01:54 -06:00
Connected to:
Oracle Database 12c Enterprise Edition Release 12.1.0.0.2 - 64bit Beta
With the Partitioning, OLAP, Advanced Analytics and Real Application Testing
ERROR: ORA-28001: the password has expired
Changing password for Polic3s
New password:
Retype new password:
Password changed
```

假设您已配置数据库以使用 LDAP 身份验证并提供了钱包，您还可以像这样将登录更改为 LDAP 验证：

```
ALTER USER student IDENTIFIED GLOBALLY AS 'CN=miles,O=oracle,C=US';
```

用户可以使用 ALTER USER 语句更改其密码。以下语法要求用户知道其当前密码：

```
ALTER USER student IDENTIFIED BY Polic3s REPLACE Beatles1964;
```

前面语法的唯一问题是它以纯文本形式披露了用户的新密码。不幸的是，无法绕过该语法限制。通常情况下，单个用户会记住自己的密码，并可以像这样更改它：

```
SQL> password
Changing password for STUDENT
Old password:
New password:
Retype new password:
Password changed
```

开发人员不更改表空间、角色和配置文件的原因是它们由超级用户帐户管理。这些超级用户帐户由管理数据库物理资源的 DBA 拥有。开发人员与系统管理员密切合作，以确保任何服务器上都有足够的磁盘空间和处理资源供数据库使用。

在笔记本电脑开发活动中，您应该知道如何执行的关键 DBA 活动是锁定和解锁帐户，例如 oe 示例或旧版 scott 架构。您可以使用以下语法解锁 oe 架构：

```
ALTER USER student ACCOUNT UNLOCK;
```

或者，您可以使用单个命令打开帐户并更改密码，如下所示：

```
ALTER USER student ACCOUNT UNLOCK IDENTIFIED BY Back10gs;
```

使用完这些示例架构后，您可以通过输入以下内容将其锁定：

```
ALTER USER student ACCOUNT LOCK;
```

在不主动使用用户架构时，绝不应将其保持打开（未锁定）状态。锁定未使用的架构（您可能需要重新打开）以及删除过时的架构，这只是一种最佳实践。

### 表

表定义和约束会因多种原因随时间而更改。这些更改发生是因为开发人员发现了更多关于业务模型的信息，这需要更改表定义。本节将探讨如何添加、修改和删除列或约束，重命名表、列或约束；以及删除表。

不过，首先您需要了解表定义如何存储在数据目录中。当您了解这些结构的规则及其存储方式时，您就会明白为什么 SQL 能够让您如此轻松地更改这么多内容。

#### 数据目录表定义

数据目录按数字存储一切，这恰好是通过代理主键实现的。数据库还在对象名称上维护一个唯一索引，这意味着在 Oracle 数据库中，每个架构只能使用一次名称。这个唯一值列表称为架构的命名空间。

如前所述，Oracle 在 sys 架构中维护数据目录，并提供对管理视图的访问，这些视图以 CDB_、DBA_、ALL_ 和 USER_ 为前缀。USER_ 前缀可供每个架构用于用户拥有的对象。CDB_ 前缀用于新的容器数据库视图。ALL_ 和 DBA_ 前缀让您访问他人拥有的对象，只有超级用户或管理用户才有权访问这些视图。

许多开发工具可以轻松显示来自数据目录视图的信息，例如 Oracle SQL Developer、Quest's Toad for Oracle 或 Oracle CASE 工具。有时您需要探索数据库以获取特定信息，最快的方法是对数据目录启动几个快速查询。允许您探索列定义（包括不可见列）的目录视图是 USER_TAB_COLUMNS 视图。允许您仅探索可见列列定义的目录视图是 USER_TAB_COLS 视图。另一个目录 USER_TAB_COLS 视图允许您仅探索可见列（表列的缩写）。

以下查询利用一些 SQL*Plus 格式来让您查找特定表的定义并以单页格式显示它：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_810_0.png)

```
SQL> COLUMN column_id FORMAT 999 HEADING "Column|ID #"
SQL> COLUMN table_name FORMAT A12 HEADING "Table Name"
SQL> COLUMN column_name FORMAT A18 HEADING "Column Name"
SQL> COLUMN data_type FORMAT A10 HEADING "Data Type"
SQL> COLUMN csize FORMAT 999 HEADING "Column|Size"
SQL> SELECT utc.column_id
2    , utc.table_name
3    , utc.column_name
4    , utc.data_type
5    , NVL(utc.data_length, utc.data_precision) AS csize
6  FROM user_tab_columns utc
7  WHERE utc.table_name = 'CONTACT';
```

表名是大写的，因为 Oracle 以大写字符串维护元数据文本。如果您更喜欢以小写或混合大小写输入表名和其他元数据值，可以将第 7 行替换为以下使用 UPPER 函数在比较前提升文本大小写的行：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_810_1.png)

```
7 WHERE utc.table_name = UPPER('contact');
```

