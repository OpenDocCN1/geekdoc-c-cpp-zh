

```
conn1.Close();
```

第二个 DataReader 使用数据缓存中的值更新 Products 表：

```
SqlConnection conn2 = new SqlConnection(CONNSTR);
conn2.Open();
SqlCommand cmd2 = new SqlCommand(SQL2, conn2);
cmd2.Parameters.Add("@anz", SqlDbType.SmallInt);
cmd2.Parameters.Add("@pid", SqlDbType.Int);
for (int i = 0; i < aIds.Count; i++)
{
    cmd2.Parameters["@anz"].Value = aQts[i];
    cmd2.Parameters["@pid"].Value = aIds[i];
    cmd2.ExecuteNonQuery();
}
conn2.Close();
showResults();
```

## 源代码（使用 MARS）

```
private void button2_Click(object sender, EventArgs e)
{
```

通过追加一个条目，将连接字符串设为“MARS 兼容”：

```
SqlConnection conn = new SqlConnection(CONNSTR + ";MultipleActiveResultSets=True");
conn.Open();
SqlCommand cmd1 = new SqlCommand(SQL1, conn);
SqlCommand cmd2 = new SqlCommand(SQL2, conn);

cmd2.Parameters.Add("@anz", SqlDbType.SmallInt);
cmd2.Parameters.Add("@pid", SqlDbType.Int);
```

只需一个 DataReader 即可读取 Order Details 表并同时更新 Products 表，无需数据缓存：

```
using (SqlDataReader reader = cmd1.ExecuteReader())
{
    while (reader.Read())
    {
        cmd2.Parameters["@anz"].Value = reader["Quantity"];
        cmd2.Parameters["@pid"].Value = reader["ProductID"];
        cmd2.ExecuteNonQuery();
    }
}
conn.Close();
showResults();
```

## 源代码（用于控制显示）

以下代码与 MARS 其实无关，我们只是想确认 Products 表是否确实已更新。以下方法在 DataGridView 中显示 Order Details 表的 Quantity 列以及 Products 表的 ProductName 和 UnitsOnOrder 列：

```
private void showResults()
{
    const string SQL = "SELECT ProductName, Quantity, UnitsOnOrder FROM Products, " +
    "[Order Details] " +
    "WHERE ([Order Details].OrderID = " + OID + ") " +
    "AND (Products.ProductID = [Order Details].ProductID)";
    SqlDataAdapter da = new SqlDataAdapter(SQL, new SqlConnection(CONNSTR));
    DataTable dt = new DataTable();
    da.Fill(dt);
    dataGridView1.DataSource = dt;
}
```

清除显示：

```
private void button2_Click(object sender, EventArgs e)
{
    dataGridView1.DataSource = null;
}
```

## 测试

当然，SQL Server 应该已启动。程序启动后，你点击上面两个按钮中的哪一个都无所谓——结果是一样的。你会发现，每次点击时，UnitsOnOrder 列的值都会增加 Quantity 列的值。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1213_0.png)

## 备注

- 示例表明，如果没有 MARS，必须将第一个查询的结果存储在缓存中，以便在第二个查询中使用。这在高频网站上可能意味着内存占用显著增加。
- 该问题也可以通过同时打开两个连接来解决，但这也意味着资源浪费。
- MARS 为该问题提供了最佳解决方案，因为你只需要一个打开的连接，也不需要浪费内存来缓冲查询结果。此外，MARS 代码明显更短、更清晰，这应该有助于程序的可维护性。
- 如果不想使用 Northwind.mdf 数据库文件（位于随书 DVD 上），也可以（如果已安装）通过常用连接字符串之一访问 SQL Server 中包含的 Northwind 数据库。

## R411 访问 DataTable 的行和列

DataTable 类最重要的属性包括 Columns 和 Rows 集合，因为它们允许访问表中的所有列和行。本示例旨在通过显示 Northwind 数据库中 Artikel 表的内容来说明这一原理。

### 界面

你只需要一个 ListBox 和一个 Button（参见运行时视图）。

### 源代码

```
using System.Data.OleDb;
public partial class Form1 : Form
{
    ...
}
```

一切从设置 Access 数据库的连接字符串（ConnectionString）开始，我们再次出于方便将其复制到应用程序目录，以免输入完整的数据库路径：

```
private void button1_Click(object sender, EventArgs e)
{

```

```
OleDbConnection conn =
new OleDbConnection("Provider=Microsoft.Jet.OLEDB.4.0; Data Source=Northwind.mdb");

string cmdStr =
"SELECT ArtikelNr,Artikelname,LieferEinheit,Einzelpreis,Mindestbestand FROM Artikel";

OleDbCommand cmd = new OleDbCommand(cmdStr, conn);
```

接下来是使用 DataAdapter 填充 DataSet：

```
OleDbDataAdapter da = new OleDbDataAdapter(cmd);
DataSet ds = new DataSet();
conn.Open();
da.Fill(ds, "Artikelliste");
conn.Close();
```

从现在起，数据库连接再次断开，用户几乎就像使用一个迷你数据库一样使用断开连接的 DataSet：

```
DataTable dt = ds.Tables["Artikelliste"];
```

定义行变量和列变量后，两个嵌套的 foreach 循环遍历 DataTable 的 Rows 和 Columns 集合：

```
foreach (DataRow cRow in dt.Rows)
{
    foreach (DataColumn cCol in dt.Columns)
    listBox1.Items.Add(cCol.ColumnName + " = " + cRow[cCol.Ordinal].ToString());
    listBox1.Items.Add("-------------------------------");
}
}
```

> 注意：你可能会奇怪，在上面的代码中，DataTable 和 DataRow 对象只是被声明，并没有使用 new 构造函数实例化。原因：这两个对象已经存在于 DataSet 中，因此不需要再次创建！只需要对象变量的引用。

## 测试

点击按钮后，Artikel 表的内容将出现在 ListBox 中。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1216_0.png)

## 备注

- 通过源代码可以研究典型的 ADO.NET 数据库应用程序流程：打开连接、传输数据、关闭连接。
- 在遍历记录时，你会徒劳地寻找旧 ADO Recordset 对象中熟悉的 MoveFirst、MoveNext 等方法。在 ADO.NET 中完全没有这种必要，因为所有记录几乎像数组一样存储在 DataSet 中，可以立即（按索引）访问，而无需费力地“移动”过去。

## R412 将 ListBox 绑定到 DataView

诸如 ListBox 或 ComboBox 之类的控件可以通过其 DataSource 属性直接绑定到 DataTable（及其他对象）。在此过程中，DataView 对象在后台充当中介。该对象公开 DataTable 的信息，并允许例如过滤、排序或搜索。

本示例展示了如何显式使用 DataView 对象在 ListBox 中显示 DataTable 的信息，并演示了如何选择单个条目并显示详细信息。

### 界面

在启动窗体 Form1 上放置一个 ListBox 以及多个用于显示详细信息的 Label（参见运行时截图）。

### 源代码

```
using System.Data.OleDb;

public partial class Form1 : Form
{
    ...
    private DataView dv = null;
```

在构造函数中，ListBox 会被清空，然后填充 Nordwind.mdf 中单价低于 25 欧元的文章名称。

```
public Form1()
{
    InitializeComponent();
    listBox1.Items.Clear();
    fillListBox();
}
```

以下例程填充 ListBox：

```
private void fillListBox()
{
    OleDbConnection conn = new OleDbConnection("Provider=Microsoft.Jet.OLEDB.4.0; " +
        "Data Source=Nordwind.mdb;");
    OleDbCommand cmd = new OleDbCommand(
        "SELECT * FROM Artikel ORDER BY Artikelname", conn);
    OleDbDataAdapter da = new OleDbDataAdapter(cmd);
    DataTable dt = new DataTable();
    da.Fill(dt);
    dv = new DataView(dt); // DataView erzeugen
    dv.RowFilter = "Einzelpreis < 25"; // Filterkriterium festlegen

    listBox1.DataSource = dv; // ListBox anbinden
    listBox1.ValueMember = "ArtikelNr"; // Schlüsselspalte
    listBox1.DisplayMember = "Artikelname"; // Anzeigespalte
}
```

在 SelectedIndexChanged 事件中，可以找到选择 ListBox 中特定行并在 Label 中显示的合适位置：

```
private void listBox1_SelectedIndexChanged(object sender, EventArgs e)
{
    label1.Text = dv[listBox1.SelectedIndex].Row[0].ToString();
    label2.Text = dv[listBox1.SelectedIndex].Row["Artikelname"].ToString();
    label3.Text = dv[listBox1.SelectedIndex].Row["Liefereinheit"].ToString();
    decimal ep = Convert.ToDecimal(dv[listBox1.SelectedIndex].Row["Einzelpreis"]);
    label4.Text = ep.ToString("C");
}
```

