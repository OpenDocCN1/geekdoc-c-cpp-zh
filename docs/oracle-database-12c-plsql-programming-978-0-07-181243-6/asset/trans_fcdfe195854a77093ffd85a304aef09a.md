

| SYS.DBMS_OUTPUT | PUT | .02 | .02 | 1 |
|---|---|---|---|---|
| PLSQL_QUANTITY_ONHAND | QUANTITY_ONHAND | 3.27 | 3.19 | 1 |

已选取 9 行。

本小节演示了查询 PL/SQL 分析器表数据的方法，还介绍了在 Oracle Database 12c 中利用递归 SQL 查询的详细信息。

本节向你展示了如何解读 PL/SQL 分析器输出、查看原始输出文件并分析数据。分析讨论向你展示了如何创建对分析数据进行剖析的分层查询。下一节演示了如何生成等效的网页报告。

## 使用 plshprof 命令行实用程序

plshprof 命令行实用程序可让你生成简单的 HTML 报告。你可以选择从一组或两组分析数据生成报告。plshprof 实用程序位于 `$ORACLE_HOME/bin` 目录中。

plshprof 实用程序有多个命令选项，可让你生成不同类型的报告。表 G-6 列出了可用的命令行选项。

你可以在 Linux 或 Unix 中使用以下语法生成输出报告：

```
$ plshprof -output /tmp/magic /tmp/harry.txt
```

在 Windows 中，你可以这样生成输出报告：

```
plshprof -output C:\Users\mclaughlinm\Documents\magic C:\Windows\Temp
```

生成文件时，它会向控制台输出以下内容：

```
PLSQLPROF: Oracle Database 12c Enterprise Edition Release 12.1.0.0.2 - 64bit Beta
[5 symbols processed]
[Report written to 'C:\Users\username\Documents\magic.html']
```

| 选项 | 描述 | 默认值 |
|---|---|---|
| -collect count | 收集 count 次调用的信息。仅应与 -trace symbol 选项结合使用。 | 1 |
| -output filename | 设置输出文件名。不要包含扩展名；否则，可能会得到奇怪的文件名，例如 magic.html.html。 | filename.html 或 tracefile.html |
| -skip count | 跳过前 count 次调用。仅应与 -trace symbol 选项结合使用。 | 0 |
| -summary | 仅打印经过的时间。 | 无 |
| -trace symbol | 指定树根的函数名。 | 不适用 |

如果你是经验丰富的 Windows 用户，可能会怀疑 Documents 文件夹是不是笔误，因为默认值是 My Documents。实际上，在 plshprof 尝试创建文件之前，它会发现没有 Documents 文件夹，创建一个，然后写入文件。

这会生成一个名为 magic.html 的索引网页。（顺便说一句，文件名中唯一“神奇”的地方在于，它是作为调用参数传递给 plshprof 实用程序的文件名。）你使用此页面导航到其他生成的网页报告：

- magic.html
- magic_2c.html
- magic_2f.html
- magic_2n.html
- magic_fn.html
- magic_md.html
- magic_mf.html
- magic_ma.html
- magic_nsc.html
- magic_nsf.html
- magic_nsp.html
- magic_pc.html
- magic_tc.html
- magic_td.html
- magic_tf.html
- magic_ts.html

图 G-2 中的 magic.html 文件演示了 plshprof 实用程序生成的报告列表。你可以编写一个包装器来读取这些报告并将其存储为数据库中的 CLOB 列，或作为 Web 服务器可访问的外部文件。或者，你可以简单地将它们生成到 /tmp（或 C:\TEMP）目录，单独浏览，然后从文件系统中删除它们。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_1075_0.png)

图 G-2. 示例 plshprof 索引网页

重要的是要注意，-output 文件路径中不能包含任何空格，否则会失败。假设你在用户名下没有创建 Documents 文件夹，并尝试将文件输出到 My Documents 文件夹。你会得到以下错误，该错误在 Linux、Unix 和 Windows 中是一致的：

```
plshprof -output 'C:\Users\username\My Documents\magic' C:\Windows\Temp\harry.txt
PLSHPROF: Oracle Database 12c Enterprise Edition Release 12.1.0.0.2 - 64bit Beta
ORA-44322: invalid file name 'Documents\magic'
```

打开“父级和子级耗时（微秒）数据”报告（即 magic_pc.html）可让你查看操作的分层性能。由于这些报告未存储在可通过浏览器访问的目录中，你需要通过浏览器菜单打开它们。本附录中示例的报告如图 G-3 所示。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_1076_0.png)

图 G-3. 父级和子级耗时数据报告

本节演示了如何使用 plshprof 命令行实用程序。它生成了一组有效的分析工具，在尝试编写自己的工具之前，你应该先检查这些工具。

## 支持脚本

本节介绍了放置在 McGraw-Hill Professional 网站上的程序，以支持本附录：

- profiler_test_script.sql 程序显示了需要在 video 可插拔架构（或你决定用于测试的任何架构）中运行的所有代码。

## 摘要

本附录解释了 PL/SQL 分层分析器的功能，并向你展示了如何配置和使用它。

## 附录 H PL/SQL 保留字和关键字

某些标识符或字对于构建编程语言至关重要。PL/SQL 将这些关键字分为两组：保留字和关键字。它们随每个版本在数据字典中列出，并可以在 v$reserved_words 视图中找到。

词法符号也在该视图中列为保留字。它们在第 3 章中介绍，不属于本附录的内容。

似乎某些保留字（如 BEGIN 和 EXCEPTION）在 v$reserved_words 视图的 reserved 列中缺少“Y”。其他保留字（如 ELSEIF 和 OUT）完全不在该视图中。此外，Oracle Database PL/SQL 语言参考的不同版本对该视图的列表元素和内容有所不同；不过，Oracle Database 12c 似乎在 v$reserved_words 视图中提供了全面的列表。

表 H-1 按字母顺序列出了保留字和关键字，供参考。

| 开头 | 保留字和关键字 |
|---|---|
| A | ABORT, ABS, ACCES, ACCESSED, ACL, ACOS, ACTION, ACTIONS, ACTIVATE, ACTIVE_COMPONENT, ACTIVE_DATE, ACTIVE_FUNCTION, ACTIVE_TAG, ACTIVITY, ADD, ADD_COLUMN, ADD_GROUP, ADD_MONTHS, ADD_DATE, ADMIN, ADMINISTER, ADMINISTRATOR, ADVISE, ADVISOR, AFTER, ALIASES, ALL, ALLOCATE, ALLOW, ALTER, ALWAYS, ANALYZE, ANCILLARY, AND, AND_EQUAL, ANY, ANTIJOIN, ANY, ASC, ASCII, ASCIISTR, ASN, ASSERTION, ASSIGN, ASSOCIATE, ASYNC, ASYNCHRONOUS, AT, ATAN, ATAN2, ATTRIBUTE, ATTRIBUTES, AUDIT, AUTHENTICATED, AUTHENTICATION, AUTHID, AUTHORIZATION, AUTO, AUTOALLOCATE, AUTOEXTEND, AUTOMATIC, AUTO_LOGIN, AUTO_REOPEN, AVAILABILITY, AVG |
| B | BACKUP, BACKOUT, BASE_COLUMN, BASE_TABLE, BATCH, TABLE_ACCESS_BY_ROID, BECOME, BEFORE, BEGIN, BEGINNING, BEGIN_OUTLINE_DATA, BEHAVE, BEQUEATH, BETWEEN, BFILE, BFILENAME, BIGFILE, BINARY, BINARY_DOUBLE, BINARY_DOUBLE_INFINITY, BINARY_DOUBLE_NAN, BINARY_FLOAT, BINARY_FLOAT_INFINITY, BINARY_FLOAT_NAN, BINDING, BITMAP, BITMAP_MERGE, BITS, BLOB, BLOCK, BLOCK_SIZE, BLOCKS, BODY, BOTH, BOUND, BOUNDARY, BUFFER_CACHE, BUFFER_POOL, BUILD, BULK, BUILD, BULK, BY, BYPASS_RECURSIVE_CHECK, BYPASS_UVC, BYTE |
| C | CACHE, CACHE_CB, CACHE_INSTANCES, CACHE_TEMP_TABLE, CALCULATED, CALL, CALLBACK, CANCEL, CARDINALITY, CASCADE, CAST, CATALOG, CATSEARCH, CHAINED, CHANGE, CHARTOROWID, CHUNK, CLASS, CLEAN, CLOB, CLONE, CLUSTER, CLUSTER_DATABASE, CLUSTER_ID, CLUSTERING, CLUSTERING_FACTOR, COALESCE, COLLECT, COLUMNS, COLUMN, COLUMN_VALUE, COMMENT, COMMIT, COMMITTED, COMPATIBILITY, COMPLETE, COMPLETE, COMPLIANCE, COMPONENT, COMPONENTS, COMPOSITE_LIMIT, COMPRESS, COMPUTE, CONNECT, CONNECT_BY_ISCYCLE, CONNECT_BY_ISLEAF, CONNECT_BY_ROOT, CONNECT_TIME, CONSISTENT, CONST, CONSTANT, CONSTRAINT, CONSTRAINTS, CONTAINER, CONTENT, CONTENTS, CONTINUE, CONTROLFILE, CONVERT, CORE, CORRUPTION, COST, COUNT, CPU_PER_CALL, CPU_PER_SESSION, CREATE, CROSS, CUBE, CUME_DIST, CURRENT, CURRENT_DATE, CURRENT_SCHEMA, CURRENT_SESSION, CURRENT_SQL, CURRENT_TIMESTAMP, CURRENT_USER, CURSOR, CURSOR_SHARING_EXACT, CURSOR_SPECIFIC_SEGMENT, CV, CYCLE |

表 H-1. 保留字和关键字列表

