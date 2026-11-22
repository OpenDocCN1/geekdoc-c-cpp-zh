

在我的四 CPU 系统中，这些 CREATE TABLE 语句由八个并行执行服务器和一个协调器执行。我通过在这些语句运行时查询与并行执行相关的动态性能视图 V$PX_SESSION 之一来验证这一点：

```
EODA@ORA12CR1> select sid, serial#, qcsid, qcserial#, degree from v$px_session;
```

| SID | SERIAL# | QCSID | QCSERIAL# | DEGREE |
|---|---|---|---|---|
| 375 | 1275 | 243 | 1697 | 8 |
| 18 | 3145 | 243 | 1697 | 8 |
| 135 | 3405 | 243 | 1697 | 8 |
| 244 | 3065 | 243 | 1697 | 8 |
| 376 | 177 | 243 | 1697 | 8 |
| 5 | 875 | 243 | 1697 | 8 |
| 134 | 2829 | 243 | 1697 | 8 |
| 249 | 467 | 243 | 1697 | 8 |
| 243 | 1697 | 243 | 1697 | 8 |

已选取 9 行。

注意 在创建 UNIFORM_TEST 和 AUTOALLOCATE_TEST 表时，我们只是在每个表上指定了“parallel”，由 Oracle 选择并行度。在这种情况下，我是该机器的唯一用户（所有资源均可用），Oracle 根据 CPU 数量（四个）和 PARALLEL_THREADS_PER_CPU 参数设置（默认值为 2）将其默认设置为 8。

SID 和 SERIAL# 是并行执行会话的标识符，而 QCSID 和 QCSERIAL# 是并行执行会话的查询协调器的标识符。因此，在运行八个并行执行会话时，我们希望查看空间使用情况。对 USER_SEGMENTS 进行快速查询可以很好地了解：

```
EODA@ORA12CR1> select segment_name, blocks, extents 2 from user_segments 3 where segment_name in ( 'UNIFORM_TEST', 'AUTOALLOCATE_TEST' );
```

| SEGMENT_NAME | BLOCKS | EXTENTS |
|---|---|---|
| AUTOALLOCATE_TEST | 153696 | 131 |
| UNIFORM_TEST | 166400 | 13 |

由于我们使用的是 8KB 块大小，这显示出大约 100MB 的差异；从比例角度来看，就已分配空间而言，AUTOALLOCATE_TEST 大约是 UNIFORM_TEST 大小的 92%。实际使用空间结果如下：

```
EODA@ORA12CR1> exec show_space('UNIFORM_TEST');
```

```
Unformatted Blocks .................................... 0
FS1 Blocks (0-25) ..................................... 0
FS2 Blocks (25-50) .................................... 0
FS3 Blocks (50-75) .................................... 0
FS4 Blocks (75-100) ................................... 12,782
Full Blocks . . . . . . . . . . . . . . 153,076
Total Blocks. . . . . . . . . . . . . . 166,400
Total Bytes. . . . . . . . . . . . . . 1,363,148,800
Total MBytes. . . . . . . . . . . . . . 1,300
Unused Blocks. . . . . . . . . . . . . . 0
Unused Bytes. . . . . . . . . . . . . . 0
Last Used Ext FileId. . . . . . . . . . 5
Last Used Ext BlockId. . . . . . . . . 153,728
Last Used Block. . . . . . . . . . . . 12,800
PL/SQL procedure successfully completed.
```

```
EODA@ORA12CR1> exec show_space('AUTOALLOCATE_TEST');
Unformatted Blocks . . . . . . . . . . . . 0
FS1 Blocks (0-25) . . . . . . . . . . . . 0
FS2 Blocks (25-50) . . . . . . . . . . . . 0
FS3 Blocks (50-75) . . . . . . . . . . . . 0
FS4 Blocks (75-100). . . . . . . . . . . . 0
Full Blocks . . . . . . . . . . . . . . 153,076
Total Blocks. . . . . . . . . . . . . . 153,696
Total Bytes. . . . . . . . . . . . . . 1,259,077,632
Total MBytes. . . . . . . . . . . . . . 1,200
Unused Blocks. . . . . . . . . . . . . . 0
Unused Bytes. . . . . . . . . . . . . . 0
Last Used Ext FileId. . . . . . . . . . 6
Last Used Ext BlockId. . . . . . . . . 147,584
Last Used Block. . . . . . . . . . . . 6,240
PL/SQL procedure successfully completed.
```

> **注意** SHOW_SPACE 过程在本书开头的“设置环境”部分中有描述。

请注意，自动分配表显示的已用空间为 1,200MB，而统一区表显示为 1,300MB。这完全是由于未进行区裁剪所致。如果我们查看 UNIFORM_TEST，可以清楚地看到这一点：

```
EODA@ORA12CR1> select segment_name, extent_id, blocks
2 from user_extents where segment_name = 'UNIFORM_TEST';
```

| SEGMENT_NAME | EXTENT_ID | BLOCKS |
| :--- | :--- | :--- |
| UNIFORM_TEST | 0 | 12800 |
| UNIFORM_TEST | 1 | 12800 |
| UNIFORM_TEST | 2 | 12800 |
| UNIFORM_TEST | 3 | 12800 |
| UNIFORM_TEST | 4 | 12800 |
| UNIFORM_TEST | 5 | 12800 |
| UNIFORM_TEST | 6 | 12800 |
| UNIFORM_TEST | 7 | 12800 |
| UNIFORM_TEST | 8 | 12800 |
| UNIFORM_TEST | 9 | 12800 |
| UNIFORM_TEST | 10 | 12800 |
| UNIFORM_TEST | 11 | 12800 |
| UNIFORM_TEST | 12 | 12800 |

已选取 13 行。

每个区的大小为 100MB。现在，列出分配给 AUTOALLOCATE_TEST 表空间的所有 131 个区将是浪费纸张，因此让我们汇总查看它们：

```
EODA@ORA12CR1> select segment_name, blocks, count(*)
  2  from user_extents
  3  where segment_name = 'AUTOALLOCATE_TEST'
  4  group by segment_name, blocks
  5  order by blocks;
```

| SEGMENT_NAME | BLOCKS | COUNT(*) |
| --- | --- | --- |
| AUTOALLOCATE_TEST | 1024 | 128 |
| AUTOALLOCATE_TEST | 6240 | 1 |
| AUTOALLOCATE_TEST | 8192 | 2 |

这通常符合本地管理表空间与 AUTOALLOCATE 分配空间的观察结果（前一查询的结果将取决于数据量和 Oracle 版本）。例如 1,024 和 8,192 块区等值是正常的；在使用 AUTOALLOCATE 时，我们会始终观察到它们。然而，其余的则不正常；我们通常不会观察到它们。它们是由于区裁剪所致。一些并行执行服务器完成了其加载部分——它们取了最后的 64MB（8,192 块）区并进行了裁剪，留下了一小块剩余空间。当另一个并行执行会话需要空间时，可以使用这块剩余空间。同样，当这些其他并行执行会话完成其自身负载的处理时，它们会裁剪其最后一个区并留下剩余空间碎片。

那么，您应该使用哪种方法呢？如果您的目标是尽可能频繁地进行并行直接路径加载，我建议将 AUTOALLOCATE 作为区管理策略。像这样的并行直接路径操作不会使用对象高水位线（HWM）下方的空间——即空闲列表上的空间。因此，除非您也向这些表执行一些常规路径插入，否则 UNIFORM 分配将永久拥有永远不会使用的额外空闲空间。除非您能将本地管理表空间的 UNIFORM 区大小设置得小得多，否则您会随着时间的推移看到我所谓的过度浪费，并且请记住，这些空间与段相关联，并将包含在表的全表扫描中。

为了演示这一点，让我们使用相同的输入向这些现有表执行另一次并行直接路径加载：

```
EODA@ORA12CR1> alter session enable parallel dml;
Session altered.
```

```
EODA@ORA12CR1> insert /*+ append */ into UNIFORM_TEST
  2  select * from big_table_et;
10000000 rows created.
```

```
EODA@ORA12CR1> insert /*+ append */ into AUTOALLOCATE_TEST
  2  select * from big_table_et;
10000000 rows created.
```

```
EODA@ORA12CR1> commit;
Commit complete.
```

如果我们比较该操作后两个表的空间利用率，如下所示，可以看到，随着使用并行直接路径操作向 UNIFORM_TEST 表加载越来越多数据，空间利用率会随时间变差：

```
EODA@ORA12CR1> exec show_space( 'UNIFORM_TEST' );
Unformatted Blocks .................................................................... 0
FS1 Blocks (0-25) ....................................................................... 0
FS2 Blocks (25-50) ...................................................................... 0
FS3 Blocks (50-75) ...................................................................... 0
FS4 Blocks (75-100) ................................................................... 25,564
Full Blocks............................................................................... 306,152
Total Blocks............................................................................. 332,800
Total Bytes.............................................................................. 2,726,297,600
Total MBytes............................................................................. 2,600
Unused Blocks............................................................................ 0
Unused Bytes............................................................................. 0
Last Used Ext FileId..................................................................... 5
Last Used Ext BlkId...................................................................... 320,128
Last Used Block.......................................................................... 12,800
PL/SQL procedure successfully completed.
```

```
EODA@ORA12CR1> exec show_space( 'AUTOALLOCATE_TEST' );
Unformatted Blocks .................................................................... 0
FS1 Blocks (0-25) ....................................................................... 0
FS2 Blocks (25-50) ...................................................................... 0
FS3 Blocks (50-75) ...................................................................... 0
FS4 Blocks (75-100) ................................................................... 0
Full Blocks............................................................................... 306,152
Total Blocks............................................................................. 307,392
Total Bytes.............................................................................. 2,518,155,264
Total MBytes............................................................................. 2,401
Unused Blocks............................................................................ 0
Unused Bytes............................................................................. 0
Last Used Ext FileId..................................................................... 6
Last Used Ext BlkId...................................................................... 301,312
Last Used Block.......................................................................... 6,240
PL/SQL procedure successfully completed.
```

我们希望使用显著更小的统一区大小或使用 AUTOALLOCATE 子句。AUTOALLOCATE 子句随着时间的推移可能会生成更多区，但由于发生区裁剪，其空间利用率更优。

> 注意 我在本章前面曾指出，执行前面的并行示例时，您的结果可能会有所不同。值得再次强调这一点：您的结果将取决于 Oracle 版本、使用的并行度以及加载的数据量。本节中的前面输出是在使用 Oracle 12c Release 1 且在 4 CPU 机器上使用默认并行度的情况下生成的。

