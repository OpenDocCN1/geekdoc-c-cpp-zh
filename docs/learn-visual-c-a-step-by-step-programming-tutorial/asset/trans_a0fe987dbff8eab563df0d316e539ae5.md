
方法，通常）配置文件。我们在 Form FormClosing 事件中编写配置文件，原因有二。通常，应用程序会有一个退出按钮或菜单结构中的退出选项。退出应用程序的代码通常是：this.Close();

此语句将激活 Form FormClosing 事件。此外，大多数 Windows 应用程序在窗体右上角都有一个带 X 的小框，可用于停止应用程序。事实上，在本类构建的大多数应用程序中，我们需要使用此框来停止程序。单击此“X 框”时，您编写的任何退出例程都将被忽略，程序会立即转到 Form FormClosing 事件。

## 示例 7-6

### 配置文件

- 1. 我们将修改第 6 章构建的记事本编辑器，以在配置文件中保存四个信息：粗体状态、斜体状态、下划线状态和所选字体大小。打开记事本编辑器项目。如果您做过该问题，可使用示例 6-4 或问题 6-2。我使用问题 6-2（它包含一个关于窗体）。

- 2. 在代码窗口顶部的其他 using 语句中添加此行：using System.IO;

- 3. 在 frmEdit Load 事件方法中使用此代码：private void frmEdit_Load(object sender, EventArgs e)

```
{
    int i;
    // Open configuration file and set font values
    StreamReader inputFile = new StreamReader(Application.StartupPath + "\\note.ini");
    mnuFmtBold.Checked =
        Convert.ToBoolean(inputFile.ReadLine());
    mnuFmtItalic.Checked =
        Convert.ToBoolean(inputFile.ReadLine());
    mnuFmtUnderline.Checked =
        Convert.ToBoolean(inputFile.ReadLine());
    i = Convert.ToInt32(inputFile.ReadLine());
    switch (i)
    {
        case 1:
            mnuFmtSizeSmall.PerformClick();
            break;
        case 2:
            mnuFmtSizeMedium.PerformClick();
            break;
        case 3:
            mnuFmtSizeLarge.PerformClick();
            break;
    }
    inputFile.Close();
    ChangeFont();
}
```

在此代码中，将打开配置文件（名为 note.ini）。我们读取三个布尔值，以确定菜单结构中粗体、斜体和下划线是否应分别带有复选标记。然后，读取一个整数并用于设置字体大小（1-小，2-中，3-大）。请注意使用 PerformClick 方法来模拟单击相应的菜单选项。

- 4. 在 frmEdit FormClosing 事件方法中使用此代码：private void frmEdit_FormClosing(object sender, FormClosingEventArgs e) {

```
// Open configuration file and write font values
StreamWriter outputFile = new StreamWriter(Application.StartupPath + "\\note.ini");
outputFile.WriteLine(mnuFmtBold.Checked);
outputFile.WriteLine(mnuFmtItalic.Checked);
outputFile.WriteLine(mnuFmtUnderline.Checked);
if (mnuFmtSizeSmall.Checked)
{
    outputFile.WriteLine(1);
}
else if (mnuFmtSizeMedium.Checked)
{
    outputFile.WriteLine(2);
}
else
{
    outputFile.WriteLine(3);
}
outputFile.Close();
}
```

此代码执行与 frmEdit Load 事件中所遵循过程的‘逆向’操作。配置文件以输出方式打开。表示粗体、斜体和下划线复选标记当前状态的三个布尔变量被写入文件。然后，在关闭并保存文件之前，写入表示所选字体大小的整数。

- 5. 保存应用程序（保存在 LearnVCSE\VCSE Code\Class 7 文件夹的 Example 7-6 文件夹中）。运行应用程序。您将看到此错误消息：

![](img/da3db8c23c9184c7b36b2733f0aad18a_679_0.png)

并且此行代码被高亮显示：

StreamReader inputFile = new StreamReader(Application.StartupPath + "\\note.ini"); 此消息告诉我们找不到配置文件。当然，找不到——我们忘记创建它了！如果您使用配置文件，必须始终创建一个初始版本。打开文本编辑器（记事本即可），并键入以下四行：

```
False
False
False
1
```

这表示粗体、斜体和下划线选项将未选中（False），字体大小将为小（由 1 表示）。将此四行文件另存为应用程序目录（项目文件夹中的 Bin\\Debug 文件夹）内的 note.ini。再次尝试运行，一切应该正常。尝试更改任何保存的选项并退出程序。再次运行，您应该看到所选选项仍然存在。任何键入的文本都将消失。我们将在下一部分解决“消失文本”问题，届时我们将探讨如何在顺序文件中保存文本。

## 使用顺序文件写入和读取文本

在许多应用程序中，我们希望能够保存文本信息并稍后检索以供参考。此信息可能是应用程序创建的文本文件，或是 Visual C# 文本框控件的内容。使用顺序文件写入和读取文本涉及一些我们已见过的函数以及几个新函数。

要写入顺序文本文件，我们遵循简单的过程：以输出方式打开文件、写入文件、关闭文件。如果文件是逐行文本文件，则文件的每一行都使用单个 Write 或 WriteLine 语句写入磁盘。如果某行已附加新行（\r\n）字符，请使用 Write；如果没有此类字符，请使用 WriteLine。因此，要将 myLine 写入 outputFile，请使用以下任一语句：

```
outputFile.Write(myLine);
```

或

```
outputFile.WriteLine(myLine);
```

这假设您已以某种方式生成字符串 myLine。生成此数据的方式取决于您的特定应用程序。您可能已有文本行，或可使用刚才讨论的技术形成这些行。Write 或 WriteLine 语句应位于包含文件所有行的循环中。您必须事先知道文件中的行数。完成此任务的典型代码段是：StreamWriter outputFile = new StreamWriter(myFile);

```
for (int i = 0; i < numberLines; i++)
{
..// need code here to generate string data myLine
..outputFile.WriteLine(myLine);
}
outputFile.Close();
```

此代码将 numberLines 个文本行写入顺序文件 myFile。

如果要将名为 txtExample 的文本框的 Text 属性内容写入名为 c:\MyFolder\MyFile.txt 的文件，只需三行代码：StreamWriter outputFile = new StreamWriter("c:\\MyFolder\\MyFile.txt"); outputFile.Write(txtExample.Text); outputFile.Close();

文本现已保存在文件中，以便稍后检索。

要读取先前保存的文本文件的内容，我们遵循与写入过程类似的步骤：打开文件（StreamReader 对象）、读取文件、关闭文件。如果文件是文本文件，我们使用 ReadLine 方法逐行读取：myLine = inputFile.ReadLine();

此行通常放置在 do/while 结构中，直至读取完文件的所有行为止。如果您事先不知道文件中有多少行，可以使用 Peek 方法来检测文件结束条件。完成此任务的典型代码段是：`StreamReader inputFile = new StreamReader(myFile);`

```
do
{
    myLine = inputFile.ReadLine();
    // do something with the line of text
}
while (inputFile.Peek() != -1);
```

此代码从顺序文件 myFile 读取文本行，直至到达文件结束。如果需要，可以在循环中放置一个计数器来计算行数。

要将顺序文件的内容放入文本框控件，我们使用一个新方法 ReadToEnd。此方法读取文本文件直至到达末尾。因此，要将先前保存的顺序文件（c:\MyFolder\MyFile.txt）的内容放入名为 txtExample 的文本框控件的 Text 属性中，需要以下三行代码：

```
StreamReader inputFile = new StreamReader("c:\MyFolder\MyFile.txt"); txtExample.Text = inputFile.ReadToEnd(); inputFile.Close();
```
