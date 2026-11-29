

本章后续部分介绍了针对几种常用数据库系统的重要连接选项。下表汇总了各选项的可用性。以下讨论的每个选项都可以添加到 `CONNECT` 或 `LIBNAME` 语句中。

## DBPROMPT 和 DEFER 选项

默认情况下，当启动 `LIBNAME` 或 `CONNECT` 语句时，会建立与 DBMS 的连接。如果在 `LIBNAME` 语句中指定 `DEFER=YES`，则数据库连接将延迟，直到在 SQL 语句中遇到 libref 时才建立。如果此选项在 `CONNECT` 语句中指定，则数据库连接将延迟，直到处理第一个 SQL 直通设施（Pass-Through Facility）语句时才建立。

如果在 `LIBNAME` 或 `CONNECT` 语句中指定 `DBPROMPT=YES` 作为连接参数的替代，则通过交互式提示获取连接 DBMS 所需的参数。

提示：如果设置 `DBPROMPT=YES`，则 `DEFER` 选项的值会自动设置为 `YES`，覆盖默认值。显式设置 `DEFER=NO` 可在处理 `LIBNAME` 语句时建立数据库连接；否则，每次遇到 libref 时都会出现提示。

## READBUFF 选项

`READBUFF` 选项指定要读取到缓冲区中的 DBMS 数据行数。设置此选项后，由于一次调用即可从数据库获取多行数据并读入缓冲区，因此网络流量可能会减少，性能可能会提高。但需要注意的是，使用此选项会增加 SAS 的内存使用量，因为 SAS 在内存中存储这些行。此外，如果数据库中被提取行的表经常发生变化，内存中的数据可能不代表表中存储的最新数据。

## DBCOMMIT 选项

`DBCOMMIT` 选项指定在将更改提交或永久化到数据库之前，由 `UPDATE`、`DELETE` 或 `INSERT` 语句处理的行数。在提交之前所做的所有更改都可以撤销或回滚。将 `DBCOMMIT` 设置为一个数值可能有益，该数值允许您在更改变为永久之前进行检查。

提示：如果 `DBCOMMIT` 设置为零，则在 `PROC SQL` 完成后发出一次提交。如果发生回滚，则自调用 `PROC SQL` 以来使用 `UPDATE`、`DELETE` 或 `INSERT` 语句所做的所有更改都会被撤销。

注意：如果设置了另一个选项 `AUTOCOMMIT=YES`，使用 `UPDATE`、`DELETE` 或 `INSERT` 所做的更改将在执行时立即提交。在这种情况下，无法回滚；必须手动撤销更改。在对表进行全局更改时，我不建议此选项。

## DBCREATE_TABLE_OPTS 选项

此选项强制 `PROC SQL` 将 `CREATE TABLE` 语句及其所有数据库特定子句直接传递给数据库。这在创建使用 SAS 中不可用数据类型的表列时很有用。

## SCHEMA 选项

默认情况下，通过 DBMS 连接访问的模式是 `CONNECT` 或 `LIBNAME` 语句中指定的用户的模式。可以使用 `SCHEMA` 选项设置替代模式。

## PRESERVE_COL_NAMES、PRESERVE_TAB_NAMES 和 PRESERVE_NAMES 选项

`PRESERVE_COL_NAMES` 选项保留列名称中的空格、特殊字符和混合大小写，而 `PRESERVE_TAB_NAMES` 选项对表名称执行相同操作。这两个选项与 `PRESERVE_NAMES` 结合使用。

提示：要使用 SAS 中不允许的列名或表名，请在调用 `PROC SQL` 时将 `DQUOTE=ANSI` 设置为选项。

## Oracle 接口

注意：SAS 6.12 版本只能连接到 Oracle 7.3 和 8.0 版本。连接 Oracle 8i 和 Oracle 9i 需要 SAS 8 或更高版本。

如果用户名和密码包含空格或非字母数字字符，必须用引号括起来。如果省略密码，则使用默认密码 NULL。

### PRESERVE_COMMENTS 选项

`PRESERVE_COMMENTS` 选项允许您将称为提示（hints）的附加信息传递给 Oracle 查询优化器，以指示 Oracle 使用特定的处理方法处理查询。提示以注释形式输入，在 SQL 查询中用 `/*` 和 `*/` 括起来，并直接传递给 Oracle。

提示：要将提示传递给 Oracle，必须在 `LIBNAME` 或 `CONNECT` 语句中包含 `PRESERVE_COMMENTS` 选项。

下一个示例说明了对分配别名为 orablue 的 Oracle 数据库的连接。数据库路径 bluesky 是与 tnsnames.ora 文件中数据库关联的服务名称。在 `SELECT` 关键字后指定提示 INDX，以指示 Oracle 在处理查询时使用产品索引。

```sql
PROC SQL;
CONNECT to oracle as orablue
   (user=scott password=tiger path=bluesky
    preserve_comments buffsize=500);

SELECT *
FROM connection to orablue

   (SELECT /* +indx(product) */
       product, title, stock
    FROM bluesky.stock
    WHERE product = '300456' or product = '300680')
   ;

DISCONNECT from orablue;
```

提示：Oracle 提示始终以加号 (+) 开头。

### BUFFSIZE 选项

`BUFFSIZE` 选项设置每次获取（fetch）从表或视图中检索的行数。默认值是每次获取 250 行，允许的最大值是每次获取 32,767 行。上限取决于可用内存，在大多数情况下，最大行数不切实际。

## Sybase 接口

提示：Sybase 的所有连接参数都是区分大小写的。小写字符串必须用引号括起来。

如果用户名和密码包含空格或非字母数字字符，必须用引号括起来。如果省略密码，则使用默认密码 NULL。

### SYBBUFSZ 选项

`SYBBUFSZ` 参数指定从数据库视图或表检索并写入缓冲区的行数。缓冲区大小由 SAS/ACCESS 接口动态设置，以适应从表或视图读取数据时指定行数的需求。在分配此参数时应考虑可用的系统内存量。如果 `CONNECT` 语句中省略此参数，检索的行不会写入缓冲区，这可能会对性能产生不利影响。

## DB2 接口

提示：DB2 的所有连接参数都是区分大小写的。小写字符串必须用引号括起来。

如果用户名和密码包含空格或非字母数字字符，必须用引号括起来。如果包含用户名，则必须指定密码，除非通过操作系统提供身份验证。

## ODBC、OLE DB 和 SQL Server 接口

关系型和非关系型数据库管理系统都可以通过开放数据库连接（ODBC）进行访问。在 Windows ODBC 管理器中使用适当的驱动程序为数据库定义数据源。

### QUALIFIER 选项

除了 `SCHEMA` 选项外，还可以设置限定符（qualifier），允许使用数据库对象的三段式标识符。

提示：如果在连接数据库时遇到困难，请使用 ODBC 的 `PROMPT` 选项。可以在 `CONNECT` 或 `LIBNAME` 语句中指定，如下所示：

```sql
CONNECT to ODBC (prompt);
LIBNAME bluesky ODBC PROMPT;
```

此选项使用 ODBC 数据源管理器中提供的相同窗口提示您输入数据源、用户名和密码。

## 数据字典

每个 DBMS 都有一个由包含用户以及数据库对象和结构信息的表和视图组成的数据字典。只有经过适当授权的人才能通过 SAS/ACCESS 和 SQL 直通设施访问数据字典。

在下一个示例中，Oracle 用户 system 查询数据字典 *dba_users* 表以获取数据库中的用户列表。限制报告的用户名为 15 个的 `OPTIONS` 语句是在从数据库表检索所有行之后应用的。添加到内部 `SELECT` 语句的 **WHERE** 子句消除了包含美元符号 ($) 的系统相关用户名。外部 `SELECT` 语句中添加了 **ORDER BY** 子句，以从内部 `SELECT` 语句返回给 SAS 会话的行生成排序后的用户名列表。

```sql
PROC SQL;
OPTIONS OBS=15;
CONNECT to oracle as orablue
    (user=system password=manager path=bluesky);
SELECT *
FROM connection to orablue
    (SELECT username
     FROM dba_users
     WHERE username not like ('%$%'))
ORDER BY username;
DISCONNECT from orablue;
```

