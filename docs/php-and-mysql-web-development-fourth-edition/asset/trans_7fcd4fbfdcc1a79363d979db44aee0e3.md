

如果服务器已配置为禁止使用 LOAD DATA LOCAL，则此选项无效。

- --lock-tables, -l (boolean)
  在将数据加载到表中之前锁定每个表。

- --low-priority (boolean)
  使用 LOW_PRIORITY 调度修饰符将数据加载到表中。

- --replace, -r (boolean)
  当输入行包含表中已存在的唯一键的值时，用输入行替换现有行。--ignore 和 --replace 选项互斥。

- --use-threads=n
  使用 n 个线程并行加载文件。此选项在 MySQL 5.1.7 中引入。

### F.17.3 mysqlimport 的数据格式选项

默认情况下，mysqlimport 假设数据文件包含由制表符分隔的值且以换行符结尾的行。可以使用以下选项更改预期格式。您可能需要用适当的引号字符括起选项值。这些选项类似于 LOAD DATA 语句的数据格式选项。有关 LOAD DATA 的条目，请参见附录 E。

- --fields-enclosed-by=char
  指定列值由给定字符（通常是引号字符）括起来。默认情况下，假设值未由任何字符括起来。此选项排除使用 --fields-optionally-enclosed-by。

- --fields-escaped-by=char
  指定用于转义特殊字符的转义字符。默认值为无转义字符。

- --fields-optionally-enclosed-by=char
  指定列值可由给定字符（通常是引号字符）括起来。此选项排除使用 --fields-enclosed-by。

- --fields-terminated-by=str
  指定分隔列值的字符或字符串。默认情况下，假设值由制表符分隔。

- --lines-terminated-by=str
  指定终止输入行的字符或字符串。默认情况下，假设行由换行符终止。

## F.18 mysqlshow

mysqlshow 列出数据库、数据库中的表或表中列或索引的相关信息。它充当 SHOW SQL 语句的命令行界面：

```
mysqlshow [options] [db_name [tbl_name [col_name]]]
```

如果未指定数据库名称，mysqlshow 列出服务器主机上的所有数据库。如果指定了数据库名称但未指定表名，则列出数据库中的所有表。如果指定了数据库名和表名但未指定列名，则列出表中的列。如果指定了所有名称，mysqlshow 显示给定列的相关信息。

最后一个参数可以包含 '%' 和 '_' SQL 通配符，其处理方式与 LIKE 运算符相同。输出仅限于与通配符匹配的值。如果最后一个参数包含 '*' 或 '?' shell 通配符，则它们分别被视为 '%' 和 '_'。

### F.18.1 mysqlshow 支持的标准选项

| --character-sets-dir | --help | --shared-memory-base-name |
| --- | --- | --- |
| --compress | --host | --socket |
| --debug | --password | --user |
| --debug-check | --pipe | --verbose |
| --debug-info | --port | --version |
| --default-character-set | --protocol | |

--debug-info 和 --debug-check 分别从 MySQL 5.1.14 和 5.1.21 开始提供。

--verbose 选项会导致输出中包含其他列（每个数据库的表数、每个表的行数等）。该选项可以指定多次。

mysqlshow 还支持标准 SSL 选项。

### F.18.2 mysqlshow 特定选项

- --count (boolean)
  在输出中包含每个表的行数。对某些存储引擎来说，计算行数可能较慢。此选项在 MySQL 5.0.6 中引入。

- --keys, -k (boolean)
  除了显示表列信息外，还显示表索引信息。仅在指定表名时此选项才有意义。

- --status, -i (boolean)
  显示与 SHOW TABLE STATUS 语句显示的相同类型的表信息。

## F.19 perror

perror 显示错误代码的错误消息：

```
perror [options] err_code ...
```

您可以使用它来确定 MySQL 程序返回的错误的含义。

```
% perror 142
MySQL error: 142 = Unknown character set used
```

### F.19.1 perror 支持的标准选项

- --help --silent --verbose --version

--silent 选项仅显示错误消息而不显示代码。

默认值为 --verbose，它同时显示代码和消息。

--info 和 -I 是 --help 的同义词。

## C API 参考

本附录描述了 MySQL 客户端库的 C 语言应用程序编程接口；API 包含用于与 MySQL 服务器通信和访问数据库的一组函数，以及这些函数使用的一组数据类型。客户端库函数可分为以下类别：

- 用于初始化和终止客户端库的例程
- 用于建立和终止与服务器连接的连接管理例程
- 用于获取错误代码和消息的错误报告例程
- 用于构建 SQL 语句并将其发送到服务器的构建和执行例程
- 用于处理返回数据的语句结果的结果集处理例程
- 提供有关客户端、服务器、协议版本和当前连接信息的信息例程
- 事务控制例程
- 用于处理多个结果集的例程
- 用于服务器端预处理语句的例程
- 用于控制服务器操作的管理例程
- 用于编写多线程客户端的线程例程
- 用于生成调试信息的例程

除非另有说明，此处列出的数据类型和函数至少自 MySQL 5.0.0 起即存在于客户端库中。此后所做的更改未予记录。

本附录中的示例仅为简短的代码片段。有关完整的客户端程序及编写说明，请参见第 7 章“使用 C 编写 MySQL 程序”。

### G.1 编译和链接

在源代码级别，C 客户端库的接口在一组头文件中定义。通常，MySQL 程序至少包含以下三个文件：

```
#include <my_global.h>
#include <my_sys.h>
#include <mysql.h>
```

要告诉编译器在哪里查找这些文件，您可能需要指定一个 `-I path_name` 选项，其中 `path_name` 是安装 MySQL 头文件的目录的路径名。例如，如果 MySQL 头文件安装在 `/usr/include/mysql` 或 `/usr/local/mysql/include` 中，您可以使用类似以下的命令编译源文件 `my_fun.c`：

```
% gcc -I/usr/include/mysql -c my_fun.c
% gcc -I/usr/local/mysql/include -c my_fun.c
```

如果需要访问其他 MySQL 头文件，它们位于与 `mysql.h` 相同的目录中。例如，`my_global.h` 包含用于解释查询结果元数据的常量和宏。头文件 `errmsg.h` 和 `mysql_error.h` 包含错误代码的常量。（注意，虽然您可能需要查看 `mysql_error.h` 以了解其内容，但您实际上不需要显式包含此文件，因为 `mysql.h` 已经这样做了。因此，包含 `mysql.h` 使您的程序也可以访问 `mysql_error.h` 的内容。）

MySQL 程序可以使用常规客户端/服务器协议作为客户端与独立的 MySQL 服务器通信，也可以使用直接链接到程序二进制文件中的嵌入式服务器。通过正确使用 C API `mysql_library_init()` 和 `mysql_library_end()` 初始化和终止例程，可以编写程序以便使用任一类型的服务器（请参见第 G.3.1 节“客户端库初始化和终止例程”）。使用哪种类型的服务器取决于链接程序以生成可执行映像时所链接的库：

- 如果将程序与 `libmysqlclient` 库链接，则程序充当独立服务器的客户端。要将此库链接到程序，请在链接命令上指定 `-lmysqlclient`。您可能还需要使用 `-L path_name` 选项告诉链接器在哪里查找库，其中 `path_name` 是安装库的目录的路径名。例如：

```
% gcc -o myprog my_main.o my_fun.o -L/usr/local/mysql/lib
    -lmysqlclient
```

- 如果将程序与 `libmysqld` 库链接，则程序使用嵌入式服务器。要将此库链接到程序，请在链接命令上指定 `-lmysqld`：

```
% gcc -o myprog my_main.o my_fun.o -L/usr/local/mysql/lib -lmysqld
```

如果链接命令因“未解析的符号”错误而失败，您需要指定链接器搜索的其他库。常见示例包括数学库（`-lm`）和 `zlib` 库（`-lz` 或 `-lgz`）。

