```
private void cmdInsert_Click(object sender, EventArgs e)
{
    int chk = 0;
    InitFacultyInfo();
    chk = CheckFacultyInfo();
    if (chk == 0)
    {
        if ((chkPhoto.Checked == true && (txtPhotoName.Text == "" ||
            txtPhotoLocation.Text == ""))
            MessageBox.Show("Photo Name/Photo Location is empty");
        // continue to perform the data insertion......
    }
    else
        MessageBox.Show("Fill all Faculty Information box, enter a NULL for blank column");
}
```

# Figure 6.45 Initial coding for the Insert button's Click method.

```
private void chkPhoto_CheckedChanged(object sender, EventArgs e)
{
    if ((chkPhoto.Checked == true)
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

# Figure 6.46 Coding for the chkPhoto_CheckedChanged() method.

textboxes by the user if this checkbox is checked. If not, a MessageBox with a warning note is displayed to remind users to fill those textboxes accordingly.

Next, let's write the coding to initialize the Faculty Photo (chkPhoto) checkbox. When the chkPhoto checkbox is clicked on by the user, two possibilities exist: The chkPhoto is checked or unchecked. If it is checked, both the Photo Name (txtPhotoName) and the Photo Location (txtPhotoLocation) textboxes should be enabled, and a focus should be set in the Photo Name textbox to enable the user to directly enter the photo name into that textbox without clicking on it first. Otherwise both textboxes should be disabled if the chkPhoto is not checked.

To do this coding, double-click on the Faculty Photo checkbox from the Insert Faculty Form window to open its CheckedChanged method and enter the codes shown in Figure 6.46 into this method.

At this point, we have completed the coding for the data validation before the data insertion and the startup coding. Now let's write the coding for the data insertion.