B. First, we need to check the member data SQLInsertOK to make sure that the Web method is executed successfully. If it is, the user-defined method FillCourseListBox() is called to fill all course_ids contained in the returned instance to the listbox control in our client page.

C. A warning message is displayed if any error was encountered during the execution of that Web method.

D. In the FillCourseListBox() method, first a local integer variable index is created, and it works as a loop counter for a For loop to continuously pick up all course_ids from the returned instance and add them into the listbox control.

E. The course listbox control is cleaned up first before any course_id can be added into it. This process is very important in displaying all course_ids, otherwise any new course_id will be attached at the end of the original course_id in this control and the displaying result is messy.

F. A for loop is used to continuously pick up the course_id from the CourseID[] array defined in our base class SQLInsertBase. Note the upper bound and the length of this array. The length or size of this array is 10, but the upper bound of this array is 9 since the index of this array starts from 0, not 1. Therefore the upper bound of this array is equal to the length of this array minus 1. As long as the content of the CourseID[index] is not null, that element or course_id is added to the listbox control by using the Add() method.

The codes for the user-defined FillCourseDataSet() method are shown in Figure 9.66. This coding is identical with that coding in the same method we developed in our Windows-based client project WinClientSQLInsert. You can copy and paste it into our current project.

Let's take a look at the codes in this subroutine to see how they work.

A. A DataTable object is declared at the beginning of this method since we need to use it to perform the data extraction from the returned instance and the data addition to the listbox control later.

B. The listbox control CourseList is first cleaned up to avoid messy displaying of multiple course_ids.

C. The CourseTable object is initialized by adding a new data table named Course and is attached to the DataSet object ds.

```
private void FillCourseDataSet(ref DataSet ds)
{
    DataTable CourseTable = new DataTable();
    CourseList.Items.Clear(); //clean up the course listbox
    CourseTable = ds.Tables["Course"];
    foreach (DataRow CourseRow in CourseTable.Rows)
    {
        CourseList.Items.Add(CourseRow[0].ToString()); //the 1st column is course_id
    }
}
```

Figure 9.66 Codes for the FillCourseDataSet method.