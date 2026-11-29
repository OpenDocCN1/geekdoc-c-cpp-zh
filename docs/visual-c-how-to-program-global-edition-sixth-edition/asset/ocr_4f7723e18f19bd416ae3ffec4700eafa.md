Alternatively, you can add items to ListBoxes and CheckedListBoxes visually by examining the Items property in the Properties window. Clicking the ellipsis button opens the String Collection Editor, which contains a text area for adding items; each item appears on a separate line (Fig. 15.17). Visual Studio then writes code to add these strings to the Items collection inside method InitializeComponent.

![](bbox=[0.343, 0.222, 0.646, 0.372])

# Fig. 15.17 | String Collection Editor.

Figure 15.18 uses class ListBoxTestForm to add, remove and clear items from ListBox displayListBox. Class ListBoxTestForm uses TextBox inputTextBox to allow the user to type in a new item. When the user clicks the Add Button, the new item appears in displayListBox. Similarly, if the user selects an item and clicks Remove, the item is deleted. When clicked, Clear deletes all entries in displayListBox. The user terminates the app by clicking Exit.

The addButton_Click event handler (lines 20–24) calls method Add of the Items collection in the ListBox. This method takes a string as the item to add to the Items collection in the ListBox. In this case, the string used is the user input from the inputTextBox (line 22). After the item is added, inputTextBox.Text is cleared (line 23).

The removeButton_Click event handler (lines 27–34) uses method RemoveAt to remove an item from the ListBox. Event handler removeButton_Click first uses property SelectedIndex to determine which index is selected. If SelectedIndex is not –1 (i.e., an item is selected), line 32 removes the item that corresponds to the selected index.

```
```
1 // Fig. 15.18: ListBoxTestForm.cs
2 // Program that adds, removes and clears ListBox items.
3
4 using System;
5 using System.Windows.Forms;
6
7 namespace ListBoxTest
8 {
9 // Form uses a TextBox and Buttons to add,
10 // remove, and clear ListBox items
11 public partial class ListBoxTestForm : Form
12 {
13 // constructor
14 public ListBoxTestForm()
15 {
```
```

# Fig. 15.18 | Program that adds, removes and clears ListBox items. (Part 1 of 3.)