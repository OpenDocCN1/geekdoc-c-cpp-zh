# Note

The transaction method is used for SQL commands that require write permissions in the database. By requiring write permission, the transaction puts a write lock on the database, preventing others from writing to the database at that time. If you are performing only read commands on the database, you should use the readTransaction method. The readTransaction method is called the same way as the transaction method.

Once the page is initialized and the database and the departments are populated, the visitor can then enter a quantity and item and select the department for the new item for their shopping list. The addGroceryItem will then take this information, create a database transaction, and perform a SQL insert to add the item in an inline function call. If the insert fails, you will call the error handler, onDbError, that will display our error. If successful, then the script will call getGroceryItems and subsequently showGroceryItems to display the resulting set of rows returned from the groceryitems table. Figure 11.3 shows the output after having entered several items.

![](bbox=[0.175, 0.435, 0.895, 0.865])

# Figure 11.3 Sample output after adding several grocery items