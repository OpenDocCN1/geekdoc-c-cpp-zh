in each table. Relationships can be built with more than one column per table, with an array of DataColumn objects for the key columns. When a relationship is added to the DataRelationCollection, it may optionally add ForeignKeyConstraints that disallow any changes that would invalidate the relationship.

# ExtendedProperties

The DataSet (as well as the DataTable and DataColumn) has an ExtendedProperties property. ExtendedProperties is a PropertyCollection in which a user can place customized information, such as the SELECT statement that is used to generate the result set, or a date/time stamp indicating when the data was generated. Because the ExtendedProperties contains customized information, this is a good place to store extra user-defined data about the DataSet (or DataTable or DataColumn), such as a time when the data should be refreshed. The ExtendedProperties collection is persisted with the schema information for the DataSet (as well as DataTable and DataColumn). The following code example adds an expiration property to a DataSet:

```
Private Sub _extendedDataSetButton_Click(ByVal sender As System.Object,
   ByVal e As System.EventArgs) Handles _extendedDataSetButton.Click
   Build the SQL and Connection strings
   Dim connectionString As String = "Integrated Security=SSPI;"
   Dim dataAdapter As SqlDataAdapter = GetPubsConnection()
   ' Initialize the SqlDataAdapter with the SQL
   ' and connection strings, and then use the
   ' SqlDataAdapter to fill the DataSet with data.
   Dim dataSet As New DataSet()
   dataAdapter.Fill(dataSet, "Authors")
   Dim newRow As DataRow = dataSet.Tables("Authors").NewRow()
   ' Add an extended property called "expiration."
   ' Set the value to the current date + 1 hour.
   dataSet.ExtendedProperties.Add("expiration",
      DateAdd(DateInterval.Hour, 1, Now))
   MessageBox.Show(dataSet.ExtendedProperties("expiration").ToString,
      "Authors Expiration")
End Sub
```

Code snippet from AdoNetFeaturesTest project

This code begins by filling a DataSet with the authors table. It then adds a new extended property, called expiration, and sets its value to the current date and time plus one hour. You then simply read it back. As you can see, it is very easy to add extended properties to DataSet objects. The same pattern also applies to DataTable and DataColumn objects.

# Creating and Using DataSet Objects

The ADO.NET DataSet is a memory-resident representation of the data that provides a consistent relational programming model, regardless of the source of the data it contains. A DataSet represents a complete set of data, including the tables that contain, order, and constrain the data, as well as the relationships between the tables. The advantage to using a DataSet is that the data it contains can come from multiple sources, and it is fairly easy to get the data from multiple sources into the DataSet. In addition, you can define your own constraints between the DataTables in a DataSet.

There are several methods for working with a DataSet, which can be applied independently or in combination:

+   - Programmatically create DataTables, DataRelations, and constraints within the DataSet and populate them with data.

+   - Populate the DataSet or a DataTable from an existing RDBMS using a DataAdapter.