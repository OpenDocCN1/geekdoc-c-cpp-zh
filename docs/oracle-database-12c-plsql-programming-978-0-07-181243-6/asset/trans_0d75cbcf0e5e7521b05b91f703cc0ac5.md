

示例包含一个嵌套的 street_list 表集合，它是一个 ADT（抽象数据类型）。您可以以同样的方式描述它，它显示如下：

```
street_list TABLE OF VARCHAR2(30)
```

如前所述，这种表结构称为多表嵌套。它本质上很复杂。当您想要修改 UDT（用户定义类型）时，这种设计也会带来迁移问题。您必须将数据放在某个地方，删除表，然后以创建它们的相反顺序重新添加 UDT——至少直到您到达要更改的 UDT。更改后，您需要重新创建所有数据类型和表，并将数据迁移回新表。

执行更新时，您需要替换整个嵌套表元素。您可以读取其中的内容，并通过 PL/SQL 或其他利用 Oracle Call Interface (OCI)、Open Database Connectivity (ODBC) 或 Java Database Connectivity (JDBC) 的过程式语言来识别更改的位置。这假设您已编写代码逻辑来捕获所有现有数据并动态构建 UPDATE 语句。NDS 允许您动态创建此类 SQL 语句。您可以在第 13 章中阅读有关 NDS 的内容。

在本附录的前面，我们向 employee 表中插入了一行。以下是如何从嵌套表中提取信息到标量列的普通结果集中：

```
-- These SQL*Plus commands format the columns for display.
COLUMN employee_id FORMAT 999 HEADING "ID|EMP"
COLUMN full_name FORMAT A16 HEADING "Full Name"
COLUMN address_id FORMAT 999 HEADING "ID|UDT"
COLUMN st_address FORMAT A16 HEADING "Street Address"
COLUMN city FORMAT A8 HEADING "City"
COLUMN state FORMAT A5 HEADING "State"
COLUMN postal_code FORMAT A5 HEADING "Zip|Code"
```

```
SQL> SELECT
2 e.employee_id
3 , e.first_name || ' ' || e.last_name AS full_name
4 , st.address_id
5 , st.column_value AS st_address
6 , st.city
7 , st.state
8 , st.postal_code
9 FROM employee e CROSS JOIN
10 TABLE(e.home_address) st CROSS JOIN
11 TABLE (street_address) sa
12 ORDER BY 2, 3, 4;
```

它使用交叉连接将嵌套表数据提取到包含它的单行中。在此过程中，交叉连接会为嵌套表的每一行复制单行的内容。此示例首先解开 home_address 中的 street_address，然后解开容器 employee 表中的 home_address。它返回四行，因为每个嵌套表中都有两行，而示例表中只有一行。交叉连接产生笛卡尔积，即一个集合的行数乘以另一个集合的行数，或者在此例中为三个集合行数的乘积（1 x 2 x 2 = 4）。它生成以下输出：

| ID | 全名 | ID | 街道地址 | 城市 | 州 | 邮编 |
|---|---|---|---|---|---|---|
| EMP | 全名 | UDT | 街道地址 | 城市 | 州 | 代码 |
| 1 | Sam Yosemite | 1 | 1111 Broadway | Oakland | CA | 94612 |
| 1 | Sam Yosemite | 1 | Suite 322 | Oakland | CA | 94612 |
| 1 | Sam Yosemite | 2 | 1111 Broadway | Oakland | CA | 94612 |
| 1 | Sam Yosemite | 2 | Suite 525 | Oakland | CA | 94612 |

假设您想将第二行中的 Suite 525 更改为 Suite 521。替换整个结构时，UPDATE 语句如下：

```
SQL> UPDATE employee e
2   SET e.home_address =
3       address_list(
4   address_type(1
5           , street_list('1111 Broadway','Suite 322')
6           ,'Oakland'
7           ,'CA'
8           ,'94612')
9       , address_type(2
10          , street_list('1111 Broadway','Suite 521')
11         ,'Oakland'
12         ,'CA'
13         ,'94612'))
14  WHERE e.first_name = 'Sam'
15  AND e.last_name = 'Yosemite';
```

替换 UDT 内容的语法是使用数据类型名称作为对象构造函数，然后提供一个列表。第 4 到 8 行被突出显示，以演示 address_type UDT 的构造函数。第 5 行和第 10 行分别被突出显示，以展示 street_list ADT 的构造函数。在前面的语句中，逗号分隔的列表显示了嵌套表的构造函数。当然，您可能只希望嵌套更改不频繁且不值得单独建立表的数据。

您还可以使用一些复杂的 UPDATE 语法仅替换嵌套 address_type UDT 的一个元素。UPDATE 语句之所以复杂，是因为它使用查询来查找 employee 表中一行的嵌套表。然后 TABLE 函数将对象集合转换为 SQL 结果集（正式称为聚合结果集）。这种结果集也可能称为内联视图、运行时表、派生表或公用表表达式。UPDATE 语句允许您更改 address_list 集合中 address_type UDT 第一个元素的 city 值。

```
SQL> UPDATE TABLE (SELECT e.home_address
2                   FROM   employee e
3                   WHERE  e.employee_id = 1) e
4   SET   e.city = 'Fremont'
5   WHERE e.address_id = 1;
```

第 3 行引用 employee 表中 employee_id 列值等于 1 的行。第 5 行引用 home_address 对象集合列的 address_id 列值，其值等于 1。不幸的是，虽然地址的城市是正确的，但 Suite 521 是错误的。它应该是 Suite 522。在 SQL 中，无法单独替换 varray 或标量数据类型嵌套表的一个元素。尝试将使用前面查询中显示的相同交叉连接逻辑，该查询用于拆分嵌套表，如下所示：

```
SQL> UPDATE TABLE(SELECT addr.street_address
  2      FROM employee e CROSS JOIN TABLE(e.home_address) addr
  3      WHERE e.employee_id = 1
  4      AND addr.address_id = 1)
  5  SET column_value = 'Suite 522';
  6  WHERE column_value = 'Suite 521';
```

尽管查询返回预期的结果集，但 SET 子句中的赋值失败。您无法对标量数据类型解开的嵌套表返回的默认 column_value 列进行赋值。它会引发 ORA-25015 错误：

```
SET column_value = 'Suite 522';
*
ERROR at line 5:
ORA-25015: cannot perform DML ON this nested TABLE VIEW COLUMN
```

错误文档似乎没有解释为什么它不起作用。冒险猜测，我认为标量数据类型（或 ADT）的集合与 UDT 的集合处理方式不同。至少，两者之间存在差异：标量集合可用于结果缓存 PL/SQL 函数，而 UDT 集合则不可。

以下示例允许您重置城市，并通过替换整个 street_list 实例来替换嵌套地址元素：

```
SQL> UPDATE TABLE (SELECT e.home_address
  2      FROM employee e
  3      WHERE e.employee_id = 1) e
  4  SET e.street_address = street_list('1111 Broadway','Suite 522')
  5  , e.city = 'Oakland'
  6  WHERE e.address_id = 1;
```

第 4 行存储标量集合的完整构造函数。当只有少数元素时，这并不太困难，但列表很长时会变得繁琐。此类 UPDATE 语句的替代方案是使用 PL/SQL，它允许您逐个元素导航集合，然后处理单个列表元素。

您可以编写 PL/SQL 函数，用于插入、更新或删除 ADT 集合列的元素。插入元素的函数应在添加之前检查是否存在空集合或已填充的集合，并且在插入发现集合列中有 null 值时，函数应在添加元素之前初始化集合。更新函数是更新嵌套 ADT 列的最简单方法。这是因为您可以在尝试追加或更改 ADT 列的元素之前，保证函数内部有一个已初始化的集合。函数内部的此功能可帮助您管理潜在 null 值的问题。您应该查看“PL/SQL to the Rescue of Updating an ADT Element”侧边栏，以了解更完整的实现方法。删除元素函数应

