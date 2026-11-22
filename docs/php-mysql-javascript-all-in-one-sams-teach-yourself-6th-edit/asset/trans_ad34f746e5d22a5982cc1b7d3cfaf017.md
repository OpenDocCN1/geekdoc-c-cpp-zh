

如果用户 joe 使用密码 abc123 从 localhost 连接到 myDb 数据库，MySQL 会在流程的第 2 步检查 joe 可以执行的操作。就我们的目的而言，假设 joe 可以选择数据但不允许插入数据。事件和错误的序列如下：

```
# mysql -b localhost -u joe -pabc123 test
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 12 to server version: 5.7.18-log
Type 'help;' or '\h' for help. Type '\c' to clear the buffer.

mysql> SELECT * FROM test_table;
+----+-------------+
| id | test_field  |
+----+-------------+
|  1 | blah        |
|  2 | blah blah   |
+----+-------------+
2 rows in set (0.0 sec)

mysql> INSERT INTO test_table VALUES ('', 'my text');
Error 1044: Access denied for user: 'joe@localhost' (Using password: YES)
```

基于操作的权限在具有多个管理级别的应用程序中很常见。例如，如果您创建了一个包含个人财务数据的应用程序，您可能只授予初级员工 SELECT 权限，但授予具有安全许可的高级员工 INSERT 和 DELETE 权限。

在大多数情况下，当您通过互联网服务提供商访问 MySQL 时，您只能使用一个用户和一个数据库。默认情况下，该用户可以访问该数据库中的所有表，并被允许执行所有命令。在这种情况下，作为开发人员，您有责任通过编程创建安全的应用程序。

但是，如果您是自己服务器的管理员，或者您的互联网服务提供商允许您添加任意数量的数据库和用户并修改用户的访问权限，您可以按照以下小节中所述的方式进行操作。

## 将用户添加到 MySQL

通过第三方应用程序管理服务器可能会为您提供一种使用向导式过程或图形界面添加用户的简单方法。但是，通过 MySQL shell 添加用户并不困难，尤其是如果您了解刚才学到的 MySQL 使用的安全检查点。

要添加新用户帐户，请以 root 用户身份连接到 MySQL 并使用 ADD USER 命令。语法如下：

```
ADD USER 'username'@'hostname' IDENTIFIED BY 'password';
```

例如，如果您想创建名为 john、密码为 99hjc!5 的用户，并且希望此实例能够从任何主机连接，请使用此命令：

```
ADD USER 'john'@'%' IDENTIFIED BY '99hjc!5';
```

请注意通配符 % 的用法。在此示例中，% 替换了已知世界中所有主机的列表——这确实是一个非常长的列表。

以下是使用 ADD USER 命令添加用户的另一个示例，这次是添加名为 jane、密码为 45sdg11 的用户。此新用户只能从特定主机连接：

```
ADD USER 'jane'@'janescomputer.company.com' IDENTIFIED BY '45sdg11';
```

如果您知道 janescomputer.company.com 的 IP 地址为 63.124.45.2，您可以在命令的主机名部分替换该地址，如下所示：

```
ADD USER 'jane'@'63.124.45.2' IDENTIFIED BY '45sdg11';
```

关于添加用户的一点说明：始终使用密码，并确保密码足够安全！

创建用户后，您使用 GRANT 命令为该用户分配权限。GRANT 命令的简单语法如下：

```
GRANT privileges ON databasename.tablename TO 'username'@'host';
```

例如，要将 myCompany 数据库上的所有权限授予 john，请使用此命令：

```
GRANT ALL ON myCompany.* TO 'john'@'%';
```

这次请注意通配符 * 的用法，它表示所有表。* 也可以用于表示所有数据库，如下所示：

```
GRANT ALL ON *.* TO 'john'@'%';
```

以下是另一个示例，授予 jane 在 myCompany 数据库的所有表上发出 SELECT、INSERT、UPDATE 和 DELETE 命令的权限：

```
GRANT SELECT, INSERT, UPDATE, DELETE ON myCompany.* TO 'jane'@'janescomputer.company.com';
```

以下是您可以授予用户的一些常见权限。有关完整列表，请参阅 MySQL 手册中 http://dev.mysql.com/doc/refman/5.7/en/grant.html 处的 GRANT 条目。

- ALL—授予用户所有常见权限。
- ALTER—用户可以修改（alter）表、列和索引。
- CREATE—用户可以创建数据库和表。
- DELETE—用户可以删除表中的记录。
- DROP—用户可以删除（drop）表和数据库。
- INDEX—用户可以添加或删除索引。
- INSERT—用户可以向表中添加记录。
- PROCESS—用户可以查看和停止系统进程；只有受信任的用户才能执行此操作。
- REFERENCES—用户可以创建外键。
- RELOAD—用户可以发出 FLUSH 语句；只有受信任的用户才能执行此操作。
- SELECT—用户可以从表中选择记录。
- SHOW DATABASES—用户可以检索 MySQL 管理的数据库列表。
- UPDATE—用户可以更新（修改）表中的记录

添加用户并授予权限后，您可以在 MySQL 监视器中发出 `FLUSH PRIVILEGES` 命令以重新加载权限表，使其生效。

## 删除用户权限

删除权限与添加权限一样简单；不使用 GRANT 命令，而是使用 REVOKE。REVOKE 命令语法如下：
`REVOKE privileges ON databasename.tablename FROM 'username'@'host';`

要撤销用户 john 在 myCompany 数据库中插入项目的权限，请发出此 REVOKE 语句：
`REVOKE INSERT ON myCompany.* FROM 'john'@'%';`

同样，为了让服务器了解您的更改，请在 MySQL 监视器中发出 `FLUSH PRIVILEGES` 命令。

本页故意留空

## 附录 C 安装和配置 Apache

### 本附录您将学到：

- 如何安装 Apache 服务器
- 如何对 Apache 进行配置更改
- Apache 日志和配置文件的存储位置

在本附录中，您将安装 Apache Web 服务器并熟悉其主要组件，包括日志和配置文件。

在安装 Apache 之前，请确保您的计算机上当前未运行 Web 服务器（例如，以前版本的 Apache 或 Microsoft Internet Information Services）。您可能需要卸载或以其他方式禁用现有服务器。您可以运行多个 Web 服务器，但它们必须在不同的地址和端口组合上运行。

### Apache 的当前版本

Apache HTTP 服务器网站 http://httpd.apache.org 显示了 Apache 2.2.x 和 Apache 2.4.x 版本的发布公告。Apache 软件基金会维护这两个版本，但 Apache 2.4.x 中的功能包含最新和最先进的特性；本文使用的是该版本。但是，如果您选择安装（或已经在本地或外部开发环境中安装了）Apache 2.2.x，本书中的所有 PHP 和 MySQL 代码仍将按描述工作。事实上，您会发现许多托管提供商仍在使用 Apache 2.0.x——甚至不是 Apache 2.2.x，更不用说最新的 Apache 2.4.x 分支了。本附录中的安装说明指的是 Apache HTTP 服务器版本 2.4.26，除非另有说明，这是撰写本文时可用的最佳软件版本。

Apache 软件基金会使用次要版本号和修订号来发布包含安全增强或错误修复的更新。次要版本和修订版本都不遵循固定的发布计划。当增强或修复添加到代码并经过彻底测试后，Apache 软件基金会会发布新版本。

当您购买本书时，版本号可能已更改为 2.4.27 或更高版本。如果是，请阅读更改列表，该列表链接自 http://httpd.apache.org/download.cgi 的下载区域，以了解任何安装/配置过程更改。这些过程构成了本附录的主要内容。

虽然版本更新之间不太可能更改任何安装说明，但请始终检查您安装和维护的软件的更改日志。如果在阅读本书期间发生次要或修订更改，但更改日志未注明安装更改，请在心中记下，并在安装说明及随附图中出现的地方替换新版本号。

### 选择合适的安装方法

在设置基本 Apache 安装时，您有几种选择。Apache 是开源软件，这意味着您可以访问软件的完整源代码，从而使您能够构建自己的自定义服务器。此外，大多数现代 UNIX 平台都提供预构建的 Apache 二进制分发版。最后，Apache 已随多种 Linux 发行版捆绑，您甚至可以从供应商处购买带有支持包的商业版本。此处的示例教您在使用 Linux/UNIX 时如何从源代码构建 Apache，以及在计划在 Windows 系统上运行 Apache 时如何使用安装程序。

### 从源代码构建

从源代码构建为您提供了最大的灵活性，因为它使您能够构建自定义服务器、删除不需要的模块，并使用第三方模块扩展服务器。从源代码构建 Apache 使您能够轻松升级到最新版本并快速应用安全补丁，而供应商提供的更新版本可能需要几天或几周才能发布。对于简单的安装，从源代码构建 Apache 的过程并不特别困难，但当涉及第三方模块和库时，复杂性可能会增加。

### 安装二进制文件

Linux/UNIX 二进制安装可从供应商处获得，也可以从 Apache 软件基金会网站下载。二进制安装为系统管理知识有限或无特殊配置需求的用户提供了一种方便的安装 Apache 的方式。第三方商业供应商提供预打包的 Apache 安装，连同应用程序服务器、其他模块、支持等。Apache 软件基金会为 Windows 系统提供安装程序——这是一个编译器不如 Linux/UNIX 系统常见的平台。

