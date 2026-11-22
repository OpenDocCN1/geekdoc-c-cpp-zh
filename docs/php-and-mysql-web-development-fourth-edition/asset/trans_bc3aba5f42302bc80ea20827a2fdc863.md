

REQUIRE X509 对证书内容不施加任何约束，前提是证书有效。为更加严格，REQUIRE 允许你指示客户端的 X509 证书必须具有某些特征。这些特征通过 REQUIRE 子句中的 ISSUER 或 SUBJECT 选项指定。ISSUER 和 SUBJECT 分别指证书颁发者和接收者。例如，sampdb 发行版的 ssl 目录中包含一个客户端证书文件 client-cert.pem，可用于测试 SSL 连接。证书中的颁发者和主体值可使用 openssl 命令显示：

```
% openssl x509 -issuer -subject -noout -in client-cert.pem
issuer= /C=US/ST=WI/L=Madison/O=sampdb/OU=CA/CN=sampdb
subject= /C=US/ST=WI/L=Madison/O=sampdb/OU=Client/CN=sampdb
```

以下 GRANT 语句指示一个账户，客户端必须出示同时匹配这两个值的证书：

```
GRANT ALL ON sampdb.* TO 'eladio'@'%.snake.net'
REQUIRE ISSUER '/C=US/ST=WI/L=Madison/O=sampdb/OU=CA/CN=sampdb'
AND SUBJECT '/C=US/ST=WI/L=Madison/O=sampdb/OU=Client/CN=sampdb';
```

你也可以使用 REQUIRE 指示连接必须使用特定的密码类型进行加密：

```
GRANT ALL ON sampdb.* TO 'eladio'@'%.snake.net'
REQUIRE CIPHER 'DHE-RSA-AES256-SHA';
```

要明确指示不需要安全连接，请使用 REQUIRE NONE。创建新账户时这是默认设置，但对于从当前具有 SSL 要求的账户中移除 SSL 要求很有用。

使用 REQUIRE 子句时需注意以下几点：

- 发出要求账户仅使用安全连接的 GRANT 语句只会在账户上设置一个约束。它并未实际提供客户端程序使用该账户安全连接的手段。要实现这一点，MySQL 必须配置为包含 SSL 支持，并且必须以特定方式启动服务器和客户端。第 13.3 节“设置安全连接”描述了如何执行此操作。
- 如果指定账户的连接必须使用 SSL，但服务器或客户端程序均不支持 SSL，则该账户实际上无法使用。
- REQUIRE 仅用于指示账户是否必须使用安全连接。如果服务器和客户端程序配置了 SSL 支持，任何用户仍然可以使用安全连接，即使不被要求这样做。
- 对于不通过外部网络连接到服务器的账户，使用 REQUIRE 子句几乎没有意义。此类连接无法被窃听，因此对其加密不会带来任何收益，反而会增加不必要的计算负载。此类账户包括仅通过 Unix 套接字文件、命名管道、共享内存或 IP 地址 127.0.0.1（主机的环回接口）连接到服务器的账户。这些连接使用在主机内部处理的接口，且没有流量跨越外部网络。

## 12.4.2.4 使账户能够管理权限

你可以通过指定 WITH GRANT OPTION 子句，使账户能够将其自身权限授予其他账户。要使用此子句，你自身必须拥有 GRANT OPTION 权限。

授予账户 GRANT OPTION 权限的一个原因是使数据库所有者能够控制对数据库的访问：将数据库上的所有权限（包括 GRANT OPTION 权限）授予所有者。例如，如果你希望 alicia 能够从 big-corp.com 域中的任何主机连接，并管理 sales 数据库中所有表的权限，请按如下方式设置账户：

```
CREATE USER 'alicia'@'%.big-corp.com' IDENTIFIED BY 'shale';
GRANT ALL ON sales.* TO 'alicia'@'%.big-corp.com' WITH GRANT OPTION;
```

实际上，WITH GRANT OPTION 子句使你能够将访问授予权限委派给另一个用户。但需注意，两个拥有 GRANT OPTION 权限的用户可以相互授予各自的权限。如果你给一个用户仅授予了 SELECT 权限，而另一个用户除了 SELECT 权限外还拥有 GRANT OPTION 和其他权限，则第二个用户可以使第一个用户“变强”。

授予 GRANT OPTION 权限的另一种方法是直接将其列在 GRANT 语句的开头部分：

```
GRANT OPTION ON sales.* TO 'alicia'@'%.big-corp.com';
```

但是，如下语句将无法工作：

```
GRANT ALL,GRANT OPTION ON sales.* TO 'alicia'@'%.big-corp.com';
```

在 GRANT 语句中，ALL 只能单独使用，不能与其他权限说明符列在一起。

GRANT OPTION 适用于授予级别或以下的所有权限，而非单个权限。如果在给定级别授予账户 GRANT OPTION 权限，则该账户可以授予其在该级别持有的任何权限。你不能指定该账户可以授予其在该级别持有的某些权限而不授予其他权限。

## 12.4.2.5 限制账户的资源消耗

MySQL 系统允许你限制账户每小时连接到服务器的次数，以及账户每小时可发出的语句或更新数量。要指定这些限制，请使用 WITH 子句。以下语句设置账户 'spike'@'localhost'，该账户对 sampdb 数据库拥有完全访问权限，但每小时只能连接十次，每小时最多可发出 200 条语句（其中最多 50 条可以是更新）：

```
CREATE USER 'spike'@'localhost' IDENTIFIED BY 'pyrite';
GRANT ALL ON sampdb.* TO 'spike'@'localhost'
WITH MAX_CONNECTIONS_PER_HOUR 10 MAX_QUERIES_PER_HOUR 200
MAX_UPDATES_PER_HOUR 50;
```

每个选项的默认值为零，即“无限制”。这意味着如果你对账户设置了资源限制，可以通过将限制值更改为零来移除限制。例如，要移除 spike 每小时可连接次数的限制，请使用以下语句：

```
GRANT USAGE ON *.* TO 'spike'@'localhost'
WITH MAX_CONNECTIONS_PER_HOUR 0;
```

用户不能通过使用多个连接到服务器来规避这些限制，因为给定账户的所有连接都会一起计算。

从 MySQL 5.0.3 开始，第四个资源限制 MAX_USER_CONNECTIONS 可用于控制账户可拥有的最大同时连接数。如果限制为零（默认值），则限制由 max_user_connections 系统变量的值控制。非零值将账户限制为该数量的同时连接。

WITH 子句中资源管理选项的顺序无关紧要。任何拥有 RELOAD 权限的管理用户都可以通过发出 FLUSH USER_RESOURCES 语句来重置当前计数器值。FLUSH PRIVILEGES 也会执行此操作。计数器重置后，已达到每小时限制的账户即可再次连接并发出语句。如果你发出设置该账户限制的 GRANT 语句，则单个账户也会发生重置。

## 12.4.3 显示账户权限

要查看账户拥有的权限，请使用 SHOW GRANTS 语句：
SHOW GRANTS FOR 'sampadm'@'localhost';

要查看自己的权限，请使用以下任一语句：
SHOW GRANTS;
SHOW GRANTS FOR CURRENT_USER();

## 12.4.4 撤销权限和删除用户

要移除账户的部分或全部权限，请使用 REVOKE 语句。REVOKE 的语法与 GRANT 语句有些相似，只是 to 替换为 FROM，且没有 IDENTIFIED BY、REQUIRE 或 WITH 子句：
REVOKE privileges [(columns)] ON what FROM account;

例如，以下 GRANT 语句授予 sampdb 数据库上的所有权限，而 REVOKE 语句移除账户对现有行进行更改的权限：
GRANT ALL ON sampdb.* TO 'boris'@'localhost';
REVOKE DELETE,UPDATE ON sampdb.* FROM 'boris'@'localhost';

