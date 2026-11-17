```
```csharp
public class DatabaseManager
{
    private SqlConnection connection;

    public DatabaseManager(string connectionString)
    {
        connection = new SqlConnection(connectionString);
    }

    public List<Customer> GetCustomersByCity(string city)
    {
        SqlCommand command = new SqlCommand("SELECT * FROM Customers WHERE City = @City",
        connection);
        command.Parameters.AddWithValue("@City", city);
        connection.Open();
        SqlDataReader reader = command.ExecuteReader();
```
```