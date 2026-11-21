

## 使用 SQL Server 身份验证

Windows 身份验证适用于对所有都是 Windows 域成员的用户进行身份验证。但是，访问数据库的用户可能没有 Windows 帐户的情况——例如，如果你构建的应用程序旨在通过 Internet 供远程用户访问。在这些情况下，你可以改用 User ID 和 Password 参数，如下所示：

```
string userName = ...;
string password = ...;
// Prompt the user for his name and password, and fill these variables

string connString = String.Format(
    "User ID={0};Password={1};Initial Catalog=Northwind;" +
    "Data Source=YourComputer\SQLExpress", username, password);

myConnection.ConnectionString = connString;
```

此时，我应该给你一句建议：永远不要将用户名和密码硬编码到你的应用程序中。任何获得源代码副本（或对编译代码进行逆向工程）的人都可以看到这些信息，这使得安全的整个意义变得毫无意义。

下一步是提示用户输入客户 ID，然后查询数据库以查找该客户的所有订单。

## 查询 Orders 表

- 1. 将此处以粗体显示的语句添加到 dataConnection.Open(); 语句后的 try 块中：

```
try
{
    ...
    Console.Write("Please enter a customer ID (5 characters): ");
    string customerId = Console.ReadLine();
}
```

这些语句提示用户输入客户 ID，并在字符串变量 customerId 中读取用户的响应。

- 2. 在你刚刚输入的代码后键入以下以粗体显示的语句：

```
try
{
    ...
    SqlCommand dataCommand = new SqlCommand();
    dataCommand.Connection = dataConnection;
    dataCommand.CommandType = CommandType.Text;
    dataCommand.CommandText =
        "SELECT OrderID, OrderDate, ShippedDate, ShipName, ShipAddress, " +
        "ShipCity, ShipCountry " +
        "FROM Orders WHERE CustomerID = @CustomerIDParam";
}
```

第一条语句创建一个 SqlCommand 对象。与 SqlConnection 类似，这是 ADO.NET 类 Command 的专用版本，专为针对 SQL Server 数据库执行查询而设计。ADO.NET Command 对象用于针对数据源执行命令。对于关系数据库，命令的文本是一条 SQL 语句。

第二行代码将 SqlCommand 对象的 Connection 属性设置为你在前面练习中打开的数据库连接。接下来的两条语句指定 SqlCommand 对象包含 SQL 语句的文本（你也可以指定存储过程的名称或数据库中单个表的名称），并使用从 Orders 表检索指定 CustomerID 的所有订单信息的 SQL SELECT 语句填充 CommandText 属性。文本 @CustomerIDParam 是 SQL 参数的占位符。（@ 符号向数据提供程序指示这是一个参数，而不是数据库中列的名称。）CustomerID 的值将在下一步作为 SqlParameter 对象传递。

- 3. 将以下以粗体显示的语句添加到 try 块中，位于你在上一步中输入的代码之后：

```
try
{
    ...
    SqlParameter param = new SqlParameter("@CustomerIDParam", SqlDbType.Char, 5);
    param.Value = customerID;
    dataCommand.Parameters.Add(param);
}
```

这些语句创建一个 SqlParameter 对象，在执行 SqlCommand 对象时可以替换 @CustomerIDParam。该参数被标记为数据库 Char 类型（SQL Server 中固定长度字符串的等效类型），并且该字符串的长度指定为 5 个字符。SqlParameter 使用用户在 customerID 变量中输入的字符串填充，然后添加到 SqlCommand 的 Parameter 集合中。当 SQL Server 运行此命令时，它将检查命令的 Parameters 集合中是否有一个名为 @CustomerIDParam 的参数，然后将该参数的值替换到 SQL 语句的文本中。

> **重要** 如果你是构建数据库应用程序的新手，你可能会想知道为什么代码要创建一个 SqlParameter 对象，而不只是构建一个简单的 SQL 语句来嵌入 customerId 变量的值，如下所示：
> 
> `dataCommand.CommandText = "SELECT OrderID, OrderDate, ShippedDate, ShipName, ShipAddress, " + "ShipCity, ShipCountry" + " FROM Orders WHERE CustomerID = " + customerId + "";`
> 
> 这种方法是非常糟糕的做法，因为它会使你的应用程序易受 SQL 注入攻击。不要在生产应用程序中编写此类代码。有关什么是 SQL 注入攻击及其危险性的描述，请参阅 SQL Server 联机丛书中的 SQL Injection 主题，网址为 http://msdn2.microsoft.com/en-us/library/ms161953.aspx。

- 4. 在你刚刚输入的代码后添加以下以粗体显示的语句：

```
try
{
    ...
    Console.WriteLine("About to find orders for customer {0}\n", customerId);
    SqlDataReader dataReader = dataCommand.ExecuteReader();
}
```

SqlCommand 对象的 ExecuteReader 方法构建一个 SqlDataReader 对象，你可以使用它来获取 SQL 语句标识的行。SqlDataReader 类提供了从 SQL Server 检索数据的最快机制（取决于你的网络速度）。

下一项任务是遍历所有订单（如果有的话）并显示它们。

## 获取数据并显示订单

- 1. 在 Report.cs 文件中，在创建 SqlDataReader 对象的语句后添加接下来以粗体显示的 while 循环：

```
try
{
    ...
    while (dataReader.Read())
    { // Code to display the current row
    }
}
```

SqlDataReader 类的 Read 方法从数据库中获取下一行。如果成功检索到另一行，则返回 true；否则返回 false，通常是因为没有更多行了。你刚刚输入的 while 循环会不断从 dataReader 变量中读取行，直到没有更多行可用为止。

- 2. 将此处以粗体显示的语句添加到你在上一步中创建的 while 循环体中：

```
while (dataReader.Read())
{
    int orderId = dataReader.GetInt32(0);
    DateTime orderDate = dataReader.GetDateTime(1);
    DateTime shipDate = dataReader.GetDateTime(2);
    string shipName = dataReader.GetString(3);
    string shipAddress = dataReader.GetString(4);
    string shipCity = dataReader.GetString(5);
    string shipCountry = dataReader.GetString(6);
    Console.WriteLine(
        "Order: {0}\nPlaced: {1}\nShipped: {2}\n" +
        "To Address: {3}\n{4}\n{5}\n{6}\n{7}\n", orderId,
        orderDate,
        shipDate,
        shipName,
        shipAddress,
        shipCity,
        shipCountry);
}
```

这段代码展示了如何使用 SqlDataReader 对象从数据库中读取数据。SqlDataReader 对象包含从数据库中检索的最新行。你可以使用 GetXXX 方法提取行中每个列的信息——每种常见数据类型都有一个 GetXXX 方法。例如，要读取 int 值，请使用 GetInt32 方法；要读取字符串，请使用 GetString 方法；你可能可以猜到如何读取 DateTime 值。GetXXX 方法接受一个指示要读取哪个列的参数：0 是第一列，1 是第二列，依此类推。前面的代码读取当前 Orders 行中的各个列，将值存储在一组变量中，然后打印出这些变量的值。

## 火龙管游标

多用户数据库应用程序的主要缺点之一是数据被锁定。不幸的是，常见的情况是应用程序从数据库中检索行并保持这些行被锁定，以防止另一用户在应用程序使用数据时更改数据。在某些极端情况下，应用程序甚至可以阻止其他用户读取它锁定的数据。如果应用程序检索大量行，它会锁定表的大部分。如果有许多用户同时运行同一应用程序，他们最终可能会互相等待释放锁，这会导致运行缓慢且令人沮丧的混乱局面。

SqlDataReader 类旨在消除这一缺点。它一次获取一行，并在检索行后不保留对该行的任何锁。它对于改善应用程序中的并发性非常出色。SqlDataReader 类有时被称为火龙管游标，因为它以尽可能快的速度输出数据。（术语 cursor 是首字母缩写，代表“当前行集”。）

