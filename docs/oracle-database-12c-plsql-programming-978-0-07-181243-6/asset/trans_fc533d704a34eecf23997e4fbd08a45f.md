
第 27 行可以正常工作，因为该集合是对象类型。第 28 行会失败，因为我们不能将对象实例赋值给 PL/SQL RECORD 数据结构。尝试会生成以下错误：

```
lv_tolkien_plsql_table(i) := lv_tolkien_table(i);
*
ERROR at line 28:
ORA-06550: line 28, column 34:
PLS-00382: expression is of wrong type
ORA-06550: line 28, column 5:
PL/SQL: Statement ignored
```

该错误指出，不能将对象类型赋值给 PL/SQL RECORD 数据类型。两者互不兼容。你可以将对象类型的元素值赋值给 RECORD 数据类型的元素值。执行块将被重写为执行以下操作：

```
SQL> DECLARE
  2   ...
  3
  4  BEGIN
  5

 26  /* Loop through transferring elements one-by-one. */
 27  FOR i IN 1..lv_tolkien_table.COUNT LOOP
 28      lv_tolkien_plsql_table.EXTEND;
 29      lv_tolkien_plsql_table(i).race := lv_tolkien_table(i).race;
 30      lv_tolkien_plsql_table(i).name := lv_tolkien_table(i).exemplar.name;
 31      lv_tolkien_plsql_table(i).age := lv_tolkien_table(i).exemplar.age;
 32  END LOOP;
 33
 34  /* Loop through the result set and print the results. */
 35  FOR i IN 1..lv_tolkien_plsql_table.COUNT LOOP
 36      dbms_output.put_line(
 37          '['||lv_tolkien_plsql_table(i).race||']'||
 38          '['||lv_tolkien_plsql_table(i).name||']'||
 39          '['||lv_tolkien_plsql_table(i).age||']');
 40  END LOOP;
 41
 42  /
```

第 28 行通过在集合中按索引值和名称引用对象实例来为 race 属性赋值。第 29 行和第 30 行必须使用 exemplar 属性来访问 name 和 age 的嵌套列值。一旦赋值给记录结构，就没有任何嵌套字段了。在本示例中，记录结构很简单，或者没有任何嵌套记录结构。

> 注意
> 不能将构造的对象实例赋值给 PL/SQL RECORD 数据类型。

如你所想象，仅列出一位矮人、精灵或人类（《指环王》三部曲中的角色）并不十分有用。如果嵌套复合类型是 people_object 复合对象类型的集合，那么此类信息会更自然。这样的改变使其成为非对称复合数据类型，也是下一节的主题。

## 非对称复合表集合

如前所述，非对称复合 varray 或表集合包含标量字段和集合字段。前者具有一行，后者具有一行到多行。

利用上一节中的示例，让我们添加一个基类型为 prominent_object 复合类型的 prominent_table 集合类型。毕竟，《指环王》三部曲中不止一位著名的矮人、精灵或人类，还有几位著名女性（虽然不幸的是没有女性矮人，女性属于其各自的矮人、精灵和人类种族）。

```
SQL> CREATE OR REPLACE
  2  TYPE prominent_table IS TABLE OF prominent_object;
  3  /
```

创建 prominent_table 集合类型后，让我们重新定义 people_object 和 people_table 复合类型。创建非对称 people_object 的语法是

```
SQL> CREATE OR REPLACE
  2  TYPE people_object IS OBJECT
  3    ( race VARCHAR2(10)
  4    , exemplar PROMINENT_TABLE);
  5  /
```

第 4 行将 prominent_object 数据类型更改为 prominent_table 集合类型。people_table 的先前语法和当前语法之间实际上没有变化，因为其基类型保持不变。基类型是现在已修改的 people_object 复合对象，但 Oracle Database 12c 通过类型演进处理该更改。

最后一步是创建非对称复合数据类型的表集合：

```
SQL> CREATE OR REPLACE
  2  TYPE people_table IS TABLE of people_object;
  3  /
```

在 SQL 中看到如何操作固然不错（如果你想了解更多信息，请查看附录 B 中的“取消嵌套查询”部分），但让我们在匿名 PL/SQL 程序中实现新类型。以下程序初始化一个多级集合，然后向集合分配一个新元素。该程序的规模较大，但这是为了让你完整了解各个组成部分所必需的。

```
SQL> DECLARE
  2  /* Declare a table collection. */
  3  lv_tolkien PEOPLE_TABLE :=
  4    people_table(
  5      people_object(
  6        'Men'
  7      , prominent_table(
  8        prominent_object('Aragorn','3rd Age')
  9      , prominent_object('Boromir','3rd Age'))
 10    , prominent_object('Faramir','3rd Age'))
 11 , prominent_object('Bowyn', '3rd Age')))
 12 , people_object(
 13 'Elves'
 14 , prominent_table(
 15 prominent_object('Legolas', '3rd Age')
 16 , prominent_object('Arwen', '3rd Age')));
 17 BEGIN
 18 /* Add a new record to collection. */
 19 lv_tolkien.EXTEND;
 20 lv_tolkien(lv_tolkien.COUNT) :=
 21 people_object('Dwarves'
 22 , prominent_table(
 23 prominent_object('Gimili', '3rd Age')
 24 , prominent_object('Gloin', '3rd Age')));
 25 /* Read and print values in table collection. */
 26 FOR i IN lv_tolkien.FIRST..lv_tolkien.LAST LOOP
 27 FOR j IN
 28 lv_tolkien(i).exemplar.FIRST..lv_tolkien(i).exemplar.LAST LOOP
 29 dbms_output.put_line(
 30 lv_tolkien(i).race||' : '||lv_tolkien(i).exemplar(j).name);
 31 END LOOP;
 32 END LOOP;
 33 END;
 34 /
 35 /
```

第 3 行到第 16 行构建一个新的多级表集合。第 19 行为新元素分配空间。第 20 行到第 24 行向 lv_tolkien 集合添加一个新的多级复合 people_object 变量。

第 28 行展示了如何对多级表集合执行嵌套循环。虽然初始 FOR 循环使用 lv_tolkien 变量，但嵌套 FOR 循环使用嵌入的 exemplar 变量。此外，嵌套循环读取嵌入的 exemplar 表集合。第 30 行展示了必须如何使用两个集合的索引值。你引用 lv_tolkien 集合中的元素，然后是 exemplar 集合中的元素，最后是 exemplar 表集合的属性。

它打印

- 人类: Aragorn
- 人类: Boromir
- 人类: Faramir
- 人类: Bowyn
- 精灵: Legolas
- 精灵: Arwen
- 矮人: Gimili
- 矮人: Gloin

无论多级集合中有多少级，这种操作链都有效。虽然语法冗长，但在处理多级集合时别无选择。

## 复习部分

本节介绍了关于 SQL 集合类型的以下要点：

- SQL 集合定义为架构级对象类型。
- SQL 集合需要构造，即通过调用类型名并传入映射到对象类型属性定义的实际参数列表来完成。
- 具有基标量数据类型的 SQL 集合是属性数据类型 (ADT)，而对象类型的集合是用户定义类型 (UDT)。
- SQL 集合具有基类型，该基类型可以是标量或复合数据类型；当 SQL 集合的基复合数据类型也是集合时，该 SQL 集合即为多级集合。
- SQL 集合可以作为 SQL 和 PL/SQL 操作上下文中函数和过程的形式参数以及函数返回类型。
- varray 集合定义为固定大小，而表集合不受最大大小值的限制。
- varray 始终具有顺序或密集填充的索引。
- 表集合以顺序或密集填充的索引开始，但可以从集合中删除元素，这会在索引值序列中创建空隙，可能使索引变得稀疏。

## 关联数组

关联数组也是 Oracle Database 12c 数据库的单维结构，可以容纳与 SQL 集合相同的基数据类型。如在“Oracle PL/SQL 表”侧边栏中讨论的，它们以前称为 PL/SQL 表。本节侧重于关联数组的单维结构。

关联数组是单维复合数据类型，只能容纳标量或复合基数据类型。你无法定义多维集合，因为集合不能在每个元素（行）中保存基类型的多个副本。虽然集合不能容纳其他复合数据类型，但它们可以在每行中保存集合的另一个副本。当集合容纳其他集合时，它们称为 _多级_ 集合。

关联数组不能用作表中的列数据类型。它们只能用作编程结构。你只能在 PL/SQL 上下文中使用关联数组，这意味着你不能从 SQL 语句中将 PL/SQL 集合作为参数传递，也不能将其作为函数的返回值。

需要注意关联数组带来的一些关键问题。这些问题决定了说明如何使用它们的略有不同的方法。关联数组

- 不需要初始化，也没有构造函数语法。它们在赋值前也不需要分配空间。
- 在 Oracle Database 12c 及更早版本中可以数值索引。从 Oracle Database 12c 开始，它们还可以使用唯一的可变长度字符串。
- 可以使用任何整数作为索引值，这意味着任何负数、正数或零整数。
