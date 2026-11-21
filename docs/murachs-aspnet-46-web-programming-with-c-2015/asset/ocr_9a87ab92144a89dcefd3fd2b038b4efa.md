# The code-behind file

Figure 17-14 shows the code-behind file for the Default.aspx page of the Category Maintenance application. This file consists of methods that handle the exceptions that might be raised and the concurrency errors that might occur when the object data source’s update, delete, and insert methods are called.

The first method is executed after the data source is updated or deleted. This method retrieves the return value from the update or delete method using the ReturnValue property of the e argument and assigns it to the AffectedRows property of the e argument. This is necessary because the AffectedRows property isn’t set automatically like it is for a SQL data source. For this to work, of course, the update and delete methods must return the number of rows that were affected. You’ll see the code that accomplishes that in figure 17-15.

The second method is executed after a row in the GridView control is updated, which happens after the data source is updated. This method checks the Exception property of the e argument to determine if an exception has been thrown. If it has, an error message is displayed, the ExceptionHandled property is set to True to suppress the exception, and the KeepInEditMode property is set to True to leave the GridView control in Edit mode.

If an exception didn’t occur, this method continues by checking the AffectedRows property of the e argument. The value of this property is passed forward from the AffectedRows property of the object data source’s Updated event. If the value of this property is zero, the row was not updated, most likely due to the concurrency checking code that was added to the SQL UPDATE statement. As a result, an appropriate error message is displayed.

The third method is similar, except it handles the RowDeleted event of the GridView control. Like the RowUpdated event handler of the this control, the RowDeleted event handler checks for exceptions and concurrency errors.

The fourth method is executed after a row is inserted using the DetailsView control. It checks whether an exception has occurred and responds accordingly. Note that currency checking isn’t necessary here because a concurrency error can’t occur for an insert operation.

The last two methods create the error messages that are displayed if an error occurs. Notice that the first method checks the InnerException property of the current Exception object. That’s because a system exception occurs when a database exception isn’t caught by the CategoryDB class, so the InnerException property must be used to get the database exception.

By the way, this code illustrates just one way that you can provide for concurrency errors. Another way is to write the update and delete methods so they throw an exception if a concurrency error occurs. Then, the RowUpdated and RowDeleted event handlers can test the e.Exception property.

# The Category class

Figure 17-14 also presents the Category business class. As required for business classes that are used by an object data source, each property is defined with both get and set accessors, and a parameterless constructor is created by default.