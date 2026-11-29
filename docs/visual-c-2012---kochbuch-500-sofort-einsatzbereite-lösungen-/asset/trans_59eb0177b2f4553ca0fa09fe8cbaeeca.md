

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1179_0.png)

连接测试成功后，单击 *OK*。在随后的对话框中，数据连接已准备就绪，可作为 *Northwind.mdf* 进行选择。

随后系统会询问您是否要将此文件复制到项目中。请用 *Ja* 确认，这样在维护应用程序或之后分发应用程序时，可以省去不少麻烦。

在接下来的对话框中，您可以放心勾选该选项，以便将连接字符串作为 *NorthwindConnectionString* 保存在应用程序配置文件中。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1179_1.png)

如果需要，您以后可以通过以下代码访问它：

```
string connStr = WindowsApplication1.Properties.Settings.Default.NorthwindConnectionString;
```

最后，向导在检索数据库信息后，会向您提供“选择数据库对象”对话框。在这里，您可以选择具体应用所需的表、视图、存储过程或函数。

单击“继续”后，您将在最后一个对话框中被提示选择感兴趣的数据库对象。请通过勾选来标记这些对象。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1180_0.png)

单击“完成”后，新的数据源 NorthwindDataSet 即可在“数据源”窗口中自由使用（菜单：视图|其他窗口|数据源）。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1180_1.png)

## 使用数据源

将 Customers 表从“数据源”窗口拖放到 Form1 后，便会发生神奇的事情：仿佛有鬼手搭建，一个列已标记好的 DataGridView 会展开在窗体上。顶部放置了一个 BindingNavigator。在组件栏中，可以看到以下对象：

- `northwindDataSet` 类型化 DataSet 的实例
- `customersTableAdapter` 用于 Customers 表的类型化 DataAdapter
- `customersBindingSource` 窗体的数据绑定
- `customersBindingNavigator` 用于导航 customersBindingSource

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1181_0.png)

**注意：** 组件 `northwindDataSet` 和 `customersTableAdapter` 可以在舒适的 DataSet 设计器中进一步编辑（通过上下文菜单调用）。

### 测试

无需编写一行代码，您就已经拥有一个功能齐全的应用程序，不仅可以浏览数据记录，还可以编辑、添加和（只要不违反参照完整性）删除记录。

### 添加查询方法

到目前为止，我们只看到了冰山一角。例如，customersTableAdapter 的上下文菜单中还提供了“添加查询”条目……

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1182_0.png)

在随后的对话框中，您可以指定查询名称（例如 FillByCity）以及如上图所示的 SQL 命令作为查询文本。

单击“确定”后，奇迹再次发生：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1182_1.png)

在导航栏下方会出现一个自动生成的 ToolStrip，包含一个 TextBox 和一个按钮。输入所需城市并单击 FillByCity 按钮后，您即可在 DataGridView 中查看查询结果。

替代视图：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1183_0.png)

### 备注

- 向导的“魔法”不应让您忽略后台生成了大量代码这一事实，正如查看拥挤的组件栏所暗示的那样。
- 因此，初学者不应总是盲目地依赖数据源、DataForm 和查询向导，因为可以用更少的努力和更透明的代码实现可比的结果。

## R399 执行操作查询

例如，您想要对 Northwind.mdb 数据库发出以下 SQL 语句：

```
UPDATE Kunden SET Firma = 'Pariser Firma' WHERE Ort = 'Paris'
```

我们的配方展示了如何使用 Command 对象的 ExecuteNonQuery 方法来实现这一点。

### 界面

您需要一个 DataGridView、两个 TextBox、两个按钮和一些标签（参见运行时视图）。

这两个 TextBox 用于在运行时更改客户的公司名称和城市条目。

### 源代码

实际上，执行示例只需要一个 Connection 对象和一个 Command 对象。但由于我们也想验证 UPDATE 命令的效果，因此必须为显示投入一些额外的工作。DataGridView 需要一个 DataSet 作为数据源，而该 DataSet 又由 DataAdapter 填充。

```
using System.Data.OleDb;

public partial class Form1 : Form
{
    OleDbConnection conn =
        new OleDbConnection("Provider=Microsoft.Jet.OLEDB.4.0; Data Source=Northwind.mdb;");
    DataSet ds = new DataSet();
    OleDbCommand cmd = new OleDbCommand();
}
```

启动操作查询：

```
private void button1_Click(object sender, System.EventArgs e)
{
    OleDbDataAdapter da = new OleDbDataAdapter(
        "SELECT Firma, Kontaktperson, Ort FROM Kunden ORDER BY Firma", conn);
    ds.Clear();
    cmd.Connection = conn;
}
```

拼凑 UPDATE 字符串需要一些技巧，因为不能忘记括住字段标识符的撇号（’）：

```
cmd.CommandText = "UPDATE Kunden SET Firma = '" + textBox1.Text + "' WHERE Ort = '" + textBox2.Text + "'";
```

为了安全起见，我们此次将关键代码部分放入了错误处理例程中。

```
try
{
    conn.Open();
    label1.Text = cmd.ExecuteNonQuery().ToString();
}
catch (Exception ex)
{
    MessageBox.Show(ex.Message);
}
da.Fill(ds, "Kunden");
conn.Close();
```

将 DataGridView 绑定到 DataSet：

```
dataGridView1.DataSource = ds;
dataGridView1.DataMember = "Kunden";
}
```

### 测试

如果 Connection 对象的连接字符串正确，尝试不同的更新时应该不会出现问题。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1185_0.png)

### 备注

- 对于 SQL 操作查询，不会读取或返回数据记录，而仅通过 SQL 命令（UPDATE、INSERT、DELETE）直接更改数据源，DataSet 不参与此过程！
- 通过更改连接字符串并调整列标识符，此示例也可迁移到 SQL Server 的 Northwind 数据库中的 Customers 表。

## R400 直接添加或删除数据

此配方补充了

- R399 执行操作查询。

这次是关于使用 ExecuteNonQuery 直接在数据库中添加和删除数据记录。DataSet 不参与此过程。

### 界面

除了 DataGridView，还需要一些 TextBox 和按钮。一个宽标签用于出于控制目的显示 SQL 字符串（参见运行时图）。

### 源代码

```
using System.Data.OleDb;

public partial class Form1 : Form
{
    ...
    private OleDbConnection conn;
}
```

加载程序时会实例化 Connection 对象：

```
private void Form1_Load(object sender, System.EventArgs e)
{
    conn = new OleDbConnection(
        "Provider=Microsoft.Jet.OLEDB.4.0;Data Source=Northwind.mdb");
}
```

以下方法 execNQuery 基于传入的 SQL 语句完成主要工作：

```
private void execNQuery(string cmdText)
{
    OleDbCommand cmd = new OleDbCommand(cmdText, conn);
    Label1.Text = cmdText;
}
```

将关键代码部分封装在 try-catch 错误块中，有助于后续故障排查：

```
try
{
    conn.Open();
    cmd.ExecuteNonQuery();
}
catch(Exception ex)
{
}
```

