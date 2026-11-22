

SQL 语句创建一个架构级对象类型，你可以将其用作表或程序单元中的数据类型。真正的对象包含一个对象主体，用于限定对象类型的实现。

请注意，默认值不再存在。这是因为对象类型不能有默认值，尝试添加默认值会引发以下编译错误：

```
LINE/COL ERROR
-----------------------------------------
0/0 PL/SQL: Compilation unit analysis terminated
2/5 PLS-00363: expression 'SALUTATION' cannot be used as an
assignment target
```

它打印

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_180_0.png)

以下在 SQL 中声明一个对象，使其成为架构级对象：

```
SQL> DECLARE
2 -- Declare a variable of the local record structure.
3 president PRESIDENT_OBJECT := president_object('Mr. ','Lincoln');
4 BEGIN
5 -- Print the record as a pipe concatenated string.
6 dbms_output.put_line(president.salutation || ' '||
7 president.name);
8 END;
9 /
```

由于对象类型存在于架构级别，因此没有对象类型的本地声明。第 3 行确实包含一些新内容，即专用函数调用——对象构造函数。对象构造函数是专用函数，它接受逗号分隔的值列表并返回对象类型的实例。构造实例失败会引发未初始化的运行时异常。因此，请不要忘记使用构造函数进行实例化。

它使用与记录类型相同的方法打印：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_180_1.png)

利用第 3 章中关于函数的介绍，让我们将逻辑重构为一个返回 president_object 对象实例的函数。只要记住在声明块中永远不要分配动态值，这就相当简单。

以下是代码：

```
SQL> CREATE OR REPLACE FUNCTION get_president
2 ( pv_salutation VARCHAR2 DEFAULT 'Mr.',
3 pv_name VARCHAR2 ) RETURN president_object IS
4 -- Declare a variable of the schema-level object structure.
5 president PRESIDENT_OBJECT := president_object(NULL,NULL);
6 BEGIN
7 -- Assign a value to pre-allocated space.
8 president := president_object(pv_salutation,pv_name);
9 -- Return the object instance.
10 RETURN president;
11 END;
12 /
```

第 5 行声明一个带有空元素的局部变量，为记录分配空间。第 8 行将值分配给对象实例，第 10 行通过以下查询返回已实例化的对象：

```
SQL> COLUMN president FORMAT A40
SQL> SELECT get_president(pv_name => 'Truman') AS president
  2  FROM dual;
```

对 get_president 函数的调用返回一个扁平化对象，即对象类型名称和用于构造实例的括号值列表：

```
PRESIDENT(SALUTATION, NAME)
--------------------------------
PRESIDENT_OBJECT('Mr. ', 'Truman')
```

你可以通过参考附录 B 中的“从对象迁移到关系表”部分，将其转换为列。总的来说，本简短章节表明对象可以在 SQL 上下文中使用。

## 集合

集合是数组和列表。数组与列表的区别在于，数组使用按顺序编号的索引，而列表使用非顺序数字或唯一字符串索引。数组是密集填充的列表，因为它们具有按顺序编号的索引。虽然列表可以具有密集填充的数字索引，但也可以是稀疏填充的，这意味着序列中存在间隙或索引不是顺序的。

Oracle 支持三种类型的集合。其中两种既是 SQL 数据类型也是 PL/SQL 数据类型，具体取决于你如何定义它们：varray 和嵌套表（或 table）。第三种集合类型是仅限 PL/SQL 的数据类型，称为关联数组。关联数组也称为 PL/SQL 表或按索引类型。有关这三种集合类型的完整介绍，请参阅第 3 章。如果你想立即了解如何实现集合，请翻到第 6 章。

## 系统引用游标

系统引用游标是查询工作区中结果集的指针。查询工作区是 Oracle Database 12c 程序全局区（PGA）中的一个内存区域（称为上下文区）。查询工作区保存查询信息。你可以在查询工作区中找到查询返回的行、查询处理的行数以及指向已解析查询的指针。查询工作区与 Oracle 共享池是分离的（请参阅附录 A）。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_181_0.png)

> 注意
> 无论游标是定义为 PL/SQL 引用游标数据类型还是普通游标，所有游标都共享相同的行为。事实上，每个 SQL 语句都是在 PGA 上下文区中处理和跟踪的游标。

当你希望在一个程序中查询数据并在另一个程序中处理它时，会使用系统引用游标，尤其是当这两个程序使用不同的编程语言时。你有两种实现系统引用游标的方式：一种是强类型，另一种是弱类型。系统引用游标是仅限 PL/SQL 的数据类型。你可以在匿名块或命名块中定义它们。当在包规范中定义它们时，它们最有用，因为你的程序可以共享它们。

只有一个原型，但你选择如何实现游标决定了它是强类型还是弱类型。原型是

```
TYPE reference_cursor_name IS REF CURSOR
[RETURN catalog_object_name%ROWTYPE];
```

通过不带返回类型定义来创建弱类型系统引用游标。强类型系统引用游标具有定义的返回类型。经验法则是，当需要将引用游标锚定到目录对象时，应使用强类型系统引用游标。当查询返回的不是目录对象时，弱类型系统引用游标是理想的选择。一个通用的弱类型系统引用游标已经定义为 SYS_REFCURSOR，并且在 PL/SQL 编程环境中的任何位置都可用。最佳实践弱类型系统引用游标的原型是

```
TYPE best_weakly_typed IS REF CURSOR;
```

最佳实践强类型系统引用游标的原型是

```
TYPE best_strongly_typed IS REF CURSOR RETURN some_table%ROWTYPE;
```

当在存储程序单元内使用引用游标时，其威力会更加显著。你也可以在匿名块程序中使用引用游标，并将其分配给 SQL*Plus 引用环境变量。

通过定义变量并按 ENTER 来定义 SQL*Plus 引用游标环境变量。SQL*Plus 语句不需要分号或正斜杠即可运行。以下创建一个弱类型 SQL*Plus 引用游标：

```
SQL> VARIABLE sv_refcursor REFCURSOR
```

以下程序在显式打开引用游标并将其值分配给外部会话级变量之前定义并声明了引用游标：

```
SQL> DECLARE
  2  -- Declare a weakly typed reference cursor.
  3  TYPE weakly_typed IS REF CURSOR;
  4
  5  -- Declare a local variable of the weakly typed reference cursor.
  6  lv_refcursor  WEAKLY_TYPED;
  7  BEGIN
  8    -- Open the reference cursor.
  9    OPEN lv_refcursor FOR
 10    SELECT item_title
 11    ,      COUNT(*)
 12    FROM   item
 13    HAVING (COUNT(*) > 2)
 14    GROUP  BY item_title;
 15
 16    -- Assign the reference cursor to a SQL*Plus session variable.
 17    :sv_refcursor := lv_refcursor;
 18  END;
  19  /
```

你可以使用以下命令查询会话级变量以查看引用游标的内容：

```
SQL> SELECT :sv_refcursor
  2 FROM dual;
```

查询返回以下内容，前提是你已运行书籍介绍中包含的种子脚本：

```
:REFCUR
CURSOR STATEMENT : 1
CURSOR STATEMENT : 1
ITEM_TITLE                                COUNT(*)
------------------------------------------ ----------
Harry Potter and the Chamber of Secrets   3
Harry Potter: Goblet of Fire              3
Die Another Day                           3
Pirates of the Caribbean                  4
The Lord of the Rings - The Return of the King 3
...
```

已选中 10 行。

SYS_REFCURSOR 通用系统引用游标可以替换对弱类型游标的本地引用。你可以通过注释掉第 2 行和第 3 行（以保持其余行号不变）并对第 5 行进行以下更改来实现此更改：

```
5 lv_refcursor SYS_REFCURSOR;
```

第 8 章演示了如何在函数和过程内使用系统引用游标。当你想要将查询工作区指针传递给外部程序时，系统引用游标是极其有用的数据类型。你可以使用 Oracle Call Interface 8 (OCI) 库将其传递给外部程序。

## 复习部分

本节介绍了关于变量和数据类型的以下要点：

- 匿名块使用 DECLARE 关键字启动声明块，而命名块使用函数或过程标题。
- BEGIN 关键字启动执行块并结束任何声明块。
- EXCEPTION 关键字启动异常块，END 关键字终止程序单元。
- 你可以在本地匿名（无名）或命名块以及嵌套匿名块中定义数据类型。

