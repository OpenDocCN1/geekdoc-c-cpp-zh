

那么，我将定义一些术语，并概述 Oracle 的外观（如果你要在白板上绘制它）。需要考虑两种架构。一种是 Oracle 数据库从版本 6 到 11g 独占使用的架构（在本书中现在称为 *单租户*），另一种是 Oracle 12c 提供的新多租户架构。然后，你就可以深入了解一些细节了。

## 定义数据库和实例

在 Oracle 语境下，有两个术语似乎会造成很大的混淆：*数据库* 和 *实例*。在 Oracle 术语中，这些术语的定义如下：

- 数据库：一组物理操作系统文件或磁盘。当使用 Oracle Automatic Storage Management (ASM) 或 RAW 分区时，数据库在操作系统中可能不会显示为单独的独立文件，但定义保持不变。Oracle Database 12c 中有三种不同类型的数据库。
- *单租户数据库*：这是一个自包含的数据文件、控制文件、重做日志文件、参数文件等集合，其中包含所有 Oracle 元数据（例如 ALL_OBJECTS 的定义）、Oracle 数据和 Oracle 代码（例如 DBMS_OUTPUT 的代码），此外还包含所有应用程序元数据、数据和代码。这是 12c 版本之前的唯一数据库类型。
- *容器或根数据库*：这是一个自包含的数据文件、控制文件、重做日志文件、参数文件等集合，其中仅包含 Oracle 元数据、Oracle 数据和 Oracle 代码。这些数据文件中没有应用程序对象或代码——仅包含 Oracle 提供的元数据和 Oracle 提供的代码对象。该数据库是自包含的，因为它可以在没有任何其他支持物理结构的情况下被挂载和打开。
- *可插拔数据库*：这只是一组数据文件。它不是自包含的。可插拔数据库需要一个容器数据库来“插入”才能打开和访问。这些数据文件仅包含应用程序对象的元数据、应用程序数据和这些应用程序的代码。这些数据文件中没有 Oracle 元数据或任何 Oracle 代码。没有重做日志文件、控制文件、参数文件等——只有与可插拔数据库关联的数据文件。可插拔数据库从其当前插入的容器数据库继承这些其他类型的文件。
- 实例：一组 Oracle 后台进程或线程以及一个共享内存区域，即在单台计算机上运行的那些线程或进程之间共享的内存。这是存放易失性、非持久性数据的地方，其中一些数据会被刷新到磁盘。数据库实例可以在没有任何磁盘存储的情况下存在。这可能不是世界上最有用的东西，但这样思考肯定有助于区分实例和数据库。

*实例* 和 *数据库* 这两个术语有时会被互换使用，但它们包含非常不同的概念，尤其是在多租户架构中。它们之间的关系是：单租户或容器数据库（在此简称为 *数据库*，指单租户或容器数据库；讨论可插拔数据库时，*可插拔* 将被明确引用）可以由许多实例挂载和打开。一个实例在任一时刻只能挂载和打开一个数据库。事实上，可以说一个实例在其整个生命周期内最多只会挂载和打开一个数据库！我们稍后将看一个示例。

可插拔数据库在任一时刻只与一个容器数据库关联，并且仅间接关联到一个实例；它将共享用于挂载和打开容器数据库的实例。因此，与容器数据库一样，可插拔数据库在任一时刻可以与一个或多个实例关联。然而，与单租户数据库不同，一个实例可能同时为许多（多达约 250 个）可插拔数据库提供访问。也就是说，一个单实例可能为许多可插拔数据库提供服务，但只能为一个容器或单租户数据库提供服务。

更加困惑了？进一步的解释应该有助于澄清这些概念。
实例只是一组操作系统进程，或者是一个带有多个线程的单进程，以及一些内存。这些进程可以操作一个单数据库，后者只是一组文件（数据文件、临时文件、重做日志文件和控制文件）。在任一时刻，一个实例只会有一组关联的文件（一个容器或单租户数据库）。多个从属于容器数据库的可插拔数据库可以同时打开和访问——但它们都将共享用于打开容器数据库的那个单实例。

在大多数情况下，情况也相反：容器或单租户数据库只有一个实例在处理它。然而，在 Oracle Real Application Clusters (RAC) 的特殊情况下，RAC 是一个 Oracle 选项，允许其在集群环境中的许多计算机上运行，我们可能会有许多实例同时挂载和打开这一个数据库，该数据库位于一组共享物理磁盘上。这使我们可以同时从许多不同的计算机访问这个单数据库。Oracle RAC 提供了极高可用性的系统，并有潜力构建极具可扩展性的解决方案。

让我们先看一个简单的例子。假设我们刚刚在 UNIX/Linux 计算机上安装了 Oracle 12c 版本 12.1.0.1：我们进行了仅软件安装。没有启动数据库，什么都没有——只有软件。
pwd 命令显示当前工作目录，dbs（在 Windows 上，这将是数据库目录），ls -l 命令显示该目录为空。没有 init.ora 文件，也没有 SPFILEs（存储参数文件；这些将在第 3 章中详细讨论）。

```
[oracle12cr@dellpe dbs]$ pwd
/home/oracle12cr/app/oracle12cr/product/12.1.0/dbhome_1/dbs
[oracle12cr@dellpe dbs]$ ls -l
total 0
```

使用 ps（进程状态）命令，我们可以查看用户 ora12cr1（在此情况下为 Oracle 软件所有者）运行的所有进程。此时没有任何 Oracle 数据库进程。

```
[oracle12cr@dellpe dbs]$ ps -aef | grep ora12cr1
root      18392 15446  0 14:31 pts/1    00:00:00 su - ora12cr1
ora12cr1  18401 18392  0 14:31 pts/1    00:00:00 -bash
ora12cr1  18461 18401  0 14:34 pts/1    00:00:00 ps -aef
ora12cr1  18462 18401  0 14:34 pts/1    00:00:00 grep ora12cr1
```

然后我们输入 ipcs 命令，这是一个 UNIX/Linux 命令，用于显示进程间通信设备，例如共享内存、信号量等。目前，此系统上根本没有正在使用的任何设备。

```
[oracle12cr@dellpe dbs]$ ipcs -a

------ Shared Memory Segments --------
key        shmid      owner      perms      bytes      nattch     status

------ Semaphore Arrays --------
key        semid      owner      perms      nsems

------ Message Queues --------
key        msqid      owner      perms      used-bytes   messages
```

然后我们启动 SQL*Plus（Oracle 的命令行界面）并以 sysdba 身份连接（该帐户被允许在数据库中执行几乎所有操作）。最初，假设你尚未设置环境变量 ORACLE_SID，你将看到以下内容：

```
[oracle12cr@dellpe dbs]$ sqlplus / as sysdba

SQL*Plus: Release 12.1.0.1.0 Production on Mon Sep 2 14:35:52 2013

Copyright (c) 1982, 2013, Oracle.  All rights reserved.

ERROR:
ORA-12162: TNS:net service name is incorrectly specified
```

此错误发生是因为数据库软件不知道要尝试连接到什么。当你连接时，Oracle 软件会查找 TNS 连接字符串（网络连接）。如果，如我们的示例中，未提供连接字符串，Oracle 软件会在环境中查找名为 ORACLE_SID 的变量（在 Windows 上，它还会在注册表中查找 ORACLE_SID 变量）。ORACLE_SID 是 Oracle“站点标识符”，它有点像访问实例的密钥。如果我们设置 ORACLE_SID：

```
[oracle12cr@dellpe dbs]$ export ORACLE_SID=oracl2c
```

连接成功，SQL*Plus 报告我们已连接到空闲实例：

```
[oracle12cr@dellpe dbs]$ sqlplus / as sysdba

SQL*Plus: Release 12.1.0.1.0 Production on Mon Sep 2 14:36:54 2013

Copyright (c) 1982, 2013, Oracle.  All rights reserved.

Connected to an idle instance.

SQL>
```

我们的“实例”目前仅由以下输出中以粗体显示的 Oracle 服务器进程组成。尚未分配共享内存，也没有其他进程。

```
SQL> !ps -aef | grep oracle12cr
root      18392 15416  0 14:31 pts/1    00:00:00 su - oracle12cr
oracle12cr  18401 18392  0 14:31 pts/1    00:00:00 -bash
oracle12cr  18474 18473  0 14:36 pts/0    00:00:00 ... /dbhome_1/bin/sqlplus as sysdba
oracle12cr  18475 18474  0 14:36 ?        00:00:00 oracleoracl2c (DESCRIPTION=(LOCAL=YES)
(ADDRESS=(PROTOCOL=beq)))
oracle12cr  18482 18474  0 14:38 pts/0    00:00:00 /bin/bash -c ps -aef | grep oracle12cr
oracle12cr  18483 18482  0 14:38 pts/0    00:00:00 ps -aef
oracle12cr  18484 18482  0 14:38 pts/0    00:00:00 grep oracle12cr
```

