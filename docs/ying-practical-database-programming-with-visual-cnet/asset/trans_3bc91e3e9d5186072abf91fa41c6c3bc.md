

LINQtoSQLQuery.FacultyForm
cmdUpdate_Click()

```csharp
private void cmdUpdate_Click(object sender, EventArgs e)
{
    Faculty f1 = cse_dept.Faculties.Where(f => f.faculty_name == ComboName.Text).First();
    // updating the existing faculty information
    faculty_name = txtName.Text;
    f1.title = txtTitle.Text;
    f1.office = txtOffice.Text;
    f1.phone = txtPhone.Text;
    f1.college = txtCollege.Text;
    f1.email = txtEmail.Text;
    cse_dept.SubmitChanges();
    ComboName.Items.Clear();
    UpdateFaculty();
}
```

图 7.46 更新按钮单击事件方法的代码。

- B. 通过将关联文本框中当前存储的值赋给示例数据库中 Faculty 表的每个列，更新所选教职员工的所有六个列。
- C. 此数据更新仅在执行 SubmitChanges() 方法后才能发生。
- D. 清理 ComboName 组合框控件，并执行用户定义的 UpdateFaculty() 方法以刷新该控件中存储的已更新教职员工。

现在可以运行项目，为所选教职员工（如 Ying Bai）执行数据更新，更新信息如下：

- Peter Bai 教职员工姓名文本框
- Distinguished Professor 头衔文本框
- MTC-228 办公室文本框
- 750-378-1223 电话文本框
- University of Main 学院文本框
- pbai@college.edu 电子邮件文本框

此更新后，可以单击“选择”按钮确认数据更新是否成功。请记住，需要将所选教职员工的更新信息恢复为原始信息，以保持示例数据库整洁完整。执行此恢复的一个好方法是再次运行此项目，并为已更新的教职员工 Ying Bai 使用以下更新信息执行另一次更新：

- Ying Bai 教职员工姓名文本框
- 副教授 头衔文本框
- MTC-211 办公室文本框
- 750-378-1148 电话文本框
- Florida Atlantic University 学院文本框
- ybai@college.edu 电子邮件文本框

接下来，我们来编写数据删除操作的代码。

## 7.9.4 开发删除按钮单击事件方法的代码

双击“教职员工窗体”中的“删除”按钮以打开其单击事件方法，并将图 7.47 所示的代码输入该方法中。让我们仔细查看这段代码，了解其工作原理。

- A. 使用 from、where 和 select 三个子句创建并初始化 LINQ 查询。范围变量 f1 从 Faculty 中选中，它正是我们实体类 Faculty 的一个实例，而 Faculty_name 用作此查询的查询条件。与所选教职员工（faculty_name）相关的所有信息都将被检索并存储在查询变量 faculty 中。Single 表示仅查询单条记录。
- B. 执行系统方法 DeleteOnSubmit() 以启动对教职员工实例 Faculties 的删除操作。
- C. 执行另一个系统方法 SubmitChanges() 以在示例数据库的数据表上精确执行此删除操作。只有在执行此方法后，删除操作才会在我们的数据库上实际执行。
- D. 通过向每个文本框分配空字符串，清理所有存储已删除教职员工相关信息的文本框。

现在可以生成并运行项目，以测试针对示例数据库的数据删除操作。但是请注意，在运行项目之前，必须确保所有教职员工图像文件都已存储在可执行文件 LINQSQLQuery.exe 所在的默认文件夹中。在此应用程序中，该路径应为 C:\Chapter 7\LINQSQLQuery.bin\Debug。

强烈建议在完成数据删除操作测试后，恢复与该已删除教职员工相关的所有已删除记录。请记住，此删除操作不仅从 Faculty 表中删除单个教职员工记录，还会从 Course、Login、StudentCourse 表（子表）中删除一些相关记录。因此，需要在关联表中恢复所有这些相关记录。如果通过运行此测试删除了教职员工 Ying Bai，请参阅第 7.6.2.2 节来恢复所有这些相关记录。

```csharp
private void cmdDelete_Click(object sender, EventArgs e)
{
    var faculty = (from f in cse_dept.Faculties
        where f.faculty_name == ComboName.Text
        select f).Single<Faculty>();
    cse_dept.Faculties.DeleteOnSubmit(faculty);
    cse_dept.SubmitChanges();
    // clear up all textboxes
    txtName.Text = string.Empty;
    txtOffice.Text = string.Empty;
    txtRank.Text = string.Empty;
    txtDegree.Text = string.Empty;
    txtPhone.Text = string.Empty;
    txtCollege.Text = string.Empty;
    txtEmail.Text = string.Empty;
}
```

图 7.47 删除按钮单击事件方法的代码。

完整项目 LINQtoSQLQuery 可位于随附 ftp 站点的文件夹 DBProjects\Chapter 7 中（参见第 1 章）。

## 7.10 章节摘要

本章讨论了使用三种流行数据库（Microsoft Access、SQL Server 和 Oracle）的数据更新和删除查询。

本章通过八个真实项目示例，讨论并分析了四种流行的数据更新和删除方法：

- 1. 使用 TableAdapter DBDirect 方法（如 TableAdapter.Update() 和 TableAdapter.Delete()）直接针对数据库更新和删除数据。
- 2. 使用 TableAdapter.Update() 方法更新并执行关联 TableAdapter 的属性（如 UpdateCommand 或 DeleteCommand），以将 DataSet 中表的更改保存到数据库中的表。
- 3. 使用运行时对象方法开发并执行 Command 的 ExecuteNonQuery() 方法，以直接针对数据库更新或删除数据。
- 4. 使用 LINQ to SQL 查询方法更新和删除针对示例 SQL Server 数据库 CSE_DEPT.mdf 的数据。

方法 1 和方法 2 都需要使用 Visual Studio.NET 设计工具和向导来创建和配置合适的 TableAdapter，使用 Query Builder 构建关联查询，并从 Visual C#.NET 应用程序调用这些查询。方法 1 和方法 2 的区别在于，方法 1 可用于直接访问数据库，在单个步骤中执行数据更新和删除。方法 2 需要两个步骤才能完成数据更新或删除。首先，在 DataSet 的关联表上执行数据更新或删除，然后通过执行 TableAdapter.Update() 方法将这些已更新或已删除的数据更新到数据库中的表。

本章分为两部分：第一部分讨论使用方法 1 和方法 2（即在 Visual Studio.NET 设计工具和向导中开发的 TableAdapter.Update() 和 TableAdapter.Delete() 方法）进行数据更新和删除。第二部分介绍使用运行时对象方法开发命令对象以动态执行 ExecuteNonQuery() 方法的数据更新和删除。第二部分还讨论了使用 LINQ to SQL 查询方法针对示例数据库更新和删除数据。

本章提供了八个真实示例项目，帮助读者理解和设计针对三种数据库类型（Microsoft Access 2007、SQL Server 2005 SP2 和 Oracle Database 10g XE R2）更新或删除数据的专业数据驱动应用程序。每个部分的最后一节讨论了存储过程，以帮助读者更高效、更便捷地执行数据更新或删除。

## 作业

### 1. 判断题

- 1. 三种流行的数据更新方法是：TableAdapter DBDirect 方法以及 Command 类的 TableAdapter.Update() 和 ExecuteNonQuery() 方法。
- 2. 与 Fill() 方法不同，在数据库中更新数据之前，必须设置有效的数据库连接。
- 3. 可以使用 TableAdapter.Update() 方法直接针对数据库更新数据或删除记录。
- 4. 执行 UPDATE 查询时，SET 列表中输入参数的顺序可以与数据库中数据列的顺序不同。
- 5. 要使用存储过程更新 Oracle 数据库中的数据，必须开发一个 Oracle 包来包含存储过程。
- 6. 可以使用 TableAdapter DBDirect 方法（如 TableAdapter.Delete() 方法）直接从数据库中删除记录。
- 7. 执行数据更新时，相同的数据可以在数据库中多次更新。
- 8. 要使用 TableAdapter.Update() 方法从数据库中删除数据，应先从 DataSet 中的表删除数据，然后执行 Update() 方法将该删除更新到数据库中的表。
- 9. 要使用存储过程更新 SQL Server 数据库中的数据，可以在服务器资源管理器窗口中创建并测试创建的存储过程。
- 10. 要调用存储过程以更新数据库中的数据，输入参数的名称必须与存储过程中定义的输入参数名称相同。

### II. 选择题

- 1. 要使用 TableAdapter.Update() 方法更新数据库中的数据，需要使用 ______ 来构建 ______。
  - a. 数据源, 查询生成器
  - b. TableAdapter 查询配置向导, 更新查询
  - c. 运行时对象, 插入查询
  - d. 服务器资源管理器, 数据源

- 2. 要使用 TableAdapter.Update() 方法从数据库中删除数据，需要先从 ______ 删除数据，然后将该数据更新到数据库中。
  - a. 数据表
  - b. 数据库中的数据表
  - c. DataSet
  - d. DataSet 中的数据表

- 3. 要使用 TableAdapter.Update() 方法从数据库中删除数据，可以删除 ______。
  - a. 仅一行数据
  - b. 多行数据
  - c. 整个数据表
  - d. 以上皆可

- 4. 因为 ADO.NET 提供了与数据库的断开连接模式，所以要针对数据库更新或删除记录，必须建立有效的 ______。
  - a. DataSet
  - b. TableAdapter
  - c. 连接
  - d. Command

