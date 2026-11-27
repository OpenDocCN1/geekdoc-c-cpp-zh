

语句。如果处理程序操作成功完成，则执行处理程序效果。以下是三种可能的处理程序效果列表：

- CONTINUE：在导致调用处理程序的语句之后立即继续执行。
- EXIT：在包含处理程序的复合语句之后继续执行。
- UNDO：撤销复合语句中先前语句的工作，然后在包含处理程序的语句之后继续执行。

如果处理程序可以纠正调用处理程序的任何问题，则CONTINUE效果可能合适。如果处理程序未修复问题，但对复合语句所做的更改不需要撤销，则EXIT效果可能合适。如果您希望将数据库恢复到复合语句开始执行之前的状态，则UNDO效果合适。请参阅以下示例：

```
BEGIN ATOMIC
  DECLARE constraint_violation CONDITION
    FOR SQLSTATE VALUE '23000' ;
  DECLARE UNDO HANDLER
    FOR constraint_violation
    RESIGNAL ;
  INSERT INTO students (StudentID, Fname, Lname)
    VALUES (:sid, :sname, :lname) ;
  INSERT INTO roster (ClassID, Class, StudentID)
    VALUES (:cid, :cname, :sid) ;
END ;
```

如果任一INSERT语句导致约束违规，例如尝试添加具有重复表中已有主键的主键的记录，则SQLSTATE将采用值'23000'，从而将constraint_violation条件设置为真值。此操作会导致处理程序撤销任一INSERT命令对任何表所做的任何更改。RESIGNAL语句将控制权移交回调用当前正在执行的过程的过程。

如果两个INSERT语句都成功执行，则执行继续进行END关键字之后的语句。

每当处理程序的效果为UNDO时，ATOMIC关键字均为必需。对于效果为CONTINUE或EXIT的处理程序，则不是这种情况。

### 未处理的条件

在前一节的示例中，请考虑这种可能性：如果发生了返回非'23000'的SQLSTATE值的异常，该怎么办？肯定有问题，但您编写的异常处理程序无法处理它。现在会发生什么？

因为当前过程不知道该怎么办，所以会发生RESIGNAL。这会将问题提升到下一个更高的控制级别。如果问题在那里未得到处理，它将继续被提升到更高级别，直到被处理或在主应用程序中导致错误条件为止。

![](img/53aa434bb0522d8a751315156b105fa3_415_0.png)

我在这里想强调的观点是：如果您编写的SQL语句可能会导致异常，那么您应该为所有此类可能的异常编写异常处理程序。如果您不这样做，当问题不可避免地发生时，您将更难以隔离问题的根源。

### 赋值

有了SQL/PSM，SQL获得了一种即使是最低级的过程式语言自诞生以来就拥有的功能：向变量赋值的能力。本质上，赋值语句采用以下形式：

```
SET target = source ;
```

在此用法中，target是变量名，source是表达式。示例包括以下内容：

```
SET vfname = 'Joss' ;
```

```
SET varea = 3.1416 * :radius * :radius ;
```

```
SET vWIMPmass = NULL ;
```

## 控制流语句

自SQL-86标准最初制定以来，阻止人们以过程式方式使用SQL的主要缺点之一就是缺乏控制流语句。在SQL/PSM被纳入SQL标准之前，如果不依赖C或BASIC等宿主语言，就无法跳出严格的顺序执行顺序。SQL/PSM引入了其他语言提供的传统控制流结构，从而允许SQL程序在不来回切换语言的情况下执行所需功能。

### IF...THEN...ELSE...END IF

最基本的控制流语句是IF...THEN...ELSE...END IF语句。从计算机术语粗略翻译过来，该语句的意思是：如果条件为真，则执行THEN关键字之后的语句。否则，执行ELSE关键字之后的语句。例如：

```
IF vfname = 'Joss' THEN
UPDATE students
SET Fname = 'Joss'
WHERE StudentID = 314159 ;
ELSE
DELETE FROM students
WHERE StudentID = 314159 ;
END IF
```

在此示例中，如果变量vfname包含值'Joss'，则学生314159的记录将在Fname字段中更新为'Joss'。如果变量vfname包含除'Joss'以外的任何值，则学生314159的记录将从STUDENTS表中删除。

IF...THEN...ELSE...END IF语句非常适合根据条件的值在两个操作中选择一个。但是，通常您希望从多个选项中进行选择。在这种情况下，您可能应该使用CASE语句。

### CASE...END CASE

CASE语句有两种形式：简单CASE语句和搜索CASE语句。这两种类型都允许您根据条件的值采用不同的执行路径。

### 简单CASE语句

简单CASE语句评估单个条件。根据该条件的值，执行可能采用几个分支之一。例如：

```
CASE vmajor
WHEN 'Computer Science'
THEN INSERT INTO geeks (StudentID, Fname, Lname)
VALUES (:sid, :sfname, :slname) ;
WHEN 'Sports Medicine'
THEN INSERT INTO jocks (StudentID, Fname, Lname)
VALUES (:sid, :sfname, :slname) ;
WHEN 'Philosophy'
THEN INSERT INTO skeptics (StudentID, Fname, Lname)
VALUES (:sid, :sname, :lname) ;
ELSE INSERT INTO undeclared (StudentID, Fname, Lname)
VALUES (:sid, :sname, :lname) ;
END CASE
```

ELSE子句处理不属于THEN子句中明确命名类别的所有内容。

您不需要使用ELSE子句——它是可选的。但是，如果您不包含它，并且CASE语句的条件未被任何THEN子句处理，则SQL会返回异常。

### 搜索CASE语句

搜索CASE语句与简单CASE语句类似，但它评估多个条件而不是仅一个。例如：

```
CASE
WHEN vmajor
IN ('Computer Science', 'Electrical Engineering')
THEN INSERT INTO geeks (StudentID, Fname, Lname)
VALUES (:sid, :sname, :lname) ;
WHEN vclub
IN ('Amateur Radio', 'Rocket', 'Computer')
THEN INSERT INTO geeks (StudentID, Fname, Lname)
VALUES (:sid, :sname, :lname) ;
WHEN vmajor
IN ('Sports Medicine', 'Physical Education')
THEN INSERT INTO jocks (StudentID, Fname, Lname)
VALUES (:sid, :sname, :lname) ;
ELSE
INSERT INTO skeptics (StudentID, Fname, Lname)
VALUES (:sid, :sname, :lname) ;
END CASE
```

通过将所有不是极客或运动员的学生放入SKEPTICS表来避免异常。因为并非所有非极客和非运动员都是怀疑论者，因此在所有情况下这可能并不完全准确。如果不准确，您可以随时添加更多WHEN子句。

### LOOP...ENDLOOP

LOOP语句允许您多次执行一系列SQL语句。在LOOP...ENDLOOP语句中括起来的最后一个SQL语句执行后，控制权会循环回到第一个此类语句，并再次遍历括起来的语句。语法如下：

```
SET vcount = 0 ;
LOOP
   SET vcount = vcount + 1 ;
   INSERT INTO asteroid (AsteroidID)
   VALUES (vcount) ;
END LOOP;
```

此代码片段使用唯一标识符预加载您的ASTEROID表。您可以在发现小行星时，根据通过望远镜看到的内容填写有关小行星的其他详细信息。

请注意前一示例中代码片段的一个小问题：它是一个无限循环。没有为退出循环做任何规定，因此它将继续向ASTEROID表插入行，直到DBMS用ASTEROID表记录填满所有可用存储空间。如果您运气好，DBMS会在那时引发异常。如果您运气不好，系统将仅仅崩溃。

为了使LOOP语句有用，您需要一种在引发异常之前退出循环的方法。那就是LEAVE语句。

### LEAVE

LEAVE语句的工作方式与您可能预期的一样。当执行遇到嵌入在标记语句中的LEAVE语句时，它会继续执行标记语句之后的下一个语句。例如：

```
AsteroidPrelode:
SET vcount = 0 ;
LOOP
   SET vcount = vcount + 1 ;
   IF vcount > 10000
   THEN
      LEAVE AsteroidPrelode ;
   END IF ;
   INSERT INTO asteroid (AsteroidID)
   VALUES (vcount) ;
END LOOP AsteroidPrelode
```

前面的代码将10,000条按顺序编号的记录插入ASTEROID表，然后退出循环。

