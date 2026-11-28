

7 using System.Text;
8 using System.Threading.Tasks;
9 using System.Windows.Forms;
10 using System.IO;
11
12 namespace Total_Sales
13 {
14 public partial class Form1 : Form
15 {
16 public Form1()
17 {
18 InitializeComponent();
19 }
20
21 private void calculateButton_Click(object sender, EventArgs e)
22 {
23 try
24 {
25 // Variables
26 decimal sales; // To hold a sales amount
27 decimal total = 0m; // Accumulator, set to 0
28
29 // Declare a StreamReader variable.
30 StreamReader inputFile;
31
32 // Open the file and get a StreamReader object.
33 inputFile = File.OpenText("Sales.txt");
34
35 // Read the file's contents.
36 while (!inputFile.EndOfStream)
37 {
38 // Get a sales amount.
39 sales = decimal.Parse(inputFile.ReadLine());
40
41 // Add the sales amount to total.
42 total += sales;
43 }
44
45 // Close the file.
46 inputFile.Close();
47
48 // Display the total.
49 totalLabel.Text = total.ToString("C");
50
51 }
52 catch (Exception ex)
53 {
54 // Display an error message.
55 MessageBox.Show(ex.Message);
56 }
57 }
58
59 private void exitButton_Click(object sender, EventArgs e)
60 {
61 // Close the form.
62 this.Close();
63 }
64 }
65 }

## 检查点

- 5.18 什么是输出文件？
- 5.19 什么是输入文件？
- 5.20 程序使用文件时必须执行哪三个步骤？
- 5.21 文本文件和二进制文件有什么区别？
- 5.22 文件访问有哪两种类型？这两者有什么区别？
- 5.23 如果要向文本文件写入数据，应创建哪种类型的对象？
- 5.24 如果要从文本文件读取数据，应创建哪种类型的对象？
- 5.25 如果调用 File.CreateText 方法且指定文件已存在，现有文件会怎样？
- 5.26 如果调用 File.AppendText 方法且指定文件已存在，现有文件会怎样？
- 5.27 本章讨论的 WriteLine 和 Write 方法有什么区别？
- 5.28 要打开文本文件以读取数据，应调用什么方法？
- 5.29 什么是文件的读取位置？最初，打开输入文件时读取位置在哪里？
- 5.30 如何从文本文件读取一行文本？
- 5.31 如何关闭文件？

- 5.32 假设 inputFile 引用一个与打开文件关联的 StreamReader 对象。以下哪个循环以正确的一般格式编写，以读取文件中的所有项？

循环 A：
```
while (inputFile.EndOfStream)
{
    // Read an item from the file.
}
```

循环 B：
```
while (!inputFile.EndOfStream)
{
    // Read an item from the file.
}
```

## 5.7 OpenFileDialog 和 SaveFileDialog 控件

**概念：** OpenFileDialog 和 SaveFileDialog 控件允许您的应用程序显示用于打开和保存文件的标准 Windows 对话框。这些对话框允许用户轻松指定文件的名称和位置。

迄今为止，本章中打开文件的应用程序都将文件名指定为字符串常量。然而，大多数 Windows 用户习惯于使用对话框来浏览磁盘以打开文件或保存文件的位置。您可以使用 OpenFileDialog 和 SaveFileDialog 控件为应用程序配备这些用途的标准 Windows 对话框。

### OpenFileDialog 控件

OpenFileDialog 控件显示标准的 Windows 打开对话框，如图 5-43 所示。打开对话框在必须打开现有文件的应用程序中很有用，因为它允许用户浏览系统并选择文件。

### 图 5-43 Windows 打开对话框

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_340_0.png)

### 将 OpenFileDialog 控件添加到您的项目中

要将 OpenFileDialog 控件添加到窗体，请双击工具箱窗口“对话框”组下的 OpenFileDialog 工具。创建控件后，它不会出现在窗体上，而是出现在设计器底部称为组件托盘的区域中。图 5-44 显示了 OpenFileDialog 控件在组件托盘中出现的示例。控件的默认名称是 OpenFileDialog1。与其他控件一样，您可以更改控件的 Name 属性来更改其名称。

### 显示打开对话框

在代码中，您可以通过调用 OpenFileDialog 控件的 ShowDialog 方法来显示打开对话框。例如，假设我们已创建一个 OpenFileDialog 控件并将其名称更改为 openFile。以下语句调用控件的 ShowDialog 方法：

```
openFile.ShowDialog();
```

但是，在大多数情况下，您会想知道用户是单击了“打开”按钮还是单击了“取消”按钮来关闭打开对话框。如果用户单击了“打开”按钮，则表示用户已选择文件并可以打开它。如果用户单击了“取消”按钮，则表示用户不想继续。

ShowDialog 方法返回一个值，指示用户单击了哪个按钮来关闭对话框。如果用户单击了“打开”按钮，则返回值 DialogResult.OK。如果用户单击了“取消”按钮，则返回值 DialogResult.Cancel。假设 openFile 是 OpenFileDialog 控件的名称，以下是调用 ShowDialog 方法并确定用户单击了“打开”按钮还是“取消”按钮的 if-else 语句示例：

```
if (openFile.ShowDialog() == DialogResult.OK)
{
    MessageBox.Show("You clicked the Open button.");
}
else
{
    MessageBox.Show("You clicked the Cancel button.");
}
```

### FileName 属性

当用户使用打开对话框选择文件时，文件的路径和文件名将存储在控件的 FileName 属性中。假设 openFile 是 OpenFileDialog 控件的名称。以下代码示例了如何显示打开对话框，如果用户单击“打开”按钮来关闭对话框，则打开所选文件：

```
StreamReader inputFile;

if (openFile.ShowDialog() == DialogResult.OK)
{
    // Open the selected file.
    inputFile = File.OpenText(openFile.FileName);

    // Continue processing the file...
}
else
{
    MessageBox.Show("Operation canceled.");
}
```

让我们仔细看看代码。第 1 行的语句声明了一个名为 `inputFile` 的 `StreamReader` 变量。第 3 行的 `if` 语句调用 `openFile` 控件的 `ShowDialog` 方法来显示“打开”对话框。如果用户单击“打开”按钮来关闭对话框，程序将继续执行第 6 行，在那里从控件的 `FileName` 属性中检索所选文件的名称并打开该文件。否则（如果用户单击“取消”按钮），程序将跳转到第 10 行的 `else` 子句。

> **提示：** 创建 `OpenFileDialog` 控件时，其 `FileName` 属性最初设置为控件的默认名称。例如，如果控件的默认名称是 `openFileDialog1`，则 `FileName` 属性也设置为 `openFileDialog1`。请务必始终删除 `FileName` 属性的默认值。

### InitialDirectory 属性

默认情况下，“打开”对话框显示用户 `Documents` 目录（即文件夹）的内容。您可以通过将路径存储在 `InitialDirectory` 属性中来指定最初要显示的其他目录。例如，以下代码在显示“打开”对话框之前将路径 `C:\Data` 存储在 `openFile` 控件的 `InitialDirectory` 属性中：

```
openFile.InitialDirectory = "C:\\Data";
if (openFile.ShowDialog() == DialogResult.OK)
{
    // Continue to process the selected file...
}
else
{
    // The operation was canceled.
}
```

在此示例中，显示“打开”对话框时，它将显示目录 `C:\Data` 的内容。

### Title 属性

默认情况下，“打开”对话框的标题栏中显示单词 `Open`。您可以通过更改控件的 `Title` 属性来更改标题栏中显示的默认文本。

### SaveFileDialog 控件

`SaveFileDialog` 控件显示标准的 Windows“另存为”对话框，如图 5-45 所示。“另存为”对话框允许用户浏览系统并选择即将保存的文件的位置和名称。

### 将 SaveFileDialog 控件添加到您的项目中

`SaveFileDialog` 控件与 `OpenFileDialog` 控件有很多共同之处。要将 `SaveFileDialog` 控件添加到窗体，请双击 `Toolbox` 窗口 `Dialogs` 组下的 `SaveFileDialog` 工具。创建控件后，它将出现在 `Designer` 底部的组件托盘中。控件将被赋予一个默认名称，例如 `saveFileDialog1`，但您可以使用 `Name` 属性更改名称。

### 显示“另存为”对话框

在代码中，您可以通过调用 `SaveFileDialog` 控件的 `ShowDialog` 方法来显示“另存为”对话框。例如，假设我们已创建一个 `SaveFileDialog` 控件

