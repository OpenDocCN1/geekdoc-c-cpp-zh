
```csharp
private void cmdInsert_Click(object sender, EventArgs e)
{
    int rec = 0, intInsert = 0;
    CSE_DEPTDataSet.FacultyRow newFacultyRow;
    CreateFacultyCollection();
    check = CheckFacultyCollection();
    if (check == 0)
    {
        MessageBox.Show("OK. No problem and no Text Box is empty...");
        if ((chkPhoto.Checked == true && (txtPhotoName.Text == "" || btnPhotoLocation.Text == ""))
            || (chkResume.Checked == true && (txtResumeName.Text == "")))
        {
            if (comboMethod.Text == "TableAdapter Insert")
            intInsert = TableAdapter1.InsertFaculty(txtID.Text, txtName.Text, txtOffice.Text,
                txtPhone.Text, txtCollege.Text, txtTitle.Text, txtEMail.Text);
            else // TableAdapter's method is selected...
            newFacultyRow = this.CSE_DEPTDataSet.Faculty.NewFacultyRow();
            InsertFacultyRow(ref newFacultyRow);
            CSE_DEPTDataSet.Faculty.Rows.Add(newFacultyRow);
            intInsert = TableAdapter1.Update(CSE_DEPTDataSet.Faculty);
        }
        if (intInsert == 0) // data insertion is successful
        {
            cmdCancel.PerformClick(); // clean up all faculty information
            cmdInsert.Enabled = false; // disable the Insert button
        }
        else
        {
            MessageBox.Show("The data insertion is failed.");
            cmdInsert.Enabled = true;
        }
    }
    RemoveFacultyCollection();
}
```

Figure 6.13 Coding for the second data insertion method.

- B. Next, we need to create a new object of the NewFacultyRow class.
- C. A user-defined method InsertFacultyRow() is called to add all pieces of faculty information about the new inserting faculty, which is stored in seven textboxes, into this new created DataRow object. The coding and the functionality of this user-defined method are explained below. The method returns a completed DataRow that contains all seven pieces of faculty information about the new record. Note that a reference parameter, ref newFacultyRow, is passed into the method, which means that the address (not the value) of the object newFacultyRow is passed into the method, and any modification to this object is permanent. We just need this permanent property to keep our returned newFacultyRow object updated.
- D. The completed DataRow is added into the Faculty table in our DataSet object. Note that adding a new record into a data table in the DataSet has nothing to do with adding a new record into a data table in the database. The data tables in the DataSet are only mappings of those real data tables in the database. To add this new record into the database, one needs to perform the next step.
- E. The TableAdapter's method Update() is executed to have this new record added into the real database. As we mentioned before, you can control the amount of data to be added into the database by passing the different arguments. Here we only want to add one new

```csharp
private void InsertFacultyRow(ref CSE_DEPTDataSet.FacultyRow facultyRow)
{
    facultyRow.faculty_ID = txtID.Text;
    facultyRow.faculty_name = txtName.Text;
    facultyRow.Office = txtOffice.Text;
    facultyRow.phone = txtPhone.Text;
    facultyRow.title = txtTitle.Text;
    facultyRow.Row_title = txtTitle.Text;
    facultyRow.email = txtEmail.Text;
}
```

Figure 6.14 Coding for the user-defined InsertFacultyRow() method.

record into the Faculty table, so a data table is passed as the argument. This Update() method supposed to return an integer value to indicate whether this update is successful or not. The value of this returned integer is equal to the number of rows that has been successfully added into the database. A returned value of zero means that this update has failed since no new row has been added to the database.

Now let's develop the coding for the user-defined method InsertFacultyRow(). Open code window and enter the code shown in Figure 6.14 into this method.

The functionality of this piece of coding is straightforward and easy to understand. Seven pieces of new faculty information stored in the associated textboxes is added into the new DataRow object, actually added into a new row of the faculty table in the DataSet. Since the argument facultyRow is passed into this method using a reference value, any modification to this object facultyRow is permanent, which means that this modification can be returned to the calling method and kept valid until the project is terminated or exited.

At this point, we completed the coding for our data insertion by using two methods. Now let's test our coding by running our project. You have two methods to test the project. One method is to run the project in a formal way, which means that you run the project starting from the LogIn form, Selection form, and then the Faculty form. Then you can click on the Insert button in the Faculty form to open the Insert Faculty form window to test the data insertion. The second method, which is more flexible, is to directly start from the Insert Faculty form. To run the project with the first method, you need to add some codes and methods into the Faculty Form window.

Perform the following operations to finish adding these codes:

- 1. Create a class-level or fields-level object of the Insert Faculty Form class since we need to open the Insert Faculty Form window by calling this object as the users click on the Insert button from the Faculty Form window. Refer to step A in Figure 6.15 to create this object.
- 2. Calling the object created in step 1 from the Insert button Click method in the Faculty Form directs the program to open the Insert Faculty Form window as the Insert button is clicked. To do that, go to the Faculty Form window and open the Insert button Click method by double-clicking on the Insert button. Enter the codes shown in step B in Figure 6.15 into this method.
- 3. You need to close the Insert Faculty Form window when the Faculty Form window is terminated. Add one instruction into the Back button's Click method in the Faculty Form window, which is shown in step C in Figure 6.15.

![](img/11be9e4dde15044cb2e8250d8afd8922_487_0.png)

Figure 6.15 Added coding for the Faculty Form.

To run the project by the second method, one must modify the startup object from inside the Main() method of this project. Open the Main() method by double-clicking on the Program.cs file from the Solution Explorer window. Change the third instruction from Application.Run(new LogInForm()); to Application.Run(new InsertFacultyForm());

Now you can run the project by either method. However, we still prefer to run it by the first method. Recover the startup object to LogInForm in the Main() method, and then click on the Start Debugging button to run the project. Enter the correct username and password to the LogIn form, and select the Faculty Information from the Selection Form window. Click on the Insert button from the opened Faculty Form window to open the Insert Faculty Form window, which is shown in Figure 6.16.

Now let's test the first method, TableAdapter.Insert(), to add a new faculty record into the database. Keep the default value in the combobox unchanged. Enter the information for this new faculty member into the associated textbox, such as the txtID, txtName, txtOffice, txtPhone, txtCollege, txtTitle, and txtEmail. After all seven pieces of new information have been entered into all associated textboxes, click on the Insert button to execute this data insertion using the first method. If this insertion is successful, a successful message box with a message: “OK, No problem and no TextBox is empty ...” will be displayed, and the contents of all textboxes are cleaned up. The Insert button is disabled to avoid the same data being added into the database more than one time (you can delete that successful message if you want to speed up the project).

Click on the Back-Back-Exit buttons for Insert Faculty Form, Faculty Form, and Selection windows to terminate the project. To confirm this data insertion, we can open the database to check whether this new record has been added into the Faculty table. To do that, go to the Debug folder of the current project, in our case, it is C:\Chapter6\InsertWizard Solution\InsertWizard Project\bin\Debug, and double-click on the embedded database CSE_DEPT.accdb to open it. Then open the Faculty table by double-clicking on it, too. The opened Faculty table is shown in Figure 6.17.
