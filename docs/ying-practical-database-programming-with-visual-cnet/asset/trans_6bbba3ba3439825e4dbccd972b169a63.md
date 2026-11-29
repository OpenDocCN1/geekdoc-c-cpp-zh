

基于关联的查询类型创建。在这种情况下，Command 对象可以间接执行，这意味着您不需要使用任何执行方法来直接运行 Command 对象，而是可以通过执行 TableAdapter 的关联方法来运行它。

在图 3.2 中，每个数据表都可以被视为一个独立的表。Command 对象可以基于用户创建和初始化的附加参数集合直接执行。

无论您希望在应用程序中为 Command 对象使用哪种角色，在使用它之前，都应先创建、初始化并将 Parameters 集合附加到 Command 对象。此外，您必须通过为其分配合适的属性来初始化 Command 对象，以便使用 Command 对象访问数据源并执行任何数据查询或数据操作。下面将讨论 Command 类的一些常用属性。

### 3.4.3.1 Command 类的属性

Command 类包含 10 多个属性，但在大多数应用程序中只有 4 个属性被广泛使用：

- Connection 属性
- CommandType 属性
- CommandText 属性
- Parameters 属性

Connection 属性用于保存一个有效的 Connection 对象，Command 对象可以基于此 Connection 对象直接执行。

CommandType 属性用于指示存储在 CommandText 属性中的哪种命令应被执行。换句话说，CommandType 属性指定了如何解释 CommandText 属性。可用的 CommandType 属性有三个：Text、TableDirect 和 StoredProcedure。此属性的默认值为 Text。

CommandText 属性的内容由 CommandType 属性的值决定。如果 CommandType 属性的值为 Text，则它包含一个完整的 SQL 语句。如果 CommandType 属性的值为 Stored Procedure，则它可能包含一组 SQL 语句。

Parameters 属性用于保存 Parameter 对象的集合。需要注意的是，Parameters 是一个集合，而 Parameter 是一个对象，这意味着前者包含一组对象，您可以将后者添加到前者中。

在将该对象添加到 Command 对象的 Parameters 集合之前，必须先创建并初始化一个 Parameter 对象。

### 3.4.3.2 Parameter 类的构造函数和属性

Parameter 类有四个常用构造函数，如图 3.5 所示（以 SQL Server 数据提供程序为示例）。

第一个构造函数是空的，如果您想使用此构造函数来表示一个新的

```
SqlParameter sqlParameter = new SqlParameter();
SqlParameter sqlParameter = new SqlParameter(ParamName, object Value);
SqlParameter sqlParameter = new SqlParameter(ParamName, sqlDbType);
SqlParameter sqlParameter = new SqlParameter(ParamName, sqlDbType, intSize);
```

图 3.5 Parameter 类的四个构造函数。

### 表 3.4 数据类型及关联的数据提供程序

| 数据类型 | 关联的数据提供程序 |
|---|---|
| OdbcType | ODBC 数据提供程序 |
| OleDbType | OLE DB 提供程序 |
| SqlDbType | SQL Server 数据提供程序 |
| OracleType | Oracle 数据提供程序 |

Parameter 对象。Parameter 对象的三个常用属性是：

- ParameterName
- Value
- DbType

第一个属性 ParameterName 包含所选参数的名称。第二个属性 Value 是所选参数的值，它是一个对象。第三个属性 DbType 用于定义所选参数的数据类型。

Parameter 对象中的所有参数都必须具有 DbType，您可以通过指定 DbType 属性来为所选参数指示数据类型。ADO.NET 和 ADO.NET 数据提供程序对其提供的数据类型有不同的定义。DbType 是 ADO.NET 使用的数据类型，但 ADO.NET 数据提供程序有另外四种不同的常用数据类型，每种都与一个数据提供程序相关联。表 3.4 列出了这些数据类型及其关联的数据提供程序。

尽管 ADO.NET 和 ADO.NET 数据提供程序提供的数据类型不同，但它们之间存在直接的关联。作为用户，您可以使用任何喜欢的数据类型，如果设置其中一个，另一个会自动更改为相应的值。例如，如果将 SqlParameter 对象的 DbType 属性设置为 String，则 SqlDbType 参数将自动设置为 Char。在本书中，我们始终使用 ADO.NET 数据提供程序中定义的数据类型，因为本节讨论的所有参数都与不同的数据提供程序相关。DbType 属性的默认数据类型为 String。

### 3.4.3.3 参数映射

当您通过将 Parameter 对象附加到 Command 类的 Parameters 属性来将 Parameter 对象添加到 Command 对象的 Parameters 集合时，Command 对象需要知道所添加参数与您在 SQL 查询字符串（例如 SELECT 语句）中使用的参数之间的关系。换句话说，Command 对象需要识别 SQL 语句中使用的哪个参数应映射到此添加的参数。不同的数据提供程序使用不同的参数映射。表 3.5 列出了这些映射。

| 参数映射 | 关联的数据提供程序 |
| :--- | :--- |
| 位置参数映射 | OLE DB 数据提供程序 |
| 位置参数映射 | OLE DB 提供程序 |
| 命名参数映射 | SQL Server 数据提供程序 |
| 命名参数映射 | Oracle 数据提供程序 |

OLE DB 和 ODBC 数据提供程序都使用所谓的位置参数映射，这意味着 SQL 语句中定义的参数与添加到 Parameters 集合中的参数之间的关系是按顺序一对一的。换句话说，参数在 SQL 语句中出现的顺序与参数添加到 Parameters 集合中的顺序应完全相同。位置参数映射用问号表示。

例如，以下 SQL 语句用作 OLE DB 数据提供程序的查询字符串：

```
SELECT user_name, pass_word FROM LogIn
WHERE (user_name=?) AND (pass_word=?)
```

user_name 和 pass_word 映射到 LogIn 数据表中的两个列。此 SQL 语句中的两个动态参数由两个问号表示。要将 Parameter 对象添加到 Command 对象 accCommand 的 Parameters 集合中，您需要使用如下所示的 Add() 方法：

```
accCommand.Parameters.Add("user_name",
OleDbType.Char).Value = txtUserName.Text;
accCommand.Parameters.Add("pass_word",
OleDbType.Char, 8).Value = txtPassWord.Text;
```

您必须小心添加这两个参数（user_name 和 pass_word）的顺序，并确保该顺序与上述 SQL 语句中这两个动态参数（?）出现的顺序完全一致。

SQL Server 和 Oracle 数据提供程序都使用命名参数映射，这意味着每个参数（无论是在 SQL 语句中定义还是添加到 Parameters 集合中）都由名称来标识。换句话说，SQL 语句或存储过程中出现的参数名称必须与您添加到 Parameters 集合中的参数名称完全相同。

例如，以下 SQL 语句用作 SQL Server 数据提供程序的查询字符串：

```
SELECT user_name,
pass_word FROM LogIn WHERE (user_name LIKE @Param1)
AND (pass_word LIKE @Param2)
```

user_name 和 pass_word 映射到 LogIn 数据表中的两个列。与上述 SQL 语句相比，此 SQL 语句中的两个动态参数由两个标称参数 @Param1 和 @Param2 表示。等号运算符被关键字 LIKE 替换用于这两个参数。此更改是 SQL Server 数据提供程序要求的。

然后，您需要两个与 Command 对象关联的 Parameter 对象。初始化这两个 Parameter 对象的示例如图 3.6 所示。

```
SqlParameter paramUserName = new SqlParameter();
SqlParameter paramPassWord = new SqlParameter();
paramUserName.ParameterName = "@Param1";
paramUserName.Value = txtUserName.Text;
paramPassWord.ParameterName = "@Param2";
paramPassWord.Value = txtPassWord.Text;
```

图 3.6 初始化 Parameter 对象属性的示例。

在此示例中，两个 ParameterName 属性分别被赋予两个动态参数 "@Param1" 和 "@Param2"。Param1 和 Param2 都是动态参数的标称名称，每个参数前都加了 @ 符号，因为这是 SQL Server 数据库在 SQL 语句中使用动态参数时的要求。

从这段代码可以看出，您为每个 Parameter 对象使用的每个参数的名称必须与您在 SQL 语句中定义的名称完全相同。由于 SQL Server 和 Oracle 数据提供程序使用命名参数映射，您不需要担心将 Parameter 对象添加到 Command 对象的 Parameters 集合中的顺序。

要将 Parameter 对象添加到 Command 对象的 Parameter 集合中，您需要使用 ParameterCollection 类中定义的一些方法。

### 3.4.3.4 ParameterCollection 类的方法

每个 ParameterCollection 类都有 10 多个方法，但在数据驱动的应用程序中最常用的只有两个，即 Add() 和 AddWithValue() 方法。在执行 Command 对象以执行任何数据查询或数据操作之前，必须先将每个 Parameter 对象添加到 Command 对象的 Parameters 集合中。

如上一节所述，如果您使用的是命名参数映射数据提供程序（如 SQL Server 或 Oracle），则不需要担心将参数添加到 Parameter 对象中的顺序。但是，如果您使用的是位置参数映射数据提供程序（如 OLE DB 或 ODBC），则必须注意将参数添加到 Parameter 对象中的顺序。

要将 Parameter 对象添加到 Command 对象的 Parameters 集合中，通常采用两种常用方法，即 Add() 方法和 AddWithValue() 方法。Add() 方法是一个重载方法，它有五种不同的协议，但只有两种被广泛使用。这两种方法的协议如下所示。

```
ParameterCollection.Add(SqlParameter value);
ParameterCollection.Add(string parameterName, Object Value);
```

第一种方法需要一个 Parameter 对象作为参数，如果您想使用此方法，则在调用此 Add() 方法将其添加到集合之前，该 Parameter 对象应已被创建和初始化。

