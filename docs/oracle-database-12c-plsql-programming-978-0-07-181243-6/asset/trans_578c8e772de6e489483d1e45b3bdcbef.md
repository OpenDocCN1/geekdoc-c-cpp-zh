

表 C-3. USERENV 命名空间中 SYS_CONTEXT 的预定义参数

| 参数 | 返回值 |
| :--- | :--- |
| OS_USER | 返回发起当前数据库会话的操作系统用户帐户。 |
| POLICY_INVOKER | 返回行级安全性 (RLS) 策略函数的调用者。 |
| PROXY_ENTERPRISE_IDENTITY | 当代理用户为企业用户时，返回 Oracle Internet Directory DN。 |
| PROXY_GLOBAL_UID | 返回 Oracle Internet Directory 中 Enterprise User Security (EUS) 代理用户的全局用户标识符，其他所有代理用户则返回 null。 |
| PROXY_USER | 返回代表 SESSION_USER 开启当前会话的数据库用户的用户名。 |
| PROXY_USERID | 返回代表 SESSION_USER 开启当前会话的数据库用户的用户标识符。 |
| SERVER_HOST | 返回服务器主机名。 |
| SERVICE_NAME | 返回服务主机名。 |
| SESSION_EDITION_NAME | 返回当前会话正在使用的版本。 |
| SESSION_EDITION_ID | 返回当前会话正在使用的版本标识符。 |
| SESSION_USER | 返回企业用户的架构，以及对当前会话进行身份验证的数据库用户名。 |
| SESSION_USERID | 返回对当前会话进行身份验证的数据库用户标识符。 |
| SESSIONID | 返回审计会话标识符。 |
| SID | 返回会话编号，该编号不同于会话标识符。 |
| STATEMENTID | 返回在给定会话中被审计的 SQL 语句编号。该属性不能在分布式范围内使用。 |
| TERMINAL | 返回服务器主机名。 |

表 C-4. USERENV 命名空间中 SYS_CONTEXT 的已弃用参数

| 参数 | 描述 |
| :--- | :--- |
| CURRENT_USER | 请改用 SESSION_USER 参数。 |
| CURRENT_USERID | 请改用 SESSION_USERID 参数。 |
| EXTERNAL_NAME | 此参数曾返回外部用户的名称。您应使用 AUTHENTICATED_IDENTITY 或 ENTERPRISE_IDENTITY 参数来代替 EXTERNAL_NAME，因为它们能返回关于外部用户的更优信息。 |

本节已演示 SYS_CONTEXT 函数，该函数取代了旧版 USERENV 函数。

## TABLE 函数

TABLE 函数允许您将集合和对象类型拆分为由行和列组成的 SQL 结果集。最简单的示例是拆分一个 ADT（属性数据类型）集合，该集合是标量数据类型（如可变长度字符串 VARCHAR2）的集合。

接下来的示例使用 street_list 集合，该集合在附录 B 的“嵌套表更新”部分中有说明。它是一个无界值列表，因此它是列表而非数组，因为数组在运行时绑定。street_list 数据类型由一组单个可变长度字符串组成，其底层数据类型是 VARCHAR2 变量列表。

street_list 列或 PL/SQL 变量将显示为折叠对象。折叠对象显示对象类型的名称（也称为构造函数名称）以及用于实例化对象实例的调用参数列表。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_992_0.png)

> 注意 在 Oracle 中，您可以通过从 SQL 或 PL/SQL 调用 TREAT 函数来实例化任何对象类型。

如下简单查询将显示信息：

```sql
SQL> SELECT street_list('4000 Warner Blvd', 'Suite 701') AS list
  2  FROM dual;
```

它显示

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_992_1.png)

```
LIST
-------
STREET_LIST('4000 Warner Blvd', 'Suite 701')
```

要更有意义地显示信息，需要知道如何从集合中提取信息。以下查询使用 TABLE 函数正好做到这一点；它拆分街道地址值的集合：

```sql
SQL> SELECT *
  2  FROM TABLE(street_list('4000 Warner Blvd', 'Suite 701'));
```

此查询显示

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_992_2.png)

```
COLUMN_VALUE
------------
4000 Warner Blvd
Suite 701
```

实际上，TABLE 函数将 ADT 集合的成员元素转置为结果集中的行。列显示 COLUMN_VALUE 是一个隐藏列，适用于所有 ADT 或标量数据类型的集合。

TABLE 函数还将折叠对象分解为数据列。数据库将持久 address_type 对象类型存储为折叠对象。我们可以通过使用伪表 dual 来模拟从表中查询 1，如下所示：

```sql
SQL> SELECT address_type ( 1
     2      , NULL
     3      , 'Phoenix'
     4      , 'AZ'
     5      , '85087') AS home_address
     6  FROM dual;
```

第 2 行使用 null 代替嵌套的 street_list 表，以简化 TABLE 函数显示单级对象的方式。（稍后将提供带有嵌套 street_list 列值的另一个示例。）第 5 行为我们的 address_type UDT 名称分配一个别名，使用别名后，我们得到的结果相当于将别名视为对象类型的列名时所看到的结果。

查询返回以下结果：

```
ADDRESS_TYPE(ADDRESS_ID, STREET_ADDRESS, CITY, STATE, POSTAL_CODE)
---------------------------------------------------------------------
ADDRESS_TYPE( 1, NULL, 'Phoenix', 'AZ', '85087')
```

TABLE 函数无法返回单个 UDT 元素，因为 TABLE 函数仅适用于集合。例如，以下尝试单独查询 address_type 对象类型：

```sql
SQL> SELECT OBJECT_VALUE
     2  FROM TABLE(SELECT address_type ( 1
     3                         , NULL
     4                         , 'Phoenix'
     5                         , 'AZ'
     6                         , '85087'))
     7  FROM dual);
```

失败并显示此消息，因为该对象未嵌套在集合中：

```
FROM TABLE(SELECT address_type( 1
     *
ERROR at line 2:
ORA-22905: cannot access rows from a non-nested table item
```

street_list ADT 包含我们 address_type UDT 的集合，其定义和讨论可见附录 B 的“嵌套表更新”部分。让我们通过将其嵌套在 street_list 集合中来重构之前的示例：

```sql
SQL> SELECT OBJECT_VALUE
     2  FROM TABLE(
     3      address_list(
     4          address_type ( 1
     5                          , NULL
     6                          , 'Phoenix'
     7                          , 'AZ'
     8                          , '85087')));
```

这行得通，因为第 3 行将 address_type UDT 封装在 ADT 集合中。集合通常包含多个元素，但集合也可以是空集合（如下所示），或只包含一个元素：

```
OBJECT_VALUE(ADDRESS_ID, STREET, CITY, STATE, POSTAL_CODE)
ADDRESS_TYPE(1, 'NULL', 'Phoenix', 'AZ', '85087')
```

第 1 行在 SELECT 列表中将 null 类型设置为隐藏的 object_value 列。隐藏的 object_value 列为集合中找到的每一行保存一个折叠对象类型。或者，您可以使用星号 (*) 返回隐式列集，也可以在 SELECT 列表子句中提供列来返回显式列集，如下所示：

```sql
SQL> SELECT address_id
  2        city
  3        , state
  4        , postal_code
  5  FROM TABLE(
  6        address_list(
  7        1
  8        , NULL
  9        ,'Phoenix'
 10        ,'AZ'
 11        ,'85087'));
```

它将折叠对象类型中的参数列表展开为普通列：

```
ADDRESS_ID CITY ST POSTAL_CODE
1 Phoenix AZ 85087
```

隐式或显式的列值 SELECT 列表不能作为调用参数传递给 PL/SQL 函数、过程和对象类型方法，但对象集合可以作为调用参数传递给其他 PL/SQL 子程序。来自 SELECT 列表的集合结果集不能传递给另一个 PL/SQL 子程序，在格式化它们之前，您需要知道 SELECT 列表中限定了哪些列。

> 提示
> 隐藏的 object_value 列是返回对象类型集合的唯一方法。

Oracle 允许您展开查询，无论表是对象类型的实现，还是标量和对象类型列的组合。附录 B 包含“展开查询”部分，该部分解释并演示了如何使用交叉连接和 TABLE 函数来展开查询。

## TREAT 函数

TREAT 函数可以让持久对象类型“活”过来。也就是说，TREAT 函数允许您实例化（唤醒并放入内存）存储在列的

