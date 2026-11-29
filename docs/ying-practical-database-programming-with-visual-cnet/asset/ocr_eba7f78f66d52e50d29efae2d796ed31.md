```
AccessSelectRTOObject.CourseForm  v  CourseForm  v
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Data.OleDb;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
namespace AccessSelectRTOObject
{
    public partial class CourseForm : Form
    {
        private TextBox[] CourseTextBox = new TextBox[6];
        public DataSet ds = new DataSet();
        public CourseForm()
        {
            InitializeComponent();
            ComboName.Items.Add("Ying Bai");
            ComboName.Items.Add("Satish Bhalia");
            ComboName.Items.Add("Black Anderson");
            ComboName.Items.Add("Steve Johnson");
            ComboName.Items.Add("James King");
            ComboName.Items.Add("Alice Brown");
            ComboName.Items.Add("Debby Angles");
            ComboName.Items.Add("Debby Angles");
            ComboMethod.Items.Add("0");
            ComboMethod.Items.Add("DataAdapter Method");
            ComboMethod.Items.Add("DataReader Method");
            ComboMethod.Items.Add("LINQ to DataSet Method");
            ComboMethod.SelectedIndex = 0;
        }
    }
}
```

Figure 5.90 Coding for the constructor of the CourseForm.

need six of them, so the size of this TextBox array is 6 and each element or each TextBox control in this array is indexed from 0 to 5. The ds DataSet is used for the LINQ to DataSet method.

+   C. All faculty names in the CSE_DEPT are added into the ComboName combobox control and the first faculty is selected as the default one.

+   D. Three query methods, DataAdapter, DataReader, and LINQ to DataSet, are added into the ComboMethod combobox control, and the first method is selected as the default method.

The next coding job is for the Select button. After the user selected the desired data query method from the Method combobox and the faculty member from the Faculty Name combobox, the Select button is used to trigger its Click method to retrieve all courses (basically all course_id) taught by the selected faculty.

Before we can go ahead and do this coding, you need to note that we need two queries to perform this data action in this method because there is no faculty_name column available in the Course table, and the only available column in the Course table is faculty_id. Therefore, we must first make a query to the Faculty table to find the faculty_id that is related to the faculty name selected by the user from the Faculty Name combobox in the Course form, and then we can make the second query to the Course table to pickup all course_id based on the faculty_id we obtained from the first query.