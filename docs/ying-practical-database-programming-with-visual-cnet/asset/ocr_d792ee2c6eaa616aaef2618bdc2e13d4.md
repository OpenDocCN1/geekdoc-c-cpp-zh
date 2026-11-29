```
private void cmdSelect_Click(object sender, EventArgs e)
{
    string strName = ShowFaculty(ComboName.Text);
    if (strName == "No Match")
        MessageBox.Show("No Matched Faculty Image found");
    var faculty = (from f in cse_dept.Faculties
                   where f.faculty_name == ComboName.Text
                   select f);
    foreach (var f in faculty)
    {
        btName.Text = f.faculty_name;
        btTitle.Text = f.title;
        btDept.Text = f.f_title;
        btPhone.Text = f.f_phone;
        btCollege.Text = f.college;
        btEMail.Text = f.email;
    }
}
```

Figure 7.45 Codes for the Select button's Click method.

faculty members from the Faculty table in our sample database and display them in the ComboName combobox control in the Faculty Form window as this Select button is clicked on by the user.

Let's have a close look at this piece of code to see how it works.

+   A. The user-defined ShowFaculty() method is executed to identify and display a matched faculty image for the selected faculty member. You can copy this piece of codes from the Faculty Form class in the previous projects we developed in this chapter.

+   B. The LINQ query is created and initialized with three clauses: from, where, and select. The range variable f is selected from the Faculty entity in our sample database based on a matched faculty members (faculty_name).

+   C. The LINQ query is executed to pick up all columns for the selected faculty member and display them on the associated textbox in our Faculty Form.

It is recommended to copy the body of the user-defined ShowFaculty() method from any Faculty Form class in the previous projects we developed in this chapter, and paste it into this FacultyForm class.

Now let's concentrate on the coding for our data updating and deleting actions.

# 7.9.3 Develop Codes for Update Button Click Method

Double-click on the Update button from our Faculty Form window to open its Click method and enter the codes shown in Figure 7.46 into this method.

Let's have a close look at this piece of code to see how it works.

+   A. A selection query is executed using the Standard Query Operator methods with the faculty_name as the query criterion. The First() method is used to return only the first matched record. It does not matter for our application since we have only one record that is associated with this specified faculty_name.