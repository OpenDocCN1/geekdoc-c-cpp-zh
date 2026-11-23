

```
// contents of the current row from the
// reader to the form's controls.
lblProductID.Text = drdrDB.GetName(0);
textProductID.Text = drdrDB.GetValue(0).ToString();
lblProductName.Text = drdrDB.GetName(1);
textProductName.Text = drdrDB.GetValue(1).ToString();
lblCategoryName.Text = drdrDB.GetName(2);
textCategoryName.Text = drdrDB.GetValue(2).ToString();
}

private void UpdateSelectedRow(int intProductID,
    string strProductName)
{
    // A connection and a command
    SqlConnection connDB = new SqlConnection(strConn);
    SqlCommand cmdDB = new SqlCommand();

    // Open the connection.
    connDB.Open();

    // Update the product name for the selected product.
    cmdDB.Connection = connDB;
    cmdDB.CommandText =
        " UPDATE Products " +
        " SET ProductName = '" + strProductName + "'" +
        " WHERE ProductID = " + intProductID;
    cmdDB.ExecuteNonQuery();

    // Close the connection.
    connDB.Close();
}
```

我们用来将 SQL Server CE 过渡到 SQL Server 的那条修改后的语句如下所示：

```
// Connection string
private string strConn =
    "data source=OurServer;" +
    "initial catalog=Northwind;" +
    "user id=DeliveryDriver;" +
    "pwd=D0;" +
    "workstation id=OurDevice;" +
    "packet size=4096;" +
    "persist security Info=False;";
```

从连接字符串可以看出，SQL Server 连接比其 SQL Server CE 对应项更复杂，后者如下所示：

```
private string strConn = "Data Source=" +
    @"My Documents\ourProduceCo.sdf";
```

在新版本中，我们指定了服务器名称、数据库名称、SQL Server 用户名和密码以及一些其他信息。这段代码并非由我们亲自编写——我们是让 Visual Studio .NET 自动生成的，我们也建议你这样做。

要获得这种帮助，你的开发环境必须能够连接到开发服务器。请打开一个新的 Windows 应用程序项目，而不是智能设备应用程序项目。在 Windows 应用程序项目中，工具箱的“数据”选项卡下的条目已启用，你可以将它们拖放到窗体上。图 6.16 显示将连接对象拖放到窗体上的情形。

拖放后，连接对象不会出现在窗体本身中，而是出现在窗体下方的空白区域中。连接对象出现后，你可以选中它并访问其属性。在连接字符串下拉列表中，你的选择之一是 <新建连接...>（参见图 6.17）。选择此项将生成图 6.18 所示的对话框。

![](img/2f1aa64dd495785f02701c4a6de4cd61_333_0.png)

### 图 6.16：拖放连接对象

![](img/2f1aa64dd495785f02701c4a6de4cd61_334_0.png)

### 图 6.17：请求新建连接字符串

![](img/2f1aa64dd495785f02701c4a6de4cd61_334_1.png)

### 图 6.18：指定连接信息

输入信息并关闭对话框后，生成的连接字符串将出现在属性窗口中。从那里，你可以将连接字符串剪切并粘贴到 .NET Compact Framework 工作程序中。

### 6.4.2 创建命令对象

拥有连接对象后，你可以继续创建命令对象。从代码可以看出，SqlCommand 类和 SqlCeCommand 类之间差异很小。两个数据读取器类之间也没有多大区别。程序中唯一需要做的更改是由 SqlDataReader 类中缺少 Seek 方法引起的。

尽管两个命令类之间差异很小，但使用方式可能存在很大差异。这是因为 SQL Server 具有存储过程，而 SQL Server CE 没有，且对存储过程的访问仅通过 SqlCommand 类提供。

### 6.4.3 使用 SQL Server 存储过程

存储过程是用 SQL 编写、存储在 SQL Server 数据库中并可由客户端程序执行的过程。它可以包含输入和输出参数，并返回一个整数值。存储过程可以简单到仅包含一条 SELECT 语句，也可以复杂到包含参数检查和错误处理的多表更新。存储过程封装了服务器端的功能。

存储过程的一大好处是，其执行速度远快于提交的同等 SQL 语句批处理。使用存储过程时，数据库引擎在首次创建存储过程时会执行查询分析和优化，并缓存编译后的查询优化计划。在随后执行存储过程时，数据库引擎可以跳过分析、优化和编译。另一方面，要执行提交的 SQL 语句批处理，则必须在每次提交批处理时执行整个过程。

清单 6.12 显示了一个用于更新指定产品名称和价格信息的存储过程。在本讨论中，我们使用名为 procModifyProductInfo 的存储过程。它并非编写过的最高效的代码，但直观易读，并遵循 SQL Server 约定，即成功执行的过程应返回 0。

### 清单 6.12：procModifyProductInfo 存储过程

```
CREATE PROCEDURE procModifyProductInfo
@ProductID int = null,
@ProductName nvarchar(40) = null,
@UnitPrice money = null
AS
BEGIN
IF @ProductID is null
BEGIN
RAISERROR('Product ID not supplied.',10,1)
RETURN 1
END
IF not exists (SELECT *
FROM Products
WHERE ProductID = @ProductID)
BEGIN
RAISERROR('Product ID not on file.',10,1)
RETURN 1
END
BEGIN TRANSACTION
IF @ProductName is not null
UPDATE Products
SET ProductName = @ProductName
WHERE ProductID = @ProductID
IF @@ERROR <> 0
BEGIN
ROLLBACK TRANSACTION
RAISERROR('Unable to update Products table.',10,1)
RETURN 1
END
IF @UnitPrice is not null
UPDATE Products
SET UnitPrice = @UnitPrice
WHERE ProductID = @ProductID
IF @@ERROR <> 0
BEGIN
ROLLBACK TRANSACTION
RAISERROR('Unable to update Products table.',10,1)
RETURN 1
END
COMMIT TRANSACTION
RETURN 0
END
```

客户端程序通过向 SQL Server 提交以下 SQL 语句来执行存储过程，例如：此处所示的示例语句将产品 18 的名称和价格分别更改为“Carnavon Tigers”和 $987.65。

```
EXEC procModifyProductInfo 18, 'Carnavon Tigers', 987.65
```

要将此 SQL 语句提交到服务器，你的应用程序可以将语句设置为命令对象的 CommandText 属性，然后调用 ExecuteNoResults 方法。但有一种更好的方法，它可以更轻松地使用新参数值重复重新执行同一过程，并访问返回值。在你的应用程序中，执行以下步骤。

- 1. 创建连接和命令对象。
- 2. 将命令对象的 CommandType 属性设置为 CommandType.StoredProcedure。
- 3. 将命令对象的 CommandText 属性设置为存储过程的名称。
- 4. 向命令对象的 Parameters 集合添加每个参数和返回值的参数对象。
- 5. 为每个参数设置输入值。
- 6. 使用适当的 Execute 方法在服务器上执行该过程。
- 7. 对存储过程的每次执行重复步骤 5 和 6。

步骤 4 是这些步骤中最困难的。同样，如果你的开发环境可以连接到开发 SQL Server，Visual Studio .NET 可以为你生成代码，只需你通过几次拖放操作提供一些帮助，具体操作如下。

在开发服务器上创建存储过程后，在 Visual Studio .NET 中打开一个 Windows 应用程序项目，并将服务器资源管理器窗口导航到你的开发 SQL Server。展开服务器直到找到存储过程；然后将存储过程拖放到窗体上，如图 6.19 所示。

生成的命令对象将添加到窗体下方，你可以选中它并查看其属性。查看属性时，你可能会注意到命令对象具有一个 Parameters 集合，其图形显示如图 6.20 所示。

