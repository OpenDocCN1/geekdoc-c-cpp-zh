

移除元素并保留一个已填充的集合，或者，在移除最后一个元素的情况下，保留一个空集合。一个独立的函数应该允许你移除一个空集合，至少当你以稳健的 OOAD 方式处理问题时。

一般来说，对于集合，你以相同的方式存储嵌套表、varrays 和对象类型——即通过调用其对象类型，该类型充当构造函数。你在括号内传递值作为实际参数（也称为参数）。TREAT 函数允许你在内存中实例化这些对象。

## PL/SQL 来解救更新 ADT 元素

PL/SQL 可以帮助弥补 UPDATE 语句无法在 ADT 中插入、更新或删除值的不足，ADT 是任何标量数据类型的 varray 或嵌套表集合。你可以开发一个 PL/SQL 函数，允许你在 ADT 集合中插入、更新或替换元素。

以下是一个函数示例，当我们专注于带有嵌套 ADT 值的测试用例而忘记 ADT 列中空值的测试用例时，该函数会成功。它更新了“嵌套表更新”部分示例中所示相同 *street_list* 元素的 *初始* 集合中的一个元素：

```
SQL> CREATE OR REPLACE FUNCTION update_collection
 2   (old_element_collection STREET_LIST
 3   , old_element_value     VARCHAR2
 4   , new_element_value     VARCHAR2 ) RETURN STREET_LIST IS
 5
 6   -- Declare and initial a new counter.
 7   lv_counter  NUMBER := 1;
 8
 9   -- Declare local return collection variable.
10   lv_element_collection STREET_LIST := street_list();
11
12   BEGIN
13   FOR i IN 1..old_element_collection.COUNT LOOP
14   IF NOT old_element_collection(i) = old_element_value THEN
15   lv_element_collection.EXTEND; -- Allocate space.
16   lv_element_collection(lv_counter) := old_element_collection(i);
17   ELSE
18   lv_element_collection.EXTEND; -- Allocate space.
19   lv_element_collection(lv_counter) := new_element_value;
20   END IF;
21   lv_counter := lv_counter + 1;
22   END LOOP;
23
24   RETURN lv_element_collection;
25   END update_collection;
26   /
```

这看起来是一个可靠的解决方案，因为你可以使用它在 unnesting UPDATE 语句中成功替换嵌套 ADT 值，例如

```
UPDATE TABLE (SELECT e.home_address
FROM employee e
WHERE e.employee_id = 1) e
SET e.street_address =
update_collection(e.street_address, 'Suite 525','Suite 522')
, e.city = 'Oakland'
WHERE e.address_id = 1;
```

前面的 UPDATE 语句之所以有效，是因为嵌套 ADT 列值是一个已初始化且已填充的集合。不幸的是，当我们更改 UPDATE 语句以适用于 Wilde E Coyote 示例（在附录前面的“插入数组和嵌套表”部分中找到）的数据集时，它会出现以下错误消息：

```
SET e.street_address =
update_collection(e.street_address, 'Suite 525','Suite 522')
*
ERROR at line 4:
ORA-06531: Reference to uninitialized collection
ORA-06512: at "STUDENT.UPDATE_COLLECTION", line 13
```

失败的原因是原始 update_collection 函数做了一个不幸的假设——即所有集合都已初始化。我们可以通过检查嵌套表列是否为空来重写示例，以管理未初始化和已初始化的集合。更改如下代码所示：

```
CREATE OR REPLACE FUNCTION update_collection
( old_element_collection STREET_LIST
, old_element_value VARCHAR2
, new_element_value VARCHAR2 ) RETURN STREET_LIST IS
...
BEGIN
IF old_element_collection IS NOT NULL THEN
FOR i IN 1..old_element_collection.COUNT LOOP
...
END LOOP;
END IF;
RETURN lv_element_collection;
END update_collection;
/
```

第 13 行和第 24 行用检查对象集合列中空元素的方式封装了替换逻辑。该检查防止了未初始化集合错误，但它确实用空集合替换了空值。这很有吸引力，因为它使函数更加内聚且不易失败，但它将列的值从空值更改为已初始化的空集合。

虽然该解决方案通常适用于大多数业务解决方案，但它可能不适用于所有业务问题。假设你让函数无法将空值作为 old_element_collection 参数的调用参数来管理，你可以在 UPDATE 语句中处理逻辑，例如使用 CASE 语句：

```
SQL> UPDATE TABLE (SELECT e.home_address
  2        FROM employee e
  3        WHERE e.employee_id = 2) e
  4   SET e.street_address =
  5        CASE
  6          WHEN e.street_address IS NOT NULL THEN
  7            update_collection(e.street_address, 'value1', 'value2')
  8        ELSE
  9            NULL
 10        END
 11   , e.city = 'Phoenix'
 12  WHERE e.address_id = 1
```

第 4 行到第 10 行展示了如何实现 CASE 语句来处理空条件，我认为这是正确的方法。编写 PL/SQL 函数来管理本应用 SQL 编写的内容，这简直是糟糕的编码，不幸的是，像这样的全面解决方案会让 PL/SQL 名声不好，因为它们被过度使用。前面的 UPDATE 语句确保你不会用已初始化的集合替换空值。

虽然你可以使用 Oracle 专有的 DECODE 语句来解决这个问题，但你不应该。如果你还没有开始，你应该开始将 SQL 代码迁移到通用的 ANSI 组件，例如 CASE 语句。

这个侧边栏向你展示了 PL/SQL 如何弥补 SQL 语法的局限，以及当 SQL 解决方案可用时，你可以覆盖 PL/SQL。作为经验法则，尝试在 SQL 有效的地方使用 SQL，因为在这些情况下它通常更快。

第 11 章向你展示了如何实现基本对象类型，以及支持它的 SQL 语句在此处讨论。

## 大型对象。

大型对象在 Oracle 中带来复杂性，因为你需要按段加载它们。毕竟，它们可以增长到 32 TB 的大小。BLOB 和 CLOB 是仅存储在数据库内部的两种数据类型。另一种大型对象类型 BFILE 是一个定位符，指向外部目录位置（参见附录前面的“外部表”部分）和文件名。第一个参数是对你在数据库中创建的虚拟目录的调用，第二个参数是相对文件名。

普通的 UPDATE 语句按如下方式处理 BFILE 定位符的更改：

```
SET = bfilename('virtual_directory_name', 'relative_file_name')
```

BLOB 和 CLOB 数据类型需要特殊处理。最常见的需求是覆盖列值。这是因为这些是二进制或字符流，它们很少被简单地编辑。

以下插图向你展示了如何更新 BLOB 列。大于 4KB 的 BLOB 列存储在事务表之外，因为它们很少更改且备份频率较低。通常的做法是在更新表的标量列之后，单独更改这些列。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_862_0.png)

这个原型语句演示了如果你要同时更新所有列时的语法。对 BLOB 列进行赋值的第一步是重新初始化，这通过 empty_blob 函数调用发生。第二步将行中的列名映射到外部流（接收端），并使用列名作为标识符。第三步将流（源端）分配给本地程序变量。基本上，这是程序与数据库之间的套接字通信，并且持续到段已加载到列中。

此示例中的本地变量可以是 PL/SQL 变量或任何外部 OCI、ODBC 或 JDBC 编程语言变量。本地变量的数据类型必须支持与本机 Oracle 数据类型的映射关系。

CLOB 数据类型的工作方式相同，如你在下一个插图中所见，SQL 语句没有区别。只有对 empty_clob 的调用不同，但这是一个你不应忽略的重要区别。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_862_1.png)

XML_TYPE 数据类型使用 empty_clob 函数来清除列的内容。毕竟，XML_TYPE 列是 CLOB 数据类型的专用化。

