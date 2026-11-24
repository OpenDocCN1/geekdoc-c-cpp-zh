```
Select("CategoryName = 'Widgets'")(0).
GetChildRows("FKProdCat");
End With
```

# ## 6.2.1.3 Introducing Data Views

A data view is always a view of a single data table, and it provides only two capabilities: sorting and filtering rows. A DataView object cannot be used to do joins, evaluate aggregate functions, or filter out columns. It is not intended to behave like a SQL Server view. Its purpose, instead, has to do with data binding.

Every data table has a DefaultView property. When this property is first accessed, the DataView object is created, and its Filter and Sort properties are set to String.Empty. So, its contents are, on first access, identical to the table's contents. Thereafter, you can set the Filter and Sort properties to anything you want. Or you can create a new view of a table, specifying the table, row selection criteria, sort sequence, and row status criteria, as in the following statement:

```
new DataView(dsTimeTracker.Tables["Projects"],
"strID = '17'",
"DateStart ASC, DateEnd DESC",
DataViewRowState.CurrentRows);
```

Having discussed the DataSet object and its contained objects, it's time to cover moving data between the data set and the presentation tier—in other words, data binding.

# ## 6.2.2 Data Binding

Data binding is the ability to associate an object that holds data with a control that displays and updates that data. We covered the subject in Chapter 4, but now we need to apply it to the DataTable and DataView classes specifically. The following list summarizes what we covered in Chapter 4.

+   - The DataGrid control can display the entire contents of a bound data object.
+   - You bind to a DataGrid control by setting its DataSource property.
+   - Unlike the desktop DataGrid control, the .NET Compact Framework version is read-only. We presented a workaround for this limitation in Chapter 4.
+   - The ListBox and ComboBox controls can display one column of a DataTable/DataView and can use one other column for an identifying key.