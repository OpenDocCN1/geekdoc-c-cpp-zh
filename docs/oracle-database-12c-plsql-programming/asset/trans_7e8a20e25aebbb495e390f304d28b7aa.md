
为消除查询初始硬解析带来的任何副作用，我们将运行以下脚本三次，但暂时忽略其输出。我们将在新会话中再次运行该脚本，以便在受控环境中观察其对内存使用的影响。我们将依次使用64KB、1MB和1GB的排序区域大小，因此请将此脚本保存为run_query.sql（此脚本假设用户名和密码为eoda/foo，您需要根据自己的环境进行修改）：

```
connect eoda/foo
set serveroutput off
set echo on
column sid new_val SID
select sid from v$mystat where rownum = 1;
alter session set workarea_size_policy=manual;
alter session set sort_area_size = 81;
prompt run @reset_stat &SID and @watch_stat in another session here!
pause
set termout off
select * from t order by 1, 2, 3, 4;
set termout on
prompt run @watch_stat in another session here!
pause
```

然后运行：

```
@run_query 65536
@run_query 1048576
@run_query 1073741820
```

暂时忽略输出；我们只是在预热共享池并使一切“就绪”。

注意 在数据库中处理SQL时，必须先解析SQL语句。解析分为两种类型。第一种是硬解析，即数据库实例首次解析查询时发生的情况，包括查询计划生成和优化。第二种是软解析，它可以跳过硬解析必须执行的许多步骤，因为可以重用该工作的结果。我们对之前的查询进行了硬解析，以便在接下来的部分中不测量该操作所执行的工作。

我建议在继续之前先退出该SQL*Plus会话，然后重新登录，以获得一致的环境，或者一个尚未执行任何工作的环境。现在，我们希望能够从第二个会话中测量运行大型ORDER BY查询的会话的会话内存。如果使用同一个会话，我们用来查看排序所用内存的查询本身可能会影响我们正在查看的数字。要从这个第二个会话中测量内存，我们将使用我为此开发的一个小型SQL*Plus脚本。这实际上是一对脚本；run_query.sql脚本会告诉您何时运行它们。其中一个用于重置一个小表并将SQL*Plus变量设置为我们要监视的SID，名为reset_stat.sql：

```
drop table sess_stats;

create table sess_stats
( name varchar2(64), value number, diff number );

variable sid number

exec :sid := &1
```

**注意** 在使用此脚本（或任何脚本）之前，请确保了解脚本的作用。此脚本会删除并重新创建名为SESS_STATS的表。如果您的架构中已有这样的表，您可能需要使用不同的名称！

另一个脚本名为watch_stat.sql，对于本案例研究，它使用MERGE SQL语句，以便我们可以先为会话INSERT统计值，然后稍后回来更新它们——而不需要单独的INSERT/UPDATE脚本：

```
merge into sess_stats
using (
  select a.name, b.value
  from v$statname a, v$sesstat b
  where a.statistic# = b.statistic#
  and b.sid = :sid
  and ( a.name like '%ga %'
  or a.name like '%direct temp%')
) curr_stats
on (sess_stats.name = curr_stats.name)
when matched then
update set diff = curr_stats.value - sess_stats.value,
value = curr_stats.value
when not matched then
insert ( name, value, diff )
values
( curr_stats.name, curr_stats.value, null )
/
select name,
case when name like '%ga %'
then round(value/1024,0)
else value
end kbytes_writes,
case when name like '%ga %'
then round(diff /1024,0)
else diff
end diff_kbytes_writes
from sess_stats
order by name;
```

我强调“for this case study”这个短语，是因为粗体行——我们感兴趣的统计名称会因示例而异。在此特定情况下，我们感兴趣的是任何包含ga的内容（pga和uga），或任何包含direct temp的内容，在Oracle 10g及以上版本中，这将显示我们针对临时空间的直接读取和写入（我们读取和写入临时空间所做的I/O量）。

**注意** 在Oracle9i中，对临时表空间的直接I/O未被标记为如此，因此我们使用了包含（and a.name like '%ga %' or a.name like '%physical % direct%'）的WHERE子句。

当从SQL*Plus命令行运行此watch_stat.sql脚本时，我们将看到会话的PGA和UGA内存统计信息列表，以及临时I/O。现在，如果在会话中运行脚本"@run_query 65536"，您将看到类似这样的输出：

```
EODA@ORA12CR1> @run_query 65536
Connected.
EODA@ORA12CR1> set serveroutput off
EODA@ORA12CR1> set echo on
EODA@ORA12CR1> column sid new_val SID
EODA@ORA12CR1> select sid from v$mystat where rownum = 1;

SID
----
23

EODA@ORA12CR1> alter session set workarea_size_policy=manual;

Session altered.

EODA@ORA12CR1> alter session set sort_area_size = 81;
old 1: alter session set sort_area_size = 81
new 1: alter session set sort_area_size = 65536

Session altered.

EODA@ORA12CR1> prompt run @reset_stat &SID and @watch_stat in another session here!
run @reset_stat 23 and @watch_stat in another session here!
EODA@ORA12CR1> pause
```

我们可以看到这个新会话的SID（23），并且我们已将PGA内存管理设置为手动，并将SORT_AREA_SIZE设置为65,536（64KB）。现在脚本告诉我们在另一个会话中运行另外两个脚本，所以我们将这样做：

```
EODA@ORA12CR1> @reset_stat 23
Table dropped.

Table created.

PL/SQL procedure successfully completed.

EODA@ORA12CR1> @watch_stat

6 rows merged.
```

| 名称 | KBYTES_WRITES | DIFF_KBYTES_WRITES |
| :--- | :--- | :--- |
| 直接临时表空间物理读取 | 0 | 0 |
| 直接临时表空间物理写入 | 0 | 0 |
| 会话PGA内存 | 876 | 0 |
| 会话PGA内存最大值 | 876 | 0 |
| 会话UGA内存 | 334 | 0 |
| 会话UGA内存最大值 | 334 | 0 |

注意 watch_stat.sql脚本必须与reset_stat.sql脚本在同一会话中运行；reset_stat.sql设置了MERGE语句所需的:sid绑定变量。或者，您可以执行exec :sid := <sid>，其中<sid>是您在测试中观察到的SID。

因此，在开始之前我们可以看到，UGA中约有334KB的数据，PGA中约有876KB的数据。第一个问题是：“我们在PGA和UGA之间使用了多少内存？”也就是说，我们使用的是334KB + 876KB的内存，还是其他数量？这是一个陷阱问题，除非你知道监控的SID 23会话是通过专用服务器还是共享服务器连接到数据库的，否则你无法回答——即使知道，也可能很难弄清楚。在专用服务器模式下，UGA完全包含在PGA中，在这种情况下，我们在进程或线程中将消耗876KB的内存。

在共享服务器模式下，UGA分配在SGA中，内存分配给共享服务器进程私有的SGA内存。因此，在共享服务器模式下，当我们到达前面查询的最后一步时，共享服务器进程可能正被其他人使用。那个PGA不再是“我们的”了，因此从技术上讲，我们使用的是334KB内存（除非我们实际运行查询，此时我们在组合的PGA和UGA之间使用了1210KB内存）。在此示例中，我使用了专用服务器（否则无法准确进行测试），我们在组合的PGA和UGA中总共使用了876KB内存。那么，现在让我们在会话23中运行第一个大查询，该会话在专用服务器模式下使用手动PGA内存管理。我们只需返回运行run_query.sql的会话，然后按Enter键启动查询：

注意 由于我们未设置SORT_AREA_RETAINED_SIZE，其报告值将为零，但其使用值将与SORT_AREA_SIZE匹配。

```
EODA@ORA12CR1> set termout off
EODA@ORA12CR1> prompt run @watch_stat in another session here!
run @watch_stat in another session here!
EODA@ORA12CR1> pause
```

您看到set termout off的地方就是大查询执行的点，我们告诉SQL*Plus运行查询但不在屏幕上打印（打印超过70,000行需要一段时间）。现在，如果我们在第二个会话中再次运行watch_stat.sql脚本，我们将看到类似以下的内容：

```
EODA@ORA12CR1> @watch_stat
6 rows merged.
```

| 名称 | KBYTES_WRITES | DIFF_KBYTES_WRITES |
|---|---|---|
| 直接临时表空间物理读取 | 3000 | 3000 |
| 直接临时表空间物理写入 | 3000 | 3000 |
| 会话PGA内存 | 1196 | 320 |
| 会话PGA内存最大值 | 1260 | 384 |
| 会话UGA内存 | 654 | 320 |
| 会话UGA内存最大值 | 718 | 384 |
已选取6行。
