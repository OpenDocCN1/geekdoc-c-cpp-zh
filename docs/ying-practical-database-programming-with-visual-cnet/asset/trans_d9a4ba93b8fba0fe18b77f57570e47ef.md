

## 7.6 使用运行时对象更新和删除 SQL Server 数据库中的数据

现在，我们先开发示例项目 SQLUpdateDeleteRTObject，以使用运行时对象方法更新和删除 SQL Server 数据库中的数据。回顾在第 5 章的第 5.19.2.3 节到第 5.19.2.7 节中，我们讨论了如何使用运行时对象方法为 Faculty、Course 和 Student 窗体选择数据。对于 Faculty 窗体，执行常规运行时选择查询；对于 Course 窗体，开发运行时连接表选择查询。对于 Student 表，使用存储过程来执行运行时数据查询。

同样，在本部分中，我们将此讨论分为两个部分：

- 1. 使用运行时对象方法从 Faculty 窗体窗口更新和删除 Faculty 表中的数据。
- 2. 使用运行时存储过程方法从 Faculty 窗体更新和删除 Faculty 表中的数据。

为了避免代码重复，我们将修改在第 6 章中开发的名为 SQLInsertRTObject 的现有项目，以创建本节使用的新项目 SQLUpdateDeleteRTObject。

打开 Windows 资源管理器，如果尚未创建，则新建一个名为 Chapter 7 的文件夹，然后浏览到文件夹 DBProjects（第 6 章位于随附的 FTP 站点，参见第 1 章），并将项目 SQLInsertRTObject 复制到我们刚创建的新文件夹 C:\Chapter 7 中。将项目名称从 SQLInsertRTObject 更改为 SQLUpdateDeleteRTObject。双击 SQLUpdateDeleteRTObject.csproj 以打开此项目。

在打开的项目上，执行以下修改以获得我们想要的项目：

- * 转到“项目 | SQLUpdateDeleteRTObject 属性”菜单项以打开项目属性窗口。分别将程序集名称和默认命名空间从 SQLInsertRTObject 更改为 SQLUpdateDeleteRTObject。
- * 单击“程序集信息”按钮以打开“程序集信息”对话框，并将标题和产品更改为 SQLUpdateDeleteRTObject。单击“确定”关闭此对话框。
- * 使用“查找和替换”对话框将所有项目文件的项目命名空间从 SQLInsertRTObject 更改为 SQLUpdateDeleteRTObject。

转到“文件 | 保存全部”以保存这些修改。现在，我们已准备好基于新项目 SQLUpdateDeleteRTObject 开发图形用户界面。

### 7.6.1 更新 SQL Server 数据库中 Faculty 表的数据

首先，让我们讨论更新 SQL Server 数据库中 Faculty 表的数据。要更新 Faculty 数据表中的数据，我们不需要添加任何新的窗体窗口，可以使用 Faculty 窗体窗口作为用户界面。但是，我们需要执行以下四个步骤来修改此项目：

- 1. 修改当前的 Faculty 窗体窗口。
- 2. 修改 Faculty 窗体和插入 Faculty 窗体代码窗口中的代码。
- 3. 开发更新数据的代码。
- 4. 验证数据更新。

首先，我们需要修改 Faculty 窗体，使其适合我们的数据更新。

### 7.6.1.1 修改 Faculty 窗体窗口

回顾在上一章为项目 SQLInsertRTObject 开发 Faculty 窗体时，该窗体中开发了五个标签来存储教职员工信息。为了更新 Faculty 表中的记录，我们需要一种方法将新的教职员工候选信息输入到某些控件中，并稍后更新该记录。文本框是接收和存储一段新教职员工信息的良好候选项。因此，我们需要做的第一件好事是将这五个标签全部替换为五个文本框控件，并在“教职员工信息”组框中再添加一个文本框（教职员工姓名文本框），因为我们可以在不触及 faculty_id 列的情况下，使用六段新信息来更新一名教职员工。

修改此 Faculty 窗体窗口的一个好且简单的方法是：首先从当前 Faculty 窗体窗口中删除所有控件，然后从本章开发的项目 SQLUpdateDeleteWizard 的 Faculty 窗体窗口中复制所有控件，并将其粘贴到当前 Faculty 窗体窗口中。为此，首先通过单击“编辑 | 全选”，然后单击“编辑 | 删除”菜单项，从当前 Faculty 窗体窗口中删除所有控件。接下来，打开项目 SQLUpdateDeleteWizard 及其 Faculty 窗体窗口，选择“编辑 | 全选”，然后选择“编辑 | 复制”以从该 Faculty 窗体窗口复制所有控件。现在打开我们当前的 Faculty 窗体窗口，转到“编辑 | 粘贴”菜单项将其粘贴到当前窗体中。您完成的 Faculty 窗体窗口应与图 7.13 所示的一致。

![](img/11be9e4dde15044cb2e8250d8afd8922_602_0.png)

图 7.13 修改后的 Faculty 窗体窗口。

请注意，执行此复制-粘贴操作时，属于项目 SQLUpdateDeleteWizard 的对象 FacultyBindingSource 也会被复制并粘贴到 Faculty 窗体中。删除此对象，因为我们在此项目中不需要它。

### 7.6.1.2 修改 Faculty 窗体中的原始代码

Faculty 窗体的代码修改可分为两部分：(1) 用存储教职员工信息的字段级标签数组 FacultyLabel[] 替换为文本框数组 FacultyTextBox[]，以及 (2) 修改与这些文本框相关的代码。

让我们从第一部分开始此修改。打开 Faculty 窗体窗口的代码窗口，并将字段级标签集合 FacultyLabel 更改为文本框集合 FacultyTextBox。您完成的文本框集合 FacultyTextBox 应如下所示：

```
private TextBox[] FacultyTextBox = new TextBox[7];
```

第二部分的代码修改涉及三个用户定义方法中的代码：FillFacultyTable()、MapFacultyTable() 和 FillFacultyReader()。打开这些方法，并对这些方法执行图 7.14 中所示的以下修改。所有修改后的代码均已以粗体突出显示。

让我们仔细看看这些修改，了解它们的工作原理。

- A. 在用户定义方法 FillFacultyTable() 中，将 Faculty 标签数组替换为 FacultyTextBox 数组。同时将类名从 Label 更改为 TextBox。对方法 FillFacultyReader() 内部的代码执行相同的修改，如图 7.14 中的步骤 E 所示。
- B. 将用户定义方法 MapFacultyTable() 中的传递参数对象从标签数组 FacultyLabel 更改为文本框数组 FacultyTextBox。对方法 FillFacultyReader() 内部的代码执行相同的修改，如图 7.14 中的步骤 F 所示。
- C. 在 foreach 循环内，将标签数组 FacultyLabel 更改为文本框数组 FacultyTextBox。
- D. 将用户定义方法 MapFacultyTable() 中的名义传递参数对象从标签数组 FacultyLabel 更改为文本框数组 FacultyTextBox。将 FacultyTextBox 数组的下界扩展到 1，因为我们需要在数据库中更新六段教职员工信息。同时，用六个文本框对象替换六个标签对象，并将其分配给 Faculty 窗体窗口中的关联文本框控件。
- E. 在 FillFacultyReader() 方法的 For 循环内，将标签数组 FacultyLabel 更改为文本框数组 FacultyTextBox。

请注意，在项目运行时，某些按钮可能无响应于您的单击。这些按钮可能包括“选择”、“后退”和“插入”按钮。这是因为我们从此 Faculty 窗体窗口中删除了所有原始控件，并将另一个项目 SQLUpdateDeleteWizard 中的 Faculty 窗体的所有控件复制并粘贴到此 Faculty 窗体中。每个按钮及其委托方法之间的关系也随着我们删除 Faculty 窗体中的那些原始控件而被移除。要修复这些错误，我们可以逐个重新建立每个按钮及其方法之间的委托关系。只需双击每个按钮以打开其委托方法，并将旧方法中的代码移动到新方法中。您也可以更改新打开方法的名称

