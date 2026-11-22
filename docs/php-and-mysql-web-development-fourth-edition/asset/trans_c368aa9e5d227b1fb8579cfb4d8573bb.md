

另一种常见方法是让除了数据目录以外的所有内容都由 root 拥有，你可以这样做：

```
# chown -R root /usr/local/mysql
# chgrp -R mysql /usr/local/mysql
# chown -R mysql /usr/local/mysql/data
# chgrp -R mysql /usr/local/mysql/data
```

如果将常规所有权设置为 root，则需要以 root 身份执行以下大多数步骤。否则，可以以 mysql 身份执行。

- 3. 对于基目录以及客户端应能访问的任何子目录，更改其模式，使 mysql 拥有完全访问权限，而其他人只有读取和执行权限。它们可能已经是这种设置，但如果不是，请更改它们。例如，可以使用以下任一命令设置基目录：

```
# chmod 755 /usr/local/mysql
# chmod u+rwx,go+rx /usr/local/mysql
```

同样，包含客户端程序的 bin 目录可以使用以下任一命令设置：

```
# chmod 755 /usr/local/mysql/bin
# chmod u+rwx,go+rx /usr/local/mysql/bin
```

- 4. 客户端无需访问的目录可以设置为仅 mysql 私有。包含服务器的 libexec 目录就是一个示例。以下任一命令都将适当设置其模式：

```
# chmod 700 /usr/local/mysql/libexec
# chmod u+rwx,go-rwx /usr/local/mysql/libexec
```

- 5. 更改数据目录及其下所有文件和目录的模式，使其仅 mysql 私有：

```
# chmod -R go-rwx /usr/local/mysql/data
```

这将防止除运行服务器所用账户以外的登录账户直接访问数据目录的内容。

按照上述说明操作后，你的 MySQL 安装基目录的权限大致如下所示：

```
total 44
drwxr-xr-x 13 mysql mysql 1024 May 7 10:45 .
drwxr-xr-x 24 root wheel 1024 May 1 12:54 ..
drwxr-xr-x 2 mysql mysql 1024 Jul 16 20:58 bin
drwxr-xr-x 12 mysql mysql 1024 May 8 12:20 data
drwxr-xr-x 3 mysql mysql 512 May 7 10:45 include
drwxr-xr-x 2 mysql mysql 512 May 7 10:45 info
drwxr-xr-x 3 mysql mysql 512 May 7 10:45 lib
drwxr-xr-x 2 mysql mysql 512 Jul 16 20:58 libexec
drwxr-xr-x 3 mysql mysql 512 May 7 10:45 man
drwxr-xr-x 6 mysql mysql 1024 May 7 10:45 mysql-test
drwxr-xr-x 3 mysql mysql 512 May 7 10:45 share
drwxr-xr-x 7 mysql mysql 1024 May 7 10:45 sql-bench
```

如所示，现在一切都由 mysql 拥有。例外是 '.'，它指的是 /usr/local/mysql 的父目录。该目录仅由 root 拥有且只能由 root 修改，这是件好事。你不希望无特权用户能够干扰包含你安装的目录。

```
% ls -la /usr/local/mysql/data
total 10448
drwxr-xr-x 11 mysql mysql 1024 May 8 12:20 .
drwxr-xr-x 22 mysql mysql 512 May 8 13:31 ..
drwxr-xr-x 2 mysql mysql 512 Apr 16 15:57 menagerie
drwxr-xr-x 2 mysql mysql 512 Jun 25 1998 mysql
drwxr-xr-x 7 mysql mysql 1024 May 7 10:45 sampdb
drwxr-xr-x 2 mysql mysql 1536 Jun 25 1998 test
drwxr-xr-x 2 mysql mysql 1024 May 8 18:43 tmp
```

这里，'.' 行指的是数据目录的父目录，即 MySQL 基目录。

对于特定文件，可能有必要例外地放宽仅限 mysql 访问数据目录的策略。例如，如果你将数据目录用作 Unix 套接字文件的位置，则需要稍微放宽对该目录的访问权限。否则，客户端程序将无法通过套接字连接到服务器。要允许客户端程序访问套接字文件，而无需为数据目录提供完全读取权限，请使用此命令：

```
% chmod go+rwx /usr/local/mysql/data
```

为避免以这种方式放宽数据目录的访问权限，请为 Unix 套接字文件使用不同的位置，例如基目录。同样的原则也适用于 mysqld 以外的程序有合法需求访问的其他文件，例如包含全局客户端参数的选项文件。

如前所述，上述过程假设所有 MySQL 相关文件都位于单个基目录下。如果不是这样，你需要找到每个 MySQL 相关目录，并对每个目录执行相应的操作。例如，如果你的数据目录位于 /var/mysql/data 而不是 /usr/local/mysql 下，则需要发出以下命令以正确更改安装的所有权：

```
# chown -R mysql /usr/local/mysql
# chgrp -R mysql /usr/local/mysql
# chown -R mysql /var/mysqld/data
# chgrp -R mysql /var/mysqld/data
```

或者，假设你在 MySQL 安装目录下创建一个 innodb 目录用于保存所有 InnoDB 相关文件。默认情况下，这些文件放置在数据目录中。如果你将它们放在 innodb 目录中，则将该目录设置为与数据目录相同的访问模式。如果你重新放置其他通常会放在数据目录中的文件（例如日志文件），此原则也适用。

另一种复杂情况是，如果安装根目录下的某些目录实际上是指向其他位置的符号链接。如果你的 chown 和 chgrp 版本不跟随符号链接，则需要找到这些链接，并在链接指向的位置应用所有权更改。一种方法是使用 find：

```
# find /usr/local/mysql -follow -print | xargs chown mysql
# find /usr/local/mysql -follow -print | xargs chgrp mysql
```

更改访问模式时也有类似注意事项。例如，如果数据目录下有符号链接且 chmod 不跟随它们，请改用此命令：

```
# find /usr/local/mysql/data -follow -print | xargs chmod go-rwx
```

由于此时数据目录内容的所有权和权限已设置为仅允许 mysql 登录用户访问，你应确保服务器始终以 mysqld 身份运行。确保这一点的简单方法是在服务器启动时读取的 /etc/my.cnf 文件或其他 my.cnf 文件的 [mysqld] 部分中指定用户：

```
[mysqld]
user=mysql
```

这样，无论你以 root 还是 mysql 身份登录启动服务器，服务器都将以 mysqld 身份运行。有关使用特定登录账户运行服务器的更多信息，请参阅第 12.2.1.1 节，“使用无特权登录账户运行服务器”。在保护 MySQL 安装后，你可以重新启动服务器。

### 13.1.2.1 保护 Unix 套接字文件

服务器使用 Unix 域套接字文件供客户端连接到 localhost。套接字文件通常是公开可访问的，以便客户端程序可以使用它。但是，它不应位于任意客户端拥有删除权限的目录中。例如，套接字文件通常在 /tmp 目录中创建，但在某些 Unix 系统中，该目录的权限允许用户删除非自己所有的文件。这意味着任何用户都可以删除套接字文件，从而阻止客户端程序与服务器建立 localhost 连接，直到服务器重新启动以重新创建套接字文件。如果 /tmp 目录设置了“粘滞位”，则更好，这样即使任何人都可以在目录中创建文件，用户也只能删除自己的文件。你可以以 root 身份执行以下命令为目录设置粘滞位：

```
# chmod +t /tmp
```

某些安装将套接字文件放在数据目录中，如果你将数据目录设为仅 mysql 私有，就会出现问题：除非由 root 或 mysql 运行，否则没有客户端程序可以访问套接字文件。在这种情况下，一种选择是稍微放宽数据目录的访问权限，以便客户端可以看到套接字文件：

```
% chmod go+X /usr/local/mysql/data
```

另一种方法是更改服务器创建套接字文件的位置。例如，你可以配置 MySQL 通过指定 /usr/local/mysql/mysql.sock 的位置在基目录中创建该文件。要么在全局选项文件中指定位置，要么从源代码重新编译以将位置设为默认值。如果你选择使用选项文件，请务必同时为服务器和客户端指定位置：

```
[mysqld]
socket=/usr/local/mysql/mysql.sock
[client]
socket=/usr/local/mysql/mysql.sock
```

重新编译工作量更大，但这是一个更完整的解决方案，因为使用选项文件对不检查选项文件的客户端程序无效。（所有标准 MySQL 客户端都会检查，但第三方程序可能不会。）通过重新编译，新的套接字位置将成为客户端库所知的默认位置；因此，任何使用客户端库的程序都会将新位置作为其自身默认值，无论是否使用选项文件。

### 13.1.2.2 保护选项文件

选项文件代表了潜在的妥协点，程度取决于它们包含不应暴露的选项：

- 如果选项文件包含敏感信息（如 MySQL 账户名或密码），请勿将其设为公开可读。
- /etc/my.cnf 通常是公开可读的，因为它是指定全局客户端选项的常见位置。这意味着你不应将其用于服务器选项，例如复制密码。
- 每个用户特定的 .my.cnf 选项文件应仅由文件所在主目录的用户拥有和可访问。要为你自己的文件执行此操作，请在主目录中执行以下命令：

```
% chmod u=rw,go-rwx .my.cnf
```

