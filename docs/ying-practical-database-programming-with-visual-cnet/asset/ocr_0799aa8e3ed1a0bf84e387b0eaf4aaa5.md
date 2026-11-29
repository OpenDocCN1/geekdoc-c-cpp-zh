```
......
using System.Data.OracleClient;
public partial class Course : System.Web.UI.Page
{
    private TextBox[] CourseTextBox = new TextBox[6];
    protected void Page_Load(object sender, EventArgs e)
    {
        if (((OracleConnection)Application["oraConnection"]).State == ConnectionState.Open)
        ((OracleConnection)Application["oraConnection"])).Open();
        if (!IsPostBack)
        {
            ComboName.Items.Add("Ying Bai");
            ComboName.Items.Add("Salsh Hallar");
            ComboName.Items.Add("Black Anderson");
            ComboName.Items.Add("Jenny King");
            ComboName.Items.Add("Alice King");
            ComboName.Items.Add("Debby Angel");
            ComboName.Items.Add("Jeff Henry");
        }
    }
}
```

Figure 8.62 Modified Page_Load method in the Course page.

```
protected void cmdSelect_Click(object sender, EventArgs e)
{
    string strCourse = "SELECT Course.course_id, Course.course FROM Course, Faculty ";
    strCourse += " WHERE (Course.faculty_id=Faculty.faculty_id) AND (Faculty.faculty_name=iname)";
    OracleDataReader oraReader = new OracleCommand();
    OracleDataReader oraReader;
    oraCommand.Connection = (OracleConnection)Application["oraConnection"];
    oraCommand.CommandType = CommandType.Text;
    oraCommand.CommandText = strCourse;
    oraCommand.Parameters.Add("name", OracleType.Char, Value = ComboName.Text;
    oraReader = oraCommand.ExecuteReader();
    if (oraReader.HasRows)
    FillCourseReader(oraReader);
    else
    Response.Write("<script>alert('Not matched course found!')</script>");
    oraDataReader.Close();
    oraCommand.Dispose();
}
```

Figure 8.63 Modified Select button's Click method.

E. Modify the nominal name of the dynamic parameter @name by removing the @ symbol below the parameter name. Also change the data type for this dynamic parameter from SqlDbType to OracleType.

Your modified Select button's Click method should match one that is shown in Figure 8.63. All modified parts have been highlighted in bold.

Next open the SelectedIndexChanged event method of the listbox control CourseList, and perform the following modifications: