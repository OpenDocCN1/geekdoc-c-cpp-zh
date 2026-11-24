![](bbox=[0.345, 0.062, 0.655, 0.345])

# FIGURE 8.14: Constraints after Synchronization

# LISTING 8.9: Updating the Data Locally

```
private void mitemLocalUpdate_Click(object sender,
    System.EventArgs e)
{
    SqlCeConnection connLocal =
        new SqlCeConnection(strConnLocal);
    connLocal.Open();

    SqlCeCommand cmdLocal = new SqlCeCommand();
    try
    {
        cmdLocal.Connection = connLocal;
        cmdLocal.CommandText =
            "INSERT 'Order Details' = " +
            " (OrderID, ProductID, UnitPrice, " +
            " Quantity, Discount) " +
            " VALUES (10258, 1, 19.95, 44, 0.0)";
        cmdLocal.ExecuteNonQuery();
    }
    catch (SqlCeException exSQL)
    {
        HandleSQLError(exSQL);
    }
    finally
    {
        cmdLocal.Dispose();
        connLocal.Close();
    }
}
```