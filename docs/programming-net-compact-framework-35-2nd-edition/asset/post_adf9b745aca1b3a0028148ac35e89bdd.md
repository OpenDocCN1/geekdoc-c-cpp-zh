
## 6.2 Working with Data Sets

The ADO.NET DataSet class lies at the center of the three-tiered approach and at the heart of this chapter. Understanding the DataSet class and its contained objects is a key to successful data management in managed code. Let's recap what we have already said about data sets (including Table 6.3).

- A DataSet object is a memory-resident database.
- A DataSet object can contain multiple DataTable objects.
- DataTable objects can have constraints defined for them (e.g., primary key, foreign key, and unique).
- Parent/child relationships can be specified between the DataTable objects of a DataSet object.
- A DataView object sorts and filters the rows of its associated DataTable object. Each DataView is a view of just one table. A DataTable can have multiple DataViews defined on it.

Remember that the DataSet class and associated classes are located in the System.Data namespace and therefore are not provider-specific. That is, a single DataSet object can be used to hold the data regardless of the provider from which the data was obtained and regardless of the environment in which it is being used. The DataSet class is used today in Web services, Web applications, and Windows applications, as well as mobile applications.

DataSet objects provide four major benefits for the mobile application developer.

- 1. They can contain data from a variety of remote data sources.
- 2. They function while disconnected from those data sources.
- 3. They can persist their data locally as XML files through their ReadXml/WriteXml methods.
- 4. They display their data through data binding.

Although DataSet objects do not have all the functionality of SQL Server CE (see the DataSet Class Limitations sidebar), their capability to retrieve, disconnect, data-bind, persist locally, reconnect, and update remotely is ideal for lightweight remote applications that do not need the full functionality of SQL Server CE. Additionally, if the application does require SQL Server CE, DataSet objects are still the best way to display the data to the user and to persist all of the data (or subsets of it) as XML files.

### DataSet Class Limitations

DataSet objects do not have an ad hoc query capability. Instead, the data in a DataSet object is accessed programmatically, not through a SELECT statement. Properties and methods of the data objects are used to access the data. Thus, you access all rows of a data table by iterating through its Rows collection with a For Each statement; you access all rows of a data table that meet a certain criteria through the table's Select method; and you access the rows of a relationship by using the parent row's GetChildRows method.

### 6.2.1 Creating and Accessing DataSet, DataTable, and DataView Objects

Creating a DataSet object is easy: You simply “new” it, with the option of specifying a name, as follows:

```
dsDB = new DataSet("AnyName");
```

Within a DataSet object, you can create a DataTable object and populate it from scratch, as shown in Listing 6.1.

### LISTING 6.1: Building a DataTable Object from Scratch

```
private void CreateTable() {
    // Create an empty table.
    DataTable dtbCustomers = new DataTable("Customers");

    // Create three columns. 
    DataColumn dcolID = new DataColumn("ID");
    dcolID.DataType = typeof(int);
    dcolID.AutoIncrement = true;
    dcolID.AutoIncrementSeed = 1;
    dcolID.AutoIncrementStep = 1;

    DataColumn dcolName = new DataColumn("Name");
    dcolName.DataType = typeof(string);

    DataColumn dcolAddress = new DataColumn("Address");
    dcolAddress.DataType = typeof(string);

    // Add the columns to the table.
    dtabCustomers.Columns.Add(dcolID);
    dtabCustomers.Columns.Add(dcolName);
    dtabCustomers.Columns.Add(dcolAddress);

    // Add a primary key constraint.
    dtabCustomers.Constraints.Add("PKCust", dcolID, true);

    // Add two rows to the table
    DataRow drowCust;
    drowCust = dtabCustomers.NewRow();
    drowCust["Name"] = "Amalgamated United";
    drowCust["Address"] = "PO Box 123, 98765";
    dtabCustomers.Rows.Add(drowCust);
    drowCust = dtabCustomers.NewRow();
    drowCust["Name"] = "United Amalgamated";
    drowCust["Address"] = "PO Box 987, 12345";
    dtabCustomers.Rows.Add(drowCust);
}
```

However, the most common way to create and populate a data table is to execute a SELECT statement against a database and place the results into a DataTable object. These SELECT statements can be as simple as SELECT * FROM Products or as complex as a multitable join with an aggregate function and grouping. Different data tables in the same data set can be drawn from different databases. We cover the details of moving data between a data set and a database in the Microsoft SQL Server CE and Microsoft SQL Server sections later in this chapter. For now, we are only interested in accessing the data as it resides in the data set and in the movement of data between the data set and the user.

### 6.2.1.1 Understanding Data Tables

A data table consists of a collection of columns and a collection of rows. DataRow objects are a collection of Items, which are the fields of the row. To access a value in a data table you must specify the row number and column identifier (either column name or number), as shown in the following code, which sets the CategoryName column of the second row in the dtabCategories data table to Muzzy:

```
dtabCategories.Rows[1]["CategoryName"] = "Muzzy";
```

You can also use the DataTable class's Select method to access rows by value. The following code returns the array of rows whose CategoryName is Widgets:

```
dsetDB.Tables["Categories"].Select("CategoryName = 'Widgets'");
```

To save the reference to the first row in the array, you would code the following line. (Remember that arrays are zero-based; the first row of this array is row 0.)

```
drowX = dsetDB.Tables["Categories"].Select("CategoryName = 'Widgets'");
```

Accessing columns by name makes your code more readable, but the code will execute more quickly if you access columns by index value rather than by name. A good performance strategy is to look up the row index value for the name once and thereafter access the column by index value.

We often think of a data table as a two-dimensional object, but we should think of it as a three-dimensional object. Each data element (i.e., each field) in a data table can have up to four values, referred to as *versions*: Current, Original, Proposed, and Default.

Having four possible values for each field does not necessarily make the data table four times as large, because values exist only when necessary. The Default version, for instance, applies at the column level, not the individual field level. There is at most one Default value per column, not one for each field.

In addition to multiple possible field versions, individual rows have a status value, such as Unchanged, Modified, Added, or Deleted. Understanding the meaning of the versions and status codes, and the relationship between them, is essential when programming for data sets.

To illustrate this, we focus on two field versions, Original and Current, and two row statuses, Unchanged and Modified.

When new rows are added to a data table, the Original and Current values are equal to each other and the status is set to Unchanged. When field values change in a data table—either because of changes done by your code or from user actions on a data-bound control—the new value becomes the Current value, the old value remains the Original value, and the state is set to Modified.

At some point in the execution of the program, you decide that you have “completed” your changes, that new values are no longer “new.” That is, you want the Original value thrown away and replaced with the Current value, and you want the row status set back to Unchanged. Normally, this desire to “shuffle” versions and statuses occurs because you have pushed the changes back to the underlying database, but it could occur for a variety of other reasons as well.
