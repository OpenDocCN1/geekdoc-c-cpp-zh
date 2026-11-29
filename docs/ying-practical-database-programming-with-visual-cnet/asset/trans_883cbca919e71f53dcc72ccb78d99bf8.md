

![](img/11be9e4dde15044cb2e8250d8afd8922_420_0.png)

图 5.148 LogInForm 的运行状态。

- **B.** 通过执行 Close() 方法关闭所有其他窗体，并通过执行 Application.Exit() 方法退出项目。

现在让我们运行项目来测试我们为两个窗体 LogInForm 和 SelectionForm 编写的代码。确保您已注释掉测试代码：MessageBox.Show("The Login is successful!")，因为在正常条件下运行项目时不需要它。单击“开始调试”按钮运行项目，LogInForm 将首先显示，如图 5.148a 所示。

在 UserName 和 PassWord 框中输入有效的用户名和密码，例如 **jhenry** 和 **test**；单击 LogIn 按钮。将显示登录成功消息，如图 5.148b 所示。单击 OK 按钮，我们的下一个窗体 SelectionForm 将显示。我们的登录过程成功！单击 SelectionForm 上的 Exit 按钮退出项目。当然，您可以通过输入一些错误的用户名或密码来测试登录过程，您将看到会发生什么。

接下来让我们处理 Faculty 窗体的代码编写。

## 5.19.3.4 使用 LINQ to SQL 为 Faculty 窗体查询数据

我们想在该窗体中使用两种方法来执行 LINQ to SQL 数据查询。第一种方法是常规 LINQ to SQL 方法，就像我们为 LogInForm 所做的那样。但是，第二种方法是从 Faculty 表中查询单条记录。

打开 FacultyForm 的代码窗口，并将 System.Data.Linq 命名空间添加到该窗体的命名空间声明部分中。然后将图 5.149 所示的代码输入到该窗体的构造函数中，以执行该窗体的初始化工作。

让我们来看看这段代码是如何工作的。

- **A.** 将命名空间 System.Data.Linq 添加到该窗体的命名空间声明部分中，以便我们可以使用该命名空间中定义的所有 LINQ 相关组件。

- **B.** 这行代码相当于单击 Select 按钮并执行其 Click 方法。这一行的目的是在首次打开该窗体时执行默认教员的查询，并在 FacultyForm 中显示查询结果。无论如何，我们通过调用此方法来避免首次打开时出现空白的 FacultyForm。

```
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Data.Linq;
using System.Data.Linq.Mapping;
using System.Linq;
using System.Text;
using System.Windows.Forms;
namespace SQLSelectRDTObjLTLINQ
{
    public partial class FacultyForm : Form
    {
        public FacultyForm()
        {
            InitializeComponent();
            ComboName.Items.Add("Ying Bai");
            ComboName.Items.Add("Satch Bixler");
            ComboName.Items.Add("Black Anderson");
            ComboName.Items.Add("Steve Johnson");
            ComboName.Items.Add("Jenny King");
            ComboName.Items.Add("Larry Mathews");
            ComboName.Items.Add("Debby Angles");
            ComboName.Items.Add("Jeff Henry");
            ComboName.SelectedIndex = 0;
            RadioCombo.Check(this, new RadioButton[] {
            RadioButton1, RadioButton2, RadioButton3, null});
            ComboMethod.Items.Add("LINQ to SQL");
            ComboMethod.Items.Add("LINQ - Single Record");
            this.ComboMethod.SelectedIndex = 0;
        }
    }
}
```

图 5.149 FacultyForm 构造函数的代码。

- C. 将两个查询方法添加到 ComboMethod 组合框中，并将第一个方法选为默认方法。

接下来的代码是 Select 按钮的 Click 方法。当用户在项目运行时单击此按钮时，将查询所有教员信息，包括教员职称、办公室、电话、毕业学院和电子邮件，并将其与教员照片一起显示在相关标签中。我们可以使用类似于 LoginForm 的代码在该窗体中执行查询；但是，在这样做之前，我们必须指出 LINQ 中存在一个潜在错误，尤其是在对象关系映射（ORM）引擎中。如您所知，在此查询中我们使用 faculty_name 作为查询条件，该列的数据类型为 text（有关我们示例数据库 CSE_DEPT.mdf 中 Faculty 表的信息请参阅第 2 章）。错误在于 LINQ 无法将此 text 数据类型转换为与实体类兼容的数据类型。如果您开发类似于我们为 LoginForm 所做的查询来查询 Faculty 表，您将遇到未经处理的异常（SQL Server 不处理 NText、Text、Xml 或 Image 数据类型的比较）。之所以此查询对 Login 表有效，是因为用作查询条件的 user_name 的数据类型是 NVARCHAR(50)，该数据类型被识别并转换为与实体类兼容的数据类型。

要解决此错误，我们需要执行以下两个操作：

```
private void cmdSelect_Click(object sender, EventArgs e)
{
    LoginForm logonForm = new LoginForm();
    logForm = logon.getLoginForm();
    string strName = ShowFaculty(ComboBoxName.Text);
    if (strName == " No Match")
    {
        MessageBox.Show("No faculty matched Faculty Image found!");
    }
    else
    {
        ComboBoxName.Text = ""; LINQ to SQL Method");
        if (ComboBoxName.Text == "")
        {
            var f_info = from f in logonForm.cse_dept.Faculties
                         where f.faculty_name == ComboBoxName.Text
                         select f;
            foreach (var f in f_info)
            {
                TitleLabel.Text = f.title;
                OfficeLabel.Text = f.office;
                PhoneLabel.Text = f.phone;
                CollegeLabel.Text = f.college;
                EmailLabel.Text = f.email;
            }
        }
        else
        {
            Faculty faculty = logonForm.cse_dept.Faculties.Single(f1 => f1.faculty_name == ComboBoxName.Text);
            TitleLabel.Text = faculty.title;
            OfficeLabel.Text = faculty.office;
            PhoneLabel.Text = faculty.phone;
            CollegeLabel.Text = faculty.college;
            EmailLabel.Text = faculty.email;
        }
        logonForm.Close();
    }
}
```

图 5.150 FacultyForm 构造函数的代码。

- 1. 将 Faculty 表中 faculty_name 列的数据类型从 *文本* 更改为 NVARCHAR(50)。要执行此操作，请使用 Microsoft SQL Server Management Studio Express 打开我们示例数据库 CSE_DEPT 中的 Faculty 表并执行此数据类型更改。完成后不要忘记保存此更改。

- 2. 在解决方案资源管理器窗口中，通过双击位于 CSE_DEPT.dbmll 文件夹下的设计文件 CSE_DEPT.designer.cs 来打开它。然后向下滚动，直到找到行：[Column(Storage = " faculty.name.....")]。将数据类型从 DbType = "text" 更改为 DbType = "NVarchar(50)"。

现在，通过从 FacultyForm 的设计视图双击此按钮来打开 Select 按钮的 Click 方法，并将图 5.150 所示的代码输入到此方法中。

让我们更仔细地看看这段代码，看看它是如何工作的。

- A. 创建 LoginForm 的实例，并调用 getLoginForm() 方法以获取我们在第 5.19.3.2 节中在此项目中创建的原始 LoginForm 对象，并将其分配给此新实例。这样，我们就可以访问和使用在该窗体中创建的全局连接对象 CSE_DEPTDataContext。

- B. 执行用户定义的方法 ShowFaculty() 以查找并显示所选教员的图像。如果此搜索失败，将显示错误消息。

- C. 如果用户选择了第一种方法（LINQ to SQL 方法），则采用标准 LINQ 查询结构，使用数据类型为 var 的隐式类型局部变量 f_info。Visual C# 2008 可以自动将此 var 转换为任何合适的数据类型；在此示例中，它是一个集合。使用迭代变量 fi 遍历从 Faculty 表获得的查询结果。然后使用 WHERE 子句执行类似的 SQL SELECT 语句。

- D. 使用 foreach 循环从所选数据行 f 中提取每个列，该数据行是从我们从 LINQ 查询中获得的 f_info 中获取的。然后，将每个列分配给 FacultyForm 窗口中关联的标签控件以显示它们。由于我们使用的是类型化数据库，因此不必使用 field<string> 和列名明确指示每个列的位置。相反，我们可以直接使用每个列名来访问它们。

- E. 如果用户选择了 LINQ-Single Record 方法，则采用单个 LINQ 查询方法，并通过调用 Single() 方法执行。隐式变量 fi 是 IQueryable<Faculty> 变量，查询结果被分配给 faculty（一个类型化的 Faculty 变量）。然后将返回数据的每个列分配给 FacultyForm 中关联的标签，以逐个显示它们。

- F. 最后关闭新创建的实例 logForm。重点是，此对象与我们在第 5.19.3.2 节中创建的原始对象无关。

虽然这段代码看起来非常简单，但它确实比我们使用常规 SQL Server 数据库查询为相同方法编写的代码要简单和短得多。此查询未使用连接字符串、命令对象、连接对象，甚至未使用 DataAdapter 和 DataReader。这就是 LINQ to SQL 更常被用来替代旧式 SQL Server 查询的原因。

用户定义的方法 ShowFaculty() 的代码与我们在项目 AccessSelectRTOObject 中为相同方法所做的代码相同。有关此方法的详细代码，请参阅图 5.87。您可以从该方法复制代码并将其粘贴到此 FacultyForm 代码窗口中。

Back 按钮 Click 方法的代码很简单。只需将代码行 this.Hide(); 放入此方法中。

在测试此代码之前，不要忘记从随附 FTP 站点（参见第 1 章）的 Images 文件夹中复制所有教员图像文件，并将其粘贴到计算机上的任何文件夹中。为了避免为这些图像文件提供完整名称，建议将这些图像文件粘贴到项目可执行文件所在的文件夹中。在此应用程序中，该文件夹是 C:\Book 6\Chapter 5\SQLSelectRTOObjectLINQ\bin\Debug。

现在让我们运行项目来测试我们为此窗体编写的代码。单击“开始调试”按钮（或 F5 键）运行项目。输入合适的用户名和密码，例如 jenny 和 test，并单击 Selection form 上的 Faculty Information 以打开 Faculty 窗口，如图 5.151 所示。默认教员的信息已被查询并显示在五个标签和 PhotoBox 中。您可以尝试使用第二种方法（LINQ-Single Record）对不同的教员成员执行此查询。教员成员 Jenny King 的查询信息示例显示在图 5.151 中。

我们的 LINQ to SQL 代码已成功。单击 Back 按钮关闭此窗体，单击 Exit 按钮退出项目。

接下来让我们处理 CourseForm 窗口的代码编写。

