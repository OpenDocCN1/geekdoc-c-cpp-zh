

![](img/f685298421d5753c51fd9d68f58028f7_37_0.png)

## 4.2. App.xaml

App.xaml 的 XAML 非常简单，应如下所示。

| UWP App.xaml - XAML 代码 |
|---|

```xml
<Application
  x:Class="UWPApp.App"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  xmlns:local="using:UWPApp"
  RequestedTheme="Light">
</Application>
```

请注意，UWP App.xaml.cs 中有几个方面比 WPF 中的 App.xaml.cs 更有趣且不同。

## 4.3. MainPage.xaml

成功创建 UWP 项目后，MainPage XAML 代码应如下所示。

```
UWP MainPage.xaml – XAML Code
<Page
    x:Class="HelloWorldUWP.MainPage"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="using:HelloWorldUWP"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d" Height="500" Width="957.143">
    <Grid Background="{ThemeResource ApplicationPageBackgroundThemeBrush}">
    </Grid>
</Page>
```

默认的代码隐藏文件 MainPage.xaml.cs 包含处理 MainPage.xaml 中声明的事件的代码。此文件包含 XAML 中定义的窗口的分部类。

```
MainPage.xaml.cs – C# Code
using Windows.UI.Xaml.Controls;
namespace HelloWorldUWP
{
    public sealed partial class MainPage : Page
    {
        public MainPage ()
        {
            this.InitializeComponent ();
        }
    }
}
```

## 5. 探索命名空间和程序集

WPF 应用的默认命名空间和程序集名称为项目名称。右键单击 HelloWorld 项目 -> 选择“属性”。

![](img/f685298421d5753c51fd9d68f58028f7_39_0.png)

UWP 应用的默认命名空间和程序集名称为项目名称。

![](img/f685298421d5753c51fd9d68f58028f7_39_1.png)

### 5.1. 项目命名空间

一旦向项目中添加新窗口或类，命名空间即为默认命名空间，如下图所示。

![](img/f685298421d5753c51fd9d68f58028f7_40_0.png)

### 5.2. 项目程序集

如上所述，默认程序集名称为 HelloWorld，如下图所示。

![](img/f685298421d5753c51fd9d68f58028f7_40_1.png)

## 6. 生成并运行应用

### 6.1. 生成并运行 WPF 应用

若要生成并运行 WPF 应用，可以按 F5 键或 ▶ 启动图标，或选择“调试 | 开始调试”；程序启动后，HelloWorld 应用如下图所示。

![](img/f685298421d5753c51fd9d68f58028f7_41_0.png)

调试时，若要移除“转到实时可视化树” / “启用选择” / “显示布局饰品” / “跟踪聚焦元素”覆盖层，只需选择“调试 -> 选项 -> 调试 -> 常规 -> 启用 XAML 的 UI 调试工具”，并取消选中“在应用程序中显示运行时工具”。

![](img/f685298421d5753c51fd9d68f58028f7_42_0.png)

### 6.2. 生成并运行 UWP 应用

若要生成并运行 UWP 应用，可以按 F5 键或 ▶ 启动图标，或选择“调试 | 开始调试”，错误窗口可能如下图所示。

![](img/f685298421d5753c51fd9d68f58028f7_42_1.png)

请确保目标设备已通过勾选“开发者模式”选项启用开发者模式。

![](img/f685298421d5753c51fd9d68f58028f7_43_0.png)

程序启动后，HelloWorldUWP 应用如下图所示（UWP 应用）

![](img/f685298421d5753c51fd9d68f58028f7_43_1.png)

## 7. 克隆 WPF 或 UWP 项目

若要从现有项目克隆 WPF 或 UWP 项目，可以按照以下说明操作

### 7.1. 复制 WPF 或 UWP 项目

复制 HelloWorldSoln 文件夹并重命名为 MultiWindowsSoln 文件夹

![](img/f685298421d5753c51fd9d68f58028f7_44_0.png)

### 7.2. 重命名项目文件夹

打开 MultiWindowsSoln 文件夹，将 HelloWorld 文件夹重命名为 MultiWindows，将 HelloWorldSoln.sln 重命名为 MultiWindowsSoln.sln

![](img/f685298421d5753c51fd9d68f58028f7_44_1.png)

### 7.3. 修改解决方案文件

![](img/f685298421d5753c51fd9d68f58028f7_45_0.png)

注意：使用记事本或 Notepad++ 编辑 MultiWindowsSoln.sln 文件

接下来，将“HelloWorld”更改为“MultiWindows”，保存并关闭此文件。

![](img/f685298421d5753c51fd9d68f58028f7_45_1.png)

### 7.4. 更改项目名称

通过选择 MultiWindowsSoln.sln 打开 WPF 项目，现在可以看到解决方案名称为 MultiWindowsSoln，而项目名称仍为 HelloWorld

![](img/f685298421d5753c51fd9d68f58028f7_46_0.png)

若要将项目名称从 HelloWorld 更改为 MultiWindows，可以右键单击项目名称 -> 重命名，输入新名称 MultiWindows。

![](img/f685298421d5753c51fd9d68f58028f7_46_1.png)

### 7.5. 更改命名空间名称

若要更改克隆项目的命名空间名称，可以右键单击项目名称 -> 输入新名称。

![](img/f685298421d5753c51fd9d68f58028f7_47_0.png)

接下来，可以通过右键单击 HelloWorld -> 选择“重命名”来重命名 C# 代码中的命名空间。

![](img/f685298421d5753c51fd9d68f58028f7_47_1.png)

将 HelloWorld 更改为 MultiWindows，并勾选“包含注释”、“包含字符串”、“预览更改”选项，然后单击“应用”按钮。

![](img/f685298421d5753c51fd9d68f58028f7_48_0.png)

现在，可以看到 App.xaml 文件中的新命名空间名称已更新为 MultiWindows，如下图所示。

![](img/f685298421d5753c51fd9d68f58028f7_48_1.png)

### 7.6. 更改程序集名称

若要更改克隆项目的程序集名称，可以右键单击项目名称 -> 输入新名称 MultiWindows，如下图所示。

![](img/f685298421d5753c51fd9d68f58028f7_49_0.png)

现在，可以看到 Debug 文件夹中的新程序集名称为 MultiWindows.exe，如下图所示。

![](img/f685298421d5753c51fd9d68f58028f7_49_1.png)

若要清除旧程序集文件，可以使用 Windows 资源管理器中的“删除”命令删除这些文件，或在“解决方案资源管理器”中右键单击项目名称 -> “清理”。

![](img/f685298421d5753c51fd9d68f58028f7_50_0.png)

## 8. 实现窗口

根据业务目的，WPF 应用可以有一个或多个窗口，若要向项目添加窗口，可以选择“项目 | 添加窗口”

![](img/f685298421d5753c51fd9d68f58028f7_50_1.png)

WPF 窗口有多种类型，若要添加普通窗口，可以选择“窗口”并输入名称，如下图所示。

![](img/f685298421d5753c51fd9d68f58028f7_51_0.png)

可以向 AboutUs 窗口添加任何 WPF 控件。以下是 Label 控件的示例。

### 按钮 - XAML 代码

```
<Window
x:Class="MultiWindows.AboutUs"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
xmlns:local="clr-namespace:MultiWindows"
mc:Ignorable="d"
Title="AboutUs" Height="300" Width="300">
<Grid>
<Label x:Name="label" Content="Welcome to WPF App"
HorizontalAlignment="Left" Margin="173,64,0,0"
VerticalAlignment="Top"/>
</Grid>
</Window>
```

### 8.1. 打开 WPF 窗口

若要从 MainWindow 窗口打开 AboutUs 窗口，需在 MainWindow XAML 设计视图中添加 Button 控件。

### 按钮 - XAML 代码

```
<Grid>
    <Label x:Name="label" Content="Hello WPF World"
           HorizontalAlignment="Left" Margin="202,93,0,0"
           VerticalAlignment="Top"/>
    <Button x:Name="button" Content="Button"
            HorizontalAlignment="Left" Margin="215,267,0,0"
            VerticalAlignment="Top" Width="75"/>
</Grid>
```

当用户单击 Button 控件时，需创建 Window 类的实例，并在当前窗口为活动窗口时调用 Click 事件中的 Show 方法。

首先，在 XAML 设计视图中，双击要为其创建服务器端事件的控件。例如，在设计视图中双击 Button 控件，将为 Click 事件创建事件处理程序，然后可以使用 Show 方法打开 AboutUs 窗口。

### Show 方法 - C# 代码

```
void button_Click (object sender, RoutedEventArgs e)
{
    AboutUs window = new AboutUs();
    window.Show();
}
```

其次，返回设计视图并编辑 XAML 代码，可以看到属性 Click="button_Click"。

### 按钮 - XAML 代码
