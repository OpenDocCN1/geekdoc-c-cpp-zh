

## F.2.1.2 设置程序变量

- --ssl (布尔值)
  启用 SSL 连接。--ssl 由其他每个 SSL 选项隐含；此选项的更常见用法是作为 --skip-ssl 以禁止 SSL 连接。

- --ssl-ca=file_name
  证书颁发机构文件的路径名。

- --ssl-capath=dir_name
  用于证书验证的受信任证书目录的路径名。

- --ssl-cert=file_name
  证书文件的路径名。

- --ssl-cipher=str
  列出可用于加密通过连接发送的流量的 SSL 密码的字符串。值应命名一个或多个由逗号分隔的密码类型。

- --ssl-key=file_name
  密钥文件的路径名。

- --ssl-verify-server-cert (布尔值)
  此选项仅适用于客户端程序。它告诉客户端检查从服务器接收的证书中的通用名称值。如果此值与客户端连接的主机不同，则连接尝试将被放弃。此选项在 MySQL 5.0.23/5.1.11 中引入。

多个 MySQL 程序拥有可设置的变量（操作参数）。设置变量的一种方法是将其名称视为选项。例如，要以 connect_timeout 变量设置为 10 来调用 mysql，请使用以下命令：

```
% mysql --connect_timeout=10
```

此语法还允许变量名中的下划线以短横线形式给出，使变量选项看起来更像其他选项：

```
% mysql --connect-timeout=10
```

对于表示缓冲区大小或长度的变量，如果指定的数字没有后缀，则值以字节为单位；也可以使用 'K'、'M' 或 'G' 后缀，分别表示千字节、兆字节或吉字节。后缀不区分大小写；可以使用 'k'、'm' 或 'g'。

设置程序变量的旧方法是使用 --set-variable 选项设置变量（或其短形式等价项 -O）。使用这些选项设置 connect_timeout 变量的语法如下：

```
% mysql --set-variable=connect_timeout=10
% mysql -O connect_timeout=10
```

--set-variable 和 -O 已弃用。

每个程序的变量均列在本附录的程序说明中，并显示在程序的帮助消息中（参见第 F.1 节，“显示程序的帮助消息”）。

## F.2.2 选项文件

大多数 MySQL 程序支持选项文件。这些文件提供了一种存储程序选项的方法，因此您无需在每次调用程序时在命令行上输入它们。对于二进制分发版，可以在 MySQL 安装目录下找到示例选项文件。如果您有源代码分发版，请在 support-files 目录中查找示例文件。它们的名称如 my-huge.cnf、my-large.cnf 等。（在 Windows 上，文件名后缀为 .ini。）

选项文件中指定的任何选项都可以通过在命令行上以不同值显式指定该选项来覆盖。

支持选项文件的 MySQL 程序会在多个位置查找它们。但是，选项文件缺失并不是错误。这意味着您通常必须自己创建选项文件。选项文件必须是文本文件，因此如果您在文字处理器中创建选项文件，请务必将其保存为纯文本格式，而不是文字处理器的原生文档格式。

在 Unix 下，如果存在，下表所示的选项文件将按顺序读取。

| 文件名 | 内容 |
|---|---|
| /etc/my.cnf | 全局选项 |
| /etc/mysql/my.cnf | 全局选项（MySQL 5.1.15 起） |
| $SYSCONFDIR/my.cnf | 全局选项 |
| $MYSQL_HOME/my.cnf | 服务器特定选项 |
| ~/.my.cnf | 用户特定选项 |

此外，如果使用 --defaults-extra-file 选项命名了文件，则它将在 ~/.my.cnf 之前读取。~ 表示您的主目录的路径名。

$SYSCONFDIR 来自在 MySQL 构建时传递给 configure 的 --sysconfdir 选项。其默认值是编译到分发版中的安装目录下的 etc 目录。此选项文件位置自 MySQL 5.0.21/5.1.10 起使用，尽管直到 5.0.53/5.1.22，由该位置命名的文件才最后被读取。

$MYSQL_HOME 是一个环境变量，可以为 mysqld_safe 设置，指向包含服务器特定选项文件的目录。如果未设置，mysqld_safe 会尝试自动设置它，以便在 MySQL 安装目录或数据目录中查找 my.cnf 文件。

在 Windows 下，如果存在，下表所示的选项文件将按顺序读取。

| 文件名 | 内容 |
|---|---|
| WINDIR\my.ini | 全局选项 |
| C:\my.ini, C:\my.cnf | 全局选项 |
| INSTALLDIR\my.ini | 全局选项 |

此外，如果使用 --defaults-extra-file 选项命名了文件，则它将在其他文件之后读取。WINDIR 是 Windows 目录的路径名（通常类似于 C:\Windows 或 C:\Winnt）。INSTALLDIR 是 MySQL 安装目录的路径名。

全局选项文件由所有感知选项文件的 MySQL 程序使用。Unix 上的用户特定文件由该用户运行的程序读取。服务器数据目录中的选项文件仅由以该目录作为默认数据目录位置构建的分发版中的程序使用。数据目录现已作为选项文件位置弃用。

Windows 用户在使用选项文件时应特别注意以下问题：

- Windows 路径名通常包含反斜杠 (\\) 字符，MySQL 将其视为转义字符。对于接受路径名值的选项，反斜杠应写为正斜杠 (/) 或双反斜杠 (\\\\)。

- 在 Windows 上，文件名可能隐藏扩展名显示。如果您创建名为 my.cnf 的选项文件，名称可能仅显示为 my。如果您注意到这一点并尝试将名称更改为 my.cnf，可能会发现选项文件不再工作。原因是您实际上已将文件从 my.cnf 重命名为 my.cnf.cnf！

与选项文件处理相关的几个选项在大多数 MySQL 程序中是标准的，并具有以下含义：如果使用其中任何选项，它必须是命令行上的第一个选项。

- --defaults-extra-file=file_name

指定除常规选项文件外要读取的选项文件。该文件在任何全局和服务器特定选项文件之后、用户特定文件之前读取。自 MySQL 5.0.6 起，该文件必须存在且可读，否则将发生错误。

- --defaults-file=file_name

指定读取选项的唯一文件。通常，程序会在多个位置搜索选项文件（如前所述），但如果指定了 --defaults-file，则仅读取命名的文件。该文件必须存在且可读，否则将发生错误。

- --defaults-group-suffix=suffix

读取通常名称的选项组，以及通常名称与给定后缀的连接名称的选项组。此选项在 MySQL 5.0.10 中引入。

- --no-defaults

禁止使用任何选项文件。此外，此选项会导致其他与选项文件相关的选项（例如 --defaults-file）不被识别。

- --print-defaults

打印如果在命令行上不带任何选项调用程序时将使用的选项值。这显示将从选项文件（和环境变量）中读取的值。--print-defaults 对于验证选项文件的正确设置很有用。如果 MySQL 程序似乎正在使用您从未指定的选项，它也很有用。您可以使用 --print-defaults 来确定选项是否正在从某个选项文件中读取。

程序的帮助消息列出了程序默认查找选项文件的位置（参见第 F.1 节，“显示程序的帮助消息”）。要读取的默认文件集受 --defaults-file、--defaults-extra-file 或 --no-defaults 的使用影响。

选项文件中的选项以组（或节）的形式指定。以下是示例：

```
[client]
user=sampadm
password=secret

[mysql]
skip-auto-rehash

[mysqlshow]
status
```

组名写在方括号内，不区分大小写。特殊的 [client] 组允许您指定适用于所有客户端程序的选项。否则，组名通常对应特定程序名称。在前面的示例中，[mysql] 表示 mysql 客户端的选项组，[mysqlshow] 表示 mysqlshow 的选项组。标准 MySQL 客户端程序同时查看 [client] 组和与客户端名称相同的组。例如，mysql 查看 [client] 和 [mysql] 组，而 mysqlshow 查看 [client] 和 [mysqlshow] 组。

请注意不要将仅由单个客户端理解的选项放在 [client] 组中。例如，skip-auto-rehash 专用于 mysql。如果将此选项放在 [client] 组中，您会突然发现其他客户端程序（例如

