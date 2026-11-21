all files in the project. The line that defines the class in the Code and Text Editor window should look like this:

```
public class ProductInformation : IProductInformation
{
    ...
}
```

+   4. Remove the GetData and GetDataUsingDataContract methods from the ProductInformation class.

+   5. Add the HowMuchWillItCost method to the ProductInformation class, shown here in bold:

```
public class ProductInformation : IProductInformation
{
    public decimal HowMuchWillItCost(int productID, int howMany)
    {
        SqlConnection dataConnection = new SqlConnection();
        decimal totalCost = 0;
        try
        {
            SqlConnectionStringBuilder builder = new SqlConnectionStringBuilder();
            builder.DataSource = @"\\SQLEXPRESS";
            builder.InitialCatalog = "Northwind";
            builder.IntegratedSecurity = true;
            dataConnection.ConnectionString = builder.ConnectionString;
            dataConnection.Open();

            SqlCommand dataCommand = new SqlCommand();
            dataCommand.Connection = dataConnection;
            dataCommand.CommandType = CommandType.Text;
            dataCommand.CommandText = "SELECT UnitPrice FROM Products WHERE ProductID = @ProductID";

            SqlParameter productIDParameter = new SqlParameter("@ProductID", SqlDbType.Int);
            productIDParameter.Value = productID;
            dataCommand.Parameters.Add(productIDParameter);

            decimal? price = dataCommand.ExecuteScalar() as decimal?;
            if (price.HasValue)
            {
                totalCost = price.Value * howMany;
            }
        }
        finally
        {
            dataConnection.Close();
        }
        return totalCost;
    }
}
```