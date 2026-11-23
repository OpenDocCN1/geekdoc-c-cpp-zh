
当你运行此示例项目时，iOS 会提示你是否允许此应用程序使用你的当前位置，如图 7-45 所示。模拟器将返回加利福尼亚州库比蒂诺的 GPS 位置。因此，如果你需要更准确的数据，则需要将应用程序部署到实体 iOS 设备上。

![](img/a2ee65fa12dec630c30eee1873b57f84_256_0.png)

**图 7-45：** iOS 提示使用当前位置

## 摘要

本章花费了大量篇幅描述 iOS 平台。阅读本章后，你应该能够熟练安装 Xcode 并开始开发和调试你的第一个 iOS 应用程序。开发 iOS 应用不应仓促行事。尽管企业高管正在推动开发团队为 iOS 平台创建应用程序，但你应该退后一步，确保这样做确实有意义。

Apple 帮助推动世界进入当前的移动热潮，并且不断创新并推动移动行业发展。选择一个平台有助于开发者集中精力，但也会将他们锁定在该平台上。Apple 以对开发者不友好著称，提供的工具并非最易于使用。无论 iOS 如何融入你的策略，都要意识到 Apple 拥有大量市场份额，并且将长期存在。

下一章将深入探讨在 Windows Phone 7 平台上开发同类移动应用所需的条件。

## 开始使用 Windows Phone 7

本章介绍了为 Windows Phone 7 开发的基础知识——如何获取工具和基本设计模式，以及准备将应用程序分发到市场。在本章中，你需要配置开发机器以运行 Windows，安装 Visual Studio 和 Windows Phone 7 SDK，并浏览 Derby App 的示例。本章还介绍了 Windows Phone 7 与其他智能手机平台不同的具体情况。

### 新来者

尽管 Windows Mobile 6.5 的设计与上一个主要版本（6.1）有显著不同，但它因变革而变革而受到评论家的严厉批评。它使用了当时 Zune UI 的设计元素。它从未成为 Microsoft 移动平台蓝图的一部分，而是作为过渡方案发布，直到 Windows Phone 7 发布。现在它已被 Windows Embedded Handheld 6.5 for Enterprise Handheld Devices 取代。

Windows Phone 7 并非 Windows Mobile 平台的下一个迭代版本，而是其继任者。它专为 Qualcomm Snapdragon 处理器系列构建。自 2010 年 11 月推出以来，它已有两个主要修订版。第一个是 NoDo，主要添加了复制和粘贴功能。第二个是 Mango，为内置移动浏览器添加了更新，并为第三方开发的应用程序增加了多任务处理功能。与 iOS 和 Android 为其应用程序提供被动或响应式仪表板不同，Windows Phone 7 采用主动方法，通过不断更新的磁贴提供应用程序特定和上下文特定的信息。

由于 Windows Phone 7 在 iPhone 推出三年半后才发布，它受益于旧版 iOS 所学到的经验教训。Windows Phone 7 仍然是一个年轻的平台，但它正在为 .NET 开发者提供应用程序开辟新渠道，其成败尚未可知。

### Metro

Metro 是 Microsoft 围绕 Segoe 字体系列开发的一种设计语言，用于应用于其整个软件堆栈。

它模仿国际排版风格，内容组织成逻辑组。菜单被内容窗格取代，这些窗格分组为中心。

Xbox 360 仪表板界面和网站的当前版本、Windows 操作系统的下一个版本以及 Visual Studio 的下一个版本都实现了 Metro 风格。

借助 Metro，Microsoft 对移动界面采用了与过去截然不同的方法。显然，Microsoft 旨在创新，没有紧随 Apple 和 Android 最近确立的 UI 路径。该界面高度强调排版，这一点在过去的 Microsoft 软件中并不突出，并且它为大部分界面和导航元素使用其标志性的 Metro 字体。它使用更多文本和图像来导航界面，而不是图标。它为大多数应用程序使用更自由流动的水平滚动布局，而不是你在其中从一个屏幕导航到另一个屏幕的固定屏幕。

Microsoft 采取的强有力的设计和界面立场值得称赞，设计师尤其赞赏其对排版的关注。但从市场份额来看，这种冒险尚未得到回报——至少目前尚未。Metro 截然不同的界面在将现有 iPhone 或 Android 应用程序转移到 Windows Phone 7 时可能成为一种阻碍。

尽管主题和强调色自定义并非 Metro 特有，但我认为现在是讨论它的时候了。用户可以为其设备选择浅色或深色主题，并可从 10 种不同的强调色中选择。在编辑 UI 元素并设置其默认颜色时，请注意，在某些情况下，文本可能难以阅读或实际上不可见。使用浅色主题时，文本默认为深色；使用深色主题时，文本默认为浅色。你还可以利用内置系统资源将特定强调色和默认颜色值绑定到 UI 元素。

图 8-1 展示了这一优势。通过在 Derby App（稍后展示）中使用默认样式，当你在设备上更新主题时，应用程序会自动更新相应主题的样式。图像左半部分是在深色主题下运行应用程序的效果，右半部分是在浅色主题下运行应用程序的效果。我不需要修改一行代码。你可以在 MSDN 库中找到有关使用这些资源的更多信息：http://msdn.microsoft.com/en-us/library/ff769552(v=vs.92).aspx。

![](img/a2ee65fa12dec630c30eee1873b57f84_259_0.png)

图 8-1：无需额外代码的两个主题

### 应用程序栏

应用程序栏是 Windows Phone 7 对 iOS 的 UITabBar 和 Android 的 TabHost 的回应。它可以包含图标项（最多四个）和/或菜单项。

应用程序栏中项的一些常见用途是将当前视图固定到主磁贴栏（以预设状态加载你的应用），或向应用程序添加无法通过标准触摸事件集处理的功能。

你可以在 XAML（存储在应用程序的 App.xaml 文件中）中创建全局应用栏，或在应用程序页面的代码中创建，它将显示在所有页面上。图 8-2 显示了应用程序栏的默认视图。

在你希望全局创建的栏出现的任何页面的 XAML 中，必须在 PhoneApplicationPage 元素中将其作为资源添加引用。

### MAINAPP.XAML 页面元素

```
<phone:PhoneApplicationPage
 x:Class="GravityWorks.DerbyApp.WP7.MainPage"
 xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
 xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
 xmlns:phone="clr-namespace:Microsoft.Phone.Controls;assembly=Microsoft.Phone"
 xmlns:shell="clr-namespace:Microsoft.Phone.Shell;assembly=Microsoft.Phone"
 xmlns:controls="clr-namespace:Microsoft.Phone.Controls;assembly=Microsoft.Phone"
 xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
 mc:Ignorable="d" d:DesignWidth="480" d:DesignHeight="768"
 FontFamily="{StaticResource PhoneFontFamilyNormal}"
 FontSize="{StaticResource PhoneFontSizeNormal}"
 Foreground="{StaticResource PhoneForegroundBrush}"
 SupportedOrientations="Portrait" Orientation="Portrait"
 shell:SystemTray.IsVisible="True"
 ApplicationBar="{StaticResource MyGlobalAppBar}">
```

![](img/a2ee65fa12dec630c30eee1873b57f84_260_0.png)

图 8-2：全局应用程序栏

### APP.XAML 资源

```
<!-- Application Resources -->
<Application.Resources>
<shell:ApplicationBar x:Key="MyGlobalAppBar" IsVisible="True"
 IsMenuEnabled="True">
<shell:ApplicationBarIconButton IconUri="/appbar.map.direction.rest.png"
 Text="Vixen" Click="ApplicationBarIconButton_Click" />
<shell:ApplicationBar.MenuItems>
<shell:ApplicationBarMenuItem Text="Menu Item" />
</shell:ApplicationBar.MenuItems>
</shell:ApplicationBar>
</Application.Resources>
```

如果你想要页面特定的应用程序栏，可以在页面的构造函数中创建一个。图 8-3 显示了图标和菜单项。应用程序栏最初处于最小化状态，单击省略号时会展开。图中两项的单击事件会弹出带有文本“警报”的消息框。页面特定的应用程序栏适用于上下文敏感功能，例如不可发现的 UI 功能（双击事件）或没有直接关联触摸事件的事件。以下代码展示了如何呈现图 8-3 中所示的应用程序栏。

![](img/a2ee65fa12dec630c30eee1873b57f84_260_1.png)

图 8-3：页面特定的应用程序栏
