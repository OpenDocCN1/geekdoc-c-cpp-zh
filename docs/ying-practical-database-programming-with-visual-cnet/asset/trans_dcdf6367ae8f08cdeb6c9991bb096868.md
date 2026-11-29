

在我们关闭 SQL Server Management Studio 之前，强烈建议恢复从示例数据库中删除的所有记录。要执行此恢复操作，您需要按以下顺序执行以下操作：

- 1. 通过将删除的教师记录添加到 Faculty 表中来恢复 Faculty 表，如表 8.7 所示。
- 2. 通过将删除的登录记录添加到 LogIn 表中来恢复 LogIn 表，如表 8.8 所示。
- 3. 通过将删除的教师教授的课程添加到 Course 表中来恢复 Course 表，如表 8.9 所示。
- 4. 通过将相关学生选修的删除课程添加到 StudentCourse 表中来恢复 StudentCourse 表，如表 8.10 所示。

有些读者可能已经注意到以下有趣的点：虽然我们开发了代码来在删除操作后清理所有七个文本框的内容，但是，看起来那些代码不起作用，存储在这些七个文本框中的删除教师信息仍然存在。这是什么原因？我们的代码有问题吗？试着思考一下并自己找到解决方案。是的，答案很简单。这是基于 Windows 和基于 Web 的应用程序之间存在的显著差异，因为我们的项目 SQLWebUpdateDelete 将在服务器端运行，并且每次从客户端执行操作时，服务器都会发送回一个刷新的 Faculty 页面。执行删除操作后，服务器仍然会发送回一个包含七个文本框中原始教师信息的刷新页面到客户端。

完整的 Web 应用程序项目 SQLWebUpdateDelete 可以在随附 FTP 站点的 DBProjects/Chapter 8 文件夹中找到（参见第 1 章）。

## 8.6 使用 LINQ to SQL 查询开发 ASP.NET Web 应用程序

在本节中，我们提供了一个通过 Web 页面针对示例数据库进行添加、修改和删除数据的基本端到端 LINQ to SQL 场景。如您所知，LINQ to SQL 查询不仅可以执行数据选择，还可以执行数据插入、更新和删除。标准的 LINQ to SQL 查询包括：

- Select（选择）
- Insert（插入）
- Update（更新）
- Delete（删除）

要执行这些操作或查询中的任何一项，我们需要使用实体类和 DataContext，我们在第 4 章的第 4.6.1 节中讨论过，用于在示例数据库中执行 LINQ to SQL 操作。我们已经在该节中创建了一个控制台项目 QueryLINQSQL 来说明如何使用 LINQ to SQL 在示例数据库 CSE_DEPT.mdf 中执行数据查询，例如数据选择、插入、更新和删除。但是，在本节中，我们希望通过添加图形用户界面来创建一个基于 Web 的项目 SQLWebLINQ，以通过 Web 页面使用 LINQ to SQL 查询在示例数据库 CSE_DEPT.mdf 中执行数据选择、数据插入以及数据更新和删除操作。现在让我们执行以下步骤来创建我们的新项目 SQLWebLINQ：

- 1. 创建一个新的基于 Web 的 Visual C# 项目并将其命名为 SQLWebLINQ。
- 2. 创建一个新的 Web 窗体页面，包含 (1) 五个按钮控件：Select、Insert、Update、Delete 和 Exit；(2) 八个 TextBox 控件；(3) 一个 DropDownList 控件；以及 (4) 一个 Image Box 控件。
- 3. 通过在“解决方案资源管理器”窗口中右键单击我们的新项目，选择“添加引用”项并向下滚动列表，从列表中选择 System.Data.Linq 项并单击“确定”按钮，向此新项目添加 System.Data.Linq 引用。
- 4. 在 Faculty 页面文件顶部添加以下指令：
  - a. Using System.Data.Linq;
  - b. Using System.Data.Linq.Mapping;
- 5. 按照第 4 章第 4.6.1 节中列出的步骤，使用对象关系设计器创建实体类。本项目使用的数据库是 CSE_DEPT.mdf，位于文件夹 C:\database\SQLServer 中。打开“服务器资源管理器”窗口，如果此数据库尚未添加到我们的项目中，则通过右键单击“数据连接”项并选择“添加连接”来添加此数据库。
- 6. 我们需要创建五个实体类，每个实体类都与示例数据库中的一个数据表关联。从“服务器资源管理器”窗口拖动每个表并将其放置在对象关系设计器画布上。映射文件的名称是 CSE_DEPT.dbml。确保将此名称输入到对象关系设计器的“名称”框中。

现在让我们开始本项目的编码过程。由于我们需要使用 Select 按钮的 Click 方法来验证我们的数据插入和数据更新及删除操作，因此我们需要将编码过程分为以下四个部分：

- 1. 创建 DataContext 类的新对象并进行一些初始化编码。
- 2. 开发 Select 按钮 Click 方法的代码，以使用 LINQ to SQL 查询检索所选教师信息。
- 3. 开发 Insert 按钮 Click 方法的代码，以使用 LINQ to SQL 查询插入新教师成员。
- 4. 开发 Update 按钮 Click 方法的代码，以使用 LINQ to SQL 查询更新所选教师成员。
- 5. 开发 Delete 按钮 Click 方法的代码，以使用 LINQ to SQL 查询删除所选教师成员。

在开始编码过程之前，首先让我们创建一个新的 Web 窗体页面作为我们的图形用户界面来执行这些数据操作。

## 8.6.1 创建新 Web 窗体页面

在新创建的 Web 站点项目 SQLWebLINQ 中，单击“查看设计器”按钮以打开默认 Web 页面 Default.aspx，并将表 8.11 中列出的组件添加到此 Web 页面中。您完成的 Web 页面应与图 8.50 所示的一致。

## 表 8.11 教师 Web 页面上的控件

| 类型 | ID | 文本 | TabIndex | BackColor | 字体 |
|---|---|---|---|---|---|
| Label | Label1 | CSE DEPT 教师页面 | 0 | | 粗体/大号 |
| Image | PhotoBox | | 22 | | |
| Label | Label2 | 教师照片 | 1 | | 粗体/较小 |
| TextBox | txtPhoto | | 2 | | |
| Label | Label3 | 教师姓名 | 3 | | 粗体/较小 |
| DropDownList | ComboName | | 4 | | |
| Label | Label3 | 教师 ID | 5 | | 粗体/较小 |
| TextBox | txtID | | 6 | | |
| Label | Label4 | 姓名 | 7 | | 粗体/较小 |
| TextBox | txtName | | 8 | | |
| Label | Label5 | 职称 | 9 | | 粗体/较小 |
| TextBox | txtTitle | | 10 | | |
| Label | Label6 | 办公室 | 11 | | 粗体/较小 |
| TextBox | txtOffice | | 12 | | |
| Label | Label7 | 电话 | 13 | | 粗体/较小 |
| TextBox | txtPhone | | 14 | | |
| Label | Label8 | 学院 | 15 | | 粗体/较小 |
| TextBox | txtCollege | | 16 | | |
| Label | Label9 | 电子邮件 | 17 | | 粗体/较小 |
| TextBox | txtEmail | | 18 | | |
| Button | cmdSelect | 选择 | 19 | | 粗体/较小 |
| Button | cmdInsert | 插入 | 20 | | 粗体/较小 |
| Button | cmdUpdate | 更新 | 21 | | 粗体/较小 |
| Button | cmdDelete | 删除 | 22 | | 粗体/较小 |
| Button | cmdExit | 退出 | 23 | | 粗体/较小 |

开发此 Web 页面的一个关键点是：在从“工具箱”窗口拖动每个控件并将其放置在 Web 窗体页面后，必须使用 FormatPosition 菜单项将大多数控件的 Position 属性设置为 Absolute。这些控件包括所有 TextBox、DropDownList、Image 控件和按钮控件。您还需要将 StyleBlock 属性中的行高大小设置为 5 px，以便此 Web 页面对齐每个标签，使它们在垂直方向上相等。

另一点是：您不应使用“复制/粘贴”菜单项来创建这些按钮。相反，您需要通过从“工具箱”窗口拖动每个按钮并将其放置在此页面上，逐个创建这些按钮。否则，每个按钮与其事件方法之间的关系可能会丢失。

最后，您需要使用 FormatFont 菜单项将所有标签控件的 Text 属性的字体大小设置为较小。现在让我们开始我们的编码过程。

## 8.6.2 创建 DataContext 类的新对象

我们需要创建此 DataContext 类的新对象，因为我们需要使用此对象连接到示例数据库以执行数据查询。我们已连接

