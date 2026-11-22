

19             dbms_output.put(full_title(i));
20             dbms_output.put(rating_agency(i));
21         END LOOP;
22
23         -- Stop PL/SQL hierarchical profiler.
24         dbms_hprof.stop_profiling;
25         END;
26         /

第 10 行启动分层分析，第 24 行停止它。如果一切配置正确，
你现在会在 /tmp 目录中找到 harry.txt 文件。该文件应包含 20 行和
547 字节。

你可以在 START_PROFILING 和 STOP_PROFILING 过程之间简单地调用存储过程或函数，作为测试类似示例的匿名块程序的替代方案。此时，所有数据都在数据库外部，位于原始输出文件中。

下一节将演示如何解析分析器的输出。

## 了解分析器数据

解析 PL/SQL 分析器输出有三种方法。你可以查看原始输出文件、在分析表中分析数据，或创建分析数据的分层查询。接下来的三个小节将探讨这些数据分析工具。

## 读取原始输出

原始输出实际上是为 PL/SQL 分层分析器的分析器组件设计的。但是，在分析之前，你可以利用表 G-1 中的指示器代码推导出一些信息。原始 harry.txt 文件的一个小快照如下

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_1069_0.png)

| 指示器 | 描述 |
| :--- | :--- |
| P#C | 指示对子程序的调用，称为调用事件。 |
| P#R | 指示从子程序返回到调用程序，称为返回事件。 |
| P#X | 指示前一个事件和后一个事件之间的经过时间。 |
| P#I | 指示分析文件中的注释。 |

了解指示器代码后，你可以判断各行的作用，但从原始数据中提取关系和统计信息比从分析数据中提取更困难。

PL/SQL 分层分析器将多个操作视为带有名称和命名空间的函数来跟踪，如表 G-2 所示。

> **注意**
> 此结论源于测试，该测试在 dbmshp_parent_child_info_runs 表中生成了父键和子键之间的空隙。

跟踪的操作会在原始输出和过滤输出中显示为函数，它们通常像父母在祖父母和孙子之间充当桥梁一样。

| 函数名称 | 跟踪的操作 | 命名空间 |
| :--- | :--- | :--- |
| __anonymous_block | 匿名块 PL/SQL 执行 | PL/SQL |
| __dyn_sql_exec_line# | 在程序特定行号中发出的动态 SQL 语句调用 | SQL |
| _pkg_init | 包规范或正文中的初始化代码 | PL/SQL |
| _plsql_vm | PL/SQL 虚拟机 (VM) 调用 | PL/SQL |
| _sql_fetch_line# | 在程序指定行号中发生的 SQL FETCH 语句 | SQL |
| _static_sql_exec_line# | 在程序特定行号中发生的 SQL 语句 | SQL |

| 列名 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| RUNID | NUMBER | 从 dbmshprof_sequence 生成的代理主键。 |
| RUN_TIMESTAMP | TIMESTAMP | 运行 dbms_hprof.analyze 函数时设置的时间戳。 |
| RUN_COMMENT | VARCHAR2 (2047) | 调用 dbms_hprof.analyze 函数时提供的用户注释。 |
| TOTAL_ELAPSED_TIME | INTEGER | dbms_hprof.analyze 函数调用的分析过程的经过时间。 |

表 G-3. DBMSHP_RUNS 表列

## 定义 PL/SQL 分析器表

当你运行位于 $ORACLE_HOME/rdbms/admin 目录中的 dbmshptab.sql 脚本时，将创建 PL/SQL 分层分析器表。必须在 SYS 架构以及要收集分析器数据的任何用户架构中运行该脚本。之所以需要这样做，是因为 dbms_hprof 包使用调用者权限（有关调用者权限的更多信息，请参阅附录 A）。前面在附录中介绍的图 G-1 显示了这些表及其关系的 UML 图。表 G-3、G-4 和 G-5 列出了分析表的列名、数据类型和列描述。

| 列名 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| RUNID | NUMBER | 来自 dbmshprof_runs 表的外键。runid 和 symbolid 列定义了表的复合主键。 |
| SYMBOLID | NUMBER | 执行序列 ID 值。当 symbolid 与 runid 列值组合时是唯一的，它们共同定义了此表的复合主键。 |
| OWNER | VARCHAR2 (32) | 被调用模块的所有者。 |
| MODULE | VARCHAR2 (2047) | module 列包含架构函数、过程或包名，例如 dbms_lob、dbms_sql 或用户定义的包。 |
| TYPE | VARCHAR2 (32) | module 列定义模块的来源，例如包、过程或函数。 |

表 G-4. DBMSHP_FUNCTION_INFO 表列（续）

| 列名 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| FUNCTION | VARCHAR2 (4000) | PL/SQL 分层分析器跟踪的子程序名称或操作（如表 G-1 中的操作）。 |
| LINE# | NUMBER | 在架构所有者模块中定义函数的行号。 |
| HASH | RAW (32) | 子程序签名的哈希代码，对于 dbms_hprof.analyze 函数的任何运行都是唯一的。 |
| NAMESPACE | VARCHAR2 (32) | 子程序的命名空间，可以是 SQL 或 PL/SQL。 |
| SUBTREE_ELAPSED_TIME | INTEGER | 子程序的经过时间（微秒），不包括在子孙子程序中花费的时间。 |
| FUNCTION_ELAPSED_TIME | INTEGER | 子程序的经过时间（微秒），不包括在子孙子程序中花费的时间。 |
| CALLS | INTEGER | 对子程序的调用次数。 |

表 G-4. DBMSHP_FUNCTION_INFO 表列

| 列名 | 数据类型 | 描述 |
| :--- | :--- | :--- |
| RUNID | NUMBER | 从 dbmshprof_sequence 生成的代理主键。 |
| PARENTSYMID | NUMBER | 执行序列 ID 值。当 parentsymid 与 runid 列值组合时是唯一的，它们共同定义了一个复合外键，该外键映射到 dbmshp_function_info 表的 runid 和 symbolid 列。 |
| CHILDSYMID | NUMBER | 执行序列 ID 值。当 childsymid 与 runid 列值组合时是唯一的，它们共同定义了一个复合外键，该外键映射到 dbmshp_function_info 表的 runid 和 symbolid 列。 |
| SUBTREE_ELAPSED_TIME | INTEGER | 子程序的经过时间（微秒），不包括在子孙子程序中花费的时间。 |
| FUNCTION_ELAPSED_TIME | INTEGER | 子程序的经过时间（微秒），不包括在子孙子程序中花费的时间。 |
| CALLS | INTEGER | 对由 runid 和 childsymid 列的复合键标识的子行的调用次数。 |

表 G-5. DBMSHP_PARENT_CHILD_INFO_RUNS 表列

dbmshp_runs 表仅包含关于 dbms_hprof.analyze 函数执行的信息。dbmshp_function_info 表包含关于已执行函数的信息，dbmshp_parent_child_info 表包含已执行函数之间的分层关系。

runid 列直接映射到 dbmshp_parent_child_info 表中的同名列。symbolid 列映射到 parentsymid 和 childsymid 两列。在递归连接这些结构时，应确保在 symbolid 和 parentsymid 列上连接表。“查询分析数据”部分包含此类连接的示例。

本节已解释了用于解析 PL/SQL 分析器输出、查看原始输出文件和分析数据的三个表。分析讨论已向你展示了如何创建对分析数据进行分析的分层查询。

## 查询分析数据

递归查询是获取有意义结果的最佳方式。以下查询捕获方法名称的嵌套，并使用 SQL*Plus 列格式来组织输出：

```
SQL> COL method_name FORMAT A30
SQL> COL function_name FORMAT A24
SQL> COL subtree_elapsed_time FORMAT 99.90 HEADING "Subtree|Elapsed|Time"
SQL> COL function_elapsed_time FORMAT 99.90 HEADING "Function|Elapsed|Time"
SQL> COL calls FORMAT 99 HEADING "Calls"
SQL>
SQL> SELECT RPAD(' ',level*2, ' ')||dfi.owner||'.'||dfi.module AS method_name
  2  ,
  3  , (dfi.subtree_elapsed_time/1000) AS subtree_elapsed_time
  4  , (dfci.function_elapsed_time/1000) AS function_elapsed_time
  5  , dfci.calls
  6  FROM
  7  dbmshp_parent_child_info dfci, dbmshp_function_info dfi
  8  WHERE dfci.runid = dfi.runid
  9  AND dfci.parentsymid = dfi.symbolid
 10  AND dfci.runid = 4
 11  CONNECT BY
 12  PRIOR dfci.childsymid = dfci.parentsymid -- Child always connects.
 13  START WITH
 14  dfci.parentsymid = 1;
```

这将生成以下输出：

| 方法名称 | 函数名称 | 子树经过时间 | 经过时间 | 调用次数 |
| :--- | :--- | :--- | :--- | :--- |
| PLSQL.GLUE_STRINGS | _plsql_vm | .04 | .04 | 11 |
| GLUE_STRINGS | | .00 | .00 | 0 |
| PLSQL.QUANTITY_ONHAND | QUANTITY_ONHAND | .29 | .05 | 1 |
| PLSQL.QUANTITY_ONHAND | QUANTITY_ONHAND.C | .24 | .24 | 1 |
| PLSQL.QUANTITY_ONHAND | QUANTITY_ONHAND | .12 | .03 | 11 |
| SYS.DBMS_OUTPUT | PUT_LINE | .02 | .02 | 11 |
| SYS.DBMS_OUTPUT | PUT_LINE | .06 | .05 | 11 |

