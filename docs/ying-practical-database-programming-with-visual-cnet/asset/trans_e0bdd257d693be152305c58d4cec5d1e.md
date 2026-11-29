

```csharp
AccessSelectRTOObject.CourseForm v Course Form v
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

图 5.90 CourseForm 构造函数的代码。

需要六个，因此此 TextBox 数组的大小为 6，数组中每个元素或每个 TextBox 控件的索引从 0 到 5。ds 数据集用于 LINQ to DataSet 方法。

- C. CSE_DEPT 中的所有教师姓名都已添加到 ComboName 组合框控件中，并将第一个教师选为默认项。

- D. 三种查询方法（DataAdapter、DataReader 和 LINQ to DataSet）已添加到 ComboMethod 组合框控件中，并将第一个方法选为默认方法。

下一个编码任务是针对 Select 按钮的。在用户从 Method 组合框中选择所需的数据查询方法，并从 Faculty Name 组合框中选择教师成员后，Select 按钮用于触发其 Click 方法，以检索所选教师教授的所有课程（基本上是所有 course_id）。

在继续进行此编码之前，需要注意的是，我们需要在此方法中执行两个查询才能完成此数据操作，因为 Course 表中没有可用的 faculty_name 列，Course 表中唯一可用的列是 faculty_id。因此，我们必须首先查询 Faculty 表，以找到与用户在 Course 窗体的 Faculty Name 组合框中选择的教师名称相关的 faculty_id，然后才能根据从第一个查询中获得的 faculty_id，向 Course 表发出第二个查询以获取所有 course_id。

查询到的 course_id 显示在 CourseList 框中，当用户从 CourseList 框中单击相关的 course_id 时，每个课程的详细课程信息可以显示在五个文本框中。

现在，通过单击 View Designer 按钮返回到 Course Form 窗口，双击 Select 按钮以打开其 Click 方法，并将图 5.91 所示的代码输入此方法。

此部分的编码与我们在 Faculty 窗体中为 Select 按钮 Click 方法所做的非常相似。让我们看看这段代码是如何工作的。

- A. 此数据查询使用两个查询字符串。第一个用于根据 Faculty 表中的教师名称查找 faculty_id。第二个用于从 Course 表中检索所有 course_id。Course 表有七列，但我们只需要其中六列。有六个与六列相关的查询项：course_id、course、credit、classroom、schedule 和 enrollment。course_id 列包含将显示在 CourseList 框中的 course_id，其他五项将显示在五个文本框中，作为所选 course_id 的详细信息。faculty_id 用作查询所选教师所需课程信息的条件。

- B. 此部分还会创建所需的实例和数据组件，以辅助数据查询任务。声明了两组对象（包括 DataAdapters、Commands 和 DataTables），一组用于 Faculty 表，另一组用于 Course 表。DataReader 对象用于使用 DataReader 方法进行数据查询，DataRow 对象用于保留从 Faculty 表返回的行。字符串变量 strFacultyID 用于保存从 Faculty 表查询到的 faculty_id。

- C. 然后，通过为第一个 Command 对象 accCmdFaculty 分配 Connection 实例、Command 类型和查询字符串来对其进行初始化。动态参数 Param1 从 Faculty Name 组合框中获取，用户将在项目运行时在其中选择教师名称。

- D. 完成的 Command 对象 accCmdFaculty 被分配给 FacultyDataAdapter 的 SelectCommand 属性，以便可以使用 Fill() 方法进行查询。

- E. 执行 Fill() 方法以填充名为 accFacultyTable 的教师数据表，并用于从 Faculty 表中查找与 CourseForm 中 ComboName 所选教师名称匹配的 faculty_id。

- F. 通过检查 Count 属性，可以确认此 Fill 是否成功。如果该属性的值大于 0，则表示至少有一行已被选中并填充到 Faculty 表中，返回的第一行或唯一行 accFacultyTable.Rows[0] 将被分配给 DataRow 对象 rowFaculty。然后，该行中的第一列 rowFaculty[0]（即匹配的 faculty_id）将转换为字符串并保存到稍后将使用的 strFacultyID 变量中。

- G. 如果此 Fill() 失败，将显示错误消息。

- H. 接下来，初始化下一个 Command 对象 accCmdCourse，并将动态参数 @Param2 替换为我们在上面第一个查询中获得的实际参数 faculty_id。

- I. 与我们为 Faculty 窗体所做的一样，用户可以在三种查询方法中进行选择：DataAdapter、DataReader 和 LINQ to DataSet。如果用户选择 DataAdapter 方法，则步骤 H 中构建的 Command 对象将分配给 CourseDataAdapter 的 SelectCommand 属性，并将执行 DataAdapter 的 Fill() 方法以填充 Course 表 accCourseTable。

```csharp
AccessSelectRTOObject.CourseForm v cmdSelect_Click()
private void cmdSelect_Click(object sender, EventArgs e)
{
    string strFaculty = "SELECT faculty_id FROM Faculty WHERE faculty_name = @Param1";
    string strCourse = "SELECT course_id, course, credit, classroom, schedule, enrollment, faculty_id FROM Course ";
    OleDbDataAdapter OleDbDataAdapter = new OleDbDataAdapter();
    OleDbDataAdapter OleDbDataAdapter1 = new OleDbDataAdapter();
    DataTable acDataTable = new DataTable();
    DataTable acDataTable1 = new DataTable();
    LogInForm logIn = new LogInForm();
    logIn.ShowDialog();
    if (acDataTable.Rows.Count > 0)
    {
        if (acDataTable.Rows.Count > 0)
        {
            if (ComboMethod.Text == "DataAdapter Method")
            {
                CourseDataAdapter.SelectCommand = accCmdCourse;
                CourseDataAdapter.Fill(CourseDataTable);
                if (acDataTable.Rows.Count > 0) // Fill CourseDataTable
                {
                    MessageBox.Show("No matched course found.");
                    acDataTable.Rows.Clear();
                }
            }
            else if (ComboMethod.Text == "DataReader Method")
            {
                accDataReader = accCmdCourse.ExecuteReader();
                if (accDataReader.HasRows == true) { FillReader(accDataReader); }
                else { MessageBox.Show("No matched course found."); }
                accDataReader.Close(); accDataReader.Dispose();
            }
        }
        else // LINQ to DataSet Method is selected
        {
            CourseList.Items.Clear();
            CourseDataAdapter.SelectCommand = accCmdCourse;
            CourseDataAdapter.Fill(CourseDataTable);
            var courseInfo = from c in ds.Tables["Course"].AsEnumerable()
                             where c.Field<string>("Faculty_id") == strFacultyID
                             select c;
            foreach (var row in courseInfo)
            {
                CourseList.Items.Add(row.Field<string>("course_id"));
            }
            ds.Clear();
        }
        accCmdFaculty.Dispose();
        accCmdCourse.Dispose();
        CourseList.SelectedIndex = 0;
    }
}
```

图 5.91 cmdSelect 按钮 Click 方法的代码。

