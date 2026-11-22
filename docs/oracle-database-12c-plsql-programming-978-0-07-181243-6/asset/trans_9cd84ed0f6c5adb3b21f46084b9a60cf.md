

```
20 ON i.item_id = p.item_id
21 AND i.price_type = p.price_type
22 WHERE p.active_flag = 'Y') a
23 ON (rif.contact_id = a.contact_id AND
24 rif.rental_item_id = a.rental_item_id AND
25 rif.rental_item_type = a.rental_item_id AND
26 rif.rental_item_id = a.rental_item_id AND
27 rif.rental_type_id = a.rental_item_type_id)
28 WHEN NOT MATCHED THEN
29 INSERT
30 VALUES
31 ( a.contact_id
32 , a.item_id
33 , a.rental_id
34 , a.rental_item_id
35 , a.rental_item_type_id
36 , a.rental_date
37 , a.rental_amount);
```

之前的 MERGE 语句在大约 3 分钟内完成了 20,000,000 行的插入。我们发现合并速度非常快，通常优于过程式方法。当表高度并行化时，MERGE 语句的效果会更显著。

在创建日志包之前，我们最后的设置步骤需要创建两个表和一个视图。该视图很重要，因为它将 Oracle 的自动统计信息收集暴露给我们的工具：

```
SQL> CREATE OR REPLACE FORCE VIEW VIDEO.RTS_SESSION_STATS AS
2 SELECT SYS_CONTEXT('USERENV','SID') sid
3 , 'STAT' stat_type
4 , name stat_name
5 , value stat_value
6 FROM v$statname a
7 , v$mystat m
8 WHERE a.statistic# = m.statistic#
9 UNION ALL
10 SELECT SYS_CONTEXT('USERENV','SID') sid
11 , 'LATCH' stat_type
12 , l.name stat_name
13 , l.gets stat_value
14 FROM v$latch l
15 UNION ALL
16 SELECT SYS_CONTEXT('USERENV','SID') sid
17 , 'TIME' stat_type
18 , 'Wall time' stat_name
19 , TO_NUMBER(TO_CHAR(systimestamp,'DDMMYYYYHHMISS.FF9')) stat_value
20 FROM dual;
```

您可以使用以下语句创建实时统计表：

```
SQL> CREATE TABLE rts_stats_history
2 ( report_id INTEGER
3 , job_name VARCHAR2(30)
4 , sid INTEGER
5 , stat_type VARCHAR2(5)
6 , stat_name VARCHAR2(100)
7 , stat_value NUMBER
8 , runtime TIMESTAMP);
```

请注意，我们添加了来自 v$mystat、v$statname、v$latch 的值，以及通过内置 sys_context 和 systimestamp 函数创建的一些伪列。闩锁很重要，因为它们表示查询操作期间内存结构的锁定。您永远无法完全消除闩锁，但尽可能降低这些值至关重要；否则，您的应用程序将无法良好扩展。

在创建包之前添加的最后一个表是日志表，用于存储程序可能遇到的任何错误：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_1028_0.png)

```
CREATE TABLE rts_log
(
   program        varchar2(65)
  ,error_message  clob
  ,update_ts      timestamp
);
```

下一步让我们创建包规范。该包包括一个用于基本错误日志记录的 printt 过程，以及一个用于收集时间点指标的 snap 过程。它还包括一个从 rts_query 表运行存储查询的过程。

包规范如下：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_1028_1.png)

```
SQL> CREATE OR REPLACE PACKAGE sql_stats AS
2   -- ERROR HANDLING PROCEDURES
3
4  PROCEDURE printt
5  ( pi_program_name   IN VARCHAR2
6  , pi_log_level      IN VARCHAR2
7  , pi_status         IN NUMBER
8  , pi_error_message  IN VARCHAR2);
9
10 -- SNAP STATS BY SID
11
12 PROCEDURE snap
13 ( pi_sid   IN NUMBER
14 , pi_job   IN VARCHAR2
15 , pi_prt   IN VARCHAR2);
16
17 -- RUN_QUERIES procedure.
18
19 PROCEDURE run_queries;
20
21 END sql_stats;
22 /
```

我选择分段显示 sql_stats 包体，以突出其工作原理。以下是包头和第一个 printt 过程：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_1028_2.png)

```
SQL> CREATE OR REPLACE PACKAGE BODY sql_stats AS
2   -- PRINTT
3
4  PROCEDURE print
6  ( pi_program_name   IN VARCHAR2
7  , pi_log_level      IN VARCHAR2
8  , pi_status         IN NUMBER
9  , pi_error_message  IN VARCHAR2 ) IS
10 /* Make the procedure autonomous. */
11 PRAGMA AUTONOMOUS_TRANSACTION;
12 BEGIN
13 INSERT
14 INTO   rts_log
15 VALUES
16 ( pi_program_name
17 , TO_CHAR(qd_timestamp,'HH:MI:SS.FF MON DD, YYYY') || ' | '
18 || pi_log_level || ' | '
19 || pi_program_name || ' | '
20 || pi_error_message
21 , systimestamp);
22 /* Commit write. */
23 COMMIT;
24 END print;
```

第 11 行的 PRAGMA 将写入设置为独立。它们会在资源可用时发生。

以下代码块中的 snap 过程只是选择我们先前创建的 RTS_SESSION_STATS 视图中存储的值：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_1029_0.png)

```
25 -- SNAP
26 PROCEDURE snap
27 IS
28 PROCEDURE snap
29 ( pi_sid IN NUMBER
30 , pi_job IN VARCHAR2
31 , pi_rpt IN VARCHAR2 ) IS
32 BEGIN
33 INSERT
34 INTO   rts_stats_history
35 SELECT pi_rpt
36 , pi_job
37 , sid
38 , stat_type
39 , stat_name
40 , stat_value
41 , systimestamp runtime
42 FROM   rts_session_stats
43 WHERE  sid = pi_sid;
44 /* Commit the write to the history. */
45 COMMIT;
46 END snap;
```

就这样！现在，我们有了一种方法来确定正在使用多少资源以及每个查询耗时多久。下一个代码块中的 run_queries 过程只是创建一个动态 PL/SQL 块，并将该块传递给 dbms_scheduler.create_job 过程。run_queries 过程的妙处在于，每个查询都会启动一个单独的会话，并且统计信息收集特定于该会话。它有效地将每个查询隔离在其自己的会话中，如您所见：

```
47 --
48 - - RUN_SQL
49 - - ------------------------------------------------------------
50 PROCEDURE run_queries IS
51 lv_pls VARCHAR2(4000);
52 lv_rpt VARCHAR2(30);
53 lv_job VARCHAR2(30);
54 lv_view VARCHAR2(65);
55 BEGIN
56 SELECT report_id
57 ,'RPT'||report_id||'_'||to_char(sysdate,'SSMIHHDDMMYYYY') job_name
58 ,view_name
59 INTO lv_rpt
60 , lv_job
61 , lv_view
62 FROM rts_query;

64 lv_pls := 'DECLARE'||CHR(10)
65 || ' lv_counter NUMBER;'||CHR(10)
66 || ' lv_sid NUMBER := SYS_CONTEXT(''USERENV'',''SID'');'||CHR(10)
67 || ' BEGIN'||CHR(10)
68 || ' sql_stats.snap(lv_sid,''$2'',''$3');'||CHR(10)
69 || ' SELECT COUNT(*)'||CHR(10)
70 || ' INTO lv_counter'||CHR(10)
71 || ' FROM SL...'
72 || ' sql_stats.snap(lv_sid,''$2'',''$3');'||CHR(10)
73 || ' END;';

74 lv_pls := REPLACE(lv_pls,'\$1',lv_view);
75 lv_pls := REPLACE(lv_pls,'\$2',lv_job);
76 lv_pls := REPLACE(lv_pls,'\$3',lv_rpt);

77 DBMS_SCHEDULER.CREATE_JOB
78 ( job_name => lv_job
79 , job_type => 'PLSQL_BLOCK'
80 , job_action => lv_pls
81 , enabled => true);
82 END run_queries;
83 END sql_stats;
84 /
```

在 Oracle Database 的早期版本（10g 之前）中，收集统计信息要困难得多。您需要启用跟踪，为测试标记跟踪文件，跟踪 SQL，停止跟踪，定位跟踪文件，并在文件上运行 tkprof 实用程序以生成可读报告。

附录 A 介绍了使用 tkprof 实用程序的基础知识。

我们通过在 SQL*Plus 提示符下发出以下命令来从 rts_query 表运行查询：

```
SQL> BEGIN
   2 video.sql_stats.run_queries;
   3 END;
   4 /;
```

以下查询从 dba_scheduler_job_run_details 视图返回结果：

```
SQL> SELECT   owner
2         , job_name
3         , status
4         , actual_start_date
5         , run_duration
6         , instance_id
7         , cpu_used
8   FROM    dba_scheduler_job_run_details
9   WHERE   job_name LIKE 'RPT%';
```

它生成以下输出：

| 所有者 | 作业名 | 状态 | 实际开始日期 | 运行持续时间 | 实例 ID | CPU 使用 |
|---|---|---|---|---|---|---|
| VIDEO_STORE | RPT#1_23430311042013 | 成功 | 4/11/2013 3:43:23.681027 AM ... | | | |
| VIDEO_STORE | RPT#1_14570412042013 | 成功 | 4/12/2013 4:57:14.824137 PM ... | | | |

您可以看到，Oracle 内置包大大简化并减少了获取查询简单统计信息所需编写的代码总量。

## 支持脚本

本节介绍了放置在 McGraw-Hill Professional 网站上的程序，以支持本附录：

- use_dbs_comparison.sql 程序包含小型程序，支持如何使用内置包跨两个存储库规范化数据的完整示例。它支持 dbs_comparison PL/SQL 内置包的演示。

- use_dbs_crypto.sql 程序包含一个对象类型和主体，演示加密和解密数据。它支持 dbs_crypto PL/SQL 内置包的演示。

## 摘要

本附录向您介绍了 Oracle 广泛的内置库。它还说明了如何使用四个 Oracle 内置包。鼓励您研究 Oracle Database PL/SQL Packages and Types Reference 12c Release，当被要求实现特定功能时，这应该是您查阅的第一个地方。

