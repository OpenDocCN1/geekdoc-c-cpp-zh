

所以，自动PGA内存管理的整个目标是最大限度地利用RAM，同时又不使用超过你想要的RAM。在手动内存管理下，这个目标几乎不可能实现。如果你将SORT_AREA_SIZE设置为10MB，当一个用户执行排序操作时，该用户最多会为排序工作区使用10MB内存。如果100个用户都在做同样的事情，他们最多会使用1,000MB内存。如果你有500MB空闲内存，单独执行排序的单个用户本可以使用更多内存，而100个用户本应使用更少内存。这就是自动PGA内存管理设计的目的。在轻负载下，随着系统负载增加，内存使用可以最大化，并且随着更多用户执行排序或哈希操作，分配给他们的内存量会减少——以达到使用所有可用RAM但不尝试使用超过物理存在量的目标。

## 确定内存如何分配

经常出现的问题是“内存是如何分配的？”和“我的会话将使用多少RAM？”这些问题很难回答，其简单原因是自动方案下分配内存的算法没有文档记录，并且会随版本更改而更改。当使用以“A”开头的东西——即自动——时，你会失去一定程度的控制，因为底层算法决定做什么以及如何控制事物。

我们可以根据MOS笔记147806.1和223730.1的信息做一些观察：

- PGA_AGGREGATE_TARGET是一个上限目标。它不是数据库启动时预分配的值。你可以通过将PGA_AGGREGATE_TARGET设置为远高于服务器上可用物理内存量的值来观察这一点。结果你不会看到任何大的内存分配（一个注意事项：如果你设置了MEMORY_TARGET，然后将PGA_AGGREGATE_TARGET设置为大于MEMORY_TARGET的值，在实例启动时Oracle会抛出ORA-00384错误且不允许你启动实例）。
- 给定会话可用的PGA内存量是根据PGA_AGGREGATE_TARGET的设置得出的。确定进程使用的最大大小的算法因数据库版本而异。分配给进程的PGA内存量通常是可用内存量和竞争空间的进程数量的函数。
- 随着实例负载增加（更多并发查询、并发用户），分配给你工作区的PGA内存量会下降。数据库会尝试将所有PGA分配的总和保持在PGA_AGGREGATE_TARGET设置的阈值以下。这类似于让DBA整天坐在控制台前，根据数据库中正在执行的工作量设置SORT_AREA_SIZE和HASH_AREA_SIZE参数。我们将在不久的测试中直接观察这种行为。

好吧，那么我们如何观察分配给会话的不同工作区大小呢？通过应用我们在手动PGA内存管理部分之前使用的相同技术，来观察会话使用的内存和我们执行的临时I/O量。我在一台配备四个CPU的Oracle Linux机器上使用Oracle 12.1.0.1和专用服务器连接执行了以下测试。我们首先创建一个表来保存我们想要监控的指标（以下代码放在名为stats.sql的文件中）：

```
create table sess_stats
as
select name, value, 0 active
from
(
select a.name, b.value
from v$statname a, v$sesstat b
where a.statistic# = b.statistic#
and b.sid = (select sid from v$mystat where rownum=1)
and (a.name like '%ga %'
or a.name like '%direct temp%')
union all
select 'total: ' || a.name, sum(b.value)
from v$statname a, v$sesstat b, v$session c
where a.statistic# = b.statistic#
and (a.name like '%ga %'
or a.name like '%direct temp%')
and b.sid = c.sid
and c.username is not null
group by 'total: ' || a.name
);
```

我们将用于指标的表中的列表示：

- NAME：我们正在收集的统计信息的名称（当前会话的V$SESSTAT中的PGA和UGA信息，加上数据库实例的所有内存信息以及临时表空间写入）。
- VALUE：给定指标的值。
- ACTIVE：实例中正在执行工作的其他会话数量。在开始之前，我们假设一个“空闲”实例；我们当前是唯一的用户会话，因此值为零。

然后我在交互会话中运行了以下SQL*Plus脚本（存储在名为single_load.sql的文件中）。表T之前已创建，其中包含约70,000行。

```
connect oda/foo
set echo on
declare
l_first_time boolean default true;
begin
for x in ( select * from t order by 1, 2, 3, 4 )
loop
if ( l_first_time )
then
insert into sess_stats
( name, value, active )
select name, value,
(select count(*)
from v$session
where status = 'ACTIVE'
and username is not null)
from
(
select a.name, b.value
from v$statname a, v$sesstat b
where a.statistic# = b.statistic#
and b.sid = (select sid from v$mystat where rownum=1)
and (a.name like '%ga %'
or a.name like '%direct temp%')
union all
select 'total: ' || a.name, sum(b.value)
from v$statname a, v$sesstat b, v$session c
where a.statistic# = b.statistic#
and (a.name like '%ga %'
or a.name like '%direct temp%')
and b.sid = c.sid
and c.username is not null
group by 'total: ' || a.name
);
l_first_time := false;
end if;
end loop;
end;
/
commit;
```

该脚本使用PGA自动内存管理对大表T进行排序。然后，对于该会话，它捕获所有PGA/UGA内存设置以及排序到磁盘的活动。此外，UNION ALL添加了关于相同内容的系统级指标（总PGA内存、总UGA内存等）。我针对使用以下初始化设置启动的数据库运行了该脚本：

- *.compatible='12.1.0.1'
- *.control_files='/u01/orcl/dbf/ORA12CR1/control01.ctl', '/u02/dbf/ORA12CR1/control02.ctl'
- *.db_block_size=8192
- *.db_name='ORA12CR1'
- *.pga_aggregate_target=256m
- *.sga_target=256m
- *.open_cursors=300
- *.processes=600
- *.remote_login_passwordfile='EXCLUSIVE'
- *.resource_limit=TRUE
- *.undo_tablespace='UNDOTBS1'

这些设置表明我正在使用PGA_AGGREGATE_TARGET为256MB的自动PGA内存管理，这意味着我希望Oracle为排序最多使用约256MB的PGA内存。

我设置了另一个脚本，在其他会话中运行以在机器上生成大量排序负载。该脚本循环并使用内置包DBMS_ALERT来查看是否应继续处理。如果是，它会运行相同的大查询，对整个T表进行排序。当模拟结束时，一个会话可以向所有排序进程（即负载生成器）发出“停止”信号并退出。以下是用于执行排序的脚本（存储在名为gen_load.sql的文件中）：

```
declare
l_msg long;
l_status number;
begin
dbms_alert.register ( 'WAITING' );
for i in 1 .. 999999 loop
dbms_application_info.set_client_info( i );
dbms_alert.waitone( 'WAITING', l_msg, l_status, 0 );
exit when l_status = 0;
for x in ( select * from t order by 1, 2, 3, 4 )
loop
null;
end loop;
end loop;
end;
/
exit
```

and here's the script (stored in a file named stop.sql) to stop these processes from running:

```
begin
dbms_alert.signal( 'WAITING', '' );
commit;
end;
/
```

为了观察分配给我正在测量的会话的不同RAM数量，我最初以唯一会话的方式隔离运行了SELECT。我捕获了统计信息并将其保存到SESS_STATS表中，同时保存了活动会话的计数。然后我向系统添加了25个会话（即，我在25个新会话中运行了前面的基准脚本gen_load.sql，使用for 1 in 1 ... 999999循环）。我等待了一小段时间——一分钟让系统适应这个新负载——然后我创建了一个新会话并运行了前面的单个排序查询，在循环的第一次迭代中捕获指标。我重复此操作，最多支持500个并发用户。

**提示** 在本书的Apress网站上，你可以下载用于此实验的脚本。在ch04目录中，run_sql脚本自动化了本节中描述的测试。

应该指出，我在这里要求数据库实例做一件不可能的事情。如前所述，根据我们第一次运行watch_stat.sql的情况，每个连接到Oracle的会话——甚至在执行单次排序之前——都会消耗略多于5MB的RAM。在500个用户时，仅让他们都登录就会非常接近PGA_AGGREGATE_TARGET设置，更不用说实际执行任何工作了！这凸显了PGA_AGGREGATE_TARGET只是一个目标，而不是指令。出于各种原因，我们可以而且会超过这个值。

现在我们准备报告调查结果；出于空间原因，我们将在275个用户处停止输出——因为数据开始变得相当重复：

```
EOD@ORA12CR1> column active format 999
EOD@ORA12CR1> column pga format 999.9
EOD@ORA12CR1> column "tot PGA" format 999.9
EOD@ORA12CR1> column pga_diff format 999.99
EOD@ORA12CR1> column "temp write" format 9,999
EOD@ORA12CR1> column "tot writes temp" format 99,999,999
EOD@ORA12CR1> column writes_diff format 9,999,999
EOD@ORA12CR1> select active,
2 pga,
3 "tot PGA",
4 "tot PGA"-lag( "tot PGA" ) over (order by active) pga_diff,
5 "temp write",
6 "tot writes temp",
7 "tot writes temp"-lag( "tot writes temp" ) over (order by active) writes_diff
```

