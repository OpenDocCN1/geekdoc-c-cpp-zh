

```
{
    this.WindowState = WindowState.Normal;
}
else
{
    this.WindowState = WindowState.Maximized;
}
}
```

如果遵循上述步骤，运行 WpfAppRichMedia 项目，您将得到如下输出的媒体播放器。

![](img/f685298421d5753c51fd9d68f58028f7_384_0.png)

如果希望音频/视频在加载后立即自动开始播放，必须按如下方式添加 Loaded 事件处理程序。

| 加载处理程序 - XAML 代码 |
|--------------------------|

```
<Window x:Class="WpfAppVideo.MainWindow"
xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
xmlns:local="clr-namespace:WpfAppVideo"
mc:Ignorable="d"
Title="Video Player"
WindowState="Normal"
WindowStartupLocation="CenterScreen"
Height="530" Width="720"
MinHeight="500" MinWidth="680"
AllowDrop="True"
Drop="Window_Drop"
Loaded="Window_Loaded"
>
```

以下示例展示了如何在 Loaded 事件处理程序中开始播放音频/视频。

## Window_Loaded 方法 – C# 代码

```
void Window_Loaded (object sender, RoutedEventArgs e)
{
    // Initializes default value for relevant properties
    PositionSlider.Minimum = 0;
    xMediaPlayer.Volume = 0.5;
    VolumeSlider.Value = 0.5;
    VolumeSlider.Maximum = 1;

    // default video file name
    string videoName = "big_buck_bunny";

    // get path of project and declare video full name
    string path = Directory.GetParent (
        Directory.GetCurrentDirectory()).Parent.FullName
        + @"\Resources\" + videoName + ".mp4";
```
// assign video file to Source property
xMediaPlayer.Source = new Uri (path,
UriKind.RelativeOrAbsolute);
// call Play method to play the video file
xMediaPlayer.Play ();
this.Title = "Video Player - " + videoName;
}
```

## 第 18 章：发布和部署

完成所有操作后，您可以使用 Visual Studio 为桌面应用（尤其是 WPF 应用）生成包。然后，您可以将该包发布到 Microsoft Store，或将其侧加载到一台或多台 PC 上。

可用项目旨在通过鼓励您了解和探索 Visual Studio 中项目配置以组合包解决方案，专注于简单打包项目。

![](img/f685298421d5753c51fd9d68f58028f7_387_0.png)

在打包桌面应用之前，您可能需要做很多工作来为打包过程准备好应用程序。以下是为您的应用提供的一些最常用可选参数的参考。

注意：以下链接提供有关生成和打包的更多信息：https://docs.microsoft.com/en-us/windows/uwp/porting/desktop-to-uwp-prepare

## 1. 发布准备

除了上述提到的发布应用前所需的项目外，您还可以适当执行以下步骤。

步骤 1，确保为代码片段中潜在异常实现 try-catch-finally 块。它大致如下。

```
try catch block – C# Code
private bool DeleteById(int employeeId)
{
    try
    {
        // Initializes Entity Data Model
        using (ERPEF entity = new ERPEF ())
        {
            // Use LINQ method to get Employee object based on EmployeeId
            Employee employee = entity.Employees.SingleOrDefault
            (n => n.EmployeeId == employeeId);
            entity.Employees.Remove(employee);
            return (entity.SaveChanges() > 0);
        }
    }
    catch (Exception ex)
    {
        MessageBox.Show(ex.Message);
    }
    return false;
}
```

步骤 2，右键单击项目名称，将打开“项目属性”窗口，然后您可以为应用添加图标，设置屏幕将如下所示。

![](img/f685298421d5753c51fd9d68f58028f7_389_0.png)

步骤 3，单击“程序集信息”按钮，您需要提供有关应用程序的属性信息，例如版本号、描述、已加载的程序集等。如下所示。

![](img/f685298421d5753c51fd9d68f58028f7_389_1.png)

以下图显示了此应用的产品信息。

![](img/f685298421d5753c51fd9d68f58028f7_390_0.png)

步骤 4，打开“发布”选项卡，确保应用程序文件包含如下。

| 文件名 | 发布状态 | 下载组 | 哈希 |
|---|---|---|---|
| Data\ERP.mdf | 数据文件 (自动) | (必需) | 包含 |
| Data\ERP_log.ldf | 数据文件 (自动) | (必需) | 包含 |
| Documents\DocumentsInWPF.docx | 包含 (自动) | (必需) | 包含 |
| Documents\DocumentsInWPF.pdf | 包含 (自动) | (必需) | 包含 |
| Documents\DocumentsInWPF.txt | 包含 (自动) | (必需) | 包含 |
| Documents\DocumentsInWPF.xps | 包含 (自动) | (必需) | 包含 |
| EntityFramework.dll | 包含 (自动) | (必需) | 包含 |
| EntityFramework.SqlServer.dll | 包含 (自动) | (必需) | 包含 |
| ERPDirectory.Model.Context.tt | 包含 (自动) | (必需) | 包含 |
| ERPDirectory.Model.tt | 包含 (自动) | (必需) | 包含 |
| ERPModel.Context.tt | 包含 (自动) | (必需) | 包含 |
| ERPModel.tt | 包含 (自动) | (必需) | 包含 |
| ERPSystem.exe | 包含 (自动) | (必需) | 包含 |
| ERPSystem.exe.config | 包含 (自动) | (必需) | 包含 |

步骤 5，所需的先决组件如下。

### 先决条件
[x] 创建安装程序以安装先决组件
选择要安装的先决组件：
- [x] .NET Framework 3.5 SP1
- [x] Microsoft .NET Framework 4.5.2 (x86 和 x64)
- [x] Microsoft .NET Framework 4.6 (x86 和 x64)
- [x] Microsoft .NET Framework 4.6.1 (x86 和 x64)
- [x] Microsoft .NET Framework 4.6.2 (x86 和 x64)
- [x] Microsoft .NET Framework 4.7 (x86 和 x64)
- [ ] Microsoft .NET Framework 4.7.1 (x86 和 x64)
- [ ] Microsoft Visual Studio 2010 Tools for Office Runtime (x86 和 x64)
- [ ] Microsoft® System CLR Types for SQL Server® 2014 (x64)
查看 Microsoft Update 以获取更多可再分发组件
指定先决组件的安装位置：
(x) 从组件供应商的网站下载先决组件
( ) 从与我的应用程序相同的位置下载先决组件
( ) 从以下位置下载先决组件：
[浏览...]
[确定] [取消]

步骤 6，发布选项部分及其他信息保持默认设置，将如下所示。

![](img/f685298421d5753c51fd9d68f58028f7_392_0.png)

步骤 7，按如下图片发布版本。

![](img/f685298421d5753c51fd9d68f58028f7_392_1.png)

## 2. 发布 WPF 项目

如果遵循上述步骤，请选择“发布向导”或“立即发布”按钮之一来发布项目。

![](img/f685298421d5753c51fd9d68f58028f7_392_2.png)

### 2.1. 立即发布

如果单击“立即发布”按钮，Visual Studio 将使用默认选项打包您的应用。完成后，您将得到如下输出的完整包。

![](img/f685298421d5753c51fd9d68f58028f7_393_0.png)

### 2.2. 发布向导

如果单击“发布向导”按钮，Visual Studio 将通过手动设置打包您的应用。第一个选项将如下所示。

![](img/f685298421d5753c51fd9d68f58028f7_393_1.png)

单击“下一步”按钮，您将有三个商店应用包选项，如下所示。

![](img/f685298421d5753c51fd9d68f58028f7_394_0.png)

用户将如何安装应用？描述如下

- 从 **Web 站点** 选项：当发布位置为 FTP 路径时，这是最常见的选择，它将允许用户从 Web 站点安装您的应用。
- 从 **UNC（通用命名约定）路径或文件共享** 选项：当您允许用户从网络文件共享安装应用时，应选择此选项。
- 从 **CD-ROM 或 DVD-ROM** 选项：当您允许用户从可移动磁盘安装应用时，应选择此选项。它是“立即发布”功能的默认选项。

假设您选择第二个选项并指向如下文件夹名称。

![](img/f685298421d5753c51fd9d68f58028f7_394_1.png)

