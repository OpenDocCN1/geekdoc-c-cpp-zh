

## SaveFileDialog 控件

### 在工具箱中：

![](img/da3db8c23c9184c7b36b2733f0aad18a_686_0.png)

### 在窗体下方（默认属性）：

![](img/da3db8c23c9184c7b36b2733f0aad18a_686_1.png)

如前所述，当使用 **StreamWriter** 打开顺序文件时，如果要打开的文件已存在，则会先将其擦除。这对于配置文件之类的文件没问题。我们希望覆盖这些文件。但是，对于其他文件，这可能不是可取的行为。因此，在覆盖顺序文件之前，我们希望确保这是可以接受的。使用 **SaveFileDialog** 控件获取文件名将提供这种“安全因素”。该控件确保为保存文件选择的任何路径都存在，并且如果选择了现有文件，用户已同意覆盖该文件。

### SaveFileDialog 属性：

| 属性 | 描述 |
|---|---|
| Name | 获取或设置保存文件对话框的名称（我通常将此控件命名为 dlgSave）。 |
| AddExtension | 指示如果用户省略扩展名，对话框是否会自动将扩展名添加到文件名。 |
| CheckFileExists | 指示如果用户指定不存在的文件名，对话框是否显示警告。如果希望用户保存到现有文件，则很有用。 |
| CheckPathExists | 指示如果用户指定不存在的路径，对话框是否显示警告。 |
| CreatePrompt | 指示如果用户指定不存在的文件，对话框是否提示用户授予创建文件的权限。 |
| DefaultExt | 获取或设置默认文件扩展名。 |
| FileName | 获取或设置包含文件对话框中所选文件名的字符串。 |
| Filter | 获取或设置当前文件名筛选器字符串，该字符串决定“文件类型”框中出现的选项。 |

### SaveFileDialog 属性（续）

| 属性 | 描述 |
|---|---|
| FilterIndex | 获取或设置文件对话框中当前选定的筛选器索引。 |
| InitialDirectory | 获取或设置文件对话框显示的初始目录。 |
| OverwritePrompt | 指示如果用户指定已存在的文件名，对话框是否显示警告。默认值为 True。 |
| Title | 获取或设置文件对话框标题。 |

### SaveFileDialog 方法：

### ShowDialog

显示对话框。返回值指示用户单击了哪个按钮（确定或取消）。

SaveFileDialog 控件将出现在设计窗口的托盘区域。ShowDialog 方法用于显示 SaveFileDialog 控件。对于名为 dlgSave 的控件，相应的代码是：

```
dlgSave.ShowDialog();
```

显示的对话框如下：

![](img/da3db8c23c9184c7b36b2733f0aad18a_687_0.png)

用户在“文件名”框中键入名称（或使用对话框控件选择文件）。文件类型从“文件类型”框中选择（此处的值由 Filter 属性设置）。选定后，单击“保存”按钮。可以单击“取消”以取消保存操作。如果用户选择现有文件

![](img/da3db8c23c9184c7b36b2733f0aad18a_687_1.png)

并单击“保存”，将出现以下对话框：

这是防止意外覆盖现有文件的上述保护措施。

ShowDialog 方法返回单击的按钮。如果单击“保存”，则返回 DialogResult.OK；如果单击“取消”，则返回 DialogResult.Cancel。FileName 属性包含所选文件的完整路径。

### SaveFileDialog 控件的典型用法：

- 设置 Name、DefaultExt、Filter 和 Title 属性。
- 使用 ShowDialog 方法显示对话框。
- 读取 FileName 属性以确定所选文件

## 记事本编辑器 - 读取和保存文本文件

- 1. 我们现在将为在示例 7-6 中修改的记事本编辑器应用程序添加读取和保存文本框内容的功能。加载该应用程序（保存在 LearnVCSE\VCSE Code\Class 7 文件夹中的 Example 7-6 文件夹里）。如果为此修改创建了新的项目文件夹，请确保将配置文件（note.ini）复制到项目文件夹的 Bin\Debug 文件夹中（您可能需要先创建该文件夹）。向项目添加 OpenFileDialog 和 SaveFileDialog 控件。

- 2. 设置这些属性：

- openFileDialog1:
- Name dlgOpen
- FileName [空白]
- Filter Text Files (*.txt)|*.txt
- Title 打开文件

- saveFileDialog1:
- Name dlgSave
- DefaultExt txt
- FileName [空白]
- Filter Text Files (*.txt)|*.txt
- Title 保存文件

- 3. 修改应用程序中的“文件”菜单，使其包含“打开”和“保存”选项。为此，单击“文件”选项，右键单击分隔栏并选择“插入新项”。分隔栏上方将出现一个空白项。重复插入过程以添加另一项。键入 Text 属性。“文件”菜单现在应显示为：

- 文件
- 新建
- 打开
- 保存
- 退出

这些新菜单项的属性应为：

| 文本 | 名称 |
|------|------|
| &打开 | mnuFileOpen |
| &保存 | mnuFileSave |

- 4. 这两个新菜单选项需要代码。在 mnuFileOpen 单击事件中使用此代码：private void mnuFileOpen_Click(object sender, EventArgs e)

```
{
 if (dlgOpen.ShowDialog() == DialogResult.OK)
 {
 StreamReader inputFile = new StreamReader(dlgOpen.FileName);
 txtEdit.Text = inputFile.ReadToEnd();
 inputFile.Close();
 txtEdit.SelectionLength = 0;
 }
}
```

- 5. 对于 mnuFileSave 单击方法，使用此代码：private void mnuFileSave_Click(object sender, EventArgs e)

```
{
 if (dlgSave.ShowDialog() == DialogResult.OK)
 {
 StreamWriter outputFile = new StreamWriter(dlgSave.FileName);
 outputFile.Write(txtEdit.Text);
 outputFile.Close();
 }
}
```

- 6. 保存您的应用程序（保存在 LearnVCSE\VCSE Code\Class 7 文件夹中的 Example 7-7 文件夹里）。运行它并测试“打开”和“保存”功能。请注意，必须先保存文件才能打开文件。

同样请注意，打开文件后，文本将根据当前格式设置显示。最好能将格式信息与文本一起保存。您可以通过保存一个包含格式设置（粗体、斜体、下划线状态和字体大小）的附加文件来实现这一点。然后，在打开文本文件时，打开随附的格式文件并设置保存的格式。请注意，这很像为每个保存的文本文件配备一个配置文件。看看您能否进行这些修改。在第 10 课中，我们将看到另一个文本控件（富文本框），它在保存文本的同时保存格式。

您还可以尝试另一件事：修改尝试退出时出现的消息框。使其询问是否希望在退出前保存文件 - 提供“是”、“否”、“取消”按钮。为每个可能的响应编写相应的代码。如果可能，请使用对现有方法的调用。

## 错误处理

无论我们多么努力，**错误**都会悄悄进入我们的应用程序。这些错误可以分为三类：

- 1. 语法错误
- 2. 运行时错误
- 3. 逻辑错误

**语法错误**发生在您输入错误命令、遗漏预期的短语或参数，或省略所需标点符号时。Visual C# 和 IntelliSense 功能会在错误发生时检测到这些错误，甚至提供纠正帮助。在纠正所有语法错误之前，无法运行 Visual C# 程序。Visual C# IDE 中的 **任务** 窗口列出所有语法错误并标识其发生的行。为了帮助定位语法错误，建议在代码窗口中打开行号选项。为此，请在 IDE 中选择 **工具** 菜单项。然后，选择 **选项**。在出现的窗口左侧（确保已选中 **显示所有设置**），选择 **文本编辑器**（以及可能的 C#）。然后，选择 **行号** 选项。

**运行时错误**通常超出程序的控制范围。示例包括：变量采用意外值（除以零）、无效的文本框输入、驱动器门未关闭，或找不到文件。在构建顺序文件示例之一时，我们见过运行时错误的示例。在示例 7-6 中，尝试读取配置文件时遇到了文件丢失错误。Visual C# 允许我们捕获此类错误并尝试纠正它们。这样可以防止程序草率停止。用户不喜欢意外停止的程序！

**逻辑错误**最难查找。对于逻辑错误，程序通常会运行，但会产生错误或意外的结果。Visual C# 调试器有助于检测逻辑错误。

尽量减少错误的一些方法：

- 仔细设计您的应用程序。更多的设计时间意味着更少的调试时间。
- 在适用的地方使用注释，以帮助您记住自己想要做什么。
- 为变量、控件、对象和方法使用一致且有意义的命名约定。

