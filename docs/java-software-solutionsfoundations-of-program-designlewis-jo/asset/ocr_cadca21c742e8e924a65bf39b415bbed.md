In general, all of the options in a `JList` component are visible. When the user selects an item using the mouse, it is highlighted. When a new item is selected, the previously selected item is automatically unhighlighted.

The contents of a `JList` can be specified using an array of objects passed into the constructor. Methods of the `JList` class are used to manage the list in various ways, including retrieving the currently selected item.

Note the similarities and differences between a combo box (described in Section 11.8) and a `JList` object. Both allow the user to select an item from a set of choices. However, the choices on a list are always displayed, with the current choice highlighted, whereas a combo box presents its options only when the user presses it with the mouse. The only item displayed all the time in a combo box is the current selection.

A `JList` object generates a *list selection event* whenever the current selection of the list changes. The `ListSelectionListener` interface contains one method called `valueChanged`. In this program, the private inner class called `ListListener` defines the listener for the list of file names.

The `valueChanged` method of the listener calls the `isSelectionEmpty` method of the `JList` object to determine if there is any value currently selected. If not, the icon of the label is set to `null`. If so, the file name is obtained using the `getSelectedValue` method. Then the corresponding image icon is created and displayed in the label.

A `JList` object can be set so that multiple items can be selected at the same time. The *list selection mode* can be one of three options, as shown in the table in Figure 11.4.

The list selection mode is defined by a `ListSelectionModel` object. By default, a list allows multiple interval selection. A call to the `setSelectionMode` method, using a constant defined in the `ListSelectionModel` class, will explicitly set the list selection mode.

In the `PickImage` program, we set the list selection mode to single selection because only one image can be displayed at a time. However, even if multiple

| List Selection Mode | Description |
|---|---|
| Single Selection | Only one item can be selected at a time. |
| Single Interval Selection | Multiple, contiguous items can be selected at a time. |
| Multiple Interval Selection | Any combination of items can be selected. |

FIGURE 11.4 List selection modes