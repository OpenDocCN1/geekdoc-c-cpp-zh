

将 ListViewItem 对象添加到 ListView 组件相当于添加一行：

```
}
listView1.Items.Add(item);
}
}
```

### 测试

显示的表格完全对应数组的内容。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_282_0.png)

### 注释

乍一看，尝试用 ListBox 来简化似乎是个好主意，但这会走弯路，因为 ListBox 不适合表格形式的数字显示，请参见

- R79 了解 ListBox

showListView 例程可通用，因为它接受每个传入的数组，且不依赖于其维度。

## R93 用 DataSet 的内容填充 ListView

要查看 DataSet 的内容，你自然会首先想到 DataGridView 或 DataGrid 组件，它们已具备“内置”的数据绑定功能（参见 ADO.NET 第 15 章）。

作为一种简单的替代方案，（至少当仅涉及显示而不涉及编辑数据时）ListView 组件也可供选择，但你需要“手动”编程其实现数据绑定。

ListView 控件不仅能以理想方式显示文件系统（参见 Windows 资源管理器）中的信息，还能显示 XML 文件或数据库中的信息。

通常，ListView 控件会与各种图形符号一起使用，这些符号通常来自 ImageList。

这些图标连同描述性文本共同代表一个 ListViewItem。

此外，还可以向 ListViewItem 添加任意数量的 SubItems，用于存储更多信息。

例如，如果 ListView 要显示文件列表，SubItems 可以显示更多详细信息，如文件大小或修改日期。

下图以 Windows 资源管理器为例说明了这一点，当你在“查看”菜单中选择“详细信息”条目时。

| 名称 | 修改日期 | 大小 |
| :--- | :--- | :--- |
| 04 RessourcenAuslesen | 13.02.2008 10:14 | |
| DataSet ListView | 19.02.2008 18:28 | |
| FirstListBox | 20.11.2007 12:20 | |
| ListView Sort | 19.02.2008 22:06 | |
| ListView Sort_2 | 20.02.2008 08:47 | |
| ListViewSort | 19.02.2008 12:35 | |
| SerialPort.VM | 07.01.2008 18:46 | |
| InsKochbuch.odt | 18.02.2008 12:12 | 145 KB |
| NotifyIcon.ocd | 12.01.2008 19:40 | 78 KB |

注意：要显示 SubItem 信息，必须将 ListView 的 View 属性设置为 View.Details。

但这还不是全部。你还必须创建 ColumnHeader 对象，并将它们添加到 ListView 的 Columns 属性中。这样可以实现类似于 DataGrid 或 DataGridView 控件的显示。

本食谱演示了如何编程显示数据库 Nordwind.mdb 中的文章表。此处不添加图标。

### 界面

在启动窗体上放置一个适当放大的 ListView 组件（请参见食谱末尾的运行时截图）。

### 源代码

```
using System.Data.OleDb;

public partial class Form1 : Form
{

```

在 Form1 的构造函数中，配置 ListView 并调用显示：

```
public Form1()
{
    InitializeComponent();

    initializeListView(); // ListView initialisieren
    displayList(); // DataSet-Inhalt in ListView anzeigen
}
```

初始化例程：

```
private void initializeListView()
{

```

重要的是设置详细视图：

```
listView1.View = View.Details;
```

其他设置：

```
listView1.AllowColumnReorder = true; // Spalten verschiebbar
listView1.GridLines = true; // Gitterlinien anzeigen
```

按升序对项目进行排序：

```
listView1.Sorting = SortOrder.Ascending;
```

为每个 ListViewItem 添加列：

```
listView1.Columns.Add("Artikelname", 200, HorizontalAlignment.Left);
listView1.Columns.Add("Artikelnr.", 70, HorizontalAlignment.Left);
listView1.Columns.Add("Einzelpreis", 70, HorizontalAlignment.Right);
listView1.Columns.Add("Verfallsdatum", 100, HorizontalAlignment.Left);
```

以下帮助方法连接到数据库 Nordwind.mdb（该数据库位于应用程序目录中），并提供一个包含文章表内容的 DataSet。由于该代码与本食谱内容没有直接关系（DataSet 无关数据来源），因此省略了注释：

```
public DataSet getArtikels()
{
    OleDbConnection conn = new OleDbConnection(
        "Provider=Microsoft.Jet.OLEDB.4.0;Data Source=Nordwind.mdb;");
```

```
string selStr =
    "SELECT ArtikelNr, Artikelname, Einzelpreis, Verfallsdatum FROM Artikel";
OleDbDataAdapter da = new OleDbDataAdapter(selStr, conn);
try
{
    DataSet ds = new DataSet();
    conn.Open();
    da.Fill(ds, "Artikel");
    conn.Close();
    return ds;
}
catch (Exception ex)
{
    MessageBox.Show(ex.Message, "Kann nicht auf die Daten zugreifen!",
    MessageBoxButtons.OK, MessageBoxIcon.Error);
    conn.Close();
    return null;
}
}
```

### 在 ListView 中显示 DataSet 内容：

```
private void displayList()
{
}
```

### 填充 DataSet：

```
DataSet ds = getArtikels();
```

### 从 DataSet 中获取文章表：

```
DataTable dt = ds.Tables["Artikel"];
```

### 遍历 DataTable 中的所有 DataRow：

```
for (int i = 0; i < dt.Rows.Count; i++)
```

### 第 i 行的 DataRow 对象：

```
DataRow dr = dt.Rows[i];
```

### 创建 ListViewItem：

```
ListViewItem lvi = new ListViewItem(dr["Artikelname"].ToString());
```

### 向 ListViewItem 添加三个 SubItem：

```
lvi.SubItems.Add(dr["Artikelname"].ToString());
lvi.SubItems.Add(dr["Einzelpreis"].ToString());
DateTime d = Convert.ToDateTime(dr["Verfallsdatum"]);
lvi.SubItems.Add(d.ToString("d"));
```

### 向 ListView 添加一整行（带三个 SubItem 的 ListViewItem）：

```
listView1.Items.Add(lvi);
}
```

### 测试

程序启动几秒钟后，将出现填充好的 ListView，按左侧列的条目排序（这些是实际的 ListViewItem，其他列显示 SubItem）。

注意：用鼠标拖动列标题并更改列的顺序。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_286_0.png)

### 注释

- 过期日期列不属于 Nordwind 数据库的标准文章表，仅添加该列是为了能够除了 String、Decimal 和 Int32 之外还研究 DateTime 数据类型。

- 如你所见，ListView 控件的排序功能由其 Sorting 属性提供。但这样我们只能为 ListViewItem 定义 SortingOrder（Ascending、Descending、None）。因此在我们的示例中，这仅影响 Artikelname 列。但是，如果我们想按其中一个 SubItem 列（ArtikelNr、Einzelpreis、Verfallsdatum）排序，则必须自己定义相应的排序（请参见下一个食谱）。

## R94 在 ListView 中按任意列排序

如果你不仅想按 ListViewItem 列排序，还想按 ListView 的任意 SubItem 列排序，则必须将从 IComparer 接口派生的自定义类的实例分配给 ListView 的 ListViewItemSorter 属性。在此类中，你必须自己实现接口给定的 Compare 方法，以处理 SubItems 中封装的各种数据类型。

本食谱扩展了前一个食谱 R93，添加了自定义排序类 CListViewItemComparer，从而可以按 ArtikelNr、Einzelpreis 和 Verfallsdatum 列对 ListView 进行排序。

对于初学者来说，这个示例也是关于接口处理的一个很好的练习。

### 界面

它仅由放置在启动窗体 Form1 上的 ListView 组成（请参见前一个食谱）。

### 源代码 CListViewItemComparer

向前一个项目添加一个名为 CListViewItemComparer 的新类。

如果你通过“项目/添加类...”菜单生成类的框架代码，则最重要的命名空间已默认包含。此外，你还需要引入：

```
using System.Windows.Forms; // wegen SortOrder
using System.Collections; // wegen IComparer

现在可以开始了：

namespace WindowsFormsApplication1
{
   public class CListViewItemComparer : IComparer
   {

```

以下私有变量最好在声明时立即初始化。

