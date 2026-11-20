+   **ClearSelected** Unselects all items in the list box.
+   **FindString** Finds the first item in the list box that starts with the specified string.
+   **GetSelected** Returns a value indicating whether the specified item is selected.
+   **SetSelected** Selects or clears the selection for the specified item in a list box.

# ListBox Events:

+   **SelectedIndexChanged** Occurs when the SelectedIndex property has changed (list box control default event).

Some further discussion is needed to use the list box **Items** object, **SelectedItems** object and **SelectionMode** property. The **Items** object has its own properties to specify the items in the list box. It also has its own methods for adding and deleting items in the list box. The **Items** object is a zero-based array of the items in the list and **Count** (a property of **Items**) is the number of items in the list. Hence, the first item in a list box named **lstExample** is: **lstExample.Items[0]**

The last item in the list is:

```
lstExample.Items[lstExample.Items.Count - 1]
```

The minus one is needed because of the zero-based array.

To add items in design mode, choose the **Items** property, then click the ellipsis next to the **(Collections)** word that appears. An editor window will open allowing you to enter one item per line. Click OK when done.

To add an item to a list box in code, use the **Add** method, to delete an item, use the **Remove** or **RemoveAt** method and to clear a list box use the **Clear** method. For our example list box, the respective commands are:

```
Add Item: **lstExample.Items.Add(ItemToAdd);**
Delete Item: **lstExample.Items.Remove(ItemToRemove);**
**lstExample.Items.RemoveAt(IndexofItemToRemove);**
Clear list box: **lstExample.Items.Clear();**
```

List boxes normally list string data types, though other types are possible. Note, when removing items, that indices for subsequent items in the list change following a removal.

In a similar fashion, the **SelectedItems** object has its own properties to specify the currently selected items in the list box Of particular use is **Count** which tells you how many items are selected. This value, in conjunction with the **SelectedIndices** array, identifies the set of selected items.

The **SelectionMode** property specifies whether you want single item selection or multiple selections.