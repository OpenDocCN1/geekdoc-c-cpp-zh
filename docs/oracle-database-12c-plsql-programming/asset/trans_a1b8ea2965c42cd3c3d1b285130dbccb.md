

```sql
EODA@ORA12CR1> alter table t_hashed add constraint
  2  t_hashed_pk primary key(object_id)
  3  /
Table altered.
```

```sql
EODA@ORA12CR1> begin
  2  dbms_stats.gather_table_stats( user, 'T_HASHED' );
  3  end;
  4  /
PL/SQL procedure successfully completed.
```

我将哈希集群的大小（SIZE）设置为 150 字节。这是因为我确定表中一行的平均行大小约为 100 字节，但会根据数据上下波动，许多行大约在 150 字节左右。随后，我在该集群中创建并填充了一个作为 ALL_OBJECTS 副本的表。接下来，我创建了该表的常规克隆：

```sql
EODA@ORA12CR1> create table t_heap
  2  as
  3  select *
  4  from t_hashed
  5  /
Table created.
```

```sql
EODA@ORA12CR1> alter table t_heap add constraint
  2  t_heap_pk primary key(object_id)
  3  /
Table altered.
```

```sql
EODA@ORA12CR1> begin
  2  dbms_stats.gather_table_stats( user, 'T_HEAP' );
  3  end;
  4  /
PL/SQL procedure successfully completed.
```

现在，我只需要一些随机数据来从每个表中选取行。为了实现这一点，我只需将所有 OBJECT_ID 选入数组，并随机排序，以分散方式访问整个表。我使用了一个 PL/SQL 包来定义和声明数组，并编写了一点 PL/SQL 代码来初始化数组，将其填满：

```sql
EODA@ORA12CR1> create or replace package state_pkg
  2  as
  3  type array is table of t_hashed.object_id%type;
  4  g_data array;
  5  end;
  6  /
Package created.
```

```sql
EODA@ORA12CR1> begin
  2   select object_id bulk collect into state_pkg.g_data
  3   from t_hashed
  4   order by dbms_random.random;
  5  end;
  6  /
PL/SQL procedure successfully completed.
```

为了查看各自执行的工作，我使用了以下代码块（如果将其中的 HEAP 替换为 HASHED，你就得到了用于测试的另一段代码）：

```sql
EODA@ORA12CR1> declare
  2    l_rec heap%rowtype;
  3    begin
  4    for i in 1 .. state_pkg.g_data.count
  5    loop
  6    select * into l_rec from t_heap
  7    where object_id = state_pkg.g_data(i);
  8    end loop;
  9    end;
 10  /
PL/SQL procedure successfully completed.
```

接下来，我运行了前面的代码块三次（以及将 HEAP 替换为 HASHED 的该代码块副本）。第一次运行是为了预热系统，消除任何硬解析。第二次运行代码块时，我使用了 runstats 来查看两者之间的实质性差异：先运行哈希实现，再运行堆表。第三次运行代码块时，我启用了 SQL_TRACE，以便查看 TKPROF 报告。runstats 运行报告了以下内容：

```sql
EODA@ORA12CR1> exec runstats_pkg.rs_stop(10000);
```

- Run1 运行耗时 198 个 CPU 百分秒
- Run2 运行耗时 206 个 CPU 百分秒
- Run1 运行时间占总时间的 96.12%

| Name | Run1 | Run2 | Diff |
|---|---|---|---|
| STAT...重做大小 | 21,896 | 23,716 | 1,820 |
| STAT...表扫描获取的行数 | 0 | 4,611 | 4,611 |
| LATCH...模拟器哈希闩锁 | 4,326 | 9,114 | 4,788 |
| LATCH...缓冲区链表闩锁 | 145,070 | 217,054 | 71,984 |
| STAT...缓存的提交 SCN 引用 | 72,056 | 0 | -72,056 |
| STAT...一致性读取 pin | 72,119 | 39 | -72,080 |
| STAT...一致性读取 pin (快速) | 72,119 | 39 | -72,080 |
| STAT...无工作 - 一致性读取 | 72,105 | 24 | -72,081 |
| STAT...集群键扫描 | 72,105 | 1 | -72,104 |
| STAT...集群键扫描块 | 72,105 | 1 | -72,104 |
| STAT...通过回调获取的行 | 18 | 72,123 | 72,105 |
| STAT...按 ROWID 读取表 | 18 | 72,123 | 72,105 |
| STAT...按键读取索引 | 18 | 72,126 | 72,108 |
| STAT...缓冲区未 pin 计数 | 72,141 | 216,354 | 144,213 |
| STAT...会话逻辑读取 | 72,320 | 216,554 | 144,234 |
| STAT...一致性读取 | 72,175 | 216,419 | 144,244 |
| STAT...来自缓存的一致性读取 | 72,175 | 216,419 | 144,244 |
| STAT...一致性读取检查 | 56 | 216,380 | 216,324 |
| STAT...会话 PGA 内存 | 262,144 | -65,536 | -327,680 |
| STAT...来自...的逻辑读取字节 | 592,445,440 | 1,774,010,368 | 1,181,564,928 |

| Run1 | Run2 | Diff | Pct |
|------|------|------|-----|
| 223,979 | 299,841 | 75,862 | 74.70% |

PL/SQL 过程已成功完成。

然而，需要注意的是，这两次模拟按 CPU 时钟运行的时间大致相同。真正的差异在于缓冲区链表闩锁大幅减少。第一个实现（哈希）使用的闩锁明显更少，这意味着哈希实现在读密集型环境中应能更好地扩展，因为它需要的资源更少，而这些资源需要一定程度的串行化。这完全归因于哈希实现所需的 I/O 相比堆表大幅减少——你可以从该报告中的一致性读取（consistent gets）统计信息中看出这一点。TKPROF 显示得更加清楚：

```sql
SELECT * FROM T_HASHED WHERE OBJECT_ID = :B1
```

| call | count | cpu | elapsed | disk | query | current | rows |
|---|---|---|---|---|---|---|---|
| 解析 | 1 | 0.00 | 0.00 | 0 | 0 | 0 | 0 |
| 执行 | 72105 | 0.75 | 0.75 | 0 | 2 | 0 | 0 |
| 提取 | 72105 | 0.74 | 0.71 | 0 | 72105 | 0 | 72105 |
| 总计 | 144211 | 1.50 | 1.47 | 0 | 72107 | 0 | 72105 |
| ... | | | | | | | |
| 行数 (首次) | 行数 (平均) | 行数 (最大) | 行源操作 | | | | |
| 1 | 1 | 1 | 表哈希访问 T_HASHED (cr=1 pr=0 pw=0 time=19 us) | | | | |

```sql
SELECT * FROM T_HEAP WHERE OBJECT_ID = :B1
```

| call | count | cpu | elapsed | disk | query | current | rows |
|---|---|---|---|---|---|---|---|
| 解析 | 1 | 0.00 | 0.00 | 0 | 0 | 0 | 0 |
| 执行 | 72105 | 0.81 | 0.81 | 0 | 0 | 0 | 0 |
| 提取 | 72105 | 0.75 | 0.74 | 0 | 216315 | 0 | 72105 |
| 总计 | 144211 | 1.56 | 1.55 | 0 | 216315 | 0 | 72105 |
| ... | | | | | | | |
| 行数 (首次) | 行数 (平均) | 行数 (最大) | 行源操作 | | | | |
| 1 | 1 | 1 | 按 ROWID 的表索引访问 T_HEAP (cr=3 pr=0 pw=0 ... | | | | |
| 1 | 1 | 1 | 唯一索引扫描 T_HEAP_PK (cr=2 pr=0 pw=0 time=14... | | | | |

哈希实现仅将查询中传入的 OBJECT_ID 转换为要读取的文件/块并读取它——无需索引。然而，堆表对于每一行都需要在索引上执行两次 I/O。TKPROF 行源操作行中的 cr=2 精确地显示了针对索引执行了一致性读取的次数。每次我查找 OBJECT_ID = :B1 时，Oracle 都必须获取索引的根块，然后查找包含该行位置的叶块。接着，我必须获取叶块信息（其中包含该行的 ROWID），并访问表中的该行，进行第三次 I/O。堆表执行的 I/O 是哈希实现的三倍。

此处值得关注的要点如下：

- 哈希集群的 I/O 显著减少（查询列）。这是我们所预料的。查询只需获取随机 OBJECT_ID，对其执行哈希运算，然后访问相应块。哈希集群至少需要一次 I/O 来获取数据。带有索引的常规表必须执行索引扫描，然后按 ROWID 访问表才能得到相同结果。在此情况下，带索引的表至少需要三次 I/O 才能获取数据。
- 哈希集群查询消耗的 CPU 基本相同，尽管访问缓冲区缓存的次数只有原来的三分之一。这也可以预料到。执行哈希运算非常耗 CPU。执行索引查找非常耗 I/O。这是一种权衡。然而，随着用户数量增加，我们预期哈希集群查询将扩展得更好，因为它访问缓冲区缓存的频率更低，需要排队的次数也更少。

这一点至关重要。使用计算机时，一切都关乎资源及其利用率。如果我们受 I/O 限制，并且执行大量键读取的查询（就像我刚才做的那样），哈希集群可能会提升性能。如果我们已经受 CPU 限制，哈希集群可能会降低性能，因为哈希需要更多的 CPU 算力。然而，如果我们消耗的额外 CPU 是由于缓冲区链表闩锁竞争导致的延迟，哈希集群可以显著减少所需的 CPU。这是经验法则在实际系统中不适用的主要原因之一：对你有效的方法，在类似但不同的条件下可能对其他人无效。

哈希集群的一种特殊情况称为单表哈希集群。这是我们之前研究过的通用哈希集群的优化版本。它一次只支持集群中的一个表（在单表哈希集群中，必须先删除现有表，才能创建另一个表）。此外，如果哈希键与数据行之间存在一对一映射，则访问行的速度也会稍快一些。这些哈希集群专为那些你希望按主键访问表且不关心与其他表集群的场景而设计。如果你需要按 EMPNO 快速访问员工记录，可能需要用到单表哈希集群。如果我在单表哈希集群上也进行了前面的测试，并发现其性能比单纯的哈希集群更好。你甚至可以进一步利用这个示例，充分利用 Oracle 允许你编写自己的专用哈希函数（而不是使用 Oracle 提供的默认函数）的事实。编写这些哈希函数时，只能使用表中可用的列，并且只能使用 Oracle 内置函数（例如，不能使用 PL/SQL 代码）。利用前面示例中 OBJECT_ID 是 1 到 75,000 之间的数字这一事实，我将哈希函数简单地设为 OBJECT_ID 列本身。这样一来，我就可以保证永远不会发生哈希冲突。综上所述，我将通过以下方式创建带有我自己哈希函数的单表哈希集群：

```sql
EODA@ORA12CR1> create cluster hash_cluster
  2  ( hash_key number(10) )
  3  hashkeys 75000
  4  size 150
  5  single table
  6  hash is HASH_KEY
  7  /
Cluster created.
```

我只是添加了 SINGLE TABLE 关键字，使其成为单表哈希集群。在此示例中，我的 HASH IS 子句使用 HASH_KEY 集群键。这是一个 SQL 函数，因此如果需要，我本可以使用 trunc(mod(hash_key/324+278,555)/ abs(hash_key+1))（并非说这是一个好的哈希函数——它只是演示我们可以使用复杂函数，如果愿意的话）。我使用了 NUMBER(10) 而不是仅仅使用 number。由于哈希值必须是整数，因此不能有任何小数部分。然后，我在该集群中创建表以构建哈希表：

```sql
EODA@ORA12CR1> create table t_hashed
  2  cluster hash_cluster(object_id)
  3  as
  4  select OWNER, OBJECT_NAME, SUBOBJECT_NAME,
  5       cast( OBJECT_ID as number(10) ) object_id,
```

