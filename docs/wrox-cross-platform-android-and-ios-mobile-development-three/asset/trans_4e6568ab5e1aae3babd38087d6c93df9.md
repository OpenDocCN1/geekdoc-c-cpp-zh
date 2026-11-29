

```
UIDevice.CurrentDevice.BatteryMonitoringEnabled = false;
}
```

*在下载的 DeviceSupportMain.cs 文件中找到*

## 使用电池变化事件

与处理 iPhone 其他硬件部分时一样，某些事件基于 iPhone 电池的变化。当电池变化时，会触发一个事件。清单 9-8 显示了如何监听电池状态变化事件。

在此代码中，UIDeviceBatteryStateDidChangeEventNotification 已连接，以便在发生电池状态变化时，开发者可以收到变化通知。以下代码显示了跟踪电池状态变化。

### 清单 9-8：处理电池变化通知

```
NSNotificationCenter.DefaultCenter.AddObserver
("UIDeviceBatteryStateDidChangeNotification",
delegate {
BatteryLabel.Text = UIDevice.CurrentDevice.BatteryLevel.ToString() +
", " + UIDevice.CurrentDevice.BatteryState.ToString(); });
```

*在下载的 DeviceSupportMain.cs 文件中找到*

图 9-6 和 9-7 分别显示了 iPhone 插电和拔电时电池状态变化通知的输出。

![](img/8f0825854326e68f873b72966000c7ec_230_0.png)

图 9-6

![](img/8f0825854326e68f873b72966000c7ec_230_1.png)

图 9-7

## 访问系统信息

UIDevice 类提供了访问当前设备超出设备功能之外的信息的途径。UIDevice.CurrentDevice 类公开了一组属性，允许确定系统级信息。这些属性为：

- LocalizedModel：本地化型号属性是一个表示特定型号信息的本地化字符串。
- Model：型号属性返回一个包含特定型号信息的字符串。
- Name：名称属性返回一个包含设备名称的字符串。这是“通用 > 关于本机”设置中的值。
- SystemName：系统名称是当前在 iPhone 上运行的操作系统的名称。
- SystemVersion：系统版本是当前在 iPhone 上运行的操作系统的版本。
- UniqueIdentifier：唯一标识符是基于硬件值的唯一字符串。

清单 9-9 显示了获取系统信息：

```csharp
string Output = String.Empty;
Output += "System Name: " + UIDevice.CurrentDevice.SystemName + Environment.NewLine;
Output += "System Version: " + UIDevice.CurrentDevice.SystemVersion +
Environment.NewLine;
Output += "Unique ID: " + UIDevice.CurrentDevice.UniqueIdentifier +
Environment.NewLine;
Output += "Localized Model: " + UIDevice.CurrentDevice.LocalizedModel +
Environment.NewLine;
Output += "Name: " + UIDevice.CurrentDevice.Name + Environment.NewLine;
SystemInformationText.Text = Output;
```

*在下载的 DeviceSupport\Main.cs 文件中找到*

图 9-8 显示了此代码在模拟器中运行的输出。

![](img/8f0825854326e68f873b72966000c7ec_231_0.png)

## 移动开发

为 iPhone 或任何其他移动设备开发时，需要牢记若干重要事项：

- iPhone 是一款移动设备，资源有限。持续监控通知会消耗电池电量。
- 通知与使用为用户界面提供价值的设备资源之间存在权衡。不要打开不需要的功能。
- iPhone 模拟器允许开发者构建应用程序；但是，它不具备完整的功能集，例如电池和设备方向。

## 摘要

iPhone 设备拥有多项有趣的硬件功能。这些功能通过 MonoTouch.UIKit.UIDevice.CurrentDevice 和 NetworkReachability 类公开。这些类允许开发者与加速度、设备方向、电池、网络和系统信息进行交互。尽管用户对这些功能不感兴趣，但它们对开发者很重要。开发者可以使用这些功能为最终用户构建一款精彩的应用程序。

## 多媒体编程

### 本章内容？

- 集成图像和图像选择器
- 观看和录制视频
- 播放和录制音频
- 使用动画

多媒体涵盖现实世界中广泛的项目。在 iPhone 环境中，多媒体涵盖图像、音频、视频和动画。iPhone 创造了一种消费多媒体的创新方式，这在大众媒体中也未被忽视。iPhone API 提供了一种与设备多媒体功能交互的简便方法。我们将在本章中讨论每个多媒体项目。

### 图像

本节介绍在应用程序中使用图像，无论您是想显示图像、选择图像，甚至创建自己的图像。

### 显示图像

要在视图中使用和显示图像，可以使用 `UIImageView` 控件。`UIImageView` 是一个简单的控件，允许两个基本操作：查看图像的能力和查看带动画的多个图像的能力。

要查看图像，可以使用 Interface Builder 将 UIImageView 拖入设计视图，也可以在代码中创建 UIImageView。在本示例中，您将在代码中创建 UIImageView。

首先，您需要获取应用程序中可能已有的图像。可以通过在 UIImage 类上使用静态方法 FromFile 并传入文件路径来实现。

> 确保已将图像包含在项目中，并将图像的生成操作设置为 Content；否则图像将不会显示。您可以通过右键单击图像，转到生成操作，然后选择 Content 来完成此操作。

接下来，将图像传递给 UIImageView 构造函数。创建新的图像视图后，为图像设置帧大小。可以使用图像的实际宽度和高度来确保其正确适配。然后，可以简单地将图像视图作为主窗口的子视图添加，以在屏幕上显示它。图 10-1 显示了屏幕上的图像视图中的图像，清单 10-1 显示了代码。

### 清单 10-1：在代码中添加简单的 UIImageView

```
public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    var image = UIImage.FromFile("image.png");

    var imageView = new UIImageView(image);
    imageView.Frame = new RectangleF(0f, 20f, image.Size.Width,
        image.Size.Height);
    window.AddSubview(imageView);

    window.MakeKeyAndVisible ();

    return true;
}
```

除了使用图像视图显示单个图像外，还可以允许图像视图通过一系列图像进行动画。为此，您需要传入一个 UIImage 对象数组，并使用 StartAnimating 和 StopAnimating 方法来控制图像何时动画。可以设置其他属性来确定动画的长度和动画重复的次数。当图像未动画时，它只显示默认图像。这个默认图像是您传递给构造函数的图像；如果希望它出现在动画中，需要在 UIImage 数组中重用图像对象。清单 10-2 显示了如何创建 UIImage 对象列表并开始为 UIImageView 动画。

![](img/8f0825854326e68f873b72966000c7ec_233_0.png)

图 10-1

### 清单 10-2：使用 UIImageView 进行动画

```
public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    var image = UIImage.FromFile("image.png");
    var image2 = UIImage.FromFile("image2.png");
    var image3 = UIImage.FromFile("image3.png");

    var imageViewRectangle = new RectangleF(0f, 20f, image.Size.Width,
        image.Size.Height);
    var imageView = new UIImageView(image);
    imageView.Frame = imageViewRectangle;
    imageView.AnimationImages = new [] {image, image2, image3};
    imageView.AnimationDuration = 4;
    imageView.AnimationRepeatCount = 2;

    imageView.StartAnimating();

    window.AddSubview(imageView);

    window.MakeKeyAndVisible ();

    return true;
}
```

UIImageView 类还提供了一种使用 Highlighted 属性为设置的图像显示高亮图像的方法。通常，当用户触摸图像时，您会希望提供高亮图像。为此，您可以创建自己的 UIImageView 类并重写 TouchesBegan 和 TouchesEnded 方法，分别将属性设置为 true 和 false。必须将 UserInteractionEnabled 属性设置为 true，以便它监听触摸。清单 10-3 显示了使用以 UIImageView 为基类的 MyImageView 创建新 MyImageView 的初始设置。

### 清单 10-3：重写默认的 UIImageView 方法

```
public override bool FinishedLaunching (UIApplication app, NSDictionary options)
{
    var image = UIImage.FromFile("image.png");
    var imageHighlighted = UIImage.FromFile("image2.png");

    var imageView = new MyImageView(image, imageHighlighted);
    imageView.Frame = new RectangleF(0f, 20f, image.Size.Width, image.Size.Height);
    imageView.UserInteractionEnabled = true;

    window.AddSubview(imageView);

    window.MakeKeyAndVisible ();

    return true;
}
```

