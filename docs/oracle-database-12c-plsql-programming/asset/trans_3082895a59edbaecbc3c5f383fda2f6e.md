

```
ora12cr1 19633 1 0 15:16 ? 00:00:00 ora_lg00_ora12cr1
ora12cr1 19635 1 0 15:16 ? 00:00:00 ora_lg01_ora12cr1
ora12cr1 19637 1 0 15:16 ? 00:00:00 ora_smon_ora12cr1
ora12cr1 19639 1 0 15:16 ? 00:00:00 ora_reco_ora12cr1
ora12cr1 19641 1 0 15:16 ? 00:00:00 ora_lreg_ora12cr1
ora12cr1 19643 1 0 15:16 ? 00:00:00 ora_mmon_ora12cr1
ora12cr1 19645 1 0 15:16 ? 00:00:00 ora_mmnl_ora12cr1
ora12cr1 19647 1 0 15:16 ? 00:00:00 ora_d000_ora12cr1
ora12cr1 19649 1 0 15:16 ? 00:00:00 ora_s000_ora12cr1
ora12cr1 19661 1 0 15:16 ? 00:00:00 ora_tmon_ora12cr1
ora12cr1 19663 1 0 15:16 ? 00:00:00 ora_tt00_ora12cr1
ora12cr1 19665 1 0 15:16 ? 00:00:00 ora_smco_ora12cr1
ora12cr1 19667 1 0 15:16 ? 00:00:00 ora_fbda_ora12cr1
ora12cr1 19671 1 0 15:16 ? 00:00:00 ora_apqc_ora12cr1
ora12cr1 19675 1 0 15:16 ? 00:00:00 ora_cjq0_ora12cr1
ora12cr1 19705 1 0 15:16 ? 00:00:00 ora_w000_ora12cr1
ora12cr1 19708 1 0 15:16 ? 00:00:00 ora_w002_ora12cr1
ora12cr1 19710 1 0 15:16 ? 00:00:00 ora_qm02_ora12cr1
ora12cr1 19712 1 0 15:16 ? 00:00:00 ora_q002_ora12cr1
ora12cr1 19714 1 0 15:16 ? 00:00:00 ora_q003_ora12cr1
tkyte 19720 15446 0 15:16 pts/1 00:00:00 grep _ora12cr1
```

如果我们现在使用专用服务器登录到此数据库，就会看到为服务我们而新建的一个进程（或在某些其他操作系统上的一个线程）：

```
OPS$TKYTE@ORA12CR1> ps -aef | grep $ORACLE_SID
ora12cr1 19607 1 0 15:16 ? 00:00:00 ora_pmon_ora12cr1
ora12cr1 19609 1 0 15:16 ? 00:00:00 ora_psp0_ora12cr1
ora12cr1 19611 1 0 15:16 ? 00:00:00 ora_vktm_ora12cr1
ora12cr1 19615 1 0 15:16 ? 00:00:00 ora_gen0_ora12cr1
ora12cr1 19617 1 0 15:16 ? 00:00:00 ora_mman_ora12cr1
ora12cr1 19621 1 0 15:16 ? 00:00:00 ora_diag_ora12cr1
ora12cr1 19623 1 0 15:16 ? 00:00:00 ora_dbrm_ora12cr1
ora12cr1 19625 1 0 15:16 ? 00:00:00 ora_dia0_ora12cr1
ora12cr1 19627 1 0 15:16 ? 00:00:00 ora_dw00_ora12cr1
ora12cr1 19629 1 0 15:16 ? 00:00:00 ora_lgwr_ora12cr1
ora12cr1 19631 1 0 15:16 ? 00:00:00 ora_ckpt_ora12cr1
ora12cr1 19633 1 0 15:16 ? 00:00:00 ora_lg00_ora12cr1
ora12cr1 19635 1 0 15:16 ? 00:00:00 ora_lg01_ora12cr1
ora12cr1 19637 1 0 15:16 ? 00:00:00 ora_smon_ora12cr1
ora12cr1 19639 1 0 15:16 ? 00:00:00 ora_reco_ora12cr1
ora12cr1 19641 1 0 15:16 ? 00:00:00 ora_lreg_ora12cr1
ora12cr1 19643 1 0 15:16 ? 00:00:00 ora_mmon_ora12cr1
ora12cr1 19645 1 0 15:16 ? 00:00:00 ora_mmnl_ora12cr1
ora12cr1 19647 1 0 15:16 ? 00:00:00 ora_d000_ora12cr1
ora12cr1 19649 1 0 15:16 ? 00:00:00 ora_s000_ora12cr1
ora12cr1 19661 1 0 15:16 ? 00:00:00 ora_tmon_ora12cr1
ora12cr1 19663 1 0 15:16 ? 00:00:00 ora_tt00_ora12cr1
ora12cr1 19665 1 0 15:16 ? 00:00:00 ora_smco_ora12cr1
ora12cr1 19667 1 0 15:16 ? 00:00:00 ora_fbda_ora12cr1
ora12cr1 19671 1 0 15:16 ? 00:00:00 ora_apqc_ora12cr1
ora12cr1 19675 1 0 15:16 ? 00:00:00 ora_cjq0_ora12cr1
ora12cr1 19705 1 0 15:16 ? 00:00:00 ora_w000_ora12cr1
ora12cr1 19708 1 0 15:16 ? 00:00:00 ora_w002_ora12cr1
ora12cr1 19710 1 0 15:16 ? 00:00:00 ora_qm02_ora12cr1
ora12cr1 19712 1 0 15:16 ? 00:00:00 ora_q002_ora12cr1
ora12cr1 19714 1 0 15:16 ? 00:00:00 ora_q003_ora12cr1
tkyte 19732 19731 0 15:17 pts/0 00:00:00 /home/oracle/orc1/app/oracle12cr1/product/12.1.0/dbhome_1/
bin/sqlplus
ora12cr1 19733 19732 0 15:17 ? 00:00:00 oracleora12cr1 (DESCRIPTION=(LOCAL=YES)
(ADDRESS=(PROTOCOL=beq)))
tkyte 19744 19742 0 15:18 pts/0 00:00:00 grep ora12cr1
```

现在您可以看到，有一个名为 oracleora12cr1 的新进程被创建为我们的专用服务器进程。当我们注销时，这个额外的线程/进程将消失。

这引出了我们图表的下一个版本。如果我们以最常用的配置连接到 Oracle，将会看到类似图 2-2 的内容。

![](img/2b8389b81912e22221587e2bf29b93f3_74_0.png)

图 2-2. 典型的专用服务器配置

如前所述，通常 Oracle 在我登录时会为我创建一个新进程。这通常被称为专用服务器配置，因为一个服务器进程会在整个会话期间专门为我服务。对于每个会话，都会以一对一的映射出现一个新的专用服务器。这个专用服务器进程（按定义）不是实例的一部分。我的客户端进程（无论是哪个正在尝试连接数据库的程序）将通过某种网络通道（例如 TCP/IP 套接字）与此专用服务器直接通信。正是这个服务器进程会接收我的 SQL 并为我执行。如果需要，它会读取数据文件，并在数据库的缓存中查找我的数据。它会执行我的更新语句。它会运行我的 PL/SQL 代码。它的唯一目标是响应我提交的 SQL 调用。

## 共享服务器

Oracle 还可以以一种称为共享服务器的方式接受连接，在这种情况下，每个用户连接都不会看到创建额外的线程或出现新的 UNIX/Linux 进程。

**注意** 在 Oracle 7.x 和 8.x 版本中，共享服务器曾被称为 *多线程服务器* 或 *MTS*。该旧名称已不再使用。

在共享服务器中，Oracle 为大量用户使用一组共享进程。共享服务器只是一种连接池机制。与其为 10,000 个数据库会话配置 10,000 个专用服务器（这将是大量的进程或线程），不如使用共享服务器，让我们只拥有其中一小部分进程或线程，这些进程或线程（正如名称所暗示的）由所有会话共享。这样，Oracle 可以连接比其他方式可能的更多用户到实例。我们的机器可能无法承受管理 10,000 个进程的负载，但管理 100 或 1,000 个进程是可行的。在共享服务器模式下，共享进程通常随数据库一起启动，并在 ps 列表中出现。

共享服务器连接与专用服务器连接之间的一个重大区别在于，连接到数据库的客户端进程永远不会直接与共享服务器通信，就像它与专用服务器通信那样。它无法与共享服务器通信，因为该进程实际上是共享的。为了共享这些进程，我们需要另一种机制来“交谈”。Oracle 为此目的使用一个（或一组）称为 *调度程序* 的进程。客户端进程将通过网络与调度程序进程通信。调度程序进程会将客户端的请求放入 SGA 中的请求队列（SGA 的众多用途之一）。第一个不忙的共享服务器会获取此请求并对其进行处理（例如，该请求可能是 UPDATE T SET X = X+5 WHERE Y = 2）。完成此命令后，共享服务器会将响应放入调用调度程序的响应队列中。调度程序进程监控此队列，并在看到结果后将其传输到客户端。从概念上讲，共享服务器请求的流程如图 2-3 所示。

![](img/2b8389b81912e22221587e2bf29b93f3_75_0.png)

图 2-3. 共享服务器请求的步骤

如图 2-3 所示，客户端连接会向调度程序发送请求。调度程序首先将此请求放入 SGA 中的请求队列（1）。第一个可用的共享服务器会出队此请求（2）并对其进行处理。当共享服务器完成时，响应（返回代码、数据等）会被放入响应队列（3），随后由调度程序获取（4），并传回给客户端。

就开发者而言，共享服务器连接与专用服务器连接在概念上没有区别。在架构上，它们差异很大，但这对应用程序来说并不明显。

既然您了解了什么是专用服务器连接和共享服务器连接，您可能有以下问题：

- 我最初如何建立连接？
- 什么会启动这个专用服务器？
- 我如何联系调度程序？

答案取决于您的特定平台，但以下各部分将大致概述该过程。

## 通过 TCP/IP 连接的机制

我们将研究最常见的网络情况：通过 TCP/IP 进行的基于网络的连接请求。在这种情况下，客户端位于一台机器上，服务器位于另一台机器上，两者通过 TCP/IP 网络连接。一切始于客户端。客户端使用 Oracle 客户端软件（一组提供的应用程序编程接口，即 API）发出连接到数据库的请求。例如，客户端发出以下内容：

```
[tkyte@del1pe ~]$ sqlplus scott/tiger@ora12cr1

SQL*Plus: Release 12.1.0.1.0 Production on Mon Sep 2 15:25:06 2013

Copyright (c) 1982, 2013, Oracle.  All rights reserved.


Last Successful login time: Mon Sep 02 2013 13:44:49 -04:00

Connected to:
Oracle Database 12c Enterprise Edition Release 12.1.0.1.0 - 64bit Production
With the Partitioning, OLAP, Advanced Analytics and Real Application Testing options

SCOTT@ORA12CR1>
```

注意 此处使用的字符串 ora12cr1 仅适用于我的配置。我有一个名为 ora12cr1 的 tnsnames.ora 条目（稍后将详细介绍）。它是一个 TNS 连接字符串，指向我的网络上现有的、已安装和配置的 Oracle 12c Release 1 实例。您将使用自己独特的 TNS 连接字符串，适用于您的安装。

在这里，客户端是程序 SQL*Plus，scott/tiger 是用户名和密码，ora12cr1 是一个 TNS 服务名。TNS 代表 Transparent Network Substrate，是内置于 Oracle 客户端的“基础”软件，用于处理远程连接，允许对等通信。TNS 连接字符串告诉 Oracle 软件如何连接到远程数据库。通常，运行在您机器上的客户端软件会读取一个名为 tnsnames.ora 的文件。这是一个纯文本配置文件，通常位于 $ORACLE_HOME/network/admin 目录中（$ORACLE_HOME 代表您 Oracle 安装目录的完整路径）。它将包含类似于以下内容的条目：

```
SCOTT@ORA12CR1> !cat $ORACLE_HOME/network/admin/tnsnames.ora
# tnsnames.ora Network Configuration File: /home/ora12cr1/app/ora12cr1/product/12.1.0/dbhome_1/
network/admin/tnsnames.ora
# Generated by Oracle configuration tools.

ORA12CR1 =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = somehost.somewhere.com)(PORT = 1521))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = ora12cr1)
    )
  )
```

