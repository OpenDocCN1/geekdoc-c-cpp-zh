

## 向报告传递参数

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1423_0.png)

```
using Microsoft.Reporting.WinForms;
```

```
public partial class Form1 : Form
{
 ...
}
```

加载窗体时，以常规方式实例化并填充数据源：

```
private void Form1_Load(object sender, EventArgs e)
{
    NordwindDataSet rds = new NordwindDataSet();
    rds.ReadXml("Bestellungen.xml");
    ReportDataSource rds1 = new ReportDataSource("NordwindDataSet_Bestellungen");
    rds1.Value = rds.Bestellungen;
    reportViewer1.LocalReport.DataSources.Add(rds1);
    reportViewer1.LocalReport.ReportEmbeddedResource =
        "WindowsApplication1.Bestellungen.rdlc";
    comboBox1.SelectedIndex = 0;
    textBox1.Text = "9";
}
```

以下方法负责将两个参数传递给报表：

```
private void setParameters()
{
    ReportParameter[] prms = { new ReportParameter("prmKvCode", comboBox1.Text),
        new ReportParameter("prmMwFK", textBox1.Text) };
    reportViewer1.LocalReport.SetParameters(prms);
    this.reportViewer1.RefreshReport();
}
```

在 ComboBox 中选择客户或在 TextBox 中输入新的运费下限后，将调用方法 setParameters：

```
private void comboBox1_SelectedValueChanged(object sender, EventArgs e)
{
    setParameters();
}

private void textBox1_KeyUp(object sender, KeyEventArgs e)
{
    if ((e.KeyCode == Keys.Enter) && ((sender as TextBox).Text != String.Empty))
        setParameters();
}
```

### 测试

无论您选择其他客户还是输入新的最小金额，报表都会立即更新。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1424_0.png)

## R493 更多提示与技巧

### 在表格中实现分隔线

表格内不允许使用线条元素，请改为将行中文本框的 Border-Style 属性 Top 或 Bottom 设置为 Solid。

| 10308 | ANATR | 18.09.1996 | 1,61 € | Ana Trujillo Emparedados y helados |
| 10625 | | 08.08.1997 | 43,90 € | Ana Trujillo Emparedados y helados |
| 10759 | | 28.11.1997 | 11,99 € | Ana Trujillo Emparedados y helados |
| 10926 | | 04.03.1998 | 39,92 € | Ana Trujillo Emparedados y helados |
| | | | 97,42 € | |

### 货币格式化

在文本框属性窗口中，将 Format 属性设置为“c”。

### 日期格式化

在文本框属性窗口中，将 Format 属性设置为“d”。

### 分配交替行颜色

单击表格左侧宽灰色边缘以选中完整的详细行，并打开属性窗口 (F4)。为 Background-Color 属性输入以下表达式，以便行颜色在白色和浅黄色之间交替：

```
=IIf(RowNumber(Nothing) mod 2, "White", "#ffffc8")
```

| 10643 | ALFKI | 25.08.1997 | 29,46 € | Alfred's Futterkiste |
| 10692 | | 03.10.1997 | 61,02 € | Alfred's Futterkiste |
| 10702 | | 13.10.1997 | 23,94 € | Alfred's Futterkiste |
| 10835 | | 15.01.1998 | 69,53 € | Alfred's Futterkiste |
| 10952 | | 16.03.1998 | 40,42 € | Alfred's Futterkiste |
| 11011 | | 09.04.1998 | 1,21 € | Bottom-Dollar Markets |
| | | | 225,58 € | |

### 避免在布尔字段中显示 True 和 False

```
=IIf(Fields!dsbg.Value, "x", "")
```

... 将生成一个叉号代替 True，否则为空。

### 抑制显示零值

```
=IIF(Fields!Abgang.Value, "ja", "nein")
```

... 将生成 ja/nein 代替 True/False。

### 增加两个表格列之间的间距

例如，如果您为“Bemerk”列设置了 TextAlign = Left 的文本框，它与前一列之间几乎没有间距。但是，请在该文本框中输入以下表达式：

```
=Space(10) + Fields!Bemerkung.Value
```

... 文本现在向右开始 10 个空格，有利于提高清晰度。

### 消除烦人的秒数

```
=Format(Fields!Datum.Value, "dd/MM/yy HH:mm")
```

... 例如将生成 28.11.12 10:45。

### 设置小数位数

```
=Format(Fields!Liter.Value, "#0.00")
```

... 显示 2 位小数并至少有一个前导零，例如 0,20。

### 计算并格式化值

```
=Format(Fields!Brutto.Value / (1 + Fields!MwSt.Value / 100), "#,##0.00 Euro")
```

... 根据 Brutto 和 MwSt (0, 7, 19) 计算净值，并例如生成 12.345,67 Euro。

### 有关 Microsoft Reporting Services 的更多信息

有关 Microsoft 报表技术（例如评估报表事件以及创建子报表和发票窗体）的更多示例和信息，请参阅我们的书籍 [Datenbankprogrammierung mit Visual C# 2012]。

## 复杂示例

在本章中，我们将向您介绍一些实用的应用程序，它们也应成为您自身灵感的来源：

- 小型文本处理器（MDI 窗口、菜单栏、RichTextBox 控件、打印）
- 带随机访问文件的预订系统（文件访问、流、静态类）
- FTP 客户端（使用 FtpWebRequest/FtpWebResponse 进行上传和下载）
- 基于高斯算法的线性方程组求解程序（组件开发、动态数组、索引器）
- 复数计算器（OOP、运算符重载）
- 基于 CodeDOM 的公式计算器（CodeProvider、程序集、反射、图形）
- 通过串行接口进行测量值采集（SerialPort 控件）

所述应用程序并非自娱自乐，而是旨在以有趣的方式传授更高级的 .NET 编程技术的“特洛伊木马”。

## R494 小型文本处理程序

尽管此应用程序无法替代功能齐全的文本处理程序，但它通过一个贯穿示例展示了如何使用 MDI 窗口、组合菜单、RichTextBox 以及文件和字体对话框。第二部分将添加打印输出。

## MDI 框架窗口

我们的应用程序由两个窗体组成：MDI 框架窗口和一个子窗体。起初，我们只涉及启动窗体 *Form1*，因为子窗体将在运行时添加，并可以无限增殖。

将 *Form1* 的 *IsMdiContainer* 属性设置为 *True*。您会发现窗体的背景颜色变暗了一些。现在还将 *Name* 属性更改为 *MDIForm*。

从工具箱中将 *MenuStrip* 组件拖放到窗体上，并在菜单编辑器中创建下图或下表中显示的条目：

| &文件 | &窗口 | &帮助 |
| :--- | :--- | :--- |
| & 新建 | & 并排 | & 信息 |
| & 关闭 | & 层叠 | |
| - | | |
| & 退出 | | |

**注意：** 快捷键是通过在前面加上“&”字符创建的。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1428_0.png)

menuStrip1

### MDI 子窗体

虽然我们希望在应用程序中同时处理多个文档或 MDI 子窗体，但只需设计一个“原型”即可。通过 *项目|添加 Windows 窗体...* 添加另一个窗体 (*Form2*)，并将其名称更改为 *MDI-Child*。RichTextBox 组件将放置于此，设置其 Dock 属性为 Fill 后，它将完全填充窗口。

> **注意：** RichTextBox 类似于 TextBox，但功能强大得多，因为它几乎封装了一个小型文本处理程序的所有功能。

最后，添加 MenuStrip、ContextMenuStrip、OpenFileDialog、SaveFileDialog 和 FontDialog 组件：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1429_0.png)

此 MainMenu 组件的菜单设计比 MDI 框架窗口的菜单设计稍微复杂一些：

| &文件 | &编辑 | &格式 |
| :--- | :--- | :--- |
| & 打开 | & 剪切 | & 左对齐 |
| & 保存 | & 复制 | & 右对齐 |
| S&另存为 ... | & 粘贴 | Z&居中 |
| - | & 删除 | - |
| | - | & 字体 ... |
| | & 全选 | |

> **注意：** 最初应将“保存”条目的 Enabled 属性设置为 False，以迫使用户先为文件指定名称（另存为 ...）。

