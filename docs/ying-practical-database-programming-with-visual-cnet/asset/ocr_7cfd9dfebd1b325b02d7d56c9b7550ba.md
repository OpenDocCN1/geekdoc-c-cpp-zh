```
InsertWizard_Project.InsertFacultyForm
chkPhoto_CheckedChanged()

private void chkPhoto_CheckedChanged(object sender, EventArgs e)
{
    if (chkPhoto.Checked == true)
    {
        txtPhotoName.Enabled = true;
        txtPhotoLocation.Enabled = true;
        txtPhotoName.Focus();
    }
    else
    {
        txtPhotoName.Enabled = false;
        txtPhotoLocation.Enabled = false;
    }
}
```

Figure 6.7 Coding for the chkPhoto_CheckedChanged() method.

Key as the identifier. The check variable is increased by 1 if an empty textbox is detected.

D. Finally the checking status variable check is returned to the calling method.

To remove all textboxes from the collection, the RemoveFacultyCollection() method should be called, and the coding for this subroutine is shown in Figure 6.6.

The Key parameter of each textbox is used as the identifier for each textbox, and the Remove() method is called to remove all textboxes from the collection object.

The next coding job we need to handle is the coding for the checkbox chkPhoto. Recall that when the project begins to run, the Photo Name and the Photo Location textboxes are disabled. As the user checks this checkbox, it means that the user wants to include a faculty photo in the data insertion. Both the Photo Name and the Photo Location boxes should be enabled and focused to allow users to enter the associated information about the faculty photo. Open the Form Window by clicking on the View Designer button from the Solution Explorer window. Double-click on the Faculty Photo checkbox to open the chkPhoto_CheckedChanged() method. Enter the codes shown in Figure 6.7 into this method.

First, we need to check whether the chkPhoto checkbox has been selected or not. Because when the chkPhoto checkbox is clicked by the user, there are two possibilities existed: the chkPhoto is checked or unchecked. If it is checked, both txtPhotoName and txtPhotoLocation textboxes should be enabled, and a focus should be set for the Photo Name textbox to enable the user to directly enter the photo name into that textbox without clicking on it first. Otherwise both textboxes should be disabled if the chkPhoto is not checked.

At this point, we have completed the coding for the data validation. Next we need to handle some initialization and termination coding for the data insertion.

# 6.2.6 Initialization and Termination Coding for Data Insertion

In this section, we need to handle the coding for the following methods:

+   Coding for the Form_Load method to initialize the combobox comboMethod to display two data insertion methods: TableAdapter.Insert() and TableAdapter.Update()