

第 3 行将 get_title 函数定义为结果缓存函数。当函数是确定性的时，缓存结果在调用之间不会改变。当函数是非确定性的时，它们会改变。所有依赖表中数据的函数都是非确定性的。在处理非确定性函数时，您使用 RELIES_ON 子句。

当 RELIES_ON 列表中的任何表发生更改时，缓存值将被丢弃。在这种情况下，如果对项目表执行 INSERT、UPDATE 或 DELETE 语句，Oracle 会丢弃缓存结果。

虽然某些表更改可能不值得丢弃缓存结果，但您应该常规列出结果缓存函数中引用的所有表。只有在子句中包含所有表时，RELIES_ON 子句才能确保结果集相对于源数据更改的完整性。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_355_0.png)

**注意** *RELIES_ON 子句可以接受一个实际参数或一组实际参数。*

您可以使用以下匿名块程序测试 get_title 函数：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_355_1.png)

```sql
SQL> DECLARE
   lv_list STRINGS;
   BEGIN
   lv_list := get_title('Harry');
   FOR i IN 1..lv_list.LAST LOOP
   dbms_output.put_line('list ['||i||'] : '||lv_list(i)||' ');
   END LOOP;
   END;
   /
```

如前面带有管道表函数的示例所示，您可以在查询中测试 get_title 函数：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_355_2.png)

```sql
SQL> SELECT column_value
   FROM TABLE(get_title('Harry'));
```

调用结果缓存函数后，您插入、删除或更新依赖数据。然后，您会发现显示新的结果集。此更改确保过时数据永远不会误导用户。RELIES_ON 子句确保结果集的完整性，但它确实会带来一些处理开销。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_355_3.png)

**提示** *您应考虑在数据仓库实现中排除 RELIES_ON 子句，以提高事务效率。*

前面的章节已介绍定义函数的可用选项。讨论按值传递函数时，假设您已掌握这些技能。

## 按值传递函数

按值传递函数在被调用时接收值。完成后，它们返回单个内容。此类函数的棘手之处在于输入和输出的数据类型。输入是形式参数，在按值传递程序中只有一种模式，即仅 IN 模式。仅 IN 模式意味着您将变量值或文字值的副本作为原始输入发送到函数中。这些副本是实际参数或调用参数。所有原材料（调用参数）在生产成品（或此类函数的返回值）过程中被消耗。函数的返回类型值必须在 PL/SQL 块中赋值给变量，但也可以作为 SQL 查询中的表达式返回。

函数返回单个输出变量。输出变量可以是标量值或复合数据类型。这意味着当变量是复合数据类型时，单个变量可以包含多个内容。

如前所述，当函数不更改包变量或数据库值时，您可以将按值传递函数定义为确定性或并行启用。您还可以定义函数以返回模仿 SQL 或 PL/SQL 集合的管道表。管道函数的结果要求您在 SQL 作用域中使用它们。除使用管道结果创建的函数外，所有函数都支持结果缓存。

函数是否与文件系统或数据库交互，不影响它们在 PL/SQL 代码块中的行为。您可以使用函数将结果赋值给变量，或将变量作为表达式返回。本章前面的图 8-1 说明了在赋值操作中将函数用作右操作数。

示例 hello_whom 函数（经典 hello_world 函数的一个变体）演示了按值传递函数：

```sql
SQL> CREATE OR REPLACE FUNCTION hello_whom
   ( pv_name IN VARCHAR2 ) RETURN VARCHAR2 IS
   /* Default name value. */
   lv_name VARCHAR2(10) := 'World';

BEGIN
   /* Check input name and substitute a valid value. */
   IF pv_name IS NOT NULL THEN
     lv_name := pv_name;
   END IF;

   /* Return the phrase. */
   RETURN 'Hello '||lv_name||'!';
END;
/
```

当您从查询中调用 hello_whom 函数时，如下所示：

```sql
SQL> SELECT hello_whom('Henry') AS "Salutation"
   FROM dual;
```

它打印

| 称呼 |
|------------|
| Hello Henry! |

第 2 行明确指定了按值传递参数的 IN 操作模式。当未提供模式时，参数的默认模式为 IN。因此，从函数签名中省略它不会改变按值传递参数的操作模式。

以下第 2 行在功能上与前一行等效：

```sql
   ( pv_name VARCHAR2 ) RETURN VARCHAR2 IS
```

一般而言，提供操作模式可以增加函数的清晰度。但是，大多数程序员会将其省略。

经验不足的程序员有时会颠倒 IF 块的逻辑，检查空参数，然后尝试将局部变量赋值给参数：

```sql
   IF pv_name IS NULL THEN
   pv_name := lv_name;
```

它引发以下消息：

```
Errors for FUNCTION HELLO_WHOM:
LINE/COL ERROR
--------------------------------------------------------------------------------

8/5 PL/SQL: Statement ignored
8/5 PLS-00363: expression 'PV_NAME' cannot be used as an assignment target
```

您可以将返回变量的函数作为表达式使用，方法是将其放在对另一个 PL/SQL 内置函数的调用中，如下所示：

```sql
SQL> EXECUTE dbms_output.put_line( TO_CHAR( pv(10000, 5, 6), '9,999.90' ) );
```

前一行中，最内嵌的按值传递函数首先运行。这意味着对 pv 函数的调用将返回值作为调用参数传递给 TO_CHAR SQL 内置函数。TO_CHAR 函数使用作为第二个调用参数提供的格式掩码格式化第一个调用参数的值。启用 SERVEROUTPUT 时，它输出以下内容：

```
7,472.58
```

前面的示例使用了本章“DETERMINISTIC 子句”部分中演示的 pv 函数。它还使用了 TO_CHAR 内置函数，有关详细信息，请参阅附录 D 中的 SQL 内置函数。

如前所述，Oracle Database 12c 引入白名单作为新功能。您可以像这样将先前的 hello_who 函数加入白名单：

```sql
SQL> CREATE OR REPLACE FUNCTION hello_who
   ( pv_name IN VARCHAR2 ) RETURN VARCHAR2
   ACCESSIBLE BY
   ( FUNCTION video.gateway
   , PROCEDURE video.backdoor
   , PACKAGE video.api
   , TYPE video.hobbit ) IS
   /* Default name value. */
```

```sql
   lv_name   VARCHAR2(10) := 'World';
   BEGIN
   /* Check input name and substitute a valid value. */
   IF pv_name IS NOT NULL THEN
       lv_name := pv_name;
   END IF;
   /* Return the phrase. */
   RETURN 'Hello '||lv_name||'!';
   END;
   /
```

第 3 至 7 行指定了调用者的授权列表，即白名单。白名单授权一组函数、过程、包和对象类型执行某些活动。它们与黑名单相反，黑名单禁止访问一组函数、过程、包和对象类型。将 hello_who 函数加入白名单后，您可以尝试从查询中调用它，如下所示：

```sql
SQL> SELECT hello_who('Henry') AS "Salutation"
   FROM   dual;
```

它引发以下异常：

```
SELECT hello_who('Henry') AS "Salutation"
       *
ERROR at line 1:
ORA-06552: PL/SQL: Statement ignored
ORA-06553: PLS-904: insufficient privilege to access object HELLO_WHOM
```

目前，似乎没有任何方法可以从架构向查询授予权限。这意味着您需要将对 hello_world 函数的调用封装在授权模块中，例如此网关函数：

```sql
SQL> CREATE OR REPLACE FUNCTION gateway
   (pv_name IN VARCHAR2 ) RETURN VARCHAR2 IS
   BEGIN
   /* Return the phrase. */
   RETURN hello_who(pv_name);
   END;
   /
```

当您从查询中调用授权的网关函数时，如下所示：

```sql
SQL> SELECT gateway('Samuel') AS "Salutation"
   FROM   dual;
```

它调用第 5 行中的白名单 hello_who 函数并返回以下结果：

| 称呼 |
|------------|
| Hello Samuel! |

