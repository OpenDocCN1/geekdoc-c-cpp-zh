

你无法使用 ALTER 语句更改配置，因为在创建对象表后无法重置表的可替换性。

你可以通过在对象类型中的某个列上添加引用来扩展定义以包含主键约束，如

```
CREATE TABLE base OF base_t
( obj_id CONSTRAINT base_pk PRIMARY KEY );
```

前面的表定义允许你稍后使用 obj_ref 列作为对象视图的唯一引用。这样可行是因为将 obj_id 属性用作主键列不会与将 obj_ref 用作唯一对象引用冲突。

当你通过在语法中添加 OBJECT IDENTIFIER IS PRIMARY KEY 子句来更改基础对象表时，obj_id 列将成为主键和对象标识符：

```
SQL> CREATE TABLE base OF base_t
2 ( obj_id CONSTRAINT base_pk PRIMARY KEY )
3 OBJECT IDENTIFIER IS PRIMARY KEY;
```

你可以使用接下来所示的 INSERT 语句样式为对象表填充数据。在 VALUES 子句中，你嵌入对 base_t 对象类型构造函数的调用。如前所述，对象类型构造函数与对象类型共享名称，并具有镜像对象类型列列表的函数签名。

```
INSERT INTO base VALUES (base_t(1, 'Dwain',NULL));
INSERT INTO base VALUES (base_t(2, 'Borfur',NULL));
INSERT INTO base VALUES (base_t(3, 'Gloin',NULL));
```

你可能会注意到，NULL 值被插入到对象类型的 obj_ref 字段（或更正式地说，属性）中。虽然你可以使用命名表示法，但不能从构造函数的函数调用中排除任何字段值。

以下是命名表示法的示例，它颠倒了 obj_name 和 obj_ref 列以构造 base_t 对象类型的实例：

```
SQL> INSERT INTO base
2 VALUES (base_t(obj_id => 8, obj_ref => NULL, obj_name => 'Thorin')) ;
```

针对对象表的查询会向你显示没有任何对象引用。你可以使用以下 UPDATE 语句填充空对象引用，或排除 WHERE 子句来填充和重新填充所有对象引用：

```
SQL> UPDATE base b
2 SET obj_ref = REF(b)
3 WHERE obj_ref IS NULL;
```

前面的 UPDATE 语句是必须使用表别名的罕见情况之一。如果你尝试排除表别名并在 REF 函数中引用物理表，将引发此异常：

```
SET obj_ref = REF(base)
*
ERROR at line 2:
ORA-00904: "BASE": invalid identifier
```

当前面的 UPDATE 针对使用 OBJECT IDENTIFIER IS PRIMARY KEY 子句创建的表运行时，会出现另一个潜在错误。错误发生是因为对象标识符和引用竞争成为对象视图的唯一标识符。

```
UPDATE base b
*
ERROR at line 1:
ORA-22979: cannot INSERT object view REF or user-defined REF
```

对象标识符与引用之间的竞争使我们在想要将 obj_id 字段用作主键并将 obj_ref 用作对象的唯一标识符时只有一种选择：避免使用 OBJECT IDENTIFIER IS PRIMARY KEY 子句。

你还可以创建一个同时使用普通列数据类型和相同 base_t 对象类型作为列数据类型的表。以下创建了一个包含对象类型列的子表：

```
SQL> CREATE TABLE child
2 ( child_id NUMBER CONSTRAINT child_pk PRIMARY KEY
3 , base_ref REF base_t SCOPE IS base
4 , child_obj base_t);
```

创建子表后，通过描述它来查看定义很有帮助：

```
SQL> desc child;
```

| 名称 | 为空？ | 类型 |
|------|-------|------|
| CHILD_ID | NOT NULL | NUMBER |
| BASE_REF | | REF OF BASE_T |
| CHILD_OBJ | | BASE_T |

子表的描述显示 base_ref 列是对 base_t 对象类型的引用。虽然你无法通过 dbms_metadata 包的 get_ddl 函数查看原始引用的所有者，但可以通过设置两个 SQL*Plus 环境变量 -LONG 和 PAGESIZE 来访问表描述。LONG 环境变量设置 get_ddl 函数调用返回的 CLOB 数据类型的显示大小，而 PAGESIZE 变量可避免意外的分页。

以下是查看表定义并识别引用定义范围的 SQL*Plus 命令和查询：

```
SQL> SET LONG 100000
SQL> SET PAGESIZE 999
SQL> SELECT dbms_metadata.get_ddl('TABLE', 'CHILD') AS TABLE_DEF
2 FROM dual;
```

它返回一个表定义，我在此通过删除存储信息对其进行了缩短：

```
TABLE_DEF
-----------------------------------------------
CREATE TABLE "STUDENT"."CHILD"
("CHILD_ID" NUMBER,
"BASE_REF" REF "STUDENT"."BASE_T",
"CHILD_OBJ" "STUDENT"."BASE_T",
SCOPE FOR ("BASE_REF") IS "STUDENT"."BASE",
CONSTRAINT "CHILD_PK" PRIMARY KEY ("CHILD_ID")
...
```

如你所见，子表的描述显示其 base_ref 列的范围是基表。因此，child_obj 列保存来自基表的引用副本，并使其能够像外键引用一样工作。

child_id 主键是普通标量数据类型，与嵌入对象无关。你使用以下语句向子表中插入一行：

```
SQL> INSERT INTO child
2 SELECT 1, base_ref, base_t(1, 'Gimli', b.obj_ref)
3 FROM base b
4 WHERE b.obj_name = 'Gloin';
```

SELECT 语句获取存储了 Gloin 值的行的 REF 值。Gimli 是 J.R.R. 托尔金《魔戒》中的角色，Gloin 是他的父亲。对象内部的引用让我们能够将基表中 Gloin 的行与子表中 Gimli 的行连接起来。在此场景中，我们使用基表中 obj_ref 列的值作为主键，并使用子表 base_ref 列中的复制引用作为外键。连接稍微复杂一些，因为你必须使用表别名和点表示法来访问基表行中要匹配的相关对象，如以下查询所示：

```
SQL> COLUMN father FORMAT A10
SQL> COLUMN son FORMAT A10
SQL> SELECT
2 c.child_obj.obj_name AS "Son"
3 FROM base b INNER JOIN child c
4 ON b.obj_ref = c.child_obj.obj_ref;
```

第 2 行使用表别名来引用其 child_obj 实例，因为这是必需的。你应该注意基表和子表之间的连接。b.obj_ref 引用对象表的一个列，并直接映射到对象类型的一个属性（或字段）。另一个 obj_ref 不那么容易访问。你必须引用子表别名，然后引用范围为基表的 base_ref 对象列，最后引用对象类型的 obj_ref 字段。Oracle 将这种点表示法链称为内部捕获。你需要使用内部捕获机制，因为引用对象类型列会导致非限定名称错误。

你的查询返回以下数据：

| 父亲 | 儿子 |
|--------|-----|
| Gloin | Gimli |

如果你需要在这样的查询中使用表别名，将引发类似这样的异常：

```
ON b.obj_ref = base_ref.obj_ref
*
ERROR at line 4:
ORA-00904: "BASE_REF"."OBJ_REF": invalid identifier
```

错误从 SELECT 语句的末尾返回。这意味着你会因为第 4 行缺少表别名而得到第一个错误。如果你在第 3 行提供一个别名并在第 4 行使用它，在 base_ref 列之前，那么下一个抛出的异常将在第 2 行，因为你还需要在 child_obj.obj_name 列之前加上表别名。

对象类型还允许你子类化或扩展数据类型的行为。子类化意味着你向对象添加字段（属性）并可以重写父类的方法。子类型的讨论需要理解方法，因此在第 11 章中介绍。

你需要了解关于对象类型的最后一件事是如何将它们从行收集到集合中。为了实现这一点，你需要再进行一个准备步骤。你需要创建基表类型的集合，如

```
CREATE OR REPLACE TYPE base_c IS TABLE OF base_t;
/
```

创建 UDT 类型的集合类型后，你需要 CAST、COLLECT 和 VALUE 函数将对象数据类型转换为集合类型。VALUE 函数允许你返回展平的对象类型定义，即对象类型的名称和用于构造对象类型实例的调用参数列表。COLLECT 函数（有关此函数的更多信息，请参阅附录 C）将对象类型组装成通用集合。最后，CAST 函数允许你将运行时集合转换为已定义的集合数据类型，其中对象类型是架构级对象类型。

它们共同工作如下：

```
SELECT CAST(COLLECT(VALUE(b)) AS base_c) FROM base b;
```

查询返回一个集合，你可以将其分配给集合变量。以下匿名 PL/SQL 块收集并将集合分配给局部变量：

```
SQL> DECLARE
2    lv_collection BASE_C;
3  BEGIN
4    /* Collect the object table into a collection variable
5    and assign it to a collection variable. */
6    SELECT CAST(COLLECT(VALUE(b)) AS base_c)
7    INTO   lv_collection
8    FROM   base b;
9
10   /* Read through the collection of object types and print
11   the attribute values. */
12   FOR i IN 1..lv_collection.COUNT LOOP
13     dbms_output.put('ID: ['||TO_CHAR(lv_collection(i).obj_id)||'] ');
14     dbms_output.put_line('Name: ['||lv_collection(i).obj_name||']');
15   END LOOP;
16 END;
17 /
```

第 6 到 8 行包含将对象类型列表转换为集合的语句，然后将结果分配给局部集合变量。SELECT-INTO 语句允许你将查询结果直接分配给集合变量。

