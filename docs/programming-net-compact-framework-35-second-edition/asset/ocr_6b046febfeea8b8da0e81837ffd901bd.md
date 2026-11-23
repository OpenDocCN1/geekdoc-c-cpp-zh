require SQL Server CE, DataSet objects are still the best way to display the data to the user and to persist all of the data (or subsets of it) as XML files.

# DataSet Class Limitations

DataSet objects do not have an ad hoc query capability. Instead, the data in a DataSet object is accessed programmatically, not through a SELECT statement. Properties and methods of the data objects are used to access the data. Thus, you access all rows of a data table by iterating through its Rows collection with a For Each statement; you access all rows of a data table that meet a certain criteria through the table's Select method; and you access the rows of a relationship by using the parent row's GetChildRows method.

# 6.2.1 Creating and Accessing DataSet, DataTable, and DataView Objects

Creating a DataSet object is easy: You simply “new” it, with the option of specifying a name, as follows:

```
dsDB = new DataSet("AnyName");
```

Within a DataSet object, you can create a DataTable object and populate it from scratch, as shown in Listing 6.1.

# LISTING 6.1: Building a DataTable Object from Scratch

```
private void CreateTable() {
    // Create an empty table.
    DataTable dtabcustomers = new DataTable("Customers");

    // Create three columns.
    DataColumn dcolID = new DataColumn("ID");
    dcolID.DataType = typeof(int);
    dcolID.AutoIncrement = true;
    dcolID.AutoIncrementSeed = 1;
    dcolID.AutoIncrementStep = 1;

    DataColumn dcolName = new DataColumn("Name");
    dcolName.DataType = typeof(string );

    DataColumn dcolAddress = new DataColumn("Address");
    dcolAddress.DataType = typeof(string );

    // Add the columns to the table.
```