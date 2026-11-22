

## 分区概述

分区利用 _分而治之_ 逻辑，便于管理非常大的表和索引。分区引入了 _分区键_ 的概念，用于根据某个范围值、特定值列表或哈希函数的值来隔离数据。如果我要对分区的优点进行某种排序，那将如下所示：

- 1. 提高数据可用性。该属性适用于所有系统类型，无论其本质是OLTP系统还是数据仓库系统。

- 2. 通过从数据库中移除大段，简化大段的管理。对100GB表执行管理操作（例如，为删除“迁移”行或在清除旧信息后重新组织表以回收表中留下的“空白”）要比对各个10GB表分区执行相同操作十次麻烦得多。此外，使用分区，我们可能能够执行清除例程而完全不留下空白，从而完全不需要重新组织！

- 3. 提高特定查询的性能。这主要有利于大型数据仓库环境，我们可以使用分区来排除大范围数据的考虑，从而完全避免访问这些数据。在事务系统中不太适用，因为我们已经在该系统中访问少量数据。

- 4. 可能通过将修改分散到许多独立分区来减少高容量OLTP系统上的争用。如果你有一个段正经历高争用，将其转换为许多段可能会产生按比例减少该争用的副作用。

让我们来看看使用分区的这些潜在优点。

## 提高可用性

提高的可用性源于每个分区的独立性。对象中单个分区的可用性（或不可用性）并不意味着对象本身不可用。优化器了解已实施的分区方案，并将相应地从查询计划中删除未引用的分区。如果大对象中单个分区不可用，且你的查询可以排除该分区的考虑，那么Oracle将成功处理查询。

为演示这种提高的可用性，我们将设置一个带有两个分区的哈希分区表，每个分区位于单独的表空间中。此示例是一个EMP表，在EMPNO列上指定分区键；EMPNO将是我们的分区键。在这种情况下，这种结构意味着对于插入到此表中的每一行，EMPNO列的值将被哈希以确定行将被放置的分区（因此也是表空间）。首先，我们创建两个表空间（P1和P2），然后创建一个带有两个分区（PART_1和PART_2）的分区表，每个表空间中有一个分区。

```
EODA@ORA12CR1> create tablespace p1 datafile size 1m autoextend on next 1m;
Tablespace created.
EODA@ORA12CR1> create tablespace p2 datafile size 1m autoextend on next 1m;
Tablespace created.
EODA@ORA12CR1> CREATE TABLE emp
2  ( empno int,
3  ename varchar2(20)
4  )
5  PARTITION BY HASH (empno)
6   ( partition part_1 tablespace p1,
7   partition part_2 tablespace p2
8   )
9   /
Table created.
```

> **注意** 本示例中的表空间使用Oracle托管文件，初始化参数
> DB_CREATE_FILE_DEST设置为 /u01/dbfiles/ORA12CR1。

接下来，我们将一些数据插入EMP表，然后使用分区扩展表名检查每个分区的内容：

```
EODA@ORA12CR1> insert into emp select empno, ename from scott.emp;
14 rows created.
EODA@ORA12CR1> select * from emp partition(part_1);
```

| 雇员编号 | 雇员姓名 |
|-------|-------|
| 7369 | SMITH |
| 7499 | ALLEN |
| 7654 | MARTIN |
| 7698 | BLAKE |
| 7782 | CLARK |
| 7839 | KING |
| 7876 | ADAMS |
| 7934 | MILLER |

已选中8行。

```
EODA@ORA12CR1> select * from emp partition(part_2);
```

| 雇员编号 | 雇员姓名 |
|-------|-------|
| 7521 | WARD |
| 7566 | JONES |
| 7788 | SCOTT |
| 7844 | TURNER |
| 7900 | JAMES |
| 7902 | FORD |

已选中6行。

应当注意，数据的分配有些随机。这里是有意为之。使用哈希分区，我们要求Oracle随机（但希望均匀地）将我们的数据分布到许多分区中。我们无法控制数据进入哪个分区；Oracle基于对哈希键值本身进行哈希来决定这一点。稍后，当我们查看范围分区和列表分区时，我们将看到如何控制哪些分区接收哪些数据。

现在，我们将其中一个表空间脱机（例如，模拟磁盘故障），从而使该分区中的数据不可用：

```
EODA@ORA12CR1> alter tablespace p1 offline;
Tablespace altered.
```

接下来，我们运行一个访问每个分区的查询，发现该查询失败：

```
EODA@ORA12CR1> select * from emp;
select * from emp
*
ERROR at line 1:
ORA-00376: file 9 cannot be read at this time
ORA-01110: data file 9: '/u01/dbfiles/ORA12CR1/datafile/o1_mf_p1_9gck8ndv_.dbf'
```

但是，不访问脱机表空间的查询将正常工作；Oracle将排除脱机分区的考虑。我在此特定示例中使用绑定变量，只是为了演示：尽管Oracle在查询优化时不知道将访问哪个分区，但它仍然能够在运行时执行此排除：

```
EODA@ORA12CR1> variable n number
EODA@ORA12CR1> exec :n := 7844;
PL/SQL procedure successfully completed.
EODA@ORA12CR1> select * from emp where empno = :n;
```

| EMPNO | ENAME |
| --- | --- |
| 7844 | TURNER |

总之，当优化器能够从计划中消除分区时，它会这样做。这一事实提高了在查询中使用分区键的应用程序的可用性。

分区还通过减少停机时间来提高可用性。例如，如果你有一个100GB的表，并且将其分区为50GB的分区，那么你可以更快地从错误中恢复。如果其中一个2GB分区损坏，恢复时间现在是恢复和恢复2GB分区所需的时间，而不是100GB表。因此，可用性以两种方式提高：

- 优化器的分区消除意味着许多用户可能甚至不会注意到某些数据不可用。
- 在发生错误时，由于所需的恢复工作量大幅减少，停机时间会降低。

## 减少管理负担

管理负担的减轻源于这样一个事实：对小对象执行操作本质上比对大对象执行相同操作更容易、更快且资源消耗更少。

例如，假设你的数据库中有一个10GB的索引。如果你需要重建此索引且它未分区，那么你将不得不将整个10GB索引作为一个工作单元重建。虽然你可以在线重建索引，但完全重建整个10GB索引需要大量资源。你需要在其他地方至少有10GB的空闲存储来保存两个索引的副本，你需要一个临时事务日志表来记录在重建索引期间对基表所做的更改，等等。

另一方面，如果索引本身已分区为十个1GB分区，那么你可以逐个单独重建每个索引分区。现在你只需要先前所需空闲空间的10%。同样，单个索引重建将快得多（可能快十倍），因此在在线索引重建期间需要合并到新索引中的事务性更改要少得多，等等。

此外，考虑在完成重建10GB索引之前发生系统或软件故障时会发生什么。整个努力将付诸东流。通过分解问题并将索引分区为1GB分区，最多你将损失重建索引所需总工作量的10%。

最后但同样重要的是，你可能只需要重建总聚合索引的10%——例如，只有“最新”数据（活动数据）受此重组影响，而所有“较旧”数据（相对静态）均不受影响。

另一个示例是，你发现表中50%的行是“迁移”行（有关迁移行的详细信息见第10章），并且你想修复此问题。拥有分区表将有助于该操作。要“修复”迁移行，你通常需要重建对象——在此例中，是一个表。如果你有一个100GB的表，你将需要使用ALTER TABLE MOVE以串行方式在一个非常大的块中执行此操作。另一方面，如果你有25个分区，每个大小为4GB，那么你可以逐个重建每个分区。或者，如果你在非工作时间进行此操作且拥有充足资源，你甚至可以在单独的会话中并行执行ALTER TABLE MOVE语句，从而可能缩短整个操作所需的时间。几乎你可以对非分区对象执行的所有操作，都可以对分区对象的单个分区执行。你甚至可能发现你的迁移行集中在分区的一个很小的子集中，因此你可以重建一两个分区而不是整个表。

表13-2是一个快速示例，演示了重建具有许多迁移行的表。BIG_TABLE1和BIG_TABLE2都是BIG_TABLE的10,000,000行实例的快速示例（有关BIG_TABLE创建脚本，请参见书开头的“设置你的环境”）。BIG_TABLE1是常规非分区表，而BIG_TABLE2是八个分区的哈希分区表（我们将在后续部分详细介绍哈希分区；只需说它将数据相当均匀地分布到八个分区中）。此示例创建两个表空间，然后创建两个表：

```
EODA@ORA12CR1> create tablespace big1 datafile size 1200m;
Tablespace created.
EODA@ORA12CR1> create tablespace big2 datafile size 1200m;
Tablespace created.
EODA@ORA12CR1> create table big_table1
 2 ( ID, OWNER, OBJECT_NAME, SUBOBJECT_NAME,
 3 OBJECT_ID, DATA_OBJECT_ID,
 4 OBJECT_TYPE, CREATED, LAST_DDL_TIME,
 5 TIMESTAMP, STATUS, TEMPORARY,
 6 GENERATED, SECONDARY )
 7 tablespace big1
 8 as
 9 select ID, OWNER, OBJECT_NAME, SUBOBJECT_NAME,
 10 OBJECT_ID, DATA_OBJECT_ID,
 11 OBJECT_TYPE, CREATED, LAST_DDL_TIME,
 12 TIMESTAMP, STATUS, TEMPORARY,
 13 GENERATED, SECONDARY
 14 from big_table;
Table created.
```

