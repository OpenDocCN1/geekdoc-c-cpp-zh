
其他语法。这是个好问题！来自伪表dual的日期、数值或字符串字面量并没有多大附加价值；相反，价值出现在源是查询返回的一行时。记录结构语法允许你将单行子查询（带有多个列）的返回值直接赋给目标表的一行。

下面是从子查询到记录结构的赋值示例：

```
SQL> UPDATE item
2   SET (item_title, item_rating) =
3     (SELECT item_title, item_rating
4       FROM item
5       WHERE item_barcode = 'B004ABZW0G')
6   WHERE item_title = 'Pirates of the Caribbean 4';
```

子查询中的item_title和item_rating值将被赋给item表中对应的列，前提是item_title列包含字符串字面量值。当你添加相关性时，这种赋值的威力会增大，因为你可以在单个UPDATE语句中处理数据集。（本内容将在本章后面的“通过相关查询更新”部分中介绍。）

Oracle Database 12c数据库中包含两种专门形式的UPDATE语句。一种用于对象类型的集合，另一种用于标量和大对象类型。在UPDATE语句内使用TABLE函数的结果，使你能够更新嵌套表（对象类型的集合）。RETURNING INTO子句通过将UPDATE语句中的值或引用返回到调用作用域，来支持标量和大对象。示例中的调用作用域是SQL*Plus会话，但也可能是用PL/SQL或C、C++、C#或Java编写的外部程序。这种技术让你无需重新查询表即可访问最近更新的值，在大对象的情况下，这种技术允许你通过Web应用程序读取和写入大对象。

## RETURNING INTO子句

你可以将RETURNING INTO子句附加到任何UPDATE语句。RETURNING INTO子句允许你将更新后的列值检索到局部作用域变量中。这样你就可以在UPDATE语句后避免重新查询列。

我们可以使用一个简短的示例来演示这个概念，因为即使是最短的示例也可以使用会话级绑定变量。绑定变量消除了使用Java或PHP等过程式编程语言来演示概念的必要性。如附录A所述，SQL*Plus命令声明会话级绑定变量。此示例需要一对会话级变量作为RETURNING INTO子句的目标。你可以使用以下语法声明这两个绑定变量：

```
SQL> VARIABLE bv_title VARCHAR2(60)
SQL> VARIABLE bv_rating VARCHAR2(60)
```

以下演示了使用RETURNING INTO短语的UPDATE语句：

```
SQL> UPDATE item
2   SET (item_title, item_rating) =
3     (SELECT 'Pirates of the Caribbean: On Stranger Tides',
4            'PG-13'
5       FROM dual)
6       WHERE item_title = 'Pirates of the Caribbean 4'
7       RETURNING item_title, item_rating INTO :bv_title, :bv_rating;
```

更新到表中的值将在局部变量中返回。可以使用SQL*Plus格式和查询来显示它们。

```
COLUMN bv_title    FORMAT A44 HEADING ":bv_title"
COLUMN bv_rating   FORMAT A12 HEADING "bv_rating"
SELECT :bv_title AS bv_title, :bv_rating AS bv_rating FROM dual;
```

标题值用双引号括起来，以便在列标题中使用冒号。这将返回针对dual表的查询中的字面量值：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_853_0.png)

请注意，RETURNING INTO短语有多个限制：

- 更新多于一行时失败。
- 当表上定义了BEFORE UPDATE触发器且表达式列表包含主键或其他NOT NULL列时失败。
- 当表达式列表包含LONG数据类型时失败。
- 当UPDATE语句进行并行处理或针对远程对象操作时失败。
- 更新带有INSTEAD OF触发器的视图时不允许。

返回标量、BLOB或CLOB数据类型是利用RETURNING INTO短语的最有效方式。RETURNING INTO短语在Web应用程序中非常有利。Web应用程序将实现一个存储过程以启动事务上下文并传递用于更新CLOB列的引用。

```
SQL> CREATE OR REPLACE PROCEDURE web_load_clob_from_file
2   ( pv_item_id    IN   NUMBER
3   , pv_descriptor IN OUT CLOB ) IS
4   BEGIN
5     -- A FOR UPDATE makes this a DML transaction.
6     UPDATE item
7     SET        item_desc = empty_clob()
8     WHERE      item_id = pv_item_id
9     RETURNING  item_desc INTO pv_descriptor;
10    END web_load_clob_from_file;
11   /
```

第3行过程中序签名中的pv_descriptor参数使用IN OUT操作模式，这是一种按引用传递机制。它有效地使将指向CLOB列的引用发送到调用程序成为可能。RETURNING INTO子句在第9行将引用分配给参数。有了引用，外部程序随后可以更新CLOB列。

## 如何从PHP写入CLOB列

虽然本书不是关于如何编写PHP以使用Oracle数据库，但使用PHP的示例可以向你展示如何从web_load_clob_from_file过程捕获句柄。

将大文件写入CLOB列的PHP函数如下：

```
if ($c = oci_connect(SCHEMA, PASSWORD, TNS_ID)) {
    // Declare input variables.
    (isset($_POST['id'])) ? $id = (int) $_POST['id'] : $id = 1021;
    (isset($_POST['title'])) ? $title = $_POST['title'] : $title = "Harry #1";

    // Declare a PL/SQL statement and parse it.
    $stmt = "BEGIN web_load_clob_from_file(:id,:item_desc); END;";
    $s = oci_parse($c,$stmt);

    // Define a descriptor for a CLOB and variable for CLOB descriptor.
    $rlob = oci_new_descriptor($c,OCI_D_LOB);
    oci_define_by_name($s,':item_desc',$rlob,SQLT_CLOB);

    // Bind PHP variables to the OCI types.
    oci_bind_by_name($s,':id',$id);
    oci_bind_by_name($s,':item_desc',$rlob,-1,SQLT_CLOB);

    // Execute the PL/SQL statement.
    if (oci_execute($s,OCI_DEFAULT)) {
        $rlob->save($item_desc);
        oci_commit($c);
    }

    // Release statement resources and disconnect from database.
    oci_free_statement($s);
    oci_close($c);
} else {
    // Assign the OCI error and manage error.
    $errorMessage = oci_error();
    print htmlentities($errorMessage['message'])."<br />";
    die();
}
```

这四个加粗的行使读取和写入CLOB列成为可能。这些行分别定义一个匿名PL/SQL块作为语句、创建一个套接字、将占位符和语句映射到套接字，并通过套接字将CLOB写入文件。

如果你有兴趣了解更多关于PHP和Oracle数据库的内容，可以查阅《Oracle Database 10g Express Edition PHP Web Programming》（Oracle Press）。前12章涵盖PHP，最后3章涵盖Oracle的OCI库。或者，你可以参考Oracle网站上的《Oracle Database 2 Day + PHP Developer's Guide 12c Release》。

你可以查看第10章，了解如何编写此类编程逻辑以在Oracle Database 12c中支持Web应用程序和大对象的详细信息。

## 嵌套表更新

嵌套表是列表，类似于数组但没有最大行数。因此，当由对象类型定义时，列表模拟数据库表。对象类型在Oracle数据库中充当记录数据结构。这是可能的，因为Oracle是一个对象关系数据库。

原始SQL设计没有考虑对象类型或对象类型集合的概念。这使Oracle有责任将对这些对象类型的调用纳入SQL扩展中。接口相当直接，但对通过INSERT和UPDATE语句在嵌套表和数组上可以执行的操作有限制。你可以插入或更新完整的嵌套表，但不能仅替换嵌套表中的某些元素。PL/SQL允许你访问和操作嵌套表和数组的元素。第8章将向你展示如何对现有嵌套表进行此类更改。

> **注意** 标量类型的集合是ADT，而SQL结构的集合是UDT。

此示例重新访问本附录前面的employee表。以下是表的定义：

| 名称 | 可空？ | 类型 |
| :--- | :--- | :--- |
| EMPLOYEE_ID | | NUMBER |
| FIRST_NAME | | VARCHAR2(20) |
| MIDDLE_NAME | | VARCHAR2(20) |
| LAST_NAME | | VARCHAR2(20) |
| HOME_ADDRESS | | ADDRESS_LIST |

home_address列是一个名为address_list的UDT集合。为了避免回到本附录的前面部分，address_list UDT包含一个address_type UDT（充当记录数据结构的对象类型），而address_type UDT包含另一个标量变量的嵌套表。这意味着该表包含多个嵌套表。

你还可以在SQL*Plus中使用DESCRIBE命令描述address_list UDT：

| 名称 | 可空？ | 类型 |
| :--- | :--- | :--- |
| ADDRESS_ID | | NUMBER |
| STREET_ADDRESS | | STREET_LIST |
| CITY | | VARCHAR2(30) |
| STATE | | VARCHAR2(2) |
| POSTAL_CODE | | VARCHAR2(10) |

这个集合是一个嵌套表。你可以从它说TABLE OF中看出这一点。ADT或UDT数组会在相应对象结构的名称之前打印VARRAY (n) OP短语。这
