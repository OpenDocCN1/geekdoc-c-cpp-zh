```
using System.Data;
using System.Data.SqlClient;
using System.Data.OleDb;
using System.Linq;
using System.Text;
using System.Windows.Forms;
namespace SQLSelectRToObject
{
public partial class CourseForm : Form
{
private TextBox[] CourseTextBox = new TextBox[6];
// DataSet ds = new DataSet();
public CourseForm()
{
InitializeComponent();
ComboName.Items.Add("Ying Bai");
ComboName.Items.Add("Satish Bhalla");
ComboName.Items.Add("Black Anderson");
ComboName.Items.Add("John Thomas");
ComboName.Items.Add("Jenny King");
ComboName.Items.Add("Alley Brown");
ComboName.Items.Add("Debbie Angles");
ComboName.Items.Add("Judy Walker");
ComboName.SelectedIndex = 0;
ComboMethod.Items.Add("DataAdapter Method");
ComboMethod.Items.Add("DataReader Method");
//ComboMethod.Items.Add("LINQ & DataAdapter Method");
ComboMethod.SelectedIndex = 0;
}
}
```

Figure 5.116 Modified coding for the constructor of the CourseForm.

Then let's do the coding for the constructor of the CourseForm class. Basically, the coding of this constructor is similar to that we did for the same constructor in the last project. The only modifications are (refer to Figure 5.116):

+   A. The System.Data.SqlClient namespace is added since we need to use a group of data components that are SQL Server Data Provider dependent in this section.
+   B. The DataSet instance is removed since we do not need this component in this project, and we will develop a separate project to handle the LINQ to SQL.
+   C. Remove the LINQ method with the same reason as in step B.

The next coding is for the Select button Click method. This coding is very similar to that we did for the CourseForm class in the last project AccessSelectRToObject. However, one significant coding improvement compared with the last one is that an inner join query is utilized to simplify the data query. Recall that in the last project, we used two queries to retrieve back all courses (course_id taught by the selected faculty in the Course form. This is because there is no faculty name column available in the Course table, and each course or course_id is related to a faculty_id in the Course table. In order to get the faculty_id associated with the selected faculty name, we must first perform a query to the Faculty table to obtain it. In order to simplify this data action, a join query is used in this method and it is a desired method to complete this functionality.