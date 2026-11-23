+   - Load and persist a DataSet or DataTable using XML.
+   - Load a DataSet from an XSD schema file.
+   - Load a DataSet or a DataTable from a DataReader.

Here is a typical usage scenario for a DataSet object:

+   1. A client makes a request to a Web service.
+   2. Based on this request, the Web service populates a DataSet from a database using a DataAdapter and returns the DataSet to the client.
+   3. The client then views the data and makes modifications.
+   4. When finished viewing and modifying the data, the client passes the modified DataSet back to the Web service, which again uses a DataAdapter to reconcile the changes in the returned DataSet with the original data in the database.
+   5. The Web service may then return a DataSet that reflects the current values in the database.
+   6. Optionally, the client can then use the DataSet class's Merge method to merge the returned DataSet with the client's existing copy of the DataSet; the Merge method will accept successful changes and mark with an error any changes that failed.

The design of the ADO.NET DataSet makes this scenario fairly easy to implement. Because the DataSet is stateless, it can be safely passed between the server and the client without tying up server resources such as database connections. Although the DataSet is transmitted as XML, Web services and ADO.NET automatically transform the XML representation of the data to and from a DataSet, creating a rich, yet simplified, programming model.

In addition, because the DataSet is transmitted as an XML stream, non-ADO.NET clients can consume the same Web service consumed by ADO.NET clients. Similarly, ADO.NET clients can interact easily with non-ADO.NET Web services by sending any client DataSet to a Web service as XML, and by consuming any XML returned as a DataSet from the Web service. However, note the size of the data; if your DataSet contains a large number of rows, it will eat up a lot of bandwidth.

# Programmatically Creating DataSet Objects

You can programmatically create a DataSet object to use as a data structure in your programs. This could be quite useful if you have complex data that needs to be passed around to another object's method. For example, when creating a new customer, instead of passing 20 arguments about the new customer to a method, you could just pass the programmatically created DataSet object with all of the customer information to the object method. In addition, this helps maintain your software as instead of having to maintain all those functions dealing with the multiple parameters, they simply need to receive a dataset. If the structure of the data changes, your functions do not need to change.

Here is the code for building an ADO.NET DataSet object that is comprised of related tables:

```
Private Sub _buildAnADONET_DataSet_Click(ByVal sender As System.Object,
    ByVal e As System.EventArgs) _
    Handles _buildDataSetButton.Click

Dim customerOrders As New Data.DataSet("CustomerOrders")
Dim customers As Data.DataTable = customerOrders.Tables.Add("Customers")
Dim orders As Data.DataTable = customerOrders.Tables.Add("Orders")

Dim row As Data.DataRow

With customers
    .Columns.Add("CustomerID", Type.GetType("System.String"))
    .Columns.Add("FirstName", Type.GetType("System.String"))
    .Columns.Add("LastName", Type.GetType("System.String"))
    .Columns.Add("Phone", Type.GetType("System.String"))
    .Columns.Add("Email", Type.GetType("System.String"))
End With

With orders
```