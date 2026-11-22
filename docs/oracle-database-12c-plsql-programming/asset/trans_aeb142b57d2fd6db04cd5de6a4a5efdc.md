

在这种情况下，应该发生什么就不那么清楚了。如果错误发生在触发器 _after_ 触发之后，触发器的效果应该保留，还是不应该？也就是说，如果触发器触发并更新了 T2，但行没有插入到 T 中，结果应该是什么？显然，答案是如果行没有实际插入到 T 中，我们不希望 T2 中的 CNT 列递增。幸运的是，在 Oracle 中，来自客户端的原始语句——在这里是 INSERT INTO T——要么完全成功，要么完全失败。该语句是原子的。我们可以验证这一点，如下所示：

```
EODA@ORA12CR1> set serveroutput on
EODA@ORA12CR1> insert into t values (1);
I fired and updated 1 rows

1 row created.

EODA@ORA12CR1> insert into t values(-1);
I fired and updated 1 rows
insert into t values(-1)
*
ERROR at line 1:
ORA-02290: check constraint (EODA.SYS_C0061484) violated

EODA@ORA12CR1> select * from t2;

| CNT |
|-----|
| 1 |
```

> 注意 当使用 Oracle9i Release 2 及更早版本的 SQL*Plus 时，为了查看触发器是否触发，需要在第二个 INSERT 之后添加一行代码 EXEC NULL。这是因为在这些版本中，SQL*Plus 在失败的 DML 语句后不会检索和显示 DBMS_OUTPUT 信息。在 Oracle 10g 及更高版本中，它会这样做。

因此，有一行成功插入到了 T 中，我们如期收到了消息 I fired and updated 1 rows。下一个 INSERT 语句违反了我们在 T 上的完整性约束。DBMS_OUTPUT 消息出现了——T 上的触发器确实触发了，我们有证据证明这一点。触发器成功执行了对 T2 的更新。我们可能期望 T2 现在的值为 2，但我们看到它的值为 1。Oracle 使原始 INSERT 变为原子的——原始 INSERT INTO T 是该语句，而该原始 INSERT INTO T 的任何副作用都被视为该语句的一部分。

Oracle 通过在每次数据库调用周围静默包装一个 SAVEPOINT 来实现语句级原子性。前面的两个 INSERT 实际上被这样处理：

```
Savepoint statement1;
Insert into t values ( 1 );
If error then rollback to statement1;
Savepoint statement2;
Insert into t values ( -1 );
If error then rollback to statement2;
```

对于习惯使用 Sybase 或 SQL Server 的程序员来说，起初这可能会让人困惑。在这些数据库中，情况正好相反。在这些系统中，触发器独立于触发语句执行。如果它们遇到错误，触发器必须显式回滚自己的工作，然后引发另一个错误以回滚触发语句。否则，即使触发语句或语句的其他部分最终失败，触发器完成的工作也可能会持续存在。

在 Oracle 中，这种语句级原子性会延伸到必要的深度。在前面的示例中，如果 INSERT INTO T 触发一个更新另一个表的触发器，而该表又有一个触发器从另一个表删除数据（依此类推），那么要么所有工作都成功，要么都不成功。您不需要编写任何特殊代码来确保这一点；它就是这样工作的。

## 过程级原子性

值得注意的是，Oracle 还将 PL/SQL 块视为语句。请考虑以下存储过程和示例表的重置：

```
EODA@ORA12CR1> create or replace procedure p
  2  as
  3  begin
  4    insert into t values ( 1 );
  5    insert into t values ( -1 );
  6  end;
  7  /
Procedure created.

EODA@ORA12CR1> delete from t;
0 rows deleted.

EODA@ORA12CR1> update t2 set cnt = 0;
1 row updated.

EODA@ORA12CR1> commit;
Commit complete.

EODA@ORA12CR1> select * from t;
no rows selected

EODA@ORA12CR1> select * from t2;

| CNT |
|-----|
| 0 |
```

因此，我们有一个已知会失败的过程，在这种情况下第二个 INSERT 总是会失败。让我们看看运行该存储过程时会发生什么：

```
EODA@ORA12CR1> begin
  2    p;
  3  end;
  4  /
I fired and updated 1 rows
I fired and updated 1 rows
begin
*
ERROR at line 1:
ORA-02290: check constraint (EODA.SYS_C0061484) violated
ORA-06512: at "EODA.P", line 5
ORA-06512: at line 2

EODA@ORA12CR1> select * from t;
no rows selected

EODA@ORA12CR1> select * from t2;

| CNT |
|-----|
| 0 |
```

如您所见，Oracle 将存储过程调用视为原子语句。客户端提交了一段代码块——BEGIN P; END;——Oracle 在其周围包装了一个 SAVEPOINT。由于 P 失败，Oracle 将数据库恢复到调用之前的状态。

> 注意 前面的行为——语句级原子性——依赖于 PL/SQL 例程不执行任何提交或回滚。我的观点是，COMMIT 和 ROLLBACK 一般不应在 PL/SQL 中使用；调用 PL/SQL 存储过程的调用者是唯一知道事务何时完成的人。在开发的 PL/SQL 例程中发出 COMMIT 或 ROLLBACK 是一种不良的编程实践。

现在，如果我们提交一个略有不同的块，将会得到完全不同的结果：

```
EODA@ORA12CR1> begin
2 p;
3 exception
4 when others then
5 dbms_output.put_line ('Error!!!! ' || sqlerrm );
6 end;
7 /
I fired and updated 1 rows
I fired and updated 1 rows
I fired and updated 1 rows
Error!!!! ORA-02290: check constraint (EODA.SYS_C0061484) violated
PL/SQL procedure successfully completed.

EODA@ORA12CR1> select * from t;

| X |
|-----|
| 1 |

EODA@ORA12CR1> select * from t2;

| CNT |
|-----|
| 1 |

EODA@ORA12CR1> rollback;
Rollback complete.
```

在这里，我们运行了一段忽略任何和所有错误的代码块，结果的差异巨大。与第一次调用 P 未造成任何更改不同，这次第一个 INSERT 成功，T2 中的 CNT 列相应递增。Oracle 认为客户端提交的块是“语句”。该语句通过自行捕获和忽略错误而成功，因此 IF error then rollback... 没有生效，Oracle 在执行后也没有回滚到 SAVEPOINT。因此，P 执行的部分工作被保留了。之所以在第一处保留这些部分工作，是因为 P 内部具有语句级原子性：P 中的每个语句都是原子的。当 P 提交其两个 INSERT 语句时，P 成为 Oracle 的客户端。每个 INSERT 要么完全成功，要么完全失败。这一点可以从以下事实得到证明：我们可以看到 T 上的触发器触发了两次并更新了 T2 两次，但 T2 中的计数仅反映了一次 UPDATE。在 P 中执行的第二个 INSERT 周围有一个隐式 SAVEPOINT。

## “WHEN OTHERS” 子句

我认为几乎所有包含 WHEN OTHERS 异常处理程序但不包含 RAISE 或 RAISE_APPLICATION_ERROR 以重新引发异常的代码都是 bug。它会静默忽略错误并更改事务语义。捕获 WHEN OTHERS 并将异常转换为老式返回代码会更改数据库应有的行为。

事实上，当 Oracle 11g Release 1 还在绘图板上时，我被允许提交三个 PL/SQL 新功能请求。我抓住了这个机会，我的第一个建议简单地是“从语言中删除 WHEN OTHERS 子句”。我的理由很简单：我看到的开发人员引入的 bug 最常见的原因——最常见的原因——是未跟随 RAISE 或 RAISE_APPLICATION_ERROR 的 WHEN OTHERS。我认为没有这个语言特性，世界会更安全。PL/SQL 实现团队当然无法做到这一点，但他们做了次好的事情。他们使得如果您有一个未跟随 RAISE 或 RAISE_APPLICATION_ERROR 调用的 WHEN OTHERS，PL/SQL 会生成编译器警告。例如：

```
EODA@ORA12CR1> alter session set
2 PLSQL_Warnings = 'enable:all'.
3 /
Session altered.

EODA@ORA12CR1> create or replace procedure some_proc ( p_str in varchar2 )
2 as
3 begin
4 dbms_output.put_line( p_str );
5 exception
6 when others
```

