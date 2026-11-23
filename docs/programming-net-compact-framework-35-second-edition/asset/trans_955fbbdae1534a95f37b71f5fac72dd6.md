

用于数据适配器的 UpdateCommand 对象的构建代码如清单 6.16 所示。此代码必须在 Update 方法执行之前执行；它可以在 Fill 方法执行之前或之后执行。

### 清单 6.16：构建使用存储过程的命令对象

```
// Initialize the command (including
// creating the parameters).
SqlCommand cmdDB = new SqlCommand();
cmdDB.CommandText = "ProcModifyCategoryInfo";
cmdDB.CommandType = CommandType.StoredProcedure;
cmdDB.Connection =
    daptCategories.SelectCommand.Connection;

cmdDB.Parameters.Add(
    new SqlParameter(
    "@RETURN_VALUE", SqlDbType.Int, 4,
    ParameterDirection.ReturnValue, false,
    ((System.Byte)(0)), ((System.Byte)(0)),
    "", DataRowVersion.Current, null));

cmdDB.Parameters.Add(
    new SqlParameter(
    "@CategoryID", SqlDbType.Int, 4, "CategoryID"));

cmdDB.Parameters.Add(
    new SqlParameter(
    "@CategoryName", SqlDbType.NVarChar, 40, "CategoryName"));

cmdDB.Parameters["@CategoryID"].SourceVersion =
    DataRowVersion.Original;
```

在此代码的倒数第二条语句中，第四个参数指定了数据表中用于 "@CategoryName" 命令对象参数的列。

清单 6.16 中的最后一条语句指定，主键值应为从数据库加载到数据表中的值，而不是数据表中当前存在的任何新值。

我们之前已讨论过其余代码；其中大部分是在 Windows 应用程序项目中通过拖放操作生成的。

在命令对象中使用存储过程可带来多种好处。首先，它使您免受 SQL 代码细节的困扰（尤其是当其他人为您编写存储过程时）。其次，它可在服务器端更高效地执行代码。第三个好处（我们将在本章中演示）是，存储过程的存在使得在每次执行时更改参数的同时，轻松设置相同命令的重复执行。

每次存储过程执行时，您的程序都会接收存储过程的返回值，您的程序可以使用该值来决定过程是否成功执行。基于过程的命令对象无论是由数据适配器用于在数据库和 ADO.NET 对象之间移动数据，还是由您的应用程序用于在不涉及 ADO.NET 类的情况下直接操作数据库，都非常有用。

## 6.4.5 数据集对象和并发

与 SQL Server CE 不同，SQL Server 提供并发保护；也就是说，如果在 Fill 方法执行后、Update 方法执行前，数据表中某行的数据在服务器上被修改（可能是由其他用户修改），则该行的更新将失败。Update 方法完成后，您的应用程序可以确定哪些行未成功更新，并从数据库中检索它们的新值。对于这种情况没有自动响应。您的应用程序必须决定是重新提交其值、提交修订后的值、通知用户、放弃处理，等等。

## 6.4.6 使用多 SELECT 存储过程

通过数据集进行数据修改时，让每个适配器的命令仅包含一个 SELECT 语句非常有利。如前几段所述，一个 DataAdapter 应映射到一个数据库表。但是，如果您仅检索数据用于显示，则此限制不适用；而且有充分的理由。

通常，您会有一个存储过程，它执行多个 SELECT 语句以收集关于某个主题的相关信息。这样的存储过程可能会收集有关员工的信息，包括该员工的订单、这些订单的客户、行项目以及这些行项目的产品。清单 6.17 显示了这样的存储过程的简化版本。

### 清单 6.17：多 SELECT 存储过程

```
CREATE PROCEDURE dbo.procGetEmployee
@EmployeeID int
AS
BEGIN
SELECT *
FROM dbo.Employees
WHERE EmployeeID = @EmployeeID

SELECT *
FROM dbo.Customers
WHERE CustomerID IN
     ( SELECT CustomerID
       FROM dbo.Orders
       WHERE EmployeeID = @EmployeeID )

SELECT *
FROM dbo.Products
WHERE ProductID IN
     ( SELECT ProductID
       FROM dbo.[Order Details]
       WHERE OrderID IN
            ( SELECT OrderID
              FROM dbo.Orders
              WHERE EmployeeID = @EmployeeID ))

SELECT *
FROM dbo.Orders
WHERE EmployeeID = @EmployeeID

SELECT *
FROM dbo.[Order Details]
WHERE OrderID IN
     ( SELECT OrderID
       FROM dbo.Orders
       WHERE EmployeeID = @EmployeeID )

END
```

与之前一样，我们将使用数据适配器对象从存储过程检索数据并将其放入数据集。但这次，我们的存储过程中有五个 SELECT 语句。因此，我们的适配器需要在数据集中生成五个表，并分别用不同 SELECT 语句的结果加载每个表。在执行适配器的 Fill 方法之前，我们需要告诉适配器为数据集中的每个表指定什么名称。我们不需要告诉适配器使用了哪些数据源表，因为适配器通过 Table、Table1、Table2 等名称识别多 SELECT 命令输出中的每个传入结果集，而不考虑底层数据库表名称。我们通过向适配器的 TableMappings 集合添加条目，将希望适配器为每个数据表指定的名称与传入结果集的名称（Table、Table1、Table2 等）进行匹配。在我们的情况中，需要五个条目；如以下代码片段所示：

```
dapt.TableMappings.Add("Table", "Employees");
dapt.TableMappings.Add("Table1", "Customers");
dapt.TableMappings.Add("Table2", "Products");
dapt.TableMappings.Add("Table3", "Orders");
dapt.TableMappings.Add("Table4", "Details");
```

执行存储过程并填充表所需的完整代码（包括前面的片段）出现在清单 6.18 中。总体而言，它执行以下操作：

- 1. 创建一个空数据集
- 2. 创建连接、命令和适配器对象
- 3. 设置 TableMappings 集合属性
- 4. 检索数据并将其加载到数据集中

connectionString 和 employeeID 将传递到包含该代码的函数中。

### 清单 6.18：用于加载多表数据集的客户端代码

```
DataSet dsEmployee = new DataSet();
SqlDataAdapter dapt;

SqlConnection conn =
    new SqlConnection(connectionString);
SqlCommand cmd = conn.CreateCommand();
cmd.Parameters.AddWithValue("@Return", 0);
cmd.Parameters[0].Direction =
    ParameterDirection.ReturnValue;

dapt = new SqlDataAdapter(cmd);
dapt.SelectCommand.CommandType =
    CommandType.StoredProcedure;
dapt.SelectCommand.CommandText =
    "dbo.procGetEmployee";
dapt.SelectCommand.Parameters
    .AddWithValue("@employeeID", employeeID);
dapt.TableMappings.Add("Table", "Employees");
dapt.TableMappings.Add("Table1", "Customers");
dapt.TableMappings.Add("Table2", "Products");
dapt.TableMappings.Add("Table3", "Orders");
dapt.TableMappings.Add("Table4", "Details");

dapt.Fill(dsEmployee);
```

前面的 Fill 语句执行完成后，我们就得到了一个完全加载的五表数据集，且只需一次往返服务器即可完成加载。

在完成对多语句结果集的讨论后，我们来到了本书将涵盖的数据集编程的最后一个方面，即类型化数据集的主题。

## 6.4.7 使用类型化数据集

迄今为止我们使用的所有数据集在运行时之前都是未定义的。也就是说，不仅它们的实例直到运行时才创建（这是任何类的通用情况），而且它们的结构——哪些表构成数据集、哪些列构成表——也要在运行时才指定。然而，在多种情况下，该结构在设计时已知。我们刚才看到的多 SELECT 示例就是这种情况。通过检查底层数据库，可以确定这五个表及其选定的列。事实上，如果存储过程的 SELECT 语句在其表列表中更加具体，那么生成的数据集结构将更加明显。

类型化数据集允许我们在设计时提供此结构规范；使我们能够定义一个继承自 DataSet 并指定我们特定数据集结构的类。定义该类非常容易。我们不需要编写整个类，Visual Studio 允许我们连接到源数据库；指定所需的表、列和关系；并为我们生成类代码。我们获得强类型数据集的好处，例如 IntelliSense 帮助和特定于结构的例程。例如，

```
OurDataSet.Tables["Products"]
```

变为

```
OurDataSet.Products
```

在编写第二行代码时，一旦输入“OurDataSet.”，作为类型化数据集属性的 Products 表就会显示在 IntelliSense 下拉列表中。

