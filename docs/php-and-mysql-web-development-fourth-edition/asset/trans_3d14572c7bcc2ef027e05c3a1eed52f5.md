

## 12.8 启用或禁用 LOAD DATA 的 LOCAL 功能

LOAD DATA 语句的 LOCAL 功能无需启用。可在构建时和运行时按如下方式控制：

- 在构建时，运行 configure 时可使用 --enable-local-infile 或 --disable-local-infile 选项默认启用或禁用客户端库的 LOCAL 功能。

- 在运行时，可使用 --local-infile 或 --skip-local-infile 选项启动服务器，以启用或禁用服务器端的 LOCAL 功能。

如果服务器端禁用了 LOCAL，客户端完全无法使用此功能。如果服务器端启用了 LOCAL，客户端库在客户端端可能默认仍禁用 LOCAL，但某些程序可能允许按需启用。例如，mysql 具有 --local-infile 选项来启用 LOCAL，而 mysqlimport 具有 --local 选项。

对于没有显式选项来启用或禁用 LOCAL 的程序，如果程序隐式读取选项文件，你可能仍能控制此功能。这取决于程序是否使用 MYSQL_READ_DEFAULT_FILE 或 MYSQL_READ_DEFAULT_GROUP 选项调用 mysql_options() C API 函数，该选项会在建立与服务器的连接时读取选项文件。如果程序确实以这种方式使用 mysql_options()，则可以在适当的选项文件中列出 local-infile 或 disable-local-infile 选项来启用或禁用 LOCAL。mysql_options() 函数在附录 G“C API 参考”（在线）中有描述。

其他语言的 MySQL 编程接口也可能能够控制 LOCAL，前提是它们基于 C API 并调用 mysql_options()。例如，在 Perl DBI 脚本中，可以在控制脚本如何连接到 MySQL 服务器的数据源名称字符串中使用 mysql_read_default_file 和 mysql_read_default_group 选项。

## 12.9 国际化和本地化问题

“国际化”是指软件能够根据各种地点的本地惯例使用的能力。“本地化”是指从受支持的惯例中选择特定的一组本地惯例。MySQL 配置的以下方面与国际化和本地化相关：

- 服务器默认时区

- 用于显示诊断和错误消息的语言

- 可用字符集和默认字符集

### 12.9.1 配置时区支持

在 MySQL 中，服务器通过检查其环境来设置其默认时区。通常，这将是服务器主机的本地时区，但你可以在服务器启动时显式指定时区。此外，服务器允许每个连接的客户端覆盖默认设置并设置其自己的时区。这使应用程序能够使用取决于客户端程序运行位置而非服务器运行位置的时间设置。以下讨论描述了 MySQL 支持多个时区的功能。

两个系统变量保存时区信息：

- system_time_zone 表示服务器在启动时确定的服务器主机时区。该变量仅作为全局系统变量存在，无法在运行时重置。你可以通过在启动服务器前将 TZ 环境变量设置为所需时区，来影响服务器在启动时设置 system_time_zone 的方式。但是，在某些上下文中（例如服务器在系统启动序列期间启动时）可能不容易保证 TZ 已设置。在 Unix 上，另一种设置时区的方法是向 mysqld_safe 启动脚本（而非 mysqld，它不理解该选项）指定 --timezone 选项。最好将此选项列在选项文件的 [mysqld_safe] 组中，特别是如果你通过 mysql.server 间接调用 mysqld_safe（后者不支持命令行选项）。例如，要为 mysqld_safe 指定美国中部时区，请将以下内容添加到服务器选项文件中：

```
[mysqld_safe]
timezone=US/Central
```

该示例显示一种广泛使用的语法（例如，它适用于 Solaris、Linux 和 Mac OS X）。另一种常见语法如下：

```
[mysqld_safe]
timezone=CST6CDT
```

请使用系统文档中指示的任何语法。

- time_zone 表示 MySQL 服务器的默认时区。默认情况下，该变量设置为 SYSTEM，即“使用 system_time_zone 设置”。你可以在启动时使用 mysqld 的 --default-time-zone 选项设置 time_zone。服务器运行时，它使用 time_zone 的全局值为每个连接的客户端设置会话 time_zone 值，这成为客户端的默认时区。任何客户端都可以通过设置会话 time_zone 变量来重置其自身连接的时区。具有 SUPER 权限的管理客户端可以设置全局 time_zone 变量，以更改随后连接的客户端的默认值。

要确定全局和会话时区变量的当前值，请使用此语句：

```
SELECT @@GLOBAL.time_zone, @@SESSION.time_zone;
```

你可以使用三种类型的值设置 time_zone 变量，但其中一种需要额外的管理操作。此处显示的语句设置会话值。如果你具有 SUPER 权限，可以使用 GLOBAL 来设置全局值。

- 可以使用值 SYSTEM 将 time_zone 设置为 system_time_zone 的值：

```
SET SESSION time_zone = 'SYSTEM';
```

- 可以使用指定相对于 UTC 的有符号小时和分钟偏移量的值：

```
SET SESSION time_zone = '+00:00'; # UTC
SET SESSION time_zone = '+03:00'; # 3 hours ahead of UTC
SET SESSION time_zone = '-11:00'; # 11 hours behind UTC
```

- 可以使用引用区域设置的命名时区：

```
SET SESSION time_zone = 'US/Central';
SET SESSION time_zone = 'CST6CDT';
SET SESSION time_zone = 'Asia/Jakarta';
```

要使用最后一种方法（按名称设置时区），必须使服务器能够理解时区名称，方法是将操作系统时区文件中的信息加载到 mysql 数据库的一组表中。这不会在 MySQL 安装期间自动发生。你必须手动使用 mysql_tzinfo_to_sql 程序填充这些表，该程序读取时区文件并从其内容构建 SQL 语句。将这些语句馈送给 mysql 程序以执行它们。

在具有时区文件的系统上设置时区表时，确定其安装位置。如果该位置为 /usr/share/zoneinfo，则将文件加载到 mysql 数据库的命令如下：

```
mysql_tzinfo_to_sql /usr/share/zoneinfo | mysql -u root mysql
```

然后重启服务器。这对大多数 Unix 版本应该足够了。对于 Windows 以及没有一组时区文件的 Unix 系统，你可以从此位置获取一个包含一组预构建的 MyISAM 表（包含时区信息）的软件包：

http://dev.mysql.com/downloads/timezones.html

下载软件包并解压。在 MySQL 服务器停止的情况下，将 .frm、.MYD 和 .MYI 文件复制到数据目录下的 mysql 数据库目录中。然后重启服务器。

### 12.9.2 选择错误消息的语言

MySQL 服务器可以用多种语言生成诊断和错误消息。默认值为 english，但你可以指定其他语言。要查看可用语言，请查看 MySQL 安装目录下的 share/language 目录。带有语言名称的目录对应可用语言。要更改消息语言，请使用 --language 启动选项。参数可以是语言名称或语言目录的路径。例如，如果你的安装位于 /usr/local/mysql 下，要使用法语，请使用 --language=french 或 --language=/usr/local/mysql/share/mysql/french。

### 12.9.3 配置字符集支持

字符集确定字符串值中允许的字符。MySQL 支持多个字符集，你可以在服务器、数据库、表、列和字符串常量级别选择字符集。MySQL 还支持每个字符集的多个排序序列。排序规则影响字符串比较和排序操作。

本节描述如何配置 MySQL 的字符集支持。有关服务器字符集功能的一般背景，请参见第 2 章。有关创建字符列及其使用的详细信息，请参见第 3 章“数据类型”。

在构建时配置服务器时，可以指定服务器应支持哪些字符集，以及默认字符集和排序规则。使用 configure 脚本的以下选项：

- 要指定服务器应支持哪些可用字符集，请使用 --with-extra-charsets 选项。其参数是字符集名称的逗号分隔列表。例如，你可以这样包含对 latin1、big5 和 hebrew 字符集的支持：

```
% ./configure --with-extra-charsets=latin1,big5,hebrew
```

两个特殊字符集名称选择字符集组：all 包含所有可用字符集，complex 包含所有复杂字符集。如果字符集是多字节字符集或需要特殊排序规则，则该字符集为复杂字符集。

要确定可以选择哪些字符集，请使用以下命令并在输出中查找 --with-charset 选项的描述：

```
% ./configure --help
```

- 默认字符集是 latin1。要配置不同的默认值，请使用 --with-charset 选项。

- 默认排序规则是 latin1_swedish_ci。要配置不同的默认值，请使用 --with-collation 选项。排序规则必须与默认字符集兼容。（即，排序规则名称的开头部分必须与字符集名称相同。）

