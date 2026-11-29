

## 测试

程序启动后，所有单价低于 25 欧元的文章名称将按字母顺序列出。单击某个特定条目后，将在四个标签中显示详细信息。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1218_0.png)

## R413 为 DataGridView 配备组合框列

比精巧的输入验证更好的做法是，根本不允许输入错误的值，而是让用户从列表中选择。与其前身 DataGrid 不同，DataGridView 也支持组合框列，因此为列表选择提供了理想的前提。在本示例中，应在 DataGridView 中输入增值税，用户可以在 0%、7% 和 19% 的值之间进行选择。

此次的基础是一个简单的“自制”Access 数据库 Test.mdb，它在运行时会被复制到应用程序目录，并由一个名为 Produkte 的单表组成，包含 Nr、ProduktName、Netto、MwSt 和 Bemerkungen 列。

### 界面

在启动窗体上放置一个 DataGridView 和两个按钮。

### 源代码

```csharp
using System.Data.OleDb;
public partial class Form1 : Form
{
    ...
    private OleDbDataAdapter da = null;
    private DataSet ds = null;
}
```

以下方法以“手工”方式为增值税列创建一个辅助 DataTable，该表由编号和金额列组成，并用三条记录填充：

| 编号 | 金额 |
|---|---|
| 0 | "无" |
| 7 | "7%" |
| 19 | "19%" |

```csharp
private DataTable createMwStTbl()
{
    DataTable dt = new DataTable("MwSt");
    dt.Columns.Add("Nr", Type.GetType("System.Byte"));
    dt.Columns.Add("Betrag", Type.GetType("System.String"));

    string[] ma = new string[3] { "keine", "7%", "19%" };
    for (int i = 1; i < 3; i++) // 3 Zeilen hinzufügen
    {
        dt.Rows.Add(dt.NewRow()); // neue leere Zeile
        dt.Rows[i - 1][1] = ma[i - 1]; // "Betrag" eintragen
    }

    dt.Rows[0][0] = 0; // "Nr" eintragen (0, 7, 19)
    dt.Rows[1][0] = 7;
    dt.Rows[2][0] = 19;

    return dt;
}
```

### 格式化数据网格：

```csharp
private void formatDataGridView()
{
}
```

净额列的货币格式化没有什么特别之处：

```csharp
dataGridView1.Columns.Remove("Netto");
DataGridViewTextBoxColumn tbcb = new DataGridViewTextBoxColumn();
tbcb.DataPropertyName = "Netto";
tbcb.HeaderText = "Netto";
tbcb.Width = 80;
tbcb.DefaultCellStyle.Format = "c";
tbcb.DefaultCellStyle.Alignment = DataGridViewContentAlignment.MiddleRight;
tbcb.DefaultCellStyle.Font = new Font(dataGridView1.Font, FontStyle.Bold);
tbcb.DisplayIndex = 2;
dataGridView1.Columns.Add(tbcb);
```

现在真正有趣了：格式化 *增值税* 时使用 *组合框* 列，它通过主从关系与我们自己创建的 *增值税* 表建立关联：

```csharp
dataGridView1.Columns.Remove("MwSt");

DataGridViewComboBoxColumn cbcb = new DataGridViewComboBoxColumn();
cbcb.DataSource = CreateMSTable(); // Detailtabelle (MwSt) !!!
cbcb.DataPropertyName = "MwSt"; // Fremdschlüssel
cbcb.ValueMember = "Nr"; // Primärschlüssel
cbcb.DisplayMember = "Betrag"; // Detailanzeige
cbcb.HeaderText = "MwSt";
cbcb.DisplayIndex = 3;
cbcb.Width = 60;
dataGridView1.Columns.Add(cbcb);
}
```

### 剩下的都是常规操作：

### 从数据库加载数据：

```csharp
private void connect()
{
    OleDbConnection conn = new OleDbConnection(
        "Provider=Microsoft.Jet.OLEDB.4.0; Data Source=Test.mdb;");
    OleDbCommand cmd = new OleDbCommand("SELECT * FROM Produkte", conn);
    da = new OleDbDataAdapter(cmd);
    OleDbCommandBuilder cb = new OleDbCommandBuilder(da); // für Update-Commands !
    ds = new DataSet();
da.Fill(ds, "Produkte");
dataGridView1.Columns.Clear();
dataGridView1.DataSource = ds;
dataGridView1.DataMember = "Produkte";
}
```

### *显示* 按钮：

```csharp
private void button1_Click(object sender, EventArgs e)
{
    connect();
    formatDataGridView();
}
```

### *保存* 按钮：

```csharp
private void button2_Click(object sender, EventArgs e)
{
    da.Update(ds, "Produkte");
}
```

## 测试

程序启动后，单击 *显示* 按钮，随后你可以在数据网格中编辑、添加或删除记录。增值税的错误输入被排除。所做的更改将通过 *保存* 按钮写入数据库。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1221_0.png)

## R414 访问 DataGridView 中的单行

人们常常不仅想查看 DataGridView 中显示的记录，还想有针对性地访问某些值或搜索这些值。本示例演示了多种方法。基础是数据库 Test.mdb 中的 Produkte 表，参见：

- R413 为 DataGridView 配备组合框列

### 界面

除了 DataGridView，测试界面还需要多种其他控件（标签、按钮、复选框、单选按钮、组框）（参见运行时视图）。

### 源代码

```csharp
using System.Data.OleDb;

public partial class Form1 : Form
{
   ...
}
```

此处省略从数据库加载数据和格式化数据网格列的代码。

以下方法演示了使用 DataView 及其派生的 DataRowView 对象进行访问，其中 DataGridView 的 CurrentRow.Index 属性指向数据网格中的当前行。

显示当前行中所有单元格的内容：

```csharp
private void displayCurrentRow()
{
    DataView dv = new DataView(ds.Tables["Produkte"]);
    DataRowView drv = (dv[dataGridView1.CurrentRow.Index]);
    label1.Text = drv["Nr"].ToString();
    label2.Text = drv["ProduktName"].ToString();
    decimal nett = Convert.ToDecimal(drv["Netto"]);
    label3.Text = nett.ToString("C");
    int mwst = Convert.ToInt32(drv["MwSt"]);
    label4.Text = mwst.ToString() + " %";
    label5.Text = drv["Bemerkungen"].ToString();
}
```

调用：

```csharp
private void button1_Click(object sender, EventArgs e)
{
    displayCurrentRow();
}
```

要在更改选择后立即显示当前行的内容，而不必先单击 button1，必须评估 DataGridView 的 SelectionChanged 事件：

```csharp
private void dataGridView1_SelectionChanged(object sender, EventArgs e)
{
    if (checkBox1.Checked) displayCurrentRow();
}
```

另一项任务是查找特定行。例如，如这里所示，要搜索所有具有特定增值税的产品，必须逐行遍历 DataGridView 的 Rows 集合：

```csharp
private void button2_Click(object sender, EventArgs e)
{
    int mwst = 0;
    if (radioButton2.Checked) mwst = 7;
    if (radioButton3.Checked) mwst = 19;
    foreach (DataGridViewRow rw in dataGridView1.Rows)
    {
        rw.Selected = false;
        if (Convert.ToByte(rw.Cells["MwSt"].Value) == mwst) rw.Selected = true;
    }
}
```

## 测试

在数据网格中标记某一行（单击左侧宽边栏列），然后单击“显示当前行内容”按钮，各个单元格内容将出现在标签中。如果复选框已激活，则无需单击按钮即可立即看到此结果。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1223_0.png)

选择某个特定的增值税率后，单击“标记行”按钮，数据网格中所有符合设定增值税率的产品都将被标记。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1223_1.png)

## R415 创建 DataTable 并保存到二进制文件

DataSet 或 DataTable 的内容不一定总是来自数据库，通常一个普通的二进制文件就足够了。

由于没有数据库，你不能再简单地通过 DataAdapter 的 Fill 方法生成 DataTable，而必须逐步通过代码自行构建。

本示例的蓝本是一个名为 Belege 的表，具有以下结构，对学习者的好处在于它包含多种不同的数据类型。

| 字段 | 数据类型 |
| --- | --- |
| Nr | Integer |
| 输入日期 | DateTime |
| 客户编号 | Integer |
| 净总额 | 货币 |
| 备注 | 字符串 |

### 界面

除了启动窗体 (Form1) 外，还需要一个 DataGridView 和三个按钮（参见最后的运行时视图）。

### 源代码

```csharp
using System.IO;

public partial class Form1 : Form
{
    private DataTable dt = null;
}
```

由于表结构不能从数据库中获取，我们必须自己负责生成 DataTable：

private DataTable getDataTable()
{
    DataTable dt = new DataTable("Belege");
    DataColumn col0 = dt.Columns.Add("Nr", typeof(System.Int32));
    col0.AutoIncrement = true;
    col0.AutoIncrementStep = 1;

    DataColumn col1 = dt.Columns.Add("EingangsDatum", typeof(System.DateTime));
    col1.AllowDBNull = false;
    col1.DefaultValue = DateTime.Now;
```

