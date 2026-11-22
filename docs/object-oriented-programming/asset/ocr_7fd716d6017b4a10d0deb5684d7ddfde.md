Figure 10 shows that the background color of the frame window changes to pink when the Pink item is selected from the drop-down list.

# Handling Lists

The List component displays a scrolling list of text items. You can set the type of selection for a list so that a user can select either one or multiple items. Table 16 lists the noteworthy constructors of the List class:

| Constructor | Description |
| :--- | :--- |
| List() | Constructs a new scrolling list. |
| List(int rows) | Constructs a new scrolling list with the specified number of visible lines. |
| List(int rows, boolean multipleMode) | Constructs a new scrolling list to display the specified number of rows. |

Table 17 lists the noteworthy methods of the List class:

| Method | Description |
| :--- | :--- |
| void add(String item) | Adds the specified item to the end of a scrolling list. |
| void add(String item, int index) | Adds the specified item at the specified index. |
| void addActionListener(ActionListener l) | Adds the specified action listener to handle the action events of a list. |
| void addItemListener(ItemListener l) | Adds the specified item listener to handle the item events of a list. |
| String getItem(int index) | Returns the item associated with the specified index value passed as an argument. |
| String[] getItems() | Returns all items in a list. |
| void select(int index) | Selects the item associated with the specified index value passed as an argument. |

Listing 11 shows the ListDemo.java file that demonstrates how to create a list and add it to a frame window (you can find the ListDemo.java file on the CD in the code/Appendix A folder):

# Listing 11: Adding a List to a Frame Window

```
import java.awt.*;
import java.awt.event.*;
class ListDemo extends Frame implements ItemListener
{
    List l;
    Label lab;
```