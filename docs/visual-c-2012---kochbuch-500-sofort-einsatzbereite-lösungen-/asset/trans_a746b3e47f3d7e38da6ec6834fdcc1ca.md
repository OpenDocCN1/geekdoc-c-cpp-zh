

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1251_0.png)

在详细表单中，您可以方便地编辑所选数据集。

**注意:** 要继续在主表单 _Form1_ 上工作，必须先通过其两个按钮之一关闭模态 _Form2_。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1251_1.png)

真相时刻通常只有在将更改提交到数据库时才会到来，即，单击保存按钮时：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1251_2.png)

如果您要添加的数据集的客户代码已在表中出现一次，则它最初会被采纳到数据网格中，但保存操作会失败：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1252_0.png)

尝试保存此更改时，也会阻止删除有未结订单的客户：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1252_1.png)

## R424 使用 ComboBox 关联表格

ComboBox 非常适合实现主从关系，因此在许多情况下可以省略添加 DataRelation 对象。

我们的目标是将数据库 Nordwind.mdb 中的订单表（主表）与人员表（从表）关联起来，采用“手工”方式，因为我们有意放弃数据源窗口的服务以及拖放数据绑定。

### 界面

该图显示了一个设计建议，其中订单表和人员表的控件排列在两个 GroupBox 容器中。从工具箱拖放的两个 BindingSource 组件建立与这两个表的连接。主表订单配备了一个 BindingNavigator，并添加了两个按钮（用于保存和取消）。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1253_0.png)

将 BindingNavigator 控件的 BindingSource 属性设置为 bindingSourceBest。

### 源代码

```csharp
using System.Data.OleDb;

public partial class Frm1 : Form
{
    ...
    private string comStr = "Provider=Microsoft.Jet.OLEDB.4.0; Data Source=Nordwind.mdb;";
    private string selStrBest = "SELECT BestellNr, KundenCode, PersonalNr, Bestelldatum, " +
        "Empfänger, Frachtkosten " +
        "FROM Bestellungen ORDER BY Bestelldatum";
    private string selStrPers = "SELECT PersonalNr, Nachname, Vorname, Funktion " +
        "FROM Personal ORDER BY Nachname";
    private OleDbConnection conn = null;
    private OleDbDataAdapter daBest = null, daPers = null;
    private DataSet ds = null;

    private void Form_Load(object sender, EventArgs e)
    {
        conn = new OleDbConnection(comStr);
        daBest = new OleDbDataAdapter(selStrBest, conn);
    }
}
```

CommandBuilder 为我们省去了为主表繁琐地编程 UpdateCommand、InsertCommand 和 DeleteCommand：

```csharp
OleDbCommandBuilder cb = new OleDbCommandBuilder(daBest);
```

对于从表，仅需 SelectCommand 属性，因为这里只显示数据，不执行其他命令（使用构造函数时会自动创建 SelectCommand）：

```csharp
daPers = new OleDbDataAdapter(selStrPers, conn);
ds = new DataSet();
conn.Open();
```

执行 SELECT 查询（创建并填充表）：

```csharp
daBest.Fill(ds, "Bestellungen");
daPers.Fill(ds, "Personal");
conn.Close();
```

将主窗体绑定到主表：

```csharp
bindingSourceBest.DataSource = ds.Tables["Bestellungen"];
label1.DataBindings.Add("Text", bindingSourceBest, "BestellNr");
textBox1.DataBindings.Add("Text", bindingSourceBest, "KundenCode");
textBox2.DataBindings.Add("Text", bindingSourceBest, "Bestelldatum");
textBox3.DataBindings.Add("Text", bindingSourceBest, "Empfänger");
textBox4.DataBindings.Add("Text", bindingSourceBest, "Frachtkosten");
```

将明细数据绑定到 ComboBox：

```csharp
bindingSourcePers.DataSource = ds.Tables["Personal"];
comboBox1.DataSource = bindingSourcePers;
comboBox1.DisplayMember = "Nachname";
comboBox1.ValueMember = "PersonalNr";
```

将 ComboBox 与主表连接：

```csharp
comboBox1.DataBindings.Add("SelectedValue", bindingSourceBest, "PersonalNr");
```

显示更多明细数据：

```csharp
label6.DataBindings.Add("Text", bindingSourceBest, "Vorname");
label17.DataBindings.Add("Text", bindingSourceBest, "PersonalNr");
label18.DataBindings.Add("Text", bindingSourceBest, "Funktion");
```

关键时刻是在将更新提交到数据库时：

```csharp
private void toolStripButton1_Click(object sender, EventArgs e)
{
    bindingSourceBest.EndEdit();
    try
```

更改的主数据将从 DataSet 传输到数据库：

```csharp
daBest.Update(ds, "Bestellungen");
catch (Exception ex)
{
```

```csharp
    MessageBox.Show(ex.Message);
}
}
```

取消当前操作：

```csharp
private void toolStripButton2_Click(object sender, EventArgs e)
{
    bindingSourceBest.CancelEdit();
}
```

### 测试

尽管未进行详尽的错误处理，但应用程序运行相对稳定，您可以编辑、新增或删除数据集。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1255_0.png)

选择新的人员后，明细表的其余字段会立即更新。得益于 ComboBox，人员选择非常简单：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1255_1.png)

### 备注

- 未在此处打印用于格式化订单日期或运费的日期和货币源代码（请参见示例数据）。
- 有关格式化日期和货币显示的更多信息，请参见
  - R422 将控件手动绑定到 DataSet

## R425 格式化 DataGridView 中的列和行

通过分配 DataGridView 的 DataSource 或 DataMember 属性将其连接到数据源时，默认情况下会显示数据源的所有列。如果要隐藏特定列、更改其顺序、标题、宽度等，或强制其格式化显示，这无法快速完成。

首先必须删除旧列，然后将带有所需格式属性的新列绑定到数据字段。最后，必须将完成的列添加到 DataGridView。

本演示的起点是配方

- R402 调用 Access 选择查询

该配方使用 Nordwind.mdb 中包含的“按年汇总”查询。

### 界面

使用一个 DataGridView、两个 TextBox 和两个 Button 设计用户界面（参见运行时视图）。

### 源代码

Button1 背后的代码仅用于将 DataGridView 填充数据集，因此不再重复列出（请参见示例数据）。

下面的方法接收一个包含“Zwischensumme”列的 DataGridView，该列将被完全重新创建。

```csharp
private void formatColumn(DataGridView dgv)
{
    if (dgv.Columns["Zwischensumme"] != null)
    {
```

删除默认存在的列：

```csharp
dgv.Columns.Remove("Zwischensumme");
```

创建新列并将其绑定到所需属性：

```csharp
DataGridViewTextBoxColumn tbc = new DataGridViewTextBoxColumn();
tbc.DataPropertyName = "Zwischensumme";
```

列标题和列宽：

```csharp
tbc.HeaderText = "Zwischensumme";
tbc.Width = 80;
```

货币格式（根据系统设置）：

```csharp
tbc.DefaultCellStyle.Format = "c";
```

右对齐文本和粗体字体：

```csharp
tbc.DefaultCellStyle.Alignment = DataGridViewContentAlignment.MiddleRight;
tbc.DefaultCellStyle.Font = new Font(dataGridView1.Font, FontStyle.Bold);
```

列应出现在第三个位置：

```csharp
tbc.DisplayIndex = 2;
```

将完成的列添加到 DataGridView：

```csharp
dgv.Columns.Add(tbc);
}
```

调用：

```csharp
private void button2_Click(object sender, EventArgs e)
{
    formatColumn(dataGridView1);
```

与列相比，行格式化更简单，因为有许多属性可直接使用，例如用于交替行颜色：

```csharp
dataGridView1.RowsDefaultCellStyle.BackColor = Color.Bisque;
dataGridView1.AlternatingRowsDefaultCellStyle.BackColor = Color.Beige;
}
```

### 测试

连接到 Nordwind.mdb 后，首先会出现数据的未格式化显示（请参见下图）。

