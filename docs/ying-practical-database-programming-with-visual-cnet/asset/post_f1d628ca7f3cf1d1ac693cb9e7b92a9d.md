

SQLSelectRToObjectLINQ.CourseForm
CourseList_SelectedIndexChanged()

```csharp
private void CourseList_SelectedIndexChanged(object sender, EventArgs e)
{
    LogInForm logForm = new LogInForm();
    logForm = logForm.getLogInForm();
    IQueryable<Course> cInfo = from c in logForm.CSE_DEPT.Courses
                               where c.course_id == (string)CourseList.SelectedItem
                               select c;
    foreach (Course c in cInfo)
    {
        txtName.Text = c.course;
        txtSchedule.Text = c.schedule;
        txtClassRoom.Text = c.classroom;
        txtCredits.Text = c.credits.ToString();
        txtEnroll.Text = c.enrollment.ToString();
    }
}
```

Figure 5.154 Coding for the SelectedIndexChanged method.

query from the Course table. Then a similar SQL SELECT statement is executed with the WHERE clause. The query criterion is the course_id selected from the CourseList box.

- C. The foreach loop is utilized to pick up each column from the selected data row c, which is obtained from the info we get from the LINQ query above. Then, assign each column to the associated textbox control in the CourseForm window to display them. Since we are using a typed database, we do not have to indicate each column clearly with the field-string and the column's name as the position of each of them. Instead we can directly use each column name to access each of them. A trick is that the name of the first column on the Course entity class has been changed from **course** to **course1**. Recall that in Chapter 2, the name of this class was **course** in the Course table in our sample database. The reason for this change is that when we built the object-relational model for our sample database in Section 5.19.3.1 to create the Course entity class, there is a duplication between our Course table's name (Course) and the second column's name (course). Note that since SQL Server table and column names aren't case-sensitive, in order to avoid this name duplication, the name of the second column in the Course table has been modified from course to course1 in the entity class (refer to Figure 4.43 in Chapter 4).

Compare the codes in Figures 5.153 and 5.154 with those codes developed in Figures 5.117 and 5.118. It can be found that the codes we developed in this section have been significantly simplified and shortened even though they have the same functionalities. This is evidence of the advantage of using the LINQ to SQL over the traditional database query methods.

The last coding we need to do for this form is the Back button's Click method. As we did before, open this method and enter this Hide(); into this method.

Now we have finished all coding jobs for this form. Let's run the project to test the codes we developed for this form. Click on the Start Debugging button to run the project. Complete the login process and select the Course Information from the SelectionForm to open the CourseForm, which is shown in Figure 5.155.

Keep the default faculty selected and click on the Select button. All courses (course_id) taught by the selected faculty are displayed in the CourseList box. Also the detailed information about the default course_id is displayed in the five textboxes in this form,

![](img/11be9e4dde15044cb2e8250d8afd8922_428_0.png)

Figure 5.155 Running status of the CourseForm.

shown in Figure 5.155. You can try to retrieve and display other faculty's courses by selecting different faculty names from the ComboName combobox with the Select button.

Our joined LINQ to SQL query is very successful! Next let's handle the coding for our last form, StudentForm.

## 5.19.3.6 Query Data Using LINQ to SQL Stored Procedures for Student Form

In this section, we want to show readers how to call stored procedures with LINQ to SQL to perform the data query. The stored procedures discussed here are two procedures developed in Section 5.19.2.7.3, dbo.StudentInfo and dbo.StudentCourseInfo. In order to call these two stored procedures in the LINQ to SQL environment, first we need to add these two procedures into the Object Relational Designer, specifically to the Methods pane.

Open the Object Relational Designer by expanding the folder CSE_DEPT.dbml and double-clicking on the item CSE_DEPT.dbml.layout from the Solution Explorer window. Click on No to the pop-up MessageBox. The opened Object Relational Designer is shown in Figure 5.156.

Right-click on the designer canvas and select the item Show Methods Pane from the pop-up menu to open the Methods pane if it has not yet been opened. We need to create our desired stored procedure by dragging each of them from the Server Explorer window to this Methods pane in this Object Relational Designer since the stored procedure is considered as a method in LINQ to SQL.

Now open Server Explorer window if it has not yet been opened and connect to our sample database CSE_DEPT.mdf if it has not yet been connected. Then expand the folders CSE_DEPT.mdf and Stored Procedures to display all stored procedures we developed for the previous projects. We need to use two stored procedures, StudentInfo and StudentCourseInfo. Just drag each of them from the Server Explorer window and place them in the Methods pane one by one. Your finished Object Relational Designer should match the one shown in Figure 5.156.

![](img/11be9e4dde15044cb2e8250d8afd8922_429_0.png)

Figure 5.156 Finished Object Relational Designer.

Now let's develop the codes for this form. First, we need to add namespace System.Data.Linq to the namespace declaration section in this form. Then open the code window of the StudentForm and enter the codes into the constructor of this form shown in Figure 5.157.

Let's take a look at this piece of code to see how it works.

- A. The namespace System.Data.Linq is added into the namespace declaration section on this form to allow us to use all LINQ-related components defined in that namespace.
- B. Five sample students are added into the ComboName combobox to allow users to select only to query the detailed information for the selected student as the program runs. The first student is selected as the default by setting the SelectedIndex to 0.
- C. Only one method, LINQ to SQL, is used for this query.
- D. This code line is important and it is equivalent to clicking on the Select button to execute its Click method. In this way, the default student's information can be retrieved and displayed in the StudentForm as this form is opened for the first time.

Now let's do the coding for the Select button's Click method. As you know, two queries are performed to two tables in this StudentForm, Student and StudentCourse. Two stored procedures we developed in Section 5.19.2.7.3 have been added into the Methods pane, and they are considered as stored procedures that can be accessed by LINQ to SQL. Thus, as we drag each stored procedure from the Server Explorer window and place it in the Methods pane, the necessary codes that are used to call the stored procedure from LINQ to SQL are generated by the designer.

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Data.Linq;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
namespace SQLSelectRToObjectLINQ
{
    public partial class StudentForm : Form
    {
        public StudentForm()
        {
            InitializeComponent();
            ComboName.Items.Add("Erica Johnson");
            ComboName.Items.Add("Ashly Jade");
            ComboName.Items.Add("John Smith");
            ComboName.Items.Add("Andrew Woods");
            ComboName.Items.Add("Blue Valley");
            ComboName.SelectedIndex = 0;
            ComboName.SelectedValueChanged += new SQL_Method);
            ComboMethod.SelectedIndex = 0;
            cmdSelect_Click(this.cmdSelect, null);
        }
    }
}
```

Figure 5.157 Coding for the constructor of the StudentForm.

Open the Select button's Click method by double-clicking on this button from the design view of the StudentForm window, and then enter the codes shown in Figure 5.158 into this method.

Let's take a close look at this piece of code to see how it works.

- A. An instance of the LogInForm is created, and the getLogInForm() method is called to get the original LogInForm object we created in this project in Section 5.19.3.2, and assign it to this new instance. In this way, we can access and use the global connection object CSE_DEPTDataContext we created in that form.

- B. The user-defined method FindName() is called to find and display a matched student's image in the PhotoBox control in the StudentForm. The returned name of the student's image file is assigned to the local string variable strName. An error message will be displayed if no matched student's info can be found.

- C. The stored procedure StudentInfo() is called to query the detailed information for the selected student. The returned queried collection is assigned to an implicit local variable sinfo. The argument of this stored procedure is the student name stored in the ComboName combobox.

- D. A foreach loop is utilized to pick up each column from the selected data row si, which is obtained from the sinfo we get from the LINQ query above. Then, assign each column to the associated textbox control in the StudentForm window to display them. Since we are using a typed database, we do not have to indicate each column clearly with the field<string> and the table name as the position for each of them. Instead we can directly use each column's name to access each of them.

