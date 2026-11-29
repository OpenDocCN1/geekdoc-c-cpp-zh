

```csharp
public partial class SelectionForm : Form
{
    FacultyForm facultyForm = new FacultyForm();
    CourseForm courseForm = new CourseForm();
    StudentForm studentForm = new StudentForm();
    SPForm spForm = new SPForm();

    public SelectionForm()
    {
        InitializeComponent();
        this.ComboBox1.Items.Add("Faculty Information");
        this.ComboBox1.Items.Add("Course Information");
        this.ComboBox1.Items.Add("Student Information");
        this.ComboBox1.Items.Add("SP Information");
        this.ComboBox1.SelectedIndex = 0;
    }

    private void mnuOK_Click(object sender, EventArgs e)
    {
        if (this.ComboBox1.Text == "Faculty Information")
            facultyForm.Show();
        else if (this.ComboBox1.Text == "Course Information")
            courseForm.Show();
        else if (this.ComboBox1.Text == "Student Information")
            studentForm.Show();
        else if (this.ComboBox1.Text == "SP Information")
            spForm.Show();
        else
            MessageBox.Show("Invalid Selection!");
    }

    private void mnuExit_Click(object sender, EventArgs e)
    {
        LogInForm logForm = new LogInForm();
        logForm = logForm.getLogInForm();
        if (logForm.accConnection.State == ConnectionState.Open)
            logForm.accConnection.Close();
        logForm.Close();
        courseForm.Close();
        facultyForm.Close();
        studentForm.Close();
        Application.Exit();
    }
}
```

![](img/11be9e4dde15044cb2e8250d8afd8922_539_0.png)

## 6.7.3 修改数据库连接字符串

数据库连接字符串用于根据关联数据库的正确语法和格式连接到所需的数据库。要进行此修改，首先需要打开 LogIn 窗体的构造函数，因为连接字符串定义在其中。

打开 LogIn 窗体的构造函数，并更改连接字符串的名称和内容，如图 6.61 所示。

让我们仔细查看这些修改，了解它们的工作原理。

- A. 将位于命名空间 System.Data 中的 OleDb 命名空间添加到此代码窗口，因为我们需要使用与 OleDb 数据提供程序相关的数据组件来稍后针对 Access 2007 数据库执行任何数据查询。

- B. 分别将字段级 Connection 对象的类型更改为 OleDbConnection，对象的名称更改为 accConnection。此对象的访问模式为 Public，因为我们稍后需要在所有窗体中使用此连接对象来执行数据插入。

- C. 连接字符串已根据 Access 2007 的数据库连接要求以及第 5.191 节列出的过程进行了修改。连接字符串指示详细的连接信息，包括数据提供程序的名称、数据库的位置和名称，以及用于访问数据库的用户名和密码。在此示例中，我们的数据库未使用用户名和密码，因此这两项未包含在此连接字符串中。如果您的数据库确实使用了它们，可以添加这两条信息。需要注意的是，Microsoft Access 2007 的数据库驱动程序是 Microsoft ACE OLEDB 12.0，而不是用于 Access 2003 或更早版本的 Microsoft Jet OLEDB 4.0。我们的示例数据库文件名为 CSE_DEPT.accdb，位于 C:\database\Access 目录。

- D. 通过使用关键字 new，我们使用在步骤 C 中构建的连接字符串创建 Connection 类 OleDbConnection 的新实例。

- E. 此处使用 try ... catch 块来尝试捕获由打开项目与 Access 数据库文件之间的连接以及将项目连接到所选数据库所引起的任何错误。使用这种策略的优点是避免不必要的系统调试过程并简化此调试程序。

![](img/11be9e4dde15044cb2e8250d8afd8922_540_0.png)

图 6.61 连接字符串的修改。

- F. 如果与 OleDb 连接相关的错误发生，将显示一系列 OleDbException 错误消息。

- G. 如果遇到无效操作错误，也将显示 InvalidOperationException 错误消息。

- H. 此步骤用于确认我们的数据库连接是否成功。如果不成功，将显示错误消息并退出项目。

在成功建立数据库连接后，我们需要使用此连接来访问数据库以执行数据查询任务。转到“文件”>“全部保存”以保存这些修改。接下来，让我们继续修改 LogIn 窗体中的登录查询字符串。

## 6.7.4 修改 LogIn 查询字符串

在此应用程序中，此窗体使用了两个 LogIn 按钮，因为采用了两种不同的登录方法。为了节省时间和空间，我们只修改一种方法：TableAdapter 方法。通过双击 LogIn 窗体窗口中的 TabLogIn 按钮打开 TabLogIn 按钮的 Click 方法，并对此方法执行图 6.62 所示的修改。

让我们查看这些修改，了解它们的工作原理。

- A. 此查询字符串的大部分内容用于 Microsoft Access 数据库，唯一的修改是 WHERE 子句中使用的 LIKE 符号。将两个 LIKE 符号分别更改为两个参数 @name 和 @word 之前的等号 (=)。这是 Microsoft Access 2007 数据库使用的语法。

- B. 从本步骤开始，将此方法中使用的所有 OleDb 类的前缀从 Sql 更改为 OleDb，并将所有对象的前缀从 sql 更改为 acc。所有修改均已以粗体突出显示。

- C. 将此方法中使用的所有 OleDb 对象的前缀从 sql 更改为 acc，并将 Add() 方法的数据类型从 SqlDbType 更改为 OleDbType。所有修改均已以粗体突出显示。

您可以对 ReadLogIn 和取消按钮的 Click 方法中的代码执行类似修改，即将所有数据类的前缀从 Sql 更改为 OleDb，并将所有对象的前缀从 sql 更改为 acc。
现在让我们转到 Faculty 窗体以修改 Faculty 表查询字符串。

## 6.7.5 修改 Faculty 查询字符串

首先，确保包含与 Access 2007 数据库相关的所有数据组件的命名空间 System.Data.OleDb 已添加到 Faculty 窗体代码窗口的命名空间区域中，该区域位于代码窗口的顶部。
然后打开用户定义的 UpdateFaculty() 方法，并将所有数据类的前缀从 Sql 更改为 OleDb，将所有数据对象的前缀从 sql 更改为 acc。
现在通过双击 Faculty 窗体窗口中的 Select 按钮打开 Select 按钮的 Click 方法，并对此方法执行图 6.63 所示的修改。
让我们查看这些修改，了解它们的工作原理。

- A. 第一个修改是针对查询字符串。与我们在上一节中所做的一样，此查询字符串的大部分内容适用于 Microsoft Access 2007 数据库，唯一的修改是将 WHERE 子句中位于动态参数 @FacultyName 之前的语句 LIKE 更改为等号 (=)，因为这是 Microsoft Access 数据库的要求。
- B. 将所有 OleDb 数据类的前缀从 Sql 更改为 OleDb，并将所有数据对象的前缀从 sql 更改为 acc。步骤 B、C 和 E 涉及这些修改。所有修改均已以粗体指示。
- D. 将 Add() 方法中第二个参数的名义数据类型前缀从 SqlDbType 更改为 OleDbType。此修改也以粗体指示。

另一个修改是针对用户定义的 FillFacultyReader() 方法。参数的数据类型应从 SqlDataReader 更改为 OleDbDataReader。
在我们可以运行项目以将数据插入数据库之前，需要完成对其他窗体的其余修改。基本上，这些修改是将所有其他窗体的连接对象从 SqlConnection 更改为 OleDbConnection，以匹配 Microsoft Access 数据库的连接要求。

## 6.7.6 对其他窗体的修改

与我们对 LogIn 和 Faculty 窗体所做的一样，我们需要做的第一个修改是确保命名空间 System.Data.OleDb 已添加到命名空间

