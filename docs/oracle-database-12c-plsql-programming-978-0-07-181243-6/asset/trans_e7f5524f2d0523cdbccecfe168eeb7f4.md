

## 对象表中的 COLLECT 函数

对象表允许你使用关系型 VALUES 子句、与对象类型定义匹配的嵌套 SELECT 列表，或对象类型构造函数来插入记录。因此，你可以像这样使用关系型 VALUES 子句插入一条记录：

```sql
SQL> INSERT INTO object_base
2 VALUES (base_t_s.nextval,'Tom Bombadil');
```

或者像这样使用 base_t 对象类型构造函数：

```sql
SQL> INSERT INTO object_base
2 VALUES (base_t(base_t_s.nextval,'Goldberry'));
```

以下查询将插入的值显示为普通列：

```sql
SQL> SELECT * FROM object_base;
```

| ID | NAME |
|----|------|
| 1 | Tom Bombadil |
| 2 | Goldberry |

但是，使用 VALUE 函数时，查询返回的是折叠对象的详细信息（或者，带参数的对象类型调用）：

```sql
SQL> SELECT VALUE(b) FROM object_base b;
```

| VALUE(B) (ID, NAME) |
|---------------------|
| BASE_T(1, 'Tom Bombadil') |
| BASE_T(2, 'Goldberry') |

你可以使用以下语句收集对象表的 base_t 对象类型：

```sql
SQL> SELECT COLLECT (VALUE(b)) AS collection
2 FROM object_base b;
```

VALUE 函数需要一个相关变量，即表别名。如果你用列名替换表别名，将引发 ORA-00904 错误。在不指定集合类型的情况下收集一组对象类型会生成一个动态生成的系统集合，例如

| COLLECTION(ID, NAME) |
|----------------------|
| SYSTYPbAvb+v+FR/WgCsImjOWlIg==(BASE_T(3, 'Tom Bombadil'), ... |

你实际上应该在 COLLECT 函数调用中提供 AS 关键字和一个有效的集合类型。当正确分配给数据目录中的集合数据类型时，COLLECT 函数将返回一个集合，你可以将其作为调用参数传递给 PL/SQL 函数或过程。同样，你可以将集合插入到复合表的列中。

这是一个将对象表的行收集到集合中的示例：

```sql
SQL> SELECT CAST(COLLECT(VALUE(b)) AS base_c) AS collection
  2  FROM object_base b;
```

COLLECT 函数将对象类型转换为动态集合，然后 CAST 函数将通用集合转换为 base_c 集合对象类型。这实际上是 Oracle 使用原生 SQL 和用户定义类型（UDT）最接近完整适配器模式的实现。结果以扩展定义的折叠集合形式显示，如下所示：

| COLLECTION(ID, NAME) |
|----------------------|
| BASE_C(BASE_T(3, 'Tom Bombadil'), BASE_T(4, 'Goldberry')) |

你可以将 CAST 和 COLLECT 函数结合使用，为报表创建有趣的 SELECT 语句。此外，你还可以将这些有趣的 SELECT 语句用作 PL/SQL 块中的游标。游标的结果可以成为另一个命名 PL/SQL 块的调用参数。

例如，让我们创建一个 print_elements 过程，它具有一个 base_c 集合数据类型的形式参数：

```sql
SQL> CREATE OR REPLACE PROCEDURE print_elements
  2  ( pv_collection BASE_C ) IS
  3    -- Declare a collection.
  4    lv_collection BASE_C := base_c();
  5
  6    BEGIN
  7      -- Check whether the collection is populated.
  8      IF pv_collection IS NOT EMPTY THEN
  9        lv_collection := pv_collection;
 10      END IF;
 11
 12    -- Read through the list and print values.
 13    FOR i IN 1..lv_collection.COUNT LOOP
 14      dbms_output.put_line(
 15        '['||lv_collection(i).id||']'||'['||lv_collection(i).name||']');
 16    END LOOP;
 17    END;
 18    /
```

第 2 行显示 pv_collection 形式参数。第 7 到 9 行在将集合分配给 base_c 集合类型的局部变量之前检查集合是否非空。你可能会好奇为什么我们没有检查 null，尤其是如果你读完了整本书，或者带着 PL/SQL 背景来到这里。你不需要检查的原因是：

- 如果它非空，则已填充。
- 如果它是 null，则非空。
- 如果它是空，则未处理，因为没有 ELSE 块。

最后，第 13 和 14 行打印结果。

接下来，让我们使用匿名块程序将行收集到集合中，并将其传递给 print_elements 过程：

```sql
SQL> DECLARE
   2   -- Declare a cursor of a collection type.
   3   lv_collection BASE_C;
   4   BEGIN
   5   -- Cursor to create a collection from rows of an object table.
   6   SELECT CAST(
   7   COLLECT(
   8   VALUE(b) AS base_c) AS base_c
   9   INTO lv_collection
  10   FROM object_base b;
  11  -- Pass the cursor variable to the procedure.
  12  print_elements(lv_collection);
  13  END;
  14  /
```

第 3 行声明一个未初始化的集合。第 9 行将 SELECT-INTO 游标的结果分配给 lv_collection 变量，通过直接赋值对其进行初始化。列表的大小通过隐式评估集合中的元素数量来确定。第 13 行使用集合变量调用命名的 PL/SQL 块。

print_elements 过程打印

```
[3] Tom Bombadil
[4] Goldberry
```

在所有情况下，COLLECT 函数都比在 PL/SQL 块范围内单独分配空间并为集合赋值要快得多。我建议你使用 COLLECT 函数将对象值编组到集合中。

## 具有对象类型列的 COLLECT 函数

对象类型集合作为复合表中的唯一或多个列数据类型之一存在。COLLECT 函数在复合表中的工作方式略有不同。首先，你不能使用 VALUE 函数，因为表中的列没有相关变量。

以下是 log_base 复合表的定义：

```sql
SQL> CREATE TABLE log_base
   2   ( log_base_id NUMBER
   3   , log_object BASE_T );
   4  Table created.
```

它包含一个标量 log_base_id 列和一个 base_t 对象类型列。描述表时，你会看到

```sql
SQL> DESCRIBE log_base
```

| 名称 | 可空？ | 类型 |
|------|-------|------|
| LOG_BASE_ID | | NUMBER |
| LOG_OBJECT | | BASE_T |

与对象表一样，对象列可以存储其基类型或基类型的任何子类型的实例（实际上是折叠的对象定义）。在此示例中，base_t 是基类型，hobbit_t 是子类型。使用以下 SELECT 语句查询表内容，你可以看到它在同一对象层次结构中存储了不同的对象类型：

```sql
SQL> SELECT log_object
  2 FROM log_base;
```

| LOG_OBJECT(ID, NAME) |
|----------------------|
| BASE_T(1, 'Tom Bombadil') |
| BASE_T(2, 'Goldberry') |
| HOBBIT_T(3, 'Bilbo Baggins', 'Bag End', 'Hobbiton', 'Westfarthing') |
| HOBBIT_T(4, 'Frodo Baggins', 'Bag End', 'Hobbiton', 'Westfarthing') |
| HOBBIT_T(5, 'Sam Gamgee', 'Hobbiton', 'Hobbiton', 'Westfarthing') |

你可以选择将数据转换为现有的对象集合类型，也可以不转换，但你应该始终转换为对象集合。在此上下文中，你可以选择使用或省略表别名，因为它是一个普通的表别名，而不是相关变量。

以下查询将超类型及任何子类型的对象实例收集到单个集合结果中：

```sql
SQL> SELECT CAST(COLLECT(b.log_object) AS base_c) AS collection
  2 FROM log_base b;
```

| COLLECTION(ID, NAME) |
|----------------------|
| BASE_C(BASE_T(1, 'Tom Bombadil'), BASE_T(2, 'Goldberry'), HOBBIT_T(5, 'Bilbo Baggins', 'Bag End', 'Hobbiton', 'Westfarthing'), HOBBIT_T(6, 'Frodo Baggins', 'Bag End', 'Hobbiton', 'Westfarthing'), HOBBIT_T(7, 'Sam Gamgee', 'Hobbiton', 'Hobbiton', 'Westfarthing')) |

除了记住不需要相关变量外，这几乎就像你在使用对象表一样。附录 B 中的“无法克隆，迁移数据”侧边栏展示了如何在“无法克隆，迁移数据”侧边栏中将对象表和对象列转换为关系数据。当然，第 11 章详细介绍了对象类型的定义和实现，附录 B 中的“对象类型”部分介绍了如何创建、演进和删除它们。

## POWERMULTISET 函数

与 COLLECT 函数类似，POWERMULTISET 将对象类型的实例收集到集合中。它接受嵌套表的列名，并从嵌套表中返回对象类型及任何嵌套对象类型（称为子多重集）。

