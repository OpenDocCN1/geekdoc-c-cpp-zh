

![](img/2f1aa64dd495785f02701c4a6de4cd61_194_0.png)

图 4.13：钻取请求的响应

敏感选择。就我们当前的目的而言，此上下文菜单只是允许用户请求钻取操作的机制。

由于钻取所选项目的例程需要将项目的主键作为输入参数，我们再次同时使用简单数据绑定和复杂数据绑定。

完整的钻取应用程序在清单 4.13 至 4.15 中介绍。我们使用五个引用变量来保存应用程序过程中所需的信息，再加上两个用于保存上下文菜单项的变量，如清单 4.13 所示。

### 清单 4.13：钻取程序的开头

```csharp
using System;
using System.Drawing;
using System.Collections;
using System.Windows.Forms;
using System.Data;
using YaoDurant.Data;
using YaoDurant.GUI;

namespace DrillDownSameForm
{
    public class FormMain : System.Windows.Forms.Form
    {
        internal System.Windows.Forms.Label lblProjectName;
        private System.Windows.Forms.DataGrid dgrdDisplay;
        private System.Windows.Forms.ContextMenu cmenuDrill;
```

private System.Windows.Forms.MainMenu mainMenu;

public FormMain()
{
    InitializeComponent();
}

protected override void Dispose( bool disposing )
{
    base.Dispose( disposing );
}

#region Windows Form Designer generated code

static void Main()
{
    Application.Run(new FormMain());
}

// A reference to the DataSet
private DataSet dsetTimeTracker;
// A reference to the Projects DataTable
private DataTable dtabProjects;
// A reference to the Tasks DataTable
private DataTable dtabTasks;

// Two context menu items
private MenuItem mitemDrillDown = new MenuItem();
private MenuItem mitemDrillUp = new MenuItem();
```

引用变量之后是我们的 FormLoad 事件处理程序，它执行数据绑定和样式设置，如清单 4.14 所示。

### 清单 4.14：窗体的 Load 事件处理程序

```csharp
private void FormMain_Load(object sender, EventArgs e)
{
    // Create utility objects.
    YaoDurant.Data.UtilData utilData = new UtilData();
    YaoDurant.GUI.UtilGUI utilGUI = new UtilGUI();

    // Set references to data objects.
    dsetTimeTracker = utilData.GetProjectsDataSet();
    dtabProjects = dsetTimeTracker.Tables["Projects"];
    dtabTasks = dsetTimeTracker.Tables["Tasks"];

    // Make the Projects table the DataSource.
    // Make the strident field of the currently
    // selected row the Text property of the DataGrid
    // control.
    dgrdDisplay.DataSource = dtabProjects;
```

dgrdDisplay.DataBindings.Clear();
dgrdDisplay.DataBindings.Add(
    "Text",
    dgrdDisplay.DataSource,
    "strident");
    // Use a utility routine to style the
    // layout of Projects in the DataGrid.
    UtilGUI.AddCustomDataTableStyle(dgrdDisplay,
    "Projects");
    // Initialize the context menu.
    InitContextMenu();
```

当用户在 DataGrid 控件内轻触时，我们需要确定轻触是否在行标题内，如果是，我们需要显示允许用户请求钻取操作的上下文菜单，如以下代码所示：

```csharp
private void dgrdDisplay_MouseUp(object sender,
    MouseEventArgs e)
{
    // If the user has clicked in a row header,
    // display the context menu.
    if (dgrdDisplay.HitTest(e.X, e.Y).Type ==
        DataGrid.HitTestType.RowHeader)
    {
        dgrdDisplay.ContextMenu.Show(
            dgrdDisplay,
            new Point(e.X, e.Y));
    }
}
```

当用户请求钻取操作时，我们调用 DrillDown 例程，并将其传递所选行的标识值：

```csharp
private void mitemDrillDown_Click(object sender,
    EventArgs e)
{
    // The Text property of the DataGrid has been bound
    // to the strident column of the DataSource row.
    // So, the identity of the selected project will
    // be in the Text property.
    DrillDown(dgrdDisplay.Text);
}
```

请注意，由于我们在 Load 事件期间建立的简单数据绑定，此代码要简单得多，该绑定会将行的主键值绑定到 DataGrid 控件的 Text 属性。

接下来显示的 DrillDown 例程，用所选项目所需任务列表替换 DataGrid 控件中的信息。它使用 Tasks DataTable 的 DataView，通过设置 DataView 的 Filter 属性将其限制为仅所选项目的任务，然后将 DataView 绑定到 DataGrid。我们将在第 6 章中更详细地介绍 DataView 类。

```csharp
private void DrillDown(string strProjident)
{
    // Note which project is being displayed.
    lblProjectName.Text =
        dtabProjects.Rows[
            dgrdDisplay.CurrentCell.RowNumber]["strName"].
        ToString();

    // Create a view of the Tasks table.
    DataView dviewProjectTasks = new DataView(dtabTasks);

    // Set it to display only strProjident tasks.
    dviewProjectTasks.RowFilter =
        "strProjident = '" + strProjident + "'";

    // Bind it to the DataGrid control.
    dgrdDisplay.DataSource = dviewProjectTasks;
}
```

如果用户请求钻取向上操作，代码更简单，只需清除 Label 控件并将项目表重新绑定到 DataGrid，如以下代码所示：

```csharp
private void DrillUp() {
    // Bind the Projects DataTable to the DataGrid control.
    dgrdDisplay.DataSource = dtabProjects;

    // Clear the project name display.
    lblProjectName.Text = string.Empty;
}
```

完成我们的程序还需要另外两个用于支持上下文菜单的例程。第一个例程通过向上下文菜单添加两个可能的选项来初始化它：

```csharp
private void InitContextMenu()
{
    // Add "Drill Down" and "Drill Up" entries
    // to the context menu.
    cmenuDrill.MenuItems.Clear();

    mitemDrillDown.Text = "Drill Down";
    mitemDrillDown.Click +=
        new EventHandler(mitemDrillDown_Click);
    cmenuDrill.MenuItems.Add(mitemDrillDown);

    mitemDrillUp.Text = "Drill Up";
    mitemDrillUp.Click +=
        new EventHandler(mitemDrillUp_Click);
    cmenuDrill.MenuItems.Add(mitemDrillUp);
}
```

第二个例程启用和禁用上下文菜单项，以便用户在已经向下钻取时无法选择“钻取向下”，在已经向上钻取时无法选择“钻取向上”。清单 4.15 显示了程序的结尾。

### 清单 4.15：钻取程序的结尾

```csharp
private void cmenuDrill_Popup(object sender, EventArgs e)
{
    // If already "Up", the user can only go "Down",
    // and vice versa.
    if (dgrdDisplay.DataSource == dtabProjects)
    {
        if (mitemDrillDown.Enabled == true)
        {
            mitemDrillDown.Enabled = false;
        }
        else
        {
            mitemDrillDown.Enabled = false;
            mitemDrillDown.Checked = true;
        }
        mitemDrillDown.Enabled = !mitemDrillDown.Enabled;
        mitemDrillUp.Checked = !mitemDrillDown.Checked;
    }
}
```

因此，通过了解如何执行命中测试以确定 DataGrid 控件内的鼠标位置，了解如何获取当前单元格的信息，并充分利用简单和复杂数据绑定，我们可以用最少的代码为应用程序提供钻取功能。

让我们继续解决与 DataGrid 控件相关的另一个用户输入挑战：就地编辑。

## 4.4.9 提供就地编辑功能

.NET Compact Framework DataGrid 控件仅用于显示。与其桌面版不同，它不向用户提供任何数据修改功能。为了克服 DataGrid 控件的仅显示限制，您必须自己提供数据修改功能。

您的应用程序必须采取两个步骤来为 DataGrid 控件提供就地编辑功能。

1. 每当用户表示希望修改 CurrentCell 的内容时，显示一个能够接受输入的控件，例如 TextBox，最好是文本已高亮显示。
2. 提供一种机制，让用户指示已完成或正在取消更新。如果请求了更新，则将输入控件的内容移动到 CurrentCell。如果合适，则隐藏输入控件。

在设计就地编辑功能时，请牢记以下几点。

- 您可以以类似于 Microsoft Excel 的方式响应更新请求，即在网格上方永久显示 TextBox 控件。或者，您可以选择仅在数据输入期间将 TextBox 控件临时显示在当前单元格上方。
- 如果您选择仅在更新进行期间显示输入控件，则自动化编辑、更新和取消步骤将会很困难。也就是说，当用户使用 Tab、Tab 或方向键进入新的当前单元格时，要使输入控件自动出现并带有高亮显示的文本，这很棘手。在旧当前单元格正在编辑时，当用户移动到新当前单元格时，也很难更新旧当前单元格。
- 您不需要更新底层数据对象，因为当您更新 DataGrid 控件时，数据绑定会为您完成此操作。

