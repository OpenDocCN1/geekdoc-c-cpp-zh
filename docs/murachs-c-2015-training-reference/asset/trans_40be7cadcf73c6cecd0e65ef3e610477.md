

## CustomerDB 类的代码

```csharp
insertCommand.Parameters.AddWithValue("@State", customer.State);
insertCommand.Parameters.AddWithValue("@ZipCode", customer.ZipCode);
try
{
    connection.Open();
    insertCommand.ExecuteNonQuery();
    string selectStatement =
        "SELECT IDENT_CURRENT('Customers') FROM Customers";
    SqlCommand selectCommand =
        new SqlCommand(selectStatement, connection);
    int customerID = Convert.ToInt32(selectCommand.ExecuteScalar());
    return customerID;
}
catch (SqlException ex)
{
    throw ex;
}
finally
{
    connection.Close();
}
}

public static bool UpdateCustomer(Customer oldCustomer,
    Customer newCustomer)
{
    SqlConnection connection = MMABooksDB.GetConnection();
    string updateStatement =
        "UPDATE Customers SET " +
        "Name = @NewName, " +
        "Address = @NewAddress, " +
        "City = @NewCity, " +
        "State = @NewState, " +
        "ZipCode = @NewZipCode " +
        "WHERE CustomerID = @oldCustomerID " +
        "AND Name = @OldName " +
        "AND Address = @OldAddress " +
        "AND City = @OldCity " +
        "AND State = @OldState " +
        "AND ZipCode = @OldZipCode";
    SqlCommand updateCommand =
        new SqlCommand(updateStatement, connection);
    updateCommand.Parameters.AddWithValue("@NewName", newCustomer.Name);
    updateCommand.Parameters.AddWithValue(
        "@NewAddress", newCustomer.Address);
    updateCommand.Parameters.AddWithValue("@NewCity", newCustomer.City);
    updateCommand.Parameters.AddWithValue(
        "@NewState", newCustomer.State);
    updateCommand.Parameters.AddWithValue(
        "@NewZipCode", newCustomer.ZipCode);
    updateCommand.Parameters.AddWithValue(
        "@OldCustomerID", oldCustomer.CustomerID);
    updateCommand.Parameters.AddWithValue("@OldName", oldCustomer.Name);
    updateCommand.Parameters.AddWithValue(
        "@OldAddress", oldCustomer.Address);
    updateCommand.Parameters.AddWithValue("@OldCity", oldCustomer.City);
    updateCommand.Parameters.AddWithValue(
        "@OldState", oldCustomer.State);
    updateCommand.Parameters.AddWithValue(
        "@OldZipCode", oldCustomer.ZipCode);
```

设置参数值后，UpdateCustomer 方法使用 ExecuteNonQuery 方法执行 UPDATE 语句。如果未发生错误，将测试 ExecuteNonQuery 方法返回的值，以确定更新是否成功。如果不成功，可能意味着客户已被另一用户修改或删除。在这种情况下，该方法向调用方法返回 false。否则，它返回 true。

DeleteCustomer 方法接收一个 Customer 对象作为参数。该方法使用与 UpdateCustomer 方法相同的技术实现并发检查。也就是说，它在 DELETE 语句的 WHERE 子句中指定每个客户列的值。然后，如果由于并发错误导致删除操作不成功，该方法返回 false。否则，它返回 true。

与 AddCustomer 和 UpdateCustomer 方法一样，DeleteCustomer 方法也会捕获 SQL Server 错误。然后，如果发生错误，将其抛给调用方法。

## CustomerDB 类的代码

```csharp
try
{
    connection.Open();
    int count = updateCommand.ExecuteNonQuery();
    if (count > 0)
        return true;
    else
        return false;
}
catch (SqlException ex)
{
    throw ex;
}
finally
{
    connection.Close();
}
}

public static bool DeleteCustomer(Customer customer)
{
    SqlConnection connection = MMABooksDB.GetConnection();
    string deleteStatement =
        "DELETE FROM Customers " +
        "WHERE CustomerID = @CustomerID " +
        "AND Name = @Name " +
        "AND Address = @Address " +
        "AND City = @City " +
        "AND State = @State " +
        "AND ZipCode = @ZipCode";
    SqlCommand deleteCommand =
        new SqlCommand(deleteStatement, connection);
    deleteCommand.Parameters.AddWithValue(
        "@CustomerID", customer.CustomerID);
    deleteCommand.Parameters.AddWithValue("@Name", customer.Name);
    deleteCommand.Parameters.AddWithValue("@Address", customer.Address);
    deleteCommand.Parameters.AddWithValue("@City", customer.City);
    deleteCommand.Parameters.AddWithValue("@State", customer.State);
    deleteCommand.Parameters.AddWithValue("@ZipCode", customer.ZipCode);
    try
    {
        connection.Open();
        int count = deleteCommand.ExecuteNonQuery();
        if (count > 0)
            return true;
        else
            return false;
    }
    catch (SqlException ex)
    {
        throw ex;
    }
    finally
    {
        connection.Close();
    }
}
}
```

图 20-10 CustomerDB 类的代码（第 3 部分，共 3 部分）

## StateDB 类的代码

图 20-11 显示了 StateDB 类的代码。该类包含一个名为 GetStates 的方法，该方法返回一个泛型 List<> 对象，其中包含 States 表中每一行对应的一个 State 对象，并按州名称排序。要获取此列表，GetStates 方法创建一个带有 SELECT 语句的 SqlCommand 对象，用于检索相应数据。然后，它调用该命令的 ExecuteReader 方法来创建可用于读取每个州的数据读取器。创建数据读取器后，该方法使用此读取器读取表中的每一行，为每一行创建一个 State 对象，并将每个 State 对象添加到 List<> 对象中。最后，它关闭数据读取器和连接，并返回 State 对象列表。

## MMABooksDB 类的代码

MMABooksDB 类包含一个名为 GetConnection 的方法，该方法返回到 MMABooks 数据库的连接。如前所述，CustomerDB 和 StateDB 类调用此方法以获取其执行的命令所使用的连接。请注意，因为正在使用 LocalDB 数据库且数据库文件已包含在项目中，所以使用 DataDirectory 关键字来标识该文件的位置。如在第 18 章中所学，数据目录是存储应用程序可执行文件的目录。

虽然 SQL Server Express LocalDB 仅设计用于开发期间使用，但也可以将其用于小型生产数据库。在这种情况下，将应用程序投入生产时，无需更改连接字符串。否则，如果应用程序将使用存储在数据库服务器上的数据库，则需要更改连接字符串以使其指向该服务器。

此外，您可能希望如前所述在本章中解释的那样，将连接字符串存储在外部配置文件中。然后，GetConnection 方法将从该文件读取连接字符串。这样，您可以在不重新编译应用程序的情况下更改数据库的位置。

## StateDB 类的代码

```csharp
public static class StateDB
{
    public static List<State> GetStates()
    {
        List<State> states = new List<State>();
        SqlConnection connection = MMABooksDB.GetConnection();
        string selectStatement = "SELECT StateCode, StateName "
            + "FROM States "
            + "ORDER BY StateName";
        SqlCommand selectCommand =
            new SqlCommand(selectStatement, connection);
        try
        {
            connection.Open();
            SqlDataReader reader = selectCommand.ExecuteReader();
            while (reader.Read())
            {
                State s = new State();
                s.StateCode = reader["StateCode"].ToString();
                s.StateName = reader["StateName"].ToString();
                states.Add(s);
            }
            reader.Close();
        }
        catch (SqlException ex)
        {
            throw ex;
        }
        finally
        {
            connection.Close();
        }
        return states;
    }
}
```

## MMABooksDB 类的代码

```csharp
public static class MMABooksDB
{
    public static SqlConnection GetConnection()
    {
        // If necessary, change the following connection string
        // so it works for your system
        string connectionString = "Data Source=(LocalDB)\\MSSQLLocalDB;" +
            "AttachDbFilename=|DataDirectory|\\MMABooks.mdf;" +
            "Integrated Security=True";
        SqlConnection connection = new SqlConnection(connectionString);
        return connection;
    }
}

