| Member Name | Description |
| :--- | :--- |
| MultiExtended | Multiple items can be selected, and the user can press the Shift, Ctrl, and arrow keys to make selections |
| MultiSimple | Multiple items can be selected |
| None | No items can be selected |
| One | Only one item can be selected |

Table 11-10 SelectionMode enumeration list

For example, within a Form's Load() method (the one that executes when a Form is first loaded), you could add the following:

```
this.listBox1.SelectionMode =
    System.Windows.Forms.SelectionMode.MultiExtended;
```

As the example in Figure 11-19 shows, when you size a ListBox so that all the items cannot be displayed at the same time, a scroll bar is provided automatically on the side. The ListBox also provides the Boolean MultiColumn property, which you can set to display items in columns instead of a straight vertical list. This approach allows the control to display more items and avoids the need for the user to scroll down to an item. See Figure 11-20.

![](bbox=[0.196, 0.505, 0.49, 0.655])

Figure 11-19 A ListBox with a scroll bar

![](bbox=[0.53, 0.505, 0.97, 0.655])

Figure 11-20 A multicolumn ListBox

The SelectedItem property of a ListBox contains the value of the item a user has selected. For example, if you create a Label with the Text property “You selected: ”, you can modify the label's Text property in the majorListBox_SelectedIndexChanged() method with a statement such as the following:

```
private void majorListBox_SelectedIndexChanged
    (object sender, EventArgs e)
{
    majorLabel.Text += majorListBox1.SelectedItem;
}
```

The SelectedItem is appended to the label. Figure 11-21 shows a typical result.