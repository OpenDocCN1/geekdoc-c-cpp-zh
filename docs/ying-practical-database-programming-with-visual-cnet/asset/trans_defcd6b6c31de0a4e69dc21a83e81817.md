
![](img/11be9e4dde15044cb2e8250d8afd8922_424_0.png)

图 5.151 FacultyForm 的运行示例。

## 5.19.3.5 使用联接 LINQ to SQL 查询课程表单的数据

在此 CourseForm 中，此数据查询仅使用一种方法，即 LINQ to SQL。与之前一样，首先需要将 System.Data.Linq 命名空间添加到 CourseForm 代码窗口的命名空间声明部分中。然后打开 CourseForm 的代码窗口，将图 5.152 所示的代码输入到 CourseForm 的构造函数中。

让我们来看看这段代码是如何工作的。

- A. 将命名空间 System.Data.Linq 添加到此窗体的命名空间声明部分中，以便我们可以使用该命名空间中定义的所有 LINQ 相关组件。

- B. 将八名教职员工添加到此窗体的 ComboName 组合框控件中，以允许用户选择其中一名来执行相关课程信息查询。通过将 SelectedIndex 设置为 0，第一个教职员工被选为默认项。

- C. 将 LINQ to SQL 方法添加到 ComboMethod 组合框控件中，这是我们希望在本窗体中用于执行数据查询的唯一方法。

接下来的代码是针对 Select 按钮的 Click 方法。单击此按钮时，所选教职员工教授的所有课程（course_id）将显示在 CourseList 框中。众所周知，Course 表中没有可用的 faculty_name 列，Course 表中的每个课程都由关联的 faculty_id 列标识。要根据教职员工姓名查询其教授的课程，首先需要查询 Faculty 表以获取 faculty_id，然后可以根据从第一个查询中获得的 faculty_id 从 Course 表中查询所有 course_id。这意味着我们需要从两个表中执行至少两次查询才能完成此 course_id 查询。在此部分，我们尝试使用联接 LINQ to SQL 方法来执行此查询以简化此过程。

通过双击 CourseForm 窗口设计视图中的 Select 按钮打开 Select 按钮的 Click 方法，并将图 5.153 所示的代码输入到此方法中。

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Data.Linq;
using System.Data.Linq.Mapping;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Windows.Forms;
namespace SQLSelectRTobjectLINQ
{
    public partial class CourseForm : Form
    {
        public CourseForm()
        {
            InitializeComponent();
            ComboName.Items.Add("King Bari");
            ComboName.Items.Add("Sushil Bhardwaj");
            ComboName.Items.Add("Vishal Narang");
            ComboName.Items.Add("Steve Johnson");
            ComboName.Items.Add("Jenny King");
            ComboName.Items.Add("Alice Brown");
            ComboName.Items.Add("Sushil Bhardwaj");
            ComboName.Items.Add("Jeff Henry");
            ComboName.SelectedIndex = 0;
            ComboMethod.Items.Add("LINQ to SQL Method");
            ComboMethod.SelectedIndex = 0;
        }
    }
}
```

图 5.152 CourseForm 构造函数的代码。

```csharp
private void cmdSelect_Click(object sender, EventArgs e)
{
    LogInForm logForm = new LogInForm();
    logForm = logForm.getLogInForm();
    CourseList.Items.Clear();
    var courseinfo = from ci in logForm.cse_dept.Courses
                    join fi in logForm.cse_dept.Faculties on ci.faculty_id equals fi.faculty_id
                    where ci.faculty_name == comboName.Text
                    select new
                    {
                        course_id = ci.course_id
                    };
    foreach (var id in courseinfo)
    {
        CourseList.Items.Add(id.course_id);
    }
    CourseList.SelectedIndex = 0;
}
```

图 5.153 Select 按钮 Click 方法的代码。

让我们更仔细地看看这段代码是如何工作的。

- A. 创建一个 LogInForm 实例，并调用 getLogInForm() 方法以获取我们在 5.19.3.2 节中在此项目中创建的原始 LogInForm 对象，并将其分配给此新实例。这样，我们就可以访问和使用在该窗体中创建的全局连接对象 CSE_DEPTDataContext。

- B. 在使用 CourseList 框控件添加查询到的 course_id 并将其显示在该控件中之前，先对其进行清理。此代码非常重要且必要，否则如果没有此清理操作，许多重复的 course_id 将被添加并显示在该控件中。

- C. 使用隐式局部变量 courseinfo 生成标准 LINQ to SQL 结构。变量 ci 和 fi 用于表示两个实体类 Courses 和 Faculties 的两个迭代变量，以遍历来自两个表的此查询结果。关键字 join 用于将这两个类连接在一起，连接条件是两个类中分别相等的 faculty_id。where 子句用于指示查询条件，即位于 Faculty 实体类中的 faculty_name。然后执行 select new 语句，并将 Course 类中的选定集合分配给列 course_id。请注意，Faculty 表与 Course 表之间的关系是一对多；因此，Faculty 实体类中存储了 Courses 属性的集合，而 Course 实体类中存储了单个引用属性 Faculties。

- D. 使用 foreach 循环从使用联接 LINQ to SQL 查询获得的所选数据集合 courseinfo 中提取每个 course_id。然后，将每个 course_id 添加到 CourseForm 窗口的 CourseList 框控件中以显示它们。由于我们使用的是类型化数据库，因此不必使用 field<string> 和列名作为每个列的位置来明确指示每个列。相反，我们可以直接使用每个列的名称来访问它们。

- E. 此行非常重要，因为如果没有此代码，当所有 course_id 都添加到 CourseList 框中时，将没有默认选定的 course_id。此行的另一个目的是触发 SelectedIndexChanged() 方法，以便在用户单击 Select 按钮时，从 CourseList 框中检索并显示所选或默认 course_id 的详细课程信息。

与我们在以前的项目中为相同方法编写的代码相比，可以发现此代码要简单和短得多。是的，开发这段代码来执行此数据查询非常简单方便。您可以从这段示例代码中发现使用 LINQ to SQL 技术的优势。

Back 按钮 Click 方法的代码很简单。与之前一样，只需将代码行 this.Hide(); 输入到此方法中。

现在让我们来处理 SelectedIndexChanged 方法的代码。这段代码的功能是：单击 Select 按钮执行其 Click 方法后，所选教职员工教授的所有 course_id 将被添加并显示在 CourseList 框控件中。要获取每个课程的详细信息，用户可以从 CourseList 框控件中单击每个 course_id，与所选 course_id 相关的所有六条详细信息将显示在 Course 窗体的六个文本框中。

通过双击 CourseForm 窗口中的 CourseList 框打开此方法，并将图 5.154 所示的代码输入到此方法中。

让我们更仔细地看看这段代码是如何工作的。

- A. 创建一个 LogInForm 实例，并调用 getLogInForm() 方法以获取我们在 5.19.3.2 节中在此项目中创建的原始 LogInForm 对象，并将其分配给此新实例。这样，我们就可以访问和使用在该窗体中创建的全局连接对象 CSE_DEPTDataContext。

- B. 采用标准 LINQ to SQL 结构，隐式变量 ci 是一个 IQueryable<Course> 变量，查询结果被分配给 cinfo，它是一个类型化的 Course 变量。迭代变量 ci 用于遍历此查询结果的
