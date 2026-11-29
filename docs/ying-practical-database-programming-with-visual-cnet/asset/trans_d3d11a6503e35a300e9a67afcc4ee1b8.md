

![](img/11be9e4dde15044cb2e8250d8afd8922_305_0.png)

图 5.41 查询生成器已完成。

![](img/11be9e4dde15044cb2e8250d8afd8922_305_1.png)

图 5.42 cmdPW 按钮方法的代码。

在“密码”按钮上打开其方法，并将图 5.42 所示的代码输入此方法中。

让我们更仔细地看看这段代码。

- A. 创建了一个名为 passWord 的局部字符串变量，用于保存查询返回的 pass_word 的单个值。
- B. 调用本节刚构建的查询方法 PassWordQuery()，传入用户输入的动态参数 username，以检索匹配的 pass_word。
- C. 如果此查询根据用户输入的用户名从 Login 表中找到了有效密码，则将返回该密码并在 MessageBox 中显示。
- D. 如果此查询找不到任何匹配的 pass_word，则将返回一个空字符串并赋值给变量 passWord。如果发生这种情况，将显示带有警告消息的 MessageBox。

![](img/11be9e4dde15044cb2e8250d8afd8922_306_0.png)

图 5.43 LogIn 窗体的运行状态。

![](img/11be9e4dde15044cb2e8250d8afd8922_306_1.png)

图 5.44 返回的密码。

```
SelectWizard.LogInForm  v  getLogInForm()  v
public LogInForm getLogInForm()
{
    return this;
}
```

图 5.45 getLogInForm 方法的代码。

现在让我们运行项目来测试此查询。单击“开始”按钮运行项目，运行中的项目应与图 5.43 所示一致。在“用户名”框中输入一个用户名，例如“yibai”，然后单击“密码”按钮。返回的密码将在消息框中显示，如图 5.44 所示。嗯，这看起来很有趣，不是吗？

如果愿意，现在可以从此 LogIn 窗体中删除临时的“密码”按钮及其方法，因为本项目不再需要它。

在进入下一节之前，我们还需要做一件事，即为 LogInForm 添加一个访问方法，以便项目中的其他方法在需要对其执行某些操作时可以轻松访问 LogInForm。例如，要从其他窗体窗口关闭 LogInForm，需要调用此方法来访问 LogInForm，并调用其 Close() 方法。

打开 LogInForm 的代码窗口，将图 5.45 所示的名为 getLogInForm() 的新方法添加到 LogInForm 类中。

调用此方法时，将一个引用 this 返回给调用方法。

通常，引用 this 表示当前窗体对象。

在以下章节中，我们将向读者展示如何通过使用更多控件和方法来开发更专业的数据驱动项目。我们仍将使用 SelectWizard 示例项目，并继续使用 SelectionForm。

## 5.10 选择窗体的代码

如第 5.8 节所讨论，如果登录过程成功，应显示 SelectionForm 窗口以允许用户继续下一步。图 5.46 显示了一个打开的 SelectionForm 窗口。

ComboBox 控件中的所有信息都与一个窗体窗口相关联。此外，它还与数据库中数据表存储的一组数据相关联。

此窗体的操作步骤总结如下：

- 1. 打开此窗体时，将在 ComboBox 控件中显示三条信息，以允许用户进行选择以浏览与该选择相关的信息。

- 2. 当用户单击“确定”按钮时，应显示所选窗体，以使用户能够浏览相关信息。

根据操作步骤 1，显示三条信息的代码应位于 SelectionForm 的构造函数中，因为在创建 SelectionForm 实例时应首先调用此构造函数。

打开 SelectionForm 窗口，单击“查看代码”按钮打开其代码窗口。将以下代码（如图 5.47 所示）输入到 SelectionForm 的构造函数中。

让我们看看这段代码是如何工作的。

- A. 首先创建三个实例，每个实例都与一个 Form 类相关联。

- B. 使用 ComboBox 类的 Add() 方法将所有三条信息附加到此 ComboBox。引用 this 表示当前窗体对象（SelectionForm 类的一个实例），并将属性 SelectedIndex 设置为零，以选择第一条信息作为默认项。

根据上述操作步骤 2，当用户单击“确定”按钮时，应显示用户选择的相关窗体，以允许用户从该窗体浏览信息。单击“查看设计器”按钮打开 SelectionForm 对象的图形用户界面。然后双击“确定”按钮打开其 cmdOK_Click 方法，并将图 5.48 所示的以下代码输入此方法。

让我们看看这段代码是如何工作的。这段代码的功能简单直接，易于理解，解释如下：

![](img/11be9e4dde15044cb2e8250d8afd8922_307_0.png)

图 5.46 选择窗体。

```vb
namespace SelectWizard
{
    public partial class SelectionForm : Form
    {
        FacultyForm facultyForm = new FacultyForm();
        CourseForm courseForm = new CourseForm();
        StudentForm studentForm = new StudentForm();

        public SelectionForm()
        {
            InitializeComponent();
            this.ComboSelection.Items.Add("Faculty Information");
            this.ComboSelection.Items.Add("Course Information");
            this.ComboSelection.Items.Add("Student Information");
            this.ComboSelection.SelectedIndex = 0;
        }
    }
}
```

图 5.47 选择窗体的代码。

```vb
private void cmdOK_Click(object sender, EventArgs e)
{
    if (this.ComboSelection.Text == "Faculty Information")
        facultyForm.Show();
    else if (this.ComboSelection.Text == "Course Information")
        courseForm.Show();
    else if (this.ComboSelection.Text == "Student Information")
        studentForm.Show();
    else
        MessageBox.Show("Invalid Selection!");
}
```

图 5.48 确定按钮单击方法的代码。

- A. 如果用户选择了“教师信息”，则打开 FacultyForm 窗口。
- B. 如果用户选择了“学生信息”，则打开 StudentForm 窗口。
- C. 如果用户选择了“课程信息”，则打开 CourseForm 窗口。
- D. 如果未选择任何信息，将显示错误消息。

此窗体的最后一段代码是“退出”按钮。打开 SelectionForm 的图形用户界面，双击“退出”按钮打开其 cmdExit_Click() 方法。将图 5.49 所示的代码输入此方法。

这段代码看起来有点复杂。让我们看看它是如何工作的。

- A. 首先，我们必须创建 LogInForm 类的一个新实例，因为在退出此项目之前，我们需要关闭所有仍然打开的窗体。需要注意的是，这个实例不是我们在 LogInForm 窗口中创建和应用的那个，而是一个新实例，与我们之前在 LogInForm 中使用的那个没有关系。

```vb
private void cmdExit_Click(object sender, EventArgs e)
{
    LogInForm logInForm = new LogInForm();
    logInForm = logInForm.getLogInForm();
    logInForm.Close();
    courseForm.Close();
    FacultyForm.Close();
    StudentForm.Close();
    Application.Exit();
}
```

图 5.49 退出按钮单击方法的代码。

- B. 为了访问和使用我们原始的 LogInForm 对象，我们需要调用上一节在 LogInForm 类中构建的 getLogInForm() 方法，并将返回的对象赋值给我们的新实例。这样一来，我们新创建的 LogInForm 实例将具有与原始 LogInForm 实例相同的引用。现在，我们可以使用此实例来访问附加到原始 LogInForm 对象的任何方法。

- C. 要关闭 LogInForm 窗口，请调用 Close() 方法。

- D. 同样，附加到其他类（如 FacultyForm、CourseForm 和 StudentForm）的 Close() 方法也会执行以关闭关联的窗体对象。重点是，您不需要为这些类中的每一个创建新实例，因为这些实例是在 SelectionForm 中作为类变量（或在 Visual C# 2008 中称为字段）创建的。

- E. 最后，调用系统方法 Exit() 来终止整个项目。

假设用户选择了第一条信息——教师信息。将显示一个教师窗体窗口，它应该连接到数据库中的教师数据表。如果用户从 ComboBox 控件中选择了一个教师名称，并单击该窗体上的“选择”按钮（请参阅图 5.21），则与该教师相关的所有信息都应显示在该窗体上，具体显示在五个标签和一个图片框中。

现在让我们先看看如何执行数据绑定，并将教师窗体上的控件绑定到数据库中的关联列。

> 面向对象编程中的一个重要问题是，如何让任何其他类或对象访问之前由其他文件或类创建和使用的类实例。一个好的解决方案是在类内部设置一个公共引用或点，该类将被实例化并在项目中多次使用。该类中还会创建一个检索或 get 方法。通过使用此 get 方法，任何其他类或对象都可以访问此实例。

## 5.11 将数据绑定到教师窗体中的关联控件

从“解决方案资源管理器”窗口打开教师窗体窗口，并执行以下数据绑定：

