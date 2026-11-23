The application displays the DataGrid control and three Command buttons: Edit, Update, and Cancel. The buttons allow users to indicate what they want done. However, because the Task Count field represents the number of required tasks associated with this project, it is a nonupdatable field; we must prevent users from attempting to update this field. The application does this by checking the column name in the bound data object. If users attempt to update a field in the Tasks column, they are presented with a message box informing them it is a non-updatable field.

As expected, we use the same database simulation routines and DataGrid styling routine for obtaining and displaying information that we have used in the previous applications in this chapter.

When the application starts, the user is presented with a DataGrid control that displays project information. After the user has selected a specific cell and then clicked on the Edit menu selection, the form presents the edit control, located on top of the current cell, as shown in Figure 4.14.

We should mention here that although the TextBox controls is collocated with the CurrentCell object, they are not tied together. This will become obvious to the user if he now scrolls the DataGrid control. The cells of the DataGrid will move, but the TextBox will not, resulting in the display shown in Figure 4.15.

![](bbox=[0.335, 0.556, 0.665, 0.836])

# FIGURE 4.15: A DataGrid Control with the Projects Table Bound to It