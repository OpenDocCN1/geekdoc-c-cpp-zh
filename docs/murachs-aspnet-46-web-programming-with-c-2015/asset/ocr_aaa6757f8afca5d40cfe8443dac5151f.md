# How to use the members for list item collections

Figure 6-12 presents some common members for working with a collection of list item objects. To get the item at a specific index, for example, you can use the indexer. And to get a count of the number of items in the collection, you can use the Count property.

The method in this summary that you’re most likely to use is the Add method. It adds an item to the end of a collection. The examples in this figure show two different ways you can use this method.

The first example shows the for loop that was used in the Future Value application of chapter 2 to load the values from 50 to 500 into a drop-down list. Here, the Add method is used to add an item with the specified string value. When you code the Add method this way, the value you specify is assigned to both the Text and Value properties of the item.

However, if you want to assign different values to the Text and Value properties of an item, you use the technique in the second example. Here, a new list item object is created with two string values. The first string is stored in the Text property, and the second string is stored in the Value property. Then, the Add method is used to add the new item to the list item collection of the drop-down list.

Notice in both of these examples that the Items property is used to refer to the collection of list item objects for the control. You can also use the SelectedIndex property of a control to refer to an item at a specific index. For example, you could use a statement like this to remove the selected item from a drop-down list:

```
ddlDay.Items.RemoveAt(ddlDay.SelectedIndex);
```