
TO_CHAR(RANGE_KEY_COLUMN,'DD-
15-dec-2013 00:00:00
31-dec-2013 23:59:59

EODA@ORA12CR1> select to_char(range_key_column,'dd-mon-yyyy hh24:mi:ss')
  2  from range_example partition (part_2);

TO_CHAR(RANGE_KEY_COLUMN,'DD-
01-jan-2014 00:00:00
31-dec-2014 23:59:59

你可能会好奇，如果插入的日期超出了上限会发生什么。答案是 Oracle 会报错：

```
EODA@ORA12CR1> insert into range_example
  2  ( range_key_column, data )
  3  values
  4  ( to_date( '01-jan-2015 00:00:00',
  5           'dd-mon-yyyy hh24:mi:ss' ),
  6           'application data...' );
  7  insert into range_example *
  8  *
```

ERROR at line 1:
ORA-14400: inserted partition key does not map to any partition

面对上述情况，有两种方法——一种是使用稍后将介绍的 Interval 分区，另一种是使用兜底分区，我们现在来演示一下。假设你想像我们这样将 2013 年和 2014 年的日期分别放入独立的分区，但希望所有其他日期都进入第三个分区。使用范围分区，可以通过 MAXVALUE 子句实现，如下所示：

```
EODA@ORA12CR1> CREATE TABLE range_example
  2  ( range_key_column date,
  3  data varchar2(20)
  4  )
  5  PARTITION BY RANGE (range_key_column)
  6  ( PARTITION part_1 VALUES LESS THAN
  7  (to_date('01/01/2014', 'dd/mm/yyyy')),
  8  PARTITION part_2 VALUES LESS THAN
  9  (to_date('01/01/2015', 'dd/mm/yyyy')),
  10 PARTITION part_3 VALUES LESS THAN
  11 (MAXVALUE)
  12 )
  13 /
```

表已创建。

现在，当你向该表插入一行时，它会进入三个分区中的一个——不会有行被拒绝，因为分区 PART_3 可以接受任何不进入 PART_1 或 PART_2 的 RANGE_KEY_COLUMN 值（即使 RANGE_KEY_COLUMN 为 null，也会被插入到这个新分区中）。

## 哈希分区

对表进行哈希分区时，Oracle 会对分区键应用哈希函数，以确定数据应放入 N 个分区中的哪一个。Oracle 建议 N 应为 2 的幂（2、4、8、16 等等），以实现最佳的整体分布，我们稍后将看到，这绝对是好建议。

### 哈希分区的工作原理

哈希分区旨在将数据良好地分布到多个不同的设备（磁盘）上，或者只是将数据隔离到更易于管理的块中。为表选择的哈希键应该是唯一的列或列集，或者至少应尽可能多地包含不同的值，以便在分区之间良好地分布行。如果你选择一个只有四个值的列，并且使用两个分区，那么所有行很容易最终都哈希到同一个分区，这也就违背了分区的初衷！

在此示例中，我们将创建一个包含两个分区的哈希表。我们将使用名为 HASH_KEY_COLUMN 的列作为分区键。Oracle 将获取该列中的值，并通过对该值进行哈希来确定该行将存储在哪个分区中：

```
EODA@ORA12CR1> CREATE TABLE hash_example
2   ( hash_key_column date,
3     data            varchar2(20)
4   )
5   PARTITION BY HASH (hash_key_column)
6   ( partition part_1 tablespace p1,
7     partition part_2 tablespace p2
8   )
9   /
```

表已创建。

图 13-2 显示，Oracle 将检查 HASH_KEY_COLUMN 中的值，对其进行哈希，并确定给定行将出现在两个分区中的哪一个。

```
EODA@ORA12CR1> insert into hash_example
 2 ( hash_key_column, data )
 3 values
 4 ( to_date( '25-jun-2014' ),
 5 'application data...' );
 1 row created.

EODA@ORA12CR1> insert into hash_example
 2 ( hash_key_column, data )
 3 values
 4 ( to_date( '27-feb-2015' ),
 5 'application data...' );
 1 row created.
```

![](img/2b8389b81912e22221587e2bf29b93f3_600_0.png)

图 13-2. 哈希分区插入示例

如前所述，哈希分区无法控制行最终进入哪个分区。Oracle 应用哈希函数，哈希结果决定行的去向。出于任何原因，如果你希望特定行进入分区 PART_1，你不应该——事实上，你不能——使用哈希分区。行将进入哈希函数指定的任何分区。如果你更改哈希分区的数量，数据将在所有分区之间重新分布（向哈希分区表添加或删除分区会导致所有数据被重写，因为每行现在可能属于不同的分区）。

哈希分区在处理大型表时最有用，例如“降低管理负担”部分中所示的表，你希望采用分而治之的方式处理它。与其管理一个大表，不如管理 8 个或 16 个较小的表。哈希分区还可以在一定程度上提高可用性，如“提高可用性”部分所示；单个哈希分区暂时丢失仍允许访问其余所有分区。一些用户可能会受到影响，但很可能许多用户不会。此外，恢复单位现在要小得多。你不需要恢复和恢复一个单一的大表，只需恢复该表的一部分即可。最后，哈希分区在高更新争用环境中也很有用，如“OLTP 系统中的降低争用”部分所述。与其有一个热点段，不如将一个段哈希分区为 16 个片段，每个片段现在都在接收修改。

### 使用二的幂进行哈希分区

我之前提到过，分区数量应该是 2 的幂。这一点很容易观察到是正确的。

为了演示，我们将设置一个存储过程，以自动创建带有 N 个分区（N 将是一个参数）的哈希分区表。该过程将构建一个动态查询来检索各分区的行数，然后显示各分区的计数和按分区划分的简单直方图。最后，它将打开此查询并让我们查看结果。该过程从哈希表创建开始。我们将使用一个名为 T 的表：

```
EODA@ORA12CR1> create or replace
2  procedure hash_proc
3    ( p_hash in number,
4      p_cursor out sys_refcursor )
5  authid current_user
6  as
7    l_text     long;
8    l_template long :=
9    'select $POSS$ or , ''p$POSS.'' pname, count(*) cnt ' ||
10           'from T partition ( $PNAME$ ) union all ';
11
12  table_or_view_does_not_exist exception;
13  pragma exception_init( table_or_view_does_not_exist, -942 );
14  begin
15    begin
16      execute immediate ' drop table t';
17    exception when table_or_view_does_not_exist
18      then null;
19    end;
20    execute immediate '
21    CREATE TABLE t ( id )
22    partition by hash(id)
23    partitions ' || p_hash || '
24    as
25    select rownum
26    from all_objects';
```

接下来，我们将动态构建一个查询来检索各分区的行数。它使用之前定义的模板查询来实现这一点。对于每个分区，我们将使用分区扩展表名收集计数，并将所有计数合并在一起：

```
28  for x in ( select partition_name pname,
29             PARTITION_POSITION pos
30             from user_tab_partitions
31             where table_name = 'T'
32             order by partition_position )
33  loop
34    l_text := l_text ||
35    replace(
36    replace(l_template,
37    '$POSS$', x.pos),
38    '$PNAME$', x.pname );
39  end loop;
```

现在，我们将使用该查询并选出分区位置（PNAME）和该分区中的行数（CNT）。使用 RPAD，我们将构建一个相当简单但有效的直方图：

```
41      open p_cursor for
42          'select pname, cnt,
43          substr(rpad(''***',30*round( cnt/max(cnt)over(),2),''*''),1,30) hg
44          from ( ' || substr( l_text, 1, length(l_text)-11 ) || ' )
45          order by oc';
46
47      end;
48      /
```

过程已创建。

如果我们使用输入 4（即四个哈希分区）运行此过程，预期会看到类似于以下内容的输出：

```
EODA@ORA12CR1> variable x refcursor
EODA@ORA12CR1> set autoprint on
EODA@ORA12CR1> exec hash_proc( 4, :x );
PL/SQL procedure successfully completed.

PN            CNT HG
----------------------------------------
p1            12141 ********************
p2            12178 ********************
p3            12417 ********************
p4            12105 ********************
```

所显示的简单直方图表明，数据在四个分区之间分布良好且均匀。每个分区中的行数接近相同。但是，如果我们将四个哈希分区改为五个，将看到以下内容：

```
EODA@ORA12CR1> exec hash_proc ( 5, :x );
PL/SQL procedure successfully completed.
```

| PN | CNT | HG |
|---|---|---|
| p1 | 6102 | *********** |
| p2 | 12180 | ******************** |
| p3 | 12419 | ********************* |
| p4 | 12106 | ******************** |
| p5 | 6040 | *********** |

