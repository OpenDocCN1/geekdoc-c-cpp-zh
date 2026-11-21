# Common properties and methods of the BindingSource class

| Property | Description |
| :--- | :--- |
| Position | The index of the current row in the data source. |
| Count | The number of rows in the data source. |
| Method | Description |
| AddNew() | Adds a new, blank row to the data source. |
| EndEdit() | Saves changes to the current row. |
| CancelEdit() | Cancels changes to the current row. |
| RemoveCurrent() | Removes the current row from the data source. |
| MoveFirst() | Moves to the first row in the data source. |
| MovePrevious() | Moves to the previous row in the data source, if there is one. |
| MoveNext() | Moves to the next row in the data source, if there is one. |
| MoveLast() | Moves to the last row in the data source. |

# A statement that adds a new row to a data source

```
this.customersBindingSource.AddNew();
```

# A statement that saves the changes to the current row and ends the edit

```
this.customersBindingSource.EndEdit();
```

# A statement that cancels the changes to the current row

```
this.customersBindingSource.CancelEdit();
```

# A statement that removes the current row from a data source

```
this.customersBindingSource.RemoveCurrent();
```

# Code that moves to the next row and displays the position and count

```
private void btnNext_Click(object sender, EventArgs e)
{
    this.customersBindingSource.MoveNext();
    int position = customersBindingSource.Position + 1;
    txtPosition.Text = position + " of " + customersBindingSource.Count;
}
```

# Description

+   • The binding source ensures that all controls that are bound to the same data table are synchronized. That way, when you move to another row, the data-bound controls will display the values in that row.
+   • If a form provides for updating the rows in a data table, moving from one row to another causes any changes made to the current row to be saved to the data table.
+   • When you add a new row using the AddNew method, the Position property of the binding source is set to one more than the position of the last row in the data table.
+   • You can use the EndEdit and CancelEdit methods to save or cancel changes to an existing row or a new row that was added using the AddNew method.