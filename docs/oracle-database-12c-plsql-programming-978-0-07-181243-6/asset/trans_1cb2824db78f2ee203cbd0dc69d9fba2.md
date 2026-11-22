

PL/SQL 按值传递函数由以下六条规则定义：

- 所有形式参数都必须使用 IN 模式定义为只写变量。
- 所有形式参数都是局部作用域变量，在函数执行期间不能更改。
- 任何形式参数都可以使用任何有效的 SQL 或 PL/SQL 数据类型。只有参数列表使用 SQL 数据类型的函数才能在 SQL 语句中工作。
- 任何形式参数都可以有默认初始值。
- 形式返回变量可以使用任何有效的 SQL 或 PL/SQL 数据类型，但流水线返回表必须在 SQL 语句中使用。你无法在另一个 PL/SQL 作用域中访问流水线表结果。
- 从 SQL 查询转换为函数的任何系统引用游标都不可写，因此必须通过 IN 模式参数传递。

## 系统引用游标函数

所有游标结果集都是存储在 Oracle SGA 中的静态结构。游标变量实际上是引用或句柄。句柄指向查询的内部缓存结果集。你通过获取记录来填充游标变量，通常使用

```
OPEN cursor_name FOR select_statement;
```

你通过引用或句柄访问游标，该引用或句柄允许你滚动其内容。一旦声明了隐式或显式游标结构，你就可以将其引用分配给 SQL 游标数据类型。你也可以将这些游标变量作为函数返回类型，或作为函数和过程签名中的 IN OUT 或 OUT 引用变量返回。结果集是只读结构。

以下演示如何使用函数返回游标：

```
SQL> CREATE OR REPLACE FUNCTION get_full_titles
  2  RETURN SYS_REFCURSOR IS
  3    lv_title_cursor  SYS_REFCURSOR;
  4  BEGIN
  5    OPEN lv_title_cursor FOR
  6      SELECT item_title, item_subtitle
  7      FROM   item;
  8    RETURN lv_title_cursor;
  9  END;
 10  /
```

该函数使用预定义的 SYS_REFCURSOR，这是一种弱类型系统引用游标。弱类型引用游标在运行时可以采用任何记录结构，而强类型引用游标则绑定到数据库目录对象。

OPEN 子句在 SGA 中为游标创建引用。然后你可以将引用作为游标变量传递给另一个 PL/SQL 块，如以下匿名块所示：

```
SQL> DECLARE
  2  /* Declare a record and collection type. */
  3  TYPE full_title_record IS RECORD
  4  ( item_title    item.item_title%TYPE
  5  , item_subtitle item.item_subtitle%TYPE ;
  6  lv_full_title_table FULL_TITLE_RECORD ;
  7  /* Declare a system reference cursor variable. */
  8  lv_title_cursor SYS_REFCURSOR ;
  9  BEGIN
 10  /* Assign the reference cursor function result. */
 11  lv_title_cursor := get_full_titles ;
 12  /* Print one element at a time. */
 13  LOOP
 14  FETCH lv_title_cursor INTO lv_full_title_table ;
 15  EXIT WHEN lv_title_cursor%NOTFOUND ;
 16  dbms_output.put_line('Title ('||lv_full_title_table.item_title||')');
 17  END LOOP ;
 18  END ;
 19  /
```

> **注意**
> 当游标传递给子程序时，循环之前永远不会有 OPEN 语句，因为游标已经打开。游标变量实际上是指向 SGA 中专用游标工作区的引用。

接收或处理块需要知道游标中存储的是什么记录类型。一些程序员利用这一要求主张你应该只使用强类型引用游标。在仅使用 PL/SQL 的解决方案中，他们有一定道理。当你通过使用 OCI 库的外部程序查询弱类型引用游标时，可以提出另一方的论点。在这些外部语言中，你可以动态发现引用游标的结构，并通过通用算法离散地管理它们。

## 确定性按值传递函数

让我们来看一个确定性按值传递函数，用于计算银行存款的未来值。以下构建了 fv 函数：

```
SQL> CREATE OR REPLACE FUNCTION fv
2 ( current_value NUMBER := 0
3 , periods NUMBER := 1
4 , interest NUMBER)
5 RETURN NUMBER DETERMINISTIC IS
6 BEGIN
7 /* Compounded Daily Interest. */
8 RETURN current_value*(1+((1+((interest/100)/365))**365-1)*periods) ;
9 END fv;
10 /
```

该函数定义了三个形式参数。其中两个是可选参数，因为它们有默认值。默认值是账户的当前余额和一年 365 天（非闰年）。第三个参数是强制性的，因为未提供值。如前所述，IN 模式是默认模式，定义函数时无需指定它。

通常做法是，强制参数位于可选参数之前。当按位置顺序提交实际参数时，这一点至关重要。Oracle Database 11g 支持位置顺序、命名表示顺序和混合表示。

定义输出变量后，你使用 CALL 语句以命名表示法运行函数：

```
SQL> VARIABLE future_value NUMBER
SQL> CALL fv(current_value => 10000, periods => 5, interest => 4)
2  INTO :future_value
3  /
```

然后你可以使用以下语句查询五年后年利率 4%、按日复利计算的 10,000 美元的未来值：

```
SQL> SELECT :future_value FROM dual;
```

或者，你可以使用 SQL*Plus 格式化并使用以下语句在 SQL 中调用函数：

```
SQL> COLUMN future_value FORMAT 99,999.90
SQL> SELECT fv(current_value => 10000, periods => 5, interest => 4) FROM dual;
```

CALL 语句和 SQL 查询都返回 $12,040.42 的结果。利息复利比年利率多产生 $40.42。根据闰年在五年中的位置，可能会多出一两分钱，但该函数在计算中不处理这种细微差别。

如第 2 章所述，Oracle Database 12c 允许你将函数嵌入到 SELECT 语句的 WITH 子句中。在将函数嵌入到 SELECT 语句的 WITH 子句之前，你需要禁用 SQL 终止符值（默认为分号 (;)）。嵌入函数的 SQL 终止符限制意味着你必须从自定义的 SQL*Plus 环境中运行 SELECT 语句。更好的替代方案是在专用的 SQL*Plus 会话中创建视图，其他程序随后可以在不使用特殊规则的情况下使用该视图。

以下确定性粘合函数和人员视图在第 2 章中介绍。它们共同演示了如何将确定性函数嵌入到 SELECT 语句的 WITH 子句中。

```
SQL> WITH
2   FUNCTION glue
3    ( pv_first_name VARCHAR2
4    , pv_last_name  VARCHAR2 RETURN VARCHAR2 IS
5    lv_full_name  VARCHAR2(100);
6   BEGIN
7    lv_full_name := pv_first_name || ' ' || pv_last_name;
8    RETURN lv_full_name;
9   END;
10  SELECT glue(a.first_name,a.last_name) AS person
11  FROM actor a
12  /
```

## 包装 Java 库的按值传递函数

可以在 Java 库中编写存储函数和过程的编程逻辑。然后，你编写一个访问该库的 PL/SQL 包装器。

以下 TwoSignersJava 库检查组账户上是否有两个授权签名人。当可以添加第二个授权签名人时，你会用它返回 0（或 false 标志）；当已经有两个授权签名人时，返回 1（或 true 标志）。你可以从 SQL*Plus 命令行创建此库：

```
SQL> CREATE OR REPLACE AND COMPILE JAVA SOURCE NAMED "TwoSignersJava" AS
/
// Required class libraries.
import java.sql.*;
import oracle.jdbc.driver.*;

// Define class.
public class TwoSignersJava {
public static int contactTrigger(Integer memberID)
throws SQLException {
Boolean duplicateFound = false; // Control default value.

// Create a Java 5 and Oracle 11g connection forward.
Connection conn =
DriverManager.getConnection("jdbc:default:connection:");

// Create a prepared statement that accepts binding a number.
PreparedStatement ps =
conn.prepareStatement("SELECT " +
"null * + " +
"FROM " +
"ON c.member_id = m.member_id " +
"WHERE " +
"HAVING COUNT(*) > 1");

// Bind the local variable to the statement placeholder.
ps.setInt(1, memberID);

// Execute query and check if there is a second value.
ResultSet rs = ps.executeQuery();
if (rs.next()) {
duplicateFound = true; // Control override value.

// Clean up resources.
rs.close();
ps.close();
conn.close();

/* Return 1 (true) when two signers and 0 when they don’t. */
if (duplicateFound) return 1;
else return 0; }}
/
```

