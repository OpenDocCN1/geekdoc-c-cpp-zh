

## 数组还是列表？

术语 *数组* 和 *列表* 均指同一类型数据的集合，该数据可以是标量数据类型或记录结构。数组是一种结构，具有固定的最大元素数量，由一组连续的数字唯一索引。一组连续的数字仅称为 *稠密索引*。程序员使用连续索引值进行迭代（逐个遍历数组）。

列表类似于数组，但又有所不同。列表没有最大元素数量限制，可以由连续或非连续索引索引。一组非连续的数字或字符串充当 *稀疏索引*。程序员必须使用迭代器遍历列表元素，从第一个元素到最后一个元素遍历每个元素之间的链接。这种行为类似于 C/C++ 编程语言中的单链表。

数组或列表中的元素可以是有序的，也可以是无序的。通常情况下，数组是有序集合。列表更常是无序集合。与数据库表最接近的对应物是无序列表。

该语句创建一个包含不超过 *三个* 30 字符可变长度字符串的数组。正斜杠 (/) 用于执行以分号终止的语句。这是一种分号充当语句终止符而非执行命令的情况。正斜杠执行数据类型的创建或替换。

需要注意的是，当现有数据类型有类型依赖项时，无法更改该数据类型。*类型依赖项* 是任何使用该数据类型或依赖于其早期定义的类型的类型、函数、过程、包、表或视图（存储查询）。

```sql
SQL> CREATE TABLE address
  2  ( address_id   NUMBER
  3  , street_address STREET_ARRAY
  4  , city         VARCHAR2(30)
  5  , state        VARCHAR2(2)
  6  , postal_code  VARCHAR2(10) );
```

## 变长数组的存储注意事项

存储的变长数组的大小取决于元素的数量和大小，加上管理空元素所需的开销。Oracle 将变长数组存储为原始值或 LOB。

Oracle 在 CREATE 语句定义变长数组列时决定如何存储它们。

当累积大小小于 4,000 字节时，Oracle 将变长数组作为原始值或 LOB 内联存储；当累积大小超过 4,000 字节时，将变长数组作为 LOB 外联存储。

嵌入变长数组 ADT 时，不需要特殊的存储子句，因为数据库根据项目数量和基础标量数据类型的所需大小分配空间。

或者，您可以使用以下语句创建一个包含 30 个字符可变长度字符串的列表：

```sql
SQL> CREATE OR REPLACE
2   TYPE street_list IS TABLE OF VARCHAR2(30);
3   /
```

然后，您可以定义一个使用 UDT street_list 作为列数据类型的表。尽管嵌套表 ADT 看起来像变长数组 ADT，但嵌套表的行为像列表，而不是数组。列表没有固定大小，这意味着如果不指定 NESTED TABLE STORAGE 子句，就无法创建表。

以下使用它定义一个地址表，以捕获地址可能需要的一个到任意数量的街道地址：

```sql
SQL> CREATE TABLE address
2   ( address_id       NUMBER
3   , street_address   STREET_LIST
4   , city             VARCHAR2(30)
5   , state            VARCHAR2(2)
6   , postal_code      VARCHAR2(10))
7   NESTED TABLE street_address STORE AS street_table;
```

如前所述，第 3 行中类似 street_list ADT 的嵌套表要求您向 CREATE TABLE 语句添加 NESTED TABLE 子句。第 7 行为 street_address 列定义 street_table 存储名称。“INSERT 语句”部分展示了如何向嵌套表插入数据的示例。

有人会问：“如何在嵌套表中创建嵌套表？”Oracle 的文档将在表中嵌套表标记为多级集合。在嵌套表中嵌套表最困难的部分是学习如何编写存储子句。然后，存储子句语法很简单。

以下通过将地址表更改为对象类型，然后将其嵌入员工表，扩展了原始设计。本示例的第一步创建一个 address_type，如下所示：

```sql
SQL> CREATE OR REPLACE TYPE address_type AS OBJECT
2   ( address_id       NUMBER
3   , street_address   STREET_LIST
4   , city             VARCHAR2(30)
5   , state            VARCHAR2(2)
6   , postal_code      VARCHAR2(10));
7   /
```

您使用以下语法创建 address_type 的列表集合：

```sql
SQL> CREATE OR REPLACE TYPE address_list AS TABLE OF address_type;
2   /
```

员工表持有一个 address_type 的嵌套表，而该嵌套表又持有一个 street_address 的嵌套表，如下所示：

```sql
SQL> CREATE TABLE employee
  2   ( employee_id   NUMBER
  3   , first_name    VARCHAR2(20)
  4   , middle_name   VARCHAR2(20)
  5   , last_name     VARCHAR2(20)
  6   , home_address  ADDRESS_LIST)
  7   NESTED TABLE home_address STORE AS address_table
  8   (NESTED TABLE street_address STORE AS street_table);
```

第 7 行为 address_type 定义嵌套表存储，与 home_address 列关联。第 8 行上的括号表示 street_address 的嵌套表是前一个嵌套表（或多级集合）的一部分。将一个表集合嵌入另一个表集合是一种类型链接形式，在查询中取消嵌套数据时会更加明显。有一个内部管理的链接将员工表与嵌套的 home_address 表连接起来，还有另一个链接将 street_address 表与 home_address 列（或嵌套表）连接起来。

当您需要为通过 OCI 集合函数访问而创建多级集合时，也可以以不同方式构建嵌套集合。您可以通过追加 RETURN AS LOCATOR 子句将嵌套集合存储为定位器值，如下所示：

```sql
SQL> CREATE TABLE employee
  2   ( employee_id   NUMBER
  3   , first_name    VARCHAR2(20)
  4   , middle_name   VARCHAR2(20)
  5   , last_name     VARCHAR2(20)
  6   , home_address  ADDRESS_LIST)
  7   NESTED TABLE home_address STORE AS address_table
  8   (NESTED TABLE street_address STORE AS street_table
  9   RETURN AS LOCATOR);
```

第 9 行指定从嵌套表检索数据可以使用定位器引用，但您也可以忽略定位器引用（会导致性能损失）。定位器引用允许您更快地恢复嵌套表的内容，因此当嵌套集合包含大量元素时，它们应该是您的选择。编写使用定位器引用的查询时，您使用 NESTED_TABLE_GET_REFS 提示，这将在本附录稍后的“取消嵌套查询”部分中展示。

虽然您已经了解了如何实现嵌套表，但它们很复杂，对不断变化的业务要求不够灵活。只有在满足常规主键到外键关系无法满足的特定需求时才使用它们。有关嵌套表的更多信息，请参阅 Oracle Database SQL Language Reference 12c Release。

## 约束

表约束可以应用于单个列或多个列。这是因为表约束由其在 CREATE TABLE 语句语法中的位置定义。它们出现在最后一个列定义之后。然而，这实际上使它们成为外联语法。表约束应用于多个列，或跨行强制执行唯一约束。

## 嵌套表设计模式

嵌套表是 Oracle 对象关系模型 (ORM) 实现的高级功能。它们在表之间提供内部连接，其行为类似于面向对象编程中的内部类。

与 OOPs 中的内部类一样，无法直接访问内部类。您必须先通过外部（或容器）类。数据库设计中表之间的这种关系称为 ID 依赖关系。发现 ID 的唯一方法是通过持有嵌套表键的表。

如果后续的业务模型发现需要使用嵌套表数据，则必须更改设计以开放对嵌套数据的访问。这意味着删除嵌套表，并将其改为通过主键到外键关系连接的普通表。这种更改通常代价高昂。普通表的主键到外键关系更灵活（对于好奇的人来说，它们的官方标签是非 ID 依赖关系）。

虽然很少以外联约束的形式编写，但您可以以这种方式编写单列主键。它们不常见的原因是，单个主键约束同时强制执行非空约束和唯一列约束，并且它们是唯一会取代内联主键的约束。语法要求您将列名作为约束的参数提供。与内联约束一样，您有两种选择：一种使用系统生成的约束名称，另一种使用用户定义的名称。

以下是带有系统生成约束名称的外联主键约束示例：

```
, PRIMARY KEY(system_user_id)
```

以下是带有用户定义名称的相同约束：

```
, CONSTRAINT pk_system_user PRIMARY KEY(system_user_id)
```

多列主键约束如下所示：

```
, CONSTRAINT pk_contact PRIMARY KEY(first_name, last_name)
```

检查约束通常作为外联约束出现，因为涉及的列可以包含其他内联约束，例如非空约束。带有系统生成约束名称的检查约束如下所示：

```
, CHECK(salary > 0 AND salary < 50000)
```

添加用户定义名称后，约束如下所示：

```
, CONSTRAINT ck_employee_01 CHECK(salary > 0 AND salary < 50000)
```

多列上的表约束如下所示：

```
, CONSTRAINT ck_employee_02 CHECK
((salary BETWEEN 0 AND 49999.99 AND employee_class = 'NON-EXEMPT')
OR (salary BETWEEN 50000 AND 249999.99 AND employee_class = 'EXEMPT')
OR (salary BETWEEN 250000 AND 999999.99 AND employee_class = 'EXECUTIVE'))
```

