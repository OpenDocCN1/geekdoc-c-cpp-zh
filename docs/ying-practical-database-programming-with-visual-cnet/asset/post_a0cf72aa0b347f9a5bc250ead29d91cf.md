
```
SQLInsertRToObject.FacultyForm
namespace SQLInsertRToObject
{
    public partial class FacultyForm : Form
    {
        private Label[] FacultyLabel = new Label[7];
        InsertFacultyForm InsertFaculty = new InsertFacultyForm();
        ......
    }
    private void cmdInsert_Click(object sender, EventArgs e)
    {
        InsertFaculty.Show();
    }
    private void cmdBack_Click(object sender, EventArgs e)
    {
        InsertFaculty.Close();
        this.Hide();
    }
}
```

Figure 6.51 Added codes to the Faculty Form window.

![](img/11be9e4dde15044cb2e8250d8afd8922_528_0.png)

Figure 6.52 Running status of the Insert Faculty Form window.

display the Insert Faculty Form window. Finally double-click on the Back button on the Faculty Form window to open its Click method and add the code shown in step C in Figure 6.51 with that method. The codes we developed in the previous section have been indicated with shading.

Now we are ready to run our project to test the data insertion function. Start the project by clicking on the Start Debugging button, and enter the correct username and password to the LogIn form, and then select the Faculty Information from the Selection Form window to open the Faculty Form. Click on the Insert button from the Faculty Form to open the Insert Faculty Form window, which is shown in Figure 6.52.

Enter the following information to the associated textbox as the new information for a new faculty:

- P99875 Faculty ID textbox
- Peter Jones Faculty Name textbox
- Professor Title textbox
- MTC-225 Office textbox
- 750-330-5587 Phone textbox
- University of Chicago College textbox
- pjones@college.edu Email textbox

Keep the Faculty Photo checkbox unchecked, and your finished information should match Figure 6.52.

Click on the Insert button to insert this new record into the Faculty data table in the database. Immediately all textboxes, except the Faculty ID, become empty and the Insert button is disabled. Click on the Back button to return to the Faculty Form window, and then click on the Back and Exit buttons for the Faculty and the Selection forms to terminate the project. Our data insertion is successful!

Wait a moment. How do you know this data insertion is successful? We should find a way to confirm this. Well, an easy way is that the new inserted data should be able to be read back from the database and can be displayed if this insertion is successful. We have a very good candidate form to perform this data validation, the Faculty Form, because we already developed the codes for this form to perform the data query. Now let's add some codes to this Faculty Form to perform our data validation job for this new inserted data.

## 6.6.5 Validate Data After Data Insertion

To validate the new inserted faculty record, the Faculty Form window is used. The function of this validation is to read back the new inserted faculty record from the database and display it on the Faculty Form to confirm that the data insertion is successful. We need to use the codes we developed for the Select button's Click method in Chapter 5 to perform this data query.

To use the Select button and its Click method in the Faculty Form window to confirm our data insertion, we need to perform the following modifications to both the Insert Faculty Form and the Faculty Form code windows. First, let's do the coding modifications for the Faculty Form code window:

1. Modify the codes inside the constructor of the Faculty Form to retrieve the current faculty members from the Faculty table in the database. This can be realized by adding a new user-defined method UpdateFaculty().

2. Modify the codes inside the Insert button's Click method by adding an instruction to set up an instance of the FacultyForm class in the InsertFacultyForm window. The reason for that is because we need to use some object and method located in the FacultyForm window from the InsertFacultyForm, such as the ComboName and the UpdateFaculty(), to update the faculty members stored in the ComboName box in the FacultyForm window. By setting up this instance, we can easily call and use the FacultyForm from the InsertFacultyForm object.

3. Modify the codes inside the FindName() method to check and display the photo of the new inserted faculty. A default photo will be displayed if no photo is used with that faculty insertion.

Now let's begin to do these modifications for the FacultyForm window.

### 6.6.5.1 Modifications to Faculty Form Window

Open the constructor in the Faculty Form window and perform the modifications shown in Figure 6.53.

Let's take a look at this piece of code to see how it works.

- A. Remove eight Add() methods from the ComboName object, which have been highlighted in gray. Recall that we always load these eight faculty members and add them into the ComboName box using this Add() method in the previous projects we built in the last chapter. The reason for that is because in those projects, we only need to perform the data retrieving operations without changing the data in our database, and we assume that the faculty members stored in the Faculty table are identical with those we added into the ComboName box. However, the situation is changed in this project since we need to insert some new faculty members into our database. Therefore we need to pick up and display the updated or the current faculty members each time when the FacultyForm window is opened.

- B. Add a new user-defined method, UpdateFaculty(), to this constructor to pick up and display the updated faculty members in the ComboName box. The new added method has been highlighted in bold. The detailed codes for this method are shown in Figure 6.54. Note that the accessing mode for this method is Public since we need to call this method from the Insert Faculty window later. Therefore, we need to allow this method to be accessed globally.

The rest of codes in this method are unchanged. The detailed codes for the UpdateFaculty() method are shown in Figure 6.54.

![](img/11be9e4dde15044cb2e8250d8afd8922_530_0.png)

Figure 6.53 Modifications to the constructor of the FacultyForm class.

![](img/11be9e4dde15044cb2e8250d8afd8922_531_0.png)

Figure 6.54 Detailed codes for the UpdateFaculty() method.

![](img/11be9e4dde15044cb2e8250d8afd8922_531_1.png)

Figure 6.55 Modifications to the Insert button's Click method.

Let's take a look at this piece of code to see how it works.

- A. A new instance of the LogIn Form class, logForm, is created since we need to use the Connection object created in that LogIn Form object.

- B. The method getLogInForm() that is defined inside the LogIn Form class is called to get the current instance of that class and assigned to the new instance we just created because we do not want to use any new instance for the LogIn Form class.

- C. A new instance of the Command class is created with two arguments: query string and Connection object. The ExecuteReader() method of the Command class is called to perform a read-only operation to retrieve the faculty names for all faculty members in the Faculty table, and assign them to the DataReader.

- D. A while loop is executed to serially read out all returned faculty names and add them to the ComboName box.

In this way, we can load and update the contents of the ComboName box by retrieving all current faculty names from the Faculty table.

Now let's modify the codes inside the Insert button's Click method by adding an instruction to set up an instance of the FacultyForm class in the InsertFacultyForm window. Figure 6.55 shows this added instruction that is highlighted with the bold word.

As we mentioned, we need to update the faculty members stored in the ComboName box in the Faculty Form window from the Insert Faculty window after a new Faculty has been inserted to our database. Therefore, we need to access the Faculty Form window to perform this updating from the Insert Faculty window. In order to do that, we need to set up an instance of the Faculty Form class to the Insert Faculty Form window before we can call and run the Insert Faculty window by using a new method setFacultyForm(), which will be developed later in the Insert Faculty Form window. Because
