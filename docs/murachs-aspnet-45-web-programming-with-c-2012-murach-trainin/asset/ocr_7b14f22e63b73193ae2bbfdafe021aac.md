# Perspective

The GridView control is ideal for any application that displays a list of items retrieved from a database, and nearly all applications have that need. It's also good for displaying search results and for maintaining tables that consist of just a few columns. In the next chapter, you'll build on your knowledge of the GridView control by learning how to use it with the FormView and DetailsView controls.

# Terms

| paging | edit mode |
| command field | template field |

# Summary

+   - The GridView control displays data from a data source in a row and column format. The data is rendered as an HTML table.
+   - By default, the GridView control displays one column for each column in the data source, but you can change those fields and add other types of fields to the control, like button, command, and hyperlink fields. Then, you can use style elements to format the fields.
+   - By default, the GridView control lets the users sort the rows based on the data in the columns. However, you do have to enable this feature and remove the sort expressions from those columns for which you don't want to allow sorting.
+   - To enable paging for a GridView control, you just need to set one attribute for the control. Then, you can customize the paging by adding a PagerSettings element to the aspx code for the control.
+   - Command fields are used to add buttons to a GridView control that let the users edit, delete, or select data without requiring any C# code. To insert data, you have to use input controls such as text boxes and a button that users can click to start the insert operation. Then, the event handler for the click event of that button adds the data to the data source that the GridView control is bound to.
+   - Although the GridView control provides many features automatically, you have to write C# code for handling such things as data validation, database exceptions, and concurrency errors. To do that, you can use the events that are raised by a GridView control, like the RowUpdating and RowUpdated events.
+   - A template field provides one or more templates for rendering a column. These fields can contain standard server controls, binding expressions, and validation controls. One common use of template fields is to provide the validation controls that validate the data in an editable GridView control.