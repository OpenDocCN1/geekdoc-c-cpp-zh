# How to use C# code to get data from a data source

For the Shopping Cart application to work, it must retrieve the data for the product selected by the user from the drop-down list. Although there are several ways to do that, none of them are easy.

One way is to create a second data source that queries the database again to retrieve the data for the selected product, and then use a special type of ASP.NET server control called a DetailsView control that is bound to this second data source. You’ll learn how to do that in section 3.

Another way is to write code that retrieves the product data from the existing SQL data source. That’s the technique that the Shopping Cart application uses. However, to make this work, you must use the classes, methods, and properties that are summarized in figure 4-11.

The example in this figure shows how to retrieve data from a row that matches the ProductID value returned by the SelectedValue property of the drop-down list. First, you use the Select method of the SqlDataSource class with the Empty argument to retrieve all of the rows specified by the data source from the underlying SQL database. Then, because the return type of this method is IEnumerable, you must cast the returned object to a DataView object so you can use the methods of that class.

Once you have the rows in a DataView object, you can use the RowFilter property to filter the rows so only the row selected by the user is available. To do that, you build a filter expression that lists the column name and value. For example, ProductID='jar01' filters the data view so only the row whose ProductID column contains jar01 is included. The second statement in this figure creates a filter expression for the ID of the product the user selected.

Once you’ve filtered the DataView object so only the selected row is available, you can use two indexes to retrieve the data for a column. The first index identifies the only row that has been selected, so its value is 0, and this row is returned as a DataRowView object. Then, you can specify the index of the column you want to retrieve from the row, either as a string that provides the column name or as the position of the column. In this example, column names are used for the columns that need to be retrieved. (Although using an column position is slightly more efficient, specifying the column name makes the code more understandable.)

Once you establish the row and column index for each value, all that remains is to cast this value to the appropriate type. In this example, all of the columns except the UnitPrice column are cast to strings using their ToString methods, and the UnitPrice column is cast to a decimal type.

In this example, the values that are retrieved from the data source are stored in local variables. Later in this chapter, though, you’ll see similar code that retrieves these values and stores them in a Product object.