deferred until either you execute a `SET CONSTRAINTS IMMEDIATE` statement or you execute a `COMMIT` or `ROLLBACK` statement. So you surround the previous two `UPDATE` statements with `SET CONSTRAINTS` statements. The code looks like this:

```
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

This procedure defers all constraints. If you insert new rows into DEPT, the primary keys won’t be checked: you’ve removed protection that you may want to keep. Instead, you should specify the constraints that you want to defer. To do this, name the constraints when you create them:

```
CREATE TABLE DEPT
    (DeptNo CHAR(5),
     DeptName CHAR(20),
     Payroll DECIMAL(15,2),
     Constraint PayEqSumsal
     CHECK (Payroll = (SELECT SUM(Salary)
                       FROM EMPLOYEE E
                       WHERE E.DeptNo = DEPT.DeptNo)) ;
```

With constraint names in place, you can then reference your constraints individually:

```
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

Without a constraint name in the `CREATE` statement, SQL generates one implicitly. That implicit name is in the schema information (catalog) tables. But specifying the names explicitly is more straightforward.