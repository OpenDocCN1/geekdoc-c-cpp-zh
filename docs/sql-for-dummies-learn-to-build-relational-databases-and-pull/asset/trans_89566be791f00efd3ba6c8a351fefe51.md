

这些语句允许国际象棋锦标赛的锦标赛总监执行 ChessMatchScore 过程，以及公司销售经理执行 PurchaseHistory 函数。缺少例程 EXECUTE 权限的人无法使用它。

## 存储模块

存储模块可以包含多个可由 SQL 调用的例程（过程和/或函数）。任何拥有模块 EXECUTE 权限的人都可以访问模块中的所有例程。模块内例程的权限不能单独授予。以下是存储模块的示例：

```
CREATE MODULE mod1
PROCEDURE MatchScore
( IN score CHAR (3),
OUT result CHAR (10) )
BEGIN ATOMIC
CASE result
WHEN '1-0' THEN
SET result = 'whitewins' ;
WHEN '0-1' THEN
SET result = 'blackwins' ;
ELSE
SET result = 'draw' ;
END CASE
END ;
FUNCTION PurchaseHistory (CustID)
RETURNS CHAR VARYING (200)
BEGIN
DECLARE purch CHAR VARYING (200)
DEFAULT '' ;
FOR x AS SELECT *
FROM transactions t
WHERE t.customerID = CustID
DO
IF x <> ''
THEN SET purch = purch || ' , ' ;
END IF ;
SET purch = purch || t.description ;
END FOR
RETURN purch ;
END ;
END MODULE ;
```

本模块中的两个例程（一个过程和一个函数）之间没有太多共同点，但也不需要。您可以将相关例程收集到单个模块中，也可以将可能使用的所有例程都放入单个模块中，无论它们是否有共同点。

## 第 21 章

### 处理错误

### 本章内容

- 标记错误条件
- 分支转至错误处理代码
- 确定错误的确切性质
- 找出生成错误条件的 DBMS

如果你编写的每个应用程序每次都能完美运行，那该多好？是啊，玩强力球彩票赢得 3.149 亿美元也会很酷。不幸的是，这两种可能性发生的几率都同样渺茫。各种错误条件是不可避免的，因此了解其成因很有帮助。SQL 向您返回错误信息的机制是状态参数（或主机变量）SQLSTATE。根据 SQLSTATE 的内容，您可以采取不同的操作来纠正错误条件。

例如，WHENEVER 指令使您在满足指定条件（例如 SQLSTATE 具有非零值）时采取预定操作。您还可以在诊断区中找到刚执行的 SQL 语句的详细状态信息。在本章中，我将解释这些有用的错误处理设施及其使用方法。

### SQLSTATE

SQLSTATE 指定了大量异常条件。SQLSTATE 是一个五字符字符串，其中只有大写字母 A 到 Z 和数字 0 到 9 是有效字符。五字符字符串分为两组：两字符类代码和三字符子类代码。类代码在 SQL 语句完成后保存一个状态，指示语句是否成功完成，或者是否发生多种主要类型的错误条件之一。子类代码提供有关此特定条件的更多详细信息。图 21-1 说明了 SQLSTATE 布局。

图 21-1：SQLSTATE 为 00000 表示 SQL 语句成功完成。

| 类代码 | 子类代码 |
|---|---|
| 00 | 000 |

我在第 20 章中介绍了 SQLSTATE，但这里回顾一下。类代码 00 表示成功完成。类代码 01 表示语句成功执行但产生了警告。类代码 02 表示无数据条件。SQLSTATE 类代码除 00、01 或 02 之外的任何值均表示语句未成功执行。

由于 SQLSTATE 在每个 SQL 操作后都会更新，因此您可以在每条语句执行后检查它。如果 SQLSTATE 包含 00000（成功完成），则可以继续下一操作。如果包含其他任何值，您可能希望从代码主线分支出来处理此情况。SQLSTATE 包含的特定类代码和子类代码决定您应采取多种可能操作中的哪一种。

要在模块语言程序（我在第 16 章中有描述）中使用 SQLSTATE，请在过程定义中引用它，如以下示例所示：

```
PROCEDURE NUTRIENT
(SQLSTATE, :foodname CHAR (20), :calories SMALLINT,
:protein DECIMAL (5,1), :fat DECIMAL (5,1),
:carbo DECIMAL (5,1))
INSERT INTO FOODS
(FoodName, Calories, Protein, Fat, Carbohydrate)
VALUES
(:foodname, :calories, :protein, :fat, :carbo) ;
```

在过程语言程序的适当位置，您可以为参数提供值（也许是通过向用户请求），然后调用过程。此操作的语法因语言而异，但大致如下：

```
foodname = "Okra, boiled" ;
calories = 29 ;
protein = 2.0 ;
fat = 0.3 ;
carbo = 6.0 ;
NUTRIENT(state, foodname, calories, protein, fat, carbo) ;
```

SQLSTATE 的状态在变量 state 中返回。您的程序可以检查此变量，然后根据变量的内容采取相应操作。

### WHENEVER 子句

如果知道 SQL 操作未成功执行却无能为力，那有什么意义呢？如果发生错误，您不希望应用程序像没事一样继续执行。您需要能够确认错误并采取措施纠正它。如果无法纠正错误，至少也希望向用户说明问题，并使应用程序优雅地终止。WHENEVER 指令是 SQL 处理执行异常的机制。

WHENEVER 指令实际上是一条声明，因此位于应用程序的 SQL 声明部分，在可执行 SQL 代码之前。语法如下：

```
WHENEVER condition action ;
```

条件可以是 SQLERROR 或 NOT FOUND。操作可以是 CONTINUE 或 GOTO address。如果 SQLSTATE 的类代码不是 00、01 或 02，则 SQLERROR 为真。如果 SQLSTATE 为 02000，则 NOT FOUND 为真。

![](img/53aa434bb0522d8a751315156b105fa3_428_0.png)

如果操作是 CONTINUE，则不会发生特殊情况，执行将正常继续。如果操作是 GOTO address（或 GO TO address），执行将分支到程序中的指定地址。在分支地址处，您可以放置一个条件语句来检查 SQLSTATE，并根据其发现采取不同的操作。以下是此场景的一些示例：

```
WHENEVER SQLERROR GO TO error_trap ;
```

或

```
WHENEVER NOT FOUND CONTINUE ;
```

GO TO 选项只是一个宏。实现（即嵌入式语言预编译器）会在每条 EXEC SQL 语句后插入以下测试：

```
IF SQLSTATE <> '00000'
AND SQLSTATE <> '00001'
AND SQLSTATE <> '00002'
THEN GOTO error_trap ;
```

CONTINUE 选项本质上是一个 NO-OP，表示“忽略此项。”

### 诊断区

尽管 SQLSTATE 可以提供有关特定语句失败原因的一些信息，但信息相当简略。因此，SQL 提供在诊断区中捕获和保留其他状态信息的机制。

多个诊断区以后进先出（LIFO）堆栈的形式维护。也就是说，最近错误的信息位于堆栈顶部，较旧错误的信息位于列表更下方。诊断区中的其他状态信息在单个 SQL 语句执行产生多个警告后接着发生错误的情况下尤其有用。SQLSTATE 仅报告一个错误的发生，但诊断区有能力报告多个（希望是所有）错误。

诊断区是 DBMS 管理的数据结构，包含两个组件：

- **标题：** 标题包含有关最近执行的 SQL 语句的一般信息。
- **详细区域：** 详细区域包含语句生成的每个代码（错误、警告或成功）的信息。

### 诊断标题区域

在 SET TRANSACTION 语句（在第 15 章中有描述）中，您可以指定 DIAGNOSTICS SIZE。您指定的大小是分配给状态信息的详细区域数量。如果在 SET TRANSACTION 语句中未包含 DIAGNOSTICS SIZE 子句，则 DBMS 会分配其默认数量的详细区域，无论该数量是多少。

