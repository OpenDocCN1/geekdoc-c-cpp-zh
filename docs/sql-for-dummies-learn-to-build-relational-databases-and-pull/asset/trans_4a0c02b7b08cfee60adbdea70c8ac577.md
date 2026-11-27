

过时的 SQL（由 SQL-92 定义）不遵循过程式模型——即一条指令按顺序跟随另一条指令以产生所需结果——因此早期的 SQL 语句是独立的实体，或许嵌入在 C++ 或 Visual Basic 程序中。使用这些早期版本的 SQL 时，不鼓励通过执行一系列 SQL 语句来提出查询或执行其他操作，因为这些复杂活动会以网络流量的形式导致性能惩罚。SQL:1999 及所有后续版本允许复合语句，由单个 SQL 语句组成，作为一个单元执行，从而缓解网络拥塞。

复合语句中包含的所有语句都位于语句开头的 BEGIN 关键字和语句末尾的 END 关键字之间。例如，要向多个相关表中插入数据，您使用类似于以下的语法：

```
void main (
 EXEC SQL
 BEGIN
 INSERT INTO students (StudentID, Fname, Lname)
 VALUES (:sid, :sname, :lname),
 INSERT INTO roster (ClassID, Class, StudentID)
 VALUES (:cid, :cname, :sid);
 INSERT INTO receivable (StudentID, Class, Fee)
 VALUES (:sid, :cname, :cfee)
 END ;
 /* Check SQLSTATE for errors */
 )
```

这段 C 程序片段包含一个嵌入的复合 SQL 语句。关于 SQLSTATE 的注释涉及错误处理。如果复合语句未成功执行，错误代码会放入状态参数 SQLSTATE。当然，在 END 关键字后放置注释并不能纠正错误。放置该注释只是为了提醒您，在实际程序中，错误处理代码应位于该位置。（我将在第 21 章详细讨论错误处理。）

## 原子性

复合语句引入了构建简单 SQL 语句时不会遇到的错误可能性。简单 SQL 语句要么成功完成，要么不完成，如果未成功完成，数据库保持不变。当复合语句产生错误时，情况不一定如此。

考虑前一节中的示例。如果向 STUDENTS 表的 INSERT 和向 ROSTER 表的 INSERT 都执行了，但由于另一用户的干扰，向 RECEIVABLE 表的 INSERT 失败了怎么办？学生将注册某个班级但不会收到账单。这种错误可能会严重影响大学的财务。

此场景中缺失的概念是原子性。原子语句是不可分割的——它要么完全执行，要么根本不执行。简单 SQL 语句天生具有原子性，但复合 SQL 语句不具有。不过，您可以通过指定使其成为原子语句，从而使复合 SQL 语句具有原子性。在以下示例中，通过引入原子性，复合 SQL 语句是安全的：

```
void main {
  EXEC SQL
  BEGIN ATOMIC
  INSERT INTO students (StudentID, Fname, Lname)
  VALUES (:sid, :fname, :lname) ;
  INSERT INTO roster (ClassID, Class, StudentID)
  VALUES (:cid, :cname, :sid) ;
  INSERT INTO receivable (StudentID, Class, Fee)
  VALUES (:sid, :cname, :fee)
  END ;
/* Check SQLSTATE for errors */
}
```

通过在 BEGIN 关键字后添加 ATOMIC 关键字，您可以确保要么整个语句执行，要么——如果发生错误——整个语句回滚，使数据库保持在语句开始执行之前的状态。原子性将在第 15 章讨论事务时详细讨论。

您可以了解语句是否成功执行。有关更多信息，请阅读本章后面的“条件”部分。

## 变量

像 C 和 BASIC 这样的完整计算机语言一直提供变量，但 SQL 在引入 SQL/PSM 之前不提供变量。变量是一个符号，可采用任何给定数据类型的值。在复合语句中，您可以声明变量、为其赋值，并在复合语句中使用它。

退出复合语句后，其中声明的所有变量都会被销毁。因此，SQL 中的变量局限于声明它们的复合语句。

以下是一个示例：

```
BEGIN
DECLARE preztpay NUMERIC ;
SELECT salary
INTO preztpay
FROM EMPLOYEE
WHERE jobtitle = 'president' ;
END;
```

## 游标

您可以在复合语句中声明游标。使用游标可以一次处理表的一行数据。（有关详细信息，请参见第 19 章。）在复合语句中，您可以声明游标、使用它，然后将其忘记，因为退出复合语句时游标会被销毁。以下是这种用法的示例：

```
BEGIN
DECLARE ipocandidate CHARACTER(30) ;
DECLARE cursor1 CURSOR FOR
SELECT company
FROM biotech ;
OPEN cursor1 ;
FETCH cursor1 INTO ipocandidate ;
CLOSE cursor1 ;
END;
```

## 条件

当人们说某人有某种状况时，通常意味着那个人有问题——他或她生病或受伤了。人们通常不会费心提到某人状况良好；相反，他们谈论处于严重状况，甚至更糟，危急状况的人。这种想法与程序员谈论 SQL 语句状况的方式相似。SQL 语句的执行会导致成功结果、可疑结果或明显错误的结果。每种可能的结果都对应一种条件。

每次执行 SQL 语句时，数据库服务器都会将一个值放入状态参数 SQLSTATE。SQLSTATE 是一个五字符字段。放入 SQLSTATE 的值指示前一条 SQL 语句是否成功执行。如果未成功执行，SQLSTATE 的值会提供一些关于错误的信息。

SQLSTATE 五个字符中的前两个字符（类值）会告诉您前一条 SQL 语句是否成功执行、返回了可能成功也可能不成功的结果，还是产生了错误。表 20-1 显示了四种可能的结果。

| 类 | 描述 | 详细信息 |
| :--- | :--- | :--- |
| 00 | 成功完成 | 语句成功执行。 |
| 01 | 警告 | 语句执行期间发生了不寻常的情况，但 DBMS 无法判断是否存在错误。请仔细检查前一条 SQL 语句，以确保其运行正确。 |
| 02 | 未找到 | 语句执行未返回任何数据。这可能是好消息，也可能不是，具体取决于您试图用该语句做什么。您可能希望得到一个空结果表。 |
| 其他 | 异常 | 类代码的两个字符加上子类代码的三个字符组成 SQLSTATE 的五个字符。它们还能让您大致了解错误的性质。 |

## 处理条件

您可以让程序在每条 SQL 语句执行后检查 SQLSTATE。您打算如何利用获得的知识？

- 如果发现类代码为 00，您可能不想做任何事情。您希望执行按原计划进行。
- 如果发现类代码为 01 或 02，您可能希望采取特殊操作。如果您预期到了“警告”或“未找到”指示，那么您可能希望让执行继续。如果您没有预期到这两个类代码中的任何一个，那么您可能希望执行分支转到专门设计用于处理意外（但并非完全未预料到）的警告或未找到结果的过程。
- 如果收到任何其他类代码，则表示出了问题。您应该分支转到异常处理过程。您选择分支转到哪个过程取决于 SQLSTATE 的三个子类字符以及两个类字符的内容。如果可能出现多种不同的异常，则应为每种异常提供一个异常处理过程，因为不同的异常通常需要不同的响应。您可能能够纠正某些错误或找到变通方法。其他错误可能是致命的；没有人会死亡，但您最终可能不得不终止应用程序。

## 处理程序声明

您可以在复合语句中放置条件处理程序。要创建条件处理程序，必须首先声明它将处理的条件。声明的条件可以是某种异常，也可以只是某个为真的条件。表 20-2 列出了可能的条件，并简要说明了导致每种条件的原因。

| 条件 | 描述 |
| :--- | :--- |
| SQLSTATE VALUE 'xxxyy' | 特定的 SQLSTATE 值 |
| SQLEXCEPTION | SQLSTATE 类除 00、01 或 02 以外 |
| SQLWARNING | SQLSTATE 类 01 |
| NOT FOUND | SQLSTATE 类 02 |

以下是条件声明的示例：

```
BEGIN
DECLARE constraint_violation CONDITION
FOR SQLSTATE VALUE '23000';
END ;
```

此示例不切实际，因为通常可能导致条件发生的 SQL 语句——以及如果条件发生时会被调用的处理程序——也会包含在 BEGIN...END 结构中。

## 处理程序操作和处理程序效应

如果发生调用处理程序的条件，则处理程序指定的操作会执行。此操作是一条 SQL 语句，可以是复合

