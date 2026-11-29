

```
MessageBox.Show(ex.Message);
}
conn.Close();
}
```

## 执行 INSERT:

```
private void button1_Click(object sender, System.EventArgs e)
{
    string sql =
        "INSERT INTO Kunden(KundenCode, " + "Firma, Kontaktperson, Ort) VALUES ('" +
        textBox1.Text + "','" + textBox2.Text + "','" + textBox3.Text + "','" +
        textBox4.Text + "')";
    execNQuery(sql);
}
```

如您所见，将 SQL 字符串从文本框内容中“组装”起来变成了一项西西弗斯式的繁重工作，尤其需要格外注意单引号 (')，众所周知，每个“字符串中的字符串”都必须包含在这些单引号内。

DELETE 语句的“拼凑”似乎并不那么糟糕：

```
private void button2_Click(object sender, System.EventArgs e)
{
    string sql = "DELETE FROM Kunden WHERE KundenCode = '" + textBox1.Text + "'";
    execNQuery(sql);
}
```

最后在 DataGridView 中查看结果仅用于控制目的：

```
private void button3_Click(object sender, System.EventArgs e)
{
    string sql = "SELECT KundenCode, Firma, " +
        "Kontaktperson, Ort FROM Kunden ORDER BY KundenCode";
    OleDbDataAdapter da = new OleDbDataAdapter(sql, conn);
    DataSet ds = new DataSet();
    da.Fill(ds, "Kunden");
    dataGridView1.DataSource = ds;
    dataGridView1.DataMember = "Kunden";
}
```

### 测试

开始插入记录。SQL 字符串的控制输出不仅在故障排查中大有裨益，而且对更好地理解也至关重要。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1188_0.png)

在我们的例子中，只有新添加的记录适合使用 DELETE 进行删除。只需在第一个文本框中输入 KundenCode 即可。

SQL 命令的显示：

```
DELETE FROM Kunden WHERE KundenCode = 'WAWAS'
```

任何试图删除“本地”北风客户的行为都会触发错误消息，因为通常其他表中仍存在引用该客户的记录。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1188_1.png)

即使您尝试连续两次单击 INSERT，也会被一条（详尽的）错误消息拒绝，因为这将违反主键（客户代码）的唯一性：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1189_0.png)

## R401 调用存储过程

存储过程（Stored Procedures）在服务器上管理，是快速执行常用查询的一种特别有效的方法。通过菜单命令“视图/服务器资源管理器”，您可以查看 SQL Server 中现有的示例数据库及其相关存储过程。

我们的示例调用 Northwind 数据库中包含的存储过程“Sales by Year”。如您从服务器资源管理器中所见，该过程需要传递参数 @Beginning_Date 和 @Ending_Date。

如果 SQL Server 和 Northwind 数据库在服务器资源管理器中不可见，请首先通过“数据连接”节点的上下文菜单“添加连接...”设置新连接。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1189_1.png)

注意：由于我们将在示例中完全通过代码编程连接，因此在服务器资源管理器中设置连接实际上是多余的。在我们的例子中，它仅用于探索可用的存储过程及要传递的参数。

### 界面

一个 DataGridView、两个 TextBox 和一个 Button 构成了我们的测试界面（参见运行时截图）。TextBox 用于输入下限和上限日期，按钮用于启动查询和格式化 DataGridView 的货币列。

### 源代码

```
using System.Data.SqlClient;

public partial class Form1 : Form
{
    ...
    private void button1_Click(object sender, System.EventArgs e)
    {
        string connStr = "Data Source=(LocalDB)\\v11.0;AttachDbFilename=|DataDirectory|\" +
        "\\Northwind.mdf;Integrated Security=True;User Instance=False";

        SqlConnection conn = new SqlConnection(connStr);
        SqlCommand cmd = new SqlCommand("Sales by Year", conn);
        cmd.CommandType = CommandType.StoredProcedure;
    }
}
```

接下来是两个参数的定义以及将其添加到 Command 对象的 Parameters 集合中：

```
SqlParameter prm1 = new SqlParameter("@Beginning_Date", SqlDbType.DateTime);
prm1.Direction = ParameterDirection.Input;
prm1.Value = Convert.ToDateTime(textBox1.Text);
cmd.Parameters.Add(prm1);

SqlParameter prm2 = new SqlParameter("@Ending_Date", SqlDbType.DateTime);
prm2.Direction = ParameterDirection.Input;
prm2.Value = Convert.ToDateTime(textBox2.Text);
cmd.Parameters.Add(prm2);
```

现在已准备好的 Command 对象将传递给 DataAdapter 的构造函数。打开 Connection 后，将执行存储过程。返回的记录将保存在 DataSet 中新建的表中，表名由我们自由指定为 SalesByDate：

```
SqlDataAdapter da = new SqlDataAdapter(cmd);
DataSet ds = new DataSet();
conn.Open();
da.Fill(ds, "SalesByDate");
conn.Close();
```

关闭 Connection 对象后，将在 DataGridView 中显示表内容：

```
dataGridView1.DataSource = ds;
dataGridView1.DataMember = "SalesByDate";
}
```

至少 Subtotal 列应获得适当的欧元格式，但这需要一些工作：

```
private void button2_Click(object sender, EventArgs e)
{
    dataGridView1.Columns.Remove("Subtotal");
    DataGridViewTextBoxColumn tbc = new DataGridViewTextBoxColumn();
    tbc.DataPropertyName = "Subtotal";
    tbc.HeaderText = "Subtotal";
    tbc.Width = 80;
    tbc.DefaultCellStyle.Format = "c";
    tbc.DefaultCellStyle.Alignment = DataGridViewContentAlignment.MiddleRight;
    tbc.DisplayIndex = 2;
    dataGridView1.Columns.Add(tbc);
}
}
```

### 测试

如果到 SQL Server 的连接字符串正确，短暂等待后您将看到以下情景：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1191_0.png)

## R402 调用 Access 选择查询

保存在 Microsoft Access 中的选择查询几乎可以视为 Microsoft SQL Server 存储过程的对应物。打开 Northwind.mdb 的数据库窗口，您将看到大量预制查询，当然也可以自行添加更多：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1192_0.png)

每个选择查询背后通常隐藏着一条参数化的 SQL SELECT 语句，您可以在 Access 数据库程序中通过上下文菜单命令“SQL 视图”打开设计视图来查看。在此过程中，您还可以轻松找出要传递的参数及其数据类型：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1192_1.png)

### 界面

一个 DataGridView、两个 TextBox 和一个 Button 足以满足我们的测试需求（参见最后的运行时视图）。

### 源代码

```
using System.Data.OleDb;

public partial class Form1 : Form
{
    private void button1_Click(object sender, System.EventArgs e)
    {
        string connStr = "Provider=Microsoft.Jet.OLEDB.4.0; Data Source=Northwind.mdb;";
        OleDbConnection conn = new OleDbConnection(connStr);
        OleDbCommand cmd = new OleDbCommand("Umsätze nach Jahr", conn);
        cmd.CommandType = CommandType.StoredProcedure;
    }
}
```

两个参数的定义以及将其添加到 Command 对象的 Parameters 集合中：

```
OleDbParameter parm1 = new OleDbParameter("?", OleDbType.DBDate);
parm1.Direction = ParameterDirection.Input;
parm1.Value = Convert.ToDateTime(textBox1.Text);
cmd.Parameters.Add(parm1);

OleDbParameter parm2 = new OleDbParameter("?", OleDbType.DBDate);
parm2.Direction = ParameterDirection.Input;
parm2.Value = Convert.ToDateTime(textBox2.Text);
cmd.Parameters.Add(parm2);
```

Command 对象将传递给 DataAdapter 的构造函数。打开 Connection 后，将执行查询。返回的记录将保存在 DataSet 中新建的表中，表名由我们自由指定为 Jahresumsätze：

```
OleDbDataAdapter da = new OleDbDataAdapter(cmd);
DataSet ds = new DataSet();
try
{
    conn.Open();
    da.Fill(ds, "Jahresumsätze");
    conn.Close();
}
catch (Exception ex)
{
    MessageBox.Show(ex.ToString());
}
```

显示：

```
dataGridView1.DataSource = ds;
dataGridView1.DataMember = "Jahresumsätze";
```

至少货币列应获得适当的格式（其余列保持默认设置）：

```
dataGridView1.Columns.Remove("Zwischensumme");
DataGridViewTextBoxColumn tbc = new DataGridViewTextBoxColumn();
tbc.DataPropertyName = "Zwischensumme";
tbc.HeaderText = "Zwischensumme";
tbc.Width = 80;
tbc.DefaultCellStyle.Format = "c";
tbc.DefaultCellStyle.Alignment = DataGridViewContentAlignment.MiddleRight;
tbc.DefaultCellStyle.Font = new Font(dataGridView1.Font, FontStyle.Bold);
```

