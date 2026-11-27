

你可以使用如下代码使执行回滚到该保存点：

```
ROLLBACK TO SAVEPOINT savepoint_name ;
```

某些 SQL 实现可能不包含 SAVEPOINT 语句。如果你的实现属于此类，则无法使用它。

## 事务中的约束

确保数据库中数据的有效性，不仅仅是确保数据类型正确。例如，某些列可能永远不应包含空值，而其他列可能只能包含特定范围内的值。此类限制即为约束，如第 5 章所述。

约束与事务相关，因为它们可能会阻止你执行想要的操作。例如，假设你想向包含带有 NOT NULL 约束的列的表中添加数据。添加记录的一种常见方法是先向表中追加一个空行，然后稍后再向其中插入值。然而，某列上的 NOT NULL 约束会导致追加操作失败。SQL 不允许你添加在带有 NOT NULL 约束的列中具有空值的行，即使你计划在事务结束前向该列添加数据。为解决此问题，SQL 允许你将约束指定为 DEFERRABLE 或 NOT DEFERRABLE。

NOT DEFERRABLE 约束会立即应用。你可以将 DEFERRABLE 约束设置为最初 DEFERRED 或 IMMEDIATE。如果将 DEFERRABLE 约束设置为 IMMEDIATE，它的行为类似于 NOT DEFERRABLE 约束——会立即应用。如果将可延迟约束设置为 DEFERRED，则不强制执行。（不，你的代码并非态度有问题；它只是在执行指令。）

要追加空记录或执行可能违反 DEFERRABLE 约束的其他操作，可以使用类似于以下的语句：

```
SET CONSTRAINTS ALL DEFERRED ;
```

该语句将所有 DEFERRABLE 约束置于 DEFERRED 状态。它不影响 NOT DEFERRABLE 约束。在执行完所有可能违反约束的操作——并且表达到不违反约束的状态后——你可以重新应用它们。重新应用约束的语句如下：

```
SET CONSTRAINTS ALL IMMEDIATE ;
```

如果你犯了错误且任何约束仍然被违反，则该语句生效后你会立即发现。

如果你没有显式将 DEFERRED 约束设置为 IMMEDIATE，则在你尝试 COMMIT 事务时，SQL 会为你执行此操作。如果此时仍存在违规情况，事务不会 COMMIT；相反，SQL 会给你一个错误消息。

SQL 对约束的处理可保护你免于输入无效数据（或无效的数据缺失，这同样重要），同时在事务仍处于活动状态时，赋予你临时违反约束的灵活性。

考虑一个工资示例，以了解能够延迟约束应用的重要性。

假设 EMPLOYEE 表包含 EmpNo、EmpName、DeptNo 和 Salary 列。EMPLOYEE.DeptNo 是引用 DEPT 表的外键。还假设 DEPT 表包含 DeptNo 和 DeptName 列。DeptNo 是主键。

此外，你希望拥有一个类似于 DEPT 的表，该表还包含一个 Payroll 列，用于存储每个部门员工 Salary 值的总和。

假设你使用的 DBMS 支持此 SQL 标准功能，可以使用以下视图创建此表的等效项：

```sql
CREATE VIEW DEPT2 AS
SELECT D.*, SUM(E.Salary) AS Payroll
FROM DEPT D, EMPLOYEE E
WHERE D.DeptNo = E.EmpNo
GROUP BY D.DeptNo ;
```

你也可以按如下方式定义相同的视图：

```sql
CREATE VIEW DEPT3 AS
SELECT D.*,
(SELECT SUM(E.Salary)
FROM EMPLOYEE E
WHERE D.DeptNo = E.DeptNo) AS Payroll
FROM DEPT D ;
```

但是，假设出于效率考虑，你不希望每次引用 DEPT.Payroll 时都计算 SUM。相反，你希望在 DEPT 表中存储一个实际的 Payroll 列。然后，每次更改 Salary 时都会更新该列。

为确保 Salary 列的准确性，可以在表定义中包含一个 CONSTRAINT：

```sql
CREATE TABLE DEPT
(DeptNo CHAR(5),
DeptName CHAR(20),
Payroll DECIMAL(15,2),
CHECK (Payroll = (SELECT SUM(Salary)
FROM EMPLOYEE E
WHERE E.DeptNo= DEPT.DeptNo)));
```

现在，假设你想将员工 123 的 Salary 增加 100。可以使用以下更新操作：

```sql
UPDATE EMPLOYEE
SET Salary = Salary + 100
WHERE EmpNo = '123' ;
```

采用此方法，你还必须记住执行以下操作：

```sql
UPDATE DEPT D
SET Payroll = Payroll + 100
WHERE D.DeptNo = (SELECT E.DeptNo
FROM EMPLOYEE E
WHERE E.EmpNo = '123') ;
```

（你使用子查询来引用员工 123 的 DeptNo。）

但是存在一个问题。约束在每条语句后都会被检查。原则上，所有约束都会被检查。在实践中，实现仅检查引用语句修改的值的约束。

在第一个前述 UPDATE 语句之后，实现会检查引用该语句修改的任何值的所有约束。这包括 DEPT 表中定义的约束，因为该约束引用了 EMPLOYEE 表的 Salary 列，而 UPDATE 语句正在修改该列。在第一个 UPDATE 语句之后，该约束被违反。你假设在执行 UPDATE 语句之前数据库是正确的，且 DEPT 表中的每个 Payroll 值等于 EMPLOYEE 表中对应列的 Salary 值之和。当第一个 UPDATE 语句增加一个 Salary 值时，这种等式不再成立。第二个 UPDATE 语句纠正了这一点——并再次使数据库值处于约束为 True 的状态。在两次更新之间，约束为 False。

SET CONSTRAINTS DEFERRED 语句允许你暂时禁用或挂起所有约束，或仅指定的约束。约束会被延迟，直到你执行 `SET CONSTRAINTS IMMEDIATE` 语句或执行 `COMMIT` 或 `ROLLBACK` 语句。因此，你使用 `SET CONSTRAINTS` 语句包围前两个 `UPDATE` 语句。代码如下：

```sql
SET CONSTRAINTS DEFERRED ;
UPDATE EMPLOYEE
    SET Salary = Salary + 100
    WHERE EmpNo = '123' ;
UPDATE DEPT D
    SET Payroll = Payroll + 100
    WHERE D.DeptNo = (SELECT E.DeptNo
                      FROM EMPLOYEE E
                      WHERE E.EmpNo = '123' ) ;
SET CONSTRAINTS IMMEDIATE ;
```

此过程会延迟所有约束。如果你向 DEPT 插入新行，主键将不会被检查：你移除了可能希望保留的保护。相反，你应该指定要延迟的约束。为此，在创建约束时为其命名：

```sql
CREATE TABLE DEPT
    (DeptNo CHAR(5),
     DeptName CHAR(20),
     Payroll DECIMAL(15,2),
     Constraint PayEqSumsal
     CHECK (Payroll = (SELECT SUM(Salary)
                       FROM EMPLOYEE E
                       WHERE E.DeptNo = DEPT.DeptNo)) ;
```

在有了约束名称后，你可以单独引用你的约束：

```sql
SET CONSTRAINTS PayEqSumsal DEFERRED;
UPDATE EMPLOYEE
    SET Salary = Salary + 100
    WHERE EmpNo = '123' ;
UPDATE DEPT D
    SET Payroll = Payroll + 100
    WHERE D.DeptNo = (SELECT E.DeptNo
                      FROM EMPLOYEE E
                      WHERE E.EmpNo = '123' ) ;
SET CONSTRAINTS PayEqSumsal IMMEDIATE;
```

如果在 `CREATE` 语句中没有约束名称，SQL 会隐式生成一个。该隐式名称位于架构信息（目录）表中。但显式指定名称更为直接。

现在假设你在第二个 UPDATE 语句中错误地指定了增量值 1000。由于约束已被延迟，该值在 UPDATE 语句中是允许的。但是，当你执行 SET CONSTRAINTS . . . IMMEDIATE 时，将检查指定的约束。如果它们失败，SET CONSTRAINTS 会引发异常。如果你执行 COMMIT 而不是 SET CONSTRAINTS . . . IMMEDIATE 语句，并且发现约束为 False，则 COMMIT 会改为执行 ROLLBACK。

![](img/53aa434bb0522d8a751315156b105fa3_346_0.png)

结论：你只能在事务内延迟约束。当事务由 ROLLBACK 或 COMMIT 终止时，约束既被启用又被检查。SQL 的延迟约束功能旨在在事务内使用。如果使用得当，终止的事务不会创建任何对其他事务可用的违反约束的数据。

