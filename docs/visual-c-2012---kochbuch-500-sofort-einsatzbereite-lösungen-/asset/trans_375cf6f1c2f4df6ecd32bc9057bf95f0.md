

应用程序倒是可以稍微简化。但我们出于学习效果的考虑，特意将ADO.NET数据访问的两个基本步骤分开处理：

- 与数据源的连接仅用于将数据传输到DataSet的目的。
- 对数据的操作（此处仅为显示）在与数据源解耦的DataSet中进行。

## R392 访问SQL Server

> 注意：本示例的前提是安装了Microsoft SQL Server或SQL Server Express，或者Visual Studio 2012随附的SQL Server Express LocalDB。

对我们而言重要的示例数据库是Northwind（Access数据库Northwind.mdb的英文原版）。

> 注意：如果数据库不在SQL Server中，对我们来说也不应是问题，因为我们使用一个单独的数据库文件Northwind.mdf，该文件多次保存在图书数据中！

目标是在ListBox中显示来自伦敦的所有客户（Customers）的公司名称（CompanyName）。

## 界面

界面（ListBox和两个按钮）与前一个示例完全一致

- R391 访问Access数据库

## 源代码

首先将数据库Northwind.mdb复制到项目中（参见第1165页）。

接下来你会发现，除了将OleDb提供程序的类替换为SQLClient提供程序的类，并使用德语表名和列名外，与前一个示例没有显著差异。因此我们省略进一步的说明和注释。

```
using System.Data.SqlClient;

public partial class Form1 : Form
{
    ...
    private DataSet ds;
```

连接到SQL Server（Northwind.mdf位于应用程序目录中）：

```
private void button1_Click(object sender, EventArgs e)
{
}
```

在此示例中，我们使用SQL Server Express LocalDB：

```
string conStr = "Data Source=(LocalDB)\\v11.0;AttachDbFilename=|DataDirectory|\" +
    "\\Northwind.mdf;Integrated Security=True;User Instance=False";
SqlConnection conn = new SqlConnection(conStr);
ds = new DataSet();
string selStr = "SELECT * FROM Customers WHERE City = 'London'";
SqlDataAdapter da = new SqlDataAdapter(selStr, conn);
try
{
    conn.Open();
    da.Fill(ds, "LondonerKunden");
    conn.Close();
    MessageBox.Show("Verbindung mit SQL Server erfolgreich!");
}
catch(Exception ex)
{
    MessageBox.Show(ex.Message);
}
}
```

显示数据：

```
private void button2_Click(object sender, EventArgs e)
{
    DataTable dt = ds.Tables["LondonerKunden"];
    listBox1.Items.Clear();
    foreach (DataRow rw in dt.Rows)
    listBox1.Items.Add(rw["CompanyName"]);
}
}
```

## 测试

开始测试前，相应的SQL Server应已准备就绪（见上文），除非这已在启动Windows时自动完成。

点击“连接数据库”按钮后，可能需要一段时间才会出现成功确认。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1163_0.png)

如果超时时间（默认30秒）已过但仍未建立连接，将显示一条错误消息。

由于Northwind的默认内容与Northwind数据库一致，显示的数据通常应与R391相同。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1163_1.png)

## 备注

- 使用单独的数据库文件（.mdf）的一个优点是，你可以稍后将该文件随应用程序一起轻松分发，而无需在最终用户的SQL Server上安装数据库。
- 如果数据库已位于SQL Server中，你当然可以省略单独的数据库文件。此时只需更改连接字符串，例如：

```
"Data Source:\\SQLEXPRESS; Initial Catalog=Northwind;Integrated Security=True;"
```

- 作为SqlClient数据提供程序的替代方案，你也可以通过OLE DB数据提供程序访问SQL Server，但需要预期一定的性能损失。

## R393 将连接字符串存储在配置文件中

如果不将连接字符串硬编码到源代码中，而是将其存储在配置文件（App.config或<应用程序名称>.exe.config）中，则后续程序用户可以使用文本编辑器或XML编辑器编辑config文件，以根据需要调整连接字符串（因此程序无需重新编译）。其他设置（如SQL查询）也可以以这种方式保持灵活。

本示例以Access数据库Northwind.mdb为例演示了这一点。

## 界面

打开一个新项目（此处名为AppConfig）。在启动窗体上放置一个DataGridView和一个按钮。

继续将数据库Northwind.mdb复制到项目中（参见第1165页）。

## 输入标准应用程序设置

我们默认情况下假设Access数据库Northwind.mdb位于应用程序目录中。此外，默认应显示客户表。

选择菜单“项目”/<项目名称>“属性...”，打开“设置”选项卡。

在列表中输入设置NordwindConn和NordwindSQL：

| 名称 | 类型 | 范围 | 值 |
|---|---|---|---|
| NordwindConn | (连接字符串) | 应用程序 | Provider=Microsoft.Jet.OLEDB.4.0; Data Source=Nordwind.mdb |
| NordwindSQL | string | 应用程序 | SELECT * FROM Kunden |
| Setting | string | 用户 | |

注意：对于这两个条目，范围均设置为“应用程序”。

查看app.config文件可知，连接字符串已作为<应用程序名称>.Properties.Settings.Default.NordwindConn或<应用程序名称>.Properties.Settings.Default.NordwindConn出现在connectionStrings节中。而SQL字符串则位于applicationSettings节中。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1165_0.png)

## 源代码

```
using System.Data.OleDb;
public partial class Form1 : Form
{

```

两个全局变量（用于连接字符串和SQL查询）应接收应用程序设置中存储的值：

```
private string connStr = null;
private string sqlStr = null;
```

在“连接Access数据库”按钮背后是读取相应应用程序设置的代码：

```
private void button1_Click(object sender, EventArgs e)
{
    connStr = Properties.Settings.Default.NordwindConn;
    sqlStr = Properties.Settings.Default.NordwindSQL;
    connect();
}
```

连接到数据库并在数据网格中显示：

```
private void connect()
{
    OleDbConnection conn = new OleDbConnection(connStr);
    OleDbDataAdapter da = new OleDbDataAdapter(sqlStr, conn);
    DataTable dt = new DataTable();
    try
    {
        conn.Open();
        da.Fill(dt);
        dataGridView1.DataSource = dt;
    }
    catch (Exception ex)
    {
        dataGridView1.DataSource = null;
        MessageBox.Show(ex.Message, "Fehler");
    }
    finally
    {
        conn.Close();
    }
}
```

## 测试

程序启动后，你可以建立与数据库的连接。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1166_0.png)

## 备注

- 为了充分体会使用.config文件的优势，你可以例如将数据库*Northwind.mdb*从应用程序目录移动到另一个文件夹。随后，使用Windows附件中包含的记事本打开*bin\Debug*子目录中包含的*.exe.config*文件，并更正*Northwind.mdb*的路径。
- 此外，你还可以趁此机会将SQL查询更改为`SELECT * FROM Personal`。无需重新编译程序，更改即刻生效！

