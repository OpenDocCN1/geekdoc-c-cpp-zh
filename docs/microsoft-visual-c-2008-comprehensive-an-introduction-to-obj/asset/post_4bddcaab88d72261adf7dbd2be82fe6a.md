
Figure 14-14 shows a new Windows Forms project named StudentsDemo in which only these two steps have been taken. The Cartman College database depicted in Figures 14-5 and 14-6 earlier in this chapter has been added to the project. You can see the data grid on the Form. At the right of the screen, the Solution Explorer contains the CartmanCollege database. In the Data Sources window at the lower right, you can see that the cartmanCollegeDataSet contains just one table, named tblStudents. The bottom of the screen displays icons for several objects that were added to the project automatically when the data source was added and the table was dragged onto the form. These include:

- cartmanCollegeDataSet
- tblStudentsBindingSource
- tblStudentsTableAdapter
- tblAdapterManager
- tblStudentsBindingNavigator

![](img/eb7f478c8faf5839c481ed4df6f56c8b_667_0.png)

Figure 14-14 A project to which a data source has been added and in which a table has been dragged onto the Form

When you view the code behind the Form in Figure 14-14, you can see that one comment and one statement have been added to the Form1_Load() method, the method that executes when a Windows application starts and the main form is initialized. Figure 14-15 shows the method.

```csharp
private void Form1_Load(object sender, EventArgs e)
{
    // TODO: This line of code loads data
    // into the 'cartmanCollegeDataSet.tblStudents' table.
    // You can move, or remove it, as needed.

    this.tblStudentsTableAdapter.Fill
    (this.cartmanCollegeDataSet.tblStudents);
}
```

Figure 14-15 Form1_Load() method with automatically generated code after CartmanCollege database is added to the Form

The comment in the Form1_Load() method indicates that you can move the Fill() method statement or delete it. The Fill() method fills the table adapter with the data from tblStudents in the cartmanCollegeDataSet.

When you execute the program that contains the method in Figure 14-15, the data from tblStudents in the database is loaded into the Form, as shown in Figure 14-16. The grid that holds the data is not wide enough to display all the fields in each record, but if you compare the figure to Figure 14-6, you should be able to confirm that the exposed data comes from the database.

> **NOTE**
> If you search the code for the project, you will find 18 references to cartmanCollegeDataSet. All this code was automatically generated when you added the data to the project and added the table to the Form, saving you many chances for error.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_668_0.png)

Figure 14-16 A Form that contains loaded data

You could return to Design view and increase the size of both the form and the grid to make the display easier to read. Figure 14-17 shows the larger view in which you can see all the data. In Figure 14-17, notice the controls that are provided for you automatically at the top of the form. You can use these controls to navigate through the records, add a new record, delete the current record, and save the changes. When you exit the program and restart it, changes to the data will have been retained.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_669_0.png)

Figure 14-17 A larger Form that contains loaded data

You do not have to load the data into the viewing grid when the Form loads. For example, you could add a button to the Form and move the Fill() statement to the button's Click() method. Then, when the Form loads, no data would be visible, but after the user clicks the button, the data fills the table.

## TWO TRUTHS AND A LIE: RETRIEVING DATA FROM AN ACCESS DATABASE IN C#

1. To add a database table to a Windows Forms project, you must add a data source and drag a table onto your form.
2. After you add a database to a Windows Forms project in the IDE, your program can load the database's data into a grid.
3. After you add a database to a Windows Forms project in the IDE, you must view the data in a grid when the main Form loads.

The false statement is 3. You do not have to load the data into the grid viewing the Form when the Form loads. For example, you could add a button to the Form when you click a button.

## USING LINQ QUERIES WITH AN ACCESS DATABASE TABLE

You are not required to use the data grid to view database records. You also are not required to view all the records in the database table or to view all the fields for each record. Instead, you can use a LINQ query to select a collection of data from a table when specific criteria are met. For example, Figure 14-18 shows a `button1_Click()` method that could be used to fill a list box with only the last names of students who have a GPA greater than 3.0. The shaded code in the figure is a copy of the shaded code used with the array in Figure 14-12. Instead of using `Console.WriteLine()` to display students, this method adds them to a `ListBox` named `listBox1`.

```csharp
private void button1_Click(object sender, EventArgs e)
{
    const double CUTOFF = 3.0;
    this.tblStudentsTableAdapter.Fill
    (this.cartmanCollegeDataSet.tblStudents);
    var goodStudents =
    from s in this.cartmanCollegeDataSet.tblStudents
    where s.GradePointAverage > CUTOFF
    select s;
    foreach (var s in goodStudents)
    listBox1.Items.Add(s.LastName);
}
```

Figure 14-18 The `button1_Click()` method that uses a ListBox to display the last names of students with high GPAs

> **NOTE**
> The method in Figure 14-18 is part of the project named StudentsDemo2, which is available on your Student Disk.

> **NOTE**
> In a completed project, you would want to change the `Name` properties of `button1` and `listBox1` to better reflect their purposes. However, this example was created with the fewest possible changes to a project so you could more quickly replicate the results for yourself.

> **NOTE**
> The `from...where...select` combination is a single statement. Conventionally, its parts are written on separate lines for clarity, but that is not required. However, be careful not to use a semicolon until the entire statement is complete.

In the example in Figure 14-18, `goodStudents` is an implicitly typed collection of students with high GPAs. In this case, `goodStudents` is the following type (where `StudentsDemo2` is the name of the current project):

```
System.Data.EnumerableRowCollection<StudentsDemo2.cartmanCollegeDataSet.tblStudentsRow>
```

This means that `goodStudents` is a collection of rows from the `tblStudents` database table. However, it is easier to use `var` and to have the type inferred than to use this lengthy type name.

Assume that you start a C# Windows Forms project and take the following steps:

- Add the CartmanCollege database tblStudents table to the project.
- Delete the automatically added grid from the Form.
- Drag a button onto the Form and change its Text property.
- Drag a ListBox onto the Form.
- Add the button1_Click() method from Figure 14-18.

Figure 14-19 shows the results when you execute the program and click the button. Although 10 student records are stored in the table, the figure lists only the last names of the five students who have GPA values over 3.0. You can confirm that these are the correct students by referring back to the complete listing in Figure 14-6.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_671_0.png)

Figure 14-19 Execution of the program containing the method in Figure 14-18

In the method in Figure 14-18, goodStudents is a collection of student records gathered from the tblStudents table in the CartmanCollege database, as indicated in the from clause. The where clause specifies the condition for selection—a GPA greater than CUTOFF. The select clause indicates what to select—a record. The foreach statement that follows the shaded portion of the method selects each record in the collection, and adds its LastName field to the ListBox.

As an alternative to the code in Figure 14-18, instead of creating a collection of records, you could create a collection of last names. Figure 14-20 shows an example in which only last names are selected to be added to the collection (see the first shaded expression in the figure). That is, in this example goodStudents is a collection of strings, and not a collection of records. When each s is added to the ListBox in the second expression, it is a string that is added. In other words, in this example, you do not write s.LastName because each s is a last name. The results are identical to those shown in Figure 14-19.
