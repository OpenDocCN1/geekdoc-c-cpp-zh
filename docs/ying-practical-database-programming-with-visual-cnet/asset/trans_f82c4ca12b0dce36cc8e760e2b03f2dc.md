

| 验证控件 | 功能 |
| :--- | :--- |
| RequiredFieldValidator | 验证必填字段是否包含有效数据（非空）。 |
| RangeValidator | 验证某个值是否在给定的数值范围内。范围由 MinimumValue 和 MaximumValue 属性定义。 |
| CompareValidator | 验证某个值是否符合给定表达式，使用不同的 Operator 属性，如"equal"（等于）、"greater than"（大于）、"less than"（小于），以及由 Type 属性设置的值的类型。 |
| CustomValidator | 使用脚本函数验证给定表达式。此方法在数据验证中提供最大灵活性：需要在网页中添加一个函数并将其发送到服务器进行进一步处理。 |
| RegularExpressionValidator | 验证某个值是否符合给定的正则表达式，使用 ValidationExpression 属性，该属性应由用户提供。 |

## 8.3.3 在客户端验证数据

如我们在第 8.2.3 节中提到，为了减轻服务器负担，应尽量在客户端执行数据验证。换句话说，在向服务器发送请求之前，需要确保要发送到服务器的信息尽可能正确。ASP.NET 提供了一些工具来帮助我们完成此数据验证。这些工具包括表 8.2 中所示的五个验证控件。这五个控件均位于 Visual Studio.NET 环境中工具箱窗口的“验证”选项卡上。

这里，我们想使用第一个控件 RequiredFieldValidator，来验证 LogIn 页面中的两个文本框 txtUserName 和 txtPassWord，以确保在项目运行时用户单击 LogIn 按钮时两者都不为空。

打开 LogIn Web 窗体的设计视图，转到工具箱窗口，单击“验证”选项卡将其展开。从工具箱窗口拖动 RequiredFieldValidator 控件并将其放置在用户名文本框旁边。在属性窗口中为此控件设置以下属性：

- ErrorMessage 用户名是必填项
- ControlToValidate txtUserName

执行类似的拖放操作，将第二个 RequiredFieldValidator 放置在密码文本框旁边。在属性窗口中为此控件设置以下属性：

- ErrorMessage 密码是必填项
- ControlToValidate txtPassWord

完成的 LogIn Web 窗体应与图 8.10 所示一致。

现在，单击“开始调试”按钮运行我们的项目来测试此数据验证，不向两个文本框中输入任何数据，然后单击 LogIn 按钮。立即会显示由 RequiredFieldValidators 创建的两条错误消息，提示用户输入这两项信息。输入用户名和密码后，再次单击 LogIn 按钮；将显示成功登录消息。这样你就可以看到 RequiredFieldValidator 如何工作以减轻服务器的处理负载。

![](img/11be9e4dde15044cb2e8250d8afd8922_667_0.png)

图 8.10 添加数据验证—RequiredFieldValidator。

好事总伴随坏事，我们的项目也不例外。将 RequiredFieldValidator 添加到我们的网页后，如果用户名和密码文本框都为空，用户无法通过单击取消按钮关闭页面。这是因为 RequiredFieldValidator 正在执行验证检查，在两个文本框都填入有效信息之前，网页无法执行任何进一步操作。因此，如果你现在想关闭网页，必须输入有效的用户名和密码，然后才能通过单击取消按钮关闭页面。

## 8.3.4 创建第二个用户界面—选择页面

现在，让我们继续通过添加另一个网页（选择页面）来开发我们的 Web 应用程序。与前几章一样，在登录过程完成后，下一步是允许用户从选择窗体中选择不同的功能，以执行相关的数据库操作。

此选择页面的功能是允许用户访问不同的页面，通过选择不同的项目来执行不同的数据库操作，例如通过不同的表在数据库中选择、插入、更新或删除数据。因此，此选择页面需要执行以下操作：

- 1. 提供并显示所有可用的选择，以允许用户选择它们。
- 2. 根据用户的选择打开关联页面。

现在让我们构建此页面。为此，我们需要添加一个新的 Web 页面。在“解决方案资源管理器”窗口中右键单击项目图标，从弹出菜单中选择“添加新项”。在打开的窗口中，保持默认模板“Web 窗体”被选中，并在名称框中输入 Selection.aspx 作为此新页面的名称。然后单击“添加”按钮将此页面添加到我们的项目中。在打开的 Web 窗体中，将表 8.3 列出的控件添加到此页面。
如我们在上一节中提到，在从工具箱窗口选取控件并将其拖入页面之前，必须先使用键盘上的空格键或回车键定位页面上这些控件的位置。完成的选择页面应与图 8.11 所示一致。
接下来，让我们为选择页面创建代码，以允许用户选择不同的页面来执行相关的数据操作。

表 8.3 选择窗体的控件

| 类型 | ID | 文本 | TabIndex | BackColor | 字体 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Label | Label1 | 请选择： | 0 | #EFEDE0 | 粗体/大号 |
| DropDownList | ComboSelection | | 1 | | |
| Button | cmdSelect | 选择 | 2 | | 粗体/中号 |
| Button | cmdExit | 退出 | 3 | | 粗体/中号 |

![](img/11be9e4dde15044cb2e8250d8afd8922_668_0.png)

图 8.11 完成的选择页面。

## 8.3.5 开发打开其他页面的代码

首先，让我们运行选择页面以生成 Web 配置文件。单击“开始调试”按钮运行此页面，然后单击页面右上角的“关闭”按钮将其关闭。

从“解决方案资源管理器”窗口单击“查看代码”按钮，打开选择 Web 窗体的代码页面。首先，让我们在此页面顶部添加一个与 SQL 数据提供程序相关的命名空间，以引用 SQL 数据提供程序的所有数据组件：

```csharp
using System.Data.SqlClient;
```

然后，将图 8.12 所示的代码输入到 Page_Load() 方法中，将所有选择项添加到组合框控件 ComboSelection 中，以便在项目运行时允许用户进行选择。

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    ComboSelection.Items.Add("Faculty Information");
    ComboSelection.Items.Add("Course Information");
    ComboSelection.Items.Add("Student Information");
}
```

图 8.12 选择页面 Page_Load 方法的代码。

```csharp
protected void cmdSelect_Click(object sender, EventArgs e)
{
    if (ComboSelection.Text == "Faculty Information")
    {
        Response.Redirect("Faculty.aspx");
    }
    else if (ComboSelection.Text == "Student Information")
    {
        Response.Redirect("Student.aspx");
    }
    else if (ComboSelection.Text == "Course Information")
    {
        Response.Redirect("Course.aspx");
    }
}
```

图 8.13 选择按钮 Click 方法的代码。

这段代码的功能很简单。通过使用 Add() 方法，将三条与 CSE 系相关的数据添加到组合框 ComboSelection 中，这些数据将在项目运行时由用户选择。

接下来，我们需要为两个按钮的 Click 方法创建代码。首先，让我们为选择按钮编写代码。从“解决方案资源管理器”窗口单击“查看设计器”按钮打开选择 Web 窗体，然后双击选择按钮打开其方法。将图 8.13 所示的代码输入到此方法中。

这段代码的功能很简单。基于用户选择的信息，通过使用服务器的 Response 对象（即使用服务器 Response 对象的 Redirect() 方法）打开相关的 Web 页面。这三个页面将在后续章节中创建和讨论。

最后，让我们处理退出按钮 Click 方法的代码。这段代码的功能是关闭数据库连接并关闭 Web 应用程序。从选择页面的设计视图双击退出按钮打开此方法。将图 8.14 所示的代码输入到此方法中。

首先，我们需要检查数据库是否仍连接到我们的应用程序。如果是，则使用 Close() 方法激活存储在 Application 状态中的全局连接对象以关闭数据库连接。然后调用服务器 Response 对象的 Write() 方法来关闭 Web 应用程序。一个关键点是，Application 状态函数存储一个对象，在此情况下为 Connection 对象。为了访问和使用存储在 Application 全局函数中的该 Connection 对象，必须在该对象前明确加上强制转换 (SqlConnection)；因此，使用两层括号来完成此强制转换。否则，将遇到编译错误，因为编译器无法识别并将 Application 状态函数中存储的通用对象转换为特定的 Connection 对象。

