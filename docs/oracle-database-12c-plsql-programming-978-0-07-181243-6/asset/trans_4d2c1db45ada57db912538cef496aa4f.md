

这是修改后的执行计划：

```
PLAN_TABLE_OUTPUT
```

计划哈希值：1185696375

| Id | 操作 | 名称 | 行数 | 字节数 | 成本（CPU%） |
|---|---|---|---|---|---|
| 0 | SELECT 语句 | | 400 | 42400 | 28 (8) |
| 1 | HASH 唯一 | | 400 | 42400 | 28 (8) |
| * 2 | HASH 外部连接 | | 400 | 42400 | 27 (4) |
| 3 | 视图 | | 7 | 434 | 17 (0) |
| 4 | 嵌套循环 | | 7 | 1001 | 17 (0) |
| 5 | 嵌套循环 | | 15 | 1230 | 2 (0) |
| 6 | 索引全扫描 | CONTACT_MEMBER | 15 | 930 | 1 (0) |
| * 7 | 索引范围扫描 | MEMBER_ACCOUNT | 1 | 20 | 1 (0) |
| * 8 | 索引范围扫描 | IMPORT_DATE_RANGE | 1 | 61 | 1 (0) |
| 9 | 索引快速全扫描 | NATURAL_KEY_RENTAL | 4689 | 201K | 9 (0) |

谓词信息（按操作 ID 标识）：

```
2 - access("TU"."RETURN_DATE"="-"="RETURN_DATE"(+) AND
   "TU"."CHECK_OUT_DATE"="+" "CHECK_OUT_DATE"(+) AND
   "C"."CONTACT_ID"="R"."CUSTOMER_ID"(+))

7 - access("C"."MEMBER_ID"="M"."MEMBER_ID")

8 - access("TU"."ACCOUNT_NUMBER"="M"."ACCOUNT_NUMBER" AND
   "C"."LAST_NAME"="TU"."LAST_NAME" AND
   "C"."FIRST_NAME"="TU"."FIRST_NAME" AND
   NVL("MIDDLE_NAME",'x')=NVL("MIDDLE_NAME",'x'))
```

注意

- 此语句使用了动态采样

31 行已选中。

执行计划显示，我们现在有两个嵌套循环配合外部哈希连接，在这个小型导入示例中，这已经是最好的情况了。你也可以在查询中放入 SQL 调整提示，以利用某些优化 DML 语句的连接操作。

## SQL 跟踪

Oracle 提供跟踪 SQL 活动的功能。SQL 跟踪涉及两个关键步骤：

- 在当前会话或另一个会话中开始跟踪
- 使用 tkprof 工具从跟踪文件生成有意义的信息

有关获取查询实时统计信息的简便方法，请参阅附录 D。它概述了如何在会话中捕获实时统计信息。

接下来的两个小节将向你展示如何启动（和停止）跟踪，以及如何将专有跟踪文件转换为可读的输出报告。

### 跟踪会话语句

你有多种方法可以启动会话数据跟踪。例如，你可以执行以下任一操作：

- 从应用程序代码发出命令以跟踪当前会话
- 发出命令以跟踪另一个会话
- 利用 DBMS_MONITOR 包指定会话以进行自动跟踪
- 从登录触发器发出命令以跟踪当前会话

你可以使用 SQL 命令或调用 DBMS_SESSION 包中的某个过程来启用会话跟踪。DBMS_MONITOR 包允许你在另一个会话中启用跟踪。

### 在当前会话中启用跟踪

在当前工作会话中启动跟踪的最简单方法是输入以下内容，这将启动一个基本跟踪：

```
ALTER SESSION SET SQL_TRACE=TRUE;
```

基本跟踪会捕获 SQL 语句执行统计信息和计划，但不会捕获绑定变量或会话期间在事件上花费的时间。以下内容设置会话的跟踪文件标识符：

```
ALTER SESSION SET tracefile_identifier=MySession;
```

你可以在跟踪文件中检查大量事件。最有用的代码（10053）允许你捕获查询执行期间优化器处理的信息。设置此事件的命令是

```
ALTER SESSION SET EVENTS '10053 trace name context forever';
```

你可以通过使用 DBMS_SESSION 包获取更多信息。DBMS_SESSION 包的原型是

```
DBMS_SESSION.SESSION_TRACE_ENABLE(
   waits        IN  BOOLEAN DEFAULT TRUE
  , binds       IN  BOOLEAN DEFAULT FALSE
  , plan_stat   IN  VARCHAR2 DEFAULT NULL);
```

你将调用 DBMS_SESSION 包以使用以下匿名 PL/SQL 块启用跟踪：

```
BEGIN
   dbms_session.session_trace_enable( waits => TRUE
                                      , binds  => FALSE
                                      , plan_stat => 'all_executions');
END;
/
```

跟踪进行期间，你可以使用以下 SELECT 语句查找当前会话的任何活动跟踪文件：

```
SQL> SELECT p.tracefile
  2  FROM v$session s INNER JOIN v$process p
  3  ON p.addr = s.paddr
  4  WHERE s.audsid = USERENV('SESSIONID');
```

它返回

```
TRACEFILE
----------------------------------------
```

```
C:\APP\ORACLEDB\diag\rdbms\orcl\orcl\trace\orcl_ora_4856.trc
```

或者，你可以直接浏览写入跟踪文件的目录。你可以使用以下查询找到该目录：

```
SELECT value
FROM v$parameter
WHERE name = 'user_dump_dest';
```

对于 Windows 上的 Oracle Database 12c 数据库，它打印以下内容：

```
VALUE
----------------------------------------
```

```
C:\app\oracledb\diag\rdbms\orcl\orcl\trace
```

user_dump_dest 目录是存储原始跟踪文件的位置。物理目录的位置可能会更改，但 Oracle Database 12c 数据库始终可以使用前面的查询为你找到它。

### 在当前会话中禁用跟踪

启动跟踪进程后，你可以使用此命令停止它：

```
ALTER SESSION SET SQL_TRACE=FALSE;
```

或者，你可以在匿名块中使用此对 DBMS_SESSION 包的调用来停止它：

```
BEGIN
  dbms_session.session_trace_disable;
END;
/
```

### 在另一个会话中启用跟踪

如前所述，DBMS_MONITOR 包具有在另一个会话中启动跟踪的功能。SESSION_TRACE_ENABLE 过程的原型是

```
DBMS_MONITOR.SESSION_TRACE_ENABLE(
  session_id IN BINARY_INTEGER DEFAULT NULL
, serial_num IN BINARY_INTEGER DEFAULT NULL
, waits    IN BOOLEAN DEFAULT TRUE
, binds    IN BOOLEAN DEFAULT FALSE
, plan_stat IN VARCHAR2 DEFAULT NULL);
```

> 注意
> PLAN_STAT 参数仅从 Oracle Database 11g 版本开始可用。

以下显示了对 DBMS_MONITOR 包中 SESSION_TRACE_ENABLE 过程的调用：

```
SQL> BEGIN
  2   FOR i IN (SELECT   s.sid
  3              , s.serial#
  4              FROM     v$session s
  5              WHERE    UPPER(s.program) LIKE '%SQLPLUS%') LOOP
  6   dbms_monitor.session_trace_enable( session_id => i.sid
  7                                    , serial_num => i.serial#
  8                                    , waits      => FALSE
  9                                    , binds      => TRUE );
 10  END LOOP;
 11 END;
```

你也可以标识特定的 SID 和序列号。如果这样做，你可以仅在另一个会话上启用跟踪。

### 将原始跟踪文件转换为可读跟踪文件

你使用 tkprof 实用程序将 user_dump_dest 目录中的原始跟踪文件转换为可读跟踪文件。该实用程序的一般原型是

```
tkprof trace_file output_file explain=connection waits=key sort=(keys)
```

原型包含一个跟踪文件，其示例（orcl_ora_4856.trc）出现在前面的“在当前会话中启用跟踪”部分中。原始跟踪文件具有 .trc 文件扩展名。输出文件不需要特定的文件扩展名，但 Oracle 约定使用 .prf 扩展名。explain 参数需要是适用于捕获原始跟踪数据的架构的 user_name/password 组合。waits= 参数接受 yes 或 no 字符串文字值。sort= 参数接受一个由逗号分隔的一到三个排序键的括号列表，例如 (key1, key2, key3)。

每个排序键有两部分。第一部分基于解析、执行或获取操作进行排序，而第二部分基于表 A-8 中限定的语句方面进行排序。以下按经过时间对解析、获取和执行进行排序：

```
tkprof orcl_ora_4856.trc output.prf explain=student/student waits=yes
sort=(prsela, fchela, exeela)
```

| 排序键 | 排序键部分 | 描述 |
| :--- | :--- | :--- |
| prs | 第 1 部分 | 在解析调用期间对值进行排序 |
| exe | 第 1 部分 | 在执行调用期间对值进行排序 |
| fch | 第 1 部分 | 在获取调用期间对值进行排序 |
| cnt | 第 2 部分 | 对调用次数进行排序 |
| cpu | 第 2 部分 | 对 CPU 消耗进行排序 |
| ela | 第 2 部分 | 对经过时间进行排序 |
| dsk | 第 2 部分 | 对磁盘读取进行排序 |
| qry | 第 2 部分 | 对一致性读取进行排序 |
| cu | 第 2 部分 | 对当前读取进行排序 |
| mis | 第 2 部分 | 对库缓存未命中进行排序 |
| row | 第 2 部分 | 对已处理行数进行排序 |

表 A-8. tkprof 排序选项

还有几种其他 tkprof 选项可用，包括以下内容：

- aggregate= 允许你以汇总统计信息一次报告相同的 SQL 语句
- table= 允许你用不同的表名替换 plan_table 默认值
- print= 接受一个数字，用于限制打印到输出文件的 SQL 语句数量
- sys= 允许你提供一个非字符串文字以抑制 sys 用户执行的 SQL 语句
- record= 允许你指定将跟踪文件中的所有 SQL 语句写入的文件名
- insert= 允许你指定 tkprof 实用程序可以写入脚本的文件名，该脚本允许你存储和保留语句及其执行统计信息的记录

## 摘要

本附录向你介绍了 Oracle 12c 数据库概念的基础知识，使你能够在 SQL Developer 和 SQL*Plus 命令行界面中工作，并了解用户配置、数据库约束、数据库安全性以及 SQL 调整和跟踪的要素。

