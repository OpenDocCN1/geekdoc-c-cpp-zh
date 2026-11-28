

第 32 行：此语句使用 `outputFile` 变量调用 `StreamWriter` 类的 `WriteLine` 方法。`nameTextBox` 控件的 Text 属性作为参数传递。结果是，输入到文本框中的值被写入 Friend.txt 文件。

第 35 行：此语句关闭 Friend.txt 文件。

第 38 行：此语句显示一个消息框，以告知用户名称已写入文件。

- 步骤 4：将视图切换回 *设计器*，然后双击 `exitButton` 控件。在代码编辑器中，您将看到一个名为 `exitButton_Click` 的空事件处理程序。通过键入程序 5-4 中第 49–50 行所示的代码来完成 `exitButton_Click` 事件处理程序。

- 步骤 5：保存项目。然后，在键盘上按 `Enter` 键，或单击工具栏上的“开始调试”按钮来编译并运行应用程序。
- 向 `nameTextBox` 控件中输入一个名称，然后单击“写入名称”按钮。您应该会看到一个消息框出现，告知名称已写入文件。单击“确定”按钮关闭消息框；然后单击应用程序窗体上的“退出”按钮以结束应用程序。

- 步骤 6：现在您将查看应用程序创建的 Friend.txt 文件的内容。单击菜单栏上的“文件”，然后单击“打开”，再单击“文件”...

- 步骤 7：您现在应该看到“打开文件”窗口，正在查看 Friend File 项目文件夹的内容。如图 5-23 所示，打开 bin 文件夹，然后打开 Debug 文件夹，然后选择文件 Friend.txt。（您可能看不到 .txt 扩展名，具体取决于系统的设置。）单击“打开”按钮。

### 图 5-23 在“打开文件”窗口中打开 Friend.txt 文件

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_320_0.png)

步骤 8：您现在应该在 Visual Studio 中看到 Friend.txt 文件的内容，如图 5-24 所示。（图中的示例显示用户将 Tim Owens 写入文件后的文件内容。）检查完文件内容后，可以关闭其选项卡。我们将在下一个教程中回到此项目。

### 图 5-24 Visual Studio 中显示的 Friend.txt 文件示例内容

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_321_0.png)

## 程序 5-4 Friend File 应用程序的已完成 Form1 代码

```
1 using System;
2 using System.Collections.Generic;
3 using System.ComponentModel;
4 using System.Data;
5 using System.Drawing;
6 using System.Linq;
7 using System.Text;
8 using System.Threading.Tasks;
9 using System.Windows.Forms;
10 using System.IO;
11
12 namespace Friend_File
13 {
14     public partial class Form1 : Form
15     {
16         public Form1()
17         {
18             InitializeComponent();
19         }
20
21         private void writeNameButton_Click(object sender, EventArgs e)
22         {
23             try
24             {
25                 // Declare a StreamWriter variable.
26                 StreamWriter outputFile;
27
28                 // Create a file and get a StreamWriter object.
29                 outputFile = File.CreateText("Friend.txt");
30
31                 // Write the friend's name to the file.
32                 outputFile.WriteLine(nameTextBox.Text);
33
34                 // Close the file.
35                 outputFile.Close();
36             }
37     // Let the user know the name was written.
38     MessageBox.Show("The name was written.");
39     }
40     catch (Exception ex)
41     {
42         // Display an error message.
43         MessageBox.Show(ex.Message);
44     }
45     }
46
47     private void exitButton_Click(object sender, EventArgs e)
48     {
49         // Close the form.
50         this.Close();
51     }
52 }
```

## 将数值数据写入文本文件

您可以使用 StreamWriter 类的 WriteLine 或 Write 方法将数字（如 int、double 和 decimal）写入文本文件，但数字会被转换为字符串。例如，请查看以下示例代码（摘自学生示例程序的 Chap05 文件夹中的 Number File 项目）：

```
1  private void writeNumbersButton_Click(object sender, EventArgs e)
2  {
3      try
4      {
5          // Declare a StreamWriter variable.
6          StreamWriter outputFile;
7
8          // Create a file and get a StreamWriter object.
9          outputFile = File.CreateText("Numbers.txt");
10

11         // Write the numbers 1 through 10 to the file.
12         for (int count = 1; count <= 10; count++)
13         {
14             outputFile.WriteLine(count);
15         }
16

17         // Close the file.
18         outputFile.Close();
19     }
20     catch (Exception ex)
21     {
22         // Display an error message.
23         MessageBox.Show(ex.Message);
24     }
25 }
```

当此事件处理程序执行时，第 9 行会创建一个名为 Numbers.txt 的文本文件，第 12–15 行中的循环会将数字 1–10 写入文件。图 5-25 显示了使用记事本打开时文件的外观。

### 图 5-25 在记事本中打开的 Numbers.txt 文件

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_323_0.png)

## 将数据追加到现有文件

当您调用 File.CreateText 方法打开文件，而参数指定的文件已存在时，该文件会被擦除，并创建一个同名的新空文件。例如，当您运行在教程 5-4 中完成的 Friend File 应用程序时，每次单击“写入名称”按钮，Friend.txt 文件都会被擦除，并创建一个新文件。

有时，您希望保留现有文件并将新数据追加到其当前内容中。要将数据追加到现有文件，请使用 File.AppendText 方法打开它。它的工作方式类似于 File.CreateText 方法，但如果文件已存在，则不会擦除该文件。写入文件的任何数据都会追加到文件的现有内容中。

例如，假设 Names.txt 文件存在，并包含图 5-26 所示的数据：

### 图 5-26 Names.txt 文件

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_323_1.png)

以下代码打开文件并将其他数据追加到其现有内容中：

```
1 StreamWriter outputFile;
2 outputFile = File.AppendText("Names.txt");
3
4 outputFile.WriteLine("Lynn");
5 outputFile.WriteLine("Steve");
6 outputFile.WriteLine("Bill");
7
8 outputFile.Close();
```

此代码执行后，Names.txt 文件包含图 5-27 所示的数据：

### 图 5-27 追加数据后的 Names.txt 文件

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_324_0.png)

## 教程 5-5：将数据追加到 Friend.txt 文件

### 视频笔记
教程 5-5：
将数据追加到 Friend.txt 文件

在本教程中，您将修改 Friend File 应用程序，使其将数据追加到 Friend.txt 文件。当用户单击“写入名称”按钮时，应用程序不会擦除文件的当前内容，而是将 nameTextBox 控件的内容添加到 Friend.txt 文件中。

- 步骤 1：如果教程 5-4 中的 Friend File 项目当前未在 Visual Studio 中打开，请立即打开它。

- 步骤 2：在代码编辑器中打开 Form1 的代码。您将修改 WriteNameButton_Click 事件处理程序。本教程末尾的程序 5-5 显示了在您进行以下更改后，事件处理程序代码的外观：
- 第 8 行和第 9 行：按所示更改注释，以反映第 10 行将打开 Friend.txt 文件的方式。
- 第 10 行：更改此语句，使其调用 File.AppendText 方法，而不是 File.CreateText 方法。
- 第 21–25 行：添加这些行中所示的新注释和语句。第 22 行清除 nameTextBox 控件的内容，第 25 行将焦点设置到 nameTextBox 控件。这使得向文件添加多个名称更加方便。

- 步骤 3：保存项目。然后，在键盘上按 `F5` 键，或单击工具栏上的“开始调试”按钮来编译并运行应用程序。
- 向 nameTextBox 控件中输入一个名称，然后单击“写入名称”按钮。您应该会看到一个消息框，告知名称已写入文件。当您单击“确定”按钮关闭消息框时，请注意 nameTextBox 已被清除，并且焦点已交给文本框。输入另一个名称，然后单击“写入名称”按钮。您会再次看到消息框。单击“确定”按钮关闭消息框，然后单击“退出”按钮结束应用程序。

- 步骤 4：现在您将查看 Friend.txt 文件的内容。单击菜单栏上的“文件”，然后单击“打开”，再单击“文件”。
- 您应该会看到“打开文件”窗口，正在查看 Friend File 项目文件夹的内容。打开 bin 文件夹，然后打开 Debug 文件夹，然后选择

