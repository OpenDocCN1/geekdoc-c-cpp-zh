
## How to work with bound controls and parameterized queries

In the last chapter, you learned the basic skills for developing applications by using data sources and datasets. Now, you'll learn some additional skills for building database applications that way. Specifically, you'll learn how to work with bound controls, how to use parameterized queries, how to customize the generated toolbars, and how to work with a DataGridView control.

- **How to work with bound text boxes and combo boxes** ......... 602
  - How to format the data displayed in a text box ......... 602
  - How to bind a combo box to a data source ......... 604
  - How to use code to work with a binding source ......... 606
- **How to work with parameterized queries** ......... 608
  - How to create a parameterized query ......... 608
  - How to use code to work with a parameterized query ......... 610
- **How to work with the ToolStrip control** ......... 612
  - How to use the Items Collection Editor ......... 612
  - How to code an event handler for a ToolStrip item ......... 614
- **An enhanced Customer Maintenance application** ......... 616
  - The user interface ......... 616
  - The code ......... 616
- **How to work with a DataGridView control** ......... 620
  - How to modify the properties of a DataGridView control ......... 620
  - How to edit the columns of a DataGridView control ......... 622
  - How to format the data in the columns of a DataGridView control ......... 624
  - How to use a DataGridView control to create a Master/Detail form ......... 626
- **A Customer Invoice Display application** ......... 628
  - The user interface ......... 628
  - The dataset schema ......... 628
  - The code for the Customer Invoices form ......... 628
- **Perspective** ......... 632

### How to work with bound text boxes and combo boxes

The topics that follow show you how to work with bound text boxes and combo boxes. First, you’ll learn how to format the data that’s displayed in text boxes. Second, you’ll learn how to bind data to a combo box. And third, you’ll learn how to work with the BindingSource object to make sure that the data and controls are synchronized.

### How to format the data displayed in a text box

In the last chapter, you learned how to use bound text boxes to work with the data in a Customers table. However, because the columns of that table contain string data, it wasn’t necessary to format the data when it was displayed. In many cases, though, you’ll want to format the data so it’s displayed properly.

Figure 19-1 shows how you can apply standard formatting to the data that’s displayed in a bound text box. To do that, you use the Formatting and Advanced Binding dialog box. From this dialog box, you can select the format you want to apply from the Format Type list. Then, you can enter appropriate values for the options that are displayed to the right of this list. In this figure, for example, a currency format is being applied to the text box that’s bound to the UnitPrice column of the Products table.

### The dialog box that you can use to apply formatting to a column

![](img/71238040e6ebdb807ff663de9d2d2b61_628_0.png)

### Description

- To display the Formatting and Advanced Binding dialog box, select the text box whose data you want to format, expand the DataBindings group in the Properties window, and then click the ellipsis button that appears when you select the Advanced option.
- To apply a format, select the format you want to use from the Format Type list and enter any additional options that appear to the right of the list. Numeric, Currency, and Scientific let you enter the number of decimal places to be displayed. Date Time lets you select from a number of date and time formats. And Custom lets you enter a custom format.
- Each format also lets you enter the value you want to display in place of a null value. The default is an empty string.
- If you select the Custom format, a note is displayed indicating that the format may not be applied and that you should use the Format or Parse event of the Binding object to apply it instead. See Visual Studio help for more information.

### How to bind a combo box to a data source

Figure 19-2 shows how to bind a combo box so it displays all of the rows in one table and updates a column in another table. In the Customer Maintenance form shown in this figure, for example, the combo box is bound to the States table and is used to update the State column in the Customers table. The easiest way to create a combo box like this is to use the Data Sources window to change the control that's associated with the column in the main table to a combo box before you drag the column to the form. Then, you can use the combo box's smart tag menu to set the binding properties.

To start, you'll need to select the Use Data Bound Items check box to display the binding properties as shown here. Then, you can set these properties.

In this figure, the DataSource property of the State combo box is set to statesBindingSource (which points to the States table), the DisplayMember property is set to the StateName column (which provides the full name of the state), and the ValueMember property is set to the StateCode column (which provides the two-letter code for the state). That way, this combo box will list the full name of each state in the visible portion of the combo box.

Finally, the SelectedValue property is used to bind the ValueMember property to a column in another data source. In this case, the SelectedValue property is set to the State column of the customersBindingSource. That way, the StateCode column of the States table is bound to the State column of the Customers table. Then, when the data for a customer is displayed, the state that's selected in the combo box is determined by the State column of the Customers table. Also, if the user selects a different item from the combo box list, the State column in the Customers table is changed to the value selected by the user.

In addition to the four properties in the smart tag menu, you may also need to set a couple of other properties when you bind a combo box. In particular, you can set the DropDownStyle property to DropDownList to prevent the user from entering text into the text portion of the combo box. Then, you can set the Text property in the DataBindings group to None so the application doesn't bind the value stored in this property to the data source. If this property isn't set correctly, the combo box won't work properly.

Although you've learned only how to bind combo boxes in this topic, you should realize that you can use similar skills to work with other types of controls. In particular, you can use most of these skills to work with list boxes. If you experiment with this on your own, you shouldn't have any trouble figuring out how it works.

### A combo box that's bound to a data source

![](img/71238040e6ebdb807ff663de9d2d2b61_630_0.png)

### Combo box properties for binding

| Property | Description |
|---|---|
| DataSource | The name of the data table that contains the data displayed in the list. |
| DisplayMember | The name of the data column whose data is displayed in the list. |
| ValueMember | The name of the data column whose value is stored in the list. This value is returned by the SelectedValue property of the control. |
| SelectedValue | Gets the value of the currently selected item. You can use this property to bind the ValueMember property to a column in another data source. |

### Description

- To access the most common properties for binding a combo box, you can display the smart tag menu for the combo box and select the Use Data Bound Items check box. This will display the properties shown above.
- To set the DataSource property, display the drop-down list; expand the Other Data Sources node, the Project Data Sources node, and the node for the dataset; and select the table you want to use as the data source. This adds BindingSource and TableAdapter objects for the table to the form. Then, you can set the DisplayMember and ValueMember properties to columns in this table.
- The SelectedValue property is typically bound to a column in the main table. That way, if you select a different item from the combo box, the value of this column is set to the value of the ValueMember property for the selected item.
- When you bind a combo box to a data source, you’ll typically set the DropDownStyle property of the combo box to DropDownList so the user can only select a value from the list. You’ll also want to change the (DataBindings) - Text property to None to remove the binding from the text box portion of the combo box.
