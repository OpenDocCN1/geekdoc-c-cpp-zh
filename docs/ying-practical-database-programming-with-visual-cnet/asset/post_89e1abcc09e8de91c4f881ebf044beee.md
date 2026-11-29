
![](img/11be9e4dde15044cb2e8250d8afd8922_341_0.png)

Figure 5.77 Running status of the project.

![](img/11be9e4dde15044cb2e8250d8afd8922_341_1.png)

Figure 5.78 Coding of the fields variables.

## 5.18.2 Coding for Selection Form

The coding is very similar to those we did for the SelectionForm in the project SelectWizard. The coding can be divided into three parts:

- 1. Coding for the constructor of the Selection class and the coding to create some fields variables
- 2. Coding for the OK button's Click method
- 3. Coding for the Exit button's Click method

Let's start with the first coding. Open the code window of the SelectionForm, and enter the codes shown in Figure 5.78 into the field section to create some fields variables.

Then enter the codes shown in Figure 5.79 into the constructor of the SelectionForm class as the initialization codes. The coding in this part is straightforward. First, we create some class-level variables, or fields variables, for the three form window classes. Second, we add three pieces of information related to the CSE DEPT using the Add() method to the ComboBox in the SelectionForm window to allow users to select one of them to perform the data query.

The coding for the second step is for the OK button's Click method. Open this method by double-clicking on the OK button from the SelectionForm window, and enter the codes shown in Figure 5.80 into this method.

```
public SelectionForm()
{
    InitializeComponent();
    this.ComboSelection.Items.Add("Faculty Information");
    this.ComboSelection.Items.Add("Course Information");
    this.ComboSelection.Items.Add("Student Information");
    this.ComboSelection.SelectedIndex = 0;
}
```

Figure 5.79 Coding for the constructor of the SelectionForm class.

```
private void cmdOK_Click(object sender, EventArgs e)
{
    if (this.ComboSelection.Text == "Faculty Information")
        facultyForm.Show();
    else if (this.ComboSelection.Text == "Course Information")
        courseForm.Show();
    else if (this.ComboSelection.Text == "Student Information")
        studentForm.Show();
    else
        MessageBox.Show("Invalid Selection!");
}
```

Figure 5.80 Coding for the constructor of the SelectionForm class.

```
A private void cmdExit_Click(object sender, EventArgs e)
B {
C     LogInForm logForm = new LogInForm();
D     logForm = logForm.getLogInForm();
     if (logForm.accConnection.State == ConnectionState.Open)
         logForm.accConnection.Close();
     logForm.Close();
     facultyForm.Close();
     courseForm.Close();
     studentForm.Close();
     Application.Exit();
}
```

Figure 5.81 Coding for the cmdExit button's Click method.

Finally, we come to the coding for the third step, coding for the Exit button's Click method. Open the Exit button's Click method and enter the codes into this method shown in Figure 5.81.

Let's see how this piece of code works.

- A. Since the Connection instance accConnection is created in the LogIn form window with the Public accessing mode, we need first to create a new instance of the LoginForm class. Then we can call the getLoginForm() method to obtain the original LogInForm instance and assign it to the new created LogInForm instance. In this way, we get the original LogInForm instance and can access any component located in that instance.
- B. Next we need to check whether a valid database is still connected to our project, in other words, a connection between our project and our database is still open or active. If it is, the Close() method is called to close this connection.
- C. The Close() method is executed to close all opened form windows.
- D. Finally, the project is exited by calling a system method Application.Exit().

Now we can move on to the next form, the Faculty form.

## 5.18.3 Query Data Using Runtime Objects for Faculty Form

Three data query methods will be used for the data query in this form: DataAdapter, DataReader, and LINQ method.

Because we need to use the OleDb data provider to perform the data query in this form, first we need to add one more namespace, System.Data.OleDb, into the namespace section of the code window of this form. Open the code window and add

```
using System.Data.OleDb;
```

to the namespace part of this form.

Next we need to create a class-level label array, FacultyLabel(7), to save seven columns in the Faculty data table. We need this array for the retrieving and assigning columns to the associated label controls on the FacultyForm window as the project runs.

Now we need to do the coding for the constructor of the Faculty Form as it performs some initialization tasks. Enter the codes into the constructor, and your finished coding should match that shown in Figure 5.82.

Let's see how this piece of code works.

![](img/11be9e4dde15044cb2e8250d8afd8922_343_0.png)

Figure 5.82 Coding for the constructor of the FacultyForm.

- A. In order to hold the retrieved columns from the Faculty table temporarily, an object array is created as a class-level label array. Since the array index is zero based and there are seven columns in our faculty data table, the array size is selected as seven. A little trick for the size of this array is that the first index of this array is 0, not 1. So we have seven label objects defined with an index starting from 0 to 6.
- B. Eight faculty names are added into the Faculty Name combobox to allow the user to make selections as the project runs. Resetting the SelectedIndex property to 0 means that the first faculty name from the combobox has been chosen as the default one.
- C. This line is used to call and execute the Click method of the Select button. When you run the project and open the Faculty form for the first time, no faculty should have been selected, and therefore no any faculty information is retrieved and displayed in the five labels. In order to avoid this, we try to call the Click method to select the default faculty and retrieve the related information from the database and display it in the Faculty form. This call is equivalent to clicking on the Select button from the Faculty form. It sounds good, but you may encounter an error when you add this line into this constructor. Do not worry about this and this error will be corrected when we perform the coding for the Select button's Click method later.
- D. Three query methods are added into the ComboMethod combobox to enable the user to choose one of them to perform the data query. The DataAdapter method is selected as the default one.

Now let's do the coding for the Select button's Click method. As the project runs, the user can choose one method from the ComboMethod combobox to perform the data query job. Then the user needs to click on the Select button to begin the data query.

Open the form window of the FacultyForm and double-click on the Select button to open the cmdSelect click method. Enter the codes shown in Figure 5.83 into this method.

Let's see how this piece of code works.

- A. The query string is created first, and this string is composed of two substrings.
- B. The necessary data objects to be used in this method are declared here. The objects accDataTable and FacultyDataAdapter are used for the first, and the third method—DataAdapter and LINQ—and accDataReader is used for the second method. The object accCommand will be used for all methods. The DataSet is used to query data using the LINQ to DataSet method since there is no direct way to connect LINQ to the Microsoft Access database. The new instance of the LogInForm is used to access to get the original LogInForm object we created in the LogInForm window since we declared the Connection object in that form and we need to use that connection in this form.
- C. The Command instance is initialized with the Connection object that is created in the LogInForm, the Command type, and the query string. The Add() method is used to add the content of the Faculty Name combobox control, which is a dynamic parameter and entered by the user as the project runs, to the Parameters collection that is a property of the Command object. In this way, we completed the building of the Command object with our desired data query statement. One point one needs to note is that the first argument of this Add() method must be identical to the dynamic parameter we defined in the WHERE clause in the query string cmdString.
- D. A user-defined method ShowFaculty() is executed to display the selected faculty photo in the PhotoBox control on the Faculty form window. The argument is the faculty name. An error message will be displayed if this method has failed.
