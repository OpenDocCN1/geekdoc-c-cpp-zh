You could return to Design view and increase the size of both the form and the grid to make the display easier to read. Figure 14-17 shows the larger view in which you can see all the data. In Figure 14-17, notice the controls that are provided for you automatically at the top of the form. You can use these controls to navigate through the records, add a new record, delete the current record, and save the changes. When you exit the program and restart it, changes to the data will have been retained.

![](bbox=[0.206, 0.233, 0.882, 0.592])

Figure 14-17 A larger Form that contains loaded data

You do not have to load the data into the viewing grid when the Form loads. For example, you could add a button to the Form and move the Fill() statement to the button's Click() method. Then, when the Form loads, no data would be visible, but after the user clicks the button, the data fills the table.

# TWO TRUTHS AND A LIE: RETRIEVING DATA FROM AN ACCESS DATABASE IN C#

+   1. To add a database table to a Windows Forms project, you must add a data source and drag a table onto your form.
+   2. After you add a database to a Windows Forms project in the IDE, your program can load the database's data into a grid.
+   3. After you add a database to a Windows Forms project in the IDE, you must view the data in a grid when the main Form loads.

The false statement is 3. You do not have to load the data into the grid viewing the Form when the Form loads. For example, you could add a button to the Form when you click a button.