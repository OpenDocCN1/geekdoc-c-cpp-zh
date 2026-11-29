
![](img/11be9e4dde15044cb2e8250d8afd8922_420_0.png)

Figure 5.148 Running status of the LogInForm.

- **B.** All other forms are closed by executing the Close() method, and the project is exited by executing the Application.Exit() method.

Now let's run the project to test the codes we did for the two forms, LogInForm and SelectionForm. Make sure that you have commented out the testing code: MessageBox.Show("The Login is successful!") since we do not need it if the project runs in the normal conditions. Click on the Start Debugging button to run the project and the LogInForm is displayed first, as shown in Figure 5.148a.

Enter a valid username and a password, such as **jhenry** and **test** into the UserName and PassWord boxes; click on the LogIn button. A successful login message is displayed, which is shown in Figure 5.148b. Click on the OK button and our next form, SelectionForm, is displayed. Our login process is successful! Click on the Exit button on the SelectionForm to exit the project. Of course, you can test the login process by entering some incorrect username or password, and you will see what happens.

Next let's take care of the coding for the Faculty form.

## 5.19.3.4 Query Data Using LINQ to SQL for Faculty Form

We want to use two methods to perform the data query using the LINQ to SQL in this form. The first method is a general LINQ to SQL method, as we did for the LogInForm. However, the second method is to query a single record from the Faculty table.

Open the code window of the FacultyForm and add the System.Data.Linq namespace to the namespace declaration section of this form. Then enter the codes shown in Figure 5.149 into a constructor of this form to perform the initialization jobs for this form.

Let's have a look at this piece of code to see how it works.

- **A.** The namespace System.Data.Linq is added into the namespace declaration section on this form to allow us to use all LINQ-related components defined in that namespace.

- **B.** This coding line is equivalent to clicking on the Select button and executing its Click method. The purpose of this line is to execute a query for the default faculty and display the queried result in the FacultyForm when this form is opened the first time. Anyway, we try to avoid a blank FacultyForm when it is opened the first time by calling this method.

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Data.Linq;
using System.Data.Linq.Mapping;
using System.Linq;
using System.Text;
using System.Windows.Forms;
namespace SQLSelectRDTObjLTLINQ
{
    public partial class FacultyForm : Form
    {
        public FacultyForm()
        {
            InitializeComponent();
            ComboName.Items.Add("Ying Bai");
            ComboName.Items.Add("Satch Bixler");
            ComboName.Items.Add("Black Anderson");
            ComboName.Items.Add("Steve Johnson");
            ComboName.Items.Add("Jenny King");
            ComboName.Items.Add("Larry Mathews");
            ComboName.Items.Add("Debby Angles");
            ComboName.Items.Add("Jeff Henry");
            ComboName.SelectedIndex = 0;
            RadioCombo.Check(this, new RadioButton[] {
            RadioButton1, RadioButton2, RadioButton3, null});
            ComboMethod.Items.Add("LINQ to SQL");
            ComboMethod.Items.Add("LINQ - Single Record");
            this.ComboMethod.SelectedIndex = 0;
        }
    }
}
```

Figure 5.149 Coding for the constructor of the FacultyForm.

- C. Two query methods are added into the ComboMethod combobox and the first method is selected at the default method.

The next coding is for the Select button's Click method. When the user clicks on this button as the project runs, all faculty information, including the faculty title, office, phone, graduated college, and email, will be queried and displayed in related labels with the faculty photo. We can use codes similar to those for the LoginForm to perform the query in this form; however, before we can do that, we have to indicate that a potential bug exists in the LINQ, especially in the Object Relational Mapping (ORM) engine. As you know, in this query we use the faculty_name as the query criterion and the data type of this column is text (refer to Chapter 2 for Faculty table in our sample database CSE_DEPT.mdf). The bug is that the LINQ cannot convert this text data type to a data type that is compatible to the entity class. You would encounter an unhandled exception (SQL Server does not handle comparison of NText, Text, Xml, or Image data types) if you develop a similar query as we did for the LoginForm to perform a query to the Faculty table. The reason this query works for the Login table is that the data type of the user_name used as the query criterion is NVARCHAR(50), and this data type is recognized and converted to the data type that is compatible with the entity class.

To solve this bug, we need to perform the following two operations:

```
private void cmdSelect_Click(object sender, EventArgs e)
{
    LoginForm logonForm = new LoginForm();
    logForm = logon.getLoginForm();
    string strName = ShowFaculty(ComboBoxName.Text);
    if (strName == " No Match")
    {
        MessageBox.Show("No faculty matched Faculty Image found!");
    }
    else
    {
        ComboBoxName.Text = ""; LINQ to SQL Method");
        if (ComboBoxName.Text == "")
        {
            var f_info = from f in logonForm.cse_dept.Faculties
                         where f.faculty_name == ComboBoxName.Text
                         select f;
            foreach (var f in f_info)
            {
                TitleLabel.Text = f.title;
                OfficeLabel.Text = f.office;
                PhoneLabel.Text = f.phone;
                CollegeLabel.Text = f.college;
                EmailLabel.Text = f.email;
            }
        }
        else
        {
            Faculty faculty = logonForm.cse_dept.Faculties.Single(f1 => f1.faculty_name == ComboBoxName.Text);
            TitleLabel.Text = faculty.title;
            OfficeLabel.Text = faculty.office;
            PhoneLabel.Text = faculty.phone;
            CollegeLabel.Text = faculty.college;
            EmailLabel.Text = faculty.email;
        }
        logonForm.Close();
    }
}
```

Figure 5.150 Coding for the constructor of the FacultyForm.

- 1. Change the data type for the column faculty_name in the Faculty table from the *text* to NVARCHAR(50). To do that, open the Faculty table from our sample database CSE_DEPT using Microsoft SQL Server Management Studio Express and perform this data type change. Do not forget to save this change when it is done.

- 2. Open the Design File CSE_DEPT.designer.cs located under the folder CSE_DEPT.dbmll in the Solution Explorer window by double-clicking on this file. Then scroll down until you find the line: [Column(Storage = " faculty.name.....")]. Change the data type from DbType = "text" to DbType = "NVarchar(50)".

Now open the Select button's Click method by double-clicking on this button from the design view of the FacultyForm, and enter the code shown in Figure 5.150 into this method.

Let's take a closer look at this piece of code to see how it works.

- A. An instance of the LoginForm is created and the getLoginForm() method is called to get the original LoginForm object we created in this project in Section 5.19.3.2, and assign it to this new instance. In this way, we can access and use the global connection object CSE_DEPTDataContext we created in that for.

- B. The user-defined method ShowFaculty() is executed to find and display the selected faculty's image. An error message will be displayed if this search has failed.

- C. If the user selected the first method, LINQ to SQL method, a standard LINQ query structure is adopted with an implicit typed local variable f_info with a data type var. The Visual C# 2008 can automatically convert this var to any suitable data type; in this case, it is a collection. An iteration variable fi is used to iterate over the result of this query from the Faculty table. Then a similar SQL SELECT statement is executed with the WHERE clause.

- D. The foreach loop is utilized to pick up each column from the selected data row f, which is obtained from the f_info we get from the LINQ query. Then, assign each column to the associated label control in the FacultyForm window to display them. Since we are using a typed database, we do not have to indicate each column clearly with the field<string> and the column's name as the position for each of them. Instead we can directly use each column name to access each of them.

- E. If the user selected the LINQ-Single Record method, a single LINQ query method is adopted and executed by calling the Single() method. The implicit variable fi is an IQueryable<Faculty> variable, and the queried result is assigned to the faculty that is a typed Faculty variable. Each column of the returned data is then assigned to the associated label in the FacultyForm to display each of them one by one.

- F. Finally the newly created instance logForm is closed. The point is that this object has nothing to do with the original object we created in Section 5.19.3.2.

While it looks like quite simple for this piece of code, it is indeed much simpler and shorter than those codes we did for the same method using the regular SQL Server database queries. No Connection string, Command object, Connection object, or even DataAdapter and DataReader used for this query. That is the reason the LINQ to SQL is implemented more often to replace the old-style SQL Server queries.

The coding for the user-defined method ShowFaculty() is identical with what we did for the same method in the project AccessSelectRTOObject. Refer to Figure 5.87 for the detailed codes of this method. You can copy the codes from that method and paste them into this FacultyForm code window.

The code for the Back button Click method is easy. Just put the code line this.Hide(); into this method.

Before you can test this coding, do not forget to copy all faculty image files from the folder Images located at the accompanying ftp site (see Chapter 1) and paste them to any folder on your computer. In order to avoid providing the full name for these image files, it is recommended that you paste these image files into the folder in which your project executable file is located. In this application, this folder is C:\Book 6\Chapter 5\SQLSelectRTOObjectLINQ\bin\Debug.

Now let's run the project to test our coding for this form. Click on the Start Debugging button (or F5 key) to run the project. Enter the suitable username and password, such as jenny and test AND CLICK on Faculty Information from the Selection form to open the Faculty window, which is shown in Figure 5.151. The information about default faculty has been queried and displayed in five labels and PhotoBox. You can try to perform this query using the second method, LINQ-Single Record, with the different faculty members. A sample of queried faculty information for the faculty member Jenny King is shown in Figure 5.151.

Our coding for the LINQ to SQL is successful. Click on the Back button to close this form and on the Exit button to exit the project.

Next let's take care of the coding for the CourseForm window.
