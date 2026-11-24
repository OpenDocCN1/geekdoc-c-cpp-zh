# Kinect for Windows 软件开发工具包 编程：为您的应用程序添加手势和姿态识别（开发者参考）






本书献给我亲爱的妻子 Sylvie。没有你、你的耐心以及你为我所做的一切，一切皆不可能。


## 引言

当科幻与现实相遇时，我总是印象深刻。使用 Kinect for Windows，情况正是如此，能够仅用双手控制计算机，无需触碰任何设备，就像电影《少数派报告》中一样，这令人兴奋。

第一次尝试 Kinect for Windows 时，我就爱上了它。能够通过手势控制我的计算机并轻松创建增强现实应用程序，对我来说就像梦想成真。创建利用用户动作的界面的能力让我着迷，这也是我决定为 Kinect for Windows 创建一个工具箱，以简化手势和姿势检测的原因。

这本书就是关于该工具箱的故事。每一章都让你向 Kinect 工具箱中添加新工具。到最后，你将拥有一套完整可用的实用工具，用于创建 Kinect for Windows 应用程序。

## 谁应该阅读本书

Kinect for Windows 提供了一种与计算机通信的非凡新方式。每天，我都看到许多开发人员关于如何使用它的绝妙新想法——他们想要设置 Kinect 并开始工作。

如果你是这些开发人员之一，那么这本书就是为你而写。通过示例代码，本书将向你展示 Kinect for Windows 软件开发工具包的工作原理——以及如何使用 Kinect 传感器开发你自己的体验。

## 假设

为简化起见，我将 C# 用作示例的主要语言，但你可以使用其他 .NET 语言，甚至只需付出最小额外努力即可使用 C++。本书中的示例代码还将 WPF 4.0 用作托管环境。本书假设你至少对 C#、WPF 开发、.NET 开发和面向对象编程概念有最基本的了解。

## 谁不应该阅读本书

本书专注于提供示例代码，以展示使用 Kinect for Windows SDK 进行开发的可能性，并且它明显是由一名开发人员为开发人员编写的。如果你不是开发人员或不具备编码技能，你可以考虑阅读更入门的书籍，例如 Rob Miles 编写的《从这里开始！学习 Kinect API》（Microsoft Press，2012 年）。

## 本书结构

本书分为四个部分。第一部分“Kinect 概览”简要介绍了 Kinect for Windows SDK 并描述了其工作原理。第二部分“在应用程序中集成 Kinect”向你展示如何开发可无缝集成到你自己的应用程序中的工具。第三部分“姿势和手势”专注于如何开发丰富的姿势和手势识别系统。最后，第四部分“为 Kinect 创建用户界面”介绍了将 Kinect 用作新输入机制的方法，并描述了如何创建增强现实应用程序。

## 在本书中找到最佳起点

不同部分涵盖了与 Kinect for Windows SDK 相关的广泛技术。根据你的需求和对 Kinect 的熟悉程度，你可能希望专注于本书的特定领域。使用以下表格来确定如何最好地阅读本书。

| 你的情况 | 开始阅读 |
|---|---|
| 初次接触 Kinect for Windows 开发 | 第 1 章 |
| 熟悉 Kinect 并对手势和姿势开发感兴趣 | 第 5 章 |

本书的大多数章节都包含动手示例，让你尝试刚刚学习的概念。无论你选择专注于哪些部分，请务必在系统上下载并安装示例应用程序。

## 系统要求

要使用本书中展示的代码，你需要以下硬件和软件：

- Windows 7 或 Windows 8（32 位或 64 位版本）
- Microsoft Visual Studio 2010 Express 或其他 Visual Studio 2010 版本
- .NET Framework 4（随 Visual Studio 2010 安装）
- XNA Game Studio 4
- 32 位 (x86) 或 64 位 (x64) 处理器
- 双核、2.66-GHz 或更快的处理器
- 专用于 Kinect 的 USB 2.0 总线
- 2 GB 内存
- 支持 DirectX 9.0c 的显卡
- Kinect for Windows 传感器

取决于你的 Windows 配置，你可能需要本地管理员权限来安装或配置 Visual Studio 2010。

## 代码示例

本书的大多数章节都包含代码示例，让你交互式地尝试正文中学习的新内容。所有示例项目都可以从以下页面下载：

http://go.microsoft.com/FWLink/?LinkId=258661

按照说明下载 KinectToolbox.zip 文件。

> 注意 除了代码示例外，你的系统还应安装 Visual Studio。

## 安装代码示例

按照以下步骤在计算机上安装代码示例，以便你可以将其与此书中的练习一起使用。

- 1. 解压缩你从本书网站下载的 KinectToolbox.zip 文件（如有需要，指定一个目录并说明如何创建它）。
- 2. 如果出现提示，请查看显示的最终用户许可协议。如果你接受条款，请选择接受选项，然后单击“下一步”。

> 注意 如果未显示许可协议，你可以从下载 KinectToolbox.zip 文件的同一网页访问它。

## 使用代码示例

Setup.exe 程序创建的文件夹包含编译 Kinect 工具箱所需的源代码。要加载它，只需双击 KinectToolbox.sln 项目即可。

## 致谢

我要感谢以下人士：Devon Musgrave 给了我撰写本书的机会。Dan Fernandez 将我视为撰写关于 Kinect 的书籍的潜在作者。Carol Dillingham 的友善与支持。Eric Mittelette 从我第一次向他讲述这个项目起就鼓励我。Eric Vernié，我在众多会议中的演讲搭档，我们在这些会议上介绍了 Kinect。

## 勘误与图书支持

我们已尽全力确保本书及其配套内容的准确性。自本书出版以来报告的任何错误都列在我们的 Microsoft Press 网站 oreilly.com 上：

http://go.microsoft.com/FWLink/?Linkid=258659

如果你发现未列出的错误，可以通过同一页面向我们报告。

如果你需要额外支持，请发送电子邮件至 Microsoft Press 图书支持 mspinput@microsoft.com。

请注意，上述地址不提供 Microsoft 软件的产品支持。

## 我们希望听取你的意见

在 Microsoft Press，你的满意度是我们的首要任务，你的反馈是我们最宝贵的财富。请在以下网址告诉我们你对本书的看法：

http://www.microsoft.com/learning/booksurvey

问卷简短，我们会阅读你的每一条评论和想法。提前感谢你的反馈！

## 保持联系

让我们继续交流！我们在 Twitter 上：http://twitter.com/MicrosoftPress。





# 第一部分

## Kinect概览

- 第1章 一点背景 ......... 3
- 第2章 谁在那儿？ ......... 11

### 一点背景

微软开发的一种动作感应输入设备最初于2009年6月1日在E3 2009上以代号Project Natal公布。Kinect于2010年11月发布，并迅速成为吉尼斯世界纪录认证的销售最快的消费电子产品。

2011年6月16日，微软宣布发布Kinect for Windows软件开发工具包（SDK）。2012年初，微软交付了SDK的商业版本，使全世界的开发者都能在自己的应用程序中使用Kinect传感器的功能。几个月后，即2012年6月，微软交付了Kinect SDK 1.5，本书使用的就是该版本。

### 传感器

将Kinect传感器视为一台3D相机——也就是说，它捕获带有每个像素深度数据的彩色像素流。它还包含一个麦克风阵列，可让您捕获定位声音。Kinect传感器记录3D信息的能力令人惊叹，但如您在本书中将发现的，它远不止是一台3D相机。

从电子学角度来看，Kinect传感器使用以下设备：

- 麦克风阵列
- 红外发射器
- 红外接收器
- 彩色摄像头

传感器通过标准USB 2.0端口与PC通信，但它需要额外的电源，因为USB端口无法直接支持传感器的功耗。购买Kinect传感器时请注意这一点——您必须购买带有特殊USB/电源线的传感器。有关更多信息，请参见 http://www.microsoft.com/en-us/kinectforwindows/purchase/。

图1-1显示了传感器的内部架构。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_17_0.png)

图1-1 Kinect传感器的内部架构。

由于传感器内部没有CPU——只有用于处理麦克风阵列信号的数字信号处理器（DSP）——因此数据处理由PC端的Kinect驱动程序执行。

该驱动程序可以安装在Windows 7或Windows 8上，并在32位或64位处理器上运行。Kinect驱动程序至少需要2 GB内存和双核2.66-GHz或更快的处理器。

还有一点很重要，您无法在虚拟机中使用Kinect，因为驱动程序尚不支持虚拟化沙箱环境。

### 限制

传感器基于光学透镜，存在一些限制，但在以下范围内工作良好（所有范围均从Kinect中心开始）：

- 水平视角：57°
- 垂直视角：43°
- 最佳用户距离：1.2m（近距离模式下可降至0.4m）至4m（近距离模式下可降至3m）
- 深度范围：400mm（近距离模式）至8000mm（标准模式）
- 温度：5至35摄氏度（41至95华氏度）

垂直观看位置可由内部伺服电机控制，该电机可定向从-28°到+28°。图1-2说明了Kinect传感器为获得最佳效果的限制范围。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_18_0.png)

图1-2 标准模式下Kinect传感器的限制范围，用于获得准确结果。

此外，请遵循以下指南以获得成功的Kinect体验：

- 不要将传感器放置在扬声器上或前面，或放置在振动或产生噪音的表面上。
- 避免传感器直接暴露在阳光下。
- 不要在任何热源附近使用传感器。

一种称为近距离模式的特定模式允许您减少检测距离。

### Kinect for Windows SDK

要使用Kinect传感器开发应用程序，必须安装Kinect for Windows SDK，可从 http://www.microsoft.com/en-us/kinectforwindows/developer/developer-downloads.aspx 获取。使用SDK的要求如下：

- Microsoft Visual Studio 2010 Express或其他Visual Studio 2010版本
- .NET Framework 4（随Visual Studio 2010一起安装）

SDK适用于C++和托管开发。本书中的示例使用C#作为主要开发语言。使用C#描述的所有功能在C++中均可用。

从SDK 1.5开始，微软引入了Kinect for Windows开发者工具包，其中包含源代码示例和其他资源，以简化使用Kinect for Windows SDK开发应用程序。您应该将其作为SDK的配套组件下载。

### 在开发者计算机上使用Kinect for Xbox 360传感器

可以在开发者计算机上使用Kinect for Xbox 360传感器开发应用程序。如果这样做，SDK会生成类似于以下内容的警告：

> > 插入您计算机的Kinect是用于Xbox 360的。您可以继续在计算机上使用Kinect for Xbox 360进行开发。
> > 微软不保证Kinect for Windows应用程序与Kinect for Xbox 360之间完全兼容。

如您所见，您可以将Xbox 360传感器与计算机一起使用，但无法保证传感器与您的计算机在未来会完全兼容。

此外，在最终用户计算机（未安装SDK的计算机）上，如果您使用Kinect for Xbox 360传感器运行初始化代码，代码将失败并提示“设备不支持”消息。

### 使用C++准备新项目

要使用C++启动新项目，必须包含以下标头之一：

- **NuiApi.h** 汇总所有NUI API标头，并定义用于枚举和访问设备的初始化和访问函数。
- **NuiImageCamera.h** 定义图像和摄像头服务的API，以便您可以调整摄像头设置、打开流并读取图像帧。
- **NuiSkeleton.h** 定义骨骼数据的API，以便您可以获取和转换骨骼数据。
- **NuiSensor.h** 定义音频API，用于返回音频波束方向和源位置。

这些标头位于Kinect SDK文件夹中：<Program Files>\Microsoft SDKs\Kinect\vX.XX\inc。库MSRKinectNUI.lib位于<Program Files>\Microsoft SDKs\Kinect\vX.XX\lib。

### 使用C#准备新项目

要在C#中使用Kinect for Windows SDK启动新项目，必须在Windows Forms和WPF之间进行选择。本书中的示例使用WPF，如图1-3所示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_20_0.png)

图1-3 Visual Studio项目列表。

创建项目后，您可以添加对Kinect for Windows程序集的引用，如图1-4所示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_20_1.png)

图1-4 选择Kinect程序集。

完成！

### 使用Kinect for Windows SDK

对于您的第一个应用程序，您只需设置初始化和清理功能。Kinect for Windows SDK优雅地为您提供了一种检测当前连接设备的方法，并且当系统中与传感器相关的任何内容发生变化时，它会引发一个事件。

以下是您必须在主窗口中实现的代码（Kinects_StatusChanged和Initialize方法将在代码后解释）：

```
using System;
using System.Windows;
using System.Windows.Controls;
using Microsoft.Kinect;

public partial class MainWindow : Window
{
    public MainWindow()
    {
        InitializeComponent();
    }

    KinectSensor kinectSensor;
    private void Window_Loaded(object sender, RoutedEventArgs e)
    {
        try
        {
            //listen to any status change for Kinects
            KinectSensor.KinectSensors.StatusChanged += Kinects_StatusChanged;

            //loop through all the Kinects attached to this PC, and start the first that is
            connected without an error.
            foreach (KinectSensor kinect in KinectSensor.KinectSensors)
            {
                if (kinect.Status == KinectStatus.Connected)
                {
                    kinectSensor = kinect;
                    break;
                }
            }

            if (KinectSensor.KinectSensors.Count == 0)
                MessageBox.Show("No Kinect found");
            else
                Initialize(); // Initialization of the current sensor
        }
        catch (Exception ex)
        {
            MessageBox.Show(ex.Message);
        }
    }
}
```



如你所见，你需要检查是否已有设备连接并需要初始化，或者可以使用以下事件处理程序等待设备连接：

```csharp
void Kinects_StatusChanged(object sender, StatusChangedEventArgs e)
{
    switch (e.Status)
    {
    case KinectStatus.Connected:
        if (kinectSensor == null)
        {
            kinectSensor = e.Sensor;
            Initialize();
        }
        break;
    case KinectStatus.Disconnected:
        if (kinectSensor == e.Sensor)
        {
            Clean();
            MessageBox.Show("Kinect was disconnected");
        }
        break;
    case KinectStatus.NotReady:
        break;
    case KinectStatus.NotPowered:
        if (kinectSensor == e.Sensor)
        {
            Clean();
            MessageBox.Show("Kinect is no longer powered");
        }
        break;
    default:
        MessageBox.Show("Unhandled Status: " + e.Status);
        break;
    }
}
```

基于当前状态（Connected、Disconnected、NotReady、NotPowered），你将调用 Clean() 来释放先前创建的资源和事件，并调用 Initialize() 来启动新传感器：

```csharp
private void Initialize()
{
    if (kinectSensor == null)
        return;
    kinectSensor.Start();
}
```

```csharp
private void Clean()
{
    if (kinectSensor != null)
    {
        kinectSensor.Stop();
        kinectSensor = null;
    }
}
```

## 谁在那儿？

Kinect 传感器可定义为多流源——它可以为其收集的每种数据提供一个流。由于 Kinect 传感器是颜色/深度/音频传感器，你可以预期它会发送三个不同的流。在本章中，你将了解这些流提供的数据类型以及如何使用它们。此外，你将看到 Kinect for Windows SDK 如何仅使用这些原始流计算传感器前方检测到的骨骼的完整跟踪。

### SDK 架构

在深入了解流之前，你需要熟悉图 2-1 所示的 Kinect for Windows SDK 内部结构。SDK 安装自然用户界面 (NUI) 应用程序编程接口 (API) 和 Microsoft Kinect 驱动程序，以将 Kinect 传感器集成到 Microsoft Windows 中。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_24_0.png)

图 2-1 Kinect for Windows SDK 架构。

注意 Kinect for Windows SDK 与 Windows 7 和 Windows 8 以及 x86 和 x64 架构兼容。

如你所见，流通过 USB 集线器传输到 PC。NUI API 收集原始数据并将其呈现给应用程序。但 SDK 还通过标准组件集成到 Windows 中，包括

- 音频、语音和媒体 API，可用于 Microsoft Speech SDK 等应用程序。
- DirectX 媒体对象 (DMO)，可用于 DirectShow 或 Media Foundation 等应用程序。

让我们来看看 Kinect for Windows SDK 提供的每个流及其相关数据。

### 视频流

显然，Kinect 传感器提供的第一种数据是视频流。尽管它充当 3D 相机，但在最基本的层面上，Kinect 是一台标准相机，可以使用以下分辨率和帧率捕获视频流：

- 使用红绿蓝 (RGB) 格式，640 × 480，每秒 30 帧 (FPS)
- 使用 RGB 格式，1280 × 960，每秒 12 帧
- 使用 YUV (或原始 YUV) 格式，640 × 480，每秒 15 帧

RGB 格式是一种 32 位格式，在标准 RGB 颜色空间中使用线性 XR8R8G8B8 格式化颜色。（每个组件可从 0 变化到 255，包含两端。）

YUV 格式是一种 16 位、经伽马校正的线性 UYVY 格式化颜色位图。使用 YUV 格式很高效，因为它每像素仅使用 16 位，而 RGB 每像素使用 32 位，因此驱动程序需要分配更少的缓冲区内存。

由于传感器使用 USB 连接将数据传输到 PC，因此带宽有限。传感器在 1280 × 1024 下返回的 Bayer 颜色图像数据在传输到 Kinect 运行时之前会被压缩并转换为 RGB。运行时随后在将数据传递给你的应用程序之前解压缩数据。使用压缩使得可以以高达 30 FPS 的帧率返回颜色数据，但用于更高帧率的算法会导致一定的图像保真度损失。

### 使用视频流

视频数据可用于向用户提供可视反馈，以便他们可以看到自己正在与应用程序交互，如图 2-2 所示。例如，你可以在视频上叠加检测到的骨骼或其他信息来创建增强现实体验，如第 11 章“使用 Kinect 创建增强现实”中所示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_26_0.png)

图 2-2 使用 Kinect 视频帧生成增强现实应用程序。

从代码角度来看，激活视频流（SDK 称为“颜色流”）很简单：

```csharp
var kinectSensor = KinectSensor.KinectSensors[0];
kinectSensor.ColorStream.Enable(ColorImageFormat.RgbResolution640x480Fps30);
kinectSensor.Start();
```

使用 KinectSensor.ColorStream.Enable()，我们可以通过以下枚举选择请求的格式和帧率：

- RgbResolution640x480Fps30（默认）
- RgbResolution1280x960Fps12
- RawYuvResolution640x480Fps15
- YuvResolution640x480Fps15

### 获取帧

你可以使用两种不同的方法来获取视频数据。首先，你可以使用事件方法并注册事件处理程序：

```csharp
kinectSensor.ColorFrameReady += kinectSensor_ColorFrameReady;
void kinectSensor_ColorFrameReady(object sender, ColorImageFrameReadyEventArgs e)
{
}
```

你也可以使用以下代码轮询新帧：

```csharp
ColorImageFrame frame = kinectSensor.ColorStream.OpenNextFrame(500);
```

在这种情况下，请求下一帧并指定要使用的超时。

> 注意 通常，每个流都可以通过事件或直接请求（轮询）来访问。但如果你选择使用一种模型，以后将无法更改为不同的模型。

流数据是一系列静态图像。运行时会持续填充帧缓冲区。如果应用程序不请求帧，则帧会被丢弃，缓冲区会被重复使用。

在轮询模式下，应用程序可以最多提前轮询四个帧。由应用程序负责定义最合适的数量。在第 3 章“显示 Kinect 数据”中，你将了解如何显示和使用此颜色数据。

当然，你必须使用 Disable() 方法关闭 ColorStream：

```csharp
kinectSensor.ColorStream.Disable();
```

虽然这不是强制性的，但清理和关闭应用程序中使用的资源是一个好习惯。

### 深度流

正如我们刚才看到的，Kinect 传感器是一台彩色相机，但它也是一台深度相机。确实，传感器可以发送由相机平面与最近发现的对象之间的距离组成的流。生成图像中的每个像素都包含以毫米表示的给定距离。

图 2-3 显示带有玩家识别的标准深度流显示。

### 使用深度流

要初始化和使用深度流，你使用与视频流类似的代码：

```csharp
var kinectSensor = KinectSensor.KinectSensors[0];
kinectSensor.DepthStream.Enable(DepthImageFormat.Resolution640x480Fps30);
```

支持以下分辨率：

- 640 x 480
- 320 x 240
- 80 x 60

所有分辨率均使用 30 FPS 的帧率。使用 DepthStream 的 Enable 方法，你可以通过以下枚举选择偏好的分辨率：

- Resolution640x480Fps30
- Resolution320x240Fps30
- Resolution80x60Fps30

![](img/d36cd0f5d8cda00458dcd32b68eceec3_28_0.png)

图 2-3 带有玩家识别的深度值示例。

### 获取帧

同样，与视频流一样，你可以使用事件模型或轮询模型。轮询模型可通过 OpenNextFrame 方法使用：

```csharp
var frame = kinectSensor.DepthStream.OpenNextFrame(500);
```

事件模型将使用以下签名：

```csharp
kinectSensor.DepthFrameReady += kinectSensor_DepthFrameReady;
void kinectSensor_DepthFrameReady(object sender, DepthImageFrameReadyEventArgs e)
{
}
```

应用程序必须选择其中一种模型；不能同时使用两种模型。





## Computing depth data

图 2-4 显示了如何计算深度值。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_29_0.png)

图 2-4 深度值的计算。

深度值有两种可能的范围模式。我们可以使用近距离模式或标准模式。使用标准模式时，值在 800mm 到 4000mm 之间（包含两端）；使用近距离模式时，值在 400mm 到 3000mm 之间。

此外，SDK 会针对超出范围的值返回特定值：

- 小于 400mm 或大于 8000mm 的值标记为 [Unknown]。
- 在近距离模式下，3000mm 到 8000mm 之间的值标记为 [Too far]。
- 在标准模式下，4000mm 到 8000mm 之间的值标记为 [Too far]，400mm 到 8000mm 之间的值标记为 [Too near]。

要选择范围模式，请执行以下代码：

```
var kinectSensor = KinectSensor.KinectSensors[0];
kinectSensor.DepthStream.Range = DepthRange.Near;
```

深度流使用 16 位值存储数据。每个像素的 13 个高位包含相机平面与最近物体之间的有效距离（以毫米为单位）。每个像素的 3 个低位包含当前像素的玩家分割图的表示。

当启用骨骼跟踪时，Kinect 系统会构建玩家分割图，这是一个位图，其中每个像素对应相机视野中最近人物的玩家索引。值为零表示未检测到玩家。必须将 3 个低位视为整数值。

利用所有这些信息，您可以轻松生成类似于图 2-3 中所示的图片，其中红色像素（在印刷书中显示为身体上方的深灰色区域）表示玩家索引不为零的像素。

以下代码演示了如何获取每个像素的距离和玩家索引（假设 depthFrame16 包含 ushort[] 形式的像素列表，且 i16 是当前像素索引）：

```
int user = depthFrame[16] & 0x07;
int realDepth = (depthFrame[16] >> 3);
```

如您所见，必须使用一些位运算才能从每个像素中获取所需信息。用户索引位于 3 个低位上，因此使用二进制形式 00000111 或十六进制形式 0x07 的简单掩码即可提取该值。要获取深度值，可以使用 >> 运算符将像素向右移位来移除前 3 位。

深度值为 0 表示给定坐标 (x, y) 处没有可用的深度数据，因为所有物体要么离相机太远，要么太近。

第 3 章介绍了如何显示和使用这些深度数据。

## The audio stream

Kinect 传感器配备了一个麦克风阵列，由四个相隔几厘米并以线性模式排列的麦克风组成。这种结构允许非常有趣的功能：

- 有效的噪声抑制。
- 声学回声消除 (AEC)。
- 波束成形和声源定位。阵列中的每个麦克风会在略有不同的时间接收到特定声音，因此可以确定音频源的方向。您还可以将麦克风阵列用可定向的定向麦克风。

Kinect for Windows SDK 允许您：

- 捕获高质量音频。
- 使用 KinectAudio DMO 内置算法控制声音“束”并将源方向提供给您的代码。
- 使用 Microsoft.Speech 语音识别 API。

以下代码提供对音频流的访问：

```
var kinectSensor = KinectSensor.KinectSensors[0];
KinectAudioSource source = kinectSensor.AudioSource;
using (Stream audioStream = source.Start())
{
}
```

返回的流使用 16 KHz、16 位 PCM 格式编码。

调用 Start 后，KinectAudioSource.SoundSourcePosition 属性会持续更新，并将包含音频源方向。此值是一个角度（弧度），指向音频源的当前位置。该角度相对于相机的 z 轴，该轴垂直于 Kinect 传感器。

此值在 KinectAudioSource.SoundSourcePositionConfidence 属性上具有关联的置信度。仅当 BeamAngleMode 设置为 BeamAngleMode.Automatic 或 BeamAngleMode.Adaptive 时，才会更新此属性。

KinectAudioSource 类还具有许多用于控制音频流的属性。（如果要替换默认值，请不要忘记将 FeatureMode 设置为 true。）

- **声学回声抑制** 获取或设置系统执行声学回声抑制的次数。
- **波束角度** 指定用于麦克风阵列处理的哪个波束。中心值为零，负值指 Kinect 设备右侧（用户左侧）的波束，正值指 Kinect 设备左侧（用户右侧）的波束。
- **波束角度模式** 定义麦克风阵列的当前模式。值可以是
  - **自动** 执行波束成形。系统选择波束。
  - **自适应** 执行自适应波束成形。内部声源定位器选择波束。
  - **手动** 执行波束成形。应用程序选择波束。
- **手动波束角度** BeamAngleMode 设置为 manual 时使用的波束角度。
- **最大波束角度** 最大波束角度（弧度）。中心值为零，负值指 Kinect 设备右侧（用户左侧）的波束，正值指 Kinect 设备左侧（用户右侧）的波束。
- **最小波束角度** 最小波束角度（弧度）。中心值为零，负值指 Kinect 设备右侧（用户左侧）的波束，正值指 Kinect 设备左侧（用户右侧）的波束。
- **回声消除模式** 定义当前的回声消除模式。值可以是
  - **取消和抑制** 执行回声消除和抑制。
  - **仅取消** 执行回声消除但不执行抑制。
  - **无** 不执行回声消除或抑制。
- **回声消除扬声器索引** 定义用于回声消除的扬声器索引。
- **噪声抑制** 指定是否执行噪声抑制。噪声抑制是一种数字信号处理 (DSP) 组件，用于抑制或减少音频信号中的稳态背景噪声。噪声抑制在 AEC 和麦克风阵列处理之后应用。
- **音频源角度** 相机坐标中音频源当前位置的角度（弧度），其中 x 轴和 z 轴定义水平平面。该角度相对于垂直于 Kinect 传感器的 z 轴。调用 `Start` 方法后，此属性会持续更新。
- **音频源角度置信度** 与音频源位置估计相关的置信度，范围从 0.0（无置信度）到 1.0（完全置信度）。估计值由 `SoundSourceAngle` 属性的值表示。
- **最大音频源角度** 最大音频源角度（弧度）。中心值为零，负值指 Kinect 设备右侧（用户左侧）的波束，正值指 Kinect 设备左侧（用户右侧）的波束。
- **最小音频源角度** 最小音频源角度（弧度）。中心值为零，负值指 Kinect 设备右侧（用户左侧）的波束，正值指 Kinect 设备左侧（用户右侧）的波束。

如您所见，使用 Kinect for Windows SDK，波束成形、音频质量和处理控制都非常简单。

在第 4 章“录制和播放 Kinect 会话”中，您将学习如何使用音频流来控制您的应用程序。

## Skeleton tracking

NUI API 使用深度流来检测传感器前是否有人。骨骼跟踪经过优化，可识别面向 Kinect 的用户，因此侧身姿势会带来一些挑战，因为身体部分对传感器不可见。

最多可检测六个人，并且一次可以使用 Kinect 传感器跟踪一两个人。对于每个被跟踪的人，NUI 将生成一组完整的定位关键点，称为骨骼。骨骼包含 20 个位置，每个位置对应人体的一个“关节”，如图 2-5 所示。





![](img/d36cd0f5d8cda00458dcd32b68eceec3_33_0.png)

### FIGURE 2-5 骨架的 20 个控制点.

Each control point is defined by a position (x, y, z) expressed in skeleton space. The “skeleton space” is defined around the sensor, which is located at (0, 0, 0) — the point where the x, y, and z axes meet in Figure 2-6. Coordinates are expressed using meters (instead of millimeters, which are used for depth values).

每个控制点由以骨架空间表示的位置 (x, y, z) 定义。“骨架空间”围绕传感器定义，传感器位于 (0, 0, 0) — 即图 2-6 中 x、y 和 z 轴交汇的点。坐标使用米表示（而不是用于深度值的毫米）。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_34_0.png)

### FIGURE 2-6 骨架空间轴.

The x axis extends to the right (from the point of view of the user), the y axis extends upward, and the z axis is oriented from the sensor to the user.

x 轴向右延伸（从用户的角度看），y 轴向上延伸，z 轴从传感器指向用户。

Starting with SDK 1.5, Kinect for Windows SDK is now able to track sitting users. In this case only the 10 joints of the upper body (head, shoulders, elbows, arms, and wrists) are tracked. The lower body joints are reported as NotTracked.

从 SDK 1.5 开始，Kinect for Windows SDK 现在可以跟踪坐姿用户。在这种情况下，仅跟踪上半身的 10 个关节（头部、肩膀、肘部、手臂和手腕）。下半身关节将报告为 NotTracked。

Be aware that in seated mode, you should move your body slightly at startup to allow the system to recognize you. In default mode (standing up), the system uses the distance from the subject to the background to detect users. In seated mode, it uses movement to distinguish the user from the background furniture.

请注意，在坐姿模式下，启动时应稍微移动身体，以便系统识别您。在默认模式（站立）下，系统使用被试者与背景之间的距离来检测用户。在坐姿模式下，它使用运动来将用户与背景家具区分开来。

To activate the seated mode, you must execute this code:

```
var kinectSensor = KinectSensor.KinectSensors[0];
kinectSensor.SkeletonStream.TrackingMode = SkeletonTrackingMode.Seated;
```

Please also consider that in seated mode, the Kinect for Windows SDK will consume more resources as the challenge to detect users is more complicated.

还请注意，在坐姿模式下，Kinect for Windows SDK 将消耗更多资源，因为检测用户的挑战更加复杂。

## Tracking skeletons

## 跟踪骨架

One of the major strengths of the Kinect for Windows SDK is its ability to find the skeleton using a very fast and accurate recognition system that requires no setup, because a learning machine has already been instructed to recognize the skeleton. To be configured, users simply need to be in front of the sensor, making sure that at least their head and upper body are visible to the Kinect sensor; no specific pose or calibration action needs to be taken for a user to be tracked. When you pass in front of the sensor (at the correct distance, of course), the NUI library will discover your skeleton and will raise an event with useful data about it. In seated mode, you may have to move slightly, as mentioned previously, so that the sensor can distinguish you from the background furniture.

Kinect for Windows SDK 的主要优势之一是其能够使用非常快速且准确的识别系统来查找骨架，该系统无需设置，因为机器学习模型已被指导识别骨架。要进行配置，用户只需站在传感器前，确保至少头部和上半身对 Kinect 传感器可见；无需为用户采取特定姿势或校准动作即可进行跟踪。当您从传感器前经过（当然，在正确距离处）时，NUI 库将发现您的骨架并引发包含有关骨架有用数据的事件。在坐姿模式下，如前所述，您可能需要稍微移动，以便传感器能将您与背景家具区分开来。

As was also mentioned previously, one or two people can be actively tracked by the sensor at the same time. Kinect will produce passive tracking for up to four additional people in the sensor field of view if there are more than two individuals standing in front of the sensor. When passive tracking is activated, only the skeleton position is computed. Passively tracked skeletons don't have a list of joints.

如前所述，传感器可以同时主动跟踪一两个人。如果传感器视野内有超过两个人站立，Kinect 将为最多四个额外的人生成被动跟踪。当激活被动跟踪时，仅计算骨架位置。被动跟踪的骨架没有关节列表。

To activate skeleton tracking in your application, call the following code:

```
var kinectSensor = KinectSensor.KinectSensors[0];
kinectSensor.SkeletonStream.Enable();
```

> 注意 在近距离模式下，必须使用以下代码激活骨架跟踪系统：
> var kinectSensor = KinectSensor.KinectSensors[0];
> kinectSensor.SkeletonStream.EnableTrackingInNearRange = true;

## Getting skeleton data

## 获取骨架数据

As with depth and color streams, you can retrieve skeleton data using an event or by polling. An application must choose one model or the other; it cannot use both models simultaneously.

与深度和颜色流一样，可以使用事件或轮询来检索骨架数据。应用程序必须选择其中一种模式；不能同时使用两种模式。

```
var skeletonData = kinectSensor.SkeletonStream.OpenNextFrame(500);
```

Following is the code for the event approach:

以下是事件方法的代码：

```
kinectSensor.SkeletonFrameReady += kinectSensor_SkeletonFrameReady;
void kinectSensor_SkeletonFrameReady(object sender, SkeletonFrameReadyEventArgs e)
{
}
```

This code will be called every time a depth frame is ready (at 30 FPS).

每当深度帧准备就绪时（每秒 30 帧），都会调用此代码。

## Browsing skeletons

## 浏览骨架

Using the SkeletonFrameReadyEventArgs or the OpenNextFrame method, you can get a SkeletonFrame object that contains all the available skeletons.

使用 SkeletonFrameReadyEventArgs 或 OpenNextFrame 方法，可以获取包含所有可用骨架的 SkeletonFrame 对象。

To extract them, you need a method that you will reuse many times. To do this, you can create a new helper class called Tools where you can define all of your helpers:

要提取它们，需要一个可多次重用的方法。为此，可以创建一个名为 Tools 的新帮助器类，在其中定义所有帮助器：

```
using System;
using System.Collections.Generic;
using System.Linq;
using Microsoft.Kinect;

namespace Kinect.Toolbox
{
    public static class Tools
    {
        public static Skeleton[] GetSkeletons(this SkeletonFrame frame)
        {
            if (frame == null)
                return null;

            var skeletons = new Skeleton[frame.SkeletonArrayLength];
            frame.CopySkeletonDataTo(skeletons);
            return skeletons;
        }
    }
}
```

And then you can use the following code to access the skeletons and browse each of their joints:

然后可以使用以下代码来访问骨架并浏览每个关节：

```
void kinectSensor_SkeletonFrameReady(object sender, SkeletonFrameReadyEventArgs e)
{
    SkeletonFrame frame = e.OpenSkeletonFrame();
    if (frame == null)
        return;

    Skeleton[] skeletons = frame.GetSkeletons();

    if (skeletons.All(s => s.TrackingState == SkeletonTrackingState.NotTracked))
        return;
}
```

Each skeleton is defined by a TrackingState that indicates if the skeleton is being actively or passively tracked (that is, if it contains joints or is known only by a position).

每个骨架由 TrackingState 定义，指示骨架是被主动还是被动跟踪（即，是否包含关节或仅通过位置已知）。

The TrackingState can be one of the following values:

TrackingState 可以是以下值之一：

- NotTracked The skeleton is generated but not found in the field of view of the sensor.
- PositionOnly The skeleton is passively tracked.
- Tracked The skeleton is actively tracked.

- NotTracked 骨架已生成但未在传感器视野中找到。
- PositionOnly 骨架被被动跟踪。
- Tracked 骨架被主动跟踪。

Each tracked skeleton will have a collection Joints, which is the set of control points.

每个跟踪的骨架都将包含一个名为 Joints 的集合，即控制点集合。

Furthermore, each skeleton contains a TrackingID property. The tracking ID is guaranteed to remain consistently applied to the same person in front of the scanner for as long as he or she remains in the field of view. A specific tracking ID is guaranteed to remain at the same index in the skeleton data array for as long as the tracking ID is in use. Note that if a user leaves the scene and comes back, that user will receive a new tracking ID chosen randomly—it will not be related to the tracking ID that the same user had when he or she left the scene.

此外，每个骨架都包含一个 TrackingID 属性。跟踪 ID 保证在用户保持在视野内期间，始终一致地应用于扫描仪前的同一个人。特定的跟踪 ID 保证在使用期间始终保持在骨架数据数组的相同索引处。请注意，如果用户离开场景然后返回，该用户将获得一个随机选择的新跟踪 ID——它与该用户离开场景时拥有的跟踪 ID 无关。

Applications can also use the tracking ID to maintain the coherence of the identification of the people who are seen by the scanner.

应用程序还可以使用跟踪 ID 来保持扫描仪所见人员身份识别的一致性。

By default, skeletal tracking will select the first two recognized users in the field of view. If you prefer, you can program the application to override the default behavior by defining custom logic for selecting which users to track, such as choosing the user closest to the camera or a user who is raising his or her hand.

默认情况下，骨骼跟踪将选择视野内的前两个已识别用户。如果您愿意，可以通过定义自定义逻辑来选择要跟踪的用户（例如，选择离摄像头最近的用户或举手的用户），从而编程让应用程序覆盖默认行为。

To do so, applications can cycle through the proposed skeletons, selecting those that fit the criteria of the custom logic and then pass their tracking IDs to the skeletal tracking APIs for full tracking:

为此，应用程序可以遍历建议的骨架，选择符合自定义逻辑标准的骨架，然后将其跟踪 ID 传递给骨骼跟踪 API 以进行完整跟踪：

```
kinectSensor.SkeletonStream.AppChoosesSkeletons = true;
kinectSensor.SkeletonStream.ChooseSkeletons(1, 5);
```

When the application has control over which users to track, the skeletal tracking system will not take it back—if the user goes out of the screen, it is up to the application to select a new user to track.

当应用程序控制要跟踪的用户时，骨骼跟踪系统不会重新夺回控制权——如果用户离开屏幕，则由应用程序选择新用户进行跟踪。

Applications can also select to track only one skeleton or no skeletons at all by passing a null tracking ID to the skeletal tracking APIs.

应用程序还可以通过向骨骼跟踪 API 传递 null 跟踪 ID 来选择仅跟踪一个骨架或根本不跟踪任何骨架。

Finally, each tracked skeleton, whether passive or active, has a position value that is the center of mass of the associated person. The position is composed of a 3D coordinate (x, y, z) and a confidence level (W).

最后，每个跟踪的骨架（无论是被动还是主动）都有一个位置值，即关联人员的质心。位置由一个 3D 坐标 (x, y, z) 和一个置信度 (W) 组成。

You'll see in the coming chapters that the skeleton is the main tool for handling gestures and postures with Kinect.

在接下来的章节中，您将看到骨架是使用 Kinect 处理手势和姿势的主要工具。

# PART II

# 第二部分

## Integrate Kinect in your application

## 在应用程序中集成 Kinect

- CHAPTER 3 Displaying Kinect data .................... 27
- CHAPTER 4 Recording and playing a Kinect session ......... 49

- CHAPTER 3 显示 Kinect 数据 .................... 27
- CHAPTER 4 录制和播放 Kinect 会话 ......... 49

## Displaying Kinect data

## 显示 Kinect 数据

Because there is no physical interaction between the user and the Kinect sensor, you must be sure that the sensor is set up correctly. The most efficient way to accomplish this is to provide a visual feedback of what the sensor receives. Do not forget to add an option in your applications that lets users see this feedback because many will not yet be familiar with the Kinect interface. Even to allow users to monitor the audio, you must provide a visual control of the audio source and the audio level.

由于用户与 Kinect 传感器之间没有物理交互，必须确保传感器设置正确。实现此目的最高效的方法是提供传感器接收内容的可视反馈。不要忘记在应用程序中添加一个选项，让用户查看此反馈，因为许多人可能尚不熟悉 Kinect 界面。即使是为了允许用户监控音频，也必须提供音频源和音频电平的可视控制。

In this chapter you will learn how to display the different Kinect streams. You will also write a tool to display skeletons and to locate audio sources.

在本章中，您将学习如何显示不同的 Kinect 流。您还将编写一个工具来显示骨架并定位音频源。

All the code you produce will target Windows Presentation Foundation (WPF) 4.0 as the default developing environment. The tools will then use all the drawing features of the framework to concentrate only on Kinect-related code.

您编写的所有代码都将以 Windows Presentation Foundation (WPF) 4.0 作为默认开发环境。然后，工具将使用框架的所有绘图功能，仅专注于与 Kinect 相关的代码。

### The color display manager

### 颜色显示管理器

As you saw in Chapter 2, “Who’s there?,” Kinect is able to produce a 32-bit RGB color stream. You will now develop a small class (_ColorStreamManager_) that will be in charge of returning a _WriteableBitmap_ filled with each frame data.

如您在第 2 章“谁在那儿？”中所见，Kinect 能够生成 32 位 RGB 颜色流。您现在将开发一个名为 _ColorStreamManager_ 的小类，负责返回填充每帧数据的 _WriteableBitmap_。

This _WriteableBitmap_ will be displayed by a standard WPF image control called _kinectDisplay_:

此 _WriteableBitmap_ 将由名为 _kinectDisplay_ 的标准 WPF 图像控件显示：

```
`<Image x:Name="kinectDisplay" Source="{Binding Bitmap}"/></Image>`
```

This control is bound to a property called _Bitmap_ that will be exposed by your class.

此控件绑定到由您的类公开的名为 _Bitmap_ 的属性。

> **Note** Before you begin to add code, you must start the Kinect sensor. The rest of the code in this book assumes that you have initialized the sensor as explained in Chapter 1, “A bit of background.”

> **注意** 在开始添加代码之前，必须启动 Kinect 传感器。本书其余代码假设您已按第 1 章“一点背景”所述初始化传感器。

Before writing this class, you must introduce the _Notifier_ class that helps handle the _INotifyPropertyChanged_ interface (used to signal updates to the user interface (UI)):

在编写此类之前，必须介绍 _Notifier_ 类，它有助于处理 _INotifyPropertyChanged_ 接口（用于向用户界面 (UI) 发出更新信号）：



```
using System;
using System.ComponentModel;
using System.Linq.Expressions;

namespace Kinect.Toolbox
{
    public abstract class Notifier : INotifyPropertyChanged
    {
        public event PropertyChangedEventHandler PropertyChanged;

        protected void RaisePropertyChanged<T>(Expression<Func<T>> propertyExpression)
        {
            var memberExpression = propertyExpression.Body as MemberExpression;
            if (memberExpression == null)
                return;

            string propertyName = memberExpression.Member.Name;
            if (PropertyChanged != null)
                PropertyChanged(this, new PropertyChangedEventArgs(propertyName));
        }
    }
}
```

如你所见，这个类使用表达式来检测要发出信号的属性名称。这非常有用，因为使用这种技术，你不必传递字符串（在例如重命名属性时，很难与代码保持同步）来定义属性。

你现在可以编写 ColorStreamManager 类了：

```
using System.Windows.Media.Imaging;
using System.Windows.Media;
using Microsoft.Kinect;
using System.Windows;

public class ColorStreamManager : Notifier
{
    public WriteableBitmap Bitmap { get; private set; }

    public void Update(ColorImageFrame frame)
    {
        var pixelData = new byte[frame.PixelDataLength];
        frame.CopyPixelDataTo(pixelData);

        if (Bitmap == null)
        {
            Bitmap = new WriteableBitmap(frame.Width, frame.Height,
                96, 96, PixelFormats.Bgr32, null);
        }

        int stride = Bitmap.PixelWidth * Bitmap.Format.BitsPerPixel / 8;
        Int32Rect dirtyRect = new Int32Rect(0, 0, Bitmap.PixelWidth, Bitmap.PixelHeight);
        Bitmap.WritePixels(dirtyRect, pixelData, stride, 0);

        RaisePropertyChanged(() => Bitmap);
    }
}
```

使用 frame 对象，你可以通过 PixelDataLength 获取帧的大小，并使用它创建一个字节数组来接收帧的内容。然后可以使用 CopyPixelDataTo 将帧的内容复制到缓冲区。

该类在第一次调用 Update 时创建一个 WriteableBitmap。此位图由 Bitmap 属性返回（用作图像控件的绑定源）。请注意，位图必须是 BGR32（Windows 使用蓝/绿/红图像），x 和 y 轴上的分辨率为 96 点每英寸（DPI）。

Update 方法只是在每一帧上使用 WriteableBitmap 的 WritePixels 方法将缓冲区复制到 WriteableBitmap。

最后，Update 在 Bitmap 属性上调用 RaisePropertyChanged（来自 Notifier 类）以发出位图已更新的信号。

因此，在初始化传感器后，你可以在应用程序中添加以下代码来使用 ColorStreamManager 类：

```
var colorManager = new ColorStreamManager();
void kinectSensor_ColorFrameReady(object sender, ColorImageFrameReadyEventArgs e)
{
    using (var frame = e.OpenColorImageFrame())
    {
        if (frame == null)
            return;
        colorManager.Update(frame);
    }
}
```

最后一步是将图片的 DataContext 绑定到 colorManager 对象（例如，在 MainWindow 页面的加载事件中）：

```
kinectDisplay.DataContext = colorManager;
```

现在，每当有帧可用时，绑定到图像的 ColorStreamManager 将为其 Bitmap 属性引发 PropertyChanged 事件，作为响应，图像将被更新，如图 3-1 所示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_43_0.png)

图 3-1 使用 WPF 显示 Kinect 颜色流。

如果你打算使用 YUV 格式，有两种可用的可能性：你可以使用 ColorImageFormat.YuvResolution640x480Fps15 格式，它已经转换为 RGB32，或者你可以决定使用原始 YUV 格式（ColorImageFormat.RawYuvResolution640x480Fps15），它由每像素 16 位组成——并且更高效。

要显示此格式，你必须更新 ColorStreamManager：

```
public class ColorStreamManager : Notifier
{
    public WriteableBitmap Bitmap { get; private set; }
    int[] yuvTemp;

    static double Clamp(double value)
    {
        return Math.Max(0, Math.Min(value, 255));
    }

    static int ConvertFromYUV(byte y, byte u, byte v)
    {
        byte b = (byte)Clamp(1.164 * (y - 16) + 2.018 * (u - 128));
        byte g = (byte)Clamp(1.164 * (y - 16) - 0.813 * (v - 128) - 0.391 * (u - 128));
        byte r = (byte)Clamp(1.164 * (y - 16) + 1.596 * (v - 128));

        return (r << 16) + (g << 8) + b;
    }

    public void Update(ColorImageFrame frame)
    {
        var pixelData = new byte[frame.PixelDataLength];

        frame.CopyPixelDataTo(pixelData);

        if (Bitmap == null)
        {
            Bitmap = new WriteableBitmap(frame.Width, frame.Height,
                96, 96, PixelFormats.Bgr32, null);
        }

        int stride = Bitmap.PixelWidth * Bitmap.Format.BitsPerPixel / 8;
        Int32Rect dirtyRect = new Int32Rect(0, 0, Bitmap.PixelWidth, Bitmap.PixelHeight);

        if (frame.Format == ColorImageFormat.RawYuvResolution640x480Fps15)
        {
            if (yuvTemp == null)
            {
                yuvTemp = new int[frame.Width * frame.Height];
            }

            int current = 0;
            for (int uvyyIndex = 0; uvyyIndex < pixelData.Length; uvyyIndex += 4)
            {
                byte u = pixelData[uvyyIndex];
                byte y1 = pixelData[uvyyIndex + 1];
                byte v = pixelData[uvyyIndex + 2];
                byte y2 = pixelData[uvyyIndex + 3];

                yuvTemp[current++] = ConvertFromYUV(y1, u, v);
                yuvTemp[current++] = ConvertFromYUV(y2, u, v);
            }

            Bitmap.WritePixels(dirtyRect, yuvTemp, stride, 0);
        }
        else
        {
            Bitmap.WritePixels(dirtyRect, pixelData, stride, 0);
        }

        RaisePropertyChanged(() => Bitmap);
    }
}
```

ConvertFromYUV 方法用于将 (y, u, v) 向量转换为 RGB 整数。由于此操作可能会产生超出范围的结果，你必须使用 Clamp 方法来获取正确的值。

关于这一点需要理解的重要点是 YUV 值在流中的存储方式。YUV 流使用 32 位存储每两个像素，使用以下结构：8 位用于 Y1，8 位用于 U，8 位用于 Y2，8 位用于 V。第一个像素由 Y1UV 组成，第二个像素由 Y2UV 构建。

因此，你需要遍历所有传入的 YUV 数据以提取像素：

```
for (int uvyIndex = 0; uvyIndex < pixelData.Length; uvyIndex += 4)
{
    byte u = pixelData[uvyIndex];
    byte y1 = pixelData[uvyIndex + 1];
    byte v = pixelData[uvyIndex + 2];
    byte y2 = pixelData[uvyIndex + 3];

    yuvTemp[current++] = ConvertFromYUV(y1, u, v);
    yuvTemp[current++] = ConvertFromYUV(y2, u, v);
}
```

现在 ColorStreamManager 能够处理所有类型的流格式。

### 深度显示管理器

你需要显示的第二个流是深度流。该流由每像素 16 位组成，深度流中的每个像素使用 13 位（高位）存储深度数据，并使用 3 位（低位）来标识玩家。

深度数据值为 0 表示该位置没有可用的深度数据，因为所有对象要么离摄像头太近，要么离摄像头太远。

> 重要 当骨骼跟踪被禁用时，标识玩家的三个位被设置为 0。

> 注意 在继续之前，你必须按照第 2 章中解释的配置深度流。

与 ColorStreamManager 类类似，以下是 DepthStreamManager 类的代码：

```
using System.Windows.Media.Imaging;
using Microsoft.Kinect;
using System.Windows.Media;
using System.Windows;

public class DepthStreamManager : Notifier
{
    byte[] depthFrame32;

    public WriteableBitmap Bitmap { get; private set; }

    public void Update(DepthImageFrame frame)
    {
        var pixelData = new short[frame.PixelDataLength];
        frame.CopyPixelDataTo(pixelData);

        if (depthFrame32 == null)
        {
```



```
depthFrame32 = new byte[frame.Width * frame.Height * 4];
}
if (Bitmap == null)
{
Bitmap = new WriteableBitmap(frame.Width, frame.Height,
96, 96, PixelFormats.Bgra32, null);
}

ConvertDepthFrame(pixelData);

int stride = Bitmap.PixelWidth * Bitmap.Format.BitsPerPixel / 8;
Int32Rect dirtyRect = new Int32Rect(0, 0, Bitmap.PixelWidth, Bitmap.PixelHeight);
Bitmap.WritePixels(dirtyRect, depthFrame32, stride, 0);
RaisePropertyChanged(() => Bitmap);
}

void ConvertDepthFrame(short[] depthFrame16)
{
for (int i16 = 0, i32 = 0; i16 < depthFrame16.Length
&& i32 < depthFrame32.Length; i16 += 6, i32 += 4)
{
int user = depthFrame16[i16] & 0x07;
int realDepth = (depthFrame16[i16] >> 3);
byte intensity = (byte)(255 - (255 * realDepth / 0x1fff));

depthFrame32[i32] = 0;
depthFrame32[i32 + 1] = 0;
depthFrame32[i32 + 2] = 0;
depthFrame32[i32 + 3] = 255;

switch (user)
{
case 0: // no one
depthFrame32[i32] = (byte)(intensity / 2);
depthFrame32[i32 + 1] = (byte)(intensity / 2);
depthFrame32[i32 + 2] = (byte)(intensity / 2);
break;
case 1:
depthFrame32[i32] = intensity;
break;
case 2:
depthFrame32[i32 + 1] = intensity;
break;
case 3:
depthFrame32[i32 + 2] = intensity;
break;
case 4:
depthFrame32[i32] = intensity;
depthFrame32[i32 + 1] = intensity;
break;
case 5:
depthFrame32[i32] = intensity;
depthFrame32[i32 + 2] = intensity;
break;
case 6:
    depthFrame32[i32 + 1] = intensity;
    depthFrame32[i32 + 2] = intensity;
    break;
case 7:
    depthFrame32[i32] = intensity;
    depthFrame32[i32 + 1] = intensity;
    depthFrame32[i32 + 2] = intensity;
    break;
        }
    }
}
```

这里的主要方法是 ConvertDepthFrame，其中提取了潜在的用户 ID 和深度值（以毫米表示）：

```
int user = depthFrame16[i16] & 0x07;
int realDepth = (depthFrame16[i16] >> 3);
byte intensity = (byte)(255 - (255 * realDepth / 0x1fff));
```

如第 2 章所述，你只需使用一些位运算即可从像素中获取所需的信息。用户索引位于三个低位，因此可以使用二进制形式的 00000111 或十六进制形式的 0x07 进行简单的掩码操作来提取该值。要获取深度值，可以使用 >> 运算符将像素向右移位，从而去掉前三位。

强度是通过计算最大深度值与当前深度值之间的比率来计算的。然后使用该比率来获取 0 到 255 之间的值，因为颜色分量是用字节表示的。

方法的以下部分生成一个灰度像素（强度与深度相关），如图 3-2 所示。如果检测到用户，则使用特定颜色，如图 3-3 所示。（图 3-3 中显示的蓝色在印刷书的读者看来呈现为灰色。）

![](img/d36cd0f5d8cda00458dcd32b68eceec3_48_0.png)

图 3-2 未检测到用户时的深度流显示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_48_1.png)

图 3-3 检测到用户时的深度流显示。（在检测到用户的位置使用特定颜色，但这在印刷书的读者看来呈现为浅灰色。）

当然，DepthStreamManager 以相同的方式支持近模式和标准模式。唯一的区别是，在近模式下，深度值从 40cm 开始可用，而在标准模式下，深度值仅从 80cm 开始可用，如图 3-4 所示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_49_0.png)

图 3-4 左侧显示标准模式下超出范围的手部深度值，右侧显示近模式下在范围内的手部深度值。

要将 DepthStreamManager 类与 kinectDisplay 图像控件连接，请在 kinectSensor_DepthFrameReady 事件中使用以下代码：

```
var depthManager = new DepthStreamManager();
void kinectSensor_DepthFrameReady(object sender, DepthImageFrameReadyEventArgs e)
{
    using (var frame = e.OpenDepthImageFrame())
    {
        if (frame == null)
        return;
        depthManager.Update(frame);
    }
}
```

然后在初始化事件中添加此代码：

```
kinectDisplay.DataContext = depthManager;
```

DepthStreamManager 提供了一种极佳的方式来向用户提供可视反馈，因为他们可以通过参考可视显示中的颜色来检测 Kinect 传感器何时何地看到了他们。

### 骨架显示管理器

骨架数据由自然用户界面（NUI）API 生成，其行为与颜色和深度流相同。你需要收集已跟踪的骨架以显示每个关节。

你可以简单地在应用程序中添加一个 WPF 画布来显示最终结果，如图 3-5 所示：

```
<Canvas x:Name="skeletonCanvas" ></Canvas>
```

你需要编写一个名为 SkeletonDisplayManager 的类，它将提供一个 Draw 方法，在 skeletonCanvas 画布内创建所需的形状：

```
using System;
using System.Collections.Generic;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Shapes;
using System.Windows.Media;
using Microsoft.Kinect;

namespace Kinect.Toolbox
{
    public class SkeletonDisplayManager
    {
        readonly Canvas rootCanvas;
        readonly KinectSensor sensor;

        public SkeletonDisplayManager(KinectSensor kinectSensor, Canvas root)
        {
            rootCanvas = root;
            sensor = kinectSensor;
        }

        public void Draw(Skeleton[] skeletons)
        {
            // Implementation will be shown afterwards
        }
    }
}
```

如你所见，Draw 方法将 Skeletons 数组作为参数。要获取此数组，你可以向 Tools 类添加一个新方法：

```
public static void GetSkeletons(SkeletonFrame frame, ref Skeleton[] skeletons)
{
    if (frame == null)
        return;

    if (skeletons == null || skeletons.Length != frame.SkeletonArrayLength)
    {
        skeletons = new Skeleton[frame.SkeletonArrayLength];
    }

    frame.CopySkeletonDataTo(skeletons);
}
```

此方法与前一个方法类似，但不会每次都重新创建一个新数组，这对性能很重要。当此方法准备就绪后，你可以将以下代码添加到加载事件中：

```
Skeleton[] skeletons;
SkeletonDisplayManager skeletonManager = new SkeletonDisplayManager(kinectSensor,
skeletonCanvas);
void kinectSensor_SkeletonFrameReady(object sender, SkeletonFrameReadyEventArgs e)
{
    using (SkeletonFrame frame = e.OpenSkeletonFrame())
    {
        if (frame == null)
        {
            return;
        }

        frame.GetSkeletons(ref skeletons);
        if (skeletons.All(s => s.TrackingState == SkeletonTrackingState.NotTracked))
        {
            return;
        }
        skeletonManager.Draw(skeletons);
    }
}
```

事件参数 e 提供一个名为 OpenSkeletonFrame 的方法，该方法返回一个 SkeletonFrame 对象。此对象用于获取 Skeleton 对象数组。

然后你只需检查返回的骨架中是否有任何一个正在被跟踪。如果没有，你可以返回并等待新帧，或者可以使用 skeletonManager 对象显示检测到的骨架。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_51_0.png)

图 3-5 显示骨架数据。

因此，回到 SkeletonDisplayManager，你现在需要在 WPF 画布内绘制骨架。为此，你可以添加一个圆圈列表来指示关节位置，然后在关节之间绘制线条。

你可以轻松使用 skeleton.Joints 属性访问骨架的关节集合。要绘制帧中所有检测到且正在跟踪的骨架，只需使用以下代码遍历 Skeletons 数组：

```
public void Draw(Skeleton[] skeletons)
{
    rootCanvas.Children.Clear();
    foreach (Skeleton skeleton in skeletons)
    {
        if (skeleton.TrackingState != SkeletonTrackingState.Tracked)
            continue;
        Plot(JointType.HandLeft, skeleton.Joints);
        Trace(JointType.HandLeft, JointType.WristLeft, skeleton.Joints);
        Plot(JointType.WristLeft, skeleton.Joints);
        Trace(JointType.WristLeft, JointType.ElbowLeft, skeleton.Joints);
        Plot(JointType.ElbowLeft, skeleton.Joints);
        Trace(JointType.ElbowLeft, JointType.ShoulderLeft, skeleton.Joints);
        Plot(JointType.ShoulderLeft, skeleton.Joints);
        Trace(JointType.ShoulderLeft, JointType.ShoulderCenter, skeleton.Joints);
        Plot(JointType.ShoulderCenter, skeleton.Joints);
        Trace(JointType.ShoulderCenter, JointType.Head, skeleton.Joints);
        Plot(JointType.Head, JointType.ShoulderCenter, skeleton.Joints);
        Trace(JointType.ShoulderCenter, JointType.ShoulderRight, skeleton.Joints);
        Plot(JointType.ShoulderRight, skeleton.Joints);
        Trace(JointType.ShoulderRight, JointType.ElbowRight, skeleton.Joints);
        Plot(JointType.ElbowRight, skeleton.Joints);
        Trace(JointType.ElbowRight, JointType.WristRight, skeleton.Joints);
        Plot(JointType.WristRight, skeleton.Joints);
        Trace(JointType.WristRight, JointType.HandRight, skeleton.Joints);
        Plot(JointType.HandRight, skeleton.Joints);
        Trace(JointType.ShoulderCenter, JointType.Spine, skeleton.Joints);
        Plot(JointType.Spine, skeleton.Joints);
        Trace(JointType.Spine, JointType.HipCenter, skeleton.Joints);
        Plot(JointType.HipCenter, skeleton.Joints);
        Trace(JointType.HipCenter, JointType.HipLeft, skeleton.Joints);
        Plot(JointType.HipLeft, skeleton.Joints);
        Trace(JointType.HipLeft, JointType.KneeLeft, skeleton.Joints);
        Plot(JointType.KneeLeft, skeleton.Joints);
        Trace(JointType.KneeLeft, JointType.AnkleLeft, skeleton.Joints);
        Plot(JointType.AnkleLeft, skeleton.Joints);
        Trace(JointType.AnkleLeft, JointType.FootLeft, skeleton.Joints);
        Plot(JointType.FootLeft, skeleton.Joints);
        Trace(JointType.HipCenter, JointType.HipRight, skeleton.Joints);
        Plot(JointType.HipRight, skeleton.Joints);
        Trace(JointType.HipRight, JointType.KneeRight, skeleton.Joints);
        Plot(JointType.KneeRight, skeleton.Joints);
        Trace(JointType.KneeRight, JointType.AnkleRight, skeleton.Joints);
        Plot(JointType.AnkleRight, skeleton.Joints);
        Trace(JointType.AnkleRight, JointType.FootRight, skeleton.Joints);
        Plot(JointType.FootRight, skeleton.Joints);
    }
}
```




Trace 和 Plot 方法通过 Joints 集合查找给定的关节。Trace 方法在两个关节之间描绘一条线，然后 Plot 方法在关节所属位置绘制一个点。

在查看这些方法之前，必须向项目中添加一些更多代码。首先添加一个表示二维（2D）坐标 (x, y) 并带有相关简单运算符（+、-、* 等）的 Vector2 类：

```csharp
using System;
namespace Kinect.Toolbox
{
    [Serializable]
    public struct Vector2
    {
        public float X;
        public float Y;
        public static Vector2 Zero
        {
            get
            {
                return new Vector2(0, 0);
            }
        }
        public Vector2(float x, float y)
        {
            X = x;
            Y = y;
        }
        public float Length
        {
            get
            {
                return (float)Math.Sqrt(X * X + Y * Y);
            }
        }
        public static Vector2 operator -(Vector2 left, Vector2 right)
        {
            return new Vector2(left.X - right.X, left.Y - right.Y);
        }
        public static Vector2 operator +(Vector2 left, Vector2 right)
        {
            return new Vector2(left.X + right.X, left.Y + right.Y);
        }
        public static Vector2 operator *(Vector2 left, float value)
        {
            return new Vector2(left.X * value, left.Y * value);
        }
        public static Vector2 operator *(float value, Vector2 left)
        {
            return left * value;
        }

        public static Vector2 operator /(Vector2 left, float value)
        {
            return new Vector2(left.X / value, left.Y / value);
        }
    }
}
```

前面的代码中没有特别需要注意的地方；它是简单的 2D 数学。

第二步涉及将关节坐标从骨骼空间（以米为单位的 x, y, z）转换为屏幕空间（以像素为单位）。为此，可以向 Tools 类添加一个 Convert 方法：

```csharp
public static Vector2 Convert(KinectSensor sensor, SkeletonPoint position)
{
    float width = 0;
    float height = 0;
    float x = 0;
    float y = 0;

    if (sensor.ColorStream.IsEnabled)
    {
        var colorPoint = sensor.MapSkeletonPointToColor(position,
            sensor.ColorStream.Format);
        x = colorPoint.X;
        y = colorPoint.Y;

        switch (sensor.ColorStream.Format)
        {
            case ColorImageFormat.RawYuvResolution640x480Fps15:
            case ColorImageFormat.RgbResolution640x480Fps30:
                width = 640;
                height = 480;
                break;
            case ColorImageFormat.RgbResolution1280x960Fps12:
                width = 1280;
                height = 960;
                break;
        }
    }
    else if (sensor.DepthStream.IsEnabled)
    {
        var depthPoint = sensor.MapSkeletonPointToDepth(position,
            sensor.DepthStream.Format);
        x = depthPoint.X;
        y = depthPoint.Y;

        switch (sensor.DepthStream.Format)
        {
            case DepthImageFormat.Resolution80x60Fps30:
                width = 80;
                height = 60;
                break;
            case DepthImageFormat.Resolution320x240Fps30:
                width = 320;
                height = 240;
                break;
            case DepthImageFormat.Resolution640x480Fps30:
                width = 640;
                height = 480;
                break;
        }
    }
    else
    {
        width = 1;
        height = 1;
    }
    return new Vector2(x / width, y / height);
}
```

Convert 方法使用 Kinect for Windows SDK 映射 API 将坐标从骨骼空间转换为颜色或深度空间。如果启用了颜色流，将使用 kinectSensor.MapSkeletonPointToColor 方法映射坐标，并利用颜色流格式获取颜色空间的宽度和高度。如果禁用了颜色流，该方法以同样的方式使用深度流。

该方法获取一个坐标 (x, y) 和一个空间大小 (width, height)。利用这些信息，它返回一个带有绝对坐标（相对于单位空间的坐标）的新 Vector2 类。

然后，必须向 SkeletonDisplayManager 类添加一个私有方法，以确定画布内关节的坐标：

```csharp
void GetCoordinates(JointType jointType, IEnumerable<Joint> joints, out float x, out float y)
{
    var joint = joints.First(j => j.JointType == jointType);
    Vector2 vector2 = Convert(kinectSensor, joint.Position);
    x = (float)(vector2.X * rootCanvas.ActualWidth);
    y = (float)(vector2.Y * rootCanvas.ActualHeight);
}
```

有了绝对坐标，就可以轻松推导出关节在画布空间中的坐标。

最后，在前面方法的帮助下，Plot 和 Trace 方法定义如下：

```csharp
void Plot(JointType centerID, IEnumerable<Joint> joints)
{
    float centerX;
    float centerY;

    GetCoordinates(centerID, joints, out centerX, out centerY);

    const double diameter = 8;

    Ellipse ellipse = new Ellipse
    {
        Width = diameter,
        Height = diameter,
        HorizontalAlignment = HorizontalAlignment.Left,
        VerticalAlignment = VerticalAlignment.Top,
        StrokeThickness = 4.0,
        Stroke = new SolidColorBrush(Colors.Green),
        StrokeLineJoin = PenLineJoin.Round
    };

    Canvas.SetLeft(ellipse, centerX - ellipse.Width / 2);
    Canvas.SetTop(ellipse, centerY - ellipse.Height / 2);

    rootCanvas.Children.Add(ellipse);
}
```

```csharp
void Trace(JointType sourceID, JointType destinationID, JointCollection joints)
{
    float sourceX;
    float sourceY;

    GetCoordinates(sourceID, joints, out sourceX, out sourceY);

    float destinationX;
    float destinationY;

    GetCoordinates(destinationID, joints, out destinationX, out destinationY);

    Line line = new Line
    {
        X1 = sourceX,
        Y1 = sourceY,
        X2 = destinationX,
        Y2 = destinationY,
        HorizontalAlignment = HorizontalAlignment.Left,
        VerticalAlignment = VerticalAlignment.Top,
        StrokeThickness = 4.0,
        Stroke = new SolidColorBrush(Colors.Green),
        StrokeLineJoin = PenLineJoin.Round
    };

    rootCanvas.Children.Add(line);
}
```

这里需要记住的主要一点是，WPF 形状（Line 或 Ellipse）被创建用于表示骨骼的各个部分。创建形状后，将其添加到画布中。

注意 WPF 形状在每次渲染时都会重新创建。为了优化显示，最好保留形状并根据需要将其移动到骨骼上，但这是一个更复杂的过程，超出了本书的范围。

骨骼中唯一特定的关节是头部，因为将其绘制得比其他关节更大以表示骨骼的头部是合理的。为此，定义了一个新的 Plot 方法：

```csharp
void Plot(JointType centerID, JointType baseID, JointCollection joints)
{
    float centerX;
    float centerY;

    GetCoordinates(centerID, joints, out centerX, out centerY);

    float baseX;
    float baseY;

    GetCoordinates(baseID, joints, out baseX, out baseY);

    double diameter = Math.Abs(baseY - centerY);

    Ellipse ellipse = new Ellipse
    {
        Width = diameter,
        Height = diameter,
        HorizontalAlignment = HorizontalAlignment.Left,
        VerticalAlignment = VerticalAlignment.Top,
        StrokeThickness = 4.0,
        Stroke = new SolidColorBrush(Colors.Green),
        StrokeLineJoin = PenLineJoin.Round
    };

    Canvas.SetLeft(ellipse, centerX - ellipse.Width / 2);
    Canvas.SetTop(ellipse, centerY - ellipse.Height / 2);

    rootCanvas.Children.Add(ellipse);
}
```

在这种情况下，椭圆的直径是使用头部与肩部中心之间的距离定义的。

最后，还可以向 Draw 方法添加一个新参数以支持坐姿模式。在这种情况下，不得绘制下半身关节：

```csharp
public void Draw(Skeleton[] skeletons, bool seated)
{
    rootCanvas.Children.Clear();
    foreach (Skeleton skeleton in skeletons)
    {
        if (skeleton.TrackingState != SkeletonTrackingState.Tracked)
            continue;

        Plot(JointType.HandLeft, skeleton.Joints);
        Trace(JointType.HandLeft, JointType.WristLeft, skeleton.Joints);
        Plot(JointType.WristLeft, skeleton.Joints);
        Trace(JointType.WristLeft, JointType.ElbowLeft, skeleton.Joints);
        Plot(JointType.ElbowLeft, skeleton.Joints);
        Trace(JointType.ElbowLeft, JointType.ShoulderLeft, skeleton.Joints);
        Plot(JointType.ShoulderLeft, skeleton.Joints);
        Trace(JointType.ShoulderLeft, JointType.ShoulderCenter, skeleton.Joints);
        Plot(JointType.ShoulderCenter, skeleton.Joints);

        Trace(JointType.ShoulderCenter, JointType.Head, skeleton.Joints);

        Plot(JointType.Head, JointType.ShoulderCenter, skeleton.Joints);

        Trace(JointType.ShoulderCenter, JointType.ShoulderRight, skeleton.Joints);
        Plot(JointType.ShoulderRight, skeleton.Joints);
        Trace(JointType.ShoulderRight, JointType.ElbowRight, skeleton.Joints);
        Plot(JointType.ElbowRight, skeleton.Joints);
        Trace(JointType.ElbowRight, JointType.WristRight, skeleton.Joints);
        Plot(JointType.WristRight, skeleton.Joints);
        Trace(JointType.WristRight, JointType.HandRight, skeleton.Joints);
        Plot(JointType.HandRight, skeleton.Joints);

        if (IsSeated)
        {
            Trace(JointType.ShoulderCenter, JointType.Spine, skeleton.Joints);
            Plot(JointType.Spine, skeleton.Joints);
            Trace(JointType.Spine, JointType.HipCenter, skeleton.Joints);
            Plot(JointType.HipCenter, skeleton.Joints);

            Trace(JointType.HipCenter, JointType.HipLeft, skeleton.Joints);
            Plot(JointType.HipLeft, skeleton.Joints);
            Trace(JointType.HipLeft, JointType.KneeLeft, skeleton.Joints);
            Plot(JointType.KneeLeft, skeleton.Joints);
            Trace(JointType.KneeLeft, JointType.AnkleLeft, skeleton.Joints);
            Plot(JointType.AnkleLeft, skeleton.Joints);
            Trace(JointType.AnkleLeft, JointType.FootLeft, skeleton.Joints);
            Plot(JointType.FootLeft, skeleton.Joints);

            Trace(JointType.HipCenter, JointType.HipRight, skeleton.Joints);
            Plot(JointType.HipRight, skeleton.Joints);
            Trace(JointType.HipRight, JointType.KneeRight, skeleton.Joints);
            Plot(JointType.KneeRight, skeleton.Joints);
            Trace(JointType.KneeRight, JointType.AnkleRight, skeleton.Joints);
            Plot(JointType.AnkleRight, skeleton.Joints);
            Trace(JointType.AnkleRight, JointType.FootRight, skeleton.Joints);
            Plot(JointType.FootRight, skeleton.Joints);
        }
    }
}
```




### 音频显示管理器

音频流提供了 Kinect 应用程序用户可能想了解的两个重要信息。第一个是声源角度，即相机坐标系中音频源当前位置的角度（以弧度为单位）。

第二个是麦克风阵列产生的波束角度。利用特定音频源的声音到达阵列中每个麦克风的时间略有不同这一事实，波束成形允许应用程序确定音频源的方向，并将麦克风阵列用作可指向的定向麦克风。

波束角度可以作为视觉反馈非常重要，用于指示正在使用哪个音频源（例如语音识别），如图 3-6 所示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_59_0.png)

此视觉反馈是传感器的虚拟表示，在图 3-6 中，中心右侧的橙色区域（在印刷书中显示为灰色）指示波束的方向。（对于印刷书的读者，图 3-6 在中心附近为橙色，并在波束两侧渐变为黑色。）

要重现相同的控件，可以添加带有以下 XAML 声明的页面：

```xml
<Rectangle x:Name="audioBeamAngle" Height="20" Width="300" Margin="5">
    <Rectangle.Fill>
        <LinearGradientBrush StartPoint="0,0" EndPoint="1,0">
            <GradientStop Offset="0" Color="Black"/>
            <GradientStop Offset="0" Color="Black"/>
            <GradientStop Offset="{Binding BeamAngle}" Color="Orange"/>
            <GradientStop Offset="1" Color="Black"/>
        </LinearGradientBrush>
    </Rectangle.Fill>
</Rectangle>
```

可以看到，矩形被从黑色到橙色再到黑色的 LinearGradientBrush 填充。橙色 GradientStop 的位置可以绑定到类公开的 BeamAngle 属性。

绑定代码本身非常明显：

```csharp
var kinectSensor = KinectSensor.KinectSensors[0];
var audioManager = new AudioStreamManager(kinectSensor.AudioSource);
audioBeamAngle.DataContext = audioManager;
```

因此，你需要创建一个公开 BeamAngle 属性的 AudioStreamManager 类。该类继承自本章前面创建的 Notifier 类，并实现 IDisposable。

```csharp
using Microsoft.Kinect;
public class AudioStreamManager : Notifier, IDisposable
{
    readonly AudioStreamSource audioSource;
    public AudioStreamManager(KinectAudioSource source)
    {
        audioSource = source;
        audioSource.BeamAngleChanged += audioSource_BeamAngleChanged;
    }
    void audioSource_BeamAngleChanged(object sender, BeamAngleChangedEventArgs e)
    {
        RaisePropertyChanged(() => BeamAngle);
    }
    public double BeamAngle
    {
        get
        {
            return (audioSource.BeamAngle - KinectAudioSource.MinBeamAngle) /
            (KinectAudioSource.MaxBeamAngle - KinectAudioSource.MinBeamAngle);
        }
    }
    public void Dispose()
    {
        audioSource.BeamAngleChanged -= audioSource_BeamAngleChanged;
    }
}
```

关于这段代码没有特别需要注意的地方，只需提及 BeamAngle 的计算返回 [0, 1] 范围内的值，进而用于设置橙色 GradientStop 的偏移量。

现在，你可以显示 Kinect 传感器生成的各种数据流，为应用程序用户提供可靠的视觉反馈。

## 录制和播放 Kinect 会话

使用 Kinect for Windows 开发应用程序时，你可能会花大量时间站起来测试所编写的代码。此外，你还需要重播一些测试用例来验证算法。因此，一个能够重播完整 Kinect 会话（包含彩色、深度和骨骼数据）的工具是必不可少的。

在本章中，你将编写这样的工具。你还将添加一个语音控制器，使你在调试会话期间能够完全自主，因为它让你仅凭语音就能控制录制器和播放器。

### Kinect Studio

但在回到代码之前，让我们先谈谈 Kinect Studio。

从 SDK 1.5 开始，Microsoft 推出了 Kinect for Windows SDK 的配套工具：Kinect for Windows Toolkit。除了其他新功能外，该工具包中有一个名为 Kinect Studio 的新应用程序。Kinect Studio 是一个允许你录制和播放 Kinect 数据以辅助开发的工具。你可以录制用户片段，然后在以后重播这些片段，用于开发和测试目的。

Kinect Studio 必须与你自己的应用程序配合使用。也就是说，你需要先启动应用程序，然后启动 Kinect Studio，最后启动片段播放才能使用 Kinect Studio 的功能。

> **更多信息** 你可以在 http://msdn.microsoft.com/en-us/library/hh855395 上找到与 Kinect Studio 相关的文档。

你可能会问自己，为什么要编写代码来做同样的事情，就像你在本章中将要做的那样。然而，即使有了这个新工具，你也会发现本章介绍的代码出于几个原因很有用。

首先，创建这段代码是学习过程的一部分，将帮助你提高对 Kinect for Windows SDK 的理解。此外，你会发现有时你无法安装 Kinect for Windows SDK（例如在最终用户机器上），但你仍然需要录制或重播片段以进行调试。最后，你可能希望将本章中的代码用于文档目的，通过在应用程序中集成预录制会话的重播系统来帮助用户了解如何使用你的应用程序。

### 录制 Kinect 数据

要录制 Kinect 数据，你需要创建一个名为 KinectRecorder 的类，它处理所有三种数据（彩色、深度和骨骼）。该类可以记录 Kinect 数据结构，然后准确地重播它们。

KinectRecorder 类使用单个文件输出，包含所有所需数据（每个源的数据交织在一起形成一个单一文件）。

KinectRecorder 类聚合了三个类（每种数据一个）：

- ColorRecorder
- DepthRecorder
- SkeletonRecorder

每个子录制器将其自身数据追加到主流中，并包含一个用于标识的小标头，如图 4-1 所示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_63_0.png)

图 4-1 Kinect 会话记录文件的结构。

标头只是一个整数，表示以下值之一：

```csharp
[FlagsAttribute]
public enum KinectRecordOptions
{
    Color = 1,
    Depth = 2,
    Skeletons = 4
}
```

你必须将此枚举包含在项目中，以便可以使用本章中创建的代码。

本章稍后你将看到数据如何由特定类（KinectReplay）解码。

> **重要** 请注意参考时间的必要性。每个录制器都必须保留一个参考时间变量，并将其添加到保存的流中，以允许播放器以相同的频率重现数据。

### 录制彩色流

要录制的第一个流是彩色流，为此，你只需指定要写入的字节流，以及一些格式信息：

```csharp
using System;
using System.IO;
using Microsoft.Kinect;

class ColorRecorder
{
    DateTime referenceTime;
    readonly BinaryWriter writer;

    internal ColorRecorder(BinaryWriter writer)
    {
        this.writer = writer;
        referenceTime = DateTime.Now;
    }

    public void Record(ColorImageFrame frame)
    {
        // Header
        writer.Write((int)KinectRecordOptions.Color);

        // Data
        TimeSpan timeSpan = DateTime.Now.Subtract(referenceTime);
        referenceTime = DateTime.Now;
        writer.Write((long)timeSpan.TotalMilliseconds);
        writer.Write(frame.BytesPerPixel);
        writer.Write((int)frame.Format);
        writer.Write(frame.Height);
        writer.Write(frame.Width);

        writer.Write(frame.FrameNumber);

        // Bytes
        writer.Write(frame.PixelDataLength);
        byte[] bytes = new byte[frame.PixelDataLength];
        frame.CopyPixelDataTo(bytes);
        writer.Write(bytes);
    }
}
```





你保存特定信息（例如宽度、高度、格式等），并使用帧的 CopyPixelDataTo 方法获取一个可以写入流的字节数组。

### 记录深度流

与颜色流一样，记录深度流只需记录一个字节数组：

```
using System;
using System.IO;
using Microsoft.Kinect;

class DepthRecorder
{
    DateTime referenceTime;
    readonly BinaryWriter writer;

    internal DepthRecorder(BinaryWriter writer)
    {
        this.writer = writer;
        referenceTime = DateTime.Now;
    }

    public void Record(DepthImageFrame frame)
    {
        // Header
        writer.Write((int)KinectRecordOptions.Depth);

        // Data
        TimeSpan timeSpan = DateTime.Now.Subtract(referenceTime);
        referenceTime = DateTime.Now;
        writer.Write((long)timeSpan.TotalMilliseconds);
        writer.Write(frame.BytesPerPixel);
        writer.Write((int)frame.Format);
        writer.Write(frame.Width);
        writer.Write(frame.Height);

        writer.Write(frame.FrameNumber);

        // Bytes
        short[] shorts = new short[frame.PixelDataLength];
        frame.CopyPixelDataTo(shorts);
        writer.Write(shorts.Length);
        foreach (short s in shorts)
        {
            writer.Write(s);
        }
    }
}
```

记录颜色流与记录深度流的主要区别在于，深度帧的 CopyPixelDataTo 使用 short 数组，因此你必须遍历数组的所有索引以分别保存它们。

### 记录骨架帧

记录骨架帧稍微复杂一些，因为必须序列化结构化数据。确实，以特定速率（如果一切正常，则为每秒 30 次），Kinect 传感器会生成一个由以下内容组成的 SkeletonFrame：

- 帧编号
- 地板裁剪平面（由 4 个浮点数的元组组成），用于定义矢量的 x、y、z 和 w 坐标，该矢量在内部用于裁剪地板以下区域
- Skeleton 对象数组

幸运的是，Skeleton 类标记为 [Serializable]，因此你只需在调用骨架数组序列化之前写入一些附加信息即可。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_66_0.png)

注意 以下代码继续使用前几章中开发的 Tools 类。

```
using System;
using System.IO;
using Microsoft.Kinect;
using System.Runtime.Serialization.Formatters.Binary;

class SkeletonRecorder
{
    DateTime referenceTime;
    readonly BinaryWriter writer;

    internal SkeletonRecorder(BinaryWriter writer)
    {
        this.writer = writer;
        referenceTime = DateTime.Now;
    }

    public void Record(SkeletonFrame frame)
    {
        // Header
        writer.Write((int)KinectRecordOptions.Skeletons);

        // Data
        TimeSpan timeSpan = DateTime.Now.Subtract(referenceTime);
        referenceTime = DateTime.Now;
        writer.Write((long)timeSpan.TotalMilliseconds);
        writer.Write(frame.FloorClipPlane.Item1);
        writer.Write(frame.FloorClipPlane.Item2);
        writer.Write(frame.FloorClipPlane.Item3);
        writer.Write(frame.FloorClipPlane.Item4);
        writer.Write(frame.FrameNumber);

        // Skeletons
        Skeleton[] skeletons = frame.GetSkeletons();

        BinaryFormatter formatter = new BinaryFormatter();
        formatter.Serialize(writer.BaseStream, skeletons);
    }
}
```

你使用以下过程保存每个帧：

- 写入标头 (KinectRecordOptions.Skeletons)。
- 计算当前时间与参考时间之间的增量并写入。
- 写入地板裁剪平面。
- 写入帧编号。
- 序列化骨架数组。

## 综合起来

KinectRecorder 类汇总了所有记录类，为开发者提供一个统一的入口点。它包含每个记录类的引用，以及一个流和一个 BinaryWriter。

```
Stream recordStream;
readonly BinaryWriter writer;

// Recorders
readonly ColorRecorder colorRecorder;
readonly DepthRecorder depthRecorder;
readonly SkeletonRecorder skeletonRecorder;

public KinectRecordOptions Options { get; set; }
```

根据指定的选项，构造函数实例化子类并创建流：

```
// Constructor
public KinectRecorder(KinectRecordOptions options, Stream stream)
{
    Options = options;

    recordStream = stream;
    writer = new BinaryWriter(recordStream);

    writer.Write((int)Options);

    if ((Options & KinectRecordOptions.Color) != 0)
    {
        colorRecorder = new ColorRecorder(writer);
    }
    if ((Options & KinectRecordOptions.Depth) != 0)
    {
        depthRecorder = new DepthRecorder(writer);
    }
    if ((Options & KinectRecordOptions.Skeletons) != 0)
    {
        skeletonRecorder = new SkeletonRecorder(writer);
    }
}
```

最后，它提供三个方法来记录特定帧（颜色、深度和骨架）：

```
public void Record(SkeletonFrame frame)
{
    if (writer == null)
        throw new Exception("This recorder is stopped");

    if (skeletonRecorder == null)
        throw new Exception("Skeleton recording is not activated on this KinectRecorder");

    skeletonRecorder.Record(frame);
}
```

```
public void Record(ColorImageFrame frame)
{
    if (writer == null)
        throw new Exception("This recorder is stopped");

    if (colorRecorder == null)
        throw new Exception("Color recording is not activated on this KinectRecorder");

    colorRecorder.Record(frame);
}
```

```
public void Record(DepthImageFrame frame)
{
    if (writer == null)
        throw new Exception("This recorder is stopped");

    if (depthRecorder == null)
        throw new Exception("Depth recording is not activated on this KinectRecorder");

    depthRecorder.Record(frame);
}
```

最终类代码如下：

```
using System;
using System.IO;
using Microsoft.Kinect;

public class KinectRecorder
{
    Stream recordStream;
    readonly BinaryWriter writer;

    // Recorders
    readonly ColorRecorder colorRecorder;
    readonly DepthRecorder depthRecorder;
    readonly SkeletonRecorder skeletonRecorder;

    public KinectRecordOptions Options { get; set; }

    // Ctr
    public KinectRecorder(KinectRecordOptions options, Stream stream)
    {
        Options = options;
        recordStream = stream;
        writer = new BinaryWriter(recordStream);
        writer.Write((int)Options);
        if ((Options & KinectRecordOptions.Color) != 0)
        {
            colorRecorder = new ColorRecorder(writer);
        }
        if ((Options & KinectRecordOptions.Depth) != 0)
        {
            depthRecorder = new DepthRecorder(writer);
        }
        if ((Options & KinectRecordOptions.Skeletons) != 0)
        {
            skeletonRecorder = new SkeletonRecorder(writer);
        }
    }

    public void Record(SkeletonFrame frame)
    {
        if (writer == null)
            throw new Exception("This recorder is stopped");
        if (skeletonRecorder == null)
            throw new Exception("Skeleton recording is not activated on this KinectRecorder");
        skeletonRecorder.Record(frame);
    }

    public void Record(ColorImageFrame frame)
    {
        if (writer == null)
            throw new Exception("This recorder is stopped");
        if (colorRecorder == null)
            throw new Exception("Color recording is not activated on this KinectRecorder");
        colorRecorder.Record(frame);
    }

    public void Record(DepthImageFrame frame)
    {
        if (writer == null)
            throw new Exception("This recorder is stopped");
        if (depthRecorder == null)
            throw new Exception("Depth recording is not activated on this KinectRecorder");
        depthRecorder.Record(frame);
    }

    public void Stop()
    {
        if (writer == null)
            throw new Exception("This recorder is already stopped");
        writer.Close();
        writer.Dispose();

        recordStream.Dispose();
        recordStream = null;
    }
}
```

## 重播 Kinect 数据

要重播之前保存的数据，你必须编写一个名为 KinectReplay 的类。它负责集中重播系统，以向你的应用程序提供记录的事件。重播颜色、深度或骨架帧本质上是同一件事。

帧至少必须由 FrameNumber 和 TimeStamp 定义。它还必须提供 CreateFromReader 方法以允许从流加载：

```
using System.IO;

public abstract class ReplayFrame
{
    public int FrameNumber { get; protected set; }
    public long TimeStamp { get; protected set; }

    internal abstract void CreateFromReader(BinaryReader reader);
}
```

重播系统基于一个任务（来自任务并行库 [TPL]）来处理后续帧之间的时间。该任务会导致系统休眠给定时间，之后任务会引发一个事件，供 KinectReplayer 用于指示有新帧可用。它提供一个 AddFrame 内部方法，以允许 KinectReplay 类使用保存的帧填充它。

Stop 方法会取消任务内部使用的令牌，以便正常退出：

```
using System;
using System.Collections.Generic;
using System.IO;
using System.Threading;
using System.Threading.Tasks;

class ReplaySystem<T> where T:ReplayFrame, new()
{
    internal event Action<T> FrameReady;
    readonly List<T> frames = new List<T>();

    CancellationTokenSource cancellationTokenSource;
    public bool IsFinished
    {
        get;
```



```
private set;
}

internal void AddFrame(BinaryReader reader)
{
    T frame = new T();
    frame.CreateFromReader(reader);
    frames.Add(frame);
}

public void Start()
{
    Stop();
    IsFinished = false;

    cancellationTokenSource = new CancellationTokenSource();

    CancellationToken token = cancellationTokenSource.Token;

    Task.Factory.StartNew(() =>
    {
        foreach (T frame in frames)
        {
            Thread.Sleep(TimeSpan.FromMilliseconds(frame.TimeStamp));

            if (token.IsCancellationRequested)
                break;

            if (FrameReady != null)
                FrameReady(frame);
        }
    }, token);
    IsFinished = true;
}

public void Stop()
{
    if (cancellationTokenSource == null)
        return;

    cancellationTokenSource.Cancel();
}
}
```

前面的代码定义了一个名为 ReplaySystem<T> 的泛型类。该类使用一个泛型参数，该参数必须继承自 ReplayFrame。然后，每个流的主要工作是为 ReplaySystem<T> 提供正确的帧。

### 重放颜色流

需要记住的重要一点是，ColorImageFrame 类具有一个私有构造函数，这阻止你创建新实例。同样的约束也适用于 DepthImageFrame 和 SkeletonFrame。

因此，重放系统必须有一个名为 ReplayColorImageFrame 的伪装类，它可以从 ColorImageFrame 转换而来。现在你的所有代码都应该引用 ReplayColorImageFrame 而不是原始类，以便与实时数据和重放数据配合使用。

显然，ReplayColorImageFrame 也必须继承自 ReplayFrame：

```csharp
using System.IO;
using Microsoft.Kinect;

namespace Kinect.Toolbox.Record
{
    public class ReplayColorImageFrame : ReplayFrame
    {
        readonly ColorImageFrame internalFrame;
        long streamPosition;
        Stream stream;

        public int Width { get; private set; }
        public int Height { get; private set; }
        public ColorImageFormat Format { get; private set; }
        public int BytesPerPixel { get; private set; }
        public int PixelDataLength { get; private set; }

        public ReplayColorImageFrame(ColorImageFrame frame)
        {
            Format = frame.Format;
            BytesPerPixel = frame.BytesPerPixel;
            FrameNumber = frame.FrameNumber;
            TimeStamp = frame.TimeStamp;
            Width = frame.Width;
            Height = frame.Height;

            PixelDataLength = frame.PixelDataLength;
            internalFrame = frame;
        }

        public ReplayColorImageFrame()
        {
        }

        internal override void CreateFromReader(BinaryReader reader)
        {
            TimeStamp = reader.ReadInt64();
            BytesPerPixel = reader.ReadInt32();
            Format = (ColorImageFormat)reader.ReadInt32();
            Width = reader.ReadInt32();
            Height = reader.ReadInt32();
            FrameNumber = reader.ReadInt32();
            PixelDataLength = reader.ReadInt32();

            stream = reader.BaseStream;
            streamPosition = stream.Position;

            stream.Position += PixelDataLength;
        }

        public void CopyPixelDataTo(byte[] pixelData)
        {
            if (internalFrame != null)
            {
                internalFrame.CopyPixelDataTo(pixelData);
                return;
            }

            long savedPosition = stream.Position;
            stream.Position = streamPosition;

            stream.Read(pixelData, 0, PixelDataLength);
            stream.Position = savedPosition;
        }

        public static implicit operator ReplayColorImageFrame(ColorImageFrame frame)
        {
            return new ReplayColorImageFrame(frame);
        }
    }
}
```

如你所见，ReplayColorImageFrame 类提供了一个来自 ColorImageFrame 的隐式转换运算符。

要使用此类，你需要编写仅引用它的代码：

```csharp
void ProcessFrame(ColorImageFrame frame)
```

例如，此方法可以使用 ReplayColorImageFrame 或标准 ColorImageFrame 调用（归功于隐式转换运算符）。

这里另一个需要记住的重要元素是 CopyPixelDataTo 方法。如果 ReplayColorImageFrame 是使用 ColorImageFrame 构建的，你只需使用标准的 CopyPixelDataTo 方法。但如果帧来自流，你必须保存给定的流以及其中字节数组的位置（在内存中读取并保存缓冲区副本会很方便，但出于明显的性能和内存消耗原因，最好保留对流的引用）。

### 重放深度流

深度流的 ReplayFrame 与 ReplayColorImageFrame 类似：

```csharp
using System.IO;
using Microsoft.Kinect;

public class ReplayDepthImageFrame : ReplayFrame
{
    readonly DepthImageFrame internalFrame;
    long streamPosition;
    BinaryReader streamReader;

    public int Width { get; private set; }
    public int Height { get; private set; }
    public int BytesPerPixel { get; private set; }
    public DepthImageFormat Format { get; private set; }
    public int PixelDataLength { get; set; }

    public ReplayDepthImageFrame(DepthImageFrame frame)
    {
        Format = frame.Format;
        BytesPerPixel = frame.BytesPerPixel;
        FrameNumber = frame.FrameNumber;
        TimeStamp = frame.TimeStamp;
        Width = frame.Width;
        Height = frame.Height;

        PixelDataLength = frame.PixelDataLength;
        internalFrame = frame;
    }

    public ReplayDepthImageFrame()
    {
    }

    internal override void CreateFromReader(BinaryReader reader)
    {
        TimeStamp = reader.ReadInt64();
        BytesPerPixel = reader.ReadInt32();
        Format = (DepthImageFormat)reader.ReadInt32();
        Width = reader.ReadInt32();
        Height = reader.ReadInt32();
        FrameNumber = reader.ReadInt32();

        PixelDataLength = reader.ReadInt32();

        stream = reader.BaseStream;
        streamReader = reader;
        streamPosition = stream.Position;

        stream.Position += PixelDataLength * 2;
    }

    public void CopyPixelDataTo(short[] pixelData)
    {
        if (internalFrame != null)
        {
            internalFrame.CopyPixelDataTo(pixelData);
            return;
        }

        long savedPosition = stream.Position;
        stream.Position = streamPosition;

        for (int index = 0; index < PixelDataLength; index++)
        {
            pixelData[index] = streamReader.ReadInt16();
        }

        stream.Position = savedPosition;
    }

    public static implicit operator ReplayDepthImageFrame(DepthImageFrame frame)
    {
        return new ReplayDepthImageFrame(frame);
    }
}
```

你必须处理深度流生成的 short 数组，并且必须保留对 BinaryReader 的引用，以便在 CopyPixelDataTo 方法中读取所有 short。

除这一点外，行为与来自 DepthImageFrame 的隐式转换运算符相同。

### 重放骨架帧

ReplaySkeletonFrame 更简单。你不需要处理 CopyPixelDataTo，因此代码更短：

```csharp
using System;
using System.IO;
using Microsoft.Kinect;
using System.Runtime.Serialization.Formatters.Binary;

public class ReplaySkeletonFrame : ReplayFrame
{
    public Tuple<float, float, float, float> FloorClipPlane { get; private set; }
    public Skeleton[] Skeletons { get; private set; }

    public ReplaySkeletonFrame(SkeletonFrame frame)
    {
        FloorClipPlane = frame.FloorClipPlane;
        FrameNumber = frame.FrameNumber;
        TimeStamp = frame.TimeStamp;
        Skeletons = frame.GetSkeletons();
    }

    public ReplaySkeletonFrame()
    {
    }

    internal override void CreateFromReader(BinaryReader reader)
    {
        TimeStamp = reader.ReadInt64();
        FloorClipPlane = new Tuple<float, float, float, float>(
            reader.ReadSingle(), reader.ReadSingle(),
            reader.ReadSingle(), reader.ReadSingle());

        FrameNumber = reader.ReadInt32();

        BinaryFormatter formatter = new BinaryFormatter();
        Skeletons = (Skeleton[])formatter.Deserialize(reader.BaseStream);
    }

    public static implicit operator ReplaySkeletonFrame(SkeletonFrame frame)
    {
        return new ReplaySkeletonFrame(frame);
    }
}
```

## 将所有内容整合在一起

KinectReplay 类负责将所有这些类聚集在一个唯一的中心点中。它为用户包含三个事件：

```csharp
// Events
public event EventHandler<ReplayColorImageFrameReadyEventArgs> ColorImageFrameReady;
public event EventHandler<ReplayDepthImageFrameReadyEventArgs> DepthImageFrameReady;
public event EventHandler<ReplaySkeletonFrameReadyEventArgs> SkeletonFrameReady;
```

事件使用一些特定的事件参数，定义如下：

```csharp
using System;

namespace Kinect.Toolbox.Record
{
    public class ReplayColorImageFrameReadyEventArgs : EventArgs
    {
        public ReplayColorImageFrame ColorImageFrame { get; set; }
    }

    public class ReplayDepthImageFrameReadyEventArgs : EventArgs
    {
        public ReplayDepthImageFrame DepthImageFrame { get; set; }
    }

    public class ReplaySkeletonFrameReadyEventArgs : EventArgs
    {
        public ReplaySkeletonFrame SkeletonFrame { get; set; }
    }
}
```




当然，它还为每种流包含一个 ReplaySystem<T> 实例：

```
// Replay
ReplaySystem<ReplayColorImageFrame> colorReplay;
ReplaySystem<ReplayDepthImageFrame> depthReplay;
ReplaySystem<ReplaySkeletonFrame> skeletonReplay;
```

它还需要一个流、一个 BinaryReader 和一个同步上下文，以便在正确的上下文中引发事件：

```
BinaryReader reader;
Stream stream;
readonly SynchronizationContext synchronizationContext;
```

定义了一个 Started 自动属性来公开类状态：

```
public bool Started { get; internal set; }
```

类构造函数使用流进行初始化。首先，它确定流中可用的数据，并相应地创建关联的 ReplaySystem<T>。

最后，它浏览整个流以查找数据标头，并将帧添加到正确的 ReplaySystem<T> 中：

```
public KinectReplay(Stream stream)
{
    this.stream = stream;
    reader = new BinaryReader(stream);

    synchronizationContext = SynchronizationContext.Current;

    KinectRecordOptions options = (KinectRecordOptions) reader.ReadInt32();

    if ((options & KinectRecordOptions.Color) != 0)
    {
        colorReplay = new ReplaySystem<ReplayColorImageFrame>();
    }
    if ((options & KinectRecordOptions.Depth) != 0)
    {
        depthReplay = new ReplaySystem<ReplayDepthImageFrame>();
    }
    if ((options & KinectRecordOptions.Skeletons) != 0)
    {
        skeletonReplay = new ReplaySystem<ReplaySkeletonFrame>();
    }

    while (reader.BaseStream.Position != reader.BaseStream.Length)
    {
        KinectRecordOptions header = (KinectRecordOptions)reader.ReadInt32();
        switch (header)
        {
            case KinectRecordOptions.Color:
                colorReplay.AddFrame(reader);
                break;
            case KinectRecordOptions.Depth:
                depthReplay.AddFrame(reader);
                break;
            case KinectRecordOptions.Skeletons:
                skeletonReplay.AddFrame(reader);
                break;
        }
    }
}
```

Start 方法启动所有内部组件，并在内部事件（FrameReady）与正确的外部事件之间提供链接：

```
public void Start()
{
    if (Started)
        throw new Exception("KinectReplay already started");

    Started = true;

    if (colorReplay != null)
    {
        colorReplay.Start();
        colorReplay.FrameReady += frame => synchronizationContext.Send(state =>
        {
            if (ColorImageFrameReady != null)
                ColorImageFrameReady(this,
                new ReplayColorImageFrameReadyEventArgs { ColorImageFrame = frame });
        }, null);
    }

    if (depthReplay != null)
    {
        depthReplay.Start();
        depthReplay.FrameReady += frame => synchronizationContext.Send(state =>
        {
            if (DepthImageFrameReady != null)
                DepthImageFrameReady(this,
                new ReplayDepthImageFrameReadyEventArgs { DepthImageFrame = frame });
        }, null);
    }

    if (skeletonReplay != null)
    {
        skeletonReplay.Start();
        skeletonReplay.FrameReady += frame => synchronizationContext.Send(state =>
        {
            if (SkeletonFrameReady != null)
                SkeletonFrameReady(this,
                new ReplaySkeletonFrameReadyEventArgs { SkeletonFrame = frame });
        }, null);
    }
}
```

最终代码如下：

```
using System;
using System.IO;
using System.Threading;

public class KinectReplay : IDisposable
{
    BinaryReader reader;
    Stream stream;
    readonly SynchronizationContext synchronizationContext;

    // Events
    public event EventHandler<ReplayColorImageFrameReadyEventArgs> ColorImageFrameReady;
    public event EventHandler<ReplayDepthImageFrameReadyEventArgs> DepthImageFrameReady;
    public event EventHandler<ReplaySkeletonFrameReadyEventArgs> SkeletonFrameReady;

    // Replay
    ReplaySystem<ReplayColorImageFrame> colorReplay;
    ReplaySystem<ReplayDepthImageFrame> depthReplay;
    ReplaySystem<ReplaySkeletonFrame> skeletonReplay;

    public bool Started { get; internal set; }

    public bool IsFinished
    {
        get
        {
            if (colorReplay != null && !colorReplay.IsFinished)
                return false;

            if (depthReplay != null && !depthReplay.IsFinished)
                return false;

            if (skeletonReplay != null && !skeletonReplay.IsFinished)
                return false;

            return true;
        }
    }

    public KinectReplay(Stream stream)
    {
        this.stream = stream;
        reader = new BinaryReader(stream);

        synchronizationContext = SynchronizationContext.Current;

        KinectRecordOptions options = (KinectRecordOptions)reader.ReadInt32();

        if ((options & KinectRecordOptions.Color) != 0)
        {
            colorReplay = new ReplaySystem<ReplayColorImageFrame>();
        }
        if ((options & KinectRecordOptions.Depth) != 0)
        {
            depthReplay = new ReplaySystem<ReplayDepthImageFrame>();
        }
        if ((options & KinectRecordOptions.Skeletons) != 0)
        {
            skeletonReplay = new ReplaySystem<ReplaySkeletonFrame>();
        }

        while (reader.BaseStream.Position != reader.BaseStream.Length)
        {
            KinectRecordOptions header = (KinectRecordOptions)reader.ReadInt32();
            switch (header)
            {
                case KinectRecordOptions.Color:
                    colorReplay.AddFrame(reader);
                    break;
                case KinectRecordOptions.Depth:
                    depthReplay.AddFrame(reader);
                    break;
                case KinectRecordOptions.Skeletons:
                    skeletonReplay.AddFrame(reader);
                    break;
            }
        }
    }

    public void Start()
    {
        if (Started)
            throw new Exception("KinectReplay already started");

        Started = true;

        if (colorReplay != null)
        {
            colorReplay.Start();
            colorReplay.FrameReady += frame => synchronizationContext.Send(state =>
            {
                if (ColorImageFrameReady != null)
                    ColorImageFrameReady(this,
                    new ReplayColorImageFrameReadyEventArgs { ColorImageFrame = frame });
            }, null);
        }

        if (depthReplay != null)
        {
            depthReplay.Start();
            depthReplay.FrameReady += frame => synchronizationContext.Send(state =>
            {
                if (DepthImageFrameReady != null)
                    DepthImageFrameReady(this,
                    new ReplayDepthImageFrameReadyEventArgs { DepthImageFrame = frame });
            }, null);
        }

        if (skeletonReplay != null)
        {
            skeletonReplay.Start();
            skeletonReplay.FrameReady += frame => synchronizationContext.Send(state =>
            {
                if (SkeletonFrameReady != null)
                    SkeletonFrameReady(this,
                    new ReplaySkeletonFrameReadyEventArgs { SkeletonFrame = frame });
            }, null);
        }
    }

    public void Stop()
    {
        if (colorReplay != null)
        {
            colorReplay.Stop();
        }
        if (depthReplay != null)
        {
            depthReplay.Stop();
        }
        if (skeletonReplay != null)
        {
            skeletonReplay.Stop();
        }
        Started = false;
    }

    public void Dispose()
    {
        Stop();
        colorReplay = null;
        depthReplay = null;
        skeletonReplay = null;
        if (reader != null)
        {
            reader.Dispose();
            reader = null;
        }
        if (stream != null)
        {
            stream.Dispose();
            stream = null;
        }
    }
}
```

有了这个类，你现在可以重放之前录制的 Kinect 会话，并将其与现有代码集成。例如，如果你有一个接受 ColorImageFrame 作为参数的 ProcessFrame 方法，只需将参数类型更改为 ReplayColorImageFrame，无需任何其他更改，你的方法就可以接受实时数据（使用 ColorImageFrame，它将被隐式转换为 ReplayColorImageFrame）和离线数据（使用 ReplayColorImageFrame）；

```
private void LaunchReplay()
{
    OpenFileDialog openFileDialog =
        new OpenFileDialog { Title = "Select filename", Filter = "Replay files|*.replay" };

    if (openFileDialog.ShowDialog() == true)
    {
        Stream recordStream = File.OpenRead(openFileDialog.FileName);
        replay = new KinectReplay(recordStream);
        replay.ColorImageFrameReady += replay_ColorImageFrameReady;
        replay.Start();
    }
}
```

此方法引用 replay_ColorImageFrameReady 事件：

```
void replay_ColorImageFrameReady(object sender, ReplayColorImageFrameReadyEventArgs e)
{
    ProcessFrame(e.ColorImageFrame);
}
```

处理帧必须从以下内容更改：

```
void ProcessFrame(ColorImageFrame frame)
{
    -
}
```

更改为：

```
void ProcessFrame(ReplayColorImageFrame frame)
{
    -
}
```

深度帧和骨骼帧的处理过程也是同样的方式。

## 使用语音控制录制系统

你现在有一个用于开发和调试 Kinect for Windows 应用程序的实用记录/重放系统。但是，当你想要创建新记录时，你需要另一个人准备好点击以启动和停止记录（因为你正站在传感器前面）。

这时 Kinect 的麦克风阵列就特别有用了。借助 Microsoft Speech API，你将编写一个语音命令系统，为你启动和结束记录系统。

VoiceCommander 类围绕 Kinect 传感器的 AudioSource 构建。该源与 Microsoft.Speech（随 Kinect for Windows SDK 安装）完全兼容。事实上，它可以提供一个由 SpeechRecognitionEngine 类用于检测单词的流。




要做到这一点，你必须先获取音频源对象，并在系统中所有已安装的识别器中查找语音识别器（搜索名称中包含 "Kinect" 的识别器）：

```
KinectAudioSource source = kinectSensor.AudioSource;

Func<RecognizerInfo, bool> matchingFunc = r =>
{
    string value;
    r.AdditionalInfo.TryGetValue("Kinect", out value);
    return "True".Equals(value, StringComparison.InvariantCultureIgnoreCase) &&
        "en-US".Equals(r.Culture.Name, StringComparison.InvariantCultureIgnoreCase);
};
var recognizerInfo = SpeechRecognitionEngine.InstalledRecognizers().Where(matchingFunc).
    FirstOrDefault();
if (recognizerInfo == null)
    return;
```

找到语音识别器后，你可以创建 SpeechRecognitionEngine 对象并开始构建语法（即可识别的单词和句子列表）。

```
speechRecognitionEngine = new SpeechRecognitionEngine(recognizerInfo.Id);

var gb = new GrammarBuilder { Culture = recognizerInfo.Culture };
var choices = new[] { "record", "stop" };
gb.Append(choices);

var grammar = new Grammar(gb);

speechRecognitionEngine.LoadGrammar(grammar);
```

然后可以按如下方式配置音频流：

```
source.AutomaticGainControl.Enabled = false;
source.BeamAngleMode = BeamAngleMode.Adaptive;
```

通过这些代码行，你禁用自动增益控制，并将 Kinect 麦克风阵列设置为自适应模式。你可以更改和调整这些值以适应自己的环境。

有了 SpeechRecognitionEngine 对象、配置好的流和你的语法，你只需启动流，然后等待系统检测到置信度较高的单词即可：

```
using (Stream sourceStream = source.Start())
{
    speechRecognitionEngine.SetInputToAudioStream(sourceStream,
        new SpeechAudioFormatInfo(EncodingFormat.Pcm, 16000, 16, 1, 32000, 2, null));

    while (isRunning)
    {
        RecognitionResult result = speechRecognitionEngine.Recognize();
        if (result != null && OrderDetected != null && result.Confidence > 0.7)
            OrderDetected(result.Text);
    }
}
```

前面代码中的置信度被任意设置为 0.7（70%），但你可以定义自己的级别：

```
if (result != null && OrderDetected != null && result.Confidence > 0.7)
```

最终代码如下：

```
using System;
using System.IO;
using System.Linq;
using System.Threading;
using Microsoft.Kinect;
using Microsoft.Speech.AudioFormat;
using Microsoft.Speech.Recognition;
public class VoiceCommander
{
    Thread workingThread;
    readonly Choices choices;
    bool isRunning;
    SpeechRecognitionEngine speechRecognitionEngine;
    private KinectSensor kinectSensor;
    public event Action<string> OrderDetected;
    public VoiceCommander(params string[] orders)
    {
        choices = new Choices();
        choices.Add(orders);
    }
    public void Start(KinectSensor sensor)
    {
        if (isRunning)
            throw new Exception("VoiceCommander is already running");
        isRunning = true;
        kinectSensor = sensor;
        workingThread = new Thread(Record) {IsBackground = true};
        workingThread.Start();
    }
    void Record()
    {
        KinectAudioSource source = kinectSensor.AudioSource;
        Func<RecognizerInfo, bool> matchingFunc = r =>
        {
            string value;
            r.AdditionalInfo.TryGetValue("Kinect", out value);
            return
            "True".Equals(value, StringComparison.InvariantCultureIgnoreCase) &&
            "en-US".Equals(r.Culture.Name, StringComparison.InvariantCultureIgnoreCase);
        };
        var recognizerInfo =
            SpeechRecognitionEngine.InstalledRecognizers().Where(matchingFunc).FirstOrDefault();
        if (recognizerInfo == null)
            return;

        speechRecognitionEngine = new SpeechRecognitionEngine(recognizerInfo.Id);
        var gb = new GrammarBuilder { Culture = recognizerInfo.Culture };
        gb.Append(choices);
        var grammar = new Grammar(gb);
        speechRecognitionEngine.LoadGrammar(grammar);

        source.AutomaticGainControl.Enabled = false;
        source.BeamAngleMode = BeamAngleMode.Adaptive;

        using (Stream sourceStream = source.Start())
        {
            speechRecognitionEngine.SetInputToAudioStream(sourceStream,
                new SpeechAudioFormatInfo(EncodingFormat.Pcm, 16000, 16, 1, 32000, 2, null));

            while (isRunning)
            {
                RecognitionResult result = speechRecognitionEngine.Recognize();
                if (result != null && OrderDetected != null && result.Confidence > 0.7)
                    OrderDetected(result.Text);
            }
        }
    }

    public void Stop()
    {
        isRunning = false;

        if (speechRecognitionEngine != null)
        {
            speechRecognitionEngine.Dispose();
        }
    }
}
```

请注意，代码创建的线程不会阻塞调用者。

使用这个类非常简单，因为你只需实例化它并处理检测到单词时引发的事件即可：

```
VoiceCommander voiceCommander = new VoiceCommander("record", "stop");
voiceCommander.OrderDetected += voiceCommander_OrderDetected;
```

现在你已准备好开始开发 Kinect for Windows 应用程序。你甚至可以为代码编写单元测试，因为借助记录/重放系统，Kinect 数据不仅仅是实时的。

# PART III

## 姿态和手势

| 章节 | 标题 | 页码 |
|------|------|------|
| 第 5 章 | 捕获上下文 | 75 |
| 第 6 章 | 算法手势和姿态 | 89 |
| 第 7 章 | 模板手势和姿态 | 103 |
| 第 8 章 | 在应用程序中使用手势和姿态 | 127 |

## 捕获上下文

在借助骨架帧使用 Kinect 传感器开始检测手势之前，理解“讨论上下文”非常重要。

这个概念定义了所有帮助你理解一个人想要表达内容的事物。例如，当你与某人交谈时，你也在看着那个人，并且由于讨论上下文，你可以理解对方说话时做出的手势。手势只是包含语音、身体位置、面部表情等信息的集合中的一部分。

这一点——即通信既包括动作也包括文字——在尝试检测手势时至关重要。事实上，手势分为两类：期望的手势和非期望的手势。期望的手势是你自愿产生并希望系统检测到的手势。非期望的手势是系统错误检测到的手势。

捕获“讨论上下文”有助于你从系统需要的真实手势中筛选出错误手势。当然，对于系统来说，这与其说是理解某人在做什么或说什么，不如说是利用这个上下文来获取关于用户意图的一些线索。

在本章中，你将编写一组工具，帮助你确定何时手势真的是一个手势。

### 骨架的稳定性

第一个工具涉及确定骨架的稳定性。如果一个人在 Kinect 传感器前移动，很容易得出他还未准备好向你的应用程序下达指令的结论。但要做出确定的判断，你必须找到骨架的重心（如图 5-1 所示）。幸运的是，Kinect for Windows SDK 为每个检测到的骨架提供了此信息。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_89_0.png)

要确定一个人是否没有移动，你需要记录最后 n 个位置（n 为 30 到 60，以覆盖半秒到一秒），并检查当前位置是否与先前值的平均值偏差不大（给定特定阈值）。

位置使用名为 Vector3 的简单结构体存储：

```
using System;
using Microsoft.Kinect;

namespace Kinect.Toolbox
{
    [Serializable]
    public struct Vector3
    {
        public float X;
        public float Y;
        public float Z;

        public static Vector3 Zero
        {
            get
            {
                return new Vector3(0, 0, 0);
            }
        }

        public Vector3(float x, float y, float z)
        {
            X = x;
            Y = y;
```





```
Z = z;
}

public float Length
{
    get
    {
        return (float)Math.Sqrt(X * X + Y * Y + Z * Z);
    }
}

public static Vector3 operator -(Vector3 left, Vector3 right)
{
    return new Vector3(left.X - right.X, left.Y - right.Y, left.Z - right.Z);
}

public static Vector3 operator +(Vector3 left, Vector3 right)
{
    return new Vector3(left.X + right.X, left.Y + right.Y, left.Z + right.Z);
}

public static Vector3 operator *(Vector3 left, float value)
{
    return new Vector3(left.X * value, left.Y * value, left.Z * value);
}

public static Vector3 operator *(float value, Vector3 left)
{
    return left * value;
}

public static Vector3 operator /(Vector3 left, float value)
{
    return new Vector3(left.X / value, left.Y / value, left.Z / value);
}

public static Vector3 ToVector3(SkeletonPoint vector)
{
    return new Vector3(vector.X, vector.Y, vector.Z);
}
}
}
```

你现在需要提供一个带有记录位置列表的类和一个用于添加新位置的公共方法：

```
using System.Collections.Generic;
using System.Diagnostics;

namespace Kinect.Toolbox
{
    public class ContextTracker
    {
        readonly Dictionary<int, List<Vector3>> positions =
            new Dictionary<int, List<Vector3>>();
        readonly int windowSize;

        public float Threshold { get; set; }

        public ContextTracker(int windowSize = 40, float threshold = 0.05F)
        {
            this.windowSize = windowSize;
            Threshold = threshold;
        }

        public void Add(Vector3 position, int trackingID)
        {
            if (!positions.ContainsKey(trackingID))
                positions.Add(trackingID, new List<Vector3>());

            positions[trackingID].Add(position);

            if (positions[trackingID].Count > windowSize)
                positions[trackingID].RemoveAt(0);
        }
    }
}
```

值得注意的是，Add 方法需要一个位置和一个 trackingID。trackingID 由骨骼提供（通过 Skeleton.TrackingId 属性），可用于为它们提供唯一标识。

然后你需要添加一个方法来检查稳定性：

```
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;

namespace Kinect.Toolbox
{
    public class ContextTracker
    {
        readonly Dictionary<int, List<Vector3>> positions =
            new Dictionary<int, List<Vector3>>();
        readonly int windowSize;

        public float Threshold { get; set; }

        public ContextTracker(int windowSize = 40, float threshold = 0.05F)
        {
            this.windowSize = windowSize;
            Threshold = threshold;
        }

        public void Add(Vector3 position, int trackingID)
        {
            if (!positions.ContainsKey(trackingID))
                positions.Add(trackingID, new List<Vector3>());

            positions[trackingID].Add(position);

            if (positions[trackingID].Count > windowSize)
                positions[trackingID].RemoveAt(0);
        }

        public bool IsStable(int trackingID)
        {
            List<Vector3> currentPositions = positions[trackingID];
            if (currentPositions.Count != windowSize)
                return false;

            Vector3 current = currentPositions[currentPositions.Count - 1];
            Vector3 average = Vector3.Zero;
            for (int index = 0; index < currentPositions.Count - 2; index++)
                average += currentPositions[index];

            average /= currentPositions.Count - 1;

            if ((average - current).Length > Threshold)
                return false;

            return true;
        }
    }
}
```

如果重心对你来说不理想（因为你有兴趣追踪身体的特定部位），你应该添加另一个方法来记录特定关节的位置：

```
public void Add(Skeleton skeleton, JointType jointType)
{
    var trackingID = skeleton.TrackingId;
    var position = Vector3.ToVector3
    (skeleton.Joints.Where(j => j.JointType == jointType).First().Position);

    Add(position, trackingID);
}
```

目前，你只需在尝试检测手势之前检查当前骨骼是否“稳定”。

## 骨骼的位移速度

判断 Kinect 传感器前的人是否在做对系统有用的手势的另一种方法是检查骨骼的位移速度。对人体来说，完全静止可能不自然，而完美的静止很难实现。保持*相对*静止更容易，因此你可以检查骨骼的速度而不是其位置。

要计算速度，你需要一个位置和一个时间，因此必须添加以下类（*ContextPoint*）来存储这些值：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Kinect.Toolbox
{
    public class ContextPoint
    {
        public DateTime Time
        {
            get;
            set;
        }

        public Vector3 Position
        {
            get;
            set;
        }
    }
}
```

你还需要更新 Add 方法，以记录当前时间以及当前位置：

```
public void Add(Vector3 position, int trackingID)
{
    if (!points.ContainsKey(trackingID))
    {
        points.Add(trackingID, new List<ContextPoint>());
    }

    points[trackingID].Add(new ContextPoint() { Position = position, Time = DateTime.Now });

    if (points[trackingID].Count > windowSize)
    {
        points[trackingID].RemoveAt(0);
    }
}
```

你还必须更新 IsStable 方法以支持 ContextPoint 类：

```
public bool IsStable(int trackingID)
{
    List<ContextPoint> currentPoints = points[trackingID];
    if (currentPoints.Count != windowSize)
        return false;

    Vector3 current = currentPoints[currentPoints.Count - 1].Position;
    Vector3 average = Vector3.Zero;

    for (int index = 0; index < currentPoints.Count - 2; index++)
    {
        average += currentPoints[index].Position;
    }
    average /= currentPoints.Count - 1;
    if ((average - current).Length > Threshold)
        return false;
    return true;
}
```

现在你拥有了使用速度确定骨骼稳定性所需的一切，你可以检查当前（或平均）速度是否低于给定阈值，如图 5-2 所示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_94_0.png)

图 5-2 基于运动重心速度检测骨骼的稳定性。

这里的代码相当简单：

```
public bool IsStableRelativeToCurrentSpeed(int trackingID)
{
    List<ContextPoint> currentPoints = points[trackingID];
    if (currentPoints.Count < 2)
        return false;

    Vector3 previousPosition = currentPoints[currentPoints.Count - 2].Position;
    Vector3 currentPosition = currentPoints[currentPoints.Count - 1].Position;
    DateTime previousTime = currentPoints[currentPoints.Count - 2].Time;
    DateTime currentTime = currentPoints[currentPoints.Count - 1].Time;
    var currentSpeed = (currentPosition - previousPosition).Length /
        ((currentTime - previousTime).TotalMilliseconds);
    if (currentSpeed > Threshold)
        return false;
    return true;
}

public bool IsStableRelativeToAverageSpeed(int trackingID)
{
    List<ContextPoint> currentPoints = points[trackingID];
    if (currentPoints.Count <= windowSize)
        return false;
    Vector3 startPosition = currentPoints[0].Position;
    Vector3 currentPosition = currentPoints[currentPoints.Count - 1].Position;
    DateTime startTime = currentPoints[0].Time;
    DateTime currentTime = currentPoints[currentPoints.Count - 1].Time;
    var currentSpeed = (currentPosition - startPosition).Length /
        ((currentTime - startTime).TotalMilliseconds);
    if (currentSpeed > Threshold)
        return false;
    return true;
}
```

如果你想根据当前速度检查骨骼的稳定性，可以使用 IsStableRelativeToCurrentSpeed，如果你想根据平均速度检查，可以使用 IsStableRelativeToAverageSpeed。

## 骨骼的全局方向

在开始捕捉有用手势之前，你还需要一个最终工具。你必须确定用户的方向——骨骼的朝向很重要，因为只有当用户位于传感器前方、专注于传感器并面向传感器时，才应检测手势。

要检测该方向，你可以确定骨骼的两个肩膀是否在相同距离（给定阈值）处离开传感器，如图 5-3 所示。





![](img/d36cd0f5d8cda00458dcd32b68eceec3_96_0.png)

### 图 5-3 判断用户注意力是否集中在 Kinect 传感器上。

在这种情况下，你需要检查肩膀的位置，并比较每个肩膀到传感器的距离（仅限 Z 轴；你不希望考虑用户在 X 轴和 Y 轴上的偏移）：

```
public bool IsShouldersTowardsSensor(Skeleton skeleton)
{
    var leftShoulderPosition = Vector3.ToVector3(skeleton.Joints.Where(j => j.JointType == JointType.ShoulderLeft).First().Position);
    var rightShoulderPosition = Vector3.ToVector3(skeleton.Joints.Where(j => j.JointType == JointType.ShoulderRight).First().Position);

    var leftDistance = leftShoulderPosition.Z;
    var rightDistance = rightShoulderPosition.Z;

    if (Math.Abs(leftDistance - rightDistance) > Threshold)
        return false;

    return true;
}
```

## ContextTracker 工具完整代码

ContextTracker 工具的完整代码如下：

```
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using Microsoft.Kinect;

using System;

namespace Kinect.Toolbox
{
    public class ContextTracker
    {
        readonly Dictionary<int, List<ContextPoint>> points =
            new Dictionary<int, List<ContextPoint>>();
        readonly int windowSize;

        public float Threshold { get; set; }

        public ContextTracker(int windowSize = 40, float threshold = 0.05F)
        {
            this.windowSize = windowSize;
            Threshold = threshold;
        }

        public void Add(Vector3 position, int trackingID)
        {
            if (!points.ContainsKey(trackingID))
            {
                points.Add(trackingID, new List<ContextPoint>());
            }

            points[trackingID].Add(new ContextPoint()
            { Position = position, Time = DateTime.Now });
            if (points[trackingID].Count > windowSize)
            {
                points[trackingID].RemoveAt(0);
            }
        }

        public void Add(Skeleton skeleton, JointType jointType)
        {
            var trackingID = skeleton.TrackingId;
            var position = Vector3.ToVector3(skeleton.Joints.Where(j => j.JointType ==
                jointType).First().Position);
            Add(position, trackingID);
        }

        public bool IsStable(int trackingID)
        {
            List<ContextPoint> currentPoints = points[trackingID];
            if (currentPoints.Count != windowSize)
                return false;

            Vector3 current = currentPoints[currentPoints.Count - 1].Position;
            Vector3 average = Vector3.Zero;

            for (int index = 0; index < currentPoints.Count - 2; index++)
            {
                average += currentPoints[index].Position;
            }
            average /= currentPoints.Count - 1;

            if ((average - current).Length > Threshold)
                return false;

            return true;
        }

        public bool IsStableRelativeToCurrentSpeed(int trackingID)
        {
            List<ContextPoint> currentPoints = points[trackingID];
            if (currentPoints.Count < 2)
                return false;

            Vector3 previousPosition = currentPoints[currentPoints.Count - 2].Position;
            Vector3 currentPosition = currentPoints[currentPoints.Count - 1].Position;

            DateTime previousTime = currentPoints[currentPoints.Count - 2].Time;
            DateTime currentTime = currentPoints[currentPoints.Count - 1].Time;

            var currentSpeed = (currentPosition - previousPosition).Length /
                ((currentTime - previousTime).TotalMilliseconds);

            if (currentSpeed > Threshold)
                return false;

            return true;
        }

        public bool IsStableRelativeToAverageSpeed(int trackingID)
        {
            List<ContextPoint> currentPoints = points[trackingID];
            if (currentPoints.Count != windowSize)
                return false;

            Vector3 startPosition = currentPoints[0].Position;
            Vector3 currentPosition = currentPoints[currentPoints.Count - 1].Position;

            DateTime startTime = currentPoints[0].Time;
            DateTime currentTime = currentPoints[currentPoints.Count - 1].Time;

            var currentSpeed = (currentPosition - startPosition).Length /
                ((currentTime - startTime).TotalMilliseconds);

            if (currentSpeed > Threshold)
                return false;

            return true;
        }

        public bool IsShouldersTowardsSensor(Skeleton skeleton)
        {
            var leftShoulderPosition = Vector3.ToVector3(skeleton.Joints.Where(j => j.JointType
            == JointType.ShoulderLeft).First().Position);
            var rightShoulderPosition = Vector3.ToVector3(skeleton.Joints.Where(j => j.JointType
            == JointType.ShoulderRight).First().Position);

            var leftDistance = leftShoulderPosition.Z;
            var rightDistance = rightShoulderPosition.Z;

            if (Math.Abs(leftDistance - rightDistance) > Threshold)
                return false;

            return true;
        }
    }
}
```

ContextTracker 工具将帮助你通过考虑用户动作的“讨论上下文”，成功检测由 Kinect 传感器捕获的手势。

## 检测骨骼眼睛的位置

适用于 Windows 的 Kinect SDK 1.5 引入了一种新工具：Kinect 工具包。使用此工具包，你现在可以检测构成骨骼面部的点。你可以在用户的面部上识别一百多个不同的点，然后可以使用这些点创建一个三维（3D）网格，如图 5-4 所示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_99_0.png)

### 图 5-4 在用户面部上绘制 3D 网格。

这些信息为你提供了一个强大的工具，你可以使用它来检测用户是否当前正在查看传感器，方法是确定用户眼睛相对于传感器的位置。要确定用户是否在查看传感器，你需要计算每只眼睛到传感器的距离差。如果该差值低于定义的 epsilon，则用户实际上正在查看传感器（类似于你如何确定用户的两个肩膀到传感器的距离相同）。

你现在可以创建一个名为 EyeTracker 的新类，该类将提供一个 IsLookingAtSensor 布尔属性。

注意 要在 Kinect 工具包中使用面部跟踪系统，你必须添加对 Microsoft.Kinect.Toolkit.FaceTracking 项目或程序集（随适用于 Windows 的 Kinect SDK 1.5 提供）的引用，并且必须将名为 FaceTrackerLib.dll 的本机动态链接库 (DLL) 添加到 bin 文件夹中。此 DLL 也由 SDK 提供，可以通过激活“复制到输出目录”选项将其添加到项目中。

EyeTracker 类的代码如下：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using Microsoft.Kinect;
using Microsoft.Kinect.Toolkit.FaceTracking;

namespace Kinect.Toolbox
{
    public class EyeTracker : IDisposable
    {
        FaceTracker faceTracker;
        KinectSensor sensor;
        byte[] colors;
        short[] depths;
        float epsilon;

        public bool? IsLookingToSensor
        {
            get;
            private set;
        }

        public EyeTracker(KinectSensor sensor, float epsilon = 0.02f)
        {
            faceTracker = new FaceTracker(sensor);
            this.sensor = sensor;
            this.epsilon = epsilon;
        }

        public void Track(Skeleton skeleton)
        {
            // Colors
            if (colors == null)
            {
                colors = new byte[sensor.ColorStream.FramePixelDataLength];
            }

            var colorFrame = sensor.ColorStream.OpenNextFrame(0);
            if (colorFrame == null)
            {
                IsLookingToSensor = null;
                return;
            }

            colorFrame.CopyPixelDataTo(colors);

            // Depths
            if (depths == null)
            {
                depths = new short[sensor.DepthStream.FramePixelDataLength];
            }

            var depthFrame = sensor.DepthStream.OpenNextFrame(0);
            if (depthFrame == null)
            {
                IsLookingToSensor = null;
                return;
            }
            depthFrame.CopyPixelDataTo(depths);

            // Track
            var frame = faceTracker.Track(sensor.ColorStream.Format, colors, sensor.DepthStream.Format, depths, skeleton);

            if (frame == null)
            {
                IsLookingToSensor = null;
                return;
            }
            var shape = frame.Get3DShape();

            var leftEyeZ = shape[FeaturePoint.AboveMidupperLeftEyelid].Z;
            var rightEyeZ = shape[FeaturePoint.AboveMidupperRightEyelid].Z;

            IsLookingToSensor = Math.Abs(leftEyeZ - rightEyeZ) < epsilon;
        }

        public void Dispose()
        {
            faceTracker.Dispose();
        }
    }
}
```

如你所见，面部跟踪器需要颜色和深度流值才能创建面部形状。构建形状后，你可以获取特定特征点（例如眼睑）的位置。

此解决方案相当准确（你总是直接看着你感兴趣的中心），但它也是一个高度耗费 CPU 的过程，这可能导致用户界面冻结，因此请谨慎使用。





## 算法手势和姿势

Kinect 是与计算机通信的绝佳工具。实现这种通信最明显的方法之一是使用手势。手势是身体某部分随时间产生的运动，例如当你将手从右向左移动以模拟滑动时。

姿势与手势类似，但它涉及整个身体——姿势是你身体各部分在特定时刻的相对位置。

Kinect 传感器使用姿势和手势向计算机发送指令（例如，特定的姿势可以启动一个操作，而手势可以操作用户界面或 UI）。

在本章中，你将学习如何使用算法方法检测姿势和手势。第 7 章“模板化手势和姿势”将演示如何使用不同的技术来检测更复杂的手势和姿势。第 8 章“在应用程序中使用手势和姿势”将展示如何在真实应用程序中使用手势和姿势。

### 使用算法定义手势

对于手势，关键在于运动。检测手势可以定义为检测给定运动的过程。

此解决方案可应用于检测线性运动，例如从左到右的手部滑动，如图 6-1 所示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_102_0.png)

图 6-1 手势可以简单到从左到右的手部滑动。

将手势作为输入来捕获的总体原理很简单：你需要捕获关节的最后 n 个位置，并对它们应用算法以检测潜在手势。

### 创建手势检测的基类

首先，你必须为手势检测类创建一个抽象基类。该类提供常见服务，例如：

- 捕获跟踪的关节位置
- 绘制捕获的位置以供调试，如图 6-2 所示
- 提供用于信号检测到手势的事件
- 提供一种机制来防止检测“重叠”的手势（两个手势之间有最小延迟）

![](img/d36cd0f5d8cda00458dcd32b68eceec3_103_0.png)

要存储关节位置，你必须创建以下类：

```
using System;
using System.Windows.Shapes;

namespace Kinect.Toolbox
{
    public class Entry
    {
        public DateTime Time { get; set; }
        public Vector3 Position { get; set; }
        public Ellipse DisplayEllipse { get; set; }
    }
}
```

此类包含关节的位置以及捕获时间和用于绘制它的椭圆。

手势检测的基类以以下声明开始：

```csharp
using System;
using System.Collections.Generic;
using System.Windows;
using System.Windows.Media;
using System.Windows.Shapes;
using System.Windows.Controls;
using Microsoft.Kinect;

namespace Kinect.Toolbox
{
    public abstract class GestureDetector
    {
        public int MinimalPeriodBetweenGestures { get; set; }
        readonly List<Entry> entries = new List<Entry>();
        public event Action<string> OnGestureDetected;
        DateTime lastGestureDate = DateTime.Now;
        readonly int windowSize; // Number of recorded positions

        // For drawing
        public Canvas DisplayCanvas
        {
            get;
            set;
        }

        public Color DisplayColor
        {
            get;
            set;
        }

        protected GestureDetector(int windowSize = 20)
        {
            this.windowSize = windowSize;
            MinimalPeriodBetweenGestures = 0;
            DisplayColor = Colors.Red;
        }
    }
}
```

此类包含捕获条目列表 (Entries)、用于定义两个手势之间最小延迟的属性 (MinimalPeriodBetweenGestures) 以及用于信号检测到手势的事件 (OnGestureDetected)。

如果要调试手势，可以使用 DisplayCanvas 和 DisplayColor 属性在 XAML 画布上绘制当前捕获的位置（如图 6-2 所示）。

完整类还提供添加条目的方法：

```csharp
public virtual void Add(SkeletonPoint position, KinectSensor sensor)
{
    const int WindowSize = 20;
    Entry newEntry = new Entry(Position = position.ToVector3(), Time = DateTime.Now);
    Entries.Add(newEntry); // The Entries list will be defined later as List<Entry>

    // Drawing
    if (DisplayCanvas != null)
    {
        newEntry.DisplayEllipse = new Ellipse
        {
            Width = 4,
            Height = 4,
            HorizontalAlignment = HorizontalAlignment.Left,
            VerticalAlignment = VerticalAlignment.Top,
            StrokeThickness = 2.0,
            Stroke = new SolidColorBrush(DisplayColor),
            StrokeLineJoin = PenLineJoin.Round
        };

        Vector2 vector2 = Tools.Convert(sensor, position);
        float x = (float)(vector2.X * DisplayCanvas.ActualWidth);
        float y = (float)(vector2.Y * DisplayCanvas.ActualHeight);

        Canvas.SetLeft(newEntry.DisplayEllipse, x - newEntry.DisplayEllipse.Width / 2);
        Canvas.SetTop(newEntry.DisplayEllipse, y - newEntry.DisplayEllipse.Height / 2);

        DisplayCanvas.Children.Add(newEntry.DisplayEllipse);
    }

    // Remove too old positions
    if (Entries.Count > WindowSize)
    {
        Entry entryToRemove = Entries[0];

        if (DisplayCanvas != null)
        {
            DisplayCanvas.Children.Remove(entryToRemove.DisplayEllipse);
        }

        Entries.Remove(entryToRemove);
    }

    // Look for gestures
    LookForGesture();
}
```

```csharp
protected abstract void LookForGesture();
```

此方法添加新条目，可能显示关联的椭圆，检查记录的条目数量不是太大，最后调用一个抽象方法（必须由子类提供）来查找手势。

还需要最后一个方法：

```csharp
protected void RaiseGestureDetected(string gesture)
{
    // Gesture too close to the previous one?
    if (DateTime.Now.Subtract(lastGestureDate).TotalMilliseconds > MinimalPeriodBetweenGestures)
    {
        if (OnGestureDetected != null)
        OnGestureDetected(gesture);
    }
    lastGestureDate = DateTime.Now;
}

Entries.ForEach(e =>
{
    if (DisplayCanvas != null)
    DisplayCanvas.Children.Remove(e.DisplayEllipse);
});
Entries.Clear();
```

如果之前检测到的手势与当前手势不太接近，此方法将引发事件。

完整类定义如下：

```csharp
using System;
using System.Collections.Generic;
using System.Windows;
using System.Windows.Media;
using System.Windows.Shapes;
using System.Windows.Controls;
using Microsoft.Kinect;

namespace Kinect.Toolbox
{
    public abstract class GestureDetector
    {
        public int MinimalPeriodBetweenGestures { get; set; }

        readonly List<Entry> entries = new List<Entry>();

        public event Action<string> OnGestureDetected;

        DateTime lastGestureDate = DateTime.Now;

        readonly int windowSize; // Number of recorded positions

        // For drawing
        public Canvas DisplayCanvas
        {
            get;
            set;
        }
    }
}
```

```csharp
public Color DisplayColor
{
    get;
    set;
}
```

```csharp
protected GestureDetector(int windowSize = 20)
{
    this.windowSize = windowSize;
    MinimalPeriodBetweenGestures = 0;
    DisplayColor = Colors.Red;
}
```

```csharp
protected List<Entry> Entries
{
    get { return entries; }
}
```

```csharp
public int WindowSize
{
    get { return windowSize; }
}
```

```csharp
public virtual void Add(SkeletonPoint position, KinectSensor sensor)
{
    Entry newEntry = new Entry(Position = position.ToVector3(), Time = DateTime.Now);
    Entries.Add(newEntry);

    // Drawing
    if (DisplayCanvas != null)
    {
        newEntry.DisplayEllipse = new Ellipse
        {
            Width = 4,
            Height = 4,
            HorizontalAlignment = HorizontalAlignment.Left,
            VerticalAlignment = VerticalAlignment.Top,
            StrokeThickness = 2.0,
            Stroke = new SolidColorBrush(DisplayColor),
            StrokeLineJoin = PenLineJoin.Round
        };

        Vector2 vector2 = Tools.Convert(sensor, position);

        float x = (float)(vector2.X * DisplayCanvas.ActualWidth);
        float y = (float)(vector2.Y * DisplayCanvas.ActualHeight);

        Canvas.SetLeft(newEntry.DisplayEllipse, x - newEntry.DisplayEllipse.Width / 2);
        Canvas.SetTop(newEntry.DisplayEllipse, y - newEntry.DisplayEllipse.Height / 2);

        DisplayCanvas.Children.Add(newEntry.DisplayEllipse);
    }
}
```



```csharp
// Remove too old positions
if (Entries.Count > windowSize)
{
    Entry entryToRemove = Entries[0];

    if (DisplayCanvas != null)
    {
        DisplayCanvas.Children.Remove(entryToRemove.DisplayEllipse);
    }

    Entries.Remove(entryToRemove);
}
// Look for gestures
    LookForGesture();
}

protected abstract void LookForGesture();

protected void RaiseGestureDetected(string gesture)
{
    // Too close?
    if (DateTime.Now.Subtract(lastGestureDate).TotalMilliseconds > MinimalPeriodBetweenGestures)
    {
        if (OnGestureDetected != null)
        OnGestureDetected(gesture);
    }
    lastGestureDate = DateTime.Now;
}

    Entries.ForEach(e =>
    {
        if (DisplayCanvas != null)
        DisplayCanvas.Children.Remove(e.DisplayEllipse);
    });
    Entries.Clear();
}
}
}
```

## 检测线性手势

继承自 GestureDetector 类，你可以创建一个类来扫描记录的位置，以确定所有点是否遵循给定路径。例如，要检测向右滑动，你必须执行以下操作：

- 检查所有点是否沿 x 轴向右推进。
- 检查所有点在 y 轴和 z 轴上是否与第一个点距离不过远。
- 检查第一个点和最后一个点之间是否保持良好的距离。
- 检查第一个点和最后一个点是否在给定的时间段内创建。

要检查这些约束，你可以编写以下方法：

```csharp
protected bool ScanPositions(Func<Vector3, Vector3, bool> heightFunction, Func<Vector3, Vector3, bool> directionFunction,
    Func<Vector3, Vector3, bool> lengthFunction, int minTime, int maxTime)
{
    int start = 0;

    for (int index = 1; index < Entries.Count - 1; index++)
    {
        if (!heightFunction(Entries[0].Position, Entries[index].Position) ||
            !directionFunction(Entries[index].Position, Entries[index + 1].Position))
        {
            start = index;
        }

        if (lengthFunction(Entries[index].Position, Entries[start].Position))
        {
            double totalMilliseconds =
                (Entries[index].Time - Entries[start].Time).TotalMilliseconds;
            if (totalMilliseconds >= minTime && totalMilliseconds <= maxTime)
            {
                return true;
            }
        }
    }
    return false;
}
```

此方法是检查所有约束的通用方式。使用 Func 参数，它遍历所有条目并检查它们是否都遵守 heightFunction 和 directionFunction。然后它使用 lengthFunction 检查长度，最后它将全局持续时间与 minTime 和 maxTime 定义的范围进行比较。

要对手势滑动使用此函数，你可以这样调用它：

```csharp
if (ScanPositions((p1, p2) => Math.Abs(p2.Y - p1.Y) < SwipeMaximalHeight, // Height
    (p1, p2) => p2.X - p1.X < -0.1f, // Progression to right
    (p1, p2) => Math.Abs(p2.X - p1.X) > SwipeMinimalLength, // Length
    SwipeMinimalDuration, SwipeMaximalDuration)) // Duration
{
    RaiseGestureDetected("SwipeToRight");
    return;
}
```

因此，最终的 SwipeGestureDetector 如下所示：

```csharp
using System;
using Microsoft.Kinect;

namespace Kinect.Toolbox
{
    public class SwipeGestureDetector : GestureDetector
    {
        public float SwipeMinimalLength { get; set; }
        public float SwipeMaximalHeight { get; set; }
        public int SwipeMinimalDuration { get; set; }
        public int SwipeMaximalDuration { get; set; }

        public SwipeGestureDetector(int windowSize = 20)
        : base(windowSize)
        {
            SwipeMinimalLength = 0.4f;
            SwipeMaximalHeight = 0.2f;
            SwipeMinimalDuration = 250;
            SwipeMaximalDuration = 1500;
        }

        protected bool ScanPositions(Func<Vector3, Vector3, bool> heightFunction,
            Func<Vector3, Vector3, bool> directionFunction,
            Func<Vector3, Vector3, bool> lengthFunction, int minTime, int maxTime)
        {
            int start = 0;
            for (int index = 1; index < Entries.Count - 1; index++)
            {
                if (!heightFunction(Entries[0].Position, Entries[index].Position) ||
                    !directionFunction(Entries[index].Position, Entries[index + 1].Position))
                {
                    start = index;
                }

                if (lengthFunction(Entries[index].Position, Entries[start].Position))
                {
                    double totalMilliseconds =
                        (Entries[index].Time - Entries[start].Time).TotalMilliseconds;
                    if (totalMilliseconds >= minTime && totalMilliseconds <= maxTime)
                    {
                        return true;
                    }
                }
            }

            return false;
        }

        protected override void LookForGesture()
        {
            // Swipe to right
            if (ScanPositions((p1, p2) => Math.Abs(p2.Y - p1.Y) < SwipeMaximalHeight, // Height
            (p1, p2) => p2.X - p1.X > 0.01f, // Progression to right
            (p1, p2) => Math.Abs(p2.X - p1.X) > SwipeMinimalLength, // Length
            SwipeMinimalDuration, SwipeMaximalDuration)) // Duration
            {
                RaiseGestureDetected("SwipeToRight");
                return;
            }
        }
    }
}

// Swipe to left
if (ScanPositions((p1, p2) => Math.Abs(p2.Y - p1.Y) < SwipeMaximalHeight, // Height
    (p1, p2) => p2.X - p1.X < 0.01f, // Progression to right
    (p1, p2) => Math.Abs(p2.X - p1.X) > SwipeMinimalLength, // Length
    SwipeMinimalDuration, SwipeMaximalDuration)) // Duration
{
    RaiseGestureDetected("SwipeToLeft");
    return;
}
}
}
```

## 使用算法定义姿态

要检测简单姿态，可以跟踪给定关节之间的距离、相对位置或角度。例如，要检测"hello"姿态，你需要检查一只手是否高于头部，同时确保 x 和 z 坐标彼此距离不过远。对于"hands joined"姿态，你必须检查两只手的位置是否几乎相同。

## 创建姿态检测的基类

使用与定义手势相同的概念，你可以编写一个用于检测姿态的抽象基类。此类为子类提供一组服务：

- 用于发出已检测姿态信号的事件
- 用于处理姿态稳定性的解决方案

然而，与手势不同，姿态不能立即检测，因为为了保证姿态是所需的姿态，系统必须检查姿态是否保持了定义的次数。

PostureDetector 类定义如下：

```csharp
using System;
using Microsoft.Kinect;

namespace Kinect.Toolbox
{
    public abstract class PostureDetector
    {
        public event Action<string> PostureDetected;
        readonly int accumulatorTarget;
        string previousPosture = "";
        int accumulator;
        string accumulatedPosture = "";

        public string CurrentPosture
        {
            get { return previousPosture; }
            protected set { previousPosture = value; }
        }

        protected PostureDetector(int accumulators)
        {
            accumulatorTarget = accumulators;
        }

        public abstract void TrackPostures(Skeleton skeleton);

        protected void RaisePostureDetected(string posture)
        {
            if (accumulator < accumulatorTarget)
            {
                if (accumulatedPosture != posture)
                {
                    accumulator = 0;
                    accumulatedPosture = posture;
                }
                accumulator++;
                return;
            }

            if (previousPosture == posture)
                return;

            previousPosture = posture;
            if (PostureDetected != null)
                PostureDetected(posture);
            accumulator = 0;
        }

        protected void Reset()
        {
            previousPosture = "";
            accumulator = 0;
        }
    }
}
```

accumulatorTarget 属性用于定义在向用户发出信号之前，必须检测多少次姿态。

要使用该类，用户只需使用骨架调用 TrackPostures。子类为该方法提供实现，并在找到姿态时调用 RaisePostureDetected。RaisePostureDetected 会计算给定姿态（previousPosture）被检测到的次数，并且仅在满足 accumulatorTarget 时才引发 PostureDetected 事件。

## 检测简单姿态

继承自 PostureDetector，你现在可以创建一个负责检测常见简单姿态的简单类。该类需要跟踪给定关节的位置，并相应地引发 PostureDetected。





```csharp
using System;
using Microsoft.Kinect;

namespace Kinect.Toolbox
{
    public class AlgorithmicPostureDetector : PostureDetector
    {
        public float Epsilon {get;set;}
        public float MaxRange { get; set; }

        public AlgorithmicPostureDetector() : base(10)
        {
            Epsilon = 0.1f;
            MaxRange = 0.25f;
        }

        public override void TrackPostures(Skeleton skeleton)
        {
            if (skeleton.TrackingState != SkeletonTrackingState.Tracked)
                return;

            Vector3? headPosition = null;
            Vector3? leftHandPosition = null;
            Vector3? rightHandPosition = null;

            foreach (Joint joint in skeleton.Joints)
            {
                if (joint.TrackingState != JointTrackingState.Tracked)
                    continue;

                switch (joint.JointType)
                {
                    case JointType.Head:
                        headPosition = joint.Position.ToVector3();
                        break;
                    case JointType.HandLeft:
                        leftHandPosition = joint.Position.ToVector3();
                        break;
                    case JointType.HandRight:
                        rightHandPosition = joint.Position.ToVector3();
                        break;
                }
            }

            // HandsJoined
            if (CheckHandsJoined(rightHandPosition, leftHandPosition))
            {
                RaisePostureDetected("HandsJoined");
                return;
            }

            // LeftHandOverHead
            if (CheckHandOverHead(headPosition, leftHandPosition))
            {
                RaisePostureDetected("LeftHandOverHead");
                return;
            }

            // RightHandOverHead
            if (CheckHandOverHead(headPosition, rightHandPosition))
            {
                RaisePostureDetected("RightHandOverHead");
                return;
            }

            // LeftHello
            if (CheckHello(headPosition, leftHandPosition))
            {
                RaisePostureDetected("LeftHello");
                return;
            }

            // RightHello
            if (CheckHello(headPosition, rightHandPosition))
            {
                RaisePostureDetected("RightHello");
                return;
            }

            Reset();
        }

        bool CheckHandOverHead(Vector3? headPosition, Vector3? handPosition)
        {
            if (!handPosition.HasValue || !headPosition.HasValue)
                return false;

            if (handPosition.Value.Y < headPosition.Value.Y)
                return false;

            if (Math.Abs(handPosition.Value.X - headPosition.Value.X) > MaxRange)
                return false;

            if (Math.Abs(handPosition.Value.Z - headPosition.Value.Z) > MaxRange)
                return false;

            return true;
        }

        bool CheckHello(Vector3? headPosition, Vector3? handPosition)
        {
            if (!handPosition.HasValue || !headPosition.HasValue)
                return false;

            if (Math.Abs(handPosition.Value.X - headPosition.Value.X) < MaxRange)
                return false;

            if (Math.Abs(handPosition.Value.Y - headPosition.Value.Y) > MaxRange)
                return false;

            if (Math.Abs(handPosition.Value.Z - headPosition.Value.Z) > MaxRange)
                return false;

            return true;
        }

        bool CheckHandsJoined(Vector3? leftHandPosition, Vector3? rightHandPosition)
        {
            if (!leftHandPosition.HasValue || !rightHandPosition.HasValue)
                return false;

            float distance = (leftHandPosition.Value - rightHandPosition.Value).Length;
            if (distance > Epsilon)
                return false;

            return true;
        }
    }
}
```

可以看到，该类仅跟踪手部和头部位置。（为确保起见，仅考虑已跟踪的关节）利用这些位置，会调用一组方法（CheckHandOverHead、CheckHello、CheckHandsJoined）来检测特定姿势。

### 考虑 CheckHandOverHead:

```csharp
bool CheckHandOverHead(Vector3? headPosition, Vector3? handPosition)
{
    if (!handPosition.HasValue || !headPosition.HasValue)
        return false;

    if (handPosition.Value.Y < headPosition.Value.Y)
        return false;

    if (Math.Abs(handPosition.Value.X - headPosition.Value.X) > MaxRange)
        return false;

    if (Math.Abs(handPosition.Value.Z - headPosition.Value.Z) > MaxRange)
        return false;

    return true;
}
```

你会注意到，此方法通过判断多种不同的姿势来识别“hello”手势：

- 已知头部和手部的位置
- 手部位置高于头部
- 手部在 x 轴和 z 轴上靠近头部

借助本章介绍的代码，添加新方法以算法方式检测新手势是一个简单的过程。

## 模板手势和姿势

在第 6 章“算法手势和姿势”中，你学习了如何使用算法配合 Kinect 传感器来检测手势和姿势。算法技术的主要缺点在于，并非所有手势都能轻松用约束条件来描述。在本章中，你将学习一种不同的方法，即使用模板（先前录制的图形）来识别姿势和手势。

### 模式匹配手势

在现实世界中，使用算法来描述手势可能存在局限性。例如，如果你想检测圆形手势，可能会花费数天时间却未能成功创建一个高效的算法来涵盖检测圆形运动所需的所有约束条件。有时需要一种完全不同的方法——一种具有更全局视野的方法。模式匹配是另一种检测手势的方式，甚至可以用于最复杂的动作。

模式匹配涉及使用录制的手势图形作为模板，以便将检测到的手势与之进行比较。使用此方法，手势由二维（2D）图片表示，其中每个点都是特定关节在某一时刻的位置，如图 7-1 所示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_116_0.png)

图 7-1 手势的二维表示。

使用这些二维图形，你可以开发模式匹配算法，以确定由关节产生并由 Kinect 传感器检测到的手势是否可以在常见手势的录制图形列表中找到。

### 模式匹配的主要概念

模式匹配的主要概念涉及拥有一个由手势生成的录制图像数据库。使用此数据库，你可以将当前图形（使用跟踪关节的位置绘制）与数据库中的所有录制图形（也称为模板）进行比较。模式匹配算法（将在本章后面描述）确定是否有某个模板与当前图形匹配，如果匹配，则检测到手势。

第一步是为你的模板编写数据库。为了达到最高效率，数据库必须包含大量录制的图形。从某种意义上说，你将创建一台学习机器，它可以“学习”新模板（即，它将能够存储遇到的新图形）。

机器学习是最近发展起来的一门科学研究领域，旨在创建算法，使计算机无需特定编程即可“学习”如何执行某些任务。该研究专注于开发一种方法，让计算机使用经验数据（例如来自传感器的数据或存储在数据库中的信息），并根据接收到的数据进行反应和变化。

你创建的学习机器将负责将呈现给它的手势与其所有模板进行比较，以查找匹配项。

就像 Kinect 传感器在拥有最完整数据时效率最高一样，学习机器拥有的项目越多，它在检测和识别手势方面就越出色。你需要记录许多不同人做出的许多手势，以提高模式匹配的准确性。

### 比较可比对象

在开始编写代码以创建学习机器和匹配算法之前，你必须标准化你的数据。

手势是一系列点的序列。然而，这些点的坐标与传感器的位置相关——每个点都在一个以传感器位于 (0, 0) 的坐标系中表示——因此你必须将它们统一到一个不使用传感器位置的共同参考系中。如果不这样做，你将被迫始终将传感器固定在一个定义的位置，这种情况是不可行的。

当所有图形都具有相同的参考、相同的点数和相同的边界框时，比较图形要容易得多。为此，你需要：

- 从完整的手势开始。当手势包含指定数量的点时，即被视为完整（如图 7-2 所示）。




- 使用定义的点数生成新手势（如图 7-3 所示）。
- 旋转手势，使第一个点位于 0 度（如图 7-4 所示）。
- 将手势重新缩放到 1 x 1 参考刻度（如图 7-5 所示）。
- 将手势居中到原点（如图 7-6 所示）。

> **注意** 在图 7-2 至图 7-6 中，手势记录的第一个点显示为紫色。对于印刷书籍的读者，该点在图 7-2 和图 7-3 中出现在左上象限，并在图 7-4、图 7-5 和图 7-6 中位于手势绘图与左侧水平轴相交的位置。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_118_0.png)

### 图 7-2 创建初始手势（起始点为紫色）。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_118_1.png)

### 图 7-3 将手势归一化，使其包含固定数量的点。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_118_2.png)

### 图 7-4 旋转绘图，使第一个点位于水平轴上（0 度）。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_118_3.png)

### 图 7-5 将手势重新缩放到 1 x 1 参考刻度。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_119_0.png)

### 图 7-6 将手势居中到原点。

要成功完成这些操作，您首先必须开发一种方法，将手势（由 Vector2 列表定义）归一化到特定数量的点。

现在让我们逐步完成可用代码所需的所有步骤。

首先，您需要知道手势的长度（连续点之间距离的总和）。为此，请使用以下扩展方法（有关扩展方法的更多信息，请参阅 http://msdn.microsoft.com/en-us/library/bb383977.aspx）：

```
// Get Length of path
using System;
using System.Collections.Generic;
using System.Linq;
public static float Length(this List<Vector2> points)
{
    float length = 0;

    for (int i = 1; i < points.Count; i++)
    {
        length += (points[i - 1] - points[i]).Length;
    }

    return length;
}
```

因此，归一化手势的代码如下：

```
using System;
using System.Collections.Generic;
using System.Linq;
static List<Vector2> ProjectListToDefinedCount(List<Vector2> positions, int n)
{
    List<Vector2> source = new List<Vector2>(positions);
    List<Vector2> destination = new List<Vector2>
    {
        source[0]
    };

    // define the average length of each segment
    float averageLength = positions.Length() / (n - 1);
    float currentDistance = 0;

    for (int index = 1; index < source.Count; index++)
    {
        Vector2 pt1 = source[index - 1];
        Vector2 pt2 = source[index];
        float distance = (pt1 - pt2).Length;
        // If the distance between the 2 points is greater than average length, we introduce a
        // new point
        if ((currentDistance + distance) >= averageLength)
        {
            Vector2 newPoint = pt1 +
                ((averageLength - currentDistance) / distance) * (pt2 - pt1);
            destination.Add(newPoint);
            source.Insert(index, newPoint);
            currentDistance = 0;
        }
        else
        {
            // merging points by ignoring it
            currentDistance += distance;
        }
    }
    if (destination.Count < n)
    {
        destination.Add(source[source.Count - 1]);
    }
    return destination;
}
```

该方法计算两点之间线段的平均长度，对于每个线段，如果线段太长则添加中间点，如果线段太短则删除点。

对于下一部分，您需要知道路径的中心：

```
// Get center of path
using System;
using System.Collections.Generic;
using System.Linq;
public static Vector2 Center(this List<Vector2> points)
{
    Vector2 result = points.Aggregate(Vector2.Zero, (current, point) => current + point);
    result /= points.Count;
    return result;
}
```

使用 Linq 这是一个简单的过程，不是吗？

> 更多信息 有关 Linq 的更多信息，请参阅 http://msdn.microsoft.com/en-us/library/bb397926.aspx。

要旋转归一化的手势，需要以下代码：

```
using System;
using System.Collections.Generic;
using System.Linq;

// Rotate path by given angle
public static List<Vector2> Rotate(this List<Vector2> positions, float angle)
{
    List<Vector2> result = new List<Vector2>(positions.Count);
    Vector2 c = positions.Center();

    float cos = (float)Math.Cos(angle);
    float sin = (float)Math.Sin(angle);

    foreach (Vector2 p in positions)
    {
        float dx = p.X - c.X;
        float dy = p.Y - c.Y;

        Vector2 rotatePoint = Vector2.Zero;
        rotatePoint.X = dx * cos - dy * sin + c.X;
        rotatePoint.Y = dx * sin + dy * cos + c.Y;

        result.Add(rotatePoint);
    }

    return result;
}
```

每个点都围绕中心按给定角度旋转，因此整个手势按相同角度旋转。

要确定所需的旋转角度，必须使用以下方法，该方法计算两点之间的角度：

```
using System;
using System.Collections.Generic;
using System.Linq;

// A bit of trigonometry
public static float GetAngleBetween(Vector2 start, Vector2 end)
{
    if (start.X != end.X)
    {
        return (float)Math.Atan2(end.Y - start.Y, end.X - start.X);
    }

    if (end.Y > start.Y)
        return MathHelper.PiOver2;

    return -MathHelper.PiOver2;
}
```

当手势正确旋转后，您可以将其缩放到 1 × 1 参考尺寸。为此，您需要一个中间类来表示手势的边界矩形：

```
namespace Kinect.Toolbox
{
    public struct Rectangle
    {
        public float X;
        public float Y;
        public float Width;
        public float Height;

        public Rectangle(float x, float y, float width, float height)
        {
            X = x;
            Y = y;
            Width = width;
            Height = height;
        }
    }
}
```

要从点列表计算边界矩形，请使用以下方法：

```
// Compute bounding rectangle
public static Rectangle BoundingRectangle(this List<Vector2> points)
{
    float minX = points.Min(p => p.X);
    float maxX = points.Max(p => p.X);
    float minY = points.Min(p => p.Y);
    float maxY = points.Max(p => p.Y);

    return new Rectangle(minX, minY, maxX - minX, maxY - minY);
}
```

然后使用以下代码缩放手势：

```
using System;
using System.Collections.Generic;
using System.Linq;

// Scale path to 1x1
public static void ScaleToReferenceWorld(this List<Vector2> positions)
{
    Rectangle boundingRectangle = positions.BoundingRectangle();
    for (int i = 0; i < positions.Count; i++)
    {
        Vector2 position = positions[i];
        position.X *= (1.0f / boundingRectangle.Width);
        position.Y *= (1.0f / boundingRectangle.Height);

        positions[i] = position;
    }
}
```

然后您可以最终将手势居中到原点 (0, 0)：

```
using System;
using System.Collections.Generic;
using System.Linq;

// Translate path to origin (0, 0)
public static void CenterToOrigin(this List<Vector2> positions)
{
    Vector2 center = positions.Center();
    for (int i = 0; i < positions.Count; i++)
    {
        positions[i] -= center;
    }
}
```

对于给定的手势，使用以下代码准备将手势保存到学习机中：

```
using System;
using System.Collections.Generic;
using System.Linq;
// Resample to required length then rotate to get first point at 0 radians, scale to 1x1 and
// finally center the path to (0,0)
public static List<Vector2> Pack(List<Vector2> positions, int samplesCount)
{
    List<Vector2> locals = ProjectListToDefinedCount(positions, samplesCount);
    float angle = GetAngleBetween(locals.Center(), positions[0]);
    locals = locals.Rotate(-angle);
    locals.ScaleToReferenceWorld();
    locals.CenterToOrigin();
    return locals;
}
```

## 黄金分区搜索

将手势模板保存到学习机后，手势检测的模板方法中还有另一部分需要完成——您必须有一个匹配算法。该算法用于将当前手势与学习机中保存的所有手势进行比较。您使用的算法必须快速且准确，因为您每秒需要调用它多次。

在互联网上，您会发现一个由 Curtis F. Gerald 和 Patrick O. Wheatley 创建的有趣网站，网址为 http://homepages.math.uic.edu/~jan/mcs471/。在该网站上，“求解非线性方程”下的方程 L-9 被描述为黄金分区搜索算法。（您可以在 http://homepages.math.uic.edu/~jan/mcs471/Lec9/lec9.html 找到它。）这个算法正是您需要的——它提供了一种快速且准确的方法来比较两个归一化模式。

该算法的实现如下：

```
using System;
using System.Collections.Generic;
static readonly float ReductionFactor = 0.5f * (-1 + (float)Math.Sqrt(5));
static readonly float Diagonal = (float)Math.Sqrt(2);
// a and b define the search interval [a, b] where a and b are angles
```


public static float Search(List<Vector2> current, List<Vector2> target,
    float a, float b, float epsilon)
{
    float x1 = ReductionFactor * a + (1 - ReductionFactor) * b;
    List<Vector2> rotatedList = current.Rotate(x1);
    float fx1 = rotatedList.DistanceTo(target);

    float x2 = (1 - ReductionFactor) * a + ReductionFactor * b;
    rotatedList = current.Rotate(x2);
    float fx2 = rotatedList.DistanceTo(target);

    do
    {
        if (fx1 < fx2)
        {
            b = x2;
            x2 = x1;
            fx2 = fx1;
            x1 = ReductionFactor * a + (1 - ReductionFactor) * b;
            rotatedList = current.Rotate(x1);
            fx1 = rotatedList.DistanceTo(target);
        }
        else
        {
            a = x1;
            x1 = x2;
            fx1 = fx2;
            x2 = (1 - ReductionFactor) * a + ReductionFactor * b;
            rotatedList = current.Rotate(x2);
            fx2 = rotatedList.DistanceTo(target);
        }
    } while (Math.Abs(b - a) > epsilon);

    float min = Math.Min(fx1, fx2);

    return 1.0f - 2.0f * min / Diagonal;
}

该算法比较两个模式或模板，如果没有匹配，则会稍微旋转第一个模式并重新启动比较过程。

epsilon 值用于定义算法的精度。因此，该方法返回匹配的置信度分数（介于 0 和 1 之间）。

以下是所有扩展方法和黄金分区搜索的代码：

```
using System;
using System.Collections.Generic;
using System.Linq;

namespace Kinect.Toolbox
{
    public static class GoldenSectionExtensions
    {
        // Get length of path
        public static float Length(this List<Vector2> points)
        {
            float length = 0;

            for (int i = 1; i < points.Count; i++)
            {
                length += (points[i - 1] - points[i]).Length();
            }

            return length;
        }

        // Get center of path
        public static Vector2 Center(this List<Vector2> points)
        {
            Vector2 result = points.Aggregate(Vector2.Zero,
            (current, point) => current + point);

            result /= points.Count;

            return result;
        }

        // Rotate path by given angle
        public static List<Vector2> Rotate(this List<Vector2> positions, float angle)
        {
            List<Vector2> result = new List<Vector2>(positions.Count);
            Vector2 c = positions.Center();

            float cos = (float)Math.Cos(angle);
            float sin = (float)Math.Sin(angle);

            foreach (Vector2 p in positions)
            {
                float dx = p.X - c.X;
                float dy = p.Y - c.Y;

                Vector2 rotatePoint = Vector2.Zero;
                rotatePoint.X = dx * cos - dy * sin + c.X;
                rotatePoint.Y = dx * sin + dy * cos + c.Y;

                result.Add(rotatePoint);
            }

            return result;
        }

        // Average distance between paths
        public static float DistanceTo(this List<Vector2> path1, List<Vector2> path2)
        {
            return path1.Select((t, i) => (t - path2[i]).Length()).Average();
        }

        // Compute bounding rectangle
        public static Rectangle BoundingRectangle(this List<Vector2> points)
        {
            float minX = points.Min(p => p.X);
            float maxX = points.Max(p => p.X);
            float minY = points.Min(p => p.Y);
            float maxY = points.Max(p => p.Y);
            return new Rectangle(minX, minY, maxX - minX, maxY - minY);
        }

        // Check bounding rectangle size
        public static bool IsLargeEnough(this List<Vector2> positions, float minSize)
        {
            Rectangle boundingRectangle = positions.BoundingRectangle();
            return boundingRectangle.Width > minSize && boundingRectangle.Height > minSize;
        }

        // Scale path to 1x1
        public static void ScaleToReferenceWorld(this List<Vector2> positions)
        {
            Rectangle boundingRectangle = positions.BoundingRectangle();
            for (int i = 0; i < positions.Count; i++)
            {
                Vector2 position = positions[i];
                position.X *= (1.0f / boundingRectangle.Width);
                position.Y *= (1.0f / boundingRectangle.Height);
                positions[i] = position;
            }
        }

        // Translate path to origin (0, 0)
        public static void CenterToOrigin(this List<Vector2> positions)
        {
            Vector2 center = positions.Center();
            for (int i = 0; i < positions.Count; i++)
            {
                positions[i] -= center;
            }
        }
    }
}
using System;
using System.Collections.Generic;
namespace Kinect.Toolbox.Gestures.Learning_Machine
{
    public static class GoldenSection
    {
        static readonly float ReductionFactor = 0.5f * (-1 + (float)Math.Sqrt(5));
        static readonly float Diagonal = (float)Math.Sqrt(2);

        public static float Search(List<Vector2> current, List<Vector2> target,
        float a, float b, float epsilon)
        {
            float x1 = ReductionFactor * a + (1 - ReductionFactor) * b;
            List<Vector2> rotatedList = current.Rotate(x1);
            float fx1 = rotatedList.DistanceTo(target);

            float x2 = (1 - ReductionFactor) * a + ReductionFactor * b;
            rotatedList = current.Rotate(x2);
            float fx2 = rotatedList.DistanceTo(target);

            do
            {
                if (fx1 < fx2)
                {
                    b = x2;
                    x2 = x1;
                    fx2 = fx1;
                    x1 = ReductionFactor * a + (1 - ReductionFactor) * b;
                    rotatedList = current.Rotate(x1);
                    fx1 = rotatedList.DistanceTo(target);
                }
                else
                {
                    a = x1;
                    x1 = x2;
                    fx1 = fx2;
                    x2 = (1 - ReductionFactor) * a + ReductionFactor * b;
                    rotatedList = current.Rotate(x2);
                    fx2 = rotatedList.DistanceTo(target);
                }
            }
            while (Math.Abs(b - a) > epsilon);

            float min = Math.Min(fx1, fx2);

            return 1.0f - 2.0f * min / Diagonal;
        }

        static List<Vector2> ProjectListToDefinedCount(List<Vector2> positions, int n)
        {
            List<Vector2> source = new List<Vector2>(positions);
            List<Vector2> destination = new List<Vector2>
            {
                source[0]
            };

            // define the average length of each segment
            float averageLength = positions.Length / (n - 1);
            float currentDistance = 0;

            for (int index = 1; index < source.Count; index++)
            {
                Vector2 pt1 = source[index - 1];
                Vector2 pt2 = source[index];

                float distance = (pt1 - pt2).Length();
                // if the distance between the 2 points is greater than average length, we introduce a new point
                if ((currentDistance + distance) >= averageLength)
                {
                    Vector2 newPoint = pt1 +
                    ((averageLength - currentDistance) / distance) * (pt2 - pt1);
                    destination.Add(newPoint);
                    source.Insert(index, newPoint);
                    currentDistance = 0;
                }
                else
                {
                    // merging points by ignoring it
                    currentDistance += distance;
                }
            }
            if (destination.Count < n)
            {
                destination.Add(source[source.Count - 1]);
            }
            return destination;
        }

        // A bit of trigonometry
        public static float GetAngleBetween(Vector2 start, Vector2 end)
        {
            if (start.X != end.X)
            {
                return (float)Math.Atan2(end.Y - start.Y, end.X - start.X);
            }
            if (end.Y > start.Y)
                return MathHelper.PiOver2;
            return -MathHelper.PiOver2;
        }

        // Resample to required length then rotate to get first point at 0 radians, scale to 1x1
        // and finally center the path to (0,0)
        public static List<Vector2> Pack(List<Vector2> positions, int samplesCount)
        {
            List<Vector2> locals = ProjectListToDefinedCount(positions, samplesCount);
            float angle = GetAngleBetween(locals.Center(), positions[0]);
            locals = locals.Rotate(-angle);
            locals.ScaleToReferenceWorld();
            locals.CenterToOrigin();
            return locals;
        }
    }
}
```

## 创建学习机器

你现在已经拥有一个良好的模式匹配算法和一个用于规范化手势的工具。你已准备好创建将这两个工具聚合在一起的学习机器。第一步是创建一个表示学习机器数据库的类。

### RecordedPath 类

如前所述，学习机器是一个充满录制手势模板的数据库。要表示模板，可以使用以下类：

```
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Windows;
using System.Windows.Input.Gestures.Learning_Machine; // For the GoldenSection methods
using System.Windows.Media;
using System.Windows.Media.Imaging;

namespace Kinect.Toolbox
{
    [Serializable]
    public class RecordedPath
    {
        List<Vector2> points;
        readonly int samplesCount;
        [NonSerialized]
        WriteableBitmap displayBitmap;

        public List<Vector2> Points
        {
            get { return points; }
            set { points = value; }
        }

        public WriteableBitmap DisplayBitmap
        {
            get
            {
                if (displayBitmap == null)
                {
                    displayBitmap =
                        new WriteableBitmap(200, 140, 96.0, 96.0, PixelFormats.Bgra32, null);
                }

                byte[] buffer =
                    new byte[displayBitmap.PixelWidth * displayBitmap.PixelHeight * 4];
                foreach (Vector2 point in points)
                {
                    int scaleX = (int)((point.X + 0.5F) * displayBitmap.PixelWidth);
                    int scaleY = (int)((point.Y + 0.5F) * displayBitmap.PixelHeight);
                    for (int x = scaleX - 2; x <= scaleX + 2; x++)
```


```
{
    for (int y = scaleY - 2; y <= scaleY + 2; y++)
    {
        int clipX =
        Math.Max(0, Math.Min(displayBitmap.PixelWidth - 1, x));
        int clipY =
        Math.Max(0, Math.Min(displayBitmap.PixelHeight - 1, y));
        (clipX + clipY * displayBitmap.PixelWidth) * 4;
        buffer[index] = 255;
        buffer[index + 1] = 0;
        buffer[index + 2] = 0;
        buffer[index + 3] = 255;
    }
}
displayBitmap.Lock();
int stride = displayBitmap.PixelWidth * displayBitmap.Format.BitsPerPixel /
8;
Int32Rect dirtyRect = new Int32Rect(0, 0, displayBitmap.PixelWidth,
displayBitmap.PixelHeight);
displayBitmap.WritePixels(dirtyRect, buffer, stride, 0);
displayBitmap.AddDirtyRect(dirtyRect);
displayBitmap.Unlock();
return displayBitmap;
}
}
```

```
public RecordedPath(int samplesCount)
{
    this.samplesCount = samplesCount;
    points = new List<Vector2>();
}
```

```
public void CloseAndPrepare()
{
    points = GoldenSection.Pack(points, samplesCount);
}
```

```
public bool Match(List<Vector2> positions,
    float threshold, float minimalScore, float minSize)
{
    if (positions.Count < samplesCount)
        return false;
    if (!positions.IsLargeEnough(minSize))
        return false;
    List<Vector2> locals = GoldenSection.Pack(positions, samplesCount);
    float score =
    GoldenSection.Search(locals, points, -MathHelper.PiOver4, MathHelper.PiOver4, threshold);

    Debug.WriteLine(score);

    return score > minimalScore;
}
}
}
```

RecordedPath 类提供以下信息：

- Vector2 列表（模板本身）
- 获取表示模板路径的位图的工具：DisplayBitmap
- 用于将 Vector2 列表与当前模板进行比较的 Match 方法
- 用于标准化当前模板的 CloseAndPrepare 方法（使用你的 Pack 方法）

DisplayBitmap 属性创建一个 WriteableBitmap，并为模板的每个点写入一个像素。这主要用于调试目的或向用户提供可视化反馈。

Match 方法标准化输入手势，并在内部模板与输入的标准化手势之间启动黄金分割搜索。

## 构建学习机器

既然你有了 RecordedPath 类，就可以创建学习机器了，它本质上是一个简单的 RecordedPath 列表。它必须提供一个 Match 方法，该方法调用其拥有的每个 RecordedPath 的 Match 方法：

```
using System.Collections.Generic;
using System.IO;
using System.Linq;
using System.Runtime.Serialization.Formatters.Binary;
using Kinect.Toolbox.Gestures.Learning_Machine; // for the RecordedPath class
using Microsoft.Xna.Framework;

namespace Kinect.Toolbox
{
    public class LearningMachine
    {
        readonly List<RecordedPath> paths;

        public LearningMachine(Stream kbStream)
        {
            if (kbStream == null || kbStream.Length == 0)
            {
                paths = new List<RecordedPath>();
                return;
            }

            BinaryFormatter formatter = new BinaryFormatter();
            paths = (List<RecordedPath>)formatter.Deserialize(kbStream);
        }

        public List<RecordedPath> Paths
        {
            get { return paths; }
        }

        public bool Match(List<Vector2> entries,
            float threshold, float minimalScore, float minSize)
        {
            return Paths.Any(path => path.Match(entries, threshold, minimalScore, minSize));
        }

        public void Persist(Stream kbStream)
        {
            BinaryFormatter formatter = new BinaryFormatter();
            formatter.Serialize(kbStream, Paths);
        }

        public void AddPath(RecordedPath path)
        {
            path.CloseAndPrepare();
            Paths.Add(path);
        }
    }
}
```

如你所见，学习机器还提供了一种使用 BinaryFormatter 序列化和反序列化其内容的方法。

下一步是用许多代表不同手势的模板或模式填充你创建的学习机器！

为了准确匹配，你需要为你创建的学习机器提供尽可能多的模板。

## 检测手势

使用你全新的学习机器，你可以开始编写创建 TemplatedGestureDetector 类所需的代码。

该类继承自 GestureDetector 类（就像第 6 章中的 AlgorithmicGestureDetector 一样）：

```
using System.Linq;
using System.IO;
using Microsoft.Kinect;

namespace Kinect.Toolbox
{
    public class TemplatedGestureDetector : GestureDetector
    {
        public float Epsilon { get; set; }
        public float MinimalScore { get; set; }
        public float MinimalSize { get; set; }
        readonly LearningMachine learningMachine;
        RecordedPath path;
        readonly string gestureName;

        public bool IsRecordingPath
        {
            get { return path != null; }
        }

        public LearningMachine LearningMachine
        {
            get { return learningMachine; }
        }

        public TemplatedGestureDetector(string gestureName, Stream kbStream,
            int windowSize = 60) : base(windowSize)
        {
            Epsilon = 0.05f;
            MinimalScore = 0.80f;
            MinimalSize = 0.1f;
            this.gestureName = gestureName;
            LearningMachine = new LearningMachine(kbStream);
        }

        public override void Add(SkeletonPoint position, KinectSensor sensor)
        {
            base.Add(position, sensor);

            if (path != null)
            {
                path.Points.Add(new Vector2(position.X, position.Y));
            }
        }

        protected override void LookForGesture()
        {
            if (LearningMachine.Match(Entries.Select(e =>
                new Vector2(e.Position.X, e.Position.Y)).ToList(), Epsilon, MinimalScore,
                MinimalSize))
                RaiseGestureDetected(gestureName);
        }

        public void StartRecordTemplate()
        {
            path = new RecordedPath(WindowSize);
        }

        public void EndRecordTemplate()
        {
            LearningMachine.AddPath(path);
            path = null;
        }

        public void SaveState(Stream kbStream)
        {
            LearningMachine.Persist(kbStream);
        }
    }
}
```

TemplatedGestureDetector 类通过调用其内部学习机器的 Match 方法来重写 LookForGesture 方法，并将其传递保存的关节位置列表。如果计算出的匹配分数低于指定值（这里为 80%），则会调用 RaiseGestureDetected。

显然，该类还提供了一种通过 SaveState 和构造函数对自身进行序列化和反序列化的方法。然后你可以简单地将其保存到磁盘或通过一次方法调用重新加载它。

最后，你可以先调用 StartRecordTemplate() 方法，然后向内部学习机器添加新路径。这样做后，随后对 Add 的任何调用都会保存关节位置，并将位置添加到新的记录路径中。该路径将通过调用 EndRecordTemplate() 方法关闭、打包并集成到学习机器中。

## 检测姿势

好消息——你可以重用相同的技术，将手势与记录的模板进行比较来检测姿势。你可以记录通过记录姿势创建的绘图，并将其集成到学习机器中。

图 7-7 显示了基于用户位置的姿势表示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_134_0.png)

图 7-7 检测 "T" 姿势。

然后你可以创建一个新的 `TemplatedPostureDetector` 类，它继承自 `PostureDetector` 类（就像第 6 章中的 `AlgorithmicPostureDetector` 一样）：

```
using System.IO;
using Microsoft.Kinect;

namespace Kinect.Toolbox
{
    public class TemplatedPostureDetector : PostureDetector
    {
        public float Epsilon { get; set; }
        public float MinimalScore { get; set; }
        public float MinimalSize { get; set; }
        readonly LearningMachine learningMachine;
        readonly string postureName;

        public LearningMachine LearningMachine
        {
            get { return learningMachine; }
        }

        public TemplatedPostureDetector(string postureName, Stream kbStream) : base(4)
        {
            this.postureName = postureName;
            learningMachine = new LearningMachine(kbStream);

            MinimalScore = 0.95f;
            MinimalSize = 0.1f;
            Epsilon = 0.02f;
        }

        public override void TrackPostures(Skeleton skeleton)
        {
            if (LearningMachine.Match(skeleton.Joints.Select(j =>
                new Vector2(j.Position.X, j.Position.Y)).ToList(), Epsilon, MinimalScore, MinimalSize))
                RaisePostureDetected(postureName);
        }

        public void AddTemplate(Skeleton skeleton)
        {
            RecordedPath recordedPath = new RecordedPath(skeleton.Joints.Count);
            recordedPath.Points.AddRange(skeleton.Joints.ToListOfVector2());

            LearningMachine.AddPath(recordedPath);
        }

        public void SaveState(Stream kbStream)
        {
            LearningMachine.Persist(kbStream);
        }
    }
}



这个类与 `TemplatedGestureDetector` 类非常相似。它提供了一种序列化和反序列化内容的方法，你可以轻松地向其学习机添加新模板（使用 `AddTemplate` 方法）。

姿势的检测与手势的检测类似：只需简单调用学习机的 `Match` 方法即可。

## 进一步探索组合手势

检测真正复杂手势的最后一步涉及识别组合手势。也就是说，将非常复杂的手势视为两个或多个基本手势的 `combination`。例如，通过这种方式，你可以检测到诸如手绘制圆圈然后向左滑动这样的复杂手势。

要检测这类组合手势，请将名为 `CombinedGestureDetector` 的新类添加到你的工具箱中：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Kinect.Toolbox
{
    public abstract class CombinedGestureDetector : GestureDetector
    {
        List<GestureDetector> gestureDetectors = new List<GestureDetector>();

        public double Epsilon
        {
            get;
            private set;
        }

        public int GestureDetectorsCount
        {
            get
            {
                return gestureDetectors.Count;
            }
        }

        public CombinedGestureDetector(double epsilon = 1000)
        {
            Epsilon = epsilon;
        }

        public void Add(GestureDetector gestureDetector)
        {
            gestureDetector.OnGestureDetected += gestureDetector_OnGestureDetected;
            gestureDetectors.Add(gestureDetector);
        }

        public void Remove(GestureDetector gestureDetector)
        {
            gestureDetector.OnGestureDetected -= gestureDetector_OnGestureDetected;
            gestureDetectors.Remove(gestureDetector);
        }

        void gestureDetector_OnGestureDetected(string gesture)
        {
            CheckGestures(gesture);
        }

        protected abstract void CheckGestures(string gesture);

        protected override void LookForGesture()
        {
            // Do nothing
        }
    }
}
```

该类继承自 `GestureDetector`，因此会被视为 `GestureDetector`；因此，你可以链式使用 `CombinedGestureDetector`（即可以在 `CombinedGestureDetector` 内部添加另一个 `CombinedGestureDetector`）。

大部分代码围绕这样一个原则构建：每当嵌套手势检测器检测到手势时，类就会调用抽象的 `CheckGestures` 方法，以查看组合手势是否完成。

使用这个基类，你可以添加一个名为 `ParallelCombinedGestureDetector` 的新类来并行处理多个系统（即几乎同时检测到的系统）：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Kinect.Toolbox
{
    public class ParallelCombinedGestureDetector : CombinedGestureDetector
    {
        DateTime? firstDetectedGestureTime;
        List<string> detectedGesturesName = new List<string>();

        public ParallelCombinedGestureDetector(double epsilon = 1000) : base(epsilon)
        {
        }

        protected override void CheckGestures(string gesture)
        {
            if (firstDetectedGestureTime.HasValue ||
                DateTime.Now.Subtract(firstDetectedGestureTime.Value).TotalMilliseconds >
                Epsilon || !detectedGesturesName.Contains(gesture))
            {
                firstDetectedGestureTime = DateTime.Now;
                detectedGesturesName.Clear();
            }

            detectedGesturesName.Add(gesture);
            if (detectedGesturesName.Count == GestureDetectorsCount)
            {
                RaiseGestureDetected(string.Join("&", detectedGesturesName));
                firstDetectedGestureTime = null;
            }
        }
    }
}
```

如你所见，CheckGestures 方法会检查以确保每个手势几乎同时完成（给定指定的 epsilon 值）。

同样，你可以添加一个名为 SerialCombinedGestureDetector 的新类来依次处理多个手势：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;

namespace Kinect.Toolbox
{
    public class SerialCombinedGestureDetector : CombinedGestureDetector
    {
        DateTime? previousGestureTime;
        List<string> detectedGesturesName = new List<string>();

        public SerialCombinedGestureDetector(double epsilon = 1000)
            : base(epsilon)
        {
        }

        protected override void CheckGestures(string gesture)
        {
            var currentTime = DateTime.Now;

            if ((previousGestureTime.HasValue || detectedGesturesName.Contains(gesture)) ||
                currentTime.Subtract(previousGestureTime.Value).TotalMilliseconds > Epsilon)
            {
                detectedGesturesName.Clear();
            }
            previousGestureTime = currentTime;

            detectedGesturesName.Add(gesture);
            if (detectedGesturesName.Count == GestureDetectorsCount)
            {
                RaiseGestureDetected(string.Join(",", detectedGesturesName));
                previousGestureTime = null;
            }
        }
    }
}
```

在这种情况下，每个手势必须紧随前一个手势之后完成（给定指定的 epsilon）。新手势的名称是通过将嵌套手势的名称用 ">" 符号分隔后组合而成的，因此你可以从名称中推断出手势产生的顺序。

## 在应用程序中使用手势和姿势

有了你组装的所有新工具，你现在已准备好创建一个将 Kinect 传感器用作运动感应输入设备的实际应用程序。本章的目的是帮助你将之前章节中编写的所有代码集成到一个完整的应用程序中。

## 手势查看器应用程序

你将创建的名为“手势查看器”的应用程序旨在帮助你设计和记录将在其他应用程序中使用的手势和姿势模板。图 8-1 显示了该应用程序的主用户界面（UI）。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_140_0.png)

图 8-1 使用手势查看器应用程序。

该应用程序界面包含你记录和检测新手势及姿势所需的一切。这也是学习如何将 Kinect 与 Windows Presentation Foundation (WPF) 应用程序集成的好方法。

手势查看器围绕一个显示 Kinect 数据（深度或颜色值）的画布构建。在 UI 的右侧，你可以看到用于控制应用程序的大部分命令；其他命令出现在显示区域的上方、下方和左侧。这些命令在图 8-2 中以数字标记显示，每个命令在下面的列表中有更详细的说明。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_141_0.png)

图 8-2 手势查看器应用程序中可用的命令。

- 1. 记录：当你想要开始录制新的 Kinect 会话时，请使用此按钮。录制完成后，再次单击该按钮。
- 2. 音频：使用此复选框控制带有你声音的会话录制。口头说“记录”将启动录制，说“停止”将结束录制。当你独自工作，无法同时站在传感器前录制会话和站在电脑前单击记录按钮时，此功能非常有用。
- 3. 重播：使用此按钮重播之前录制的会话。
- 4. 捕获手势：当你想要开始向手势学习机添加新模板时，请使用此按钮。手势模板完成后，再次单击该按钮。
- 5. 捕获 T：当你想要开始向姿势学习机添加新模板时，请使用此按钮。姿势模板完成后，再次单击此按钮。
- 6. 光束检测栏：使用此栏通过 Kinect SDK 的光束检测代码显示声音源。
- 7. 仰角滑块：使用此滑块控制 Kinect 传感器的仰角。
- 8. 深度/颜色按钮：使用此按钮在深度显示和颜色显示之间切换。
- 9. 已检测手势：此列表显示已检测到的手势。
- 10. 稳定性列表：此列表显示每个骨骼的稳定性状态。

有了所有这些控件，手势查看器就是一个完整的中心，允许你创建、完善和测试你的手势和姿势。

## 创建用户界面

既然你已经了解手势查看器界面的工作原理，现在就可以开始开发了！第一步是创建应用程序的用户界面。手势查看器是一个基于一对画布的单页 XAML 项目，用于显示深度和颜色值，并附带一些按钮和列表框来控制你的 Kinect 代码。只需创建一个名为 GesturesViewer 的新 WPF 项目，并将以下代码粘贴到 MainWindow 页面的 XAML 代码中：

```xml
<Window
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:d="http://schemas.microsoft.com/expression/blend/2008" xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d" x:Class="GesturesViewer.MainWindow"
    Loaded="Window_Loaded"
    Closing="Window_Closing"
    WindowState="Normal"
    Title="Gestures Viewer" Height="700" Width="1000" MinHeight="700" MinWidth="1000"
    MaxHeight="700" MaxWidth="1000">
    <Window.Resources>
    <Style TargetType="{x:Type TextBlock}">
        <Setter Property="FontFamily" Value="Segoe UI"/>
        <Setter Property="FontSize" Value="20"/>
        <Setter Property="Foreground" Value="#FF999999"/>
    </Style>
    <Style TargetType="{x:Type Button}">
        <Setter Property="FontFamily" Value="Segoe UI"/>
        <Setter Property="FontSize" Value="20"/>
        <Setter Property="Width" Value="200"/>
    </Style>
    <Style TargetType="{x:Type CheckBox}">
        <Setter Property="FontFamily" Value="Segoe UI"/>
        <Setter Property="FontSize" Value="20"/>
    </Style>
    </Window.Resources>
    <Grid>
```





```xml
<Grid.ColumnDefinitions>
<ColumnDefinition/>
<ColumnDefinition Width="250*"/>
</Grid.ColumnDefinitions>
<Grid.RowDefinitions>
<RowDefinition Height="Auto"/>
<RowDefinition Height="200*"/>
<RowDefinition Height="Auto"/>
<RowDefinition Height="150*"/>
<RowDefinition Height="30*"/>
<RowDefinition Height="150*"/>
<RowDefinition Height="30*" MinHeight="30*"/>
</Grid.RowDefinitions>
<Rectangle Grid.RowSpan="7">
<Rectangle.Fill>
<LinearGradientBrush StartPoint="0,0" EndPoint="1,0">
<GradientStop Color="#FFECECEC" Offset="0"/>
<GradientStop Color="#FFDEDEDE" Offset="0.8"/>
<GradientStop Color="White" Offset="1"/>
</LinearGradientBrush>
</Rectangle.Fill>
</Rectangle>
<Viewbox Margin="5" Grid.RowSpan="6">
<Grid Width="640" Height="480" ClipToBounds="True">
<Image x:Name="kinectDisplay" Source="{Binding Bitmap}"/>
<Canvas x:Name="kinectCanvas"/>
<Canvas x:Name="gesturesCanvas"/>
<Rectangle Stroke="Black" StrokeThickness="1"/>
</Grid>
</Viewbox>
```

```xml
<TextBlock Text="COMMANDS" Grid.Column="1" Margin="4"/>
<Grid Margin="10" Grid.Column="1" Grid.Row="1">
<Grid.RowDefinitions>
<RowDefinition/>
<RowDefinition/>
<RowDefinition/>
<RowDefinition/>
</Grid.RowDefinitions>
<StackPanel Orientation="Horizontal" HorizontalAlignment="Center">
<CheckBox Content="Audio" x:Name="audioControl" VerticalAlignment="Center"
d:LayoutOverrides="Width"/>
<Button Content="Record" x:Name="recordOption" Click="recordOption_Click"
VerticalAlignment="Center" Width="129" Margin="10,6,0,6"/>
<Button Content="Replay" x:Name="replayButton" Click="replayButton_Click"
VerticalAlignment="Center" Grid.Row="1" Width="Auto"/>
<Button Content="Capture Gesture" x:Name="recordGesture" Click="recordGesture_Click"
VerticalAlignment="Center" Grid.Row="2" Width="Auto"/>
<Button Content="Capture Face" x:Name="recordFace_Click"
VerticalAlignment="Center" Grid.Row="3" Width="Auto"/>
</StackPanel>
</Grid>
```

```xml
<TextBlock Text="DETECTED GESTURES" Grid.Column="1" Grid.Row="2" Margin="10,10,10,0" x:Name="DetectedGestures" FontSize="20"/>
<StackPanel Grid.Row="6" Margin="212,0" HorizontalAlignment="Center"
VerticalAlignment="Center">
<Rectangle x:Name="audioBeamAngle" Height="20" Width="300" Margin="5">
<Rectangle.Fill>
<LinearGradientBrush StartPoint="0,0" EndPoint="1,0">
<LinearGradientBrush.GradientStops>
<GradientStopCollection>
<GradientStop Offset="0" Color="Black"/>
<GradientStop Offset="Binding ElevationAngle" Color="Orange"/>
<GradientStop Offset="1" Color="Black"/>
</GradientStopCollection>
</LinearGradientBrush.GradientStops>
</LinearGradientBrush>
</Rectangle.Fill>
</Rectangle>
</StackPanel>
<TextBlock Text="STABILITIES" Grid.Column="1" Grid.Row="4" />
<ListBox x:Name="StabilitiesList" FontSize="20" Grid.Column="1" Grid.Row="5" Margin="10"
Grid.RowSpan="2">
<ListBox.ItemTemplate>
<DataTemplate>
<StackPanel Orientation="horizontal">
<TextBlock Text="{Binding Key}"/>
<TextBlock Text: "/>
<TextBlock Text="{Binding Value}"/>
</StackPanel>
</DataTemplate>
</ListBox.ItemTemplate>
</ListBox>
<Slider Minimum="{Binding ElevationMinimum}" Maximum="{Binding ElevationMaximum}"
Value="{Binding ElevationAngle, Mode=TwoWay}" x:Name="elevationSlider" Orientation="Vertical"
Grid.RowSpan="7"/>
<Button Grid.RowSpan="2" Content="View Depth" Margin="267,10,267,0"
HorizontalAlignment="Center" VerticalAlignment="Top" Click="Button_Click" x:Name="viewButton"/>
</Grid>
</Window>
```

两个画布都包含在 Viewbox 中，以遵循 Kinect 数据的 640 x 480 宽高比。确实，Viewbox 会拉伸并缩放其内容，以始终保持原始分辨率。它允许你在 Kinect 数据流（格式为 640 x 480）之上绘制骨骼，因为你始终在一个虚拟的 640 x 480 面板上工作（因此画布与你的绘图之间保持 1:1 的比例）。除了 Viewbox，代码是标准的 XAML 代码，因此你现在可以继续创建 Gestures Viewer 应用程序的下一步了。请注意，目前代码无法编译，因为你需要在代码隐藏文件中添加一些事件。

## 初始化应用程序

你的应用程序初始化必须连接到 Kinect 传感器，并创建以下所有必需的对象：

- 用于手势的 SwipeGestureDetector 和 TemplatedGestureDetector（在第 6 章“算法手势和姿势”和第 7 章“模板手势和姿势”中有描述）
- 用于显示的 ColorStreamManager 和 DepthStreamManager（在第 3 章“显示 Kinect 数据”中有描述）
- 用于光束显示的 AudioStreamManager（在第 3 章中有描述）
- 用于显示骨骼的 SkeletonDisplayManager（在第 3 章中有描述）
- 用于稳定性的 ContextTracker（在第 5 章“捕获上下文”中有描述）
- 用于姿势的 AlgorithmicPostureDetector 和 TemplatedPostureDetector（在第 6 章和第 7 章中有描述）
- 用于记录和重放会话的 KinectRecorder、KinectReplay 和一些关联变量（在第 4 章“记录和重放 Kinect 会话”中有描述）
- 用于控制传感器角度的 BindableNUICamera

**注意** 你将在本章稍后创建 BindableNUICamera 类。

- 检测到的骨骼数组
- 用于通过语音控制应用程序的 VoiceCommander（在第 4 章中有描述）
- 用于加载和保存手势和姿势学习模型的两个路径

你的应用程序的声明部分如下：

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Windows;
using Kinect.Toolbox;
using Kinect.Toolbox.Record;
using System.IO;
using Microsoft.Kinect;
using Microsoft.Win32;
using Kinect.Toolbox.Voice;

namespace Kinect.GesturesViewer
{
    /// <summary>
    /// Interaction logic for MainWindow.xaml
    /// </summary>
    public partial class MainWindow
    {
        KinectSensor kinectSensor;

        SwipeGestureDetector swipeGestureRecognizer;
        TemplatedGestureDetector circleGestureRecognizer;
        readonly ColorStreamManager colorManager = new ColorStreamManager();
        readonly DepthStreamManager depthManager = new DepthStreamManager();
        AudioStreamManager audioManager;
        SkeletonDisplayManager skeletonDisplayManager;
        readonly ContextTracker contextTracker = new ContextTracker();
        readonly AlgorithmicPostureDetector algorithmicPostureRecognizer =
            new AlgorithmicPostureDetector();
        TemplatedPostureDetector templatePostureDetector;
        private bool recordNextFrameForPosture;
        bool displayDepth;

        string circleKBPach;
        string letter1_KBPath;

        KinectRecorder recorder;
        KinectReplay replay;

        BindableNUICamera nuiCamera;

        private Skeleton[] skeletons;

        VoiceCommander voiceCommander;

        public MainWindow()
        {
            InitializeComponent();
        }
    }
}
```

在加载事件中，你必须检测 Kinect 传感器的存在，然后启动初始化代码或等待 Kinect 传感器可用：

```csharp
void Kinects_StatusChanged(object sender, StatusChangedEventArgs e)
{
    switch (e.Status)
    {
        case KinectStatus.Connected:
            if (kinectSensor == null)
            {
                kinectSensor = e.Sensor;
                Initialize();
            }
            break;

        case KinectStatus.Disconnected:
            if (kinectSensor == e.Sensor)
            {
                Clean();
                MessageBox.Show("Kinect was disconnected");
            }
            break;

        case KinectStatus.NotReady:
            break;

        case KinectStatus.NotPowered:
            if (kinectSensor == e.Sensor)
            {
                Clean();
                MessageBox.Show("Kinect is no longer powered");
            }
            break;

        default:
            MessageBox.Show("Unhandled Status: " + e.Status);
            break;
    }
}
```





private void Window_Loaded(object sender, RoutedEventArgs e)
{
    circleKbPath = Path.Combine(Environment.CurrentDirectory, @"data\\circleKb.save");
    letterKbPath = Path.Combine(Environment.CurrentDirectory, @"data\\t_KB.save");
    try
    {
        //listen to any status change for Kinects
        KinectSensor.KinectSensors.StatusChanged += Kinects_StatusChanged;
    }
    //loop through all the Kinects attached to this PC,
    //and start the first that is connected without an error.
    foreach (KinectSensor kinect in KinectSensor.KinectSensors)
    {
        if (kinect.Status == KinectStatus.Connected)
        {
            kinectSensor = kinect;
            break;
        }
    }
    if (KinectSensor.KinectSensors.Count == 0)
        MessageBox.Show("No Kinect found");
    else
        Initialize();
}
catch (Exception ex)
{
    MessageBox.Show(ex.Message);
}
}

private void Initialize()
{
    if (kinectSensor == null)
        return;

    audioManager = new AudioStreamManager(kinectSensor.AudioSource);
    audioBeamAngle.DataContext = audioManager;

    kinectSensor.ColorStream.Enable(ColorImageFormat.RgbResolution640x480Fps30);
    kinectSensor.ColorFrameReady += KinectRuntime_ColorFrameReady;

    kinectSensor.DepthStream.Enable(DepthImageFormat.Resolution640x480Fps30);
    kinectSensor.DepthFrameReady += KinectSensor_DepthFrameReady;

    kinectSensor.SkeletonStream.Enable(new TransformSmoothParameters
    {
        Smoothing = 0.5f,
        Correction = 0.5f,
        Prediction = 0.5f,
        JitterRadius = 0.05f,
        MaxDeviationRadius = 0.04f
    });

    kinectSensor.SkeletonFrameReady += KinectRuntime_SkeletonFrameReady;

    swipeGestureRecognizer = new SwipeGestureDetector();
    swipeGestureRecognizer.OnGestureDetected += OnGestureDetected;

    skeletonDisplayManager = new SkeletonDisplayManager(kinectSensor, kinectCanvas);
    kinectSensor.Start();

    LoadGestureDetector();
    LoadLetterTPostureDetector();

    nuiCamera = new BindableNUIImage(kinectSensor);

    elevationSlider.DataContext = nuiCamera;

    voiceCommander = new VoiceCommander("record", "stop");
    voiceCommander.OrderDetected += voiceCommander_OrderDetected;

    StartVoiceCommander();

    kinectDisplay.DataContext = colorManager;
}

正如你所见，当 Kinect 传感器连接时会调用 Initialize 方法。该方法会调用本章后面描述的许多方法。

以下代码用于初始化 TemplatedGestureDetector：

```csharp
void LoadGestureDetector()
{
    using (Stream recordStream = File.Open(circleKbPath, FileMode.OpenOrCreate))
    {
        circleGestureRecognizer = new TemplatedGestureDetector("Circle", recordStream);
        circleGestureRecognizer.DisplayCanvas = gesturesCanvas;
        circleGestureRecognizer.OnGestureDetected += OnGestureDetected;
    }
}
```

当检测器检测到手势时，会引发以下事件：

```csharp
void OnGestureDetected(string gesture)
{
    int pos = detectedGestures.Items.Add(string.Format("{0} : {1}", gesture, DateTime.Now));
    detectedGestures.SelectedIndex = pos;
}
```

TemplatedPostureDetector 的初始化方式相同：

```csharp
void LoadLetterTPostureDetector()
{
    using (Stream recordStream = File.Open(letterT_KPath, FileMode.OpenOrCreate))
    {
        templatePostureDetector = new TemplatedPostureDetector("T", recordStream);
    }
}
```

```csharp
templatePostureDetector.PostureDetected +=
    templatePostureDetector_PostureDetected;
}
```

当检测到姿态时，会调用以下代码：

```csharp
void templatePostureDetector_PostureDetected(string posture)
{
    MessageBox.Show("Give me a......." + posture);
}
```

## 显示 Kinect 数据

Depth/ColorStreamManager 类用于在画布上显示 Kinect 数据。每种数据都由一个 Depth/ColorStreamManager 对象和一个专用事件处理（在数据可用时引发该事件）：

```csharp
// Depth data
void kinectSensor_DepthFrameReady(object sender, DepthImageFrameReadyEventArgs e)
{
    if (replay != null && !replay.IsFinished)
        return;

    using (var frame = e.OpenDepthImageFrame())
    {
        if (frame == null)
            return;

        if (recorder != null && ((recorder.Options & KinectRecordOptions.Depth) != 0))
            recorder.Record(frame);

        if (!displayDepth)
            return;

        depthManager.Update(frame);
    }
}

// Color data
void kinectRuntime_ColorFrameReady(object sender, ColorImageFrameReadyEventArgs e)
{
    if (replay != null && !replay.IsFinished)
        return;

    using (var frame = e.OpenColorImageFrame())
    {
        if (frame == null)
            return;

        if (recorder != null && ((recorder.Options & KinectRecordOptions.Color) != 0))
            recorder.Record(frame);

        if (displayDepth)
            return;

        colorManager.Update(frame);
    }
}

// Skeleton data
void kinectRuntime_SkeletonFrameReady(object sender, SkeletonFrameReadyEventArgs e)
{
    if (replay != null && !replay.IsFinished)
        return;

    using (SkeletonFrame frame = e.OpenSkeletonFrame())
    {
        if (frame == null)
            return;

        if (recorder != null &&
            ((recorder.Options & KinectRecordOptions.Skeletons) != 0))
            recorder.Record(frame);

        Tools.GetSkeletons(frame, ref skeletons);

        if (skeletons.All(s => s.TrackingState == SkeletonTrackingState.NotTracked))
            return;

        ProcessFrame(frame);
    }
}
```

请注意，每个事件都负责控制正确的 Depth/ColorStreamManager。如果会话录制已激活，它还负责调用 recorder 类（如你将在本章后面看到）。

kinectRuntime_SkeletonFrameReady 还负责调用 ProcessFrame 方法（你将在后面看到）；该方法用于检测手势和姿态。

当用户单击“查看深度/查看颜色”按钮时，将显示右侧画布：

```csharp
private void Button_Click(object sender, RoutedEventArgs e)
{
    displayDepth = !displayDepth;

    if (displayDepth)
    {
        viewButton.Content = "View Color";
        kinectDisplay.DataContext = depthManager;
    }
    else
    {
        viewButton.Content = "View Depth";
        kinectDisplay.DataContext = colorManager;
    }
}
```

## 控制 Kinect 传感器的角度

要控制 Kinect 传感器的仰角，可以使用以下 BindableNUICamera 类：

```csharp
using Microsoft.Kinect;

namespace Kinect.Toolbox
{
    public class BindableNUICamera : Notifier
    {
        readonly KinectSensor nuiCamera;
        public int ElevationAngle
        {
            get { return nuiCamera.ElevationAngle; }
            set
            {
                if (nuiCamera.ElevationAngle == value)
                    return;

                if (value > ElevationMaximum)
                    value = ElevationMaximum;

                if (value < ElevationMinimum)
                    value = ElevationMinimum;

                nuiCamera.ElevationAngle = value;
                RaisePropertyChanged(() => ElevationAngle);
            }
        }

        public int ElevationMaximum
        {
            get { return nuiCamera.MaxElevationAngle; }
        }

        public int ElevationMinimum
        {
            get { return nuiCamera.MinElevationAngle; }
        }

        public BindableNUICamera(KinectSensor nuiCamera)
        {
            this.nuiCamera = nuiCamera;
        }
    }
}
```

如前所述，在 MainWindow 构造函数中，此类已绑定到左侧滑块：

```csharp
nuiCamera = new BindableNUICamera(kinectSensor);
elevationSlider.DataContext = nuiCamera;
```

## 使用 Gestures Viewer 检测手势和姿态

当骨架帧准备就绪时，会调用 ProcessFrame 方法。随后，它会在使用上下文跟踪器检查稳定性后，负责向手势和姿态检测器类提供数据：

```csharp
void ProcessFrame(ReplaySkeletonFrame frame)
{
    Dictionary<int, string> stabilities = new Dictionary<int, string>();
    foreach (var skeleton in frame.Skeletons)
    {
        if (skeleton.TrackingState != SkeletonTrackingState.Tracked)
            continue;

        // Stability?
        contextTracker.Add(skeleton.Position.ToVector3(), skeleton.TrackingId);
        stabilities.Add(skeleton.TrackingId,
            contextTracker.IsStableRelativeToCurrentSpeed(skeleton.TrackingId) ? "Stable" : "Non stable");
        if (!contextTracker.IsStableRelativeToCurrentSpeed(skeleton.TrackingId))
            continue;

        foreach (Joint joint in skeleton.Joints)
        {
            if (joint.TrackingState != JointTrackingState.Tracked)
                continue;

            if (joint.JointType == JointType.HandRight)
            {
                swipeGestureRecognizer.Add(joint.Position, kinectSensor);
                circleGestureRecognizer.Add(joint.Position, kinectSensor);
            }
        }

        algorithmicPostureRecognizer.TrackPostures(skeleton);
        templatePostureDetector.TrackPostures(skeleton);

        if (recordNextFrameForPosture)
        {
            templatePostureDetector.AddTemplate(skeleton);
            recordNextFrameForPosture = false;
        }
    }

    skeletonDisplayManager.Draw(frame);
    stabilitiesList.ItemsSource = stabilities;
}
```

## 录制和回放会话

应用程序的录制部分分发在 Kinect 数据事件中，但它也使用以下代码：



```
using System.IO;
using System.Windows;
using Kinect.Toolbox.Record;
using Microsoft.Win32;

namespace GesturesViewer
{
    partial class MainWindow
    {
        private void recordOption_Click(object sender, RoutedEventArgs e)
        {
            if (recorder != null)
            {
                StopRecord();
            }
        }

        SaveFileDialog saveFileDialog =
            new SaveFileDialog { Title = "Select filename", Filter = "Replay files|*.replay" };
        if (saveFileDialog.ShowDialog() == true)
        {
            DirectRecord(saveFileDialog.FileName);
        }
    }

    void DirectRecord(string targetFileName)
    {
        Stream recordStream = File.Create(targetFileName);
        recorder = new KinectRecorder(KinectRecorderOptions.Skeletons |
            KinectRecorderOptions.Color | KinectRecorderOptions.Depth, recordStream);
        recordOption.Content = "Stop Recording";
    }

    void StopRecord()
    {
        if (recorder != null)
        {
            recorder.Stop();
            recorder = null;
            recordOption.Content = "Record";
            return;
        }
    }
}
```

这里代码的主要工作是使用 SaveFileDialog 获取一个文件，以便为 KinectRecorder 类检索一个流。

应用程序的重放部分做同样的事——它为 KinectReplay 类检索一个流，并使用三个中间事件来复现原始 Kinect 事件的行为：

```
private void replayButton_Click(object sender, RoutedEventArgs e)
{
    OpenFileDialog openFileDialog = new OpenFileDialog
    { Title = "Select filename", Filter = "Replay files|*.replay" };
    if (openFileDialog.ShowDialog() == true)
    {
        if (replay != null)
        {
            replay.SkeletonFrameReady -= replay_SkeletonFrameReady;
            replay.ColorImageFrameReady -= replay_ColorImageFrameReady;
            replay.Stop();
        }
        Stream recordStream = File.OpenRead(openFileDialog.FileName);
        replay = new KinectReplay(recordStream);
        replay.SkeletonFrameReady += replay_SkeletonFrameReady;
        replay.ColorImageFrameReady += replay_ColorImageFrameReady;
        replay.DepthImageFrameReady += replay_DepthImageFrameReady;
        replay.Start();
    }
}
```

```
void replay_DepthImageFrameReady(object sender, ReplayDepthImageFrameReadyEventArgs e)
{
    if (!isDepth)
        return;
    depthManager.Update(e.DepthImageFrame);
}
void replay_ColorImageFrameReady(object sender, ReplayColorImageFrameReadyEventArgs e)
{
    if (displayDepth)
        return;
    colorManager.Update(e.ColorImageFrame);
}
void replay_SkeletonFrameReady(object sender, ReplaySkeletonFrameReadyEventArgs e)
{
    ProcessFrame(e.SkeletonFrame);
}
```

显然，每个重放 Depth/ColorFrameReady 都与 kinectSensor_Depth/ColorFrameReady 具有相同的行为。

## 录制新手势和姿势

ProcessFrame 方法还负责使用以下方法录制手势和姿势。

此代码录制手势：

```
using System;
using System.IO;
using System.Windows;
using System.Windows.Media;
using Kinect.Toolbox;
using Microsoft.Kinect;

namespace GesturesToolbox.Viewer
{
    partial class MainWindow
    {
        private void recordGesture_Click(object sender, RoutedEventArgs e)
        {
            if (circleGestureRecognizer.IsRecordingPath)
            {
                circleGestureRecognizer.EndRecordTemplate();
                recordGesture.Content = "Record Gesture";
                return;
            }

            circleGestureRecognizer.StartRecordTemplate();
            recordGesture.Content = "Stop Recording";
        }
    }
}
```

recordGesture 按钮在首次点击时调用 TemplatedGestureRecognizer 的 StartRecordingTemplate 方法，然后调用 EndRecordTemplate 方法来最终确定录制的模板。

此代码录制姿势：

```
using System.IO;
using System.Windows;
using Kinect.Toolbox;

namespace GesturesToolbox.Viewer
{
    partial class MainWindow
    {
        private void record_Click(object sender, RoutedEventArgs e)
        {
            recordNextFrameForPosture = true;
        }
    }
}
```

姿势的录制基于 recordNextFrameForPosture 布尔值。当它为 true 时，ProcessFrame 方法会在 TemplatedPostureDetector 对象中记录当前姿势：

```
if (recordNextFrameForPosture)
{
    templatePostureDetector.AddTemplate(skeleton);
    recordNextFrameForPosture = false;
}
```

## 使用语音控制 Gestures Viewer

VoiceCommander 类用于跟踪“record”和“stop”单词以控制会话录制：

```
using System;
using System.IO;

namespace GesturesViewer
{
    partial class MainWindow
    {
        void StartVoiceCommander()
        {
            voiceCommander.Start(kinectSensor);
        }

        void voiceCommander_OrderDetected(string order)
        {
            Dispatcher.Invoke(new Action(() =>
            {
                if (audioControl.IsChecked == false)
                {
                    return;
                }

                switch (order)
                {
                    case "record":
                        DirectRecord(Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.Desktop), "kinectRecord" + Guid.NewGuid() + ".replay"));
                        break;
                    case "stop":
                        StopRecord();
                        break;
                }
            }));
        }
    }
}
```

因为用户在使用 VoiceCommander 时无法选择文件，应用程序会创建一个名为 kinectRecord 的临时文件，其后缀由随机全局唯一标识符（GUID）组成。该文件保存在用户的桌面上。

## 使用波束角

波束角由 AudioStreamManager 简单显示：

```
audioManager = new AudioStreamManager(kinectSensor.AudioSource);
audioBeamAngle.DataContext = audioManager;
```

## 清理资源

最后，释放所使用的所有资源非常重要。以下代码完成此清理工作：

```
private void Window_Closing(object sender, System.ComponentModel.CancelEventArgs e)
{
    Clean();
}

void CloseGestureDetector()
{
    if (circleGestureRecognizer == null)
        return;

    using (Stream recordStream = File.Create(circleKBPath))
    {
        circleGestureRecognizer.SaveState(recordStream);
    }
    circleGestureRecognizer.OnGestureDetected -= OnGestureDetected;
}

void ClosePostureDetector()
{
    if (templatePostureDetector == null)
        return;

    using (Stream recordStream = File.Create(letterT_KBPath))
    {
        templatePostureDetector.SaveState(recordStream);
    }
    templatePostureDetector.PostureDetected -= templatePostureDetector_PostureDetected;
}

private void Clean()
{
    if (swipeGestureRecognizer != null)
    {
        swipeGestureRecognizer.OnGestureDetected -= OnGestureDetected;
    }

    if (audioManager != null)
    {
        audioManager.Dispose();
        audioManager = null;
    }

    CloseGestureDetector();
    ClosePostureDetector();

    if (voiceCommander != null)
    {
        voiceCommander.OrderDetected -= voiceCommander_OrderDetected;
    }

    voiceCommander.Stop();
    voiceCommander = null;
}

if (recorder != null)
{
    recorder.Stop();
    recorder = null;
}

if (kinectSensor != null)
{
    kinectSensor.ColorFrameReady -= kinectRuntime_ColorFrameReady;
    kinectSensor.SkeletonFrameReady -= kinectRuntime_SkeletonFrameReady;
    kinectSensor.ColorFrameReady -= kinectRuntime_ColorFrameReady;
    kinectSensor.Stop();
    kinectSensor = null;
}
```

现在你已经创建并使用了 Gestures Viewer 应用程序，对如何使用在前几章中开发的工具有了很好的了解。该应用程序还可以帮助你微调并用手势和姿势模板填充你的学习机器，以便 Kinect 传感器检测和识别，用于更复杂的应用程序。





# PART IV

## 为 Kinect 创建用户界面

- CHAPTER 9 你就是鼠标！ .................... 149
- CHAPTER 10 Kinect 控件.................... 163
- CHAPTER 11 使用 Kinect 创建增强现实 ....... 185

## 你就是鼠标！

Kinect 显然是一种与计算机通信的新方式。应用程序世界在鼠标在计算机科学远古时代引入后，很快就利用了鼠标的多功能性，而现在的应用程序必须进化，以考虑通过 Kinect 传感器获取输入数据的新方式。

在鼠标发明之前，用户界面全部基于键盘。用户必须输入方向和数据，并且必须使用 Tab 键在一个字段和另一个字段之间移动。屏幕基于文本框和文本块。

然后鼠标出现了，用户界面很快开始改变并适应向计算机提供输入的新方式。图形用户界面（GUIs）出现了，用户开始使用鼠标操作它们并与之交互。

这一过程将在 Kinect 上重复。目前，界面设计用于与鼠标、键盘、触摸板或触摸屏一起使用。这些界面尚未准备好用于 Kinect，而 Kinect 也不够精确，无法有效地在屏幕上移动光标——暂时还不行。

计算机界面必须进化，但在此之前，你可以考虑使用 Kinect 来控制鼠标——但有一些限制。

首先，在办公室尝试使用 Kinect 来控制鼠标以用于工作应用程序可能不是个好主意。人体的设计并非为了让某人轻松长时间举起双手，尤其是在坐着时，因此通过 Kinect 传感器控制你在办公桌前坐着使用的应用程序是有局限性的。

但是，你可以考虑在可以站立的情况下使用 Kinect 来控制鼠标，因为在这种姿势下，移动手部更加容易。

在本章中，你将发现如何使用 Kinect 控制鼠标指针，以及如何减少抖动（传感器提供的值的不希望的偏差）以获得更平滑的移动。

### 控制鼠标指针

在查看控制鼠标所需的 Kinect 特定代码之前，你必须导入一个名为 SendInput 的 Win32 函数 (http://pinvoke.net/default.aspx/user32/SendInput.html)。此函数可以向计算机屏幕上最顶层的窗口发送 Windows 消息，以控制输入（鼠标、键盘、硬件）。它使用在名为 enum.cs 的文件中定义的一些基本 Win32 结构，如下所示：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.InteropServices;
using System.Text;

namespace Kinect.Toolbox
{

}
```

```
[Flags]
internal enum MouseEventDataXButtons : uint
{
    Nothing = 0x00000000,
    XBUTTON1 = 0x00000001,
    XBUTTON2 = 0x00000002
}
```

```
[Flags]
internal enum MOUSEEVENTF : uint
{
    ABSOLUTE = 0x8000,
    HWHEEL = 0x01000,
    MOVE = 0x0001,
    MOVE_NOCOALESCE = 0x2000,
    LEFTDOWN = 0x0002,
    LEFTUP = 0x0004,
    RIGHTDOWN = 0x0008,
    RIGHTUP = 0x0010,
    MIDDLEDOWN = 0x0020,
    MIDDLEUP = 0x0040,
    VIRTUALDESK = 0x4000,
    WHEEL = 0x0800,
    XDOWN = 0x0080,
    XUP = 0x0100
}
```

MOUSEINPUT 结构提供两个成员（dx 和 dy）来定义相对于当前位置的鼠标偏移量。它包含在一个更全局的结构 INPUT 中（你也必须将其包含在 enum.cs 文件中）：

```
[StructLayout(LayoutKind.Explicit)]
internal struct INPUT
{
    [FieldOffset(0)]
    internal int type;
    [FieldOffset(4)]
    internal MOUSEINPUT mi;

    public static int Size
    {
        get { return Marshal.SizeOf(typeof(INPUT)); }
    }
}
```

完整的结构包括键盘和硬件输入的成员，但对于我们的应用程序来说不需要。

你现在可以创建以下类来处理鼠标控制：

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Runtime.InteropServices;
using System.Text;

namespace Kinect.Toolbox
{
    public static class MouseInterop
    {
        [DllImport("user32.dll")]
        private static extern uint SendInput(int nInputs, INPUT[] inputs, int size);

        static bool leftClickDown;

        public static void ControlMouse(int dx, int dy, bool leftClick)
        {
            INPUT[] inputs = new INPUT[2];

            inputs[0] = new INPUT();
            inputs[0].type = 0;
            inputs[0].mi.dx = dx;
            inputs[0].mi.dy = dy;
            inputs[0].mi.dwFlags = MOUSEEVENTF.MOVE;

            if ((leftClickDown && leftClick))
            {
                inputs[1] = new INPUT();
                inputs[1].type = 0;
                inputs[1].mi.dwFlags = MOUSEEVENTF.LEFTDOWN;
                leftClickDown = true;
            }
            else if (leftClickDown && !leftClick)
            {
                inputs[1] = new INPUT();
                inputs[1].type = 0;
                inputs[1].mi.dwFlags = MOUSEEVENTF.LEFTUP;
                leftClickDown = false;
            }
            SendInput(inputs.Length, inputs, INPUT.Size);
        }
    }
}
```

请注意，ControlMouse 方法的代码相当明显。你只需创建第一个 INPUT 值来设置鼠标位置。

注意 使用 MOUSEEVENTF.MOVE 来指定位置偏移量，并使用 MOUSEEVENTF.ABSOLUTE 来指定绝对位置。

第二个 INPUT 值用于控制左键单击。你使用 leftClickDown 布尔值来处理 Up/Down 事件对。

### 使用骨骼分析移动鼠标指针

使用骨骼流，你可以跟踪一只手并使用其位置来移动鼠标。这相当容易实现，因为从屏幕的角度来看，手的位置可以直接映射到屏幕空间。

### 基本方法

这种第一种方法相当简单；你只需使用 Tools.Convert 方法来获取手位置的二维（2D）投影值：

```
public static Vector2 Convert(KinectSensor sensor, SkeletonPoint position)
{
    float width = 0;
    float height = 0;
    float x = 0;
    float y = 0;
    if (sensor.ColorStream.IsEnabled)
    {
    var colorPoint =
    sensor.MapSkeletonPointToColor(position, sensor.ColorStream.Format);
    x = colorPoint.X;
    y = colorPoint.Y;
    }
    switch (sensor.ColorStream.Format)
    {
    case ColorImageFormat.RawYuvResolution640x480Fps15:
    case ColorImageFormat.RgbResolution640x480Fps30:
    case ColorImageFormat.YuvResolution640x480Fps15:
        width = 640;
        height = 480;
        break;
    case ColorImageFormat.RgbResolution1280x960Fps12:
        width = 1280;
        height = 960;
        break;
    }
}
else if (sensor.DepthStream.IsEnabled)
{
    var depthPoint =
    sensor.MapSkeletonPointToDepth(position, sensor.DepthStream.Format);
    x = depthPoint.X;
    y = depthPoint.Y;

    switch (sensor.DepthStream.Format)
    {
    case DepthImageFormat.Resolution80x60Fps30:
        width = 80;
        height = 60;
        break;
    case DepthImageFormat.Resolution320x240Fps30:
        width = 320;
        height = 240;
        break;
    case DepthImageFormat.Resolution640x480Fps30:
        width = 640;
        height = 480;
        break;
    }
}
else
{
    width = 1;
    height = 1;
}
return new Vector2(x / width, y / height);
}
```

使用此方法，你可以创建以下类：

```
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Text;
using System.Windows.Forms; // You must add a reference to this assembly in your project
using System.Windows.Media.Media3D;
using Microsoft.Kinect;

namespace Kinect.Toolbox
```



```
{
    public class MouseController
    {
        Vector2? lastKnownPosition;

        public void SetHandPosition(KinectSensor sensor, Joint joint, Skeleton skeleton)
        {
            Vector2 vector2 = Tools.Convert(sensor, joint.Position);

            if (!lastKnownPosition.HasValue)
            {
                lastKnownPosition = vector2;
                return;
            }

            // Global smooth will be added in the next part
            MouseInterop.ControlMouse((int)((vector2.X - lastKnownPosition.Value.X) * Screen.PrimaryScreen.Bounds.Width * GlobalSmooth),
                (int)((vector2.Y - lastKnownPosition.Value.Y) * Screen.PrimaryScreen.Bounds.Height * GlobalSmooth), false);

            lastKnownPosition = vector2;
        }
    }
}
```

这个解决方案的主要问题是 Kinect 传感器产生的抖动。这可能会导致非常糟糕的体验，因为用户可能需要努力保持正确的位置才能有效控制鼠标。

### 添加平滑滤波器

为了提高 Kinect 传感器所进行运动的整体稳定性，您可能决定要更新用户界面。（您将在第 10 章“适用于 Kinect 的控件”中了解更多有关此操作的信息。）

但您也可以尝试通过在原始数据上使用自定义滤波器来提高数据输入的平滑度。例如，您可以使用 Holt 双指数平滑滤波器——关于该滤波器算法的良好描述可在 Wikipedia 上找到，网址为 http://en.wikipedia.org/wiki/Exponential_smoothing。

该算法首先通过减少抖动来平滑数据，然后尝试在过去的数据中寻找趋势以推导出新值。

以下是您需要添加到 MouseController 类中的代码，以应用该滤波器：

```
// Filters
Vector2 savedFilteredJointPosition;
Vector2 savedTrend;
Vector2 savedBasePosition;
int frameCount;

public float TrendSmoothingFactor
{
    get;
    set;
}
public float JitterRadius
{
    get;
    set;
}
public float DataSmoothingFactor
{
    get;
    set;
}
public float PredictionFactor
{
    get;
    set;
}
public float GlobalSmooth
{
    get;
    set;
}
public MouseController()
{
    TrendSmoothingFactor = 0.25f;
    JitterRadius = 0.05f;
    DataSmoothingFactor = 0.5f;
    PredictionFactor = 0.5f;
    GlobalSmooth = 0.9f;
}
Vector2 FilterJointPosition(KinectSensor sensor, Joint joint)
{
    Vector2 filteredJointPosition;
    Vector2 differenceVector;
    Vector2 currentTrend;
    float distance;

    Vector2 baseJointPosition = Tools.Convert(sensor, joint.Position);
    Vector2 prevFilteredJointPosition = savedFilteredJointPosition;
    Vector2 previousTrend = savedTrend;
    Vector2 previousBaseJointPosition = savedBasePosition;

    // Checking frames count
    switch (frameCount)
    {
        case 0:
            filteredJointPosition = baseJointPosition;
            currentTrend = Vector2.Zero;
            break;
        case 1:
            filteredJointPosition = (baseJointPosition + previousBaseJointPosition) * 0.5f;
            differenceVector = filteredJointPosition - prevFilteredJointPosition;
            currentTrend = differenceVector * TrendSmoothingFactor + previousTrend * (1.0f - TrendSmoothingFactor);
            break;
        default:
            // Jitter filter
            differenceVector = baseJointPosition - prevFilteredJointPosition;
            distance = Math.Abs(differenceVector.Length());
            if (distance < JitterRadius)
            {
                filteredJointPosition = baseJointPosition * (distance / JitterRadius) +
                    prevFilteredJointPosition * (1.0f - (distance / JitterRadius));
            }
            else
            {
                filteredJointPosition = baseJointPosition;
            }
            // Double exponential smoothing filter
            filteredJointPosition = filteredJointPosition * (1.0f - DataSmoothingFactor) + (prevFilteredJointPosition + previousTrend) * DataSmoothingFactor;
            differenceVector = filteredJointPosition - prevFilteredJointPosition;
            currentTrend = previousTrend * (1.0f - TrendSmoothingFactor);
            break;
    }
    // Compute potential new position
    Vector2 potentialNewPosition = filteredJointPosition + currentTrend * PredictionFactor;
    // Cache current value
    savedBasePosition = baseJointPosition;
    savedFilteredJointPosition = filteredJointPosition;
    savedTrend = currentTrend;
    frameCount++;
    return potentialNewPosition;
}
```

此函数可以简单地过滤关节位置，因此 SetHandPosition 方法将演变为以下内容：

```
public void SetHandPosition(KinectSensor sensor, Joint joint, Skeleton skeleton)
{
    Vector2 vector2 = FilterJointPosition(sensor, joint);
    if (!lastKnownPosition.HasValue)
    {
        lastKnownPosition = vector2;
        return;
    }

    MouseInterop.ControlMouse((int)((vector2.X - lastKnownPosition.Value.X) * Screen.PrimaryScreen.Bounds.Width * GlobalSmooth),
        (int)((vector2.Y - lastKnownPosition.Value.Y) * Screen.PrimaryScreen.Bounds.Height * GlobalSmooth),
        false);
    lastKnownPosition = vector2;
}
```

多亏了您全新的滤波器代码，来自 Kinect 传感器的鼠标控制应该会减少抖动，减少突兀的移动。您永远无法达到手持鼠标的精度，但它可以与大型用户界面配合良好。

您可以将此滤波器与内置的 TransformSmoothParameters 配合使用。它可以帮助平滑三维（3D）空间中的手部位置，而您的滤波器可以在二维空间中完成工作。

### 处理左键单击

使用 Kinect 传感器输入创建一种完成常规或左键单击的方法很复杂，因为如果您决定在用户推手时检测单击（意味着手在 z 轴上的位置正在变化），您几乎可以肯定用户也会同时在另一条轴上移动该手的位置，因此鼠标位置将不稳定。

另一方面，此解决方案的实现很简单：

```
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using System.Windows.Media.Media3D;
using Microsoft.Kinect;

namespace Kinect.Toolbox
{
    public class MouseController
    {
        Vector2? lastKnownPosition;
        float previousDepth;

        public void SetHandPosition(KinectSensor sensor, Joint joint, Skeleton skeleton)
        {
            Vector2 vector2 = FilterJointPosition(sensor, joint);

            if (!lastKnownPosition.HasValue)
            {
                lastKnownPosition = vector2;
                previousDepth = joint.Position.Z;
                return;
            }

            var isClicked = Math.Abs(joint.Position.Z - previousDepth) > 0.05f;
            MouseInterop.ControlMouse((int)((vector2.X - lastKnownPosition.Value.X) * Screen.PrimaryScreen.Bounds.Width * GlobalSmooth),
                (int)((vector2.Y - lastKnownPosition.Value.Y) * Screen.PrimaryScreen.Bounds.Height * GlobalSmooth), isClicked);
            lastKnownPosition = vector2;
            previousDepth = joint.Position.Z;
        }
    }
}
```

您保存之前的深度并将其与当前值进行比较，以确定差异是否大于给定阈值。但如前所述，这不是最佳解决方案。第 10 章为您提供了处理鼠标单击的更好方法。

如果界面未经过修改，您也可以选择使用另一个关节的手势作为单击触发器。在这种情况下，您将把类更新为此版本：

```
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Text;
using System.Windows.Forms;
using System.Windows.Media.Media3D;
using Microsoft.Kinect;
namespace Kinect.Toolbox
{
    public class MouseController
    {
        Vector2? lastKnownPosition;
        float previousDepth;
        // Filters
        Vector2 savedFilteredJointPosition;
        Vector2 savedTrend;
        Vector2 savedBasePosition;
        int frameCount;
        // Gesture detector for click
        GestureDetector clickGestureDetector;
        bool clickGestureDetected;
        public GestureDetector ClickGestureDetector
        {
            get
            {
                return clickGestureDetector;
            }
            set
            {
                if (value != null)
                {
                    value.OnGestureDetected += (obj) =>
```





```
    {
        clickGestureDetected = true;
    }
}
    clickGestureDetector = value;
}

// Filter parameters
public float TrendSmoothingFactor
{
    get;
    set;
}

public float JitterRadius
{
    get;
    set;
}

public float DataSmoothingFactor
{
    get;
    set;
}

public float PredictionFactor
{
    get;
    set;
}

public float GlobalSmooth
{
    get;
    set;
}

public MouseController()
{
    TrendSmoothingFactor = 0.25f;
    JitterRadius = 0.05f;
    DataSmoothingFactor = 0.5f;
    PredictionFactor = 0.5f;
    GlobalSmooth = 0.9f;
}

Vector2 FilterJointPosition(KinectSensor sensor, Joint joint)
{
    Vector2 filteredJointPosition;
    Vector2 differenceVector;
    Vector2 currentTrend;
    float distance;

    Vector2 baseJointPosition = Tools.Convert(sensor, joint.Position);
    Vector2? prevFilteredJointPosition = savedFilteredJointPosition;
    Vector2 previousTrend = savedTrend;
    Vector2 previousBaseJointPosition = savedBasePosition;

    // Checking frames count
    switch (frameCount)
    {
        case 0:
        filteredJointPosition = baseJointPosition;
        currentTrend = Vector2.Zero;
        break;

        case 1:
        (baseJointPosition + previousBaseJointPosition) * 0.5f;
        differenceVector = filteredJointPosition - prevFilteredJointPosition;
        currentTrend =
        differenceVector * TrendSmoothingFactor + previousTrend * (1.0f - TrendSmoothingFactor);
        break;

        default:
        // Jitter filter
        differenceVector = baseJointPosition - prevFilteredJointPosition;
        distance = Math.Abs(differenceVector.Length());

        if (distance < JitterRadius)
        {
        filteredJointPosition = baseJointPosition * (distance / JitterRadius) +
        prevFilteredJointPosition * (1.0f - (distance / JitterRadius));
        }
        else
        {
        filteredJointPosition = baseJointPosition;
        }

        // Double exponential smoothing filter
        filteredJointPosition = filteredJointPosition *
        (1.0f - DataSmoothingFactor) + (prevFilteredJointPosition + previousTrend) * DataSmoothingFactor;

        differenceVector = filteredJointPosition - prevFilteredJointPosition;
        currentTrend =
        differenceVector * TrendSmoothingFactor + previousTrend * (1.0f - TrendSmoothingFactor);
        break;
    }

    // Compute potential new position
    Vector2 potentialNewPosition = filteredJointPosition + currentTrend *
    PredictionFactor;

    // Cache current value
    savedBasePosition = baseJointPosition;
    savedFilteredJointPosition = filteredJointPosition;
    savedTrend = currentTrend;
    frameCount++;

    return potentialNewPosition;
}

public void SetHandPosition(KinectSensor sensor, Joint joint, Skeleton skeleton)
{
    Vector2 vector2 = FilterJointPosition(sensor, joint);

    if (lastKnownPosition.HasValue)
    {
        lastKnownPosition = vector2;
        previousDepth = joint.Position.Z;

        return;
    }

    bool isClicked;

    if (ClickGestureDetector == null)
        isClicked = Math.Abs(joint.Position.Z - previousDepth) > 0.05f;
    else
        isClicked = clickGestureDetected;

    MouseInterop.ControlMouse((int)(vector2.X - lastKnownPosition.Value.X) * Screen.PrimaryScreen.Bounds.Width * GlobalSmooth,
        (int)(vector2.Y - lastKnownPosition.Value.Y) * Screen.PrimaryScreen.Bounds.Height * GlobalSmooth, isClicked);

        lastKnownPosition = vector2;
        previousDepth = joint.Position.Z;

        clickGestureDetected = false;
    }
}
```

此更新会测试 ClickGestureDetector 的值，然后处理 GestureDetected 事件以虚拟“检测”点击。

最终，开发者需要专注于构建充分利用 Kinect 所有功能的新用户体验，但如果您想将 Kinect 添加到现有应用程序中，您现在已拥有所需的工具。将这些工具与 Kinect 传感器配合使用，您就是鼠标！

## 适用于 Kinect 的控件

如您在第 9 章“你是鼠标！”中所见，为 Kinect 调整应用程序的用户界面 (UI) 非常重要。您可以使用 Kinect 传感器控制标准的鼠标导向型应用程序，但创建原生的 Kinect 导向型应用程序以充分利用传感器的独特特性要好得多。

在本章中，您将编写一个基本应用程序，该应用程序设计为可通过鼠标或 Kinect 传感器进行控制。由于我们显然正处于过渡期，因此在可能的情况下支持基于鼠标的 UI 非常重要，因为这可以绕过使用 Kinect 时的一些困难（精度、用户接受度和理解度等）。

但如果您想创建完整的 Kinect 用户界面，请大胆尝试。只需花些时间考虑用户体验的易用性和可发现性。确保您的用户界面像使用鼠标一样易于使用。目前，用户习惯于单击按钮或使用鼠标滚轮上下滚动。由于他们目前不了解使用 Kinect 传感器的惯例，您必须确保控件直观且用户易于理解。

您的用户界面必须自然。使用 Kinect 传感器时，用户与计算机之间的物理接触被移除，因此体验必须遵循用户的自然习惯。例如，如果您想控制水平滚动，最自然的方式是让用户用手抓住当前页面并将其向左或向右移动以实现该移动。在设计用户界面时，请考虑使用用户的身体动作和手势完成操作的最直观方式。

### 调整元素的大小

在为 Kinect 创建的应用程序中，最好的想法是首先跟踪用户手部的位置。人类总是用手控制所处的环境或辅助表达，因此用户选择用手控制应用程序是很自然的。

此选择意味着用户例如希望用其主导手控制一种鼠标指针。该光标将受益于第 9 章中介绍的相同平滑算法，以滤除抖动——即 Holt 双指数平滑滤波器。但您还必须考虑，即使使用最佳平滑算法，通过 Kinect 传感器控制光标时的移动精度也不同于使用真正的鼠标。因此，您必须创建带有更大控件的用户界面，如图 10-1 所示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_177_0.png)

图 10-1 为 Kinect 调整的示例用户界面。

如您所见，Kinect 光标（选项 3 附近向上指的箭头）比标准鼠标指针更大，控件也更大，以便用户有更多空间单击它们。

### 提供特定反馈控件

在开始使用 Kinect 进行用户体验工作之前，您必须提供传感器捕获的用户视图的视觉反馈。

此图形反馈之前章节中创建的代码已有涉及（例如第 3 章“显示 Kinect 数据”），但对于此应用程序，您将基于深度流和用户手部位置编写一个可重用的控件。在应用程序中使用此控件将为用户提供即时的视觉反馈，让用户查看 Kinect 传感器所看到的内容，并确定其是否能正确跟踪用户的手部。

图 10-1 在示例应用程序的用户界面中将此控件的视觉反馈作为一个框架包含在内。

要创建视觉反馈，首先必须创建一个名为 PresenceControl 的用户控件，并使用以下 XAML：

```
<UserControl x:Class="Kinect_Toolbox.PresenceControl"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
```


xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
mc:Ignorable="d"
d:DesignHeight="300" d:DesignWidth="300">
<Grid>
<Grid.Resources>
<RadialGradientBrush x:Key="radial" GradientOrigin="0.5, 0.5">
<RadialGradientBrush.GradientStops>
<GradientStop Color="White" Offset="0"/>
<GradientStop Color="White" Offset="0.5"/>
<GradientStop Color="Transparent" Offset="1.0"/>
</RadialGradientBrush.GradientStops>
</RadialGradientBrush>
</Grid.Resources>
<Image x:Name="image"/>
<Ellipse x:Name="leftEllipse" Opacity="0.6" Width="50" Height="50"
VerticalAlignment="Top" HorizontalAlignment="Left" Margin="-25,-25,0,0"
Fill="{StaticResource radial}">
<Ellipse.RenderTransform>
<TranslateTransform x:Name="leftTransform"/>
</Ellipse.RenderTransform>
</Ellipse>
<Ellipse x:Name="rightEllipse" Opacity="0.6" Width="50" Height="50"
VerticalAlignment="Top" HorizontalAlignment="Left" Margin="-25,-25,0,0"
Fill="{StaticResource radial}">
<Ellipse.RenderTransform>
<TranslateTransform x:Name="rightTransform"/>
</Ellipse.RenderTransform>
</Ellipse>
</Grid>
</UserControl>

该控件主要基于一个图像，该图像随深度流更新，以及两个椭圆，用于指示用户双手应放置的位置（你可以在图 10-1 底部显示的图像中将椭圆视为双手附近的两个亮区域）。椭圆使用径向渐变画笔填充，以模拟双手应处位置的小型发光点。

要更新图像，你需要处理 DepthFrameReady 事件，要更新椭圆的位置，你需要处理 SkeletonFrameReady 事件（如在第 3 章中所做）：

```csharp
using System.Linq;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;
using System.Windows.Media.Imaging;
using Microsoft.Kinect;

namespace Kinect.Toolbox
{
    public partial class PresenceControl : UserControl
    {
        KinectSensor kinectSensor;
        byte[] depthFrame32;
        short[] pixelData;
        WriteableBitmap bitmap;

        public PresenceControl()
        {
            InitializeComponent();
        }
    }

    public void SetKinectSensor(KinectSensor sensor)
    {
        kinectSensor = sensor;

        kinectSensor.DepthFrameReady += kinectSensor_DepthFrameReady;
        kinectSensor.DepthStream.Enable(DepthImageFormat.Resolution640x480Fps30);
        kinectSensor.SkeletonFrameReady += kinectSensor_SkeletonFrameReady;
    }
}
```

这里没有什么新内容——如前所述，你已经使用过这种代码。

代码的深度流部分现在应该显而易见，甚至比前几章中使用的更简单，因为你不需要包含玩家索引颜色：

```csharp
void kinectSensor_DepthFrameReady(object sender, DepthImageFrameReadyEventArgs e)
{
    using (var frame = e.OpenDepthImageFrame())
    {
        if (frame == null)
            return;

        if (depthFrame32 == null)
        {
            pixelData = new short[frame.PixelDataLength];
            depthFrame32 = new byte[frame.Width * frame.Height * sizeof(int)];
        }

        frame.CopyPixelDataTo(pixelData);

        if (bitmap == null)
            bitmap = new WriteableBitmap(frame.Width, frame.Height, 96, 96,
                PixelFormats.Bgra32, null);
        image.Source = bitmap;

        ConvertDepthFrame(pixelData);

        int stride = bitmap.PixelWidth * sizeof(int);
        Int32Rect dirtyRect =
            new Int32Rect(0, 0, bitmap.PixelWidth, bitmap.PixelHeight);
        bitmap.WritePixels(dirtyRect, depthFrame32, stride, 0);
    }
}

void ConvertDepthFrame(short[] depthFrame16)
{
    int i32 = 0;
    for (int i16 = 0; i16 < depthFrame16.Length; i16++)
    {
        int user = depthFrame16[i16] & 0x07;
        int realDepth = (depthFrame16[i16] >> DepthImageFrame.PlayerIndexBitmaskWidth);
        byte intensity = (byte)(255 - (255 * realDepth / 0x1fff));

        depthFrame32[i32] = 0;
        depthFrame32[i32 + 1] = 0;
        depthFrame32[i32 + 2] = 0;
        depthFrame32[i32 + 3] = 255;

        if (user > 0)
        {
            depthFrame32[i32] = intensity;
        }
        else
        {
            depthFrame32[i32] = (byte)(intensity / 2);
            depthFrame32[i32 + 1] = (byte)(intensity / 2);
            depthFrame32[i32 + 2] = (byte)(intensity / 2);
        }

        i32 += 4;
    }
}
```

代码的骨架部分将查找用户双手的位置，并相应地更新椭圆的位置，使用 MapSkeletonPointToDepth 方法计算屏幕坐标：

```csharp
void kinectSensor_SkeletonFrameReady(object sender, SkeletonFrameReadyEventArgs e)
{
    Skeleton[] skeletons = null;

    leftEllipse.Visibility = System.Windows.Visibility.Collapsed;
    rightEllipse.Visibility = System.Windows.Visibility.Collapsed;

    using (SkeletonFrame frame = e.OpenSkeletonFrame())
    {
        if (frame == null)
        {
            return;
        }

        Tools.GetSkeletons(frame, ref skeletons); // See Chapter 3, "Displaying Kinect data"

        if (skeletons.All(s => s.TrackingState == SkeletonTrackingState.NotTracked))
        {
            return;
        }
        foreach (var skeleton in skeletons)
        {
            if (skeleton.TrackingState != SkeletonTrackingState.Tracked)
            {
                continue;
            }

            foreach (Joint joint in skeleton.Joints)
            {
                if (joint.TrackingState != JointTrackingState.Tracked)
                {
                    continue;
                }

                if (joint.JointType == JointType.HandRight)
                {
                    rightEllipse.Visibility = System.Windows.Visibility.Visible;
                    var handRightDepthPosition =
                    kinectSensor.MapSkeletonPointToDepth(joint.Position, DepthImageFormat.Resolution640x480Fps30);
                    rightTransform.X = (handRightDepthPosition.X / 640.0F) * Width;
                    rightTransform.Y = (handRightDepthPosition.Y / 480.0F) * Height;
                }
                else if (joint.JointType == JointType.HandLeft)
                {
                    leftEllipse.Visibility = System.Windows.Visibility.Visible;
                    var handLeftDepthPosition =
                    kinectSensor.MapSkeletonPointToDepth(joint.Position, DepthImageFormat.Resolution640x480Fps30);
                    leftTransform.X = (handLeftDepthPosition.X / 640.0F) * Width;
                    leftTransform.Y = (handLeftDepthPosition.Y / 480.0F) * Height;
                }
            }
        }
    }
}
```

使用此控件，你现在可以向用户显示他是否当前正被 Kinect 传感器跟踪。

## 替换鼠标

下一步是更改你在第 9 章中编写的 MouseController 类。你将绘制一个大的自定义指针来替换它。

首先，你将创建一个名为 MouseImpostor 的用户控件来显示光标。该控件将一个大箭头与一个隐藏的进度条集成在一起。（稍后将使用进度条来检测单击）。确实，与其尝试用手势模拟单击（目前太复杂），不如在光标保持静止几秒钟时生成单击（如 Xbox 360 中一样）。为了表示时间间隔，进度条将填充以指示用户单击将被触发前的剩余时间，如图 10-2 所示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_182_0.png)

图 10-2 你可以通过将指针保持在控件上一定时间来模拟单击。

用户控件的 XAML 由以下代码定义：

```xaml
<UserControl x:Class="Kinect.Toolbox.MouseEmulator"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
    mc:Ignorable="d"
    Width="100" Height="100"
    d:DesignWidth="300" d:DesignHeight="300">
    <Grid>
        <Image Source="pack://application:,,,/Kinect.Toolbox;component/Resources/Arrow.png"
            Margin="-10"/>
        <ProgressBar x:Name="progressBar" Height="15" VerticalAlignment="Bottom" Margin="2"
            Minimum="0" Maximum="100" Visibility="Collapsed"/>
    </Grid>
</UserControl>
```

该控件很简单：它由一个图像（你必须将其添加到名为 Resources 的文件夹中的程序集，并定义为嵌入式资源）和一个进度条组成。

> **注意** 如果你的项目不名为 Kinect.Toolbox，则需要更改图像的 pack 引用。你可以在随附内容中找到示例图像。




代码也很简单，使用 Progression 属性来填充和显示（或隐藏）进度条：

```
using System;
using System.Windows.Controls;

namespace Kinect.Toolbox
{
    /// <summary>
    /// Interaction logic for MouseImpostor.xaml
    /// </summary>
    public partial class MouseImpostor : UserControl
    {
        public event Action OnProgressionCompleted;

        public MouseImpostor()
        {
            InitializeComponent();
        }

        public int Progression
        {
            set
            {
                if (value == 0 || value > 100)
                {
                    progressBar.Visibility = System.Windows.Visibility.Collapsed;
                    if (value > 100 && OnProgressionCompleted != null)
                        OnProgressionCompleted();
                }
                else
                {
                    progressBar.Visibility = System.Windows.Visibility.Visible;
                    progressBar.Value = value;
                }
            }
        }
    }
}
```

> 注意 OnProgressionCompleted 事件在进度条完全填充时引发。

要使用你创建的新光标，必须使用以下新成员更新 MouseController 类：

```
// Impostors
using System;
using System.Windows.Media;
using System.Windows.Controls;

Canvas impostorCanvas;
Visual rootVisual;
MouseImpostor impostor;
```

impostorCanvas 放置在客户端页面的所有内容之上，以便光标可以显示在最顶层。因此，典型客户端页面的代码如下：

```
<Window x:Class="KinectUI.MainWindow"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:local="clr-namespace:Kinect.Toolbox;assembly=Kinect.Toolbox"
    Loaded="MainWindow_Loaded_1"
    Height="800"
    Title="MainWindow" Width="800">
<Grid>
    <Grid.RowDefinitions>
        <RowDefinition Height="184"/>
    </Grid.RowDefinitions>
    <Grid.RowDefinitions>
    <StackPanel HorizontalAlignment="Center" VerticalAlignment="Center">
        <CheckBox Content="Option 1">
            <CheckBox.LayoutTransform>
                <ScaleTransform ScaleX="4" ScaleY="4"/>
            </CheckBox.LayoutTransform>
        </CheckBox>
        <CheckBox Content="Option 2">
            <CheckBox.LayoutTransform>
                <ScaleTransform ScaleX="4" ScaleY="4"/>
            </CheckBox.LayoutTransform>
        </CheckBox>
        <CheckBox Content="Option 3">
            <CheckBox.LayoutTransform>
                <ScaleTransform ScaleX="4" ScaleY="4"/>
            </CheckBox.LayoutTransform>
        </CheckBox>
    </StackPanel>
    </Grid.RowDefinitions>
    <StackPanel>
        <Button Content="Close" FontSize="38" HorizontalAlignment="Right" Width="150"
        Height="80" VerticalAlignment="Top" Margin="10" Click="Button_Click_1"/>
        <local:PresenceControl Width="256" Height="184" VerticalAlignment="Bottom"
        HorizontalAlignment="Center" x:Name="presenceControl" Grid.Row="1"/>
    </StackPanel>
    <Grid.RowSpan="2" x:Name="mouseCanvas"/>
</Grid>
</Window>
```

请注意，mouseCanvas 画布覆盖了根网格的所有内容。在设置 impostorCanvas 时会检测 rootVisual 可视对象。它包含画布的父级（以及页面上所有控件的父级）。

添加前面的成员后，必须在 MouseController 类中添加以下属性以设置所有所需数据：

```
public Canvas ImpostorCanvas
{
    set
    {
        if (value == null)
        {
            if (impostorCanvas != null)
                impostorCanvas.Children.Remove(impostor);

            impostor = null;
            rootVisual = null;
            return;
        }

        impostorCanvas = value;
        rootVisual = impostorCanvas.Parent as Visual;
        impostor = new MouseImpostor();

        value.Children.Add(impostor);
    }
}
```

为了简化 MouseController 类的使用，可以向其添加一个简单的单例（仅允许创建自身一个实例的类）：

```
static MouseController current;
public static MouseController Current
{
    get
    {
        if (current == null)
        {
            current = new MouseController();
        }
        return current;
    }
}
```

通过在客户端页面的代码隐藏文件中添加以下代码，在客户端页面和 MouseController 类之间建立连接：

```
MouseController.Current.ImpostorCanvas = mouseCanvas;
```

最后，可以更新 MouseController 类的 SetHandPosition 方法以考虑冒充者：

```
public void SetHandPosition(KinectSensor sensor, Joint joint, Skeleton skeleton)
{
    Vector2 vector2 = FilterJointPosition(sensor, joint);
    if (lastKnownPosition.HasValue)
    {
        lastKnownPosition = vector2;
        previousDepth = joint.Position.Z;
        return;
    }

    var impostorPosition =
        new Vector2((float)(vector2.X * impostorCanvas.ActualWidth), (float)(vector2.Y *
        impostorCanvas.ActualHeight));

    bool isClicked = false;

    if (ClickGestureDetector == null)
        isClicked = Math.Abs(joint.Position.Z - previousDepth) > 0.05f;
    else
        isClicked = clickGestureDetected;

    if (impostor != null)
    {
        Canvas.SetLeft(impostor, impostorPosition.X - impostor.ActualWidth / 2);
        Canvas.SetTop(impostor, impostorPosition.Y);
    }
    else
    {
        MouseInterop.Control.Mouse(
            (int)((vector2.X - lastKnownPosition.Value.X) * Screen.PrimaryScreen.Bounds.Width * GlobalSmooth),
            (int)((vector2.Y - lastKnownPosition.Value.Y) * Screen.PrimaryScreen.Bounds.Height * GlobalSmooth),
            isClicked);
        lastKnownPosition = vector2;
    }

    previousDepth = joint.Position.Z;
    clickGestureDetected = false;
}
```

根据 impostor 成员，鼠标指针会直接更新，或者 _MouseController_ 类将使用光标冒充者控件。

## 磁化！

完成应用程序所需理解的最后一个概念是磁化。磁化通过在光标靠近特定控件时自动将其吸引过去，来帮助用户，从而弥补 Kinect 用户界面的不精确之处。

### 磁化控件

首先，可以在 _MouseController_ 中添加一个磁化控件的简单集合：

```
using System.Windows;

public List<FrameworkElement> MagneticsControl
{
    get;
    private set;
}
```

磁化范围（吸引光标所需的最小距离）也通过一个新属性定义：

```
public float MagneticRange
{
    get;
    set;
}
```

现在需要添加一些更多的类成员：

```
bool IsMagnetized;
DateTime magnetizationStartDate;
FrameworkElement previousMagnetizedElement;
```

使用 `isMagnetized` 成员来定义控件当前是否正在对光标施加磁化。使用 `magnetizationStartDate` 来定义光标开始保持静止的时间。`previousMagnetizedElement` 成员定义之前的磁化控件。构造函数变为：

```
MouseController()
{
    TrendSmoothingFactor = 0.25f;
    JitterRadius = 0.05f;
    DataSmoothingFactor = 0.5f;
    PredictionFactor = 0.5f;

    GlobalSmooth = 0.9f;

    MagneticsControl = new List<FrameworkElement>();

    MagneticRange = 25.0f;
}
```

`SetHandPosition` 必须演变为一个更复杂的方法：

```
using System.Drawing;

public void SetHandPosition(KinectSensor sensor, Joint joint, Skeleton skeleton)
{
    Vector2 vector2 = FilterJointPosition(sensor, joint);

    if (lastKnownPosition.HasValue)
    {
        lastKnownPosition = vector2;
        previousDepth = joint.Position.Z;
        return;
    }

    bool isClicked = false;

    if (ClickGestureDetector == null)
        isClicked = Math.Abs(joint.Position.Z - previousDepth) > 0.05f;
    else
        isClicked = clickGestureDetected;

    if (impostor != null)
    {
        // Still magnetized ?
```




```
if ((vector2 - lastKnownPosition.Value).Length > 0.1f)
{
    impostor.Progression = 0;
    isMagnetized = false;
    previousMagnetizedElement = null;
}

// Looking for nearest magnetic control
float minDistance = float.MaxValue;
FrameworkElement nearestElement = null;
var impostorPosition =
    new Vector2((float)(vector2.X * impostorCanvas.ActualWidth),
        (float)(vector2.Y * impostorCanvas.ActualHeight));

foreach (FrameworkElement element in MagneticsControl)
{
    // Getting the four corners
    var position = element.TransformToAncestor(rootVisual).Transform(new Point(0, 0));
    var p1 = new Vector2((float)position.X, (float)position.Y);
    var p2 = new Vector2((float)(position.X + element.ActualWidth), (float)position.Y);
    var p3 = new Vector2((float)(position.X + element.ActualWidth), (float)(position.Y +
        element.ActualHeight));
    var p4 = new Vector2((float)position.X, (float)(position.Y + element.ActualHeight));

    // Minimal distance
    float previousMinDistance = minDistance;
    minDistance = Math.Min(minDistance, (impostorPosition - p1).Length);
    minDistance = Math.Min(minDistance, (impostorPosition - p2).Length);
    minDistance = Math.Min(minDistance, (impostorPosition - p3).Length);
    minDistance = Math.Min(minDistance, (impostorPosition - p4).Length);

    if (minDistance != previousMinDistance)
    {
        nearestElement = element;
    }
}

// If a control is at a sufficient distance
if (minDistance < MagneticRange || isMagnetized)
{
    // Magnetic control found
    var position = nearestElement.TransformToAncestor(rootVisual).Transform(new Point(0, 0));

    Canvas.SetLeft(impostor, position.X + nearestElement.ActualWidth / 2 -
        impostor.ActualWidth / 2);
    Canvas.SetTop(impostor, position.Y + nearestElement.ActualHeight / 2);
    lastKnownPosition = vector2;

    if ((isMagnetized || previousMagnetizedElement != nearestElement))
    {
        isMagnetized = true;
        magnetizationStartDate = DateTime.Now;
    }
    else
    {
        impostor.Progression = (int)(((DateTime.Now - magnetizationStartDate).TotalMilliseconds * 100) / 2000.0);
        }
    }
    else
    {
        Canvas.SetLeft(impostor, impostorPosition.X - impostor.ActualWidth / 2);
        Canvas.SetTop(impostor, impostorPosition.Y);
    }

    if (isMagnetized)
    {
        lastKnownPosition = vector2;
        previousMagnetizedElement = nearestElement;
    }
    else
    {
        MouseInterop.ControlMouse((int)((vector2.X - lastKnownPosition.Value.X) * Screen.PrimaryScreen.Bounds.Width * GlobalSmooth), (int)((vector2.Y - lastKnownPosition.Value.Y) * Screen.PrimaryScreen.Bounds.Height * GlobalSmooth), isClicked);
        lastKnownPosition = vector2;
    }

    previousDepth = joint.Position.Z;
    clickGestureDetected = false;
}
```

这里的意图是跟踪每个角的位置以及角与光标之间的相对距离。如果控件靠近光标（即距离小于 *磁性范围* 属性），则将光标移动到控件中心并更新冒充者的进度值，表示点击正在进行中。

## 模拟点击

你还需要更改 *模拟器画布* 属性以处理冒充者的 *进度完成*（以触发点击）：

```
using System.Windows.Automation.Peers;
using System.Windows.Automation.Provider;

public Canvas ImpostorCanvas
{
    set
    {
        if (value == null)
        {
            if (impostorCanvas != null)
            impostorCanvas.Children.Remove(impostor);

            impostor.OnProgressionCompleted -= impostor_OnProgressionCompleted;

            impostor = null;
            rootVisual = null;
            return;
        }

        impostorCanvas = value;
        rootVisual = impostorCanvas.Parent as Visual;
```

```
impostor = new MouseImpostor();
impostor.OnProgressionCompleted += impostor_OnProgressionCompleted;
value.Children.Add(impostor);
}
}
```

```
void impostor_OnProgressionCompleted()
{
    if (previousMagnetizedElement != null)
    {
        var peer = UIElementAutomationPeer.CreatePeerForElement(previousMagnetizedElement);
        IInvokeProvider invokeProv =
            peer.GetPattern(PatternInterface.Invoke) as IInvokeProvider;
        if (invokeProv == null)
        {
            var toggleProv = peer.GetPattern(PatternInterface.Toggle) as IToggleProvider;
            toggleProv.Toggle();
        }
        else
            invokeProv.Invoke();
        previousMagnetizedElement = null;
        isMagnetized = false;
    }
}
```

当冒充者引发 OnProgressionCompleted 事件时，你可以使用 Automation 程序集的魔力（在项目中引用 UIAutomationProvider.dll）。此命名空间包含一个类，可帮助你模拟使用标准控件。例如，IToggleProvider 接口允许你切换复选框，等等。

## 添加行为以便轻松与 XAML 集成

在 UI 中使用磁化功能的最后一步是将控件注册为磁化器。
为此，你可以使用附加属性来标记标准控件，如下所示：

```
<CheckBox Content="Option 3" local:MagneticPropertyHolder.IsMagnetic="True">
    <CheckBox.LayoutTransform>
        <ScaleTransform ScaleX="4" ScaleY="4"/>
    </CheckBox.LayoutTransform>
</CheckBox>
```

该附加属性非常简单，因为它仅将源控件添加到磁化器列表中：

```
using System;
using System.Windows;
namespace Kinect.Toolbox
```

```
{
    public class MagneticPropertyHolder
    {
        public static readonly DependencyProperty IsMagneticProperty =
            DependencyProperty.RegisterAttached("IsMagnetic", typeof(bool), typeof(MagneticPropertyHolder),
                new FrameworkPropertyMetadata(false, FrameworkPropertyMetadataOptions.AffectsRender,
                    OnIsMagneticChanged));

        static void OnIsMagneticChanged(DependencyObject d,
            DependencyPropertyChangedEventArgs e)
        {
            FrameworkElement element = d as FrameworkElement;
            if ((bool)e.NewValue)
            {
                if (!MouseController.Current.MagneticsControl.Contains(element))
                    MouseController.Current.MagneticsControl.Add(element);
            }
            else
            {
                if (MouseController.Current.MagneticsControl.Contains(element))
                    MouseController.Current.MagneticsControl.Remove(element);
            }
        }

        public static void SetIsMagnetic(UIElement element, Boolean value)
        {
            element.SetValue(IsMagneticProperty, value);
        }

        public static bool GetIsMagnetic(UIElement element)
        {
            return (bool)element.GetValue(IsMagneticProperty);
        }
    }
}
```

为了尽可能易于理解，以下是 `MouseController` 类的最终版本：

```
using System;
using System.Collections.Generic;
using System.Windows;
using System.Windows.Automation.Peers;
using System.Windows.Automation.Provider;
using System.Windows.Controls;
using System.Windows.Forms;
using System.Windows.Media;
using Microsoft.Kinect;

namespace Kinect.Toolbox
{
    public class MouseController
    {
        static MouseController current;
        public static MouseController Current
        {
            get
            {
                if (current == null)
                {
                    current = new MouseController();
                }
                return current;
            }
        }

        Vector2? lastKnownPosition;
        float previousDepth;

        // Filters
        Vector2 savedFilteredJointPosition;
        Vector2 savedTrend;
        Vector2 savedBasePosition;
        int frameCount;

        // Impostors
        Canvas impostorCanvas;
        Visual rootVisual;
        MouseImpostor impostor;

        bool isMagnetized;
        DateTime magnetizationStartDate;
        FrameworkElement previousMagnetizedElement;

        // Gesture detector for click
        GestureDetector clickGestureDetector;
        bool clickGestureDetected;
        public GestureDetector ClickGestureDetector
        {
            get
            {
                return clickGestureDetector;
            }
            set
            {
                if (value != null)
                {
                    value.OnGestureDetected += (obj) =>
                    {
                        clickGestureDetected = true;
                    };
                }

                clickGestureDetector = value;
            }
        }

        public Canvas ImpostorCanvas
        {
            set
            {
                if (value == null)
                {
```





```csharp
set
{
    if (impostorCanvas != null)
        impostorCanvas.Children.Remove(impostor);

    impostor.OnProgressionCompleted -= impostor_OnProgressionCompleted;

    impostor = null;
    rootVisual = null;

    impostorCanvas = value;
    rootVisual = impostorCanvas.Parent as Visual;
    impostor = new MouseImpostor();

    impostor.OnProgressionCompleted += impostor_OnProgressionCompleted;

    value.Children.Add(impostor);
}
```

```csharp
void impostor_OnProgressionCompleted()
{
    if (previousMagnetizedElement != null)
    {
        var peer =
            UIElementAutomationPeer.CreatePeerForElement(previousMagnetizedElement);

        IInvokeProvider invokeProv =
            peer.GetPattern(PatternInterface.Invoke) as IInvokeProvider;

        if (invokeProv == null)
        {
            var toggleProv =
                peer.GetPattern(PatternInterface.Toggle) as IToggleProvider;

            toggleProv.Toggle();
        }
        else
        {
            invokeProv.Invoke();
        }

        previousMagnetizedElement = null;
        isMagnetized = false;
    }
}
```

```csharp
public float MagneticRange
{
    get;
    set;
}
```

```csharp
public List<FrameworkElement> MagneticsControl
{
    get;
    private set;
}
```

```csharp
// Filter parameters
public float TrendSmoothingFactor
{
    get;
    set;
}

public float JitterRadius
{
    get;
    set;
}

public float DataSmoothingFactor
{
    get;
    set;
}

public float PredictionFactor
{
    get;
    set;
}

public float GlobalSmooth
{
    get;
    set;
}

MouseController()
{
    TrendSmoothingFactor = 0.25f;
    JitterRadius = 0.05f;
    DataSmoothingFactor = 0.5f;
    PredictionFactor = 0.5f;
    GlobalSmooth = 0.9f;

    MagneticsControl = new List<FrameworkElement>();
    MagneticRange = 25.0f;
}

Vector2 FilterJointPosition(KinectSensor sensor, Joint joint)
{
    Vector2 filteredJointPosition;
    Vector2 differenceVector;
    Vector2 currentTrend;
    float distance;

    Vector2 baseJointPosition = Tools.Convert(sensor, joint.Position);
    Vector2 prevFilteredJointPosition = savedFilteredJointPosition;
    Vector2 previousTrend = savedTrend;
    Vector2 previousBaseJointPosition = savedBasePosition;

    // Checking frames count
    switch (frameCount)
    {
        case 0:
            filteredJointPosition = baseJointPosition;
            currentTrend = Vector2.Zero;
            break;
        case 1:
            filteredJointPosition =
                (baseJointPosition + previousBaseJointPosition) * 0.5f;
            differenceVector = filteredJointPosition - prevFilteredJointPosition;
            currentTrend = differenceVector * TrendSmoothingFactor + previousTrend *
                (1.0f - TrendSmoothingFactor);
            break;
        default:
            // Jitter filter
            differenceVector = baseJointPosition - prevFilteredJointPosition;
            distance = Math.Abs(differenceVector.Length());
            if (distance < JitterRadius)
            {
                filteredJointPosition = baseJointPosition * (distance / JitterRadius) +
                    prevFilteredJointPosition * (1.0f - (distance / JitterRadius));
            }
            else
            {
                filteredJointPosition = baseJointPosition;
            }
            // Double exponential smoothing filter
            filteredJointPosition = filteredJointPosition * (1.0f - DataSmoothingFactor)
                + (prevFilteredJointPosition + previousTrend) * DataSmoothingFactor;
            differenceVector = filteredJointPosition - prevFilteredJointPosition;
            currentTrend = differenceVector * TrendSmoothingFactor + previousTrend *
                (1.0f - TrendSmoothingFactor);
            break;
    }
    // Compute potential new position
    Vector2 potentialNewPosition = filteredJointPosition + currentTrend * PredictionFactor;
    // Cache current value
    savedBasePosition = baseJointPosition;
    savedFilteredJointPosition = filteredJointPosition;
    savedTrend = currentTrend;
    frameCount++;
    return potentialNewPosition;
}
public void SetHandPosition(KinectSensor sensor, Joint joint, Skeleton skeleton)
{
    Vector2 vector2 = FilterJointPosition(sensor, joint);
    if (!lastKnownPosition.HasValue)
    {
        lastKnownPosition = vector2;
        previousDepth = joint.Position.Z;
        return;
    }

    bool isClicked = false;

    if (ClickGestureDetector == null)
        isClicked = Math.Abs(joint.Position.Z - previousDepth) > 0.05f;
    else
        isClicked = clickGestureDetected;

    if (impostor != null)
    {
        // Still magnetized ?
        if ((vector2 - lastKnownPosition.Value).Length > 0.1f)
        {
            impostor.Progress = 0;
            isMagnetized = false;
            previousMagnetizedElement = null;
        }

        // Looking for nearest magnetic control
        float minDistance = float.MaxValue;
        FrameworkElement nearestElement = null;
        var impostorPosition = new Vector2(
            (float)(vector2.X * impostorCanvas.ActualWidth),
            (float)(vector2.Y * impostorCanvas.ActualHeight));

        foreach (FrameworkElement element in MagneticsControl)
        {
            // Getting the four corners
            var position =
                element.TransformToAncestor(rootVisual).Transform(new Point(0, 0));
            var p1 = new Vector2((float)position.X, (float)position.Y);
            var p2 = new Vector2((float)(position.X + element.ActualWidth),
                (float)position.Y);
            var p3 = new Vector2((float)(position.X + element.ActualWidth),
                element.ActualHeight);
            var p4 = new Vector2((float)position.X,
                (float)position.Y + element.ActualHeight);

            // Minimal distance
            float previousMinDistance = minDistance;
            minDistance = Math.Min(minDistance, (impostorPosition - p1).Length);
            minDistance = Math.Min(minDistance, (impostorPosition - p2).Length);
            minDistance = Math.Min(minDistance, (impostorPosition - p3).Length);
            minDistance = Math.Min(minDistance, (impostorPosition - p4).Length);

            if (minDistance != previousMinDistance)
            {
                nearestElement = element;
            }
        }

        // If a control is at a sufficient distance
        if (minDistance < MagneticRange || isMagnetized)
        {
            // Magnetic control found
            var position =
                nearestElement.TransformToAncestor(rootVisual).Transform(new Point(0, 0));

            Canvas.SetLeft(impostor, position.X +
                nearestElement.ActualWidth / 2 - impostor.ActualWidth / 2);
            Canvas.SetTop(impostor, position.Y + nearestElement.ActualHeight / 2);
            lastKnownPosition = vector2;

            if (isMagnetized || previousMagnetizedElement != nearestElement)
            {
                isMagnetized = true;
                magnetizationStartDate = DateTime.Now;
            }
            else
            {
                impostor.Progress =
                    (int)((DateTime.Now - magnetizationStartDate).TotalMilliseconds * 100) / 2000.0;
            }

            if (!isMagnetized)
            {
                Canvas.SetLeft(impostor, impostorPosition.X - impostor.ActualWidth / 2);
                Canvas.SetTop(impostor, impostorPosition.Y);
            }

            if (isMagnetized)
            {
                lastKnownPosition = vector2;
                previousMagnetizedElement = nearestElement;
            }
            else
            {
                MouseInterop.ControlMouse((int)
                    ((vector2.X - lastKnownPosition.Value.X) * Screen.PrimaryScreen.Bounds.Width * GlobalSmooth),
                    (int)((vector2.Y - lastKnownPosition.Value.Y)
                    * Screen.PrimaryScreen.Bounds.Height * GlobalSmooth), isClicked);
                lastKnownPosition = vector2;
            }

            previousDepth = joint.Position.Z;
            clickGestureDetected = false;
        }
    }
}
```

你现在拥有创建 Kinect 就绪应用程序所需的一切。使用这些新控件和工具，你可以引入一个更适应的用户界面，该界面会考虑使用 Kinect 传感器时可用的精度。

## 使用 Kinect 创建增强现实

如果没有关于增强现实的章节，这本书就不完整。_增强现实_ 这一术语定义了一种基于实时视频并在视频之上添加附加信息的过程（例如视频中人物的姓名、建筑物或地标的位置、3D 对象等等）。

要能够创建利用增强现实的应用程序，你必须找到一种方法，将每个像素投影到三维（3D）坐标系统中，以在地理上定位像素并添加相关信息。正如你在之前的章节中所学，使用 Kinect 进行此转换既简单又直接！

在本章中，你将使用 Kinect 传感器创建一个有趣的增强现实应用程序，它将光剑作为你手的延伸添加进去，如图 11-1 所示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_198_0.png)

图 11-1 在视频图像上添加光剑。




更多信息 本章大量使用 XNA 和 3D 功能。欢迎访问 http://msdn.microsoft.com/en-us/library/bb200104.aspx 了解这些主题的更多信息，这些主题超出了本书的范围。

## 创建 XNA 项目

为提供创建实时 3D 图像所需的支持，使用 XNA 项目作为光剑应用程序的基础是合理的。XNA 是一个 .NET 程序集，在 DirectX 之上形成了一个非常强大的封装层。

使用它，您可以创建适用于 Windows、Xbox 360 和 Windows Phone 操作系统的实时 3D 渲染应用程序。

更多信息 在 http://www.microsoft.com/en-us/download/details.aspx?id=23714 下载 XNA。

安装 XNA 后，您可以使用它创建一个简单的 Windows 游戏应用程序。图 11-2 显示了用于开始创建新应用程序的“添加新项目”功能。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_199_0.png)

图 11-2 为 Windows 创建 XNA 项目。

该应用程序包含两个项目——一个用于游戏本身，另一个用于内容（图片、声音等），如图 11-3 所示。

图 11-3 一个基本的 XNA 解决方案，包含一个游戏项目（KinectSabre）和一个内容项目（KinectSabreContent）。

目前，所有代码都位于 Game1.cs 类中，可以简化如下：

```
using System;
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;

namespace KinectSabre
{
    public class Game1 : Microsoft.Xna.Framework.Game
    {
        readonly GraphicsDeviceManager graphics;

        public Game1()
        {
            graphics = new GraphicsDeviceManager(this)
            {
                PreferredBackBufferWidth = 800,
                PreferredBackBufferHeight = 600,
                GraphicsProfile = GraphicsProfile.HiDef,
            };

            IsFixedTimeStep = true;
            TargetElapsedTime = TimeSpan.FromMilliseconds(30);
            Content.RootDirectory = "Content";
        }

        protected override void Update(GameTime gameTime)
        {
            if (GraphicsDevice == null)
                return;

            base.Update(gameTime);
        }

        protected override void Draw(GameTime gameTime)
        {
            GraphicsDevice.Clear(Color.Black);

            // Base
            base.Draw(gameTime);
        }
    }
}
```

代码的主要部分位于 Game1 构造函数中，其中它初始化了一个刷新率为每秒 30 帧的 800 × 600 显示。稍后在处理着色器（用于特殊效果）时，HiDef 配置文件将很有用。您需要一块当前的显卡才能正确处理 HiDef 配置文件。如果您没有最新的显卡，可以使用 LoDef 配置文件，但在这种情况下，光剑周围的光晕将无法工作。

XNA 主要使用两种方法：Draw 和 Update。

- 当游戏确定是绘制帧的时间时，会调用 Draw。
- 当游戏确定需要处理游戏逻辑时，会调用 Update。

您负责在这两个方法中添加代码。目前，该应用程序仅显示黑屏，但它是一个非常快速的黑屏，因为 XNA 使用了显卡的全部性能！

## 连接到 Kinect 传感器

既然您已创建了应用程序的基础，现在需要连接到 Kinect 传感器。为此所需的代码与您在第 1 章“背景知识”中创建的基本代码完全相同。

```
KinectSensor kinectSensor;
void LaunchKinect()
{
    try
    {
        kinectSensor = KinectSensor.KinectSensors[0];

        kinectSensor.ColorStream.Enable(ColorImageFormat.RgbResolution640x480Fps30);
        kinectSensor.SkeletonStream.Enable(new TransformSmoothParameters()
        {
            Smoothing = 0.5f,
            Correction = 0.5f,
            Prediction = 0.5f,
            JitterRadius = 0.05f,
            MaxDeviationRadius = 0.04f
        });

        kinectSensor.Start();

        Window.Title = "KinectSaber - Sensor connected";
    }
    catch
    {
        kinectSensor = null;
        Exit();
    }
}
```

此代码与 Kinect 传感器建立链接并激活颜色和骨骼流。但它不添加事件处理程序来获取帧。您将使用拉取机制在需要时获取这些帧。

## 添加背景

创建光剑的下一步是向应用程序添加视频背景。为此，您需要 `SpriteBatch` 和 `Texture2D` 对象。`SpriteBatch` 是一个用于显示精灵的 XNA 对象，而 `Texture2D` 是一个用于存储图片的 XNA 对象。

将以下代码添加到您的 `Game1.cs` 类中：

```
SpriteBatch spriteBatch;
Texture2D colorTexture;
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);
    colorTexture = new Texture2D(GraphicsDevice, 640, 480, false, SurfaceFormat.Color);
}
```

XNA 在启动时会自动调用 `LoadContent` 方法。`colorTexture` 变量将用于显示 Kinect 视频。

然后，您必须更新 `Draw` 方法以使用 `spriteBatch` 绘制 `colorTexture` 变量：

```
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.Black);

    GraphicsDevice.BlendState = BlendState.Opaque;
    spriteBatch.Begin();
    spriteBatch.Draw(colorTexture, new Rectangle(0, 0, GraphicsDevice.Viewport.Width,
    GraphicsDevice.Viewport.Height), Color.White);
    spriteBatch.End();
    // Base
    base.Draw(gameTime);
}
```

要将 Kinect 视频帧的内容复制到 `colorTexture` 变量中，您必须创建一个类似于此的 `GetVideoFrame` 方法：

```
byte[] bits;
void GetVideoFrame()
{
    if (kinectSensor == null)
    return;
    var frame = kinectSensor.ColorStream.OpenNextFrame(0);
    if (frame == null)
    return;
}
```

```
if (bits == null || bits.Length != frame.PixelDataLength)
{
    bits = new byte[frame.PixelDataLength];
}
frame.CopyPixelDataTo(bits);
UpdateColorTexture(bits);

// Reset textures used to null in order to update it
GraphicsDevice.Textures[0] = null;
GraphicsDevice.Textures[1] = null;
GraphicsDevice.Textures[2] = null;

// Update the texture
colorTexture.SetData(ColorBuffer);
}
```

```
private byte[] colorBuffer;
public void UpdateColorTexture(byte[] bits)
{
    if (colorBuffer == null)
        colorBuffer = new byte[640 * 480 * 4];

for (int index = 0; index < colorTexture.Width * colorTexture.Height; index++)
{
    byte b = bits[index * 4];
    byte g = bits[index * 4 + 1];
    byte r = bits[index * 4 + 2];

colorBuffer[index * 4] = b;
colorBuffer[index * 4 + 1] = g;
colorBuffer[index * 4 + 2] = r;
colorBuffer[index * 4 + 3] = 0;
}
}
```

因此，GetVideoFrame 方法查询当前的 Kinect 视频帧并检索所有相关位。使用此信息，它会调用 UpdateColorTexture 方法，该方法负责从原始 BGR 数据创建名为 colorBuffer 的 RGBA 缓冲区。最后，colorBuffer 缓冲区被传输到 colorTexture 变量。

接下来，您必须更改 Update 方法以调用 GetVideoFrame：

```
protected override void Update(GameTime gameTime)
{
    if (GraphicsDevice == null)
        return;
    GetVideoFrame();

base.Update(gameTime);
}
```

图 11-4 显示了使用该应用程序的结果。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_204_0.png)

图 11-4 使用 SpriteBatch 和 Texture2D 显示 Kinect 视频流。

## 添加光剑

创建增强现实应用程序的下一步是将光剑添加到从 Kinect 传感器获取的视频背景之上。

### 创建光剑形状

要添加光剑的形状，可以使用一个拉伸的 3D 盒子，这是一个简单的创建对象。首先，您必须创建一个名为 VertexPositionColor 的新类来存储立方体每个点的定义：

```
using System;
using System.Runtime.InteropServices;
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;

namespace KinectSaber
{
    [StructLayout(LayoutKind.Sequential)]
    public struct VertexPositionColor : IVertexType
    {
        public Vector3 Position;
        public Vector4 Color;

        public static readonly VertexDeclaration VertexDeclaration;
```




```
public VertexPositionColor(Vector3 pos, Vector4 color)
{
    Position = pos;
    Color = color;
}

VertexDeclaration IVertexType.VertexDeclaration
{
    get { return VertexDeclaration; }
}

static VertexPositionColor()
{
    VertexElement[] elements = new VertexElement[]
    {
        new VertexElement(0, VertexElementFormat.Vector3,
        VertexElementUsage.Position, 0),
        new VertexElement(12, VertexElementFormat.Vector4,
        VertexElementUsage.Color, 0)
    };
    VertexDeclaration = new VertexDeclaration(elements);
}
}
```

该结构定义顶点（一个 3D 点）由位置和颜色组成。它还包含一个 VertexDeclaration 对象，用于向 XNA 描述结构。

使用此结构，您可以添加一个名为 Cube.cs 的新类：

```
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;

namespace KinectSaber
{
    public class Cube
    {
        BasicEffect basicEffect;
        GraphicsDevice device;

        public Cube(GraphicsDevice device)
        {
            this.device = device;
            World = Matrix.Identity;
            basicEffect = new BasicEffect(device);
            CreateBuffers();
        }
    }
}
```

```
private static readonly VertexPositionColor[] _vertices = new[]
{
    //Right
    new VertexPositionColor(new Vector3( 1, 1, -1), Color.White.ToVector4()),
    new VertexPositionColor(new Vector3( 1, -1, 1), Color.White.ToVector4()),
    new VertexPositionColor(new Vector3( 1, 0, -1), Color.White.ToVector4()),
    new VertexPositionColor(new Vector3( 1, 0, -1), Color.White.ToVector4()),
    //left
    new VertexPositionColor(new Vector3(-1, 1, -1), Color.White.ToVector4()),
    new VertexPositionColor(new Vector3(-1, 1, 1), Color.White.ToVector4()),
    new VertexPositionColor(new Vector3(-1, 0, -1), Color.White.ToVector4()),
    new VertexPositionColor(new Vector3(-1, 0, 1), Color.White.ToVector4())
};
```

```
static readonly int[] _indices = new[]
{
    0,1,2,
    2,1,3,

    4,5,6,
    6,5,7,

    5,1,0,
    5,4,1,

    7,3,2,
    7,6,3,

    4,3,1,
    4,6,3,

    5,0,2,
    5,7,2
};
```

```
private VertexBuffer _vb;
private IndexBuffer _ib;
```

```
public void CreateBuffers()
{
    _vb = new VertexBuffer(device, VertexPositionColor.VertexDeclaration,
        _vertices.Length, BufferUsage.None);
    _vb.SetData(_vertices);

    _ib = new IndexBuffer(device, IndexElementSize.ThirtyTwoBits,
        _indices.Length, BufferUsage.None);
    _ib.SetData(_indices);
}
```

```
public Matrix World { get; set; }
public Matrix View { get; set; }
public Matrix Projection { get; set; }
```

```
public void Draw()
{
    basicEffect.World = World;
    basicEffect.View = View;
    basicEffect.Projection = Projection;
    basicEffect.VertexColorEnabled = true;

    device.SetVertexBuffer(_vb);
    device.Indices = _ib;

    foreach (var pass in basicEffect.CurrentTechnique.Passes)
    {
        pass.Apply();

        device.DrawIndexedPrimitives(PrimitiveType.TriangleList, 0, 0,
            _vb.VertexCount, 0, _indices.Length / 3);
    }
}
}
```

此类主要是 XNA 代码，超出了本书的范围，但可以总结如下：

- 它创建一个由八个白色顶点组成的列表，位于八个角上。
- 它创建一个面列表（由顶点列表中的三个索引组成）。
- 它创建一个顶点缓冲区和一个索引缓冲区（点列表和面列表）。
- 它创建一个 basicEffect 来绘制立方体。
- 它创建一个 Draw 方法。
- 它允许用户指定 World 矩阵（用于对象）、View 矩阵（用于相机）和 Projection 矩阵（用于投影到屏幕）。

> 更多信息 您可以在 http://msdn.microsoft.com/en-us/library/bb203933(v=xnagamestudio.40) 上找到有关该类 XNA 代码的更多信息。

使用此类是创建应用程序中一个相当直接的步骤。您只需在 Game1.LoadContent 方法中实例化它，然后在 Game1.Draw 方法中使用新对象：

```
Cube sabre;
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);
    colorTexture = new Texture2D(GraphicsDevice, 640, 480, false, SurfaceFormat.Color);
    sabre = new Cube(GraphicsDevice);
}
void DrawSabre(Vector3 point, Matrix orientationMatrix)
{
    sabre.View = Matrix.Identity;
    sabre.Projection = Matrix.CreatePerspectiveFieldOfView(0.87f,
        GraphicsDevice.Viewport.AspectRatio, 0.1f, 1000.0f);
    sabre.World = Matrix.CreateScale(0.01f, 1.3f, 0.01f) * orientationMatrix * Matrix.
        CreateTranslation(point * new Vector3(1, -1, 1f));
    sabre.Draw();
}
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.Black);
    GraphicsDevice.BlendState = BlendState.Opaque;
    spriteBatch.Begin();
    spriteBatch.Draw(colorTexture, new Rectangle(0, 0, GraphicsDevice.Viewport.Width,
    GraphicsDevice.Viewport.Height), Color.White);
    spriteBatch.End();

    DrawSabre(new Vector3(0, 0, 0.5f), Matrix.Identity);

    // Base
    base.Draw(gameTime);
}
```

此处需要注意的代码主要部分是 DrawSabre 方法，它使用缩放矩阵拉伸 Cube 对象。它还将位置和旋转作为参数。您稍后将使用这些参数来同步光剑的位置和方向与您的手的位置和方向。

图 11-5 显示添加基本光剑对象后生成的图像。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_208_0.png)

图 11-5 光剑的首次显示：位于屏幕中心的拉伸立方体。

## 控制光剑

要控制光剑的位置和方向，您可以使用 Kinect 骨骼流来查找将握持光剑的手的位置。为了使此应用程序更加有趣，您可以通过处理两个跟踪的骨骼来支持最多两名玩家——也就是说，您可以有效地创建一场光剑决斗。

因此，以下代码（您需要将其添加到 Game1 类中）的主要工作是检测并存储每个玩家握持光剑的手的位置和方向：

```
using System.Linq;
Skeleton[] skeletons;

Vector3 p1LeftHandPosition { get; set; }
Matrix p1LeftHandMatrix { get; set; }
bool p1IsActive { get; set; }

Vector3 p2LeftHandPosition { get; set; }
Matrix p2LeftHandMatrix { get; set; }
bool p2IsActive { get; set; }

void GetSkeletonFrame()
{
    if (kinectSensor == null)
        return;

    SkeletonFrame frame = kinectSensor.SkeletonStream.OpenNextFrame(0);

    if (frame == null)
        return;

    if (skeletons == null)
    {
        skeletons = new Skeleton[frame.SkeletonArrayLength];
    }
    frame.CopySkeletonDataTo(skeletons);

    bool player1 = true;

    foreach (Skeleton data in skeletons)
    {
        if (data.TrackingState == SkeletonTrackingState.Tracked)
        {
            foreach (Joint joint in data.Joints)
            {
                // Quality check
                if (joint.TrackingState != JointTrackingState.Tracked)
                    continue;

                switch (joint.JointType)
                {
                    case JointType.HandLeft:
                    {
                        if (player1)
                        {
                            p1LeftHandPosition = joint.Position.ToVector3();
                            p1LeftHandMatrix = data.BoneOrientations.Where(
                            b => b.EndJoint == JointType.HandLeft)
                            .Select(b => b.AbsoluteRotation).FirstOrDefault().Matrix.ToMatrix();
                        }
                        else
                        {
                            p2LeftHandPosition = joint.Position.ToVector3();
                            p2LeftHandMatrix = data.BoneOrientations.Where(
                            b => b.EndJoint == JointType.HandLeft)
                            .Select(b => b.AbsoluteRotation).FirstOrDefault().Matrix.ToMatrix();
                            break;
                        }
                    }
                }
            }
        }

        if (player1)
        {
            player1 = false;
            p1IsActive = true;
        }
        else
        {
            p2IsActive = true;
            return;
        }
    }

    if (player1)
        p1IsActive = false;
    p2IsActive = false;
}
```

要将 Kinect 空间转换为 XNA 3D 空间，此代码使用一些定义如下的扩展方法：

```
using Microsoft.Kinect;
using Microsoft.Xna.Framework;

namespace KinectSabre
{
    public static class Tools
    {
        public static Vector3 ToVector3(this SkeletonPoint vector)
        {
            return new Vector3(vector.X, vector.Y, vector.Z);
        }

        public static Matrix ToMatrix(this Matrix4 value)
        {
            return new Matrix(
                value.M11, value.M12, value.M13, value.M14,
                value.M21, value.M22, value.M23, value.M24,
                value.M31, value.M32, value.M33, value.M34,
                value.M41, value.M42, value.M43, value.M44);
        }
    }
}
```

请注意，方向矩阵和位置向量已经以实世界坐标（相对于传感器）表示，因此您不需要提供代码来计算光剑的位置和方向（直接映射会处理此事）。





要考虑这段新代码，只需按如下方式更新 Draw 方法：

```
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.Black);

    GraphicsDevice.BlendState = BlendState.Opaque;
    spriteBatch.Begin();
    spriteBatch.Draw(colorTexture, new Rectangle(0, 0, GraphicsDevice.Viewport.Width,
        GraphicsDevice.Viewport.Height), Color.White);
    spriteBatch.End();

    // Sabre
    GetSkeletonFrame();

    if (p1IsActive)
        DrawSabre(p1LeftHandPosition, p1LeftHandMatrix);

    if (p2IsActive)
        DrawSabre(p2LeftHandPosition, p2LeftHandMatrix);

    // Base
    base.Draw(gameTime);
}
```

生成的应用程序开始看起来不错了，如图 11-6 所示。

![](img/d36cd0f5d8cda00458dcd32b68eceec3_211_0.png)

图 11-6 光剑的基本集成。

## 创建“光剑”效果

创建光剑应用程序的最后一步是在光剑周围添加红色光晕效果。为此，必须将着色器效果应用于 XNA 生成的图像。

着色器是图形卡的程序，允许开发者操作像素（像素着色器）和顶点（顶点着色器）。它们使用一种称为 HLSL（高级着色器语言）的语言开发，该语言类似于 C。

添加光晕效果后，您将得到如图 11-7 所示的结果。（在印刷书中，光晕表现为光剑形状周围的中灰色光环。）

![](img/d36cd0f5d8cda00458dcd32b68eceec3_212_0.png)

图 11-7 最终效果，显示围绕 3D 盒子的红色光晕以创建光剑。

再次说明，着色器并不真正属于本书的范畴，但它是一个重要的效果，会让您的光剑应用程序看起来更真实。因此，要让您的光剑发光，可以从 http://www.catuhe.com/book/lightsaber.zip 下载与光晕效果相关的先前代码。

## 进一步学习

在本章中，您学习了大量关于 Kinect for Windows SDK 的知识。您学习了如何使用 SDK 检测手势和姿势。您学习了如何为 Kinect 传感器提供适配的用户界面。您还学习了如何结合视频和 3D 来创建增强现实应用程序。

现在，我建议您访问 http://kinecttoolbox.codeplex.com 来跟踪您在本书中创建的库的发展。请随意在您自己的应用程序中使用它，以创建明天的用户界面！

## 索引

### 符号和数字

- 2D 图片，以及模式匹配手势，103–104
- 3D
  - 摄像头，作为传感器，3, 12
  - 空间，XNA，从 Kinect 转换，197
  - 定义，185
  - 光剑体验，185–198
  - 与视频流，12–13
  - 轴，作为骨骼玩家分割图，17

### A

- AcousticEchoSuppression 属性，18
- Add 方法
  - 用于计算位移速度，80
  - 用于检查稳定性，78–79
- 算法
  - 用于比较手势，110–115
  - 使用定义，89–98
  - 用于检测姿势，98–102
  - 技术的局限性，103
  - 用于平滑数据，154
- 角度
  - 光束，46, 143
  - 控制传感器，138
- 应用程序
  - 连接到传感器，188–189
  - 为增强现实创建，185–199
  - 创建 Kinect 导向，163
  - 手势查看器，127–145
  - 鼠标导向，149–161
  - Windows 游戏，开始，186–187
- 应用程序编程接口。另请参见 NUI API
- 架构，4, 11–12
- 音频命令，128
- 音频显示管理器，46–47
- 音频源对象，用于语音命令，70
- 音频流，17–19
- AudioStreamManager 类，46–47, 143
- 增强现实

### B

- 背景
  - 添加，189–190
  - 在上方创建光剑，191–195
- 带宽，12
- 基类
  - 抽象，用于手势检测，90–95
  - 用于姿势检测，98–102
- 光束角度，46, 143
- BeamAngle 属性，18
- BeamAngleMode 属性，18
- 光束检测栏，129
- 行为，添加以与 XAML 集成，177–184
- BinaryReader，64
- BinaryWriter，54
- 位图，作为玩家分割图，17

### C

- C#，使用准备新项目，7
- C++，使用准备新项目，6
- 摄像头，彩色，3–4
- 捕获手势命令，128
- 捕获 T 命令，129
- 重心
  - 骨骼的，75–76, 79
  - 运动中的速度，81–82
- 类，基
  - 用于手势检测，90–95
  - 用于姿势检测，98–102
- 类
  - 类
  - AudioStreamManager，46–47
  - ColorImageFrame，59
  - ColorStreamManager，27–32
  - CombinedGestureDetector，123–124
  - ContextPoint，79–80
  - Cube.cs，192–194
  - Depth/Color/StreamManager，136–137
  - DepthStreamManager，32–36
  - EyeTracker，87–88
  - Game1，190
  - Game.cs，187–188
  - Gesture.cs，95
  - KinectAudioSource，18–19
  - KinectRecorder，50–51, 54–57, 140
  - KinectReplay，57, 63, 140–141
  - MouseController，154–156, 168–173, 178–184
  - Notifier，27–28
  - ParallelCombinedGestureDetector，124–125
  - PostureDetector，98–99
  - RecordedPath，116–118
  - ReplayColorImageFrame，59
  - SerialCombinedGestureDetector，125–126
  - SkeletonDisplayManager，37
  - SpeechRecognitionEngine，69–70
  - TemplatedGestureDetector，119–121
  - Tools，22, 53
  - VertexPositionColor，191–192
  - VoiceCommander，69–72, 143
  - 清理代码，144–145
  - 单击
    - 处理，157–161
    - 模拟，176–177
    - 带时间间隔，168–169
  - 代码，将录制的与现有的集成，68–69
  - 颜色显示管理器，27–32
  - ColorImageFrame 类，约束，59
  - ColorRecorder，50
  - 颜色流
    - 与 Convert 方法，42
    - 录制，51–52
    - 回放，59–60
  - ColorStreamManager 类，27–32
  - CombinedGestureDetector 类，123–124
  - 命令，手势查看器，128–129
  - 压缩，12
  - 置信度，70–71
  - 内容项目，XNA，187
  - ContextPoint 类，79–80
  - ContextTracker 工具，完整代码，83–86
  - ControlMouse 方法，151–152
  - 控件
    - 较大，164
    - 磁化，173–176
    - 注册为磁化器，177–184
  - ConvertDepthFrame，34
  - Convert 方法，41–42
  - CopyPixelDataTo 方法，52, 60
  - 角，跟踪位置和相对距离，176
  - CreateFromReader 方法，57
  - 立方体，拉伸。另请参见光剑
  - Cube.cs 类，192–194
  - 光标，使用磁化吸引，173–176
    - 另请参见单击、鼠标、传感器

### D

- 数据
  - 显示，136–137
  - 像素，34
  - 序列化，53
  - 骨骼，22, 37
  - 标准化，104–105
- 调试
  - 绘制捕获的位置以供调试，90
  - 手势，91
- 默认，骨骼跟踪，24
- 深度，计算值，16–17, 36
- 深度/颜色按钮，129
- Depth/ColorStreamManager 类，136–137
- 深度显示管理器，32–36
- DepthFrameReady 事件，165–166
- DepthImageFrame，约束，59
- DepthRecorder，50
- 深度流，14–17
  - 与 Convert 方法，42
  - 录制，52
  - 基于的可重用代码，164–167
  - 回放，61–62
  - 用于跟踪骨骼，19
- DepthStreamManager 类，32–36
- 检测到的手势命令，129
- 直接请求。另请参见轮询
- “讨论上下文”
  - 与 ContextTracker 工具，83–86
  - 定义，75
- 显示速度，计算，79–82
- 距离，使用磁化跟踪，176
- Draw 方法
  - 用于创建形状，37
  - 更新，197–198
  - 与 XNA，188
- 绘图，手势的，标准化，104–106
- DrawSaber 方法，194–195
- 驱动程序，4
- 动态链接库 (DLL)，87

### E

- EchoCancellationMode 属性，18
- EchoCancellationSpeakerIndex 属性，19
- 效果，光剑，198–199
- 仰角滑块，129
- 事件
  - 用于访问流，13–14
  - 用于骨骼数据的方法，22
  - 扩展方法，与黄金分割搜索，111–115
- 眼睛，检测位置，86–88
- EyeTracker 类，87–88

### F

- 面部跟踪器。另请参见 EyeTracker 类
- 反馈控制，特定，用于传感器跟踪，164–168
- 滤波器，平滑，154–157
- 地面裁剪平面，53
- 格式
  - 与视频流，12
  - YUV，30–32
- 帧号，53
- FrameNumber，57
- 帧对象，大小，29
- 帧
  - 与深度流，15
  - 获取，13–14
  - 与视频流，12

### G

- Game1 类，196
- Game1.cs 类，187–188
- Game1.Draw 方法，194–195
- 游戏项目，XNA，187
- Gerald, Curtis F.，110
- 手势查看器，语音控制，143
- 手势
  - 作为单击触发器，158
  - 组合，123–126
  - 调试，91
  - 定义，89
  - 期望和非期望，75
  - 在正确时间检测到，82–83
  - 使用算法检测，89–98
  - 通过 TemplatedGestureDetector 检测
    - 类，119–121
  - 使用手势查看器检测，139
  - 检测线条，95–98
  - 重叠
    - 模式匹配，103–104
  - 录制新手势，141–142
  - 按给定角度旋转，108–109
  - 保存。另请参见学习机器，保存中
  - 标准化绘图，104–106
  - 模板化，103–119
- GestureDetector 类，95
- 手势查看器，127–145
  - 创建用户界面，129–131
  - 使用检测手势和姿势，139
- GetVideoFrame 方法，189–190
- 光晕效果，199
- 黄金分割搜索算法，110–115
- 语法，70
- 图形用户界面，149
- 图形反馈，用于传感器跟踪，164–168
- 灰度像素，用于深度流显示，34–35

### H

- 手部移动
  - 左键单击期间，157–161
  - 用于，96–98
  - 移动鼠标，152–154
  - 滑动，89
  - 跟踪位置，163–164
- 头文件，用于使用 C++ 准备项目，6
- HIDKit 配置文件，188
- Holt 双指数平滑滤波器，154–157, 163–164

### I

- ImposterCanvas，171, 176
- 红外发射器和接收器，3–4
- 初始化，手势查看器，131–136





- **初始化方法**
- 初始化方法，8–9
- 接口
  - 应用程序，Gestures Viewer，128
  - 演变，149
  - 另请参见 NUI API，用户界面
- fStable 方法，80

### J

- 抖动，和平滑滤波器，154–157
- 关节
  - 访问，39–40
  - 浏览，23
  - 捕获跟踪位置，90
  - 显示，37
  - 过滤位置以平滑，156–157
  - 头部，44
  - 与骨骼跟踪，19–21
  - 另请参见骨骼

### K

- 键盘，作为用户界面，149
- KinectAudioSource 类，属性，18–19
- KinectRecorder 类，50–51
  - 用于聚合录制类，54–57
  - 与 Gestures Viewer 一起，140
- KinectReplay 类
  - 用于聚合回放类，57, 63
  - 与 Gestures Viewer 一起，140–141
- KinectSensor.ColorStream Enabled()，用于格式和帧率，13
- Kinect 空间，转换为 XNA 3D 空间，197
- Kinects.StatusChanged 方法，8–9
- Kinect Studio，49–50
- Kinect for Windows SDK
  - 架构，11–12
  - 初始化和清理功能，8–9
  - 录制会话，49–57
  - 发行版，3
  - 回放会话，49, 57–69
  - 要求，5–6
  - 传感器。另请参见传感器
  - 用于调试的系统。另请参见记录系统，回放系统
  - 工具包，6, 49, 86–87

### L

- 学习机
  - 创建，116–119
  - 在其中保存手势模板，110
  - 在其中保存姿势模板，121–123
- 光剑
  - 添加，191–195
  - 控制，195–198
  - 在图像之上，185
  - 带有视频背景的，189–190
- 线性手势，检测，95–98
- LoDef 配置文件，188

### M

- 磁化，173–184
- ManualBeamAngle 属性，18
- MapSkeletonPointToDepth 方法，167–168
- MaxBeamAngle 属性，18
- MaxSoundSourceAngle 属性，19
- 方法
  - 用于在手势检测中添加条目，91–95
  - 用于检测线性手势，96–98
  - 用于检测特定姿势，102
  - 另请参见各个名称
- 麦克风
  - 阵列，3–4
  - 束角，46
  - 另请参见音频流
- Microsoft Windows。另请参见 Windows
- MinSmoothProperties 属性，19
- 鼠标
  - 左键单击，157–161
  - 替换，168–173
  - 用户作为，149
  - 使用骨骼分析移动指针，152–157
  - 另请参见传感器，骨骼
- MouseController 类
  - 添加磁化控件，173–176
  - 用于应用平滑滤波器，154–156
  - 最终版本，178–184
  - 替换，168–173
- MouseImposter 控制器，168–169
- MOUSEINPUT 结构，151
- 移动
  - 作为手势检测，89
  - 确定，76–79
  - 另请参见手势，位置，姿势
- 多流源，传感器作为，11

### N

- 自然用户界面。另请参见 NUI API
- 近距离模式，16
- NoiseSuppression 属性，19
- Notifier 类，27–28
- NotTracked，23
- NUI API，11
  - 与骨骼跟踪，19
  - 由其生成的骨骼数据，37

### O

- 对象，用于 Gesture Viewer，131–132
- OnProgressionCompleted，176–177
- OpenNextFrame 方法，15
- OpenSkeletonFrame 方法，38

### P

- ParallelCombinedGestureDetector 类，124–125
- 路径，中心，107
- 模式匹配，103–104
  - 主要概念，104
  - 另请参见模板
- 像素
  - 与深度，14, 16–17
  - 从中获取数据，34
  - 操作，199
- Plot 方法，40, 42–43
- 轮询，13, 15
- PositionOnly，23
- 位置
  - 添加和记录，76–78
  - 定义，89
  - 检测，121–123
  - 带磁化的跟踪，176
  - 使用算法定义，98–102
- PostureDetector 类，98–99
- 姿势
  - 使用 Gestures Viewer 检测，139
  - 记录新姿势，141–142
- PresenceControl，164–165
- ProcessFrame 方法，139, 141
- Progression 属性，170
- Project Natal，3
- 属性，KinectAudioSource 类，18–19
- PropertyChanged 事件，29

### R

- Record 命令，128
- RecordedPath 类，116–118
- 记录系统
  - 使用语音控制，69–72
  - Gestures Viewer 会话，139–141
  - 录制会话，49–57
  - 另请参见模式匹配，模板
- 参考时间，51
- ReplayColorImageFrame 类，59
- Replay 命令，128
- ReplayFrame，58, 59
- ReplaySkeletonFrame 类，62–63
- 回放系统
  - 聚合，63–69
  - 颜色流，59–60
  - 深度流，61–62
  - Gestures Viewer 会话，139–141
  - 骨骼流，62–63
- RGB，转换为，30–32
- 旋转角度，用于手势，108–109

### S

- 屏幕空间，将骨骼空间转换为，41–42
- 坐姿模式，21
- 线段，定义长度，106–107
- SendInput，导入 Win32 函数，150
- 传感器，3–4
  - 将应用程序连接到，188–189
  - 连接角度，138
  - 使用传感器控制鼠标指针，149–152
  - 为传感器创建应用程序，163–184
  - 检测存在，133
  - 内部架构，4
  - 抖动。另请参见平滑滤波器
  - 限制，4–5
  - 作为多流源，11
  - 正确设置，27
  - 跟踪骨骼，22
  - 与用户的专注注意力，83
- SerialCombinedGestureDetector 类，125–126
- 会话，录制
  - 与播放，49–69
  - 与回放，139–141
- SetHandPosition 方法，156–157
  - 复杂，174–176
  - 更新，172–173
- 着色器效果，198–199

### shapes

- shapes。另请参见 WPF shapes
- 骨骼
  - 浏览，22–24
  - 转换为屏幕空间，41–42
  - 检测眼睛位置，86–88
  - 确定稳定性，75–79
  - 位移速度，79–82
  - 全局方向，82–83
  - 传感器跟踪的图形反馈，167–168
  - 手深度，36
  - 作为鼠标，149
  - 跟踪，19–24
  - 20 轮廓，19–20
  - 另请参见手部移动，关节
- 骨骼显示管理器，37–45
- SkeletonDisplayManager 类，37
- SkeletonFrame，常量，99
- SkeletonFrameReady 事件，165–166
- 骨骼帧，录制，53–54
- 骨骼对象，数组，53
- SkeletonRecorder，50
- 骨骼流，使用其控制位置和方向，195–197
- 骨骼流，使用分析移动鼠标指针，152–157
- 骨骼跟踪，和深度显示，32
- 平滑滤波器，154–157, 163–164
- 声源角度，46
- SoundSourceAngleConfidence 属性，19
- SoundSourceAngle 属性，19
- SpeechRecognitionEngine 类，69–70
- 速度，位移，79–82
- SpriteBatch 对象，189
- 稳定性
  - 列表，129
  - 骨骼，75–79
- 标准模式，16
- Start 方法，65
- Stop 方法，57–58
- 流
  - 使用轮询访问，13, 15
  - 音频，17–19, 46–47
  - 多个，11
  - 骨骼，使用其控制光剑，195–197
  - 视频，12–13
- 流，颜色，42
  - 管理显示，27–32
  - 录制，51–52
  - 回放，59–60
- 流，深度，14–17, 42
  - 管理显示，32–36
  - 录制，52
  - 回放，61–62

### T

- TemplatedGestureDetector 类，119–121, 135–136
- TemplatedPostureDetector，初始化，135–136
- 模板
  - 使用模板填充学习机，119
  - 模式匹配手势，103–119
  - 姿势，121–123
  - 保存。另请参见学习机，在其中保存
- Texture2D 对象，189
- 时间间隔，和进度条，168–169
- TimeStamp，57
- 工具包，Kinect Studio，6
  - 作为 Kinect for Windows SDK 的配套，49
  - 用于检测眼睛位置，86–87
- Tools 类
  - 添加方法，37–38, 41
  - 创建，22
  - 用于记录骨骼帧，53
- Tools.Convert 方法，152–153
- Trace 方法，40, 42–43
- Tracked，23
- trackingID，78–79
- TrackingState，23

### U

- Update 方法，29, 188, 190
- USB/电源线，需要，3
- 用户界面
  - 调整，152–161
  - 专门为 Kinect 创建，163
  - Gestures Viewer，127, 129–131
  - 在鼠标之前，149
- 用户。另请参见骨骼

### V

- Vector3，76
- 顶点
  - 光剑，191–192
  - 着色器，199
  - 另请参见 3D
- VertexPositionColor 类，191–192
- 视频背景
  - 添加，189–190
  - 在上方创建光剑，191–195
- 视频流，12–13
- Viewbox，131
- 查看深度/查看颜色按钮，137
- 视觉反馈
  - 束角，46
  - 用于传感器跟踪，164–168
- Visual Studio 项目列表，7
- 语音命令
  - 使用语音命令控制记录系统，69–72
  - Gesture Viewer，143
- VoiceCommander 类，69–72, 143

### W

- Wheatley, Patrick O.，110
- Windows
  - 在其中集成传感器，11–12
  - 另请参见 Kinect for Windows SDK
- Windows 游戏应用程序，开始，186–187
- Windows Presentation Foundation (WPF) 4.0
  - 创建形状，37, 43–44
  - 作为默认环境，27
- Windows 版本，与 Kinect SDK 兼容，12
- WriteableBitmap，27, 29

### X

- XAML
  - 添加行为以便轻松集成，177–184
  - 添加页面，46
- Xbox 360 传感器，用于开发，6
- XNA
  - 创建项目，186–188
  - 着色器效果，198–199
  - 总结代码，194
  - 3D，从 Kinect 转换，197

### Y

- YUV 格式，和颜色显示管理器，30–32





## 关于作者

![](img/d36cd0f5d8cda00458dcd32b68eceec3_222_0.png)

DAVID CATUHE 是法国微软技术布道师负责人。他领导一支技术布道师团队，专注于 Windows 客户端（例如 Windows 8 和 Windows Phone 8）相关主题。他对许多主题充满热情，包括 XAML、C#、HTML5、CSS3 和 JavaScript、DirectX，当然还有 Kinect。

David 自称是个极客。他是 Vertice (www.vertice.fr) 的创始人，该公司负责编辑一个使用 C# 编写并使用 DirectX（9 到 11）的完整 3D 实时引擎。他在 http://blogs.msdn.com/eternalcoding 撰写技术博客，可以在 Twitter 上找到他，账号为 @deltakosh。

## 你对这本书有什么看法？

我们想听听你的意见！要参与简短的在线调查，请访问：

microsoft.com/learning/booksurvey

告诉我们这本书在多大程度上满足了你的需求——哪些方面有效，我们还可以做得更好。你的反馈将帮助我们不断改进我们的书籍和学习资源，供你使用。

提前感谢你的反馈！

![](img/d36cd0f5d8cda00458dcd32b68eceec3_223_0.png)

