

现在，让我们来看看此时系统的状态。此示例假设是单用户系统；否则，你可能会在 V$TRANSACTION 中看到许多行。即使在单用户系统中，看到 V$TRANSACTION 中有多于一行也不要惊讶，因为许多后台 Oracle 进程也可能正在执行事务。

```
EODA@ORA12CR1> select username,
  v$lock.sid,
  trunc(id1/power(2,16)) rbs,
  bitand(id1,to_number('ffff','xxxx'))+0 slot,
  id2 seq,
  lmode,
  request
from v$lock, v$session
where v$lock.type = 'TX'
  and v$lock.sid = v$session.sid
  and v$session.username = USER;
```

| 用户名 | SID | RBS | 槽位 | 序列 | 锁模式 | 请求 |
|---|---|---|---|---|---|---|
| EODA | 22 | 2 | 27 | 21201 | 6 | 0 |

```
EODA@ORA12CR1> select XIDUSN, XIDSLOT, XIDSQN from v$transaction;
```

| 事务回滚段号 | 事务槽号 | 事务序列号 |
|---|---|---|
| 2 | 27 | 21201 |

此处需要注意的要点如下：

- V$LOCK 表中的 LMODE 为 6，REQUEST 为 0。如果你参考 Oracle 数据库参考手册中 V$LOCK 表的定义，会发现 LMODE=6 是排他锁。请求中的值为 0 表示你并未发出请求；你已持有该锁。
- 此表中只有一行。这个 V$LOCK 表更像是一个排队表，而非锁表。许多人期望 V$LOCK 中有四行，因为我们锁定了四行。然而，请记住，Oracle 并未在任何地方存储每个锁定行的主列表。要查明某行是否被锁定，必须访问该行。
- 我获取了 ID1 和 ID2 列，并对它们进行了一些处理。Oracle 需要保存三个 16 位数字，但只有两个列可用。第一个列 ID1 保存了其中两个数字。通过使用 trunc(id1/power(2,16)) rbs 除以 2^16，并使用 bitand(id1,to_number('ffff','xxxx'))+0 slot 屏蔽高位，我能够从该数字中取出隐藏的两个数字。
- RBS、SLOT 和 SEQ 的值与 V$TRANSACTION 信息匹配。这就是我的事务 ID。

现在，我们将使用相同的用户名启动另一个会话，更新 EMP 中的某些行，然后尝试更新 DEPT：

```
EODA@ORA12CR1> update emp set ename = upper(ename);
14 rows updated.

EODA@ORA12CR1> update dept set deptno = deptno-10;
```

此会话现在已被阻塞。如果我们再次运行 V$ 查询，将看到以下内容：

```
EODA@ORA12CR1> select username,
  v$lock.sid,
  trunc(id1/power(2,16)) rbs,
  bitand(id1,to_number('ffff','xxxx'))+0 slot,
  id2 seq,
  lmode,
  request
from v$lock, v$session
where v$lock.type = 'TX'
  and v$lock.sid = v$session.sid
  and v$session.username = USER;
```

| 用户名 | SID | RBS | 槽位 | 序列 | 锁模式 | 请求 |
|---|---|---|---|---|---|---|
| EODA | 17 | 2 | 27 | 21201 | 0 | 6 |
| EODA | 22 | 2 | 27 | 21201 | 6 | 0 |
| EODA | 17 | 8 | 17 | 21403 | 6 | 0 |

```
EODA@ORA12CR1> select XIDUSN, XIDSLOT, XIDSQN from v$transaction;
```

| 事务回滚段号 | 事务槽号 | 事务序列号 |
|---|---|---|
| 2 | 27 | 21201 |
| 8 | 17 | 21403 |

这里可以看到，一个新事务已开始，事务 ID 为 (8,17,21403)。我们的新会话 SID=17 此次在 V$LOCK 中有两行。一行表示它拥有的锁（其中 LMODE=6）。它还有一行显示值为 6 的 REQUEST。这是一个排他锁请求。此处需要注意的有趣之处是，此请求行的 RBS/SLOT/SEQ 值是锁 *持有者* 的事务 ID。SID=22 的事务正在阻塞 SID=17 的事务。我们可以通过对 V$LOCK 执行自联接，更明确地看到这一点：

```
EODA@ORA12CR1> select
  (select username from v$session where sid=a.sid) blocker,
  a.sid,
  ' is blocking ',
  (select username from v$session where sid=b.sid) blockee,
  b.sid
from v$lock a, v$lock b
where a.block = 1
  and b.request > 0
  and a.id1 = b.id1
  and a.id2 = b.id2;
```

| 阻塞方 | SID | 正在阻塞 | 被阻塞方 | SID |
|---|---|---|---|---|
| EODA | 22 | 正在阻塞 | EODA | 17 |

现在，如果我们提交原始事务 SID=22，并重新运行锁查询，会发现请求行已消失：

```
EODA@ORA12CR1> select username,
  v$lock.sid,
  trunc(id1/power(2,16)) rbs,
  bitand(id1,to_number('ffff','xxxx'))+0 slot,
  id2 seq,
  lmode,
  request
from v$lock, v$session
where v$lock.type = 'TX'
  and v$lock.sid = v$session.sid
  and v$session.username = 'USER';
```

| 用户名 | SID | RBS | 槽位 | 序列 | 锁模式 | 请求 |
|---|---|---|---|---|---|---|
| EODA | 17 | 8 | 17 | 21403 | 6 | 0 |

```
EODA@ORA12CR1> select XIDUSN, XIDSLOT, XIDSQN from v$transaction;
```

| 事务回滚段号 | 事务槽号 | 事务序列号 |
|---|---|---|
| 8 | 17 | 21403 |

请求行在另一个会话释放其锁的那一刻消失了。该请求行就是排队机制。数据库能够在事务完成的那一刻唤醒被阻塞的会话。各种 GUI 工具提供了漂亮的显示，但在紧急情况下，了解需要查看的表非常有用。

然而，在我们可以说自己很好地理解 Oracle 行锁的工作原理之前，还必须探讨最后一个主题：锁定和事务信息如何与数据本身一起管理。它是块开销的一部分。在第 10 章中，我们将深入探讨块格式的细节，但可以肯定的是，数据库块顶部有一些剩余的开销空间，用于存储该块的事务表。此事务表为每个在该块中锁定了某些数据的实际事务包含一个条目。此结构的大小由对象 CREATE 语句上的两个物理属性参数控制：

- INITRANS：此结构的初始预分配大小。对于索引和表，默认值为 2。
- MAXTRANS：此结构可增长的最大大小。默认值为 255，实际最小值为 2。在 Oracle 10g 及以上版本中，该设置已弃用，因此不再适用。在该版本及更高版本中，MAXTRANS 始终为 255。

每个块默认初始时带有两个事务槽。一个块所能拥有的同时活动事务数量受 MAXTRANS 值和块上可用空间的限制。如果没有足够空间来增长此结构，可能无法在块上实现 255 个并发事务。

我们可以通过创建一个将大量行打包到单个块中的表来实际演示此过程，使得块从一开始就非常满；在我们最初加载数据后，块上将几乎不剩空间。这些行的存在会限制事务表能增长多大，因为缺乏空间。我使用的是 8KB 块大小，并在 Oracle 9i Release 2 到 12c Release 1 的所有版本中测试了此特定示例，结果相同（因此，如果你使用 8KB 块大小，应该能够复现此结果）。我们将从创建打包表开始。我尝试了不同的数据长度，直到得出这个非常特殊的大小：

```
EODA@ORA12CR1> create table t
   ( x int primary key,
     y varchar2(4000)
   )
   /
Table created.
```

```
EODA@ORA12CR1> insert into t (x,y)
  select rownum, rpad('*',148,'*')
  from dual
  connect by level <= 46;
46 rows created.
```

```
EODA@ORA12CR1> select length(y),
         dbms_rowid.rowid_block_number(rowid) blk,
         count(*),
         min(x), max(x)
  from t
  group by length(y), dbms_rowid.rowid_block_number(rowid);
```

| 长度(Y) | 块 | 计数(*) | 最小(X) | 最大(X) |
|-----------|-----|----------|--------|--------|
| 148 | 23470 | 46 | 1 | 46 |

因此，我们的表有 46 行，全部位于同一个块上。我选择了 148 个字符，因为如果多一个字符，我们就需要两个块来存储这相同的 46 条记录。现在，我们需要一种方法来查看当许多事务同时尝试锁定此单个块上的数据时会发生什么。为此，我们将再次使用 AUTONOMOUS_TRANSACTION，这样就可以使用单个会话，而无需运行大量并发的 SQL*Plus 会话。我们的存储过程将按主键锁定表中的一行，主键值从 1 开始（第一条插入的记录）。如果我们的过程在无需等待（未被阻塞）的情况下获得此行的锁，它将简单地将主键值加 1，并使用递归再次执行此操作。因此，第二次调用将尝试锁定记录 2，第三次调用尝试锁定记录 3，依此类推。如果过程被迫等待，它将引发 ORA-54 资源忙错误，我们将打印出 'locked out trying to select row<primary key value>'。这将表明在锁定完所有行之前，我们已耗尽此块上的事务槽。另一方面，如果找不到可锁定的行，这意味着我们已锁定此块上的每一行，我们将打印出成功（这意味着，块头中的事务表能够增长以容纳所有事务）。以下是该存储过程：

```
EODA@ORA12CR1> create or replace procedure do_update( p_n in number )
   as
   pragma autonomous_transaction;
   l_rec t%rowtype;
   resource_busy exception;
   pragma exception_init( resource_busy, -54 );
   begin
   select *
   into l_rec
   from t
   where x = p_n
   for update NOWAIT;
```

