

- SET AUTOTRACE TRACEONLY: 类似于 SET AUTOTRACE ON，但会抑制用户查询输出的打印（如果有的话）。
- SET AUTOTRACE TRACEONLY EXPLAIN: 类似于 SET AUTOTRACE ON，但会抑制用户查询输出的打印（如果有），并且还会抑制执行统计信息。

## 设置 StatsPack

StatsPack 设计为在以 SYS 身份连接（CONNECT/AS SYSDBA）或作为被授予 SYSDBA 权限的用户时安装。在许多安装中，安装 StatsPack 将是一项您必须请 DBA 或管理员执行的任务。

安装 StatsPack 非常简单。您只需运行 spcreate.sql。该脚本位于 $ORACLE_HOME/rdbms/admin 中，应在通过 SQL*Plus 以 SYS 身份连接时执行。

在运行 spcreate.sql 脚本之前，您需要知道以下三个信息：

- 您希望为将要创建的 PERFSTAT 架构使用的密码
- 您希望为 PERFSTAT 使用的默认表空间
- 您希望为 PERFSTAT 使用的临时表空间

运行脚本的大致情况如下：

```
$ sqlplus / as sysdba

SQL*Plus: Release 12.1.0.1.0 Production on Fri May 23 15:45:05 2014

Copyright (c) 1982, 2013, Oracle. All rights reserved.

Connected to:
Oracle Database 12c Enterprise Edition Release 12.1.0.1.0 - 64bit Production
With the Partitioning, OLAP, Advanced Analytics and Real Application Testing options

SYS@ORA12cR1> @spcreate

Choose the PERFSTAT user's password

Not specifying a password will result in the installation FAILING

Enter value for perfstat_password:
... output omitted for brevity: ...
```

脚本执行时会提示您输入所需信息。如果您输入有误或意外取消了安装，应在再次尝试安装 StatsPack 之前，使用 $ORACLE_HOME/rdbms/admin 中的 spdrop.sql 删除用户和已安装的视图。StatsPack 安装将创建一个名为 spcpkg.lis 的文件。您应检查该文件中是否有可能发生的任何错误。但是，只要您提供了有效的表空间名称（且不存在名为 PERFSTAT 的用户），用户、视图和 PL/SQL 代码应该能够干净地安装。

> **提示** StatsPack 有关文档在以下文本文件中：$ORACLE_HOME/rdbms/admin/spdoc.txt。

## 自定义脚本

在本节中，我将描述本书中使用的各种脚本所需的要求（如有）。此外，我们还将研究脚本背后的代码。

## Runstats

Runstats 是我开发的一种工具，用于比较两种不同的做同一件事的方法，并显示哪一种更优。您提供两种不同的方法，Runstats 其余的工作都会处理。Runstats 只测量三个关键指标：

- 墙钟时间或经过时间：这很有用，但不是最重要的信息。
- 系统统计信息：这并列显示每种方法执行某项操作（例如解析调用）的次数以及两者之间的差异。
- 闩锁：这是本报告的关键输出。

如本书所述，闩锁是一种轻量级锁。锁是串行化设备。串行化设备会抑制并发。抑制并发的应用程序可扩展性较差、支持的用户更少，且需要更多资源。我们的目标始终是构建具有可扩展潜力的应用程序——即既能服务于一个用户，也能服务于 1,000 或 10,000 个用户的应用程序。我们的方法产生的闩锁越少，情况就越好。我可能会选择一个在墙钟时间上运行更长但只使用 10% 闩锁的方法。我知道，使用较少闩锁的方法的可扩展性将显著优于使用更多闩锁的方法。

Runstats 最好在隔离环境中使用，即在单用户数据库上使用。我们将测量我们的方法所产生的统计信息和闩锁（锁定）活动。在进行此操作时，我们不希望其他会话对系统负载或闩锁产生贡献。小型测试数据库非常适合此类测试。例如，我经常使用我的台式机或笔记本电脑。

> 注意 我认为所有开发人员都应该拥有一个自己控制的测试数据库来尝试想法，而无需不断请求 DBA 做某事。开发人员肯定应该在桌面上拥有一个数据库，因为个人开发者版本的许可仅为“用于开发和测试，不要部署，您可以随意拥有”。这样一来，您就没有任何损失！此外，我在会议和研讨会上进行过一些非正式调查。几乎所有的 DBA 最初都是开发人员！开发人员拥有自己的数据库——能够看到它真正的工作原理——所获得的经验和培训，从长远来看会带来回报。

要使用 Runstats，您需要设置对多个 V$ 视图的访问权限，创建一个用于保存统计信息的表，并创建 Runstats 包。您需要访问四个 V$ 表（那些神奇的动态性能表）：V$STATNAME、V$MYSTAT、V$TIMER 和 V$LATCH。我使用的视图如下：

```
create or replace view stats
as select 'STAT...' || a.name, b.value
from v$statname a, v$mystat b
where a.statistic# = b.statistic#
union all
select 'LATCH. ' || name, gets
from v$latch
union all
select 'STAT...Elapsed Time', hsecs from v$timer;
```

## 设置您的环境

注意 您需要获取访问权限的实际对象名将是 V_$STATNAME、V_$MYSTAT 等等——也就是说，授权中使用的对象名将以 V_$ 开头，而不是 V$。V$ 名称是指向名称以 V_$ 开头的基础视图的同义词。因此，V$STATNAME 是指向 V_$STATNAME（一个视图）的同义词。您需要获取对该视图的访问权限。

您可以直接获取对 V$STATNAME、V$MYSTAT、V$TIMER 和 V$LATCH 的 SELECT 权限（以便您可以自己创建视图），也可以让拥有这些对象 SELECT 权限的人为您创建视图，并将视图的 SELECT 权限授予您。

设置好这些后，您只需要一个小表来收集统计信息：

```
create global temporary table run_stats
( runid varchar2(15),
 name varchar2(80),
 value int )
on commit preserve rows;
```

最后，您需要创建 Runstats 包。它包含三个简单的 API 调用：

- RS_START（Runstats 开始）：在 Runstats 测试开始时调用
- RS_MIDDLE：在中间调用，如您所料
- RS_STOP：用于结束并打印报告

规范如下：

```
EODA@ORA12CR1> create or replace package runstats_pkg
2 as
3 procedure rs_start;
4 procedure rs_middle;
5 procedure rs_stop( p_difference_threshold in number default 0 );
6 end;
7 /
Package created.
```

参数 p_difference_threshold 用于控制结束时打印的数据量。Runstats 会为每次运行收集统计信息和闩锁信息，然后打印一份报告，显示每个测试（每种方法）使用了多少资源以及它们之间的差异。您可以使用此输入参数仅查看差异大于此数字的统计信息和闩锁。默认情况下，此值为零，您将看到所有输出。

接下来，我们将逐个过程查看包体。包以一些全局变量开始。这些变量将用于记录我们运行的经过时间：

```
EODA@ORA12CR1> create or replace package body runstats_pkg
2 as
3 g_start number;
4 g_run1 number;
5 g_run2 number;
6 /
```

接下来是 RS_START 例程。它将简单地清空我们的统计信息保持表，然后用“之前”的统计信息和闩锁填充它。然后它将捕获当前计时器值，这是一种时钟，我们可以用它以百分之一秒为单位计算经过时间：

```
8 procedure rs_start
9 is
10 begin
11 delete from run_stats;
12
13 insert into run_stats
14 select 'before', stats.* from stats;
15
16 g_start := dbms_utility.get_cpu_time;
17
18 end;
```

接下来是 RS_MIDDLE 例程。该过程只是在 G_RUN1 中记录测试第一次运行的经过时间。然后它插入当前的一组统计信息和闩锁。如果我们将这些值与之前在 RS_START 中保存的值相减，就可以发现第一种方法使用了多少闩锁、使用了多少游标（一种统计信息）等等。

最后，它记录下一次运行的开始时间：

```
19 procedure rs_middle
20 is
21 begin
22 g_run1 := (dbms_utility.get_cpu_time-g_start);
23
24 insert into run_stats
25 select 'after 1', stats.* from stats;
26
27 g_start := dbms_utility.get_cpu_time;
28
29 end;
```

该包中的下一个也是最后一个例程是 RS_STOP 例程。它的任务是打印每次运行的累计 CPU 时间，然后打印两次运行之间统计信息/闩锁值的差异（仅打印超过阈值的那些）：

```
30 procedure rs_stop(p_difference_threshold in number default 0)
31 is
32 begin
33 g_run2 := (dbms_utility.get_cpu_time-g_start);
34
35 dbms_output.put_line('Run1 ran in ' || g_run1 || ' cpu hsecs ');
36 dbms_output.put_line('Run2 ran in ' || g_run2 || ' cpu hsecs ');
37
38 if ( g_run2 <> 0 )
39 then
40 dbms_output.put_line
41 ( ' run 1 ran in ' || round(g_run1/g_run2*100,2) ||
42 '% of the time' );
43 end if;
