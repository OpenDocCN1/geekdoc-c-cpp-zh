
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

