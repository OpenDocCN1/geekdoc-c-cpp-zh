
请注意，现有文件的内容会被 FileStream 覆盖。要保留文件的原始内容，请使用 FileMode.Append。还有其他描述如何打开文件的 FileMode 常量；我们将在示例中使用这些常量时进行介绍。常量 FileAccess.Write 表示程序只能使用 FileStream 对象执行写入操作。第三个构造函数参数还有另外两个常量——FileAccess.Read 用于只读访问，FileAccess.ReadWrite 用于读写访问。

第 59 行会在打开文件或创建 StreamWriter 出现问题时捕获 IOException。如果是这样，程序会显示一条错误消息（第 62–63 行）。如果未发生异常，则文件已打开以供写入。

> **常见编程错误 17.1** 在尝试在程序中使用文件之前未能打开文件是一个逻辑错误。

### enterButton_Click 方法

在每个 TextBox 中键入信息后，用户单击 Enter，这会调用 enterButton_Click（第 70–119 行）将 TextBoxes 中的数据保存到用户指定的文件中。如果用户输入了有效的账户号（即大于零的整数），第 89–92 行会创建一个包含 TextBox 值的 Record。如果用户在某个 TextBox 中输入了无效数据（例如 Balance 字段中包含非数字字符），程序会抛出 FormatException。第 111–115 行的 catch 块通过通知用户（通过 MessageBox）格式不正确来处理此类异常。

如果用户输入了有效数据，第 95–97 行会通过调用在第 53 行创建的 StreamWriter 对象的 WriteLine 方法将记录写入文件。WriteLine 方法将一系列字符写入文件。StreamWriter 对象使用 FileStream 参数构造，该参数指定 StreamWriter 将向其输出文本的文件。StreamWriter 类（与本章讨论的大多数类一样）属于 System.IO 命名空间。最后，会清空 TextBoxes，以便用户可以开始输入下一条记录的数据。

### exitButton_Click 方法

当用户单击 Exit 时，会执行 exitButton_Click（第 122–135 行）。第 126 行关闭 StreamWriter（如果它不为 null），这会自动关闭底层的 FileStream。然后，第 134 行终止程序。请注意，Close 方法在 try 块中被调用。如果文件或流无法正确关闭，Close 方法会抛出 IOException。在这种情况下，通知用户文件或流中的信息可能已损坏非常重要。

> **性能提示 17.1** 在不再需要资源时显式释放它们，可使其立即可供其他程序重用，从而提高资源利用率。

- 我们可以通过在第 83 行使用 int.TryParse 和 decimal.TryParse 来防止这些异常——我们在本章的应用中选择不这样做，因为这样会给应用添加许多逻辑行（这些应用已经很长了）。但是，防止此类异常被认为是更好的做法。

### 示例数据

要测试程序，我们输入了图 17.5 中所示账户的信息。该程序未描绘数据记录在文件中的存储方式。要验证文件是否已成功创建，我们将在下一节创建一个程序来读取和显示文件。由于这是一个文本文件，你可以在任何文本编辑器中打开它以查看其内容。

| 账户号 | 名 | 姓 | 余额 |
|---|---|---|---|
| 100 | Nancy | Brown | -25.54 |
| 200 | Stacey | Dunn | -114.33 |
| 300 | Doug | Barker | 0.00 |
| 400 | Dave | Smith | 258.34 |
| 500 | Sam | Stone | 34.98 |

![](img/0bb58a0bf8cd9ce396869b1f2d921360_750_0.png)

## 17.4 从顺序访问文本文件读取数据

上一节演示了如何创建用于顺序访问应用的文件。在本节中，我们讨论如何从文件顺序读取（或检索）数据。类 ReadSequentialAccessFile（图 17.6）从图 17.4 中程序创建的文件读取记录，然后显示每条记录的内容。本示例中的大部分代码与图 17.4 相似，因此我们仅讨论该应用的独特方面。

```
1 // Fig. 17.6: ReadSequentialAccessFileForm.cs
2 // Reading a sequential-access file.
3
4 using System;
5 using System.Windows.Forms;
6 using System.IO;
7 using BankLibrary;
8
9 namespace ReadSequentialAccessFile
10 {
11    public partial class ReadSequentialAccessFileForm : Form
12    {
13       private StreamReader fileReader; // reads data from a text file
14
15       // parameterless constructor
16       public ReadSequentialAccessFileForm()
17       {
18          InitializeComponent();
19       }
```

![](img/0bb58a0bf8cd9ce396869b1f2d921360_750_1.png)

// invoked when user clicks the Open button
private void openButton_Click(object sender, EventArgs e)
{
// create and show dialog box enabling user to open file
DialogResult result; // result of OpenFileDialog
string fileName; // name of file containing data

using (OpenFileDialog fileChooser = new OpenFileDialog())
{
result = fileChooser.ShowDialog();
fileName = fileChooser.FileName; // get specified name

// ensure that user clicked "OK"
if (result == DialogResult.OK)
{
ClearTextBoxes();

// show error if user specified invalid file
if (string.IsNullOrEmpty(fileName))
{
MessageBox.Show("Invalid File Name", "Error",
MessageBoxButtons.OK, MessageBoxIcon.Error);
}
else
{
try
{
// create FileStream to obtain read access to file
FileStream input = new FileStream(
fileName, FileMode.Open, FileAccess.Read);

// set file from where data is read
fileReader = new StreamReader(input);

openButton.Enabled = false; // disable Open File button
nextButton.Enabled = true; // enable Next Record button
}
catch (IOException)
{
MessageBox.Show("Error reading from file",
"File Error", MessageBoxButtons.OK,
MessageBoxIcon.Error);
}
}
}
}
}

// invoked when user clicks Next button
private void nextButton_Click(object sender, EventArgs e)
{
try
{

// get next record available in file
var inputRecord = fileReader.ReadLine();

if (inputRecord != null)
{
   string[] inputFields = inputRecord.Split(',');

   // copy string-array values to TextBox values
   SetTextBoxValues(inputFields);
}
else
{
   // close StreamReader and underlying file
   fileReader.Close();

   openButton.Enabled = true; // enable Open File button
   nextButton.Enabled = false; // disable Next Record button
   ClearTextBoxes();
}

// notify user if no records in file
MessageBox.Show("No more records in file", string.Empty,
   MessageBoxButtons.OK, MessageBoxIcon.Information);
}
catch (IOException)
{
   MessageBox.Show("Error Reading from File", "Error",
   MessageBoxButtons.OK, MessageBoxIcon.Error);
}
}
}
}
```

a) 带有 Open File 按钮的 BankUI 图形用户界面

![](img/0bb58a0bf8cd9ce396869b1f2d921360_752_0.png)

![](img/0bb58a0bf8cd9ce396869b1f2d921360_753_0.png)

![](img/0bb58a0bf8cd9ce396869b1f2d921360_753_1.png)

![](img/0bb58a0bf8cd9ce396869b1f2d921360_753_2.png)

图 17.6 | 读取顺序访问文件。（第 4 部分，共 4 部分。）

### openButton_Click 方法

当用户单击 Open File 时，程序会调用事件处理程序 openButton_Click（第 21–66 行）。第 27 行创建一个 OpenFileDialog，第 29 行调用其 ShowDialog 方法以显示“打开”对话框（参见图 17.6 中的第二张屏幕截图）。保存和打开对话框类型的行为和 GUI 相同，只是将“保存”替换为“打开”。如果用户选择了有效的文件名，第 49–50 行会创建一个 FileStream 对象并将其赋给引用 input。我们将常量 FileMode.Open 作为第二个参数传递给 FileStream 构造函数，以指示如果文件存在则 FileStream 应打开该文件，如果不存在则抛出 FileNotFoundException。（在此示例中，FileStream 构造函数不会抛出 FileNotFoundException，因为 openFileDialog 已配置为检查文件是否存在。）在上一个示例（图 17.4）中，我们使用具有仅写访问权限的 FileStream 对象将文本写入文件。在此示例（图 17.6）中，我们通过将常量 FileAccess.Read 作为第三个参数传递给 FileStream 构造函数来指定对文件的只读访问。此 FileStream 对象用于在第 53 行创建一个 StreamReader 对象。FileStream 对象指定了 StreamReader 对象将从中读取文本的文件。
