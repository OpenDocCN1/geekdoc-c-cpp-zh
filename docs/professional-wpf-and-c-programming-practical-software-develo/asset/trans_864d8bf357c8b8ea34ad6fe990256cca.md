
如果你想强制 WPF 应用程序退出，请单击“是”按钮，否则请单击“否”按钮关闭此窗口。

## 9. 启动画面

### 9.1. WPF 启动画面

启动画面通常由特别大的应用程序使用，以通知用户程序正在加载中。当应用程序的主窗口出现时，启动画面会消失。

> 注：启动画面也称为开始画面或启动画面。

另一方面，启动画面通常只是一个显示屏幕，用于引导用户，并在硬件努力将软件呈现给用户时给他们一些东西可看。

Microsoft Visual Studio 上的 Microsoft 徽标是启动画面的一个绝佳示例。下图展示了 Visual Studio 2019 的启动画面。

![](img/f685298421d5753c51fd9d68f58028f7_63_0.png)

![](img/f685298421d5753c51fd9d68f58028f7_64_0.png)

事实上，启动画面让 UI 设计师或开发人员有机会留下大胆的第一印象并强化品牌形象。

> 注：您可以创建新窗口并在 SplashScreen 窗口上添加两个标签控件，输入内容 XOKR Player 和 Version 5.0，图片如上图所示。

要实现 WPF 桌面应用程序的可用启动画面类，您需要添加新的启动画面图像并将其命名为 XOKRSplashScreen.png。

![](img/f685298421d5753c51fd9d68f58028f7_64_1.png)

SplashScreen 类可以显示 Windows 映像组件 (WIC) 支持的任何图像格式。例如，您可以使用 BMP、GIF、JPEG、PNG 或 TIFF 格式。如果图像是 PNG 文件且包含 Alpha 通道，则图像将使用 Alpha 通道中定义的透明度进行渲染。

现在，您可以编辑 XOKRSplashScreen.png 并绘制新图像，或从任何图形软件复制/粘贴图像到 XOKRSplashScreen.png 中，如下图所示。

![](img/f685298421d5753c51fd9d68f58028f7_65_0.png)

> 注：您可以创建新窗口并在 SplashScreen 窗口上添加两个标签控件，输入内容 XOKR Player 和 Version 5.0，图片如上图所示。

通过使用带有 autoClose 和 topMost 参数的 Show 方法，我将向您展示如何通过父窗口的构造函数或事件显示 SplashScreen 窗口的演示。

### SignIn 构造函数 – C# 代码

```csharp
public SignIn()
{
    InitializeComponent();
}
```

```csharp
SplashScreen splashScreen = new SplashScreen("XOKRSplashScreen.png");
splashScreen.Show(true, true);
}
```

同样，按 F5 或单击 ▶ 开始图标，它将运行 WPF 应用程序，启动画面显示效果如下。

![](img/f685298421d5753c51fd9d68f58028f7_66_0.png)

> 注：TimeSpan 指定启动画面在关闭操作启动后淡出所需的时间。

启动画面通过使用本机代码显示，在创建 WPF 应用程序实例之前。

启动画面显示在屏幕中央，当应用程序加载时，启动画面会根据 TimeSpan 淡出并消失。

### SignIn 构造函数 – C# 代码

```csharp
public SignIn()
{
    InitializeComponent();
    SplashScreen splashScreen = new SplashScreen("XOKRSplashScreen.png");
    splashScreen.Show(true, true);
    splashScreen.Close(TimeSpan.FromSeconds(5));
}
```

在此示例中，当应用程序加载时，启动画面淡出并消失，然后 SignIn 窗口显示在屏幕中央。

![](img/f685298421d5753c51fd9d68f58028f7_67_0.png)

> 注：启动画面将在另一个线程中自动创建、显示和销毁。您不需要担心创建或关闭启动画面，因为这是自动完成的。

### 9.2. 自定义启动画面

内置启动画面不符合您的预期，您可以通过创建新窗口来设计和处理屏幕上显示的行为。

假设您希望启动画面一直显示，直到主窗口准备好显示为止。

首先，按如下所示添加新窗口并将其命名为 SplashWelcome。

![](img/f685298421d5753c51fd9d68f58028f7_68_0.png)

其次，为窗口设置属性值，例如无边框、不可移动的窗体并在其上放置文本，并设置为最初在屏幕中央显示，如下所示。

![](img/f685298421d5753c51fd9d68f58028f7_68_1.png)

下面是一个示例，说明如何使用 XAML 设置 Window 属性和 Label 属性。

### 启动画面 - XAML 代码

```xml
<Window
    x:Class="WpfAppSplashScreen.SplashWelcome"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    xmlns:local="clr-namespace:WpfAppSplashScreen"
    mc:Ignorable="d"
    Title="Splash Welcome" Background="LightCyan"
    Height="170" Width="324" ResizeMode="NoResize"
    Topmost="True" WindowStyle="None"
    WindowStartupLocation="CenterScreen">
    <Grid>
        <Label
            x:Name="label"
            Content="Welcome to WPF"
            HorizontalAlignment="Left" Margin="50,66,0,0"
            VerticalAlignment="Top" Width="218"/>
    </Grid>
</Window>
```

最后，查看 App.xaml.cs 文件，如果将以下 OnStartup 方法重写为如下所示，它将正确编译并工作。

### OnStartup 方法 – C# 代码

```csharp
namespace WpfAppSplashScreen
{
    using System.Threading;
    /// <summary>
    // Interaction logic for App.xaml
    /// </summary>
    public partial class App : Application
    {
        protected override void OnStartup(StartupEventArgs e)
        {
            //Initializes the SplashWelcome object and call Show method
            SplashWelcome screen = new SplashWelcome();
            screen.Show();
            // Call OnStartup method of base class
            base.OnStartup(e);
            //Initializes the MainWindow object and call Show method
            MainWindow main = new MainWindow();
            // call Sleep method to suspend the thread for the specific time
            Thread.Sleep(15000);
            // Close the SplashWelcome object
            screen.Close();
        }
    }
}
```

完成上述步骤后，您可以运行应用程序，看到窗口短暂出现并消失，然后主窗口应如下图所示。

## 第 3 章：WPF 控件

### 1. WPF 控件

WPF 允许开发人员轻松构建和创建视觉效果丰富的基于 UI 的应用程序。其他 UI 框架中的经典 UI 元素或控件在 WPF 应用程序中也得到了增强。

WPF 自带许多几乎每个 Windows 桌面应用都会使用的常见 UI 组件，例如 Button、Label、TextBox、Menu 和 ListBox。

> 注：其余控件可以以类似方式创建；以下链接提供了有关 WPF 控件的更多信息：https://docs.microsoft.com/en-us/dotnet/framework/wpf/controls/

许多控件都有属性，允许您更改控件的外观，例如 Button 的 Background。

您可以在 XAML 和代码中设置属性值。以下示例在 XAML 中设置 Grid 控件的 **名称** 属性。

### Grid 控件 - XAML 代码

```xml
<Window
    x:Class="WpfApplication1.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    Title="MainWindow" Height="350"
    Width="525" Loaded="Window_Loaded">
    <Grid Name="MainLayout">
    </Grid>
</Window>
```

您可以使用 XAML 或代码将控件添加到应用程序中。以下示例展示了如何使用 C# 代码将 TextBlock 控件添加到 Grid 控件中。

### TextBlock 控件 - C# 代码

```csharp
public MainWindow()
{
    InitializeComponent();
    TextBlock textBlockTitle = new TextBlock();
    textBlockTitle.Text = "Personal Information";
    textBlockTitle.Margin = new Thickness(28, 15, 0, 0);
    MainLayout.Children.Add(textBlockTitle);
}
```

一旦您使用 C# 代码将控件添加到其他控件中，对 WPF 窗口的影响是没有人可以向该 TextBox 写入任何内容，唯一有效的键是空格和退格键，并且您无法向该 TextBox 粘贴任何内容。

> 注：当以非模式方式打开 WPF 窗口时，您必须从 ElementHost 调用 EnableModelessKeyboardInterop 方法以转发所有键盘消息。

以下示例展示了如何创建一个简单的应用程序，使用 Label、TextBox、Image、CheckBox、RadioButton、ComboBox、DatePicker 和 Button 在 XAML 中询问用户的全名、性别、婚姻状况、证书、部门名称、城市名称和入职日期。

### 1.1. 输入控件

#### 1.1.1. TextBox 控件

TextBox 控件是一种输入控件，它使用户能够输入文本和其他内容。TextBox 用于表示可用于显示或编辑非格式化文本的控件。

#### TextBox 控件 - XAML 代码
