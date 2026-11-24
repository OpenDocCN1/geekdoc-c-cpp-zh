![](bbox=[0.315, 0.065, 0.645, 0.365])

# FIGURE 8.5: A Table Pulled with Tracking and Indexes

# 8.3.2.4 Modifying Pulled Data Locally

The connection to SQL Server is open while the data is being pulled. When the data has been transferred to the SQL Server CE data table, the SQL Server connection is closed. Once you have pulled the data and, if necessary, altered the IDENTITY property, you can modify the data locally using the techniques covered in Chapter 6 and illustrated in Listing 8.3.

# LISTING 8.3: Modifying Pulled Data at the Device

```
private void miteUpdate_Click(object sender, EventArgs e)
{
    SqlCeConnection connLocal =
        new SqlCeConnection(strConnLocal);
    connLocal.Open();

    SqlCeCommand cmdLocal = new SqlCeCommand();
    try
    {
        cmdLocal.Connection = connLocal;
        cmdLocal.CommandText =
            "UPDATE Categories " +
            "SET CategoryName = 'new Name' " +
            "WHERE CategoryID = 2";
        cmdLocal.ExecuteNonQuery();

        cmdLocal.CommandText =

```