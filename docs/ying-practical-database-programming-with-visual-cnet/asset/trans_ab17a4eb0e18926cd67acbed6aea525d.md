

![](img/11be9e4dde15044cb2e8250d8afd8922_495_0.png)

图 6.23 带教师照片的数据验证测试状态。

打开“插入教师窗体”窗口，选中“教师照片”复选框，并将此路径输入到“照片位置”文本框中。使用上面列出的合适新教师信息完成所有其他文本框，然后单击“插入”按钮将此新记录插入数据库。现在单击“返回”按钮关闭“插入教师窗体”窗口。从“组合名称”框中选择新插入的教师成员 Ali Mhamed，并单击“教师窗体”窗口中的“选择”按钮以验证此数据插入。您的运行结果应与图 6.23 所示一致。

从“教师窗体”和“选择窗体”窗口中先单击“返回”按钮，再单击“退出”按钮以终止项目。我们的数据插入项目非常成功！如果您愿意，可以测试在没有教师照片的情况下插入新教师记录。对于这种情况，将显示一个 MessageBox 以指示找不到教师照片。

已完成的项目 InsertWizard Project 位于随附 FTP 站点的文件夹 DBProjects\Chapter 6 中（参见第 1 章）。在下一节中，我们将讨论如何使用 SQL Server 数据库向数据库插入新数据。

## 6.3 使用示例项目 SQLINSERTWIZARD 将数据插入 SQL Server 数据库

在本节中，我们讨论如何将数据插入 SQL Server 数据库。基本上，将数据插入 Microsoft Access 或 SQL Server 数据库之间没有显著区别。对于这两种数据库，都可以使用上一节讨论的 TableAdapter 类提供的任一方法，例如 TableAdapter.Insert() 或 TableAdapter.Update()，将新记录插入数据库。这两个数据库之间的一个小区别是，您不能使用 TableAdapter 调用存储过程将新记录插入 Microsoft Access 数据库（您可以通过执行 ExecuteNonQuery() 方法使用运行时对象方法来做到这一点）；但是，您可以使用 TableAdapter 为 SQL Server 数据库做到这一点。在本部分中，我们首先专注于使用两个 TableAdapter 方法进行数据插入，然后在下一部分讨论如何使用存储过程方法插入数据。

由于将数据插入 Microsoft Access 数据库与将数据插入 SQL Server 数据库相似，我们仅对将数据插入后者提供快速回顾。本项目将仅强调两个数据库之间插入数据的差异。

像上一节一样，为了节省时间和空间，我们希望修改现有项目来执行此数据插入任务。为此，打开我们在第 5 章开发的名为 SelectWizard Project 的现有项目（您可以在随附 FTP 站点的文件夹 DBProjects\Chapter 5 中找到此项目，参见第 1 章）。在该项目中，使用了 SQL Server 数据库。SQL Server 2005 Express SP2 数据库文件 CSE_DEPT.mdf 已设置并连接到该项目。因此，如果我们修改该项目以创建新项目来在下一节执行数据插入，则不需要执行任何数据库连接和配置工作。

## 6.3.1 修改现有项目以获取新数据插入项目

打开 Windows 资源管理器，如果尚未创建文件夹 Chapter 6，请创建它。然后从随附 FTP 站点的文件夹 DBProjects\Chapter 5 中浏览到我们的项目 SelectWizard Project（参见第 1 章），并将此项目复制到我们的新文件夹 Chapter 6。将解决方案和项目的文件夹名称从 SelectWizard 更改为 SQLInsertWizard；还将项目名称从 SelectWizard.csproj 更改为 SQLInsertWizard.csproj，然后双击 SQLInsertWizard.csproj 打开此项目。

在打开的项目上，执行以下修改以获得我们想要的项目：

- 转到“项目 | SQLInsertWizard 项目属性”菜单项以打开项目属性窗口。分别将程序集名称从 SelectWizard 更改为 SQLInsertWizard，将默认命名空间从 SelectWizard 更改为 SQLInsertWizard。

- 单击“程序集信息”按钮打开“程序集信息”对话框，将标题和产品更改为 SQLInsertWizard。单击“确定”关闭此对话框。

转到“文件 | 全部保存”以保存这些修改。现在我们需要向新项目添加一个名为 InsertCourseForm 的新图形用户界面，以执行所选教师的新课程插入。但是，在做之前，首先需要修改此项目中一些与项目相关的配置文件的命名空间，因为我们复制了一个现有项目而没有更改这些文件的命名空间。您可能遇到的可能错误是：要么无法打开任何图形用户界面，例如“登录窗体”、“教师窗体”或“课程窗体”窗口，要么在编译项目时会出现一些编译错误。所有这些错误都是由于更改了项目名称，导致现有项目与新项目之间的命名空间不匹配所引起的。在 C# 中，每个项目应位于不同的命名空间下，命名空间的名称等于项目的名称。由于我们修改了项目名称但未触及这些文件内部的命名空间，因此出现了一些命名空间不匹配的编译错误。

要修复此命名空间不匹配错误，我们需要执行以下修改：

- 将每个源文件的命名空间从 SelectWizard 更改为 SQLInsertWizard。为此，通过打开每个窗体的代码窗口打开每个类（如 Login.cs、Grids.cs、Facultys.cs、Course.cs、Selection.cs 和 Students.cs）的源文件；然后将命名空间更改为 SQLInsertWizard。

- 将每个窗体的 Designer.cs 文件的命名空间从 SelectWizard 更改为 SQLInsertWizard。为此，尝试通过打开设计器窗口（图形用户界面）打开以下窗体窗口，例如 Login.cs、Grids.cs、Facultys.cs 和 Course.cs。然后从“错误消息”窗口单击“转到代码”链接以打开设计器窗口的代码窗口。要识别这些不匹配的命名空间，请转到“编辑 | 查找 | 查找”菜单项以打开“查找和替换”对话框，如图 6.24 所示。

将 SelectWizard 输入“查找内容”框，并从“查找范围”框中选择“当前文档”。展开“查找选项”复选框，同时选中“区分大小写”和“仅查找整个字”复选框。单击“查找下一个”按钮尝试查找这些不匹配的命名空间。当找到不匹配的命名空间时，单击“快速替换”选项卡，然后将 SQLInsertWizard 输入“替换为”框。然后您可以单击“替换”按钮或“全部替换”按钮执行这些替换。对上述列出的所有窗体执行此替换。现在，如果您尝试打开每个设计器窗口，可以毫无问题地打开。

- 将项目文件 Program.cs 的命名空间从 SelectWizard 更改为 SQLInsertWizard。为此，双击该文件打开它，然后将位于该项目文件首行的 SelectWizard 替换为 SQLInsertWizard。现在，如果您尝试生成此新项目，一切正常，所有编译错误都已消失。

现在我们准备向这个新项目添加另一个图形用户界面 InsertCourseForm，以执行所选教师的新课程插入功能。

## 6.3.2 创建新窗体窗口以向课程窗体插入数据

在我们的新项目 SQLInsertWizard 中，课程窗体窗口包含一个名为 Insert 的按钮。我们想使用该按钮将新课程记录插入数据库中的 Course 表。为此，我们需要创建一个名为 InsertCourseForm 的新窗体窗口

