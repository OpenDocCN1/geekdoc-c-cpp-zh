

## Review Section

本节已描述有关迭代语句的以下要点：

- 迭代语句是允许你重复一条语句或一组语句的块。
- 迭代语句实现一个退出守卫和一个可重复语句块。
- 退出守卫将循环索引或变量与哨兵值进行比较，以确定何时退出循环。
- 入口守卫和退出守卫可用于阻止进入或退出循环，并且它们可以与索引计数器和哨兵值内在关联。
- 为避免运行时错误，程序应保护任何动态变量值。你可以在程序使用它们之前检查它们是否具有空值来实现这一点。这种检查是必要的，因为空值不能正确用作索引计数器（因为你无法对其递增），也不能用作比较变量（因为你无法对其进行比较）。
- CONTINUE、CONTINUE WHEN 和 GOTO 语句允许你跳过循环中剩余的迭代，并且它们需要与入口守卫循环进行专门处理，以避免无限循环。
- 范围 FOR 循环允许你通过比较一系列值来跨数据递增或递减，并且它隐藏了其入口守卫循环内部的复杂性。
- WHILE 循环是入口守卫循环，在其逻辑内跳过迭代时需要仔细注意以避免无限循环。

## Cursor Structures

游标结构是 SQL SELECT 语句的返回结果。在 PL/SQL 中，你可以逐行或批量处理 SELECT 语句。本节介绍如何使用逐行语句处理游标。

游标分为两种类型——隐式游标和显式游标。当你在声明块中定义游标时，会创建显式游标。当你使用带有 INTO 子句或 BULK COLLECT INTO 子句的 SELECT 语句，或将 SELECT 语句嵌入到游标 FOR 循环语句中时，会创建隐式游标。任何执行块或异常块中的数据操作语言（DML）语句也是隐式游标。这些 DML 语句包括 INSERT、UPDATE、DELETE 和 MERGE 语句。

本节其余部分分别讨论隐式游标和显式游标。先介绍隐式游标，然后介绍显式游标。第 3 章中介绍的批量处理详细信息将在最后一小节中介绍。

## Implicit Cursors

PL/SQL 块中的每个 SQL 语句实际上都是一个隐式游标。你可以在 DML 语句后使用 $ROWCOUNT 属性来查看任何语句更改了多少行。INSERT、UPDATE、DELETE 和 MERGE 语句是 DML 语句。你还可以统计 SELECT 语句或查询返回的行数（无论是否使用 FOR UPDATE 子句锁定行）。

以下示例演示了如何使用基于 DUAL 伪表的单行隐式游标来演示 %ROWCOUNT 游标属性：

```
SQL> DECLARE
2   lv_number NUMBER;
3  BEGIN
4   SELECT 1 INTO lv_number
5   FROM dual;
6   dbms_output.put_line('Selected ['||SQL%ROWCOUNT||']');
7  END;
8  /
```

第 6 行中 %ROWCOUNT 游标属性前面的保留字 SQL 代表任何隐式游标。PL/SQL 管理隐式游标并限制你对其属性的访问。表 5-6 列出了可用的隐式游标属性。

隐式游标有五种类型。其中一种是隐式批量集合游标，将在本章后面的“批量语句”部分中介绍。其他四种隐式游标是本节的主题。首先介绍的是使用 SELECT 或 DML 语句的单行和多行隐式游标，最后两种是 FOR 循环中的静态和动态隐式游标。

### Single-Row Implicit Cursors

SELECT-INTO 语句存在于循环外查询数据的所有隐式游标中。它仅在 SELECT 语句返回单行时才有效。你可以在 SELECT 子句中选择一列或多列，并将列分配给单个变量，或集体分配给记录数据类型。

单行隐式游标的原型（不包含标准 SQL WHERE、HAVING、GROUP BY 和 ORDER BY 子句）是

```
SELECT column [, column [, ... ]] INTO variable [, variable [, ... ]] FROM
table_name;
```

| 属性 | 描述 |
| :--- | :--- |
| %FOUND | 仅当 DML 语句更改了一行时才返回 TRUE。 |
| %ISOPEN | 对于任何隐式游标始终返回 FALSE。 |
| %NOTFOUND | 当 DML 语句未能更改一行时返回 TRUE。 |
| %ROWCOUNT | 返回 DML 语句更改的行数或 SELECT INTO 语句返回的行数。 |

表 5-6. 隐式游标属性

本节介绍的两个示例程序都使用 ITEM 表，该表源自你可以从 McGraw-Hill Professional 网站下载的代码。第一个示例程序将列值一对一地分配给标量变量：

```
SQL> DECLARE
 2   id        item.item_id%TYPE;
 3   title     item.item_title%TYPE;
 4   subtitle  item.item_subtitle%TYPE;
 5   BEGIN
 6   SELECT   item_id, item_title, item_subtitle
 7   INTO     id, title, subtitle
 8   FROM     item
 9   WHERE    ROWNUM < 2;
10  dbms_output.put_line('Selected ['||title||']');
11 END;
12 /
```

此示例程序在第 2 至 4 行将所有变量锚定到目标表的列。它还通过将不等式运算符与 Oracle SQL ROWNUM 伪列一起使用，将查询限制为一行。它打印一行：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_221_0.png)

一对一锚定分配输入一段时间后会非常乏味。它们还会使你的代码长期维护成本更高。更常见的做法是通过记录数据类型将列作为一组分配，或通过直接锚定到表的定义来分配。后一种方法仅在你想要表中所有列时可用；不幸的是，对于我们的示例，我们只想要前面使用的相同三列。

使用记录数据类型结构的示例是

```
SQL> DECLARE
 2   TYPE item_record IS RECORD
 3   ( id        item.item_id%TYPE
 4   , title     item.item_title%TYPE
 5   , subtitle  item.item_subtitle%TYPE );
 6   lv_record   ITEM_RECORD;
 7   BEGIN
 8   SELECT   item_id, item_title, item_subtitle
 9   INTO     lv_record
10  FROM     item
11  WHERE    rownum < 2;
12 dbms_output.put_line('Selected ['||dataset.title||']');
13 END;
14 /
```

虽然记录数据类型需要显式构造，但结构中的列可以单独锚定到列数据类型，如第 3 至 5 行所示。在这些行中，item 表通过组件选择器（.）与该表的列粘合，并通过列与各自的数据类型粘合。第 6 行上的 lv_record 变量使用本地 item_record 数据类型。

单行隐式游标是很好的快速修复方法，但它们有一个弱点。许多开发人员试图利用这一弱点，在游标返回多行时引发异常。之所以这样做，是因为单行隐式游标在返回多行时会引发“精确获取返回了太多行”错误（ORA-01422）。在获取数据之前，有更好的解决方案可用于检测错误。开发代码时，你应该探索替代方案，并在可能的情况下显式处理错误。显式游标通常每次都是更好的解决方案。

### Multiple-Row Implicit Cursors

创建多行隐式游标有两种方法：

- 在 PL/SQL 块中编写任何 DML 语句。DML 语句被视为多行隐式游标，尽管你可以将它们限制为单行。
- 在游标 FOR 循环中编写嵌入式查询，而不是在声明块中定义查询。这些是 SELECT 语句，具有出色的功能：所有变量都在游标 FOR 循环的作用域中隐式提供。

以下查询演示了由 DML 语句创建的隐式游标：

```
SQL> BEGIN
   2  UPDATE system_user
   3  SET    last_update_date = SYSDATE;
   4  IF SQL%FOUND THEN
   5  dbms_output.put_line('Updated '||SQL%ROWCOUNT||'');
   6  ELSE
   7  dbms_output.put_line('Nothing updated!');
   8  END IF;
   9  /
  10  /
```

如表 5-6 所定义，隐式游标的 %FOUND 游标属性仅在更新行时才返回布尔值 true。前面的语句应更新五行并打印以下 SQL%ROWCOUNT 结果：

Updated [5]

### Cursor FOR Loop Statements

当你查询数据库表或视图时，游标 FOR 循环语句非常理想，因为它简单且为你管理了大部分活动部分。虽然你通常不知道游标（或查询）会返回多少行，但 FOR 循环语句管理游标的打开和关闭、记录的获取，以及在读取所有记录时退出循环。

本节中的示例使用静态和动态隐式游标。下一节“显式游标”演示了如何使用显式游标。显式游标定义为声明块中的正式游标结构。通常，使用显式游标是最佳实践，而使用隐式游标被视为一种应在生产代码中避免的捷径。

静态和动态隐式游标是定义在括号内作为游标 FOR 循环语句一部分的 SELECT 语句。与显式游标不同，隐式游标不支持正式参数列表。动态隐式游标通过在其 SELECT 语句中嵌入局部变量来依赖局部作用域访问。

