

```csharp
private void cmdSelect_Click(object sender, EventArgs e)
{
    string cmdString = "SELECT faculty_id, faculty_name, office, phone, college, title, email FROM Faculty ";
    cmdString += "WHERE Faculty_name = '" + Param1 + "'";
    OleDbDataAdapter FacultyDataAdapter = new OleDbDataAdapter();
    OleDbCommand OleDbCommand = new OleDbCommand(cmdString);
    OleDbDataReader accDataReader;
    DataTable accDataReader = new DataTable();
    DataTable accDataTable = new DataTable();
    DataSet ds = new DataSet();
    DataTable loginTable = loginForm.loginform;
    logForm = logForm.getLoginForm();
    accCommand.Connection = logForm.accConnection;
    accCommand.CommandType = CommandType.Text;
    accCommand.CommandText = cmdString;
    accCommand.Parameters.Add("Param1", OleDbType.Char).Value = ComboName.Text;
    string stmtName = ShowFaculty(ComboName.Text);
    if (stmtName == "No Match")
        MessageBox.Show("No matched faculty found!");
    if (FacultyDataAdapter.SelectMethod == "DataAdapter Method")
    {
        FacultyDataAdapter.Fill(accCommand);
        FacultyDataAdapter.Fill(accDataTable);
        if (accDataTable.Rows.Count > 0)
            FillFacultyTable(ref accDataTable);
        else
            MessageBox.Show("No matched faculty found!");
        accDataTable.Dispose();
    }
    else if (ComboMethod.Text == "DataReader Method")
    {
        accDataReader = accCommand.ExecuteReader();
        if (accDataReader.HasRows == true)
            FillFacultyReader(accDataReader);
        else
            MessageBox.Show("No matched faculty found!");
        accDataReader.Close();
    }
    else //LINQ to Object Method is selected
    {
        FacultyDataAdapter.SelectCommand = accCommand;
        FacultyDataAdapter.Fill(ds, "Faculty");
        var facultyInfo = from f in ds.Tables["Faculty"].AsEnumerable()
                          where f.Field<string>("Faculty_name").Equals(ComboName.Text)
                          select f;
        foreach (var row in facultyInfo)
        {
            this.TitleLabel.Text = row.Field<string>("title");
            this.OfficeLabel.Text = row.Field<string>("office");
            this.PhoneLabel.Text = row.Field<string>("phone");
            this.CollegeLabel.Text = row.Field<string>("college");
            this.EmailLabel.Text = row.Field<string>("email");
        }
    }
}
```

图 5.83 cmdSelect 单击方法的代码。

- E. 接下来我们需要检查用户选择了哪种数据查询方法。如果选择了 DataAdapter 方法，这意味着用户希望使用 DataAdapter 执行数据查询以填充 Faculty 表，那么我们需要将完成的 Command 对象分配给 DataAdapter 的 SelectCommand 属性，并调用 Fill() 方法来执行此 Command 以填充 Faculty 表。

- E. 通过检查 Faculty 表的 Rows.Count 属性，我们可以确定 Faculty 表是否成功填充。如果表填充正常，则会执行用户定义的方法 FillFacultyTable()，并将填充后的 Faculty 表作为参数传递，以填充 Faculty 窗体上的标签控件。在该参数前加上 ref 前缀，以指示该参数是按引用传递的，对该 Faculty 表的任何修改都将反映到原始表中。

- G. 否则将显示一条错误消息，指示此填充已失败。

- H. 执行清理工作以释放 FacultyDataAdapter 和 DataTable 对象。

- I. 如果用户选择了第二种方法或 DataReader 方法来执行此数据查询，则会调用 ExecuteReader() 方法来运行带有所需查询语句的完成 Command 对象。返回的数据将分配给 DataReader 对象。

- J. 通过检查 HasRows 属性，我们可以确定此查询是否成功。如果该属性为 True，这意味着 DataReader 确实接收到了来自此查询的数据，则会调用用户定义的方法 FillFacultyReader()，并将 DataReader 作为参数传递，以填充 Faculty 窗体上的标签控件。

- K. 否则将显示一条错误消息，向用户显示从此查询中未找到匹配的教职员工，并释放 DataReader 对象。

- L. 如果用户选择了 LINQ to Entity 方法，我们必须先构建一个 DataSet 并用我们的教职员工数据表填充它。这样做的原因是 LINQ 与 Microsoft Access 数据库之间没有直接关系，但我们可以使用 LINQ to ADO.NET 在它们之间建立间接关系，因为 ADO.NET 涵盖了任何类型的数据库，包括 Microsoft Access 2007。为了建立这种关系，必须通过用所需的数据表（本例中为 Faculty）填充 DataSet 来构建它。需要注意的是，以这种方式构建的 DataSet 是一个非类型化 DataSet，您必须使用字段位置而不是字段名称来标识数据表中的每个列。

- M. 创建并执行了一个典型的 LINQ 查询结构，以检索所选教职员工的所有相关信息。facultyInfo 是一个 C# 2008 隐式类型的局部变量，数据类型为 var。C# 2008 将能够自动将此 var 转换为任何合适的数据类型。在此情况下，当它看到时，它是一个数据表。使用迭代变量 fi 来遍历来自 Faculty 表的此查询结果。然后使用 WHERE 子句执行类似的 SQL SELECT 语句。此结构的关键点是运算符 AsEnumerable()。由于不同的数据库系统使用不同的集合和查询运算符，这些集合必须转换为 IEnumerable<T> 类型才能使用 LINQ 技术，因为 LINQ 中的所有数据操作都使用标准查询运算符方法，该方法可以对 IEnumerable<T> 序列执行复杂的数据查询。如果没有此运算符，将会遇到编译错误。

- N. 使用 foreach 循环从所选数据行 fRow 中提取每个列，该行是从 LINQ 查询获得的 facultyInfo 中获取的。然后，将每个列分配给 FacultyForm 窗口中关联的标签以显示它们。由于我们使用的是非类型化 DataSet，必须使用 field<string> 和列名明确指示每个列的位置。

```csharp
private void FillFacultyTable(ref DataTable FacultyTable)
{
    int pos1 = 0;
    for (int pos2 = 0; pos2 <= 6; pos2++)
    {
        FacultyLabel[pos2] = new Label();
        MapFacultyTable(FacultyLabel);
    }
    foreach (DataRow Row in FacultyTable.Rows)
    {
        foreach (DataColumn column in FacultyTable.Columns)
        {
            FacultyLabel[pos1].Text = Row[column].ToString();
            pos1++;
        }
    }
}
```

图 5.84 方法 FillFacultyTable() 的代码。

现在让我们来看看我们两个用户定义的方法 FillFacultyTable() 和 FillFacultyReader() 的代码。第一个方法是 FillFacultyTable()，其代码如图 5.84 所示。

让我们看看这段代码是如何工作的。

- A. 整数变量 pos1 稍后用作循环计数器，以便从 DataTable 中检索数据并将其分配给 Faculty 窗体上关联的绑定标签控件。

- B. 接下来我们需要通过创建七个 Label 控件实例来初始化类级对象数组 FacultyLabel。回想一下，我们的 Faculty 表中有七列，因此此标签数组的大小为 7（从 0 到 6）。

- C. 然后调用另一个用户定义的方法 MapFacultyTable()，以设置标签数组中每个标签对象与从 DataTable 检索的数据之间的正确映射关系。

- D. 使用双重 foreach 循环将从 DataTable 读取的每个数据列分配给 Faculty 窗体窗口上映射的标签控件。基本上，根据教职员工姓名从 Faculty 表中只选择了一行（一条记录），因此外层循环只执行一次，内层循环执行七次。因为 Faculty 窗体上标签控件的分布顺序与查询字符串（cmdString）中的列顺序不完全相同，所以我们需要这个 MapFacultyTable() 方法来对齐它们。使用 ToString() 方法将返回的类型为 Object 的数据列转换为字符串，并将其分配给 FacultyForm 中关联标签控件的 Text 属性。

方法 MapFacultyTable() 的详细代码如图 5.85 所示。这段代码简单直接，易于理解。让我们仔细看看这段代码。

等号右侧标签的顺序是查询字符串 cmdString 中查询列的顺序（列 0 和 1 分别是 faculty_id 和 faculty_name），但 Faculty 窗体上五个标签控件的分布顺序不同。通过执行此赋值，Faculty 窗体上的五个标签控件与 Faculty 表中的查询列具有一对一关系。

