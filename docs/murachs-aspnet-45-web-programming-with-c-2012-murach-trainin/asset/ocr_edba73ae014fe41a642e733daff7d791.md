# Buttons for working with the data in a ListView control

| CommandName attribute | Description |
| :--- | :--- |
| Edit | Switches the ListView control to edit mode and displays the data using the EditItem template. |
| Update | In edit mode, saves the contents of the data-bound controls to the data source. |
| Cancel | Cancels the current operation. If a row is being edited, the original data is displayed using the Item template. If a row is being inserted, an empty InsertItem template is displayed. |
| Delete | Deletes the item from the data source. |
| Insert | Inserts the contents of the data-bound controls into the data source. |
| Select | Displays the contents of the data-bound controls using the SelectedItem template. |

# The aspx code for the Edit and Delete buttons in an Item template

```
<asp:Button ID="DeleteButton" runat="server"
    CommandName="Delete" Text="Delete" />
<asp:Button ID="EditButton" runat="server"
    CommandName="Edit" Text="Edit" />
```

# Description

+   * To work with the data in a ListView control, you can use buttons whose CommandName attributes are set to predefined values. Then, when the user clicks these buttons, they perform the functions shown above.
+   * Although you must set the CommandName attribute to one of the values shown above to perform the associated function, you can set the Text attribute to anything you like.
+   * You can also create buttons that perform custom functions by setting the CommandName attribute to a custom value. Then, you can use the ItemCommand event of the ListView control to determine which button was clicked and perform the appropriate action.