

## Shared

共享锁（S）允许事务使用 SELECT 语句读取数据。其他连接同时也被允许读取数据；但是，在共享锁释放之前，不允许任何事务修改数据。

## Update

更新锁（U）在修改数据之前获取。如果事务修改某一行，则更新锁会升级为排他锁；否则，它会转换为共享锁。同一时间只有一个事务可以对资源获取更新锁。使用更新锁可以防止多个连接拥有共享锁并最终想要使用排他锁修改资源。共享锁与其他共享锁兼容，但与更新锁不兼容。

## Exclusive

排他锁（X）完全锁定资源，禁止任何类型的访问（包括读取）。当通过 INSERT、UPDATE 和 DELETE 语句修改数据时，会发出排他锁。

## Schema

架构修改锁（Sch-M）在执行数据定义语言语句（例如 CREATE TABLE、CREATE INDEX、ALTER TABLE 等）时获取。架构稳定性锁（Sch-S）在编译存储过程时获取。

## Bulk Update

批量更新锁（BU）在使用 TABLOCK 提示向表中执行批量复制数据时使用。这些锁在向表中批量复制数据时可提高性能；但是，它们通过有效禁用任何其他连接读取或修改表中的数据来降低并发性。

## (I) Can we suggest locking hints to SQL Server?

我们可以向 SQL Server 建议锁定提示吗？

我们可以提供锁定提示，帮助你覆盖 SQL Server 做出的默认决策。例如，你可以在 UPDATE 语句中指定 ROWLOCK 提示，说服 SQL Server 锁定该数据修改影响的每一行。是否明智这样做是另一回事；如果你的 UPDATE 影响了受影响表中 95% 的行，会发生什么？如果表包含 1000 行，则 SQL Server 必须获取 950 个单独的锁，与获取单个表锁相比，这可能会占用更多内存。因此，在将代码中大量添加 ROWLOCK 之前，请三思而后行。

## (I) What is LOCK escalation?

什么是锁升级？

锁升级是将低级别锁（如行锁、页锁）转换为高级别锁（如表锁）的过程。每个锁都是一个内存结构，锁太多意味着锁占用的内存更多。为防止这种情况发生，SQL Server 会将许多细粒度锁升级为较少的粗粒度锁。锁升级阈值在 SQL Server 6.5 中是可定义的，但从 SQL Server 7.0 开始，它由 SQL Server 动态管理。

## (B) What are the different ways of moving data between databases in SQL Server?

在 SQL Server 中移动数据库之间数据的不同方式有哪些？

有很多可用选项；你需要根据自己的要求选择选项。你可用的一些选项包括：BACKUP/RESTORE、分离和附加数据库、复制、DTS、BCP、日志传送、INSERT..SELECT、SELECT..INTO、创建 INSERT 脚本以生成数据。

## (I) What are advantages of SQL 2000 over SQL 7.0?

SQL 2000 相对于 SQL 7.0 有哪些优势？

- 用户定义函数：用户定义函数（UDF） - 可以使用一个或多个 Transact-SQL 语句来封装代码以供重用。用户定义函数无法对数据进行永久更改或修改数据库表。UDF 只能更改 UDF 的本地对象，例如本地游标或变量。

- 分布式分区视图：分布式分区视图允许你将表水平分区到多个服务器上。因此，你可以将一个数据库服务器扩展为一组相互协作的数据库服务器，以提供与数据库服务器集群相同的性能水平。由于分布式分区视图，SQL Server 2000 现在在 TPC-C 测试中排名第一。

- 新数据类型：这些包括：bigint（8 字节整数类型）；sql_variant（允许存储不同数据类型数据的数据类型）；以及 table 数据类型（允许应用程序暂时存储结果以供以后使用）。

- INSTEAD OF 和 AFTER 触发器：SQL Server 2000 中有 INSTEAD OF 和 AFTER 触发器。INSTEAD OF 触发器在 INSERT、UPDATE 或 DELETE 触发操作之前执行，而不是执行该操作。AFTER 触发器在触发操作之后执行。

- 级联引用完整性约束：CREATE TABLE 和 ALTER TABLE 语句的 REFERENCES 子句中有新的 ON DELETE 和 ON UPDATE 子句。ON DELETE 子句控制当你尝试删除现有外键所指向的行时采取什么操作。ON UPDATE 子句定义当你尝试更新现有外键所指向的候选键值时采取什么操作。

- ON DELETE 和 ON UPDATE 子句有两个选项：

- NO ACTION：NO ACTION 指定删除/更新操作会因错误而失败。

- CASCADE：CASCADE 指定所有指向被删除/更新行的外键的行也会被删除和更新。

- 32 个 CPU 和 64GB 内存支持：在 Windows 2000 DataCenter 下运行的 SQL Server 2000 Enterprise Edition 可支持最多 32 个 CPU 和最多 64GB 的物理内存（RAM）。

- XML 支持：SQL Server 2000 可以使用 XML 在数据库中插入、更新和删除值，并且数据库引擎可以将数据作为可扩展标记语言（XML）文档返回。

## (B) What is the difference between a HAVING CLAUSE and a WHERE CLAUSE?

HAVING 子句和 WHERE 子句有什么区别？

你可以在查询中将 HAVING 子句与 GROUP BY 函数一起使用，而 WHERE 子句应用于每一行，在它们成为查询中 GROUP BY 函数的一部分之前。

## (B) What is the difference between UNION and UNION ALL SQL syntax?

UNION 和 UNION ALL SQL 语法有什么区别？

UNION SQL 语法用于从两个表中选择信息。但它只从两个表中选择不同的记录，而 UNION ALL 从两个表中选择所有记录。

注意：所选记录应具有相同的数据类型，否则语法将无法工作。

## (I) How can you raise custom errors from stored procedure?

如何从存储过程引发自定义错误？

RAISERROR 语句用于生成临时错误消息或检索存储在 sysmessages 表中的自定义消息。你可以将此语句与前一节中介绍的错误处理代码一起使用，以在应用程序中实现自定义错误消息。该语句的语法如下所示。

```
RAISERROR ( {msg_id | msg_str } ,{severity, state } [ ,argument [ ,...n ] ] ) [ WITH option [ ,...n ] ]
```

该语句各组件的说明如下。

- msg_id：错误消息的 ID，存储在 sysmessages 的 error 列中。

- msg_str：sysmessages 中不包含的自定义消息。

- severity：与错误关联的严重级别。有效值为 0–25。严重级别 0–18 可供任何用户使用，但 19–25 仅可供固定服务器角色 sysadmin 的成员使用。使用 19–25 级别时，需要 WITH LOG 选项。

- state：指示错误调用状态的值。有效值为 0–127。SQL Server 不使用此值。

- Argument, ...：用于自定义消息的一个或多个变量。例如，你可以传递当前进程 ID（@@SPID），以便在消息中显示。

- WITH option, ...：可与此可选参数一起使用的三个值如下所述。

- LOG：强制将错误记录到 SQL Server 错误日志和 NT 应用程序日志中。

- NOWAIT：将消息立即发送到客户端。

- SETERROR：将 @@ERROR 设置为消息的唯一 ID 或 50,000。

该语句可用的选项数量使其看起来复杂，但实际上很容易使用。以下展示了如何创建严重级别为 10、状态为 1 的临时消息。

```
RAISERROR ('An error occurred updating the NonFatal table',10,1)
```

结果

An error occurred updating the NonFatal table

该语句不必与其他代码一起使用，但为了我们的目的，它将与前面介绍的错误处理代码一起使用。以下修改 ps_NonFatal_INSERT 过程以使用 RAISERROR。

```
USE tempdb
go
ALTER PROCEDURE ps_NonFatal_INSERT
@Column2 int =NULL
AS
DECLARE @ErrorMsgID int
INSERT NonFatal VALUES (@Column2).
SET @ErrorMsgID =@@ERROR
IF @ErrorMsgID <>0
BEGIN
    RAISERROR ('An error occurred updating the NonFatal table',10,1)
END
```

当对过程进行产生错误的调用时，自定义消息会传递到客户端。以下显示了 Query Analyzer 生成的输出。

## (I) What is ACID fundamental? What are transactions in SQL SERVER?

什么是 ACID 基础？SQL SERVER 中的事务是什么？

事务是作为单个逻辑工作单元执行的一系列操作。逻辑工作单元必须表现出四个属性，称为 ACID（原子性、一致性、隔离性和持久性）属性，才能作为事务：

### Atomicity

- 事务必须是原子工作单元；要么执行其所有数据修改，要么都不执行。

### Consistency

- 事务完成后，必须使所有数据处于一致状态。在关系数据库中，必须将所有规则应用于事务的修改以维护所有数据完整性。所有内部数据结构（例如 B-tree 索引或双向链表）在事务结束时必须正确。

### Isolation

- 并发事务所做的修改必须与任何其他并发事务所做的修改隔离。事务要么看到另一个并发事务修改前的数据状态，要么看到第二个事务完成后的数据，但看不到中间状态。这被称为可串行化，因为它能够重新加载起始数据并重放一系列事务，使数据最终处于原始事务执行后的相同状态。

