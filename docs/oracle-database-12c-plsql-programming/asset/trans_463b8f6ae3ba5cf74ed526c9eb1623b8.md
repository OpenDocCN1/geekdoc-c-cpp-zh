

此选项并不会完全禁用对象的重做日志生成——仅针对非常特定的操作。例如，如果我使用 SELECT NOLOGGING 创建表，然后执行 INSERT INTO THAT_TABLE VALUES ( 1 )，则 INSERT 会被记录，但表创建可能不会被记录（DBA 可以在数据库或表空间级别强制记录日志）。

## INITRANS 和 MAXTRANS

段中的每个块都有一个块头。块头的一部分是事务表。事务表中会创建条目，以描述哪些事务锁定了块上的哪些行/元素。此事务表的初始大小由对象的 INITRANS 设置指定（对于表和索引，默认值为 2）。此事务表会根据需要动态增长，最大可达 MAXTRANS 个条目（前提是块上有足够的空闲空间）。每个分配的事务条目在块头中占用 23 到 24 字节的存储空间。请注意，从 Oracle 10g 开始，MAXTRANS 被忽略——所有段的 MAXTRANS 均为 255。

## 堆组织表

堆组织表在应用程序中可能有 99%（或更多）的时间被使用。当你执行 CREATE TABLE 语句时，默认获得的表类型就是堆组织表。如果你想要其他类型的表结构，需要在 CREATE 语句本身中指定。

堆是计算机科学中研究的经典数据结构。它基本上是一个大的空间、磁盘或内存区域（当然，数据库表的情况是磁盘），以看似随机的方式进行管理。数据会被放置在最合适的位置，而不是按任何特定顺序排列。许多人期望数据以插入时的相同顺序从表中返回，但使用堆时，这绝对无法保证。事实上，恰恰相反是有保证的：行将以完全不可预测的顺序返回。这很容易演示。

在此示例中，我将设置一个表，使得在我的数据库中每个块可以容纳一整行（我使用 8KB 块大小）。你不需要只有一行 per block 的情况——我只是利用这一点来演示一系列可预测的事件。以下这种行为（行没有顺序）将在所有大小的表、任何块大小的数据库中观察到：

```
EODA@ORA12CR1> create table t
  2   ( a int,
  3   b varchar2(4000) default rpad('*',4000,'*'),
  4   c varchar2(3000) default rpad('*',3000,'*')
  5   )
  6   /
Table created.
```

```
EODA@ORA12CR1> insert into t (a) values ( 1);
1 row created.
```

```
EODA@ORA12CR1> insert into t (a) values ( 2);
1 row created.
```

```
EODA@ORA12CR1> insert into t (a) values ( 3);
1 row created.
```

```
EODA@ORA12CR1> delete from t where a = 2 ;
1 row deleted.
```

```
EODA@ORA12CR1> insert into t (a) values ( 4);
1 row created.
```

```
EODA@ORA12CR1> select a from t;

A
-----
1
4
3
```

如果你想要复现此行为，请根据你的块大小调整 B 列和 C 列。例如，如果你使用 2KB 块大小，则不需要 C 列，B 列应为带有 1,500 个星号默认值的 VARCHAR2(1500)。由于此类表中的数据以堆方式管理，当空间可用时，它将被重用。

> **注意** 使用 ASSM 或 MSSM 时，你会发现行最终位于不同的位置。底层空间管理例程非常不同；在 ASSM 和 MSSM 表上执行相同的操作可能会导致不同的物理顺序。数据在逻辑上是相同的，但存储方式不同。

对表的全扫描将按遇到数据的顺序检索数据，而不是按插入顺序。这是理解数据库表的关键概念：一般来说，它们本质上是无序的数据集合。你还应该注意，我不需要使用 DELETE 来观察此效果；我可以仅使用 INSERT 达到相同结果。如果我插入一行小行，接着插入一行非常大的行（该大行无法与小行一起放在块上），然后再插入一行小行，我可能会观察到行默认按“小行、小行、大行”的顺序返回。它们不会按插入顺序检索——Oracle 会将数据放在合适的位置，而不是按日期或事务的任何顺序。

如果你的查询需要按插入顺序检索数据，则必须向表中添加一个可在检索时用于对数据排序的列。例如，该列可以是数字列，并使用递增序列（使用 Oracle SEQUENCE 对象）进行维护。然后，你可以使用对该列执行 ORDER BY 的 SELECT 来近似插入顺序。这只是一个近似，因为序列号 55 的行可能在序列号 54 的行之前提交，因此它在数据库中官方上是第一个。

你应该将堆组织表视为一个大的无序行集合。这些行将以看似随机的顺序返回，并且取决于所使用的其他选项（并行查询、不同的优化器模式等），相同的查询可能会返回不同的顺序。除非你的查询中有 ORDER BY 语句，否则永远不要依赖查询中行的顺序！

除此之外，关于堆表需要知道什么重要内容呢？嗯，Oracle 提供的 Oracle Database SQL Language Reference 手册中，CREATE TABLE 语法跨越了大约 87 页，因此有很多相关选项。选项如此之多，要掌握所有选项相当困难。仅线路图（或铁轨图）就需要 20 页来介绍。我用来查看给定表的 CREATE TABLE 语句中大多数可用选项的一个技巧是尽可能简单地创建表，例如：

```
EODA@ORA12CR1> create table t
  2  ( x int primary key,
  3    y date,
  4    z clob
  5    )
  6  /
Table created.
```

然后，使用标准提供的包 DBMS_METADATA，我查询其定义并查看详细语法：

```
EODA@ORA12CR1> select dbms_metadata.get_ddl( 'TABLE', 'T' ) from dual;

DBMS_METADATA.GET_DDL('TABLE','T')
----------------------------------
CREATE TABLE "EODA"."T"
(
  "X" NUMBER(*,0),
  "Y" DATE,
  "Z" CLOB,
  PRIMARY KEY ("X")
)
USING INDEX PCTFREE 10 INITRANS 2 MAXTRANS 255
TABLESPACE "USERS"  ENABLE
) SEGMENT CREATION DEFERRED
PCTFREE 10 PCTUSED 40 INITRANS 1 MAXTRANS 255
NOCOMPRESS LOGGING
TABLESPACE "USERS"
LOB ("Z") STORE AS SECUREFILE (
TABLESPACE "USERS"  ENABLE STORAGE IN ROW CHUNK 8192
TABLESPACE "USERS"  ENABLE DUPLICATES )
NOCACHE LOGGING  NOCOMPRESS  KEEP_DUPLICATES )
```

这个技巧的好处在于它显示了 CREATE TABLE 语句的许多选项。我只需选择数据类型等；Oracle 会为我生成详细版本。现在我可以自定义此详细版本，例如将 ENABLE STORAGE IN ROW 改为 DISABLE STORAGE IN ROW，这将禁用在带有结构化数据的行中存储 LOB 数据，导致其存储在另一个段中。我自己一直使用这个技巧来避免解读巨大的线路图。我也使用这种技术来了解在不同情况下 CREATE TABLE 语句中可用的选项。

现在你知道如何查看给定 CREATE TABLE 语句中大多数可用选项了，那么对于堆表，你需要了解哪些重要选项？在我看来，ASSM 有三个，MSSM 有五个：

- FREELIST：仅限 MSSM。每个表都在 FREELIST 上管理其在堆中分配的块。一个表可能有多个 FREELIST。如果你预计许多并发用户会对表进行大量插入，配置多个 FREELIST 可能会对性能产生重大积极影响（代价是可能增加存储）。请参阅“FREELISTS”部分中的先前讨论和示例，了解此设置可能对性能产生的影响。
- PCTFREE：ASSM 和 MSSM 均适用。在 INSERT 过程中会对块可以填充的程度进行度量。如前所示，这用于根据块当前的填充程度来控制是否可以向块添加行。此选项还用于控制后续更新引起的行迁移，并需要根据你使用表的方式进行设置。
- PCTUSED：仅限 MSSM。块必须变得多空才能再次成为插入候选项的度量。使用空间少于 PCTUSED 的块是插入新行的候选项。同样，像 PCTFREE 一样，你必须考虑如何使用表来适当设置此选项。
- INITRANS：ASSM 和 MSSM 均适用。最初分配给块的事务槽数量。如果设置得太低（默认值为 2），此选项可能会导致被许多用户访问的块出现并发问题。如果数据库块几乎已满且事务列表无法动态扩展，会话将为此块排队，因为每个并发事务都需要一个事务槽。如果你认为会对相同块进行许多并发更新，请考虑增加此值。

