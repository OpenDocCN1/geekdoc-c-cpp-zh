```
dtabCustomers.Columns.Add(dcolID);
dtabCustomers.Columns.Add(dcolName);
dtabCustomers.Columns.Add(dcolAddress);

// Add a primary key constraint.
dtabCustomers.Constraints.Add("PKCust", dcolID, true);

// Add two rows to the table
DataRow drowCust;
drowCust = dtaCustomers.NewRow();
drowCust["Name"] = "Amalgamated United";
drowCust["Address"] = " PO Box 123, 98765";
dtabCustomers.Rows.Add(drowCust);
drowCust = dtaCustomers.NewRow();
drowCust["Name"] = "United Amalgamated";
drowCust["Address"] = " PO Box 987, 12345";
dtabCustomers.Rows.Add(drowCust);
}
}
```

However, the most common way to create and populate a data table is to execute a SELECT statement against a database and place the results into a DataTable object. These SELECT statements can be as simple as SELECT * FROM Products or as complex as a multitable join with an aggregate function and grouping. Different data tables in the same data set can be drawn from different databases. We cover the details of moving data between a data set and a database in the Microsoft SQL Server CE and Microsoft SQL Server sections later in this chapter. For now, we are only interested in accessing the data as it resides in the data set and in the movement of data between the data set and the user.

# 6.2.1.1 Understanding Data Tables

A data table consists of a collection of columns and a collection of rows. DataRow objects are a collection of Items, which are the fields of the row. To access a value in a data table you must specify the row number and column identifier (either column name or number), as shown in the following code, which sets the CategoryName column of the second row in the dtabCategories data table to Muzzy:

```
dtabCategories.Rows[1]["CategoryName"] = "Muzzy";
```

You can also use the DataTable class's Select method to access rows by value. The following code returns the array of rows whose CategoryName is Widgets: