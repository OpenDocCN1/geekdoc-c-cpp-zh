

![](img/11be9e4dde15044cb2e8250d8afd8922_277_0.png)

图 5.15 数据集设计器示例。

除了上述提到的多种编辑功能外，你还可以使用数据集设计器执行以下常用数据操作：

- 配置：通过修改 TableAdapter 的默认方法（如 Fill() 和 GetData()）来配置和生成数据操作，例如构建数据查询。
- 删除：删除整个表。
- 重命名：重命名表。
- 预览数据：以网格格式查看表的内容。

“预览数据”是一个非常强大的工具，它允许用户预览数据表的内容。图 5.16 显示了一个数据表示例——Faculty 表。要打开此 Faculty 表的预览，请右键单击 Faculty 表，从弹出菜单中选择“预览数据”项，然后单击“预览”按钮。

基于上述讨论，可以看出 DataSet Designer 是一个强大的工具，可帮助用户设计和操作添加到其项目中的数据源。但这还不够！我说这是因为 DataSet Designer 还有一个重要功能：它允许用户将任何缺失的表添加到项目中。

当然，在使用 DataSet Designer 开发数据驱动应用程序的正常情况下，你不应该遇到这种问题。但在某些情况下，你可能忘记添加数据表，或者添加了错误的表（根据我的经验，选择了错误数据源的学生经常会发生这种情况）。你需要先删除错误的表，然后添加正确的表，使用此功能添加遗漏的表。

![](img/11be9e4dde15044cb2e8250d8afd8922_278_0.png)

| faculty_id | full_name | office | phone | college | title | email |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| A529096 | Black Anderson | MTC-218 | 750-378-9987 | 弗吉尼亚理工大学 | 教授 | banderson@college.edu |
| A77987 | Debby Angles | MTC-320 | 750-330-2276 | 芝加哥大学 | 副教授 | dangles@college.edu |
| 866750 | Alicia Brown | MTC-257 | 750-330-6650 | 佛罗里达大学 | 助理教授 | abrown@college.edu |
| 879880 | Ying Bai | MTC-211 | 750-379-1148 | 佛罗里达大西洋大学 | 副教授 | ybai@college.edu |
| 869590 | Sathis Barla | MTC-214 | 750-379-1061 | 南大（圣母大学） | 副教授 | sbarla@college.edu |
| H99118 | Jeff Henry | MTC-336 | 750-330-4650 | 俄亥俄州立大学 | 副教授 | jhenry@college.edu |
| 303460 | Steve Johnson | MTC-118 | 750-330-1116 | 哈佛大学 | 特聘教授 | sjohnson@college.edu |
| K09980 | Jerney King | MTC-324 | 750-379-1280 | 东佛罗里达大学 | 教授 | jking@college.edu |

图 5.16 Faculty 表的预览数据示例。

要添加遗漏的表，只需在设计器表面的空白区域右键单击并选择 AddDataTable。你也可以使用此功能向此 DataSet 添加 TableAdapter、Query 或 Relation。

对 DataSet Designer 的更详细探讨将在第 5.4.3 节中提供。

## 5.3 构建示例数据库项目——使用 SQL Server 数据库的 SelectWizard

迄今为止，我们已介绍了位于 Visual Studio 2008 工具箱和数据源窗口中的大多数设计工具和向导。现在我们将通过一个真实示例，说明如何利用这些工具和向导构建数据驱动应用程序。首先，让我们构建一个名为 SelectWizard 的 Visual C# 项目，这意味着我们要使用 Visual Studio 2008 提供的设计工具和向导来构建此项目。

### 5.3.1 应用程序用户界面

我们在第 5.1 节中使用类似的示例数据驱动应用程序制作了一个数据库项目的演示。该项目由五个窗体组成，标题为 LogIn、Selection、Faculty、Student 和 Course。该项目旨在映射大学中的计算机科学与工程系，并允许用户扫描和浏览有关系统的所有信息，包括教职员工、选定教职员工教授的课程、学生以及相关学生修读的课程。

表 5.2 窗体与数据表的关系

| VB 窗体 | 示例数据库中的表 |
| :--- | :--- |
| LogIn | LogIn |
| Faculty | Faculty |
| Course | Course |
| Student | Student, StudentCourse |

除了 Selection 窗体外，每个窗体都与在第 2 章中开发的示例数据库 CSE_DEPT.mdf 中的一个或两个数据表相关联。每个窗体与表之间的关系如表 5.2 所示。为方便起见，此处再次列出此表。

每个窗体上的控件绑定到 CSE_DEPT 数据库中某些数据表的关联字段。当项目运行时，将通过在数据源向导中配置每个 TableAdapter 时构建的动态 SQL 语句或 LINQ 执行数据查询。检索到的数据将反映在已绑定到这些数据字段的关联控件上。

此示例项目中使用的数据库（在第 2 章中开发）是 SQL Server 2005 Express 数据库，因为它与 SQL Server 2005 数据库兼容，更重要的是，它是免费的，可以从 Microsoft 知识库网站轻松下载。对于此示例项目，你可以使用任何类型的数据库，例如 Microsoft Access、SQL Server 2005 或 Oracle。你只需要在将数据源添加并连接到项目时选择所需的数据源即可。

让我们开始使用五个窗体开发此示例项目。

### 5.3.1.1 LogIn 窗体

首先，创建一个名为 SelectWizard 的新 Visual C# 2008 项目。打开 Visual Studio 2008，转到“文件|新建|项目”项以打开“新建项目”窗口。在“项目类型”窗格中，展开 Visual C# 项，并确保在 Visual C# 项下选择 Windows 项。从“模板”窗格中选择 Windows 窗体应用程序图标，因为我们要创建 C# Windows 应用程序，并在名称文本框中输入 SelectWizard 作为项目名称。通过浏览位置文本框，选择所需文件夹作为保存此项目的位置。在我们的情况中，我们使用根驱动器下的 Book6\Chapter 5 文件夹作为此项目的目标。保持所有其他默认选择不变，因为我们要创建一个名为 SelectWizard 的解决方案来容纳此新项目。单击“确定”按钮以创建此新项目并将其添加到我们的新解决方案中。你完成的“新建项目”窗口应与图 5.17 所示一致。

创建新项目后，将打开默认的 Windows 窗体，如图 5.18 所示。创建此新项目时，将创建并显示四个窗口，它们是：

![](img/11be9e4dde15044cb2e8250d8afd8922_280_0.png)

图 5.17 完成的“新建项目”窗口。

![](img/11be9e4dde15044cb2e8250d8afd8922_280_1.png)

图 5.18 创建新项目窗口。

- Windows 窗体设计器窗口：包含 Windows 窗体对象和文件窗体对象。
- 工具箱窗口：包含用于开发 Visual C# 项目的所有工具和组件。
- 解决方案资源管理器窗口：包含当前解决方案中创建和添加的所有文件和项目。
- 属性窗口：包含所选控件或对象的所有属性。

为此新项目创建并添加了四个文件夹到解决方案资源管理器窗口，它们是：

- 属性：包含所选对象的所有属性。
- 引用：包含系统类、方法和事件的所有命名空间。
- Form1.cs：包含图形用户界面和资源的所有文件。
- Program.cs：包含项目的入口点。

对此窗体执行以下修改：

- 将文件名从 Form1.cs 更改为 LogIn.cs。
- 将 Windows 窗体对象的 Name 属性从 Form1 更改为 LogInForm。
- 将 Windows 窗体的 Text 属性更改为 CSE DEPT LogIn 窗体。

请注意，当你执行第一个操作以更改文件名时，将显示一个 MessageBox 询问你是否更改与此文件相关的所有引用的名称。区别在于，如果你选择“是”，则要更改与此文件相关的所有引用，包括 Windows 窗体对象的名称，从默认的 Form1 更改为 LogIn。单击此 MessageBox 中的“是”以确认我们要进行此更改。

当你执行第二个名称更改时，你可能会发现 Windows 窗体对象的名称已重命名为 LogIn。是的，这是你所做的第一个更改的结果。为了区分此 Windows 窗体对象与文件窗体对象 LogIn.cs，我们更倾向于在 Windows 窗体对象的 LogIn 后添加 Form，从而将其名称设为 LogInForm。

将表 5.3 中显示的控件添加到 LogInForm 窗口。

完成的 LogInForm 窗口应与图 5.19 所示一致。

你应通过从 AcceptButton 属性中选择此按钮，将 LogIn 按钮 cmdLogIn 设为默认按钮。此外，你还需要将窗体的 StartPosition 属性设为 CenterScreen。

| 类型 | 名称 | 文本 | TabIndex |
|---|---|---|---|
| Label | Label1 | 欢迎来到 CSE 系 | 0 |
| Label | Label2 | 用户名 | 1 |
| 文本框 | txtUserName | | 2 |
| Label | Label3 | 密码 | 3 |
| 文本框 | txtPassWord | | 4 |
| 按钮 | cmdLogIn | LogIn | 5 |
| 按钮 | cmdCancel | 取消 | 6 |

