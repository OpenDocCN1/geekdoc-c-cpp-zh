

- 光标移动到 while 循环体开始处的左花括号。

6. 检查 line 变量的值。它应该是 1.2543,0.342。这是 DataFile.txt 文件第一行的文本。while 语句中的 Console.ReadLine 语句从文件中读取此文本：

- 在“局部变量”窗口中，验证 line 的值是否为 1.2543,0.342。

7. 单步进入下一语句：

- 在“调试”菜单上，单击“单步进入”，或按 F11。

光标移动到以下代码示例中的行。

```
line = line.Replace(",", " y:");
```

8. 单步进入下一语句：

- 在“调试”菜单上，单击“单步进入”，或按 F11。

9. 检查 line 变量的值。它现在应该是 1.2543 y:0.342。这是调用 Replace 方法并将结果重新赋值给 line 的结果：

- 在“局部变量”窗口中，验证 line 的值是否为 1.2543 y:0.342。

10. 单步进入下一语句：

- 在“调试”菜单上，单击“单步进入”，或按 F11。

11. 检查 line 变量的值。它现在应该是 x:1.2543 y:0.342\n。这是在 line 前面加上文本 "x:" 并在后面加上换行符的结果：

- 在“局部变量”窗口中，验证 line 的值是否为 x:1.2543 y:0.342\n。

12. 单步进入下一语句：

- 在“调试”菜单上，单击“单步进入”，或按 F11。

光标移动到 while 循环末尾的右花括号。

13. 在“即时”窗口中，检查 formattedText TextBlock 控件的 Text 属性的值。它应包含与 line 变量相同的文本：

**注意：** 如果“即时”窗口不可见，请按 CTRL+ALT+I。

a. 在“即时”窗口中，键入以下代码示例中的表达式（包括问号），然后按 ENTER。

```
?formattedText.Text
```

b. 验证是否显示文本 "x:1.2543 y:0.342\n"。

14. 在 while 循环末尾设置另一个断点：

右键单击 while 循环末尾的右花括号，指向“断点”，然后单击“插入断点”。

15. 继续运行程序以进行 while 循环的下一次迭代。当它到达循环末尾的断点时应停止：

在“调试”菜单上，单击“继续”，或按 F5。

16. 检查 line 变量的值。它现在应该是 x:32525.7639 y:99811.9463\n。这是 DataFile.txt 第二行的数据：

在“局部变量”窗口中，验证 line 的值是否为 x:32525.7639 y:99811.9463\n。

17. 在“即时”窗口中，再次检查 formattedText TextBlock 控件的 Text 属性的值。它现在应包含 DataFile.txt 前两行的格式化结果：

a. 在“即时”窗口中，在上一结果后的空白行上，键入以下代码示例中的表达式（包括问号），然后按 ENTER。

```
?formattedText.Text
```

b. 验证是否显示文本 "x:1.2543 y:0.342\n x:32525.7639 y:99811.9463\n"。

18. 从 while 循环末尾删除断点：

右键单击 while 循环末尾的右花括号，指向“断点”，然后单击“删除断点”。

19. 继续运行程序。Window_Loaded 方法现在应运行完成并显示 MainWindow 窗口。TextBlock 控件应包含 DataFile.txt 中的所有数据，并正确格式化：

a. 在“调试”菜单上，单击“继续”，或按 F5。

b. 验证 TextBlock 控件是否显示 DataFile.txt 文件中每一行的格式化结果。

20. 关闭 MainWindow 窗口，然后返回到 Visual Studio。

## 练习 4：为应用程序生成文档

### 任务 1：打开启动项目

- 在 Visual Studio 中，打开位于 E:\Labfiles\Lab 1\Ex4\Starter 文件夹中的 WPF Application 解决方案。此解决方案是练习 2 中解决方案的工作副本：

a. 在 Visual Studio 中，在“文件”菜单上，指向“打开”，然后单击“项目/解决方案”。

b. 移动到 E:\Labfiles\Lab 1\Ex4\Starter 文件夹，单击 WpfApplication.sln，然后单击“打开”。

### 任务 2：向应用程序添加 XML 注释

1. 显示 MainWindow.xaml.cs 文件：

- 在“解决方案资源管理器”中，展开 MainWindow.xaml，然后双击 MainWindow.xaml.cs。

2. 在 MainWindow 类声明之前添加以下代码示例中的 XML 注释。

```
/// <summary>
/// WPF application to read and format data
/// </summary>
```

3. 在 MainWindow 构造函数之前添加以下代码示例中的 XML 注释。

```
/// <summary>
/// Constructor for MainWindow
/// </summary>
```

4. 在 testButton_Click 方法之前添加以下代码示例中的 XML 注释。

```
/// <summary>
/// Read a line of data entered by the user.
/// Format the data and display the results in the
/// formattedText TextBlock control.
/// </summary>
```

```
/// <summary>
/// <param name="sender"></param>
/// <param name="e"></param>
/// </summary>
```

5. 在 Window_Loaded 方法之前添加以下代码示例中的 XML 注释。

```
/// <summary>
/// After the Window has loaded, read data from the standard input.
/// Format each line and display the results in the
/// formattedText TextBlock control.
/// </summary>
/// <param name="sender"></param>
/// <param name="e"></param>
```

6. 保存 MainWindow.xaml.cs。

### 任务 3：生成 XML 注释文件

1. 设置项目属性，以便在生成项目时生成 XML 文档文件：

a. 在“解决方案资源管理器”中，右键单击 WpfApplication 项目，然后单击“属性”

b. 在“生成”选项卡上，选择“XML 文档文件”复选框，然后验证文件名是否设置为：bin\Debug\comments.XML。

c. 在“文件”菜单上，单击“全部保存”。

d. 关闭 WpfApplication 属性窗口。

2. 生成解决方案，然后更正任何错误：

- 在“生成”菜单上，单击“重新生成解决方案”。

3. 验证名为 comments.xml 的 XML 注释文件是否已生成在 E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug 文件夹中，然后检查它：

a. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug 文件夹。

b. 双击 comments.xml 文件。该文件应在 Internet Explorer 中显示。验证它是否包含你添加到 WPF 应用程序的 XML 注释文本（它还将包含 Visual Studio 生成的其他注释）。

c. 关闭 Internet Explorer。

4. 将 comments.xml 文件复制到 E:\Labfiles\Lab 1\Ex4\Helpfile 文件夹。

### 任务 4：生成 .chm 文件

1. 以管理员身份打开 Windows 命令提示符窗口。管理员密码是 Pa$$w0rd：

a. 单击“开始”，指向“所有程序”，单击“附件”，右键单击“命令提示符”，然后单击“以管理员身份运行”。

b. 在“用户帐户控制”对话框中，在“密码”文本框中键入 Pa$$w0rd，然后单击“是”。

2. 移动到 E:\Labfiles\Lab 1\Ex4\HelpFile 文件夹。

3. 使用记事本编辑 builddoc.cmd 脚本，然后验证 input 变量是否设置为 "E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug\WpfApplication.exe"。

a. 在命令提示符窗口中，键入以下代码示例中的命令。

```
notepad builddoc.cmd
```

b. 验证第 13 行是否如以下代码示例所示。

```
set input="E:\Labfiles\Lab 1\Ex4\Starter\WpfApplication\bin\Debug\WpfApplication.exe"
```

c. 关闭记事本。

4. 运行 builddoc.cmd 脚本：

a. 在命令提示符窗口中，键入以下代码示例中的命令。

```
builddoc.cmd
```

b. 当脚本提示时，按 ENTER。

5. 打开 builddoc.cmd 脚本生成的 test.chm 文件：

a. 使用 Windows 资源管理器，移动到 E:\Labfiles\Lab 1\Ex4\HelpFile\Output 文件夹。

b. 双击 test.chm 文件。

6. 浏览为你的应用程序生成的文档，然后关闭 test.chm。

