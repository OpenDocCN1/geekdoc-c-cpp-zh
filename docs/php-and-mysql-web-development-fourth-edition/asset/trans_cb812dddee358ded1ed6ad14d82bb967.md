
共享客户端库。

- MySQL-bench-version-platform-cpu.rpm

基准测试和测试。这些需要 Perl DBI 支持。（参见第 A.4.4 节，“在 Unix 上安装 Perl DBI 支持”。）

- MySQL-server.src.rpm

服务器、客户端、基准测试和测试的源代码。

安装 RPM 包时，无需位于特定目录，因为 RPM 包包含指示其内容应放置位置的信息。对于任何 RPM 包 rpm_file，可以使用以下命令查看其内容将安装到何处：

```
% rpm -qpl rpm_file
```

要安装 RPM 包，请使用此命令（需要以 root 身份执行）：

```
# rpm -i rpm_file
```

MySQL 的各个部分被分成不同的 RPM 包，因此您可能需要安装多个 RPM。对于典型安装，应同时安装服务器和客户端 RPM。如果仅安装服务器 RPM，则无法进行太多操作，因为它不包含客户端程序。对于服务器支持，请使用此命令：

```
# rpm -i MySQL-server-version-platform-cpu.rpm
```

要安装客户端程序，请使用此命令：

```
# rpm -i MySQL-client-version-platform-cpu.rpm
```

如果您打算使用客户端编程支持编写自己的程序，请务必安装开发 RPM 包：

```
# rpm -i MySQL-devel-version-platform-cpu.rpm
```

如果您想从源 RPM 包安装 MySQL，以下命令应足够：

```
# rpmbuild --recompile --clean MySQL-version.src.rpm
```

现在转到第 A.4.3 节，“安装后步骤”。

## A.4.2.3 安装源代码发行版

MySQL 源代码发行版的名称类似于 mysql-version.tar.gz，其中 version 是 MySQL 版本号。（与二进制发行版不同，源代码发行版适用于所有系统，因此文件名中没有平台或 cpu 值。）选择要解压发行版的目录并进入该目录。获取发行版文件，并使用以下命令之一将其解压（如果您的 tar 版本不理解 z 选项，请使用第二个命令）：

```
tar zxf mysql-version.tar.gz
gunzip < mysql-version.tar.gz | tar xf -
```

解压发行版文件会创建一个名为 `mysql-version` 的目录，其中包含发行版的内容。切换到该目录：

```
cd mysql-version
```

现在，在安装之前需要对发行版进行配置和编译。如果以下步骤失败，请查看 MySQL 参考手册中的安装章节，特别是关于您系统类型的任何平台特定说明。

使用 `configure` 命令配置发行版：

```
./configure
```

您可能希望为 `configure` 指定选项。要获取可用选项列表，请运行此命令：

```
./configure --help
```

以下列表显示一些常见的配置选项：

- `--with-innodb, --without-innodb`
  包含或启用 InnoDB 存储引擎的支持。排除 InnoDB 会使服务器更小且占用内存更少。但是，如果您计划使用 InnoDB 表，则应包含此引擎。

- `--without-server`
  配置发行版仅构建客户端支持（客户端程序或客户端库）。如果您计划访问运行在另一台机器上的服务器，可能需要这样做。

- `--with-embedded-server`
  构建嵌入式服务器库 libmysqld。

- `--with-yassl, --with-openssl, --with-ssl`
  配置发行版以包含 SSL 支持。如果您希望在客户端和服务器之间使用加密的 SSL 连接，则需要此支持。在 MySQL 5.1.11 之前，使用 `--with-yassl` 或 `--with-openssl` 选择 yaSSL 或 OpenSSL。从 5.1.11 开始，使用 `--with-ssl` 选择 yaSSL，或使用 `--with-ssl=path_name` 选择 OpenSSL；pathname 指示可以找到 OpenSSL 头文件和库的位置。

- `--prefix=dir_name`
  默认情况下，安装基目录是 `/usr/local`。数据目录、服务器、客户端、客户端库、头文件、手册页和语言文件安装在基目录下的 var、libexec、bin、lib、include、man 和 share 目录中。如果要更改安装基目录，请使用 `--prefix` 选项。`dir_name` 应为完整路径名。例如，要将所有内容安装在 `/usr/local/mysql` 目录下，请使用 `--prefix=/usr/local/mysql`。

- `--localstatedir=dir_name`
  此选项更改数据目录的位置。如果您不希望将数据库放在安装基目录下，可以使用此选项。`dir_name` 应为完整路径名。

运行 configure 后，编译发行版并安装它：

```
# make
# make install
```

如果在运行 configure 时未使用 --prefix 选项指定您具有写权限的安装目录，则运行 install 命令可能需要 root 权限。

现在转到第 A.4.3 节，“安装后步骤”。

## A.4.3 安装后步骤

首次安装时，安装 MySQL 后应执行某些步骤：

- 1. 将 PATH 环境变量设置为包含安装 MySQL 客户端程序的目录。如果您仅安装了客户端程序且未运行服务器，则这是此处适用的唯一步骤，可以跳过其他步骤。

- 2. 初始化 MySQL 数据目录和授权表。

- 3. 启动 MySQL 服务器。

- 4. 设置时区表以启用使用命名时区。

- 5. 设置服务器端帮助表。

如果您正在将现有 MySQL 安装升级到较新版本，则可能已经处理了其中的多个项目，例如设置 PATH 和初始化数据目录。但是，您可能需要执行其中一项或多项：

- 更新授权表以确保它们具有当前结构。

- 设置时区表，如果您之前的安装来自不理解多个时区的 4.1.3 之前的版本。这些表启用对命名时区的支持。

- 更新服务器端帮助表以使用当前帮助文本。

以下各节描述如何执行这些操作。使用适用于您情况的章节。

### A.4.3.1 设置 PATH 环境变量

如果您希望能够从命令行调用 MySQL 客户端程序而无需键入其完整路径名，请将 PATH 环境变量设置为包含 MySQL 安装目录下的 bin 目录。您的 shell 使用此变量来确定在哪里查找命令。PATH 通常在 shell 的启动文件之一中设置，例如 tcsh 的 .tcshrc 或 bash 的 .bash_profile。例如，如果您使用 tcsh，则 .tcshrc 文件中可能有一行如下所示：

```
setenv PATH /bin:/usr/bin:/usr/local/bin
```

如果 MySQL 客户端程序安装在 /usr/local/mysql/bin，请按如下方式更改 PATH 的值：

```
setenv PATH /usr/local/mysql/bin:/bin:/usr/bin:/usr/local/bin
```

如果您使用 bash，则 shell 启动文件之一中可能包含类似以下内容的行：

```
PATH=${PATH}:/usr/bin:/usr/local/bin
```

将设置更改为以下内容：

```
PATH=/usr/local/mysql/bin:/bin:/usr/bin:/usr/local/bin
```

修改 shell 启动文件后，新设置在此后每次登录时生效。

### A.4.3.2 初始化数据目录和授权表

在使用 MySQL 安装之前，必须初始化包含控制对服务器网络访问的授权表的 mysql 数据库。此步骤仅在首次安装时需要，并且仅在您计划运行服务器时需要。升级现有安装或仅安装客户端时不需要此步骤。

在以下说明中，DATADIR 表示数据目录的路径名。它通常位于名为 data 或 var 的 MySQL 安装基目录下。通常以 root 身份运行此处显示的命令。如果您以 MySQL 用户（例如 mysql）身份登录，或在自己的帐户下安装了 MySQL 因为您打算为自己运行它，则可以在不以 root 身份的情况下执行命令，并且应省略 --user 选项。您也可以跳过 chown 和 chgrp 命令。

要初始化数据目录、mysql 数据库和默认授权表，请切换到 MySQL 安装目录并运行 mysql_install_db 脚本。（如果您从 RPM 包或 Mac OS X 包安装，则不需要执行此操作，因为它们会为您运行 mysql_install_db。）例如，如果您将 MySQL 安装到 /usr/local/mysql，则命令如下所示：

```
# cd /usr/local/mysql
```

```
# bin/mysql_install_db --user=mysql
```

如果 mysql_install_db 失败，请查阅 MySQL 参考手册中的安装章节，了解它对您遇到的问题的说明。如果 mysql_install_db 未成功运行完成，则它可能创建的任何授权表可能不完整。您应该删除它们，因为 mysql_install_db 不会尝试重新创建它发现已创建的任何表。您可以按如下方式删除整个 mysql 数据库：

```
# rm -rf DATADIR/mysql
```
