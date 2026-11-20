
## ListBox Control

### In Toolbox:

![](img/da3db8c23c9184c7b36b2733f0aad18a_405_0.png)

### On Form (Default Properties):

![](img/da3db8c23c9184c7b36b2733f0aad18a_405_1.png)

Check boxes are useful controls for selecting items from a list. But, what if your list has 100 items? Do you want 100 check boxes? No, but fortunately, there is a tool that solves this problem. A **ListBox** control displays a list of items (with as many items as you like) from which the user can select one or more items. If the number of items exceeds the number that can be displayed, a scroll bar is automatically added. Both single item and multiple item selections are supported.

### ListBox Properties:

| Property | Description |
| :--- | :--- |
| **Name** | Gets or sets the name of the list box (three letter prefix for list box name is **lst**). |
| **BackColor** | Get or sets the list box background color. |
| **Font** | Gets or sets font name, style, size. |
| **ForeColor** | Gets or sets color of text. |
| **Items** | Gets the Items object of the list box. |
| **SelectedIndex** | Gets or sets the zero-based index of the currently selected item in a list box. |
| **SelectedIndices** | Zero-based array of indices of all currently selected items in the list box. |
| **SelectedItem** | Gets or sets the currently selected item in the list box. |
| **SelectedItems** | SelectedItems object of the list box. |
| **SelectionMode** | Gets or sets the method in which items are selected in list box (allows single or multiple selections). |

### ListBox Properties (continued)

| Property | Description |
| :--- | :--- |
| **Sorted** | Gets or sets a value indicating whether the items in list box are sorted alphabetically. |
| **Text** | Text of currently selected item in list box. |
| **TopIndex** | Gets or sets the index of the first visible item in list box. |

### ListBox Methods:

- **ClearSelected** Unselects all items in the list box.
- **FindString** Finds the first item in the list box that starts with the specified string.
- **GetSelected** Returns a value indicating whether the specified item is selected.
- **SetSelected** Selects or clears the selection for the specified item in a list box.

### ListBox Events:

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

In a similar fashion, the **SelectedItems** object has its own properties to specify the currently selected items in the list box. Of particular use is **Count** which tells you how many items are selected. This value, in conjunction with the **SelectedIndices** array, identifies the set of selected items.

The **SelectionMode** property specifies whether you want single item selection or multiple selections.

When the property is **SelectionMode.One**, you can select only one item (works like a group of option buttons). When the SelectionMode property is set to **SelectionMode.MultiExtended**, pressing <Shift> and clicking the mouse or pressing <Shift> and one of the arrow keys extends the selection from the previously selected item to the current item. Pressing <Ctrl> and clicking the mouse selects or deselects an item in the list. When the property is set to **SelectionMode.MultiSimple**, a mouse click or pressing the spacebar selects or deselects an item in the list.

The **CheckedListBox** is a nearly identical control in Visual C#. The only difference is, with the CheckedListBox, a check mark appears before selected items. Other than that, performance is identical to the ListBox control.

Typical use of ListBox control:

- > Set **Name** property, **SelectionMode** property and populate **Items** object (usually in **Form_Load** method).
- > Monitor **SelectedIndexChanged** event for individual selections.
- > Use **SelectedIndex** and **SelectedIndices** properties to determine selected items.

## ComboBox Control

### In Toolbox:

![](img/da3db8c23c9184c7b36b2733f0aad18a_410_0.png)

### On Form (Default Properties):

![](img/da3db8c23c9184c7b36b2733f0aad18a_410_1.png)

We saw that the ListBox control is equivalent to a group of check boxes (allowing multiple selections in a long list of items). The equivalent control for a long list of radio buttons is the **ComboBox** control. The ComboBox allows the selection of a single item from a list. And, in some cases, the user can type in an alternate response.

ComboBox **Properties**: ComboBox properties are nearly identical to those of the ListBox, with the deletion of the SelectionMode property and the addition of a DropDownStyle property.

| Name | Gets or sets the name of the combo box (three letter prefix for combo box name is cbo). |
| --- | --- |
| BackColor | Get or sets the combo box background color. |
| DropDownStyle | Specifies one of three combo box styles. |
| Font | Gets or sets font name, style, size. |
| ForeColor | Gets or sets color of text. |
| Items | Gets the Items object of the combo box. |
| MaxDropDownItems | Maximum number of items to show in dropdown portion. |
| SelectedIndex | Gets or sets the zero-based index of the currently selected item in list box portion. |
| SelectedItem | Gets or sets the currently selected item in the list box portion. |
| SelectedText | Gets or sets the text that is selected in the editable portion of combo box. |
| Sorted | Gets or sets a value indicating whether the items in list box portion are sorted alphabetically. |
| Text | String value displayed in combo box. |

### ComboBox Events:

| KeyPress | Occurs when a key is pressed while the combo box has focus. |
| --- | --- |
| SelectedIndexChanged | Occurs when the SelectedIndex property has changed (the combo box control default event). |

The Items object for the ComboBox control is identical to that of the ListBox control. You add and remove items in the same manner and values are read with the same properties.

The DropDownStyle property has three different values. The values and their description are:

| Value | Description |
| --- | --- |
| DropDown | Text portion is editable; drop-down list portion. |
| DropDownList | Text portion is not editable; drop-down list portion. |
| Simple | The text portion is editable. The list portion is always visible. With this value, you'll want to resize the control to set the list box portion height. |

Typical use of ComboBox control:

- > Set Name property, DropDownStyle property and populate Items object (usually in **Form_Load** method).
- > Monitor SelectedIndexChanged event for individual selections.
- > Read SelectedText property to identify choice.
