

- 2. 单击“文件”菜单。
“保存成员详细信息”命令已禁用。

- 3. 在“文件”菜单上，单击“新建成员”。
窗体上的字段现在可用。

- 4. 为新成员输入一些详细信息。

- 5. 再次单击“文件”菜单。
“保存成员详细信息”命令现在可用。

- 6. 在“文件”菜单上，单击“保存成员详细信息”。
短暂延迟后，将出现消息“成员详细信息已保存”。在该消息框中单击“确定”。

- 7. 使用 Windows 资源管理器，移动到你“文档”文件夹下的 \Microsoft Press\Visual CSharp Step By Step\Chapter 23\BellRingers\BellRingers\bin\Debug 文件夹。
你应该在该文件夹中看到一个名为 Members.txt 的文件。

- 8. 双击 Members.txt 使用记事本显示其内容。
此文件应包含新成员的详细信息。以下文本显示一个示例：

```
First Name: John
Last Name: Sharp
Tower: Little Muford
Captain: False
Member Since: 15/01/2000
Methods:
Plain Bob
Reverse Canterbury
Grandsire
Stedman
Kent Treble Bob
Old Oxford Delight
Winchendon Place
```

- 9. 关闭记事本，然后返回到 Middleshire Bell Ringers 应用程序。

- 10. 在“帮助”菜单上，单击“关于 Middleshire Bell Ringers”。
“关于”窗口将出现。请注意，你无法调整此窗口的大小，并且在“关于”窗口仍然可见时，无法单击“成员”窗体上的任何项目。

- 11. 单击“确定”以返回到“成员”窗体。

- 12. 在“文件”菜单上，单击“退出”。
窗体尝试关闭。系统会询问你是否确定要关闭窗体。如果你单击“否”，窗体将保持打开；如果你单击“是”，窗体将关闭并且应用程序将结束。

- 13. 单击“是”以关闭窗体。

## 快捷菜单

许多基于 Windows 的应用程序使用在右键单击窗体或控件时出现的弹出菜单。这些菜单通常是上下文相关的，并且仅显示适用于当前具有焦点的控件或窗体的命令。它们通常称为上下文菜单或快捷菜单。你可以通过使用 ContextMenu 类轻松将快捷菜单添加到 WPF 应用程序中。

### 创建快捷菜单

在以下练习中，你将创建两个快捷菜单。第一个快捷菜单附加到 firstName 和 lastName 文本框控件，允许用户清除这些控件。第二个快捷菜单附加到窗体，并包含用于保存当前显示的成员信息以及清除窗体的命令。

![](img/463ad6792591f4a313df4fe3bda5f9d3_521_0.png)

> **注意** TextBox 控件与默认快捷菜单相关联，该菜单提供用于执行文本编辑的“剪切”、“复制”和“粘贴”命令。你将在以下练习中定义的快捷菜单将替代此默认菜单。

### 创建 firstName 和 lastName 快捷菜单

- 1. 在显示 MainWindow.xaml 的设计视图窗口中，将以下以粗体显示的 ContextMenu 元素添加到 XAML 窗格中样式定义之后的窗口资源末尾：

```xml
<Window.Resources>
    ...
    <ContextMenu x:Key="textBoxMenu" Style="{StaticResource bellRingersFontStyle}" >
    </ContextMenu>
</Window.Resources>
```

此快捷菜单将由 firstName 和 lastName 文本框共享。将快捷菜单添加到窗口资源中，使其可用于窗口中的任何控件。

- 2. 将以下以粗体显示的 MenuItem 元素添加到 textBoxMenu 快捷菜单：

```xml
<Window.Resources>
    ...
    <ContextMenu x:Key="textBoxMenu" Style="{StaticResource bellRingersFontStyle}" >
    <MenuItem Header="Clear Name" Name="clearName" />
    </ContextMenu>
</Window.Resources>
```

此代码向快捷菜单添加了名为 clearName 的菜单项，其标题为“清除名称”。

- 3. 在 XAML 窗格中，修改 firstName 和 LastName 文本框控件的定义，并添加 ContextMenu 属性，如下所示（以粗体显示）：

`<TextBox ... Name="firstName" ContextMenu="{StaticResource textBoxMenu}" ... />`
...
`<TextBox ... Name="lastName" ContextMenu="{StaticResource textBoxMenu}" ... />`

ContextMenu 属性确定当用户右键单击控件时将显示哪个菜单（如果有）。

- 4. 返回 textBoxMenu 样式的定义，并向 clearName 菜单项添加名为 clearName_Click 的 Click 事件方法。（这是由 `<New Event Handler>` 命令生成的默认名称。）

`<MenuItem Header="Clear Name" Name="clearName" Click="clearName_Click" />`

- 5. 在显示 MainWindow.xaml.cs 的代码和文本编辑器窗口中，将以下语句添加到由 `<New Event Handler>` 命令生成的 clearName_Click 事件方法中：

```
firstName.Clear();
lastName.Clear();
```

当用户在快捷菜单上单击“清除名称”命令时，此代码将清除两个文本框。

- 6. 在“调试”菜单上，单击“不启动调试”以生成并运行应用程序。当窗体出现时，单击“文件”，然后单击“新建成员”。

- 7. 在“名”和“姓”文本框中输入一个名称。右键单击“名”文本框。在快捷菜单上，单击“清除名称”命令，并验证两个文本框都已清除。

- 8. 在“名”和“姓”文本框中输入一个名称。这次，右键单击“姓”文本框。在快捷菜单上，单击“清除名称”命令，并再次验证两个文本框都已清除。

- 9. 右键单击“成员自”控件以外的任何控件。右键单击窗体中“名”和“姓”文本框外的任何位置。

除“成员自”控件外，只有“名”和“姓”文本框具有快捷菜单，因此其他任何位置都不应出现弹出菜单。

> **注意** “成员自”控件将显示带有“剪切”、“复制”和“粘贴”命令的弹出菜单。此功能默认内置于 DatePicker 控件中。

- 10. 关闭窗体，然后返回到 Visual Studio 2010。

现在你可以添加第二个快捷菜单，该菜单包含用户可用于保存成员信息和清除窗体字段的命令。为了提供一些变化，并向你展示创建动态快捷菜单有多么容易，在以下练习中，你将使用代码创建快捷菜单。放置此代码的最佳位置是在窗体的构造函数中。然后，你将添加代码，以便在用户创建新成员时为窗口启用快捷菜单。

### 创建窗口快捷菜单

- 1. 切换到显示 MainWindow.xaml.cs 文件的代码和文本编辑器窗口。

- 2. 将以下以粗体显示的私有变量添加到 MainWindow 类：

```
public partial class MainWindow : Window
{
    ...
    private ContextMenu windowContextMenu = null;
    ...
}
```

- 3. 找到 MainWindow 类的构造函数。这实际上是类中的第一个方法，名为 MainWindow。在调用 Reset 方法的代码之后，添加以下以粗体显示的语句，以创建用于保存成员详细信息的菜单项：

```
public MainWindow()
{
    InitializeComponent();
    this.Reset();

    MenuItem saveMemberMenuItem = new MenuItem();
    saveMemberMenuItem.Header = "Save Member Details";
    saveMemberMenuItem.Click += new RoutedEventHandler(saveMember_Click);
}
```

此代码为菜单项设置 Header 属性，然后指定 Click 事件应调用 saveMember_Click 事件方法；这是你在本章前面练习中编写的相同方法。RoutedEventHandler 类型是一个委托，表示用于处理许多 WPF 控件引发的事件的方法。（有关委托和事件的更多信息，请参阅第 17 章，“中断程序流和处理事件”。）

- 4. 在 MainWindow 构造函数中，添加以下以粗体显示的语句，以创建用于清除窗体字段并将其重置为默认值的菜单项：

```
public MainWindow()
{
    ...

    MenuItem clearFormMenuItem = new MenuItem();
    clearFormMenuItem.Header = "Clear Form";
    clearFormMenuItem.Click += new RoutedEventHandler(clear_Click);
}
```

当用户单击此菜单项时，将调用 clear_Click 事件方法。

