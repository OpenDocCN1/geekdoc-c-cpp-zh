

乍一看这听起来没问题，但在数据仓库环境中，大量加载后可能会导致空间浪费。假设你要加载 1,010MB 的数据（约 1GB），并且使用的是带有 100MB 区段的表空间。你决定使用十个并行执行服务器来加载这些数据。每个服务器都会先分配自己的 100MB 区段（总共十个）并将其填满。由于每个服务器都有 101MB 的数据需要加载，它们会填满第一个区段，然后继续分配另一个 100MB 区段，但只使用其中的 1MB。现在你有 20 个区段（10 个已填满，10 个各包含 1MB），剩余的 990MB 是“已分配但未使用”的空间。下次加载更多数据时可以使用这部分空间，但目前你有 990MB 的死空间。这就是区段修剪的用武之地。Oracle 会尝试获取每个并行执行服务器的最后一个区段，并将其修剪回尽可能小的大小。

## 区段修剪与字典管理的表空间

如果你使用的是旧式的字典管理表空间，Oracle 将能够将每个仅包含 1MB 数据的 100MB 区段转换为 1MB 区段。不幸的是，在字典管理表空间中，这往往会留下十个不相邻的 99MB 空闲区段，由于你的分配方案是针对 100MB 区段的，这 990MB 的空间将不太有用！下一次 100MB 的分配可能 _无法_ 使用现有空间，因为它将是 99MB 的空闲空间，接着是 1MB 的已分配空间，然后是 99MB 的空闲空间，依此类推。本书不再进一步回顾字典管理方法。

## 区段修剪与本地管理的表空间

进入本地管理表空间。主要有两种类型：UNIFORM SIZE，即表空间中的每个区段始终严格相同大小；以及 AUTOALLOCATE，即 Oracle 使用内部算法决定每个区段应有多大。这两种方法都很好地解决了 99MB 的 _空闲空间_ / 后跟 1MB 的 _已用空间_ / 后跟 99MB 的 _空闲空间_ 问题。然而，它们各自的解决方式截然不同。UNIFORM SIZE 方法完全不考虑区段修剪。当你使用 UNIFORM SIZE 时，Oracle 无法管理区段。所有区段都将是该单一大小——既不会更小也不会更大。另一方面，AUTOALLOCATE 区段确实支持修剪，但方式是智能的。它们使用几种特定大小的区段，并有能力使用不同大小的空间——也就是说，该算法允许随着时间的推移使用表空间中的所有空闲空间。与字典管理表空间不同，在字典管理表空间中，如果你请求 100MB 区段，而 Oracle 只能找到 99MB 的空闲区段，它会拒绝该请求（差一点点就成功了），而使用 AUTOALLOCATE 区段的本地管理表空间可以更灵活。它可能会减少正在请求的大小，以尝试使用所有空闲空间。

现在让我们来看看两种本地管理表空间方法之间的区别。为此，我们需要一个实际示例来操作。我们将设置一个外部表，它能够用于并行直接路径加载场景，这是我们经常做的事情。即使你仍在使用 SQL*Loader 进行并行直接路径加载数据，本节也完全适用——你只需手动编写脚本来实际加载数据。因此，为了研究区段修剪，我们需要设置示例加载，然后在不同条件下执行加载并检查结果。

## 为本地管理表空间进行设置

要开始，我们需要一个外部表。我多次发现，我有一个来自 SQL*Loader 的旧控制文件，以前用来加载数据，例如如下所示：

```
LOAD DATA
INFILE '/tmp/big_table.dat'
INTO TABLE big_big_table
REPLACE
FIELDS TERMINATED BY '|'
( id ,owner ,object_name ,subobject_name ,object_id
,data object_id ,object_type ,created ,last_ddl_time
,timestamp ,status ,temporary ,generated ,secondary
,namespace ,edition_name
)
```

我们可以使用 SQL*Loader 本身轻松将其转换为外部表定义：

```
$ sqlldr eoda/foo big_table.ctl external_table=generate_only
SQL*Loader: Release 12.1.0.1.0 - Production on Mon Feb 17 14:39:21 2014
Copyright (c) 1982, 2013, Oracle and/or its affiliates. All rights reserved.
```

> 注意 如果你对 SQLLDR 命令及其使用的选项感兴趣，我们将在下一章中详细介绍。

请注意传递给 SQL*Loader 的 EXTERNAL_TABLE 参数。在此示例中，它导致 SQL*Loader 不加载数据，而是在日志文件中为我们生成一个 CREATE TABLE 语句。此 CREATE TABLE 语句如下所示（这是精简版；我已删除重复元素以缩小示例规模）：

```
CREATE TABLE "SYS_SQLLDR_X_EXT_BIG_TABLE"
(
 "ID" NUMBER,
 ...
 "EDITION_NAME" VARCHAR2(128)
)
ORGANIZATION external
(
 TYPE oracle_loader
 DEFAULT DIRECTORY my_dir
 ACCESS PARAMETERS
 (
 RECORDS DELIMITED BY NEWLINE CHARACTERSET US7ASCII
 BADFILE 'SYS_SQLLDR_XT_TMPDIR_00001':'big_table.bad'
 LOGFILE 'SYS_SQLLDR_XT_TMPDIR_00001':'big_table.log_xt'
 READSIZE 1048576
 FIELDS TERMINATED BY "|" LDRTRIM
 REJECT ROWS WITH ALL NULL FIELDS
 (
 "ID" CHAR(255)
 TERMINATED BY "|",
 ...
 "EDITION_NAME" CHAR(255)
 TERMINATED BY "|"
 )
)
location
(
   'big_table.dat'
)
)REJECT LIMIT UNLIMITED
```

我们所需要做的就是对其进行编辑，以按我们想要的方式命名外部表，也许更改目录，等等：

```
EODA@ORA12CR1> create or replace directory my_dir as '/tmp/';
```

已创建目录。

之后，我们所需要做的就是实际创建外部表：

```
1  CREATE TABLE "BIG_TABLE_ET"
2  (
3     "ID" NUMBER,
...
18
19   "EDITION_NAME" VARCHAR2(128)
20
21  ORGANIZATION external
22 (
23  TYPE oracle_loader
24  DEFAULT DIRECTORY my_dir
25  ACCESS PARAMETERS
26 (
27  records delimited by newline
28  fields terminated by ','
29  missing field values are null
30 )
31  location
32 (
33   'big_table.dat'
34 )
35  REJECT LIMIT UNLIMITED
36  /
Table created.
```

已创建表。

然后我们使此表启用并行。这是关键步骤——这将促进轻松的并行直接路径加载：

```
EODA@ORA12CR1> alter table big_table_et PARALLEL;
```

已更改表。

> 注意 PARALLEL 子句也可用于 CREATE TABLE 语句本身。在 REJECT LIMIT UNLIMITED 之后，本可添加关键字 PARALLEL。我使用 ALTER 语句只是为了强调外部表实际上确实已启用并行。

## 使用 UNIFORM 与 AUTOALLOCATE 本地管理表空间进行区段修剪

就设置加载组件而言，我们只需做这些。现在，我们想要研究在使用 UNIFORM 区段大小的本地管理表空间（LMT）中如何管理空间，与在 AUTOALLOCATE 区段的 LMT 中如何管理空间的区别。在此示例中，我们将使用 100MB 区段。首先，我们创建一个名为 LMT_UNIFORM 的表空间，它使用统一区段大小：

```
EODA@ORA12CR1> create tablespace lmt_uniform
  2  datafile '/u01/dbfiles/ORA12CR1/lmt_uniform.dbf' size 1048640K reuse
  3  extent management local
  4  uniform size 100m;
Tablespace created.
```

接下来，我们创建一个名为 LMT_AUTO 的表空间，它使用 AUTOALLOCATE 来确定区段大小：

```
EODA@ORA12CR1> create tablespace lmt_auto
  2  datafile '/u01/dbfiles/ORA12CR1/lmt_auto.dbf' size 1048640K reuse
  3  extent management local
  4  autoallocate;
Tablespace created.
```

每个表空间最初都有一个 1GB 数据文件（外加本地管理表空间用于管理存储的 64KB；如果我们使用 32KB 块大小，则会额外增加 128KB 而不是 64KB）。我们允许这些数据文件每次自动扩展 100MB。我们将加载以下文件，这是一个包含 10,000,000 条记录的文件：

```
$ ls -lag big_table.dat
-rw-r--- 1 dba 1018586660 Feb 27 21:27 big_table.dat
```

它使用本书开头“设置环境”部分中的 big_table.sql 脚本创建，然后使用 http://tkyle.blogspot.com/2009/10/httpasktomoraclecomtomkyteflat.html 上提供的 flat.sql 脚本卸载。接下来，我们将此文件并行直接路径加载到每个表空间中：

```
EODA@ORA12CR1> create table uniform_test
  2  parallel
  3  tablespace lmt_uniform
  4  as
  5  select * from big_table_et;
Table created.
```

```
EODA@ORA12CR1> create table autoallocate_test
  2  parallel
  3  tablespace lmt_auto
  4  as
  5  select * from big_table_et;
Table created.
```

