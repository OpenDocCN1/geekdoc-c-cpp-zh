

可以在不修改和重新编译每个应用程序的情况下进行修改。应用程序实际如何检索连接字符串取决于其存储方式。例如，如果存储在文本文件中，应用程序可以使用文本读取器，如第21章所示；如果存储在XML文件中，应用程序可以使用XML读取器，如第22章所示。

## 如何创建和使用命令

在定义数据库连接后，你需要创建包含要针对数据库执行的SQL语句的命令对象。图20-2显示了SqlCommand类的三个构造函数。第一个不需要参数。使用此构造函数时，必须在执行命令之前将Connection属性设置为命令将使用的连接，并将CommandText属性设置为SQL语句的文本。

第二个构造函数将SQL命令文本作为参数。然后，你只需在执行命令之前设置Connection属性即可。第三个构造函数将连接和命令文本都作为参数。图中的代码示例使用此构造函数。

你可能还需要设置的另一个属性是CommandType属性。该属性决定如何解释CommandText属性的值。你可以为此属性指定的值是图中所示的CommandType枚举的成员。默认值是Text，这会导致CommandText属性的值被解释为SQL语句。但是，如果CommandText属性包含存储过程的名称，则需要将此属性设置为StoredProcedure。如果CommandText属性包含表的名称，则需要将此属性设置为TableDirect。然后，将从表中检索所有行和列。请注意，此设置仅适用于OLE DB数据提供程序。

图中显示的最后一个属性是Parameters，它允许你处理命令的参数集合。你将在接下来的三个主题中了解如何使用此属性。

要执行命令包含的查询，你使用图中所示命令的Execute方法。要执行返回结果集的命令，你使用命令的ExecuteReader方法。相比之下，你使用ExecuteScalar方法执行返回单个值的查询，并使用ExecuteNonQuery方法执行操作查询。你将在本章后面学习如何使用这三种方法。

### SqlCommand类的三个构造函数

```
new SqlCommand()
new SqlCommand(commandText)
new SqlCommand(commandText, connection)
```

### SqlCommand类的常用属性和方法

| 属性 | 说明 |
|---|---|
| Connection | 用于连接到数据库的连接。 |
| CommandText | SQL语句或存储过程的名称。 |
| CommandType | CommandType枚举的成员，决定如何解释CommandText属性中的值。 |
| Parameters | 命令的参数集合。 |
| 方法 | 说明 |
| ExecuteReader() | 执行由CommandText属性标识的查询，并将结果作为SqlDataReader对象返回。 |
| ExecuteNonQuery() | 执行由CommandText属性标识的查询，并返回一个整数，指示受影响的行数。 |
| ExecuteScalar() | 执行由CommandText属性标识的查询，并返回结果集中第一行的第一列。 |

### CommandType枚举成员

| 成员 | 说明 |
|---|---|
| Text | CommandText属性包含SQL语句。这是默认值。 |
| StoredProcedure | CommandText属性包含存储过程的名称。 |
| TableDirect | CommandText属性包含表的名称（仅限OLE DB）。 |

### 创建执行Select语句的SqlCommand对象的代码

```
SqlConnection connection = new SqlConnection(connectionString);
string selectStatement
= "SELECT CustomerID, Name, Address, City, State, ZipCode "
+ "FROM Customers";
SqlCommand selectCommand = new SqlCommand(selectStatement, connection);
```

### 说明

- CommandText和Connection属性设置为你传递给命令类构造函数的值。如果你没有将这些值传递给构造函数，则必须在创建命令对象后设置CommandText和Connection属性。
- 如果将CommandText属性设置为存储过程的名称，则必须将CommandType属性设置为StoredProcedure。

## 如何创建和使用参数

在第19章中，你学习了如何从使用数据源创建的绑定控件生成参数化查询。在这种情况下，参数是根据你定义的Select语句为你生成的。但是，当你直接使用命令时，你必须自己创建参数。你将在一分钟内学习如何做到这一点。但是首先，你需要知道如何在编写的SQL语句中使用参数。

### 如何在SQL语句中使用参数

_参数_是用于SQL语句中的变量。参数允许你创建基于变量信息检索或更新数据库数据的语句。例如，维护Customers表的应用程序可以在Select语句的Where子句中使用参数，以根据CustomerID列的值从Customers表中检索特定行。在Where子句中使用参数的Select语句称为_参数化查询_。你也可以在其他类型的SQL语句中使用参数，包括Insert、Update和Delete语句。

要在SQL语句中使用参数，你使用图20-3所示的占位符。这些占位符指示在执行语句时应插入参数的位置。不幸的是，数据库管理系统不使用标准语法来编写占位符。

例如，图中第一个Select语句是针对SQL Server的。如你所见，你使用_命名变量_来标识参数。请注意，变量名必须以at符号(@)开头，并且通常与其关联的列具有相同的名称。相比之下，OLE DB或ODBC参数的占位符是问号，如第二个Select语句所示。

图中第三个示例展示了如何在Insert语句中使用参数。在这里，正在向Customers表中插入一行。为此，表中每个必需列的Values子句中都包含一个变量。

### 使用参数的SQL Server Select语句

```
SELECT CustomerID, Name, Address, City, State, ZipCode
FROM Customers
WHERE CustomerID = @CustomerID
```

### 使用参数的OLE DB或ODBC Select语句

```
SELECT CustomerID, Name, Address, City, State, ZipCode
FROM Customers
WHERE CustomerID = ?
```

### 使用参数的SQL Server Insert语句

```
INSERT INTO Customers
(Name, Address, City, State, ZipCode)
VALUES (@Name, @Address, @City, @State, @ZipCode)
```

### 说明

- *参数*允许你将变量信息放入SQL语句中。
- 当你在Select语句的Where子句中使用参数时，生成的查询通常称为*参数化查询*，因为查询结果取决于参数的值。
- 你也可以在Insert或Update语句中使用参数，以提供要插入或更新的数据库行或行的值。同样，你可以在Delete语句中使用参数来指示应删除哪个行或行。
- 要使用参数，你需要编写带有参数占位符的SQL语句。然后，创建一个定义每个参数的参数对象，并将其添加到包含SQL语句的命令对象的Parameters集合中。
- SQL Server命令中参数的占位符是一个*命名变量*，其名称以at符号(@)开头。在大多数情况下，你将变量命名为与其关联的列相同的名称。
- 如果你使用的是OLE DB或ODBC提供程序，则将参数的占位符编码为问号。问号仅指示参数的位置。

