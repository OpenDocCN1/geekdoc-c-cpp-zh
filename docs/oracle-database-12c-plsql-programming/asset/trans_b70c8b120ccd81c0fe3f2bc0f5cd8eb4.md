

## SGA 内存管理

SGA 内存相关参数分为以下两个区域之一：

- 自动调整的 SGA 参数：目前这些为 DB_CACHE_SIZE、SHARED_POOL_SIZE、LARGE_POOL_SIZE、JAVA_POOL_SIZE 和 STREAMS_POOL_SIZE。

- 手动 SGA 参数：这些包括 LOG_BUFFER、DB_NK_CACHE_SIZE、DB_KEEP_CACHE_SIZE 和 DB_RECYCLE_CACHE_SIZE。

在 Oracle 10g 及以上版本中，随时可以查询 V$SGAINFO 以查看 SGA 的哪些组件可调整大小。

```
EODA@ORA12CR1> select * from V$SGAINFO;
```

| 名称 | 字节 | 可调整大小 | 容器 ID |
|---|---|---|---|
| 固定 SGA 大小 | 2287336 | 否 | 0 |
| 重做缓冲区 | 4890624 | 否 | 0 |
| 缓存缓冲区大小 | 67108864 | 是 | 0 |
| 共享池大小 | 184549376 | 是 | 0 |
| 大池大小 | 4194304 | 是 | 0 |
| Java 池大小 | 4194304 | 是 | 0 |
| Streams 池大小 | 0 | 是 | 0 |
| 共享 IO 池大小 | 4194304 | 是 | 0 |
| 数据传输缓存大小 | 0 | 是 | 0 |
| 颗粒大小 | 4194304 | 否 | 0 |
| 最大 SGA 大小 | 267227136 | 否 | 0 |
| 共享池中的启动开销 | 169940696 | 否 | 0 |
| 可用的空闲 SGA 内存 | 0 | | 0 |

已选中 13 行。

对于可自动调整的 SGA 内存组件，有三种管理方式：

- 手动共享内存管理：设置所有必要的池和缓存参数。

- 从 Oracle 10g 及以上版本开始，自动共享（或 SGA）内存管理：设置 SGA_TARGET 参数。通过设置 SGA_TARGET 参数，您允许实例调整各种 SGA 组件的大小。

- 从 Oracle 11g 及以上版本开始，自动内存管理：设置 MEMORY_TARGET 参数。通过设置 MEMORY_TARGET 参数，您允许实例调整 SGA 和 PGA 内存区域的大小。

我们将逐一讨论。

### 手动共享内存管理

如果您需要对 SGA 内存的可自动调整区域进行一定程度的控制，则将 MEMORY_TARGET 和 SGA_TARGET 设置为零。当 MEMORY_TARGET 设置为零时，这会禁用自动内存管理；当 SGA_TARGET 设置为零时，这会禁用自动共享内存管理。

**注意** 在 Oracle9i 及更早版本中，仅提供手动共享内存管理——参数 `SGA_TARGET` 不存在，参数 `SGA_MAX_SIZE` 指定了 SGA 的最大大小。

当禁用自动内存管理时，您可以通过为以下内存参数指定大小来手动设置 SGA 的大小：DB_CACHE_SIZE、SHARED_POOL_SIZE、LARGE_POOL_SIZE、JAVA_POOL_SIZE 和 STREAMS_POOL_SIZE。每个参数都有一个默认值，如果您未显式设置，Oracle 将使用该值。例如，DB_CACHE_SIZE 将设置为 48MB 或 4MB 乘以 CPU 数量，以系统中较大者为准。

以下是启用手动共享内存管理的初始化文件示例：

```
*.compatible='12.1.0.1'
*.control_files='/u01/dbfiles/ORA12CR1/control01.ctl', '/u02/dbfiles/ORA12CR1/control02.ctl'
*.db_block_size=8192
*.db_name='ORA12CR1'
*.memory_target=0
*.sga_target=0
*.db_cache_size=6G
*.shared_pool_size=256M
*.pga_aggregate_target=256m
*.open_cursors=300
*.processes=600
*.remote_login_passwordfile='EXCLUSIVE'
*.resource_limit=TRUE
*.undo_tablespace='UNDOTBS1'
```

在 Oracle 11g Release 2 及更高版本中，使用手动共享内存管理时需要注意的一个方面是，即使您显式关闭所有自动内存管理（通过将 MEMORY_TARGET 和 SGA_TARGET 设置为零），Oracle 仍可能会将内存从数据库缓存缓冲区自动重新分配到共享池。当共享池空间不足时，Oracle 会自动向共享池添加空间，以避免 ORA-04031 "无法分配 % 字节的共享内存" 错误。

您可以通过查询 V$MEMORY_RESIZE_OPS 视图来查看 SGA 内存的自动调整大小情况。对于任何自动 SGA 调整大小操作，OPEN_MODE 列将包含 DEFERRED 或 IMMEDIATE 值。使用手动 SGA 内存管理时，DEFERRED 模式请求的 SGA 自动调整大小被禁用，但允许 IMMEDIATE 模式请求。因此，在使用手动共享内存管理时，您可能会看到针对 DB_CACHE_SIZE 和 SHARED_POOL 大小内存区域的 IMMEDIATE 自动调谐请求的 GROW 和 SHRINK 操作（在 OP_TYPE 列中）。

一个简单的大小示例将演示前几段中描述的内容。首先，我将创建 DBMS_SHARED_POOL 包，以便我可以在共享池中固定对象：

```
SYS@ORA12CR1> @?/rdbs/admin/dbmspool
Session altered.
Package created.
Grant succeeded.
Session altered.

SYS@ORA12CR1> grant execute on dbms_shared_pool to eoda;
Grant succeeded.
```

接下来，我将运行一些代码，这些代码将快速开始填充共享池（通过在共享池中固定多个 PL/SQL 过程）：

```
SYS@ORA12CR1> conn eoda/foo
Connected.
EODA@ORA12CR1> declare
 2    k varchar2(30);
 3    ss varchar2(2000);
 4  begin
 5    for i in 1 .. 100000 loop
 6      ss := 'create or replace procedure SP' || i || i || ' is
 7    a number;
 8    begin
 9      a := 123456789012345678901234567890;
10      a := 123456789012345678901234567890;
11      a := 123456789012345678901234567890;
12      a := 123456789012345678901234567890;
13      a := 123456789012345678901234567890;
14      a := 123456789012345678901234567890;
15      a := 123456789012345678901234567890;
16      a := 123456789012345678901234567890;
17      a := 123456789012345678901234567890;
18      a := 123456789012345678901234567890;
19      a := 123456789012345678901234567890;
20      a := 123456789012345678901234567890;
21      a := 123456789012345678901234567890;
22      a := 123456789012345678901234567890;
23      a := 123456789012345678901234567890;
24    end;';
25    execute immediate ss;
26    k := 'SP' || i;
27    sys.dbms_shared_pool.keep(k);
28    end loop;
29  end;
30  /
```

现在，从另一个会话中，我将查询数据字典以查看 Oracle 将内存移动到共享池时的内存调整大小操作：

```
EODA@ORA12CR1> select component, parameter, oper_type, oper_mode from v$memory_resize_ops;
...
DEFAULT buffer cache   db_cache_size   SHRINK   IMMEDIATE
shared pool            shared_pool_size GROW     IMMEDIATE
DEFAULT buffer cache   db_cache_size   GROW     IMMEDIATE
DEFAULT buffer cache   db_cache_size   SHRINK   IMMEDIATE
DEFAULT buffer cache   db_cache_size   SHRINK   IMMEDIATE
shared pool            shared_pool_size GROW     IMMEDIATE
DEFAULT buffer cache   db_cache_size   SHRINK   IMMEDIATE
shared pool            shared_pool_size GROW     IMMEDIATE
```

因此，请注意在 11g Release 2 及更高版本中，即使您已关闭该功能，Oracle 也可能会执行一定程度的自动 SGA 内存重新分配。如前所述，Oracle 这样做是为了防止进程在共享池中耗尽空间。

**提示** 有关使用手动共享内存管理时自动 SGA 调整大小的更多详细信息，请参阅 MOS 注意事项 1269139.1。

## 自动共享内存管理

在自动共享内存管理下，用于调整总自动调谐组件大小的主要参数是 SGA_TARGET，该参数可以在数据库运行时动态调整大小，上限为 SGA_MAX_SIZE 参数的设置。默认情况下，它等于 SGA_TARGET，因此如果您计划增加 SGA_TARGET，则必须在启动数据库实例之前将 SGA_MAX_SIZE 设置得更大。数据库将使用 SGA_TARGET 值，将任何自动调整大小的组件（例如 DB_KEEP_CACHE_SIZE、DB_RECYCLE_CACHE_SIZE 等）的大小最小化，并使用剩余内存来调整默认缓冲池、共享池、大池和 Java 池的大小。在运行时动态地，实例将根据需要在这四个内存区域之间分配和重新分配内存。当共享池内存不足时，实例不再向用户返回 ORA-04031 “无法分配 N 字节的共享内存”错误，而是可以选择将缓冲区缓存缩减若干兆字节（一个颗粒大小），并将共享池增加相应的容量。

**注意** 要使用自动共享内存管理，参数 STATISTICS_LEVEL 必须设置为 TYPICAL（默认值）或 ALL。如果未启用统计信息收集，数据库将没有做出必要大小决策所需的历史信息。

随着时间推移，随着实例内存需求的逐渐明确，各种 SGA 组件的大小会或多或少固定下来。数据库还会在数据库启动和关闭期间记住这四个组件的大小，以便每次不必重新确定实例的正确大小。它通过四个双下划线参数来实现此功能：__db_cache_size、__java_pool_size、__large_pool_size 和 __shared_pool_size。在正常或立即关闭期间，数据库会将这些值记录到存储的参数文件中，并在启动时使用它们来设置各区域的默认大小。

**注意** 此最后功能（即存储池的推荐值）仅在使用存储参数文件（也称为 spfile）时有效。

此外，如果您知道希望为五个区域中的某一个使用某个最小值，则可以在设置 SGA_TARGET 的同时设置该参数。实例将使用您的设置作为下限，即该特定区域可能的最小大小。

