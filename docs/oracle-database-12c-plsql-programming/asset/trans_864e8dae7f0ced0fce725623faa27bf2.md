
等等。仪器化在应用程序设计和开发中至关重要，Oracle 数据库随每个版本变得更加仪器化。事实上，Oracle9i Release 2 到 Oracle 11g，再到现在的 Oracle 12c，数据库中额外仪器化的数量令人惊叹。Oracle 10g 通过引入自动工作负载仓库（AWR）和活动会话历史（ASH）功能，将内核中的代码仪器化提升到了一个全新的水平。Oracle 11g 通过自动诊断仓库（ADR）和 SQL 性能分析器（SPA）等选项进一步推进了这一点。Oracle 12c 通过添加 DDL 日志来跟踪数据库中的所有 DDL 操作（在许多典型的生产数据库日常运行中不应该发生这种情况）以及用于跟踪数据库中异常情况的调试日志，进一步取得了进展。

在本节中，我们将重点介绍可以在各种类型的跟踪文件中找到的信息。我们将介绍它们是什么、存储在哪里，以及我们可以用它们做什么。

跟踪文件主要有两种类型，我们对每种类型的处理方式截然不同：

- 您预期并希望获得的跟踪文件。例如，启用 DBMS_MONITOR.SESSION_TRACE_ENABLE 的结果。它们包含有关您会话的诊断信息，并将帮助您调整应用程序以优化其性能并诊断其遇到的任何瓶颈。
- 您未预期但服务器因 ORA-00600“内部错误”、ORA-03113“通信通道上的文件结束”或 ORA-07445“遇到异常”等类型的错误而生成的跟踪文件。这些跟踪包含对 Oracle 支持分析师最有用的诊断信息，除了显示应用程序中引发内部错误的位置外，对我们的用处有限。

## 请求的跟踪文件

您通常预期通过 DBMS_MONITOR（在 Oracle9i Release 2 及更早版本中为 ALTER SESSION SET SQL_TRACE=TRUE）启用跟踪，或通过 10046 事件使用扩展跟踪设施而生成的跟踪文件，可能如下所示：

```
EODA@ORA12CR1> alter session set events
2  '10046 trace name context forever, level 12'
3  /
Session altered.
```

这些跟踪文件包含诊断和性能相关信息。它们为您的数据库应用程序的内部工作原理提供了宝贵的见解。在正常运行的数据库中，您会比任何其他类型的跟踪文件更频繁地看到这些跟踪文件。

## 文件位置

无论您使用 DBMS_MONITOR、SQL_TRACE 还是扩展跟踪设施，Oracle 都将在数据库服务器机器上的两个位置之一开始生成跟踪文件：

- 如果您使用专用服务器连接，跟踪文件将在 user_dump_dest 参数指定的目录中生成。
- 如果您使用共享服务器连接，跟踪文件将在 background_dump_dest 参数指定的目录中生成。

要查看跟踪文件将存储在哪里，您可以从 SQL*Plus 发出 show parameter dump_dest 命令，查询 V$PARAMETER 视图，使用我们之前创建的例程（SCOTT.GET_PARAM），或查询新的 V$DIAG_INFO 视图。我们将逐一演示每种方法。

```
EODA@ORA12CR1> show parameter dump_dest
```

| 名称 | 类型 | 值 |
|---|---|---|
| background_dump_dest | string | /home/oracle12cr1/app/oracle12cr1/diag/rdbms/oracle12cr1/oracle12cr1/trace |
| core_dump_dest | string | /home/oracle12cr1/app/oracle12cr1/diag/rdbms/oracle12cr1/oracle12cr1/cdump |
| user_dump_dest | string | /home/oracle12cr1/app/oracle12cr1/diag/rdbms/oracle12cr1/oracle12cr1/trace |

这显示了三个转储（跟踪）目标。后台转储目标由任何“服务器”进程使用（有关 Oracle 后台进程及其功能的完整列表，请参见第 5 章）。核心转储目标在出现严重问题（例如进程崩溃）时用于“核心转储”（非常详细的进程诊断信息）。用户转储目标由专用和共享服务器连接（在第 2 章中介绍）在生成跟踪文件时使用。

要继续探讨检查这些转储目标的各种方法，让我们来看看可用的 V$ 表：

```
EODA@ORA12CR1> select name, value
  2  from v$parameter
  3  where name like '%dump_dest%';
```

| 名称 | 值 |
|---|---|
| background_dump_dest | /home/oracle12cr1/app/oracle12cr1/diag/rdbms/oracle12cr1/oracle12cr1/trace |
| user_dump_dest | /home/oracle12cr1/app/oracle12cr1/diag/rdbms/oracle12cr1/oracle12cr1/trace |
| core_dump_dest | /home/oracle12cr1/app/oracle12cr1/diag/rdbms/oracle12cr1/oracle12cr1/cdump |

当然，我们也可以使用之前在 SCOTT.GET_PARAM 函数中放入的 DBMS_UTILITY 包来查询 V$PARAMETER 表：

```
EODA@ORA12CR1> set serveroutput on
EODA@ORA12CR1> exec dbms_output.put_line( scott.get_param( 'user_dump_dest' ) )
/home/oracle12cr1/app/oracle12cr1/diag/rdbms/oracle12cr1/oracle12cr1/trace
PL/SQL procedure successfully completed.
```

在 Oracle 11g 中，添加了一个新设施，即 ADR。作为该新设施的一部分，有一个新的 V$ 视图——V$DIAG_INFO。

> 注意 V$DIAG_INFO 是 Oracle 11g（及更高版本）中可用的视图，在旧版本中不可用。它是访问新 ADR 设施使用的跟踪信息的更简单接口。

为便于阅读，在下面针对 V$DIAG_INFO 的查询中，我将指向 ADR 主目录的长路径名提取出来，在输出中将其替换为 $home$。这只是为了让书中的输出更易于阅读；这是你需要做的事情：

```
EODA@ORA12CR1> with home
  2  as
  3  (select value home
  4   from v$diag_info
  5   where name = 'ADR Home'
  6  )
  7  select name,
  8         case when value <> home.home
  9         then replace(value,home.home,'$home$')
 10         else value
 11         end value
 12   from v$diag_info, home
 13  /
NAME                                VALUE
----------------------------------- -----------------------------------
Diag Enabled                        TRUE
ADR Base                            /home/oracle12cr1/app/oracle12cr1
ADR Home                            /home/oracle12cr1/app/oracle12cr1/diag/rdbms/oracle12cr1/oracle12cr1

Diag Trace                          $home$/trace
Diag Alert                          $home$/alert
Diag Incident                       $home$/incident
Diag Cdump                          $home$/cdump
Health Monitor                      $home$/hm
Default Trace File                  $home$/trace/oracle12cr1_ora_22319.trc

Active Problem Count                0
Active Incident Count               0

11 rows selected.
```

如您所见，这些行包含各种跟踪文件位置的路径。Oracle 11g 重新调整了许多文件的默认存储位置，对其进行了更好的组织，以便在您向 Oracle 支持部门记录服务请求时简化支持流程。最重要的行是

- Diag Trace：跟踪文件（包括后台和用户转储目标）在 Oracle 11g 及更高版本中存放的位置。
- 默认跟踪文件：当前会话的跟踪文件名。在早期版本中，这个文件名可能难以确定（我们将在下一节中介绍）。在 Oracle 11g 及更高版本中，针对 V$DIAG_INFO 的简单查询将返回完全限定的文件名。

在 Oracle 11g 及添加默认跟踪文件信息之前，您需要手动定位跟踪文件。如果您使用共享服务器连接到 Oracle，则正在使用后台进程，因此跟踪文件的位置由 background_dump_dest 定义。如果您使用专用服务器连接，则正在使用用户或前台进程与 Oracle 交互，因此跟踪文件将存储在 user_dump_dest 参数指定的目录中。core_dump_dest 参数定义了在发生严重的 Oracle 内部错误（例如 UNIX/Linux 上的段错误）或 Oracle 支持要求您生成一个以获取更多调试信息时，“core”文件将生成的位置。一般来说，感兴趣的两个目标是后台和用户转储目标。除非另有说明，我们在本书中将使用专用服务器连接，因此所有跟踪文件都将在 user_dump_dest 位置生成。

## 命名约定

Oracle 中的跟踪文件命名约定会不时更改，但如果您有来自系统的示例跟踪文件名，就很容易看出正在使用的模板。例如，在我的各种 UNIX/Linux 服务器上，跟踪文件名如表 3-1 所示。

| 跟踪文件名 | 数据库版本 |
|---|---|
| ora10583.trc | 9i Release 1 |
| ora9192_ora_1905.trc | 9i Release 2 |
| ora10gr2_ora_6793.trc | 10g Release 2 |
| ora11gr2_ora_1990.trc | 11g Release 2 |
| ora12cr1_ora_2344.trc | 12c Release 1 |

在我的服务器上，跟踪文件名可以分解如下：

- 文件名的第一部分是 ORACLE_SID（Oracle9i Release 1 除外，Oracle 决定在那个版本中省略了它）。
- 文件名的下一部分只是 ora。
- 跟踪文件名中的数字是您专用服务器的进程 ID，可从 V$PROCESS 视图中获取。

因此，在拥有易于使用的 V$DIAG_INFO 视图的 Oracle 11g 之前，在实践中（假设专用服务器模式），您需要访问四个视图来确定跟踪文件名：

- V$PARAMETER，用于定位 user_dump_dest 的跟踪文件，并查找可能用于跟踪文件名的可选 tracefile_identifier。
- V$PROCESS，用于查找进程 ID。
- V$SESSION，用于在其他视图中正确识别您的会话信息。
- V$INSTANCE，用于获取 ORACLE_SID。

如前所述，您可以使用 DBMS_UTILITY 来查找位置，并且通常您只需“知道”ORACLE_SID，因此从技术上讲，您可能只需要访问 V$SESSION 和 V$PROCESS，但为了方便起见，您希望访问所有四个视图。
