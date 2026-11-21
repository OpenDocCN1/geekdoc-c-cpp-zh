# Using LINQ Queries with an Access Database Table

Consider this code:

```
var emps =
    from e in this.abcDataSet.tblEmployees
    where e.YearsOnJob < 10
    select e.IDNumber;
```

+   1. emps is an implicitly typed collection of ID numbers.
+   2. emps is a collection of rows from tblEmployees in the abcDataSet.
+   3. The only data added to emps comes from records in which YearsOnJob is less than 10.

The False statement is #2. In this code, emps is a collection of fields (IdNumber,s). Most likely, this means it is a collection of strings or integers—it depends on how IdNumber has been defined in the tblEmployees table.

# Using LINQ Operators to Sort and Group Data

You can use the orderby operator to sort a collection of data based on a field or fields. For example, the method in Figure 15-25 produces the output in Figure 15-26. The shaded statement causes the list of students to be ordered by GPA.

```
private void showButton_Click(object sender, EventArgs e)
{
    outputListBox.Items.Add("GPA    LastName");
    var students =
        from s in this.cartmanCollegeDataSet.tblStudents
        orderby s.GradePointAverage
        select s;
    foreach (var s in students)
        outputListBox.Items.Add("" + s.GradePointAverage + " " +
                                s.LastName);
}
```

Figure 15-25 Method that uses orderby