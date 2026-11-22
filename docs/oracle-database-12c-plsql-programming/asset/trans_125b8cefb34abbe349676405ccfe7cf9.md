
为了总结这个示例，让我们看看当我们对 DISORGANIZED 表进行全表扫描时会发生什么：

```
select * from disorganized where x between 20000 and 30000
```

```
call     count       cpu    elapsed       disk      query    current        rows
------- ------  -------- ---------- ---------- ---------- ----------  ----------
Parse        1      0.00       0.00          0          0          0           0
Execute      1      0.00       0.00          0          0          0           0
Fetch      668      0.01       0.03          0       1858          0       10001
------- ------  -------- ---------- ---------- ---------- ----------  ----------
total      670      0.01       0.03          0       1858          0       10001

.......

Rows (1st) Rows (avg) Rows (max)  Row Source Operation
---------- -------- ----------  --------------------------------------------------
    10001    10001    10001  TABLE ACCESS FULL DISORGANIZED (cr=1858 pr=0 pw=0....
```

因此，在这种情况下，由于数据在磁盘上的物理存储方式，全表扫描非常合适。那么为什么优化器一开始就没有对这个查询进行全表扫描呢？嗯，如果任其自行设计，它本来会这样做，但在针对 DISORGANIZED 的第一个示例查询中，我故意对查询加了提示，并告诉优化器构建一个使用索引的执行计划。在第二种情况下，我让优化器选择最佳的整体执行计划。

## 聚集因子

接下来，让我们看看 Oracle 将使用的一些信息。我们将特别查看 USER_INDEXES 视图中 CLUSTERING_FACTOR 列。Oracle 数据库参考手册告诉我们，该列具有以下含义：

指示基于索引值的表中行的有序程度：

- 如果该值接近块的数量，则表的排序非常好。在这种情况下，单个叶块中的索引条目倾向于指向同一数据块中的行。
- 如果该值接近行的数量，则表的排序非常随机。在这种情况下，同一叶块中的索引条目不太可能指向同一数据块中的行。

我们也可以将聚集因子视为一个数字，它表示通过索引读取整个表时将对表执行的逻辑 I/O 次数。也就是说，CLUSTERING_FACTOR 指示表相对于索引本身的有序程度，当我们查看这些索引时，我们发现如下内容：

```
EODA@ORA12CR1> select a.index_name,
   2       b.num_rows,
   3       b.blocks,
   4       a.clustering_factor
   5  from user_indexes a, user_tables b
   6  where index_name in ( 'COLOCATED_PK', 'DISORGANIZED_PK' )
   7  and   a.table_name = b.table_name
   8  /
```

| 索引名称 | 行数 | 块数 | 聚集因子 |
|------------|----------|--------|-------------------|
| COLOCATED_PK | 1000000 | 1252 | 1190 |
| DISORGANIZED_PK | 1000000 | 1219 | 99929 |

注意：本节示例中我使用了 ASSM 管理的表空间，这解释了为什么 COLOCATED 表的聚集因子小于表中的块数量。即将出现的 COLOCATED 表中高水位线（HWM）下有一些未格式化的块不包含数据，还有 ASSM 本身用于管理空间的块，我们在索引范围扫描中永远不会读取这些块。第 10 章详细解释了 HWM 和 ASSM。

因此数据库在说，“如果我们通过索引 COLOCATED_PK 从头到尾读取 COLOCATED 表中的每一行，我们将执行 1,190 次 I/O。但是，如果对 DISORGANIZED 做同样的操作，我们将对表执行 99,929 次 I/O。”巨大差异的原因是，Oracle 在索引结构中进行范围扫描时，如果发现索引中的下一行与前一行位于同一数据库块上，它就不会执行另一次 I/O 从缓冲区缓存中获取表块。它已经有一个句柄，直接使用即可。但是，如果下一行不在同一块上，它将释放该块，并执行另一次 I/O 到缓冲区缓存以检索要处理的下一个块。因此，当我们范围扫描 COLOCATED PK 索引时，会发现下一行几乎总是与前一行在同一块上。DISORGANIZED_PK 索引会发现情况正好相反。事实上，我们可以看到这个度量非常准确。如果我们提示优化器使用索引全扫描来读取整个表，并仅计算非空 Y 值的数量，我们可以看到通过索引读取整个表将需要多少次 I/O：

```
select count(*) from
(select /*+ INDEX(COLLOCATED COLOCATED_PK) */ * from colocated)
```

```
call     count       cpu    elapsed       disk      query    current        rows
------- ------  -------- ---------- ---------- ---------- ----------  ----------
Parse        1      0.00       0.00          0          0          0           0
Execute      1      0.00       0.00          0          0          0           0
Fetch        2      0.03       0.03          0       1399          0           1
------- ------  -------- ---------- ---------- ---------- ----------  ----------
total        4      0.03       0.03          0       1399          0           1

...

Rows (1st) Rows (avg) Rows (max)  Row Source Operation
---------- ---------- ----------  ---------------------------------------------------
         1          1          1  SORT AGGREGATE (cr=1399 pr=0 pw=0 time=34740 us)
   100000      100000      100000   TABLE ACCESS BY INDEX ROWID BATCHED
COLLOCATED (cr=1399 pr=0 pw=0 time=90620 us cost=1400 size=76000000...
   100000      100000      100000   INDEX FULL SCAN COLOCATED_PK (cr=209 pr=0 pw=0 ...
********************************************************************************
```

```
select count(*) from
(select /*+ INDEX(DISORGANIZED DISORGANIZED_PK) */ * from disorganized)
```

```
call     count       cpu    elapsed       disk      query    current        rows
------- ------  -------- ---------- ---------- ---------- ----------  ----------
Parse        1      0.00       0.00          0          0          0           0
Execute      1      0.00       0.00          0          0          0           0
Fetch        2      0.11       0.11          0     100138          0           1
------- ------  -------- ---------- ---------- ---------- ----------  ----------
total        4      0.11       0.11          0     100138          0           1

...

| Rows (1st) | Rows (avg) | Rows (max) | Row Source Operation |
| :--- | :--- | :--- | :--- |
| 1 | 1 | 1 | SORT AGGREGATE (cr=100138 pr=0 pw=0 time=111897 us) |
| 10000 | 10000 | 10000 | TABLE ACCESS BY INDEX ROWID BATCHED DISORGANIZED (cr=100138 pr=0 pw=0 time=203332 us cost=100158 size=760000 card=100000) |
| 100000 | 100000 | 100000 | INDEX FULL SCAN DISORGANIZED_PK (cr=209 pr=0 pw=0... |
```

在两种情况下，索引都需要执行 209 次逻辑 I/O（行源操作行中的 cr=209）。如果从总一致读取中减去 209 并仅测量对表的 I/O 次数，您会发现它们与各自索引的聚集因子相同。COLOCATED_PK 是“表排序良好”的经典示例，而 DISORGANIZED_PK 是“看看这对优化器现在有何影响”的经典示例。如果我们尝试检索 25,000 行，Oracle 现在会对两个查询都选择全表扫描（通过索引检索 25% 的行不是最优计划，即使对于排序非常好的表也是如此）。但是，如果我们降到 10%（请记住，10% 不是阈值——它只是小于 25% 的一个数字，在此情况下导致发生了索引范围扫描）的表数据：

```
EODA@ORA12CR1> select autotrace traceonly explain
EODA@ORA12CR1> select * from colocated where x between 20000 and 30000;
```

### 执行计划

计划哈希值：2792740192

| ID | 操作 | 名称 | 行数 | 字节数 | 成本 ... |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | SELECT STATEMENT | | 10002 | 791K | 142 ... |
| 1 | TABLE ACCESS BY INDEX ROWID BATCHED | COLOCATED | 10002 | 791K | 142 ... |
| * 2 | INDEX RANGE SCAN | COLOCATED_PK | 10002 | | 22 ... |

### 谓词信息（按操作 ID 标识）：

2 - access("X">=20000 AND "X"<=30000)

```
EODA@ORA12CR1> select * from disorganized where x between 20000 and 30000;
```

### 执行计划

计划哈希值：2727546897

| ID | 操作 | 名称 | 行数 | 字节数 | 成本 (%CPU) | 时间 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | SELECT STATEMENT | | 10002 | 791K | 333 | (1) | 00:00:01 |
| * 1 | TABLE ACCESS FULL | DISORGANIZED | 10002 | 791K | 333 | (1) | 00:00:01 |
