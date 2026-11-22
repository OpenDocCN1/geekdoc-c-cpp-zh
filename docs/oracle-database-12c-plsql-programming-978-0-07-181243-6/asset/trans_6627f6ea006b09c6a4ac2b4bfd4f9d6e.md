
现在，让我们尝试使用数据目录中同名的函数来替换它：

```sql
SQL> CREATE OR REPLACE FUNCTION hello_world RETURN VARCHAR2 IS
2  BEGIN
3  RETURN 'Hello World!';
4  END;
5  /
```

它会引发以下异常：

```
CREATE OR REPLACE FUNCTION hello_world RETURN VARCHAR2 IS
*
ERROR at line 1:
ORA-00955: name is already used by an existing object
```

在尝试创建 hello_world 函数之前，我们需要先删除现有的 hello_world 过程。这是新 PL/SQL 程序员似乎经常遇到的一个小技巧。

有关存储程序的更多信息，请参阅第 4、8 和 9 章。

## 对象类型

虽然对象类型主要是 PL/SQL 的讨论话题，因为它们的类型主体实现是用 PL/SQL 编写的，但对象类型也可以定义为没有实现的 SQL 级对象。SQL 级对象是 UDT，任何 UDT 都可以是

- 作为对象类型分组的一组与定位相关的属性
  - 没有用户定义的构造函数和成员函数及过程
  - 有用户定义的构造函数和成员函数及过程
- 标量数据类型的数组或列表，称为属性数据类型 (ADT)
- UDT 对象的集合

没有用户定义构造函数或任何成员函数或过程的非集合 UDT 对象类型更像是计算机科学中记录结构的自由浮动数据行。记录结构的字段更常被称为属性，因为面向对象分析与设计 (OOAD) 是这样称呼它们的。单个属性标量数据类型的集合称为属性数据类型 (ADT)。

ADT 和 UDT 可以作为函数、过程和对象中的参数、返回类型或局部变量。Oracle Database 12c 已将 PL/SQL 对象类型从之前仅限于 PL/SQL 范围的限制中提升出来。尽管已提升，但它们并未取代 SQL 对象类型，后者也可以是表中列的数据类型。该列如何演变将在本附录后面的“ALTER 语句”部分的“对象类型”小节中描述。

Oracle Database 12c 将对象类型分类为持久对象或瞬态对象。函数或过程的任何参数、函数或过程的返回数据类型，或命名或未命名块中的局部变量都是瞬态对象。瞬态对象生命周期短暂，因为其生命周期受使用它们的程序单元生命周期的限制。持久对象生命周期长，因为它们在表中作为列的数据类型使用，不太可能更改。

### 业务用例

UDT 使您能够创建带有默认构造函数的数据结构和集合，就像表定义为 INSERT 语句创建默认签名一样——按数据类型的位置签名。您也可以像在任何面向对象编程语言中一样为这些对象类型定义方法。UDT 数据类型可以作为带有数据的对象实例在 SQL 和 PL/SQL 存储程序之间传递，但有一个限制。除非您使用 COLLECT 内置函数将其放入 varray 或表集合中，然后再使用 TABLE 内置函数将其读入查询结果集，否则无法在 SQL SELECT 列表中读取 UDT，并且由于 Oracle 支持对象类型演变，它们可以成为通用列数据类型。

使用对象类型的第一步是在 SQL 或 PL/SQL 中创建结构。由于我们的对象表函数需要一个对象类型，因此我们将在本节中开发它。我们的 item_structure 示例包含一个代理键 id 列、一个描述性 lookup 文本字段，以及一个 user_name 列，该列将保存负责查询对象表函数视图的架构名称。有关对象表函数视图的 PL/SQL 实现，请参阅前一节“对象表函数视图”。

```sql
SQL> CREATE OR REPLACE
2  TYPE item_structure IS OBJECT
3    ( id            NUMBER
4      , lookup      VARCHAR2(30)
5      , user_name   VARCHAR2(30));
6  /
```

您可能会注意到，前面的语句通过拆分语法来说明 SQL 和 PL/SQL 元素来创建对象类型。第 1 行上的 CREATE OR REPLACE 和 /（正斜杠）是 SQL 元素，第 2 至 4 行上的定义是 PL/SQL 元素。大致来说，PL/SQL 记录和 SQL 对象之间唯一的区别是在第 2 行 IS 后面选择 OBJECT 作为关键字。PL/SQL 记录结构使用 IS RECORD。设计要求将当前 USER 值插入 user_name 列。

如前一节“对象类型”中所示，您可以像描述表一样从 SQL*Plus 命令行描述对象类型。例如，以下内容描述了 item_structure 对象：

| 名称 | 为空？ | 类型 |
|------|-------|------|
| ID | | NUMBER |
| LOOKUP | | VARCHAR2(30) |
| USER_NAME | | VARCHAR2(30) |

第 11 章介绍了带有方法的对象类型和主体，但在此我们将其简单作为保存数据的结构。创建对象类型后，您可以使用以下语法创建对象类型的集合：

```sql
SQL> CREATE OR REPLACE
2  TYPE item_lookup IS TABLE OF item_structure;
3  /
```

与前面的示例类似，创建结构集合的语法包含 SQL 和 PL/SQL 元素。第 1 行和第 3 行是 SQL 元素，第 2 行是 PL/SQL 对象类型结构。像这样没有对象主体的结构有一个默认构造函数，并且遵循 INSERT 语句中表的模式。您按创建结构时定义的相同位置顺序插入元素（或者，在 OOPL 术语中，_属性_），有一个例外：PL/SQL 支持命名表示法，允许您混合顺序，因为您在逐个标记参数。

同样，您可以描述 _item_lookup_ 集合 UDT：

item_lookup TABLE OF ITEM_STRUCTURE

| 名称 | 为空？ | 类型 |
|------|-------|------|
| ID | | NUMBER |
| LOOKUP | | VARCHAR2(30) |
| USER_NAME | | VARCHAR2(30) |

您应该注意，UDT 集合的描述包括一行，用于标识它是另一种 UDT 类型的 TABLE。SQL*Plus DESCRIBE 语句的其余部分显示基础 _item_structure_ UDT。

您可以在前一节“嵌套集合类型”中看到将 UDT 集合用作嵌套表的示例。替代方法是在 PL/SQL 块中使用对象表，如前一节“对象表函数视图”中讨论的那样。

## 外部表

Oracle 允许您定义外部组织表。外部组织表在数据库中看起来像普通表，但是是读取或读写操作系统文件的结构。只读文件可以是逗号分隔值 (CSV)、制表符分隔值 (TSV) 或位置特定文件。读写文件以 Oracle Data Pump 专有格式存储。但是，这两种文件类型都称为 _平面文件_。

## Oracle Database 11g 中的功能还是偶然？

尽管文档中未对此进行任何说明，Oracle Database 11g 提供了在仅定义基础对象类型规范和扩展基础对象类型属性列表的特化时，向基础对象类型插入数据的功能。这意味着您不需要实现对象类型主体即可使用基础类型实现列的重载。

Oracle Database 12c 删除了该行为，任何在未实现对象类型主体的情况下尝试重载对象列的操作都会引发以下异常：

```
ERROR at line 1:
ORA-04067: not executed, type body "STUDENT.ITYPE" does not exist
ORA-06508: PL/SQL: could not find program unit being called: "STUDENT.ITYPE"
ORA-06512: at line 1
```

Oracle Database 12c 确实允许在使用适当构造函数实现对象类型主体时重载基础对象类型的列。
