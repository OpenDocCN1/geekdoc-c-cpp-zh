```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
namespace SQLSelectRTObjctLINQ
{
    public partial class SelectionForm : Form
    {
        FacultyForm facultyForm = new FacultyForm();
        CourseForm courseForm = new CourseForm();
        StudentForm studentForm = new StudentForm();
        public SelectionForm()
        {
            InitializeComponent();
            this.ComboBoxSelection.Items.Add("Faculty Information");
            this.ComboBoxSelection.Items.Add("Course Information");
            this.ComboBoxSelection.Items.Add("Student Information");
            this.ComboBoxSelection.SelectedIndex = 0;
        }
        private void cmdOK_Click(object sender, EventArgs e)
        {
            if (this.ComboBoxSelection.Text == "Faculty Information")
                facultyForm.Show();
            else if (this.ComboBoxSelection.Text == "Course Information")
                courseForm.Show();
            else if (this.ComboBoxSelection.Text == "Student Information")
                studentForm.Show();
            MessageBox.Show("Invalid Selection");
        }
        private void cmdExit_Click(object sender, EventArgs e)
        {
            LoginForm logForm = new LoginForm();
            logForm.logForm.getLogInfo();
            if (logForm.logForm.Connection.State == ConnectionState.Open)
                logForm.logForm.deptConnection.Close();
            logForm.Close();
            courseForm.Close();
            facultyForm.Close();
            studentForm.Close();
            Application.Exit();
        }
    }
}
```

# Figure 5.147 Codes for the SelectionForm.

Open the SelectionForm and enter the codes shown in Figure 5.147 into the code window of this form. Most of code is identical with the same form we did for the SQLSelectRTObjct project except for the following codes:

+   A. When we click on the Exit button, first we need to check whether our connection object is still active or open. If it is open, we need to close this connection before we can exit the project. Otherwise a bug would be created in this project if you exit the project without closing the database connection.