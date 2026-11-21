
## How to use the members for list item collections

Figure 6-12 presents some common members for working with a collection of list item objects. To get the item at a specific index, for example, you can use the indexer. And to get a count of the number of items in the collection, you can use the Count property.

The method in this summary that you’re most likely to use is the Add method. It adds an item to the end of a collection. The examples in this figure show two different ways you can use this method.

The first example shows the for loop that was used in the Future Value application of chapter 2 to load the values from 50 to 500 into a drop-down list. Here, the Add method is used to add an item with the specified string value. When you code the Add method this way, the value you specify is assigned to both the Text and Value properties of the item.

However, if you want to assign different values to the Text and Value properties of an item, you use the technique in the second example. Here, a new list item object is created with two string values. The first string is stored in the Text property, and the second string is stored in the Value property. Then, the Add method is used to add the new item to the list item collection of the drop-down list.

Notice in both of these examples that the Items property is used to refer to the collection of list item objects for the control. You can also use the SelectedIndex property of a control to refer to an item at a specific index. For example, you could use a statement like this to remove the selected item from a drop-down list:

```
ddlDay.Items.RemoveAt(ddlDay.SelectedIndex);
```

## Common property of a list control

| Property | Description |
|---|---|
| Items | The collection of ListItem objects that represents the items in the control. This property returns a ListItemCollection object. |

## Common members of a ListItemCollection object

| Property | Description |
|---|---|
| Count | The number of items in the collection. |

| Indexer | Description |
|---|---|
| [integer] | A ListItem object that represents the item at the specified index. |

| Method | Description |
|---|---|
| Add(string) | Adds a new item to the end of the collection, and assigns the string value to both the Text and Value properties of the item. |
| Add(ListItem) | Adds the specified list item to the end of the collection. |
| Insert(integer, string) | Inserts an item at the specified index location in the collection, and assigns the specified string value to the Text property of the item. |
| Insert(integer, ListItem) | Inserts the specified list item at the specified index in the collection. |
| Remove(string) | Removes the item whose Value property equals the specified string. |
| Remove(ListItem) | Removes the specified list item from the collection. |
| RemoveAt(integer) | Removes the item at the specified index from the collection. |
| Clear() | Removes all the items from the collection. |

## C# code that loads items into a drop-down list using strings

```
for (int i = 50; i <= 500; i += 50)
{
    ddlMonthlyInvestment.Items.Add(i.ToString());
}
```

## C# code that loads items into a drop-down list using ListItem objects

```
ddlDay.Items.Add(new ListItem("Sunday", "1"));
ddlDay.Items.Add(new ListItem("Monday", "2"));
ddlDay.Items.Add(new ListItem("Tuesday", "3"));
```

## Description

- The ListItemCollection object is a collection of ListItem objects. Each ListItem object represents one item in the list.
- Items in a ListItemCollection object are numbered from 0.
- When you load items into a list box using strings, both the Text and Value properties of the list item are set to the string value you specify.
- To set the Text and Value properties of a list item to different values, you must create a list item object and then add that item to the collection.

## How to use check box lists and radio button lists

Earlier in this chapter, you learned how to use radio buttons and check boxes. But ASP.NET also provides check box lists and radio button lists that you can use to create lists of check boxes and radio buttons. As figure 6-13 shows, these controls work like the other list controls.

In the aspx code for the check box list and radio button list in this figure, you can see the ListItem objects. You can use the Collection Editor to add these objects after you add a check box list or radio button list to a form. Like check boxes and radio buttons, more than one item can be checked in a check box list, but only one item can be selected in a radio button list. You can also use the SelectedValue property to get or set the value of the selected item in a radio button list, but note in the second example that this code is simpler for a radio button list than it is when you're using radio buttons in a group.

Like a list box, you can select more than one item in a check box list. Because of that, you'll usually determine whether an item in the list is selected by using the Selected property of the item. This is illustrated in the first example in this figure. Here, the Items property of a check box list is used to get the item at index 0. Then, the Selected property of that item is used to determine if the item is selected. Notice here that you can't refer to individual check boxes by name when you use a check box list.

To set the layout of the items in a radio button or check box list, you use the properties shown in this figure. The RepeatLayout property determines how ASP.NET aligns the buttons or check boxes in a list. By default, ASP.NET uses a table and generates the input and label elements for the boxes or buttons within the rows and columns of the table.

Similarly, the RepeatDirection property determines whether the controls are listed horizontally or vertically. And the RepeatColumns property specifies the number of columns in the radio button or check box list. If you experiment with these properties, you should get the boxes and buttons aligned the way you want them. And this can be much easier than using CSS to align check boxes and radio buttons that aren't in lists.

## How to use bulleted lists

The BulletedList control lets you create a bulleted or numbered list. It works like the other list controls, but it has different properties. For instance, the BulletStyle property determines whether the list will be bulleted or numbered, and the BulletImageUrl, FirstBulletNumber, and DisplayMode properties provide other formatting details. If you experiment with these properties, you should be able to get the results that you want. Unless you're going to work with the items in the list in code, though, you should use HTML ul or ol tags instead of this server control.

## Properties for formatting radio button and check box lists

| Property | Description |
|---|---|
| RepeatLayout | Specifies whether ASP.NET should use a table (Table), an unordered list (UnorderedList), an ordered list (OrderedList), or normal HTML flow (Flow) to format the list when it renders the control. The default is Table. |
| RepeatDirection | Specifies the direction in which the controls should be repeated. The available values are Horizontal and Vertical. The default is Vertical. |
| RepeatColumns | Specifies the number of columns for the controls. The default is 0. |

## A check box list and a radio button list in a browser

![](img/5cb033197cf93d63092d2de16fc45438_250_0.png)

## The aspx code for the check box list

```
Please let me know about:
<asp:CheckBoxList ID="cblAbout" runat="server" RepeatDirection="Horizontal">
    <asp:ListItem Value="New" Selected="True">New products</asp:ListItem>
    <asp:ListItem Value="Special">Special offers</asp:ListItem>
    <asp:ListItem Value="Revisions">New editions</asp:ListItem>
</asp:CheckBoxList>
```

## A statement that checks if the first item in a check box list is selected

```
if (cblAbout.Items[0].Selected) { /* do something */ }
```

## The aspx code for the radio button list

```
Please contact me via:
<asp:RadioButtonList ID="rblContactVia" runat="server">
    <asp:ListItem Selected="True">Twitter</asp:ListItem>
    <asp:ListItem>Facebook</asp:ListItem>
</asp:RadioButtonList>
```

## A statement that gets the value of the selected item in a radio button list

```
customer.ContactVia = rblContactVia.SelectedValue;
```

## Description

- A radio button list presents a list of mutually exclusive options.
- A check box list presents a list of independent options.
- These controls contain a collection of ListItem objects that you refer to through the Items property of the control. They also have SelectedItem, SelectedIndex, and SelectedValue properties.
