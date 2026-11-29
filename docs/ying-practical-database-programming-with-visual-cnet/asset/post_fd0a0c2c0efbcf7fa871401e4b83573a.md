
![](img/11be9e4dde15044cb2e8250d8afd8922_305_0.png)

Figure 5.41 Finished Query Builder.

![](img/11be9e4dde15044cb2e8250d8afd8922_305_1.png)

Figure 5.42 Codes for the cmdPW button method.

on the Password button to open its method, and enter the codes shown in Figure 5.42 into this method.

Let's have a little closer look at this piece of code.

- A. A local string variable passWord is created, and it is used to hold the returned queried single value of the pass_word.
- B. The query method we just built in this section, PassWordQuery(), with a dynamic parameter username that is entered by the user is called to retrieve back the matched pass_word.
- C. If this query found a valid password from the Login table based on the username entered by the user, that password will be returned and displayed in a MessageBox.
- D. If this query cannot find any matched pass_word, a blank string will be returned and assigned to the variable passWord. A MessageBox with a warning message will be displayed if this situation happens.

![](img/11be9e4dde15044cb2e8250d8afd8922_306_0.png)

Figure 5.43 Running status of the LogIn form.

![](img/11be9e4dde15044cb2e8250d8afd8922_306_1.png)

Figure 5.44 Returned password.

```
SelectWizard.LogInForm  v  getLogInForm()  v
public LogInForm getLogInForm()
{
    return this;
}
```

Figure 5.45 Coding for the getLogInForm method.

Now let's run the project to test this query. Click on the Start button to run the project, and your running project should match the one shown in Figure 5.43. Enter a username such as “yibai” to the User Name box and click on the PassWord button. The returned password is displayed in a message box, which is shown in Figure 5.44. Well, it looks like a fun! Does it not?

Now you can remove the temporary PassWord button and its method from this LogIn form if you like since we do not need it any more for this project.

Before we can move to the next section, we need to do one more thing, which is to add an accessing method for the LogInForm to allow other methods in the project to access the LogInForm easily when they need to perform some actions on it. For example, to close the LogInForm from other form windows, you need to call this method to access the LogInForm and call its Close( ) method.

Open the Code Window of the LogInForm and add a new method named getLogInForm( ) with the code shown in Figure 5.45 into the LogInForm class.

When this method is called, a reference, this, is returned to the calling method.

Generally, the reference this represents the current form object.

In the following sections, we will show the readers how to develop more professional data-driven projects by using more controls and methods. We still use the SelectWizard example project and continue with the SelectionForm.

## 5.10 CODING FOR SELECTION FORM

As we discussed in Section 5.8, if the login process is successful, the SelectionForm window should be displayed to allow users to continue to the next step. Figure 5.46 shows an opened SelectionForm window.

All information in the ComboBox control is associated with a form window. Furthermore it is associated with a group of data stored in a data table in the database.

The operation steps for this form are summarized as follows:

- 1. When this form is opened, three pieces of information will be displayed in a ComboBox control to allow users to make a selection to browse the information related to that selection.

- 2. When the user clicks the OK button, the selected form should be displayed to enable the user to browse the related information.

Based on the operation step 1, the codes for displaying three pieces of information should be located in the constructor of the SelectionForm since this constructor should be called first as an instance of the SelectionForm is created.

Open the SelectionForm window and click on the View Code button to open its code window. Enter the following codes, which are shown in Figure 5.47, into the constructor of the SelectionForm.

Let's see how this piece of code works.

- A. Three instances are created first, and each one is associated with a Form class.

- B. The Add() method of the ComboBox class is used to attach all three pieces of information to this ComboBox. The reference this represents the current form object, an instance of the SelectionForm class, and the property SelectedIndex is set to zero to select the first information as the default one.

According to operation step 2 above, when users click on the OK button, the related form selected by the user should be displayed to allow users to browse information from that form. Click the View Designer button to open the graphical user interface of the SelectionForm object. Then double-click on the OK button to open its cmdOK_Click method and enter following codes shown in Figure 5.48 into this method.

Let's see how this piece of code works. The function for this piece of coding is straightforward and easy to be understood, which is explained as follows:

![](img/11be9e4dde15044cb2e8250d8afd8922_307_0.png)

Figure 5.46 Selection Form.

```vb
namespace SelectWizard
{
    public partial class SelectionForm : Form
    {
        FacultyForm facultyForm = new FacultyForm();
        CourseForm courseForm = new CourseForm();
        StudentForm studentForm = new StudentForm();

        public SelectionForm()
        {
            InitializeComponent();
            this.ComboSelection.Items.Add("Faculty Information");
            this.ComboSelection.Items.Add("Course Information");
            this.ComboSelection.Items.Add("Student Information");
            this.ComboSelection.SelectedIndex = 0;
        }
    }
}
```

Figure 5.47 Coding for the Selection Form.

```vb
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

Figure 5.48 Coding for the OK button Click method.

- A. Open the FacultyForm window if the user selected Faculty Information.
- B. Open the StudentForm window if the user selected Student Information.
- C. Open the CourseForm window if the user selected Course Information.
- D. An error message is displayed if no information is selected.

The last coding for this form is the Exit button. Open the graphical user interface of the SelectionForm, double-click on the Exit button to open its cmdExit_Click() method. Enter the codes into this method as shown in Figure 5.49.

This piece of code looks a little complicated. Let's see how it works.

- A. First of all, we must create a new instance of the LogInForm class since we need to close all opened forms if they are still open before we can exit this project. The point to be noted is that this instance is not one we created and applied in our LogInForm window, but it is a new instance and has no relationship with the one we used before in the LogInForm.

```vb
private void cmdExit_Click(object sender, EventArgs e)
{
    LogInForm logInForm = new LogInForm();
    logInForm = logInForm.getLogInForm();
    logInForm.Close();
    courseForm.Close();
    FacultyForm.Close();
    StudentForm.Close();
    Application.Exit();
}
```

Figure 5.49 Coding for the Exit button Click method.

- B. In order to access and use our original LogInForm object, we need to call the getLogInForm() method we built in the LogInForm class in the last section, and assign this returned object to our new instance. In this way, we make our new created instance of the LogInForm have the same reference as the original instance of the LogInForm had. Now we can use this instance to access any method attached to the original LogInForm object.

- C. To close the LogInForm window, the Close() method is called.

- D. Similarly, the Close() methods attached to other classes, such as FacultyForm, CourseForm, and StudentForm, are executed to close the associated form object. The point is that you do not need to create any new instance for each of those classes since those instances are created in this SelectionForm as the class variables or called fields in Visual C# 2008.

- E. Finally the system method Exit() is called to terminate the whole project.

Suppose the user selected the first information—Faculty Information. A Faculty form window will be displayed, and it is supposed to be connected to a Faculty data table in the database. If the user selected a faculty name from the ComboBox control and clicked the Select button on that form (refer to Figure 5.21), all information related to that faculty should be displayed on that form, exactly on five labels and a picturebox.

Now let's first see how to perform the data binding and bind controls on the Faculty form to the associated columns in the database.

> One of important issues in Object-Oriented Programming is how to access an instance of a class, which has been previously created and used by some other files or classes, by any other class or object. A good solution is to set up a common reference or point inside the class that will be instantiated and used in multiple times later in the project. A retrieving or get method is created in that class, too. By using this get method, any other class or object can access this instance.

## 5.11 BIND DATA TO ASSOCIATED CONTROLS IN FACULTY FORM

Open the Faculty form window from the Solution Explorer window and perform the following data bindings:
