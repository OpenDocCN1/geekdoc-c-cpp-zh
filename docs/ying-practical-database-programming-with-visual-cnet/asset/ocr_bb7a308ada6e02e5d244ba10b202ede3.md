```
private void cmdInsert_Click(object sender, EventArgs e)
{
    int rec = 0, intInsert = 0;
    CSE_DEPTDataSet.FacultyRow newFacultyRow;
    CreateFacultyCollection();
    check = CheckFacultyCollection();
    if (check == 0)
    {
        MessageBox.Show("OK. No problem and no Text Box is empty...}");
        if ((chkPhoto.Checked == true && (txtPhotoName.Text == "" || btlPhotoLocation.Text == ""))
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

B. Next, we need to create a new object of the NewFacultyRow class.

C. A user-defined method InsertFacultyRow() is called to add all pieces of faculty information about the new inserting faculty, which is stored in seven textboxes, into this new created DataRow object. The coding and the functionality of this user-defined method are explained below. The method returns a completed DataRow that contains all seven pieces of faculty information about the new record. Note that a reference parameter, ref newFacultyRow, is passed into the method, which means that the address (not the value) of the object newFacultyRow is passed into the method, and any modification to this object is permanent. We just need this permanent property to keep our returned newFacultyRow object updated.

D. The completed DataRow is added into the Faculty table in our DataSet object. Note that adding a new record into a data table in the DataSet has nothing to do with adding a new record into a data table in the database. The data tables in the DataSet are only mappings of those real data tables in the database. To add this new record into the database, one needs to perform the next step.

E. The TableAdapter's method Update() is executed to have this new record added into the real database. As we mentioned before, you can control the amount of data to be added into the database by passing the different arguments. Here we only want to add one new