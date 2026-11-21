# ## Types of methods in a data access class

| Method type | Description |
| :--- | :--- |
| Select | Retrieves data from a database and returns it as an IEnumerable object. |
| Insert | Inserts data for one row into the underlying database. The values for the new row are passed via one or more parameters. |
| Update | Updates the data for one row in the underlying database. The values for the updated row, along with any values that are used to implement optimistic concurrency, are passed via one or more parameters. |
| Delete | Deletes a row from the underlying database. The key or keys for the row to be deleted, along with any values that are used to implement optimistic concurrency, are passed via one or more parameters. |

# ## How an object data source determines which method to call

+   * The name of the method used for select, insert, update, and delete operations is specified by the SelectMethod, InsertMethod, UpdateMethod, or DeleteMethod property.
+   * The ObjectDataSource control determines what parameters need to be passed to the data access class methods based on the data fields to be inserted, updated, or deleted and whether or not optimistic concurrency is used.
+   * The ObjectDataSource control uses reflection to determine the parameter signatures for the insert, update, and delete methods provided by the data access class.
+   * At runtime, if the class doesn’t provide a method with the correct name and parameters, an exception is thrown.

# ## Description

+   * A data access class can declare public methods that select, insert, update, and delete data. These methods can be instance methods or static methods.
+   * You can use any method names you want for the select, insert, update, and delete methods.
+   * If the select, insert, update, and delete methods are static methods, the methods are used without creating an instance of the data access class.
+   * If the select, insert, update, and delete methods are instance methods, an instance of the data access class is created and destroyed for each data access operation. In this case, the data access class must provide a parameterless constructor.
+   * You can use parameters to pass selection criteria or other data to the select, insert, update, and delete methods. For more information on the parameters used with insert, update, and delete methods, see figure 17-10.
+   * Reflection is a .NET feature that provides information about compiled classes and methods at runtime.