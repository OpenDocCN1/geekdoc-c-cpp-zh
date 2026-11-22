

## 多项选择题

**11. 以下哪些是 dbms_sql 包中的过程？（可多选）**
A. bind_array
B. bind_variable
C. fetch_rows
D. is_open
E. parse

**12. 以下哪些是 dbms_sql 包中的函数？（可多选）**
A. bind_array
B. execute_and_fetch
C. fetch_rows
D. is_open
E. parse

**13. 以下哪些是包常量？（可多选）**
A. NATIVE 常量
B. V6 常量
C. V7 常量
D. V8 常量
E. 以上全部

**14. 以下哪些是 dbms_sql 支持的集合基础标量类型？（可多选）**
A. BLOB 数据类型
B. CLOB 数据类型
C. BINARY_DOUBLE 数据类型
D. BINARY_FLOAT 数据类型
E. TIMESTAMP 数据类型

**15. 以下哪些 dbms_sql 函数或过程执行查询？（可多选）**
A. parse_and_execute 过程
B. parse_and_execute 函数
C. execute 函数
D. execute_and_fetch 函数
E. execute_fetch_all 函数

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_627_0.png)

## 第三部分

## 附录和术语表

本页已故意留空

## 附录 A

### Oracle 数据库入门

本附录首先向您介绍 Oracle 数据库架构的一般概念。随后描述如何启动和停止数据库实例和数据库监听器，如何使用 Oracle SQL*Plus 和 Oracle SQL Developer，以及如何调优和跟踪 SQL。如果您负责管理 Oracle 数据库实例，学习这些基本技能至关重要，除非您已经具备一些 Oracle 数据库管理员（DBA）的经验。

本附录按以下顺序介绍前述内容：

- Oracle 数据库架构
- 启动和停止 Oracle Database 12c 服务器
- 启动和停止 Oracle 监听器
- 多版本并发控制
- 定义者权限和调用者权限
- SQL 交互式和批处理
- 数据库管理
- SQL 调优
- SQL 跟踪

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_630_0.png)

> 注意
> 要全面了解 Oracle 数据库产品堆栈的管理，请参阅 Bob Bryla 编著的 Oracle Database 12c DBA Handbook（Oracle Press，2014）。此外，Oracle 的在线文档库在 Oracle Database 2 Day DBA 12c 手册中提供了 Oracle 数据库管理的逐步说明，并在 Oracle Database Administrator's Guide 12c 中对 Oracle 数据库管理进行了深入探讨。

本附录假设您会按顺序阅读，因此每个部分可能会引用前面介绍过的内容。当然，如果您已经了解前面的材料，可以跳转到感兴趣的部分。

## Oracle 数据库架构

Oracle Database 12c 数据库有三个版本：

- Oracle Database 12c Express Edition (XE)，Standard Edition 的免费受限版本
- Oracle Database 12c Standard Edition (SE)，最畅销的版本
- Oracle Database 12c Enterprise Edition (EE)，功能齐全的产品

Oracle Database 12c 中最重要的架构变更是将数据库分为两部分：容器数据库（CDB）和一个或多个可插拔数据库（PDB）。数据目录包含对标准目录的引用，使用 Oracle Database Configuration Assistant (DBCA) 实用程序添加 PDB 时，将通过配置同步数据目录。

您可以使用以下查询集来探索有关 CDB 的新信息：

```
COLUMN db_name FORMAT A20
COLUMN cdb FORMAT A3
COLUMN auth_id FORMAT A10
COLUMN user_id FORMAT A10
COLUMN container FORMAT A10,
SELECT
sys_context('userenv', 'db_name') AS db_name
,
(SELECT cdb FROM v$database) AS cdb
,
sys_context('userenv', 'authenticated_identity') AS auth_id
,
sys_context('userenv', 'current_user') AS user_id
,
NVL(sys_context('userenv', 'con_name'), 'NON-CDB') AS container
FROM dual;
```

它从示例 Oracle Database 12c 安装中返回以下内容：

| DB_NAME | CDB | AUTH_ID | USER_ID | CONTAINER |
|---|---|---|---|---|
| orcl | YES | system | SYSTEM | CDB$ROOT |

您可以使用以下查询深入了解 PDB：

```
COLUMN restricted FORMAT A10
SELECT
v.name
,
v.open_mode
,
NVL(v.restricted, 'n/a') AS restricted
,
d.status
FROM v$PDBs v INNER JOIN db_pdbs d USING(guid)
ORDER BY v.create_scn;
```

它从示例 Oracle Database 12c 安装中返回以下内容：

| NAME | OPEN_MODE | RESTRICTED | STATUS |
|---|---|---|---|
| PDB$SEED | READ ONLY | NO | NORMAL |
| PDBORCL | MOUNTED | n/a | NORMAL |

Oracle Database 12c 的三个版本都包含所有标准关系数据库管理系统组件、嵌入式 Java、集合类型以及 PL/SQL 运行时引擎，这些是 Oracle 在数据库行业脱颖而出的关键。这些组件使任何这些 Oracle 数据库管理系统都能管理从小型到大型的数据存储库，并持续访问由多个用户并发请求的数据。Oracle Database 12c Enterprise Edition 还包含许多支持高级上下文和对象管理的功能。

Oracle 数据库管理系统的组件可分为两组服务：

- 数据存储库（又称数据库）提供 SQL 接口，可访问表或结果集中一行或多行的任何列值。结果集是单个表的选定值，或多个表之间连接的结果（SQL 连接在附录 B 中描述）。表是持久的二维集合，按定义结构的行组织。在数据库实例中定义和创建表时，会创建这些结构。当数据库包含跟踪结构定义的数据目录时，它就是关系数据库。

- **程序**使您能够管理和访问数据存储库，从而提供管理该数据存储库的基础架构。数据存储库与支持程序的组合称为数据库实例，因为程序处理和管理数据存储库及数据目录。数据目录存储关于数据的信息，即元数据。数据目录还定义数据库管理系统程序将如何访问和管理用户定义的数据库。程序是管理物理文件的物理输入和输出以及其他所需处理活动的后台进程。打开关系数据库实例将启动这些后台进程。

集成数据存储库和管理程序需要一种关系编程语言，该语言（a）具有线性结构，（b）可以交互式访问或在过程式程序中访问，（c）支持数据定义、操作和查询活动。结构化查询语言 (SQL) 是 Oracle 数据库和大多数其他关系数据库产品使用的关系编程语言。

附录 B 介绍如何使用 Oracle SQL。像任何口语或书面语言一样，SQL 有许多方言。Oracle Database 12c 产品支持两种 SQL 方言。一种是 Oracle 专有的 SQL 语法，另一种是 ANSI 1999 SQL 标准。SQL 语言为用户提供高级定义、集合式插入、更新和删除操作，以及选择数据的功能。SQL 被视为高级语言，因为它使您能够在不处理物理文件访问细节的情况下访问数据。

数据目录是映射定义其他数据库表、视图、存储过程和结构的数据的表。数据库管理系统定义框架，规定哪些内容可以包含在数据目录中以支持数据库实例。数据库管理系统还使用 SQL 来定义、访问和维护数据目录。在 SQL 接口和服务于 SQL 命令的后台进程之下，数据库管理系统包含一组管理事务控制的库程序。这些服务保证多用户数据库中的事务符合 ACID 要求。

符合 ACID 要求的事务具有原子性、一致性、隔离性和持久性。原子性意味着事务的每一部分都要完成，或者任何部分都不完成。一致性意味着无论事务是串行运行还是并发运行，结果都相同。隔离性意味着更改在提交操作使其永久化之前对任何其他会话不可见。持久性意味着事务在结束时写入永久存储。

图 A-1 显示了 Oracle 数据库实例的架构。如您所见，它包括一个共享内存段，即系统全局区 (SGA)、活动后台进程和文件。SGA 包含各种缓冲内存区域，用于处理数据库中的查询、插入、更新和删除语句。接下来描述的活动后台进程支持数据库实例。支持数据库实例的文件可分为三个部分——包含实例变量的文件、包含物理数据和数据目录文件的文件，以及包含控制文件、日志文件和归档文件的文件。

有五个必需的 Oracle 数据库实例后台进程，如下所示，并附有它们执行的服务描述：

- **进程监视器 (PMON)** 在进程失败后通过回滚事务、释放数据库锁和资源以及重新启动已终止的进程来清理实例。

- **系统监视器 (SMON)** 通过打开数据库、从在线重做日志文件滚前更改以及回滚未提交的事务来管理系统恢复。SMON 还合并空闲空间并释放临时段。

