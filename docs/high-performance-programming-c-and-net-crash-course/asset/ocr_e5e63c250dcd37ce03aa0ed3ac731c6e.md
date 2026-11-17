```
{
    private SqlConnection connection;

    public ResourceManager()
    {
        connection = new SqlConnection("connectionString");
        connection.Open();
    }

    public void Dispose()
    {
        if (connection != null)
        {
            connection.Dispose(); // Release resources
            connection = null;

```