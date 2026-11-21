
## The generated code for a parameterized query

```
private void fillByCustomerIDToolStripButton_Click(
    object sender, EventArgs e)
{
    try
    {
        this.customersTableAdapter.FillByCustomerID(
            this.mMABooksDataSet.Customers,
            (int)(System.Convert.ChangeType(
            customerIDToolStripTextBox.Text, typeof(int))));
    }
    catch (System.Exception ex)
    {
        System.Windows.Forms.MessageBox.Show(ex.Message);
    }
}
```

## The same code after it has been cleaned up and enhanced

```
private void fillByCustomerIDToolStripButton_Click(
    object sender, EventArgs e)
{
    try
    {
        int customerID = Convert.ToInt32(
            customerIDToolStripTextBox.Text);

        this.customersTableAdapter.FillByCustomerID(
            this.mMABooksDataSet.Customers,
            customerID);
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message, ex.GetType().ToString());
    }
}
```

## The syntax of the method for filling a table using a parameterized query

```
tableAdapter.QueryName(dataSet.TableName, param1[, param2]...)
```

## Description

- When you finish specifying a query in the Search Criteria Builder dialog box, Visual Studio automatically generates the code that uses the appropriate method to fill the table in the dataset when the user clicks the button in the toolbar.
- If necessary, you can modify the generated code to make it easier to read or to change the way it works.

## How to work with the ToolStrip control

Although the toolbar Visual Studio generates for a parameterized query works well for simple applications, you may want to modify it as your applications become more complex. For example, you may want to change the text on the button that executes the query. Or, you may want to add additional text boxes and buttons that work with other queries. To do that, you work with the ToolStrip control that defines the toolbar.

Before I go on, you should know that the binding navigator toolbar that gets generated when you drag a data source onto a form is a customized ToolStrip control. As a result, you can work with this toolbar just as you would any other ToolStrip control. If, for example, a form won't provide for inserts, updates, and deletes, you can remove the Add, Delete, and Save buttons from this toolbar. You can also add controls that perform customized functions.

## How to use the Items Collection Editor

To work with the items on a ToolStrip control, you use the Items Collection Editor shown in figure 19-6. To start, you can add an item by selecting the type of control you want to add from the combo box in the upper left corner and clicking the Add button. This adds the item to the bottom of the Members list. Then, if necessary, you can move the item using the up and down arrow buttons to the right of the Members list.

You can also use the Items Collection Editor to set the properties for a new or existing item. To do that, just select the item in the Members list and use the Properties list at the right side of the dialog box to set the properties. The table in this figure lists the four properties you're most likely to change. Note that when you add a new Button control, the DisplayStyle property is set to Image by default. If you want to display the text that you specify for the Text property instead of an image, then, you need to change the DisplayStyle property to Text.

Finally, you can use the Items Collection Editor to delete an existing item. To do that, just select the item and click the Delete button to the right of the Members list.

## The Items Collection Editor for an enhanced ToolStrip control

![](img/02fb839fef7d0d6dbcc9389ed7c298da_616_0.png)

## Common properties of ToolStrip items

| Property | Description |
|---|---|
| DisplayStyle | Indicates whether a button displays an image, text, or both an image and text. |
| Image | The image that's displayed on a button if you select Image or ImageAndText for the DisplayStyle property. |
| Text | The text that's displayed on a button if you select Text or ImageAndText for the DisplayStyle property. |
| Width | The width of the item. |

## Description

- To display the Items Collection Editor dialog box, display the smart tag menu for the ToolStrip and select the Edit Items command.
- To add an item, select the type of control you want to add from the combo box and click the Add button. To add a separator bar, choose Separator. You can also add an item by using the drop-down list that's displayed when the ToolStrip is selected in the Form Designer.
- To move an item, select the item in the Members list and click the up and down arrows to the right of the list.
- To delete an item, select it in the Members list and click the Delete button to the right of the list.
- To set the properties for an item, select the item in the Members list and use the Properties list on the right side of the dialog box to set the properties. You can also set the properties of an item by selecting it in the Form Designer and then using the Properties window.

## Note

- Because the BindingNavigator control is a ToolStrip control, you can use the Items Collection Editor to work with it like any other ToolStrip control.

Figure 19-6 How to use the Items Collection Editor

## How to code an event handler for a ToolStrip item

After you modify a ToolStrip control so it looks the way you want it to, you need to code event handlers for the items on the control so they work the way you want them to. At the top of figure 19-7, for example, you can see the top of a Customer Maintenance form that uses a binding navigator toolbar and the ToolStrip control that was defined in figure 19-6.

For this application to work, the form must include an event handler for the Cancel button that has been added to the binding navigator toolbar and an event handler for the Get All Customers button that has been added to the ToolStrip control. To generate the code for the start of those event handlers, you can use the technique that's summarized in this figure. For the Cancel button, the event handler just cancels the editing that has been started. And for the Get All Customers button, the event handler simply uses the Fill query to retrieve all the customer rows.

In addition to the event handlers for the Cancel and Get All Customers buttons, the form also includes the event handler Visual Studio generated when the FillByCustomerID parameterized query was created. You can see an enhanced version of that event handler in this figure. Here, code has been added so that if the customer with the customer ID the user enters isn't found, an error message is displayed. In addition, the single catch block that Visual Studio generated to catch any exception has been replaced by two catch blocks that catch specific exceptions. The first one catches a FormatException, which will occur if the customer ID isn't an int value, and the second one catches a SqlException.

## Customized toolbars for a Customer Maintenance application

![](img/02fb839fef7d0d6dbcc9389ed7c298da_618_0.png)

## The event handler for the Cancel ToolStrip button

```csharp
private void bindingNavigatorCancelItem_Click(object sender, EventArgs e)
{
    this.customersBindingSource.CancelEdit();
}
```

## The event handler for the Get All Customers ToolStrip button

```csharp
private void fillToolStripButton_Click(object sender, EventArgs e)
{
    try
    {
        this.customersTableAdapter.Fill(this.mMABooksDataSet.Customers);
    }
    catch (SqlException ex)
    {
        MessageBox.Show("Database error # " + ex.Number +
            ": " + ex.Message, ex.GetType().ToString());
    }
}
```

## The event handler for the Get Customer ToolStrip button

```csharp
private void fillByCustomerIDToolStripButton_Click(
    object sender, EventArgs e)
{
    try
    {
        int customerID = Convert.ToInt32(customerIDToolStripTextBox.Text);
        this.customersTableAdapter.FillByCustomerID(
            this.mMABooksDataSet.Customers, customerID);
        if (customersBindingSource.Count == 0)
            MessageBox.Show("No customer found with this ID. " +
                "Please try again.", "Customer Not Found");
    }
    catch (FormatException)
    {
        MessageBox.Show("Customer ID must be an integer.", "Entry Error");
    }
    catch (SqlException ex)
    {
        MessageBox.Show("Database error # " + ex.Number +
            ": " + ex.Message, ex.GetType().ToString());
    }
}
```

## Description

- To code an event handler for a ToolStrip item, display the form in the Form Designer, click on the item to select it, and click on the Events button of the Properties window to display the list of events for the item. Then, you can use standard techniques to generate or select an event handler for a specified event.
