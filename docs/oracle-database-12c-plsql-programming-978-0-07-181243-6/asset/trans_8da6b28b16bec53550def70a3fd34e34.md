

此程序比之前的示例更复杂，并使用表集合。在创建记录结构后，你创建另一个本地集合数据类型。然后你创建集合类型的变量。第13行将记录结构的集合批量收集到单个值中。第15至17行的范围for循环读取集合，并仅打印每条记录中的一个列值。

选择数据后，你应该能够在相同的批处理单元中插入或更新目标表。你可以使用FORALL语句来实现此操作。以下示例允许你执行批量更新：

```
SQL> DECLARE
 2  TYPE title_record IS RECORD
 3   ( id          NUMBER
 4   , title       VARCHAR2(60)
 5   , subtitle    VARCHAR2(60));
 6  TYPE title_collection IS TABLE OF TITLE_RECORD;
 7  lv_title_collection TITLE_COLLECTION;
 8
 9  CURSOR c IS
10   SELECT item_id, item_title, item_subtitle
11   FROM   item;
12
13  BEGIN
14   OPEN c;
15
16  LOOP
17   FETCH c BULK COLLECT INTO lv_title_collection LIMIT 20;
18   EXIT WHEN lv_title_collection.COUNT = 0;
19   FORALL i IN lv_title_collection.FIRST..lv_title_collection.LAST
20    UPDATE item_temp
21   SET    item_title   = lv_title_collection(i).title
22   ,      item_subtitle = lv_title_collection(i).subtitle
23   WHERE  item_id = lv_title_collection(i).id;
24  END LOOP;
25
26  END;
27  /
```

第16至20行的FORALL语句一次更新20行，但也可以轻松更新更多行。批处理减少了数据库中的上下文切换，并提高了在线事务处理应用程序的吞吐量。

## 复习部分

本节描述了关于批量操作的以下要点：

- BULK COLLECT INTO子句允许你执行批量收集，并提供LIMIT子句以设置通过批量操作处理的行的最大大小。
- FORALL语句允许你通过管理集合赋值来处理一组行。

## 函数、过程和包

PL/SQL存储程序单元通常是函数、过程、包和触发器。你也可以存储对象类型，但该讨论留待第11章。

Oracle为表、视图、序列、存储程序和类型维护一个唯一的存储对象名称列表。此列表称为命名空间。函数、过程、包和对象类型位于此命名空间中。另一个命名空间存储触发器。

存储函数、过程和包提供了一种在程序单元中隐藏实现细节的方法。它们还允许你将实现隐藏在服务器层的窥视者之外。

你可以根据形式参数列表将函数和过程分为两种子程序类型。第一种类型是按值传递的程序单元，其中所有参数都使用仅IN模式操作。第二种子程序类型是按引用传递的程序单元，具有一个或多个使用IN OUT或仅OUT模式的参数。

按值传递的函数或过程接受输入（即形式参数）并返回输出。形式参数值被传入函数，而完全不同的内容被返回到调用作用域。这就像把食材放入碗中搅拌制作蛋糕面糊一样。一旦将食材混合到面糊中，就不可能从面糊中单独提取它们。蛋糕面糊就像函数的返回值。

按引用传递的函数或过程接受可以是现有变量或值的引用的输入。IN OUT或仅OUT变量的内容可以在子程序内部更改，这意味着按引用传递的函数或过程的内容可以更改。

按引用传递的函数和过程比按值传递的函数和过程与调用程序单元更紧密耦合。这是因为它们持有外部调用作用域中声明的形式参数的引用。

Oracle Database 12c通过允许你现在设置白名单以指定哪些子程序可以调用它们，为函数、过程和包增加了分层。你可以使用ACCESSIBLE BY子句来实现此目的，该子句接受一个或多个函数、过程、包或对象类型。

### 函数

存储函数是方便的结构，因为你可以直接从SQL语句或PL/SQL程序中调用它们。所有存储函数都必须返回一个值。你也可以将它们用作右操作数，因为它们返回一个值。函数在本地声明块或数据库中定义。你通常在存储包中实现它们。

存储函数的原型是

```
CREATE [ OR REPLACE ] {EDITIONABLE | NONEDITIONABLE}
{schema.} FUNCTION function_name
(parameter [IN] [OUT] [NOCOPY] {sql_data_type | plsql_data_type}
[, parameter ] [IN] [OUT] [NOCOPY] {sql_data_type | plsql_data_type}]
[, ... ] )
RETURN {sql_data_type | plsql_data_type}
[ACCESSIBLE BY
( {[FUNCTION | PROCEDURE | PACKAGE | TYPE]} [schema.]unit_name)
[, {[FUNCTION | PROCEDURE | PACKAGE | TYPE]} [schema.]unit_name)]
[, ... ]]]
[AUTHID {DEFINER | CURRENT_USER}]
[DETERMINISTIC | PARALLEL_ENABLED]
[PIPELINED]
[RESULT_CACHE [RELIES ON table_name] IS
declaration_statements;
BEGIN
execution_statements
RETURN variable;
[EXCEPTION]
exception_handling_statements
END [function_name];
/
```

函数可以在PL/SQL赋值中用作右操作数。如果它们返回SQL数据类型，你也可以直接从SQL语句中调用它们。过程不能用作右操作数。你也不能从SQL语句中调用过程。

Oracle Database 12c允许你使用新的ACCESSIBLE BY子句限制哪些其他程序单元可以调用函数。你还可以使用AUTHID值定义具有相同模式或调用模式访问权限的函数。选择默认的DEFINER授权标识符在定义函数的同一模式中运行程序单元。选择CURRENT_USER授权标识符在调用模式中运行程序单元。

你可以使用伪表DUAL中的以下原型查询返回SQL数据类型的函数：

```
SELECT some_function([actual_parameter [, ...]])
FROM dual;
```

你不再局限于在SQL语句中按位置顺序传递实际参数。这意味着你可以在SQL中使用PL/SQL命名表示法。第8章的“调用子程序”部分介绍了命名、位置和混合表示法的工作原理。

以下是从伪表DUAL查询PL/SQL函数的相同原型：

```
SELECT some_function([formal_parameter => actual_parameter])
FROM dual;
```

当其他参数存在默认值时，命名位置调用效果最佳。当调用会失败时，仅调用一些参数没有多大意义。形式参数是可选参数。命名位置调用最适合具有可选参数的函数或过程。

你还可以使用CALL语句将函数的返回值捕获到绑定变量中。CALL语句的原型如下：

```
SQL> CALL some_function([actual_parameter [, ...]])
2 INTO some_session_bind_variable;
```

以下是一个将两个字符串连接为一个的小示例：

```
SQL> CREATE OR REPLACE FUNCTION join_strings
2 ( string1 VARCHAR2
3 , string2 VARCHAR2 ) RETURN VARCHAR2 IS
4 BEGIN
5 RETURN string1 || ' ' || string2 || '.';
6 END;
7 /
```

你现在可以从SQL查询该函数：

```
SQL> SELECT join_strings('Hello','World') FROM dual;
```

同样，你可以定义会话级绑定变量，然后使用CALL语句将变量放入会话级绑定变量中：

```
SQL> VARIABLE session_var VARCHAR2(30)
SQL> CALL join_strings('Hello','World') INTO :session_var;
```

使用存储函数时，CALL语句使用INTO子句。使用存储过程时，则不需要INTO子句。

如果像这样从伪表DUAL中选择绑定变量：

```
SQL> SELECT :session_var FROM dual;
```

你将看到：

```
Hello World.
```

函数为数据库开发人员提供了强大的功能。它们可以在SQL语句和PL/SQL块中调用。

### 过程

如前一节所述，过程不能用作右操作数。你也不能在SQL语句中使用它们。你通过过程的形式参数列表将数据移入和移出PL/SQL存储过程。与存储函数一样，你也可以在过程的声明部分定义本地命名块程序。

存储过程的原型是

```
CREATE OR REPLACE [ {EDITIONABLE | NONEDITIONABLE} ]
{schema.} PROCEDURE procedure_name
( parameter [IN] [OUT] [NOCOPY] {sql_data_type | plsql_data_type}
[, parameter [IN] [OUT] [NOCOPY] {sql_data_type | plsql_data_type}]
[, ... ] )
{ACCESSIBLE BY
({FUNCTION | PROCEDURE | PACKAGE | TYPE} {schema.}unit_name
[, {FUNCTION | PROCEDURE | PACKAGE | TYPE} {schema.}unit_name]
[, ... ] )
| {RESULT_CACHE | DETERMINISTIC | PIPELINED | PARALLEL_ENABLE | ...}
| declaration_statements
| CURRENT_USER } IS
[declaration_statements]
BEGIN
execution_statements;
[EXCEPTION]
exception_handling_statements
END procedure_name;
/
```

你可以定义带有或不带有形式参数的过程。过程中的形式参数可以是存储过程中的按值传递或按引用传递变量。按引用传递的变量同时具有IN模式和OUT模式。与函数一样，当你不提供参数模式时，过程创建假设你希望模式为按值传递变量。

