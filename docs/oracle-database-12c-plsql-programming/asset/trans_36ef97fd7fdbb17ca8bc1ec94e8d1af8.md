

与每个事务只能获得一个 TX 锁不同，我们可以根据修改的对象数量获得任意多个 TM 锁。这里有趣的是，TM 锁的 ID1 列是被 DML 锁定对象的对象 ID，因此很容易找到正在持有锁的对象。

关于 TM 锁的一个有趣的补充说明：系统中允许的 TM 锁总数由你配置（有关详细信息，请参阅 Oracle Database Reference 手册中的 DML_LOCKS 参数定义）。事实上，它可以设置为零。这并不意味着你的数据库变成了只读数据库（无锁），而是不允许 DDL。这在非常专业的应用中很有用，例如 RAC 实现，以减少否则会发生的实例间协调量。你也可以使用 ALTER TABLE <TABLENAME> DISABLE TABLE LOCK 命令按对象基础删除获得 TM 锁的能力。这是一种快速方法，使意外删除表变得更加困难，因为在删除表之前你必须重新启用表锁。它还可以用于检测由于我们之前讨论过的未索引外键而导致的全表锁。

## DDL 锁

DDL 锁在 DDL 操作期间会自动放置在对象上，以防止其他会话对其进行更改。例如，如果我执行 DDL 操作 ALTER TABLE T，表 T 通常会有一个排他 DDL 锁放置在其上，防止其他会话在此表上获取 DDL 锁和 TM 锁。

请注意，Oracle 11g 已修改了曾经是一条规则的内容。在过去，ALTER TABLE T 会有一个排他 DDL 锁放置在其上。在此示例中，表 T 防止其他会话执行 DDL 和获取 TM 锁（用于修改表的内容）。现在，许多 ALTER 命令可以在线执行——而不会阻止修改。

DDL 锁在 DDL 语句期间保持，并在之后立即释放。这实际上是通过始终将 DDL 语句包装在隐式提交（或提交/回滚对）中来完成的。因此，DDL 在 Oracle 中始终会提交。每个 CREATE、ALTER 等语句实际上都按此伪代码所示执行：

```
Begin
    Commit;
    DDL_STATEMENT
    Commit;
Exception
    When others then rollback;
End
```

因此，DDL 始终会提交，即使它不成功。DDL 以提交开始；请注意这一点。它首先提交，以便如果需要回滚，它不会回滚你的事务。如果你执行 DDL，它会使你执行的任何未完成工作变为永久，即使 DDL 不成功。如果你需要执行 DDL，但不希望它提交你现有的事务，你可以使用自治事务。

DDL 锁有三种类型：

- 排他 DDL 锁：这些锁防止其他会话在其上获取 DDL 锁或 TM（DML）锁。这意味着你可以在 DDL 操作期间查询表，但不能以任何方式修改它。
- 共享 DDL 锁：这些锁保护引用对象的结构免受其他会话的修改，但允许修改数据。
- 可解析锁：这些锁允许对象（例如共享池中缓存的查询计划）注册其对其他对象的依赖。如果你针对该对象执行 DDL，Oracle 将审查已注册依赖关系的对象列表并使其失效。因此，这些锁是可解析的——它们不会阻止 DDL 的发生。

大多数 DDL 会获取排他 DDL 锁。如果你发出如下语句：

```
Alter table t move;
```

在执行该语句期间，表 T 将不可用于修改。在此期间，可以使用 SELECT 查询表，但大多数其他操作都将被阻止，包括所有其他 DDL 语句。在 Oracle 中，某些 DDL 操作现在可以在没有 DDL 锁的情况下进行。例如，我可以发出以下语句：

```
Create index t_idx on t(x) ONLINE;
```

ONLINE 关键字修改了实际构建索引的方法。它不再获取排他 DDL 锁（从而防止数据修改），Oracle 只会尝试在表上获取低级别（模式 2）TM 锁。这将有效地阻止其他 DDL 进行，但允许 DML 正常发生。Oracle 通过在 DDL 语句期间记录对表所做的修改，并在完成 CREATE 操作时将这些更改应用到新索引来实现这一功能。这大大提高了数据的可用性。要亲自查看，你可以创建一个大小适中的表：

```
EODA@ORA12CRI> create table t as select * from all_objects;
```

```
Table created.
```

```
EODA@ORA12CRI> select object_id from user_objects where object_name = 'T';
```

```
OBJECT_ID
----------
244277
```

然后在该表上运行 create index：

```
EODA@ORA12CRI> create index t_idx on t(owner,object_type,object_name) ONLINE;
```

同时在另一个会话中运行此查询，以查看针对该新创建表所获取的锁（请记住，ID1=244277 特定于我的示例，你将需要使用你自己的对象 ID）。

```
EODA@ORA12CRI> select (select username
from v$session
where sid = v$lock.sid) username,
sid,
id1,
id2,
lmode,
request,
block, v$lock.type
from v$lock
where v$lock.id1 = 244277
```

| 用户名 | 会话 ID | ID1 | ID2 | 锁模式 | 请求 | 阻塞 | 类型 |
|---|---|---|---|---|---|---|---|
| EODA | 22 | 244277 | 0 | 3 | 0 | 0 | DL |
| EODA | 22 | 244277 | 0 | 3 | 0 | 0 | DL |
| EODA | 22 | 244277 | 0 | 2 | 0 | 0 | TM |
| EODA | 22 | 244277 | 0 | 4 | 0 | 0 | OD |

因此，这里我们看到针对我们的对象获取了四个锁。两个 DL 锁是直接加载锁。它们用于在索引创建期间防止直接路径加载到我们的基表中（这当然意味着，你不能同时直接路径加载表和创建索引）。OD 锁是一种首次出现在 Oracle 11g 中的锁类型（你在 10g 或 9i 中看不到该锁），它允许真正的在线 DDL。在过去（10g 及之前），在线 DDL 如 CREATE INDEX ONLINE 并非 100% 在线。它会在 CREATE 语句的开始和结束时获取锁——阻止其他并发活动（对基表数据的修改）。它大部分是在线的，但不完全是在线。从 11g 开始，CREATE INDEX ONLINE 命令是完全在线的；它不需要在命令的开始或结束时获取排他锁。实现这一功能的部分实现是引入了 OD（在线 DDL）锁；它在内部用于允许真正的在线 DDL 操作。

其他类型的 DDL 获取共享 DDL 锁。当你创建存储的、编译的对象（如过程和视图）时，这些锁会获取在依赖对象上。例如，如果你执行以下语句，在处理 CREATE VIEW 命令期间，将对 EMP 和 DEPT 两者放置共享 DDL 锁：

```
Create view MyView
as
select emp.empno, emp.ename, dept.deptno, dept.dname
from emp, dept
where emp.deptno = dept.deptno;
```

你可以修改这些表的内容，但不能修改它们的结构。

最后一种 DDL 锁是可解析锁。当你的会话解析一个语句时，会针对该语句引用的每个对象获取一个解析锁。获取这些锁是为了允许在共享池中使已解析、缓存的语句失效（刷新），以防引用对象被删除或以某种方式更改。

用于查看此信息的一个非常有价值的视图是 DBA_DDL_LOCKS。没有 V$ 视图。DBA_DDL_LOCKS 视图构建在更神秘的 X$ 表上，默认情况下，它可能未在你的数据库中安装。你可以通过运行目录 (ORACLE_HOME)/rdbms/admin 中的 catblock.sql 脚本来安装此视图和其他锁定视图。该脚本必须以用户 SYS 身份执行才能成功。执行该脚本后，你可以针对该视图运行查询。例如，在新连接的会话中，我可能会看到以下内容：

```
EODA@ORA12CR1> connect eoda/foo
Connected.
EODA@ORA12CR1> set linesize 1000
EODA@ORA12CR1> select session_id sid, owner, name, type,
2       mode_held held, mode_requested request
3   from dba_ddl_locks
4  where session_id = (select sid from v$mystat where rownum=1)
5  /
```

| 会话 ID | 所有者 | 名称 | 类型 | 持有模式 | 请求模式 |
|---|---|---|---|---|---|
| 22 | SYS | DBMS_OUTPUT | 正文 | 空 | 无 |
| 22 | SYS | DBMS_OUTPUT | 表/过程/类型 | 空 | 无 |
| 22 | EODA | EODA | 18 | 空 | 无 |
| 22 | SYS | DBMS_APPLICATION_INFO | 正文 | 空 | 无 |
| 22 | SYS | PLTBLM | 表/过程/类型 | 空 | 无 |
| 22 | SYS | DBMS_APPLICATION_INFO | 表/过程/类型 | 空 | 无 |
| 22 | SYS | EODA | 73 | 共享 | 无 |
| 22 | SYS | 数据库 | 18 | 空 | 无 |

已选取 8 行。

