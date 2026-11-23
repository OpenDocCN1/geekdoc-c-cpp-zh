

```xml
<Grid>
    <Label x:Name="label" Content="Hello WPF World"
        HorizontalAlignment="Left" Margin="202,93,0,0"
        VerticalAlignment="Top" />
    <Button x:Name="button" Content="Button"
        HorizontalAlignment="Left" Margin="215,267,0,0"
        VerticalAlignment="Top" Width="75"
        Click="button_Click" />
</Grid>
```

最后，按 F5 或单击 ▶ Start 图标，将运行 WPF 应用程序，MainWindow 布局如下所示。

![](img/f685298421d5753c51fd9d68f58028f7_53_0.png)

单击 Button，您将看到如下图所示的 AboutUs 窗口。

![](img/f685298421d5753c51fd9d68f58028f7_54_0.png)

## 8.2. CenterScreen 属性

要在屏幕中央打开 AboutUs 窗口，可以将 WindowStartupLocation 属性设置为 CenterScreen

![](img/f685298421d5753c51fd9d68f58028f7_54_1.png)

以下是为 WindowStartupLocation 属性选择 CenterScreen 的 XAML 代码。

### AboutUs 窗口 - XAML 代码

```
<Window
x:Class="MultiWindows.AboutUs"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
xmlns:local="clr-namespace:MultiWindows"
mc:Ignorable="d"
Title="AboutUs" Height="300" Width="300"
WindowStartupLocation="CenterScreen">
```

现在，按 F5 或单击 ▶ Start 图标，将运行 WPF 应用程序，MainWindow 和 AboutUs 布局如下所示。

![](img/f685298421d5753c51fd9d68f58028f7_55_0.png)

通常，当您希望同时关注子窗口和父窗口，并且可以在父窗口上执行任何操作时，使用 Show 方法打开 AboutUs 窗口很有用。

> 注意：您需要为 MainWindow 窗口的 WindowStartupLocation 属性设置 CenterScreen。

## 8.3. 打开对话框窗口

当子窗口打开后不希望关注父窗口且无法对父窗口执行任何操作（例如禁用父窗口）时，显示对话框很有用。

首先，您需要添加一个名为 SignIn 的新窗口，并将 WindowStartupLocation 设置为 CenterOwner。

![](img/f685298421d5753c51fd9d68f58028f7_56_0.png)

注意：在 SignIn 窗口上添加两个标签控件，并输入内容“用户名”和“密码”，如上图所示。

通过使用 ShowDialog 方法，我将向您展示一个演示，说明如何通过父窗口的加载事件使用 ShowDialog 打开弹出窗口，这与使用 Show 方法不同。

### SignIn 窗口 - XAML 代码

```
<Window
x:Class="MultiWindows.SignIn"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
xmlns:local="clr-namespace:MultiWindows"
mc:Ignorable="d"
Title="SignIn" Height="133.663" Width="300"
WindowStartupLocation="CenterOwner"
WindowStyle="None">
<Grid>
    <Label
    x:Name="label" Content="User name" HorizontalAlignment="Left"
    Margin="34,30,0,0" VerticalAlignment="Top"
    RenderTransformOrigin="0.447,0.115"/>
    <Label
    x:Name="label1" Content="Password" HorizontalAlignment="Left"
    Margin="34,61,0,0" VerticalAlignment="Top"
    RenderTransformOrigin="0.5,1.231"/>
    <Label
    x:Name="label2" Content="Please enter your user name and
    password." HorizontalAlignment="Left" Margin="34,4,0"
    VerticalAlignment="Top" RenderTransformOrigin="0.342,0.462"/>
    <TextBox
    x:Name="textBox" HorizontalAlignment="Left" Height="23"
    Margin="116,35,0,0" TextWrapping="Wrap" Text=""
    VerticalAlignment="Top" Width="212"/>
    <PasswordBox
    x:Name="passwordBox" HorizontalAlignment="Left" Height="23"
    Margin="116,64,0,0" VerticalAlignment="Top" Width="212"/>
</Grid>
</Window>
```

在设计视图下编辑 MainWindow，在“属性”窗口中选择 ✖ 图标，然后双击 Loaded 事件。

![](img/f685298421d5753c51fd9d68f58028f7_58_0.png)

这将为 Loaded 创建一个事件处理程序，然后您可以在 Window_Loaded() 方法中使用 ShowDialog 方法打开 SignIn 窗口，以下是使用 ShowDialog 方法的示例。

### ShowDialog 方法 – C# 代码

```
private void Window_Loaded(object sender, RoutedEventArgs e)
{
    SignIn window = new SignIn();
    window.ShowDialog();
}
```

再次，按 F5 或单击 ▶ Start 图标，将运行 WPF 应用程序，MainWindow 和 SignIn 布局如下所示

![](img/f685298421d5753c51fd9d68f58028f7_59_0.png)

现在，在关闭对话框窗口之前，您无法对父窗口执行任何操作，或者除非关闭当前窗口，否则无法切换到其他窗口，这种类型的窗口也称为模态窗口，并限制用户输入。

> 注意：对话框是通过实例化 Window 并调用 ShowDialog 方法打开的窗口。ShowDialog 打开一个窗口，并且在新的对话框关闭之前不会返回。

## 8.4. 关闭对话框窗口

如果单击窗口右上角的图标，它会自动关闭。但您可以使用 Close() 方法关闭打开的窗口，如示例所示。

### Close 方法 – C# 代码

```
private void buttonCancel_Click(
    object sender, RoutedEventArgs e)
{
    // do something before close
    this.Close();
}
```

在 XAML 设计视图下，向 SignIn 窗口添加 Button 控件并命名为 buttonClose。以下是 buttonClose 按钮的 XAML 代码。

### buttonClose 控件 - XAML 代码

```
<Button
 x:Name="buttonCancel" Content="Cancel"
 HorizontalAlignment="Left" Margin="256,121,0,0"
 VerticalAlignment="Top" Width="75"
 Click="buttonCancel_Click"/>
```

## 8.5. 退出 WPF 应用程序

默认情况下，当 WPF 应用程序的所有窗口都关闭时，应用程序将完全退出。这不适用于最小化到系统托盘的后台应用程序，或者主窗口关闭后无法运行的程序。

始终向用户发送带有“是/否”或“确定/取消”的确认框，如果用户接受，则退出应用程序。

![](img/f685298421d5753c51fd9d68f58028f7_60_0.png)

在主窗口中，如果单击右上角的 [box] 按钮或调用任何关闭主应用程序窗口的方法，Window_Closing() 将捕获关闭事件，如果用户确认。

![](img/f685298421d5753c51fd9d68f58028f7_61_0.png)

以下是通过使用 MessageBox 对象的 Show 方法处理 Closing 事件来取消关闭 WPF 窗口的 Cancel 属性实现。

### Closing 事件 – C# 代码

```
```csharp
private void Window_Closing(object sender,
    System.ComponentModel.CancelEventArgs e)
{
    if (MessageBox.Show("Are you sure to exit?", "XOKR",
        MessageBoxButton.OKCancel, MessageBoxImage.Question,
        MessageBoxResult.Cancel) == MessageBoxResult.Cancel)
    {
        e.Cancel = true;
    }
}
```
```

返回 WPF 应用程序退出代码的第二种方法是显式调用 Application.Current.Shutdown() 方法，您可以在该调用中传递退出代码值。

注意：要从 WPF 应用程序返回退出代码，可以在主应用程序窗口以外的窗口中使用 this.Close() 方法。

以下是从 WPF 窗口（SignIn 窗口）调用 Application.Current.Shutdown() 方法的演示，在退出应用程序之前与用户确认。

### buttonCancel_Click - Application.Current.Shutdown

```
private void buttonCancel_Click(object sender, RoutedEventArgs e)
{
    if (MessageBox.Show("Are you sure to exit?", "XOKR",
    MessageBoxButton.YesNo, MessageBoxImage.Question,
    MessageBoxResult.Yes) == MessageBoxResult.Yes)
    {
        // do something before exit
        Application.Current.Shutdown();
    }
    else
    {
        // do something before close
        this.Close();
    }
}
```

注意：以下链接提供有关 Application.Current.Shutdown 的更多信息：https://docs.microsoft.com/en-us/dotnet/api/system.windows.application.shutdown?view=netframework-4.7.2

现在，当您从 SignIn 窗口单击“取消”按钮时，将显示确认框。

