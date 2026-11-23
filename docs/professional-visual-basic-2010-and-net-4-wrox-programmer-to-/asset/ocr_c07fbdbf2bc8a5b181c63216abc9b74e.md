```
' Load the DataTable from the reader.
table.Load(reader)
' Close the reader.
reader.Close()
' Return the table
Return table
End Function
```

This method begins by first creating an instance of a DataTable and initializing it with the name passed from the tableName argument. Once the new DataTable has been initialized, you call the new Load method and pass in the SqlDataReader that was passed into the method via the reader argument. This is where the DataTable takes the DataReader and populates the DataTable instance with the column names and data from the DataReader. The next step is to close the DataReader, as it is no longer needed; and finally, you return the newly populated DataTable.

# DataTable Independence

One of the most convenient capabilities in ADO.NET is the inclusion of several methods from the DataSet class in the DataTable class. The DataTable is now much more versatile and useful than it was in the early ADO.NET days. The DataTable now supports all of the same read and write methods for XML as the DataSet — specifically, the ReadXml, ReadXmlSchema, WriteXml, and WriteXmlSchema methods.

The Merge method of the DataSet has now been added to the DataTable as well; and in addition to the existing functionality of the DataSet class, some of the new features of the DataSet class have been added to the DataTable class — namely, the RemotingFormat property, the Load method, and the GetDataReader method.

# WORKING WITH THE COMMON PROVIDER MODEL

In ADO.NET 1.x, you could code to either the provider-specific classes, such as SqlConnection, or the generic interfaces, such as IDbConnection. If there was a possibility that the database you were programming against would change during your project, or if you were creating a commercial package intended to support customers with different databases, then you had to use the generic interfaces. You cannot call a constructor on an interface, so most generic programs included code that accepted a class factory method that would return a provider-specific instance of the required object.

ADO.NET today has a more elegant solution for getting the provider-specific connection. Each data provider registers a ProviderFactory class and a provider string in the .NET machine.config file. A base ProviderFactory class (DbProviderFactory) and a System.Data.Common.ProviderFactory class can return a DataTable of information (via the GetFactoryClasses method) about different data providers registered in machine.config, and can return the correct ProviderFactory given the provider string (called ProviderInvariantName) or by using a DataRow from this DataTable. Instead of writing your own framework to build connections based on the name of the provider, ADO.NET now makes it much more straightforward, flexible, and easy to solve this problem.

Let's look at an example of using the common provider model to connect to the pubs database and display some rows from the authors table. In the AdoNetFeaturesTest project, on the TestForm.vb form, the providerButton button's click event handler includes this functionality. The code is broken down into six steps. The first step is to get the provider factory object based on a configuration value of the provider's invariant name:

```
Private Sub _providerButton_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles _providerButton.Click
    ' 1. Factory
```