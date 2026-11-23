

| CLASS | DESCRIPTION |
| :--- | :--- |
| PropertyMap | 每个宿主类上的一个属性。它提供了一种方式，让 Windows 窗体可以处理发生在承载控件的某个属性上的更改——例如，如果 ElementHost 控件的大小发生了更改，导致窗体执行某些其他操作。WPF 应用程序承载 WindowsFormsHost 控件时也具备相同的功能。 |
| PropertyMappingExceptionEventArgs | 类似于布局异常类，这使得承载控件可以将与异常相关的信息返回给承载环境。 |
| WindowsFormsHost | 当 WPF 应用程序要承载 Windows 窗体控件时，这是主要控件。与 ElementHost 类似，实际的 WindowsFormsHost 对象仅包含一个子控件——通常是一个用户控件。该控件随后可以包含一组控件，但充当承载用户控件的虚拟 Windows 窗体的是用户控件。 |
| PropertyTranslator | 这是此命名空间中唯一的委托。它在 Visual Basic 代码中使用，用于将属性从 WindowsFormsHost 控件翻译到 WPF ElementHost 控件（反之亦然）。本质上，你向它提供要更新的属性和用于更新该属性的值，此方法会将该值跨越一个 UI 模型到另一个 UI 模型的边界传递。它与 PropertyMap 类配合使用。 |

这些类使你的应用程序能够在其显示区域内承载控件。如前所述，当你将适当的宿主类添加到显示区域时，宿主类包含一个子控件。每个宿主仅包含一个子控件。一对一的关系使集成库能够将分配给宿主的显示区域直接分配给子控件，而无需关心维护多个子控件的定位，而是专注于单个目标子控件。因此，当你在幕后将控件分配给 WindowsFormsHost 时，WindowsFormsHost 控件的 Margin、Docking、AutoSizing 和 Location 属性会自动应用到子控件。宿主控件不包含关于其所承载内容工作原理的大量逻辑；相反，它们只是充当互操作层。子控件的属性通过宿主进行控制，而该宿主控件可以通过用户控件和面板，充当你希望在宿主控件内显示的其他控件的本机宿主。

与 WindowsFormsHost 类似，ElementHost 控件会自动控制显示特征，包括以下属性：Height、Width、Margin、HorizontalAlignment 和 VerticalAlignment。在这两种情况下，宿主控件充当承载控件的虚拟显示区域，你应通过宿主控件来管理该显示区域，而不是其包含的子控件。尽管这两个控件都面向用户控件和面板等区域控件，但它们的目的是将控件和功能跨 UI 显示模型进行传递。

## 在 Windows 窗体中承载 WPF 控件

在现有的基于 Windows 窗体的应用程序中承载 WPF 控件，使你能够引入需要 WPF 功能的新特性，而无需完全重写应用程序。这样一来，即使你正在将现有应用程序升级到 WPF，也不必承担单一的大型项目。就集成本身而言，它不是基于页面或窗口的，尽管你可以将新的 WPF 窗口引入现有应用程序。集成的重点是使你能够将新的用户控件纳入现有的 Windows 窗体应用程序。

因此，该模型基于这样一个理念：你可以将一组 WPF UI 功能的功能封装为用户控件。这有几个关键优势，首先是如果你一直在使用 .NET，你已经熟悉用户控件及其工作原理。以前用户界面模型的范式再次出现并在 WPF 中得到重用。围绕用户控件建模的第二个重大优势是，随着应用程序的更多部分迁移到 WPF，你不必重写今天创建的用户控件，以便它们以后在纯 WPF 环境中使用。

出于创建一个稍后可以从在 Windows 窗体应用程序中承载迁移到在 WPF 应用程序中保持不变运行的控件这一目标，你可以将注意力转向创建示例解决方案。

## 创建 WPF 控件库

第一步是打开 Visual Studio 2010 并转到“新建项目”对话框。在此处，选择 Windows 类别的模板并创建新的 Windows 窗体应用程序。例如，你可以将其命名为 ProVBWinform_Interop —— 即可下载示例所使用的名称。如第 1 章中所述，Visual Studio 使用模板创建新的 Windows 窗体项目，你可以接受默认的 .NET 4 目标。此时，使用“文件”菜单，向解决方案添加第二个项目（“文件” ➤ “添加” ➤ “新建项目”）。

再次选择 Windows 类别的模板并创建新的 WPF 用户控件库。你可以将 WPF 控件添加到 Windows 窗体项目中，但这将限制控件在你想要过渡到 WPF 项目并重用它时的可移植性。出于演示目的，请使用名称 WpfInteropCtrl。完成后，Visual Studio 解决方案资源管理器将类似于图 16-1 所示的内容。

![](img/855329d412afe94041d9d66af91073f1_645_0.png)

图 16-1

下一步是向新创建的 WPF 库添加自定义，之后 Windows 窗体应用程序将用于引用集成库和新的 WPF 用户控件。第一个自定义是针对网格的，网格默认位于显示区域中。在此示例中，你将更改填充控件显示区域的网格的背景颜色。你还将向网格添加一个新的 Image 控件，并使用 Margin 属性（而非 Height 或 Width 属性）将其绑定到边缘。

完整的 XAML 显示在以下代码块中。你可以使用以下代码片段替换 UserControl11 的默认 XAML：

```
<UserControl x:Class="UserControl11"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    mc:Ignorable="d"
    d:DesignHeight="300" d:DesignWidth="300">
<Grid Background="LightSteelBlue">
    <Image Margin="10,10,10,10" Name="Image1" />
</Grid>
</UserControl>
```

来自 UserControl1.xaml 的代码片段

使用 .NET 4.0 时，此 XAML 的一个重要更改是包含 Expression/blend/2008 命名空间以及 DesignHeight 和 DesignWidth 属性。这些属性为 Visual Studio 2010 提供了一个新功能。通常希望用户控件的大小由父级内的区域定义。但是，传统上，如果不为控件声明默认高度和宽度，设计图面将无法使用。因为设计视图中通常没有数据，控件在视觉上会调整到不可见。这些属性使你能够定义设计图面，以便在运行时控件会动态响应可用区域。

现在你已完成 XAML 工作，是时候为控件编写一些代码了。如你所料，此 WPF 控件相当简单，因为你只希望它显示一张图像。这意味着你需要一个表示要显示的图像路径的属性、一些用于加载该图像的逻辑、响应大小变化的功能，以及出于自定义代码目的，防止将图像大小增加超过其原始大小的功能。

为满足这些要求，你向控件添加一个名为 Image 的公共属性，用于表示将要加载的图像的路径。在此属性的 Set 逻辑中，你加载图像。如以下代码块所示，内部值已设置为特定图片，但为了周全起见，请花一分钟时间查看访问器。

Get 和 Set 属性访问器已定义，且 Set 访问器已自定义。请注意，在将当前图像的路径分配给内部值后，此访问器会创建一个新的本地图像对象，并尝试将所选图像路径加载为位图。WPF 带有多种常见图像类型的转换器，但由于这是演示代码，不会对传入的路径有效性进行实际检查。

因此，此逻辑位于 Try ... Catch 块中；如果图像加载失败，则控件中的图像值设置为 Nothing。但是，如果提供了有效的图像路径，则代码会加载图像并调用本地 ResizeMargins 方法，以根据图像大小处理添加边距。同样，SizeChanged 事件在此代码中得到处理，它会调用同一个私有方法，以确保图像不会被拉伸超过其原始大小。

```
Public Class UserControl1
    ' The default directory and image path are native to Windows 7.
    ' On other operating systems you'll need to select an appropriate directory.
    Private ImagePath As String = "C:\Users\Public\Pictures\Sample Pictures "

    Public Property Image() As String
        Get
            Return ImageSource
        End Get
        Set(ByVal value As String)
            SetImageValue = value
            Dim image As BitmapImage
            Try
                image = New Windows.Media.Imaging.BitmapImage( _
                    New Uri("file:/// " & ImageSource))
                ' Add any path validation prior to trying to load the selected file...
                ImageSource = image
                ' resize Margins if appropriate
                ResizeMargins(Image)
            Catch
                Image1.Source = Nothing
            End Try
        End Set
    End Property

    Private Sub UserControl1_SizeChanged(ByVal sender As Object, _
        ByVal e As System.Windows.SizeChangedEventArgs) Handles Me.SizeChanged
        If Image1.Source IsNot Nothing Then
            ResizeMargins(CType(Image1.Source, Windows.Media.Imaging.BitmapImage))
        End If
    End Sub

    Public Sub ResizeMargins(ByVal image As Windows.Media.Imaging.BitmapImage)
        ' actualheight and actualwidth represent the size of the image control
```

