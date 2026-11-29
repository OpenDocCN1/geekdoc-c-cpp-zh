![](bbox=[0.192, 0.098, 0.903, 0.342])

Figure 5.30 Entire table view for the Faculty table.

First, from the point of view of the graphical user interface, as we mentioned, five instances of design tools are created and added into this project. Second, from the point of view of the program codes, some instructions have been automatically added into this project, too. Open the code window of the GridForm by clicking on it from the Solution Explorer window and then clicking on the View Code button. Browse to the method GridForm_Load() and you can find that a line of instruction is in there:

```
this.facultyTableAdapter.Fill(this.cSE_DEPTDataSet.Faculty);
```

The function of this instruction is that the Fill() method, which belongs to the FacultyTableAdapter class, is called to load data from the Faculty table in the database into the Faculty table in the DataSet and also into your DataGridView window. The Fill() is a very powerful method, and it performs an equivalent operation as an SQL SELECT statement did. To make this clearer, open the Data Source window, and right-click on any place inside that window. Select the Edit the DataSet with Designer item to open the DataSet Designer Wizard. Right-click on the bottom line, in which the Fill() and the GetData() methods are shown, on the Faculty table, and then select the Configure item to open the TableAdapter Configuration Wizard. You will find that a complete SQL SELECT statement is already in there:

```
SELECT faculty_id, faculty_name, title, office, college, phone, email FROM dbo.Faculty
```

This statement will be executed when the Fill() method is called by the faculty-TableAdapter as the GridForm_Load() event method runs when you start this project. The data returned from executing this statement will fill the grid view tool in the Faculty form.

# 5.5.2 View Each Record or Specified Columns

To view each record from the Faculty table, first delete the grid view tool from the Faculty form. Then go to the Data Source window and click the Faculty table. Click on the drop-