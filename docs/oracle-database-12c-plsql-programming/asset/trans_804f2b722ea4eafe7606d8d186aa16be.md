

后台进程分为两类：那些有特定任务要执行的（如刚才所述）和那些执行各种其他任务的（即实用程序进程）。例如，有一个用于内部作业队列的实用程序后台进程，可通过DBMS_JOB/DBMS_SCHEDULER包访问。该进程监控作业队列并运行其中的任何内容。在许多方面，它类似于专用服务器进程，但没有客户端连接。让我们逐一检查这些后台进程，先从有特定任务的开始，然后再了解实用程序进程。

## 聚焦后台进程

聚焦后台进程的数量、名称和类型因版本而异。图5-4描绘了一组典型的具有特定用途的Oracle后台进程：

![](img/2b8389b81912e22221587e2bf29b93f3_195_0.png)

图5-4. 聚焦后台进程

> **提示** 有关显示所有Oracle 12c后台进程和内存结构的完整图表，请参见www.oracle.com/technetwork/tutorials/posterfiles-1974103.pdf文件。

例如，在Oracle 12c Release 1中，这是使用最少init.ora参数启动的数据库。

```
SYS@ORA12CR1> create pfile='/tmp/pfile' from spfile;
File created.
SYS@ORA12CR1> !cat /tmp/pfile
...
*.compatible='12.1.0.1'
*.control_files='/u01/dbfiles/ORA12CR1/control01.ctl','/u02/dbfiles/ORA12CR1/control02.ctl'
*.db_block_size=8192
*.db_name='ORA12CR1'
*.memory_target=500M
*.undo_tablespace='UNDOTBS1'
```

在Oracle 12c Release 1中，大约会启动22个后台进程：

```
EODA@ORA12CR1> select paddr, name, description
  2  from v$bgprocess
  3  where paddr <> '00'
  4  order by paddr desc
  5  /
```

| PADDR | NAME | DESCRIPTION |
|---|---|---|
| 000000007F188558 | VKRM | 资源管理器虚拟调度器 |
| 000000007F17F458 | CJQ0 | 作业队列协调器 |
| 000000007F17E8F8 | AQPC | AQ进程协调器 |
| 000000007F17D798 | FBDA | 闪回数据归档进程 |
| 000000007F17C638 | SMCO | 空间管理器进程 |
| 000000007F174378 | TMON | 传输监视器 |
| 000000007F175DF8 | MMNL | 可管理性监视器进程2 |
| 000000007F174C98 | LREG | 监听器注册 |
| 000000007F173838 | RECO | 分布式恢复 |
| 000000007F172908 | SMON | 系统监视器进程 |
| 000000007F16E588 | CKPT | 检查点 |
| 000000007F16E458 | LGWR | 重做日志等 |
| 000000007F16D2F8 | DBW0 | 数据库写入进程0 |
| 000000007F16C198 | DIAG | 可诊断性进程0 |
| 000000007F16D0E8 | DBRM | 数据库资源管理器 |
| 000000007F169D88 | DIAG | 可诊断性进程 |
| 000000007F168D78 | MMON | 可管理性监视器进程 |
| 000000007F167C18 | MMAN | 内存管理器 |
| 000000007F166AB8 | GEN0 | 通用0 |
| 000000007F165958 | VKTM | 虚拟时间守护进程 |
| 000000007F1647F8 | PSP0 | 进程生成器0 |
| 000000007F163698 | PMON | 进程清理 |

22行已选中。

在Oracle 11g Release 2中，使用相同的init.ora文件，大约会启动17个后台进程：

```
ops$skytke@ORA11GR2> select paddr, name, description
  2  from v$bgprocess
  3  where paddr <> '00'
  4  order by paddr desc
  5  /
```

| PADDR | NAME | DESCRIPTION |
|---|---|---|
| 32AF0E64 | CJQ0 | 作业队列协调器 |
| 32AEF884 | QMNC | AQ协调器 |
| 32AE4304 | MMNL | 可管理性监视器进程2 |
| 32AE082C | MMON | 可管理性监视器进程 |
| 32AECD54 | RECO | 分布式恢复 |
| 32AEC27C | SMON | 系统监视器进程 |
| 32AEB7A4 | CKPT | 检查点 |
| 32AEACCC | LGWR | 重做日志等 |
| 32AE41F4 | DBW0 | 数据库写入进程0 |
| 32AE971C | MMAN | 内存管理器 |
| 32AE8C44 | DIA0 | 可诊断性进程0 |
| 32AE816C | PSP0 | 进程生成器0 |
| 32AE7694 | DBRM | 数据库资源管理器 |
| 32AE6BB8 | DIAG | 可诊断性进程 |
| 32AE60C6 | GEN0 | 通用0 |
| 32AE560C | VKTM | 虚拟时间守护进程 |
| 32AE4B34 | PMON | 进程清理 |

17行已选中。

使用相同的init.ora，仅将MEMORY_TARGET替换为SGA_TARGET和PGA_AGGREGATE_TARGET，在Oracle 10g Release 2中，您可能只能看到12个：

```
ops$tkyle@ORA10gR2> select paddr, name, description
  2  from v$bgprocess
  3  where paddr <> '00'
  4  order by paddr desc
  5  /
```

| PADDR | NAME | DESCRIPTION |
|---|---|---|
| 23D27A4C | CJQ0 | 作业队列协调器 |
| 23D27508 | QMNC | AQ协调器 |
| 23D26990 | MMNL | 可管理性监视器进程2 |
| 23D26D34 | MMON | 可管理性监视器进程 |
| 23D25E18 | RECO | 分布式恢复 |
| 23D2585C | SMON | 系统监视器进程 |
| 23D252A0 | CKPT | 检查点 |
| 23D24CE4 | LGWR | 重做日志等 |
| 23D24728 | DBW0 | 数据库写入进程0 |
| 23D2416C | MMAN | 内存管理器 |
| 23D23B80 | PSP0 | 进程生成器0 |
| 23D23F54 | PMON | 进程清理 |

12行已选中。

请注意，启动实例时可能看不到所有这些进程，但其中大部分会存在。只有在ARCHIVELOG模式下并启用自动归档时，才会看到ARCn（归档进程）。只有在运行Oracle RAC（一种允许集群中不同机器上的多个实例挂载并打开同一物理数据库的Oracle配置）时，才会看到LMD0、LCKn、LMON和LMSn（关于这些进程的更多详细信息将在稍后介绍）进程。

**注意** 从Oracle 12c开始，在某些UNIX/Linux平台上，您可以使用进程和线程的混合模式。此功能通过将初始化参数THREADED_EXECUTION设置为TRUE（默认值为FALSE）来启用。根本没有任何变化——所有“进程”仍然存在，您只是可能无法通过操作系统ps命令看到它们，因为它们现在作为较大进程中的线程运行。

因此，图5-4大致描绘了启动Oracle实例并挂载和打开数据库时可能看到的情况。在Oracle实现多进程架构的操作系统上（例如UNIX/Linux系统），您可以物理上看到这些进程。启动实例后，我观察到以下内容：

```
$ ps -aef | grep ora_....$ORACLE_SID | grep -v grep
oracle 2776 1 0 10:33 ? 00:00:00 ora_pmon_ORA12CR1
oracle 2278 1 0 10:33 ? 00:00:00 ora_psp0_ORA12CR1
oracle 2280 1 0 10:33 ? 00:00:04 ora_vktm_ORA12CR1
oracle 2284 1 0 10:33 ? 00:00:00 ora_gen0_ORA12CR1
oracle 2286 1 0 10:33 ? 00:00:00 ora_mman_ORA12CR1
oracle 2290 1 0 10:33 ? 00:00:00 ora_diag_ORA12CR1
oracle 2292 1 0 10:33 ? 00:00:00 ora_dbrm_ORA12CR1
oracle 2294 1 0 10:33 ? 00:00:00 ora_vkrm_ORA12CR1
oracle 2297 1 0 10:33 ? 00:00:00 ora_dia0_ORA12CR1
oracle 2299 1 0 10:33 ? 00:00:00 ora_dbw0_ORA12CR1
oracle 2301 1 0 10:33 ? 00:00:00 ora_ckpt_ORA12CR1
oracle 2303 1 0 10:33 ? 00:00:00 ora_lg00_ORA12CR1
oracle 2305 1 0 10:33 ? 00:00:00 ora_lg01_ORA12CR1
oracle 2307 1 0 10:33 ? 00:00:00 ora_smon_ORA12CR1
oracle 2309 1 0 10:33 ? 00:00:00 ora_reco_ORA12CR1
oracle 2311 1 0 10:33 ? 00:00:00 ora_lreg_ORA12CR1
oracle 2313 1 0 10:33 ? 00:00:01 ora_asmn_ORA12CR1
oracle 2315 1 0 10:33 ? 00:00:00 ora_mmon_ORA12CR1
oracle 2327 1 0 10:33 ? 00:00:00 ora_p000_ORA12CR1
oracle 2329 1 0 10:33 ? 00:00:00 ora_p001_ORA12CR1
oracle 2331 1 0 10:33 ? 00:00:00 ora_tmon_ORA12CR1
oracle 2333 1 0 10:33 ? 00:00:00 ora_tt00_ORA12CR1
oracle 2335 1 0 10:33 ? 00:00:00 ora_smon_ORA12CR1
oracle 2337 1 0 10:33 ? 00:00:00 ora_fbda_ORA12CR1
oracle 2339 1 0 10:33 ? 00:00:00 ora_arc0_ORA12CR1
oracle 2343 1 0 10:33 ? 00:00:00 ora_cjq0_ORA12CR1
oracle 2345 1 0 10:33 ? 00:00:00 ora_p002_ORA12CR1
oracle 2347 1 0 10:33 ? 00:00:00 ora_p003_ORA12CR1
oracle 2349 1 0 10:33 ? 00:00:00 ora_p004_ORA12CR1
oracle 2351 1 0 10:33 ? 00:00:00 ora_p005_ORA12CR1
oracle 2353 1 0 10:33 ? 00:00:00 ora_p006_ORA12CR1
oracle 2355 1 0 10:33 ? 00:00:00 ora_p007_ORA12CR1
oracle 2383 1 0 10:33 ? 00:00:00 ora_m000_ORA12CR1
oracle 2385 1 0 10:33 ? 00:00:00 ora_qm02_ORA12CR1
oracle 2389 1 0 10:33 ? 00:00:00 ora_q002_ORA12CR1
oracle 2391 1 0 10:33 ? 00:00:00 ora_q003_ORA12CR1
oracle 2465 1 0 10:38 ? 00:00:00 ora_w004_ORA12CR1
```

