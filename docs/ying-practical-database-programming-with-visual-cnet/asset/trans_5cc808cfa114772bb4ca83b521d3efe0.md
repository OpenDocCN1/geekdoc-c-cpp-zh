

## 表 6.1 TableAdapter DBDirect 方法

| TableAdapter DBDirect 方法 | 描述 |
| :--- | :--- |
| TableAdapter.Insert | 将新记录添加到数据库，允许您将单个列值作为方法参数传入。 |
| TableAdapter.Update | 更新数据库中的现有记录。Update 方法将原始列值和新列值作为方法参数。原始值用于定位原始记录，新值用于更新该记录。TableAdapter.Update 方法还用于通过将 DataSet、DataTable、DataRow 或 DataRow 数组作为方法参数，将数据集中的更改协调回数据库。 |
| TableAdapter.Delete | 根据作为方法参数传递的原始列值，从数据库中删除现有记录。 |

在本章中，我们只关注数据插入。因此本章仅讨论前两种方法。第三种方法将在第 7 章中讨论。

### 6.1.2 使用 TableAdapter.Update 方法将新记录插入数据库

要使用此方法将数据插入数据库，需要执行以下步骤：

- 1. 通过创建新 DataRow 并将其添加到 Rows 集合中，将新记录添加到所需的 DataTable。
- 2. 将新行添加到 DataTable 后，调用 TableAdapter.Update 方法。您可以通过传递整个 DataSet、DataTable、DataRow 数组或单个 DataRow 来控制要更新的数据量。

为了详细讨论和解释如何使用这两种方法将新记录插入数据库，一个真实示例将非常有帮助。让我们先创建一个新的 Visual Basic.NET 项目来处理这些问题。

## 6.2 使用示例项目 INSERTWIZARD 将数据插入 Microsoft Access 数据库

在上一章的第 5.2 节中，我们对 Visual Studio.NET 中的设计工具和向导（如 DataSet、BindingSource、TableAdapter、数据源窗口、数据源配置窗口和 DataSet 设计器）进行了非常详细的介绍。我们需要使用这些工具，基于上一章开发的 Sample Wizards 项目来开发我们的数据插入示例项目。首先，让我们复制该项目并对其进行一些修改，以获得我们的新项目。以这种方式创建新项目的优势是，您不需要重新执行数据源连接和配置，因为这些工作在上一章中已经完成。

### 6.2.1 基于 SampleWizards 项目创建新项目

打开 Windows 资源管理器，创建一个名为 Chapter 6 的新文件夹，然后浏览到我们的项目 SampleWizards，该项目位于随附 FTP 站点的 DBProjects\Chapter 5 文件夹中（参见第 1 章）。将此项目复制到我们的新文件夹 Chapter 6。将解决方案和项目的名称从 SampleWizards 更改为 InsertWizard。双击 InsertWizard Project.csproj 以打开此项目。

在打开的项目上，执行以下修改以获得我们想要的项目：

- 转到 Project\InsertWizard Project Properties 菜单项以打开项目属性窗口。将程序集名称从 SampleWizards Project 更改为 InsertWizard Project，将默认命名空间从 SampleWizards.Project 更改为 InsertWizard_Project。
- 单击 Assembly Information 按钮打开 Assembly Information 对话框，将 Title 和 Product 更改为 InsertWizard Project。单击 OK 关闭此对话框。

转到 File\Save All 以保存这些修改。现在我们准备为新创建的项目 InsertWizard 开发图形用户界面。

### 6.2.2 应用程序用户界面

如您从上一章所了解，六个窗体窗口充当 SampleWizards 项目的用户界面：LogIn、Selection、Faculty、Course、Student 和 Grid。在这六个窗体窗口中，只有三个包含 Insert 命令按钮，即 Faculty、Course 和 Student。因此，我们需要对这三个窗体进行操作，以将数据插入到我们的数据库中。首先，让我们专注于 Faculty 窗体，以将数据插入到数据库中的 Faculty 表。要向 Faculty 表插入新记录，需要一个单独的用户界面或窗体，以允许我们输入新的教职员工信息。

现在让我们创建另一个新窗体，Insert Faculty 窗体。

### 6.2.3 创建 Insert Faculty 窗体窗口

此 Insert Faculty 窗体的功能是：在项目运行过程中，用户完成正确的登录过程并从 Select 窗体中选择 Faculty Information 后，将显示 Faculty 窗体窗口。当用户单击 Insert 按钮时，Insert Faculty 窗体窗口将出现。此窗体允许用户使用两种不同的方法将数据插入数据库：TableAdapter.Insert() 方法或 TableAdapter.Update() 方法。该窗体还允许用户将所有信息输入到新插入教职员工的相应文本框中。单击 Insert 按钮后，关于教职员工的新记录将被插入数据库。

## 表 6.2 Insert Faculty 窗体的对象

| 类型 | 名称 | 启用 | 文本 | 制表索引 | 下拉样式 |
|---|---|---|---|---|---|
| CheckBox | chkPhoto | True | 教职员工照片 | 2 | |
| GroupBox | GroupBox1 | True | 教职员工照片 | 3 | |
| Label | Label1 | True | 照片名称 | 3.0 | |
| TextBox | txtFacultyName | False | | 3.1 | |
| Label | Label2 | True | 照片位置 | 3.2 | |
| TextBox | txtPhotoLocation | False | 默认位置 | 3.3 | |
| Label | Label3 | True | 方法 | 4 | |
| ComboBox | comboMethod | True | | 5 | DropDownList |
| GroupBox | GroupBox2 | True | | 0 | |
| Label | Label4 | True | 教职员工 ID 和姓名 | 0.0 | |
| TextBox | txtID | True | | 0.1 | |
| Label | Label5 | True | 教职员工姓名 | 0.2 | |
| TextBox | txtName | True | | 0.3 | |
| GroupBox | GroupBox3 | True | 教职员工信息 | 1 | |
| Label | Label6 | True | 标题 | 1.0 | |
| TextBox | txtTitle | True | | 1.1 | |
| Label | Label7 | True | 办公室 | 1.2 | |
| TextBox | txtOffice | True | | 1.3 | |
| Label | Label8 | True | 电话 | 1.4 | |
| TextBox | txtPhone | True | | 1.5 | |
| Label | Label9 | True | 学院 | 1.6 | |
| TextBox | txtCollege | True | | 1.7 | |
| Label | Label10 | True | 电子邮件 | 1.8 | |
| TextBox | txtEmail | True | | 1.9 | |
| Button | cmdInsert | True | 插入 | 6 | |
| Button | cmdSelect | True | 选择 | 7 | |
| Button | cmdCancel | True | 取消 | 8 | |
| Button | cmdBack | True | 返回 | 9 | |
| PictureBox | PhotoBox | True | | | |
| Form | InsertFacultyForm | True | CSE_DEPT 插入教职员工窗体 | | |

但是，如果用户在完成此插入之前想要重新输入这些信息，可以使用 Cancel 按钮，所有输入的信息都将被清除。Select 按钮用于通过检索新插入的数据来验证此数据插入。Back 按钮用于允许用户返回到 Selection 窗体以执行其他数据操作。

转到 Project > Add Windows Form 菜单项以打开 Add New Item 对话框。从 Templates 框中选择 Windows Form，并将 Insert Faculty Form.cs 输入到 Name 框中作为此新窗体的名称。然后单击 Add 按钮将此窗体添加到我们的项目中。将表 6.2 中显示的项目添加到此窗体。

除了表 6.2 中显示的 Faculty 属性外，还应设置窗体的以下属性：

- AcceptButton: **cmdInsert**（将 Insert 按钮选为默认按钮）
- StartPosition: **CenterScreen**（运行时将窗体定位在屏幕中心）

复选框 chkPhoto 用于允许用户选择要插入的教职员工照片，包括教职员工照片的名称和该照片的位置（如果需要）。选中此复选框表示，如果此数据插入操作成功，将包含并显示教职员工照片。此外，用户需要提供照片的

