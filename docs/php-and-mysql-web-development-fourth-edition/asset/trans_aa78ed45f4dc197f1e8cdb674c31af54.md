

| 日志记录选项 | 选项启用的日志 |
|---|---|
| --relay-log[=file_name] | 中继日志文件 |
| --relay-log-index=file_name | 中继日志索引文件 |

以及中继日志信息文件。这些文件默认在数据目录中创建，并通过 --master-info-file 和 --relay-log-info-file 选项显式设置。

- 在 Unix 上，如果使用 mysqld_safe 启动服务器，它会创建一个错误日志文件（默认在数据目录中）。可以使用 --log-error=file_name 显式指定错误日志名称。但是，在 MySQL 5.1.11 之前，如果指定相对路径名，mysqld_safe 会将其解释为相对于调用它的目录，而不是相对于数据目录。请指定绝对路径名，以确保始终在正确位置创建错误日志。或者，从 MySQL 5.1.20 开始，可以将错误输出发送到 syslog。有关详细信息，请参阅第 12.5.1 节，“错误日志”。

- 如果启用了 InnoDB 或 Falcon 存储引擎，则其写入日志的目录必须对每个服务器唯一。默认情况下，这些引擎将日志写入数据目录。要更改位置，请使用本表中的选项。

| 日志记录选项 | 用途 |
|---|---|
| --innodb_log_group_home_dir=dir_name | InnoDB 日志文件目录 |
| --falcon-serial-log-dir=dir_name | Falcon 日志文件目录 |

每个使用 InnoDB 的服务器都必须配置为使用其自己的共享表空间。有关此选项的说明，请参阅第 12.7.3.1 节，“配置 InnoDB 表空间”。

- 在 Unix 上，可能需要按服务器指定 --user 选项，以指示运行每个服务器所使用的登录帐户。如果为不同用户提供单独的 MySQL 服务器实例（每个用户都“拥有”一个独立的数据目录），则这种情况很可能发生。

- 在 Windows 上，作为服务安装的不同服务器各自必须使用唯一的服务名称。

## 12.10.2 配置和编译不同的服务器

如果要构建不同版本的服务器，应将其安装在不同的位置。保持不同发行版分离的最简单方法是，在运行 configure 时使用 --prefix 选项为每个版本指定不同的安装基目录。如果将版本号纳入基目录名称，则可以轻松判断哪个目录对应哪个版本的 MySQL。本节说明了实现此目标的一种方法。它描述了我用来保持自己的 MySQL 安装分离的特定配置约定。

我的布局将所有 MySQL 安装放在一个共同目录 /var/mysql 下。要安装特定的发行版，我将其放在 /var/mysql 的子目录中，该子目录使用发行版的版本号命名。例如，我使用 /var/mysql/50124 作为 MySQL 5.1.24 的安装基目录，这可以通过运行带有 --prefix=/var/mysql/50124 选项的 configure 来实现。我还使用其他选项来设置其他服务器特定值，例如 TCP/IP 端口号和套接字路径名：我使用的配置将 TCP/IP 端口号设置为等于版本号；将套接字文件直接放在基目录中；并将数据目录命名为该基目录下的 data。

要设置这些配置选项，我使用一个名为 config-ver 的 shell 脚本，其内容如下（请注意，configure 的数据目录选项是 --localstatedir，而不是 --datadir）：

```
VERSION=50124
BASEDIR=/var/mysql/$VERSION
TCP_PORT=$VERSION
HANDLERS=''
--with-archive-storage-engine
--with-csv-storage-engine
--with-federated-storage-engine
--with-innodb
.
OTHER='
--enable-local-infile
--with-embedded-server
--with-extra-charsets=all
--with-partition
--with-row-based-replication
--with-ssl
'
rm -f config.cache
CXX=gcc \
./configure \
--prefix=$BASEDIR \
--localstatedir=$BASEDIR/data \
--with-unix-socket-path=$BASEDIR/mysql.sock \
--with-tcp-port=$TCP_PORT \
$HANDLERS $OTHER
```

我会确保第一行设置为正确的版本号，并根据要编译的可选存储引擎、是否要为 LOAD DATA 启用 LOCAL 支持等情况，按需要修改其他值。完成后，以下命令可配置、构建并安装该发行版：

```
$ sh config-ver
$ make
$ make install
```

这些命令适用于已作为发行版打包的源代码发行版。如果使用的是作为最新开发源代码克隆获得的源代码树，则在使用 configure --version 之前，必须按照 MySQL 参考手册中的说明创建 configure 脚本。

安装特定版本的 MySQL 后，需要切换到其安装基目录并初始化数据目录和授权表：

```
# cd /var/mysql/50124
# ./bin/mysql_install_db --user=user_name
```

user_name 是用于运行服务器的登录帐户名称（例如，mysql 帐户）。应以 root 或 user_name 身份登录后运行这些命令。

此时，我会执行第 12.2.1.1 节“使用非特权登录帐户运行服务器”中简要描述的 MySQL 安装目录封锁过程，以及第 13.12 节“保护您的 MySQL 安装”中详细描述的过程。

之后，剩下的就是设置要在选项文件中使用的任何选项，并安排启动服务器。第 12.10.4 节“使用 mysqld_multi 进行服务器管理”讨论了实现此目的的一种方法。

## 12.10.3 指定启动选项的策略

安装服务器后，如何使用每个服务器所需的适当运行时选项启动它们？您有多种选择：

- 如果运行的是自己构建的不同服务器，可以为每个服务器编译一组不同的默认值，无需在运行时提供选项。这的缺点是，不一定能明显看出任何给定服务器正在使用哪些参数。

- 要在运行时指定选项，可以在命令行或选项文件中列出它们。如果需要指定大量选项，则在命令行上写入它们可能不切实际。将它们放在选项文件中更方便，但诀窍在于让每个服务器读取适当的选项集。实现此目的的策略包括以下内容：

- 使用 --defaults-file 选项指定服务器应读取以查找其所有选项的文件，并为每个服务器指定不同的文件。这样，您可以将给定服务器所需的所有选项合并到一个文件中，以在单个位置完全指定其设置。（请注意，使用此选项时，不会读取常规选项文件，例如 /etc/my.cnf。）

- 将所有服务器共有的选项放在全局选项文件（例如 /etc/my.cnf）中，并在命令行上使用 --defaults-extra-file 选项指定包含特定于给定服务器的其他选项的文件。例如，在 /etc/my.cnf 中使用 [mysqld] 组来设置应应用于所有服务器的选项。这些选项无需在单个每服务器选项文件中复制。

请确保放入公共选项组中的任何选项都被您运行的所有服务器理解。例如，如果任何服务器早于 5.1.6 版本，则不能使用 event_scheduler=1 启用事件调度程序，因为事件是在此版本中引入的。它在公共选项组中的存在会导致旧服务器启动失败。

如果所有服务器均为 MySQL 4.0.2 或更高版本，可以使用 loose-opt_name 语法来指定并非所有服务器都理解的选项。不以这种方式理解选项的服务器将忽略该选项，并在记录警告后继续执行。有关“松散”选项的更多信息，请参阅第 F.1 节，“指定程序选项”。

- 使用 mysqld_multi 脚本来管理多个服务器的启动。该脚本使您可以在单个文件中列出所有服务器的选项，但将每个服务器与文件中的其自身特定选项组关联起来。

- 在 Windows 上，可以运行多个服务，使用特定于此服务器设置样式的特殊选项文件组命名约定。请参阅第 12.2.2.2 节“作为 Windows 服务运行服务器”。

以下各节将通过演示如何使用 mysqld_multi 以及如何在 Windows 下运行多个服务器，展示应用这些策略的一些方法。

## 12.10.4 使用 mysqld_multi 进行服务器管理

在 Unix 上，常用于启动服务器的 mysqld_safe 和 mysql.server 脚本在单服务器环境下效果最佳。为了更轻松地处理多个服务器，可以改用 mysqld_multi 脚本。

mysqld_multi 的工作原理是为要创建的每个服务器设置分配一个特定编号，然后在选项文件的 [mysqldN] 组中列出该服务器的选项，其中 n 是编号。选项文件还可以包含 [mysqld_multi] 组，用于列出专门针对 mysqld_multi 本身的选项。例如，如果我为 MySQL 5.0.56、5.1.24 和 6.0.5 安装了服务器，我可能会将它们的选项组指定为 [mysqld5056]、[mysqld50124] 和 [mysqld60005]，并在 /etc/my.cnf 文件中设置如下选项：

```
[mysqld5056]
basedir=/usr/mysql/5056
datadir=/var/mysql/5056/data
mysql=/var/mysql/5056/bin/safe_mysqld
socket=/var/mysql/5056/mysql.sock
port=50056
users=mysql
log=mysql
log-bin=binlog
innodb_data_file_path = ibdata1:100M
```

