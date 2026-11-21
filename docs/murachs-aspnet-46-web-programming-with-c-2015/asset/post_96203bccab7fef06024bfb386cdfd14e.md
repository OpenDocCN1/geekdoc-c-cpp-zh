
## How to work with the EditItem and InsertItem templates

To help you understand how the EditItem and InsertItem templates work, figure 16-12 presents these templates for the ListView control you saw back in figure 16-1. This control was used to maintain the data in the Categories table of the Halloween database.

If you review the code for the EditItem template, you’ll see that it includes two buttons whose CommandName properties are set to Update and Cancel. Then, it includes a bound control for each of the three columns in the data source. The first column, CategoryID, is displayed in a label and is bound using the Eval method. That makes sense because this is the primary key for the table and shouldn’t be changed. The other two columns, ShortName and LongName, are displayed in text boxes that are bound using the Bind method so they can be changed.

The InsertItem template is similar. Instead of update and cancel buttons, though, it includes insert and cancel buttons. Notice that although the CommandName property for the cancel button is set to Cancel just like it is for the cancel button in the EditItem template, the Text property is set to Clear instead of Cancel. That better describes what happens when this button is clicked. Also notice that all three columns in the data source are displayed in text boxes that are bound using the Bind method. That makes sense because all three values are required for a new category.

## How to use events raised by the ListView control

The ListView control raises many of the same events as the DetailsView and FormView controls. For example, the ItemUpdating event is raised before an item is updated, and the ItemUpdated event is raised after an item has been updated. Similarly, the ItemInserting event is raised before an item is inserted, and the ItemInserted event is raised after an item has been inserted. And the ItemDeleting event is raised before an item is deleted, and the ItemDeleted event is raised after an item has been deleted.

You’ll typically use the before events to provide data validation in the code-behind file, and you’ll use the after events to provide error handling code if the operation wasn’t successful. This works the same as in the maintenance applications of the last two chapters.

## The EditItem template for the ListView control in figure 16-1

```
<EditItemTemplate>
<tr style="">
<td>
<asp:Button ID="UpdateButton" runat="server"
CommandName="Update" Text="Update" />
<asp:Button ID="CancelButton" runat="server"
CommandName="Cancel" Text="Cancel" /></td>
<td>
<asp:Label ID="CategoryIDLabel1" runat="server"
Text='<%# Eval("CategoryID") %>' /></td>
<td>
<asp:TextBox ID="ShortNameTextBox" runat="server"
Text='<%# Bind("ShortName") %>' /></td>
<td>
<asp:TextBox ID="LongNameTextBox" runat="server"
Text='<%# Bind("LongName") %>' /></td>
</tr>
</EditItemTemplate>
```

## The InsertItem template for the ListView control in figure 16-1

```
<InsertItemTemplate>
<tr style="">
<td>
<asp:Button ID="InsertButton" runat="server"
CommandName="Insert" Text="Insert" />
<asp:Button ID="CancelButton" runat="server"
CommandName="Cancel" Text="Clear" /></td>
<td>
<asp:TextBox ID="CategoryIDTextBox" runat="server"
Text='<%# Bind("CategoryID") %>' /></td>
<td>
<asp:TextBox ID="ShortNameTextBox" runat="server"
Text='<%# Bind("ShortName") %>' /></td>
<td>
<asp:TextBox ID="LongNameTextBox" runat="server"
Text='<%# Bind("LongName") %>' /></td>
</tr>
</InsertItemTemplate>
```

## Description

- The EditItem template determines how an item in the ListView control is rendered in edit mode. By default, it includes a label for each column in the data source that can’t be modified and a text box for each column in the data source that can be modified. These controls are bound to the columns of the data source using the Eval and Bind methods.

- The InsertItem template is similar to the EditItem template. It determines the content that’s rendered for a new item that’s being inserted.

- The EditItem template also includes update and cancel buttons by default, and the InsertItem template includes insert and cancel buttons.

## Perspective

In this chapter, you’ve seen how the templates of the ListView control provide for features that aren’t available with the other data-bound controls. In particular, you saw how to use the Item and AlternatingItem templates in conjunction with the Layout template to display data. You saw how to use the Group template to display data in two or more columns. And you saw how to use the DataPager control to provide for paging.

You also saw how to use the EditItem and InsertItem templates along with the buttons that let you insert, update, and delete data. With this as background, you should now be able to use the ListView and DataPager controls in your own applications.

## Terms

- next/previous pager
- numeric pager

## Summary

- The ListView control works much like a GridView control but it provides features that make it more versatile, including automatic formatting, sorting, paging, grouping, editing, deleting, updating, and inserting.
- The ListView control displays the data from a data source using templates to format the data. These templates are generated automatically when you configure this control.
- To provide sorting for a ListView control, you add buttons at the top of the columns in the Layout template. Then, you set the CommandName property to Sort and the CommandArgument property to the name of the column you want to sort by.
- To provide paging for a ListView control, you use a DataPager control and configure it to work with the ListView control.
- To group the data for two or more items in a ListView control, you use the Group template.
- To edit, update, and insert data in a data source, you use buttons with their CommandName properties set to predefined values like Edit, Update, Delete, and Insert. The Edit and Insert buttons automatically work with the EditItem and InsertItem templates.
- When you use the ListView control, the code-behind file only needs to provide data validation and error handling for database operations.

## Exercise 16-1 Create a Customer List application

In this exercise, you'll use a ListView control to create a simple customer list that provides for sorting and paging.

### Create a basic ListView control with paging

- 1. Open the Ex16CustomerList application in the aspnet46_cs directory. This application contains the starting page and the database, image, and style sheet used by the page.

- 2. Add a ListView control to the form element of the page, and create a data source that retrieves the LastName, FirstName, State, City, and PhoneNumber columns from the Customers table, sorted by last name.

- 3. Display the Configure ListView dialog box, make sure Grid layout is selected, don't select a style, enable paging, and select the Numeric Pager item from the drop-down list that becomes available.

- 4. Switch to Source view, and delete the AlternatingItem, EditItem, InsertItem, and SelectedItem, templates since they aren't used by this application.

- 5. Run the application to see how the ListView control looks. Notice that some formatting has been applied to the DataPager control by styles in the site.css file. Now, experiment with the buttons in the DataPager control to see how they work.

### Format the ListView and DataPager controls using Bootstrap

- 6. Modify the Layout template so Bootstrap styles can be applied to the rendered table. To do that, you'll need to delete the Runat attribute from the itemPlaceholderContainer table. You'll also need to code the first tr element within a thead element, and you'll need to code the second tr element within a tbody element.

- 7. Delete the Border and Style attributes from the itemPlaceholderContainer table, and replace them with a class attribute that assigns these Bootstrap classes: table, table-bordered, and table-striped. In addition, add a class attribute to the outer table of the Layout template that assigns the col-xs-12 and table-responsive classes.

- 8. Assign the text-center class to the td element that contains the DataPager control. In addition, assign the btn and btn-default classes to each NextPreviousPagerField control. To do that, you'll need to use the ButtonCssClass property.

- 9. Run the application again to see how the look of the ListView and DataPager controls have improved. Now, display different pages to see that the widths of the columns change depending on the data that's displayed.

- 10. Assign a width to each of the th elements by adding a col-xs class. The last name, city, and phone should be three columns wide, the first name should be two columns wide, and the state should be one column wide.

- 11. Run the application and display different pages to see that the widths of the columns now stay the same.
