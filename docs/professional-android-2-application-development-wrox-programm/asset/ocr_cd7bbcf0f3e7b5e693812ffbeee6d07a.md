# Updating a Row

Updating rows is also done with Content Values.

Create a new ContentValues object, using the put methods to assign new values to each column you want to update. Call update on the database, passing in the table name, the updated Content Values object, and a where clause that specifies the row(s) to update as shown in Listing 7-7.

# LISTING 7-7: Updating a database row

```
// Define the updated row content.
ContentValues updatedValues = new ContentValues();

// Assign values for each row.
newValues.put(COLUMN_NAME, newValue);
{ ... Repeat for each column ... }

String where = KEY_ID + "=" + rowId;

// Update the row with the specified index with the new values.
myDatabase.update(DATABASE_TABLE, newValues, where, null);
```

# Deleting Rows

To delete a row simply call delete on a database, specifying the table name and a where clause that returns the rows you want to delete as shown in Listing 7-8.

# LISTING 7-8: Deleting a database row

```
myDatabase.delete(DATABASE_TABLE, KEY_ID + "=" + rowId, null);
```

# Saving Your To-Do List

In Chapter 6 you enhanced the To-Do List example to persist the Activity's UI state across sessions. That was only half the job; in the following example you'll create a database to save the to-do items.

+   1. Start by creating a new ToDoDbAdapter class. It will be used to manage your database interactions. Create private variables to store the SQLiteDatabase object and the Context of the calling application. Add a constructor that takes an application Context, and create static class variables for the name and version of the database, as well as a name for the to-do item table.

```
package com.paad.todolist;

import android.content.ContentValues;
import android.content.Context;
import android.database.Cursor;
import android.database.SQLException;
import android.database.sqlite.SQLiteException;
```