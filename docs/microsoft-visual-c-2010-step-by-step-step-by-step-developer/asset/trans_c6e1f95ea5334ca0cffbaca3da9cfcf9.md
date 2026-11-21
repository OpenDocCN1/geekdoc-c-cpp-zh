

newMember_Click 事件方法将已添加到 MainWindow 类定义的底部：

```
private void newMember_Click(object sender, RoutedEventArgs e)
{
}
```

- 5. 将以下以**粗体**显示的语句添加到 newMember_Click 方法中：

```
private void newMember_Click(object sender, RoutedEventArgs e)
{
    this.Reset();
    saveMember.IsEnabled = true;
    firstName.IsEnabled = true;
    lastName.IsEnabled = true;
    towerNames.IsEnabled = true;
    isCaptain.IsEnabled = true;
    memberSince.IsEnabled = true;
    yearsRinging.IsEnabled = true;
    methods.IsEnabled = true;
    clear.IsEnabled = true;
}
```

此代码会调用 Reset 方法，然后启用所有控件。请回想第 22 章中介绍的内容：Reset 方法会将窗体上的控件重置为默认值。（如果不记得 Reset 方法的工作原理，请在“代码和文本编辑器”窗口中滚动以显示该方法，并刷新你的记忆。）

接下来，你需要为 Exit 命令创建一个 Click 事件方法。该方法应导致窗体关闭。

- 6. 返回显示 MainWindow.xaml 文件的“设计视图”窗口。使用你在步骤 2 中遵循的技术，为名为 exit_Click 的退出菜单项创建一个 Click 事件方法。（这是选择 <新建事件处理程序> 时生成的默认名称。）

- 7. 切换到“代码和文本编辑器”窗口。在 exit_Click 方法的主体中，键入以下代码中以**粗体**显示的语句：

```
private void exit_Click(object sender, RoutedEventArgs e)
{
    this.Close();
}
```

窗体的 Close 方法会尝试关闭窗体。请记住，如果窗体拦截了 Closing 事件，则可以阻止窗体关闭。Middleshire Bell Ringers Association 应用程序正是如此，它会询问用户是否要退出。如果用户回答否，则窗体不会关闭，应用程序将继续运行。

下一步是处理 saveMember 菜单项。当用户单击此菜单项时，窗体上的数据应保存到文件中。暂时，你将把信息保存到当前文件夹中名为 Members.txt 的普通文本文件。稍后，你将修改代码，以便用户可以选择备用文件名和位置。

## 处理“保存会员详细信息”菜单项事件

- 1. 返回显示 MainWindow.xaml 文件的“设计视图”窗口。在 XAML 窗格中，找到 saveMember 菜单项的定义，并使用 <新建事件处理程序> 命令生成名为 saveMember_Click 的 Click 事件方法。（这是选择 <新建事件处理程序> 时生成的默认名称。）

- 2. 在显示 MainWindow.xaml.cs 文件的“代码和文本编辑器”窗口中，滚动到文件顶部，并将以下 using 语句添加到列表中：
  - using System.IO;

- 3. 在文件末尾找到 saveMember_Click 事件方法。将以下以**粗体**显示的语句添加到方法主体中：

```
private void saveMember_Click(object sender, RoutedEventArgs e)
{
    using (StreamWriter writer = new StreamWriter("Members.txt"))
    {
        writer.WriteLine("First Name: {0}", firstName.Text);
        writer.WriteLine("Last Name: {0}", lastName.Text);
        writer.WriteLine("Tower: {0}", towerNames.Text);
        writer.WriteLine("Captain: {0}", isCaptain.IsChecked.ToString());
        writer.WriteLine("Member Since: {0}", memberSince.Text);
        writer.WriteLine("Methods: ");
        foreach (CheckBox cb in methods.Items)
        {
            if (cb.IsChecked.Value)
            {
                writer.WriteLine(cb.Content.ToString());
            }
        }
    }
    MessageBox.Show("Member details saved", "Saved");
}
```

此代码块创建一个 StreamWriter 对象，该方法使用它将文本写入 Members.txt 文件。使用 StreamWriter 类类似于在控制台应用程序中使用 Console 对象显示文本——你可以直接使用 WriteLine 方法。

当所有详细信息都写入后，将显示一个消息框，向用户提供一些反馈（这始终是个好主意）。

- 4. Add 按钮及其关联的事件方法现已过时，因此在“设计视图”窗口中删除 Add 按钮。在“代码和文本编辑器”窗口中，注释掉 add_Click 方法。

剩余的菜单项是 about 菜单项，它应显示一个对话框，提供有关应用程序版本、发布者以及任何其他有用信息的信息。你将在下一个练习中添加一个事件方法来处理此事件。

## 处理“关于 Middleshire Bell Ringers”菜单项事件

- 1. 在“项目”菜单上，单击“添加窗口”。

- 2. 在“添加新项 – BellRingers”对话框中，在中间窗格中单击“Window (WPF)”。在“名称”文本框中键入 About.xaml，然后单击“添加”。

添加相应的控件后，当用户单击“帮助”菜单上的“关于 Middleshire Bell Ringers”命令时，将显示此窗口。

> 注意 Visual Studio 提供了“关于框”窗口模板。但是，此模板生成的是 Windows 窗体窗口，而不是 WPF 窗口。

- 3. 在“设计视图”窗口中，单击 About.xaml 窗体。在“属性”窗口中，将 Title 属性更改为“关于 Middleshire Bell Ringers”，将 Width 属性设置为 300，将 Height 属性设置为 156。将 ResizeMode 属性设置为 NoResize，以防止用户在窗口出现时更改其大小。（这是此类对话框的惯例。）

- 4. 在“属性”窗口顶部的“名称”框中，键入 AboutBellRingers。

- 5. 从“工具箱”中向窗体添加两个标签控件和一个按钮控件。在 XAML 窗格中，按如下所示修改这三个控件的属性（以**粗体**显示）（或者，如果你愿意，可以更改 buildDate 标签显示的文本）：

```
<Window x:Class="BellRingers.About"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="About Middleshire Bell Ringers" Height="156" Width="300"
    Name="AboutBellRingers" ResizeMode="NoResize">
    <Grid>
        <Label Content="Version 1.0" Height="28" HorizontalAlignment="Left"
            Margin="80,20,0,0" Name="version" VerticalAlignment="Top"
            Width="75" />
        <Label Content="Build date:" Height="28" HorizontalAlignment="Left"
            Margin="10,60,0,0" Name="buildDate" VerticalAlignment="Top"
            Width="160" />
        <Label Content="" Height="23" HorizontalAlignment="Left"
            Margin="100,60,0,0" Name="ok" VerticalAlignment="Top"
            Width="78" />
    </Grid>
</Window>
```

完成的窗体应如下所示：

![](img/d9ef2aad03011fc9c19e1bfdac39751d_519_0.png)

- 6. 在“设计视图”窗口中，双击“确定”按钮。
  - Visual Studio 为按钮的 Click 事件生成一个名为 ok_Click 的事件方法，并将此方法添加到 About.xaml.cs 文件中。

- 7. 在显示 About.xaml.cs 文件的“代码和文本编辑器”窗口中，将以下以**粗体**显示的语句添加到 ok_Click 方法中：

```
private void ok_Click(object sender, RoutedEventArgs e)
{
    this.Close();
}
```

当用户单击“确定”按钮时，“关于 Middleshire Bell Ringers”窗口将关闭。

- 8. 返回显示 MainWindow.xaml 文件的“设计视图”窗口。在 XAML 窗格中，找到 About 菜单项的定义，并使用 <新建事件处理程序> 命令指定名为 about_Click 的 Click 事件方法。（这是默认名称。）

- 9. 在显示 MainWindow.xaml.cs 文件的“代码和文本编辑器”窗口中，将以下以**粗体**显示的语句添加到 about_Click 方法中：

```
private void about_Click(object sender, RoutedEventArgs e)
{
    About aboutWindow = new About();
    aboutWindow.ShowDialog();
}
```

WPF 窗体实际上只是继承自 System.Windows.Window 类的类。你可以像创建任何其他类一样创建 WPF 窗体的实例。此代码创建 About 窗口的一个新实例，然后调用 ShowDialog 方法将其显示。ShowDialog 方法从 Window 类继承，并在屏幕上显示 WPF 窗体。ShowDialog 方法在 About 窗口关闭之前不会返回（即当用户单击“确定”按钮时）。

## 测试菜单事件

- 1. 在“调试”菜单上，单击“启动但不调试”以生成并运行应用程序。

请注意，窗体上的所有字段均已禁用。

