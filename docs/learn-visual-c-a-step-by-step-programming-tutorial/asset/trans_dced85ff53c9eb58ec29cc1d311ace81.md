

## 'Rolodex' Searching of the Books Database

- 我们将修改示例 11-2，以允许搜索以字母表中选定字母开头的作者姓名。为实现搜索，我们将使用“名片簿”方法（借用示例 10-5 的代码）。DataView 对象将包含生成的记录。打开示例 11-2。添加一个 DataView 对象，并将 Table 属性设置为 booksDataSet1.DataTable1（数据集的 DataTable1 表）。我们保留默认名称 dataView1；如果需要，可以更改它。

- 添加一个 BindingSource（默认名称为 bindingSource1）对象，并将 DataSource 属性设置为 dataView1（在“其他数据源”下，然后是 frmBooks 列表实例中查找）。这将为数据视图提供导航功能。

- 由于显示的数据现在将从数据视图对象的绑定源（而非数据集对象）获取，我们需要更改标签控件上的数据绑定：

  - lblAuthor:
    DataBindings Text: bindingSource1.Author

  - lblTitle:
    DataBindings Text: bindingSource1.Title

  - lblISBN:
    DataBindings Text: bindingSource1.ISBN

- 在代码窗口中，将所有 dataTable1BindingSource 实例更改为新的绑定源 bindingSource1。我找到了 9 处需要进行此更改的位置。

- 修改 frmBooks Load 过程中的代码（新增和/或修改的代码已着色）。新代码设置名片簿按钮（两行，每行 13 个按钮 - 参见示例 10-5：private void frmBooks_Load(object sender, EventArgs e) {

```csharp
private void frmBooks_Load(object sender, EventArgs e) {
    int w, l, IStart, t;
    int buttonHeight = 35;
    Button[] rolodex = new Button[26];
    // determine button width (do not round up)
    w = (int)(this.ClientRectangle.Width / 14);
    // center the resulting buttons
    IStart = (int)(0.5 * (this.ClientSize.Width - 13 * w)); l = IStart;
    t = this.ClientSize.Height - 3 * buttonHeight; // create and position 26 buttons
    for (int i = 0; i < 26; i++)
    {
        // create and position new button
        rolodex[i] = new Button();
        rolodex[i].TabStop = false;
        rolodex[i].Text = ((char)(65 + i)).ToString(); rolodex[i].Width = w;
        rolodex[i].Height = buttonHeight;
        rolodex[i].Left = l;
        rolodex[i].Top = t;
        // give cool colors
        // rolodex[i].BackColor = Color.Blue;
        rolodex[i].ForeColor = Color.Yellow;
        // add button to form
        this.Controls.Add(rolodex[i]);
        // add event handler
        rolodex[i].Click += new System.EventHandler(this.Rolodex_Click); // next left
        l += w;
        if (i == 12)
        {
            // move to next row
            l = IStart;
            t += buttonHeight;
        }
    }
    // TODO: This line of code loads data into the 'booksDataSet1.DataTable1' table. You can move, or remove it, as needed.
    this.dataTable1TableAdapter.Fill(this.booksDataSet1.DataTable1);
    // TODO: This line of code loads data into the 'booksDataSet1.Titles' table. You can move, or remove it, as needed.
    this.titlesTableAdapter.Fill(this.booksDataSet1.Titles);
    btnFirst.PerformClick();
}
```

- 在 Rolodex_Click 过程中使用此代码（全部为新代码）。在此过程中，我们使用 RowFilter 条件来查找以所选字母按钮开头的作者名称的第一次出现。

```csharp
private void Rolodex_Click(object sender, EventArgs e) {
    Button buttonClicked = (Button)sender;
    if (buttonClicked.Text != "Z")
    {
        dataView1.RowFilter = "Author >= '" + buttonClicked.Text + "' and Author < '" + ((char)((int)Convert.ToChar(buttonClicked.Text) + 1)).ToString() + "'";
    }
    else
    {
        dataView1.RowFilter = "Author >= 'Z'";
    }
    bindingSource1.MoveFirst();
    UpdateTitle();
}
```

让我们仔细看看这段代码。首先确定 **buttonClicked**，然后根据该按钮的 **Text** 属性建立 **RowFilter** 值（注意所有字母都用单引号括起来）。例如，如果按下 B，则 **RowFilter** 为：`dataView1.RowFilter = "Author >= 'B' and Author < 'C'"`；生成的数据视图将仅包含作者姓氏以字母 B 开头的书籍。请注意，字母 Z 需要其自己的过滤器值，因为 Z 之后没有字母了。

- 保存您的应用程序（保存在 **Example 11-3** 文件夹中，位于 **LearnVCS\VCS Code\Class 11** 文件夹中）。

![](img/da3db8c23c9184c7b36b2733f0aad18a_1244_0.png)

测试其操作。它显示为：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1244_1.png)

请注意，一旦程序找到以所选字母开头的作者名称的第一次出现，您可以使用导航按钮在数据视图的筛选记录之间移动。如果我单击 'L'，我将看到：

## 复杂数据绑定

在之前的示例中，我们已将单个字段值绑定到控件中的单个属性。此过程称为简单数据绑定。我们还可以将整个数据源（数据集或数据视图中的表）绑定到控件。此过程称为复杂数据绑定。我们将简要介绍两种支持复杂数据绑定的控件：列表框控件和数据网格视图控件。

我们之前见过列表框控件：在工具箱中：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1247_0.png)

### 在窗体上（默认属性）：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1247_1.png)

此控件提供用户可选择的一系列项目。列出的项目属于 Items 集合。

使用复杂数据绑定时，列表框的 Items 集合可以绑定到数据库表中的特定字段。为此，请执行以下步骤：

- 使用本章概述的过程建立数据集或数据视图对象。
- 将列表框控件的 DataSource 属性设置为相应的数据对象。
- 将列表框控件的 DisplayMember 属性设置为所需字段，以填充 Items 集合。

例如，假设我们有一个针对 books.accdb 中 Titles 表的 DataSet 对象 (myDataSet)。通过将列表框控件的 DataSource 属性设置为 myDataSet，并将 DisplayMember 属性设置为 Titles.Title（Title 字段），列表框将显示数据库中每本书的标题。您将看到：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1247_2.png)

您将看到：

数据网格视图控件功能更强大。它位于工具箱的“数据”选项卡中：在工具箱中：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1248_0.png)

### 在窗体上（默认属性）：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1248_1.png)

此控件可以显示整个数据库表（甚至是代码生成的数据集）。然后可以按需编辑表格。

就其功能而言，DataGridView 控件独树一帜。它本质上是一个独立的、功能强大的程序。我们将只探讨如何使用它来显示数据。有关使用 DataGridView 控件的完整详细信息，请参阅 Visual C# 参考资料和其他来源。要在网格视图控件中显示数据，请执行以下步骤：

- 使用本章概述的过程建立数据集或数据视图对象。
- 将数据网格控件的 DataSource 属性设置为相应的数据对象。
- 将数据网格控件的 DataMember 属性设置为要显示的所需表。

例如，假设我们有一个针对 books.accdb 中 Titles 表的 DataSet 对象 (myDataSet)。通过将数据网格控件的 DataSource 属性设置为 myDataSet，并将 DataMember 属性设置为 Titles，数据网格将显示整个 Titles 表。您将看到：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1248_2.png)

## Web 应用程序

我们都知道，互联网已成为日常生活的一部分。Visual C# 的一个优秀功能是 Web 窗体的概念。通过 Web 窗体，我们可以构建在 Internet 上运行的应用程序（即 Web 应用程序）。Web 应用程序与我们一直在构建的 Windows 应用程序不同。用户（客户端）向服务器计算机发出请求。服务器生成一个网页（HTML 格式）并将其返回到客户端计算机，以便使用浏览器软件查看。

Web 应用程序在 Visual C# 中使用一种称为 ASP.NET（Active Server Pages .NET）的技术构建。ASP.NET 是用于构建 Web 应用程序的早期技术的改进版本。在过去，要构建动态 Web 应用程序，需要使用各种编程技术的混合体。网页是用 HTML 生成的（是的，与第 10 章中用于编写帮助文件的 HTML 相同），而编程则使用 ASP（Active Server Pages）和 VB Script（一种基于 Visual Basic 的脚本语言）完成。

使用 ASP.NET，构建 Web 应用程序的过程与构建 Windows 应用程序的过程相同。要构建 Web 应用程序，我们从一个窗体开始，添加 Web 控件，并为 Web 控件事件编写代码。有一个可视化项目组件显示控件，以及一个包含事件过程和一般过程与函数的代码组件。

与之前学习的数据库应用程序一样，学习 Web 应用程序本身就是一门课程。在这些笔记中，我们介绍 Web 应用程序的概念。您可以使用新的编程技能深入研究有关 ASP.NET 和 Web 应用程序的更高级参考资料。在此，我们介绍几个 Web 应用程序主题：

- 阐述使用 Web 窗体构建 Web 应用程序所采用的方法。
- 讨论 Web 窗体控件及其与 Windows 对应控件的区别。
- 通过一些示例演示构建 Web 应用程序的过程。

在开始之前，您可能会问自己：构建 Visual C# Windows 应用程序如此简单，并且可以轻松部署到用户群，为什么我需要 Web 应用程序？这是一个好问题，答案是您可能永远不需要构建 Web 应用程序。让我们简要比较一下 Web 应用程序和 Windows 应用程序。

Web 应用程序最大的优势与部署和维护相关。Web 应用程序可以同时被成千上万（甚至数百万）用户使用。他们只需通过 Web 浏览器访问您的应用程序，并使用它来执行编程任务。当您需要修改或更改应用程序时，只需更改服务器上的应用程序，整个用户群将立即使用升级版本。电子商务系统、在线预订系统和在线数据检索系统都是明显的 Web 应用程序。

某些浏览器会限制 Web 应用程序的性能。某些网页对不同用户可能显示不同。这可能会导致用户困惑。Web 应用程序的性能可能取决于网络连接而变慢。Web 应用程序不适合功能强大的图形程序，例如游戏或 CAD（计算机辅助设计）。

