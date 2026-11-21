

## 在 GUI 环境中创建文件

本章的文件写入和读取示例均使用了控制台应用程序，以便你能在最简单的环境下专注于文件的功能。不过，你也可以在 GUI 环境中写入和读取文件。在接下来的步骤中，你将创建两个应用程序。第一个允许用户使用窗体输入发票记录并将其存储在文件中。第二个应用程序允许用户使用窗体查看存储的记录。

要编写一个创建文件的 GUI 应用程序：

- 1. 打开 Visual Studio IDE，启动一个名为 EnterInvoices 的新 Windows 窗体应用程序项目。
- 2. 通过进行以下更改，创建一个如图 13-25 所示的窗体：
  - 将窗体的 Text 属性更改为 Invoice Data。
  - 将一个 Label 拖到窗体上，并将其 Text 属性更改为 Enter invoice data。将 Label 的 Font 增大到 12。
  - 将另外三个 Label 拖到窗体上，并将其 Text 属性分别更改为 Invoice number、Last name 和 Amount。
  - 将三个 TextBox 拖到窗体上三个描述性 Label 的旁边。将三个 TextBox 的 Name 属性分别更改为 invoiceBox、nameBox 和 amountBox。
  - 将一个 Button 拖到窗体上，将其 Name 更改为 enterButton，并将其 Text 更改为 Enter record。如果需要，调整 enterButton 的大小，使其所有文本都可见。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_631_0.png)

- 3. 查看窗体的代码。在类的开头，Form1() 构造函数之前，添加图 13-26 所示的着色代码。新代码包含执行以下操作的语句：
  - 声明一个分隔符，用于在输出文件中分隔记录。
  - 声明路径和文件名。如果要将文件存储在系统上的其他位置，可以更改路径。
  - 声明每个发票的编号、名称和金额的变量。
  - 打开文件并将其与 StreamWriter 关联。

```csharp
namespace EnterInvoices
{
    public partial class Form1 : Form
    {
        const string DELIM = ",";
        const string FILENAME =
            @"C:\\C#\\Chapter.13\\invoices.txt";
        int num;
        string name;
        double amount;
        static FileStream outFile = new
            FileStream(FILENAME, FileMode.Create,
            FileAccess.Write);
        StreamWriter writer = new StreamWriter(outFile);
        public Form1()
        {
            InitializeComponent();
        }
    }
}
```

3 更多

在第 11 章中，你了解到，在文件名前放置一个 at 符号 (@) 表示字符串中的所有反斜杠都应按字面解释。这意味着路径中的反斜杠不会被解释为转义序列字符。

图 13-26 EnterInvoices 程序的部分代码，已输入的语句着色

- 4. 在文件顶部的其他 using 语句旁边，添加以下内容，以便可以声明 FileStream：
  using System.IO;

- 5. 单击 **全部保存**（并在工作过程中定期执行此操作）。返回设计视图，双击 **输入记录** 按钮。如图 13-27 的着色部分所示，在方法中添加语句，以接受来自三个 TextBox 中每个的数据，并将每个字段转换为适当的类型。然后将每个字段写入文本文件，用分隔逗号分隔。最后，清除 TextBox 字段，以便用户输入新的一组数据。

```csharp
private void enterButton_Click(object sender, EventArgs e)
{
    num = Convert.ToInt32(invoiceBox.Text);
    name = nameBox.Text;
    amount = Convert.ToDouble(amountBox.Text);
    writer.WriteLine(num + DELIM + name + DELIM + amount);
    invoiceBox.Clear();
    nameBox.Clear();
    amountBox.Clear();
}
```

图 13-27 EnterInvoices 程序 enterButton_Click() 方法的代码

- 6. 找到 `Dispose()` 方法，当用户单击 Close 按钮以关闭窗体时，该方法将执行。在 Visual Studio IDE 中查找该方法的快捷方式是：从主菜单选择 **编辑**，单击 **查找和替换**，单击 **快速查找**，并在 Find What: 框中键入 `Dispose`。（Look in 设置可以是 **整个解决方案** 或 **当前项目**。）该方法将出现在屏幕上。添加两条语句来关闭 `writer` 和 `outFile`，如图 13-28 的着色语句所示。

```csharp
protected override void Dispose(bool disposing)
{
    writer.Close();
    outFile.Close();
    if (disposing && (components != null))
    {
        components.Dispose();
    }
    base.Dispose(disposing);
}
```

图 13-28 EnterInvoices 程序中的 `Dispose()` 方法

- 7. 单击 **全部保存**。运行程序。当窗体出现时，在每个 TextBox 中输入数据，完成后单击 **输入记录** 按钮。TextBox 将被清除，以便你输入另一条记录。在关闭窗体之前，至少输入三条记录。图 13-29 显示了正在进行的数据输入。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_633_0.png)

图 13-29 在 EnterInvoices 应用程序中输入数据

## 将文件数据读入窗体

在接下来的步骤中，你将创建一个可用于从文件读取记录的窗体。

要将数据读入窗体：

- 1. 在 Visual Studio 中打开一个新的 Windows 项目，并将其命名为 **ViewInvoices**。
- 2. 通过进行以下更改，创建一个如图 13-30 所示的窗体：
  - 将 Form1 的 Text 更改为 Invoice Data。
  - 添加四个 Label，文本、字体和大致位置如图 13-30 所示。（你可以单击组件 Text 属性旁边的向下箭头，然后键入多行文本。）
  - 添加一个文本为 View records 的 Button。
  - 添加三个 TextBox。分别将它们命名为 invoiceBox、nameBox 和 amountBox。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_634_0.png)

图 13-30 ViewInvoices 窗体

- 3. 在 IDE 中，双击 View records 按钮以查看代码。
- 4. 添加图 13-31 中的着色语句。它们包括：
  - 一条 using System.IO 语句
  - 文件分隔符字符和文件名的常量
  - 一个用于读取记录的字符串和一个用于将读入的字符串分隔开的字符串数组
  - 用于处理输入文件的 FileStream 和 StreamReader
  - 在 button1_Click() 方法中，从文件读取一行并将其拆分为三个组件的语句

> **注意：** 如果在 EnterInvoices 程序中为 Invoices.txt 文件使用了不同的路径，请相应更改此文件的路径。

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Text;
using System.Windows.Forms;
using System.IO;
```

图 13-31 ViewInvoices 应用程序的部分代码（续）

```csharp
namespace ViewInvoices
{
    public partial class Form1 : Form
    {
        const char DELIM = ',';
        const string FILENAME = @"C:\C#\Chapter.13\Invoices.txt";
        string recordIn;
        string[] fields;
        static FileStream file = new FileStream(FILENAME,
            FileMode.Open, FileAccess.Read);
        StreamReader reader = new StreamReader(file);
        public Form1()
        {
            InitializeComponent();
        }
        private void button1_Click(object sender, EventArgs e)
        {
            recordIn = reader.ReadLine();
            fields = recordIn.Split(DELIM);
            invoiceBox.Text = fields[0];
            nameBox.Text = fields[1];
            amountBox.Text = fields[2];
        }
    }
}
```

图 13-31（续）

- 5. 在 Form1.Designer.cs 文件的 Dispose() 方法中添加两条 Close() 语句，如图 13-32 所示。

```csharp
protected override void Dispose(bool disposing)
{
    reader.Close();
    file.Close();
    if (disposing && (components != null))
    {
        components.Dispose();
    }
    base.Dispose(disposing);
}
```

图 13-32 ViewInvoices 程序的 Dispose() 方法

