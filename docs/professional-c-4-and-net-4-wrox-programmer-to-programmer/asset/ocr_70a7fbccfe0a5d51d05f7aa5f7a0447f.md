```
{
    private string connectionString;

    protected override void Construct(string s)
    {
        connectionString = s;
    }
}
```

code snippet NorthwindComponents/OrderLineData.cs

With the Insert() method of the OrderLineData class in this example, the AutoComplete attribute isn't used to demonstrate a different way to define transaction outcome. It shows how to set the consistent and done bits with the ContextUtil class instead. The method SetComplete() is called at the end of the method, depending on whether inserting the data in the database was successful. If there is an error where an exception is thrown, the method SetAbort() sets the consistent bit to False instead, so that the transaction is undone along with all components participating in the transaction.

```
public void Insert(int orderId, OrderLine orderDetail)
{
    var connection = new SqlConnection(connectionString);

    try
    {
        var command = connection.CreateCommand();

        command.CommandText = "INSERT INTO [Order Details] (OrderID, " +
            "*ProductID, UnitPrice, Quantity) " +
            "VALUES(@OrderID, @ProductID, @UnitPrice, @Quantity)";

        command.Parameters.AddWithValue("@OrderID", orderId);
        command.Parameters.AddWithValue("@ProductID", orderDetail.ProductID);
        command.Parameters.AddWithValue("@UnitPrice", orderDetail.UnitPrice);
        command.Parameters.AddWithValue("@Quantity", orderDetail.Quantity);

        connection.Open();

        command.ExecuteNonQuery();
    }
    catch (Exception)
    {
        ContextUtil.SetAbort();
        throw;
    }
    finally
    {
        connection.Close();
        ContextUtil.SetComplete();
    }
}
```

# Client Application

Having built the component, you can create a client application. For testing purposes, a console application serves the purpose. After referencing the assembly NorthwindComponent and the assembly System.EnterpriseServices, you can create a new order with the static method Order.Create(). The order.AddOrderLine() method adds an order line to the order. OrderLine.Create() accepts product IDs, the price, and quantity to create an order line. In a real application, it would be useful to add a Product class instead of using product IDs, but the purpose of this example is to demonstrate transactions in general.