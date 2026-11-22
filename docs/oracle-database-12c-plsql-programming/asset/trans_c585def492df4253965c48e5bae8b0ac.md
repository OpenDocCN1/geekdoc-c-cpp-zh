
> **注意** 这是使用上一示例中的初始化参数文件启动的 Oracle 实例的 SGA 信息。我们在该参数文件中自行指定了 SGA 和 PGA 的大小。因此，我们使用的是自动共享内存管理和自动 PGA 内存管理，而不是 Oracle 11g（及以上版本）的“自动内存管理”设置，后者会为我们调整 PGA/SGA 设置的大小。

在本示例中，我使用了自动共享内存管理，并通过单个参数 SGA_TARGET 控制 SGA 的大小。当我的 SGA 大小小于约 1GB 时，颗粒大小为 4MB。当 SGA 大小增加到超过 1GB 的某个阈值时（这会因操作系统而异，甚至因版本而异），我会看到颗粒大小增加。我们首先转换为使用服务器参数文件，以便更轻松地修改 SGA_TARGET：

```
SYS@ORA12CR1> create spfile from pfile;
File created.

SYS@ORA12CR1> startup force;
Oracle instance started.

Total System Global Area 267227136 bytes
Fixed Size 2287336 bytes
Variable Size 180357400 bytes
Database Buffers 79691776 bytes
Redo Buffers 4890624 bytes
Database mounted.
Database opened.
```

> **注意** 如果您的实例当前正在运行，STARTUP FORCE 命令将关闭实例（中止模式）并重新启动它。

然后我们修改 SGA_TARGET：

```
SYS@ORA12CR1> alter system set sga_target = 1512m scope=spfile;
System altered.

SYS@ORA12CR1> startup force
Oracle instance started.

Total System Global Area 1586708480 bytes
Fixed Size 2288824 bytes
Variable Size 402654024 bytes
Database Buffers 1174405120 bytes
Redo Buffers 7360512 bytes
Database mounted.
Database opened.
```

```
SYS@ORA12CR1> show parameter sga_target
```

| 名称 | 类型 | 值 |
|---|---|---|
| sga_target | big integer | 1520M |

现在让我们查看 SGA 组件：

```
SYS@ORA12CR1> select component, granule_size from v$sga_dynamic_components;
```

| 组件 | 颗粒大小 |
|---|---|
| shared pool | 16777216 |
| large pool | 16777216 |
| java pool | 16777216 |
| streams pool | 16777216 |
| DEFAULT buffer cache | 16777216 |
| KEEP buffer cache | 16777216 |
| RECYCLE buffer cache | 16777216 |
| DEFAULT 2K buffer cache | 16777216 |
| DEFAULT 4K buffer cache | 16777216 |
| DEFAULT 8K buffer cache | 16777216 |
| DEFAULT 16K buffer cache | 16777216 |
| DEFAULT 32K buffer cache | 16777216 |
| Shared IO Pool | 16777216 |
| Data Transfer Cache | 16777216 |
| ASM Buffer Cache | 16777216 |

15 行已选中。

如您所见，在 SGA 为 1.5GB 时，我的池将使用 16MB 颗粒进行分配，因此任何给定的池大小都将是 16MB 的某个倍数。

牢记这一点，让我们逐一查看主要的 SGA 组件。

## 固定 SGA

固定 SGA 是 SGA 的一个组件，其大小因平台和版本而异。它在安装时被“编译”到 Oracle 二进制文件本身中（因此得名“固定”）。固定 SGA 包含一组指向 SGA 其他组件的变量，以及包含各种参数值的变量。固定 SGA 的大小是我们无法控制的，而且通常非常小。可以将此区域视为 SGA 的“引导”部分——Oracle 在内部用来查找 SGA 其他部分的内容。

## 重做缓冲区

重做缓冲区是临时缓存需要写入联机重做日志的数据的位置，在数据写入磁盘之前先缓存在此。由于内存到内存的传输远快于内存到磁盘的传输，使用重做日志缓冲区可以加速数据库操作。数据不会在重做缓冲区中停留很长时间。事实上，LGWR 会在以下任一场景下触发将此区域刷新到磁盘：

- 每隔三秒钟
- 每当发出 COMMIT 或 ROLLBACK 时
- 当 LGWR 被要求切换日志文件时
- 当重做缓冲区填满三分之一或包含 1MB 缓存的重做日志数据时

出于这些原因，极少有系统能从超过几十兆字节的重做缓冲区中受益。拥有大量并发事务的大型系统可能会从较大的重做日志缓冲区中略有受益，因为当 LGWR（负责将重做日志缓冲区刷新到磁盘的进程）正在写入日志缓冲区的一部分时，其他会话可能正在填充它。一般来说，生成大量重做的长时间运行事务最能从比正常更大的日志缓冲区中受益，因为它会在 LGWR 忙于写出部分数据时，持续填充重做日志缓冲区的一部分（我们将在第 9 章中详细介绍写入未提交数据的现象）。事务越大、运行时间越长，它从慷慨的日志缓冲区中获益就越多。

重做缓冲区的默认大小由 LOG_BUFFER 参数控制，因操作系统、数据库版本和其他参数设置而异。与其尝试解释最常见的默认大小是什么（实际上并不存在这样的东西），不如我向您推荐您所使用 Oracle 版本的文档（Oracle 数据库参考指南）。鉴于我们刚刚启动了带有 1.5GB SGA 的实例，我的默认 LOG_BUFFER 通过以下查询显示：

```
EODA@ORA12CR1> select value, isdefault
  2  from v$parameter
  3  where name = 'log_buffer'
  4  /
```

| 值 | 是默认值 |
|---|---|
| 7036928 | TRUE |

大小约为 7MB。默认日志缓冲区的最小大小取决于操作系统。如果您想了解该值，只需将 LOG_BUFFER 设置为 1 字节并重新启动数据库。例如，在我的 Oracle Linux 实例上，我看到以下内容：

```
EODA@ORA12CR1> alter system set log_buffer=1 scope=spfile;
System altered.
```

```
EODA@ORA12CR1> connect / as sysdba;
Connected.
SYS@ORA12CR1> startup force;
Oracle instance started.
```

```
Total System Global Area 1586708480 bytes
Fixed Size                  2288824 bytes
Variable Size               402654024 bytes
Database Buffers           1174405120 bytes
Redo Buffers                 7360512 bytes
Database mounted.
Database opened.
SYS@ORA12CR1> show parameter log_buffer
```

| 名称 | 类型 | 值 |
|---|---|---|
| log_buffer | integer | 1703936 |

```
SYS@ORA12CR1> select 1703936/1024/1024 from dual;

1703936/1024/1024

1.625
```

无论我的设置如何，我在这个系统上真正能拥有的最小日志缓冲区将是 1.625MB。

> **注意** 对于大多数数据库应用程序，LOG_BUFFER 参数的默认值就足够了。如果您看到与日志缓冲区空间事件相关的大量等待，请考虑增加 LOG_BUFFER 参数。

## 块缓冲区缓存

迄今为止，我们查看了 SGA 中相对较小的组件。现在我们将查看一个潜在大小巨大的组件。块缓冲区缓存是 Oracle 在将数据库块写入磁盘之前以及从磁盘读取它们之后存储数据库块的位置。这是对我们至关重要的 SGA 区域。如果设置得太小，我们的查询将运行非常缓慢。如果设置得太大，我们会饿死其他进程（例如，我们不会为专用服务器创建 PGA 留出足够空间，甚至无法启动）。

在早期的 Oracle 版本中，只有一个块缓冲区缓存，任何段的所有块都进入这个单一区域。从 Oracle 8.0 开始，我们在 SGA 中有三个位置来存储单个段的缓存块：

- 默认池：通常缓存所有段块的位置。这是原始的——也是以前唯一的——缓冲池。
- 保留池：一个备用缓冲池，按惯例，您将访问频率相当高但仍会因其他段需要空间而从默认缓冲池中老化的段分配到这里。
- 回收池：一个备用缓冲池，按惯例，您将非常随机访问的大段分配到这里，这会导致许多段的许多块过度刷新缓冲区。缓存此类段没有好处，因为当您再次需要该块时，它早已从缓存中老化。您会将这些段与默认池和保留池中的段分开，以免它们导致这些块从缓存中老化。

请注意，在保留池和回收池的描述中，我使用了“按惯例”这个短语。没有任何机制可以确保您以描述的方式使用保留池或回收池。事实上，三个池以大致相同的方式管理块；它们没有截然不同的块老化或缓存算法。这里的目标是让 DBA 能够将段隔离到热区、温区和“不关心缓存”区。理论是，默认池中的对象足够热（即使用足够频繁），足以单独留在缓存中。缓存会将它们保留在内存中，因为它们是非常热门的块。如果您有一些
